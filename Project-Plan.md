# Project Plan

> *GitHub Actions tarafından issue ve milestone verilerinden otomatik üretilmiştir — Son güncelleme: 2026-12-26 17:23 UTC*

## 1. Milestone Özeti

| Milestone | Başlangıç | Bitiş (Due) | Durum (Kapalı / Toplam) |
| :--- | :---: | :---: | :---: |
| **#1** Handling Basic Commands with Voice | `2026-10-20` | `2026-12-20` | 44 / 46 |
| **#2** Swarm Basic Formation Control and Mode Synchronicity | `2026-10-20` | `2027-02-15` | 1 / 26 |
| **#3** Basic Object Tracking with Drone | `2027-01-01` | `2027-02-15` | 0 / 2 |
| **#4** Local NLU & Advanced Intent Parsing | `2026-12-17` | `2027-02-28` | 11 / 40 |
| **#5** Swarm Obstacle Avoidance, Autonomous Missions & Sub-Swarms | `2027-02-16` | `2027-04-30` | 0 / 11 |
| **#6** Voice-to-Swarm Command Integration | `2027-03-15` | `2027-05-15` | 0 / 7 |
| **#7** Voice (STT & NLU) Datasets & Comparative Benchmarking | `2027-02-01` | `2027-05-15` | 0 / 15 |

## 2. Gantt Şemaları

### 2.1 Genel Özet (Gereksinimler Seviyesi)

```mermaid
gantt
    title Proje Genel Zaman Çizelgesi (Gereksinimler)
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m
    section M#1 Handling Basic Commands with Voice
    #31 Audio Capture & Signal Preprocessing :done, o31, 2026-11-01, 2026-11-05
    #32 Speech Recognition & Intent Parsing :done, o32, 2026-11-01, 2026-11-20
    #33 Operator Confirmation Interface :done, o33, 2026-11-01, 2026-11-24
    #34 Command Execution & Validation Engine :active, o34, 2026-11-01, 2026-12-20
    M#1 Hedef Teslim :milestone, m1, 2026-12-20, 0d
    section M#2 Swarm Basic Formation Control and M…
    #117 Multi-UAV SITL Simulation & Simple ROS 2 O… :o117, 2027-01-01, 2027-01-14
    #120 Leaderless P2P Gossip Network & Asynchrono… :o120, 2027-01-01, 2027-01-25
    #125 C++ Distributed MPC (DMPC) Controller & In… :o125, 2027-01-05, 2027-02-05
    #133 GCS-to-Swarm MAVLink Bridge, Map Visualiza… :o133, 2027-01-12, 2027-02-08
    #129 Phase 1 Swarm Flight Modes, Geometric Form… :o129, 2027-01-12, 2027-02-15
    M#2 Hedef Teslim :milestone, m2, 2027-02-15, 0d
    section M#4 Local NLU & Advanced Intent Parsing
    #78 Neuro-Symbolic Deterministic HTN / Goal Exp… :done, o78, 2026-12-21, 2027-01-05
    #77 NLU Parser Lifecycle, Model-Driven Selectio… :done, o77, 2026-12-21, 2027-01-12
    #158 Audio Signal Preprocessing, Neural Noise S… :o158, 2026-12-28, 2027-01-22
    #159 Multi-Engine Native C++ STT Backends (ONNX… :active, o159, 2026-12-20, 2027-02-14
    #80 Native C++ Local NLU Parser Backends (GLiNE… :active, o80, 2026-12-26, 2027-02-13
    #160 UAV-Domain Whisper LoRA Fine-Tuning & Quan… :o160, 2027-01-20, 2027-02-14
    M#4 Hedef Teslim :milestone, m4, 2027-02-28, 0d
    section M#5 Swarm Obstacle Avoidance, Autonomou…
    #137 External Obstacle Perception (LiDAR & Dept… :o137, 2027-02-16, 2027-03-18
    #140 Swarm Waypoint Path Planning & CBBA Distri… :o140, 2027-03-10, 2027-04-15
    #144 Leaderless Dynamic Sub-Swarms (Split/Merge… :o144, 2027-03-19, 2027-04-30
    M#5 Hedef Teslim :milestone, m5, 2027-04-30, 0d
    section M#6 Voice-to-Swarm Command Integration
    #148 Voice Command Routing to Swarm Orchestrati… :o148, 2027-03-15, 2027-05-15
    M#6 Hedef Teslim :milestone, m6, 2027-05-15, 0d
    section M#7 Voice (STT & NLU) Datasets & Compar…
    #79 Bilingual UAV NLU Benchmark Dataset, Evalua… :o79, 2027-02-01, 2027-05-15
    #157 Bilingual UAV Audio Benchmark Dataset, Eva… :o157, 2027-02-01, 2027-05-15
    M#7 Hedef Teslim :milestone, m7, 2027-05-15, 0d
```

### 2.2 Milestone Bazlı Detaylı Görev (Task) Gantt Şemaları

#### Milestone #1 — Handling Basic Commands with Voice

```mermaid
gantt
    title M#1 Handling Basic Commands with Voice
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m-%d
    section REQ #31 Audio Capture & Signal Preprocessing
    #50 Implement microphone device selection in sett… :done, t50, 2026-11-01, 2026-11-02
    #37 Build audio capture module producing 16 kHz 1… :done, t37, 2026-11-01, 2026-11-04
    #39 Implement noise cancellation for captured aud… :done, t39, 2026-11-01, 2026-11-04
    #36 Implement Push-to-Talk UI button and press/re… :done, t36, 2026-11-01, 2026-11-05
    #52 Implement voice level test for Voice Command… :done, t52, 2026-11-02, 2026-11-04
    #54 Implement safety timeout and memory limits fo… :done, t54, 2026-11-03, 2026-11-04
    #55 Audio streaming interface and frame emission… :done, t55, 2026-11-03, 2026-11-04
    #57 Implement software resampling, channel downmi… :done, t57, 2026-11-04, 2026-11-05
    section REQ #32 Speech Recognition & Intent Parsing
    #40 Implement SpeechToTextInterface, SttEngineFac… :done, t40, 2026-11-01, 2026-11-06
    #41 Implement IntentParserInterface, MissionInten… :done, t41, 2026-11-01, 2026-11-20
    #42 Add UI notifications for STT and intent mappi… :done, t42, 2026-11-01, 2026-11-20
    #58 Extend VoiceCommandManager with background ST… :done, t58, 2026-11-04, 2026-11-06
    #61 Implement SttModelResolver and VoiceCommandSe… :done, t61, 2026-11-05, 2026-11-06
    #73 Add Intent Parsing test for STT in Voice Comm… :done, t73, 2026-11-20, 1d
    section REQ #33 Operator Confirmation Interface
    #43 Design confirmation modal popup listing parse… :done, t43, 2026-11-01, 2026-11-24
    #44 Bind Approve/Reject button events to executio… :done, t44, 2026-11-01, 2026-11-24
    #107 Support per-step toggling and refined QGC co… :done, t107, 2026-11-21, 2026-11-24
    section REQ #34 Command Execution & Validation Engi…
    #45 Define Command interface with pre/post-condit… :done, t45, 2026-11-01, 2026-11-21
    #46 Implement sequential Command Queue runner wit… :done, t46, 2026-11-22, 2026-12-06
    #47 Implement 3000ms post-condition timeout watch… :done, t47, 2026-12-01, 2026-12-08
    #48 Build execution abort handling for broken com… :done, t48, 2026-12-06, 2026-12-10
    #114 Move parameter validation from CommandRegist… :done, t114, 2026-12-07, 2026-12-13
    #49 Integrate UI notifications for execution stat… :done, t49, 2026-12-08, 2026-12-12
    #155 Add collapsible bottom-left voice command ex… :done, t155, 2026-12-08, 2026-12-12
    #112 Return descriptive failure reasons from Voic… :done, t112, 2026-12-09, 2026-12-13
    #113 Add explicit cancellation/stop contract to V… :done, t113, 2026-12-10, 2026-12-15
    #56 End-to-End SITL verification test for Phase 1… :done, t56, 2026-12-14, 2026-12-20
    section Bağımsız Görevler / Bug / Araştırma
    #1 Research on Voice Command Process :done, t1, 2026-10-20, 2026-11-06
    #2 Research on Decision of Using MCP and LangGrap… :done, t2, 2026-10-20, 2026-11-06
    #3 Defining Speech-to-Text Models (STT) :done, t3, 2026-10-20, 2026-11-06
    #4 Defining Language Model on Voice Command Match… :done, t4, 2026-10-20, 2026-11-06
    #38 Implement minimum duration validation (<500ms… :done, t38, 2026-11-01, 2026-11-06
    #62 Integrate whisper.cpp v1.9.5 CMake build, Spe… :done, t62, 2026-11-05, 2026-11-06
    #63 Implement WhisperEngine backend (lifecycle &… :done, t63, 2026-11-05, 2026-11-06
    #74 Address remaining voice-command review commen… :done, t74, 2026-11-20, 1d
    #109 Missing vehicle capability and telemetry che… :done, t109, 2026-11-30, 2026-12-04
    #175 AudioDeviceManager fails to select default a… :done, t175, 2026-12-01, 2026-12-06
    #110 MoveCommand Offboard mode-switch window and… :done, t110, 2026-12-01, 2026-12-07
    #111 Missing upper safety bounds in CommandRegist… :done, t111, 2026-12-04, 2026-12-08
    #177 VoiceCommandQueueRunner crashes with QList -… :done, t177, 2026-12-04, 2026-12-10
    #178 Migrate whisper.cpp from git submodule to CP… :done, t178, 2026-12-04, 2026-12-10
    M#1 Hedef Teslim :milestone, md1, 2026-12-20, 0d
```

