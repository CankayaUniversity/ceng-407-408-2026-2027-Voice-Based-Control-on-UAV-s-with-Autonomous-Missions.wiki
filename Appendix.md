**CENG 407 / 408 Project Report Appendix Template**

# APPENDIX A: Mandatory Project Report Supplement Form

*Instructions: Every project team must complete this form and attach it as Appendix A to both the CENG 407 and CENG 408 project reports.*

## 1. Basic Science, Mathematics, and Computer Engineering Foundations (PÇ2)

> Explain which topics you learned in your basic science, mathematics, and computer engineering courses you used in carrying out the project, and for what purpose (course, topic, purpose).

**Course: Ceng 480 – Machine Learning**

**Topic: Probability and machine learning. Purpose:** Evaluating speech recognition and intent classification, including transcription errors, confidence-based rejection, and word error rate.

**Course: Math 205 – Basic Linear Algebra**

**Topic: Linear algebra, optimization, and control. Purpose:** Studying state-space dynamics, first-order acceleration lag, constrained distributed model predictive control, and PX4's inner-loop/outer-loop control split for the planned swarm.

**Courses: Ceng 383 Algorithms, Ceng 396 – Software Engineering**

**Topic: Graphs and software engineering. Purpose:** Reasoning about peer-to-peer swarm communication and formation graphs, and building modular command interfaces, pre/post-condition checks, and sequential execution.

## 2. Independent & Lifelong Learning — Newly Learned Tools and Techniques (PÇ4, PÇ11)

> Explain the techniques, resources, and tools that were not previously learned in any course but learned and used for the project.

**Project-specific research:** The team reviewed ASR approaches (including MFCC/log-Mel features, CTC, wav2vec 2.0, and Whisper), spoken-language understanding approaches, and distributed UAV coordination, task allocation, and formation-control research.

**Tools and techniques applied:** The wiki's completed project tasks document QGroundControl/PX4/MAVLink integration; push-to-talk capture and 16 kHz PCM processing; local whisper.cpp integration; a structured MissionIntent and deterministic parser; background worker threads; and a command queue with vehicle-state checks and operator confirmation.

**Techniques planned for later phases:** Gazebo/PX4 multi-UAV SITL, ROS 2 and peer-to-peer gossip, distributed MPC, and comparative local STT/NLU benchmarks. These are plans, not claimed completed results.

## 3. Changes to Proposed Techniques, Resources, and Tools (PÇ4)

> Explain whether there have been any changes to the techniques, resources, and tools specified in the project proposal document; if so, explain these changes along with the reasons for them.

We did not have any changes on project proposal document.

## 4. Limitations of Techniques, Resources, and Tools (PÇ4)

> What kinds of limitations did the techniques, resources, and tools you used in the project have? Please explain whether you took these limitations into account while developing the project.

**Speech recognition:** Accents, noise, ambiguous wording, and even nonspeech audio can produce incorrect transcripts or Whisper hallucinations. The design uses bounded commands, a minimum recording duration, filtering, rejection of unrecognized input, and mandatory operator review; voice-activity detection and bilingual benchmarking are documented as future work.

**Local compute and interfaces:** Offline models consume memory and can delay the interface. The implemented voice path uses background workers, model selection, model preloading/idle unloading, and a deterministic parser for the baseline; other NLU/STT backends are planned.

**Flight and evaluation:** UAV flight time, communications loss, and collision risk constrain multi-UAV missions. The swarm design calls for fail-safes, separation constraints, and simulated verification. SITL evidence does not establish safety for physical flight.

## 5. Addressing Future Requirements (PÇ3)

> Explain what you did to address requirements that may arise in the future for your project. (For example: What did you do to facilitate software maintenance for the project? How did you design the system you developed to handle future demand if usage increases significantly? Did you plan for extra capacity in the hardware design to accommodate additional demands?)

**Maintainability and extension:** The implemented speech-to-text engine interface/factory, model resolver, MissionIntent representation, parser interface, and command subclasses separate capture, recognition, interpretation, validation, and execution. Dedicated worker threads keep speech work off the QGC interface; typed command parameters and explicit failure reasons make additional commands easier to validate and debug.

**Safety for added functions:** Proposed commands pass through operator confirmation, per-command vehicle-state checks, and sequential completion gates. A failed step aborts the remaining sequence rather than silently continuing. New speech models and future swarm commands are intended to retain these gates.

**Future demand:** The roadmap separates the single-UAV voice baseline from local NLU backends, benchmarks, and later leaderless multi-UAV missions. Peer-to-peer state sharing and local controllers are design choices to avoid a central swarm-control bottleneck; scaling and performance are not yet established by completed swarm tests.

