# Get Started

This tutorial contains instructions about how to set up a basic and minimalist
FPMAS Multi-Agent model.

The complete source code described in this tutorial is available at
https://github.com/FPMAS/fpmas-examples/tree/master/get-started .

## Project set up
### CMake set up

First, create a project directory. We will use `fpmas-get-started` is this
tutorial.

Then, initiates an `fpmas-get-started/CMakeLists.txt` file :
```cmake
cmake_minimum_required(VERSION 3.10)

project(fpmas-get-started)

find_package(MPI REQUIRED)
```

Also create `fpmas-get-started/include` and `fpmas-get-started/src`
directories.

### Project initialization

Create an `src/main.cpp` file :
```cpp
#include "fpmas.h"

int main(int argc, char** argv) {
	fpmas::init(argc, argv);

	fpmas::finalize();
}
```
then define an executable in `CMakeLists.txt` and link it to the required
libraries :
```cmake
cmake_minimum_required(VERSION 3.10)

project(fpmas-get-started)

add_executable(fpmas-get-started src/main.cpp)

target_link_libraries(fpmas-get-started PUBLIC fpmas MPI::MPI_CXX zoltan)
```

### Build and run the project

Create an `fpmas-get-started/build` directory.
Then run :
```
cd fpmas-get-started/build
cmake ..
cmake --build .
```
Once built, you can run the project using the `mpiexec` (or `mpirun`) command.
The `-n` parameter is used to specify the number of cores on which you program
will be run. See the `mpiexec` manual for more options.
```
mpiexec -n 4 ./fpmas-get-started
```

## Minimalist project

This section describes a minimalist project implementation that will allow you
to run and distribute a model with two agent types, without any relations among
agents, from the project basis defined above.

### Agent definition

For demonstration purpose, we will use two types of Agents, `Agent1` and
Agent2`, defined in `include/agents.h`.

```cpp
/* include/agents.h */

#include "fpmas/model/model.h"
#include "fpmas/model/serializer.h"

class Agent1 : public fpmas::model::AgentBase<Agent1> {
	public:
		void act() override;
};

FPMAS_DEFAULT_JSON(Agent1)


class Agent2 : public fpmas::model::AgentBase<Agent2> {
	public:
		void act() override;
};

FPMAS_DEFAULT_JSON(Agent2)
```

#### Explanations

Each user-defined Agent must extend the
[AgentBase](https://fpmas.github.io/FPMAS/classfpmas_1_1model_1_1AgentBase.html),
that implements the [Agent
API](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1Agent.html),
except the `act()` function that defines the user defined behavior of the
Agent.

Moreover, the [AgentBase](https://fpmas.github.io/FPMAS/classfpmas_1_1model_1_1AgentBase.html) class template takes as argument the **currently defined agent class name** (be careful to copy/paste errors).

This leads us to the following definitions :
```cpp
class Agent1 : public fpmas::model::AgentBase<Agent1> {
}
```
```cpp
class Agent2 : public fpmas::model::AgentBase<Agent2> {
}
```

Each Agent type must then define a particular behavior. This can be done
implementing the
[Agent::act()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1Agent.html#a038600989efe7ceb1fc5afce1c87de45)
function :
```cpp
class Agent1 : public fpmas::model::AgentBase<Agent1> {
	public:
		void act() override;
}
```
```cpp
class Agent2 : public fpmas::model::AgentBase<Agent2> {
	public:
		void act() override;
}
```
The concrete implementation of the act() functions is performed later in the
`src/agents.cpp` file.

Finally, FPMAS uses JSON to transmit Agents accross processors, so we must
define serialization rules for our custom Agents. Because our Agents are
trivial (actually, because they are _default constructible_) we can use the
[FPMAS_DEFAULT_JSON()](https://fpmas.github.io/FPMAS/serializer_8h.html#a2540dd16aee93cd7779411153980ffb9)
macro to automatically define the required structures.

```cpp
FPMAS_DEFAULT_JSON(Agent1)
FPMAS_DEFAULT_JSON(Agent2)
```

### Agent implementation

We can now implement our agents behaviors in `src/agents.cpp` :
```cpp
/* src/agents.cpp */
#include "agents.h"

void Agent1::act() {
	std::cout 
		<< "[Agent1][Step " << this->model()->runtime().currentDate() << "] Agent " << this->node()->getId()
		<< " acts from proc " << this->model()->graph().getMpiCommunicator().getRank()
		<< std::endl;
}

void Agent2::act() {
	std::cout
		<< "[Agent2][Step " << this->model()->runtime().currentDate() << "] Agent " << this->node()->getId()
		<< " acts from proc " << this->model()->graph().getMpiCommunicator().getRank()
		<< std::endl;
}
```

For the purpose of this example, agents only output messages to `std::cout`
depending on their type.
The complete set of internal methods that can be used within the Agent
implementation can be found in the [Agent API reference](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1Agent.html).

### Model set up
#### Agent registering

In order to use our custom agents, we need to register them in our `main.cpp`
file, using the
[FPMAS_REGISTER_AGENT_TYPES()](https://fpmas.github.io/FPMAS/serializer_8h.html#aa1f4073e73128e2a9af8cc819f677b89) and [FPMAS_JSON_SET_UP()](https://fpmas.github.io/FPMAS/serializer_8h.html#a4722b5fd6cdf04855fb40935583a8dcf) macros as follows :
```cpp
#include "fpmas.h"
#include "agents.h"

