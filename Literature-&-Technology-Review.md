<div align="justify">

### Abstract
 
This project is a voice based control application for unmanned aerial vehicles (UAV) that fly autonomous missions. Operator speaks to the ground control station and application sends commands to vehicles. Several commands can be given in one sentence. Operator sees the understood command on screen and approves it before the vehicles move. In this way the operator controls the UAVs without using hands and stays in charge at every step. This page reviews the literature and technologies behind both the voice command interface and the distributed autonomous swarm flight control systems.

# 1. Introduction
 
When we look at recent technologies we see that unmanned aerial vehicles (UAV) are used in many different sectors. They help us in search and rescue and agriculture and surveillance and many other tasks of our daily lives. As missions get more autonomous and several vehicles fly together at same time operator has to watch more and less time to react. Because of this the way an operator talks to the vehicles becomes as important as the vehicles themselves. Speech is one of the most natural ways of communication. Speech Recognition (SR) is the technology that turns spoken sentences into text and it has become an important topic at human drone interaction recently. Advances in deep learning such as self supervised models and large weakly supervised models have made SR more robust against noise and accents. Language models are also used between the recognizer and the autopilot to understand natural commands.
 
In our project we want to develop a voice based control application for UAVs that fly autonomous missions. Operator speaks to the ground control station (GCS) and the system converts the speech to text and matches it to supported flight commands. However most of the existing systems send a recognized command to the vehicle with little checking. Noise from wind and other external effects can alter recognized words. A wrongly recognized word may become a wrong flight command. This study proposes a voice command module that works offline, supports command batching, and enforces modal operator approval before any command reaches the vehicles. Furthermore, it integrates a distributed Model Predictive Control (DMPC) swarm layer to coordinate multi-UAV autonomous behaviors safely. All methodologies and technologies we evaluate are detailed below.

---

# 2. Voice Based Intent Recognition System

## 2.1 Literature Review

### 2.1.1 Speech Recognition (SR / STT)
Speech Recognition (SR) is the task of converting spoken audio into written text, also designated as Speech-to-Text (STT).

#### Classical Methods
Early SR systems were built from several separate parts. Hidden Markov Models (HMM) were used to match audio features (such as MFCCs) to speech sounds. A pronunciation dictionary and an n-gram language model were then used to form words and sentences. Each part had to be engineered and tuned by hand. Such systems struggle with words that are not present in their fixed phonetic dictionary.

#### End-to-End Deep Learning
Modern SR models learn directly from acoustic spectrograms to textual tokens via a single unified neural network (e.g., Connectionist Temporal Classification - CTC, Conformer, and Transformer architectures). Self-supervised models like wav2vec 2.0 first learn generalized acoustic representations from raw unlabeled audio and then require only small labeled target sets, enabling high recognition accuracy even when domain-specific labeled data is scarce.

#### Pre-trained Models: Whisper
One of the most prominent open-source general-purpose speech recognition models is Whisper (OpenAI). Trained on over 680,000 hours of multilingual, weakly supervised web audio, it exhibits high resilience against regional accents, background acoustic noise, and conversational disfluencies out of the box.

Whisper provides model sizes spanning from `tiny` to `large`. While larger checkpoints yield superior accuracy at the expense of computational latency and VRAM footprint, smaller quantized checkpoints can execute on commodity edge CPUs. Open-source ports such as `whisper.cpp` reimplement the inference runtime in pure C/C++ without GPU or Python dependencies, making it suitable for offline ground control station deployment.

*Failure Mode Awareness:* Whisper's autoregressive decoder tends to hallucinate text during prolonged audio silence or static motor noise. Consequently, raw ASR transcripts must never be dispatched directly to flight controllers without secondary deterministic validation and operator gating.

#### Fine-Tuning for UAV Command Sets
Fine-tuning adapts generic pre-trained weights to constrained aeronautical vocabularies (e.g., "takeoff", "land", "hold", "rtl"). Parameter-Efficient Fine-Tuning (PEFT) methods like Low-Rank Adaptation (LoRA) minimize fine-tuning compute requirements while reducing Word Error Rate (WER) on mission-critical keywords.

