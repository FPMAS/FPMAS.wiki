# Csv Output

This tutorials follows the [[Output]] tutorial, and presents detailed and
common use cases of the dynamic
[`CsvOutput`](https://fpmas.github.io/FPMAS/classfpmas_1_1io_1_1CsvOutput.html)
and
[`DistributedCsvOutput`](https://fpmas.github.io/FPMAS/classfpmas_1_1io_1_1DistributedCsvOutput.html)
interfaces that can be used to gather and serialize data in a CSV format.

- [CsvOutput](#csvoutput)
  - [Basic Example](#basic-example)
  - [Agent Group Example](#agent-group-example)
- [DistributedCsvOutput](#distributedcsvoutput)
  - [Example](#example)

# CsvOutput

The `CsvOutput` class can be used to output data on each process,
independently.

The template parameters represent the type of each field that will be
serialized to the CSV output:
```cpp
fpmas::io::CsvOutput<T1, T2, ..., Tn> csv_output;
```
The `CsvOutput` constructor takes as first argument an `OutputStream` (see
[[Output]]).
Then, the field name and the corresponding `Watcher` must be specified for each
data field, as an [`std::pair`](https://en.cppreference.com/w/cpp/utility/pair):
```cpp
fpmas::io::CsvOutput<T1, T2, ..., Tn> csv_output(
    output_stream,
    {"t1", [&t1] -> T1 () {return t1;}},
    {"t2", [&t2] -> T2 () {return t2;}},
    ...,
    {"tn", [&tn] -> TN () {return tn;}}
    );
```

#### :memo: Note
Don't forget the `&` in each lambda function specification, to capture
variables by reference and ensure that the latest data is fetched when the
`Watcher` is called.

## Basic Example

```cpp
#include "fpmas.h"

FPMAS_DEFAULT_JSON_SET_UP();


static fpmas::random::DistributedGenerator<> gen;
static std::vector<std::string> random_messages {
    "hello", "hey", "ho", "FPMAS", "null"
};

void generate_random_data(int& count, std::string& message, float& weight) {
    fpmas::random::BinomialDistribution<> rd_count(10, 0.4);
    fpmas::random::UniformIntDistribution<std::size_t> rd_message(
            0, random_messages.size()-1);
    fpmas::random::NormalDistribution<> rd_weight(120, 40);

    count = rd_count(gen);
    message = random_messages[rd_message(gen)];
    weight = rd_weight(gen);
}

int main(int argc, char** argv) {
    fpmas::init(argc, argv);
    {
        // Example data
        std::size_t index = 0;
        int count;
        std::string message;
        float weight;

        // A distinct static file is opened on each process
        fpmas::io::FileOutput out(
                "output.%r.csv", // %r is replace by rank
                fpmas::communication::WORLD.getRank() // current process rank
                );

        // CSV output definition
        fpmas::io::CsvOutput<std::size_t, int, std::string, float> csv_output(
                // Output stream
                out,
                // CSV fields + Watchers definition
                {"index", [&index] () {return index;}},
                {"count", [&count] () {return count;}},
                {"message", [&message] () {return message;}},
                {"weight", [&weight] () {return weight;}}
                );

        // A task to increase index by 1 and generate random data
        fpmas::scheduler::detail::LambdaTask increase_index_task(
                [&index, &count, &message, &weight] () {
                    index++;
                    generate_random_data(count, message, weight);
                }
                );
        fpmas::scheduler::Job increase_index({increase_index_task});

        // FPMAS scheduler and runtime
        fpmas::scheduler::Scheduler scheduler;
        fpmas::runtime::Runtime runtime(scheduler);

        // Schedules data update + csv output at each time step (period 1)
        scheduler.schedule(0, 1, increase_index);
        scheduler.schedule(0.1, 1, csv_output.job());

        // Runs for 5 time steps
        runtime.run(5);
    }
    fpmas::finalize();
}
```

Output on 2 processes:
<table>
<tr><th>output.0.csv</th><th>output.1.csv</th></tr>
<tr>
<td><pre><code>index,count,message,weight
1,5,null,148.111
2,3,hey,12.8705
3,4,ho,156.019
4,4,hey,90.6521
5,4,FPMAS,113.411</code></pre></td>
<td><pre><code>index,count,message,weight
1,7,hello,181.965
2,3,null,88.7554
3,4,hey,181.201
4,5,hey,54.9348
5,3,ho,152.312</code></pre></td>
</tr>
</table>

## Agent Group Example

Here we present a more complex and realistic example that will output
`AgentGroup` based data to CSV files.

Two `AgentGroups` and an `Agent` type are defined:
```cpp
/* agent.h */

#include "fpmas/model/model.h"

FPMAS_DEFINE_GROUPS(GROUP_0, GROUP_1);

class Agent : public fpmas::model::AgentBase<Agent> {
    private:
        static fpmas::random::DistributedGenerator<> gen;
        static fpmas::random::BernoulliDistribution bernoulli;

        int count;

    public:
        Agent() = default;
        Agent(int count) : count(count) {}

        int getCount() const {return count;}

        void switchGroup();

        static void to_json(nlohmann::json& j, const Agent* agent);
        static Agent* from_json(const nlohmann::json& j);
};

/**
 * Builds a **total** of 40 agents (whatever the current process count is) in
 * the specified group.
 */
void build_agents(fpmas::api::model::Model& model, fpmas::api::model::AgentGroup& group);
```

A `build_agents()` methods, not detailed here, is also defined to instantiate
a total of 40 agents in a `group` in a distributed way.

```cpp
/* agent.cpp */

#include "agent.h"

fpmas::random::DistributedGenerator<> Agent::gen;
fpmas::random::BernoulliDistribution Agent::bernoulli(0.5);

void Agent::switchGroup() {
    if(bernoulli(gen)) {
        count++;
        // Changes group with a 50% probability
        if(fpmas::model::is_agent_in_group(this, GROUP_0)) {
            // Moves from GROUP_0 to GROUP_1
            this->model()->getGroup(GROUP_1).add(this);
            this->model()->getGroup(GROUP_0).remove(this);
        } else {
            // Moves from GROUP_1 to GROUP_0
            this->model()->getGroup(GROUP_0).add(this);
            this->model()->getGroup(GROUP_1).remove(this);
        }
    }
}

void Agent::to_json(nlohmann::json &j, const Agent *agent) {
    j = agent->count;
}

Agent* Agent::from_json(const nlohmann::json &j) {
    return new Agent(j.get<int>());
}

void build_agents(fpmas::api::model::Model& model, fpmas::api::model::AgentGroup& group) {
    fpmas::model::DistributedAgentNodeBuilder agent_node_builder(
            group,
            40,
            [] () {return new Agent;},
            model.getMpiCommunicator()
            );
    while(agent_node_builder.localNodeCount() != 0)
        agent_node_builder.buildNode(model.graph());
}
```

The `Model` can now be initialized in `main.cpp`:
```cpp
/* main.cpp */

#include "fpmas.h"
#include "agent.h"

FPMAS_JSON_SET_UP(Agent);

int main(int argc, char** argv) {
    fpmas::init(argc, argv);
    {
        fpmas::model::Model<fpmas::synchro::GhostMode> model;
        fpmas::model::Behavior<Agent> switch_group(&Agent::switchGroup);
        auto& group_0 = model.buildGroup(GROUP_0, switch_group);
        auto& group_1 = model.buildGroup(GROUP_1, switch_group);

        // Builds 40 agents in total in group_0 (distributed process)
        build_agents(model, group_0);
        // Builds 40 agents in total in group_1 (distributed process)
        build_agents(model, group_1);

        ...

        model.scheduler().schedule(0.1, 1, group_0.jobs());
        model.scheduler().schedule(0.2, 1, group_1.jobs());
        ...

        model.runtime().run(10);
    }
    fpmas::finalize();
}
```

The objective is then to define a `CsvOutput` that will gather the following
fields **on each process**:
- `time`: the current time step
- `local_group_0`: count of LOCAL agent in `group_0`, on the current process
- `local_group_1`: count of LOCAL agent in `group_1`, on the current process
- `local_count`: sums of the `Agent::getCount()` fields of **all** LOCAL agents
  on the current process

This can easily be performed as follows:
```cpp
/* main.cpp */

#include "fpmas.h"
#include "agent.h"

FPMAS_JSON_SET_UP(Agent);

int main(int argc, char** argv) {
    fpmas::init(argc, argv);
    {
        fpmas::model::Model<fpmas::synchro::GhostMode> model;
        fpmas::model::Behavior<Agent> switch_group(&Agent::switchGroup);
        auto& group_0 = model.buildGroup(GROUP_0, switch_group);
        auto& group_1 = model.buildGroup(GROUP_1, switch_group);

        // Builds 40 agents in total in group_0 (distributed process)
        build_agents(model, group_0);
        // Builds 40 agents in total in group_1 (distributed process)
        build_agents(model, group_1);

        // Opens a file on each process
        fpmas::io::FileOutput out("output.%r.csv", model.getMpiCommunicator().getRank());
        // Defines CSV output
        fpmas::io::CsvOutput<fpmas::scheduler::TimeStep, std::size_t, std::size_t, int>
            csv_output(out,
                    {"time", [&model] () {
                        // Current time step
                        return fpmas::scheduler::time_step(model.runtime().currentDate());
                        }},
                    {"local_group_0", [&group_0] () {
                        // LOCAL Agent count in group_0
                        return group_0.localAgents().size();
                        }},
                    {"local_group_1", [&group_1] () {
                        // LOCAL Agent count in group_1
                        return group_1.localAgents().size();
                        }},
                    {"local_count", [&group_0, &group_1] () {
                        // Sum of Agent::getCount() for all LOCAL agents
                        int count = 0;
                        for(auto agent : fpmas::utils::ptr_wrapper_cast<Agent>(
                                    group_0.localAgents()))
                            count+=agent->getCount();
                        for(auto agent : fpmas::utils::ptr_wrapper_cast<Agent>(
                                    group_1.localAgents()))
                            count+=agent->getCount();
                        return count;
                    }}
                    );

        // Schedules group_0, group_1, and CSV output at each time step
        model.scheduler().schedule(0.1, 1, group_0.jobs());
        model.scheduler().schedule(0.2, 1, group_1.jobs());
        model.scheduler().schedule(0.3, 1, csv_output.job());

        // Executes 10 time steps
        model.runtime().run(10);
    }
    fpmas::finalize();
}
```

Output on 2 processes:
<table>
<tr><th>output.0.csv</th><th>output.1.csv</th></tr>
<tr>
<td><pre><code>time,local_group_0,local_group_1,local_count
0,26,14,38
1,30,10,56
2,26,14,78
3,27,13,105
4,28,12,132
5,30,10,162
6,27,13,185
7,28,12,216
8,23,17,237
9,32,8,266</code></pre></td>
<td><pre><code>time,local_group_0,local_group_1,local_count
0,20,20,36
1,21,19,63
2,25,15,83
3,30,10,108
4,26,14,132
5,31,9,161
6,26,14,190
7,34,6,228
8,36,4,250
9,33,7,277</code></pre></td>
</tr>
</table>

# DistributedCsvOutput

The previous example outputs _local_ data on each process. A common practice is
to aggregate data of all processes in a single file: this is the purpose of the
`DistributedCsvOutput`.

The `DistributedCsvOutput` specification is based on the same concept as the
`CsvOutput`, but each field type specification must be wrapped using a `DistOp`
operation:
```cpp
fpmas::io::DistributedCsvOutput<DistOp<T1>, DistOp<T2>, ..., DistOp<Tn>> csv_output(
    mpi_communicator, root, output_stream,
    {"t1", [&t1] -> T1 () {return t1;}},
    {"t2", [&t2] -> T2 () {return t2;}},
    ...,
    {"tn", [&tn] -> TN () {return tn;}}
    );
```
The `root` parameter is optional. If specified, it corresponds to the rank of
the process on which outputs are performed on the `output_stream`. If not
specified, outputs are performed on all processes.

Notice that `Watchers` return local data, just like the `CsvOutput`.

`DistOp` can be `Local` or `Reduce`:
- `fpmas::io::Local<T>`: no MPI communication are performed. If `root` is
  specified, the data field corresponds to the value returned by the
  corresponding `Watcher` on the `root` process. Else, the output values on
  each process correspond to the `Watcher` on the current process.
- `fpmas::io::Reduce<T, BinaryOp = std::plus<T>>`: MPI communications are
  performed to gather values returned on all processes by each `Watcher`. The
  results are aggregated using the specified `BinaryOp`, that perform a sum by
  default. The `BinaryOp` must be a callable object that returns an instance of
  `T` when invoked with two arguments of type `T`.

## Example

For this example, the `Agent` and `Model` set up of the previous example is
used. The CSV output specification is slightly modified, and two fields are
added for demonstration purpose:

- `time`: the current time step
- `total_group_0`: total count of agents in `group_0` on all processes
- `total_group_1`: total count of agents in `group_1` on all processes
- `total_count`: sums of the `Agent::getCount()` fields of **all** agents
  on all processes
- `max_count`: maximum `local_count`
- `min_count`: minimum `local_count`

```cpp
/* main.cpp */

#include "fpmas.h"
#include "agent.h"

FPMAS_JSON_SET_UP(Agent);

int main(int argc, char** argv) {
    fpmas::init(argc, argv);
    {
        fpmas::model::Model<fpmas::synchro::GhostMode> model;
        fpmas::model::Behavior<Agent> switch_group(&Agent::switchGroup);
        auto& group_0 = model.buildGroup(GROUP_0, switch_group);
        auto& group_1 = model.buildGroup(GROUP_1, switch_group);

        // Builds 40 agents in total in group_0 (distributed process)
        build_agents(model, group_0);
        // Builds 40 agents in total in group_1 (distributed process)
        build_agents(model, group_1);

        // Opens a file on each process. The file is open once, when the first
        // write is performed. Since output is performed only on process 0,
        // there is no concurrency issues and the file is opened only on
        // process 0.
        fpmas::io::FileOutput out("output.csv");

        // A Watcher used to sum Agent::getCount() on all LOCAL agents
        fpmas::io::Watcher<int> local_count = [&group_0, &group_1] () {
            int count = 0;
            for(auto agent : fpmas::utils::ptr_wrapper_cast<Agent>(
                        group_0.localAgents()))
                count+=agent->getCount();
            for(auto agent : fpmas::utils::ptr_wrapper_cast<Agent>(
                        group_1.localAgents()))
                count+=agent->getCount();
            return count;
        };

        using fpmas::io::Local;
        using fpmas::io::Reduce;

        // Defines CSV output
        fpmas::io::DistributedCsvOutput<
            Local<fpmas::scheduler::TimeStep>, // Time step (local field)
            Reduce<std::size_t>, // Agent count in group_0
            Reduce<std::size_t>, // Agent count in group_1
            Reduce<int>, // Total Agent::getCount()
            Reduce<int, fpmas::utils::Min<int>>, // Min Agent::getCount() local sum
            Reduce<int, fpmas::utils::Max<int>> // Max Agent::getCount() local sum
        > csv_output(model.getMpiCommunicator(), 0 /* root process */, out,
                    {"time", [&model] () {
                        // Current time step
                        return fpmas::scheduler::time_step(model.runtime().currentDate());
                        }},
                    {"total_group_0", [&group_0] () {
                        // LOCAL Agent count in group_0
                        return group_0.localAgents().size();
                        }},
                    {"total_group_1", [&group_1] () {
                        // LOCAL Agent count in group_1
                        return group_1.localAgents().size();
                        }},
                    {"total_count", local_count},
                    {"min_count", local_count},
                    {"max_count", local_count}
                    );

        // Schedules group_0, group_1, and CSV output at each time step
        model.scheduler().schedule(0.1, 1, group_0.jobs());
        model.scheduler().schedule(0.2, 1, group_1.jobs());
        model.scheduler().schedule(0.3, 1, csv_output.job());

        // Executes 10 time steps
        model.runtime().run(10);
    }
    fpmas::finalize();
}
```
Output on 4 processes:
<table>
<tr><th>output.csv</th></tr>
<tr>
<td><pre><code>time,total_group_0,total_group_1,total_count,min_count,max_count
0,49,31,103,23,27
1,50,30,160,35,46
2,47,33,211,45,60
3,51,29,267,59,75
4,53,27,317,69,90
5,60,20,358,78,99
6,60,20,410,92,115
7,55,25,465,107,124
8,52,28,512,119,140
9,55,25,561,134,150</code></pre></td>
</tr>
</table>

A single output file is produced, with results gathered from all processes.

Indeed, it can be verified that the sum of agents in `group_0` and `group_1` is
always 80, what corresponds to the fact that 40 agents are initialized in each
group, whatever the process count is.
