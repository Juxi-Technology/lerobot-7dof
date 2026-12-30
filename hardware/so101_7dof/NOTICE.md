# 来源与版权说明 / Attribution and Notices

本目录（SO-ARM101 7-DOF 模型资料）中的文件来源如下：

## 官方 SO-101 六轴资产

`meshes/` 中的官方零件网格（`base_motor_holder_so101_v1.stl`、`base_so101_v2.stl`、
`motor_holder_so101_base_v1.stl`、`motor_holder_so101_wrist_v1.stl`、`moving_jaw_so101_v1.stl`、
`rotation_pitch_so101_v1.stl`、`sts3215_03a_v1.stl`、`sts3215_03a_no_horn_v1.stl`、`under_arm_so101_v1.stl`、
`upper_arm_so101_v1.stl`、`waveshare_mounting_plate_so101_v2.stl`、`wrist_roll_follower_so101_v1.stl`）
以及 URDF 中的官方连杆/关节定义，来自上游开源 SO-101 资产（LeRobot 项目，Copyright The Hugging Face team，
Apache License 2.0；模型原始出处为 TheRobotStudio/SO-ARM100 开源项目）。这些官方网格文件未作修改，
版权归原作者所有，使用请遵守上游许可。

## 本项目新增内容

新增的 7 自由度腕部零件网格 `meshes/wrist_yaw.stl`、`meshes/wrist_roll.stl`，URDF 中的
`wrist_yaw` / `wrist_roll` 关节与限位，运动学参数文档与 CSV、验证报告、渲染图与交互演示，为本项目
（Juxi Technology LeRobot 分支，Copyright 2026 Juxi Technology）制作。

本目录资料是 LeRobot 的分支项目的一部分；LeRobot 上游项目：https://github.com/huggingface/lerobot
（Copyright 2024 The Hugging Face team，Apache License 2.0，全文见 `LICENSE`）。

## 无担保声明

本目录内容按“现状”提供，不附带任何明示或暗示的担保。模型与验证结果为基于网格的几何检查，实际打印与装配
请以实物为准。
