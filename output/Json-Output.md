# Json Output

This tutorials follows the [[Output]] tutorial, and presents detailed and
common use cases of the dynamic
[`JsonOutput`](https://fpmas.github.io/FPMAS/classfpmas_1_1io_1_1JsonOutput.html)
interface, that can be used to serialize data using the
[`nlohmann::json`](https://github.com/nlohmann/json) library.

- [Basic Usage](#basic-usage)
- [Agent Output](#agent-output)
- [Custom Agent Output](#custom-agent-output)

# Basic Usage

The `JsonOutput` constructor is declared as follows:
```cpp
template<typename T>
JsonOutput::JsonOutput(
    fpmas::api::io::OutputStream& output,
    Watcher<T> watcher,
    bool indent);
```

Serialization rules for basic C++ types and standard C++ containers are
provided by the `nlohmann::json` library:
```cpp
#include "fpmas.h"

FPMAS_DEFAULT_JSON_SET_UP();

int main(int argc, char** argv) {
    fpmas::init(argc, argv);
    {
        // Initializes some data
        std::vector<int> data;
        for(int i = 0; i < 10; i++)
            data.push_back(i);

        // OutputStream
        fpmas::io::Cout out;

        // Json output
        fpmas::io::JsonOutput<std::vector<int>> json_output(
                out, // Reference to output stream
                [&data] () {return data;} // Watcher of `data`
                );

        // Dumps json to std::cout
        json_output.dump();
        out << std::endl;

        // Modifies `data`
        for(auto& item : data)
            item += 2;

        // Dumps updated json data to std::cout
        json_output.dump();
        out << std::endl;
    }
    fpmas::finalize();
}
```
Output:
```
[0,1,2,3,4,5,6,7,8,9]
[2,3,4,5,6,7,8,9,10,11]
```
Each time the `dump()` method is called, `data` is automatically fetched from
the `Watcher`, serialized by the `JsonOutput` and sent to the `OutputStream`.

# Agent Output

In this example, we define a custom `Agent` class and we demonstrate how it is
possible to easily dump `Agents` of an `AgentGroup` to a JSON file at the end
of each iteration.
```cpp
/* agent.h */

#include "fpmas/model/model.h"

/**
 * FPMAS Agent example
 */
class Agent : public fpmas::model::AgentBase<Agent> {
    private:
        static fpmas::random::DistributedGenerator<> rd;

        // Agent data
        int count = 0;
        std::vector<std::string> messages;

    public:
        Agent() = default;
        Agent(
                int count,
                const std::vector<std::string>& messages
             ) : count(count), messages(messages) {
        }

        int getCount() const {return count;}
        std::vector<std::string> getMessages() const {
            return messages;
        }

        /**
         * Adds a random message to `messages` and increases `count` by 1.
         */
        void generate_new_message();

        static void to_json(nlohmann::json& j, const Agent* agent);
        static Agent* from_json(const nlohmann::json& j);
};
```

```cpp
/* agent.cpp */

#include "agent.h"

fpmas::random::DistributedGenerator<> Agent::rd;

void Agent::generate_new_message() {
    fpmas::random::UniformIntDistribution<int> rd_message(-1000, 1000);
    count++;
    messages.push_back(std::to_string(rd_message(rd)));
}

void Agent::to_json(nlohmann::json& j, const Agent* agent) {
    j["count"] = agent->count;
    j["messages"] = agent->messages;
}

Agent* Agent::from_json(const nlohmann::json& j) {
    return new Agent(
            j.at("count").get<int>(),
            j.at("messages").get<std::vector<std::string>>()
            );
}
```

Then we set up a simple `Model` that adds 2 `Agents` to a group on a local process to execute the `generate_new_message` behavior. See the [[Agent Model]] tutorial for more detailed explanations.

```cpp
/* main.cpp */

#include "fpmas.h"
#include "agent.h"

FPMAS_JSON_SET_UP(Agent);

using fpmas::api::utils::PtrWrapper;

FPMAS_DEFINE_GROUPS(GROUP_0);

int main(int argc, char** argv) {
    FPMAS_REGISTER_AGENT_TYPES(Agent)
    fpmas::init(argc, argv);
    {
        // Model initialization
        fpmas::model::Model<fpmas::synchro::GhostMode> model;
        fpmas::model::Behavior<Agent> agent_behavior(&Agent::generate_new_message);
        auto& group = model.buildGroup(GROUP_0, agent_behavior);
        for(int i = 0; i < 5; i++)
            group.add(new Agent);

        ...

        // Behavior execution
        model.scheduler().schedule(0, 1, group.jobs());
        ...

        // Runs 2 time steps of the model
        model.runtime().run(2);
    }
    fpmas::finalize();
}
```
Finally, a `DynamicFileOutput` is built so that a file is automatically created
on each process at each time step to output json data.
A `JsonOutput` is defined to dump the `LOCAL` agents of the group to the json
file. Data output is finally scheduled at the end of each time step.

```cpp
/* main.cpp */

#include "fpmas.h"
#include "agent.h"

FPMAS_JSON_SET_UP(Agent);

using fpmas::api::utils::PtrWrapper;

FPMAS_DEFINE_GROUPS(GROUP_0);

int main(int argc, char** argv) {
    FPMAS_REGISTER_AGENT_TYPES(Agent)
    fpmas::init(argc, argv);
    {
        // Model initialization
        fpmas::model::Model<fpmas::synchro::GhostMode> model;
        fpmas::model::Behavior<Agent> agent_behavior(&Agent::generate_new_message);
        auto& group = model.buildGroup(GROUP_0, agent_behavior);
        for(int i = 0; i < 2; i++)
            group.add(new Agent);

        // Opens a distinct file on each process
        fpmas::io::DynamicFileOutput file(
                "agent.%r.%t.json",
                model.getMpiCommunicator(),
                model.runtime()
                );
        // JsonOutput definition
        fpmas::io::JsonOutput<std::vector<PtrWrapper<fpmas::api::model::Agent>>> output(
                // dynamic output stream
                file,
                // Lambda function based Watcher: fetches LOCAL agents in the
                // group
                [&group] () {
                    // Utility functions to easily cast
                    // std::vector<fpmas::api::model::Agent*> to
                    // std::vector<PtrWrapper<fpmas::api::model::Agent>> to enable
                    // nlohmann json serialization
                    return fpmas::utils::ptr_wrapper_cast<fpmas::api::model::Agent>(
                            group.localAgents()
                            );
                },
                true // Automatically indents JSON output
                );

        // Behavior execution
        model.scheduler().schedule(0, 1, group.jobs());
        // Json output
        model.scheduler().schedule(0.1, 1, output.job());

        // Runs 2 time steps of the model
        model.runtime().run(2);
    }
    fpmas::finalize();
}
```
Output:
<table>
<tr><th>Time step</th><th>Process 0</th><th>Process 1</th></tr>
<tr>
    <td rowspan="2">0</td>
    <td>agent.0.0.json</td>
    <td>agent.1.0.json</td>
</tr>
<tr><td><pre><code>[
    {
        "agent": {
            "count": 1,
            "messages": [
                "-932"
            ]
        },
        "gids": [
            0
        ],
        "type": 0
    },
    {
        "agent": {
            "count": 1,
            "messages": [
                "-327"
            ]
        },
        "gids": [
            0
        ],
        "type": 0
    }
]</code></pre></td>
<td><pre><code>[
    {
        "agent": {
            "count": 1,
            "messages": [
                "827"
            ]
        },
        "gids": [
            0
        ],
        "type": 0
    },
    {
        "agent": {
            "count": 1,
            "messages": [
                "-798"
            ]
        },
        "gids": [
            0
        ],
        "type": 0
    }
]</code></pre></td>
</tr>
<tr>
<tr>
    <td rowspan="2">1</td>
    <td>agent.0.1.json</td>
    <td>agent.1.1.json</td>
</tr>
<tr>
<td><pre><code>[
    {
        "agent": {
            "count": 2,
            "messages": [
                "-932",
                "-862"
            ]
        },
        "gids": [
            0
        ],
        "type": 0
    },
    {
        "agent": {
            "count": 2,
            "messages": [
                "-327",
                "655"
            ]
        },
        "gids": [
            0
        ],
        "type": 0
    }
]</code></pre></td>
<td><pre><code>[
    {
        "agent": {
            "count": 2,
            "messages": [
                "827",
                "-710"
            ]
        },
        "gids": [
            0
        ],
        "type": 0
    },
    {
        "agent": {
            "count": 2,
            "messages": [
                "-798",
                "-752"
            ]
        },
        "gids": [
            0
        ],
        "type": 0
    }
]</code></pre></td>
</tr>
</table>

#### :memo: Notes
The `gids` and `type` fields are automatically generated and used by FPMAS
internally. The `gids` represent the ids of groups to which the agent belongs,
and the `type` field is a unique integer representing the polymorphic agent
type (in out case, `Agent`, but several agent types might exist in each agent
group).

Other predefined agent bases, such as `SpatialAgentBase` or `GridAgentBase`
(see [[Spatial Model]]) might introduce new fields to describe agent locations
for example.

# Custom Agent Output

The previous JSON are generated from the **required** serialization rules
(see [[Agent Serialization]]) used by FPMAS to ensure data continuity and
exchanges between processes. But distinct serialization rules might be used for
concrete model outputs, that might have different requirements (FPMAS
serialization rules must be minimalistic and efficient, while model output
might be more complete and readable).

The previous `agent.h` and `agent.cpp` files are used for this tutorial.
An `agent_view.h` file is added, currently with the following content:
```cpp
/* agent_view.h */
#include "agent.h"

FPMAS_DEFINE_LAYERS(AGENT_CONTACT)

...
```

In `main.cpp`, a graph generation algorithm is now used to generate links
between agents:
```cpp
#include "fpmas.h"
#include "agent_view.h"

FPMAS_JSON_SET_UP(Agent);

using fpmas::api::utils::PtrWrapper;

FPMAS_DEFINE_GROUPS(GROUP_0);

int main(int argc, char** argv) {
    FPMAS_REGISTER_AGENT_TYPES(Agent)
    fpmas::init(argc, argv);
    {
        // Model definition
        fpmas::model::Model<fpmas::synchro::GhostMode> model;
        fpmas::model::Behavior<Agent> agent_behavior(&Agent::generate_new_message);
        auto& group = model.buildGroup(GROUP_0, agent_behavior);

        // Random graph generation
        fpmas::random::PoissonDistribution<std::size_t> edge_dist(3);
        fpmas::model::DistributedUniformGraphBuilder graph_builder(edge_dist);
        fpmas::model::DistributedAgentNodeBuilder agent_node_builder(
                group, // Group to which agents should be added
                2*model.getMpiCommunicator().getSize(), // Total agent count
                [] () {return new Agent;}, // Agent allocator
                model.getMpiCommunicator() // MPI communicator
                );
        graph_builder.build(agent_node_builder, AGENT_CONTACT, model.graph());

        ...

        // Behavior execution
        model.scheduler().schedule(0, 1, group.jobs());

        ...

        // Runs 2 time steps of the model
        model.runtime().run(2);
    }
    fpmas::finalize();
}
```

In `agent_view.h`, an `AgentView` class is defined as follows. Since this class
will be used instead of `Agent` to perform data output, a custom
[`nlohmann::json` serialization
rule](https://github.com/nlohmann/json#arbitrary-types-conversions) is defined.
Since the serializer is only used for data output, there is no need to define a
`from_json` method, `to_json` is enough.

```cpp
/* agent_view.h */

#include "agent.h"

FPMAS_DEFINE_LAYERS(AGENT_CONTACT);

struct AgentView {
    // Agent id
    DistributedId id;

    // Agent type name
    std::string type_name;

    // Regular Agent data fields
    int count;
    std::vector<std::string> messages;

    // Outgoing neighbors of the Agent on the AGENT_CONTACT layer
    std::vector<DistributedId> contacts;

    AgentView(const Agent* agent);
};

namespace nlohmann {
    template<>
        struct adl_serializer<AgentView> {
            // Only the to_json method is required
            static void to_json(json& j, const AgentView& agent_view);
        };
}
```
Relatively arbitrary data fields have been added to the `AgentView`, that are
not required for FPMAS internal data exchanges but that might be useful for
data output.

```cpp
/* agent_view.cpp */

#include "agent_view.h"

AgentView::AgentView(const Agent* agent) :
    id(agent->node()->getId()),
    type_name(typeid(Agent).name()),
    count(agent->getCount()),
    messages(agent->getMessages()) {
        for(auto agent : agent->outNeighbors<Agent>(AGENT_CONTACT))
            contacts.push_back(agent->node()->getId());
    }

namespace nlohmann {
    void adl_serializer<AgentView>::to_json(json &j, const AgentView &agent_view) {
        j["id"] = agent_view.id;
        j["type"] = agent_view.type_name;
        j["count"] = agent_view.count;
        j["messages"] = agent_view.messages;
        j["contacts"] = agent_view.contacts;
    }
}
```

The new `AgentView` type can now be used instead of `PtrWrapper<Agent>` in the
`JsonOutput` definition:
```cpp
/* main.cpp */

#include "fpmas.h"
#include "agent_view.h"

FPMAS_JSON_SET_UP(Agent);

using fpmas::api::utils::PtrWrapper;

FPMAS_DEFINE_GROUPS(GROUP_0);

int main(int argc, char** argv) {
    FPMAS_REGISTER_AGENT_TYPES(Agent)
    fpmas::init(argc, argv);
    {
        // Model definition
        fpmas::model::Model<fpmas::synchro::GhostMode> model;
        fpmas::model::Behavior<Agent> agent_behavior(&Agent::generate_new_message);
        auto& group = model.buildGroup(GROUP_0, agent_behavior);

        // Random graph generation
        fpmas::random::PoissonDistribution<std::size_t> edge_dist(3);
        fpmas::model::DistributedUniformGraphBuilder graph_builder(edge_dist);
        fpmas::model::DistributedAgentNodeBuilder agent_node_builder(
                group, // Group to which agents should be added
                2*model.getMpiCommunicator().getSize(), // Total agent count
                [] () {return new Agent;}, // Agent allocator
                model.getMpiCommunicator() // MPI communicator
                );
        graph_builder.build(agent_node_builder, AGENT_CONTACT, model.graph());

        // Opens a distinct file on each process
        fpmas::io::DynamicFileOutput file(
                "agent.%r.%t.json",
                model.getMpiCommunicator(),
                model.runtime()
                );
        // JsonOutput definition
        fpmas::io::JsonOutput<std::vector<AgentView>> output(
                // dynamic output stream
                file,
                // Lambda function based Watcher: fetches LOCAL agents in the
                // group
                [&group] () {
                std::vector<AgentView> vec;
                for(auto agent : fpmas::utils::ptr_wrapper_cast<Agent>(group.localAgents()))
                    vec.emplace_back(agent);
                return vec;
                },
                true // Automatically indents JSON output
                );

        // Behavior execution
        model.scheduler().schedule(0, 1, group.jobs());
        // Json output
        model.scheduler().schedule(0.1, 1, output.job());

        // Runs 2 time steps of the model
        model.runtime().run(2);
    }
    fpmas::finalize();
}
```

Output on 2 processes:
<table>
<tr><th>Time step</th><th>Process 0</th><th>Process 1</th></tr>
<tr>
    <td rowspan="2">0</td>
    <td>agent.0.0.json</td>
    <td>agent.1.0.json</td>
</tr>
<tr><td><pre><code>[
    {
        "contacts": [
            [
                1,
                0
            ]
        ],
        "count": 1,
        "id": [
            0,
            0
        ],
        "messages": [
            "-932"
        ],
        "type": "5Agent"
    },
    {
        "contacts": [
            [
                1,
                0
            ]
        ],
        "count": 1,
        "id": [
            0,
            1
        ],
        "messages": [
            "-327"
        ],
        "type": "5Agent"
    }
]</code></pre></td>
<td><pre><code>[
    {
        "contacts": [
            [
                0,
                0
            ],
            [
                0,
                1
            ]
        ],
        "count": 1,
        "id": [
            1,
            0
        ],
        "messages": [
            "827"
        ],
        "type": "5Agent"
    },
    {
        "contacts": [],
        "count": 1,
        "id": [
            1,
            1
        ],
        "messages": [
            "-798"
        ],
        "type": "5Agent"
    }
]</code></pre></td>
</tr>
<tr>
<tr>
    <td rowspan="2">1</td>
    <td>agent.0.1.json</td>
    <td>agent.1.1.json</td>
</tr>
<tr>
<td><pre><code>[
    {
        "contacts": [
            [
                1,
                0
            ]
        ],
        "count": 2,
        "id": [
            0,
            0
        ],
        "messages": [
            "-932",
            "-862"
        ],
        "type": "5Agent"
    },
    {
        "contacts": [
            [
                1,
                0
            ]
        ],
        "count": 2,
        "id": [
            0,
            1
        ],
        "messages": [
            "-327",
            "655"
        ],
        "type": "5Agent"
    }
]</code></pre></td>
<td><pre><code>[
    {
        "contacts": [
            [
                0,
                0
            ],
            [
                0,
                1
            ]
        ],
        "count": 2,
        "id": [
            1,
            0
        ],
        "messages": [
            "827",
            "-710"
        ],
        "type": "5Agent"
    },
    {
        "contacts": [],
        "count": 2,
        "id": [
            1,
            1
        ],
        "messages": [
            "-798",
            "-752"
        ],
        "type": "5Agent"
    }
]</code></pre></td>
</tr>
</table>