## 2.2 Technology Review
The system has two parts, a voice/intent layer and a vehicle control layer, joined by a confirmed and validated command.
| Component | Role |
| --- | --- |
| Gazebo | Physics and world simulation |
| PX4 SITL | Flight controller software running per vehicle |
| Micro XRCE-DDS Agent | Bridges PX4 uORB topics and ROS 2 (DDS) |
| ROS 2 | Middleware |
| Qwen3 1.7B | extracting actions and parameters |
| QGroundControl | Ground station; provides the GCS heartbeat PX4 expects before arming |
| Voice module | Speech-to-text, LLM intent extraction, schema mapping, operator confirmation |

**Data flow:** microphone → speech-to-text → local LLM (intent and parameters) → structured command → operator confirmation → PX4 offboard topics → Gazebo.

## 2.3 Decisions & Architecture Rationale

---

# 3. Autonomous Algorithms & Swarm UAVs System

## 3.1 Literature Review

### 3.1.1 Swarm Architecture and Topology
Swarm architecture defines how UAVs exchange telemetry and coordinate flight trajectories [1], [2]. The literature divides multi-UAV networks into centralized, leader-follower, and fully distributed configurations.

#### Centralized Systems

Early swarm implementations relied on a central coordinator, typically a Ground Control Station (GCS) or a designated master aircraft acting as an airborne hub. The central node aggregates telemetry from all agents, computes global path trajectories, and dispatches waypoints to each vehicle. While centralized computation can solve for globally optimal routes, it introduces a single point of failure (SPOF) and saturates radio channels as fleet sizes grow [2], [3]. Packet drops, RF interference, or base-station outages can disrupt coordination across the entire fleet.

<p align="center">
  <img src="images/swarm_centralized.png" alt="Swarm Centralized Architecture" width="700" />
</p>

#### Leader-Follower Systems

To reduce dependence on ground infrastructure, many designs adopt a leader-follower hierarchy [4], [5], [6]. A designated leader tracks the primary flight path, while follower aircraft regulate velocity and heading to maintain target bearings and separation offsets [7]. This setup keeps local calculations lightweight on follower drones. However, coordination remains vulnerable to leader degradation: if the leader fails or loses link, followers must either hold position or execute leader-election routines to establish a replacement.

<p align="center">
  <img src="images/swarm_leader_member.png" alt="Swarm Leader-Follower Architecture" width="700" />
</p>

#### Fully Distributed & Consensus-Based Systems

Recent research prioritizes peer-to-peer (P2P) mesh networks governed by consensus theory [2], [7]. Each aircraft computes its own trajectory using onboard sensor data and periodic state broadcasts from neighboring drones. Vehicles do not require complete fleet telemetry. When an agent disconnects or fails, neighboring nodes drop that node from their local interaction lists and continue mission execution [1], [7]. This topology eliminates single points of failure and tolerates intermittent packet loss.

<p align="center">
  <img src="images/swarm_distributed.png" alt="Swarm Distributed Architecture" width="700" />
</p>

### 3.1.2 Distributed Task Allocation

Task allocation distributes mission waypoints, search sectors, and formation slots across the fleet [1], [3]. In multi-UAV operations, this assignment partitions into spatial allocation and temporal scheduling:

1. **Spatial task allocation (slot and target assignment):** Assigns specific vehicles to spatial coordinates. During formation transitions or area surveillance, vehicles select target slots that minimize overall transit distance and prevent intersecting flight paths.

<p align="center">
  <img src="images/swarm_slot_allocation.png" alt="Swarm Spatial Slot Allocation" width="700" />
</p>

2. **Temporal task allocation (timing and synchronization):** Synchronizes collective flight actions across the swarm. Because network transmissions exhibit variable latency, drones cannot initiate maneuvers immediately upon packet arrival without losing synchronization. Instead, temporal coordination introduces an execution barrier ($T_{sync} = T_{broadcast} + \Delta T$). Drones synchronize system clocks and execute simultaneous climbs or transitions at $T_{sync}$.

<p align="center">
  <img src="images/swarm_timing_allocation.png" alt="Swarm Temporal Takeoff Synchronization" width="700" />
