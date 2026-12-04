# Flow-Matching-Control

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Paper](https://img.shields.io/badge/Paper-PDF-b31b1b.svg)](https://denglinc.github.io/assets/pdf/cheng2026coupling_flow_matching.pdf)
[![IROS 2026 Workshop](https://img.shields.io/badge/IROS%202026-CompRobotis%20Workshop-0e8a6d.svg)](https://compositional-robotics.github.io/)
[![CI](https://github.com/denglinc/Flow-Matching-Control/actions/workflows/ci.yml/badge.svg)](https://github.com/denglinc/Flow-Matching-Control/actions/workflows/ci.yml)

Official implementation of **Coupling Flow Matching Policy to Receding-Horizon Control through Time-to-Execution**
(Denglin Cheng and Yanran Ding, Department of Robotics, University of Michigan).

![Coupled Horizon Schedules](assets/coupled_schedules.png)

Two self-contained studies compare flow matching action-chunk policies for receding-horizon control on Push-T under one fixed protocol. In each study, four methods share the same network (`144,394` parameters), training recipe, and compute budget, differing only in how the source distribution is constructed, which flow times training samples, and whether partial generation is carried across replans.

| Study | Simulator | Included Artifacts |
| --- | --- | --- |
| [Pymunk-Gym-PushT](Pymunk-Gym-PushT/README.md) | `gym-pusht`, 2-D Pymunk physics (state-based) | `uv.lock`, 12 checkpoints |
| [Drake-Hydroelastic-PushT](Drake-Hydroelastic-PushT/README.md) | Drake hydroelastic contact, 7-DoF KUKA iiwa14 | `uv.lock`, 12 checkpoints, 342 demos (`demos_all.zarr`) |

---

## Results at NFE = 1

Main comparison at **one vector-field evaluation per replan** (`NFE = 1`; mean ± sample std across 3 training seeds, 2,700 paired episodes per cell):

| Method | Key | Pymunk Max Cov. | Pymunk Success@0.90 | Drake Max Cov. | Drake Success@0.90 |
| --- | --- | :---: | :---: | :---: | :---: |
| Vanilla CFM | `cfm_restart` | `0.508 ± 0.015` | `0.133 ± 0.049` | `0.556 ± 0.039` | `0.222 ± 0.041` |
| WarmPrior ($H_e$ warm) | `warm2` | `0.548 ± 0.024` | `0.121 ± 0.019` | `0.551 ± 0.016` | `0.230 ± 0.046` |
| Forecast Weight ($\alpha = 2$) | `forecast_weight_a2` | `0.721 ± 0.064` | `0.440 ± 0.076` | `0.810 ± 0.036` | `0.580 ± 0.094` |
| **Fully Coupled ($\alpha = 2$)** | `coupled_a2` | **`0.862 ± 0.004`** | **`0.703 ± 0.013`** | **`0.850 ± 0.006`** | **`0.796 ± 0.009`** |

---

## Quickstart

Both subprojects manage isolated environments with [uv](https://docs.astral.sh/uv/) and run full evaluation on CPU (no GPU required unless retraining from scratch).

### 1. Pymunk-Gym-PushT

```bash
cd Pymunk-Gym-PushT
uv sync --frozen
uv run python -m pusht_flow.checks       # 73 pre-flight invariant checks
uv run python -m pusht_flow.sweep        # evaluates all 12 cells (resumable; --smoke for quick check)
```

### 2. Drake-Hydroelastic-PushT

```bash
cd Drake-Hydroelastic-PushT
uv sync --frozen
uv run python -m pusht_drake.checks      # 105 simulator-free invariant checks
uv run python -m pusht_drake.evaluate --method coupled_a2 --seed 0 --block 1000
uv run python -m pusht_drake.replay --method coupled_a2 --seed 0 --episode 0  # interactive HTML replay
```

See [Pymunk-Gym-PushT/README.md](Pymunk-Gym-PushT/README.md) and [Drake-Hydroelastic-PushT/README.md](Drake-Hydroelastic-PushT/README.md) for full sweeps, retraining commands, determinism guarantees, and per-seed tables.

> Note: Both studies evaluate the same four method keys (`cfm_restart`, `warm2`, `forecast_weight_a2`, `coupled_a2`) with matching `144,394`-parameter networks, but their implementations differ in adaLN nonlinearity and module construction order, so checkpoints are not interchangeable across studies.

---

## License

MIT — see [LICENSE](LICENSE). Third-party components retain their original licenses and attributions, documented in [Drake-Hydroelastic-PushT/NOTICE.md](Drake-Hydroelastic-PushT/NOTICE.md) and [Pymunk-Gym-PushT/NOTICE.md](Pymunk-Gym-PushT/NOTICE.md).
