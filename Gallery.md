# Engineering projects

[Interactive portfolio](https://hosseinhosseini19971376-spec.github.io/hosseinhosseini19971376-spec/) · [GitHub profile](https://github.com/hosseinhosseini19971376-spec)

## Deaerator Level & Pressure Control with STM32

**Python · STM32 · Embedded C · UART**

Steam demand changes both vessel pressure and water level. I built a simulator that lets an operator disturb the process, change setpoints and switch each valve between manual and automatic control.

| Dashboard | Interface tour |
| :---: | :---: |
| ![Deaerator Level & Pressure Control with STM32 Dashboard](media/scada-dashboard.png) | ![Deaerator Level & Pressure Control with STM32 Interface tour](media/process.gif) |

[Dashboard](media/scada-dashboard.png) · [Interface tour](media/process.gif) · [Parameters](media/parameter-setup.png)

**Implementation**  
The Python model updates liquid and vapour inventories using steam properties. In hardware-in-the-loop mode, it sends simulated measurements to an STM32 and receives two valve commands. The firmware runs separate PI loops at 50 Hz with feedforward compensation, output limits and anti-windup.

**Reading the evidence**  
The dashboard shows vessel conditions, valve commands and trends together. The simulator also runs without the board. The screenshots document the interface. Hardware timing and regulation accuracy still require bench measurements.

---

## Two-Axis Ball-and-Plate PID Controller

**Arduino Mega 2560 · C++ · Resistive touch sensing**

I built a feedback controller that uses a touchscreen to locate a ball and two servos to tilt the plate. A key design problem was distinguishing a missing touch from a real position error.

| Prototype | Feedback animation |
| :---: | :---: |
| ![Two-Axis Ball-and-Plate PID Controller Prototype](media/prototype.jpg) | ![Two-Axis Ball-and-Plate PID Controller Feedback animation](media/feedback.gif) |

[Prototype](media/prototype.jpg) · [Feedback animation](media/feedback.gif) · [Linkage](media/mechanical-schematic.jpg) · [Error diagram](media/feedback.png)

**Implementation**  
The firmware maps raw coordinates to millimetres and updates two independently tuned PID loops every 50 ms. Invalid readings reset the stability counter. After 125 consecutive in-band updates, the controller detaches the servos and monitors for drift.

**Reading the evidence**  
The 6.25-second interval is a programmed hold condition, not a measured settling time. The photo shows the physical assembly. The animation uses illustrative positions to explain how each axis contributes to the correction.

---

## Robot Arm Tracking Under Communication Loss

**MATLAB · Simulink · Nonlinear MPC**

When a follower arm loses the next target, it still needs a reference. I compared holding the last sample, smoothing the signal and predicting the next target from recent motion.

| Still frame | Outage simulation |
| :---: | :---: |
| ![Robot Arm Tracking Under Communication Loss Still frame](media/tracking.png) | ![Robot Arm Tracking Under Communication Loss Outage simulation](media/attack-scenario.gif) |

[Outage simulation](media/attack-scenario.gif) · [Tracking simulation](media/master-slave-motion.gif) · [Still frame](media/tracking.png)

**Implementation**  
The outage study compares first- and second-order extrapolation with hold and filter strategies. A separate adaptive controller estimates gravity effects. For a two-link arm, I configured a nonlinear predictive controller with two torque inputs, a 10-step prediction horizon and a two-step control horizon.

**Reading the evidence**  
The animations come from separate tracking and outage simulations. Watch the relative motion of the two arms. The videos illustrate model behaviour and do not rank the controllers by tracking accuracy.

---

## FANUC S-420i Kinematics, Singularities & Dynamics

**MATLAB · Symbolic Math · Robotics Toolbox**

I modelled the six-axis arm to answer two questions. Where can the tool reach, and which joint configurations restrict its motion?

| Workspace | Model animation |
| :---: | :---: |
| ![FANUC S-420i Kinematics, Singularities & Dynamics Workspace](media/robot_workspace.avif) | ![FANUC S-420i Kinematics, Singularities & Dynamics Model animation](media/kinematics.gif) |

[Model animation](media/kinematics.gif) · [Workspace](media/robot_workspace.avif) · [Joint frames](media/robot_coordinate_frames.avif) · [Tool path](media/peter_corke_environment.avif) · [Still frame](media/kinematics.png)

**Implementation**  
I chained six Denavit–Hartenberg transforms, compared geometric and differential Jacobians and scanned sampled configurations for singularities. The dynamics study separates inertia, velocity-dependent terms and gravity using Lagrangian and recursive formulations.

**Reading the evidence**  
The animation uses the project geometry with an illustrative sequence of joint angles. The workspace plot shows sampled positions. Neither establishes safe motion limits. The inverse-kinematics draft remains unvalidated.

---

## Resilient Consensus for Six Networked Agents

**MATLAB · Simulink · Distributed observers**

Can six agents stay coordinated when they stop receiving neighbour updates? I examined three scenarios with the same control objective, from normal communication to interrupted links with observer-based recovery.

| Recovery | Scenario tour |
| :---: | :---: |
| ![Resilient Consensus for Six Networked Agents Recovery](media/resilient.png) | ![Resilient Consensus for Six Networked Agents Scenario tour](media/network.gif) |

[Recovery](media/resilient.png) · [Scenario tour](media/network.gif) · [Baseline](media/baseline.png) · [Interruption](media/interruption.png)

**Implementation**  
Each agent has four states and receives information over a directed graph. A distributed observer estimates missing state information. The three plots separate the effects of lost communication from the response of the resilient controller.

**Reading the evidence**  
The uncompensated run diverges numerically near iteration five. In the resilient run, the trajectories regroup and the errors decay. The vertical scales differ, so line heights cannot quantify the improvement.

Reference · [Zuo et al. (2021), Resilient Consensus of Multiagent Systems Against Denial-of-Service Attacks](https://doi.org/10.1109/TSMC.2021.3051730)

---

## Finite-Horizon LQR for Delayed Teleoperation

**MATLAB · Dynamic programming · Python verification**

I studied how to balance tracking error against control effort in a coupled four-state, two-input teleoperation model with a 100 ms delay parameter.

| State and input traces | Trajectory replay |
| :---: | :---: |
| ![Finite-Horizon LQR for Delayed Teleoperation State and input traces](media/teleoperation.png) | ![Finite-Horizon LQR for Delayed Teleoperation Trajectory replay](media/teleoperation.gif) |

[State and input traces](media/teleoperation.png) · [Trajectory replay](media/teleoperation.gif)

**Implementation**  
The reconstruction discretises the model at 1 ms and computes feedback gains backward over 100 steps. A separate batch least-squares solution checks the full input sequence. Related studies cover sinusoidal reference tracking and approximate actuator limits.

**Reading the evidence**  
In the reconstructed example, feedback lowered the quadratic cost from 151.41 to 143.04 against zero additional input. Both runs start with all four states set to one. Three missing matrix solves in the MATLAB text were reconstructed in Python. These values apply only to this model and horizon.

---

## Predictive Control During Measurement Outages

**MATLAB · Simulink · LQR · Laguerre MPC**

I examined how a controller can keep updating its commands when sensor packets disappear. The case studies cover uninterruptible power supplies, microgrid voltage regulation and coordinated robot arms.

| Microgrid | Case study tour |
| :---: | :---: |
| ![Predictive Control During Measurement Outages Microgrid](media/microgrid.png) | ![Predictive Control During Measurement Outages Case study tour](media/prediction.gif) |

[Microgrid](media/microgrid.png) · [Case study tour](media/prediction.gif) · [UPS](media/ups.png) · [Robot arms](media/manipulators.png)

**Implementation**  
The study uses an observer and an output predictor to bridge gaps between measurements. Across 11 Simulink models, I reviewed conventional LQR, state-space MPC and an MPC formulation that represents the control sequence with Laguerre functions.

**Reading the evidence**  
The study plots show how interruptions align with changes in state and error signals. Some original workspace inputs are unavailable, so the figures support a qualitative comparison only.

Reference · Zhang, Chen and Li (2021), Resilient Predictive Control for Cyber–Physical Systems Under Denial-of-Service Attacks

---


## Market Structure Monitor

**Python · MetaTrader 5 · Telegram Bot API · Groq · Streamlit**

I built a monitor that scans multiple symbols and timeframes for price moves into predefined zones. It checks pivots, trend lines, channels and support or resistance levels, then sends an annotated chart to Telegram.

After each candle closes, a language model reviews the updated setup. The trader decides whether to enter. The bot calculates position size from the risk limit and saves the chart and outcome for later review.

**Three separate examples**

The XAUUSD alert flags a possible reversal. In the US30CASH example, the model suggests waiting because the spread exceeds the risk limit. The US100CASH chart records a demo trade that reached its target.

*English reconstructions using the original charts from three separate examples.*

![XAUUSD alert](media/alert.svg)

![US30CASH review](media/review.svg)

![US100CASH result](media/outcome.svg)

---

## Engineering Documentation RAG Assistant

**Python · PyMuPDF · SQLite FTS5 · Sentence Transformers · FastAPI · Groq**

I built a search assistant for power-plant instrumentation manuals and datasheets. Engineers can narrow a question to one category or document, then open the exact PDF page behind an answer.

The indexing pipeline preserves page numbers. BM25 matches model codes and technical terms, while multilingual embeddings find related passages. A cross-encoder ranks the results before the language model answers. The assistant flags gaps when the documents provide too little evidence.

**Checking a maintenance procedure**

The example asks when to run Loop Integrity characterization. The answer links to pages 34 and 36 of the Rosemount pressure transmitter reference manual so the engineer can check the procedure.

*English reconstruction of the document search interface.*

![Loop Integrity question and page references](media/evidence.svg)

---
