# SC-SetDiff

**Geometry-Aware Diffusion Local Planning for Dynamic Robot Navigation**

> **Status:** Manuscript under review. Code, pretrained checkpoints, and evaluation scripts will be released upon acceptance.

---

## Closed-Loop Navigation Demos

| Unseen Dynamic Crowd (`ep010`) | Unseen Cluttered Passage (`ep041`) |
| :---: | :---: |
| ![Demo ep010](assets/demo_ep010.gif) | ![Demo ep041](assets/demo_ep041.gif) |

---

## Overview

![SC-SetDiff Architecture](assets/architecture.png)

**SC-SetDiff** is a real-time geometry-aware diffusion local planner for Ackermann mobile robots in dynamic pedestrian crowds. Trained strictly on public offline demonstrations, it combines sampling-time differentiable geometric internalization, safety-constrained candidate set-utility fine-tuning, and batched hard-screened ranking with a velocity-adaptive dynamic safety margin (`22.8 ms` median latency on an RTX 4090).

<p align="center">
  <img src="assets/pareto_sr_spl.png" width="55%" alt="Safety-Efficiency Pareto Frontier"/>
</p>

Across 200 unseen dynamic scenarios (`seed_env = 31415`), **`SC-SetDiff+VM`** achieves **90.50%** success rate (**0.00%** timeouts) and **0.760** approximate SPL at matched $H=2$, and **91.00%** success rate with **1.83%** pedestrian collisions at $H=1$.

---

## Release Plan

- [ ] Training & fine-tuning code (`Stage 1` & `Stage 2`)
- [ ] Real-time inference (`SC-Rank + VelMargin`) & ROS evaluation scripts
- [ ] Pretrained checkpoints
