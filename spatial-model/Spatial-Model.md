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

# Model Hierarchy

![Model class diagram](/FPMAS/FPMAS/wiki/spatial-model/figures/diagram.png)

The `api::Model` interface and its implementation usage, `Model`, have already
been described in the [[Agent Model]] tutorial series. Since `SpatialModels`
extends those classes, every features described in those tutorials are also
available for `SpatialModels`.

Moreover, `Graph Based Models` and `Grid Based Models` are only specializations
of the `SpatialModel` implementation. In consequence, features of those classes
are almost fully described by the `api::Model` and `api::SpatialModel`
interfaces, which documentations are available [here]().

# Table of Contents
- [Graph Based Spatial Model](/FPMAS/FPMAS/wiki/Graph-Based-Spatial-Model)
- [Grid Based Spatial Model](/FPMAS/FPMAS/wiki/Grid-Based-Spatial-Model)
- [Grid Cell Extension](/FPMAS/FPMAS/wiki/Grid-Cell-Extension)
