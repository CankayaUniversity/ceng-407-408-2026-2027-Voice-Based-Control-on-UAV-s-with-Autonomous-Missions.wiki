# 1. Business Requirements
## Background and opportunity
UAV operators have many workloads, such as monitoring vehicle status, interpreting maps and telemetry, and issuing various commands from Ground Control Station (GCS).
Voice control offers a new way of issuing commands that lightens the workload.
The project also investigates how multiple UAVs can coordinate autonomous missions that may be impractical for a single vehicle.

## Business objectives and success criteria

| Objective | Proposed evidence of success |
|-----------|------------------------------|
| Make UAV commands easier to issue without removing control from the operators | An operator can speak the supported Turkish and English commands, review their interpreted version, and approve or reject them in QGC with end-to-end interpretation latency within interactive limits. |
| Set up a safe, tested voice control baseline | 0% of voice commands are dispatched without explicit operator confirmation; 100% of defined unit, integration, and end-to-end PX4 SITL tests pass, including failure cases. |
| Operate without external services | The demonstration runs with speech processing and flight-control functions on local hardware and no active internet connection. |
| Provide a foundation for autonomous multi-UAV missions | Later releases demonstrate coordinated behavior in simulation against agreed safety and performance criteria. |

## Business risks

Plethora of things such as: misheard commands, noisy audio, or incorrect interpretation can lead to unintended maneuvers.
Local speech models may strain GCS hardware on low-end computers.
Multi-UAV coordination adds communication and collision risks.

The product therefore requires explicit command confirmation, vehicle-state checks, visible feedback, simulation-based verification, and defined fail-safe behavior before capabilities are considered ready for use.

# 2. Vision of the Solution
## Vision statement
This project aims to add an offline voice-control interface to QGroundControl (QGC) so operators can issue commands in Turkish or English while continuing to monitor flight information.
The solution aims to reduce the effort required to interact with the ground control station without removing the operator's authority over the vehicle.

The system will interpret spoken instructions and show the resulting command or command sequence for operator approval before dispatch.
Vehicle-state checks and clear execution feedback will support informed decisions. Ambiguous or unsupported instructions will be rejected.

The long-term vision is to extend these capabilities to operator-supervised multi-UAV systems.
Development will start with a single-UAV voice-control baseline evaluated in simulation before any consideration of real-world use.

## Guiding assumptions and dependencies
<ul>
  <li><strong>Operator supervision:</strong> The operator is still responsible for selecting the vehicle, reviewing the interpreted command and its parameters, and approving or rejecting it. Voice command never bypasses operator confirmation or vehicles state checks.</li>
  <li><strong>Bounded language support:</strong> Turkish and English speech is interpreted within the defined command set. Ill-formed commands are rejected.</li>
  <li><strong>Local processing:</strong> Entire system will run on the ground station without a cloud service or active internet connection, thus suitable local models and sufficient computing resources must be available.</li>
  <li><strong>Platform compatibility:</strong> The voice command interface depends on QGC (QGroundControl) for operator interaction and on a compatible PX4/MAVLink vehicle for telemetry and command execution.</li>
  <li><strong>Simulation availability:</strong> PX4 software-in-the-loop (SITL) and a simulated flight environment are needed to verify command handling. Simulation will be used until physical flight is considered.</li>
  <li><strong>Multi-UAV prerequisites:</strong> Coordinated missions depend on reliable inter-vehicle communication, shared state, collision avoidance, and fail-safe behavior; these must be validated separately from the single-UAV baseline.</li>
</ul>

# 3. Scope of the Solution
## First product release: single-UAV voice baseline
The initial version adds an operator monitored voice command path for one connected UAV in QGC. It includes:

