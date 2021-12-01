# Zoltan Load Balancing

[Zoltan](https://github.com/sandialabs/Zoltan) is a distributed graph
partitioning library. The purpose of graph partitioning is to balance the total
node weight on each process while minimizing communication across processes.

`Zoltan` can be applied to an FPMAS model thanks to the
[ZoltanLoadBalancing](https://fpmas.github.io/FPMAS/classfpmas_1_1graph_1_1ZoltanLoadBalancing.html)
class.

A specificity of the Zoltan algorithm is that it can take into account the
migration costs between processes when dynamically computing new partitions.

# Table of Contents

- [Performances and Use Case](#performances-and-use-case)
- [API](#api)
- [Examples](#examples)
  - [Graph Based Model](#graph-based-model)
  - [Spatial Graph Model](#spatial-graph-model)
  - [Grid Model](#grid-model)
- [Edge and Node weights (advanced)](#edge-and-node-weights-(advanced))


# Performance and Use Case

Since this algorithm works on the global set of nodes without any distinction
on the actual node content, it can be applied natively on **any FPMAS model**.
A few specific examples are presented below to illustrate the algorithm usage
and results.

However, even if Zoltan provides an high quality load balancing for any model,
its computation time is relatively heavy, especially when the algorithm is
applied at each iteration.

Zoltan is still the best choice for purely graph based models (FPMAS does not
really provide other solutions for those models anyway), especially if the
model graph is static: in this case, Zoltan only needs to be applied at the
beginning of the simulation so its execution cost does not have much impact.

However, for `SpatialModels` or `GridModels`, [[Cell Load Balancing]] or [[Grid
Load Balancing]] might be more efficient in some cases.


# API
The
[ZoltanLoadBalancing](https://fpmas.github.io/FPMAS/classfpmas_1_1graph_1_1ZoltanLoadBalancing.html)
constructor is defined as follows:
```cpp
ZoltanLoadBalancing(
	fpmas::communication::MpiCommunicatorBase& comm,
	int lb_period = 1
)
```
- `comm`: MPI communicator implementation, that provides access to a concrete
	`MPI_Comm` instance, e.g. `fpmas::communication::WORLD` (a generic
	`api::communication::MpiCommunicator` instance such as
	`model.getMpiCommunicator()` can't be passed to Zoltan)
- `lb_period`: The period, in simulation ticks, at which Zoltan will be
	applied. This is only an indication used by Zoltan to optimize dynamic
	load-balancing. This is **not** related to the scheduling of the algorithm
	performed with the `model.scheduler()` (see example below).

# Examples
> :bulb: Tip
>
> In the following examples, click on the graph pictures to explore a dynamic
> HTML view of the graph, that notably includes information about edge types.

## Graph Based Model

The following example, available in the [fpmas-examples
repository](https://github.com/FPMAS/fpmas-examples/tree/master/load-balancing),
shows the Zoltan usage for a random graph based model.

```cpp
/* zoltan-graph.cpp */

#include "fpmas.h"


FPMAS_DEFINE_GROUPS(AGENT_GROUP);
FPMAS_DEFINE_LAYERS(AGENT_LAYER);

// Example empty Agent
struct Agent : public fpmas::model::AgentBase<Agent> {
};
FPMAS_DEFAULT_JSON(Agent);

FPMAS_JSON_SET_UP(Agent);

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(Agent);

	fpmas::init(argc, argv);
	{
		// Zoltan algorithm
		fpmas::model::ZoltanLoadBalancing zoltan(fpmas::communication::WORLD);
		// Model initialized with zoltan, so that model.loadBalancingJob() is
		// bound to Zoltan
		fpmas::model::Model<fpmas::synchro::GhostMode> model(zoltan);

		// Defines a group without any behavior
		auto& group = model.buildGroup(AGENT_GROUP);

		// 2 outgoing edges by agent in average
		fpmas::random::PoissonDistribution<> edge_dist(2);
		fpmas::model::DistributedUniformGraphBuilder graph_builder(edge_dist);

		// Distributed builder. In total, 3 Agent by process are built.
		fpmas::model::DistributedAgentNodeBuilder node_builder(
				group, 3*model.getMpiCommunicator().getSize(),
				[] () {return new Agent;}, model.getMpiCommunicator()
				);

		// Builds the graph (distributed process)
		graph_builder.build(node_builder, AGENT_LAYER, model.graph());

		// Schedules Zoltan load balancing at each iteration
		model.scheduler().schedule(0, 1, model.loadBalancingJob());

		model.runtime().run(5);
	}
	fpmas::finalize();
}
```

Running the example on 4 processes might produce the following partitioning:
<table>
<tr> <th colspan=2> Global Graph </th> </tr>
<tr> <td colspan=2> 
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-graph/zoltan-graph.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-graph/zoltan-graph.png" alt="Zoltan global Graph Example">
	</a>
</td></tr>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-graph/zoltan-graph.0.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-graph/zoltan-graph.0.png" alt="Zoltan Graph Example, rank 0">
	</a>
	</td>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-graph/zoltan-graph.1.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-graph/zoltan-graph.1.png" alt="Zoltan Graph Example, rank 1">
	</a>
	</td>
</tr>
<tr>
	<th> Rank 2 </th>
	<th> Rank 3 </th>
</tr>
<tr>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-graph/zoltan-graph.2.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-graph/zoltan-graph.2.png" alt="Zoltan Graph Example, rank 2">
	</a>
	</td>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-graph/zoltan-graph.3.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-graph/zoltan-graph.3.png" alt="Zoltan Graph Example, rank 3">
	</a>
	</td>
</tr>
</table>

## Spatial Graph Model

The following example, available in the [fpmas-examples
repository](https://github.com/FPMAS/fpmas-examples/tree/master/load-balancing),
shows the Zoltan usage for a spatial graph based model. In this type of models,
`Agents` are moving on a Cell network. The current location of an agent is
represented by a link on the `LOCATION` layer. The Cell network is an arbitrary
graph, linked on the `CELL_SUCCESSOR` layer. See [[Spatial-Model]] for more
information.

For the purpose of the example, `Agents` are not really moving in the graph. But
in a real world example, Zoltan can be applied dynamically to balance the graph
as `Agents` move during the simulation. Since Zoltan is a generic graph
partitioning algorithm, it can efficiently deal with simulations where agents
are concentrated on a part of the space, keeping the graph balanced among
processes.

Zoltan can be applied to the global graph, even if this does **not guarantee**
that each Agent is located on the same process than its location `Cell`.

```cpp
#include "fpmas.h"

FPMAS_DEFINE_GROUPS(AGENT_GROUP);

struct Agent : public fpmas::model::SpatialAgent<Agent, fpmas::model::GraphCell> {
	// For this example, the Agent does not perceive anything
	static fpmas::model::VoidRange<fpmas::model::GraphCell> perception_range;
	// This range allows agent to move to neighboring graph cells.
	static fpmas::model::GraphRange<fpmas::model::GraphCell> move_range;

	FPMAS_MOBILITY_RANGE(move_range);
	FPMAS_PERCEPTION_RANGE(perception_range);
};
FPMAS_DEFAULT_JSON(Agent);

// range initialization
fpmas::model::VoidRange<fpmas::model::GraphCell> Agent::perception_range;
fpmas::model::GraphRange<fpmas::model::GraphCell> Agent::move_range;

FPMAS_JSON_SET_UP(Agent::JsonBase, fpmas::model::GraphCell::JsonBase);

int main(int argc, char** argv) {
	FPMAS_REGISTER_AGENT_TYPES(Agent::JsonBase, fpmas::model::GraphCell::JsonBase);

	fpmas::init(argc, argv);
	{
		// Zoltan algorithm
		fpmas::model::ZoltanLoadBalancing zoltan(fpmas::communication::WORLD);
		// Model initialized with zoltan, so that model.loadBalancingJob() is
		// bound to Zoltan
		fpmas::model::SpatialModel<fpmas::synchro::GhostMode, fpmas::model::GraphCell>
			model(zoltan);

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

		model.runtime().run(5);
	}
	fpmas::finalize();
}
```

<table>
<tr> <th colspan=2> Global Graph </th> </tr>
<tr> <td colspan=2> 
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-spatial-graph/zoltan-spatial-graph.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-spatial-graph/zoltan-spatial-graph.png" alt="Zoltan global Spatial Graph Example">
	</a>
</td></tr>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-spatial-graph/zoltan-spatial-graph.0.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-spatial-graph/zoltan-spatial-graph.0.png" alt="Zoltan Spatial Graph Example, rank 0">
	</a>
	</td>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-spatial-graph/zoltan-spatial-graph.1.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-spatial-graph/zoltan-spatial-graph.1.png" alt="Zoltan Spatial Graph Example, rank 1">
	</a>
	</td>
</tr>
<tr>
	<th> Rank 2 </th>
	<th> Rank 3 </th>
</tr>
<tr>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-spatial-graph/zoltan-spatial-graph.2.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-spatial-graph/zoltan-spatial-graph.2.png" alt="Zoltan Spatial Graph Example, rank 2">
	</a>
	</td>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-spatial-graph/zoltan-spatial-graph.3.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-spatial-graph/zoltan-spatial-graph.3.png" alt="Zoltan Spatial Graph Example, rank 3">
	</a>
	</td>
</tr>
</table>

## Grid Model

Even if a generic graph load balancing algorithm such as Zoltan is not the most
intuitive choice to partition a grid based environment, since Grid models are a
subset of Graph based spatial model, it is still possible to apply Zoltan to
them. In the case of uniform agent partitioning, experimental and theoretical
results show that the [[Grid Load Balancing]] is generally more efficient.
However, the Zoltan load balancing can be useful when `Agents` are concentrated
on specific places of the environment. As with the spatial graph cases, there
is **no guarantee** that `Agents` will be located on the same process as their
location Cell.

The following example, available in the [fpmas-examples
repository](https://github.com/FPMAS/fpmas-examples/tree/master/load-balancing),
shows the Zoltan usage for a grid based model. For the purpose of the example,
no behavior is associated to `Agents`, so they don't really move on the grid.

<table>
<tr> <th colspan=2> Global Graph </th> </tr>
<tr> <td colspan=2> 
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-grid/zoltan-grid.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-grid/zoltan-grid.png" alt="Zoltan global Grid Example">
	</a>
</td></tr>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-grid/zoltan-grid.0.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-grid/zoltan-grid.0.png" alt="Zoltan Grid Example, rank 0">
	</a>
	</td>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-grid/zoltan-grid.1.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-grid/zoltan-grid.1.png" alt="Zoltan Grid Example, rank 1">
	</a>
	</td>
</tr>
<tr>
	<th> Rank 2 </th>
	<th> Rank 3 </th>
</tr>
<tr>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-grid/zoltan-grid.2.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-grid/zoltan-grid.2.png" alt="Zoltan Grid Example, rank 2">
	</a>
	</td>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/zoltan-grid/zoltan-grid.3.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/zoltan-grid/zoltan-grid.3.png" alt="Zoltan Grid Example, rank 3">
	</a>
	</td>
</tr>
</table>


# Edge and Node weights (advanced)

Weights considered for nodes and edges can be accessed through the following
methods:
- [Node::setWeight(float)](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Node.html#a38478627243ff2f95ad86cf2eeeae24a)
- [Node::getWeight()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Node.html#a62d1c0934c0b8f364b96a776ee9d2008)
- [Edge::setWeight(float)](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Edge.html#ab67d88ab59fa041c8bd8e1320b57e124)
- [Edge::getWeight()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Edge.html#aff73770c43ab756722d88fcc46d0de65)

Moreover, the `Agent` node can be accessed with
[Agent::node()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1Agent.html#ab805bc1280df495baeb6d62cdc2e3aff).

Currently, no edge weight synchronization is provided natively. So when an edge
is `DISTANT` (i.e. its source and target nodes are not owned by the same
process), the edge weight should manually be set on the two processes where it
is represented. Moreover, each node weight must be set by the process that own
the node, i.e. where the node is `LOCAL`.

Zoltan directly uses those weights to distribute the model. By default, all
nodes and edges weights are `1.0`. Notice that such default weights already
produce a consistent and relatively efficient load balancing using Zoltan.

However, more relevant weights can be set for optimization purpose.

How to determine those weights is not an exact science. However, some
guidelines might be provided.

The node and edge weights theoretically represent two unrelated measures:
- Node weight: proportional to the internal Agent execution time
- Edge weight: proportional to the communication time along the edge

Notice that all those values are relative, i.e. node and edge weights have
meaning only when compared to other nodes and edges weights, what allows an
arbitrary unit usage to specify weights, as long as all nodes use the same unit
and all edges uses the same potentially unrelated unit.

The node weight is very application dependent, and depends on the relative
complexity of `Agents`. For example, a weight of `0.0` might be associated to all
Cells if no specific behavior are associated to cells, while the default weight
is preserved for `Agents`. The Agent weights might also be proportional to the
number of `Behaviors` scheduled at each iteration of the model.

It might be intuitive to think that communication time along edges are
proportional to the size of messages exchanged. However, communication times
within high speed Ethernet networks in computing clusters are generally
negligible compared to the data serialization time, that itself weakly depends
on the size of data to serialize (assuming there is no significant differences
between Agent pack sizes). In consequence, it seems more relevant to associate
to each edge a weight based on the number of message exchanges. This can
however depend on the current [[Synchronization Mode]].

For example, in [GhostMode](Synchronization-Mode#ghostmode), exactly one
message is fetched at each synchronization. So an edge weight of `1.0` is
relevant.

In [HardSyncMode](Synchronization-Mode#hardsyncmode), the number of messages
exchanged depends on the number of `read` and `acquire` operations performed
along each edge. Since a `read` represents one message, a `read` might value
`1.0`, while an `acquire` might value `2.0`, since it requires the exchange of
two messages (the first to fetch data, the second to send back updates).
