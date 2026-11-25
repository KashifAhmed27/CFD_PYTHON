# cfd-learning

Learning Python CFD from scratch by working through Lorena Barba's *CFD Python: 12 Steps to Navier-Stokes* (CC BY 4.0). I run my own experiments and write my own conclusions for each step. I use AI assistance (Claude) for explanations and code review, and I check every result myself.

## Progress

| Step | Topic | Notebook | Status |
|---|---|---|---|
| 1 | 1D linear convection | `Linear convection01.ipynb` | Done |
| 2 | 1D nonlinear convection | `step02_nonlinear_convection.ipynb` | Done |
| 3 | 1D diffusion | `step03_diffusion.ipynb` | Done |
| 4 | 1D Burgers' equation | `step04_burgers.ipynb` | Done |
| 5–12 | 2D convection through channel flow | | In progress |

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

## Source

Course material: https://github.com/barbagroup/CFDPython

## Author

Kashif Ahmed Soomro, Mechanical Engineering, Hamdard University, Karachi.
ORCID: 0009-0002-4387-4536
