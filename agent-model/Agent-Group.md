# Agent Group

Agents in FPMAS can be organized as
[AgentGroups](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1AgentGroup.html).
An `AgentGroup` is defined at the global model scale, independently of the
distribution : all processes know all the `AgentGroups` of the model. However,
the purpose of the structure is that `AgentGroups` will be populated
differently at the scale of each process, according to the underlying graph
distribution. The local `AgentGroup` contains `Agents` that the process is
assumed to execute, what will be detailed in the [next
section](Agent-Scheduling-And-Runtime).

Moreover, the `AgentGroup` provides an API to easily manage `Agents`, what will
be described in this section.

The complete implementation of this example is available in the
[fpmas-examples](https://github.com/FPMAS/fpmas-examples/tree/master/agent-model/agent-group)
repository.

# Project Set Up

First, let's [set up a project](Get-Started) and a `main.cpp` file:
```cpp
#include "fpmas.h"

int main(int argc, char** argv) {
	fpmas::init(argc, argv);
	{

	}
	fpmas::finalize();
}
```

Then, in `agents.h`, we define two types of trivial agents :
```cpp
/* agents.h */

#include "fpmas/model/model.h"
#include "fpmas/model/serializer.h"

class AgentBase {
	public:
		virtual void action() = 0;
};

class Agent1 : public fpmas::model::AgentBase<Agent1>, public AgentBase {
	public:
		void action() override;

		void hello();
};
FPMAS_DEFAULT_JSON(Agent1);

class Agent2 : public fpmas::model::AgentBase<Agent2>, public AgentBase {
	public:
		void action() override;
};
FPMAS_DEFAULT_JSON(Agent2);
```

```cpp
/* agents.cpp */

#include "agents.h"

void Agent1::action() {
	std::cout << "[Agent 1] Agent "
		<< FPMAS_C_STR(this->node()->getId()) << " acts."
		<< std::endl;
}

void Agent1::hello() {
	std::cout << "[Agent 1] Goodbye from Agent "
		<< FPMAS_C_STR(this->node()->getId())
		<< std::endl;
}

void Agent2::action() {
	std::cout << "[Agent 2] Agent "
		<< FPMAS_C_STR(this->node()->getId()) << " acts."
		<< std::endl;
}
```

We can finally register them in `main.cpp` and initialize a
[DefaultModel](https://fpmas.github.io/FPMAS/classfpmas_1_1model_1_1DefaultModel.html):
```cpp
#include "fpmas.h"
#include "agents.h"

using fpmas::synchro::HardSyncMode;

FPMAS_JSON_SET_UP(Agent1, Agent2);

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(Agent1, Agent2);
	fpmas::init(argc, argv);
	{
		fpmas::model::Model<HardSyncMode> model;

	}
	fpmas::finalize();
}
```

# Defining Behaviors
The first thing that we need to do is to instantiate `Behaviors` that will be
associated to each group, and executed on each `Agent` of the group.

A `Behavior` is typically associated to a custom `Agent` method as follow:
```cpp
Behavior<AgentType> behavior {&AgentType::custom_method};
```

In our example, we can define the following behaviors:
```cpp
#include "agents.h"

using fpmas::model::Behavior;

Behavior<AgentBase> action_behavior {&AgentBase::action}
Behavior<Agent1> hello_behavior {&Agent1::hello};
```

`action_behavior` can be applied to `Agent1` or `Agent2` instances since they
both implement `AgentBase`, even if `Agent1::action()` and `Agent2::action()`
are distinct. This allows to easily build complex behaviors and scheduling.

On the other hand, `hello_behavior` can only be applied to `Agents` of type
`Agent1`: applying it to other type will produce unexpected behaviors.

# Creating Groups

First, let's create two
[AgentGroups](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1AgentGroup.html):
```cpp
#include "fpmas.h"
#include "agents.h"

using fpmas::synchro::HardSyncMode;
using fpmas::model::AgentGroup;
using fpmas::model::Behavior;

FPMAS_JSON_SET_UP(Agent1, Agent2);
FPMAS_DEFINE_GROUPS(G1, G2);

Behavior<AgentBase> action_behavior {&AgentBase::action};
Behavior<Agent1> hello_behavior {&Agent1::hello};

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(Agent1, Agent2);
	fpmas::init(argc, argv);
	{
		fpmas::model::Model<HardSyncMode> model;

		AgentGroup& group_1 = model.buildGroup(G1, action_behavior);
		AgentGroup& group_2 = model.buildGroup(G2, hello_behavior);
	}
	fpmas::finalize();
}
```

Each group is associated to a specific `Behavior`, that will be applied to each
`Agent` contains in each group. In consequence, type of `Agents` that can be
inserted in each group depends on the `Behavior` to which it is associated.

> Note:
> - the
>   [FPMAS_DEFINE_GROUPS()](https://fpmas.github.io/FPMAS/macros_8h.html#a0f51f358990224f4edba2a7290118cbf)
>   macro can be used to easily generate unique GroupIds.
> - Groups are created on **all** processes.

# Building agents

`Agents` can then be inserted into each group. At this point, it is important
to understand which agent will be inserted on each process. The following code
adds agents to `group_1` and `group_2` **on each process**:
```cpp
Behavior<AgentBase> action_behavior {&AgentBase::action};
Behavior<Agent1> hello_behavior {&Agent1::hello};

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(Agent1, Agent2);
	fpmas::init(argc, argv);
	{
		fpmas::model::Model<HardSyncMode> model;

		AgentGroup& group_1 = model.buildGroup(G1, action_behavior);
		AgentGroup& group_2 = model.buildGroup(G2, hello_behavior);

		// Adds an Agent1 and an Agent2 to group_1 on each process
		group_1.add(new Agent1);
		group_1.add(new Agent2);

		// Adds two Agent1 to group_2 on each process
		group_2.add(new Agent1);
		group_2.add(new Agent1);

		print_agents(group_1);
		print_agents(group_2);
	}
	fpmas::finalize();
}
```
(see the [complete
example](https://github.com/FPMAS/fpmas-examples/tree/master/agent-model/agent-group) for `print_agents` implementation details)

> Note:
> Agents must be allocated using a **new statement**.

Example output on 4 processes (using `mpiexec -n 4 ./fpmas-agent-group`):
```
Group 0 agents on process 0:
- ID: [0:0], Type: 6Agent1
- ID: [0:1], Type: 6Agent2
Group 0 agents on process 1:
- ID: [1:0], Type: 6Agent1
- ID: [1:1], Type: 6Agent2
Group 0 agents on process 2:
- ID: [2:0], Type: 6Agent1
- ID: [2:1], Type: 6Agent2
Group 0 agents on process 3:
- ID: [3:0], Type: 6Agent1
- ID: [3:1], Type: 6Agent2

Group 1 agents on process 0:
- ID: [0:2], Type: 6Agent1
- ID: [0:3], Type: 6Agent1
Group 1 agents on process 1:
- ID: [1:2], Type: 6Agent1
- ID: [1:3], Type: 6Agent1
Group 1 agents on process 3:
- ID: [3:2], Type: 6Agent1
- ID: [3:3], Type: 6Agent1
Group 1 agents on process 2:
- ID: [2:2], Type: 6Agent1
- ID: [2:3], Type: 6Agent1
```

> Note:
> `6Agent1` and `6Agent2` are type names automatically generated by the C++
> compiler

Since 4 processes was used, 8 agents was built in total in each group. Of
course this is just for demonstration purpose, since in practice FPMAS models
are supposed to be independent of the number of processes. However, this shows
that the initialization of the model might be distributed.

# Next Step

The main interest of `AgentGroups` is to build complex agents execution schemes.
See the [[Agent Scheduling And Runtime]] guide to learn how.