</p>

#### The Hungarian Algorithm (Centralized Benchmark)

Centralized systems often model task assignment as bipartite matching, solved via the Hungarian algorithm [2]. The algorithm produces a one-to-one assignment that minimizes total flight distance or energy consumption. However, it requires a complete global cost matrix on a single node. Transmitting all drone states to a central computer introduces telemetry latency and retains a single point of failure [2], [8].

#### Gossip-Based Auctioning and Slot Matching

Market-based auction algorithms allow UAVs to bid locally on tasks or formation coordinates based on remaining battery life and proximity [1]. Drones compute individual travel costs to available slots and broadcast bids over gossip protocols. While auction methods converge rapidly with minimal computational overhead, transmission delays can generate conflicting allocations that require consensus resolution [3].

#### Consensus-Based Bundle Algorithm (CBBA)

For missions involving complex multi-task assignments, the Consensus-Based Bundle Algorithm (CBBA) provides a decentralized allocation mechanism [1], [2]. CBBA iterates between two phases: an auction phase where each drone builds a local bundle of tasks ordered by score improvement, and a consensus phase where agents exchange bid lists with immediate neighbors to resolve assignment conflicts deterministically. This approach avoids duplicate assignments even over lossy or dynamic communication topologies.

### 3.1.3 Swarm Formation Control

Formation control regulates relative spatial geometries among multirotor UAVs during transit and hovering. Multi-UAV formation strategies broadly fall into three paradigms based on constraint formulations [1], [2]: rigid virtual structures, graph-based distributed networks, and loose cohesive swarming.

#### Virtual Structure Approaches

The virtual structure method treats the swarm as a single rigid body traversing three-dimensional space [9], [10]. Drones track designated coordinates on this virtual frame as though physically coupled. Li and Liu [9] developed synchronized position controllers for virtual structure formations, minimizing cross-coupling errors between aircraft. Wen et al. [10] used rotating reference frames attached to a moving virtual leader to maintain asymptotic stability during complex 3D maneuvers. Tracking points tied directly to a rigid frame ensures high geometric fidelity. The main limitation is rigidity: if one vehicle encounters a local obstacle or severe gust, the entire virtual geometry must translate, rotate, or re-scale, increasing control effort in confined spaces.

<p align="center">
  <img src="images/swarm_virtual_formation.png" alt="Swarm Virtual Structure Formation" width="700" />
</p>

#### Graph-Based Approaches

Graph-based methods replace global rigid frames with an interaction graph where nodes represent UAVs and edges represent communication or sensing links. These methods divide into structural formulations and dynamic consensus protocols:

<p align="center">
  <img src="images/swarm_graph_formation.png" alt="Swarm Graph-Based Formation" width="700" />
</p>

##### Structural and Constraint-Based Graphs

Structural graph formulations treat network topology as a set of static distance constraints, avoiding iterative consensus cycles. In persistent formation control, the interaction topology is framed as a minimally weighted persistent graph [11], [12]. Each drone enforces edge weights as fixed inter-vehicle distances directly inside its local controller or Model Predictive Control (MPC) constraints. Solving these spatial constraints locally without multi-round consensus messages prevents network convergence delays and chattering on lossy links.

##### Consensus-Based Dynamic Graphs

Consensus-based graph methods coordinate vehicles dynamically by exchanging position, velocity, and formation offsets over active communication links [5], [7], [13], [14]. Each vehicle runs a distributed feedback law that continuously reduces tracking errors relative to its neighbors.

Liu et al. [13] demonstrated that consensus protocols over fixed graphs guarantee stability and velocity convergence during formation changes. When packet drops or range limits cause time-varying topologies, Dong et al. [7], [14] proved that formation tracking remains stable as long as the communication graph stays connected over time. Han et al. [5] showed that directed containment graphs keep follower drones within the safe boundary spanned by moving leaders. Consensus allows individual drones to deform around obstacles and recover spacing without a central computer, though it requires enough bandwidth to converge within control loop deadlines.

#### Loose Formation Approaches

