# FreeDTS v2.2: Major Developments and New Capabilities

FreeDTS v2.2 represents a significant step towards a more flexible, extensible, and computationally efficient framework for mesoscale simulations of biological membranes. While preserving the underlying dynamically triangulated surface approach, this version introduces important developments in software architecture, membrane topology, and simulation capabilities, while laying the groundwork for further improvements in parallel computing.

## 1. Modular Architecture and Self-Registration

One of the most important developments in FreeDTS v2.2 is the introduction of a **modular factory-based architecture with self-registration of simulation components**. In previous versions, implementing a new simulation method often required modifying central parts of the program, particularly the input parser and algorithm-selection logic. This created dependencies between otherwise independent components and made the code increasingly difficult to maintain and extend.

The new architecture substantially reduces these limitations. Individual simulation methods can now register themselves with the appropriate factory, allowing the program to identify and instantiate them directly from user-defined input parameters. Consequently, **new physical models, Monte Carlo algorithms, interaction potentials, and simulation schemes can be incorporated without repeatedly modifying the central simulation code**.

This development is particularly important for a scientific simulation platform such as FreeDTS, where new theoretical models and computational methods are continually being developed. The modular structure improves code maintainability, facilitates independent development and testing, and makes it easier for external researchers to contribute new functionalities. It also provides a foundation for expanding FreeDTS into a broader, community-driven simulation framework.

## 2. Dynamic Membrane Topology

A major scientific development in v2.2 is the extension of **dynamic membrane topology**, particularly through a triangular-prism-based Monte Carlo approach to membrane fission and fusion.

Unlike conventional triangulation moves, which modify the local connectivity while preserving the global topology, these operations allow the connectivity of membrane surfaces to change. This opens the possibility of investigating processes such as vesicle formation, membrane scission, membrane fusion, and organelle remodeling within the mesoscale framework.

The new implementation extends the more limited topology-changing capabilities of v2.1 and incorporates energetic and Monte Carlo acceptance considerations associated with topological transitions. Although further validation is required for quantitative applications, this represents an important step towards describing biologically relevant membrane remodeling processes.

## 3. Multilayer Vector Fields

FreeDTS also supports **multiple independent vector-field layers defined on the triangulated membrane surface**. This capability was already present in v2.1 and is retained in v2.2.

The framework allows several vector fields to coexist at each membrane vertex, including configurations with ten vector-field layers. Each field can have its own local orientation and interactions, providing a flexible representation of spatially distributed directional degrees of freedom.

Such a description is relevant for modelling collective orientational order, anisotropic membrane-associated components, and the coupling between local membrane geometry and orientational organization. Importantly, these are multiple fields defined on the same membrane surface, rather than separate physical membrane layers.

## 4. Towards Improved Parallelization

**Further development of parallel Monte Carlo algorithms is underway**, with the aim of improving the computational performance and scalability of FreeDTS. Version 2.2 introduces an additional OpenMP-based vertex-update implementation, providing a basis for exploring more efficient parallel sampling strategies.

Ongoing work will focus on improving parallel execution, numerical reliability, and the ability to simulate larger and more complex membrane systems. These developments are particularly relevant for extending mesoscale simulations towards realistic organelle geometries and, ultimately, cellular-scale membrane architectures.

## Outlook

Taken together, these developments move FreeDTS towards a more modular and extensible computational platform. The combination of a self-registering software architecture, dynamic membrane topology, multilayer vector fields, and ongoing parallelization efforts provides a foundation for incorporating increasingly sophisticated physical models while retaining the computational accessibility of a mesoscale description.