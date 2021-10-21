# Agent Group

Agents in FPMAS can be organized in
[AgentGroups](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1AgentGroup.html).
An `AgentGroup` is defined at the global model scale, independently of the
distribution: all processes know all the `AgentGroups` of the model. However,
the purpose of the structure is that local `AgentGroups` will be populated
differently at the scale of each process, according to the underlying graph
distribution.

Each `AgentGroup` in FPMAS is associated to a specific `Behavior` that will be
applied to all `Agents` is the group. Each agent can belong to several groups,
so multiple behaviors can be associated to each `Agent`, and a group can
contain several types of `Agent` that share a common behavior. The execution of
each `AgentGroup` is then scheduled in discrete time steps, what allows to
build complex and flexible execution schemes.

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

# Agent Definition

Then, in `agents.h`, we define two types agents, `Agent1` and `Agent2`, without
any data fields so `FPMAS_DEFAULT_JSON()` can be used (see [[Agent
Serialization]] for more information):
```cpp
/* agents.h */

#include "fpmas/model/model.h"
#include "fpmas/model/serializer.h"

...

class Agent1 : public fpmas::model::AgentBase<Agent1> {
	...
};
FPMAS_DEFAULT_JSON(Agent1);

class Agent2 : public fpmas::model::AgentBase<Agent2> {
	...
};
FPMAS_DEFAULT_JSON(Agent2);
```

