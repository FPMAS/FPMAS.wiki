# Dynamic Distributed Graph Management

FPMAS allows the Distributed Graph to be dynamically modified. That means that
nodes and edges can be created and deleted _at runtime_, while the simulation
is running.

However, because of the distributed nature of the graph and the existence of
`DISTANT` nodes (see [[Distributed-Graph-Structure]]), such operations should
follow certain rules.

# Available operations
The [`DistributedGraph`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html)
provides 4 functions to dynamically manage the nodes and edges :
- [`LINK`](#link) ([API](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#aef8d1101909c65ef27ce861ff9dd1907))
- [`BUILD_NODE`](#build-node) ([API](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#ad9a7ca58d53e04a42d3a977f3c30e7ac))
- [`UNLINK`](#unlink) ([API](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#adbd6818d91cea7a3a4856aed08a42527))
- [`REMOVE_NODE`](#remove-node) ([API](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#a0a20e27bc1434cee36d760278aa79b27))

# Scope of dynamic graph management operations

In practice, those operations can be applied to **any** `DISTANT` or `LOCAL` node or edge contained
in the local `DistributedGraph`, i.e. any node or edge returned by
[`Graph::getNodes()`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Graph.html#ada2efbce22b3deab22818abcd6fd1d52)
and
[`Graph::getEdges()`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Graph.html#ac2f167255bd606a932823a0051953ef7)
methods.

However, it is **generally not safe** to implement a model relying on this
base, since the behavior of the model is assumed to be **distribution
independent**. Indeed, nodes and edges returned by the previously mentioned
methods are **completely distribution dependent**.

Nevertheless, nodes and edges returned by the
[`Node::getIncomingEdges()`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Node.html#abfeb653bff18ab0f69b3fd11a18f9138),
[`Node::getOutgoingEdges()`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Node.html#a9686c2e06df3f4a8866bb521fb238ece),
[`Node::inNeighbors()`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Node.html#a87acf4a8a81c45dcb6e79fe15595c5cc)
and
[`Node::outNeighbors()`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Node.html#a190df8c997cbef3d37c7bb9bc440eff0)
methods of a **LOCAL** node **are** distribution independent, according to the rules described in
[[Distributed-Graph-Structure]].

In consequence, dynamic graph management operations should always be considered
from a given **LOCAL** node of the graph. A good practice is to always consider
that the node from which operations are applied is **alone on his process**,
since it is the most extreme distribution case. **All** operations allowed in
this context correspond to operation allowed in **any distribution**. The
figures presented in the next sections are built according to this principle.

In terms of Agent, we can consider that each Agent is allowed to apply dynamic
graph management operations within its direct neighborhood.

# Link

The
[`link()`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html)
operation can be used to create an edge between two nodes on a given _layer_.
The layer parameter is an edge attribute that simplify edge queries, for
example thanks to
[`Node::getIncomingEdges(LayerId)`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Node.html#a8816bc5dc1e545e2d589fd5d2c0f97a7),
[`Node::getOutgoingEdges(LayerId)`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Node.html#aafbeca54045bda9a0b5e066d7f887544),
[`Node::inNeighbors(LayerId)`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Node.html#a87acf4a8a81c45dcb6e79fe15595c5cc)
and
[`Node::outNeighbors(LayerId)`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Node.html#afe764c113721a3d31fa9aa6d700fe3c6)
methods.

## Scope
Considering a task `t` bound to node `n`, `t` can safely create edges **within the direct
neighborhood of n**. In other term, it's possible to link `n` to its neighbors
(for example to add edges on different layers), and to link any pair of `n`'s neighbors.

## Figure
This rules can easily be deduced if we assume that `n` is alone on its process
: 

![Link Figure](figures/distributed_graph/link/link-1.png)

Green arrows represent edges that can be created from node `2`. Obviously,
edges could also be created between `0`/`4` and `1`/`3`.

## Example
A complete working example is available in the [fpmas-examples
repository](https://github.com/FPMAS/fpmas-examples/tree/master/distributed-graph/dynamic-graph),
with the [fpmas-link 
target](https://github.com/FPMAS/fpmas-examples/tree/master/distributed-graph/dynamic-graph#link).

# Build node

The simplest and safest operation is the
[`buildNode()`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#ad9a7ca58d53e04a42d3a977f3c30e7ac)
operation. Indeed, this operation does not directly require any interaction
with distant processes, since the node is created as a `LOCAL` node without any
links.

However, it requires to [link](#link) the node **before** the next
[`DistributedGraph::balance()`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#a9b1c16fc31c0fbc8915be7a69707b937)
call. Otherwise, the node might migrate and keep orphan. To simplify, it is
recommended to perform link operations before the next
[`DistributedGraph::synchronize()`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#acf23a48ac7af373c0d92b7dd50764da9)
call to avoid any ambiguous or unexpected behavior.

## Scope
Considering that a node `n2` has been _built_ from a task `t` bound to node
`n1` (so it is assumed that `n1` and `n2` are `LOCAL`), `t` can safely link
`n1` to `n2` and any neighbor of `n2`.

## Figure
Assuming that `n2` was alone on his process, as represented in the following
figure, it is clear that all those nodes are necessarily represented on the
same process.

![Build Node Figure](figures/distributed_graph/build_node/build_node-1.png)

In this example, node `n6`, built from node `n2`, can be linked to `n0`, `n1`, `n2`,
`n3` and `n4`, whatever the distribution is.

## Example
A complete working example is available in the [fpmas-examples
repository](https://github.com/FPMAS/fpmas-examples/tree/master/distributed-graph/dynamic-graph),
with the [fpmas-build-node
target](https://github.com/FPMAS/fpmas-examples/tree/master/distributed-graph/dynamic-graph#build-node).

# Unlink

The
[`unlink()`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#adbd6818d91cea7a3a4856aed08a42527)
operation can be used to remove an edge from the global graph.

## Scope
Considering a task `t` bound to node `n`, `t` can safely unlink incoming and
outgoing edges of `n`.

## Figure
This rule can easily be deduced if we assume that `n` is alone on its process,
since those edges would be the only ones represented on the process : 

![Unlink Figure](figures/distributed_graph/unlink/unlink-1.png)

## Example
A complete working example is available in the [fpmas-examples
repository](https://github.com/FPMAS/fpmas-examples/tree/master/distributed-graph/dynamic-graph),
with the [fpmas-unlink 
target](https://github.com/FPMAS/fpmas-examples/tree/master/distributed-graph/dynamic-graph#unlink).


# Remove node
The
[`removeNode()`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#a0a20e27bc1434cee36d760278aa79b27)
operation can be used to remove a node from the global graph.

## Scope
Considering a task `t` bound to node `n`, `t` can safely remove any node of the
direct neighborhood of `n`. Notice that `t` is currently not allowed to remove
`n` itself.

## Figure
This rule can easily be deduced if we assume that `n` is alone on its process :

![Remove Node Figure](figures/distributed_graph/remove_node/remove_node-1.png)

## Example
A complete working example is available in the [fpmas-examples
repository](https://github.com/FPMAS/fpmas-examples/tree/master/distributed-graph/dynamic-graph),
with the [fpmas-remove-node 
target](https://github.com/FPMAS/fpmas-examples/tree/master/distributed-graph/dynamic-graph#remove-node).


# Next Step

The [[Distributed Graph]] structure and its dynamic management are not enough
to safely access `DISTANT` nodes' data (for example to perform READ and WRITE
operations). Solving this issue is the purpose of [[Data Synchronization]]
techniques.
