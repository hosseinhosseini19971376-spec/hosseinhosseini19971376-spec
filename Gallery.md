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

**Python · MetaTrader 5 · Telegram Bot API · LLM agent · Streamlit**

I built a system that watches multiple instruments and timeframes in MetaTrader 5. Once price reaches a zone defined by my strategy, an LLM agent gives the trader a second opinion after each candle closes. The trader retains control of every entry.

### How the system identifies a setup

The scanner locates pivots, builds trend lines and channels, and checks where they overlap with support or resistance. When price enters a qualifying zone, the Telegram bot sends a marked-up chart with the instrument, timeframe, price range and potential direction. It then tracks the setup candle by candle while the trader waits for confirmation.

### What the LLM agent evaluates

With the optional review enabled, the bot sends the updated setup to the agent after each candle closes. The agent weighs the latest price action, confirmation signal and spread against the risk limit. It explains whether the evidence supports entry or favors waiting. This gives the trader a chance to reconsider the original alert as conditions change.

### Who controls execution

Only the strategy rules can flag a setup. The agent has no authority to open a trade. The trader can wait, stop monitoring or manually choose a direction for a demo order. The bot calculates position size from the risk limit and records the entry, stop loss, targets, exit and final chart for review.

### Why the agent suggested waiting

In the US30CASH example, the spread exceeded the risk limit and the latest candle had yet to confirm a reversal. The agent cited both reasons for waiting. The XAUUSD alert and the closed US100CASH demo trade illustrate separate setups.

*English reconstructions using the original charts from three separate examples.*

![XAUUSD alert](media/alert.svg)

![US30CASH review](media/review.svg)

![US100CASH result](media/outcome.svg)

---

## Engineering Documentation RAG Assistant

**Python · PyMuPDF · SQLite FTS5 · BM25 · FastAPI · LLM agent**

I built a retrieval-augmented generation (RAG) assistant for power-plant instrumentation manuals and datasheets. An LLM agent answers technical questions using retrieved passages and links each answer to the source document and PDF page.

### From equipment manuals to searchable passages

A single character in a model code can change which specification applies. The ingestion pipeline extracts text with PyMuPDF, splits it into passages and preserves the document name and page number. Engineers can narrow a search to one equipment category or a specific manual before asking a question.

### How the system ranks evidence

BM25 keyword search finds exact identifiers and technical terms. Multilingual vector search finds passages that describe the same concept in different words or languages. A cross-encoder then evaluates each candidate alongside the question and ranks the strongest matches first.

### How the LLM agent answers

The agent uses the top-ranked passages to explain the relevant specification or procedure. Page-level citations let the engineer inspect the original wording, tables and operating conditions. When the retrieved documents give too little support for a conclusion, the assistant flags the gap and explains the limits of the available evidence.

### A question an engineer can verify

“When should I run Loop Integrity characterization?” The example answer identifies initial installation and power-up, along with major changes to the loop’s electrical properties. It cites pages 34 and 36 of the Rosemount pressure transmitter reference manual. The interface shows 818 indexed pages across 23 documents.

*English reconstruction of the document search interface.*

![Loop Integrity question and page references](media/evidence.svg)

---

## MT5 Multi-Agent Trading Assistant

**Python 3.12 · MetaTrader 5 · pandas · Pydantic · SQLite · pytest**

I built a Python assistant that ranks instruments locally before asking a team of LLM agents to evaluate the strongest candidates. Each cycle records which symbols passed screening, which agent responses counted and why the system allowed or blocked a demo order.

*Concept illustration and workflow diagrams. The application runs through the terminal and writes JSON reports.*

![Concept illustration of three analysis roles connected to a shared execution safeguard](media/mt5-concept.svg)

### Screening before the first LLM call

The assistant collects candles from MetaTrader 5 across four timeframes (M5, M15, H1 and H4). It builds a market profile for each symbol and filters out stale data, excessive spreads and incomplete timeframe coverage. A local ranking step limits the number of external requests. In the example configuration, up to three candidates reach the agents per cycle.

### How the agents reach a decision

I separated market context, momentum analysis and response validation into distinct roles. Only successful, valid responses count toward the combined decision. If an agent fails or returns a fallback response, the system records NO_TRADE and excludes that response from the vote. The report captures agent health, response times and errors so I can trace a missing vote.

![Market data screening, ranking, agent voting and cycle reporting](media/mt5-cycle.svg)

### From a proposed trade to a demo order

