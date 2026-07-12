# Methodology

This document describes the experimental design of the PINN benchmark. It
contains **no proprietary implementation and no unpublished quantitative
results** — those are withheld pending publication.

## Problems

| Name | Type | Domain |
|---|---|---|
| Allen–Cahn | reaction–diffusion PDE | t ∈ [0, 1], x ∈ [−1, 1] |
| Burgers | convection–diffusion PDE | t ∈ [0, 1], x ∈ [−1, 1] |
| RLC | second-order ODE | t ∈ [0, 1] |

## Model ablation switches

Each model is assembled from independently toggled components:

- **Fourier features** — random Fourier-feature input encoding (`m = 32`,
  `sigma = 5`, output dim `2m`) [Tancik 2020].
- **Gated MLP** — attention-style gated trunk vs. a plain tanh MLP
  (`[128, 128, 128, 128]`, Xavier init) [Wang 2021].
- **RAD resampling** — residual-based adaptive distribution of collocation
  points, `p ∝ |r|^k / E[|r|^k] + c` with `k = 2`, `c = 1`, resampled every
  500 iterations replacing 20% of points [Wu 2022].

## Optimization

- Adam, lr `1e-3` with plateau scheduling (patience 500, factor 0.5), gradient
  clipping at 1.0 [Raissi 2019][Wang 2021].
- Optional L-BFGS refinement (max 200 iters) after Adam [Lu 2021].
- Loss: `L = w_res·MSE_res + w_ic·MSE_ic + w_bc·MSE_bc`, with `w_bc = 10` to
  enforce periodicity.
- **Fairness rule:** IC/BC points are fixed and never resampled between the Adam
  and L-BFGS stages.

## References (ground truth)

Double-precision spectral solvers with Strang operator splitting and 2/3
de-aliasing, 512 spectral modes [Strang 1968][Orszag 1971].

## Evaluation

- Relative-L2 error and max absolute error on a `100 × 200` (t, x) grid.
- Allen–Cahn only: interface-width and interface-position error
  (half-maximum / zero-crossing methods) [Wight 2020].
- Each configuration run across seeds `{42, 43, 44}`; results aggregated as
  mean ± std.

## Citations

Raissi et al. 2019 · Wang et al. 2021 · Wu et al. 2022 · Tancik et al. 2020 ·
Lu et al. 2021 · Strang 1968 · Orszag 1971 · Wight & Zhao 2020.
