# SO-ARM101 7-DOF 模型验证报告

> 路径说明：本文件位于本目录 `docs/` 下（4 个 CSV 与运动学参数文档同目录）；文中 `meshes/…`、`images/…`、`demo_7dof.html`、`so101_7dof.urdf` 等路径均相对本目录。验证与生成脚本由项目内部维护，不随本目录发布。

日期：2026-12-30
验证对象（均在本目录）：

| URDF | 说明 |
|---|---|
| `so101_7dof.urdf` + `meshes/` | 7 个转动关节 + 固定关节 `gripper_frame_joint`（TCP）；打印件统一黄色材质 `3d_printed`（rgba 1.0 0.82 0.12） |

## 1. 结论摘要

1. **结构正常**：结构校验输出 `VALIDATION PASSED`：7 个转动关节（与 LeRobot SO follower 命名一致）+ 1 个固定关节；轴向、限位、TCP、网格引用、材质检查全部通过。运动学参数复算校验 14 项全部通过（DH、TCP、夹爪开度）。
2. **颜色**：所有打印件统一为黄色材质 `3d_printed`（`wrist_yaw_link`、`wrist_roll_link` 的打印件也使用该材质）；舵机为 `sts3215`。渲染图与 `demo_7dof.html` 一致。
3. **限位**（见第 2 节）：elbow_flex 上限 +89.5°、wrist_yaw 下限 −90.5°、wrist_roll 下限 −165.0°（相对官方六轴收紧了这三处，依据见第 5 节）。
4. **穿模验证全部通过**：
   - 零位仅 6 对配合面贴合（≤ 0.08 mm），其余 22 对无重叠。
   - 7 个关节各自全行程扫描只有配合面接触（≤ 0.12 mm），无穿模。
   - 三个收紧限位附近做了 0.1° 加密与高密度复核（净空 ≥ 约 1.5 mm 或恒定噪声底，无插入）。

## 2. 限位表

| 关节 | 舵机 ID | lower (rad) | upper (rad) | 下限 (°) | 上限 (°) | 跨度 (°) | 说明 |
|---|---|---|---|---|---|---|---|
| shoulder_pan | 1 | -1.91986 | 1.91986 | -110.000 | +110.000 | 220.000 | 与官方完全一致 |
| shoulder_lift | 2 | -1.74533 | 1.74533 | -100.000 | +100.000 | 200.000 | 与官方完全一致 |
| elbow_flex | 3 | -1.690000 | 1.562070 | -96.830 | **+89.500** | 186.330 | 负向与官方一致；正向由官方 +1.69 (+96.83°) 收紧 |
| wrist_flex | 4 | -1.65806 | 1.65806 | -95.000 | +95.000 | 190.000 | 与官方完全一致 |
| wrist_yaw | 5 | **-1.579523** | 1.683955 | **-90.500** | +96.484 | 186.984 | 正向 = 标定行程一半；负向由 −96.484° 收紧 |
| wrist_roll | 6 | **-2.879793** | 2.918344 | **-165.000** | +167.209 | 332.209 | 正向 = 标定行程一半；负向由 −167.209° 收紧 |
| gripper | 7 | -0.174533 | 1.745330 | -10.000 | +100.000 | 110.000 | 与官方完全一致 |

备注：
- 所有 7 个转动关节都有 `lower / upper / effort / velocity`（effort=10、velocity=10 与官方 URDF 相同，名义值）；无缺失、无多余转动关节。
- 位置、rpy、轴全部未动；运动学（DH、TCP、夹爪开度）不受颜色影响。
- 标定行程对照（参考样机，360°/4095 counts）：`wrist_yaw` 标定行程 ±96.484°，URDF [−90.5, +96.484]（负向少 5.98°）；`wrist_roll` 标定行程 ±167.209°，URDF [−165.0, +167.209]（负向少 2.21°）；`elbow_flex` 标定行程 193.41°（±96.7°），URDF [−96.83, +89.5]（正向少 7.33°）。URDF 限位都落在标定行程以内。
- URDF 限位只约束使用本 URDF 的规划/仿真；实机舵机行程仍由校准写入的 Min/Max_Position_Limit 决定。

## 3. 零位（q = 0）两两穿模检查

方法：每个连杆的全部可视网格合成一体，表面采样（顶点 + 三角形重心）最多 6000 点；每对连杆双向检查表面点是否落在对方体内（1 mm 体素预筛 + 精确射线奇偶判定），深度 = 体内点（确认）到对方表面的精确距离。

| 连杆对 | 最大深度 (mm) | 判定 |
|---|---|---|
| base_link ↔ shoulder_link | 0.08 | 贴合（肩部转动配合面） |
| shoulder_link ↔ upper_arm_link | 0.00 | 贴合 |
| upper_arm_link ↔ lower_arm_link | 0.00 | 贴合（肘部舵机/舵盘面） |
| lower_arm_link ↔ wrist_yaw_link | 0.02 | 贴合 |
| wrist_roll_link ↔ gripper_link | 0.00 | 贴合 |
| gripper_link ↔ moving_jaw_so101_v1_link | 0.00 | 贴合 |
| 其余 22 对 | - | 无重叠 |

