# Data Synchronization

FPMAS defines operations to access `DISTANT` nodes and their internal data.
Each operation have well define semantics and logical definitions, however
their concrete behavior is highly dependent on the [[Synchronization Mode]].
For example, a Synchronization Mode (a _Synchronization Policy_) might not
allow `DISTANT` write operations for performance reason, in spite of simulation
consistency. However, _tasks_ are still allowed to perform `READ` or `WRITE`
operations whatever the synchronization mode is. This page describe those
generic operations, independently of the synchronization mode : specific
behavior rules are described in the next section.

# Available operations

Data access operations are accessible thanks to the [Mutex
API](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1synchro_1_1Mutex.html).
Each
[DistributedNode](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedNode.html)
is assumed to contain a data instance of type `T`. The `Mutex` that protect
this data instance is accessible thanks to the
[DistributedNode::mutex()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1DistributedNode.html#aa0e98df57f3a60863e96cde279e88941)
method.

Four operations are available :
- [lock()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1synchro_1_1Mutex.html#aa48f90b41a1587487dce13b543daef14)
- [lockShared()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1synchro_1_1Mutex.html#a1287fadba68dc72afc5a348535aebd65)
- [read()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1synchro_1_1Mutex.html#abbbbdffc747bd45c448ec26d064aedbe)
- [acquire()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1synchro_1_1Mutex.html#a68bf2e4a527aac09ce552eb875112821)

**All** those operations, once applied, **must** be _released_ using the following operations respectively :
- [unlock()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1synchro_1_1Mutex.html#a6de01ac85ec7a43a6d07591a1f642e9f)
- [unlockShared()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1synchro_1_1Mutex.html#a76fa230afbc2d5f837fd336fac7d8640)
- [releaseRead()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1synchro_1_1Mutex.html#afa57d005c8c3e804d8658d997da2802a)
- [releaseAcquire()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1synchro_1_1Mutex.html#a7ac55e46ce06c0507f5375d69a8287d3)

The `LOCK` and `LOCK_SHARED` operations are applied at the _node_ level, mainly
for internal optimisation purpose, when accessing the internal data of the node
is not required. Internal data of the node **must** be accessed with the `READ`
and `ACQUIRE` operations. Notice that `ACQUIRE` and `READ` logically implies
`LOCK` and `LOCK_SHARED` respectively.

# Lock and Lock Shared

`LOCK` and `LOCK_SHARED` operations can be used to access a node, but **does
not** guarantee internal node data synchronization.

## Lock

Acquires an **exclusive** access to the node.

```cpp
node->mutex()->lock();
// Do something with the node
node->mutex()->unlock();
```

## Lock shared

Acquires a **shared lock** access to the node. Multiple tasks can
simultaneously acquire a **shared lock** to the node, but no **exclusive** lock
can be granted while at least one task still owns a **shared lock**.

```cpp
node->mutex()->lockShared();
// Do something with the node
node->mutex()->unlockShared();
```

# Read and Acquire

`READ` and `ACQUIRE` operations can be used to access internal node data. Once
applied, the associated methods returns a reference to the data that can be
used to safely work on it.

## Read

Acquires a **shared lock** access to the node, and allows the task to _read_
the internal data, but not to _modify_ it.

```cpp
const T& data = node->mutex()->read();
// Performs operations on the read-only data, for example prints it to std::cout
std::cout << data << std::endl;
// Releases the node
node->mutex()->releaseRead();
```

Notice the `const` type qualifier in the returned reference, that prevents the
user from modifying the data.

## Acquire

Acquires an **exclusive** access to the node, and allows the task to _read_ and
_modify_ the internal data. The concept of the `ACQUIRE` operation is that
the requesting task temporarily borrows the internal data of the node (that is
potentially `DISTANT`). While the data is acquired, the task is allowed to
perform any operation on it. Data updates are then committed once it is given
back thanks to the `releaseAcquire` method. See the [[Synchronization Mode]]
section for more information about how such operations are handled depending on
the synchronization mode.

```cpp
T& data = node->mutex()->acquire();
// Performs read / write operations on the acquired data
data++;
// Releases the node and commits data updates
node->mutex()->releaseAcquire();
```

# Next step

No complete working example is voluntarily provided in this section, since
results are highly dependent on the current [[Synchronization Mode]] (or
_Synchronization Policy_). See the [next section](#synchronization-mode) for
information about the available Synchronization Modes and how they handle
Dynamic Graph Management and Data Access operations.
