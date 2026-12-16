# System Architecture

## System Level

<p align="center">
  <img src="images/system_architecture_system_level.png" alt="System Level Image" width="700" />
</p>

## Container Level

<p align="center">
  <img src="images/system_architecture_container_level.png" alt="Container Level Image" width="700" />
</p>

## Component Level

<p align="center">
  <img src="images/system_architecture_level_3.png" alt="Component Level Image" width="900" />
</p>

## Voice Manager

<p align="center">
  <img src="images/system_architecture_voice_manager.png" alt="Voice Manager Image" width="900" />
</p>

## Swarm Controller

<p align="center">
  <img src="images/system_architecture_swarm_manager.png" alt="Swarm Controller Image" width="900" />

</p>

# Design Decisions

## Core Architecture

### Ground-Side Voice Processing & Intermediate Intent Layer
#### What Is?
We run speech recognition and language understanding on the Ground Control Station. Spoken instructions are turned into a structured mission intent first, and only then translated into flight commands.

#### Potential Alternatives
- Running speech processing onboard the UAV adds compute, weight, and power overhead to the aircraft.
- Mapping speech straight to flight commands leaves no validation layer between a speech error and the autopilot.

### Local-Only Offline Execution
#### What Is?
Audio processing, speech recognition, intent parsing, swarm coordination, and flight management all run locally without internet access or cloud APIs. We avoid runtime coupling to external services and providers.

#### Potential Alternatives
- Cloud speech and language APIs require a live internet connection, introduce variable network latency, and expose operational audio and data to third parties.

## Safety & Command Execution

### Operator Confirmation
#### What Is?
Every matched voice command requires operator approval before execution.

#### Potential Alternatives
- Executing commands straight after parsing risks unsafe maneuvers when speech is misheard or misparsed.
- Using a voice-only confirmation loop relies on another error-prone speech step to approve safety-critical actions.

### Pre-Condition Checks and Completion Gates
#### What Is?
The system checks vehicle state right before each step in a sequence executes. Every command has to receive autopilot acceptance within the check timeout and complete its physical maneuver before the next step starts. If any step fails, the rest of the sequence aborts.

#### Potential Alternatives
- Validating the whole sequence upfront falsely rejects valid dependent steps, such as arming before takeoff.
- Sending steps without waiting for completion risks overlapping maneuvers when the next command arrives mid-action.

### Fail-Closed Command Acknowledgement
#### What Is?
Only a final acceptance result from the autopilot counts as an acknowledgement. Any intermediate or non-final result is treated as a failure, so the system never treats a command as accepted when it could still fail afterward.

#### Potential Alternatives
- Counting intermediate progress responses as success is unsafe if the autopilot later rejects or aborts the maneuver.
- Building multi-stage acknowledgement tracking upfront adds complexity before any supported command needs it.

## Audio, Speech & Intent Pipeline

### Batch Push-to-Talk, Background Processing & Unified Audio Format
#### What Is?
While the operator holds Push-to-Talk (disabled when no vehicle is connected), audio is buffered and converted at capture to mono 16 kHz format. Once the button is released, recognition and parsing run on a background thread so the interface stays responsive and models get the full utterance.

#### Potential Alternatives
- Streaming partial transcripts adds state complexity and can trigger unstable matches mid-sentence.
- Running inference on the main UI thread freezes telemetry and video feeds.
- Converting audio inside each speech backend duplicates resampling work across modules.

### Pluggable Local Speech Recognition & Voice Activity Detection
#### What Is?
Speech recognition sits behind a swappable local backend that discovers installed models automatically, lets operators select any supported STT model from Voice Command Settings while resolving the compatible engine automatically, pre-loads the active model on Push-to-Talk press, and unloads it after an idle timeout. Audio goes through optional normalization and voice activity detection first, and offline bilingual benchmarks quantify trade-offs across all implemented engines to recommend default profiles.

#### Potential Alternatives
- Hardcoding one speech engine and model means changing code whenever a model is upgraded or swapped.
- Keeping models loaded in memory at all times wastes RAM while voice control is idle.
- Relying on a simple volume threshold clips the start of words and produces hallucinations during silence.

### Modular, Neuro-Symbolic Local Intent Parsing
#### What Is?
Intent parsing uses the same model-driven selection architecture as speech recognition: `NluModelResolver` and `NluModelManager` discover local NLU models (`GLiNER2/ONNX`, `Seq2Seq/CTranslate2`, `SLM/llama.cpp`) alongside the built-in deterministic baseline, and operators switch active models directly from Voice Command Settings while `IntentParserFactory` resolves the matching C++ engine at runtime. Offline bilingual benchmarks evaluate all implemented backends and tiered cascades to guide recommended default profiles, while a deterministic state-aware layer (`GoalExpander`) expands high-level goals into ordered flight steps so neural models cannot hallucinate invalid sequences.

#### Potential Alternatives
- Extending regex or rule lists breaks down with natural phrasing, combined parameters, and transcription errors.
- Cloud language models violate the offline requirement.
- Letting a neural model plan multi-step flight actions directly makes sequences unpredictable.

## Build & Resource Management

### Modular Shared Machine Learning Runtimes
#### What Is?
Speech and language backends share native runtime integrations controlled by opt-in build flags. Execution defaults to CPU, with optional GPU acceleration that falls back to CPU if unavailable. Standard builds stay fast and avoid linker conflicts.

#### Potential Alternatives
- Integrating runtimes separately per subsystem duplicates dependencies, bloats the binary, and creates build conflicts.
- Enabling machine learning dependencies unconditionally slows down builds when voice control is not needed.

## Flight Control & Swarm

### Offboard Velocity & Acceleration Control
#### What Is?
Autonomous trajectories and swarm maneuvers stream continuous 3D velocity targets with acceleration feed-forward to the autopilot's offboard mode. That allows smooth path updates and collision avoidance in real time while the autopilot handles inner-loop attitude stabilization.

#### Potential Alternatives
- Uploading discrete waypoints is too slow and rigid for dynamic swarm coordination and obstacle avoidance.
- Commanding attitude or rate directly forces high-level planners to redo low-level flight stabilization.

### Leaderless Peer-to-Peer Distributed Swarm Control
#### What Is?
Each UAV runs its own onboard predictive controller that accounts for quadrotor actuator lag and adjusts its objective to the active swarm mode. Drones share predicted trajectories directly over a leaderless gossip network and treat neighbors' trajectories as collision constraints.

#### Potential Alternatives
- A centralized ground coordinator creates a single point of failure and scales poorly as the swarm grows.
- A leader-follower layout depends on one drone staying online and needs leader re-election when it fails.
- Avoiding collisions reactively without sharing planned paths takes more local compute and leaves less time to evade.

### Custom Swarm Telemetry Protocol & Onboard Bridge
#### What Is?
The Ground Control Station manages and monitors the swarm only through custom extensions to its standard flight telemetry protocol. Each UAV runs a lightweight onboard bridge to the local swarm network, so any connected drone can accept commands without adding robotics middleware to the ground station.

#### Potential Alternatives
- Embedding swarm middleware in the ground station complicates builds and ties the UI to onboard robotics frameworks.
- Putting a single protocol bridge on the ground creates a single point of failure for swarm control.
- Running a heavy general-purpose bridge onboard duplicates existing links between the autopilot and onboard computer.
