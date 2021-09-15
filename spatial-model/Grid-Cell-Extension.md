# Grid Cell Extension

Assigning behaviors not only to agents but also to the environment is a common
practice in the Multi-Agent modeling field. Since `Cells` in FPMAS are
themselves `Agents`, it is very easy to do so.

The example presented here is largely based on the [[Grid Based Spatial Model]]
example, but extends the default `GridCell` class to assign a behavior to the
environment.

- [Get Started](#get-started)
- [Extending the GridCell class](#extending-the-gridcell-class)
- [Building a Grid](#building-a-grid)
- [Grid Cell Behavior](#grid-cell-behavior)
- [Grid Agent Definition](#grid-agent-definition)
- [Grid Agent Behavior](#grid-agent-behavior)
- [Example Execution](#example-execution)
- [Conclusion](#conclusion)

# Get Started

A new FPMAS project configuration can be initialized as described in the [[Get
Started]] section.

# Extending the GridCell class

In the [[Grid Based Spatial Model]] example, default ready-to-use `GridCells`
was used. Here, our objective is to extend the `GridCell` type in order to
associate it to data fields and behaviors, for example to _grow_ a certain
value at each time step.

To do so, we need to define a new `GrowingGridCell` as follows, extending the
`GridCellBase` class:
```cpp
/* agents.h */

#include "fpmas.h"

using namespace fpmas::model;

class GrowingGridCell : public GridCellBase<GrowingGridCell> {

	public:
		// Imports constructors (required)
		using GridCellBase<GrowingGridCell>::GridCellBase;

}
```

It is possible to add data fields and methods to our `GrowingGridCell`:
```cpp
/* agents.h */

#include "fpmas.h"

using namespace fpmas::model;

class GrowingGridCell : public GridCellBase<GrowingGridCell> {
	private:
		int value;

	public:
		// Imports constructors (required)
		using GridCellBase<GrowingGridCell>::GridCellBase;

		/**
		 * Default constructor.
		 */
		GrowingGridCell() : GrowingGridCell(0) {}
		/**
		 * GrowingGridCell constructor.
		 */
		GrowingGridCell(int value) : value(value) {}

		/**
		 * GrowingGridCell behavior.
		 *
		 * Increments internal value by 1.
		 */
		void grow();

		/**
		 * Sets internal value to 0.
		 */
		void clear();

		static void to_json(nlohmann::json& j, const GrowingGridCell* cell);
		static GrowingGridCell* from_json(const nlohmann::json& j);
};
```
```cpp
/* agents.cpp */

#include "agents.h"

void GrowingGridCell::to_json(nlohmann::json &j, const GrowingGridCell *cell) {
	j = cell->value;
}

GrowingGridCell* GrowingGridCell::from_json(const nlohmann::json &j) {
	return new GrowingGridCell(j.get<int>());
}

void GrowingGridCell::grow() {
	std::cout
		<< "Step " << this->model()->runtime().currentDate() << ": "
		<< "Growing " << this->location() << " (value: " << this->value << ")"
		<< std::endl;
	this->value++;
}

void GrowingGridCell::clear() {
	this->value = 0;
}
```

Since our `GrowingGridCell` contains some data fields, it is required to define
JSON serialization rules, as explained in the [[Agent Serialization]] page.

No other particular restrictions are necessary to define a custom `GridCell`
type.

# Building a Grid

The model set up and grid building process is similar to what is explained in
[[Grid Based Spatial Model]]. But this time, we need to specify that the custom
`GrowingGridCell` will be used instead of the default `GridCell`:
```cpp
/* main.cpp */

#include "agents.h"

using fpmas::synchro::HardSyncMode;

#define AGENT_TYPES GrowingGridCell::JsonBase

FPMAS_JSON_SET_UP(AGENT_TYPES);

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(AGENT_TYPES);

	fpmas::init(argc, argv);
	{
		// GridModel using GrowingGridCell as cells
		GridModel<HardSyncMode, GrowingGridCell> model;

		// The VonNeumannGridBuilder will build GrowingGridCell instances
		VonNeumannGridBuilder<GrowingGridCell> grid_builder(
				3*model.getMpiCommunicator().getSize(), // width
				3 // height
				);
		// Builds the grid
		grid_builder.build(model);
	}
	fpmas::finalize();
}
```

# Grid Cell Behavior

The purpose of this example is to assign behaviors to cells. Since
`GrowingGridCell` are regular FPMAS `Agents`, behaviors can be defined easily.

```cpp
/* main.cpp */

#include "agents.h"

using fpmas::synchro::HardSyncMode;

#define AGENT_TYPES GrowingGridCell::JsonBase

FPMAS_JSON_SET_UP(AGENT_TYPES);

FPMAS_DEFINE_GROUPS(GROW);

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(AGENT_TYPES);

	fpmas::init(argc, argv);
	{
		// GridModel using GrowingGridCell as cells
		GridModel<HardSyncMode, GrowingGridCell> model;

		// The VonNeumannGridBuilder will build GrowingGridCell instances
		VonNeumannGridBuilder<GrowingGridCell> grid_builder(
				3*model.getMpiCommunicator().getSize(), // width
				3 // height
				);

		// GrowingGridCell behavior
		fpmas::model::Behavior<GrowingGridCell> grow_behavior {
			&GrowingGridCell::grow
		};
		// Cell group associated to the grow behavior
		auto& grow_group = model.buildGroup(GROW, grow_behavior);
		// Builds the grid and adds cells to `grow_group`
		grid_builder.build(model, {grow_group});


		model.scheduler().schedule(0.1, 1, grow_group.jobs());

		model.runtime().run(5);
	}
	fpmas::finalize();
}
```

For convenience, a `GroupList` can be specified to the
`VonNeumannGridBuilder::build()` method:
```cpp
grid_builder.build(model, {g1, g2, ...});
```

# Grid Agent Definition

`Agents` can be defined extending the `GridAgent` class, but it must be
specified that the `Agent` will be moving on `GrowingGridCells`:

```cpp
/* agents.h */

#include "fpmas.h"

using namespace fpmas::model;

...

class EatingGridAgent : public GridAgent<EatingGridAgent, GrowingGridCell> {
	private:
		static const VonNeumannRange<VonNeumannGrid<GrowingGridCell>> mobility_range;
		static const VonNeumannRange<VonNeumannGrid<GrowingGridCell>> perception_range;

	public:
		EatingGridAgent() : GridAgent<EatingGridAgent, GrowingGridCell>(
				mobility_range, perception_range
				) {}
};

FPMAS_DEFAULT_JSON(EatingGridAgent);
```
```cpp
/* agents.cpp */

# include "agents.h"

...

const VonNeumannRange<VonNeumannGrid<GrowingGridCell>> EatingGridAgent::mobility_range(1);
const VonNeumannRange<VonNeumannGrid<GrowingGridCell>> EatingGridAgent::perception_range(0);
```

- The `GrowingGridCell` must also be specified in the `VonNeumannGrid`
  parameter for the `VonNeumannRange`.
- No data field needs to be defined in `EatingGridAgent`, so
  `FPMAS_DEFAULT_JSON` can be used.
- The purpose of this agent is to `clear()` the cell on which they are located.
  In consequence, we define a `perception_range` with a radius of 0, meaning
  the agent only perceives things in its location (what is not even necessary,
  since the agent does not need to perceive other agents, and the location cell
  is always accessible through the `SpatialAgent::locationCell()`).
- The `mobility_range` is defined as a `VonNeumannRange` of radius 1.
- A `MooreGrid` could eventually be used instead of the `VonNeumannGrid`, as
  explained in the [[Grid Based Spatial Model]] tutorial (even if its useless
  in this case). In any case, the custom `GrowingGridCell` must be specified as
  the grid type template argument.

# Grid Agent Behavior

We define the `eat()` action of `EatingGridAgent` as follows:
1. `clear()` the current `locationCell()`
2. Move to a random cell in the `mobilityField()`

```cpp
/* agents.h */

...

class EatingGridAgent : public GridAgent<EatingGridAgent, GrowingGridCell> {
	private:
		static const VonNeumannRange<VonNeumannGrid<GrowingGridCell>> mobility_range;
		static const VonNeumannRange<VonNeumannGrid<GrowingGridCell>> perception_range;

	public:
		/**
		 * Default constructor.
		 */
		EatingGridAgent() : GridAgent<EatingGridAgent, GrowingGridCell>(
				mobility_range, perception_range
				) {}

		/**
		 * EatingGridAgent behavior.
		 */
		void eat();
};

FPMAS_DEFAULT_JSON(EatingGridAgent);
```
```cpp
/* agents.cpp */

#include "agents.h"

...

void EatingGridAgent::eat() {
	std::cout
		<< "Step " << this->model()->runtime().currentDate() << ": "
		<< this->node()->getId() << " eats " << this->locationCell()->location() << "."
		<< std::endl;

	auto cell = this->locationCell();
	{
		AcquireGuard acq(cell);
		cell->clear();
	}
	this->moveTo(this->mobilityField().random());
}
```

As explained in [[Agent Interactions]], the `cell` must be acquired in order to
be modified (here, `cell->value` is set to 0). Notice that there is nothing
specific about interactions between `SpatialAgents` and `Cells`, since `Cells`
are regular FPMAS agents.

Since the `HardSyncMode` is used, modifications will be committed even if
`cell` is not executed on the same process than the current agent. Moreover,
this prevent conflicts since several `EatingGridAgents` might try to
simultaneously `clear()` the same `cell`.

`EatingGridAgents` can then be registered and initialized in `main.cpp`:
```cpp
/* main.cpp */

#include "agents.h"

using fpmas::synchro::HardSyncMode;

#define AGENT_TYPES GrowingGridCell::JsonBase, EatingGridAgent::JsonBase

FPMAS_JSON_SET_UP(AGENT_TYPES);

FPMAS_DEFINE_GROUPS(GROW, EAT);

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(AGENT_TYPES);

	fpmas::init(argc, argv);
	{
		// GridModel using GrowingGridCell as cells
		GridModel<HardSyncMode, GrowingGridCell> model;

		// The VonNeumannGridBuilder will build GrowingGridCell instances
		VonNeumannGridBuilder<GrowingGridCell> grid_builder(
				3*model.getMpiCommunicator().getSize(), // width
				3 // height
				);

		// GrowingGridCell behavior
		fpmas::model::Behavior<GrowingGridCell> grow_behavior {
			&GrowingGridCell::grow
		};
		// Cell group associated to the grow behavior
		auto& grow_group = model.buildGroup(GROW, grow_behavior);
		// Builds the grid and adds cells to `grow_group`
		grid_builder.build(model, {grow_group});

		// GridAgentExample behavior
		fpmas::model::Behavior<EatingGridAgent> eat_behavior {
			&EatingGridAgent::eat
		};
		// Builds a new MoveAgentGroup associated to move_behavior
		auto& eat_group = model.buildMoveGroup(EAT, eat_behavior);

		// Random uniform mapping for the built grid
		UniformGridAgentMapping mapping(
				grid_builder.width(), grid_builder.height(), // Grid size
				2*model.getMpiCommunicator().getSize() // Agent count
				);
		// Build agent instances with a `new GridAgentExample` statement
		DefaultSpatialAgentFactory<EatingGridAgent> factory;
		// Initializes GridAgentExamples on the grid (distributed process)
		GridAgentBuilder<GrowingGridCell>().build(
				model, {eat_group}, factory, mapping
				);

		model.scheduler().schedule(0.1, 1, grow_group.jobs());
		model.scheduler().schedule(0.2, 1, eat_group.jobs());

		model.runtime().run(5);
	}
	fpmas::finalize();
}
```

- The `eat_behavior` must be associated to a `MoveAgentGroup`, built with
  `SpatialModel::buildMoveGroup()`, since a `moveTo()` operation is applied in
  the `eat()` behavior.
- The distributed agent initialization process is the same as described in
  [Grid Model](/FPMAS/FPMAS/wiki/Grid-Model#gridagents-initialization), except
  that the `GrowingGridCell` type must be specified when required.

# Example Execution

The execution of this example won't be detailed, since it does not add many new
concepts compared to the example already presented in [[Grid Based Spatial
Model]]. Here still the terminal output for the execution on two processes,
that shows how the `GrowingGridCell` behavior is executed:

<table>
<tr><th>Rank 0</th><th>Rank 1</th></tr>
<tr>
<td><pre><code>
Step 0: Growing (0,1) (value: 0)
Step 0: Growing (2,0) (value: 0)
Step 0: Growing (1,1) (value: 0)
Step 0: Growing (0,2) (value: 0)
Step 0: Growing (1,0) (value: 0)
Step 0: Growing (2,1) (value: 0)
Step 0: Growing (2,2) (value: 0)
Step 0: Growing (0,0) (value: 0)
Step 0: Growing (1,2) (value: 0)
Step 0: [0:10] eats (0,1).
Step 0: [0:9] eats (1,0).
Step 1: Growing (2,2) (value: 1)
Step 1: Growing (2,1) (value: 1)
Step 1: Growing (0,2) (value: 1)
Step 1: Growing (1,1) (value: 1)
Step 1: Growing (0,1) (value: 0)
Step 1: Growing (1,2) (value: 1)
Step 1: Growing (2,0) (value: 1)
Step 1: Growing (1,0) (value: 0)
Step 1: Growing (0,0) (value: 1)
Step 1: [0:10] eats (0,2).
Step 1: [0:9] eats (1,0).
Step 2: Growing (1,1) (value: 2)
Step 2: Growing (1,2) (value: 2)
Step 2: Growing (0,1) (value: 1)
Step 2: Growing (1,0) (value: 0)
Step 2: Growing (2,2) (value: 2)
Step 2: Growing (0,0) (value: 2)
Step 2: Growing (2,0) (value: 2)
Step 2: Growing (2,1) (value: 2)
Step 2: Growing (0,2) (value: 0)
Step 2: [0:9] eats (1,0).
Step 2: [0:10] eats (1,2).
Step 3: Growing (0,0) (value: 3)
Step 3: Growing (1,0) (value: 0)
Step 3: Growing (2,0) (value: 3)
Step 3: Growing (0,1) (value: 2)
Step 3: Growing (1,1) (value: 3)
Step 3: Growing (2,1) (value: 3)
Step 3: Growing (2,2) (value: 3)
Step 3: Growing (1,2) (value: 0)
Step 3: Growing (0,2) (value: 1)
Step 3: [0:9] eats (2,0).
Step 3: [0:10] eats (0,2).
Step 4: Growing (2,0) (value: 0)
Step 4: Growing (0,0) (value: 4)
Step 4: Growing (0,1) (value: 3)
Step 4: Growing (1,0) (value: 1)
Step 4: Growing (1,1) (value: 4)
Step 4: Growing (0,2) (value: 0)
Step 4: Growing (2,1) (value: 4)
Step 4: Growing (2,2) (value: 4)
Step 4: Growing (1,2) (value: 1)
Step 4: [0:9] eats (3,0).
Step 4: [0:10] eats (0,1).
</code></pre></td>
<td><pre><code>
Step 0: Growing (3,1) (value: 0)
Step 0: Growing (5,0) (value: 0)
Step 0: Growing (4,1) (value: 0)
Step 0: Growing (3,2) (value: 0)
Step 0: Growing (4,0) (value: 0)
Step 0: Growing (5,1) (value: 0)
Step 0: Growing (5,2) (value: 0)
Step 0: Growing (3,0) (value: 0)
Step 0: Growing (4,2) (value: 0)
Step 0: [1:10] eats (4,2).
Step 0: [1:9] eats (4,0).
Step 1: Growing (5,2) (value: 1)
Step 1: Growing (5,1) (value: 1)
Step 1: Growing (3,2) (value: 1)
Step 1: Growing (4,1) (value: 1)
Step 1: Growing (3,1) (value: 1)
Step 1: Growing (4,2) (value: 0)
Step 1: Growing (5,0) (value: 1)
Step 1: Growing (4,0) (value: 0)
Step 1: Growing (3,0) (value: 1)
Step 1: [1:10] eats (3,2).
Step 1: [1:9] eats (4,0).
Step 2: Growing (4,1) (value: 2)
Step 2: Growing (4,2) (value: 1)
Step 2: Growing (3,1) (value: 2)
Step 2: Growing (4,0) (value: 0)
Step 2: Growing (5,2) (value: 2)
Step 2: Growing (3,0) (value: 2)
Step 2: Growing (5,0) (value: 2)
Step 2: Growing (5,1) (value: 2)
Step 2: Growing (3,2) (value: 0)
Step 2: [1:9] eats (4,0).
Step 2: [1:10] eats (3,2).
Step 3: Growing (3,0) (value: 3)
Step 3: Growing (4,0) (value: 0)
Step 3: Growing (5,0) (value: 3)
Step 3: Growing (3,1) (value: 3)
Step 3: Growing (4,1) (value: 3)
Step 3: Growing (5,1) (value: 3)
Step 3: Growing (5,2) (value: 3)
Step 3: Growing (4,2) (value: 2)
Step 3: Growing (3,2) (value: 0)
Step 3: [1:9] eats (5,0).
Step 3: [1:10] eats (3,2).
Step 4: Growing (5,0) (value: 0)
Step 4: Growing (3,0) (value: 4)
Step 4: Growing (3,1) (value: 4)
Step 4: Growing (4,0) (value: 1)
Step 4: Growing (4,1) (value: 4)
Step 4: Growing (3,2) (value: 0)
Step 4: Growing (5,1) (value: 4)
Step 4: Growing (5,2) (value: 4)
Step 4: Growing (4,2) (value: 3)
Step 4: [1:9] eats (5,0).
Step 4: [1:10] eats (3,2).
</code></pre></td>
</tr>
</table>

# Conclusion

This tutorial shows how to assign custom behaviors to `GridCells`, and how
`GridAgents` can interact with them. Considering the previous [[Grid Based
Spatial Model]] tutorial, it has now been shown how FPMAS can be used to define
generic spatial Multi-Agent models and execute them on distributed
architectures, while the user is not required to directly consider the
distributed aspect of the problem.
