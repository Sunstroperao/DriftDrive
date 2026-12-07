# DriftDrive: Set-Level Trajectory Drifting for End-to-End Autonomous Driving

**Official implementation of "DriftDrive: Set-Level Trajectory Drifting for End-to-End Autonomous Driving" (AAAI 2027).**

[[Paper]](xxxxxx)

## Overview

**DriftDrive** is a training-only framework that improves the quality of trajectory proposal sets in end-to-end autonomous driving. It addresses the limitation of conventional min-of-N supervision, where only the proposal closest to the logged expert trajectory receives direct regression supervision.

DriftDrive consists of two components:

- **Trajectory Reference Mining (TRM):** Constructs planning-aware positive and negative references from the planner's own proposals using trajectory evaluation signals.
- **Multi-Scale Trajectory Drifting (MSD):** Applies multi-scale attraction and repulsion to supervise the entire proposal set.

DriftDrive can be integrated into existing multi-proposal planners **without modifying their architectures or introducing additional inference-time computation**.

## Main Results

DriftDrive consistently improves planning performance across regression-, diffusion-, and world-model-based planners.

**NAVSIM v1 / v2**

| Planner | PDMS (v1) ↑ | EPDMS (v2) ↑ |
|---|:---:|:---:|
| DrivoR | 92.8 → **93.4** | 88.8 → **89.7** |
| DiffusionDrive | 87.5 → **88.5** | 88.0 → **88.8** |
| WoTE | 86.0 → **86.8** | 86.1 → **86.9** |

**Bench2Drive**

| Planner | Driving Score ↑ |
|---|:---:|
| DriveTransformer | 63.46 → **69.58** |
| iPad | 65.02 → **70.12** |

*Bench2Drive uses the expert-only MSD variant without evaluator-based reference mining.*

## Getting Started

Installation, dataset preparation, training, and evaluation instructions will be provided with the code release.

## Citation

If you find DriftDrive useful in your research, please consider citing our paper:

```bibtex
@inproceedings{jiang2027driftdrive,
  title={DriftDrive: Set-Level Trajectory Drifting for End-to-End Autonomous Driving},
  author={Jiang, Hao and Liu, Shuai and Zhan, Junxiang and He, Runlin and Huo, Yingkai and Hu, Chuan and Yang, Sheng and Ren, Shaoqing},
  booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
  year={2027}
}
```

## Acknowledgments

We thank the authors of DrivoR, DiffusionDrive, WoTE, DriveTransformer, and iPad for their contributions to open research in end-to-end autonomous driving.
