# Agent Interactions

`Agents` in an FPMAS `Model` can interact with their _neighbors_. Neighboring
relationships can be created using graph edges. `Agents` can then perform
operations concurrently on their neighbors, even if they are executed on
different processes.

This tutorial presents how to build links between `Agents`, and how each agent
can access its neighbors' data.

The "Reader-Writer Agents" example used in this tutorial is available in the
[fpmas-examples](https://github.com/FPMAS/fpmas-examples/tree/master/agent-model/agent-interactions) repository.

# Project Set Up

We [define a project](Get-Started) with two types of agents: `DataAgent` and
`ReaderWriterAgent`. The basic principle of the `Model` is that `DataAgents`
will contain some integer data fields, on which connected `ReaderWriterAgents`
will perform read / write operations.

Here is the `include/agents.h` file:
```cpp
#include "fpmas/model/model.h"
#include "fpmas/model/serializer.h"

#define AGENT_TYPES DataAgent, ReaderWriterAgent

struct ReaderWriterBehavior {
	virtual void behavior() = 0;
};

class DataAgent :
	public fpmas::model::AgentBase<DataAgent>,
	public ReaderWriterBehavior {
	public:
		/**
		 * Self managed data, read by ReaderWriterAgents.
		 */
		int data;
		/**
		 * Integer on which ReaderWriterAgents are writting.
		 */
		int received_write_count;

		DataAgent() = default;
		DataAgent(int data, int received_write_count)
			: data(data), received_write_count(received_write_count) {}

		/**
		 * Increases data by 1.
		 */
		void behavior() override;

		static void to_json(nlohmann::json& json, const DataAgent* agent);
		static DataAgent* from_json(const nlohmann::json& json);
};

class ReaderWriterAgent :
	public fpmas::model::AgentBase<ReaderWriterAgent>,
	public ReaderWriterBehavior {
	public:
		/**
		 * Static integer to count write operations performed by all
		 * ReaderWriterAgents on this process.
		 */
		static int emitted_write_count;

		/**
		 * Read data from DataAgents, and increases each connected DataAgent's
		 * received_write_count by 1.
		 */
		void behavior() override;
};
```
> Note:
> All agents implement the common `ReaderWriterBehavior` interface, so that
> they will all be added to a common group associated to
> `ReaderWriterBehavior::behavior()`. See the [[Agent Group]] tutorial for more
> explanations on this technique.

Execution of `Agents` is set up as follow in the `main.cpp.in` file:
```cpp
#include "fpmas.h"
#include "agents.h"

using fpmas::synchro::GhostMode;
using fpmas::synchro::HardSyncMode;
using fpmas::model::Behavior;

#ifndef SYNC_MODE
#define SYNC_MODE HardSyncMode
#endif

FPMAS_JSON_SET_UP(AGENT_TYPES);

FPMAS_DEFINE_GROUPS(DataGroup, ReaderWriterGroup);
FPMAS_DEFINE_LAYERS(RW_TO_DATA);

void build_model(fpmas::model::Model<SYNC_MODE>& model, fpmas::api::model::AgentGroup& group);
void print_write_operations_count(fpmas::api::communication::MpiCommunicator& comm, fpmas::api::model::AgentGroup& group);

Behavior<ReaderWriterBehavior> behavior {&ReaderWriterBehavior::behavior};

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(AGENT_TYPES)
	fpmas::init(argc, argv);
	{
		// Defines a default model
		fpmas::model::Model<SYNC_MODE> model;

		// Defines an agent group
		fpmas::model::AgentGroup& group = model.buildGroup(ReaderWriterGroup, behavior);
		
		// Set up agents on process 0
		FPMAS_ON_PROC(model.getMpiCommunicator(), 0) {
			build_model(model, group);
		}

		// Schedules load balancing
		model.scheduler().schedule(0, model.loadBalancingJob());

		// Schedules agent group execution
		model.scheduler().schedule(0.1, 1, group.jobs());
		
		// Runs the model for 2 iterations
		model.runtime().run(4);

		print_write_operations_count(model.getMpiCommunicator(), group);
	}
	fpmas::finalize();
}

void build_model(fpmas::model::Model<SYNC_MODE>& model, fpmas::api::model::AgentGroup& group) {
	// See below
}

void print_write_operations_count(fpmas::api::communication::MpiCommunicator& comm, fpmas::api::model::AgentGroup& group) {
	...
}
```

#### :memo: Notes
- The `SYNC_MODE` parameter can be configured at compile time passing the
  `-DSYNC_MODE=GhostMode` or `-DSYNC_MODE=HardSyncMode` to `cmake`.  See the
  [complete
  example](https://github.com/FPMAS/fpmas-examples/tree/master/agent-model/agent-interactions)
  for more details.
- All agents are added to a common `AgentGroup`, to demonstrate the read /
  write concurrency management: `ReaderWriterAgents` might try to read / write
  data on `DataAgents` while they are themselves updating their data.
- The load-balancing operation is scheduled before any `Agent` execution, to
  automatically distribute the `Model` initialized on process 0.

# Linking Agent

The `build_model()` function implementation is used to demonstrate how `Agents`
can be linked so they can access each other data.

First, we initialize a `DataAgent` for each process:
```cpp
void build_model(fpmas::model::Model<SYNC_MODE>& model, fpmas::api::model::AgentGroup& group) {
	for(int i = 0; i < model.getMpiCommunicator().getSize(); i++) {
		group.add(new DataAgent(0, 0));
	}
	...
}
```

Then we want to instantiate a `ReaderWriterAgent` for each process, and link it
to all other `DataAgents` so that each `ReaderWriterAgent` as an access to all
`DataAgents`:
```cpp
void build_model(fpmas::model::Model<SYNC_MODE>& model, fpmas::api::model::AgentGroup& group) {
	for(int i = 0; i < model.getMpiCommunicator().getSize(); i++) {
		group.add(new DataAgent(0, 0));
	}
	std::vector<fpmas::api::model::Agent*> data_agents = group.agents();

	for(int i = 0; i < model.getMpiCommunicator().getSize(); i++) {
		auto* rw_agent = new ReaderWriterAgent;
		// Add rw_agent to the group BEFORE linking it
		group.add(rw_agent);

		for(auto* data_agent : data_agents) {
			model.link(rw_agent, data_agent, RW_TO_DATA);
		}
	}
}
```
`RW_TO_DATA` was previously defined by the `FPMAS_DEFINE_LAYERS(RW_TO_DATA)`
macro.
In this example, the graph is built exclusively on process 0, and distributed
before `Agents` execution. It is very likely that the load-balancing algorithm
will assign two `Agents` to each process, what produces potential interactions
across processes.

#### :memo: About Model initialization

Such manual model initialization on process 0 is used for demonstration
purpose, but is obviously not scalable, and not really user friendly.

FPMAS provides distributed agent initialization algorithms, especially in the
case of a [[Spatial Model]]. Generic random graph generation algorithms are
also available
([DistributedUniformGraphBuilder](https://fpmas.github.io/FPMAS/classfpmas_1_1graph_1_1DistributedUniformGraphBuilder.html),
[DistributedClusteredGraphBuilder](https://fpmas.github.io/FPMAS/classfpmas_1_1graph_1_1DistributedClusteredGraphBuilder.html)...).

# Read and Acquire Agent's Neighbors

Parallelism requires to manage the concurrent access to resources to ensure
data integrity and consistency along execution. FPMAS `Agents` are not an
exception, but a groundbreaking FPMAS feature is that concurrent accesses are
even allowed **transparently across processes** in a **distributed**
environment.

## DataAgent

The behavior of the `DataAgent` is very simple: increase `data` by `1`. So, in
`src/agents.cpp` we have:
```cpp
void DataAgent::behavior() {
	fpmas::model::AcquireGuard acquire(this);
	this->data++;

	// `acquire` goes out of scope, `this` is automatically released
}
```
Remember that all our `Agents` are living in the same `AgentGroup`. This means
that while `this` `DataAgent` is acting, other `Agents` (more precisely,
`ReaderWriterAgents`) might try to read or modify `this` `DataAgent`,
potentially from other processes.

So, in order to protect `this` `DataAgent`, we use an
[AcquireGuard](https://fpmas.github.io/FPMAS/classfpmas_1_1model_1_1AcquireGuard.html).
The purpose of this "guard" is to wait until the resource (i.e. `this` agent)
is available for writing. Upon return, it is guaranteed that the calling thread
has an exclusive access to the underlying data until it is "released". The
advantage of the `Guards` is that the data is automatically released when the
`Guard` instance goes out of scope, here at the end of the `behavior()` method.

While an `Agent` is **acquired**, the calling thread is allowed to perform
**any operation** on it. Here, `data` is increased with `this->data++`.

In this example, the modified data (i.e. `this` `Agent`) is necessarily
`LOCAL`: the thread is actually modifying a data that it owns. However, there
is still a need to manage concurrency since `DISTANT` `Agents` on other
processes might try to modify the `LOCAL` data: in some cases, the `LOCAL`
`Agent` must wait to access its own data until all other processes finish
working on it.

## ReaderWriterAgent

The behavior of `ReaderWriterAgent` is more complicated, since they are
supposed to read and modify data of connected `DataAgents`. But, as we will
see, this does not add any complication to the code and FPMAS can automatically
handle it.

First, each `ReaderWriterAgent` reads data from its connected `DataAgents`:
```cpp
void ReaderWriterAgent::behavior() {
	for(auto data_agent : this->outNeighbors<const DataAgent>()) {
		fpmas::model::ReadGuard read(data_agent);
		log_read(this->model(), data_agent->data, data_agent->node());
	}
	...
}
```

The
[AgentBase::outNeighbors\<AgentType\>()](https://fpmas.github.io/FPMAS/classfpmas_1_1model_1_1AgentBase.html#af99da45495c01d2e9fdaad3b44ffeec5)
method allows to access the _outgoing_ neighbors of the agent, of type
`AgentType`. The
[AgentBase::outNeighbors\<AgentType\>(LayerId layer)](https://fpmas.github.io/FPMAS/classfpmas_1_1model_1_1AgentBase.html#a7ad45bf11255a66254b36eda3ad289c0)
variant can also be used to select neighbors on the provided `layer`. In any
case, `Agents` that are **not** of type `AgentType` are not added to the list.
[AgentBase::inNeighbors\<AgentType\>()](https://fpmas.github.io/FPMAS/classfpmas_1_1model_1_1AgentBase.html#a2532d6a69fc38defd907c40849e2088d)
and
[AgentBase:inNeighbors\<AgentType\>(LayerId)](https://fpmas.github.io/FPMAS/classfpmas_1_1model_1_1AgentBase.html#adf4356648f5d9b99ff5ba1d412a401ee)
are also provided to access _incoming_ neighbors.

In the previous example, `const DataType` is passed as the `AgentType` argument
to enforce the fact that neighbors will be accessed in read-only mode.

The
[ReadGuard](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1ReadGuard.html)
behavior is similar to the previously explained `AcquireGuard`, except that
data is accessed in read-only mode. This notably implies that:
- several processes are allowed to _read_ the `Agent`'s data simultaneously.
- The `Agent`'s data **can't** be modified.

Then, `ReaderWriterAgents` are expected to perform a _write_ operations on
`DataAgents`:
```cpp
void ReaderWriterAgent::behavior() {
	for(auto data_agent : this->outNeighbors<const DataAgent>()) {
		fpmas::model::ReadGuard read(data_agent);
		log_read(this->model(), data_agent->data, data_agent->node());
	}
	for(auto data_agent : this->outNeighbors<DataAgent>()) {
		fpmas::model::AcquireGuard acquire(data_agent);
		data_agent->received_write_count++;
		ReaderWriterAgent::emitted_write_count++;

		log_write(this->model(), data_agent->received_write_count, data_agent->node());
	}
}
```

Write operations are monitored using two counters:
- each `DataAgent` has a `received_write_count` attribute, that is increased by
  **potentially DISTANT** `ReaderWriterAgents`. If the operation is effective
  across processes, the write operation is "received" and the counter is
  incremented.
- Each process count the "emitted" write operations using the static attribute
  `ReaderWriterAgent::emitted_write_count`: this counter is incremented in any
  case, even if the `DataAgent` is `DISTANT` and write operations are not
  committed.

# Experimentations

The complete implementation of the previous example is available in the
[fpmas-examples](https://github.com/FPMAS/fpmas-examples/tree/master/agent-model/agent-interactions)
repository.

Considering the counters definition, we can sum all the counter values on all
processes to compare "emitted" and "received" operations. More precisely, the
difference corresponds to write operations that were **not** committed.

`GhostMode` and `HardSyncMode` results are compared. See the
[[Synchronization Mode]] tutorial for more information about the definition of
those modes.

## GhostMode
Here we present an example output of the `Model` for 4 iterations, on 2
processes, using the `GhostMode`:
```
-- Rank 0 [0][DATA[0:1]] Updated data: 1
-- Rank 1 [0][DATA[0:0]] Updated data: 1
-- Rank 1 [0][RW_AGENT[0:3]] Data read from LOCAL DataAgent [0:0]: 1
-- Rank 1 [0][RW_AGENT[0:3]] Data read from DISTANT DataAgent [0:1]: 0
-- Rank 1 [0][RW_AGENT[0:3]] Data written to LOCAL DataAgent [0:0]: 1
-- Rank 1 [0][RW_AGENT[0:3]] Data written to DISTANT DataAgent [0:1]: 1
-- Rank 0 [0][RW_AGENT[0:2]] Data read from DISTANT DataAgent [0:0]: 0
-- Rank 0 [0][RW_AGENT[0:2]] Data read from LOCAL DataAgent [0:1]: 1
-- Rank 0 [0][RW_AGENT[0:2]] Data written to DISTANT DataAgent [0:0]: 1
-- Rank 0 [0][RW_AGENT[0:2]] Data written to LOCAL DataAgent [0:1]: 1
-- Rank 1 [1][RW_AGENT[0:3]] Data read from LOCAL DataAgent [0:0]: 1
-- Rank 1 [1][RW_AGENT[0:3]] Data read from DISTANT DataAgent [0:1]: 1
-- Rank 0 [1][RW_AGENT[0:2]] Data read from DISTANT DataAgent [0:0]: 1
-- Rank 1 [1][RW_AGENT[0:3]] Data written to LOCAL DataAgent [0:0]: 2
-- Rank 1 [1][RW_AGENT[0:3]] Data written to DISTANT DataAgent [0:1]: 2
-- Rank 1 [1][DATA[0:0]] Updated data: 2
-- Rank 0 [1][RW_AGENT[0:2]] Data read from LOCAL DataAgent [0:1]: 1
-- Rank 0 [1][RW_AGENT[0:2]] Data written to DISTANT DataAgent [0:0]: 2
-- Rank 0 [1][RW_AGENT[0:2]] Data written to LOCAL DataAgent [0:1]: 2
-- Rank 0 [1][DATA[0:1]] Updated data: 2
-- Rank 1 [2][DATA[0:0]] Updated data: 3
-- Rank 0 [2][DATA[0:1]] Updated data: 3
-- Rank 1 [2][RW_AGENT[0:3]] Data read from LOCAL DataAgent [0:0]: 3
-- Rank 1 [2][RW_AGENT[0:3]] Data read from DISTANT DataAgent [0:1]: 2
-- Rank 0 [2][RW_AGENT[0:2]] Data read from DISTANT DataAgent [0:0]: 2
-- Rank 0 [2][RW_AGENT[0:2]] Data read from LOCAL DataAgent [0:1]: 3
-- Rank 0 [2][RW_AGENT[0:2]] Data written to DISTANT DataAgent [0:0]: 3
-- Rank 1 [2][RW_AGENT[0:3]] Data written to LOCAL DataAgent [0:0]: 3
-- Rank 1 [2][RW_AGENT[0:3]] Data written to DISTANT DataAgent [0:1]: 3
-- Rank 0 [2][RW_AGENT[0:2]] Data written to LOCAL DataAgent [0:1]: 3
-- Rank 0 [3][DATA[0:1]] Updated data: 4
-- Rank 1 [3][DATA[0:0]] Updated data: 4
-- Rank 0 [3][RW_AGENT[0:2]] Data read from DISTANT DataAgent [0:0]: 3
-- Rank 0 [3][RW_AGENT[0:2]] Data read from LOCAL DataAgent [0:1]: 4
-- Rank 1 [3][RW_AGENT[0:3]] Data read from LOCAL DataAgent [0:0]: 4
-- Rank 0 [3][RW_AGENT[0:2]] Data written to DISTANT DataAgent [0:0]: 4
-- Rank 0 [3][RW_AGENT[0:2]] Data written to LOCAL DataAgent [0:1]: 4
-- Rank 1 [3][RW_AGENT[0:3]] Data read from DISTANT DataAgent [0:1]: 3
-- Rank 1 [3][RW_AGENT[0:3]] Data written to LOCAL DataAgent [0:0]: 4
-- Rank 1 [3][RW_AGENT[0:3]] Data written to DISTANT DataAgent [0:1]: 4
Total write operations emitted: 16
Total write operations received: 8
```
In the `GhostMode` case, 8 `DISTANT` write operations are lost, and not
committed to other processes.

Moreover, `read` data are not necessarily _up-to-date_. For example, in the
first iteration, we have
```
-- Rank 0 [0][DATA[0:1]] Updated data: 1
```
and **then**
```
-- Rank 1 [0][RW_AGENT[0:1]] Data read from DISTANT DataAgent [0:1]: 0
```

However, updated data from iteration `0` is updated at iteration `1`:
```
-- Rank 1 [1][RW_AGENT[0:1]] Data read from DISTANT DataAgent [0:1]: 1
```

## HardSyncMode

We can now run the same model using the `HardSyncMode`, switching a single
`SYNC_MODE` compilation parameter, without changing anything to the model
implementation:
```
-- Rank 0 [0][DATA[0:1]] Updated data: 1
-- Rank 1 [0][DATA[0:0]] Updated data: 1
-- Rank 1 [0][RW_AGENT[0:3]] Data read from LOCAL DataAgent [0:0]: 1
-- Rank 1 [0][RW_AGENT[0:3]] Data read from DISTANT DataAgent [0:1]: 1
-- Rank 0 [0][RW_AGENT[0:2]] Data read from DISTANT DataAgent [0:0]: 1
-- Rank 1 [0][RW_AGENT[0:3]] Data written to LOCAL DataAgent [0:0]: 1
-- Rank 0 [0][RW_AGENT[0:2]] Data read from LOCAL DataAgent [0:1]: 1
-- Rank 0 [0][RW_AGENT[0:2]] Data written to DISTANT DataAgent [0:0]: 2
-- Rank 1 [0][RW_AGENT[0:3]] Data written to DISTANT DataAgent [0:1]: 1
-- Rank 0 [0][RW_AGENT[0:2]] Data written to LOCAL DataAgent [0:1]: 2
-- Rank 1 [1][RW_AGENT[0:3]] Data read from LOCAL DataAgent [0:0]: 1
-- Rank 0 [1][RW_AGENT[0:2]] Data read from DISTANT DataAgent [0:0]: 1
-- Rank 1 [1][RW_AGENT[0:3]] Data read from DISTANT DataAgent [0:1]: 1
-- Rank 0 [1][RW_AGENT[0:2]] Data read from LOCAL DataAgent [0:1]: 1
-- Rank 1 [1][RW_AGENT[0:3]] Data written to LOCAL DataAgent [0:0]: 3
-- Rank 0 [1][RW_AGENT[0:2]] Data written to DISTANT DataAgent [0:0]: 4
-- Rank 1 [1][RW_AGENT[0:3]] Data written to DISTANT DataAgent [0:1]: 3
-- Rank 0 [1][RW_AGENT[0:2]] Data written to LOCAL DataAgent [0:1]: 4
-- Rank 1 [1][DATA[0:0]] Updated data: 2
-- Rank 0 [1][DATA[0:1]] Updated data: 2
-- Rank 1 [2][DATA[0:0]] Updated data: 3
-- Rank 1 [2][RW_AGENT[0:3]] Data read from LOCAL DataAgent [0:0]: 3
-- Rank 0 [2][DATA[0:1]] Updated data: 3
-- Rank 0 [2][RW_AGENT[0:2]] Data read from DISTANT DataAgent [0:0]: 3
-- Rank 1 [2][RW_AGENT[0:3]] Data read from DISTANT DataAgent [0:1]: 3
-- Rank 0 [2][RW_AGENT[0:2]] Data read from LOCAL DataAgent [0:1]: 3
-- Rank 1 [2][RW_AGENT[0:3]] Data written to LOCAL DataAgent [0:0]: 5
-- Rank 0 [2][RW_AGENT[0:2]] Data written to DISTANT DataAgent [0:0]: 6
-- Rank 1 [2][RW_AGENT[0:3]] Data written to DISTANT DataAgent [0:1]: 5
-- Rank 0 [2][RW_AGENT[0:2]] Data written to LOCAL DataAgent [0:1]: 6
-- Rank 1 [3][DATA[0:0]] Updated data: 4
-- Rank 0 [3][DATA[0:1]] Updated data: 4
-- Rank 1 [3][RW_AGENT[0:3]] Data read from LOCAL DataAgent [0:0]: 4
-- Rank 0 [3][RW_AGENT[0:2]] Data read from DISTANT DataAgent [0:0]: 4
-- Rank 1 [3][RW_AGENT[0:3]] Data read from DISTANT DataAgent [0:1]: 4
-- Rank 0 [3][RW_AGENT[0:2]] Data read from LOCAL DataAgent [0:1]: 4
-- Rank 1 [3][RW_AGENT[0:3]] Data written to LOCAL DataAgent [0:0]: 7
-- Rank 0 [3][RW_AGENT[0:2]] Data written to DISTANT DataAgent [0:0]: 8
-- Rank 1 [3][RW_AGENT[0:3]] Data written to DISTANT DataAgent [0:1]: 7
-- Rank 0 [3][RW_AGENT[0:2]] Data written to LOCAL DataAgent [0:1]: 8
Total write operations emitted: 16
Total write operations received: 16
```

In this case, it is clear that **all** write operations are committed, even if
performed on `DISTANT` nodes.

Morevover, let's isolate write operations performed on `DataAgent [0:1]` for example:
```
-- Rank 1 [0][RW_AGENT[0:3]] Data written to DISTANT DataAgent [0:1]: 1
-- Rank 0 [0][RW_AGENT[0:2]] Data written to LOCAL DataAgent [0:1]: 2
-- Rank 1 [1][RW_AGENT[0:3]] Data written to DISTANT DataAgent [0:1]: 3
-- Rank 0 [1][RW_AGENT[0:2]] Data written to LOCAL DataAgent [0:1]: 4
-- Rank 1 [2][RW_AGENT[0:3]] Data written to DISTANT DataAgent [0:1]: 5
-- Rank 0 [2][RW_AGENT[0:2]] Data written to LOCAL DataAgent [0:1]: 6
-- Rank 1 [3][RW_AGENT[0:3]] Data written to DISTANT DataAgent [0:1]: 7
-- Rank 0 [3][RW_AGENT[0:2]] Data written to LOCAL DataAgent [0:1]: 8
```

Even if the two processes are concurrently writting on `DataAgent [0:1]`, no
race conditions are observed, and the counter is properly updated on the two
processes, as a `LOCAL` or `DISTANT` node.

Also notice that at each iteration,
`RW_AGENT`s are writting to a `LOCAL` **and** a `DISTANT` `Agent`:
```
-- Rank 1 [0][RW_AGENT[0:3]] Data written to LOCAL DataAgent [0:0]: 1
-- Rank 1 [0][RW_AGENT[0:3]] Data written to DISTANT DataAgent [0:1]: 1
```
However, they were no need to take that into account while implementing
`ReaderWriterAgent::behavior()`. Such distribution related issues are
automatically and internally handled by FPMAS.

# Conclusion

The strength of FPMAS is its ability to transparently manage _read_ and _write_
operations across processes, thanks to the `HardSyncMode`. Moreover, the
synchronization mode can easily be switched at compile time to `GhostMode`
using a single `Model` parameter. In any case, the behavior of agents,
implemented in `src/agents.cpp`, is **completely independent** from the `LOCAL`
or `DISTANT` location of `Agents` neighbors, and from the current
`SynchronizationMode`. This allows modelers to design distribution independent
models, to easily compare performance or model results afterwards.

# Other Readings

The [[Distributed Graph]] guide provide low-level details about how the
underlying graph is managed by FPMAS. More particularly, information about
synchronization modes can be found in the [[Synchronization Mode]] tutorial.
