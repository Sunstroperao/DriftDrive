<div align="center">
  <img src="assets/icon.png" alt="DriftDrive logo" width="800">

  <h1>[🎉 AAAI 2027] DriftDrive</h1>
  <h4>DriftDrive: Set-Level Trajectory Drifting for End-to-End Autonomous Driving</h4>

  <p>
    <img src="https://img.shields.io/badge/AAAI-2027-2563EB?style=for-the-badge" alt="Accepted to AAAI 2027">
    <img src="https://img.shields.io/badge/Code-Coming%20Soon-E69F00?style=for-the-badge" alt="Code coming soon">
  </p>
  <p><strong>Paper link coming soon</strong></p>

  <h4>
    Hao Jiang</a><sup>2,3,*</sup>,
    Shuai Liu<sup>2</sup>,
    Junxiang Zhan<sup>2</sup>,
    Runlin He<sup>2</sup>,<br>
    Yingkai Huo<sup>3</sup>,
    Chuan Hu<sup>3,†</sup>,
    Sheng Yang<sup>2</sup>,
    Shaoqing Ren<sup>1,2,†</sup>
  </h4>

  <p>
    <sup>1</sup> University of Science and Technology of China &nbsp; | &nbsp;
    <sup>2</sup> NIO &nbsp; | &nbsp;
    <sup>3</sup> Shanghai Jiao Tong University
  </p>
  <p>
    <sup>*</sup> Work done while interning at NIO.<br>
    <sup>†</sup> Corresponding authors.
  </p>
</div>

---

Official repository for **DriftDrive**.

## 📢 News

- 🎉 **DriftDrive has been accepted to AAAI 2027!**
- 🚧 We are preparing the code for release. Code and usage instructions are coming soon.

## 🔍 Overview

**DriftDrive** is a training-only framework that improves the quality of trajectory proposal sets in end-to-end autonomous driving. It addresses the limitation of conventional min-of-N supervision, where only the proposal closest to the logged expert trajectory receives direct regression supervision.

DriftDrive consists of two components:

- **Trajectory Reference Mining (TRM):** Uses the logged expert trajectory and high-scoring proposals as positive references, and collision-prone or off-road proposals as negative references.
- **Multi-Scale Trajectory Drifting (MSD):** Applies multi-scale attraction and repulsion to supervise the entire proposal set.

DriftDrive can be integrated into existing multi-proposal planners **without modifying their architectures or introducing additional inference-time computation**.

<p align="center">
  <img src="assets/driftdrive.png" alt="Overview of DriftDrive: Trajectory Reference Mining and Multi-Scale Trajectory Drifting" width="100%">
</p>

## 🚀 Getting Started

Installation, dataset preparation, training, and evaluation instructions will be provided with the code release.

## 📝 Citation

If you find DriftDrive useful in your research, please consider citing our paper:

```bibtex
@inproceedings{jiang2027driftdrive,
  title={DriftDrive: Set-Level Trajectory Drifting for End-to-End Autonomous Driving},
  author={Jiang, Hao and Liu, Shuai and Zhan, Junxiang and He, Runlin and Huo, Yingkai and Hu, Chuan and Yang, Sheng and Ren, Shaoqing},
  booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
  year={2027}
}
```

## ❤️ Acknowledgments

We thank the authors of [DrivoR](https://github.com/valeoai/DrivoR), [DiffusionDrive](https://github.com/hustvl/DiffusionDrive), [WoTE](https://github.com/liyingyanUCAS/WoTE), [DriveTransformer](https://github.com/Thinklab-SJTU/DriveTransformer), and [iPad](https://github.com/Kguo-cs/iPad) for their contributions to open research in end-to-end autonomous driving.