结论：零位没有实体穿插（全部 ≤ 0.08 mm，属于配合面贴合的数值量级）。

## 4. 单关节全行程扫描

方法：一次只让一个关节从下限转到上限（其余关节为 0°），移动侧 = 该关节子树内全部连杆，绕 URDF 轴向世界轴旋转（与 URDF FK 逐顶点核对误差 < 1e-12 mm）；3° 步长，下限/0/上限必测；每步移动侧 × 静止侧所有连杆对双向穿透检查。深度 ≤ 0.3 mm 记为配合面接触，> 0.3 mm 记为穿模：

| 关节 | 行程 (°) | 结果 |
|---|---|---|
| shoulder_pan | ±110 | 干净：shoulder_link ↔ base_link 配合面接触 ≤ 0.12 mm |
| shoulder_lift | ±100 | 干净：upper_arm_link ↔ shoulder_link 接触 0.00 mm |
| elbow_flex | −96.83 .. +89.5 | 干净：仅 lower_arm_link ↔ upper_arm_link 接触 0.00 mm |
| wrist_flex | ±95 | 干净：wrist_yaw_link ↔ lower_arm_link 接触 ≤ 0.02 mm |
| wrist_yaw | −90.5 .. +96.48 | 干净：wrist_roll_link ↔ wrist_yaw_link 接触 0.00 mm（65 步中 2 步） |
| wrist_roll | −165.0 .. +167.21 | 干净：gripper_link ↔ wrist_roll_link 接触 ≤ 0.01 mm |
| gripper | −10 .. +100 | 干净：moving_jaw ↔ gripper_link 接触 ≤ 0.01 mm |

新限位附近的加密复核（每件 1.6–2 万采样点，0.05–0.1° 步长）：
- elbow_flex 88.5°..89.5°：所有对 shoulder/base 的深度 0.00 mm，净空 ≥ 约 1.5 mm（外推 89.5° 处约 1.6 mm）。
- wrist_yaw −91.5°..−90.5°：深度恒为 0.02 mm（配合面间隙噪声底），无插入。
- wrist_roll −165.6°..−165.0°：深度恒为 0.01 mm（噪声底），无插入。

## 5. 限位收紧依据（收紧前在原限位下的穿模测量）

收紧前完整扫描（第 4 节同法）发现三处穿模；用加密扫描（0.2–0.25° 步长）和零件级定位、并用高密度采样（1.2–2 万点/件、0.05–0.25° 步长）测接触起始角：

### 5.1 3 号舵机 elbow_flex 正向（+q）

其余关节 = 0 时小臂从水平位向下折。高密度实测：
- lower_arm_link ↔ shoulder_link：净空 0.97 mm @89.8°、0.60 @90.0°、0.36 @90.1°、0.11 @90.2°；插入深度 0.14 mm @90.3°、0.38 @90.4°、0.62 @90.5°、1.36 @90.8°、3.07 @91.5° → 首次接触 ≈ **+90.25°**。
- wrist_yaw_link ↔ shoulder_link：净空 1.00 mm @90.0°、0.46 @90.2°、0.18 @90.3°；深度 0.09 @90.4°、0.36 @90.5°、0.63 @90.6° → 首次接触 ≈ +90.37°。
- 原上限 +96.83° 时（0.25° 扫描）：lower_arm ↔ shoulder_link 最大 11.57 mm（motor_holder/舵机/under_arm 撞 shoulder 舵机、motor_holder_base、rotation_pitch），lower_arm ↔ upper_arm 6.24 mm，wrist_yaw_link ↔ shoulder_link 9.38 mm，wrist_roll_link ↔ shoulder_link 4.28 mm，wrist_roll_link ↔ base_link 2.03 mm。
- 官方对照：官方 `so101_new_calib.urdf` 在同样条件下复现相同碰撞（lower_arm ↔ shoulder_link 10.70 mm @96.83°，lower_arm ↔ upper_arm 6.24 mm @96.83°，与其远端件同撞）→ 官方 ±96.83° 是舵机行程而非无自碰撞行程。
- 处理：上限收紧为 +89.5°（1.562070 rad），距首次接触 0.75°，净空约 1.6 mm。

### 5.2 5 号舵机 wrist_yaw 负向（−q，新腕部零件）

