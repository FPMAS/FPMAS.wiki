# Load Balancing

Load balancing is a critical feature in the context of distributed simulation,
upon which depends performance and scalability of the simulation.

FPMAS offers a generic
[LoadBalancing](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1graph_1_1LoadBalancing.html)
interface that is used to dynamically distribute the underlying [[Distributed Graph]]
instance over available processes. Depending on the type of the simulated
Multi-Agent model (see [[Agent Model]] and [[Spatial Model]]), different
`LoadBalancing` implementations are available. When different algorithms are
available for the same model type, the choice must be done by the user,
generally to maximize performances for the implemented model. This guide however
provides some guideline to perform the best choice.

# Algorithms compatibility

The following table summarizes the currently available load balancing
algorithms compatibility. See each tutorial for detailed explanations.

| | [Generic Graph Based Model](/FPMAS/FPMAS/wiki/Agent-Model) | [Spatial Graph Model](/FPMAS/FPMAS/wiki/Graph-Based-Spatial-Model) | [Grid Model](/FPMAS/FPMAS/wiki/Grid-Based-Spatial-Model) |
|-|---------------------------|---------------------|------------|
| [[Zoltan]] | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [[Cell Load Balancing]] | :x: | :heavy_check_mark: | :heavy_check_mark: |
| [[Static Cell Load Balancing]] | :x: | :heavy_check_mark: | :heavy_check_mark: |
| [[Grid Load Balancing]] | :x: | :x: | :heavy_check_mark: |

# Table of Contents
- [[Zoltan]]
- [[Cell Load Balancing]]
- [[Static Cell Load Balancing]]
- [[Grid Load Balancing]]