#### Milestone #2 — Swarm Basic Formation Control and Mode Synchronicity

```mermaid
gantt
    title M#2 Swarm Basic Formation Control and Mode Synchronic…
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m-%d
    section REQ #117 Multi-UAV SITL Simulation & Simple…
    #118 Build multi-UAV PX4 SITL Gazebo scene with u… :t118, 2027-01-01, 2027-01-09
    #119 Implement simple ROS 2 (px4_msgs) Offboard v… :t119, 2027-01-10, 2027-01-14
    section REQ #120 Leaderless P2P Gossip Network & Asy…
    #121 Define swarm_msgs ROS 2 interface contracts… :t121, 2027-01-01, 2027-01-04
    #122 Implement P2P gossip messaging and asynchron… :t122, 2027-01-05, 2027-01-11
    #123 Implement logical-clock asynchronous distrib… :t123, 2027-01-12, 2027-01-18
    #124 Implement peer timeout pruning, isolated-nod… :t124, 2027-01-19, 2027-01-25
    section REQ #125 C++ Distributed MPC (DMPC) Controll…
    #126 Implement C++ DMPC state-space model (first-… :t126, 2027-01-05, 2027-01-16
    #127 Implement parametric mode-dependent cost fun… :t127, 2027-01-17, 2027-01-24
    #128 Integrate gossip N-step trajectory sharing a… :t128, 2027-01-25, 2027-02-05
    section REQ #129 Phase 1 Swarm Flight Modes, Geometr…
    #130 Implement T_sync synchronous Takeoff, Hold,… :t130, 2027-01-12, 2027-01-20
    #131 Implement 6 geometric formation graphs, Cohe… :t131, 2027-01-21, 2027-02-03
    #132 Integrate Phase 1 Swarm stack and run multi-… :t132, 2027-02-06, 2027-02-15
    section REQ #133 GCS-to-Swarm MAVLink Bridge, Map Vi…
    #134 Define custom MAVLink swarm messages, onboar… :t134, 2027-01-12, 2027-01-22
    #135 Implement QGC swarm map visualization, mode/… :t135, 2027-01-23, 2027-02-08
    section Bağımsız Görevler / Bug / Araştırma
    #10 Research on Swarm Movement Controller Methodo… :active, t10, 2026-10-20, 2026-12-31
    #11 Research on Swarm Hierarchy and Mode Consensu… :active, t11, 2026-10-20, 2026-12-31
    #25 Research on PX4 Multicopter Controller Mechan… :done, t25, 2026-10-24, 1d
    #26 Research on How PX4 Controlling from Offboard… :active, t26, 2026-10-24, 2026-12-31
    #27 Research on LQR Based Controllers :active, t27, 2026-10-24, 2026-12-31
    #28 Research on MCP Based Controllers :active, t28, 2026-10-24, 2026-12-31
    M#2 Hedef Teslim :milestone, md2, 2027-02-15, 0d
```

#### Milestone #3 — Basic Object Tracking with Drone

```mermaid
gantt
    title M#3 Basic Object Tracking with Drone
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m-%d
    section Bağımsız Görevler / Bug / Araştırma
    #5 Research on Selecting Object Detection Model :t5, 2027-01-01, 2027-01-15
    #6 Research on Selecting Object Tracking Model :t6, 2027-01-01, 2027-01-15
    M#3 Hedef Teslim :milestone, md3, 2027-02-15, 0d
```

#### Milestone #4 — Local NLU & Advanced Intent Parsing

```mermaid
gantt
    title M#4 Local NLU & Advanced Intent Parsing
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m-%d
    section REQ #77 NLU Parser Lifecycle, Model-Driven…
    #81 Extend IntentParserInterface lifecycle and im… :done, t81, 2026-12-21, 2026-12-28
    #84 Move intent parsing onto NluWorker (QThread)… :done, t84, 2026-12-29, 2027-01-05
    #184 Implement NluModelManager and Voice Command… :done, t184, 2027-01-06, 2027-01-12
    section REQ #78 Neuro-Symbolic Deterministic HTN /…
    #82 Extend MissionIntent schema for Phase 2 param… :done, t82, 2026-12-21, 2026-12-26
    #85 Implement deterministic C++ GoalExpander (Neu… :done, t85, 2026-12-27, 2027-01-05
    #190 Implement voice-controlled waypoint navigati… :t190, 2026-12-27, 2027-01-05
    section REQ #158 Audio Signal Preprocessing, Neural…
    #164 Audit existing DspNoiseFilter A/B impact and… :t164, 2026-12-28, 2027-01-03
    #165 Integrate local neural VAD (Silero VAD) for… :t165, 2027-01-04, 2027-01-12
    #166 Implement RnNoiseFilter backend behind Noise… :t166, 2027-01-08, 2027-01-17
    #167 Optimize WhisperEngine decoding parameters a… :t167, 2027-01-16, 2027-01-22
    section REQ #80 Native C++ Local NLU Parser Backend…
    #87 Integrate shared ONNX Runtime C++ via CMake (… :done, t87, 2027-01-06, 2027-01-14
    #88 Define UAV DSL grammar and implement C++ DslT… :t88, 2027-01-06, 2027-01-14
    #89 Integrate llama.cpp via CMake with shared ggm… :t89, 2027-01-06, 2027-01-14
    #90 Implement Gliner2IntentParser (GLiNER2 / GLiN… :t90, 2027-01-15, 2027-02-02
    #91 Implement Seq2SeqDslIntentParser (mT5 / Flan-… :t91, 2027-01-15, 2027-02-02
    #92 Implement LlamaIntentParser (Tool-Use / Extra… :t92, 2027-01-15, 2027-02-02
    #187 Integrate shared CTranslate2 C++ via CMake (… :t187, 2027-01-26, 2027-02-02
    #196 Add optional cross-platform GPU runtime inst… :t196, 2027-02-02, 2027-02-13
    section REQ #159 Multi-Engine Native C++ STT Backend…
    #193 Metadata-first STT language resolution casca… :active, t193, 2026-12-20, 2026-12-26
    #168 Extend SttEngineType, SttEngineFactory, and… :done, t168, 2027-01-06, 2027-01-12
    #169 Implement FasterWhisperEngine (CTranslate2 C… :t169, 2027-01-13, 2027-02-02
    #170 Implement OnnxSttEngine (ONNX Runtime / Sher… :done, t170, 2027-02-06, 2027-02-14
    section REQ #160 UAV-Domain Whisper LoRA Fine-Tuning…
    #171 Build TR/EN UAV speech fine-tuning dataset (… :t171, 2027-01-20, 2027-01-31
    #172 Fine-tune Whisper (small / large-v3-turbo) w… :t172, 2027-02-01, 2027-02-14
    section Bağımsız Görevler / Bug / Araştırma
    #185 Refactor VoiceCommandManager into layered ST… :done, t185, 2026-12-17, 2026-12-20
    #197 Customize Ground Control Station UI theme an… :active, t197, 2026-12-20, 2026-12-27
    #95 Define MissionIntent GBNF grammar, system pro… :t95, 2027-01-15, 2027-01-22
    #93 Implement GLiNER2 C++ tokenizer and ONNX enco… :t93, 2027-01-15, 2027-01-25
    #94 Build synthetic TR/EN Utterance->DSL dataset… :t94, 2027-01-15, 2027-01-25
    #98 Implement llama.cpp C++ LlamaIntentParser wit… :t98, 2027-01-23, 2027-02-02
    #96 Implement GLiNER2 span/schema post-processing… :t96, 2027-01-26, 2027-02-02
    #97 Implement C++ CTranslate2 Seq2SeqDslIntentPar… :t97, 2027-01-26, 2027-02-02
    M#4 Hedef Teslim :milestone, md4, 2027-02-28, 0d
```

