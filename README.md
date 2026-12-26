# Franka Research 3 — Simscape Multibody Model (`franka-simscape-model`)

A 7-DOF **Franka Research 3** manipulator multibody model for **MATLAB / Simulink / Simscape Multibody**, imported from SolidWorks CAD geometry (`STEP`) with joint input, offset/gain conditioning, and end-effector `Transform Sensor` instrumentation.

*面向 MATLAB / Simulink / Simscape Multibody 的 7 自由度 Franka Research 3 机械臂多体仿真模型，包含 SolidWorks 导出的 8 组 `.STEP` 刚体几何、模型工作区参数脚本及关节输入/传感网络。*

---

## Contents

| File | Description |
| :--- | :--- |
| `Franka_Research_3_v2_moded.slx` | Main Simulink / Simscape Multibody model (`Joint1`–`Joint7`, `Link1`–`Link7`, `base_link`, joint offsets/gains, `Transform Sensor`, `Scope` / `Display`) |
| `Franka_Research_3_v2_moded_DataFile.m` | Model Workspace parameter script (`smiData` rigid transforms, inertias, and geometric properties) |
| `Franka_Research_3_v2_moded.xml` | Simscape Multibody Import XML generated via Simscape Multibody Link |
| `Franka_Research_3_v2_*.STEP` (8 files) | Link and base rigid-body CAD geometries referenced directly by `File Solid` blocks |

## Requirements & Quick Start

- **MATLAB R2025a** (or compatible newer release)
- **Simulink** & **Simscape Multibody**

```matlab
% 1. Clone and set the repository root as MATLAB Current Folder
cd('path/to/franka-simscape-model');

% 2. Open the model (Model Workspace loads Franka_Research_3_v2_moded_DataFile.m automatically)
open_system('Franka_Research_3_v2_moded');

% 3. Update diagram or run simulation
sim('Franka_Research_3_v2_moded');
```

## Notes & Attribution

- The 3D mechanical link geometries (`*.STEP`) are based on **Franka Research 3** CAD models and are included strictly for non-commercial academic learning and kinematics/control simulation.
- Build caches (`slprj/`, `*.slxc`) are excluded via `.gitignore`.
