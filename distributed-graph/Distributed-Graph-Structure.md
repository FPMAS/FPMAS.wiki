# Distributed Graph

Distributed simulations must face two consequent challenges :
- Data continuity : How to use data located on a distant process?
- Load balancing : Each process must be responsible for a balanced workload, to
  avoid global performances to be too strongly limited by the slowest process.

In the context of Multi-Agent Simulations, the first issue could be described as
follow :
- How Agents can perceive and interact with Agents executed on a distant
  process?

FPMAS uses a "Distributed Graph" data structure to solve those issues in an
efficient and elegant way.

Each FPMAS model is then assumed to be represented as a graph, storing each
Agent of the simulation in a graph Node. Interactions between Agents is allowed
creating edges between Agents Node.

Here we describe the basic principle of the `DistributedGraph` structure.

Data Synchronization and Load Balancing problems are described in the
corresponding wiki pages.

# The Distributed Graph structure

An FPMAS model could be theoretically represented as a Graph, independently of
the current Graph distribution. This theoretical Graph is called the "Global
Graph" of the model.

The idea is then to distribute the global graph across processors,
independently of how many processors are available, but preserving the global
graph structure, without losing information, i.e. without losing edges of the
graph, whatever the distribution is.

To do so, FPMAS uses a concept of `LOCAL` and `DISTANT` Nodes. At the scale of each
process, the local `DistributedGraph` instance contains two types of
nodes :
- `LOCAL` Nodes : nodes owned by this process.
- `DISTANT` Nodes : direct neighbors of `LOCAL` Nodes **owned by an other
  process**.

Moreover, an Edge is considered `LOCAL` if it links two `LOCAL` Nodes, `DISTANT`
otherwise.

Considering the local Distributed Graph of **all processes**, it is ensured
that the Global Graph could always be reconstituted, whatever the distribution
is.

An example is provided on the figure below :
![Distributed Graph
Example](figures/distributed_graph/distributed/distributed_graph_example-1.png)

The Global Graph is theoretical, and is not concretely represented within the
program. However, this graph is **distributed** on 4 processes, and each one is
only responsible for a _part_ of the Global Graph. `DISTANT` Edges and Nodes are
represented with dashed lines. It is possible to theoretically build the
original Global Graph represented in `Figure 1` from the 4 graphs on `Figure 2`,
combining graphs and replacing `DISTANT` nodes by `LOCAL` nodes of other processes.

# Working with `LOCAL` and `DISTANT` Nodes
## Provided methods

All the previous theoretical concepts are implemented in the [Distributed Graph
API](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html).

It is assumed that each process works with its local `DistributedGraph` instance.
The
[DistributedGraph::getNode()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Graph.html#a61501e99ee00b6b7444ad50cba4fb656)
function can be used to access `LOCAL` **and** `DISTANT` nodes of the
`DistributedGraph`.

The set of `LOCAL` Nodes can be accessed from the Graph
[LocationManager](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1LocationManager.html),
using the
[LocationManager::getLocalNodes()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1LocationManager.html#a9342847510a87ab934ee9ef84e33f8a6)
method.
`DISTANT` Nodes can be accessed using
[LocationManager::getDistantNodes()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1LocationManager.html#a994da161df945297cd64b7fa6afdaf21).

The `LocationManager` is accessible thanks to the
[DistributedGraph::getLocationManager()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#a3edfe79909a52a50e9aa230ed62ccc63)
method.

##### Example
```cpp
auto local_nodes = graph.getLocationManager().getLocalNodes();
```

Moreover,
[DistributedNode::state()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedNode.html#a3bbad9ecc09a033de17d3457964a9783)
and
[DistributedEdge::state()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedEdge.html#a82477d497010f9398f2527234b745695)
methods can be used to query the current state of each graph object.

## `LOCAL` and `DISTANT` nodes are the same objects

An important feature of FPMAS is that `LOCAL` and `DISTANT` nodes are all
represented by the same class :
[DistributedNode](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedNode.html).

This is a really powerful design technique, since it allows an **almost complete
abstraction** of the distributed aspect of the graph.

Let's take as an example this local `DistributedGraph` used in the previous
section :

![local Distributed Graph
example](figures/distributed_graph/distributed/fig_c/fig_c-1.png)

Assuming the current process is working on the node `C3` (what is consistent
since the process owns this node), calling the
[DistributedNode::inNeighbors()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1Node.html#ad9d7a7ba92769f753c043a07545b2aaa)
will return a vector containing `O2`, `O3`, but also `C2` and `C4`, without any
distinction between `LOCAL` and `DISTANT` nodes.
This allows to apply generic algorithms to the incoming neighbors of `C3` and
to work with the data of the corresponding nodes, **independently of the
current Graph distribution**.

# Next Step 

FPMAS allows the `DistributedGraph` to be built at runtime : nodes and edges
can be dynamically created and destroyed during the simulation. To learn what
operations are allowed, see the [[Dynamic Distributed Graph Management]] guide.
