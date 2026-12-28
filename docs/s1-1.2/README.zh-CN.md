# DeepSignal S1 1.2

[English](README.md) · [返回 S1 首页](../../README.zh-CN.md) · [v1.2.0 发布与下载](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/tag/v1.2.0)

**两次南北向直行绿灯之后，下一轮都该放行同一个方向吗？**

DeepSignal S1 1.2 是专为交通信号控制训练的多模态大模型。传统自适应信控也可以用视频检测车流。S1 的特点在于，**模型学习的任务包括决定下一步怎么放行**。它结合不同方向的路口画面、车流变化和当前信号状态，在允许的动作中选择延长绿灯，或切换到其他放行方向。信号控制器负责执行最短绿灯、黄灯和全红清空等安全约束。

**[打开互动演示](https://huggingface.co/spaces/AIMS2025/DeepSignal-S1-Demo?lang=zh)** 先选放行方向，再看 S1 的两次仿真回放。拖动 16 分钟时间轴，对比过线数和车均延误。

**[五路口写实仿真合辑 · 58 秒 · YouTube](https://www.youtube.com/shorts/fb08_fN-iik)** CARLA 同机位同步回放，上方为 S1 1.2，下方为优化固定配时。

**在 YouTube 观看** · [标准十字路口](https://youtu.be/pKZ02dfRyZc) · [丁字路口](https://youtu.be/NK9HRN6eI0w) · [信控环岛](https://youtu.be/6OfmdpQTgK8) · [五叉路口](https://youtu.be/aLVdZVtMH80) · [Y 形三叉路口](https://youtu.be/KdDKxorQ9v0) · [26 秒竖屏短片](https://www.youtube.com/shorts/APoifCzqlsc)

**标准十字路口** · **[下载 90 秒中文版](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-90s-zh.mp4)** · [英文字幕版](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-90s-en.mp4) · **[下载 16 分钟双语原速版](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-16min-zh-en.mp4)** · [离线交互曲线](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-replay.html)

**其他四种路口 · 每段 90 秒，含中英文字幕**

- 车均延误 · [丁字路口](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-demo-01-t-junction-90s-zh-en.mp4) · [信控环岛](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-demo-02-signalized-roundabout-90s-zh-en.mp4)
- 累计过线车辆数和累计停车时间 · [五叉路口](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-demo-03-five-way-intersection-90s-zh-en.mp4) · [Y 形三叉路口](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-demo-04-y-junction-90s-zh-en.mp4)

每个路口的两种方案共用一份发车计划。固定配时仅用历史车流优化，本场车流未参与选优。

下文的时间、图表和数据均来自标准十字路口的 16 分钟仿真。

## 看两次绿灯

左上是 S1，右上是按历史车流优化的固定配时。中间四个机位展示 S1 的东、西、北、南进口。下方两张图分别记录累计过线车辆和车均延误。短片对部分时段做了加速，以下时间均按 **16 分钟原速版** 标注。

| 仿真时间 | 观察 S1 的放行顺序 |
|---|---|
| 06:30 → 07:25 | 南北向直行、右转放行后，下一轮放行南北向左转。 |
| 07:49 | 高峰主要来车方向从南北转向东西。 |
| 08:24 → 08:30 | 东西向左转灯由绿转黄，经过全红清空，再放行南北向直行、右转。 |
| 08:30 → 09:10 | 再次放行南北向直行、右转，下一轮改为放行东西向直行、右转。 |

<img width="800" src="../../assets/s1-1.2/transition-zh.gif" alt="08:24 至 08:33 的原速片段，展示变化中的灯色和两侧队列。" />

## 一次仿真中，什么时候看哪个指标？

车流较小时，即使两边都能把车放完，等候时间也可能不同。高峰时，累计过线数可以直接看出同一时刻有多少车通过。车流回落后，后过线的车辆能追上进度，之前发生的延误仍计入统计。

<img width="1100" src="../../assets/s1-1.2/curves-zh.svg" alt="高峰结束时 S1 累计多过线 37 辆。全程多过线 2 辆，车均延误由 70.1 秒降至 39.0 秒。" />

| 仿真时间 | 已到发车时刻（辆） | S1 过线 | 固定过线 | S1 车均延误 | 固定车均延误 |
|---|---:|---:|---:|---:|---:|
| 04:34 平峰结束 | 60 | 51 | 50 | 21.3 秒 | 28.4 秒 |
| 06:30 | 159 | 100 | 103 | 23.1 秒 | 27.9 秒 |
| 07:49 来车方向变化 | 221 | 173 | 150 | 28.5 秒 | 39.9 秒 |
| 08:30 | 258 | 194 | 181 | 30.7 秒 | 42.9 秒 |
| **11:05 高峰结束** | **391** | **332** | **295** | **36.0 秒** | **56.9 秒** |
| **16:00 全程结束** | **439** | **432** | **430** | **39.0 秒** | **70.1 秒** |

06:30 时，固定配时多过线 3 辆，S1 的车均延误更低。到 [11:05](../../assets/s1-1.2/peak-zh.jpg)，S1 从开场算起累计多过线 **37 辆**，其中高峰时段内多过线 36 辆。全程结束时，过线差距缩小到 **2 辆**，S1 的车均延误比固定配时少 **31.1 秒（44.4%）**。

## 对照设计

1. **先定对照。** 在同一路口，用 21 组历史仿真车流分别测试 238 套候选固定配时，选取历史车均延误最低的一套并锁定。
2. **再生成车流。** 锁定后随机生成本场 439 辆车的发车计划。两边的路网、计划发车时间、路线、转向和车型一致。两种控制方式均未提前获得本场未来车流。
3. **分别运行。** 两次闭环仿真中，信号变化会影响后续排队。431 辆车实际进网时刻一致，其余 8 辆在固定配时下进网较晚，最大相差 30 秒。两边都计入入口等待。视频根据记录的车辆轨迹和灯态同步绘制，原速指仿真时间的播放速度。

**适用范围**　这是为 1.2 选取的单路口独立演示。它与 [1.0 的三方评测](../../README.zh-CN.md#评测结果)采用不同场景和对照方案。这里的 44.4% 只描述本场仿真的车均延误变化，不能外推到真实道路、其他自适应控制器或版本之间的总体差异。

## 核对数据

下载[交互曲线](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-replay.html)后用浏览器打开，可拖动时间轴查看每一秒的差异，也可在本地载入 16 分钟双语视频同步查看。无需联网或安装软件。

[逐秒数据表](../../results/s1-1.2/simulation.csv) · [下载 CSV](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-simulation.csv) · [文件校验值](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-SHA256SUMS.txt)

- **累计过线**按车辆首次越过停止线计数，每辆车只计一次。越过停止线后，车辆可能仍在路网内。
- **车均延误**是截至该时刻所有已到计划发车时间的车辆累计损失时间之和，除以这批车的数量。包括等待进网、行驶时的时间损失，以及已离开和未完成行程车辆截至当时的延误。尚无计划发车时留空。
- CSV 包含从 0 到 960 秒的 961 个整秒记录。列名中 `s1` 代表 S1 1.2，`fixed` 代表优化固定配时。时间和车均延误以秒计，累计延误以车秒计。百分比用未取整的累计延误计算，两边分母均为 439 辆。

本次发布包含模型介绍、演示视频和汇总数据，未附 1.2 的权重、训练代码或推理服务。仓库中原有的[模型下载与复现步骤](../../README.zh-CN.md#下载与快速开始)仍对应 1.0。
