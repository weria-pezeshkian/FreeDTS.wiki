## Dynamic Topology

**Requires FreeDTS version 2.2 or later.**

The `TriangularPrism` method allows the membrane topology to evolve through **fusion and fission** Monte Carlo moves. These moves change the local mesh connectivity while keeping the number and positions of vertices unchanged.

### Input

```ini
DynamicTopology = TriangularPrism 1 -20 MAP.xvg
```

The general syntax is:

```ini
DynamicTopology = TriangularPrism Period kG [MAP_file]
```

| Parameter | Description |
| --- | --- |
| `Period` | Number of simulation steps between topology-update attempts. `1` enables attempts at every step; `0` disables them. |
| `kG` | Gaussian curvature modulus, using the convention \(E_G = k_G \int K\,dA\). |
| `MAP_file` | Optional topology-map file passed to the triangular-prism builder. If omitted, the builder uses its default behaviour. |

In the example above, topology moves are attempted at every simulation step, with `kG = -20` and `MAP.xvg` supplied as the topology-map file.

### How it works

The method uses a local transformation involving six vertices:

- **Fusion:** Two nearby, disconnected triangles are replaced by the triangulated sides of a triangular prism, creating a membrane neck.
- **Fission:** A suitable triangular-prism neck is removed and replaced by two triangular caps, closing the membrane on both sides.

Fusion can connect separate membrane components or create a handle within the same membrane. Fission can separate a membrane into components or remove a handle, depending on the surrounding connectivity.

At each scheduled topology update, the algorithm:

1. Searches for eligible necks and, if any are found, randomly selects one for a fission attempt.
2. Searches the updated mesh for eligible fusion configurations and, if any are found, randomly selects one for a fusion attempt.
3. Evaluates each proposed move and either accepts it or restores the previous configuration.

Thus, each scheduled update can attempt **up to one fission move and one fusion move**. An attempt does not guarantee a topology change.

### Geometric eligibility

Fusion candidates must be sufficiently close under periodic boundary conditions. The two triangles must not share vertices, and their vertices must not already be directly connected across the pair. The triangular-prism builder then checks for an admissible connecting topology.

Fission candidates must have the required prism connectivity, and the proposed triangular caps must satisfy the face-angle checks.

### Energy and acceptance

Each move is evaluated using a Metropolis–Hastings acceptance test. The energy change includes the affected local membrane and interaction energies, together with any enabled volume, total-area and global-curvature coupling terms.

The Gaussian curvature contribution is:

| Move | Gaussian energy change |
| --- | --- |
| Fusion | \(\Delta E_G = -4\pi k_G\) |
| Fission | \(\Delta E_G = +4\pi k_G\) |

With this sign convention, a negative `kG` favours fission and opposes fusion **through the Gaussian term alone**. Acceptance also depends on the other energy contributions and on the relative numbers of available forward and reverse proposals.

Rejected moves restore the previous mesh connectivity and affected local state.

### Example topology-map file

An example is available here: [FusionMAP.xvg](https://github.com/weria-pezeshkian/FreeDTS/blob/master/Files/SupportFiles/FusionMAP.xvg).

If you save it as `FusionMAP.xvg`, use:

```ini
DynamicTopology = TriangularPrism 1 -20 FusionMAP.xvg
```