# Agent Model: Get Started

This section describes a minimalist project implementation that will allow you
to run and distribute a model with a single agent type, without any relations
among agents.

The example assumes that a project has already been set up as specified in
[[Get Started]].

The complete example corresponding to this page is available in the
[fpmas-examples](https://github.com/FPMAS/fpmas-examples/tree/master/agent-model/agent-get-started)
repository.

## Agent definition

For demonstration purpose, we will define an `Agent` in `include/agents.h`.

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

### Explanations

Each user-defined `Agent` type must extend the
[AgentBase](https://fpmas.github.io/FPMAS/classfpmas_1_1model_1_1AgentBase.html)
class, that implements the [Agent
API](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1Agent.html).

Moreover, the
[AgentBase](https://fpmas.github.io/FPMAS/classfpmas_1_1model_1_1AgentBase.html)
class template takes as argument the **currently defined agent class name**.

This leads us to the following definition :
```cpp
class Agent : public fpmas::model::AgentBase<Agent> {
}
```

The next step is to define some `behavior` for our `Agent`. A `behavior` in
FPMAS can be **any member method** defined for the current `Agent` type,
without any restriction. As demonstrated in further examples, behaviors are
even free to modify the current `Agent` data.
```cpp
class Agent : public fpmas::model::AgentBase<Agent> {
	public:
		void behavior();
}
```

The concrete implementation of the `behavior()` method is performed later in
the `src/agents.cpp` file.

Finally, FPMAS uses JSON to transmit `Agents` accross processes, so we must
define serialization rules for our custom `Agents`. Because our Agents are
trivial (more precisely, because they are _default constructible_ without any
data member) we can use the
[FPMAS_DEFAULT_JSON()](https://fpmas.github.io/FPMAS/serializer_8h.html#a2540dd16aee93cd7779411153980ffb9)
macro to automatically define the required structures.
```cpp
FPMAS_DEFAULT_JSON(Agent)
```
The definition of more complex serialization rules will be presented in the
next [[Agent Serialization]] tutorial.

## Agent implementation

We can now implement our `Agent` behavior in `src/agents.cpp` :
```cpp
/* src/agents.cpp */
#include "agents.h"

void Agent1::behavior() {
	std::cout 
		<< "[Step " << this->model()->runtime().currentDate() << "] Agent " << this->node()->getId()
		<< " acts from proc " << this->model()->graph().getMpiCommunicator().getRank()
		<< std::endl;
}
```

For the purpose of this example, agents only output messages to `std::cout`.
The complete set of internal methods that can be used within the Agent
implementation can be found in the [Agent API
reference](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1Agent.html).

## Model set up
### Agent registering

In order to use our custom `Agent` type, we need to register it in the
`main.cpp` file, using the
[FPMAS_REGISTER_AGENT_TYPES()](https://fpmas.github.io/FPMAS/serializer_8h.html#aa1f4073e73128e2a9af8cc819f677b89)
and
[FPMAS_JSON_SET_UP()](https://fpmas.github.io/FPMAS/serializer_8h.html#a4722b5fd6cdf04855fb40935583a8dcf)
macros as follows :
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

### Model definition

Finally, a
[Model](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1Model.html)
and execution rules are defined to execute `Agents`.

```cpp
#include "fpmas.h"
#include "agents.h"

FPMAS_JSON_SET_UP(Agent)

using fpmas::model::Model;
using fpmas::model::AgentGroup;
using fpmas::synchro::HardSyncMode;
using fpmas::model::Behavior;

FPMAS_DEFINE_GROUPS(GROUP);

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(Agent);

	fpmas::init(argc, argv);
	{
		// Instantiates a DefaultModel
		Model<HardSyncMode> model;

		// Agent Behavior
		Behavior<Agent> behavior {&Agent::behavior};
		// Build a new agent group associated to behavior
		AgentGroup& agent_group = model.buildGroup(GROUP, behavior);

		// Adds two Agents to the group
		agent_group.add(new Agent);
		agent_group.add(new Agent);

		// Schedules the group to be executed at each iteration
		model.scheduler().schedule(0, 1, agent_group.job());

		// Runs 4 iterations of the model
		model.runtime().run(4);
	}
	fpmas::finalize();
}
```

#### Explanations
```cpp
FPMAS_DEFINE_GROUPS(GROUP);
```

The
[FPMAS_DEFINE_GROUPS()](https://fpmas.github.io/FPMAS/macros_8h.html#a0f51f358990224f4edba2a7290118cbf)
macro allows to easily define unique identifiers for each group in the
simulation.

```cpp
int main(int argc, char** argv) {
	fpmas::init(argc, argv);
	{
		Model<HardSyncMode> model;
	}
	fpmas::finalize();
}
```

Then, we need to instantiate a `Model`. For the purpose of this
example, `HardSyncMode` is used, but this has no influence in the current
example and will be discussed in detail in an other tutorial. Also notice that
our model relative code is wrapped into an internal _block_. This allows
the `model` to be destroyed before `fpmas::finalize()` is called.

```cpp
Behavior<Agent> behavior {&Agent::behavior};
```
This statement declares a
[Behavior](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1Behavior.html)
instance, that will call the `Agent::behavior` method on any `agent` on which the
`behavior` is executed.

```cpp
AgentGroup& agent_group = model.buildGroup(GROUP, behavior);

agent_group.add(new Agent);
agent_group.add(new Agent);
```

An `AgentGroup` is created and bound to the previous `behavior`. Details about
`AgentGroups` will be discussed in an other tutorial. For now, just consider it
as a distributed set of `Agents` on which a `Behavior` will be executed at each
time step.  Two `Agents` are added to this group.  Notice that this code **will
be executed from all the processes**. In consequence, 2 agents will be added
**on each process**.

```cpp
model.scheduler().schedule(0, 1, agent_group.job());
```
The
[Scheduler](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1scheduler_1_1Scheduler.html)
is used to schedule the execution of agents in the group at each iteration,
starting at iteration 0.

```cpp
model.runtime().run(4);
```
Finally, the
[Runtime](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1runtime_1_1Runtime.html)
can be used to run 4 iterations of our model simulation.

#### Output
Build the project, and run it using :
```
mpiexec -n 2 ./fpmas-get-started
```

A possible output for two processes might look like this :
```
[Step 0] Agent [0:0] acts from proc 0
[Step 0] Agent [0:1] acts from proc 0
[Step 0] Agent [1:0] acts from proc 1
[Step 0] Agent [1:1] acts from proc 1
[Step 1] Agent [1:1] acts from proc 1
[Step 1] Agent [1:0] acts from proc 1
[Step 1] Agent [0:0] acts from proc 0
[Step 1] Agent [0:1] acts from proc 0
[Step 2] Agent [1:0] acts from proc 1
[Step 2] Agent [1:1] acts from proc 1
[Step 2] Agent [0:0] acts from proc 0
[Step 2] Agent [0:1] acts from proc 0
[Step 3] Agent [1:0] acts from proc 1
[Step 3] Agent [1:1] acts from proc 1
[Step 3] Agent [0:1] acts from proc 0
[Step 3] Agent [0:0] acts from proc 0
```

Or, splitting outputs by proc :

| Proc 0                                          | Proc 1                                          |
|-------------------------------------------------|-------------------------------------------------|
| `[Step 0] Agent [0:0] acts from proc 0` | `[Step 0] Agent [1:0] acts from proc 1` |
| `[Step 0] Agent [0:1] acts from proc 0` | `[Step 0] Agent [1:1] acts from proc 1` |
| `[Step 1] Agent [0:1] acts from proc 0` | `[Step 1] Agent [1:1] acts from proc 1` |
| `[Step 1] Agent [0:0] acts from proc 0` | `[Step 1] Agent [1:0] acts from proc 1` |
| `[Step 2] Agent [0:0] acts from proc 0` | `[Step 2] Agent [1:0] acts from proc 1` |
| `[Step 2] Agent [0:1] acts from proc 0` | `[Step 2] Agent [1:1] acts from proc 1` |
| `[Step 3] Agent [0:0] acts from proc 0` | `[Step 3] Agent [1:0] acts from proc 1` |
| `[Step 3] Agent [0:1] acts from proc 0` | `[Step 3] Agent [1:1] acts from proc 1` |

# Next step
Our trivial agents are currently limited, and a real model will generally need
more complex `Agents` with data fields and methods.

See the [[Agent Serialization]] tutorial to learn how FPMAS transmits `Agents`
across processes and how to define serialization rules for user-defined
`Agents`.
