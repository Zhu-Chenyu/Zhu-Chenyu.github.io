---
title: "会记忆的四足机器人：基于记忆增强 π0.5 的移动操作"
title_en: "A Quadruped That Remembers: Memory-Augmented π0.5 for Mobile Manipulation"
date: 2026-12-01
draft: false
author: "Chenyu Zhu"
tags:
  - Robotics
  - Vision-Language-Action
  - Imitation Learning
  - Mobile Manipulation
  - Teleoperation
description: "为 π0.5 VLA 加入快/慢记忆，部署到带 Piper 机械臂的 Unitree Go2 上，让机器人根据已经看不见的信息完成移动操作任务。"
toc: true
repoName: memory_pi05
video: /images/projects/memory_pi05/v6c_real_robot_results.mp4
links:
  - icon: fab fa-github
    name: "GitHub"
    url: https://github.com/Zhu-Chenyu/openpi/tree/chenyu/mobilebench-v1.11/docs/mobilebench
---

<div class="lang-zh">

<video muted playsinline controls preload="metadata" poster="/images/projects/memory_pi05/v6c_poster.jpg" style="width:100%; height:auto; border-radius:12px; display:block; margin: 1rem auto 0;">
  <source src="/images/projects/memory_pi05/v6c_real_robot_results.mp4" type="video/mp4">
</video>
<p style="text-align:center; font-size:0.9rem; color:#888;">最新模型在真机上的四次自主执行（实时速度）。右下角是机器人头部相机的画面，左下角是策略记忆中的内容。</p>

---

## 概述

机器人看了一眼墙上的彩色卡片，转身走到桌边，此时卡片已经不在视野里了，但它要拿的方块取决于卡片的颜色。包括 π0.5 在内的大多数视觉-语言-动作（VLA）模型只根据当前画面和指令决定动作，遇到这类任务就只能猜。

这是我在西北大学机器人硕士阶段的毕业项目。我给 π0.5 加上了快/慢两种记忆，部署到装有 AgileX Piper 机械臂的 Unitree Go2 四足机器人上，并自己搭建了采集真机数据用的 VR 遥操作系统。

| 测试 | 原版 π0.5 | 记忆 π0.5 |
|------|:--:|:--:|
| 真机：杯子 → 盘子 | 1/10 | **6/8** |
| 真机：卡片 → 方块 | 2/11 | **6/10** |
| 仿真：RMBench Put Back Block（100 次） | 18% | **62%** |