高密度实测（wrist_roll_link ↔ wrist_yaw_link，零件为 wrist_roll 打印件 wrist_roll.stl → wrist_yaw 打印件 wrist_yaw.stl，插入区在舵盘耳一侧叉壁，距 yaw 轴约 37 mm）：
- 插入深度：3.06 mm @−96.28°、2.03 @−94.68°、1.64 @−94.08°、1.36 @−93.6°、0.97 @−93.0°、0.61 @−92.48°、0.33 @−92.0°、0.20 @−91.8°、0.11 @−91.65°、0.07 @−91.6°、0.04 @−91.55°、0.02 @−91.5°；−91.4° 以下恒为 0.02 mm（噪声底）→ 首次接触 ≈ **−91.5°**，深度随角度约 0.6–0.65 mm/°。
- 原下限 −96.48° 时：wrist_roll 打印件插入 wrist_yaw 打印件约 3.2 mm（约 500+ 个采样点 > 0.08 mm），6 号舵机外壳（sts3215_03a_no_horn_v1）也插入 wrist_yaw 打印件 0.85 mm。
- 正向（+q）至 +96.48° 干净（仅 −10°、+24°、+39°、+61° 附近瞬时擦到 0.00 mm）。
- 处理：下限收紧为 −90.5°（−1.579523 rad），距首次接触约 1.0°。

### 5.3 6 号舵机 wrist_roll 负向（−q，wrist_roll 打印件与 follower）

高密度实测（gripper_link 的 wrist_roll_follower_so101_v1.stl → wrist_roll_link 的 wrist_roll.stl，插入区是一个角点，约 (351.7, 19.4, 242–244) mm）：
- 插入深度：0.38 mm @−167.2°、0.31 @−166.95°、0.24 @−166.7°、0.17 @−166.45°、0.10 @−166.2°、0.03 @−165.95°、0.01 @−165.7° ~ −164.2°（滑动接触噪声底）→ 首次接触 ≈ **−165.8°**；原下限 −167.21° 处最大约 0.8–1.2 mm（随采样密度不同）。
- 正向至 +167.21° 干净；官方原版 wrist_roll 在其自身限位（−157.2°..+162.8°）内全程 ≤ 0.01 mm，无此现象。
- 处理：下限收紧为 −165.0°（−2.879793 rad），距首次接触约 0.8°。

收紧前的穿模位置图（旧限位角度，已超出新限位，保留作为收紧依据）：`images/7dof_clip_elbow.png`、`images/7dof_clip_wrist_yaw.png`、`images/7dof_clip_wrist_roll.png`（红圈 = 互相插入的表面采样点）。
限位姿态图（当前限位）：`images/7dof_limits_1_shoulder_pan.png` … `images/7dof_limits_7_gripper.png`（每关节一张，完整清单见第 6 节）。

## 6. 渲染图与交互演示

`images/` 共 22 张，均为全黄打印件：

- 整臂/腕部视图：`images/7dof_arm_q0_sheet.png`（整臂 q=0 四视图）、`images/7dof_arm_q0_wrist_sheet.png`（腕部 q=0，共享 CAD 系）、`images/7dof_arm_limits_wrist_sheet.png`、`images/7dof_red_servo_dir.png`（5 号舵机翻转安装说明）。
- 关节方向标注（每个关节一张）：`images/7dof_joint1_shoulder_pan.png`、`images/7dof_joint2_shoulder_lift.png`、`images/7dof_joint3_elbow_flex.png`、`images/7dof_joint4_wrist_flex.png`、`images/7dof_joint5_wrist_yaw.png`、`images/7dof_joint6_wrist_roll.png`、`images/7dof_joint7_gripper.png`，以及总览 `images/7dof_joints_overview.png`。
- 限位姿态（每个关节一张）：`images/7dof_limits_1_shoulder_pan.png`、`images/7dof_limits_2_shoulder_lift.png`、`images/7dof_limits_3_elbow_flex.png`、`images/7dof_limits_4_wrist_flex.png`、`images/7dof_limits_5_wrist_yaw.png`、`images/7dof_limits_6_wrist_roll.png`、`images/7dof_limits_7_gripper.png`。
- 限位收紧依据：`images/7dof_clip_elbow.png`、`images/7dof_clip_wrist_yaw.png`、`images/7dof_clip_wrist_roll.png`。

交互演示 `demo_7dof.html`（离线单文件）：全部件黄色；7 个滑杆范围即 URDF 限位。

## 7. 局限与说明

- 单关节扫描只覆盖"单关节运动、其余关节 = 0°"，组合姿态未做穷举。
- 穿透深度是表面采样点的估计值，量级准确（±0.1–0.2 mm），不能当作精确干涉体积。
- 官方 SO-101 URDF 对照使用的是上游原始 `so101_new_calib.urdf` 及同一套 `assets/` 网格（不在本目录内）。

## 8. 复现说明

验证与数据生成脚本（URDF 生成、结构校验、运动学参数生成与复核、零位/全行程穿模扫描、限位高密度采样、渲染、演示生成）
由项目内部维护，不随本目录发布。任何使用本 URDF 的工具均可按其 FK 复现本报告中的零位与限位姿态。
