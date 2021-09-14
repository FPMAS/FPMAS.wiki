# Graph Based Spatial Model

This tutorial presents the most generic `SpatialModel` implementation, for
graph based spatial models. In consequence, features presented here are
relatively advanced and generic. However, it introduces the `SpatialModel` API,
and basic information about how FPMAS handles `SpatialModel`. Final users are
likely to prefer more abstract `SpatialModel` implementations, such as [Grid
Based models]().

- [Defining Agents](#defining-agents)
- [Perception and Mobility Ranges](#perception-and-mobility-ranges)
- [Move Behavior](#move-behavior)
- [Model Initialization](#model-initialization)
  - [FPMAS Initialization](#fpmas-initialization)
  - [Cell Network Initialization](#cell-network-initialization)
  - [Move Agent Group](#move-agent-group)
  - [Spatial Agents Initialization](#spatial-agents-initialization)
- [Example Execution](#example-execution)
- [Conclusion](#conclusion)

# Defining Agents

In the context of a generic `SpatialModel`, user defined `Agents` must extend
the `SpatialAgent` class. This template takes two parameters:
- `AgentType`: the final agent type, that generally corresponds to the current class
  name.
- `CellType`: type of `Cell` on which `Agents` are moving and perceiving
  things.

For this example, we will use the predefined `fpmas::model::GraphCell` type.
This type can be used when the underlying spatial environment can be
conveniently represented using a generic and abstract graph.

#### Example

```cpp
/* agents.h */

#include "fpmas/model/spatial/graph.h"

using namespace fpmas::model;

class Agent : public SpatialAgent<Agent, GraphCell> {
	...
};

FPMAS_DEFAULT_JSON(Agent)
```

# Perception and Mobility ranges

`SpatialAgents` are allowed to `MOVE` within a _mobility field_ and `PERCEIVE`
other `SpatialAgents` in their _perception field_. Such fields are built at
each time step by the `DistributedMoveAlgorithm`, using each `SpatialAgent`
perception and mobility `Ranges`. A `Range` is basically a function that tells
the algorithm the shape of perception or mobility fields, to define `Cells`
currently in each field depending on the current `SpatialAgent` location.

`SpatialAgents` can have their own mobility and perception ranges, independently of
other `SpatialAgents`.

The type of `Ranges` available depends on the current `CellType`. For example,
`MooreRange` or `VonNeumannRange` are available only for the `GridCell` type.
The only range type currently available for default `GraphCells` is the
`GraphRange`. This range defines perception and mobility fields based on the
direct `Cell` neighbors of the current `SpatialAgent` location.

#### Example
In the following example, we define two static `GraphRanges`, that will be used
by **all** user defined `Agents` of type `Agent`. Notice that such ranges does
not need to be static: each `Agent` can have its own ranges.

```cpp
/* agents.h */

#include "fpmas/model/spatial/graph.h"

using namespace fpmas::model;

class Agent : public SpatialAgent<Agent, GraphCell> {
	public:
		static const GraphRange<> mobility_range;
		static const GraphRange<> perception_range;

		FPMAS_MOBILITY_RANGE(mobility_range);
		FPMAS_PERCEPTION_RANGE(perception_range);

		...
};

FPMAS_DEFAULT_JSON(Agent)
```

The perception and mobility ranges must be specified by overriding the `const
Range<CellType>& mobilityRange() const` and `const Range<CellType>&
perceptionRange() const` methods. Alternatively, the `FPMAS_MOBILITY_RANGE()` and
`FPMAS_PERCEPTION_RANGE()` macros can be used to simplify ranges definitions.

```cpp
/* agents.cpp */

#include "agents.h"

const GraphRange<> Agent::mobility_range(EXCLUDE_LOCATION);
const GraphRange<> Agent::perception_range(INCLUDE_LOCATION);
```

The `mobility_range` is initialized so that the current location of the `Agent`
is excluded from the mobility field: the `Agent` will have to move to a
neighbor cell.

The `perception_range` is initialized so that the current location of the
`Agent` is included in the perception field: the `Agent` perceives other
`SpatialAgents` at its location.

# Move Behavior

One of the main interest of `SpatialModels` is to allow `Agents` to _move_
within the `Cell` network. This can be performed in any `Agent` behavior using
the `moveTo()` method.

#### Example

Here we define the `Agent::move()` behavior:
```cpp
/* agents.h */

#include "fpmas/model/spatial/graph.h"

#define AGENT_TYPES Agent::JsonBase, fpmas::model::GraphCell::JsonBase

using namespace fpmas::model;

class Agent : public SpatialAgent<Agent, GraphCell> {
	public:
		static const GraphRange<> mobility_range;
		static const GraphRange<> perception_range;

		FPMAS_MOBILITY_RANGE(mobility_range);
		FPMAS_PERCEPTION_RANGE(perception_range);

		void move();
};

FPMAS_DEFAULT_JSON(Agent);
```

```cpp
/* agents.cpp */

#include "agents.h"

const GraphRange<> Agent::mobility_range(EXCLUDE_LOCATION);
const GraphRange<> Agent::perception_range(INCLUDE_LOCATION);

void Agent::move() {
	std::cout
		<< "Agent " << this->node()->getId() << ":" << std::endl
		<< "    Step: " << this->model()->runtime().currentDate() << std::endl
		<< "    Location: " << this->locationCell()->node()->getId() << std::endl
		<< "    Perceptions: [ ";
	for(auto agent : this->perceptions())
		std::cout << agent->node()->getId() << " ";
	std::cout << "]" << std::endl;
	
	// Gets GraphCells currently in the agent mobility field
	auto mobility_field = this->mobilityField();

	// Selects a random GraphCell from the mobility field
	auto cell = mobility_field.random();

	// Moves to this cell
	this->moveTo(cell);
}
```

# Model Initialization

`SpatialModels` requires extra steps to be properly initialized, contrary to
regular `Models`.

## FPMAS Initialization

First, we start with this minimalist configuration in `main.cpp`:

```cpp
/* main.cpp */

#include "fpmas.h"
#include "agents.h"

#define AGENT_TYPES Agent::JsonBase, GraphCell::JsonBase

using fpmas::synchro::HardSyncMode;

FPMAS_JSON_SET_UP(AGENT_TYPES);


int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(AGENT_TYPES)

	// A custom seed to control graph and agents initialization
	fpmas::seed(8);

	fpmas::init(argc, argv);
	{
		// Defines a default model
		SpatialModel<HardSyncMode, GraphCell> model;

		...
	}
	fpmas::finalize();
}
```
Most steps presented here are similar to the procedure described in [Agent Get
Started](/FPMAS/FPMAS/wiki/Agent-Get-Started), with a few differences:
- The predefined `GraphCells`, that are themselves `SpatialAgents`, must be registered. It is always necessary to register the current `Cell` type.
- `Agent` and `GraphCell` are registered using the predefined **JsonBase**
  member type, due to current FPMAS limitations. This might be fixed in future
  releases.
- A `SpatialModel` is created, with the required `SynchronizationMode` as first
  parameter (as with a regular `Model`), and in addition the type of `Cells` on
  which `SpatialAgents` are moving.

## Cell Network Initialization

The first thing to do in a `SpatialModel` is to initialize the underlying
`Cell` network, that can be considered as the current model environment.

The structure of the `Cell` network is completely free. By definition,
the `Cell` network is the subgraph of the underlying `Model` graph constituted
by:
- nodes containing agents of type `CellType`.
- edges between those nodes on the layer `fpmas::api::model::CELL_SUCCESSOR`.

By definition, an edge from `cell1` to `cell2` on the `CELL_SUCCESSOR` layer
means that it is possible to perceive things from `cell1` to `cell2`, and to
move from `cell1` to `cell2`. This can be thought as a **directed** adjacency
relation between cells.

The `Cell` network build process can be more or less automatized, depending on
the current model type: for example, it is relatively easy to initialize a
`Grid` network, see [[Grid Model]].

#### Example

In this example, we use the `DistributedUniformGraphBuilder` to build a random
`Cell` network where each cell is connected to a random number of other cells
uniformly and randomly selected among all the available cells. Here we specify
that each cell must have a number of successors between 1 and 3, so that it is
always possible to move from a `GraphCell` to an other.

```cpp
/* main.cpp */

#include "fpmas.h"
#include "agents.h"

#define AGENT_TYPES Agent::JsonBase, GraphCell::JsonBase

using fpmas::synchro::HardSyncMode;

FPMAS_JSON_SET_UP(AGENT_TYPES);


int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(AGENT_TYPES)

	// A custom seed to control graph and agents initialization
	fpmas::seed(8);

	fpmas::init(argc, argv);
	{
		// Defines a default model
		SpatialModel<HardSyncMode, GraphCell> model;

		// Builds a uniform graph
		init_uniform_graph(model);

		// Initializes the GraphRange
		GraphRange<>::synchronize(model);

		...
	}
	fpmas::finalize();
}

/*
 * Builds a cell graph
 */
void init_uniform_graph(SpatialModel<HardSyncMode, GraphCell>& model) {
	// Edge count distribution: uniform between 1 and 3
	fpmas::random::UniformIntDistribution<std::size_t> edge_dist(1, 3);
	// Graph builder instance
	DistributedUniformGraphBuilder builder(edge_dist);

	// Node builder: used to dynamically instantiate GraphCells on each process
	DistributedAgentNodeBuilder cell_builder(
			// Group to which Cells are added
			model.cellGroup(),
			// Cell count
			5*model.getMpiCommunicator().getSize(),
			// Cell allocator. DefaultCells are used
			[] {return new GraphCell;},
			// MPI communicator
			model.getMpiCommunicator()
			);
	// Builds the cell graph into the model.
	// Cells are linked on the CELL_SUCCESSOR layer.
	builder.build(cell_builder, fpmas::api::model::CELL_SUCCESSOR, model.graph());
}
```

See the corresponding [API
documentation](https://fpmas.github.io/FPMAS/annotated.html) of each class for
more detailed information.

Moreover, it is currently **required** to synchronize the `GraphRange` class
calling the `GraphRange<>::synchronize()` method, **after** the cell network
initialization. This is very likely to become useless in future releases.

## Move Agent Group

Allowing `SpatialAgents` to move between `Cells` is not trivial, since this
requires to update mobility and perception field at each time step, in a
**distributed** environment. Those operations are automatically handled by the
`DistributedMoveAlgorithm`. In order to apply it, it is possible to add
`SpatialAgents` to a special type of group, called `MoveAgentGroup`. The
main interest of such a group is that `MoveAgentGroup::jobs()` includes the
`DistributedMoveAlgorithm` execution, that will be applied after
`SpatialAgents` behavior. The execution scheme of such a group is as follows:
1. Execution of all `SpatialAgents` in the group, that can perform `moveTo()`
   operations.
2. `DistributedMoveAlgorithm` execution.

In consequence the actual location of `SpatialAgents` is updated **only** when
the `DistributedMoveAlgorithm` has been executed, not when `moveTo()` is
called. If other behaviors that depends on the updated location must be
applied, they should be implemented as distinct behaviors and scheduled right
after the `MoveAgentGroup::jobs()` execution (see [[Agent Group]]). Notice that
those behaviors can be associated to a regular `AgentGroup` if `SpatialAgents`
are not required to move, in order to avoid useless `DistributedMoveAlgorithm`
executions.

#### :rotating_light: Important note :rotating_light:

`moveTo()` operations are **not allowed** in a regular `AgentGroup`, since such
operations require the execution of the `DistributedMoveAlgorithm` to be
committed.

#### Example

In this example, a `move_behavior` is defined as a regular `Behavior`,
corresponding to the `Agent::move()` method where the `moveTo()` operation will
be performed. This behavior is then associated to a new `MoveAgentGroup`, and
we schedule its execution, that implicitly includes the
`DistributedMoveAlgorithm`.

```cpp
#include "fpmas.h"
#include "agents.h"

#define AGENT_TYPES Agent::JsonBase, GraphCell::JsonBase

using fpmas::synchro::HardSyncMode;

FPMAS_JSON_SET_UP(AGENT_TYPES);

FPMAS_DEFINE_GROUPS(GROUP);

fpmas::model::Behavior<Agent> move_behavior {&Agent::move};

void init_uniform_graph(SpatialModel<HardSyncMode, GraphCell>& model);

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(AGENT_TYPES)

	// A custom seed to control graph and agents initialization
	fpmas::seed(8);

	fpmas::init(argc, argv);
	{
		// Defines a default model
		SpatialModel<HardSyncMode, GraphCell> model;
		// Builds a uniform graph
		init_uniform_graph(model);

		// Initializes the GraphRange
		GraphRange<>::synchronize(model);

		// Defines an agent group
		MoveAgentGroup<GraphCell>& group
			= model.buildMoveGroup(GROUP, move_behavior);

		...

		// Schedules load balancing
		model.scheduler().schedule(0, model.loadBalancingJob());

		...
		// Schedules agent group execution
		model.scheduler().schedule(0.2, 1, group.jobs());

		// Runs the model for 5 iterations
		model.runtime().run(5);
	}
	fpmas::finalize();
}
```

## Spatial Agents Initialization

The **distributed** initialization of `SpatialAgents` is based on 3 components:
- `SpatialAgentMapping`: specifies how many `SpatialAgents` must be initialized
  on each `Cell`
- `SpatialAgentFactory`: dynamically allocates user defined `SpatialAgents`
- `SpatialAgentBuilder`: distributed algorithm to build `SpatialAgents` on each
  `Cell` according to the `SpatialAgentMapping`, properly initializing the
  location of each `SpatialAgent`

#### Example

The following example instantiates two user defined `Agents` on uniformly
selected `GraphCells`. The process on which `Agents` are actually instantiated
depends on the location of the associated `Cell`, but such detail does not need
to be known by the user.

```cpp
/* main.cpp */

#include "fpmas.h"
#include "agents.h"

#define AGENT_TYPES Agent::JsonBase, GraphCell::JsonBase

using fpmas::synchro::HardSyncMode;

FPMAS_JSON_SET_UP(AGENT_TYPES);

FPMAS_DEFINE_GROUPS(GROUP);

fpmas::model::Behavior<Agent> move_behavior {&Agent::move};

void init_uniform_graph(SpatialModel<HardSyncMode, GraphCell>& model);

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(AGENT_TYPES)

	// A custom seed to control graph and agents initialization
	fpmas::seed(8);

	fpmas::init(argc, argv);
	{
		// Defines a default model
		SpatialModel<HardSyncMode, GraphCell> model;
		// Builds a uniform graph
		init_uniform_graph(model);

		// Initializes the GraphRange
		GraphRange<>::synchronize(model);

		// Defines an agent group
		MoveAgentGroup<GraphCell>& group
			= model.buildMoveGroup(GROUP, move_behavior);

		// Builds Agents using a `new Agent` statement
		fpmas::model::DefaultSpatialAgentFactory<Agent> agent_factory;
		// Assigns two Agents to random GraphCells
		fpmas::model::UniformAgentMapping mapping(
				model.getMpiCommunicator(), // MPI communicator
				model.cellGroup(), // Available cells
				2, // Number of agents to initialize
				8ul // Some random seed
				);
		// SpatialAgentBuilder algorithm
		fpmas::model::SpatialAgentBuilder<GraphCell> agent_builder;

		agent_builder.build(
			model, // SpatialModel
			{group}, // Groups to which each Agent must be added
			agent_factory, // Used to allocate Agents when required
			mapping // Specifies where Agents must be initialized
			);

		...
	
		// Schedules load balancing
		model.scheduler().schedule(0, model.loadBalancingJob());

		...

		// Schedules agent group execution
		model.scheduler().schedule(0.2, 1, group.jobs());

		// Runs the model for 5 iterations
		model.runtime().run(5);
	}
	fpmas::finalize();
}
...
```
#### :memo: Note

Contrary to the [[Agent Model]] tutorials, here we see the potential of
distributed and automated agent initialization provided by FPMAS. Here, we
instantiate 2 agents on the model, **independently of the current process
count**, so there is not need to consider the distributed aspect of the
platform to instantiate a `Model`.

# Example Execution

Even if the previous example can run as presented here, we added some useful
outputs that won't be described in this tutorial. See the [fpmas-examples]()
repository for the complete implementation of this example.

Here is the output on 2 processes:
<table>
<tr><th>Rank 0</th><th>Rank 1</th></tr>
<tr><td><pre><code>
Agent [0:5]:
    Step: 0
    Location: [0:4]
    Perceptions: [ ]
Agent [0:5]:
    Step: 1
    Location: [1:4]
    Perceptions: [ ]
Agent [0:5]:
    Step: 2
    Location: [1:0]
    Perceptions: [ ]
Agent [0:5]:
    Step: 3
    Location: [0:1]
    Perceptions: [ ]
Agent [0:5]:
    Step: 4
    Location: [0:4]
    Perceptions: [ [1:5] ]
</code></pre></td>
<td><pre><code>
Agent [1:5]:
    Step: 0
    Location: [1:1]
    Perceptions: [ ]
Agent [1:5]:
    Step: 1
    Location: [0:0]
    Perceptions: [ [0:5] ]
Agent [1:5]:
    Step: 2
    Location: [1:4]
    Perceptions: [ [0:5] ]
Agent [1:5]:
    Step: 3
    Location: [1:0]
    Perceptions: [ [0:5] ]
Agent [1:5]:
    Step: 4
    Location: [0:0]
    Perceptions: [ ]
</code></pre></td>
</tr>
</table>

In order to have a better idea on the `DistributedMoveAlgorithm` behavior and
the concept of mobility and perception fields, it might be useful to have a
look at the graph representation of the simulation. `Agents` are represented as
circles, while `GraphCells` are represented as squares. Node colors are
assigned depending on which process each node is located. In consequence, a
color is implicitly assigned to `LOCAL` nodes of each graph, and other
`DISTANT` nodes are represented dashed, with colors assigned to other
processes. Moreover, a color is assigned to each edge type:
| Color | Layer |
|-------|-------|
| ![location](/FPMAS/FPMAS/wiki/spatial-model/figures/location.png) | `LOCATION` |
| ![move](/FPMAS/FPMAS/wiki/spatial-model/figures/move.png) | `MOVE` |
| ![perceive](/FPMAS/FPMAS/wiki/spatial-model/figures/perceive.png) | `PERCEIVE` |
| ![perception](/FPMAS/FPMAS/wiki/spatial-model/figures/perception.png) | `PERCEPTION` |
| ![cell_successor](/FPMAS/FPMAS/wiki/spatial-model/figures/cell_successor.png) | `CELL_SUCCESSOR` |

#### :memo: Note

The `PERCEIVE` layer defines links between `SpatialAgents` and `Cells`, that
mean that a `SpatialAgent` perceive other `SpatialAgents` in the corresponding
`Cell`. Then, when some `SpatialAgents` is effectively perceived by an other, a
link is added between those agents on the `PERCEPTION` layer.

#### :bulb: Tip

Click on the following graph pictures to explore a dynamic HTML view of the
graph.

#### Step 0

<table>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
<td><pre><code>
Agent [0:5]:
    Step: 0
    Location: [0:4]
    Perceptions: [ ]
</code></pre></td>
<td><pre><code>
Agent [1:5]:
    Step: 0
    Location: [1:1]
    Perceptions: [ ]
</code></pre></td>
</tr>

<tr>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/spatial-graph/graph.0.0.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/spatial-graph/graph.0.0.png" alt="Spatial Model Example, rank
		0, step 0">
	</a>
	</td>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/spatial-graph/graph.1.0.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/spatial-graph/graph.1.0.png" alt="Spatial Model Example, rank
		1, step 0">
	</a>
	</td>
</tr>
</table>

In this example, two `Agents` are initialized: `[0:5]` and `[1:5]`. They are
respectively located on `GraphCells` `[0:4]` and `[1:1]`.

Analysing the output neighbors on the `CELL_SUCCESSOR` layer for the node
`[0:4]`, we can see that it's possible, from this `GraphCell`, to move to
`[1:4]`, `[0:0]` and `[0:2]`, what corresponds to the mobility field (`MOVE`
layer) of `Agent [0:5]`. Notice that the cell `[1:4]` is located on the other
process!  Nevertheless, the `DistributedMoveAlgorithm` ensures that this node
is properly accessible on the `MOVE` layer from the `Agent [0:5]`, as
represented on the graph. In the same idea, edges on the `PERCEIVE` layer are
represented.  Notice that the `Agent` perceives things in its current
`LOCATION`, while he can't move to its current `LOCATION`, due to our model
definition.

The same considerations hold for `Agent [1:5]`.

#### Step 1
<table>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
<td><pre><code>
Agent [0:5]:
    Step: 1
    Location: [1:4]
    Perceptions: [ ]
</code></pre></td>
<td><pre><code>
Agent [1:5]:
    Step: 1
    Location: [0:0]
    Perceptions: [ [0:5] ]
</code></pre></td>
</tr>
<tr>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/spatial-graph/graph.0.1.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/spatial-graph/graph.0.1.png" alt="Spatial Model Example, rank
		0, step 1">
	</a>
	</td>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/spatial-graph/graph.1.1.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/spatial-graph/graph.1.1.png" alt="Spatial Model Example, rank
		1, step 1">
	</a>
	</td>
</tr>
</table>

- `[0:5]` moved from `[0:4]` to `[1:4]`
- `[1:5]` moved from `[1:1]` to `[0:0]`
- The perception and mobility fields of each `Agent` have been updated
  accordingly.
- `[0:5]` is now located on `[1:4]`, that is a `CELL_SUCCESSOR` of `[0:0]`,
  `LOCATION` of `[1:5]`. In consequence, a `PERCEPTION` link has been built
  from `[1:5]` to `[0:5]`, so that `[1:5]` now _perceives_ `[0:5]`. Notice that
  since `[0:0]` is not a `CELL_SUCCESSOR` of `[1:4]`, `[0:5]` does not perceive
  `[1:5]`.

#### Step 2
<table>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
<td><pre><code>
Agent [0:5]:
    Step: 2
    Location: [1:0]
    Perceptions: [ ]
</code></pre></td>
<td><pre><code>
Agent [1:5]:
    Step: 2
    Location: [1:4]
    Perceptions: [ [0:5] ]
</code></pre></td>
</tr>
<tr>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/spatial-graph/graph.0.2.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/spatial-graph/graph.0.2.png" alt="Spatial Model Example, rank
		0, step 2">
	</a>
	</td>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/spatial-graph/graph.1.2.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/spatial-graph/graph.1.2.png" alt="Spatial Model Example, rank
		1, step 2">
	</a>
	</td>
</tr>
</table>

- `[0:5]` moved from `[1:4]` to `[1:0]`
- `[1:5]` moved from `[0:0]` to `[1:4]`
- The perception and mobility fields of each `Agent` have been updated
  accordingly.
- `[1:5]` still perceives `[0:5]`

#### Step 3
<table>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
<td><pre><code>
Agent [0:5]:
    Step: 3
    Location: [0:1]
    Perceptions: [ ]
</code></pre></td>
<td><pre><code>
Agent [1:5]:
    Step: 3
    Location: [1:0]
    Perceptions: [ [0:5] ]
</code></pre></td>
</tr>
<tr>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/spatial-graph/graph.0.3.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/spatial-graph/graph.0.3.png" alt="Spatial Model Example, rank
		0, step 3">
	</a>
	</td>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/spatial-graph/graph.1.3.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/spatial-graph/graph.1.3.png" alt="Spatial Model Example, rank
		1, step 3">
	</a>
	</td>
</tr>
</table>

- `[0:5]` moved from `[1:0]` to `[0:1]`
- `[1:5]` moved from `[1:4]` to `[1:0]`
- The perception and mobility fields of each `Agent` have been updated
  accordingly.
- `[1:5]` still perceives `[0:5]`

#### Step 4

<table>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
<td><pre><code>
Agent [0:5]:
    Step: 4
    Location: [0:4]
    Perceptions: [ [1:5] ]
</code></pre></td>
<td><pre><code>
Agent [1:5]:
    Step: 4
    Location: [0:0]
    Perceptions: [ ]
</code></pre></td>
</tr>
<tr>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/spatial-graph/graph.0.4.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/spatial-graph/graph.0.4.png" alt="Spatial Model Example, rank
		0, step 4">
	</a>
	</td>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/spatial-graph/graph.1.4.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/spatial-graph/graph.1.4.png" alt="Spatial Model Example, rank
		1, step 4">
	</a>
	</td>
</tr>
</table>

- `[0:5]` moved from `[0:1]` to `[0:4]`
- `[1:5]` moved from `[1:0]` to `[0:0]`
- The perception and mobility fields of each `Agent` have been updated
  accordingly.
- `[1:5]` does not perceive `[0:5]` anymore, but `[0:5]` perceives `[1:5]`

#### :memo: About Agent interactions

At each time step, `[0:5]` and `[1:5]` are always executed on distinct
processes. However, as explained in the [[Agent Interactions]] tutorial, they
are still allowed to interact and communicate across processes.

# Conclusion

This tutorial describes basic and generic features proposed by FPMAS to enable
the support for distributed spatial multi-agent models. Even if some details
are relatively advanced and not required when working with more abstract models
(such as [Grid Based Spatial Models]()), some features are useful for any type
of `SpatialModel`, such as the `MoveAgentGroup` definition.

Moreover, notice that no automatic `LoadBalancing` algorithm was used in the
provided example, in order to simplify the process. In consequence `GraphCells`
and `Agents` are always executed on the same process, what can have a
significant impact on performances for bigger models. But the interest of FPMAS
is that the simulation is **always** represented using a generic
`DistributedGraph`. In consequence, any `LoadBalancing` algorithm can be
applied at any time on any `SpatialModel` to optimize execution times and
communications, for any kind of `SpatialModel`. See [Agent Scheduling and
Runtime](/FPMAS/FPMAS/wiki/Agent-Scheduling-And-Runtime#load-balancing-job) for
more information about how to apply a `LoadBalancing` algorithm to the model.
