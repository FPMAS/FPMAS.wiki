# Synchronization Mode

A strengh of FPMAS is its ability to easily handle different synchronization
modes (or _synchronization policies_). A single compile-time parameter can be
provided to run a model simulation using different policies, **without altering
the code of the model** that is completely independent of the synchronization
mode. This independence is allowed thanks to the generic [dynamic graph
management](#dynamic-distributed-graph-management) and [data
access](#data-synchronization) operations. However, how each operation is
specifically handled at runtime by the platform is dependent on the
[`SynchronizationMode`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1synchro_1_1SyncMode.html)
implementation.

# Definition

A _Synchronization Mode_, or _Synchronization Policy_, is theoretically defined
by three components :
- a
  [`Mutex`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1synchro_1_1Mutex.html) : defines how concurrent [data access
operations](#data-synchronization) are managed. Each
[`DistributedNode`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedNode.html)
is protected by a `Mutex` instance.
- a Synchronized Linker
  ([`SyncLinker`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1synchro_1_1SyncLinker.html)) : defines how [dynamic graph management operations](#dynamic-distributed-graph-management) are handled.
- a Data Synchronizer
  ([`DataSync`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1synchro_1_1DataSync.html)) : defines how data are synchronized upon [distributed graph synchronization](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#acf23a48ac7af373c0d92b7dd50764da9).

FPMAS currently provides two predefined _Synchronization Modes_ :
[`GhostMode`](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1ghost_1_1GhostMode.html)
and
[`HardSyncMode`](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1hard_1_1HardSyncMode.html).

# Requirements
## Mutex

From the user point of view, the semantic of each `Mutex` operations correspond
to the general semantics of [data access operations](#data-synchronization).

However, how data access concurrency is managed is completely implementation
dependent. Some modes, such as `HardSyncMode`, might provide a strict
concurrency management across processors, while `GhostMode` ignores `DISTANT`
nodes modifications and does not manage concurrency across processors.

## Synchronized Linker

`SyncLinker` implementations are **required** to manage **any** [dynamic graph
management](#dynamic-distributed-graph-management) operations, including if
`DISTANT` nodes are involved. Concretely, operations corresponding to a call of
the following methods **must** be committed **at the latest** at the next [graph
synchronization](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#acf23a48ac7af373c0d92b7dd50764da9) :
- [SyncLinker::link()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1synchro_1_1SyncLinker.html#a7e96590183889c625de55fcd28b8d412)
- [SyncLinker::unlink()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1synchro_1_1SyncLinker.html#acdacbab4cc836434fd459e2caa4e5d28)
- [SyncLinker::removeNode](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1synchro_1_1SyncLinker.html#a3ae8b8e347dec6748fa6c0d0496794d5)

It is the role of the
[DistributedGraph](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html)
to properly transmit requests to the `SyncLinker` : users are node expected to
directly work with this component. Also notice that the `SyncLinker` currently
does not manage the
[buildNode()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#ad9a7ca58d53e04a42d3a977f3c30e7ac)
operation, since node built are necessarily `LOCAL` so distant processes are
never involved.

## Data Synchronization

The behavior of the `DataSync` component is completely implementation
dependent. The only guarantee is that the
[DataSync::synchronize()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1synchro_1_1DataSync.html#a0bec0beaff6ec61fbb5c19c060c7d470)
method is called at the end of each [graph
synchronization](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#acf23a48ac7af373c0d92b7dd50764da9).

# Synchronization process

The 
[`DataSync::synchronize()`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1synchro_1_1DataSync.html#a0bec0beaff6ec61fbb5c19c060c7d470)
and
[`SyncLinker::synchronize()`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1synchro_1_1SyncLinker.html#a82048e7e48cba49d8242df2aaa2d26be)
methods are used at different point in graph synchronization. Their behavior
is highly dependent on the implemented synchronization mode, but they are
guaranteed to be called at certain execution points.

## Graph Synchronization

The
[`DistributedGraph::synchronize()`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#acf23a48ac7af373c0d92b7dd50764da9)
method applies the following process in the given order :
1. `SyncLinker::synchronize()`
2. `DataSync::synchronize()`

## Graph Distribution

The
[`DistributedGraph::distribute()`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#a4b7fd910a4804fc195bc5aaaf087b391)
method applies the following process in the given order :

1. `SyncLinker::synchronize()`
2. Graph distribution (nodes and edges import / export)
3. `DataSync::synchronize()`

This ensures that data of nodes imported at step 2 is synchronized.

## Graph LoadBalancing

The
[`DistributedGraph::balance()`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#a9b1c16fc31c0fbc8915be7a69707b937)
method applies the following process in the given order :

1. `SyncLinker::synchronize()`
2. **(optional)** Computes Load Balancing partition
3. Graph distribution (nodes and edges import / export)
4. `DataSync::synchronize()`

This ensures that dynamic graph modifications are always taken into account in
the `LoadBalancing` algorithm, and that data of imported nodes is synchronized.

# Synchronization Mode Usage

The current synchronization mode can be trivially defined using a **single
compile time parameter**, provided as a template parameter to
[`DistributedGraph`](https://fpmas.github.io/FPMAS/namespacefpmas_1_1graph.html#adf6379dbff231d9b0bd9b9bb7ad65028).

Notice that the generic
[`DistributedGraph`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html),
[`DistributedNode`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedNode.html)
and
[`DistributedEdge`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedEdge.html)
APIs do not depend on the synchronization mode, what allows to easily implement
synchronization mode independent code.

## Example
```cpp
#include "fpmas.h"

using fpmas::synchro::GhostMode;
using fpmas::synchro::HardSyncMode;

void graph_related_method(fpmas::api::DistributedGraph<int>& graph) {
	// Performs links, unlinks, build node, data access operations...
}

int main(int argc, char** argv) {
	fpmas::init(argc, argv);
	{
		fpmas::communication::MpiCommunicator comm;

		fpmas::graph::DistributedGraph<int, GhostMode> ghost_graph {comm};
		fpmas::graph::DistributedGraph<int, HardSyncMode> hard_sync_graph {comm};

		// The same operations can be applied, independently of the
		// synchronization mode.
		graph_related_method(ghost_graph);
		graph_related_method(hard_sync_graph);
	}
	fpmas::finalize();
}
```

# GhostMode 

The `GhostMode` has been directly inspired by the [Repast HPC overlapping zones
synchronization](http://repast.sourceforge.net/hpc_tutorial/RepastHPC_Demo_03_Overview.html),
that is also used in other HPC Multi-Agent simulation platforms. "Ghost" data
are also used in linear problems simulation, to qualify data computed at the
previous time step, on which the current time step computation can be based.

Concretely, data contained in `DISTANT` nodes is imported from other processed
and locally updated **at each graph synchronization**, i.e. at each
[`DistributedGraph::synchronize()`](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedGraph.html#acf23a48ac7af373c0d92b7dd50764da9)
call. In consequence, `DISTANT` data accessed between two graph
synchronizations are **not guaranteed to be synchronized** with their actual
distant representations.

The interest of this mode is no MPI communications are performed between graph
synchronizations, what can improve performance.

However, the main drawback is that access to out of date data can introduce
inconsistencies in the execution of a model simulation. More importantly,
**distant write operations are not allowed in this mode**. Modifying the local
representation of a `DISTANT` node is allowed, however modifications are **not
committed** to distant processes and overridden at graph synchronization with
data imported from distant processes.

## Mutex

The `GhostMode` is currently based on the
[`SingleThreadMutex`](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1ghost_1_1SingleThreadMutex.html).
This component is actually completely passive and does not manage any
concurrency. Indeed, in `GhostMode`, no concurrency is managed **across
processes**, and because FPMAS does not currently support multi-threading, at
most one process can access a local `DISTANT` node representation.

## SyncLinker

The
[`GhostSyncLinker`](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1ghost_1_1GhostSyncLinker.html)
commits `LINK`, `UNLINK` and `REMOVE_NODE` operations at each
[`GhostSyncLinker`](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1ghost_1_1GhostSyncLinker.html#a33187466eb861c1e977e07068ae67d32)
call.

## DataSync

The
[`GhostDataSync`](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1ghost_1_1GhostDataSync.html)
component imports updated data for each `DISTANT` node of the graph from their
owner process, overriding any local modification. Such modifications are
**never**
transmitted to owner processes.


# HardSyncMode

The
[`HardSyncMode`](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1hard_1_1HardSyncMode.html)
is a powerful FPMAS feature that allows each process to **implicitely write
data on distant processes**. Moreover, a strict concurrency management is
guaranteed, to allow multiple distant processes to concurrently modify nodes'
data.

## Mutex

The
[`HardSyncMutex`](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1hard_1_1HardSyncMutex.html)
provides a strict concurrency management **across distant processes**. That
means that the internal data of each node can be _read_ and _acquired_ by
distant processes. When such operations returns, exclusive or shared access
semantics are strictly applied **at the global graph scale**. _Read_ or
_acquired_ data is **always** up to date, even if the current process is not
the owner of the node. Modifications applied on acquired data are
systematically transmitted to the owner process when the node is released.

Concurrent requests are currently managed using the "[first readers-writers
problem](https://en.wikipedia.org/wiki/Readers%E2%80%93writers_problem#First_readers%E2%80%93writers_problem)",
that give priority to readers.

So for example, if a process wants to `ACQUIRE` a node, it must wait until all
`READ` operations performed by other processes are released. When the
[`HardSyncMutex::acquire()`](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1hard_1_1HardSyncMutex.html#afab89307ce8409e7ed80d5aa90be31b2)
method returns, it is **guaranteed** that the current process as an
**exclusive** access to the data : any other process who wants to `READ` or
`ACQUIRE` the data blocks until the current process releases the data (and
commits modifications, so that pending processes will receive an updated
version of the data). Also notice that even the **owner** of a node (so that
the node is `LOCAL`) **must** wait until data is released if it was acquired by
a distant process : a local process has no explicit privilege over its own
data. But of course, because of latency issues or depending on the amount of
work each process has to complete, biases might be introduced.

The same kind of considerations hold for `LOCK`, `SHARED_LOCK` and `READ`
operations. Notice that, in the waiting queues used in the "readers-writers"
algorithm, `READ` operations are equivalent to `SHARED_LOCK` operations and
`ACQUIRE` operations are equivalent to `LOCK` operations.

## SyncLinker

The
[`HardSyncLinker`](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1hard_1_1HardSyncLinker.html)
handles `LINK` and `UNLINK` operations "as soon as possible". More precisely,
when
[`HardSyncLinker::link()`](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1hard_1_1HardSyncLinker.html#a84b5aca269c02ad85d57e3ed8f422b1b)
or
[`HardSyncLinker::unlink()`](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1hard_1_1HardSyncLinker.html#a7895d2eb89d37bfc79b4b9430e990408)
return, it is guaranteed that the corresponding as been applied globally. So,
when if at least one of the node implied in such an operation is `DISTANT`,
when a link operation returns, it is guaranteed that the new edge has also been
properly created on the processes that owns the source and / or target nodes.
For an `UNLINK` operation, it is guaranteed that the edge has been removed from
all processes. 

The
[`HardSyncLinker::removeNode()`](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1hard_1_1HardSyncLinker.html#a88b17a787e9491c66a27499b6ab66ee2)
operation is particular, since we can't guarantee that the node is globally
erased upon return. Indeed, when the `REMOVE_NODE` operation is performed, it's
possible that data access or even link operations concerning the node are still
pending, if they were initiated before the `REMOVE_NODE` operation was
complete. In consequence, such operations are only committed when
[`HardSyncLinker::synchronize()`](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1hard_1_1HardSyncLinker.html#a1cc71ff0bbe698fc7114081197561bb2)
is called, when it is ensured that no more request are pending. However, it is
guaranteed that upon return of `HardSyncLinker::removeNode()`, the node is
**completely and globally** unlinked from the graph. In consequence, from an
algorithmic point of view, if we consider _tasks_ attached to _nodes_, it is
guaranteed that no new requests to the removed node will be performed by any
task (but requests performed before the `REMOVE_NODE` operation completes will
be handled).

## DataSync

Since data accessed with `READ` and `ACQUIRE` operations are updated "on the
fly", no data update needs to be performed by the
[`HardDataSync`](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1hard_1_1HardDataSync.html)
component. However, requests management required the introduction of a
`TerminationAlgorithm`.

## TerminationAlgorithm

The `HardSyncMode` implementation requires the introduction of a
[`TerminationAlgorithm`](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1hard_1_1api_1_1TerminationAlgorithm.html).

While executing their tasks, each process are sending requests to other
processes and waiting for responses. When a process has completed its task, it
calls
[`HardSyncLinker::synchronize()`](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1hard_1_1HardSyncLinker.html#a1cc71ff0bbe698fc7114081197561bb2)
and then
[`HardDataSync::synchronize()`](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1hard_1_1HardDataSync.html#a0eb71e13088fcd1e898fd82fe6b2e5c2).

However, it cannot just passively waits for other processes to complete, since
other processes might be waiting for responses to requests addressed to this
process.

So, when synchronizing, each process must still be able to respond to **both**
kind of requests, about Data Access **and** Dynamic Graph Management, to avoid
deadlock. Moreover, each process must complete the synchronization only when
**all** processes have entered the synchronization process and no more requests
are pending. Detecting this particular state is precisely the point of a
termination algorithm. An
[implementation](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1hard_1_1TerminationAlgorithm.html)
of the [Dijkstra-Feijen-Gasteren
algorithm](https://link.springer.com/chapter/10.1007%2F978-3-642-82921-5_13) is
provided by FPMAS.

So concretely, considering the order of execution presented in [a previous
section](#synchronization-process), the termination algorithm must be applied
by the
[`HardSyncLinker::synchronize()`](https://fpmas.github.io/FPMAS/classfpmas_1_1synchro_1_1hard_1_1HardSyncLinker.html#a1cc71ff0bbe698fc7114081197561bb2)
method, to complete both Data Access and Dynamic Graph Management requests.
However, since it's not possible to perform new requests between
`HardSyncLinker::synchronize()` and `HardDataSync::synchronize()`, there is no
need to apply the termination algorithm again in this last method.

# Next Step

The last important feature of the `DistributedGraph` is the automatic
[[Graph Load Balancing]].