#define AGENT_TYPES Agent1, Agent2

FPMAS_JSON_SET_UP(AGENT_TYPES)

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(AGENT_TYPES);

	fpmas::init(argc, argv);

	fpmas::finalize();
}
```

#### Model instantiation

Finally, we need to instantiate an FPMAS
[Model](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1Model.html)
to execute our Agents.

This can be performed very easily in our `main.cpp` file, using the
[DefaultModel](https://fpmas.github.io/FPMAS/classfpmas_1_1model_1_1DefaultModel.html)
class :
```cpp
#include "fpmas.h"
#include "agents.h"

#define AGENT_TYPES Agent1, Agent2

FPMAS_JSON_SET_UP(AGENT_TYPES)

using fpmas::model::DefaultModel;
using fpmas::model::AgentGroup;
using fpmas::synchro::HardSyncMode;

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(AGENT_TYPES);

	fpmas::init(argc, argv);
	{
		// Instantiates a DefaultModel
		DefaultModel<HardSyncMode> model;

		// Build a new agent group
		AgentGroup& agent_group = model.buildGroup();

		// On each process, adds an agent of each type
		agent_group.add(new Agent1);
		agent_group.add(new Agent2);

		// Schedules the group to be executed at each iteration
		model.scheduler().schedule(0, 1, agent_group.job());

		// Runs 4 iterations of the model
		model.runtime().run(4);
	}
	fpmas::finalize();
}
```

##### Explanations
```cpp
int main(int argc, char** argv) {
	fpmas::init(argc, argv);
	{
		DefaultModel<HardSyncMode> model;
	}
	fpmas::finalize();
}
```
First, we need to instantiate our `DefaultModel`. For the purpose of this
example, `HardSyncMode` is used, but this has no influence in the current
example and will be discussed in detail in an other tutorial. Also notice that
our model relative code is wrapped into an internal _block_. This allows
the `model` to be destroyed before `fpmas::finalize()` is called.

```cpp
AgentGroup& agent_group = model.buildGroup();

agent_group.add(new Agent1);
agent_group.add(new Agent2);
```

Then, an `AgentGroup` is created. Details about AgentGroups will be discussed
in an other tutorial. For now, just consider it as a set of Agents to execute.
One instance of each agent type is added to this group.
Notice that this code **will be executed from all the cores**. In consequence,
2 agents will be added **for each available core**.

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

##### Output
Build the project, and run it using :
```
mpiexec -n 2 ./fpmas-get-started
```

A possible output for two processes might look like this :
```
[Agent1][Step 0] Agent [0:0] acts from proc 0
[Agent2][Step 0] Agent [0:1] acts from proc 0
[Agent1][Step 0] Agent [1:0] acts from proc 1
[Agent2][Step 0] Agent [1:1] acts from proc 1
[Agent2][Step 1] Agent [0:1] acts from proc 0
[Agent1][Step 1] Agent [0:0] acts from proc 0
[Agent2][Step 1] Agent [1:1] acts from proc 1
[Agent1][Step 1] Agent [1:0] acts from proc 1
[Agent1][Step 2] Agent [0:0] acts from proc 0
[Agent2][Step 2] Agent [0:1] acts from proc 0
[Agent1][Step 3] Agent [0:0] acts from proc 0
[Agent2][Step 3] Agent [0:1] acts from proc 0
[Agent1][Step 2] Agent [1:0] acts from proc 1
[Agent2][Step 2] Agent [1:1] acts from proc 1
[Agent1][Step 3] Agent [1:0] acts from proc 1
[Agent2][Step 3] Agent [1:1] acts from proc 1
```

Or, splitting outputs by proc :

| Proc 0                                          | Proc 1                                        |
|-------------------------------------------------|-----------------------------------------------|
| `[Agent1][Step 0] Agent [0:0] acts from proc 0` | `[Agent1][Step 0] Agent [1:0] acts from proc 1` |
| `[Agent2][Step 0] Agent [0:1] acts from proc 0` | `[Agent2][Step 0] Agent [1:1] acts from proc 1` |
| `[Agent2][Step 1] Agent [0:1] acts from proc 0` | `[Agent2][Step 1] Agent [1:1] acts from proc 1` |
| `[Agent1][Step 1] Agent [0:0] acts from proc 0` | `[Agent1][Step 1] Agent [1:0] acts from proc 1` |
| `[Agent1][Step 2] Agent [0:0] acts from proc 0` | `[Agent1][Step 2] Agent [1:0] acts from proc 1` |
| `[Agent2][Step 2] Agent [0:1] acts from proc 0` | `[Agent2][Step 2] Agent [1:1] acts from proc 1` |
| `[Agent1][Step 3] Agent [0:0] acts from proc 0` | `[Agent1][Step 3] Agent [1:0] acts from proc 1` |
| `[Agent2][Step 3] Agent [0:1] acts from proc 0` | `[Agent2][Step 3] Agent [1:1] acts from proc 1` |

# Next step
Our trivial agents are currently limited, and a real model will generally need
more complex Agents with data fields and methods.

See the [[Agent Serialization]] tutorial to learn how FPMAS transmit Agents
across processors and how to define serialization rules for user-defined
Agents.