For operations where exact geometric slots are unnecessary (such as open-field transit, wide-area search, or loitering), swarms use loose formation control [6], [12]. Decentralized cohesive controllers keep inter-vehicle distances within a safe minimum and maximum range instead of fixed coordinate offsets. Bayezit and Fidan [12] implemented cohesive controllers using smooth switching functions and virtual target tracking, preserving group cohesion without constant high-frequency corrections. Hafez et al. [6] integrated Reynolds flocking rules (separation, cohesion, and alignment) into a predictive control framework, allowing multirotor swarms to deform around obstacles like a fluid. Loose formations lower actuator wear, save battery, and avoid slot-reassignment overhead when turbulence or obstacles disrupt the swarm.

<p align="center">
  <img src="images/swarm_loose_formation.png" alt="Swarm Loose Cohesive Formation" width="700" />
</p>

### 3.1.4 Swarm Movement Controller Architectures

Trajectory tracking for multirotor swarms generally relies on three control strategies [15]:

#### Classical Cascaded Linear Tracking (PID and LQR)

Cascaded PID and LQR architectures decouple translational tracking from attitude dynamics [15]. Although computationally light, they depend on near-hover assumptions and struggle with aerodynamic drag and inter-axis coupling during fast maneuvers. Because linear controllers do not enforce hard state and actuation boundaries, rapid setpoint changes risk actuator saturation and trajectory overshoots in close formations.

#### Nonlinear and Robust Controllers (SMC and Backstepping)

Nonlinear schemes such as Sliding Mode Control (SMC) and backstepping directly account for 6-DOF airframe dynamics and reject wind disturbances [15], [16]. These approaches are reactive, can cause high-frequency actuator chattering, and provide no built-in way to enforce velocity, acceleration, or separation limits over a future horizon.

#### Distributed Model Predictive Control (DMPC)

Distributed Model Predictive Control (DMPC) solves a constrained quadratic optimization problem over a receding horizon locally on each vehicle, avoiding central processing bottlenecks [6], [17]:

```math
\min_{\mathbf{u}_i} \sum_{k=0}^{N_p} \left( \|\mathbf{x}_i(k) - \mathbf{x}_{ref,i}(k)\|_{\mathbf{Q}}^2 + \|\mathbf{u}_i(k)\|_{\mathbf{R}}^2 \right) \quad \text{s.t.} \quad \mathbf{x}_{min} \le \mathbf{x}_i \le \mathbf{x}_{max}, \quad \mathbf{u}_{min} \le \mathbf{u}_i \le \mathbf{u}_{max}
```

By modeling physical airframe tilt lag as a first-order acceleration filter in the state model, DMPC accounts for motor and attitude inertia directly during prediction. This prevents overshoots and maintains safe separation between vehicles [15], [16].


## 3.2 Technology Review & Architecture Rationale

| Component | Evaluated Alternatives | Selected Technology | Rationale |
| :--- | :--- | :--- | :--- |
| Autopilot Firmware | ArduPilot, Betaflight | PX4 (Offboard Mode) | Connects directly to ROS 2 via uXRCE-DDS and accepts high-rate velocity and acceleration commands. |
| Swarm Topology | Centralized GCS, Strict Leader-Follower, Leaderless Mesh | P2P Mesh + Dynamic Leader Election | No single point of failure. Each drone plans locally, while an elected leader handles joystick inputs and mode sync. |
| Takeoff Sync | Immediate Launch, Master-Polled Launch | Shared Future Timestamp | Drones sync clocks via DDS and climb at the same timestamp with horizontal movement locked. |
| Swarm Controller | PID/LQR, Sliding Mode (SMC), Full NMPC | Linear DMPC with 1st-Order Lag | Enforces speed, acceleration, and distance limits at low CPU cost while accounting for drone tilt delay. |
| QP Solver | IPOPT, CasADi, qpOASES | OSQP + Eigen3 | Fast C++ solver with warm-start support; easily meets real-time ROS 2 control loop rates. |
| Mode Switching | Separate Controller per Mode, Virtual Rigid Frame | Parametric Cost Weights | Switches between Hold, Formation, Cohesion, and Joystick modes at runtime just by changing cost weights. |
| Middleware | Raw UDP, MAVLink Routing | ROS 2 (DDS) + uXRCE-DDS | Automatic peer discovery and fast local pub/sub; keeps QGC ground traffic separate from real-time flight control. |
| Collision Avoidance | Potential Fields (APF), Velocity Obstacles, Intent Prediction | Gossip Trajectory Sharing | Drones share planned future steps over ROS 2 topics and treat neighbor paths as moving obstacles, avoiding local minima. |
| Task Allocation | Centralized Hungarian, Basic Auctions | CBBA (Phase 2) | Assigns multi-drone tasks and search areas over lossy networks without conflicting bids or a central computer. |
| Simulation | AirSim, Isaac Sim, Webots | Gazebo + PX4 SITL | Native ROS 2 and PX4 support; headless mode simulates multiple drones on one PC without heavy GPU load. |

