# SC-SetDiff

**Geometry-Aware Diffusion Local Planning for Dynamic Robot Navigation**

> **Status:** Manuscript under review. Code, pretrained checkpoints, and evaluation scripts will be released upon acceptance.

---

## Closed-Loop Navigation Demos

| Unseen Dynamic Crowd (`ep010`) | Unseen Cluttered Passage (`ep041`) |
| :---: | :---: |
| ![Demo ep010](assets/demo_ep010.gif) | ![Demo ep041](assets/demo_ep041.gif) |

| Zero-Shot Structured Maze (`ep043`) | Zero-Shot Dynamic Zigzag (`ep088`) |
| :---: | :---: |
| ![Demo Maze ep043](assets/demo_maze.gif) | ![Demo Zigzag ep088](assets/demo_zigzag.gif) |

*Note: Maze and Zigzag demos run the frozen `Global_1` checkpoint zero-shot with no retraining on corridor or maze walls.*

---

## Overview

![SC-SetDiff Architecture](assets/architecture.png)

**SC-SetDiff** is a real-time geometry-aware diffusion local planner for Ackermann mobile robots in dynamic pedestrian crowds. Trained strictly on public offline demonstrations without modifying the 13.32M-parameter 1D U-Net backbone, it combines sampling-time differentiable Ackermann–ESDF training, safety-constrained candidate set-utility fine-tuning, and batched hard-screened ranking with a velocity-adaptive dynamic safety margin (`22.8 ms` median latency on an RTX 4090).

<p align="center">
  <img src="assets/pareto_sr_spl.png" width="58%" alt="Safety-Efficiency Pareto Frontier"/>
</p>

- **Unseen Dynamic Crowds (200 scenarios, 3 seeds, `seed_env = 31415`):** `SC-SetDiff+VM` achieves **90.50%** success rate (**0.00%** timeouts) and **0.760** approximate SPL at matched $H=2$ (+17.50 pp over `LDP DDIM-5`, +3.00 pp over `NeuPAN-H2`, −57.7% pedestrian collisions vs. fixed-margin deployment), and **91.00%** success rate with **1.83%** pedestrian collisions at $H=1$.
- **Zero-Shot Cross-Topology Transfer (200 scenarios, matched $H=2$, zero retraining):** Transfers from open-room demonstrations to structured **Maze** (**78.0%** SR, +21.0 pp over `LDP DDIM-5`, halving static collisions) and narrow dynamic **Zigzag** corridors (**47.0%** SR, +15.0 pp over `NeuPAN-H2`, cutting timeouts by 42.0 pp).

---

## Release Plan

- [ ] Training & fine-tuning code (`Stage 1` & `Stage 2`)
- [ ] Real-time inference (`SC-Rank + VelMargin`) & ROS evaluation scripts
- [ ] Pretrained checkpoints
