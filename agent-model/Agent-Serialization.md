# Agent Serialization
## Context

FPMAS is designed to run in **distributed** environments. This notably implies
that some processes executing a model **do not share** physical memory (we call
such processes _distant_ processes). However, distant processes can communicate
using explicit messages, thanks to the [Message Passing Interface
(MPI)](https://www.mpi-forum.org/).

One of the main design goal of FPMAS is to abstract such low-level issues for
the final user. But sometimes, when performing load-balancing or data imports
from other processes for example, user-defined `Agents` might "migrate" across
processes. So we need methods to send and receive `Agents` in MPI messages.

FPMAS solves this issue using JSON serialization, based on the [nlohmann JSON
for Modern C++ library](https://github.com/nlohmann/json). This technique
narrows down the `Agent` migration problem to simple and intuitive
serialization rules definitions.

## Code
This tutorial is based on the code resulting from the [[Get Started]] tutorial.

The complete example corresponding to this tutorial can be found in the
[fpmas-examples/agent-model/agent-serialization](https://github.com/FPMAS/fpmas-examples/tree/master/agent-model/agent-serialization)
repository.

# Set Up

Two macros must be used to allow FPMAS to transmit agents through JSON :
- [FPMAS_JSON_SET_UP()](https://fpmas.github.io/FPMAS/serializer_8h.html#a4722b5fd6cdf04855fb40935583a8dcf)
  : Must be called at the class declaration level, in a **source** (.cpp) file.
  Defines JSON classes required to enable JSON serialization.
- [FPMAS_REGISTER_AGENT_TYPES()](https://fpmas.github.io/FPMAS/serializer_8h.html#aa1f4073e73128e2a9af8cc819f677b89)
  : Must be called at runtime, before any migration occurs, so that FPMAS can
  serialize user-defined `Agent` types.

The list of user-defined `Agent` types, i.e. names of user-defined `Agent` classes,
must be provided to those two macros.

#### Example
```cpp
#include "fpmas.h"
#include "agents.h"

FPMAS_JSON_SET_UP(Agent)

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(Agent);

	fpmas::init(argc, argv);

	fpmas::finalize();
}
```

# Defining JSON serialization rules
In addition to the previous operations, it is required to define serialization
rules for each registered `Agent` type, so that FPMAS knows how to represent each
`Agent` as JSON.

## Default JSON serialization

As illustrated in the [[Get Started]] tutorial, the 
[FPMAS_DEFAULT_JSON()](https://fpmas.github.io/FPMAS/serializer_8h.html#a2540dd16aee93cd7779411153980ffb9)
macro can be used to automatically define serialization rules only for **default
constructible agents** :
```cpp
/* include/agents.h */

#include "fpmas/model/model.h"
#include "fpmas/model/serializer.h"

class Agent : public fpmas::model::AgentBase<Agent> {
	public:
		void behavior();
};

FPMAS_DEFAULT_JSON(Agent)
```

In such a case, a void JSON (`{}`) is enough to represent the Agent.

## Generic JSON serialization

The generic method used to define custom JSON serialization rules for an
user-defined `Agent` type consists in defining [nlohmann/json serialization
rules](https://github.com/nlohmann/json#basic-usage) for the type
`fpmas::api::utils::PtrWrapper<Agent>`. However FPMAS simplifies this process
allowing the user to define two static methods in the `Agent` class:
- `static void to_json(nlohmann::json& j, const Agent* agent)`
- `static Agent* from_json(const nlohmann::json& j)`

First, we will define several data fields in our former `Agent` class :
```cpp
/* include/agents.h */

...

class Agent : public fpmas::model::AgentBase<Agent> {
	private:
		int count;
		std::string message;
	public:
		Agent(int foo, std::string bar)
			: foo(foo), bar(bar) {}

		void behavior();
};
```

We can then define the JSON serialization rules :
```cpp
/* include/agents.h */

...

class Agent : public fpmas::model::AgentBase<Agent> {
	private:
		int count;
		std::string message;
	public:
		Agent(int count, std::string message)
			: count(count), message(message) {}

		static void to_json(nlohmann::json& j, const Agent* agent); 
		static Agent* from_json(const nlohmann::json& j); 

		void behavior();
};
```
(If you are working with the former [[Get Started]] example, don't forget to
remove the `FPMAS_DEFAULT_JSON(Agent)` statement)
```cpp
/* src/agents.cpp */

...

void Agent::to_json(nlohmann::json& j, const Agent* agent) {
	j["c"] = agent->count;
	j["m"] = agent->message;
}

Agent* Agent::from_json(const nlohmann::json& j) {
	return new Agent(
			j.at("c").get<int>(),
			j.at("m").get<std::string>()
			);
}
```

Don't hesitate to check the [nlohmann/json
documentation](https://github.com/nlohmann/json) to learn more about the `json`
API usage.

## :warning: About user defined serialization

It is the responsability of the user to properly define serialization rules to
ensure a consistent management of `Agents` data fields. However, once done,
FPMAS can guarantee a consistent and automatic distribution of the model,
without any inconsistency along execution even if `Agent::behavior()` modifies
data (including other `Agents` data! see the [[Agent Interactions]] tutorial).

Serialization is hence a powerful feature that allows a highly abstracted
distribution of Multi-Agent System models.

# Demonstration

The JSON serialization process is assumed to be automatically and implicitely
called by FPMAS when `Agent` migrations are required or when data must be imported
from a process to an other.
But for demonstration purpose, we will perform a migration of an `Agent`
initialized on **proc 0** to **proc 1**. This example illustrates how agent data is
preserved across processes.

## main.cpp

```cpp
/* src/main.cpp */

#include "fpmas.h"
#include "agents.h"

FPMAS_JSON_SET_UP(Agent)

using fpmas::api::communication::MpiCommunicator;
using fpmas::model::Model;
using fpmas::synchro::HardSyncMode;
using fpmas::model::AgentGroup;
using fpmas::model::Behavior;

FPMAS_DEFINE_GROUPS(GROUP);

/*
 * Utility function used to print agents of the group using json serialization.
 */
void print_agents(const AgentGroup& group, int rank) {
	// Initializes an empty json array
	nlohmann::json json_agents = nlohmann::json::array();
	// Pushes (and serizalizes) agents into the json array
	for(auto agent : group.agents())
		json_agents.push_back(agent->node()->data());
	// Prints
	std::cout << "[Proc " << rank << "] Agents :" << std::endl;
	std::cout << json_agents.dump(4) << std::endl;
}

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(Agent);

	fpmas::init(argc, argv);
	{
		// Instantiates a DefaultModel
		Model<HardSyncMode> model;
		MpiCommunicator& comm = model.getMpiCommunicator();

		// Agent Behavior
		Behavior<Agent> behavior {&Agent::behavior};
		// Build a new agent group
		AgentGroup& agent_group = model.buildGroup(GROUP, behavior);

		// Initializes 3 agents on proc 0
		FPMAS_ON_PROC(comm, 0) {
			agent_group.add(new Agent1(0, "message_1"));
			agent_group.add(new Agent1(1, "message_2"));
		}

		// Print initial agent distribution
		print_agents(agent_group, comm.getRank());

		// Initializes a new partition map
		fpmas::api::load_balancing::PartitionMap map;

		FPMAS_ON_PROC(comm, 0) {
			// On proc 0, assigns the first agent of the group to process 1
			map[agent_group.localAgents()[0]->node()->getId()] = 1;

			// The other agent is implicitly left on the current process
		}

		// Distributes agent nodes.
		// According to the map above, the first agent on process 0 is sent to
		// process 1
		std::cout << "[Proc " << comm.getRank() << "] Distributing agents..." << std::endl;
		model.graph().distribute(map);

		// Prints final distribution
		print_agents(agent_group, comm.getRank());
	}
	fpmas::finalize();
}
```

## :memo: Notes
- The usage of JSON to print `Agents` is a great illustration of the interest of
JSON : interoperability. JSON files could be used as an input for other
programs, or even in web apps to display or analyze data.

- The manual partitioning performed here is just for demonstration purpose: FPMAS
can automatically perform efficient and dynamic load balancing.

## Possible output
```
mpiexec -n 2 ./fpmas-agent-serialization
```

<table>
<thead><tr><th>Proc 0</th><th>Proc 1</th></tr></thead>
<tbody>
<tr><td>
<samp>[Proc 0] Agents :
<pre lang=json>
[
    {
        "agent": {
            "c": 0,
            "m": "message_1"
        },
        "gids": [
            0
        ],
        "type": 0
    },
    {
        "agent": {
            "c": 1,
            "m": "message_2"
        },
        "gids": [
            0
        ],
        "type": 0
    }
]
</pre>
</samp>
</td>
<td>
<samp>[Proc 1] Agents :
<pre lang=json>[]</pre>
</samp>
</td>
</tr>
<tr><td>
<samp>[Proc 0] Distributing agents...</samp>
</td><td>
<samp>[Proc 1] Distributing agents...</samp>
</td></tr>
<tr>
<td>
<samp>[Proc 0] Agents :
<pre lang=json>
[

    {
        "agent": {
            "c": 1,
            "m": "message_2"
        },
        "gids": [
            0
        ],
        "type": 0
    }
]
</pre>
</samp>
</td>
<td>
<samp>[Proc 1] Agents :
<pre lang=json>
[
    {
        "agent": {
            "c": 0,
            "m": "message_1"
        },
        "gids": [
            0
        ],
        "type": 0
    }
]
</pre>
</samp>
</td>
</tr>
</tbody>
</table>

# Next Step

For more detailed explanations about how to build and use `AgentGroups`, see
the corresponding [wiki page](Agent-Group). In this tutorial, it will be
presented how to define several `Agent` types associated to several behaviors.

# Advanced

## Light JSON serialization

When exporting graph edges, FPMAS needs to transmit _representations_ of target
and source nodes to ensure data continuity. However, there is no need to
transmit **all** agent data in this process, since this is the purpose of the
data synchronization. FPMAS uses special JSON serialization rules to optimize
data transmission in this case. However, FPMAS requires the custom `Agent` type
to be **default constructible** to automatically enable this feature. If this
is not the case, FPMAS might produce such a warning message:
> W 2776248 [0] light_serializer : Type Agent does not define a default constructor or a light_serializer specialization. This might be uneficient.

This can be easily solved in several ways:
1. Defining a public default constructor:
```cpp
/* include/agents.h */

...

class Agent : public fpmas::model::AgentBase<Agent> {
	private:
		int count;
		std::string message;
	public:
		Agent() {}
		...
};
```
Even if `count` and `message` are not initialized with the default constructor,
this is not a problem since FPMAS ensures that data of `Agent` built from the
`light_serializer` will never be used directly (a data synchronization, where
`Agent` data will effectively be serialized, will always be performed to access
`Agent` data).

2. Without defining a default constructor, explicitly specializing the
   `light_serializer` template:
```cpp
/* include/agents.h */
...

namespace fpmas { namespace io { namespace json {
	template<>
		struct light_serializer<fpmas::api::utils::PtrWrapper<Agent>> {
			static void to_json(light_json&, const fpmas::api::utils::PtrWrapper<Agent>&);
			static void from_json(const light_json&, fpmas::api::utils::PtrWrapper<Agent>&);
		};
}}}
```
```cpp
/* src/agents.cpp */
...

namespace fpmas { namespace io { namespace json {
	void light_serializer<fpmas::api::utils::PtrWrapper<Agent>>::to_json(
		light_json&, const fpmas::api::utils::PtrWrapper<Agent>&) {
			// Do nothing (void json)
		}
	void light_serializer<fpmas::api::utils::PtrWrapper<Agent>>::from_json(
		const light_json&, fpmas::api::utils::PtrWrapper<Agent>& ptr) {
			// Default Agent initialization from a void json
			ptr = {new Agent(0, "")};
		}
}}}
```

3. If none of the method above is provided, the regular `Agent` serialization
   rules are used, even if it might produce useless data serialization.
