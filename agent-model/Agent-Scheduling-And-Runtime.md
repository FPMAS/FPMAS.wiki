# Agent Scheduling And Runtime

The purpose of FPMAS is to distribute agent execution among "processes". To
achieve this, the following components are used :
- [Task](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1scheduler_1_1Task.html)
  : a minimalist runnable component.
- [Job](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1scheduler_1_1Job.html)
  : a set of `Tasks` to execute.
- [Scheduler](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1scheduler_1_1Scheduler.html)
  : used to plan execution of `Jobs`.
- [Runtime](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1runtime_1_1Runtime.html)
  : used to execute scheduled jobs for a given number of iterations.

More precisely, the behavior of each
[Agent](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1Agent.html),
implemented through the
[Agent::act()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1Agent.html#a038600989efe7ceb1fc5afce1c87de45)
method, is considered as a `Task` (see
[AgentTask](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1AgentTask.html)).
`Agents` are then organized into
[Groups](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1AgentGroup.html).
Each `Group` is associated to a `Job` containing associated `Tasks` of all
`Agents` in the `Group`.

Custom `Tasks` and `Jobs` can also easily be set up by the user.

The complete implementation of the example presented in this page is available
in the
[fpmas-examples](https://github.com/FPMAS/fpmas-examples/tree/master/agent-model/agent-scheduling)
repository.

# Project Set Up

The project is set up on the same base as the [[Agent Group]] example. Here is
the corresponding extract of the `main.cpp` file :
```cpp
#include "fpmas.h"
#include "agents.h"

using fpmas::synchro::HardSyncMode;

using fpmas::communication::MpiCommunicator;
using fpmas::model::AgentGroup;

FPMAS_JSON_SET_UP(Agent1, Agent2);
FPMAS_DEFINE_GROUPS(G0, G1);

void print_agents(const AgentGroup& group, MpiCommunicator& comm);

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(Agent1, Agent2);
	fpmas::init(argc, argv);
	{
		fpmas::model::Model<HardSyncMode> model;

		AgentGroup& group_0 = model.buildGroup(G0);
		AgentGroup& group_1 = model.buildGroup(G1);

		// Adds two Agent1 to group_1 on each process
		group_0.add(new Agent1);
		group_0.add(new Agent1);

		// Adds two Agent2 to group_2 on each process
		group_1.add(new Agent2);
		group_1.add(new Agent2);
	}
	fpmas::finalize();
}
```

# Scheduler API

The
[Scheduler](https://github.com/FPMAS/fpmas-examples/tree/master/agent-model/agent-scheduling)
API provides the following methods:
- `Scheduler::schedule(Date date, Job& job)` : Schedules `job` to be executed
  at `date`
- `Scheduler::schedule(Date start, Period period, Job& job)` : Schedules `job`
  to be executed from `start` at the given `period`, so that `job` will be
  executed at `start+n*period` for any integer n.
- `Scheduler::schedule(Date start, Date end, Date period, Job& job)` :
  Schedules `job` to be executed from `start` at the given `period`, for
  `start+n*period < end`.

A
[Date](https://fpmas.github.io/FPMAS/namespacefpmas_1_1api_1_1scheduler.html#a01d03432a682d5e46feacd771f756266)
is actually a `float` value, interpreted as follow:
- The integral part of a `date` corresponds to a given `TimeStep`. Scheduled
  `Jobs` are executed by `TimeStep` by the
  [Runtime](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1runtime_1_1Runtime.html).
- The rational part of the `date` is used to order the execution of `Jobs`
  within a `TimeStep`. If several jobs are scheduled at the same `date`, their
  relative ordering is undefined.

# Scheduling AgentGroups

The main purpose of the `Scheduler` is to plan `Agent` execution. To do so, a
`Job` is automatically attached to each `AgentGroup`, containing the `Tasks`
associated to each `Agent` in the group. In consequence, scheduling this `Job`
correspond to plan the execution of all agents in the group.

This can be done as follow in the `main.cpp` file :
```cpp
...

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(Agent1, Agent2);
	fpmas::init(argc, argv);
	{
		fpmas::model::Model<HardSyncMode> model;

		AgentGroup& group_0 = model.buildGroup(G0);
		AgentGroup& group_1 = model.buildGroup(G1);

		// Adds two Agent1 to group_1 on each process
		group_0.add(new Agent1);
		group_0.add(new Agent1);

		// Adds an Agent1 and an Agent2 to group_2 on each process
		group_1.add(new Agent2);
		group_1.add(new Agent2);

		// Executed at 0.1
		model.scheduler().schedule(0.1, group_0.job());
		// Executed at 2.1 and 3.1
		model.scheduler().schedule(2.1, 4, 1, group_0.job());
		// Executed at 0.2, 2.2, 4.2...
		model.scheduler().schedule(0.2, 2, group_1.job());

		// Run the model for 4 TimeSteps
		model.runtime().run(4);
	}
	fpmas::finalize();
}
```

A [graph
synchronization](https://github.com/FPMAS/FPMAS/wiki/Synchronization-Mode#graph-synchronization)
is automatically performed at the end of each `AgentGroup`'s `Job` execution,
to ensure data and graph updates before the execution of the next `AgentGroup`.

Notice that **all the processes** must build the same schedule.
The previous code would produce the following output:
```
[Agent 1] Agent [0:0] acts.
[Agent 1] Agent [0:1] acts.
[Agent 1] Agent [1:0] acts.
[Agent 1] Agent [1:1] acts.
[Agent 2] Agent [0:3] acts.
[Agent 2] Agent [0:2] acts.
[Agent 1] Agent [0:0] acts.
[Agent 1] Agent [0:1] acts.
[Agent 2] Agent [1:3] acts.
[Agent 2] Agent [1:2] acts.
[Agent 1] Agent [1:0] acts.
[Agent 1] Agent [1:1] acts.
[Agent 2] Agent [0:2] acts.
[Agent 2] Agent [0:3] acts.
[Agent 1] Agent [0:1] acts.
[Agent 1] Agent [0:0] acts.
[Agent 2] Agent [1:2] acts.
[Agent 2] Agent [1:3] acts.
[Agent 1] Agent [1:1] acts.
[Agent 1] Agent [1:0] acts.
```
This is not very helpful and quite messy. But FPMAS allows us to schedule
custom `Jobs`, for example to produce richer outputs or data analysis.

# Implementing custom tasks
## Task API

A `Task` is a simple abstract class that defines a single virtual method :
- `void Task::run()`

To define a `Task`, the user must extend the `fpmas::api::scheduler::Task` and
`override` the `run()` method.

### Example

In our previous `main.cpp`, we define two `Tasks`: `PrintAgentsTask` and
`PrintCurrentTimeStepTask`. 

```cpp
void print_agents(const AgentGroup& group, MpiCommunicator& comm);

class PrintAgentsTask : public fpmas::api::scheduler::Task {
	private:
		AgentGroup& group;
		MpiCommunicator& comm;
	public:
		PrintAgentsTask(AgentGroup& group, MpiCommunicator& comm)
			: group(group), comm(comm) {}

		void run() override {
			print_agents(group, comm);
		}
};

class PrintCurrentTimeStepTask : public fpmas::api::scheduler::Task {
	private:
		fpmas::api::runtime::Runtime& runtime;
		MpiCommunicator& comm;
	public:
		PrintCurrentTimeStepTask(fpmas::api::runtime::Runtime& runtime, MpiCommunicator& comm)
			: runtime(runtime), comm(comm) {}

		void run() override {
			FPMAS_ON_PROC(comm, 0)
				std::cout << "== TimeStep: " << runtime.currentDate() << std::endl;
			comm.barrier();
		}
};
```

## Job API

The execution of a job is performed in three steps :
1. `begin_task`: Always executed before any other tasks of the `Job`
2. `tasks`: Unordered execution of the main `Job` tasks. The `Runtime` is
   expected to shuffle tasks to execute them at each `TimeStep`.
3. `end_task` : Always executed after all other tasks.

Tasks shuffling is notably usefull it the context of `AgentGroup` `Jobs`, to
ensure an unbiased execution order of `Agents` within each group.

A
[Job](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1runtime_1_1Runtime.html)
can be set up using the following methods :
- `Job::add(Task& task)`: adds a task to the main tasks list
- `Job::setBeginTask(Task& task)`: sets and overrides `begin_task`
- `Job::setEndTask(Task& task)`: sets and overrides `end_task`

For convenience the
[fpmas::scheduler::Job](https://fpmas.github.io/FPMAS/classfpmas_1_1scheduler_1_1Job.html)
also provides the following constructors:
- `Job::Job()`: Instantiates en empty `Job`
- `Job::Job({Task& tasks...})`
- `Job::Job(Task& begin, {Task& tasks...})`
- `Job::Job(Task& begin, {Task& tasks...}, Task& end)`
- `Job::Job({Task& tasks...}, Task& end)`

### Example

We can provide the previously defined `Tasks` to `Jobs` and schedule them in
`main.cpp`:
```cpp
int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(Agent1, Agent2);
	fpmas::init(argc, argv);
	{
		fpmas::model::Model<HardSyncMode> model;

		AgentGroup& group_0 = model.buildGroup(G0);
		AgentGroup& group_1 = model.buildGroup(G1);

		// Adds two Agent1 to group_1 on each process
		group_0.add(new Agent1);
		group_0.add(new Agent1);

		// Adds an Agent1 and an Agent2 to group_2 on each process
		group_1.add(new Agent2);
		group_1.add(new Agent2);

		// Task to print time steps from process 0
		PrintCurrentTimeStepTask print_time_step(model.runtime(), model.getMpiCommunicator());
		// begin_task: void
		// tasks: print_time_step
		// end_task: void
		fpmas::scheduler::Job print_time_step_job({print_time_step});

		// Executed at 0.0, 1.0, 2.0...
		model.scheduler().schedule(0, 1, print_time_step_job);

		// Executed at 0.1
		model.scheduler().schedule(0.1, group_0.job());
		// Executed at 2.1 and 3.1
		model.scheduler().schedule(2.1, 4, 1, group_0.job());
		// Executed at 0.2, 2.2, 4.2...
		model.scheduler().schedule(0.2, 2, group_1.job());

		// Task to print group_0
		PrintAgentsTask print_group_0(group_0, model.getMpiCommunicator());
		// Task to print group_1
		PrintAgentsTask print_group_1(group_1, model.getMpiCommunicator());

		// begin_task: print_group_0
		// tasks: void
		// end_task: print_group_1
		fpmas::scheduler::Job print_groups_job(print_group_0, {}, print_group_1);

		// Executed at 0.3, 1.3, 2.3, ...
		model.scheduler().schedule(0.3, 1, print_groups_job);

		// Runs the model for 4 TimeSteps
		model.runtime().run(4);
	}
	fpmas::finalize();
}
```

# Final Output

The complete example implementation might produce the following output:
```

== TimeStep: 0
[Agent 1] Agent [1:0] acts.
[Agent 1] Agent [1:1] acts.
[Agent 1] Agent [0:0] acts.
[Agent 1] Agent [0:1] acts.
[Agent 2] Agent [1:3] acts.
[Agent 2] Agent [1:2] acts.
[Agent 2] Agent [0:3] acts.
[Agent 2] Agent [0:2] acts.

Group 0 agents on process 0:
- ID: [0:0], Type: 6Agent1
- ID: [0:1], Type: 6Agent1
Group 0 agents on process 1:
- ID: [1:0], Type: 6Agent1
- ID: [1:1], Type: 6Agent1

Group 1 agents on process 0:
- ID: [0:2], Type: 6Agent2
- ID: [0:3], Type: 6Agent2
Group 1 agents on process 1:
- ID: [1:2], Type: 6Agent2
- ID: [1:3], Type: 6Agent2

== TimeStep: 1

Group 0 agents on process 0:
- ID: [0:0], Type: 6Agent1
- ID: [0:1], Type: 6Agent1
Group 0 agents on process 1:
- ID: [1:0], Type: 6Agent1
- ID: [1:1], Type: 6Agent1

Group 1 agents on process 0:
- ID: [0:2], Type: 6Agent2
- ID: [0:3], Type: 6Agent2
Group 1 agents on process 1:
- ID: [1:2], Type: 6Agent2
- ID: [1:3], Type: 6Agent2

== TimeStep: 2
[Agent 1] Agent [1:0] acts.
[Agent 1] Agent [1:1] acts.
[Agent 1] Agent [0:0] acts.
[Agent 1] Agent [0:1] acts.
[Agent 2] Agent [1:2] acts.
[Agent 2] Agent [1:3] acts.
[Agent 2] Agent [0:2] acts.
[Agent 2] Agent [0:3] acts.

Group 0 agents on process 0:
- ID: [0:0], Type: 6Agent1
- ID: [0:1], Type: 6Agent1
Group 0 agents on process 1:
- ID: [1:0], Type: 6Agent1
- ID: [1:1], Type: 6Agent1

Group 1 agents on process 0:
- ID: [0:2], Type: 6Agent2
- ID: [0:3], Type: 6Agent2
Group 1 agents on process 1:
- ID: [1:2], Type: 6Agent2
- ID: [1:3], Type: 6Agent2

== TimeStep: 3
[Agent 1] Agent [1:1] acts.
[Agent 1] Agent [1:0] acts.
[Agent 1] Agent [0:1] acts.
[Agent 1] Agent [0:0] acts.

Group 0 agents on process 0:
- ID: [0:0], Type: 6Agent1
- ID: [0:1], Type: 6Agent1
Group 0 agents on process 1:
- ID: [1:0], Type: 6Agent1
- ID: [1:1], Type: 6Agent1

Group 1 agents on process 0:
- ID: [0:2], Type: 6Agent2
- ID: [0:3], Type: 6Agent2
Group 1 agents on process 1:
- ID: [1:2], Type: 6Agent2
- ID: [1:3], Type: 6Agent2
```

## Interpretation

The previously defined scheduled is as follow:
```cpp
model.scheduler().schedule(0, 1, print_time_step_job);
model.scheduler().schedule(0.1, group_0.job());
model.scheduler().schedule(2.1, 4, 1, group_0.job());
model.scheduler().schedule(0.2, 2, group_1.job());
model.scheduler().schedule(0.3, 1, print_groups_job);
```

### TimeStep 0
- `print_time_step_job` at `0.0` (recurring event with a period of 1)
- `group_0.job()` at `0.1` (puntual event)
- `group_1.job()` at `0.2` (recurring event with a period of 2)
- `print_groups_job` at `0.3` (recurring event with a period of 1)

```
== TimeStep: 0
[Agent 1] Agent [0:0] acts.
[Agent 1] Agent [0:1] acts.
[Agent 1] Agent [1:0] acts.
[Agent 1] Agent [1:1] acts.
[Agent 2] Agent [0:3] acts.
[Agent 2] Agent [0:2] acts.
[Agent 2] Agent [1:3] acts.
[Agent 2] Agent [1:2] acts.

Group 0 agents on process 0:
- ID: [0:0], Type: 6Agent1
- ID: [0:1], Type: 6Agent1
Group 0 agents on process 1:
- ID: [1:0], Type: 6Agent1
- ID: [1:1], Type: 6Agent1

Group 1 agents on process 0:
- ID: [0:2], Type: 6Agent2
- ID: [0:3], Type: 6Agent2
Group 1 agents on process 1:
- ID: [1:2], Type: 6Agent2
- ID: [1:3], Type: 6Agent2
```

### TimeStep 1
- `print_time_step_job` at `1.0` (recurring event with a period of 1)
- `print_groups_job` at `1.3` (recurring event with a period of 1)

```
== TimeStep: 1

Group 0 agents on process 0:
- ID: [0:0], Type: 6Agent1
- ID: [0:1], Type: 6Agent1
Group 0 agents on process 1:
- ID: [1:0], Type: 6Agent1
- ID: [1:1], Type: 6Agent1

Group 1 agents on process 0:
- ID: [0:2], Type: 6Agent2
- ID: [0:3], Type: 6Agent2
Group 1 agents on process 1:
- ID: [1:2], Type: 6Agent2
- ID: [1:3], Type: 6Agent2
```

### TimeStep 2

- `print_time_step_job` at `2.0` (recurring event with a period of 1)
- `group_0.job()` at `2.1` (recurring event until `4.0` with a period of 1)
- `group_1.job()` at `2.2` (recurring event with a period of 2)
- `print_groups_job` at `2.3` (recurring event with a period of 1)

```
== TimeStep: 2
[Agent 1] Agent [1:0] acts.
[Agent 1] Agent [1:1] acts.
[Agent 1] Agent [0:0] acts.
[Agent 1] Agent [0:1] acts.
[Agent 2] Agent [1:2] acts.
[Agent 2] Agent [1:3] acts.
[Agent 2] Agent [0:2] acts.
[Agent 2] Agent [0:3] acts.

Group 0 agents on process 0:
- ID: [0:0], Type: 6Agent1
- ID: [0:1], Type: 6Agent1
Group 0 agents on process 1:
- ID: [1:0], Type: 6Agent1
- ID: [1:1], Type: 6Agent1

Group 1 agents on process 0:
- ID: [0:2], Type: 6Agent2
- ID: [0:3], Type: 6Agent2
Group 1 agents on process 1:
- ID: [1:2], Type: 6Agent2
- ID: [1:3], Type: 6Agent2
```

### TimeStep 3

- `print_time_step_job` at `3.0` (recurring event with a period of 1)
- `group_0.job()` at `3.1` (recurring event until 4.0 with a period of 1)
- `print_groups_job` at `3.3` (recurring event with a period of 1)

```
== TimeStep: 3
[Agent 1] Agent [1:1] acts.
[Agent 1] Agent [1:0] acts.
[Agent 1] Agent [0:1] acts.
[Agent 1] Agent [0:0] acts.

Group 0 agents on process 0:
- ID: [0:0], Type: 6Agent1
- ID: [0:1], Type: 6Agent1
Group 0 agents on process 1:
- ID: [1:0], Type: 6Agent1
- ID: [1:1], Type: 6Agent1

Group 1 agents on process 0:
- ID: [0:2], Type: 6Agent2
- ID: [0:3], Type: 6Agent2
Group 1 agents on process 1:
- ID: [1:2], Type: 6Agent2
- ID: [1:3], Type: 6Agent2
```

# Predefined Jobs

In addition to the automatically generated `AgentGroups`' `Jobs`, FPMAS
provides some predefined `Jobs` that can be scheduled as any other.

## Load-Balancing Job

This job can be used to schedule the dynamic load-balancing of the `Model`.
This Job can be accessed thanks to the
[Model::loadBalancingJob()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1Model.html#a573a9ec4c44a91984ea7e54069f50585)
method.

### Example
```cpp
// Schedules load-balancing to be executed every 10 TimeSteps
model.scheduler().schedule(0, 10, model.loadBalancingJob());
```

# Next step

Our `Agents` are still very simple, since they can't interact or communicate
with others.

In order to create relations between `Agents`, read the [[Distributed Graph]]
guide to understand how FPMAS represents `Agents` and how this allow them to
interact.
