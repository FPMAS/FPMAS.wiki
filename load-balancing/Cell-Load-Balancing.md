# Cell Load Balancing

The
[CellLoadBalancing](https://fpmas.github.io/FPMAS/classfpmas_1_1model_1_1CellLoadBalancing.html)
is not a load balancing algorithm on its own, but relies on an other
[LoadBalancing](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1LoadBalancing.html)
implementation, for example, [[Zoltan]]. It can be applied on any [[Spatial Model]].
The principle of the algorithm is to apply the underlying algorithm only to the
`Cell` network. `Agents` are then partitionned so that they are assigned to the
same process as their location `Cell`.

When the underlying algorithm is applied, the weight of all `Agents` located in a
`Cell` is temporarily added to the location `Cell` weight, so that `Agents` are still
considered by the algorithm.

# Table of Contents

- [Performances and Use Case](#performances-and-use-case)
- [API](#api)
- [Examples](#examples)
  - [Spatial Graph Model](#spatial-graph-model)
  - [Grid Model](#grid-model)

# Performance and Use Case

The advantage of this method is that the underlying load balancing algorithm is
only applied to a sub graph that is usually much smaller than the global graph
including `Agents`, what can significantly reduce the algorithm execution time
while still providing decent results, since `Agents` usually interact directly
in their location `Cell` neighborhood. In the case of `SpatialModels`, if
`ZoltanLoadBalancing` is used as the underlying algorithm, it produces results
as much as good as [[Zoltan]] with a better execution time. However, for
`GridModels`, the [[Grid Load Balancing]] is still more efficient for uniform
models. Since the load balancing algorithm is dynamically applied to the cells,
the `CellLoadBalancing` is suitable for cases where the `Cell` network is
dynamic, or when the distribution of `SpatialAgent` is not uniform. If the
`Cell` network is static and the distribution of `SpatialAgent`s is uniform, the
[[Static Cell Load Balancing]] will probably be much more efficient.


# API

The
[CellLoadBalancing](https://fpmas.github.io/FPMAS/classfpmas_1_1model_1_1CellLoadBalancing.html)
constructor is defined as follows:
```cpp
CellLoadBalancing(
	fpmas::api::communication::MpiCommunicator& comm,
	fpmas::api::model::LoadBalancing& lb
)
```
- `comm`: MPI communicator, e.g. `fpmas::communication::WORLD` or
  `model.getMpiCommunicator()`
- `lb`: Underlying algorithm that will be applied to `Cells`. There is no
  specific restriction on this algorithm.


# Examples
> :bulb: Tip
>
> In the following examples, click on the graph pictures to explore a dynamic
> HTML view of the graph, that notably includes information about edge types.

The following examples use the `ZoltanLoadBalancing` as the underlying
`CellLoadBalancing` algorithm, since its currently the only relevant load
balancing algorithm to apply only to cells. But keep in mind that the Zoltan
usage is not a `CellLoadBalancing` requirement.

## Spatial Graph Model

The following example, available in the [fpmas-examples
repository](https://github.com/FPMAS/fpmas-examples/tree/master/load-balancing),
presents a `CellLoadBalancing` usage based on `ZoltanLoadBalancing` on a graph
based `SpatialModel`. Notice that only the load balancing algorithm definition,
`zoltan_cell`, differs from the [Zoltan example for graph based
model](Zoltan#spatial-graph-model). The generated random graph is notably
exactly the same as for the "pure" `ZoltanLoadBalancing` example.

```cpp
#include "fpmas.h"

FPMAS_DEFINE_GROUPS(AGENT_GROUP);

/**
 * Example spatial agent without any behavior.
 */
struct Agent : public fpmas::model::SpatialAgent<Agent, fpmas::model::GraphCell> {
	// For this example, the Agent does not perceive anything
	static const fpmas::model::VoidRange<fpmas::model::GraphCell> perception_range;
	// This range allows agent to move to neighboring graph cells.
	static const fpmas::model::GraphRange<fpmas::model::GraphCell> move_range;

	FPMAS_MOBILITY_RANGE(move_range);
	FPMAS_PERCEPTION_RANGE(perception_range);
};
FPMAS_DEFAULT_JSON(Agent);

// range initialization
const fpmas::model::VoidRange<fpmas::model::GraphCell> Agent::perception_range;
const fpmas::model::GraphRange<fpmas::model::GraphCell> Agent::move_range(
		// Exludes the current location from the range
		fpmas::model::EXCLUDE_LOCATION
		);

FPMAS_JSON_SET_UP(Agent::JsonBase, fpmas::model::GraphCell::JsonBase);

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(Agent::JsonBase, fpmas::model::GraphCell::JsonBase);

	fpmas::init(argc, argv);
	{
		// Zoltan algorithm
		fpmas::model::ZoltanLoadBalancing zoltan(fpmas::communication::WORLD);
		// Zoltan Cell algorithm
		fpmas::model::CellLoadBalancing zoltan_cell(fpmas::communication::WORLD, zoltan);

		// Model initialized with CellLoadBalancing, so that model.loadBalancingJob() is
		// bound to zoltan_cell
		fpmas::model::SpatialModel<fpmas::synchro::GhostMode, fpmas::model::GraphCell>
			model(zoltan_cell);

		// Defines a group without any behavior
		fpmas::model::IdleBehavior behavior;
		auto& agent_group = model.buildMoveGroup(AGENT_GROUP, behavior);

		// Spatial graph building
		{
			// 2 outgoing edges by agent in average
			fpmas::random::PoissonDistribution<> edge_dist(2);
			fpmas::model::DistributedUniformGraphBuilder graph_builder(edge_dist);

			// Distributed cell builder.
			fpmas::model::DistributedAgentNodeBuilder cell_builder(
					// Group to which cells are added
					model.cellGroup(),
					// TOTAL cell count
					3*model.getMpiCommunicator().getSize(),
					// Function used to allocate cells
					[] () {return new fpmas::model::GraphCell;},
					// MPI communicator
					model.getMpiCommunicator()
					);

			// Builds the cell graph (distributed process)
			graph_builder.build(
					cell_builder, fpmas::api::model::CELL_SUCCESSOR, model.graph()
					);
			// Required synchronization to enable GraphRange usage
			fpmas::model::GraphRange<fpmas::model::GraphCell>::synchronize(model);
		}

		// Spatial agents initialization
		{
			// A mapping that uniformly distribute agents among previously
			// built cells
			fpmas::model::UniformAgentMapping mapping(
					model.getMpiCommunicator(), model.cellGroup(),
					2*model.getMpiCommunicator().getSize() // TOTAL agent count
					);

			// Builds spatial agents (distributed process)
			fpmas::model::SpatialAgentBuilder<fpmas::model::GraphCell>().build(
					model, {agent_group},
					[] () {return new Agent;},
					mapping
					);
		}

		// Schedules Zoltan load balancing at each iteration
		model.scheduler().schedule(0, 1, model.loadBalancingJob());
		// Run 5 iterations
		model.runtime().run(5);
	}
	fpmas::finalize();
}
```

Running the example on 4 processes might produce the following partitioning:
<table>
<tr> <th colspan=2> Global Graph </th> </tr>
<tr> <td colspan=2> 
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-cell-spatial-graph/zoltan-cell-spatial-graph.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-cell-spatial-graph/zoltan-cell-spatial-graph.png" alt="Zoltan Cell global Spatial Graph Example">
	</a>
</td></tr>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-cell-spatial-graph/zoltan-cell-spatial-graph.0.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-cell-spatial-graph/zoltan-cell-spatial-graph.0.png" alt="Zoltan Cell Spatial Graph Example, rank 0">
	</a>
	</td>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-cell-spatial-graph/zoltan-cell-spatial-graph.1.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-cell-spatial-graph/zoltan-cell-spatial-graph.1.png" alt="Zoltan Cell Spatial Graph Example, rank 1">
	</a>
	</td>
</tr>
<tr>
	<th> Rank 2 </th>
	<th> Rank 3 </th>
</tr>
<tr>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-cell-spatial-graph/zoltan-cell-spatial-graph.2.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-cell-spatial-graph/zoltan-cell-spatial-graph.2.png" alt="Zoltan Cell Spatial Graph Example, rank 2">
	</a>
	</td>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-cell-spatial-graph/zoltan-cell-spatial-graph.3.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-cell-spatial-graph/zoltan-cell-spatial-graph.3.png" alt="Zoltan Cell Spatial Graph Example, rank 3">
	</a>
	</td>
</tr>
</table>

Contrary to the [[Zoltan]] example, `Agents` are systematically associated to
the same process as their location `Cell`.


## Grid Model

The following example, available in the [fpmas-examples
repository](https://github.com/FPMAS/fpmas-examples/tree/master/load-balancing),
presents a `CellLoadBalancing` usage based on `ZoltanLoadBalancing` on a
`GridModel`. Notice that only the load balancing algorithm definition,
`zoltan_cell`, differs from the [Zoltan example for graph based
model](Zoltan#spatial-graph-model).

```cpp
#include "fpmas.h"

FPMAS_DEFINE_GROUPS(AGENT_GROUP);

/**
 * Example spatial agent without any behavior.
 */
struct Agent : public fpmas::model::GridAgent<Agent> {
	// For this example, the Agent does not perceive anything
	static const fpmas::model::VoidRange<fpmas::model::GridCell> perception_range;
	// This range allows agent to move to cells in the Von Neumann neighborhood.
	static const fpmas::model::VonNeumannRange<fpmas::model::VonNeumannGrid<>> move_range;

	FPMAS_PERCEPTION_RANGE(perception_range);
	FPMAS_MOBILITY_RANGE(move_range);
};
// Range initialization
const fpmas::model::VoidRange<fpmas::model::GridCell> Agent::perception_range;
const fpmas::model::VonNeumannRange<fpmas::model::VonNeumannGrid<>> Agent::move_range(1);

FPMAS_DEFAULT_JSON(Agent);

FPMAS_JSON_SET_UP(Agent::JsonBase, fpmas::model::GridCell::JsonBase);

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(Agent::JsonBase, fpmas::model::GridCell::JsonBase);

	fpmas::init(argc, argv);
	{
		// Zoltan algorithm
		fpmas::model::ZoltanLoadBalancing zoltan(fpmas::communication::WORLD);
		// Zoltan Cell algorithm
		fpmas::model::CellLoadBalancing zoltan_cell(fpmas::communication::WORLD, zoltan);


		// Grid Model initialized with zoltan, so that model.loadBalancingJob()
		// is bound to Zoltan
		fpmas::model::GridModel<fpmas::synchro::GhostMode> model(zoltan_cell);

		// Initializes a group without behavior
		fpmas::model::IdleBehavior behavior;
		auto& agent_group = model.buildMoveGroup(AGENT_GROUP, behavior);

		// Builds a 5x5 VonNeumann Grid (distributed process)
		fpmas::model::VonNeumannGrid<>::Builder(5, 5)
			.build(model);

		// Uniformly distributes 10 agents on the 5x5 grid
		fpmas::model::UniformGridAgentMapping agent_mapping(5, 5, 10);
		// Builds and initializes agents (distributed process)
		fpmas::model::GridAgentBuilder<>().build(
				model, {agent_group}, [] () {return new Agent;}, agent_mapping
				);

		// Schedules Zoltan load balancing at each iteration
		model.scheduler().schedule(0, 1, model.loadBalancingJob());
		// Run 5 iterations
		model.runtime().run(5);
	}
	fpmas::finalize();
}
```

<table>
<tr> <th colspan=2> Global Graph </th> </tr>
<tr> <td colspan=2> 
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-cell-grid/zoltan-cell-grid.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-cell-grid/zoltan-cell-grid.png" alt="Zoltan Cell global Grid Example">
	</a>
</td></tr>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-cell-grid/zoltan-cell-grid.0.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-cell-grid/zoltan-cell-grid.0.png" alt="Zoltan Cell Grid Example, rank 0">
	</a>
	</td>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-cell-grid/zoltan-cell-grid.1.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-cell-grid/zoltan-cell-grid.1.png" alt="Zoltan Cell Grid Example, rank 1">
	</a>
	</td>
</tr>
<tr>
	<th> Rank 2 </th>
	<th> Rank 3 </th>
</tr>
<tr>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-cell-grid/zoltan-cell-grid.2.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-cell-grid/zoltan-cell-grid.2.png" alt="Zoltan Cell Grid Example, rank 2">
	</a>
	</td>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-cell-grid/zoltan-cell-grid.3.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-cell-grid/zoltan-cell-grid.3.png" alt="Zoltan Cell Grid Example, rank 3">
	</a>
	</td>
</tr>
</table>

