# cfd-learning

Learning Python CFD from scratch by working through Lorena Barba's *CFD Python: 12 Steps to Navier-Stokes* (CC BY 4.0). I run my own experiments and write my own conclusions for each step. I use AI assistance (Claude) for explanations and code review, and I check every result myself.

## Progress

| Step | Topic | Notebook | Status |
|---|---|---|---|
| 1 | 1D linear convection | `Linear convection01.ipynb` | Done |
| 2 | 1D nonlinear convection | `step02_nonlinear_convection.ipynb` | Done |
| 3 | 1D diffusion | `step03_diffusion.ipynb` | Done |
| 4 | 1D Burgers' equation | `step04_burgers.ipynb` | Done |
| 5 | 2D linear convection | `step05_2d_linear_convection.ipynb` | Done |
| 6 | 2D nonlinear convection | `step06_2d_nonlinear_convection.ipynb` | Done |
7 | 2D diffusion | `step07_2d_diffusion.ipynb` | Done |
8 | 2D Burgers' equation | `step08_2d_burgers.ipynb` | Done |
| 9 | Laplace's equation | `step09_laplace.ipynb` | Done |
| 10 | Poisson's equation | `step10_poisson.ipynb` | Done |
| 11 | Cavity flow (Navier-Stokes) | `step11_cavity.ipynb` | Done |
| 12 | Channel flow | `step12_channel.ipynb` | Done |

## Step 1: 1D linear convection

- The first-order upwind scheme is stable only when CFL = cΔt/Δx ≤ 1. At CFL = 1.05 the solution overshoots to 4.39 and undershoots to −1.39.
- The scheme smears sharp edges (numerical diffusion). Halving Δt at fixed Δx (CFL 0.5 → 0.25) lowered the peak from 1.971 to 1.926.
- Refining the grid at CFL = 0.5 recovered the peak (1.997 at nx = 81, 2.000 at nx = 161).

## Step 2: 1D nonlinear convection

- The stability limit is u_max·Δt/Δx ≤ 1, since the wave speed is now u itself.
- Non-conservative upwind at CFL = 1 missed the expansion fan and lost most of the conserved area (0.201 vs 0.550), giving a wrong shock.
- The conservative form, u_t + (u²/2)_x = 0, kept the area exactly. Its L1 error against the exact solution fell from 0.162 to 0.095 to 0.055 as the grid was refined (nx = 41, 81, 161, CFLmax = 0.5).
- Takeaway: for problems with shocks, use a conservative discretisation.

## Step 3: 1D diffusion

- The hot section spreads and flattens in place (peak 2.0 → 1.739 at t = 0.1) and stays between the initial minimum and maximum.
- The explicit scheme is stable only when σ = αΔt/Δx² ≤ 0.5. At σ = 0.55 and 0.6 the solution zigzags, reaching 4.16/−1.06 and 42.9/−39.1.
- Reason: for σ > 0.5 the weight on the centre node, 1 − 2σ, is negative, so errors grow each step.
- Against an exact solution, doubling nx cut the error by about 4 (second order in space), but needed 4 times as many time steps (45 → 180 → 720) because Δt ∝ Δx².

## Step 4: 1D Burgers' equation

- Burgers' equation is convection plus diffusion, solved on a periodic domain and compared with the exact solution.
- Stability needs both CFL ≤ 1 and σ ≤ 0.5. Here CFL was the limit: dt = 0.012 (CFL 1.34, σ = 0.21) blew up, while dt = 0.008 (CFL 0.89) was stable.
- The tutorial's non-conservative scheme placed the sharp front too far left (4.461 vs exact 4.712 at nx = 101) and lost area (24.056 vs 25.133).
- A conservative version fixed both: area conserved exactly, and L1 error fell 0.297 → 0.147 → 0.074 as nx doubled (101, 201, 401).
- Same lesson as Step 2: use a conservative form when sharp fronts are present, especially when they are thinner than a grid cell.
## Step 5: 2D linear convection

- A hot square patch carried diagonally across a plate: its centre moved from (0.75, 0.75) to about (1.15, 1.15) at t = 0.4, and the total heat stayed exactly 0.2756.
- The upwind scheme smears the sharp edges (numerical diffusion), as in Step 1.
- The stability limit is σ = cΔt/Δx ≤ 0.5, not 1: the weight on the centre cell is 1 − 2σ, which turns negative above 0.5. σ = 0.55 gave max 3.49 / min −1.31, and σ = 0.6 gave 83.7 / −81.7.
- Smaller σ gave a larger error (L1 0.1467 at σ = 0.1 vs 0.1076 at σ = 0.5), the same effect as in Step 1.
- With σ = 0.2, doubling nx (41, 81, 161) cut the L1 error only from 0.1991 to 0.1387 to 0.0979, because the patch has sharp edges. Each doubling costs about 8 times more work in 2D.
## Step 6: 2D nonlinear convection

