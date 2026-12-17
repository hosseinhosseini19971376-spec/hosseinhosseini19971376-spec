# Project gallery

[Back to profile](https://github.com/hosseinhosseini19971376-spec)

<a name="tracking"></a>

## Robot tracking during a dropout

**Leader–follower simulation** · MATLAB · Simulink

What happens when a follower robot stops receiving updates? Compare the tracking animation with a simulated outage, then explore gravity compensation and nonlinear predictive control.

| Tracking | Communication outage |
| :---: | :---: |
| ![Tracking](media/master-slave-motion.gif) | ![Communication outage](media/attack-scenario.gif) |

*The animations illustrate simulated motion. Physical tracking accuracy has not been measured.*

---

<a name="balance"></a>

## Balancing a ball on a plate

**Physical prototype** · Arduino Mega · C++ · PID

A resistive touchscreen measures the ball’s position. Two PID loops translate the horizontal and vertical errors into servo commands that tilt the plate about its central pivot.

| Prototype | Servo linkage |
| :---: | :---: |
| ![Prototype](media/prototype.jpg) | ![Servo linkage](media/mechanical-schematic.jpg) |

*The photographs document the mechanism. Servo travel and touchscreen coordinates require calibration.*

---

<a name="fanuc"></a>

## FANUC S-420i workspace

**Kinematic model** · MATLAB · Robotics Toolbox

Explore how six joint angles determine tool position. The model samples reachable poses and uses the Jacobian to study singularities. The inverse kinematics draft is unvalidated and unsuitable for robot motion.

| Workspace | Tool path | Joint frames |
| :---: | :---: | :---: |
| ![Workspace](media/robot_workspace.avif) | ![Tool path](media/peter_corke_environment.avif) | ![Joint frames](media/robot_coordinate_frames.avif) |

*The plots show sampled positions and a simulated path. They do not establish safe hardware trajectories.*

---

<a name="consensus"></a>

## Consensus with interrupted links

**Multi-agent simulation** · MATLAB · Simulink

Compare the state and error traces across three cases. Start with normal communication, interrupt the links, then inspect the response with a resilient observer.

| Baseline | Interruption | Resilient observer |
| :---: | :---: | :---: |
| ![Baseline](media/baseline.png) | ![Interruption](media/interruption.png) | ![Resilient observer](media/resilient.png) |

*The plots cover specific network conditions. They do not guarantee stability for every outage pattern.*

---

<a name="process"></a>

## Deaerator pressure and level

**Process simulation and hardware-in-the-loop design** · Python · STM32 · Embedded C

A change in steam demand affects both pressure and water level. A Python simulator models the vessel and exchanges measurements and valve commands with an STM32 over a serial link.

*The simulator can run independently. The controller design has no independently verified hardware benchmark.*

---

<a name="delay"></a>

## Teleoperation with a delay

**Optimal control studies** · MATLAB · Simulink

How does a controller plan a sequence of movements when commands arrive late? These examples connect dynamic programming and Riccati recursion to finite-horizon regulation and trajectory tracking.

*These numerical examples do not include measured data from a teleoperation platform.*

---

<a name="prediction"></a>

## Prediction with missing measurements

**Predictive control studies** · MATLAB · Simulink

An output predictor estimates what a controller can no longer measure. The models compare LQR, state-space MPC and Laguerre-based MPC for individual systems and coordinated agents.

*A fair comparison requires matched initial states, outage schedules and cost functions.*
