# Spatial Model

The [[Agent Model]] tutorial presents how to build `Agents` in FPMAS, how to
define `Behaviors` and execute them. It also describes how `Agents` can
"interact" with their neighbors, concurrently performing read and write
operations. However, all of this was limited to very simple models where the
underlying graph structure was static and user defined.

In practice, `Agents` in Multi-Agent models are usually required to _move_ in
their environment to interact with other `Agents` that they _perceive_. FPMAS
1.1 defines powerful features to implement such models, reaching a new level of
[[Distributed Graph]] abstraction. Using a [SpatialModel](), [SpatialAgents]()
can move in space and perceive things in a completely automatic and distributed
way.

This series of tutorials will introduce FPMAS `SpatialModels` usage and
features.

# Table of Contents
- [Graph Based Spatial Model](/FPMAS/FPMAS/wiki/Spatial-Graph)