- A patch of fast fluid (u = v = 2) in slower fluid (u = v = 1), with each velocity carried by the flow itself. The peak reached (1.46, 1.46) by t = 0.4, further than in Step 5.
- The front is steep and the back is gradual, the same shock-and-fan shape as in Step 2.
- Symmetry check: u and v must be identical here, and the largest difference was 0.0.
- The stability limit is σ = Δt/Δx ≤ 0.25 (centre weight 1 − 4σ). σ = 0.1 to 0.25 was stable, and σ = 0.3 and 0.4 blew up.
- Finer grids recovered the peak toward 2 (1.790, 1.931, 1.992, 2.000 for nx = 41 to 321).
- The total of u − 1 is not conserved for these equations, so it is not a valid error check here.
## Step 7: 2D diffusion

- A hot square patch on a plate with the edges held at T = 1 spread in place (peak 2.0 → 1.61, still centred at (0.75, 0.75)), with no movement, unlike Steps 5 and 6.
- The stability limit is σ = νΔt/Δx² ≤ 0.25 (centre weight 1 − 4σ), half the 1D limit from Step 3. σ = 0.3 and 0.4 blew up.
- σ = 0.26 looked fine at T = 0.5 but blew up at T = 3, while σ = 0.25 stayed stable, so a short run can hide an instability.
- Against an exact solution, doubling nx cut the error by about 4 (8.56e-04 → 1.24e-05 from nx = 11 to 81), but each doubling costs about 16 times more work in 2D.

## Step 8: 2D Burgers' equation

- Convection steepened the front and viscosity widened it. With ν = 0.01 the peak was 1.801 and the front width 0.212, against 1.931 and 0.035 for ν = 0 (the Step 6 case, reproduced exactly).
- More viscosity gave a lower peak and a wider front (ν = 0.1: peak 1.358, width 0.495).
- The stability limit combines both effects: Δt ≤ 1/(4/Δx + 4ν/Δx²). Safety 0.5 to 1.1 was stable, and 1.3 and 1.6 blew up.
- Compared with an nx = 321 solution, the difference fell 0.0798 → 0.0412 → 0.0159 for nx = 41, 81, 161, while time steps rose 48 → 112 → 288.

## Step 9: Laplace's equation

- Steady conduction in a 2 × 1 plate (left edge T = 0, right edge T = y, top and bottom insulated), solved by sweeping until the relative change fell below a tolerance and compared with an exact series solution.
- The L1 error stopped improving at about 3.8e-03. At tol = 1e-4 it was 4.49e-02, about 12 times larger, so a small change between sweeps does not mean a small error.
- Doubling nx cut the L1 error from 4.36e-02 to 2.83e-03 (nx = 11 to 81), but iterations grew from 582 to 26812, about 3.5 times per doubling.
- The largest error sits at the corner (2, 0) and equals dy, because the two boundary conditions conflict there, so I used the L1 error.
## Step 10: Poisson's equation

- Steady conduction in a 2 × 1 plate with a heat source (b = −100) and a sink (b = +100), edges at T = 0: a hot spot near (1.5, 0.75) and a cold spot near (0.5, 0.25).
- A fixed 100 sweeps gave a peak of 0.0451, but the converged value is 0.0551, so convergence should be checked, not assumed.
- A direct sparse solve matched converged Jacobi to 1.5e-06. Against an exact solution, doubling nx cut the error by about 4 (2.701e-02 → 4.370e-04), while Jacobi sweeps grew about 3.8 times per doubling (201 → 11087).
- A fixed b = 100 on one node is a different physical source on each grid (peak 0.3433 → 0.0024). With a fixed physical source the peak grows by about 0.009 per doubling, the logarithmic singularity of a 2D point source.
## Step 11: Cavity flow (Navier-Stokes)

- A lid-driven cavity: the lid drags fluid to the right and a vortex forms near the lid. The solver combines the 2D Burgers equations (Step 8) with a pressure Poisson equation (Step 10) solved at every time step.
- At Re = 100 the centreline velocity differs from the Ghia et al. benchmark by an RMS of 0.0257, 0.0197 and 0.0186 for nx = 21, 41 and 81, so refining the grid barely helps.
- Setting the lid pressure to zero gradient instead of p = 0 cut the RMS from 0.0197 to 0.0070 at nx = 41, so the pressure boundary condition matters a great deal.
## Step 12: Channel flow

- Flow between two plates pushed by a body force with periodic ends, compared with the exact profile u = F/(2ν)·y(2 − y) (peak 5.0 for F = 1, ν = 0.1).
- The tutorial's stopping tolerance of 1e-3 gave a peak of 3.4949 (about 30% low, error 1.51). With tol = 1e-8 the peak was 5.0000 (error 2.11e-05).
- The error fell about 10 times for each factor of 10 in the tolerance, because the flow approaches steady state like e^(−0.247t).
- v stayed exactly 0 and the flow stayed uniform in x, so only viscous diffusion balancing the force remained. The peak scales as F/ν.

## Source

Course material: https://github.com/barbagroup/CFDPython

## Source

Course material: https://github.com/barbagroup/CFDPython

## Author

Kashif Ahmed Soomro, Mechanical Engineering, Hamdard University, Karachi.
ORCID: 0009-0002-4387-4536
