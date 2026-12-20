# InclusionConversion by EquilibriumExchange
**Tested and documented by:** Mark Schuttelaars (mschuttelaars@tudelft.nl)
Date: 20, December, 2026

`EquilibriumExchange` is a module that lets inclusions switch between two types at a fixed chemical potential, mimicking exchange with a bulk reservoir. The number of inclusions is fixed, but the exchange move lets their composition fluctuate and the module samples this equilibrium. This can be used to model proteins that bind to and unbind from the membrane (make one inclusion type identical to the bare membrane) and proteins that switch conformations. In both cases, the membrane shape and inclusion composition equilibrate together, meaning that curvature can drive composition change and composition change can drive shape change.

## Theory
Consider a membrane in a configuration $X$ (vertex positions and triangulation) with $N$ inclusions, each of type 1 or type 2. Let $n_1$ be the number of inclusions of type 1 and $n_2$ the number of inclusions of type 2, with $N=n_1+n_2$. Let $\sigma_i \in \{1, 2\}$ be the type of inclusion $i = 1, \dots, N$. Together with the other Monte Carlo moves, this method samples the distribution:

$$
P(X, \{\sigma_i\}) \propto e^{-\beta\,\left(E(X, \{\sigma_i\}) - \mu n_1\right)},
$$

where $E$ is the total energy of the membrane and inclusions, $\mu$ is the chemical potential of type 1 relative to type 2, and $\beta = 1/k_BT$.

### Chemical potential

The chemical potential as defined $\mu = \mu_1 - \mu_2$ is relative. With separate chemical potentials $\mu_1$ and $\mu_2$,

$$
-\mu_1 n_1 - \mu_2 n_2 = -(\mu_1 - \mu_2)\, n_1 - \mu_2 N .
$$

Since $N$ is fixed, the last term is a constant. Since for exchange moves we are only interested in the relative energy change, only $\mu = \mu_1 - \mu_2$ matters. When $\mu$ is positive, inclusion type 1 is favored, and if $\mu$ is negative inclusion type 2 is favored.

### Trial moves
At each trial move, one of the $N$ inclusions is chosen uniformly and its type is flipped. Since the reverse move selects the same inclusion with the same probability $1/N$, the proposal is symmetric. Therefore the Metropolis acceptance probability is given by

$$
P_{\rm acc} = \min\!\left[1,\; e^{-\beta\,(\Delta E - \mu\, \Delta n_1)}\right], \qquad \Delta n_1 = \pm 1,
$$

where $\Delta E$ is the change of the energy due to the inclusion's interaction with the membrane and other inclusions around it.

## FreeDTS implementation
The move is activated by adding the line

```
InclusionConversion = EquilibriumExchange <period> <rate> <mu> <Type1> <Type2>
```

into the .dts file. The arguments are:

- **`period`**: exchange moves are attempted every `period` MC steps.
- **`rate`**: the number of exchange attempts per inclusion each period steps.
- **`mu`**: the chemical potential of `Type1` relative to `Type2`, in units of the simulation.
- **`Type1`, `Type2`**: the names of the two inclusion types that are exchanged.

The acceptance test and energy update are:

```cpp
    new_energy = m_pState->GetEnergyCalculator()->SingleVertexEnergy(pver); //
    for (std::vector<links *>::iterator it = Affected_links.begin() ; it != Affected_links.end(); ++it){
            new_energy += m_pState->GetEnergyCalculator()->TwoInclusionsInteractionEnergy(*it);
    }
    
    double diff_energy = new_energy - old_energy - chem ;
    double pre_factor = 1.0;
    double U = (*m_Beta) * diff_energy - (*m_DBeta);
    //---> accept or reject the move
    if(pre_factor * exp(-U) > thermal ) {
        //---> Exchange
        (m_pState->GetEnergyCalculator())->AddToTotalEnergy(new_energy - old_energy);
        ...
    }
    else {
        //---> Reject
        ...
        return false;
    }
```

The chemical potential term does not enter the stored energy.

## Analytically tractable case
Consider a case where both the inclusions have the properties of the bare membrane and do not interact. The energy then does not depend on the types, and the only type-dependent parameter is then $\mu$. The distribution of the inclusion types then factorizes and is given by:

$$
P(\{\sigma_i\}) \propto \prod_{i=1}^{N} e^{\beta\mu\,\delta_{\sigma_i,1}} .
$$

Each inclusion is independently of type 1 with probability

$$
p = \frac{e^{\beta\mu}}{1+e^{\beta\mu}},
$$

which is Bernoulli, meaning that the total distribution of the inclusion types is Binomial with

$$
\langle n_1 \rangle = Np, \qquad \mathrm{Var}(n_1) = Np(1-p).
$$

### Quantitative verification
To verify the implementation, a flat membrane with $N=700$ vertices and periodic boundary conditions was simulated. Every vertex carries an inclusion, starting with a $1:1$ ratio. The inclusion parameters are set to the bare membrane parameters ($\kappa = 20$) and do not interact. The chemical potential is swept from $-5, -4, ..., 4, 5$, with 5 independent seeds. Each run was 100000 MC steps, where the first 10000 were discarded as equilibration. The following figure clearly shows that the simulations and analytical derivation agree:

