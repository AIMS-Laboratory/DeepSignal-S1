# DeepSignal S1 1.2

[简体中文](README.zh-CN.md) · [S1 home](../../README.md) · [v1.2.0 release and downloads](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/tag/v1.2.0)

**The same north–south green comes up twice. Should the same movement go next?**

DeepSignal S1 1.2 is a large multimodal model trained for traffic signal control. Many adaptive systems already use video to detect traffic. In S1, **choosing which movement to serve is itself a task the model learns**. It combines views of the approaches, changes in traffic and the current signals to choose whether to extend the green or switch to another permitted movement. The controller enforces minimum green, amber and all-red clearance rules.

**[Try the interactive replay](https://huggingface.co/spaces/AIMS2025/DeepSignal-S1-Demo?lang=en)** Pick the next green, watch two recorded S1 decisions, then explore 16 minutes of crossing counts and average delay.

**[Five junctions in 58 seconds · YouTube Short](https://www.youtube.com/shorts/fb08_fN-iik)** Compare S1 1.2 (top) with optimized fixed timing (bottom) in synchronized CARLA simulation footage.

**Watch on YouTube** · [Four-way intersection](https://youtu.be/pKZ02dfRyZc) · [T-junction](https://youtu.be/NK9HRN6eI0w) · [Signalized roundabout](https://youtu.be/6OfmdpQTgK8) · [Five-way intersection](https://youtu.be/aLVdZVtMH80) · [Y-junction](https://youtu.be/KdDKxorQ9v0) · [26-second Short](https://www.youtube.com/shorts/APoifCzqlsc)

**Standard four-way intersection** · **[Download the 90 s film with English subtitles](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-90s-en.mp4)** · [Chinese edition](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-90s-zh.mp4) · **[Download the 16 min bilingual replay at 1×](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-16min-zh-en.mp4)** · [Offline interactive charts](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-replay.html)

**Four more junctions · 90 seconds each · Chinese and English subtitles**

- Average delay per vehicle · [T-junction](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-demo-01-t-junction-90s-zh-en.mp4) · [Signalized roundabout](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-demo-02-signalized-roundabout-90s-zh-en.mp4)
- Cumulative stop-line crossings and total stopped time · [Five-way intersection](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-demo-03-five-way-intersection-90s-zh-en.mp4) · [Y-junction](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-demo-04-y-junction-90s-zh-en.mp4)

Both controllers use the same vehicle schedule at each junction. The fixed-time plan was optimized on historical traffic only, excluding the traffic shown in the video.

The times, charts and data below refer to the 16-minute simulation of the four-way intersection.

## Watch two greens

The aerial views show S1 on the left and optimized fixed-time control on the right. The four cameras below show the east, west, north and south approaches under S1. The charts track crossings and average delay. The short film speeds up parts of the run. All timestamps here refer to the **16-minute replay**.

| Simulation clock | What to watch on the S1 side |
|---|---|
| 06:30 → 07:25 | North–south through traffic and right turns get green. North–south left turns go next. |
| 07:49 | Peak demand shifts from north–south to east–west. |
| 08:24 → 08:30 | East–west left turns change from green to amber. An all-red interval precedes the next north–south green. |
| 08:30 → 09:10 | North–south through traffic and right turns get green again. This time, east–west through traffic and right turns go next. |

<img width="800" src="../../assets/s1-1.2/transition-en.gif" alt="Signals and queues on both sides from 08:24 to 08:33 at the original simulation speed." />

## What the two charts tell us

In light traffic, two controllers may serve nearly the same number of vehicles while imposing different delays. At peak demand, crossings show how many vehicles have made it through by a given time. As queues clear, the counts can converge even though vehicles have already lost time.

<img width="1100" src="../../assets/s1-1.2/curves-en.svg" alt="S1 is ahead by 37 cumulative crossings at the end of peak demand. At 16 minutes the lead is two, and average delay is 39.0 versus 70.1 seconds." />

| Clock | Scheduled by then | S1 crossings | Fixed crossings | S1 avg. delay | Fixed avg. delay |
|---|---:|---:|---:|---:|---:|
| 04:34 Peak begins | 60 | 51 | 50 | 21.3 s | 28.4 s |
| 06:30 | 159 | 100 | 103 | 23.1 s | 27.9 s |
| 07:49 Demand shifts | 221 | 173 | 150 | 28.5 s | 39.9 s |
| 08:30 | 258 | 194 | 181 | 30.7 s | 42.9 s |
| **11:05 Peak ends** | **391** | **332** | **295** | **36.0 s** | **56.9 s** |
| **16:00 End of run** | **439** | **432** | **430** | **39.0 s** | **70.1 s** |

At 06:30 the fixed plan led by three crossings and S1 had lower average delay. By [11:05](../../assets/s1-1.2/peak-en.jpg), S1 had recorded **37 more crossings** since the start, including 36 more during the peak itself. At 16:00 the difference was **two vehicles**, with **31.1 seconds (44.4%) less delay per vehicle** under S1.

## Comparison design

1. **Choose the fixed plan first.** At the same junction, we tested 238 candidate fixed-time plans on 21 earlier simulated traffic scenarios. We locked in the plan with the lowest average delay across those scenarios.
2. **Draw new demand.** Only then did we randomly generate this run's schedule for 439 vehicles. Both runs used the same network, scheduled departures, routes, turns and vehicle types. Neither controller received future arrivals.
3. **Run each controller independently.** Signals affect queues in closed-loop simulation. Actual entry times matched for 431 vehicles. The remaining eight entered later under fixed timing, by up to 30 seconds. Both averages include entry delays. The video renders recorded vehicle trajectories and signal states. Playback at 1× follows the simulation clock.

**Scope** · This independent 1.2 demonstration uses one selected intersection. Its scenario and reference plan are separate from the [1.0 three-way evaluation](../../README.md#results). The 44.4% figure describes this run alone. It does not establish field performance, performance against other adaptive systems or an improvement over an earlier S1 release.

## Check the figures

Download the [interactive charts](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-replay.html) and open the file in a browser. Drag the timeline to compare individual seconds. You can also load the 16-minute bilingual MP4 locally to follow the video in sync. The viewer works offline without installation.

[View the data](../../results/s1-1.2/simulation.csv) · [Download CSV](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-simulation.csv) · [File checksums](https://github.com/AIMS-Laboratory/DeepSignal-S1/releases/download/v1.2.0/DeepSignal-S1-v1.2.0-SHA256SUMS.txt)

- **Cumulative crossings** count each vehicle once, at its first stop-line crossing. A vehicle can cross the line before completing its trip.
- **Average delay** divides total time lost so far by the number of vehicles whose scheduled departure time has arrived. It includes entry delays and time lost in motion or at a stop. Vehicles that have left and those still waiting or travelling are included. The mean is blank before the first scheduled departure.
- The CSV contains 961 one-second observations from 0 through 960 seconds. The `s1` and `fixed` columns refer to S1 1.2 and optimized fixed-time control. Times and mean delays are in seconds and total delays in vehicle-seconds. The reduction uses unrounded delay totals with 439 scheduled vehicles on each side.

This release provides an overview, videos and aggregate data. It does not distribute 1.2 weights, training code or an inference service. The existing [model access and reproduction instructions](../../README.md#download-and-quickstart) still apply to 1.0.