The risk module calculates position size, entry, stop loss and target. It checks per-trade risk, total exposure, trade limits and existing positions in the same symbol. The executor verifies market conditions, volume and order parameters before calling MT5’s order_check. A failed check can block submission and leave a reason in the report.

### What happens in PAPER mode

The assistant starts with order submission disabled. I can run a single cycle or monitor continuously and inspect each symbol in the terminal or cycle_summary.json. Demo orders require an explicit mode change, separate trading permission and a verified demo account. The execution path blocks real accounts.

![Permission, account, exposure and order checks for demo execution](media/mt5-controls.svg)

---

## XAU/USD Pattern Matching & Price Projections

**Python · NumPy · pandas · Numba · Matplotlib**

After a sharp drop in gold, what happened on earlier occasions when the price moved in a similar way? I built a Python tool that searches historical gold prices, then plots the paths that followed the closest matches.

### Finding similar moves

I compare closing prices and volume over five window lengths. Normalising each window lets me compare moves at different price levels. Dynamic time warping aligns moves that unfolded at different speeds. The ranking also rewards historical periods that appear across several window lengths.

### Reading the chart

The black line shows the latest prices. At the dotted boundary, I shift each historical continuation to the last observed price. The dashed lines show those alternatives and the blue line shows their weighted average. The one-minute version looks ahead 40 bars. The 15-minute version looks ahead 20 bars, or five hours.

![One-minute gold prices after a sharp drop, with five historical paths and their weighted average over a 40-bar window](media/xauusd-40.png)

![Gold price projections using an 80-bar window](media/xauusd-80.png)

### Testing the decision rules

The tool scores both directions and checks the potential reward against the risk. A separate notebook replays historical candles and tracks simulated exits at a target or stop. The charts show possible paths. Measuring accuracy requires comparing them with what actually happened next.

### Why 61% still gave a neutral signal

In the 40-bar example, paths ending above the last price carried 61% of the total weight. One path fell far enough to pull the blue average below the starting price. The buy score reached only 1.84 against a threshold of 2.69, so the tool stayed neutral. The 61% describes the selected paths, not a measured success rate.

---

## Reinforcement Learning for XAU/USD Trading

**Python · PyTorch · MetaTrader 5 · NumPy · pandas**

When gold reverses direction, should the agent take the trade or wait? I built a simulator that replays one-minute XAU/USD candles and lets a reinforcement learning agent choose when to enter and how far to set its profit target.

### Seven possible actions

The agent can wait, buy or sell. For each direction it can aim for one, two or three times the distance to the stop. The simulator allows a buy only when ZigZag confirms a swing low and a sell only when it confirms a swing high.

### How the agent learns

I trained a dueling Double DQN on the first 80% of the candles from MetaTrader 5 and reserved the last 20% for evaluation. The network combines recent candles, technical indicators and swing points with the account balance and position. During evaluation, it waits unless a trade scores at least 0.1 above waiting.

### Reading the balance curve

At episode 9,100, the simulated balance started at $100 and ended near $670 after roughly 950 trades. The final stretch includes a fall from about $650 to $515 before a recovery. This single simulation assumes zero spread and commission. Live performance remains untested.

![Simulated XAU/USD balance by trade count at episode 9,100, showing a late drawdown and recovery](media/rl-eval-9100.png)

---

## Filtering XAU/USD Reversals with Ensemble Learning

**Python · scikit-learn · Optuna · XGBoost · LightGBM**

After a reversal in gold prices, can a model identify which trades will reach their target before hitting their stop? I combined five classifiers to filter potential entries on five-minute XAU/USD candles.

### Defining a successful trade

I used a ZigZag indicator that adjusts to volatility to identify swing highs and lows. Once a swing is confirmed, I place the simulated stop at the swing price and set the target twice as far from entry. I then follow subsequent candles to see which level the price hits first.

### Combining five models

I trained on the first 59,056 examples and evaluated 14,764 later ones. I used Optuna to tune the models and five chronological validation folds to measure precision. Models with higher validation precision received more weight when I averaged the probabilities from logistic regression, random forest, gradient boosting, XGBoost and LightGBM.

### Why the balance rose with a 37% win rate

Of the 2,351 trades the model selected, 871 reached the target and 1,480 hit the stop. With targets twice the stop distance, gross gains outweighed gross losses by a factor of 1.11. The simulated balance rose from $100 to $3,567.98, with a maximum drawdown of 36.32%. I chose the entry threshold on the same period used to plot this curve, so an independent evaluation still requires fresh data.

![Simulated balance across 2,351 gold trades, peaking near $4,900 before falling back to about $3,568](media/xauusd-ensemble-balance.png)

---
