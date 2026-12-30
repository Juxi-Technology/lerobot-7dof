# SO-ARM101 7-DOF URDF 模型与运动学资料

SO-ARM101 七自由度从臂（在 SO-101 六轴基础上增加一个腕部偏航关节 `wrist_yaw`）的 URDF 模型、
运动学参数、验证报告与离线交互演示。关节命名沿用 LeRobot SO follower 约定，舵机 ID 1…7。
所有打印件为黄色。

本目录位于仓库 `hardware/so101_7dof/`，自包含：URDF 的网格相对路径、文档中的所有路径均相对本目录。

版本：2026-12-30（第一版）。

## 模型文件

| 文件 | 内容 |
|---|---|
| `so101_7dof.urdf` | 7 个转动关节 + 固定关节 `gripper_frame_joint`（TCP）+ 可视/碰撞网格 |
| `meshes/` | 14 个 STL（米制）：官方 SO-101 件、新腕部打印件（`wrist_yaw.stl`、`wrist_roll.stl`）、follower |

- 关节顺序 `q = [shoulder_pan, shoulder_lift, elbow_flex, wrist_flex, wrist_yaw, wrist_roll, gripper]` → 舵机 ID 1…7。
- 长度单位 m，角度 rad；`base_link` 为 REP-103 右手系（+X 前、+Y 左、+Z 上）。
- URDF 内网格用相对路径 `meshes/xxx.stl`，加载时请保持 `meshes/` 与 URDF 同级目录。
- 7 个转动关节、DH 参数、TCP 与夹爪开度详见 `docs/SO101_7DOF_kinematics_parameters.md`。

## 目录结构

```
.
├─ README.md / NOTICE.md / LICENSE
├─ so101_7dof.urdf
├─ meshes/                             14 个 STL（米制）
├─ demo_7dof.html                      离线交互演示（单文件，无需网络）
├─ docs/
│   ├─ SO101_7DOF_kinematics_parameters.md   运动学参数文档
│   ├─ VERIFY_REPORT.md                      验证报告
│   └─ so101_7dof_{joint_parameters,dh_parameters,dh_frames,gripper_opening}.csv
└─ images/                             22 张渲染图（整臂/腕部四视图、关节标注、限位、穿模位置）
```

## 快速使用

- **URDF**：直接在 ROS / rviz、MuJoCo、PyBullet、yourdfpy 等工具中加载即可。
- **交互演示**：用浏览器打开 `demo_7dof.html`（离线单文件，需 WebGL2）。左侧 7 个滑杆即 7 个关节，
  范围等于 URDF 限位；「全部归零」「复位视角」按钮可复位。鼠标：左键旋转视角、滚轮缩放、
  右键（或 Shift+左键）平移、双击复位。
- **运动学参数**：`docs/SO101_7DOF_kinematics_parameters.md` 及同目录 4 个 CSV（关节表、DH、DH 帧、夹爪开度）。
- **渲染图**：`images/`（`7dof_arm_*` 整臂/腕部四视图、`7dof_joint*` 关节方向标注、
  `7dof_limits_*` 限位姿态、`7dof_clip_*` 限位收紧依据、`7dof_red_servo_dir.png` 5 号舵机翻转安装说明）。

## 颜色（URDF 材质）

| 材质 | RGBA | 用途 |
|---|---|---|
| `3d_printed` | 1.0 0.82 0.12 1.0（黄色） | 所有打印件：底座件、臂件、`wrist_yaw` / `wrist_roll` 打印件、follower、夹爪 |
| `sts3215` | 0.1 0.1 0.1 1.0（深灰） | STS3215 舵机 |

## 关节限位

| 关节 | 舵机 ID | 下限 (°) | 上限 (°) | 说明 |
|---|---|---|---|---|
| shoulder_pan | 1 | −110.000 | +110.000 | 与官方 SO-101 一致 |
| shoulder_lift | 2 | −100.000 | +100.000 | 与官方 SO-101 一致 |
| elbow_flex | 3 | −96.830 | **+89.500** | 正向由官方 +96.83° 收紧（避开肩部穿模，首次接触 ≈ +90.25°） |
| wrist_flex | 4 | −95.000 | +95.000 | 与官方 SO-101 一致 |
| wrist_yaw | 5 | **−90.500** | +96.484 | 正向 = 标定行程一半（+96.484°）；负向由 −96.484° 收紧（避开腕部穿模，首次接触 ≈ −91.5°） |
| wrist_roll | 6 | **−165.000** | +167.209 | 正向 = 标定行程一半（+167.209°）；负向由 −167.209° 收紧（follower 角点首次接触 ≈ −165.8°） |
| gripper | 7 | −10.000 | +100.000 | 与官方 SO-101 一致（0° 为零位微小张口，+100° 张开） |

收紧依据、穿模测量与全部限位数值（rad）见 `docs/VERIFY_REPORT.md` 与 `docs/SO101_7DOF_kinematics_parameters.md`。

## 验证摘要（详见 `docs/VERIFY_REPORT.md`）

- 结构、FK、轴向、网格、材质与限位校验全部通过（`VALIDATION PASSED`）；运动学参数独立复算校验全部通过。
- 零位：仅配合面贴合（≤ 0.08 mm），其余连杆对无重叠。
- 单关节全行程扫描（7 个关节各自从下限到上限，3° 步长，端点必测）：只有配合面接触（≤ 0.12 mm），无穿模；
  三个收紧限位附近做了 0.1° 加密与高密度复核。

## 来源与许可

见 `NOTICE.md`。本目录资料基于 LeRobot 的分支（Apache License 2.0，全文见 `LICENSE`）；官方 SO-101 六轴
URDF 定义与网格版权归上游项目所有。

## 版本记录

- **2026-12-30 第一版**：SO-ARM101 7-DOF 模型与运动学资料首次发布；所有打印件统一黄色材质 `3d_printed`；
  限位按无穿模范围确定：elbow_flex 上限 +89.5°、wrist_yaw 下限 −90.5°、wrist_roll 下限 −165.0°。