#### Milestone #5 — Swarm Obstacle Avoidance, Autonomous Missions & Sub-Swarms

```mermaid
gantt
    title M#5 Swarm Obstacle Avoidance, Autonomous Missions & S…
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m-%d
    section REQ #137 External Obstacle Perception (LiDAR…
    #138 Build obstacle SITL world and externally con… :t138, 2027-02-16, 2027-03-03
    #139 Integrate real-time obstacle constraints (>=… :t139, 2027-03-04, 2027-03-18
    section REQ #140 Swarm Waypoint Path Planning & CBBA…
    #141 Implement QGC swarm waypoint planning and Mi… :t141, 2027-03-10, 2027-03-26
    #143 Implement QGC polygon scan-area drawing, ass… :t143, 2027-03-27, 2027-04-12
    #142 Implement CBBA distributed area partitioning… :t142, 2027-03-27, 2027-04-15
    section REQ #144 Leaderless Dynamic Sub-Swarms (Spli…
    #145 Implement leaderless P2P sub-swarm Split/Mer… :t145, 2027-03-19, 2027-04-10
    #146 Implement collision-free fail-safe separatio… :t146, 2027-04-11, 2027-04-30
    M#5 Hedef Teslim :milestone, md5, 2027-04-30, 0d
```

#### Milestone #6 — Voice-to-Swarm Command Integration

```mermaid
gantt
    title M#6 Voice-to-Swarm Command Integration
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m-%d
    section REQ #148 Voice Command Routing to Swarm Orch…
    #149 Generalize VoiceCommandInterface and QueueRu… :t149, 2027-03-15, 2027-03-28
    #188 Extend MissionIntent, NLU schemas (GLiNER2/D… :t188, 2027-03-15, 2027-03-28
    #150 Implement Phase 1 swarm voice commands (SetS… :t150, 2027-03-29, 2027-04-12
    #151 Implement Phase 2 swarm voice commands (Spli… :t151, 2027-04-20, 2027-05-04
    #152 End-to-end multi-UAV SITL verification of vo… :t152, 2027-05-05, 2027-05-15
    M#6 Hedef Teslim :milestone, md6, 2027-05-15, 0d
```

#### Milestone #7 — Voice (STT & NLU) Datasets & Comparative Benchmarking

```mermaid
gantt
    title M#7 Voice (STT & NLU) Datasets & Comparative Benchmar…
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m-%d
    section REQ #79 Bilingual UAV NLU Benchmark Dataset…
    #83 Create bilingual (TR/EN) UAV NLU benchmark da… :t83, 2027-02-01, 2027-03-07
    #86 Implement STT-bypass C++ IntentParserBenchmar… :t86, 2027-02-15, 2027-03-20
    #99 Run STT-bypass benchmark and record metrics f… :t99, 2027-03-21, 2027-04-05
    #100 Run STT-bypass benchmark and record metrics… :t100, 2027-03-21, 2027-04-05
    #102 Run STT-bypass benchmark and record metrics… :t102, 2027-03-21, 2027-04-05
    #103 Implement regex-free TieredIntentParser and… :t103, 2027-04-06, 2027-04-30
    #104 Publish comparative NLU benchmark report, re… :t104, 2027-05-01, 2027-05-15
    section REQ #157 Bilingual UAV Audio Benchmark Datas…
    #161 Create bilingual (TR/EN) UAV speech benchmar… :t161, 2027-02-01, 2027-03-07
    #162 Implement standalone C++ SttBenchmark runner… :t162, 2027-02-15, 2027-03-20
    #163 Run baseline STT benchmark on current Whispe… :t163, 2027-03-21, 2027-04-05
    #173 Run comparative STT benchmark across Whisper… :t173, 2027-04-06, 2027-04-30
    #174 Publish comparative STT benchmark report, re… :t174, 2027-05-01, 2027-05-15
    M#7 Hedef Teslim :milestone, md7, 2027-05-15, 0d
```

#### Milestone Dışı — Altyapı, Kurulum ve Dokümantasyon

```mermaid
gantt
    title Altyapı, Kurulum ve Dokümantasyon
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m-%d
    section Altyapı & Diğer İşler
    #9 Configuring the Repository Settings :done, t9, 2026-10-20, 1d
    #8 Deciding Base Ground Control Station Version t… :done, t8, 2026-10-20, 2026-10-21
    #7 Deciding Base Autopilot Version to Fork :done, t7, 2026-10-20, 2026-10-22
    #12 Changing QGroundControl Mavlink Fetch Method :done, t12, 2026-10-21, 2026-10-22
    #13 Creating Ability to Create Custom Mavlink Dia… :done, t13, 2026-10-21, 2026-10-22
    #14 Changing Px4 Mavlink Fetch Method :done, t14, 2026-10-21, 2026-10-23
    #18 Autopilot Targets are not Compiling :done, t18, 2026-10-23, 1d
    #19 Solving Px4 Compiling Dependency on .git fold… :done, t19, 2026-10-23, 1d
    #20 Fixing OpticalFlow Compile Error :done, t20, 2026-10-23, 1d
    #21 Fixing UAvionix Dialect Based Compile Errors :done, t21, 2026-10-23, 1d
    #22 Mavlink Branch Absent Helper Headers occurs m… :done, t22, 2026-10-23, 1d
    #35 Define Command interface with pre/post-condit… :done, t35, 2026-11-01, 1d
    #66 Preparing Product Vision & Scope :done, t66, 2026-11-16, 2026-12-06
    #182 Preparing System Architecture & Design Decis… :done, t182, 2026-12-10, 2026-12-13
    #200 Cross-platform GCS release workflow (gcs/v*)… :active, t200, 2026-12-26, 1d
```

## 3. Tüm İş Paketleri ve Görevler

