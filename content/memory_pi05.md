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
description: "为 π0.5 VLA 加入快/慢记忆，搭建 Quest 3S 全身遥操作系统采集真机数据，并部署到带 Piper 机械臂的 Unitree Go2 四足机器人上。"
toc: true
repoName: memory_pi05
video: /images/projects/memory_pi05/teleop_thirdperson_2x.mp4
links:
  - icon: fa-solid fa-file-lines
    name: "RMBench (arXiv)"
    url: https://arxiv.org/abs/2603.01229
  - icon: fab fa-github
    name: "OpenPI"
    url: https://github.com/Physical-Intelligence/openpi
---

<div class="lang-zh">

<video autoplay loop muted playsinline controls style="width:80%; height:auto; border-radius:12px; display:block; margin: 1rem auto 0;">
  <source src="/images/projects/memory_pi05/teleop_thirdperson_2x.mp4" type="video/mp4">
</video>
<p style="text-align:center; font-size:0.9rem; color:#888;">用自己搭建的 Quest 3S 遥操作系统采集演示（2 倍速）。</p>

---

## 概述

包括原版 π0.5 在内，许多视觉-语言-动作（VLA）策略主要根据当前画面选择动作。这对移动操作是个问题：机器人转身、行走之后，它需要的线索可能已经离开视野。

在西北大学机器人硕士毕业设计中，我为 **π0.5** 加入了快/慢记忆，并把它部署到装有 **AgileX Piper 机械臂的 Unitree Go2** 上。采集真机数据用的 VR 遥操作系统也是我搭建的。

| 内容 | 结果 |
|------|------|
| **仿真**：RMBench Put Back Block | 记忆 π0.5 **62%**，原版 π0.5 最好为 **18%** |
| **真机**：卡片 → 方块初步测试 | 自主成功 **8/16** |

### 我的工作

- **模型：** 实现了记忆增强 π0.5，以及配套的训练、评估和推理服务代码。方法设计是与实验室共同完成的。
- **遥操作：** 搭建了 Quest 3S 全身遥操作系统、机械臂控制和三相机记录器。
- **机器人：** 完成 Go2 + Piper 平台的调试、相机标定和安全保护。行走策略由实验室训练，我负责在真实的 Go2 上部署和评估。
- **实验：** 设计真机任务、采集数据并完成评估。


---

## 任务

### 真机

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/real_tasks_annotated.jpg" width="850" alt="卡片到方块与杯子到盘子任务" style="border-radius:8px;">
</div>

- **卡片 → 方块：** 看一张彩色卡片，转约 90°，走到桌边，拿起同色方块。
- **杯子 → 盘子：** 看一张彩色卡片，再把杯子放进同色的盘子。

夹爪闭合时，卡片已经离开视野约 11–13 秒。

### Isaac Sim

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/sim_tasks_three_robots.jpg" width="100%" alt="三种机器人上的仿真移动操作任务" style="border-radius:8px;">
</div>
<p style="text-align:center; font-size:0.9rem; color:#888;">实验室的部分仿真移动操作任务，涵盖三种机器人。我使用的是 Go2 + Piper 版本。</p>

完整任务集中有一些任务同样需要记忆，例如：

- **按顺序敲垫子：** 看两个垫子亮起的顺序，取来木槌，按同样的顺序敲击。
- **较轻的物体：** 看两个物体称重，再到另一侧把较轻的放到交付垫上。
- **干净的笔：** 看哪支笔碰到了红色区域，绕过隔板，用另一支笔触碰目标垫。
- **拉绳子：** 看绳子如何带动两个托盘，再绕过隔板，拉动能带来指定托盘的那根绳子。

我还训练了 Go2 **导航** 任务：只用一个机载相机，绕开家具走到冰箱前。

### 真机任务的仿真孪生

我在 Isaac Sim 中搭建了两个真机任务的仿真版本，复刻了实验室的房间、桌子、物体以及三个相机的位置，并在其中自动采集演示。

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/sim_twin_real_vs_sim.jpg" width="100%" alt="真机与仿真中的同一任务" style="border-radius:8px;">
</div>
<p style="text-align:center; font-size:0.9rem; color:#888;">上：真机。下：Isaac Sim 中的仿真孪生。</p>

### RMBench

