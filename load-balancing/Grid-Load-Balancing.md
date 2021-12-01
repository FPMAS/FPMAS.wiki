# Grid Load Balancing

The
[GridLoadBalancing](https://fpmas.github.io/FPMAS/classfpmas_1_1model_1_1GridLoadBalancing.html)
is an intuitive load balancing algorithm that can be applied to `GridModels`
(with default or user defined `Cells`, see [[Grid Based Spatial Model]] and
[[Grid Cell Extension]]).

# Table of Contents

- [Description](#description)
- [Performances and Use Case](#performances-and-use-case)
- [API](#api)
- [Examples](#examples)
  - [Grid Model](#grid-model)

# Description

`Cells` are partitioned according to their position in space, splitting the
environment as a 2D grid.

___
![Example Grid
Partitioning](/FPMAS/FPMAS/wiki/load-balancing/figures/grid-load-balancing/16_process_partitioning.png)

Example partitioning for 16 processes.
___

Each part of the space is then implicitly associated to a process, so that all
`Cells` and `Agents` of each part are associated to the same process.

However, the `GridLoadBalancing` algorithm can be applied at any user defined
time period, as any other FPMAS `LoadBalancing` algorithm. In consequence, when
`Agents` move, they can go "across the borders" of the local `Cells` while
still being executed on the same process, what might be inefficient since the
`Agent` is no longer executed on the same process as its location `Cell`, what
might moreover produce interactions with other `DISTANT` `Agents` located in
the actual neighborhood of the `Agent`. As a reminder, FPMAS always
ensures that the `Cell` neighborhood and `Agent` perceptions are always
preserved, even if they are all `DISTANT`.

___
<table>
<tr><th> Rank 0 </th><th> Rank 1 </th></tr>
<tr>
<td>
<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/grid-load-balancing/beyond_frontier.0.html">
<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/grid-load-balancing/beyond_frontier.0.png" alt="Agent Beyond Frontier Example, rank 0">
</a>
</td>
<td>
<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/grid-load-balancing/beyond_frontier.1.html">
<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/grid-load-balancing/beyond_frontier.1.png" alt="Agent Beyond Frontier Example, rank 1">
</a>
</td>
</tr>
</table>

In this example, an `Agent` moved toward the frontier of the
process 0. It can't be migrated to process 1 until
`GridLoadBalancing` is called. However, its neighborhood is preserved so it can
still move, access `Cells` data or perceive `Agents` in neighboring `Cells`.
___

A classical example is the application of the `GridLoadBalancing` algorithm at
each simulation tick. In this case, `Agents` are automatically migrated to the
process that owns their new location `Cell` once they cross the border of the
local process. Notice that this is independent of the size of the `Agent`
mobility range size: the fact that an `Agent` moves 5 cells away from the local
border won't break the FPMAS simulation.

Although such partitioning can be found in numerous works related to
distributed MAS simulation, the `GridLoadBalancing` is mainly inspired by
[Repast
HPC](https://repast.github.io/hpc_tutorial/RepastHPC_Demo_03_Overview.html).
Indeed, the `GridLoadBalancing` is equivalent to the RepastHPC partitioning
when applied at each simulation tick.

# Performance and Use Case

The `GridLoadBalancing` is very efficient to partition grid based models where
`Agents` are distributed **uniformly** in the environment and interact only
with agents in their neighborhood. In this case, the algorithm produces a
very good load balancing while minimizing communications (since
`DISTANT` interactions only occur across borders, and border sizes are minimized).
Moreover, the `GridLoadBalancing` algorithm execution time is negligible
compared to [[Zoltan]] for example. On such models, it has even been
experimentally observed that `Zoltan` tend to partition the environment the
same way as the `GridLoadBalancing` does, proving its optimality, but requiring
a huge graph partitioning algorithm execution time.

[[Zoltan]] based load balancing algorithms ("pure" or used by a [[Cell Load Balancing]])
can however be more efficient on models where `Agents` are not distributed
uniformly on the environment (e.g. flock models, or ants foraging food at
discrete places), or when there are links with geographically distant `Agents`
(e.g. a contact list).

# API

The
[GridLoadBalancing](https://fpmas.github.io/FPMAS/classfpmas_1_1model_1_1GridLoadBalancing.html)
constructor is defined as follows:
```cpp
GridLoadBalancing(
	long int width, long int height,
	fpmas::api::communication::MpiCommunicator& comm
	)
```
- `width` / `height`: Grid size. Likely the same as passed to a `GridBuilder`
  (see [[Grid Based Spatial Model]])
- `comm`: MPI communicator, e.g. `fpmas::communication::WORLD` or
  `model.getMpiCommunicator()`


# Example

## Grid Model

The following example, available in the [fpmas-examples
repository](https://github.com/FPMAS/fpmas-examples/tree/master/load-balancing),
presents a `GridLoadBalancing` usage. This is the same example on which
[Zoltan](Zoltan#grid-model) and
[CellLoadBalancing](Cell-Load-Balancing#grid-model) were already applied, so
results can be compared.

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
		// GridLoadBalancing algorithm
		fpmas::model::GridLoadBalancing grid_load_balancing(
				5, 5, fpmas::communication::WORLD
				);


		// Grid Model initialized with zoltan, so that model.loadBalancingJob()
		// is bound to Zoltan
		fpmas::model::GridModel<fpmas::synchro::GhostMode> model(grid_load_balancing);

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
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/grid-load-balancing/grid-load-balancing.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/grid-load-balancing/grid-load-balancing.png" alt="Grid Load Balancing global graph Example">
	</a>
</td></tr>
<tr>
	<th> Rank 0 </th>
	<th> Rank 1 </th>
</tr>
<tr>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/grid-load-balancing/grid-load-balancing.0.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/grid-load-balancing/grid-load-balancing.0.png" alt="Grid Load Balancing Example, rank 0">
	</a>
	</td>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/grid-load-balancing/grid-load-balancing.1.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/grid-load-balancing/grid-load-balancing.1.png" alt="Grid Load Balancing Example, rank 1">
	</a>
	</td>
</tr>
<tr>
	<th> Rank 2 </th>
	<th> Rank 3 </th>
</tr>
<tr>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/grid-load-balancing/grid-load-balancing.2.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/grid-load-balancing/grid-load-balancing.2.png" alt="Grid Load Balancing Example, rank 2">
	</a>
	</td>
	<td>
	<a href="https://fpmas.github.io/FPMAS/figures/load-balancing/grid-load-balancing/grid-load-balancing.3.html">
		<img src="/FPMAS/FPMAS/wiki/load-balancing/figures/grid-load-balancing/grid-load-balancing.3.png" alt="Grid Load Balancing Example, rank 3">
	</a>
	</td>
</tr>
</table>

Compared to [[Zoltan]] or [[Cell Load Balancing]], `Agents` and `Cells` are
automatically "clustered" on each process. Also notice that compared to Repast
HPC, there is no need to manually specify which part of the environment is
represented on each process and no additional synchronization is needed: all of
this is automatically handled by FPMAS.
