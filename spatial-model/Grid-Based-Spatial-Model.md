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
- [Random](#random)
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
		// Defines a grid builder, that will build a grid of size (8*num_procs)x8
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
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/grid.0.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/grid.0.png" alt="Grid Model Example, rank 0">
	</a>
	</td>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/grid.1.html">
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

#### About the Von Neumann grid

The `VonNeumannGridBuilder` builds a `Grid` so that each `GridCell` has its
first Von Neuman neighbors as `CELL_SUCCESSORS`. However, as we will see in the
next sections, it is perfectly possible to builds `GridAgents` with mobility
and perception ranges corresponding to the Von Neumann or Moore neighborhood of
any size.

Using different grid shapes might have an impact on performances, but no
experimentation have been led to prove it yet. In any case, the grid shape
**does not limit** `GridAgent` perception and mobility fields.

# Defining GridAgents

`GridAgents` can move and perceive things within a `GridModel`.

`GridAgents` can be defined extending the `GridAgent` class:
```cpp
/* agents.h */

#include "fpmas.h"

using namespace fpmas::model;

class GridAgentExample : public GridAgent<GridAgentExample> {
	private:
		static MooreRange<VonNeumannGrid<>> range;

	public:
		GridAgentExample() : GridAgent<GridAgentExample>(range, range) {}

};

FPMAS_DEFAULT_JSON(GridAgentExample);
```
```cpp
/* agents.cpp */

#include "agents.h"

MooreRange<VonNeumannGrid<>> GridAgentExample::range(2);
```

- We define a `static` MooreRange, that will be used by all `GridAgentExample`
  in the simulation. Notice that each agent is allowed to have its own range,
  that can differ from others.
- This range is used as a mobility **and** perception range. This is not
  required, but convenient for the example.
- The `VonNeumannGrid<>` parameter must be passed to the `MooreRange`, since
  how the range is dynamically built depends on the current underlying grid
  shape.
- The Moore range is initialized with a size of 2.

## Available Ranges

Two types of grid-based ranges are currently available in FPMAS:
- `fpmas::model::MooreRange<GridConfig>(unsigned int size)`
- `fpmas::model::VonNeumannRange<GridConfig>(unsigned int size)`

Currently, only the `VonNeumannGrid<>` type is available, and so it should
always be used as `GridConfig`. However, if a custom `GridCell` type is used,
it should be specified as the `VonNeumannGrid<>` template parameter. See the
[[Grid Cell Extension]] page for more information.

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
		GridAgentExample() : GridAgent<GridAgentExample>(range, range) {}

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
	
	// Gets GraphCells currently in the agent mobility field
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
- `GridCells` are located in the environment using a `DiscretePoint`, that can be accessed thanks to the `location()` method.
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

> Note:
>
> Thanks to the generic aspect of `SpatialModels`, the initialization process
> is the same for grid based models and [Graph Based
Spatial Models](/FPMAS/FPMAS/wiki/Graph-Based-Spatial-Model#spatial-agents-initialization).

```cpp
/* main.cpp */

#include "agents.h"

#define AGENT_TYPES fpmas::model::GridCell::JsonBase, GridAgentExample::JsonBase

FPMAS_JSON_SET_UP(AGENT_TYPES);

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
		fpmas::model::Behavior<GridAgentExample> move_behavior {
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
		// Initializes GridAgentExamples on the grid (distributed process)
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

# Random

- The static method `RandomNeighbors::seed()` allows to seed the random
  generator used to randomly select or shuffle agent neighbors. Agent neighbors
  selection includes the random selection of a `GridCell` in the
  `mobilityField()`, or the selection of agents in the `perceptions()` set.
  Calling this method is optional: a default seed is used otherwise.
  ```cpp
	int main(int argc, char** argv) {
		fpmas::init(argc, argv);
		FPMAS_REGISTER_AGENT_TYPES(AGENT_TYPES);
		{
			// Used to seed the global random neighbors selection
			RandomNeighbors::seed(5489);
			...
		}
	}
  ```

- Random agent initialization on the grid can be seeded thanks to the last
  parameter of the `UniformGridAgentMapping` (optional):
  ```cpp
	UniformGridAgentMapping mapping(
		grid_builder.width(), grid_builder.height(), // Grid size
		2*model.getMpiCommunicator().getSize(), // Agent count
		12345 // Random seed
	);
  ```


# Example Execution
Even if the previous example can run as presented here, we added some useful
outputs that won't be described in this tutorial. See the [fpmas-examples]()
repository for the complete implementation of this example.

Here is the output on 2 processes:

<table>
<tr><th>Rank 0</th><th>Rank 1</th></tr>
<tr><td><pre><code>Agent [0:16]:
    Step: 0
    Location: (2,0)
    Perceptions: [ ]
Agent [0:17]:
    Step: 0
    Location: (0,1)
    Perceptions: [ ]
Agent [0:17]:
    Step: 1
    Location: (0,1)
    Perceptions: [ ]
Agent [0:16]:
    Step: 1
    Location: (3,0)
    Perceptions: [ ]
Agent [0:16]:
    Step: 2
    Location: (3,0)
    Perceptions: [ ]
Agent [0:17]:
    Step: 2
    Location: (1,0)
    Perceptions: [ ]
Agent [0:16]:
    Step: 3
    Location: (4,0)
    Perceptions: [ ]
Agent [0:17]:
    Step: 3
    Location: (0,1)
    Perceptions: [ ]
Agent [0:17]:
    Step: 4
    Location: (1,1)
    Perceptions: [ ]
Agent [0:16]:
    Step: 4
    Location: (5,1)
    Perceptions: [ [1:17] [1:16] ]</code></pre></td>
<td><pre><code>Agent [1:16]:
    Step: 0
    Location: (6,1)
    Perceptions: [ ]
Agent [1:17]:
    Step: 0
    Location: (5,3)
    Perceptions: [ ]
Agent [1:17]:
    Step: 1
    Location: (5,3)
    Perceptions: [ ]
Agent [1:16]:
    Step: 1
    Location: (7,2)
    Perceptions: [ ]
Agent [1:16]:
    Step: 2
    Location: (7,2)
    Perceptions: [ ]
Agent [1:17]:
    Step: 2
    Location: (5,3)
    Perceptions: [ ]
Agent [1:16]:
    Step: 3
    Location: (6,2)
    Perceptions: [ [1:17] ]
Agent [1:17]:
    Step: 3
    Location: (5,3)
    Perceptions: [ [1:16] ]
Agent [1:17]:
    Step: 4
    Location: (5,2)
    Perceptions: [ [0:16] [1:16] ]
Agent [1:16]:
    Step: 4
    Location: (6,2)
    Perceptions: [ [0:16] [1:17] ]</code></pre></td>
</tr>
</table>

Here we present the underlying graphs representations on each process. Squares
represent `GridCells`, and circles represent `GridAgentExamples`. Edge types
are represented as follow:
| Color | Layer |
|-------|-------|
| <div style="width: 40px; height: 20px; background-color: rgba(123,0,255,1.0)"></div> | `LOCATION` |
| <div style="width: 40px; height: 20px; background-color: rgba(0,77,255,1.0)"></div> | `MOVE` |
| <div style="width: 40px; height: 20px; background-color: rgba(0,255,326,1.0)"></div> | `PERCEIVE` |
| <div style="width: 40px; height: 20px; background-color: rgba(0,255,37,1.0)"></div> | `PERCEPTION` |
| <div style="width: 40px; height: 20px; background-color: rgba(255,0,191,1.0)"></div> | `CELL_SUCCESSOR` |

#### Step 0

<table>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
<td><pre><code>Agent [0:16]:
    Step: 0
    Location: (2,0)
    Perceptions: [ ]
Agent [0:17]:
    Step: 0
    Location: (0,1)
    Perceptions: [ ]</code></pre></td>
<td><pre><code>Agent [1:16]:
    Step: 0
    Location: (6,1)
    Perceptions: [ ]
Agent [1:17]:
    Step: 0
    Location: (5,3)
    Perceptions: [ ]</code></pre></td>
</tr>
<tr>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.0.0.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.0.0.png" alt="Grid Example, rank
		0, step 0">
	</a>
	</td>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.1.0.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.1.0.png" alt="Grid Example, rank
		1, step 0">
	</a>
	</td>
</tr>
</table>

In this example, the automatically built Moore range shaped mobility and
perception fields, of size 1, are visible.

> Note
>
> The terminal output shows locations as grid coordinates (e.g. `(5, 3)`) while
> nodes ids are represented on the graph (e.g. `[1, 13]`).

#### Step 1

<table>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
<td><pre><code>Agent [0:17]:
    Step: 1
    Location: (0,1)
    Perceptions: [ ]
Agent [0:16]:
    Step: 1
    Location: (3,0)
    Perceptions: [ ]</code></pre></td>
<td><pre><code>Agent [1:17]:
    Step: 1
    Location: (5,3)
    Perceptions: [ ]
Agent [1:16]:
    Step: 1
    Location: (7,2)
    Perceptions: [ ]</code></pre></td>
</tr>
<tr>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.0.1.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.0.1.png" alt="Grid Example, rank
		0, step 1">
	</a>
	</td>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.1.1.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.1.1.png" alt="Grid Example, rank
		1, step 1">
	</a>
	</td>
</tr>
</table>

- Agents moved, and their perceptions and mobility fields were automatically
updated. Notice that agent `[1, 16]` perceives two grid cells located on the
other process.

#### Step 2
<table>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
<td><pre><code>Agent [0:16]:
    Step: 2
    Location: (3,0)
    Perceptions: [ ]
Agent [0:17]:
    Step: 2
    Location: (1,0)
    Perceptions: [ ]</code></pre></td>
<td><pre><code>Agent [1:16]:
    Step: 2
    Location: (7,2)
    Perceptions: [ ]
Agent [1:17]:
    Step: 2
    Location: (5,3)
    Perceptions: [ ]</code></pre></td>
</tr>
<tr>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.0.2.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.0.2.png" alt="Grid Example, rank
		0, step 2">
	</a>
	</td>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.1.2.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.1.2.png" alt="Grid Example, rank
		1, step 2">
	</a>
	</td>
</tr>
</table>

#### Step 3
<table>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
<td><pre><code>Agent [0:16]:
    Step: 3
    Location: (4,0)
    Perceptions: [ ]
Agent [0:17]:
    Step: 3
    Location: (0,1)
    Perceptions: [ ]</code></pre></td>
<td><pre><code>Agent [1:16]:
    Step: 3
    Location: (6,2)
    Perceptions: [ [1:17] ]
Agent [1:17]:
    Step: 3
    Location: (5,3)
    Perceptions: [ [1:16] ]</code></pre></td>
</tr>
<tr>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.0.3.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.0.3.png" alt="Grid Example, rank
		0, step 3">
	</a>
	</td>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.1.3.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.1.3.png" alt="Grid Example, rank
		1, step 3">
	</a>
	</td>
</tr>
</table>

- `[1, 16]` is now located on a DISTANT `GridCell`, owned by process 1. But
  this is not a problem, since required `GridCells` are automatically imported
  to process 0 to properly build mobility and perception fields, that are **not
  croped**.
- Agents `[1, 16]` and `[1, 17]` are added to each other perceptions set, since
  their are now located on each other perception field.

#### Step 4
<table>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
<td><pre><code>Agent [0:17]:
    Step: 4
    Location: (1,1)
    Perceptions: [ ]
Agent [0:16]:
    Step: 4
    Location: (5,1)
    Perceptions: [ [1:17] [1:16] ]</code></pre></td>
<td><pre><code>Agent [1:17]:
    Step: 4
    Location: (5,2)
    Perceptions: [ [0:16] [1:16] ]
Agent [1:16]:
    Step: 4
    Location: (6,2)
    Perceptions: [ [0:16] [1:17] ]</code></pre></td>
</tr>
<tr>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.0.4.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.0.4.png" alt="Grid Example, rank
		0, step 4">
	</a>
	</td>
	<td>
	<a href="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.1.4.html">
		<img src="/FPMAS/FPMAS/wiki/spatial-model/figures/grid/graph.1.4.png" alt="Grid Example, rank
		1, step 4">
	</a>
	</td>
</tr>
</table>

- `[0,16]` continues to move to `GridCells` located on process 1. This is
  perfectly allowed and unbiased, since from the point of view of the `Agent`
  there is absolutely no difference between `GridCells` on the LOCAL process or
  on any other DISTANT process, as long as they belong to its mobility field.
- Moreover, `[0,16]`, still executed on process 0, now perceives agents
  `[1,16]` and `[1,17]`, even if they are executed on the other process. FPMAS
  still allow them to interact, as described in the [[Agent Interactions]]
  page.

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