[RMBench](https://arxiv.org/abs/2603.01229) 是面向记忆的桌面操作基准。在 **Put Back Block** 中，机器人把方块移到中央，按下按钮，再把方块放回原来的垫子。

---

## 机器人平台

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/hardware_annotated.jpg" width="650" alt="Go2 与 Piper 机械臂" style="border-radius:8px;">
</div>

| 模块 | 方案 |
|--------|---------|
| **底盘** | Unitree Go2 EDU，强化学习行走策略 |
| **机械臂** | AgileX Piper（6 自由度）与平行夹爪，3D 打印底座 |
| **相机（仅使用彩色图像）** | Go2 前置相机、机身 RealSense D435i、腕部 RealSense D435 |
| **计算** | Jetson Orin Nano（机械臂、录制）、笔记本（行走、遥操作）、远程 GPU（策略） |

### 行走策略

实验室在仿真中训练了行走策略。在安装机械臂之前，我把它部署到真实的 Go2 上，并在平地上分别测量了有、无 7 kg 负载时的速度（7 kg 接近机械臂与底座的重量）：

| 动作 | 7 kg 负载 | 无负载 |
|--------|--:|--:|
| 前进 | 0.244 m/s | 0.24 m/s |
| 后退 | 0.114 m/s | 0.14 m/s |
| 顺时针转向 | 0.219 rad/s | 0.24 rad/s |
| 逆时针转向 | 0.209 rad/s | 0.24 rad/s |


---

## 全身 VR 遥操作

<video muted playsinline controls preload="metadata" style="width:80%; height:auto; border-radius:12px; display:block; margin: 1rem auto 0;">
  <source src="/images/projects/memory_pi05/teleop_lab_3x.mp4" type="video/mp4">
</video>
<p style="text-align:center; font-size:0.9rem; color:#888;">在实验室中遥操作机械臂和底盘（3 倍速）。</p>

头显直接打开笔记本提供的 **WebXR** 网页，不需要安装任何应用。透视画面保持开启，操作者直接看着真实的机器人操作。

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/system_pipeline.svg" width="100%" alt="遥操作与部署流程" style="border-radius:8px;">
</div>

| 输入 | 动作 |
|-------|--------|
| 左摇杆 / 右摇杆 | 行走与侧移 / 转向与机身俯仰 |
| 左握把或扳机（按住） | 安全开关（deadman） |
| 右握把（按住） | 夹爪跟随手柄的相对 6 自由度运动 |
| 右扳机 | 张开夹爪 |
| X / Y | 站立与行走切换 / 开始与保存录制 |

**让它真正好用的几个改进：**
- **旋转阻尼。** 忽略较小的手腕旋转，并减弱较大的旋转，让机械臂保持合理的姿态。
- **机械臂重构型。** 逆运动学受阻时，机械臂会缓慢移动到另一种臂形。
- **全身够取。** 手往低处伸时，底盘会俯身并下蹲来配合。

头显数据流为 90 Hz，行走和机械臂控制为 50 Hz，学习到的策略每秒更新一次。

每次录制都把三路相机、机器人状态和指令放在同一时钟下。夹爪事件把录制切成若干阶段，每个阶段对应一句话，例如 *“turn to the table, the card was red”*，用来监督慢记忆。

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/keyframes_3cam.jpg" width="100%" alt="三个相机视角下的八个任务阶段" style="border-radius:8px;">
</div>
<p style="text-align:center; font-size:0.9rem; color:#888;">一条演示的三个相机视角，使用的是早期更杂乱的桌面。</p>

---

## 记忆增强 π0.5

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/method_concept.jpg" width="100%" alt="方法概览" style="border-radius:8px;">
</div>
<p style="text-align:center; font-size:0.9rem; color:#888;">简化的方法概览，以搬运布料为例。</p>

原版 π0.5 把图像和文本送入 VLM，再由动作专家生成一段动作。我改了三处：

1. **在 VLM 之前读取记忆。** 快、慢记忆 token 与图像和文本 token 拼接，因此 VLM 的输出已经包含历史信息。
2. **在 VLM 之后写入记忆。** 小型 MLP 根据 VLM 输出更新两种记忆。快记忆每次更新都写入，并且能看到机器人的运动；慢记忆每两次更新写入一次，并通过训练与阶段句子对齐。
3. **两个动作头。** 一个输出机械臂位姿和夹爪，另一个输出行走指令。

我从预训练 π0.5 出发，用 LoRA 微调。在真机上，GPU 服务端保存记忆并返回 2 秒的动作块，每秒替换一次。策略与遥操作使用同一套安全检查。

---

## 结果

### 仿真：与原版 π0.5 对比

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/rmbench_head_to_head.png" width="750" alt="Put Back Block 结果" style="border-radius:8px;">
</div>

在相同的 100 个评估种子上，记忆模型的成功率为 **62%**。原版 π0.5 使用相同的演示、但没有记忆标注，成功率为 **12%**；它最好的 checkpoint 来自加入干净场景演示之前，为 **18%**。记忆模型则从一开始就使用了这些演示。这里比较的是两个完整的模型，而不只是记忆本身。

<video muted playsinline controls preload="metadata" style="width:80%; height:auto; border-radius:12px; display:block; margin: 1rem auto 0;">
  <source src="/images/projects/memory_pi05/put_back_block_seed1_memory_vs_original.mp4" type="video/mp4">
</video>
<p style="text-align:center; font-size:0.9rem; color:#888;">同一种子。左：记忆 π0.5 成功。右：原版 π0.5 失败。</p>

在 9 个 RMBench 任务中，我的模型有 5 个高于论文中的 π0.5，1 个持平，3 个更低。论文自己的方法 Mem-0 在大多数任务上仍然领先，但它的规模大得多：两个 VLM（8B 和 2B）加一个动作头，参数量约为我的模型的 3 倍；我的模型与 π0.5 大小相当（约 3B）。另外，论文每个任务使用的演示约为我的十分之一，所以这只能作为参考，不是对等比较。

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/rmbench_9task.png" width="650" alt="RMBench 九个任务" style="border-radius:8px;">
</div>

### 仿真：Isaac Sim

导航策略从熟悉的起点出发时，**96%** 的测试能走到冰箱前；任意初始朝向为 **93%**；从训练中从未出现过的区域出发为 **57%**。


### 真机：初步测试

<video muted playsinline controls preload="metadata" style="width:100%; height:auto; border-radius:12px; display:block; margin: 1rem auto 0;">
  <source src="/images/projects/memory_pi05/policy_memory_v2_card_cube_SUCCESS_ep020.mp4" type="video/mp4">
</video>
<p style="text-align:center; font-size:0.9rem; color:#888;">自主执行成功：读卡片、转身、拿起同色方块（三个相机视角）。</p>

在 **卡片 → 方块** 任务中，机器人 16 次里有 **8 次** 拿起了正确的方块，6 次去拿了错误的方块，2 次选对了但没有抓起来。也就是说 16 次中有 10 次选对，**并没有明显好于** 在两个方块之间随机猜。它能说明的是，行走、转身和抓取可以自主跑通。

在 **杯子 → 盘子** 任务上，记忆策略 4 次成功 2 次，原版 π0.5 10 次成功 1 次。样本太少，不足以给模型排名。


### “记住”与“用上”

为了弄清机器人为什么会选错颜色，我重放了录制好的 episode，但换成另一种颜色的卡片。记忆跟随了新卡片，手臂却常常仍然去原来的目标。**记住颜色和按颜色行动是两个不同的问题**，我目前正在解决后者。

<video muted playsinline controls preload="metadata" style="width:100%; height:auto; border-radius:12px; display:block; margin: 1rem auto 0;">
  <source src="/images/projects/memory_pi05/policy_memory_v2_cup_plate_FAIL_went_left_ep008.mp4" type="video/mp4">
</video>
<p style="text-align:center; font-size:0.9rem; color:#888;">失败案例：卡片是红色，策略却把杯子放进了蓝色盘子。</p>

---

## 遇到的挑战

| 问题 | 发现 | 处理 |
|---------|-------------|----------|
| 导航在未见过的朝向下失败 | 没有演示从看不到目标的状态开始 | 新增演示：37% → 93% |
| 第一次行走测试失败 | 悬挂状态下上电导致关节读数错误 | 一律趴下、收腿后再上电 |
| 右前腿过热 | 它承受的负载比左侧更大 | 温度报警并自动趴下 |
| 控制器卡顿，机器人摔倒 | 笔记本的 GPU 驱动卡死 | 每次测试前检查并重启；根本原因尚未解决 |
| 腕部电机在桌面上触发保护 | 电流先突增，位置误差仍然很小 | 电流过大时保持机械臂不动 |

---

## 收获与下一步

- 在导航实验中，**数据覆盖比增加训练步数更重要**。
- **要测试记忆是否被使用，而不只是它是否存在。**
- **尽早搭好安全层。** 它让数据采集得以持续进行。

**下一步：** 真机策略目前只用真机数据训练。我正在仿真孪生中采集演示，下一步是 **同时使用真机和仿真数据** 训练，预计效果会更好，然后在真机上评估最好的模型。

---

## 致谢

感谢导师 **Matthew Elwin 教授**，以及指导本项目的 **Haoran Lu** 和 **Yiqi Lyu**。同时感谢参与行走策略、仿真环境和机械臂底座工作的实验室成员。本项目基于 [OpenPI](https://github.com/Physical-Intelligence/openpi) 和 [RMBench](https://arxiv.org/abs/2603.01229)。


</div>

<div class="lang-en">

<video autoplay loop muted playsinline controls style="width:80%; height:auto; border-radius:12px; display:block; margin: 1rem auto 0;">
  <source src="/images/projects/memory_pi05/teleop_thirdperson_2x.mp4" type="video/mp4">
</video>
<p style="text-align:center; font-size:0.9rem; color:#888;">Collecting a demonstration with my Quest 3S teleoperation system (2× speed).</p>

---

## Overview

Many vision-language-action (VLA) policies, including the original π0.5, choose actions mainly from what the robot sees now. That is a problem for mobile manipulation: as the robot turns and walks, the cue it needs may leave its view.

For my M.S. Robotics final project at Northwestern, I extended **π0.5** with a fast/slow memory and ran it on a **Unitree Go2 with an AgileX Piper arm**. I also built the VR teleoperation system that collected the real-robot data.

| What | Result |
|------|--------|
| **Simulation**, RMBench Put Back Block | Memory π0.5 **62%**, original π0.5 **18%** at best |
| **Real robot**, Card → Cube pilot | **8/16** autonomous successes |

### My Contributions

- **Model:** implemented the memory-augmented π0.5, with its training, evaluation and serving code. The method design was developed with my lab.
- **Teleoperation:** built the Quest 3S whole-body system, the arm control and the three-camera recorder.
- **Robot:** brought up the Go2 + Piper platform, calibrated the cameras and added safety guards. The walking policy was trained by my lab; I deployed and evaluated it on the real Go2.
- **Experiments:** designed the real-robot tasks, collected the data, and ran the evaluations.


---

## Tasks

### Real Robot

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/real_tasks_annotated.jpg" width="850" alt="Card to Cube and Cup to Plate tasks" style="border-radius:8px;">
</div>

- **Card → Cube:** look at a colored card, turn about 90°, walk to a table and pick up the cube of the same color.
- **Cup → Plate:** look at a colored card, then put a cup on the plate of the same color.

By the time the gripper closes, the card has been out of view for roughly 11–13 seconds.

### Isaac Sim

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/sim_tasks_three_robots.jpg" width="100%" alt="Simulated mobile manipulation tasks on three robots" style="border-radius:8px;">
</div>
<p style="text-align:center; font-size:0.9rem; color:#888;">Some of the lab's simulated mobile manipulation tasks, on three robots. I work with the Go2 + Piper version.</p>

Several tasks in the full set also need memory, for example:

- **Tap the pads:** watch the order in which two pads light up, fetch a mallet, and tap them in the same order.
- **Lighter item:** watch two items being weighed, then go to the other side and put the lighter one on the delivery pad.
- **Clean pen:** watch which pen touches the red zone, go around a partition, and touch the target pad with the other pen.
- **Pull the cord:** see how the cords move two trays, then go around a partition and pull the cord that brings the requested one.

I also trained a Go2 **navigation** task: walk to the fridge, around furniture, using one onboard camera.

### Simulated Twins of the Real Tasks

I rebuilt both real tasks in Isaac Sim, matching the lab room, table, objects and the placement of all three cameras, and collect demonstrations there automatically.

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/sim_twin_real_vs_sim.jpg" width="100%" alt="The same tasks on the real robot and in simulation" style="border-radius:8px;">
</div>
<p style="text-align:center; font-size:0.9rem; color:#888;">Top: real robot. Bottom: the simulated twin in Isaac Sim.</p>

### RMBench

[RMBench](https://arxiv.org/abs/2603.01229) is a tabletop benchmark for memory. In **Put Back Block**, the robot moves a block to the center, presses a button, and returns the block to the mat it came from.

---

## Robot Platform

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/hardware_annotated.jpg" width="650" alt="Go2 with Piper arm" style="border-radius:8px;">
</div>

| Module | Solution |
|--------|---------|
| **Base** | Unitree Go2 EDU with an RL walking policy |
| **Arm** | AgileX Piper (6-DoF) and parallel gripper on a 3D-printed mount |
| **Cameras (color only)** | Go2 front camera, body RealSense D435i, wrist RealSense D435 |
| **Computing** | Jetson Orin Nano (arm, recording), laptop (walking, teleop), remote GPU (policy) |

### Walking Policy

My lab trained the walking policy in simulation. I deployed it on the real Go2 before the arm was mounted, and measured its speed on flat ground with and without a 7 kg load, which is close to the weight of the arm and its mount:

| Motion | With 7 kg load | Without load |
|--------|--:|--:|
| Forward | 0.244 m/s | 0.24 m/s |
| Backward | 0.114 m/s | 0.14 m/s |
| Clockwise turn | 0.219 rad/s | 0.24 rad/s |
| Counter-clockwise turn | 0.209 rad/s | 0.24 rad/s |


---

## Whole-Body VR Teleoperation

<video muted playsinline controls preload="metadata" style="width:80%; height:auto; border-radius:12px; display:block; margin: 1rem auto 0;">
  <source src="/images/projects/memory_pi05/teleop_lab_3x.mp4" type="video/mp4">
</video>
<p style="text-align:center; font-size:0.9rem; color:#888;">Teleoperating the arm and base in the lab (3× speed).</p>

The headset opens a **WebXR** page served by my laptop, so nothing is installed on it. Passthrough stays on, and the operator watches the real robot directly.

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/system_pipeline.svg" width="100%" alt="Teleoperation and deployment pipeline" style="border-radius:8px;">
</div>

| Input | Action |
|-------|--------|
| Left stick / right stick | Walk and sidestep / turn and pitch the body |
| Left grip or trigger (hold) | Deadman switch |
| Right grip (hold) | The gripper follows the controller's relative 6-DoF motion |
| Right trigger | Open the gripper |
| X / Y | Stand and walk / start and save a recording |

**What made it usable:**
- **Damped rotation.** Small wrist rotations are ignored and larger ones are reduced, so the arm stays in sensible poses.
- **Arm reconfiguration.** When the inverse kinematics is blocked, the arm slowly moves to another configuration.
- **Whole-body reach.** When the hand goes low, the base pitches and crouches to help.

The headset streams at 90 Hz, walking and arm control run at 50 Hz, and the learned policy updates once per second.

Each recording keeps the three camera streams, robot state and commands on one clock. Gripper events split it into phases, and each phase gets a sentence such as *"turn to the table, the card was red"*, which supervises the slow memory.

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/keyframes_3cam.jpg" width="100%" alt="Eight task phases seen from three cameras" style="border-radius:8px;">
</div>
<p style="text-align:center; font-size:0.9rem; color:#888;">One demonstration seen from all three cameras, on an earlier, more cluttered table.</p>

---

## Memory-Augmented π0.5

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/method_concept.jpg" width="100%" alt="Method overview" style="border-radius:8px;">
</div>
<p style="text-align:center; font-size:0.9rem; color:#888;">Simplified method overview, drawn for a cloth-carrying example.</p>

The original π0.5 passes images and text through a VLM, and an action expert generates a chunk of actions. I changed three things:

1. **Read memory before the VLM.** Fast and slow memory tokens join the image and text tokens, so the VLM output already reflects history.
2. **Write memory after the VLM.** Small MLPs update both memories from the VLM output. Fast memory changes at every update and also sees the robot's motion. Slow memory changes at every second update and is trained to match the phase sentence.
3. **Two action heads.** One outputs the arm pose and gripper, the other the walking command.

I fine-tuned from the pretrained π0.5 with LoRA. On the robot, a GPU server holds the memory and returns a 2-second action chunk, which is replaced every second. The policy goes through the same safety checks as teleoperation.

---

## Results

### Simulation: Compared with the Original π0.5

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/rmbench_head_to_head.png" width="750" alt="Put Back Block results" style="border-radius:8px;">
</div>

On the same 100 evaluation seeds, the memory model succeeds in **62%** of trials. The original π0.5, trained on the same demos but without the memory annotations, reaches **12%**. Its best checkpoint, from before the clean-scene demos were added, reaches **18%**. The memory model had those demos from the start. This compares the two whole models, not memory alone.

<video muted playsinline controls preload="metadata" style="width:80%; height:auto; border-radius:12px; display:block; margin: 1rem auto 0;">
  <source src="/images/projects/memory_pi05/put_back_block_seed1_memory_vs_original.mp4" type="video/mp4">
</video>
<p style="text-align:center; font-size:0.9rem; color:#888;">Same seed. Left: memory π0.5 succeeds. Right: original π0.5 fails.</p>

Across nine RMBench tasks, my model scores above the paper's π0.5 on five, ties on one and falls below it on three. Mem-0, the paper's own method, is still ahead on most tasks, but it is a much bigger system: two VLMs (8B and 2B) plus an action head, about 3× the parameters of my model, which stays at π0.5's size (~3B). The paper also trains on about 10× fewer demos per task, so this is context rather than a matched comparison.

<div style="display:flex; justify-content:center; margin: 1rem 0;">
  <img src="/images/projects/memory_pi05/rmbench_9task.png" width="650" alt="Nine RMBench tasks" style="border-radius:8px;">
</div>

### Simulation: Isaac Sim

The navigation policy reached the fridge in **96%** of trials from familiar starts, **93%** from any starting direction, and **57%** from an area never seen in training.


### Real Robot: Pilot

<video muted playsinline controls preload="metadata" style="width:100%; height:auto; border-radius:12px; display:block; margin: 1rem auto 0;">
  <source src="/images/projects/memory_pi05/policy_memory_v2_card_cube_SUCCESS_ep020.mp4" type="video/mp4">
</video>
<p style="text-align:center; font-size:0.9rem; color:#888;">Autonomous success: read the card, turn, pick up the matching cube (three camera views).</p>

On **Card → Cube**, the robot lifted the correct cube in **8 of 16** trials. It went for the wrong cube in 6, and chose the right one but never grasped it in 2. That is 10 of 16 correct choices, which is **not clearly better than guessing** between two cubes. The pilot does show walking, turning and grasping running autonomously.

On **Cup → Plate**, the memory policy succeeded in 2 of 4 trials and the original π0.5 in 1 of 10. These samples are too small to rank the models.


### Remembering vs. Using Memory

To see why the robot picks the wrong color, I replayed recorded episodes but swapped in a card of the other color. The memory followed the new card, but the arm often still went to the old target. **Remembering the color and acting on it are separate problems**, and the second is what I am working on now.

<video muted playsinline controls preload="metadata" style="width:100%; height:auto; border-radius:12px; display:block; margin: 1rem auto 0;">
  <source src="/images/projects/memory_pi05/policy_memory_v2_cup_plate_FAIL_went_left_ep008.mp4" type="video/mp4">
</video>
<p style="text-align:center; font-size:0.9rem; color:#888;">Failure: the card was red, but the policy put the cup on the blue plate.</p>

---

## Challenges

| Problem | What I found | Response |
|---------|-------------|----------|
| Navigation failed from unseen headings | No demo started with the target out of view | New demos: 37% → 93% |
| First walking test failed | Powering on while hanging gave wrong joint readings | Always power on lying down, legs folded |
| Front-right leg overheated | It carries more load than the left | Temperature warning and automatic lie-down |
| Controller stalled and the robot fell | The laptop's GPU driver had hung | Check it before each session and reboot. The root cause is not fixed |
| Wrist motor tripped on the table | Current spiked before position error grew | Hold the arm when current is too high |

---

## Lessons and Next Steps

- **Data coverage mattered more than extra training steps** in the navigation experiments.
- **Test whether memory is used, not only whether it is there.**
- **Build the safety layer early.** It kept data collection going.

**Next:** the real-robot policy is trained only on real data so far. I am collecting demonstrations in the simulated twins, and the next step is to train on **real and simulated data together**, which I expect to make it better, and then evaluate the best model on the robot.

---

## Acknowledgments

Thanks to my advisor **Prof. Matthew Elwin**, and to **Haoran Lu** and **Yiqi Lyu**, who advised this project. Thanks also to the lab members behind the walking policy, simulation environments and arm mount. This work builds on [OpenPI](https://github.com/Physical-Intelligence/openpi) and [RMBench](https://arxiv.org/abs/2603.01229).


</div>