## 6. Realistic Constraints and Conditions (PÇ3)

> Taking into account the six types of constraints listed below, explain what realistic constraints were identified in the Project Proposal Form, what additional constraints arose during the project process, and what steps you took to overcome these constraints.
> - a. Economic Constraints and Cost: Specify constraints regarding unit cost, total cost, life-cycle cost, payback period (amortization period), and similar aspects (e.g., using open-source tools due to cost constraints, or hardware budget limitations).
> - b. Environmental Issues and Sustainability: Describe requirements related to zero carbon emissions, energy efficiency, waste management and recycling, and the UN Sustainable Development Goals (e.g., low-energy hardware, recyclable casings, meeting one or more of the 17 UN goals).
> - c. Manufacturability: Applicable if hardware is manufactured or procured; list constraints related to mass production, production time, and procurement (e.g., domestic market availability, procurement lead times).
> - d. Health and Safety: Specify constraints ensuring the product does not harm the user, is easy to use, CE-certified, or compliant with ISO and similar health/safety standards (e.g., user-friendliness of a software interface).
> - e. Ethical and Legal Dimensions: List restrictions regarding compliance with national/international standards (TS, ISO, IEC, IEEE, etc.), intellectual property and copyrights, and engineering ethics (e.g., KVKK compliance, avoiding patent infringement, no pirated software, not building harmful products for profit).
> - f. Social and Political Dimensions: Specify how the system suits the cultural structure, habits, and socioeconomic status of users, as well as regulatory restrictions (e.g., public accessibility, domestic content rules, or hardware import restrictions).

**a. Economic constraints and cost:** Local processing with QGroundControl, PX4, whisper.cpp, and simulation avoids a required paid cloud speech service.

**b. Environmental issues and sustainability:** The technology review chooses a headless-capable Gazebo/PX4 SITL setup to reduce GPU use during simulation.

**c. Manufacturability:** **The project aims to be on the simulation for the current time being.**

**d. Health and safety:** Voice is supplementary to normal QGC controls. Every parsed command requires operator approval; vehicle-state preconditions, final command acceptance, completion checks, and sequence-abort behavior limit the effect of misheard or failed instructions. Testing is simulation-first; physical flight needs separate validation.

**e. Ethical and legal dimensions:** Speech and intent processing are designed to stay on the ground station without sending operational audio to a cloud provider. This is a data-exposure mitigation, not a claim of regulatory approval.

**f. Social and political dimensions:** The interface is intended to accept supported Turkish and English instructions, show the interpretation in QGC, and allow operators to reject it. The project does not replace the operator's judgment.

## 7. Individual Team Member Contributions (PÇ8)

> Explain how each member of the project team contributed to the project (specify each member's name, role, completed tasks, and deliverables).

**Aybars Tecimer — speech/intent-model research:** Researched  speech-to-text and language-model selection; contributed to the literature and technology review. Implemented orbiting and going to a waypoint feature using voice. Made customizations on the Ground Control Station UI. Writing the project proposal form document. Deliverables recorded as completed research, requirements tasks final project proposal form. (Project Plan issues #2–4, #29, #191,#197 ).

**Bartu Özcan — ground-station and voice-pipeline implementation:** Selected and configured the PX4/QGC foundations and MAVLink build integration; implemented audio capture, microphone/settings and push-to-talk controls, the whisper.cpp backend, operator confirmation UI, execution feedback and tracker; contributed to the system-architecture document. Deliverables include those completed code/UI components and architecture documentation (e.g., issues #7–9, #12–14, #36–40, #43–44, #50, #57–58, #62–63, #155, #182, #185).

**Efe Çekiç — intent parsing and safe command execution:** Implemented the MissionIntent/deterministic matching interface, failure notifications, command pre/post-condition contracts, sequential command queue, and 3-second post-condition watchdog; prepared Product Vision & Scope and participated in requirements and PX4-controller research. Deliverables are the completed parser/queue/notification components and vision document (issues #25, #29, #41–42, #45–47, #66, #73–74).

**Mehmet Ekin Yıldırım — flight-control and architecture research:** Contributed to PX4 multicopter-controller research, team requirements, and the system-architecture/design-decisions documentation. Deliverables are the completed research, requirements, and architecture tasks (issues #25, #29, #182).

**Sümeyye Gültekin — speech-processing research:** Researched the voice-command process and speech-to-text and language-model choices, and contributed to the team requirements. Deliverables are the completed research and requirements tasks (issues #1, #3–4, #29).

