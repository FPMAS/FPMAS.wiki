# Static Cell Load Balancing

The [[Cell Load Balancing]] algorithm previously described is adapted for
`SpatialModels` with a dynamic `Cell` network or when the distribution of
`SpatialAgents` on the environment is not uniform. If the `Cell` network is
static and it is assumed that the distribution of `SpatialAgents` is more or
less uniform, it is probably useless to apply the underlying load balancing
algorithm to the `Cell` network at each iteration.

The [StaticCellLoadBalancing]() is based on the same concept as the
[[Cell Load Balancing]] algorithm, but the partitioning of the `Cell` network
is only performed once, without taking `SpatialAgents` into account.
In the next iterations of the algorithm, `SpatialAgents` are systematically
assigned to the same process as their location `Cell`, as with the
[[Cell Load Balancing]].

# API

The
[StaticCellLoadBalancing]()
constructor is defined as follows:
```cpp
StaticCellLoadBalancing(
	fpmas::api::communication::MpiCommunicator& comm,
	fpmas::api::model::LoadBalancing& lb
)
```
- `comm`: MPI communicator, e.g. `fpmas::communication::WORLD` or
  `model.getMpiCommunicator()`
- `lb`: Underlying algorithm that will be applied to `Cells`. There is no
  specific restriction on this algorithm.

# Examples

Examples proposed for the [[Cell Load Balancing]] algorithm can be reused,
simply replacing the `CellLoadBalancing` by the `StaticCellLoadBalancing`.