代码在我 fork 的 [OpenPI](https://github.com/Zhu-Chenyu/openpi/tree/chenyu/mobilebench-v1.11/docs/mobilebench) 中。

### 我的工作

- 实现记忆增强 π0.5，以及它的训练、评估和推理服务代码。方法设计是和实验室一起完成的。
- 搭建 Quest 3S 全身遥操作系统、机械臂控制和三相机录制程序，并用它采集了全部真机演示。
- 调试 Go2 + Piper 平台，完成相机标定，加入温度、电流等安全保护。行走策略由实验室训练，我负责在真机上部署和评估。
- 设计真机任务，在 Isaac Sim 中搭建它们的仿真版本，并完成所有评估。

---

## 任务

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/real_tasks_annotated.jpg" width="850" alt="卡片到方块与杯子到盘子任务" style="border-radius:8px;">
</div>

两个真机任务都以同一个动作开始：机器人先看墙上的卡片，再转约 90° 走到桌边。

- **卡片 → 方块：** 拿起与卡片同色的方块（红或黄）。
- **杯子 → 盘子：** 把杯子放进与卡片同色的盘子（红或蓝）。

从看到卡片到夹爪闭合，大约过去 11–13 秒，这期间卡片一直不在视野中。物体的左右位置每次都会变化，所以只记住“往左”或“往右”是不够的，必须记住颜色。

我还在 Isaac Sim 中复刻了这两个任务，包括实验室的房间、桌子、物体和三个相机的位置，用来自动生成大量演示数据。

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/sim_twin_real_vs_sim.jpg" width="100%" alt="真机与仿真中的同一任务" style="border-radius:8px;">
</div>
<p style="text-align:center; font-size:0.9rem; color:#888;">上：真机。下：Isaac Sim 中的仿真版本。</p>

此外，模型也在两个仿真基准上做了测试。[RMBench](https://arxiv.org/abs/2603.01229) 是一个需要记忆的桌面操作基准，例如在 Put Back Block 中，机器人要把方块移到中间、按下按钮，再放回它原来所在的垫子。实验室的 Isaac Sim 任务集则包含多种机器人上的移动操作任务，我使用其中的 Go2 + Piper 版本。

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/sim_tasks_three_robots.jpg" width="100%" alt="三种机器人上的仿真移动操作任务" style="border-radius:8px;">
</div>
<p style="text-align:center; font-size:0.9rem; color:#888;">实验室 Isaac Sim 任务集中的部分任务。</p>

---

## 机器人与遥操作

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/hardware_annotated.jpg" width="650" alt="Go2 与 Piper 机械臂" style="border-radius:8px;">
</div>

| 模块 | 方案 |
|--------|---------|
| 底盘 | Unitree Go2 EDU，强化学习行走策略 |
| 机械臂 | AgileX Piper（6 自由度）与平行夹爪，3D 打印底座 |
| 相机（只用彩色图像） | Go2 前置相机、机身 RealSense D435i、腕部 RealSense D435 |
| 计算 | Jetson Orin Nano（机械臂、录制）、笔记本（行走、遥操作）、远程 GPU（策略） |

行走策略由实验室在仿真中训练。装机械臂之前，我先把它部署到真机上，在平地上测了有、无 7 kg 负载时的速度（7 kg 接近机械臂加底座的重量）：

| 动作 | 7 kg 负载 | 无负载 |
|--------|--:|--:|
| 前进 | 0.244 m/s | 0.24 m/s |
| 后退 | 0.114 m/s | 0.14 m/s |
| 顺时针转向 | 0.219 rad/s | 0.24 rad/s |
| 逆时针转向 | 0.209 rad/s | 0.24 rad/s |

<video muted playsinline controls preload="metadata" style="width:80%; height:auto; border-radius:12px; display:block; margin: 1.5rem auto 0;">
  <source src="/images/projects/memory_pi05/teleop_lab_3x.mp4" type="video/mp4">
</video>
<p style="text-align:center; font-size:0.9rem; color:#888;">用遥操作控制机械臂和底盘（3 倍速）。</p>

遥操作通过 Quest 3S 的浏览器打开笔记本提供的 WebXR 页面，头显上不需要安装任何应用。操作者开着透视模式，直接看着真实的机器人操作：左摇杆控制行走，右手柄控制夹爪的 6 自由度运动。为了让它真正好用，我加了几处处理：手腕的小幅转动会被忽略，大幅转动按比例缩小；逆运动学卡住时，机械臂会慢慢换到另一种构型；手放得很低时，机身会下蹲、俯仰来帮机械臂够到。

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/system_pipeline.svg" width="100%" alt="遥操作与部署流程" style="border-radius:8px;">
</div>

头显以 90 Hz 发送数据，行走和机械臂控制都以 50 Hz 运行。自主运行时，策略替代人发出同样的指令，经过同样的安全检查。每条录制把三路相机、机器人状态和指令放在同一时钟下，并按夹爪动作切成若干阶段，每个阶段配一句描述，例如 *“turn to the table, the card was red”*，用来监督慢记忆。

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/keyframes_3cam.jpg" width="100%" alt="三个相机视角下的八个任务阶段" style="border-radius:8px;">
</div>
<p style="text-align:center; font-size:0.9rem; color:#888;">一条演示在三个相机中的样子（早期较杂乱的桌面）。</p>

---

## 方法

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/method_concept.jpg" width="100%" alt="方法概览" style="border-radius:8px;">
</div>
<p style="text-align:center; font-size:0.9rem; color:#888;">方法概览，以搬运布料为例。</p>

原版 π0.5 把图像和文字送进一个视觉语言模型（VLM），再由动作专家生成一段动作。我在它外面加了两组记忆：

- **快记忆**每次更新都会改写，记录近期的细节，比如夹爪和物体的关系。它没有单独的损失函数，只从动作中学习。
- **慢记忆**每两次更新改写一次，记录任务进行到哪一步、目标是什么。训练时，它要和当前阶段的那句描述对齐，所以“卡片是红色”这样的信息会被一直保留下来。

每次更新时，上一步的记忆先和图像、文字一起进入 VLM，所以 VLM 的输出已经带上了历史信息；然后两个小型 MLP 根据这个输出写入新的记忆。最后，VLM 输出、记忆和机器人的运动学信息融合在一起，交给两个动作头：一个输出机械臂位姿和夹爪，一个输出行走指令。

在机器人上，策略运行在远程 GPU 服务器上，每秒更新一次，每次返回 2 秒的动作，一次推理约 0.5 秒。

---

## 训练

真机任务的最新模型这样训练：

| 项目 | 设置 |
|------|------|
| 起点 | π0.5 预训练权重；VLM 和动作专家用 LoRA 微调，记忆模块完整训练 |
| 数据 | 每个任务约 50–60 条真机遥操作演示，加约 500 条 Isaac Sim 演示 |
| 采样 | 每个批次中真机与仿真数据各占一半 |
| 模型 | 每个任务训练一个模型 |
| 训练量 | 在之前只用真机数据训练的模型基础上，再训练 12k 步；每个样本是一段 16 帧的连续片段 |
| 硬件 | 西北大学 Quest 集群的 H100，每个任务约 34 小时 |

用来对比的原版 π0.5 用同样的方式（LoRA）只在真机演示上训练，没有记忆，也没有仿真数据。

---

## 结果

### 真机

| 任务 | 原版 π0.5 | 记忆 π0.5 |
|------|:--:|:--:|
| 杯子 → 盘子 | 1/10 | **6/8** |
| 卡片 → 方块 | 2/11 | **6/10** |

只要机器人走到了桌边，慢记忆每次都记对了卡片的颜色（20/20，包括下面提到的两次不计分运行）。失败全部发生在最后伸手选物体的阶段：

- **杯子 → 盘子：** 红卡 4/4，蓝卡 2/4。两次失败都是蓝盘在左边，机器人却把杯子放进了右边的红盘。
- **卡片 → 方块：** 黄卡 4/5，红卡 2/5。红卡的三次失败都拿起了黄色方块。

也就是说，模型记得该拿什么，但还不能稳定地把这个记忆转化成正确的动作，而且有明显的偏右倾向。

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/v6c_fail_cup_plate.jpg" width="100%" alt="一次失败：蓝卡却放进了红盘" style="border-radius:8px;">
</div>
<p style="text-align:center; font-size:0.9rem; color:#888;">一次失败（头部相机）：① 卡片是蓝色；② 到桌边时蓝盘在左；③ 杯子被带向右边；④ 放进了红盘。</p>

几点说明：样本量很小，只能算初步结果；原版 π0.5 没有使用仿真数据，所以这里比较的是两套完整的方案，而不只是记忆的作用。另有四次运行没有计分：一次开始 4 秒就被我停下，一次头部相机连接超时，还有两次机器人停在桌边的位置明显不对，我判断它们不算有效测试。

### 仿真：RMBench

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/rmbench_head_to_head.png" width="750" alt="Put Back Block 结果" style="border-radius:8px;">
</div>

在 Put Back Block 的同一组 100 个种子上，记忆模型成功率为 **62%**。原版 π0.5 用同样的演示训练（只是没有记忆标注），成功率为 12%；它最好的 checkpoint 来自加入干净场景演示之前，为 18%。

<video muted playsinline controls preload="metadata" style="width:80%; height:auto; border-radius:12px; display:block; margin: 1rem auto 0;">
  <source src="/images/projects/memory_pi05/put_back_block_seed1_memory_vs_original.mp4" type="video/mp4">
</video>
<p style="text-align:center; font-size:0.9rem; color:#888;">同一种子。左：记忆 π0.5 成功。右：原版 π0.5 失败。</p>

在 RMBench 的 9 个任务上，我的模型有 5 个高于论文中的 π0.5，1 个持平，3 个更低。论文自己的方法 Mem-0 在大多数任务上仍然领先，不过它的规模大得多：两个 VLM（8B 和 2B）再加一个动作头，参数量约为我的模型的 3 倍（我的模型和 π0.5 差不多大，约 3B）。另外论文每个任务只用了约十分之一的演示，所以这张图只能作为参考，不是严格对等的比较。

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/rmbench_9task.png" width="650" alt="RMBench 九个任务" style="border-radius:8px;">
</div>

### 仿真：Isaac Sim

在 Go2 导航任务中（只用一个机载相机，绕开家具走到冰箱前），模型从熟悉的起点出发时成功率为 96%，任意初始朝向为 93%，从训练中没出现过的区域出发为 57%。

我也把最新的真机模型放回仿真版本的两个任务中做闭环测试（10 个没见过的场景，每次限时 60 秒），两个任务都只成功了 1/10。它同样记对了全部 20 次的颜色，也从没有拿错物体，但经常停在半路：夹爪悬在正确的方块上方不闭合，或者机械臂一直没有展开。

---

## 遇到的挑战

| 问题 | 原因 | 解决办法 |
|---------|-------------|----------|
| 从没见过的朝向出发时导航失败 | 演示中没有“目标一开始不在视野里”的情况 | 补充这类演示，成功率从 37% 提升到 93% |
| 第一次行走测试失败 | 悬挂状态下上电，关节读数错误 | 一律趴下、收腿后再上电 |
| 右前腿过热 | 它承受的负载比左侧更大 | 加温度报警，过热时自动趴下 |
| 控制器卡顿，机器人摔倒 | 笔记本的 GPU 驱动卡死 | 每次测试前检查并重启，根本原因还没解决 |
| 腕部电机在桌面上触发保护 | 电流先突增，位置误差仍然很小 | 电流过大时让机械臂保持不动 |

---

## 收获与下一步

最大的收获是：要测试记忆有没有被用上，而不只是它存不存在。慢记忆的读数一直是对的，问题出在动作没有跟着记忆走，这只有在闭环测试里才看得出来。另外，在导航实验中，补充数据覆盖比多训练几步更有用；尽早搭好安全保护，也让数据采集能一直进行下去。

下一步是针对偏右的问题补充数据，并改进记忆对最后伸手阶段的影响，然后在真机上做更多次测试。

---

## 致谢

感谢导师 **Matthew Elwin 教授**，以及指导本项目的 **Haoran Lu** 和 **Yiqi Lyu**。也感谢实验室中负责行走策略、仿真环境和机械臂底座的同学。本项目基于 [OpenPI](https://github.com/Physical-Intelligence/openpi) 和 [RMBench](https://arxiv.org/abs/2603.01229)。

</div>

<div class="lang-en">

<video muted playsinline controls preload="metadata" poster="/images/projects/memory_pi05/v6c_poster.jpg" style="width:100%; height:auto; border-radius:12px; display:block; margin: 1rem auto 0;">
  <source src="/images/projects/memory_pi05/v6c_real_robot_results.mp4" type="video/mp4">
</video>
<p style="text-align:center; font-size:0.9rem; color:#888;">Four autonomous runs of the latest model on the real robot (real time). The inset is the robot's head camera; the bottom line shows what the policy's memory holds.</p>

---

## Overview

The robot looks at a colored card on the wall, then turns and walks to a table. By the time it gets there the card is out of view, but which cube it should pick depends on that card's color. Most vision-language-action (VLA) models, including π0.5, decide from the current image and instruction alone, so on a task like this they can only guess.

This was my M.S. Robotics final project at Northwestern. I added a fast and a slow memory to π0.5, ran it on a Unitree Go2 quadruped carrying an AgileX Piper arm, and built the VR teleoperation system I used to collect the real-robot data.

| Test | Original π0.5 | Memory π0.5 |
|------|:--:|:--:|
| Real robot: Cup → Plate | 1/10 | **6/8** |
| Real robot: Card → Cube | 2/11 | **6/10** |
| Simulation: RMBench Put Back Block (100 trials) | 18% | **62%** |

The code is in my [OpenPI fork](https://github.com/Zhu-Chenyu/openpi/tree/chenyu/mobilebench-v1.11/docs/mobilebench).

### My Contributions

- Implemented the memory-augmented π0.5 and its training, evaluation and serving code. The method was designed together with my lab.
- Built the Quest 3S whole-body teleoperation system, the arm control and the three-camera recorder, and collected all the real-robot demonstrations with them.
- Brought up the Go2 + Piper platform, calibrated the cameras and added safety guards for temperature and motor current. The walking policy was trained by my lab; I deployed and evaluated it on the real robot.
- Designed the real-robot tasks, rebuilt them in Isaac Sim, and ran all the evaluations.

---

## Tasks

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/real_tasks_annotated.jpg" width="850" alt="Card to Cube and Cup to Plate tasks" style="border-radius:8px;">
</div>

Both real-robot tasks start the same way: the robot looks at a card on the wall, then turns about 90° and walks to a table.

- **Card → Cube:** pick up the cube that matches the card (red or yellow).
- **Cup → Plate:** put the cup on the plate that matches the card (red or blue).

The card has been out of view for about 11–13 seconds when the gripper closes. The objects swap sides between trials, so remembering "go left" is not enough; the robot has to remember the color.

I also rebuilt both tasks in Isaac Sim, matching the lab room, the table, the objects and all three camera positions, so I could generate demonstrations automatically.

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/sim_twin_real_vs_sim.jpg" width="100%" alt="The same tasks on the real robot and in simulation" style="border-radius:8px;">
</div>
<p style="text-align:center; font-size:0.9rem; color:#888;">Top: real robot. Bottom: the same scene in Isaac Sim.</p>

I also tested the model on two simulated benchmarks. [RMBench](https://arxiv.org/abs/2603.01229) is a tabletop benchmark built around memory; in Put Back Block, for example, the robot moves a block to the center, presses a button, and has to return the block to the mat it came from. My lab's Isaac Sim task set covers mobile manipulation on several robots, and I work with its Go2 + Piper version.

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/sim_tasks_three_robots.jpg" width="100%" alt="Simulated mobile manipulation tasks on three robots" style="border-radius:8px;">
</div>
<p style="text-align:center; font-size:0.9rem; color:#888;">Some of the tasks in my lab's Isaac Sim task set.</p>

---

## Robot and Teleoperation

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/hardware_annotated.jpg" width="650" alt="Go2 with Piper arm" style="border-radius:8px;">
</div>

| Module | Solution |
|--------|---------|
| Base | Unitree Go2 EDU with an RL walking policy |
| Arm | AgileX Piper (6-DoF) and parallel gripper on a 3D-printed mount |
| Cameras (color only) | Go2 front camera, body RealSense D435i, wrist RealSense D435 |
| Computing | Jetson Orin Nano (arm, recording), laptop (walking, teleop), remote GPU (policy) |

My lab trained the walking policy in simulation. Before the arm was mounted, I deployed it on the real Go2 and measured its speed on flat ground with and without a 7 kg load, about the weight of the arm and its mount:

| Motion | With 7 kg load | Without load |
|--------|--:|--:|
| Forward | 0.244 m/s | 0.24 m/s |
| Backward | 0.114 m/s | 0.14 m/s |
| Clockwise turn | 0.219 rad/s | 0.24 rad/s |
| Counter-clockwise turn | 0.209 rad/s | 0.24 rad/s |

<video muted playsinline controls preload="metadata" style="width:80%; height:auto; border-radius:12px; display:block; margin: 1.5rem auto 0;">
  <source src="/images/projects/memory_pi05/teleop_lab_3x.mp4" type="video/mp4">
</video>
<p style="text-align:center; font-size:0.9rem; color:#888;">Teleoperating the arm and the base (3× speed).</p>

The Quest 3S opens a WebXR page served by my laptop, so nothing is installed on the headset. With passthrough on, the operator watches the real robot: the left stick walks, and the right controller moves the gripper in 6-DoF. A few details made it usable in practice. Small wrist rotations are ignored and larger ones are scaled down. When the inverse kinematics gets stuck, the arm slowly moves to a different configuration. And when the hand goes low, the body crouches and pitches forward to help the arm reach.

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/system_pipeline.svg" width="100%" alt="Teleoperation and deployment pipeline" style="border-radius:8px;">
</div>

The headset streams at 90 Hz, and walking and arm control both run at 50 Hz. When the policy runs, it sends the same commands a person would, through the same safety checks. Each recording keeps the three cameras, the robot state and the commands on one clock, and is split into phases at the gripper events. Each phase gets a short sentence such as *"turn to the table, the card was red"*, which is used to train the slow memory.

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/keyframes_3cam.jpg" width="100%" alt="Eight task phases seen from three cameras" style="border-radius:8px;">
</div>
<p style="text-align:center; font-size:0.9rem; color:#888;">One demonstration seen from all three cameras, on an earlier, more cluttered table.</p>

---

## Method

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/method_concept.jpg" width="100%" alt="Method overview" style="border-radius:8px;">
</div>
<p style="text-align:center; font-size:0.9rem; color:#888;">Method overview, drawn for a cloth-carrying example.</p>

π0.5 passes the images and the instruction through a vision-language model (VLM), and an action expert turns the result into a short sequence of actions. I added two memories around it:

- **Fast memory** is rewritten at every update and holds recent detail, such as where the gripper is relative to the object. It has no loss of its own and learns only through the actions.
- **Slow memory** is rewritten every second update and holds the task stage and the goal. During training it is pulled toward the sentence for the current phase, which is what keeps a fact like "the card was red" alive.

At each update, the previous memory enters the VLM together with the images and text, so the VLM's output already reflects the history. Two small MLPs then write the new memories from that output. Finally the VLM output, the memories and the robot's kinematic state are fused and passed to two action heads: one for the arm pose and gripper, one for the walking command.

On the robot, the policy runs on a remote GPU server. It updates once per second and returns two seconds of actions each time; one update takes about 0.5 s.

---

## Training

The latest real-robot model was trained like this:

| | Setting |
|------|------|
| Starting point | Pretrained π0.5; LoRA on the VLM and action expert, memory modules trained in full |
| Data | About 50–60 real teleoperated demos per task, plus about 500 Isaac Sim demos per task |
| Sampling | Half real, half simulated in every batch |
| Models | One model per task |
| Training | 12k steps on top of my earlier real-data-only model; each sample is a 16-frame clip of an episode |
| Hardware | H100 GPUs on Northwestern's Quest cluster, about 34 hours per task |

The original π0.5 it is compared with was trained the same way (LoRA), on the real demos only, with no memory and no simulated data.

---

## Results

### Real Robot

| Task | Original π0.5 | Memory π0.5 |
|------|:--:|:--:|
| Cup → Plate | 1/10 | **6/8** |
| Card → Cube | 2/11 | **6/10** |

Whenever the robot made it to the table, the slow memory named the right card color (20 out of 20, counting the two unscored runs mentioned below). All the failures came at the very end, when the robot had to reach for the right object:

- **Cup → Plate:** 4/4 with the red card, 2/4 with the blue card. Both failures had the blue plate on the left, and the robot put the cup on the red plate on the right.
- **Card → Cube:** 4/5 with the yellow card, 2/5 with the red card. All three red-card failures picked up the yellow cube.

So the model remembers what it should pick, but it doesn't yet turn that memory into the right reach every time, and it leans to the right.

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/v6c_fail_cup_plate.jpg" width="100%" alt="A failure: blue card, cup put on the red plate" style="border-radius:8px;">
</div>
<p style="text-align:center; font-size:0.9rem; color:#888;">A failure, seen from the head camera: (1) the card is blue; (2) at the table, the blue plate is on the left; (3) the cup is carried to the right; (4) it lands on the red plate.</p>

A few caveats. These are small samples, so treat them as a first result. The original π0.5 had no simulated data, so the table compares two complete setups rather than isolating the memory. Four runs were not scored: one I stopped after 4 seconds, one lost the head-camera link, and in two the robot stopped badly placed at the table, so I judged them not to be valid trials.

### Simulation: RMBench

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/rmbench_head_to_head.png" width="750" alt="Put Back Block results" style="border-radius:8px;">
</div>

On the same 100 seeds of Put Back Block, the memory model succeeds **62%** of the time. The original π0.5, trained on the same demos without the memory annotations, reaches 12%; its best checkpoint, from before the clean-scene demos were added, reaches 18%.

<video muted playsinline controls preload="metadata" style="width:80%; height:auto; border-radius:12px; display:block; margin: 1rem auto 0;">
  <source src="/images/projects/memory_pi05/put_back_block_seed1_memory_vs_original.mp4" type="video/mp4">
</video>
<p style="text-align:center; font-size:0.9rem; color:#888;">Same seed. Left: memory π0.5 succeeds. Right: original π0.5 fails.</p>

Across nine RMBench tasks, my model beats the paper's π0.5 on five, ties on one and is worse on three. Mem-0, the paper's own method, is still ahead on most tasks, but it is a much bigger system: two VLMs (8B and 2B) plus an action head, roughly 3× the parameters of my model, which stays at π0.5's size (about 3B). The paper also trains on about a tenth as many demos per task, so this chart is for context rather than a matched comparison.

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/rmbench_9task.png" width="650" alt="Nine RMBench tasks" style="border-radius:8px;">
</div>

### Simulation: Isaac Sim

On a Go2 navigation task (walk around furniture to the fridge, using one onboard camera), the model reached the fridge in 96% of trials from familiar starting points, 93% from any starting direction, and 57% from an area it never saw in training.

I also put the latest real-robot models back into the simulated versions of the two tasks and ran them closed-loop on 10 unseen scenes each, with a 60-second limit. Each task succeeded only 1 time out of 10. The memory again got the color right in all 20 runs and the robot never picked the wrong object, but it often stopped short: the gripper hovered over the right cube without closing, or the arm never unfolded.

---

## Challenges

| Problem | Cause | Fix |
|---------|-------------|----------|
| Navigation failed from unseen headings | No demo started with the target out of view | Added such demos: 37% → 93% |
| First walking test failed | Powering on while hanging gave wrong joint readings | Always power on lying down, legs folded |
| Front-right leg overheated | It carries more load than the left | Temperature warning and automatic lie-down |
| Controller stalled and the robot fell | The laptop's GPU driver hung | Check and reboot before each session; root cause not fixed |
| Wrist motor tripped on the table | Current spiked before the position error grew | Hold the arm when the current is too high |

---

## Lessons and Next Steps

The biggest lesson: test whether the memory is used, not just whether it is there. The slow memory read out the right color every time; the problem was that the actions didn't always follow it, and only closed-loop tests showed that. In navigation, covering more starting situations in the data helped more than training longer. Building the safety layer early also paid off, because it kept data collection going.

Next, I want to collect data that targets the right-side bias, strengthen the link between the memory and the final reach, and run more trials on the robot.

---

## Acknowledgments

Thanks to my advisor **Prof. Matthew Elwin**, and to **Haoran Lu** and **Yiqi Lyu**, who advised this project. Thanks also to the lab members behind the walking policy, the simulation environments and the arm mount. This work builds on [OpenPI](https://github.com/Physical-Intelligence/openpi) and [RMBench](https://arxiv.org/abs/2603.01229).

</div>
