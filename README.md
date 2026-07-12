# PINN Benchmarks — Allen–Cahn / Burgers / RLC

A benchmarking study of **physics-informed neural networks (PINNs)**: how
architectural choices and adaptive collocation sampling affect accuracy on
stiff PDE/ODE problems, measured against high-accuracy spectral references.

> **Curated portfolio release.** This repository shows the study's *structure,
> cited configuration, and representative results*. The novel network bodies,
> the RAD adaptive-sampler internals, the spectral reference solvers, and the
> training loop are **withheld pending academic publication** — see the trimmed
> notebook and [Withheld](#withheld). Code is shared for review only; see
> [LICENSE](LICENSE).

**Stack:** Python · PyTorch · NumPy · SciPy · Matplotlib

## Highlights

- Clean ablation of **Fourier features × gated MLP × RAD adaptive sampling** on
  stiff PDEs, scored against double-precision spectral references.
- Rigorous, **fully-cited** experimental design (seeds, fairness rules, L-BFGS
  refinement) — reproducible methodology.
- Problem-aware metrics including Allen–Cahn **interface-width / position** error.

## What is benchmarked

- **Problems:** Allen–Cahn (reaction–diffusion PDE), Burgers (PDE), and an RLC
  circuit (ODE).
- **Model ablations:** Fourier-feature input encoding, gated (attention-style)
  MLP trunk, and **RAD** (residual-based adaptive distribution) collocation
  resampling — each toggled independently.
- **References:** double-precision spectral solvers (Strang splitting with
  2/3 de-aliasing) as ground truth.
- **Optimization:** Adam followed by optional L-BFGS refinement.
- **Metrics:** relative-L2 and max error; for Allen–Cahn, additionally
  interface-width and interface-position error — aggregated across random seeds.

All hyperparameter choices are **cited to prior work** (Raissi 2019, Wang 2021,
Wu 2022, Tancik 2020, Lu 2021, Strang 1968, Orszag 1971, Wight 2020) and are
listed verbatim in the notebook's `CONFIG`.

## Representative figures

Actual outputs of the study (illustrative; **no aggregated metric tables are
published here — they are held for the paper**).

| Allen–Cahn: reference / prediction / \|error\| |
|---|
| ![heatmaps](assets/allen_cahn_heatmaps.png) |

| Cross-section | Adaptive-resampling variant |
|---|---|
| ![cross-section](assets/allen_cahn_crosssection.png) | ![adaptive](assets/adaptive_resampling_solution.png) |

## Contents

```
pinn_benchmark_trimmed.ipynb  # structure + cited config + results (core stubbed)
METHODOLOGY.md                # detailed method / experiment design
assets/                       # representative result figures
LICENSE
```

## Withheld

Held back pending publication:

- Network implementations (Fourier-feature layer, gated MLP, full model)
- Spectral reference solvers and PDE residual definitions
- RAD adaptive-sampler internals
- Loss / training / L-BFGS-refinement loop
- Aggregated quantitative benchmark results

Available for academic review on request.

## License

All rights reserved — see [LICENSE](LICENSE). Published for portfolio and review
only; no reuse without the author's written consent.