<img width="986" height="395" alt="Screenshot 2026-12-20 at 01 40 29" src="https://github.com/user-attachments/assets/6e9c7332-0ae1-4467-ae11-968ffcc31ba3" />

*Mean fraction (left) and normalized variance (right) of type 1 inclusions against the chemical potential.*

An example of an input file for $\mu = 3$:

```
Seed                     = 1111
Integrator_Type          = MC_Simulation
Set_Steps                = 1 100000
Temperature              = 1 0
Kappa                    = 20 0 0
VertexArea               = 0 0 0 0
; move methods
VertexPositionIntegrator = MetropolisAlgorithm 1 1 0.05
AlexanderMove            = MetropolisAlgorithm 0.2
Dynamic_Box              = IsotropicFrameTension  1 0 XY
InclusionConversion = EquilibriumExchange 1 1.0 3 Pro1 Pro2
; this means that pro1 is preffered over pro2
; to print the total area 
TotalAreaCoupling        = HarmonicPotential 0 0.34
;output management
VisualizationFormat      = VTUFileFormat VTU_F 1000
NonbinaryTrajectory      = TSI TrajTSI 1000
TimeSeriesData_Period    = 100
Restart_Period           = 1000

INCLUSION
Define 2 Inclusions
SRotation Type  K   KG  KP  KL  C0  C0P  C0L
1         Pro1  20  0   0   0   0   0    0
1         Pro2  20  0   0   0   0   0    0

GenerateInclusions
Selection_Type Random
TypeID     1     2
Density    0.5  0.5
```

## Complex regime
To show a possible use of the EquilibriumExchange module, it was applied to a tubular membrane with a curvature sensing protein that assembles into filaments on the membrane. In this setup, the membrane shape and protein composition on the membrane are linked and the system shows hysteresis.

### Setup
The starting membrane was a bare tube, generated using `GEN -box 40 40 60 -type channel -N 8`, and equilibrated without inclusions for 20000 MC steps. Every vertex carries an inclusion, and the simulation starts with only `Pro2`. The inclusions are as follows:

- **`Pro2`** has the exact properties of the bare membrane.
- **`Pro1`** is an anisotropic protein with a preferred saddle-shaped curvature ($C_0^P = 0.55$, $C_0^L = -0.55$). Neighbouring `Pro1` inclusions attract each other through an orientation-dependent interaction that favours end-to-end and side-by-side alignment, so they can form filaments.

### Hysteresis protocol
The experiment was started with a bare tube at $\mu = -4$ and this was increased in steps of 0.5 up to $\mu = 3$, and then decreased in steps of 0.5 down to $\mu = -8$. Each value of $\mu$ was run for $100000$ MC steps, and was started from the last membrane configuration of the previous step. A new seed was used for each value of $\mu$ and a single sweep was performed.

### Results
During the forward sweep, the tube stays bare up to $\mu=-1$ after which rings form around the tube. This is due to the large energy penalty of a single `Pro1` binding. During the reverse sweep the rings do not disappear until a very low chemical potential at $\mu = -7.0$, $-7.5$ and $-8.0$. This is due to the strong end-to-end attraction and curvature set by `Pro1`.

Movie of the sweep, showing the membrane with `Pro1` (top) and the number of bound `Pro1` against $\mu$ (bottom): 
https://github.com/user-attachments/assets/321ec532-89a2-45f0-bbbf-e4e9ff8f4407

The input file for a single step (`Seed` and `MU_VALUE` are replaced by the seed and chemical potential of that step):

```
Integrator_Type          = MC_Simulation
Set_Steps                = 1 100000
Seed                     = 1
Temperature              = 1 0
Kappa                    = 20 0 0
VertexArea               = 0 0 0 0
VertexPositionIntegrator = MetropolisAlgorithm 1 1 0.05
AlexanderMove            = MetropolisAlgorithm 1
InclusionPoseIntegrator  = MetropolisAlgorithm 1 1
InclusionConversion      = EquilibriumExchange 1 1.0 MU_VALUE Pro1 Pro2
TotalAreaCoupling        = HarmonicPotential 1000 0.30
VisualizationFormat      = VTUFileFormat VTU_F 1000
NonbinaryTrajectory      = TSI TrajTSI 1000
TimeSeriesData_Period    = 100
Restart_Period           = 1000

INCLUSION
Define 2 Inclusions
SRotation Type  K   KG  KP  KL  C0   C0P   C0L
2         Pro1  20  0   50  50  0    0.55   -0.55
1         Pro2  20  0   0   0   0    0     0

GenerateInclusions
Selection_Type Random
TypeID     1     2
Density    0.0  1.0

Inclusion-Inclusion-Int
1  1  5   2  -3.5  -4  -3.0
1  2  0
2  2  0
```

`GenerateInclusions` is only used for the first step, which starts from the tube's `.top` file. Every later step starts from the last `.tsi` snapshot of the previous step.