| Task Kodu | Tür | Açıklaması | Story Point | Atanan Kişi | Bağlı Gereksinim | Başlangıç | Bitiş | Durum |
| :--- | :--- | :--- | :---: | :--- | :--- | :---: | :---: | :--- |
| [#1](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/1) | Research | Research on Voice Command Process | - | Sümeyye Gültekin | M#1 | `2026-10-20` | `2026-11-06` | Tamamlandı |
| [#2](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/2) | Research | Research on Decision of Using MCP and LangGraph on Language Model | - | Aybars Tecimer | M#1 | `2026-10-20` | `2026-11-06` | Tamamlandı |
| [#3](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/3) | Research | Defining Speech-to-Text Models (STT) | - | Sümeyye Gültekin, Aybars Tecimer | M#1 | `2026-10-20` | `2026-11-06` | Tamamlandı |
| [#4](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/4) | Research | Defining Language Model on Voice Command Matching | - | Sümeyye Gültekin, Aybars Tecimer | M#1 | `2026-10-20` | `2026-11-06` | Tamamlandı |
| [#5](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/5) | Research | Research on Selecting Object Detection Model | - | Mehmet Ekin Yıldırım | M#3 | `2027-01-01` | `2027-01-15` | Açık |
| [#6](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/6) | Research | Research on Selecting Object Tracking Model | - | Mehmet Ekin Yıldırım | M#3 | `2027-01-01` | `2027-01-15` | Açık |
| [#7](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/7) | Research | Deciding Base Autopilot Version to Fork | - | Bartu Özcan | - | `2026-10-20` | `2026-10-22` | Tamamlandı |
| [#8](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/8) | Research | Deciding Base Ground Control Station Version to Fork | - | Bartu Özcan | - | `2026-10-20` | `2026-10-21` | Tamamlandı |
| [#9](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/9) | Other | Configuring the Repository Settings | - | Bartu Özcan | - | `2026-10-20` | `2026-10-20` | Tamamlandı |
| [#10](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/10) | Research | Research on Swarm Movement Controller Methodologies | - | Bartu Özcan, Efe Çekiç, Mehmet Ekin Yıldırım | M#2 | `2026-10-20` | `2026-12-31` | Açık |
| [#11](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/11) | Research | Research on Swarm Hierarchy and Mode Consensus Methodologies | - | Bartu Özcan, Efe Çekiç | M#2 | `2026-10-20` | `2026-12-31` | Açık |
| [#12](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/12) | Feature | Changing QGroundControl Mavlink Fetch Method | - | Bartu Özcan | - | `2026-10-21` | `2026-10-22` | Tamamlandı |
| [#13](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/13) | Feature | Creating Ability to Create Custom Mavlink Dialect | - | Bartu Özcan | - | `2026-10-21` | `2026-10-22` | Tamamlandı |
| [#14](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/14) | Feature | Changing Px4 Mavlink Fetch Method | - | Bartu Özcan | - | `2026-10-21` | `2026-10-23` | Tamamlandı |
| [#18](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/18) | Bug | Autopilot Targets are not Compiling | - | Bartu Özcan | - | `2026-10-23` | `2026-10-23` | Tamamlandı |
| [#19](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/19) | Bug | Solving Px4 Compiling Dependency on .git folder and submodule path | - | Bartu Özcan | - | `2026-10-23` | `2026-10-23` | Tamamlandı |
| [#20](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/20) | Bug | Fixing OpticalFlow Compile Error | - | Bartu Özcan | - | `2026-10-23` | `2026-10-23` | Tamamlandı |
| [#21](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/21) | Bug | Fixing UAvionix Dialect Based Compile Errors | - | Bartu Özcan | - | `2026-10-23` | `2026-10-23` | Tamamlandı |
| [#22](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/22) | Bug | Mavlink Branch Absent Helper Headers occurs mavgenerate error | - | Bartu Özcan | - | `2026-10-23` | `2026-10-23` | Tamamlandı |
| [#25](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/25) | Research | Research on PX4 Multicopter Controller Mechanism and Architecture | - | Bartu Özcan, Efe Çekiç, Mehmet Ekin Yıldırım | M#2 | `2026-10-24` | `2026-10-24` | Tamamlandı |
| [#26](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/26) | Research | Research on How PX4 Controlling from Offboard Mode | - | Bartu Özcan, Efe Çekiç, Mehmet Ekin Yıldırım | M#2 | `2026-10-24` | `2026-12-31` | Açık |
| [#27](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/27) | Research | Research on LQR Based Controllers | - | Bartu Özcan, Efe Çekiç, Mehmet Ekin Yıldırım | M#2 | `2026-10-24` | `2026-12-31` | Açık |
| [#28](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/28) | Research | Research on MCP Based Controllers | - | Bartu Özcan, Efe Çekiç, Mehmet Ekin Yıldırım | M#2 | `2026-10-24` | `2026-12-31` | Açık |
| [#29](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/29) | Requirement | Creating Functionalities and Requirements | - | Bartu Özcan, Sümeyye Gültekin, Efe Çekiç, Aybars Tecimer, Mehmet Ekin Yıldırım | - | `2026-10-28` | `2026-11-06` | Tamamlandı |
| [#30](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/30) | Epic | Voice Command and Autonomous Execution Subsystem | - | Atanacak | M#1 | `2026-11-01` | `2026-12-20` | Açık |
| [#31](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/31) | Requirement | Audio Capture & Signal Preprocessing | - | Bartu Özcan | [#30](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/30) / REQ-CORE-001, REQ-CORE-002, REQ-CORE-003, REQ-CORE-005… | `2026-11-01` | `2026-11-05` | Tamamlandı |
| [#32](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/32) | Requirement | Speech Recognition & Intent Parsing | - | Bartu Özcan, Efe Çekiç | REQ-CORE-004, REQ-CORE-006, REQ-CORE-007, REQ-CORE-081… | `2026-11-01` | `2026-11-20` | Tamamlandı |
| [#33](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/33) | Requirement | Operator Confirmation Interface | - | Bartu Özcan | [#30](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/30) / REQ-CORE-010, REQ-CORE-011, REQ-CORE-108 | `2026-11-01` | `2026-11-24` | Tamamlandı |
| [#34](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/34) | Requirement | Command Execution & Validation Engine | - | Bartu Özcan, Efe Çekiç | [#30](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/30) / REQ-CORE-004, REQ-CORE-007, REQ-CORE-009, REQ-CORE-012… | `2026-11-01` | `2026-12-20` | Açık |
| [#35](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/35) | Task | Define Command interface with pre/post-condition evaluation contracts | - | Atanacak | - | `2026-11-01` | `2026-11-01` | Tamamlandı |
| [#36](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/36) | Task | Implement Push-to-Talk UI button and press/release event handlers | 2 | Bartu Özcan | [#31](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/31) / REQ-CORE-079, REQ-CORE-080 | `2026-11-01` | `2026-11-05` | Tamamlandı |
| [#37](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/37) | Task | Build audio capture module producing 16 kHz 16-bit Mono PCM buffers | 3 | Bartu Özcan | [#31](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/31) / REQ-CORE-001, REQ-CORE-002, REQ-CORE-003… | `2026-11-01` | `2026-11-04` | Tamamlandı |
| [#38](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/38) | Task | Implement minimum duration validation (<500ms) with operator warning | 1 | Bartu Özcan | REQ-CORE-004 | `2026-11-01` | `2026-11-06` | Tamamlandı |
| [#39](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/39) | Task | Implement noise cancellation for captured audio | 5 | Bartu Özcan | [#31](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/31) / REQ-CORE-001, REQ-CORE-002, REQ-CORE-003… | `2026-11-01` | `2026-11-04` | Tamamlandı |
| [#40](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/40) | Task | Implement SpeechToTextInterface, SttEngineFactory, and WhisperEngine backend | 5 | Bartu Özcan | [#32](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/32) / REQ-CORE-081, REQ-CORE-084 | `2026-11-01` | `2026-11-06` | Tamamlandı |
| [#41](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/41) | Task | Implement IntentParserInterface, MissionIntent schema, and DeterministicMatcher | 5 | Efe Çekiç | [#32](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/32) / REQ-CORE-008 | `2026-11-01` | `2026-11-20` | Tamamlandı |
| [#42](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/42) | Task | Add UI notifications for STT and intent mapping failures | 2 | Efe Çekiç | [#32](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/32) / REQ-CORE-004, REQ-CORE-006, REQ-CORE-007… | `2026-11-01` | `2026-11-20` | Tamamlandı |
| [#43](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/43) | Task | Design confirmation modal popup listing parsed command sequence | 2 | Bartu Özcan | [#33](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/33) / REQ-CORE-010, REQ-CORE-011, REQ-CORE-108 | `2026-11-01` | `2026-11-24` | Tamamlandı |
| [#44](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/44) | Task | Bind Approve/Reject button events to execution pipeline | 2 | Bartu Özcan | [#33](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/33) / REQ-CORE-010, REQ-CORE-011, REQ-CORE-108 | `2026-11-01` | `2026-11-24` | Tamamlandı |
| [#45](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/45) | Task | Define Command interface with pre/post-condition evaluation contracts | 3 | Efe Çekiç | [#34](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/34) / REQ-CORE-012, REQ-CORE-014 | `2026-11-01` | `2026-11-21` | Tamamlandı |
| [#46](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/46) | Task | Implement sequential Command Queue runner with condition checks | 5 | Efe Çekiç | [#34](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/34) / REQ-CORE-017, REQ-CORE-018, REQ-CORE-019 | `2026-11-22` | `2026-12-06` | Tamamlandı |
| [#47](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/47) | Task | Implement 3000ms post-condition timeout watchdog mechanism | 3 | Efe Çekiç | [#34](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/34) / REQ-CORE-014, REQ-CORE-015, REQ-CORE-016 | `2026-12-01` | `2026-12-08` | Tamamlandı |
| [#48](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/48) | Task | Build execution abort handling for broken command sequences | 2 | Bartu Özcan | [#34](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/34) / REQ-CORE-004, REQ-CORE-007, REQ-CORE-009… | `2026-12-06` | `2026-12-10` | Tamamlandı |
| [#49](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/49) | Task | Integrate UI notifications for execution states (Pre-condition fail, Execution fail, Success) | 2 | Bartu Özcan | [#34](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/34) / REQ-CORE-004, REQ-CORE-007, REQ-CORE-009, REQ-CORE-018… | `2026-12-08` | `2026-12-12` | Tamamlandı |
| [#50](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/50) | Task | Implement microphone device selection in settings and PTT button state binding | 3 | Bartu Özcan | [#31](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/31) / REQ-CORE-001, REQ-CORE-002, REQ-CORE-003… | `2026-11-01` | `2026-11-02` | Tamamlandı |
| [#52](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/52) | Task | Implement voice level test for Voice Command Settings page | 2 | Bartu Özcan | [#31](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/31) / REQ-CORE-001, REQ-CORE-002, REQ-CORE-003… | `2026-11-02` | `2026-11-04` | Tamamlandı |
| [#54](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/54) | Task | Implement safety timeout and memory limits for audio recording | 2 | Bartu Özcan | [#31](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/31) / REQ-CORE-001, REQ-CORE-002, REQ-CORE-003… | `2026-11-03` | `2026-11-04` | Tamamlandı |
| [#55](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/55) | Task | Audio streaming interface and frame emission for real-time consumers | 3 | Bartu Özcan | [#31](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/31) / REQ-CORE-001, REQ-CORE-002, REQ-CORE-003… | `2026-11-03` | `2026-11-04` | Tamamlandı |
| [#56](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/56) | Task | End-to-End SITL verification test for Phase 1 voice takeoff | 5 | Efe Çekiç, Aybars Tecimer | [#34](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/34) / REQ-CORE-004, REQ-CORE-007, REQ-CORE-009… | `2026-12-14` | `2026-12-20` | Tamamlandı |
| [#57](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/57) | Task | Implement software resampling, channel downmix, conflict pre-emption, and test stream injection in AudioCapture | 3 | Bartu Özcan | [#31](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/31) / REQ-CORE-001, REQ-CORE-002, REQ-CORE-003… | `2026-11-04` | `2026-11-05` | Tamamlandı |
| [#58](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/58) | Task | Extend VoiceCommandManager with background STT worker thread and pipeline orchestration | 5 | Bartu Özcan | [#32](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/32) / REQ-CORE-083 | `2026-11-04` | `2026-11-06` | Tamamlandı |
| [#61](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/61) | Task | Implement SttModelResolver and VoiceCommandSettings STT model/memory configuration | 5 | Bartu Özcan | [#32](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/32) / REQ-CORE-081, REQ-CORE-082, REQ-CORE-083 | `2026-11-05` | `2026-11-06` | Tamamlandı |
| [#62](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/62) | Task | Integrate whisper.cpp v1.9.5 CMake build, SpeechToTextInterface, and SttEngineFactory | 2 | Bartu Özcan | REQ-CORE-081, REQ-CORE-084 | `2026-11-05` | `2026-11-06` | Tamamlandı |
| [#63](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/63) | Task | Implement WhisperEngine backend (lifecycle & batch PCM inference) and unit tests | 3 | Bartu Özcan | REQ-CORE-006, REQ-CORE-083, REQ-CORE-084 | `2026-11-05` | `2026-11-06` | Tamamlandı |
| [#66](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/66) | Task | Preparing Product Vision & Scope | 3 | Efe Çekiç | - | `2026-11-16` | `2026-12-06` | Tamamlandı |
| [#73](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/73) | Task | Add Intent Parsing test for STT in Voice Command Settings/Speech Recognition: | 1 | Efe Çekiç | [#32](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/32) / REQ-CORE-101 | `2026-11-20` | `2026-11-20` | Tamamlandı |
| [#74](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/74) | Bug | Address remaining voice-command review comments from PR #72 | - | Efe Çekiç | M#1 | `2026-11-20` | `2026-11-20` | Tamamlandı |
| [#76](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/76) | Epic | Local NLU & Multi-Backend Intent Parsing (Phase 2) | - | Atanacak | REQ-CORE-113 | `2026-11-20` | `2027-02-28` | Açık |
| [#77](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/77) | Requirement | NLU Parser Lifecycle, Model-Driven Selection Settings & Async Worker Infrastructure | - | Bartu Özcan | [#76](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/76) / REQ-CORE-101, REQ-CORE-102, REQ-CORE-103, REQ-CORE-113 | `2026-12-21` | `2027-01-12` | Tamamlandı |
| [#78](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/78) | Requirement | Neuro-Symbolic Deterministic HTN / Goal Expander | - | Bartu Özcan | [#76](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/76) / REQ-CORE-018, REQ-CORE-105 | `2026-12-21` | `2027-01-05` | Tamamlandı |
| [#79](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/79) | Requirement | Bilingual UAV NLU Benchmark Dataset, Evaluation Harness & Comparative Benchmarking | - | Bartu Özcan, Sümeyye Gültekin, Aybars Tecimer, Mehmet Ekin Yıldırım | [#183](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/183) / REQ-CORE-107 | `2027-02-01` | `2027-05-15` | Açık |
| [#80](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/80) | Requirement | Native C++ Local NLU Parser Backends (GLiNER2, Seq2Seq DSL, Tool-Use SLM) | - | Bartu Özcan, Sümeyye Gültekin, Mehmet Ekin Yıldırım | [#76](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/76) / REQ-CORE-103, REQ-CORE-104, REQ-CORE-106, REQ-CORE-107… | `2027-01-06` | `2027-02-28` | Açık |
| [#81](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/81) | Task | Extend IntentParserInterface lifecycle and implement IntentParserFactory & NluModelResolver | 3 | Bartu Özcan | [#77](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/77) / REQ-CORE-101, REQ-CORE-102, REQ-CORE-103… | `2026-12-21` | `2026-12-28` | Tamamlandı |
| [#82](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/82) | Task | Extend MissionIntent schema for Phase 2 parameterized and composite single-UAV actions | 2 | Bartu Özcan | [#78](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/78) / REQ-CORE-018, REQ-CORE-105 | `2026-12-21` | `2026-12-26` | Tamamlandı |
| [#83](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/83) | Task | Create bilingual (TR/EN) UAV NLU benchmark dataset | 3 | Aybars Tecimer | [#79](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/79) / REQ-CORE-107 | `2027-02-01` | `2027-03-07` | Açık |
| [#84](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/84) | Task | Move intent parsing onto NluWorker (QThread) with pre-warm and idle unload | 3 | Bartu Özcan | [#77](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/77) / REQ-CORE-101, REQ-CORE-102, REQ-CORE-103… | `2026-12-29` | `2027-01-05` | Tamamlandı |
| [#85](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/85) | Task | Implement deterministic C++ GoalExpander (Neuro-Symbolic HTN layer) and unit tests | 3 | Bartu Özcan | [#78](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/78) / REQ-CORE-018 | `2026-12-27` | `2027-01-05` | Tamamlandı |
| [#86](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/86) | Task | Implement STT-bypass C++ IntentParserBenchmark runner and metric reporter | 3 | Aybars Tecimer | [#79](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/79) / REQ-CORE-107 | `2027-02-15` | `2027-03-20` | Açık |
| [#87](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/87) | Task | Integrate shared ONNX Runtime C++ via CMake (QGC::OnnxRuntime / QGC_ENABLE_NLU_ONNX) | 3 | Bartu Özcan | [#80](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/80) / REQ-CORE-089, REQ-CORE-090, REQ-CORE-102 | `2027-01-06` | `2027-01-14` | Tamamlandı |
| [#88](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/88) | Task | Define UAV DSL grammar and implement C++ DslToIntentConverter | 2 | Sümeyye Gültekin | [#80](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/80) / REQ-CORE-103, REQ-CORE-104, REQ-CORE-106… | `2027-01-06` | `2027-01-14` | Açık |
| [#89](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/89) | Task | Integrate llama.cpp via CMake with shared ggml/Vulkan target deduplication | 3 | Mehmet Ekin Yıldırım | [#80](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/80) / REQ-CORE-089, REQ-CORE-090, REQ-CORE-102 | `2027-01-06` | `2027-01-14` | Açık |
| [#90](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/90) | Task | Implement Gliner2IntentParser (GLiNER2 / GLiNER2.5 ONNX C++) | 5 | Bartu Özcan | [#80](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/80) / REQ-CORE-103, REQ-CORE-104, REQ-CORE-106… | `2027-01-15` | `2027-02-02` | Açık |
| [#91](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/91) | Task | Implement Seq2SeqDslIntentParser (mT5 / Flan-T5 + CTranslate2 C++) | 5 | Sümeyye Gültekin | [#80](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/80) / REQ-CORE-103, REQ-CORE-104, REQ-CORE-106… | `2027-01-15` | `2027-02-02` | Açık |
| [#92](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/92) | Task | Implement LlamaIntentParser (Tool-Use / Extraction SLM + llama.cpp GBNF) | 5 | Mehmet Ekin Yıldırım | [#80](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/80) / REQ-CORE-103, REQ-CORE-104, REQ-CORE-106… | `2027-01-15` | `2027-02-02` | Açık |
| [#93](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/93) | Task | Implement GLiNER2 C++ tokenizer and ONNX encoder/head inference wrapper | 3 | Bartu Özcan | [#90](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/90) / M#4 | `2027-01-15` | `2027-01-25` | Açık |
| [#94](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/94) | Task | Build synthetic TR/EN Utterance->DSL dataset and CTranslate2 INT8 model conversion pipeline | 3 | Sümeyye Gültekin | [#91](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/91) / M#4 | `2027-01-15` | `2027-01-25` | Açık |
| [#95](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/95) | Task | Define MissionIntent GBNF grammar, system prompt, and JSON-to-MissionIntent mapper | 2 | Mehmet Ekin Yıldırım | [#92](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/92) / M#4 | `2027-01-15` | `2027-01-22` | Açık |
| [#96](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/96) | Task | Implement GLiNER2 span/schema post-processing, MissionIntent mapping, and GoalExpander wiring | 2 | Bartu Özcan | [#90](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/90) / M#4 | `2027-01-26` | `2027-02-02` | Açık |
| [#97](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/97) | Task | Implement C++ CTranslate2 Seq2SeqDslIntentParser engine and GoalExpander wiring | 2 | Sümeyye Gültekin | [#91](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/91) / M#4 | `2027-01-26` | `2027-02-02` | Açık |
| [#98](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/98) | Task | Implement llama.cpp C++ LlamaIntentParser with GBNF constrained sampler and Vulkan/CPU fallback | 3 | Mehmet Ekin Yıldırım | [#92](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/92) / M#4 | `2027-01-23` | `2027-02-02` | Açık |
| [#99](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/99) | Task | Run STT-bypass benchmark and record metrics for GLiNER2 / GLiNER2.5 | 1 | Bartu Özcan | [#79](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/79) / REQ-CORE-107 | `2027-03-21` | `2027-04-05` | Açık |
| [#100](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/100) | Task | Run STT-bypass benchmark and record metrics for Seq2Seq -> UAV DSL | 1 | Sümeyye Gültekin | [#79](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/79) / REQ-CORE-107 | `2027-03-21` | `2027-04-05` | Açık |
| [#102](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/102) | Task | Run STT-bypass benchmark and record metrics for Tool-Use SLM (llama.cpp + GBNF) | 1 | Mehmet Ekin Yıldırım | [#79](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/79) / REQ-CORE-107 | `2027-03-21` | `2027-04-05` | Açık |
| [#103](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/103) | Task | Implement regex-free TieredIntentParser and run comparative benchmark | 3 | Mehmet Ekin Yıldırım | [#79](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/79) / REQ-CORE-107 | `2027-04-06` | `2027-04-30` | Açık |
| [#104](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/104) | Task | Publish comparative NLU benchmark report, recommend default settings profiles, and finalize ADR-0005 / ADR-0013 | 2 | Mehmet Ekin Yıldırım | [#79](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/79) / REQ-CORE-113 | `2027-05-01` | `2027-05-15` | Açık |
| [#107](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/107) | Task | Support per-step toggling and refined QGC confirmation modal UX | 3 | Bartu Özcan | [#33](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/33) / REQ-CORE-108 | `2026-11-21` | `2026-11-24` | Tamamlandı |
| [#109](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/109) | Bug | Missing vehicle capability and telemetry checks in VoiceCommand pre/post-conditions | 2 | Bartu Özcan | M#1 | `2026-11-30` | `2026-12-04` | Tamamlandı |
| [#110](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/110) | Bug | MoveCommand Offboard mode-switch window and distance tracking edge cases | 3 | Bartu Özcan | M#1 | `2026-12-01` | `2026-12-07` | Tamamlandı |
| [#111](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/111) | Bug | Missing upper safety bounds in CommandRegistry parameter validation | 2 | Bartu Özcan | M#1 | `2026-12-04` | `2026-12-08` | Tamamlandı |
| [#112](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/112) | Task | Return descriptive failure reasons from VoiceCommandInterface::checkPreCondition | 2 | Bartu Özcan | [#34](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/34) / REQ-CORE-018 | `2026-12-09` | `2026-12-13` | Tamamlandı |
| [#113](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/113) | Task | Add explicit cancellation/stop contract to VoiceCommandInterface | 3 | Bartu Özcan | [#34](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/34) / REQ-CORE-020 | `2026-12-10` | `2026-12-15` | Tamamlandı |
| [#114](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/114) | Task | Move parameter validation from CommandRegistry into Command subclasses and share typed parameter keys | 3 | Bartu Özcan | [#34](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/34) / REQ-CORE-004, REQ-CORE-007, REQ-CORE-009… | `2026-12-07` | `2026-12-13` | Tamamlandı |
| [#116](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/116) | Epic | Distributed Single-Swarm Control, P2P Gossip & Phase 1 Modes | - | Atanacak | M#2 | `2027-01-01` | `2027-02-15` | Açık |
| [#117](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/117) | Requirement | Multi-UAV SITL Simulation & Simple ROS 2 Offboard Joystick Bridge | - | Efe Çekiç | [#116](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/116) / REQ-CORE-091 | `2027-01-01` | `2027-01-14` | Açık |
| [#118](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/118) | Task | Build multi-UAV PX4 SITL Gazebo scene with uXRCE-DDS namespace/port isolation | 5 | Efe Çekiç | [#117](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/117) / REQ-CORE-091 | `2027-01-01` | `2027-01-09` | Açık |
| [#119](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/119) | Task | Implement simple ROS 2 (px4_msgs) Offboard velocity bridge and multi-UAV joystick test | 3 | Efe Çekiç | [#117](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/117) / REQ-CORE-091 | `2027-01-10` | `2027-01-14` | Açık |
| [#120](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/120) | Requirement | Leaderless P2P Gossip Network & Asynchronous Mode Synchronization | - | Atanacak | [#116](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/116) / REQ-CORE-023, REQ-CORE-029, REQ-CORE-039, REQ-CORE-041… | `2027-01-01` | `2027-01-25` | Açık |
| [#121](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/121) | Task | Define swarm_msgs ROS 2 interface contracts and async C++ manager node skeleton | 2 | Efe Çekiç | [#120](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/120) / REQ-CORE-023, REQ-CORE-029, REQ-CORE-039… | `2027-01-01` | `2027-01-04` | Açık |
| [#122](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/122) | Task | Implement P2P gossip messaging and asynchronous local neighbor table | 3 | Atanacak | [#120](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/120) / REQ-CORE-023, REQ-CORE-024, REQ-CORE-025, REQ-CORE-027 | `2027-01-05` | `2027-01-11` | Açık |
| [#123](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/123) | Task | Implement logical-clock asynchronous distributed mode synchronization | 3 | Atanacak | [#120](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/120) / REQ-CORE-028, REQ-CORE-039, REQ-CORE-041, REQ-CORE-099 | `2027-01-12` | `2027-01-18` | Açık |
| [#124](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/124) | Task | Implement peer timeout pruning, isolated-node fail-safe, and gossip SITL tests | 3 | Atanacak | [#120](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/120) / REQ-CORE-026, REQ-CORE-029 | `2027-01-19` | `2027-01-25` | Açık |
| [#125](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/125) | Requirement | C++ Distributed MPC (DMPC) Controller & Inter-UAV Collision Avoidance | - | Atanacak | [#116](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/116) / REQ-CORE-030, REQ-CORE-091, REQ-CORE-096 | `2027-01-05` | `2027-02-05` | Açık |
| [#126](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/126) | Task | Implement C++ DMPC state-space model (first-order acceleration lag) and QP solver core | 5 | Atanacak | [#125](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/125) / REQ-CORE-092, REQ-CORE-093 | `2027-01-05` | `2027-01-16` | Açık |
| [#127](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/127) | Task | Implement parametric mode-dependent cost function and async 10-20 Hz px4_msgs Offboard loop | 3 | Atanacak | [#125](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/125) / REQ-CORE-091, REQ-CORE-096 | `2027-01-17` | `2027-01-24` | Açık |
| [#128](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/128) | Task | Integrate gossip N-step trajectory sharing and inter-UAV collision avoidance constraints | 5 | Atanacak | [#125](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/125) / REQ-CORE-030, REQ-CORE-094, REQ-CORE-095 | `2027-01-25` | `2027-02-05` | Açık |
| [#129](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/129) | Requirement | Phase 1 Swarm Flight Modes, Geometric Formations & End-to-End Integration | - | Atanacak | [#116](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/116) / REQ-CORE-032, REQ-CORE-034, REQ-CORE-035, REQ-CORE-097… | `2027-01-12` | `2027-02-15` | Açık |
| [#130](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/130) | Task | Implement T_sync synchronous Takeoff, Hold, Land and swarm mode state machine | 3 | Atanacak | [#129](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/129) / REQ-CORE-099, REQ-CORE-100 | `2027-01-12` | `2027-01-20` | Açık |
| [#131](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/131) | Task | Implement 6 geometric formation graphs, Cohesion, and Joystick Control reference generators | 5 | Atanacak | [#129](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/129) / REQ-CORE-032, REQ-CORE-034, REQ-CORE-035, REQ-CORE-097… | `2027-01-21` | `2027-02-03` | Açık |
| [#132](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/132) | Task | Integrate Phase 1 Swarm stack and run multi-UAV SITL end-to-end acceptance test | 5 | Atanacak | [#129](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/129) / REQ-CORE-091, REQ-CORE-100 | `2027-02-06` | `2027-02-15` | Açık |
| [#133](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/133) | Requirement | GCS-to-Swarm MAVLink Bridge, Map Visualization & Telemetry Panel | - | Atanacak | [#116](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/116) / REQ-CORE-033, REQ-CORE-036, REQ-CORE-040, REQ-CORE-049… | `2027-01-12` | `2027-02-08` | Açık |
| [#134](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/134) | Task | Define custom MAVLink swarm messages, onboard C++ ROS 2 bridge, and QGC SwarmManager telemetry model | 3 | Atanacak | [#133](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/133) / REQ-CORE-051 | `2027-01-12` | `2027-01-22` | Açık |
| [#135](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/135) | Task | Implement QGC swarm map visualization, mode/formation controls, and joystick velocity dispatch UI | 5 | Atanacak | [#133](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/133) / REQ-CORE-033, REQ-CORE-036, REQ-CORE-040, REQ-CORE-049… | `2027-01-23` | `2027-02-08` | Açık |
| [#136](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/136) | Epic | Swarm External Obstacle Avoidance, Autonomous Missions & Dynamic Sub-Swarms (Phase 2) | - | Atanacak | REQ-CORE-031 | `2027-02-16` | `2027-04-30` | Açık |
| [#137](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/137) | Requirement | External Obstacle Perception (LiDAR & Depth Camera) & DMPC Avoidance | - | Mehmet Ekin Yıldırım | [#136](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/136) / REQ-CORE-031 | `2027-02-16` | `2027-03-18` | Açık |
| [#138](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/138) | Task | Build obstacle SITL world and externally configurable LiDAR & Depth Camera perception backends | 5 | Atanacak | [#137](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/137) / REQ-CORE-031 | `2027-02-16` | `2027-03-03` | Açık |
| [#139](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/139) | Task | Integrate real-time obstacle constraints (>= 2.5 m) into C++ DMPC and validate in SITL | 5 | Atanacak | [#137](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/137) / REQ-CORE-031 | `2027-03-04` | `2027-03-18` | Açık |
| [#140](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/140) | Requirement | Swarm Waypoint Path Planning & CBBA Distributed Area Scan | - | Atanacak | [#136](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/136) / REQ-CORE-037, REQ-CORE-038, REQ-CORE-046, REQ-CORE-048 | `2027-03-10` | `2027-04-20` | Açık |
| [#141](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/141) | Task | Implement QGC swarm waypoint planning and Mission - Path Planning execution mode | 5 | Atanacak | [#140](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/140) / REQ-CORE-037, REQ-CORE-038 | `2027-03-10` | `2027-03-26` | Açık |
| [#142](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/142) | Task | Implement CBBA distributed area partitioning and Mission - Area Scan executor | 5 | Atanacak | [#140](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/140) / REQ-CORE-047, REQ-CORE-048 | `2027-03-27` | `2027-04-15` | Açık |
| [#143](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/143) | Task | Implement QGC polygon scan-area drawing, assignment, and coverage visualization UI | 3 | Atanacak | [#140](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/140) / REQ-CORE-046 | `2027-03-27` | `2027-04-12` | Açık |
| [#144](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/144) | Requirement | Leaderless Dynamic Sub-Swarms (Split/Merge) & Advanced Fail-Safe | - | Atanacak | [#136](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/136) / REQ-CORE-042, REQ-CORE-045, REQ-CORE-052, REQ-CORE-053… | `2027-03-19` | `2027-04-30` | Açık |
| [#145](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/145) | Task | Implement leaderless P2P sub-swarm Split/Merge protocol and QGC selection UI | 5 | Atanacak | [#144](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/144) / REQ-CORE-042, REQ-CORE-043, REQ-CORE-044, REQ-CORE-045 | `2027-03-19` | `2027-04-10` | Açık |
| [#146](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/146) | Task | Implement collision-free fail-safe separation, reformation (<= 2000 ms), and GCS link-loss fail-safe | 5 | Atanacak | [#144](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/144) / REQ-CORE-052, REQ-CORE-053, REQ-CORE-054, REQ-CORE-055 | `2027-04-11` | `2027-04-30` | Açık |
| [#147](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/147) | Epic | Voice-to-Swarm Command Integration (Phase 3) | - | Atanacak | M#6 | `2027-03-15` | `2027-05-15` | Açık |
| [#148](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/148) | Requirement | Voice Command Routing to Swarm Orchestration Layer | - | Atanacak | [#147](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/147) / M#6 | `2027-03-15` | `2027-05-15` | Açık |
| [#149](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/149) | Task | Generalize VoiceCommandInterface and QueueRunner with VoiceExecutionContext (Vehicle* + SwarmManager*) | 3 | Atanacak | [#148](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/148) / M#6 | `2027-03-15` | `2027-03-28` | Açık |
| [#150](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/150) | Task | Implement Phase 1 swarm voice commands (SetSwarmMode, SetFormation, Swarm Takeoff/Land/Hold) | 3 | Atanacak | [#148](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/148) / M#6 | `2027-03-29` | `2027-04-12` | Açık |
| [#151](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/151) | Task | Implement Phase 2 swarm voice commands (SplitSwarm, MergeSwarm, ScanArea, SelectedWaypoint) | 3 | Atanacak | [#148](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/148) / M#6 | `2027-04-20` | `2027-05-04` | Açık |
| [#152](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/152) | Task | End-to-end multi-UAV SITL verification of voice-controlled swarm operations | 3 | Atanacak | [#148](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/148) / M#6 | `2027-05-05` | `2027-05-15` | Açık |
| [#155](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/155) | Task | Add collapsible bottom-left voice command execution tracker panel | 3 | Bartu Özcan | [#34](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/34) / REQ-CORE-109 | `2026-12-08` | `2026-12-12` | Tamamlandı |
| [#156](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/156) | Epic | Local STT Multi-Engine Backends, Audio Preprocessing & Fine-Tuning (Phase 2) | - | Atanacak | REQ-CORE-112 | `2026-12-08` | `2027-02-28` | Açık |
| [#157](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/157) | Requirement | Bilingual UAV Audio Benchmark Dataset, Evaluation Harness & Comparative Benchmarking | - | Efe Çekiç, Aybars Tecimer, Mehmet Ekin Yıldırım | [#183](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/183) / REQ-CORE-078, REQ-CORE-081, REQ-CORE-111 | `2027-02-01` | `2027-05-15` | Açık |
| [#158](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/158) | Requirement | Audio Signal Preprocessing, Neural Noise Suppression & Whisper Decoding Optimization | - | Efe Çekiç | [#156](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/156) / REQ-CORE-004, REQ-CORE-005, REQ-CORE-006, REQ-CORE-007… | `2026-12-28` | `2027-01-22` | Açık |
| [#159](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/159) | Requirement | Multi-Engine Native C++ STT Backends (ONNX Runtime & Faster-Whisper / CTranslate2) | - | Bartu Özcan, Sümeyye Gültekin | [#156](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/156) / REQ-CORE-006, REQ-CORE-082, REQ-CORE-083, REQ-CORE-086… | `2027-01-06` | `2027-02-14` | Açık |
| [#160](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/160) | Requirement | UAV-Domain Whisper LoRA Fine-Tuning & Quantized Model Export | - | Aybars Tecimer | [#156](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/156) / REQ-CORE-006, REQ-CORE-081, REQ-CORE-082, REQ-CORE-083 | `2027-01-20` | `2027-02-14` | Açık |
| [#161](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/161) | Task | Create bilingual (TR/EN) UAV speech benchmark dataset (clean, noisy, domain & non-speech) | 3 | Aybars Tecimer | [#157](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/157) / REQ-CORE-078, REQ-CORE-081, REQ-CORE-111 | `2027-02-01` | `2027-03-07` | Açık |
| [#162](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/162) | Task | Implement standalone C++ SttBenchmark runner and metric reporter (NLU-bypass) | 3 | Efe Çekiç | [#157](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/157) / REQ-CORE-078, REQ-CORE-081, REQ-CORE-111 | `2027-02-15` | `2027-03-20` | Açık |
| [#163](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/163) | Task | Run baseline STT benchmark on current WhisperEngine (tiny, base, small, medium, large-v3-turbo) | 1 | Efe Çekiç | [#157](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/157) / REQ-CORE-078, REQ-CORE-081, REQ-CORE-111 | `2027-03-21` | `2027-04-05` | Açık |
| [#164](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/164) | Task | Audit existing DspNoiseFilter A/B impact and add RMS/peak audio normalization stage | 2 | Efe Çekiç | [#158](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/158) / REQ-CORE-004, REQ-CORE-005, REQ-CORE-006… | `2026-12-28` | `2027-01-03` | Açık |
| [#165](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/165) | Task | Integrate local neural VAD (Silero VAD) for silence trimming and non-speech rejection | 3 | Efe Çekiç | [#158](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/158) / REQ-CORE-004, REQ-CORE-007 | `2027-01-04` | `2027-01-12` | Açık |
| [#166](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/166) | Task | Implement RnNoiseFilter backend behind NoiseFilterInterface with 48 kHz pipeline and Settings selection | 3 | Efe Çekiç | [#158](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/158) / REQ-CORE-072 | `2027-01-08` | `2027-01-17` | Açık |
| [#167](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/167) | Task | Optimize WhisperEngine decoding parameters and no-speech / hallucination filtering | 2 | Efe Çekiç | [#158](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/158) / REQ-CORE-004, REQ-CORE-005, REQ-CORE-006… | `2027-01-16` | `2027-01-22` | Açık |
| [#168](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/168) | Task | Extend SttEngineType, SttEngineFactory, and SttModelResolver for CTranslate2 models | 2 | Sümeyye Gültekin | [#159](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/159) / REQ-CORE-006, REQ-CORE-082, REQ-CORE-083… | `2027-01-06` | `2027-01-12` | Tamamlandı |
| [#169](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/169) | Task | Implement FasterWhisperEngine (CTranslate2 C++ backend) behind SpeechToTextInterface | 5 | Sümeyye Gültekin | [#159](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/159) / REQ-CORE-089, REQ-CORE-090 | `2027-01-13` | `2027-02-02` | Açık |
| [#170](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/170) | Task | Implement OnnxSttEngine (ONNX Runtime / Sherpa-ONNX C++ backend) behind SpeechToTextInterface | 5 | Bartu Özcan | [#159](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/159) / REQ-CORE-089, REQ-CORE-090 | `2027-02-06` | `2027-02-14` | Tamamlandı |
| [#171](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/171) | Task | Build TR/EN UAV speech fine-tuning dataset (strictly disjoint from benchmark test set) | 3 | Aybars Tecimer | [#160](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/160) / REQ-CORE-006, REQ-CORE-081, REQ-CORE-082… | `2027-01-20` | `2027-01-31` | Açık |
| [#172](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/172) | Task | Fine-tune Whisper (small / large-v3-turbo) with LoRA on TR/EN UAV domain and export to GGML & CTranslate2 INT8 | 5 | Aybars Tecimer | [#160](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/160) / REQ-CORE-006, REQ-CORE-081, REQ-CORE-082… | `2027-02-01` | `2027-02-14` | Açık |
| [#173](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/173) | Task | Run comparative STT benchmark across WhisperEngine (baseline & fine-tuned), FasterWhisperEngine, and OnnxSttEngine | 2 | Efe Çekiç | [#157](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/157) / REQ-CORE-078, REQ-CORE-081, REQ-CORE-111 | `2027-04-06` | `2027-04-30` | Açık |
| [#174](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/174) | Task | Publish comparative STT benchmark report, recommend default settings profiles, and finalize ADR-0009 / ADR-0017 | 2 | Mehmet Ekin Yıldırım | [#157](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/157) / REQ-CORE-078, REQ-CORE-081, REQ-CORE-111 | `2027-05-01` | `2027-05-15` | Açık |
| [#175](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/175) | Bug | AudioDeviceManager fails to select default audio device on first launch, hiding Voice Command button | 2 | Bartu Özcan | [#30](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/30) / REQ-CORE-071, REQ-CORE-079 | `2026-12-01` | `2026-12-06` | Tamamlandı |
| [#177](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/177) | Bug | VoiceCommandQueueRunner crashes with QList::at out-of-range after step without post-condition | 1 | Bartu Özcan | [#30](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/30) / REQ-CORE-015, REQ-CORE-019 | `2026-12-04` | `2026-12-10` | Tamamlandı |
| [#178](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/178) | Task | Migrate whisper.cpp from git submodule to CPM (CMake Package Manager) | 2 | Bartu Özcan | [#30](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/30) / REQ-CORE-089, REQ-CORE-090 | `2026-12-04` | `2026-12-10` | Tamamlandı |
| [#182](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/182) | Task | Preparing System Architecture & Design Decisions | - | Bartu Özcan, Mehmet Ekin Yıldırım | - | `2026-12-10` | `2026-12-13` | Tamamlandı |
| [#183](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/183) | Epic | Bilingual UAV Speech & NLU Datasets, Comparative Benchmarking & Tiered Evaluation | - | Atanacak | M#7 | `2027-02-01` | `2027-05-15` | Açık |
| [#184](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/184) | Task | Implement NluModelManager and Voice Command Settings UI for model-driven NLU selection | 3 | Bartu Özcan | [#77](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/77) / REQ-CORE-101, REQ-CORE-102, REQ-CORE-103, REQ-CORE-113 | `2027-01-06` | `2027-01-12` | Tamamlandı |
| [#185](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/185) | Task | Refactor VoiceCommandManager into layered STT, NLU, PTT, Confirmation, and Execution services with dedicated worker threads | 5 | Bartu Özcan | [#76](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/76) / REQ-CORE-113 | `2026-12-17` | `2026-12-20` | Tamamlandı |
| [#187](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/187) | Task | Integrate shared CTranslate2 C++ via CMake (QGC::CTranslate2 / QGC_ENABLE_NLU_CT2) | 3 | Sümeyye Gültekin | [#80](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/80) / REQ-CORE-089, REQ-CORE-090, REQ-CORE-102 | `2027-01-26` | `2027-02-02` | Açık |
| [#188](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/188) | Task | Extend MissionIntent, NLU schemas (GLiNER2/DSL/GBNF), and GoalExpander for Swarm voice commands | 3 | Atanacak | [#148](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/148) / REQ-CORE-100 | `2027-03-15` | `2027-03-28` | Açık |
| [#190](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/190) | Task | Implement voice-controlled waypoint navigation and orbit execution with GoalExpander integration | 5 | Aybars Tecimer | [#78](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/78) / REQ-CORE-018, REQ-CORE-105 | `2026-12-27` | `2027-01-05` | Açık |
| [#193](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/193) | Task | Metadata-first STT language resolution cascade in SttModelResolver | - | Bartu Özcan | [#159](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/159) / REQ-CORE-006, REQ-CORE-082, REQ-CORE-083… | `2026-12-20` | `2026-12-26` | Açık |
| [#196](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/196) | Task | Add optional cross-platform GPU runtime installer component for local ML backends | 3 | Atanacak | [#80](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/80) / REQ-CORE-089, REQ-CORE-090, REQ-CORE-102 | `2027-02-02` | `2027-02-13` | Açık |
| [#197](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/197) | Task | Customize Ground Control Station UI theme and visual styling | 3 | Aybars Tecimer | M#4 | `2026-12-20` | `2026-12-27` | Açık |
| [#200](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/200) | Task | Cross-platform GCS release workflow (gcs/v*) and interactive STT model installer | 5 | Bartu Özcan | [#80](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Voice-Based-Control-on-UAV-s-with-Autonomous-Missions/issues/80) / REQ-CORE-103, REQ-CORE-104, REQ-CORE-106… | `2026-12-26` | `2026-12-26` | Açık |
