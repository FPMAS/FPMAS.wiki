# Load Balancing

Automatic Load-Balancing is a critical feature to enable efficiency on
distributed computing resources. The main problem is that, since the global
execution is always limited by the slowest process, the workload must be
balanced on each process to take advantage of the parallelism. Moreover,
communication across processes should be limited since it is usually time
consuming.

Solving those issues is the purpose of _load-balancing algorithms_. Existing
algorithms was actually the main motivation to use a `DistributedGraph` as the
base structure of FPMAS.

One of the main strength of FPMAS is its ability to support "distribution
independent" algorithms. Any graph distribution is valid, even if not balanced.

In this context, FPMAS provides features to easily distribute the graph from a
"manually" generated partition, or implementing custom `LoadBalancing`
algorithms.


# Graph Distribution and Partition Map

Any distribution can be performed from a specified "partition". Theoretically,
a partition is a function that assign a process to each node of the global
graph. In practice, a
[`PartitionMap`](https://fpmas.github.io/FPMAS/namespacefpmas_1_1api_1_1graph.html#a3b8d45dcdede19e41beff03c30a0671d)
can be used to represent a partition. This type is basically a Map that assigns
node IDs to the rank of the process to which they should be assign.

A partition can then be passed to the
[`DistributedGraph::distribute()`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#a63f19151be3a12d5cd4f996e161353ee)
method to **automatically perform nodes and edges migrations**, whatever the
partition is. Notice the following things about the specified partition :
- The partition provided on each process is assumed to specify entries for
   nodes that are `LOCAL` to this process. Other nodes specified in the map
   are ignored. This way, the same partition (for example, loaded from a configuration file) can be used on **all** the processes, whatever the current distribution is, and FPMAS will be able to automatically migrate nodes to build the partition.
- It is not necessary to specify an entry for each `LOCAL` node : unspecified
   `LOCAL` nodes stay on the current process.

## Example

The complete working example is available on the [fpmas-examples
repository](https://github.com/FPMAS/fpmas-examples/tree/master/graph-distribution).

```cpp
#include "fpmas.h"

#define DEFAULT_LAYER 0

using fpmas::synchro::HardSyncMode;
using fpmas::synchro::GhostMode;

int main(int argc, char** argv) {
	fpmas::init(argc, argv);
	{
		fpmas::communication::MpiCommunicator comm;
		fpmas::graph::DistributedGraph<int, SYNC_MODE> graph {comm};

		fpmas::api::graph::PartitionMap partition;
		FPMAS_ON_PROC(comm, 0) {
			// Builds a "ring"
			std::vector<fpmas::api::graph::DistributedNode<int>*> nodes;
			for(int i = 0; i < comm.getSize(); i++) {
				auto node = graph.buildNode(i);
				nodes.push_back(node);
				// Each node of the ring is associated to a process
				partition[node->getId()] = i;
			}

			for(int i = 0; i < comm.getSize(); i++)
				graph.link(nodes[i], nodes[(i+1) % comm.getSize()], DEFAULT_LAYER);
		}
		// An extra node build on each process, ignored in the partition
		graph.buildNode(0);

		// Distributes the graph according to the partition
		graph.distribute(partition);
	}
	fpmas::finalize();
}
```