We can finally register them in `main.cpp` and initialize a
[Model](https://fpmas.github.io/FPMAS/namespacefpmas_1_1model.html#a6f691ab6900c77e70e7d314150090801):
```cpp
#include "fpmas.h"
#include "agents.h"

using fpmas::synchro::HardSyncMode;
using fpmas::model::Model;

FPMAS_JSON_SET_UP(Agent1, Agent2);

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(Agent1, Agent2);
	fpmas::init(argc, argv);
	{
		Model<HardSyncMode> model;

	}
	fpmas::finalize();
}
```

# Defining Behaviors

Let's consider two behaviors: `behavior_0` and `behavior_1`, that are assigned
to `Agent1` and `Agent2` as follows:

Agent Type | Behaviors
-----------|---------
Agent1     | behavior_0(), behavior_1()
Agent2     | behavior_1()

A `Behavior` can then be associated to a custom `Agent` method as follow:
```cpp
Behavior<AgentType> behavior {&AgentType::custom_method};
```

Since the `behavior_0()` is only defined for `Agent1`, we can simply define it
as follows:
```cpp
/* agents.h */

#include "fpmas/model/model.h"
#include "fpmas/model/serializer.h"

...

class Agent1 : public fpmas::model::AgentBase<Agent1> {
	public:
		void behavior_0();

		...
};
FPMAS_DEFAULT_JSON(Agent1);

...
```

```cpp
/* agents.cpp */

#include "agents.h"

void Agent1::behavior_0() {
	std::cout << "[Agent1] Agent "
		<< FPMAS_C_STR(this->node()->getId())
		<< " executes behavior_0()" << std::endl;
}

...
```

The associated `Behavior` can the be instanciated as follows:
```cpp
fpmas::model::Behavior<Agent1> behavior_0 {&Agent1::behavior_0};
```

The problem is more complicated for the `behavior_1()` behavior. Since the
corresponding `Behavior` must be executable on both `Agent1` and `Agent2`
types, what `AgentType` should be used in the `Behavior<AgentType> behavior
{&AgentType::custom_method}` definition?

The solution is based on [C++ abstract
classes](https://en.cppreference.com/w/cpp/language/abstract_class) and
multiple
[inheritance](https://en.cppreference.com/w/cpp/language/derived_class).

Indeed, let's define an `AgentBehavior1` _interface_ in `agents.h`, from which
both `Agent1` and `Agent2` will inherit:
```cpp
/* agents.h */

#include "fpmas/model/model.h"
#include "fpmas/model/serializer.h"

class AgentBehavior1 {
	public:
		virtual void behavior_1() = 0;
};

class Agent1 : public fpmas::model::AgentBase<Agent1>, public AgentBehavior1 {
	public:
		void behavior_0();

		void behavior_1() override;
};
FPMAS_DEFAULT_JSON(Agent1);

class Agent2 : public fpmas::model::AgentBase<Agent2>, public AgentBehavior1 {
	public:
		void behavior_1() override;
};
FPMAS_DEFAULT_JSON(Agent2);
```
And consider the following implementations:

```cpp
/* agents.cpp */

#include "agents.h"

...

void Agent1::behavior_0() {
	std::cout << "[Agent1] Agent "
		<< FPMAS_C_STR(this->node()->getId())
		<< " executes behavior_0()" << std::endl;
}

void Agent1::behavior_1() {
	std::cout << "[Agent1] Agent "
		<< FPMAS_C_STR(this->node()->getId())
		<< " executes behavior_1()" << std::endl;
}

void Agent2::behavior_1() {
	std::cout << "[Agent2] Agent "
		<< FPMAS_C_STR(this->node()->getId())
		<< " executes behavior_1()" << std::endl;
}
```
It is now possible to define a `Behavior` associated to the `behavior_1()` method:
```cpp
fpmas::model::Behavior<AgentBehavior1> behavior_1 {&AgentBehavior1::behavior_1}
```
The `behavior_1` can be executed on `Agent1` and `Agent2` agents, since they
are both convertible to `AgentBehavior1`, even if `Agent1::behavior_1()` and
`Agent2::behavior_1()` implementations are distinct.

On the other hand, `behavior_0` can only be applied to `Agents` of type
`Agent1`: applying it to an other type will produce **unexpected behaviors**
(typically, a segmentation fault).

# Creating Groups

First, let's create two
[AgentGroups](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1AgentGroup.html):
```cpp
#include "fpmas.h"
#include "agents.h"

using fpmas::synchro::HardSyncMode;

using fpmas::model::AgentGroup;
using fpmas::model::Behavior;
using fpmas::model::Model;

FPMAS_JSON_SET_UP(Agent1, Agent2);
FPMAS_DEFINE_GROUPS(G0, G1);

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(Agent1, Agent2);
	fpmas::init(argc, argv);
	{
		Model<HardSyncMode> model;

		Behavior<AgentBehavior1> behavior_1 {&AgentBehavior1::behavior_1};
		Behavior<Agent1> behavior_0 {&Agent1::behavior_0};

		AgentGroup& group_0 = model.buildGroup(G0, behavior_0);
		AgentGroup& group_1 = model.buildGroup(G1, behavior_1);

		...
	}
	fpmas::finalize();
}
```

Each group is associated to a specific `Behavior`, that will be applied to each
`Agent` contained in each group. In consequence, type of `Agents` that can be
inserted in each group depends on the `Behavior` to which it is associated.

#### :memo: Notes
- the
[FPMAS_DEFINE_GROUPS()](https://fpmas.github.io/FPMAS/macros_8h.html#a0f51f358990224f4edba2a7290118cbf)
macro can be used to easily generate unique `GroupIds`.
- Groups are created on **all** processes.

# Building agents

`Agents` can then be inserted into each group. At this point, it is important
to understand which agent will be inserted on each process. The following code
adds agents to `group_0` and `group_1` **on each process**:
```cpp
...

void print_agents(const AgentGroup& group);

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(Agent1, Agent2);
	fpmas::init(argc, argv);
	{
		Model<HardSyncMode> model;

		Behavior<AgentBehavior1> behavior_1 {&AgentBehavior1::behavior_1};
		Behavior<Agent1> behavior_0 {&Agent1::behavior_0};

		AgentGroup& group_0 = model.buildGroup(G0, behavior_0);
		AgentGroup& group_1 = model.buildGroup(G1, behavior_1);

		Agent1* shared_agent_1 = new Agent1;
		// Adds two Agent1 to group_0 on each process
		group_0.add(shared_agent_1); // Belongs to group 0 and 1
		group_0.add(new Agent1); // Belongs only to group 0

		// Adds an Agent1 and an Agent2 to group_1 on each process
		group_1.add(shared_agent_1); // Belongs to group 0 and 1
		group_1.add(new Agent2); // Belongs only to group 1

		print_agents(group_0);
		print_agents(group_1);
	}
	fpmas::finalize();
}
```

#### :memo: Notes
- see the [complete
example](https://github.com/FPMAS/fpmas-examples/tree/master/agent-model/agent-group) for `print_agents` implementation details
- Agents must **always** be allocated using a **new statement**.

# Example output
Example output on 4 processes (using `mpiexec -n 4 ./fpmas-agent-group`):
```
Group 0 agents on process 0:
- ID: [0:0], Type: 6Agent1
- ID: [0:1], Type: 6Agent1
Group 0 agents on process 1:
- ID: [1:0], Type: 6Agent1
- ID: [1:1], Type: 6Agent1
Group 0 agents on process 2:
- ID: [2:0], Type: 6Agent1
- ID: [2:1], Type: 6Agent1
Group 0 agents on process 3:
- ID: [3:0], Type: 6Agent1
- ID: [3:1], Type: 6Agent1

Group 1 agents on process 0:
- ID: [0:0], Type: 6Agent1
- ID: [0:2], Type: 6Agent2
Group 1 agents on process 1:
- ID: [1:0], Type: 6Agent1
- ID: [1:2], Type: 6Agent2
Group 1 agents on process 2:
- ID: [2:0], Type: 6Agent1
- ID: [2:2], Type: 6Agent2
Group 1 agents on process 3:
- ID: [3:0], Type: 6Agent1
- ID: [3:2], Type: 6Agent2

```

#### :memo: Note
- `6Agent1` and `6Agent2` are type names automatically generated by the C++
  compiler

Since 4 processes was used, 8 agents were added in total in each group. Notice
that `Agents` `[0:0]`, `[1:0]`, `[2:0]` and `[3:0]` belong to `Group 0` **and**
`Group 1`.

Such agent initialization scheme is just for demonstration purpose, since in
practice FPMAS models are supposed to be independent of the number of
processes. However, this shows that the initialization of the model might be
distributed.

# Next Step

The main interest of `AgentGroups` is to build complex agents execution schemes.
See the [[Agent Scheduling And Runtime]] guide to learn how.