---

# 4. References

[1] Y. Zhou, B. Rao, and W. Wang, "UAV swarm intelligence: Recent advances and future trends," *IEEE Access*, vol. 8, pp. 183856–183878, 2020, doi: 10.1109/ACCESS.2020.3028865.

[2] Y. Alqudsi and M. Makaraci, "UAV swarms: research, challenges, and future directions," *Journal of Engineering and Applied Science*, vol. 72, no. 1, Art. no. 12, 2025, doi: 10.1186/s44147-025-00582-3.

[3] R. W. Beard and T. W. McLain, "Multiple UAV cooperative search under collision avoidance and limited range communication constraints," in *Proc. 42nd IEEE Int. Conf. Decision and Control (CDC)*, Maui, HI, USA, Dec. 2003, vol. 1, pp. 25–30, doi: 10.1109/CDC.2003.1272530.

[4] K. Choutri, M. Lagha, L. Dala, and M. Lipatov, "Quadrotors UAVs swarming control under leader-followers formation," in *Proc. 22nd Int. Conf. System Theory, Control and Computing (ICSTCC)*, Sinaia, Romania, Oct. 2018, pp. 794–799, doi: 10.1109/ICSTCC.2018.8540702.

[5] T. Han, M. Chi, Z.-H. Guan, B. Hu, J.-W. Xiao, and Y. Huang, "Distributed three-dimensional formation containment control of multiple unmanned aerial vehicle systems," *Asian Journal of Control*, vol. 19, no. 3, pp. 1103–1113, May 2017, doi: 10.1002/asjc.1445.

[6] A. T. Hafez, S. N. Givigi, and S. Yousefi, "Unmanned aerial vehicles formation using learning based model predictive control," *Asian Journal of Control*, vol. 20, no. 3, pp. 1014–1026, May 2018, doi: 10.1002/asjc.1774.

[7] X. Dong, Y. Zhou, Z. Ren, and Y. Zhong, "Time-varying formation control for unmanned aerial vehicles with switching interaction topologies," *Control Engineering Practice*, vol. 46, pp. 26–36, Jan. 2016, doi: 10.1016/j.conengprac.2015.10.002.

[8] Z. Zhou, J. Feng, B. Gu, B. Ai, S. Mumtaz, J. Rodriguez, and M. Guizani, "When mobile crowd sensing meets UAV: Energy-efficient task assignment and route planning," *IEEE Transactions on Communications*, vol. 66, no. 11, pp. 5526–5538, Nov. 2018, doi: 10.1109/TCOMM.2018.2857461.

[9] N. H. M. Li and H. H. T. Liu, "Formation UAV flight control using virtual structure and motion synchronization," in *Proc. American Control Conf. (ACC)*, Seattle, WA, USA, Jun. 2008, pp. 1782–1787, doi: 10.1109/ACC.2008.4586750.

[10] J. Wen, G. Zhao, S. Huang, and C. Zhao, "UAV three-dimensional formation keeping controller design," in *Proc. Chinese Automation Congress (CAC)*, Hangzhou, China, Nov. 2019, pp. 4603–4608, doi: 10.1109/CAC48633.2019.8996921.

