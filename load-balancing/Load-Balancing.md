# Load Balancing

Load balancing is a critical feature in the context of distributed simulation,
upon which depends performance and scalability of the simulation.

FPMAS offers a generic
[LoadBalancing](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1LoadBalancing.html)
interface that is used to dynamically distribute the underlying [[Distributed
Graph]] instance over available processes. Depending on the type of the
simulated Multi-Agent model (see [[Agent Model]] and [[Spatial Model]]),
different `LoadBalancing` implementations are available. When different
algorithms are available for the same model type, the choice must be done by
the user, generally to maximize performances for the implemented model. This
guide however provides some guideline to perform the best choice.

# Table of Contents
- [Zoltan](/FPMAS/FPMAS/wiki/Zoltan)
