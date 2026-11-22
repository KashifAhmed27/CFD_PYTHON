# cfd-learning

Learning Python CFD from scratch by working through Lorena Barba's *CFD Python: 12 Steps to Navier-Stokes* (CC BY 4.0). The notebooks are my own re-implementations, with my own experiments and analysis.

## Progress

| Step | Topic | Notebook | Status |
|---|---|---|---|
| 1 | 1D linear convection | `Linear convection01.ipynb` | Done |
| 2 | 1D nonlinear convection | `step02_nonlinear_convection.ipynb` | Done |
| 3–12 | Diffusion through channel flow | | In progress |

## Step 1 key findings

- The first-order upwind scheme is stable only for CFL = cΔt/Δx ≤ 1. At CFL = 1.05 the solution overshoots to 4.39 and undershoots to −1.39.
- Numerical diffusion smears the wave. Halving Δt at fixed Δx (CFL 0.5 → 0.25) lowered the peak from 1.971 to 1.926.
- Refining the grid at CFL = 0.5 recovered the peak (1.997 at nx = 81, 2.000 at nx = 161).

## Step 2 key findings

- Stability limit is u_max·Δt/Δx ≤ 1, since the wave speed is now u itself.
- Non-conservative upwind at CFL = 1 missed the expansion fan and lost most of the conserved area (0.201 vs 0.550), giving a wrong shock.
- The conservative form, u_t + (u²/2)_x = 0, kept the area exactly. Its L1 error against the exact solution fell from 0.162 to 0.095 to 0.055 as the grid was refined (nx = 41, 81, 161, CFLmax = 0.5).
- Takeaway: for problems with shocks, use a conservative discretisation.

## Source

Course material: https://github.com/barbagroup/CFDPython

## Author

Kashif Ahmed Soomro, Mechanical Engineering, Hamdard University, Karachi.
ORCID: 0009-0002-4387-4536
