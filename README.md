# SO_Cali: Calibration Jig for SO101 Robotic Arm

<p align="center">
  <img src="https://raw.githubusercontent.com/Jacob-Gabot/SO_Cali/main/doc/Image/cover_v2.jpg" width="85%" alt="SO_Cali Cover Image">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Robotic_Arm-SO101-blue.svg" alt="SO101">
  <img src="https://img.shields.io/badge/Print_Bed-300x300_mm-brightgreen.svg" alt="Print Bed">
  <img src="https://img.shields.io/badge/Format-STEP-orange.svg" alt="STEP Format">
  <img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="License">
</p>

## 📌 Overview

**SO_Cali** is an open-source physical calibration jig and fixture designed specifically for the **SO101 robotic arm**.

In teleoperated data collection and experiments for Embodied AI, physical pose misalignment (Calibration Gap) between the Leader and Follower arms is a major pain point that impacts policy generalization and motion mapping accuracy. This project provides lightweight, high-precision physical fixtures to **drastically reduce hardware calibration time, minimize leader-follower teleoperation mapping errors, and accelerate Embodied AI experiment workflows.**

### Gallery

<p align="center">
  <img src="https://raw.githubusercontent.com/Jacob-Gabot/SO_Cali/main/doc/Image/full1.png" width="32%" alt="full1">
  <img src="https://raw.githubusercontent.com/Jacob-Gabot/SO_Cali/main/doc/Image/full2.png" width="32%" alt="full2">
  <img src="https://raw.githubusercontent.com/Jacob-Gabot/SO_Cali/main/doc/Image/full3.png" width="32%" alt="full3">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Jacob-Gabot/SO_Cali/main/doc/Image/mdlshell.png" width="48%" alt="mdlshell">
  <img src="https://raw.githubusercontent.com/Jacob-Gabot/SO_Cali/main/doc/Image/mdlshell%20v2.png" width="48%" alt="mdlshell v2">
</p>

### Demo Videos

<p align="center">
  <video src="https://raw.githubusercontent.com/Jacob-Gabot/SO_Cali/main/doc/Video/MAIN.mp4" width="48%" muted autoplay loop playsinline controls></video>
  <video src="https://raw.githubusercontent.com/Jacob-Gabot/SO_Cali/main/doc/Video/shell1.mp4" width="48%" muted autoplay loop playsinline controls></video>
</p>

---

## 💡 Key Features

- 🎯 **Minimize Teleoperation Gap**: Custom-designed for SO101 Leader-Follower setups to significantly reduce zero-point and pose mapping offsets.
- 🖨️ **Desktop 3D Printer Friendly**: All components are optimized for standard desktop FDM 3D printers with a **300×300 mm** (or larger) print bed.
- 📦 **Ready-to-Use CAD Files**: Full access to editable `.step` CAD files for easy modification and custom extensions.
- ⚡ **Accelerated Data Collection**: Standardized reference points enable quick zero-point recalibration and homing after arm reassembly or maintenance.

---

## 📂 Project Structure

```text
SO_cali/
├── step/                # 3D CAD models (STEP format)
│   ├── assembly.step             # Full assembly model
│   ├── Main_struc.step           # Main structural calibration frame
│   ├── baselink_cali.step        # Base link alignment fixture
│   ├── gripper_cali.step         # End-effector / Gripper calibration fixture
│   └── leader_tele_cali.step     # Leader teleoperation lock fixture
├── doc/                 # Documentation & media assets
│   ├── Image/           # Photos / Before-and-after calibration results
│   └── Video/           # Video demos / Calibration walkthroughs
└── README.md
```

---

## 🛠️ 3D Printing & Hardware Guide

### Printing Requirements
- **Minimum Bed Size**: 300 × 300 mm
- **Recommended Material**: PLA / PETG (Infill $\ge 20\%$ for structural stiffness and dimensional stability)

### Model Components (`/step`)
| File Name | Function Description | Recommended Qty |
| :--- | :--- | :---: |
| `Main_struc.step` | Main positional frame | 1 |
| `baselink_cali.step` | Base link axial alignment & zeroing | 1 |
| `gripper_cali.step` | Gripper opening angle and orientation fixture | 1 |
| `leader_tele_cali.step` | Leader teleoperation arm pose lock fixture | 1 |
| `assembly.step` | Overall assembly reference (not for direct printing) | - |

---

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone git@github.com:Jacob-Gabot/SO_Cali.git
```

### 2. Slicing & Printing
1. Navigate to the `step/` folder and import the desired `.step` files into your slicer (e.g., Bambu Studio, OrcaSlicer, PrusaSlicer).
2. Slice, print, and assemble the components.

### 3. Calibration Workflow
1. Mount `baselink_cali` onto the SO101 base.
2. Install the Leader and Follower calibration fixtures to lock both arms into the baseline zero pose.
3. Run your robotic zero-calibration script or ROS homing node.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! If you adapt or improve these models for other arms (e.g., SO-100 or custom teleoperation setups), feel free to open a Pull Request.

---

## 📜 License

Distributed under the [Apache 2.0 License](LICENSE). Commercial use, modification, and distribution are permitted with proper attribution.