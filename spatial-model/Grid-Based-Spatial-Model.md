# Grid Based Spatial Model

Many Multi-Agent models are based on a _Grid_ structure. FPMAS provides
features to easily define and execute such models on a distributed
architecture.

As a `SpatialModel` extension, `GridModels` inherits from `Model` and
`SpatialModel` features, and adds convenient grid specific features.

- [Get Started](#get-started)
- [Building a Distributed Grid](#building-a-distributed-grid)
- [Defining GridAgents](#defining-gridagents)
  - [Available Ranges](#available-ranges)
- [GridAgent Behavior](#gridagent-behavior)
- [GridAgents Initialization](#gridagents-initialization)
- [Example Execution](#example-execution)
- [About Load Balancing](#about-load-balancing)
- [Conclusion](#conclusion)

# Get Started

A new FPMAS project configuration can be initialized as described in the [[Get
Started]] section.

# Building a distributed Grid

Building a distributed grid in FPMAS is relatively straightforward.

```cpp
/* main.cpp */

#include "agents.h"

#define AGENT_TYPES fpmas::model::GridCell::JsonBase

FPMAS_JSON_SET_UP(AGENT_TYPES);

using fpmas::synchro::HardSyncMode;


int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(AGENT_TYPES);

	fpmas::init(argc, argv);
	{
		// Defines a new GridModel
		fpmas::model::GridModel<HardSyncMode> model;
		// Defines a grid builder, that will build a grid of size (4*num_procs)x4
		fpmas::model::VonNeumannGridBuilder<> grid_builder(
				4*model.getMpiCommunicator().getSize(),
				4
				);
		// Builds the grid (distributed process)
		grid_builder.build(model);

		...
	}
	fpmas::finalize();
}
```
The purpose of `fpmas::model::GridCell` will be described later.

The previous code generates the following `Grid` on 2 processes.
<table>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/spatial-model/grid/grid.0.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/grid.0.png" alt="Grid Model Example, rank 0">
	</a>
	</td>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/spatial-model/grid/grid.1.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/grid.1.png" alt="Grid Model Example, rank 1">
	</a>
	</td>
</tr>
</table>

Notice that:
- A `Grid` **is** a regular `DistributedGraph`. The `VonNeumannGridBuilder` is
  just an utility algorithm that builds a `DistributedGraph` with a grid shape.
- The default distributed algorithm leaves the grid in the previous state.
  However, since a grid is a graph, it is possible to apply any `LoadBalancing`
  algorithm before (and/or during) the simulation in order to optimize
  communication within the grid, according to `SpatialAgents` located on the
  `Grid`.

#### :memo: About grid type

The `VonNeumannGridBuilder` builds a `Grid` so that each `GridCell` has the 4
direct Von Neuman neighbors as `CELL_SUCCESSORS`. However, as we will see in
the next sections, it is perfectly possible to build `GridAgents` with
mobility and perception ranges corresponding to the Von Neumann or Moore
neighborhood of any size.

In order to build a Moore grid, the [`fpmas::model::MooreGridBuilder`]() can be
used instead of the
[`fpmas::model::VonNeumannGridBuilder`](https://fpmas.github.io/FPMAS/classfpmas_1_1model_1_1VonNeumannGridBuilder.html).

Using different grid shapes might have an impact on performances. For example,
if `MooreRanges` are used, it is recommended to use a `MooreGrid`.

In any case, the grid shape **does not limit** `GridAgent` perception and
mobility fields.


# Defining GridAgents

`GridAgents` can move and perceive things within a `GridModel`.

`GridAgents` can be defined extending the `GridAgent` class:
```cpp
/* agents.h */

#include "fpmas.h"

using namespace fpmas::model;

class GridAgentExample : public GridAgent<GridAgentExample> {
	private:
		static const MooreRange<VonNeumannGrid<>> range;

	public:
		FPMAS_MOBILITY_RANGE(range);
		FPMAS_PERCEPTION_RANGE(range);
};

FPMAS_DEFAULT_JSON(GridAgentExample);
```
```cpp
/* agents.cpp */

#include "agents.h"

const MooreRange<VonNeumannGrid<>> GridAgentExample::range(1);
```

- We define a `static`
  [`MooreRange`](https://fpmas.github.io/FPMAS/namespacefpmas_1_1model.html#a17376db8bc0f38123bd38394b9603714),
  that will be used by all `GridAgentExample` in the simulation. Notice that
  each agent is allowed to have its own range, that can differ from others.
- This range is used as a mobility **and** perception range. This is not
  required, but convenient for the example.
- The `VonNeumannGrid<>` parameter must be passed to the `MooreRange`, since
  how the range is dynamically built depends on the current underlying grid
  shape.
- The Moore range is initialized with a size of 1.

## Available Ranges

Two types of grid-based ranges are currently available in FPMAS:
- [`fpmas::model::MooreRange<GridConfig>(unsigned int
  size)`](https://fpmas.github.io/FPMAS/namespacefpmas_1_1model.html#a17376db8bc0f38123bd38394b9603714)
- [`fpmas::model::VonNeumannRange<GridConfig>(unsigned int
  size)`](https://fpmas.github.io/FPMAS/namespacefpmas_1_1model.html#abd91eeccf31a7fd158f4e4bca7ce9d0d)

The `GridType` paramete might currently be
[`VonNeumannGrid<>`](https://fpmas.github.io/FPMAS/namespacefpmas_1_1model.html#a89fbfcfbe02c5c6bd0c2dc8ecdb57a0e)
or [`MooreGrid<>`]().

If a custom `GridCell` type is used, it should be specified as the
`VonNeumannGrid<>` or `MooreGrid<>` template parameter. See the [[Grid Cell
Extension]] page for more information.

# GridAgent behavior

Just like any `SpatialAgents`, `GridAgents` are allowed to move within their
environment. Even if it occurs to be a `Grid`, this aspect is actually not so
important from the point of view of the `SpatialAgent` (see the [[Graph Based
Spatial Model]] page). In consequence, generic `moveTo()` operations can be
used within a `Grid` base environment:
```cpp
/* agents.h */

#include "fpmas.h"

using namespace fpmas::model;

class GridAgentExample : public GridAgent<GridAgentExample> {
	private:
		static MooreRange<VonNeumannGrid<>> range;

	public:
		FPMAS_MOBILITY_RANGE(range);
		FPMAS_PERCEPTION_RANGE(range);

		/**
		 * Agent behavior.
		 */
		void move();
};

FPMAS_DEFAULT_JSON(GridAgentExample);
```
```cpp
/* agents.cpp */

#include "agents.h"

MooreRange<VonNeumannGrid<>> GridAgentExample::range(1);

void GridAgentExample::move() {
	std::cout
		<< "Agent " << this->node()->getId() << ":" << std::endl
		<< "    Step: " << this->model()->runtime().currentDate() << std::endl
		<< "    Location: " << this->locationCell()->location() << std::endl
		<< "    Perceptions: [ ";
	for(auto agent : this->perceptions())
		std::cout << agent->node()->getId() << " ";
	std::cout << "]" << std::endl;
	
	// Gets GraphCells currently in the agent mobility field.
	// In this examples, this represents the 8 Moore neighbor cells, and the
	// current location cell.
	auto mobility_field = this->mobilityField();

	// Selects a random GridCell from the mobility field
	auto cell = mobility_field.random();

	// Moves to this cell
	this->moveTo(cell);
}
```
Main concepts exposed here have already been explained in the [Graph Based
Spatial Model page](/FPMAS/FPMAS/wiki/Graph-Based-Spatial-Model#move-behavior).

A few specificities are worth mentioning:
- [`GridCells`](https://fpmas.github.io/FPMAS/classfpmas_1_1model_1_1GridCell.html)
  are located in the environment using a `DiscretePoint`, that can be accessed
  thanks to the `location()` method.
- Here, the `moveTo(GridCell* cell)` method is used. However, `GridAgents` can
  also move using the `moveTo(DiscretePoint point)` method, where point is the
  location of a `GridCell` contained in the `mobilityField()`.

# GridAgents initialization

`GridAgents` can be instantiated on the grid using a distributed algorithm, based on 3 components:
- `SpatialAgentMapping`: specifies how many `SpatialAgents` must be initialized
  on each `Cell`
- `SpatialAgentFactory`: dynamically allocates user defined `SpatialAgents`
- `SpatialAgentBuilder`: distributed algorithm to build `SpatialAgents` on each
  `Cell` according to the `SpatialAgentMapping`, properly initializing the
  location of each `SpatialAgent`

#### :memo: Note

Thanks to the generic aspect of `SpatialModels`, the initialization process is
the same for grid based models and [Graph Based Spatial
Models](/FPMAS/FPMAS/wiki/Graph-Based-Spatial-Model#spatial-agents-initialization).

## Example

```cpp
/* main.cpp */

#include "agents.h"

#define AGENT_TYPES fpmas::model::GridCell::JsonBase, GridAgentExample::JsonBase

FPMAS_JSON_SET_UP(AGENT_TYPES);

using namespace fpmas::model;
using fpmas::synchro::HardSyncMode;

FPMAS_DEFINE_GROUPS(MOVE);

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(AGENT_TYPES);

	fpmas::init(argc, argv);
	{
		// Defines a new GridModel
		GridModel<HardSyncMode> model;
		// Defines a grid builder, that will build a grid of size (8*num_procs)x8
		VonNeumannGridBuilder<> grid_builder(
				4*model.getMpiCommunicator().getSize(),
				4
				);
		// Builds the grid (distributed process)
		grid_builder.build(model);

		// GridAgentExample behavior
		Behavior<GridAgentExample> move_behavior {
			&GridAgentExample::move
		};
		// Builds a new MoveAgentGroup associated to move_behavior
		auto& move_group = model.buildMoveGroup(MOVE, move_behavior);

		// Random uniform mapping for the built grid
		UniformGridAgentMapping mapping(
				grid_builder.width(), grid_builder.height(), // Grid size
				2*model.getMpiCommunicator().getSize() // Agent count
				);
		// Build agent instances with a `new GridAgentExample` statement
		DefaultSpatialAgentFactory<GridAgentExample> factory;
		// Initializes GridAgentExamples on the grid (distributed process).
		// All agents are automatically added to the move_group.
		GridAgentBuilder<>().build(
				model, {move_group}, factory, mapping
				);

		// Schedules GridAgentExamples execution
		model.scheduler().schedule(0, 1, move_group.jobs());

		// Runs the model for 5 iterations
		model.runtime().run(5);
	}
	fpmas::finalize();
}
```

# Example Execution
Even if the previous example can run as presented here, we added some useful
outputs that won't be described in this tutorial. See the [fpmas-examples]()
repository for the complete implementation of this example.

Here is the output on 2 processes:

<table>
<tr><th>Rank 0</th><th>Rank 1</th></tr>
<tr><td><pre><code>
Agent [0:16]:
    Step: 0
    Location: (1,0)
    Perceptions: [ ]
Agent [0:17]:
    Step: 0
    Location: (3,2)
    Perceptions: [ [1:16] ]
Agent [0:16]:
    Step: 1
    Location: (0,0)
    Perceptions: [ ]
Agent [0:17]:
    Step: 1
    Location: (3,1)
    Perceptions: [ ]
Agent [0:16]:
    Step: 2
    Location: (0,1)
    Perceptions: [ ]
Agent [0:17]:
    Step: 2
    Location: (4,0)
    Perceptions: [ ]
Agent [0:16]:
    Step: 3
    Location: (1,2)
    Perceptions: [ ]
Agent [0:17]:
    Step: 3
    Location: (4,1)
    Perceptions: [ ]
Agent [0:16]:
    Step: 4
    Location: (1,2)
    Perceptions: [ ]
Agent [0:17]:
    Step: 4
    Location: (4,2)
    Perceptions: [ [1:16] ]
</code></pre></td>
<td><pre><code>
Agent [1:16]:
    Step: 0
    Location: (4,3)
    Perceptions: [ [0:17] ]
Agent [1:17]:
    Step: 0
    Location: (7,3)
    Perceptions: [ ]
Agent [1:17]:
    Step: 1
    Location: (6,3)
    Perceptions: [ [1:16] ]
Agent [1:16]:
    Step: 1
    Location: (5,2)
    Perceptions: [ [1:17] ]
Agent [1:16]:
    Step: 2
    Location: (6,1)
    Perceptions: [ [1:17] ]
Agent [1:17]:
    Step: 2
    Location: (5,2)
    Perceptions: [ [1:16] ]
Agent [1:16]:
    Step: 3
    Location: (6,2)
    Perceptions: [ [1:17] ]
Agent [1:17]:
    Step: 3
    Location: (6,3)
    Perceptions: [ [1:16] ]
Agent [1:17]:
    Step: 4
    Location: (6,3)
    Perceptions: [ [1:16] ]
Agent [1:16]:
    Step: 4
    Location: (5,3)
    Perceptions: [ [0:17] [1:17] ]
</code></pre></td>
</tr>
</table>

Here we present the underlying graphs representations on each process. Squares
represent `GridCells`, and circles represent `GridAgentExamples`. Edge types
are represented as follow:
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
Agent [0:16]:
    Step: 0
    Location: (1,0)
    Perceptions: [ ]
Agent [0:17]:
    Step: 0
    Location: (3,2)
    Perceptions: [ [1:16] ]
</code></pre></td>
<td><pre><code>
Agent [1:16]:
    Step: 0
    Location: (4,3)
    Perceptions: [ [0:17] ]
Agent [1:17]:
    Step: 0
    Location: (7,3)
    Perceptions: [ ]
</code></pre></td>
</tr>
<tr>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/spatial-model/grid/graph.0.0.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.0.0.png" alt="Grid Example, rank
		0, step 0">
	</a>
	</td>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/spatial-model/grid/graph.1.0.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.1.0.png" alt="Grid Example, rank
		1, step 0">
	</a>
	</td>
</tr>
</table>

In this example, the automatically built Moore range shaped mobility and
perception fields, of size 1, are visible.

The terminal output shows locations as grid coordinates (e.g. `(5, 3)`) while
nodes ids are represented on the graph (e.g. `[1, 13]`).

- From process 0, the agent `[0:17]` notably perceives 3 cells located on the
  other process. The agent `[1:16]`, located in one of those cells, is
  automatically imported and added to the agent perceptions.
- From process 1, the agent `[0:17]` is automatically imported and added to the
  agent `[1:16]` perceptions.

Those agents are thus allowes to interact and communicate, as explained in the
[[Agent Interactions]] tutorial.

#### Step 1

<table>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
<td><pre><code>
Agent [0:16]:
    Step: 1
    Location: (0,0)
    Perceptions: [ ]
Agent [0:17]:
    Step: 1
    Location: (3,1)
    Perceptions: [ ]
</code></pre></td>
<td><pre><code>
Agent [1:17]:
    Step: 1
    Location: (6,3)
    Perceptions: [ [1:16] ]
Agent [1:16]:
    Step: 1
    Location: (5,2)
    Perceptions: [ [1:17] ]
</code></pre></td>
</tr>
<tr>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/spatial-model/grid/graph.1.0.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.0.1.png" alt="Grid Example, rank
		0, step 1">
	</a>
	</td>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/spatial-model/grid/graph.1.1.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.1.1.png" alt="Grid Example, rank
		1, step 1">
	</a>
	</td>
</tr>
</table>

- On process 1, agents `[1:16]` and `[1:17]` perceives each other. It is
  interesting to note that even if this time the two agents are LOCAL, the
  same formalism is used to represent _perceptions_, what allows an agent to
  transtransparently interact with an other, independently of the process on
  which it is actually executed.

#### Step 2
<table>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
<td><pre><code>
Agent [0:16]:
    Step: 2
    Location: (0,1)
    Perceptions: [ ]
Agent [0:17]:
    Step: 2
    Location: (4,0)
    Perceptions: [ ]
</code></pre></td>
<td><pre><code>
Agent [1:16]:
    Step: 2
    Location: (6,1)
    Perceptions: [ [1:17] ]
Agent [1:17]:
    Step: 2
    Location: (5,2)
    Perceptions: [ [1:16] ]
</code></pre></td>
</tr>
<tr>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/spatial-model/grid/graph.0.2.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.0.2.png" alt="Grid Example, rank
		0, step 2">
	</a>
	</td>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/spatial-model/grid/graph.1.2.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.1.2.png" alt="Grid Example, rank
		1, step 2">
	</a>
	</td>
</tr>
</table>

- Agent `[0:17]` is now located on a DISTANT `GridCell`, owned by process 1. But
  this is not a problem, since required `GridCells` are automatically imported
  to process 0 to properly build mobility and perception fields, that are **not
  croped**.

#### Step 3
<table>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
<td><pre><code>
Agent [0:16]:
    Step: 3
    Location: (1,2)
    Perceptions: [ ]
Agent [0:17]:
    Step: 3
    Location: (4,1)
    Perceptions: [ ]
</code></pre></td>
<td><pre><code>
Agent [1:16]:
    Step: 3
    Location: (6,2)
    Perceptions: [ [1:17] ]
Agent [1:17]:
    Step: 3
    Location: (6,3)
    Perceptions: [ [1:16] ]
</code></pre></td>
</tr>
<tr>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/spatial-model/grid/graph.0.3.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.0.3.png" alt="Grid Example, rank
		0, step 3">
	</a>
	</td>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/spatial-model/grid/graph.1.3.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.1.3.png" alt="Grid Example, rank
		1, step 3">
	</a>
	</td>
</tr>
</table>

#### Step 4
<table>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
<td><pre><code>
Agent [0:16]:
    Step: 4
    Location: (1,2)
    Perceptions: [ ]
Agent [0:17]:
    Step: 4
    Location: (4,2)
    Perceptions: [ [1:16] ]
</code></pre></td>
<td><pre><code>
Agent [1:17]:
    Step: 4
    Location: (6,3)
    Perceptions: [ [1:16] ]
Agent [1:16]:
    Step: 4
    Location: (5,3)
    Perceptions: [ [0:17] [1:17] ]
</code></pre></td>
</tr>
<tr>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/spatial-model/grid/graph.0.4.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.0.4.png" alt="Grid Example, rank
		0, step 4">
	</a>
	</td>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/spatial-model/grid/graph.1.4.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.1.4.png" alt="Grid Example, rank
		1, step 4">
	</a>
	</td>
</tr>
</table>

- `[0:17]`, located on a DISTANT cell, perceives a DISTANT agent.
- `[1:16]` perceives `[0:17]`, that is DISTANT, and `[1:17]`, that is LOCAL,
  but from it can seamlessly interact with them.

# About Load Balancing

No automatic load balancing was performed in the presented example, in order to
simplify the process. However, the main purpose of FPMAS is to efficiently
distribute `Agents` across processes to balance workloads while minimizing
communications, for example between `Agents` perceiving each other,
**independently from their location on the environment**. But since in any case
the model is represented as a graph, this can be performed automatically using
existing graph load balancing algorithms, such as Zoltan, as presented in the
[Agent Scheduling and
Runtime](/FPMAS/FPMAS/wiki/Agent-Scheduling-And-Runtime#load-balancing-job)
page.

# Conclusion

The current tutorial explained how it is possible to define a simple grid based
model in FPMAS. Distributed algorithms allow to automatically and transparently
initialize a grid on a set of processes. Moreover, `GridAgentExample`
initialization and behaviors are specified completely independently from the
model distribution. Distribution specific issues, for example to allow `Agents`
to move to cells located on other processes, are handled automatically by
FPMAS, to execute the model independently from the current distribution: the
mobility and perception fields of `Agents` are never croped.

The [[Grid Cell Extension]] tutorial explains how to assign some behaviors to
`GridCells`, and how `GridAgents` can interact with them.
