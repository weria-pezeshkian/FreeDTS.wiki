```ini
;VertexPositionIntegrator = MetropolisCheckerboard x y R
VertexPositionIntegrator = MetropolisCheckerboard 1 1 0.05
```

> An OpenMP-based multithreaded algorithm that updates vertex positions using a checkerboard Metropolis scheme. Spatial cells of the same colour are processed in parallel, while vertex moves within each cell are performed sequentially. The parameters `x` and `y` control the move-attempt rates for surface and edge vertices, respectively, and `R` sets the displacement scale. The grid is randomly shifted between sweeps, and moves that leave their assigned cell are rejected. For a fixed seed and configuration, results are reproducible across thread counts.

**Note:** Global constraints, such as volume and total-area coupling, are treated approximately. During each colour update, a cell accounts for its own accepted changes but does not see changes in other cells until the colour update is complete. Use `MetropolisAlgorithm` when exact sequential evaluation of global couplings is required.

**Note:** Bond interactions and vertex–vertex nonbonded interactions are not supported; use `MetropolisAlgorithm` for systems containing these terms.