# Parallelisation Using a Colouring Scheme
Credit: Valentin Maurer 

The `MetropolisCheckerboard` integrators use OpenMP to parallelise vertex-position updates and edge flips. Both divide the simulation domain into spatial cells and assign colours so that cells processed simultaneously have non-overlapping local update regions.

Within each cell, trial moves are evaluated sequentially using the Metropolis algorithm. Cells of the same colour are processed in parallel, and their accumulated changes are committed before the next colour is processed.

## How the Colouring Scheme Works

At each sweep:

1. The simulation domain is divided into a grid of spatial cells.
2. The grid is randomly shifted to avoid permanently confining updates to fixed cell boundaries.
3. Cells are assigned colours according to the parity of their grid indices, giving eight colours in three dimensions.
4. The colours are processed in a random order.
5. Cells of the current colour are processed in parallel, with a separate random-number stream for each cell.
6. Accumulated changes are committed in a fixed cell order before processing the next colour.

Cell widths are chosen to separate the local regions affected by simultaneous updates. The spatial grid and colouring are managed automatically.

## Vertex-Position Evolution

```ini
;VertexPositionIntegrator = MetropolisCheckerboard x y R
VertexPositionIntegrator = MetropolisCheckerboard 1 1 0.05
```

The parameters are:

| Parameter | Meaning |
|---|---|
| `x` | Move-attempt rate for surface vertices. |
| `y` | Move-attempt rate for edge vertices, meaning vertices on the membrane boundary. |
| `R` | Displacement scale for trial vertex moves. |

Each vertex is assigned to the cell containing its position. Within a cell, the integrator proposes displacements and evaluates them sequentially. Accepted moves are therefore visible to subsequent moves in that cell.

A proposed move that takes the vertex outside its assigned cell is rejected. The random shift of the grid between sweeps allows vertices to explore space beyond any particular cell boundary over successive sweeps.

Vertex moves change the membrane geometry while preserving mesh connectivity.

## Edge-Flip Evolution

The edge-flip integrator is also named `MetropolisCheckerboard` and takes a single parameter, `rate`, which controls the edge-flip attempt rate.

An edge flip changes the local triangulation. For two triangles sharing an edge between vertices `a` and `b`, with opposite vertices `c` and `d`, the proposed flip replaces the shared edge `a–b` with `c–d`. Vertex positions remain unchanged, but local connectivity and the associated geometric and energetic quantities can change.

Each candidate edge belongs to the spatial cell containing its midpoint. A flip must keep the midpoint of the replacement edge within the same assigned cell. This restriction preserves the separation between simultaneously processed update regions.

Within each cell, eligible flips are attempted sequentially and evaluated by the edge-flip kernel. Accepted flips affect subsequent proposals in that cell.

**Note:** The `rate` parameter controls edge-flip attempts. It is distinct from `y` in the vertex-position integrator, which controls displacement attempts for boundary vertices.

## Metropolis Acceptance

For a valid trial move with energy change ΔE, the standard equilibrium Metropolis acceptance probability is

\[
P_{\mathrm{accept}} = \min\left(1,\exp[-\beta\Delta E]\right),
\]

where β is the inverse thermal energy.

Moves that lower the energy are accepted, while moves that raise it are accepted with the corresponding Boltzmann probability. Geometric and other validity checks can reject a proposal before the acceptance test.

For local interactions, the colouring scheme separates the regions affected by simultaneous moves. Global couplings require additional care, as described below.

## Global Constraints and Couplings

Global quantities are committed after each colour has been processed. During a colour update, each cell uses the previously committed global totals together with its own pending changes. It does not see pending changes from other cells of the same colour.

Consequently, global and group couplings are treated approximately. For example, with a total-area or volume-dependent energy, a trial move does not include changes currently being accumulated in other simultaneously processed cells.

This approximation remains even when the checkerboard integrator runs with a single thread, because the commit schedule is unchanged.

**Note:** Use the serial `MetropolisAlgorithm` when exact sequential evaluation of global couplings is required. Reproducibility across thread counts does not remove this approximation.

## Supported Interactions

The checkerboard integrators do not support bond interactions or vertex–vertex nonbonded interaction terms. These configurations are refused rather than silently omitting their energy contributions.

Use `MetropolisAlgorithm` for systems containing these terms.

## Reproducibility and Performance

The per-cell random-number streams and fixed commit order make results reproducible across thread counts for a fixed seed, configuration, and executable environment. Trajectories differ from those generated by the serial integrator because the proposal order and random-number streams differ.

Parallel performance depends on the number of occupied cells of each colour and how evenly work is distributed among them. Larger systems generally provide more opportunities for concurrent updates; small systems may offer limited speed-up.

Both vertex moves and edge flips contribute to membrane evolution: vertex moves update its geometry, while edge flips rearrange its triangulation.