# Dynamic Distributed Graph Management

FPMAS allows the Distributed Graph to be dynamically modified. That means that
nodes and edges can be created and deleted _at runtime_, while the simulation
is running.

However, because of the distributed nature of the graph and the existence of
`DISTANT` nodes (see [[Distributed-Graph-Structure]]), such operations should
follow certain rules.

# Available operations
The [Distributed
Graph](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html)
provides 4 functions to dynamically manage the nodes and edges :
- [buildNode()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#ad9a7ca58d53e04a42d3a977f3c30e7ac)
- [removeNode()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#a0a20e27bc1434cee36d760278aa79b27)
- [link()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#aef8d1101909c65ef27ce861ff9dd1907)
- [unlink()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#adbd6818d91cea7a3a4856aed08a42527)

# Scope of dynamic graph management operations

In practice, those operations can be applied to **any** `DISTANT` or `LOCAL` node or edge contained
in the local `DistributedGraph`, i.e. any node or edge returned by
[Graph::getNodes()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Graph.html#ada2efbce22b3deab22818abcd6fd1d52)
and
[Graph::getEdges()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Graph.html#ac2f167255bd606a932823a0051953ef7)
methods.

However, it is **generally not safe** to implement a model relying on this
base, since the behavior of the mode is assumed to be **distribution
independent**. Indeed, nodes and edges returned by the previously mentioned
methods are **completely distribution dependent**.

Nevertheless, nodes and edges returned by the
[Node::getIncomingEdges()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Node.html#abfeb653bff18ab0f69b3fd11a18f9138),
[Node::getOutgoingEdges()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Node.html#a9686c2e06df3f4a8866bb521fb238ece),
[Node::inNeighbors()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Node.html#a87acf4a8a81c45dcb6e79fe15595c5cc)
and
[Node::outNeighbors()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Node.html#a190df8c997cbef3d37c7bb9bc440eff0)
methods of a **LOCAL** node **are** distribution independent, according to the rules described in
[[Distributed-Graph-Structure]].

In consequence, dynamic graph management operations should always be considered
from a given **LOCAL** node of the graph. A good practice is to always consider
that the node from which operations are applied is **alone on his process**,
since it is the most extreme distribution case. **All** operations allowed in
this context correspond to operation allowed in **any distribution**. The
schemes presented in the next sections are built according to this principle.

In terms of Agent, we can consider that each Agent is allowed to apply dynamic
graph management operations within its direct neighborhood.

# Build node

The simplest and safest operation is the
[buildNode()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#ad9a7ca58d53e04a42d3a977f3c30e7ac)
operation. Indeed, this operation does not directly require any interaction
with distant processes, since the node is created as a `LOCAL` node without any
links.

However, it requires to [link](#Link) the node **before** the next
[DistributedGraph::balance()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#a9b1c16fc31c0fbc8915be7a69707b937)
call. Otherwise, the node might migrate and keep orphan. To simplify, it is
recommended to perform link operations before the next
[DistributedGraph::synchronize()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#acf23a48ac7af373c0d92b7dd50764da9)
call to avoid any ambiguous or unexpected behavior.

Considering that a node `n2` has been _built_ from a node `n1` (so it is assumed that `n1` and
`n2` are `LOCAL`), it is safe to link `n1` to `n2` and any neighbor of
`n2`. Indeed, assuming that `n2` was alone on his process, as represented in
the following figures, it is clear that all those nodes are necessarily
represented on the same process.

![Build Node Scheme](figures/distributed_graph/build_node/build_node-1.png)

In this example, node `6`, built from node `2`, can be linked to `0`, `1`, `2`,
`3` and `4`, whatever the distribution is.

#### Example
```cpp
auto node_2 = graph.getNode({0, 2});
auto node_6 = graph.buildNode();
graph.link(node_2, node_6, LAYER);

// Links node_2 to node_3 and node_4
for(auto node : node_6->outNeighbors()) {
	graph.link(node_2, node, LAYER);
}
```

# Next Step


The [[Distributed Graph]] structure and its dynamic management are not enough
to safely access `DISTANT` nodes' data (for example to perform READ and WRITE
operations). Solving this issue is the purpose of [[Data Synchronization]]
techniques.