- Push to talk audio capture, speech-to-text, and intent/parameter extraction for supported Turkish and English commands. Microphone availability, local model availability, and vehicle connection determine whether operational voice command control is enabled.
- Interpretation of supported commands: arm/disarm, takeoff, land, RTL, hold, change altitude, and change heading. Supported parameters are shown to the operator rather than silently inferred when missing or uncertain.
- A review step that displays the interpreted command or ordered command sequence for explicit approval or rejection. After approval, the system checks each command's preconditions against the vehicle state before dispatch; a failed step prevents remaining steps from being sent.
- Visible feedback for transcription or interpretation failures, rejected or unsafe commands, and command execution outcomes. Unrecognized speech does not produce a flight command.
- Verification in PX4 SITL, including unit, integration, and end-to-end tests of the voice-to-confirmation-to-execution path and its failure cases. The demo must work without an internet connection.

## Subsequent scope
Later versions may extend the voice interface with compound mission interpretation, operator selection of individual steps in a proposed sequence, configurable audio handling, and diagnostic or benchmarking tools for local speech and language models. These additions will keep the same confirmation and safety gates.

After the single-UAV baseline is established, a separate multi-UAV phase may add one operator-supervised swarm in simulation. Planned capabilities include distributed peer-to-peer state sharing, coordinated modes (hold, takeoff, formation, cohesion, land, and joystick control), formation changes, telemetry display in QGC, and collision-aware control. These capabilities depend on demonstrating safe synchronization and fail-safe behavior, not simply extending a voice command to multiple vehicles.

Further features may include waypoint-following and area-scan missions, independent sub-swarms, map-based planning, obstacle handling, and camera-based target tracking. Their acceptance criteria must be decided and tested separately. The features listed here are not commitments for the first release.

## Boundaries and exclusions
- Voice is an additional control interface, not a replacement for QGC's existing controls or the operator's judgment. No command is sent without approval.
- The first release controls one UAV; swarm coordination, formation control, and autonomous multi-UAV missions are outside its scope.
- The system does not support open-ended conversation, arbitrary commands, or reliable interpretation of every recording. Only defined commands and valid parameters may be executed.
- Cloud speech services and a required internet connection are outside the offline demonstration. Real-world flight deployment, airworthiness certification, and safety guarantees for physical vehicles require separate validation and are not delivered by a successful simulation test.


# 4. Business Context
## Stakeholders
The main user is the UAV operator. They need more intuitive way to issue routine commands while keeping their attention on the user interface. They also need to see exactly what the system understood and be able to say no before anything is sent.

The project team builds and tests the voice-control workflow in QGC, from audio capture to command execution. The team is responsible for checking how it behaves when speech is unclear, a vehicle is not ready, or a command fails. The academic advisor and project reviewers will assess whether the demonstration meets its stated goals and whether the results are supported by simulation tests. In a later multi-UAV phase, the team will also need to evaluate coordination and fail-safe behavior as a separate piece of work.

## Project priorities
Safety comes first. A fast voice interface is not useful if it can act on a misheard instruction: unsupported or uncertain commands should stop at the interpretation stage, and supported commands should still require operator approval and vehicle-state checks.

Next is a dependable single-UAV demonstration. The team should get the defined Turkish and English commands working end to end in PX4 SITL, including clear feedback when something goes wrong. Local, offline operation matters too, but model speed and hardware limits may require a practical balance between responsiveness and recognition quality. Swarm features are a longer-term goal, not a reason to weaken the first release's safety checks or delay its verification.

## Deployment considerations
The first release is meant to run on a ground station with QGC, a working microphone, local speech and language models, and a connection to a compatible PX4/MAVLink vehicle in simulation. The demonstration should not need an active internet connection. Before enabling voice control, the system needs to know that the microphone, models, and vehicle connection are available; otherwise, the operator should be able to see why the feature cannot be used.

Testing should cover ordinary commands as well as noisy or unclear speech, missing parameters, lost connections, and failed command steps. The operator must retain QGC's existing controls throughout. A successful SITL demonstration shows that the workflow works in the tested environment; it does not make the system ready for physical flight. That would require separate testing and safety validation. A future multi-UAV deployment would also need its own checks for communication, synchronization, collision avoidance, and fail-safe behavior.