[11] D. Yu and C. L. P. Chen, "Distributed generation and control of persistent formation for multi-agent systems," in *Proc. 4th Int. Conf. Information, Cybernetics and Computational Social Systems (ICCSS)*, Dalian, China, Jul. 2017, pp. 142–147, doi: 10.1109/ICCSS.2017.8091401.

[12] İ. Bayezit and B. Fidan, "Distributed cohesive motion control of flight vehicle formations," *IEEE Transactions on Industrial Electronics*, vol. 60, no. 12, pp. 5763–5772, Dec. 2013, doi: 10.1109/TIE.2012.2235391.

[13] L. Liu, X. Liang, C. Zhu, and L. He, "Distributed cooperative control for UAV swarm formation reconfiguration based on consensus theory," in *Proc. 2nd Int. Conf. Robotics and Automation Engineering (ICRAE)*, Shanghai, China, Dec. 2017, pp. 294–298, doi: 10.1109/ICRAE.2017.8291398.

[14] X. Dong, Y. Zhou, Z. Ren, and Y. Zhong, "Time-varying formation tracking for second-order multi-agent systems subjected to switching topologies with application to quadrotor formation flying," *IEEE Transactions on Industrial Electronics*, vol. 64, no. 6, pp. 5014–5024, Jun. 2017, doi: 10.1109/TIE.2016.2627019.

[15] H. Mo and G. Farid, "Nonlinear and adaptive intelligent control techniques for quadrotor UAV – A survey," *Asian Journal of Control*, vol. 21, no. 2, pp. 989–1008, Mar. 2019, doi: 10.1002/asjc.1758.

[16] S. Islam, P. X. Liu, and A. El Saddik, "Robust control of four-rotor unmanned aerial vehicle with disturbance uncertainty," *IEEE Transactions on Industrial Electronics*, vol. 62, no. 3, pp. 1563–1571, Mar. 2015, doi: 10.1109/TIE.2014.2365151.

[17] Y. Liu, J. M. Montenbruck, D. Zelazo, M. Odelga, S. Rajappa, H. H. Bülthoff, F. Allgöwer, and A. Zell, "A distributed control approach to formation balancing and maneuvering of multiple multirotor UAVs," *IEEE Transactions on Robotics*, vol. 34, no. 4, pp. 870–882, Aug. 2018, doi: 10.1109/TRO.2018.2853706.

[18] Y. Fu, Y. Zhang, and X. Yu, "An advanced sense and collision avoidance strategy for unmanned aerial vehicles in landing phase," *IEEE Aerospace and Electronic Systems Magazine*, vol. 31, no. 9, pp. 40–52, Sep. 2016, doi: 10.1109/MAES.2016.150166.

[19] J. Wang and M. Xin, "Integrated optimal formation control of multiple unmanned aerial vehicles," *IEEE Transactions on Control Systems Technology*, vol. 21, no. 5, pp. 1731–1744, Sep. 2013, doi: 10.1109/TCST.2012.2218815.

[20] G.-C. Luo, J.-Q. Yu, Y.-S. Mei, and S.-Y. Zhang, "UAV path planning in mixed-obstacle environment via artificial potential field method improved by additional control force," *Asian Journal of Control*, vol. 17, no. 5, pp. 1600–1610, Sep. 2015, doi: 10.1002/asjc.960.

[21] J. Zhang, J. Yan, and P. Zhang, "Fixed-wing UAV formation control design with collision avoidance based on an improved artificial potential field," *IEEE Access*, vol. 6, pp. 78342–78351, 2018, doi: 10.1109/ACCESS.2018.2885003.

[22] S.-C. Han, H. Bang, and C.-S. Yoo, "Proportional navigation-based collision avoidance for UAVs," *International Journal of Control, Automation, and Systems*, vol. 7, no. 4, pp. 553–565, Aug. 2009, doi: 10.1007/s12555-009-0407-1.

[23] Y. Lin and S. Saripalli, "Sampling-based path planning for UAV collision avoidance," *IEEE Transactions on Intelligent Transportation Systems*, vol. 18, no. 11, pp. 3179–3192, Nov. 2017, doi: 10.1109/TITS.2017.2673778.

</div>