# CENG 407 Final Report

Çankaya University · Faculty of Engineering · Computer Engineering Department

**Project:** Interactive VR Simulation, Dryrun (formerly Workplace Studio)

**Course:** CENG 407, Innovative System Design and Development I · Version 1 · Fall 2026–2027 · 25 December 2026

**Team:** Hasan Durmuşoğlu (202111052), Alperen Kahveci (201911032), Erdinç Bartu Göker (202111054), Arif Kaan Yılmaz (202011027), Yusuf Çağlayan (202211016), Mehmet Yiğit İnci (202111067)

**Advisor:** Gül Tokdemir

[PDF version](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/wiki/files/CENG407_Final_Report_Dryrun.pdf) · [Project Report Appendix as a separate page](Project-Report-Appendix)

<details>
<summary>Contents, figures and tables</summary>

- [Abstract](#abstract)
- [Özet](#özet)
- [1. Introduction](#1-introduction)
  - [1.1 Project Background and Problem Statement](#11-project-background-and-problem-statement)
  - [1.2 Solution and Contribution](#12-solution-and-contribution)
  - [1.3 Objectives and Scope](#13-objectives-and-scope)
- [2. Literature Search](#2-literature-search)
  - [2.1 Simulation in Nursing Education](#21-simulation-in-nursing-education)
  - [2.2 Immersion and Instruction](#22-immersion-and-instruction)
  - [2.3 Authoring Tools](#23-authoring-tools)
  - [2.4 Comparison with Existing Products](#24-comparison-with-existing-products)
  - [2.5 Reconstruction from Images](#25-reconstruction-from-images)
- [3. Summary](#3-summary)
  - [3.1 Conceptual Solution](#31-conceptual-solution)
  - [3.2 Technology Used](#32-technology-used)
- [4. Software Requirements Specification](#4-software-requirements-specification)
  - [4.1 Purpose and Product Scope](#41-purpose-and-product-scope)
  - [4.2 Users and Use Cases](#42-users-and-use-cases)
  - [4.3 Assumptions and Dependencies](#43-assumptions-and-dependencies)
  - [4.4 Functional Requirements](#44-functional-requirements)
  - [4.5 External Interfaces](#45-external-interfaces)
  - [4.6 Performance and Software Quality](#46-performance-and-software-quality)
  - [4.7 Glossary and Design Constraints](#47-glossary-and-design-constraints)
- [5. Software Design Description](#5-software-design-description)
  - [5.1 Deployment and Architecture](#51-deployment-and-architecture)
  - [5.2 Project Data and Training Model](#52-project-data-and-training-model)
  - [5.3 Device Actions and Assessment](#53-device-actions-and-assessment)
  - [5.4 Design Decisions](#54-design-decisions)
  - [5.5 Use Case Realisation](#55-use-case-realisation)
  - [5.6 Interface Design](#56-interface-design)
  - [5.7 Nursing Skills Room](#57-nursing-skills-room)
  - [5.8 Cockpit Takeoff Lesson](#58-cockpit-takeoff-lesson)
  - [5.9 Authoring and Instructor Review](#59-authoring-and-instructor-review)
  - [5.10 Guidance, Speech and Data Transfers](#510-guidance-speech-and-data-transfers)
  - [5.11 Scene Generation from a Photograph](#511-scene-generation-from-a-photograph)
  - [5.12 Video Reconstruction and Walkable Geometry](#512-video-reconstruction-and-walkable-geometry)
- [6. Test Plan](#6-test-plan)
  - [6.1 Version Control and Test Scope](#61-version-control-and-test-scope)
  - [6.2 Features and Acceptance Criteria](#62-features-and-acceptance-criteria)
  - [6.3 Detailed Test Cases](#63-detailed-test-cases)
  - [6.4 Reconstruction Experiment Design](#64-reconstruction-experiment-design)
  - [6.5 Exit Criteria and Exclusions](#65-exit-criteria-and-exclusions)
- [7. Test Results](#7-test-results)
  - [7.1 Individual Checks and Release Results](#71-individual-checks-and-release-results)
  - [7.2 Coverage and Remaining Checks](#72-coverage-and-remaining-checks)
  - [7.3 Performance Measurements](#73-performance-measurements)
  - [7.4 Assessment Against the Display Target](#74-assessment-against-the-display-target)
  - [7.5 Camera Registration and Image Quality](#75-camera-registration-and-image-quality)
  - [7.6 Additional Coverage with a Second Recording](#76-additional-coverage-with-a-second-recording)
  - [7.7 Discussion of Findings](#77-discussion-of-findings)
  - [7.8 Exit Criteria and Known Problems](#78-exit-criteria-and-known-problems)
  - [7.9 Readiness for Demonstration](#79-readiness-for-demonstration)
- [8. Conclusions](#8-conclusions)
  - [8.1 Engineering Outcomes](#81-engineering-outcomes)
  - [8.2 Development Process](#82-development-process)
  - [8.3 Responsibilities and Risk Management](#83-responsibilities-and-risk-management)
  - [8.4 CENG 408 Evaluation Plan](#84-ceng-408-evaluation-plan)
- [Acknowledgement](#acknowledgement)
  - [Use of AI Tools](#use-of-ai-tools)
- [References](#references)
- [APPENDIX A: Mandatory Project Report Supplement Form](#appendix-a-mandatory-project-report-supplement-form)
  - [A.1 Basic Science, Mathematics, and Computer Engineering Foundations (PÇ2)](#a1-basic-science-mathematics-and-computer-engineering-foundations-pç2)
  - [A.2 Independent & Lifelong Learning — Newly Learned Tools and Techniques (PÇ4, PÇ11)](#a2-independent--lifelong-learning--newly-learned-tools-and-techniques-pç4-pç11)
  - [A.3 Changes to Proposed Techniques, Resources, and Tools (PÇ4)](#a3-changes-to-proposed-techniques-resources-and-tools-pç4)
  - [A.4 Limitations of Techniques, Resources, and Tools (PÇ4)](#a4-limitations-of-techniques-resources-and-tools-pç4)
  - [A.5 Addressing Future Requirements (PÇ3)](#a5-addressing-future-requirements-pç3)
  - [A.6 Realistic Constraints and Conditions (PÇ3)](#a6-realistic-constraints-and-conditions-pç3)
  - [A.7 Individual Team Member Contributions (PÇ8)](#a7-individual-team-member-contributions-pç8)

**Figures**

- [Figure 1 From workplace input to guided practice and assessment](#figure-1)
- [Figure 2 Desktop components, local files and optional services](#figure-2)
- [Figure 3 Step types and execution modes in the shared training model](#figure-3)
- [Figure 4 Dryrun home screen and recent scenes](#figure-4)
- [Figure 5 Nursing Skills Room with the bed lesson ready to start](#figure-5)
- [Figure 6 Guided cockpit checklist and highlighted control, 14 December build](#figure-6)
- [Figure 7 Exam result with two mistakes at the permitted limit, 14 December build](#figure-7)
- [Figure 8 Scene editor and device library](#figure-8)
- [Figure 9 Lesson editor with request box, target angle and exam switch](#figure-9)
- [Figure 10 First prototype with a depth-based surface](#figure-10)
- [Figure 11 Quick mode with a low-poly reconstruction of a living room](#figure-11)
- [Figure 12 Detailed reconstruction of the same living room with Claude and Blender](#figure-12)
- [Figure 13 Video processing from frame selection to a navigable project](#figure-13)
- [Figure 14 Camera registration in V2 and held-out PSNR for two pose sources](#figure-14)
- [Figure 15 Project milestones and planned demonstration on 28 December 2026](#figure-15)

**Tables**

- [Table 1 Project objectives](#table-1)
- [Table 2 Training products and reconstruction tools](#table-2)
- [Table 3 Technologies used in the desktop prototype and supporting tools](#table-3)
- [Table 4 Main use cases and outcomes](#table-4)
- [Table 5 Functional requirements and implementation status](#table-5)
- [Table 6 Non-functional requirements and verification approach](#table-6)
- [Table 7 Design decisions, alternatives and consequences](#table-7)
- [Table 8 Practice tasks for the eight device types in the library](#table-8)
- [Table 9 Data flows for local and optional online features](#table-9)
- [Table 10 Demonstration test cases and expected outcomes](#table-10)
- [Table 11 Verification records by date and component](#table-11)
- [Table 12 Performance measurements and test conditions](#table-12)
- [Table 13 Brush experiment with V2 alone and with V2 plus V3](#table-13)
- [Table 14 Progress against the six success criteria](#table-14)
- [Table 15 Team responsibilities during CENG 407](#table-15)
- [Table 16 Project risks and planned responses](#table-16)
- [Table 17 Planned work and evaluation measures for CENG 408](#table-17)
- [Table A1 Course topics applied in Dryrun](#table-a1)
- [Table A2 Independent learning and its application](#table-a2)
- [Table A3 Development changes and reasons, relative to the proposal](#table-a3)
- [Table A4 Technical limitations and design responses](#table-a4)
- [Table A5 Individual contributions and deliverables](#table-a5)

</details>

## Abstract

New employees often have limited access to the rooms and equipment they need for supervised practice. We developed Dryrun, formerly Workplace Studio, a Windows application that lets instructors create interactive training scenarios without programming. Instructors can import a 3D model, generate a scene from a photograph or reconstruct a room from a phone video. They can add equipment, define tasks and use the same scenario for guided practice and an exam without hints.

The default nursing room contains seven devices. Instructors can add a hand-rub dispenser from the library. A cockpit takeoff lesson uses the same training model. For video reconstruction, Dryrun estimates camera poses with COLMAP, trains a Gaussian splat model with Brush and builds a separate collision model for navigation.

In an early experiment on one recording, denser sampling with exhaustive matching increased the proportion of registered frames from 29.7% (38/128) to 64.6% (235/364). The current pipeline requires at least 70% registration. In CENG 408, we plan to evaluate learning outcomes, review the scenarios with a nursing educator and test the application on a virtual reality headset.

#### Key words

simulation-based training, nursing education, 3D reconstruction, Gaussian splatting, virtual reality

## Özet

Yeni çalışanlar, gözetim altında pratik yapmak için ihtiyaç duydukları ortamlara ve cihazlara her zaman erişemez. Bu sorunu ele almak için önceki adı Workplace Studio olan Dryrun adlı Windows uygulamasını geliştirdik. Dryrun, eğitmenlerin kod yazmadan etkileşimli eğitim senaryoları hazırlamasını sağlar. Eğitmenler hazır bir üç boyutlu modeli içe aktarabilir, tek bir fotoğraftan sahne oluşturabilir veya telefon videosundan bir odayı üç boyutlu olarak yeniden yapılandırabilir. Sahneye cihaz ekleyebilir, görevleri tanımlayabilir ve aynı senaryoyu hem rehberli alıştırmada hem de ipucu verilmeyen sınavda kullanabilirler.

Hemşirelik becerileri için hazırlanan odada yedi cihaz bulunur. Eğitmenler kütüphaneden el antiseptiği dispenseri ekleyebilir. Kokpitte kalkış eğitimi de aynı senaryo modelini kullanır. Dryrun, videodaki kamera konumlarını ve yönelimlerini COLMAP ile hesaplar, Brush ile bir Gaussian splat modeli eğitir ve oda içinde hareket için ayrı bir çarpışma modeli oluşturur.

Tek bir video kaydıyla yaptığımız ön deneyde tüm kare çiftlerini karşılaştırdık. Örnekleme sıklığını artırdığımızda kamera konumunu belirleyebildiğimiz karelerin oranı %29,7’den (38/128) %64,6’ya (235/364) yükseldi. Güncel uygulamada kabul eşiği %70’tir. CENG 408 kapsamında öğrenme çıktılarını değerlendirmeyi, senaryoları bir hemşirelik eğitmeniyle incelemeyi ve uygulamayı sanal gerçeklik gözlüğüyle sınamayı planlıyoruz.

#### Anahtar Kelimeler

simülasyon tabanlı eğitim, hemşirelik eğitimi, üç boyutlu yeniden yapılandırma, Gaussian splatting, sanal gerçeklik

## 1. Introduction

### 1.1 Project Background and Problem Statement

A nurse who starts work in an unfamiliar ward has to find the equipment, identify its controls and learn the order of operations. A colleague can demonstrate a procedure, but a busy ward may offer few chances to repeat it. A floor plan shows where a device is. It cannot show how the device responds when a learner uses the controls in the wrong order.

### 1.2 Solution and Contribution

We developed Dryrun at Çankaya University to let instructors turn a workplace model into an interactive lesson. An instructor places information points and equipment, specifies the expected actions and decides which steps count in an exam. The learner can practise with hints and repeat the task independently. The same lesson format supports a nursing room and an aircraft cockpit.

### 1.3 Objectives and Scope

Table 1 lists the objectives from our Product Vision and Scope document. CENG 407 covers the Windows prototype and the reconstruction experiments. CENG 408 will extend the prototype to a headset and evaluate it with users.

<a id="table-1"></a>

**Table 1.** Project objectives

| ID | Objective |
| --- | --- |
| O1 | Use photographs, video or existing 3D models to prepare training environments. |
| O2 | Let instructors organise areas, equipment, information points and lessons. |
| O3 | Support first-person exploration of accessible parts of a workplace. |
| O4 | Provide device interaction, guided practice and feedback on performance. |
| O5 | Reuse the same learning content on the desktop and a VR headset. |
| O6 | Preserve project data, document processing and make results traceable. |

**Project records:** [Product Vision and Scope](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/docs/wiki/Product-Vision-and-Scope.md#L59) · [Dryrun, 22 December 2026](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/README.md)

## 2. Literature Search

### 2.1 Simulation in Nursing Education

Our Literature and Technology Review of 15 November 2026 examined evidence for simulation in health education. Cook et al. found benefits from technology-enhanced simulation compared with no intervention [1]. In a review of 80 nursing studies, Foronda et al. found that most studies supported virtual simulation, while also identifying methodological gaps and potential bias [2].

In a randomised trial involving 42 nursing students, the group using a screen-based simulation achieved higher knowledge scores both immediately after training and two months later [3]. A meta-analysis of 20 trials with 2,063 nursing students reported gains in knowledge and self-efficacy. The pooled effect on skill performance did not reach statistical significance [4].

The distinction matters for Dryrun. Finishing a simulated task demonstrates that a learner satisfied its programmed rules. Whether the learner can transfer the skill to a real device remains an open question. We therefore report technical results separately from the planned evaluation of learning.

### 2.2 Immersion and Instruction

Makransky et al. observed that students in an immersive laboratory simulation reported greater presence but experienced higher cognitive load and learned less [5]. We began with a desktop interface so we could examine instructions and task logic before introducing headset controls. In guided mode, the interface highlights the current action and presents a short hint. The exam removes these cues.

### 2.3 Authoring Tools

A review of 29 studies on virtual reality authoring tools found limited use of established questionnaires and expert evaluators [6]. We plan to observe both instructors and learners. An instructor must be able to prepare a usable lesson, while a learner must be able to complete it. These tasks need separate measures of time, errors and usability.

### 2.4 Comparison with Existing Products

VR Builder represents a scenario through steps, behaviours, conditions and transitions [7]. In Dryrun, an instructor edits the lesson inside the desktop application. Table 2 compares the tools using their published descriptions [7]–[11]. We did not conduct a comparative usability trial.

<a id="table-2"></a>

**Table 2.** Training products and reconstruction tools

| Product or tool | Published capability | Relationship to Dryrun |
| --- | --- | --- |
| UbiSim [8] | Nursing simulations with an instructor-facing editor. | Dryrun can use an instructor’s own room and supports other domains. |
| Oxford Medical Simulation [9] | Clinical scenarios on a screen or headset. | Both support desktop simulation. Dryrun focuses on equipment orientation. Headset support is planned. |
| VR Builder [7] | Step-based authoring in the Unity Editor. | Instructors edit Dryrun lessons without opening Unity. |
| COLMAP [10] and Brush [11] | Camera estimation and Gaussian splat training. | Dryrun connects these tools to scene scaling, collision detection and lesson authoring. |

### 2.5 Reconstruction from Images

Structure from motion (SfM) estimates camera poses and sparse 3D points from overlapping views [10]. Plain walls, reflections and limited overlap make registration difficult [12]. Global SfM estimates poses jointly [13]. Our video pipeline uses this approach after feature matching.

NeRF [14] and 3D Gaussian splatting [15] synthesise new views. A rendered floor can look solid while offering no collision surface. SuGaR extracts a mesh from Gaussians [16]. We instead build a separate collision model. Learned approaches include DUSt3R [17] and VGGT [18]. We compared LingBot-Map [19] with COLMAP in Section 7.

For a single image, Depth Anything V2 supplies depth estimates [20] and Qwen2.5-VL identifies visible objects [21]. Together they guide the placement of objects in a reconstructed scene. An instructor must review the geometry hidden from the camera.

## 3. Summary

### 3.1 Conceptual Solution

Figure 1 shows the three ways to create a project. An instructor imports a GLB model, builds a scene from a photograph or reconstructs a room from video. Each route produces a project that the instructor can inspect, edit and save. The learner opens that project to explore the scene, practise a task or take an exam.

![From workplace input to guided practice and assessment](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/wiki/images/final-report/figure-01.png)

<a id="figure-1"></a>

**Figure 1.** From workplace input to guided practice and assessment

### 3.2 Technology Used

Table 3 summarises the implementation. Unity loads glTF models at runtime through glTFast [22]. For CENG 408, we plan to use the XR Interaction Toolkit [23] and OpenXR [24]. Godot also supports OpenXR [25]. Continuing with Unity lets us reuse the device controls, tests and rendering code. We use GLB, the binary form of glTF 2.0 [26], for model exchange.

<a id="table-3"></a>

**Table 3.** Technologies used in the desktop prototype and supporting tools

| Component | Technologies |
| --- | --- |
| Desktop | Unity 6000.6.7f1, C#, UI Toolkit, Universal Render Pipeline, glTFast 6.19.0 |
| Early web editor | React, TypeScript, Vite and Babylon.js |
| Scene engine | Python 3.12, PyTorch, FastAPI and Ollama |
| Photo processing | Depth Anything V2, Qwen2.5-VL 3B, Claude and Blender 5.2 |
| Video processing | OpenCV, COLMAP 4.2.1, Brush 0.3.0 and NumPy |
| Piko assistant | Gemini API, Piper, Kokoro and whisper.cpp |
| Verification | .NET core checks, Unity Test Framework, Python unittest and Node.js |

## 4. Software Requirements Specification

### 4.1 Purpose and Product Scope

This specification defines the behaviour that instructors, learners and the project team can check in the CENG 407 prototype. It covers local scene preparation, lesson authoring, equipment practice and assessment. The two roles describe how people use the application. They do not require separate user accounts.

### 4.2 Users and Use Cases

An instructor knows the target procedure and approves the content. A learner can use a keyboard and mouse to move, inspect points and operate devices. Table 4 connects each role to an observable outcome.

<a id="table-4"></a>

**Table 4.** Main use cases and outcomes

| ID | Actor | Action | Outcome |
| --- | --- | --- | --- |
| UC1 | Instructor | Import a model or create a scene from a photo or video. | A project appears in the library. |
| UC2 | Instructor | Add areas, points, videos and devices. | The saved scene retains the content. |
| UC3 | Instructor | Write or revise a scenario and select exam steps. | The instructor approves the steps. |
| UC4 | Learner | Walk through the room and open points. | The learner can inspect the equipment. |
| UC5 | Learner | Follow the guided task. | The system checks actions and gives hints. |
| UC6 | Learner | Complete an exam without hints. | A result shows errors and the outcome. |
| UC7 | Learner | Ask Piko a question or request navigation. | Piko replies or moves to the requested point. |

### 4.3 Assumptions and Dependencies

The application runs on Windows. Ready-made scenes and local models can be used independently of the optional scene engine. The engine requires a separate installation, an NVIDIA graphics card and approximately 18 GB of disk space. A microphone is needed for speech input. Online functions depend on the provider and available credentials.

### 4.4 Functional Requirements

Table 5 links each requirement to the objectives in Table 1. “Implemented” indicates that the named code path exists and the project records contain a check or demonstration. User evaluation and tests on a second installation remain separate tasks.

<a id="table-5"></a>

**Table 5.** Functional requirements and implementation status

| ID | The system shall… | Goal | CENG 407 status |
| --- | --- | --- | --- |
| FR1 | Check the size, structure and hash of an imported GLB file. | O1, O6 | Implemented |
| FR2 | Generate a scene from one photograph. | O1 | Implemented with the scene engine |
| FR3 | Reconstruct a walkable scene from a phone video. | O1, O3 | Implemented on a limited set of rooms |
| FR4 | Create, edit and order areas and points, and attach video. | O2 | Implemented |
| FR5 | Place, move and remove library devices. | O2, O4 | Implemented |
| FR6 | Support device, visit, narration and question steps. | O2, O4 | Implemented |
| FR7 | Present a draft for instructor approval before applying it. | O2 | Implemented with Gemini |
| FR8 | Allow collision-aware walking and free inspection. | O3 | Implemented. Quality depends on geometry. |
| FR9 | Simulate device states and reject invalid actions. | O4 | Eight library device types and a cockpit task |
| FR10 | Run an exam without hints and report the result. | O4 | Implemented |
| FR11 | Save, reopen, rename and recover projects. | O6 | Implemented |
| FR12 | Provide spoken guidance in English and Turkish. | O4 | Implemented. Recent changes need retesting. |
| FR13 | Retain learner results for later instructor review. | O4, O6 | Planned. Current results last for one session. |
| FR14 | Run a shared scenario on a VR headset. | O5 | Planned for CENG 408 |

### 4.5 External Interfaces

The editor reads GLB files and passes photographs or MP4 and MOV videos to a Python process. Each progress message is a JSON object on a separate line. The player loads the resulting assets from the project folder. Section 5 identifies the data used by external services.

### 4.6 Performance and Software Quality

Table 6 defines the operating conditions for the prototype. We measure desktop performance separately for modelled and captured rooms. A 60 frames per second (FPS) target allows about 16.7 ms per frame. Section 7 reports the available measurements.

<a id="table-6"></a>

**Table 6.** Non-functional requirements and verification approach

| ID | Requirement | Design response or verification |
| --- | --- | --- |
| NFR1 | Offline operation | Open prepared scenes, run lessons and calculate results locally. Install local voice resources before offline use. |
| NFR2 | Display performance | Target 60 FPS on desktop. Record the scene, hardware and graphics settings when measuring performance. |
| NFR3 | Project recovery | Replace project files atomically, retain the previous version and keep deleted scenes in the trash for 30 days. |
| NFR4 | Credential storage | Protect keys saved through the application with Windows Data Protection API (DPAPI). Keep credentials outside the project. |
| NFR5 | Testability | Compile the training rules and device logic separately from Unity and exercise them with automated checks. |
| NFR6 | Interface clarity | Provide visible keyboard focus, light and dark themes, reduced motion and a clear primary action. |

### 4.7 Glossary and Design Constraints

A scene contains a model, the initial view, areas, devices and information points. A point, also called a hotspot, associates text, a view or a video with a location. A scenario is a set of actions and questions. An attempt is one execution of that scenario in practice or exam mode.

The editor stores project data in JavaScript Object Notation (JSON). The desktop player reads local files and validates references to assets. Instructors must review the scale, floor and accessible parts of each scene before it is used in a lesson. A simulation result describes an attempt within the application and carries no professional certification.

Dryrun stores mesh models in binary glTF (GLB) files. A reconstructed room can also include a Polygon File Format (PLY) file that stores the Gaussian splats. The graphics processing unit (GPU) renders the scene through Unity’s Universal Render Pipeline (URP).

## 5. Software Design Description

### 5.1 Deployment and Architecture

The Windows application owns the active scene and starts the optional engine as a child process. Figure 2 shows how the application, files and supporting services interact. Core contains the project model, validation, device state and scoring rules. Runtime handles Unity rendering, input, sound, camera motion and the user interface.

![Desktop components, local files and optional services](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/wiki/images/final-report/figure-02.png)

<a id="figure-2"></a>

**Figure 2.** Desktop components, local files and optional services

A scene session creates the lesson runner, Piko and the item picker when the scene opens. It releases these components in reverse order when the scene closes. Nursing and Cockpit content packs supply their own actions and rules. For example, the nursing pack checks hand hygiene, while the cockpit pack defines a takeoff checklist.

If a scene build fails, the application reports the error and the instructor can reopen an existing project. Separating reconstruction from playback allows the learner to reuse a finished scene without rerunning the image models.

**Project records:** [Architecture](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/PROJECT_ARCHITECTURE.md) · [Core interfaces](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/Assets/_Project/Desktop/Core/README.md) · [Engine interface](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/Assets/_Project/Desktop/Core/SceneEngine.cs)

### 5.2 Project Data and Training Model

Each project has a project.json file and an assets folder. The file stores the title, views, areas, points, equipment and lessons. Asset filenames include a SHA-256 hash so the loader can detect a mismatch. Version 1 projects are converted when opened. New projects use version 2. A coordinate adapter translates between glTF and Unity while preserving the original file coordinates.

A project supports up to 32 areas, 100 points, 64 devices and 32 lessons. Each lesson has 1–64 steps. Figure 3 shows the four step types. A question offers two to four choices. The instructor chooses whether steps must follow a fixed order and sets the number of mistakes allowed.

![Step types and execution modes in the shared training model](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/wiki/images/final-report/figure-03.png)

<a id="figure-3"></a>

**Figure 3.** Step types and execution modes in the shared training model

### 5.3 Device Actions and Assessment

A device validates a command against its current state before changing that state. An infusion pump rejects a start command with an open door. A flowmeter cannot be disconnected while gas is flowing in the simulation. The lesson runner receives events for accepted and refused commands.

An exam requires the learner to complete the sequence. Only marked steps contribute to the exam score. The runner compares the recorded mistakes with the instructor’s threshold. A learner progressing from 15° to 30° towards a 45° target can continue without a penalty for the intermediate values. The same rule engine evaluates every attempt.

**Project records:** [Content limits](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/Assets/_Project/Desktop/Core/TrainingValidation.cs) · [Lesson execution](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/Assets/_Project/Desktop/Core/TrainingRun.cs)

### 5.4 Design Decisions

Table 7 records the choices behind the current design. We kept the browser prototype as a reference and moved the main application to the desktop in November. The desktop version can read large local files, start the reconstruction tools and reuse existing Unity components.

<a id="table-7"></a>

**Table 7.** Design decisions, alternatives and consequences

| Decision | Alternative considered | Reason and consequence |
| --- | --- | --- |
| Unity desktop client | WebGL and a React/Babylon.js editor | Direct access to local files and processing tools simplifies scene loading. Installation is required. |
| Engine-independent rules | Unity scene scripts | Core checks run outside Unity. Rendering and input need adapters. |
| Lessons stored in JSON | Prefabs or ScriptableObjects | Instructors can edit a scenario in the application. The loader must validate references and versions. |
| Shared lesson format | Separate bed and cockpit systems | The same editor and scoring rules work across domains. Each pack supplies its own commands. |
| Splats for appearance and voxels for collision | Direct navigation on a splat model | The collision grid provides surfaces for movement. Its accuracy depends on coverage and resolution. |
| Instructor approval and deterministic scoring | Automated decisions by a language model | The instructor controls content and can explain the exam outcome. Drafts require review. |

### 5.5 Use Case Realisation

In UC3, the instructor selects a bed, sets a target and marks the step for assessment. The editor checks that the selected device supports the action, then saves its identifier and target. In UC5 and UC6, the same identifier connects a handset event to the active step. The runner compares the reported angle with the target and updates the lesson. Guided practice shows the next action. The exam withholds the hint and reports the outcome at the end.

### 5.6 Interface Design

The home screen in Figure 4 presents recent scenes and the Create scene action. The library combines supplied scenes and local projects. An instructor can rename, delete or restore saved projects.

![Dryrun home screen and recent scenes](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/wiki/images/final-report/figure-04.jpg)

<a id="figure-4"></a>

**Figure 4.** Dryrun home screen and recent scenes

Inside the room, the learner uses the mouse and WASD keys to move. Nearby points are grouped on screen. Figure 5 shows the starting card for the bed lesson and the controls for switching between exploration and editing.

![Nursing Skills Room with the bed lesson ready to start](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/wiki/images/final-report/figure-05.jpg)

<a id="figure-5"></a>

**Figure 5.** Nursing Skills Room with the bed lesson ready to start

### 5.7 Nursing Skills Room

We modelled the room and its equipment in Blender. The supplied project contains seven interactive devices. Instructors can add an eighth device, the hand-rub dispenser, from the library. Table 8 describes the practice tasks. The numeric targets belong to these simulated exercises and require review by a nursing educator before classroom use.

<a id="table-8"></a>

**Table 8.** Practice tasks for the eight device types in the library

| Device | Practice task in the simulation |
| --- | --- |
| Patient bed | Clean hands, lock the brake, close the curtain, raise the bed, set the backrest to 30°, lower the bed and reopen the curtain. |
| Infusion pump | Switch on, open the door, load the set, close the door, set the simulated rate to 100 mL/h and start the pump. |
| Patient monitor | Clean hands, start the alarm demonstration, identify the abnormal value, silence the alarm and restore the display. |
| Nurse call | Answer a simulated call and check the response time. |
| Oxygen flowmeter | Connect the flowmeter and cannula, set 2 L/min and check the position of the ball. |
| Waste containers | Sort six or seven items selected from a set of 24 into general, medical and sharps containers [27]. |
| Blood pressure unit | Clean hands, wrap the cuff, take a simulated reading, interpret its range and remove the cuff. |
| Hand-rub dispenser | Use the dispenser and answer three questions about when to perform hand hygiene. |

The short “Adjust the bed backrest” lesson and the full bed preparation exercise serve different purposes. The short lesson isolates a single target angle. The longer exercise checks the order of actions, including prerequisites and the final state of the bed.

**Project records:** [Supplied equipment](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/desktop-content/nursing-room/project-template.json) · [Room guide](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/docs/NURSING_ROOM.md) · [Practice rules](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/Assets/_Project/Desktop/Core/EquipmentPracticeGuide.cs)

### 5.8 Cockpit Takeoff Lesson

The cockpit tests whether the same lesson model can represent a task outside nursing. The learner follows a 12-step checklist, accelerates along the runway and pulls the yoke at 55 knots. The flight path follows a fixed time function. Dryrun draws the instrument faces with the same angle formulas that drive their needles.

Figure 6 shows the cue on the next control. During the exam the learner follows the same sequence without the checklist hints. Figure 7 shows a pass with two recorded mistakes, the maximum allowed for this scenario.

![Guided cockpit checklist and highlighted control, 14 December build](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/wiki/images/final-report/figure-06.jpg)

<a id="figure-6"></a>

**Figure 6.** Guided cockpit checklist and highlighted control, 14 December build

![Exam result with two mistakes at the permitted limit, 14 December build](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/wiki/images/final-report/figure-07.jpg)

<a id="figure-7"></a>

**Figure 7.** Exam result with two mistakes at the permitted limit, 14 December build

**Project records:** [Takeoff checklist](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/Assets/_Project/Desktop/Core/CockpitChecklist.cs) · [Cockpit release record](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/docs/CHANGES_COCKPIT_TAKEOFF_2026_12_14.md)

### 5.9 Authoring and Instructor Review

An instructor clicks a surface to add a point or chooses a device from the library in Figure 8. A blue preview indicates a valid position and a red preview marks an invalid placement. The left panel lists the devices already in the room.

![Scene editor and device library](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/wiki/images/final-report/figure-08.jpg)

<a id="figure-8"></a>

**Figure 8.** Scene editor and device library

In Figure 9 the instructor can edit a step, select it for the exam and set the mistake allowance. Gemini can draft steps. Dryrun checks them against the scene, then the instructor reviews the changes before applying them.

![Lesson editor with request box, target angle and exam switch](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/wiki/images/final-report/figure-09.jpg)

<a id="figure-9"></a>

**Figure 9.** Lesson editor with request box, target angle and exam switch

### 5.10 Guidance, Speech and Data Transfers

Piko can guide the learner to an information point, read a step and offer a hint after repeated mistakes. A request such as “Take me to the infusion pump” can be resolved locally. Open questions may use Gemini. The conversational quiz and the scored device exam have separate rules. During an exam, the guide stops giving hints.

The application downloads local speech tools at first launch. With the necessary models installed, Piper synthesises speech and whisper.cpp transcribes audio locally. Table 9 lists the conditions under which data can leave the computer. A configured online provider may be available through saved settings or the environment.

<a id="table-9"></a>

**Table 9.** Data flows for local and optional online features

| Function | Destination | Data and conditions |
| --- | --- | --- |
| Core practice and scoring | Local computer | Movement, equipment state and exam scoring run locally. Network services below are separate. |
| Speech input | Local or Gemini | If local recognition is unavailable and a Gemini key is configured, a recorded audio clip can be sent for transcription. |
| Speech output | Local or Gemini | When a suitable local voice is unavailable, Gemini can receive the text for speech synthesis if a key is configured. |
| Chat and lesson drafts | Google Gemini | A chat may include conversation and point text. Drafts include the request, actions, devices and points. Revisions can include steps, hints, exam flags, questions, choices and correct answers. |
| Quick photo mode | Local, Gemini or Claude | If the online director is active, the chosen provider receives the image and request. It may also process scene and point text. |
| Detailed photo mode | Anthropic Claude | The service uses the photograph and modelling request. Revisions can include additional photos. |
| Video reconstruction | Local, optional Claude step | The video stays local. The optional finishing step uses rendered pictures of the room. |
| Linked video | YouTube | The player sends standard streaming requests when a linked video is played. |

**Project records:** [Speech input](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/Assets/_Project/Desktop/Runtime/GeminiSpeech.cs) · [Voices](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/Assets/_Project/Desktop/Runtime/PikoLocalVoice.cs) · [Editor requests](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/Assets/_Project/Desktop/Core/TrainingDraftPrompt.cs) · [Photo jobs](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/ai-scene-generator/web/jobs.py)

### 5.11 Scene Generation from a Photograph

The first prototype projected a photograph onto a depth surface. It preserved the view from the camera but broke apart as the learner moved. Figure 10 shows the resulting distortion.

![First prototype with a depth-based surface](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/wiki/images/final-report/figure-10.jpg)

<a id="figure-10"></a>

**Figure 10.** First prototype with a depth-based surface

The Quick mode in Figure 11 combines estimated depth with object recognition and places objects from a library of about 35 simple types. The original prototype screenshots in Figures 10–12 retain their Turkish hotspot labels.

![Quick mode with a low-poly reconstruction of a living room](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/wiki/images/final-report/figure-11.jpg)

<a id="figure-11"></a>

**Figure 11.** Quick mode with a low-poly reconstruction of a living room

Following supervisor feedback, we added the Detailed mode in Figure 12. It uses the same input as Figure 11. The exported living room contains 15 points in a 9.3 MB GLB file.

![Detailed reconstruction of the same living room with Claude and Blender](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/wiki/images/final-report/figure-12.jpg)

<a id="figure-12"></a>

**Figure 12.** Detailed reconstruction of the same living room with Claude and Blender

### 5.12 Video Reconstruction and Walkable Geometry

A single photograph leaves surfaces hidden behind furniture. Detailed mode uses a seven-stage Blender workflow covering form, colour, material, light, detail, atmosphere and camera placement. A separate bedroom example produced 361 objects, 63,848 triangles and a 7.2 MB file. These scenes require instructor review because unseen features are inferred.

Video offers views from several positions. Figure 13 shows the five local stages of the video pipeline. The reported processing time for one room was approximately 25 minutes. The engine selects up to 400 frames by motion and sharpness, estimates poses with COLMAP and runs Brush for 15,000 steps with a limit of 1.2 million Gaussians.

![Video processing from frame selection to a navigable project](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/wiki/images/final-report/figure-13.png)

<a id="figure-13"></a>

**Figure 13.** Video processing from frame selection to a navigable project

#### 5.12.1 Camera Path, Scale and Collision

Uniform time intervals left gaps during fast turns past plain walls. Sampling by motion reduces those gaps. The pipeline stops when fewer than 70% of the selected frames are registered. In a test recording, estimating focal length from image matches increased the reported peak signal-to-noise ratio (PSNR) on held-out frames from 22.8 to 25.0 dB.

The engine estimates the floor and assumes a camera height of 1.5 m to set scale. It aligns the walls with the scene axes and constructs a collision model from 10 cm cells. An optional finishing pass asks Claude to adjust colour and suggest points using rendered views. The team tested that pass with a simulated response.

**Project records:** [Photo examples](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/docs/ai-scene-generation/REPORT.md#L171) · [Video pipeline](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/ai-scene-generator/video2scene/pipeline.py) · [Pose checks](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/ai-scene-generator/video2scene/colmap.py#L127) · [Collision model](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/ai-scene-generator/video2scene/room.py)

## 6. Test Plan

### 6.1 Version Control and Test Scope

The version under review is interactive-piko-22-12-2026 at commit 8957e32, dated 22 December 2026. It includes the December desktop release and subsequent changes to Piko and equipment practice. The repository’s main branch held the November version at the reporting date. Every verification run should identify the tested commit, machine and installed tools.

The .NET test program exercises the Core rules independently of graphics. Unity tests load the room models and check navigation, device bindings and screens. Python tests use synthetic videos and simulated services to check engine behaviour. The automated desktop tour captures screenshots of the interface and cockpit controls.

### 6.2 Features and Acceptance Criteria

Table 10 specifies checks for the desktop demonstration. The expected outcomes define a pass for each case. The available execution records are reported separately in Section 7.

<a id="table-10"></a>

**Table 10.** Demonstration test cases and expected outcomes

| Case | Requirement | Procedure | Expected outcome |
| --- | --- | --- | --- |
| TC01 | FR1, FR11 | Import an approved GLB, save it and reopen the project. | The model loads with its saved views and matching asset hash. |
| TC02 | FR4–FR6 | Add a device, attach a point, save a lesson and reopen it. | The device and point references still resolve. |
| TC03 | FR9, FR10 | Run the bed exercise in both modes. Check a valid and an invalid sequence. | Practice gives guidance. The exam omits hints and applies the selected threshold. |
| TC04 | FR3, FR8 | Process a recording with insufficient camera coverage. | Below 70% registration the engine reports failure before training the model. |
| TC05 | FR7, NFR1 | Disconnect the online service and open a prepared lesson. | Local scoring remains available. The draft request cannot replace an approved lesson. |
| TC06 | FR12 | Compare local voice operation with a configuration lacking speech tools. | The selected speech path agrees with Table 9 and the installed resources. |

### 6.3 Detailed Test Cases

#### 6.3.1 TC03 Bed exercise and exam

Open a copy of the Nursing Skills Room and add the hand-rub dispenser from the library. Select the bed and create an ordered scenario with a hand hygiene step and a backrest target of 30°. Mark the assessed steps and set the permitted mistakes to zero. Start the guided lesson, complete the hygiene step and raise the backrest in 15° increments. Check that the intermediate setting does not count as a mistake.

Repeat in exam mode. Verify that no guidance identifies the next control. Attempt to use the bed before the hygiene step, then complete the task. Check that the error is recorded and exceeds the permitted count. Repeat in the correct order and compare the result cards. Restore the original lesson after the test.

#### 6.3.2 TC04 Insufficient camera coverage

Use an approved test recording or simulated registration output. Record the number of selected and registered frames. For a controlled test with 400 frames, 279 registrations must stop the job. At 280 registrations the ratio check should allow processing to continue. Inspect the engine messages and confirm that a failed job leaves the existing library intact.

### 6.4 Reconstruction Experiment Design

We recorded one room several times and labelled the recordings V1, V2 and V3. On a workstation with a 16 GB RTX 4060 Ti, we compared poses from LingBot-Map and COLMAP. Within each comparison we used the same images, Gaussian trainer, step count and random seed. We measured PSNR on held-out views. A higher value indicates closer agreement with the reference image.

### 6.5 Exit Criteria and Exclusions

Before a demonstration, the team should run the selected build on the presentation computer, verify the local lesson and save a complete record of the checks. The CENG 407 tests cover software behaviour. Headset comfort, expert review of nursing content and learning outcomes require separate evaluation in CENG 408.

## 7. Test Results

### 7.1 Individual Checks and Release Results

In November, the nursing room validation checked model bindings, device controls and floor support during walking. The December cockpit tour recorded instrument rendering and the exam result card. Table 11 preserves the distinction between earlier release checks and the two test runs recorded for this report on 25 December.

<a id="table-11"></a>

**Table 11.** Verification records by date and component

| Date | Scope | Recorded result | Evidence |
| --- | --- | --- | --- |
| 14 Nov 2026 | Nursing room, Core and Unity | 25 Core and 17 Unity checks passed | Room validation |
| 14 Dec 2026 | Cockpit, Core and Unity | 137 Core and 97 Unity checks passed | Cockpit release note |
| 20 Dec 2026¹ | December release summary | 222 Core checks and about 180 Unity tests passed | Repository README |
| 25 Dec 2026 | Web editor | 38 of 38 passed | Report test run |
| 25 Dec 2026 | Scene engine, 8 of 17 test files | 26 passed, 1 skipped | Report test run |

¹ The date identifies the README revision containing the summary. The exact execution date of the full suite was not recorded in the summary.

**Project records:** [Room validation](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/docs/NURSING_ROOM_VALIDATION_2026_11_14.md) · [Cockpit release](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/docs/CHANGES_COCKPIT_TAKEOFF_2026_12_14.md#L58) · [December summary](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/6f84b15/README.md)

### 7.2 Coverage and Remaining Checks

The nine remaining scene engine test files required packages that were unavailable on the reporting computer. The team did not repeat the three historical suites for the report. Counts from different releases overlap and cannot be added to obtain a total for the current build.

The changes to voice interaction and in-room practice on 21–22 December came after the release summary. The full suite and the demonstration cases in Table 10 still need a recorded run on the selected build. A successful web editor run verifies the earlier browser prototype.

### 7.3 Performance Measurements

The records in Table 12 cover three different workloads. The cockpit tour measures interactive rendering. Painting the instrument faces is a one-time operation. The Quick photo measurement covers generation of a saved project from a photograph.

<a id="table-12"></a>

**Table 12.** Performance measurements and test conditions

| Workload | Measurement | Condition |
| --- | --- | --- |
| Cockpit lesson | About 7 ms per frame | Automatic desktop tour on the developer’s computer |
| Painting 15 dial faces | 249 ms in total | Once when the cockpit opened |
| 1.2 million splats | About 57 FPS | One captured room |
| 1.5 million splats | About 44 FPS | Same captured room |
| Quick photo mode | 47.6 s | Laptop with 6 GB of graphics memory |

**Project records:** [Cockpit timings](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/docs/CHANGES_COCKPIT_TAKEOFF_2026_12_14.md#L61) · [Captured room](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/ai-scene-generator/video2scene/room.py#L18) · [Photo test](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/docs/ai-scene-generation/REPORT.md#L309)

### 7.4 Assessment Against the Display Target

The cockpit tour averaged about 7 ms per frame, within the 16.7 ms budget for 60 FPS. In the captured room, lowering the splat count from 1.5 million to 1.2 million raised the observed frame rate from about 44 to 57 FPS. The smaller model still fell about 3 FPS short of the NFR2 target. We kept the 1.2 million limit because the two versions appeared similar in that room.

The frame-rate records do not specify a common resolution, observation interval or hardware configuration for all measurements. A repeatable comparison should hold the view path, graphics settings and hardware constant and record frame times for the full run. The desktop results leave headset performance open.

### 7.5 Camera Registration and Image Quality

Figure 14 separates two experiments. The left panel compares sampling and matching strategies for V2. The right panel compares camera sources under the same Gaussian training settings within each recording.

![Camera registration in V2 and held-out PSNR for two pose sources](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/wiki/images/final-report/figure-14.png)

<a id="figure-14"></a>

**Figure 14.** Camera registration in V2 and held-out PSNR for two pose sources

#### 7.5.1 Registration Coverage

With exhaustive matching, increasing the sample from 128 to 364 frames raised the largest connected model from 38/128 (29.7%) to 235/364 (64.6%). On the same 364 frames, sequential matching registered 127 frames. Blur-aware sequential selection registered 115. The result depended on both sampling density and the choice of image pairs.

The V2 experiment preceded integration into Dryrun. Its best registration rate of 64.6% would fall below the 70% threshold used by the current video pipeline. We used the early results to investigate coverage and design the acceptance check.

#### 7.5.2 Held-Out Views

For V1, mean PSNR increased from 15.60 dB with LingBot-Map poses to 18.18 dB with COLMAP poses on five held-out views. For V2, the corresponding means were 12.90 and 14.67 dB on six held-out views. The Gaussian trainer excluded those images, although camera estimation could have used them. We did not have ground-truth camera positions.

**Project records:** [Experiment ledger](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/research/monocular-3d-reconstruction/technical/EXPERIMENTS.md) · [Registration rule](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/ai-scene-generator/video2scene/colmap.py#L127)

### 7.6 Additional Coverage with a Second Recording

For a separate Brush experiment, we combined V2 and V3 in one coordinate system. Table 13 compares the two runs at 12,000 training steps and a resolution of 768 pixels. The desktop video pipeline uses a separate 15,000-step configuration.

<a id="table-13"></a>

**Table 13.** Brush experiment with V2 alone and with V2 plus V3

| Metric | V2 | V2 + V3 |
| --- | --- | --- |
| Registered cameras | 235 | 339 |
| Training / test cameras | 211 / 24 | 305 / 34 |
| Gaussians | 851,504 | 1,199,999 |
| Training time | About 160 s | About 166 s |
| Mean PSNR on the same 24 V2 test images | 27.07 dB | 26.73 dB |

**Project records:** [339-camera model and training configuration](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/0cf4888/research/monocular-3d-reconstruction/MODEL_DEMO_TR.md#L25)

### 7.7 Discussion of Findings

Adding V3 improved visual coverage around the desk and bed. Mean PSNR on the same 24 V2 test images decreased by 0.34 dB. The additional recording captured areas that were missing from V2, while the ceiling and upper walls remained poorly reconstructed.

The 24-image comparison keeps the evaluation views fixed. It asks whether the additional recording improved the original views. It gives no direct measure of how accurately the newly visible surfaces were reconstructed. The earlier pose-source comparison used different splits and settings, so its PSNR values cannot be compared directly with Table 13.

These experiments led us to check registration coverage before training and to treat movement as a separate engineering problem. A sharp image gives little information about whether the floor supports the learner. The scale estimate and the collision grid need to be checked against measured distances and an agreed walking route in each new room.

### 7.8 Exit Criteria and Known Problems

Table 14 evaluates the success criteria defined in Product Vision and Scope. A technical demonstration establishes whether a feature runs under the stated conditions. The instructor and learner studies will assess whether people can use it independently.

<a id="table-14"></a>

**Table 14.** Progress against the six success criteria

| ID | Criterion | Evidence and remaining work |
| --- | --- | --- |
| SC1 | Prepare a usable environment from a capture. | Quick mode produced a validated project from one photo in 47.6 s (Table 12). An instructor still needs to review its suitability for a lesson. |
| SC2 | Create, save and reopen a lesson. | The nursing room test saves and reopens a bed lesson and checks its exam step. An instructor has yet to try the full workflow independently. |
| SC3 | Walk an agreed route through a room. | Partly met. Walking was checked in the hospital and nursing scenes. Captured rooms need a measured route and a collision check. |
| SC4 | Distinguish correct and incorrect equipment actions. | Demonstrated in guided practice and assessment. The runner records mistakes and displays an outcome. |
| SC5 | Use the same lesson on desktop and headset. | Pending. Headset interaction and testing are scheduled for CENG 408. |
| SC6 | Make processing location and failures clear. | Partly met. The engine reports errors. Notices about photo, voice and other online transfers need review. Server reconstruction is outside the current build. |

**Project records:** [Baseline criteria](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/docs/wiki/Product-Vision-and-Scope.md#L243) · [Nursing checks](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/docs/NURSING_ROOM_VALIDATION_2026_11_14.md) · [Save and reopen test](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/8957e32/desktop-tests/Program.cs#L172)

### 7.9 Readiness for Demonstration

The available evidence supports a supervised demonstration with prepared scenes. The newest work still needs integration and a full test run. The project does not yet retain learner accounts or attempt histories. Mirror reflections, windows and blank walls can disrupt reconstruction. The team has yet to verify a clean installation on another computer or evaluate the application with instructors and learners.

## 8. Conclusions

### 8.1 Engineering Outcomes

Dryrun connects scene preparation, equipment interaction and assessment in a single Windows application. An instructor can use an existing 3D asset or generate a scene, define device actions and inspect the result of an attempt. The nursing pilot and cockpit lesson show that the same step model can handle a target angle, an ordered checklist and questions across two domains.

The experiments identified a practical limitation of video reconstruction. Registering more frames can extend visual coverage, yet a learner still needs a reliable floor and consistent scale. The application checks registration, estimates scale and builds a separate collision grid. Measured routes and dimensions remain necessary to assess spatial accuracy.

### 8.2 Development Process

Figure 15 shows how we applied Agile and Lean practices. We merged features into dated releases and used feedback on each prototype to choose the next task. For example, after our supervisor reviewed the low-poly scenes, we kept Quick mode for rapid drafts and added Detailed mode for closer visual inspection. We also replaced separate lesson logic for the bed and cockpit with a shared editor and runner.

![Project milestones and planned demonstration on 28 December 2026](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/wiki/images/final-report/figure-15.png)

<a id="figure-15"></a>

**Figure 15.** Project milestones and planned demonstration on 28 December 2026

We renamed Workplace Studio to Dryrun on 19 December. The integrated video workflow became available on 20–21 December, earlier than anticipated in the December plan. Some project paths retain the earlier name.

### 8.3 Responsibilities and Risk Management

Table 15 summarises the responsibilities of the six team members. Appendix A.7 identifies their completed tasks and deliverables. We used repository history and project documents to describe contributions, including design, testing and documentation.

<a id="table-15"></a>

**Table 15.** Team responsibilities during CENG 407

| Team member | Student no. | Primary responsibilities |
| --- | --- | --- |
| Hasan Durmuşoğlu | 202111052 | Desktop migration, nursing room, Piko model and literature review |
| Alperen Kahveci | 201911032 | Bed scenarios, exams, Piko guidance and speech |
| Erdinç Bartu Göker | 202111054 | Equipment practice, device library and video playback |
| Arif Kaan Yılmaz | 202011027 | Gemini integration, navigation and quizzes |
| Yusuf Çağlayan | 202211016 | Web editor, reconstruction experiments and course documentation |
| Mehmet Yiğit İnci | 202111067 | Application architecture, scene engine, interface and cockpit lesson |

#### 8.3.1 Risks for the Demonstration and Next Release

Table 16 identifies the main risks and the action planned for each one. The first priority is to establish one reproducible build for the demonstration.

<a id="table-16"></a>

**Table 16.** Project risks and planned responses

| Risk | Response |
| --- | --- |
| Missing dependencies or slow hardware | Run the selected build on the presentation machine. Keep a prepared scene and a recorded demonstration available. |
| Differences between branches | Retest the selected commit, then merge the verified changes into main. |
| Online service failure | Demonstrate local content, guidance and scoring using installed resources. |
| Unreviewed nursing content | Obtain a nursing educator’s review before using the exercises with students. |
| Sensitive content in recordings | Use approved, de-identified inputs and keep original recordings outside the repository. |
| Poor performance in a headset | Measure modelled and captured scenes early. Use a lighter model when required. |

### 8.4 CENG 408 Evaluation Plan

The main questions are whether an instructor can build a usable scenario without assistance and whether learners retain what they practise. Table 17 carries forward the evaluation targets in the project proposal. The supervisor and team will confirm the headset, recruitment and schedule. Participant testing is conditional on the required university approvals.

<a id="table-17"></a>

**Table 17.** Planned work and evaluation measures for CENG 408

| Work area | Planned evidence |
| --- | --- |
| Integration | Verify one build on a clean computer and repeat the full test suite. Store attempts and provide an instructor results view. |
| VR delivery | Use OpenXR input to complete the bed scenario on one shared headset. Check legibility, navigation and agreement with the desktop scoring rules. |
| Performance | Target at least 72 FPS in VR. Profile frame times on the CPU and GPU, loading time and performance on modelled and captured scenes. |
| Spatial accuracy | Compare a known room dimension with the model, check floor and wall collisions and record route completion across several rooms. |
| Usability and comfort | Plan for at least ten students and one nursing instructor. Measure usability with the System Usability Scale (SUS) [28] and VR comfort with the Simulator Sickness Questionnaire (SSQ) [29]. |
| Learning outcomes | Compare simulation and traditional 2D materials using pre- and post-task measures of completion time, error count and confidence. Treat results as preliminary given the proposed sample size. |

## Acknowledgement

We thank our advisor, Gül Tokdemir, for reviewing the prototypes and helping us refine the level of visual detail needed in training environments.

### Use of AI Tools

The team used Claude Code, Gemini and OpenAI Codex to assist with parts of the implementation, testing, documentation and report preparation. Team members directed the work and are responsible for the report. Table 9 describes the services that the application can use during operation.

## References

[1] D. A. Cook et al., "Technology-enhanced simulation for health professions education: A systematic review and meta-analysis," JAMA, vol. 306, no. 9, pp. 978-988, 2011. doi: [10.1001/jama.2011.1234](https://doi.org/10.1001/jama.2011.1234)

[2] C. L. Foronda, M. Fernandez-Burgos, C. Nadeau, C. N. Kelley, and M. N. Henry, "Virtual simulation in nursing education: A systematic review spanning 1996 to 2018," Simulation in Healthcare, vol. 15, no. 1, pp. 46-54, 2020. doi: [10.1097/SIH.0000000000000411](https://doi.org/10.1097/SIH.0000000000000411)

[3] J. M. Padilha, P. P. Machado, A. Ribeiro, J. Ramos, and P. Costa, "Clinical virtual simulation in nursing education: Randomized controlled trial," Journal of Medical Internet Research, vol. 21, no. 3, e11529, 2019. doi: [10.2196/11529](https://doi.org/10.2196/11529)

[4] X. Li et al., "Effects of immersive virtual reality simulation on nursing students' learning outcomes: A systematic review and meta-analysis," Journal of Nursing Management, vol. 2026, article 4686851, 2026. doi: [10.1155/jonm/4686851](https://doi.org/10.1155/jonm/4686851)

[5] G. Makransky, T. S. Terkildsen, and R. E. Mayer, "Adding immersive virtual reality to a science lab simulation causes more presence but less learning," Learning and Instruction, vol. 60, pp. 225-236, 2019. doi: [10.1016/j.learninstruc.2017.12.007](https://doi.org/10.1016/j.learninstruc.2017.12.007)

[6] H. Coelho, P. Monteiro, G. Gonçalves, M. Melo, and M. Bessa, "Authoring tools for virtual reality experiences: A systematic review," Multimedia Tools and Applications, vol. 81, pp. 28037-28060, 2022. doi: [10.1007/s11042-022-12829-9](https://doi.org/10.1007/s11042-022-12829-9)

[7] MindPort, "VR Builder." https://github.com/MindPort-GmbH/VR-Builder (accessed Nov. 15, 2026)

[8] UbiSim, "Intuitive Editor." https://www.ubisimvr.com/intuitive-editor (accessed Nov. 15, 2026)

[9] Oxford Medical Simulation, "Platform." https://oxfordmedicalsimulation.com/en-gb/platform/ (accessed Nov. 15, 2026)

[10] J. L. Schönberger and J.-M. Frahm, "Structure-from-motion revisited," in Proc. IEEE Conf. Computer Vision and Pattern Recognition (CVPR), pp. 4104-4113, 2016.

[11] A. Brussee, "Brush: 3D reconstruction for all." https://github.com/ArthurBrussee/brush (version 0.3.0)

[12] COLMAP contributors, "Tutorial," COLMAP Documentation. https://colmap.github.io/tutorial.html (accessed Nov. 15, 2026)

[13] L. Pan, D. Baráth, M. Pollefeys, and J. L. Schönberger, "Global structure-from-motion revisited," in European Conference on Computer Vision (ECCV), 2024.

[14] B. Mildenhall, P. P. Srinivasan, M. Tancik, J. T. Barron, R. Ramamoorthi, and R. Ng, "NeRF: Representing scenes as neural radiance fields for view synthesis," in European Conference on Computer Vision (ECCV), 2020.

[15] B. Kerbl, G. Kopanas, T. Leimkühler, and G. Drettakis, "3D Gaussian splatting for real-time radiance field rendering," ACM Transactions on Graphics, vol. 42, no. 4, 2023.

[16] A. Guédon and V. Lepetit, "SuGaR: Surface-aligned Gaussian splatting for efficient 3D mesh reconstruction and high-quality mesh rendering," in Proc. IEEE/CVF CVPR, 2024.

[17] S. Wang, V. Leroy, Y. Cabon, B. Chidlovskii, and J. Revaud, "DUSt3R: Geometric 3D vision made easy," in Proc. IEEE/CVF CVPR, 2024.

[18] J. Wang, M. Chen, N. Karaev, A. Vedaldi, C. Rupprecht, and D. Novotny, "VGGT: Visual geometry grounded transformer," in Proc. IEEE/CVF CVPR, 2025.

[19] Robbyant, "LingBot-Map," source code, commit b9dd1b1. https://github.com/Robbyant/lingbot-map

[20] L. Yang et al., "Depth Anything V2," in Advances in Neural Information Processing Systems (NeurIPS), 2024. [arXiv:2406.09414](https://arxiv.org/abs/2406.09414)

[21] S. Bai et al., "Qwen2.5-VL technical report," [arXiv:2502.13923](https://arxiv.org/abs/2502.13923), 2025.

[22] Unity Technologies, "Unity glTFast documentation." https://docs.unity3d.com/Packages/com.unity.cloud.gltfast@6.0/manual/index.html (accessed Nov. 15, 2026)

[23] Unity Technologies, "XR Interaction Toolkit," version 3.0 documentation. https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@3.0/manual/index.html (accessed Nov. 15, 2026)

[24] The Khronos Group, "OpenXR." https://www.khronos.org/openxr/ (accessed Nov. 15, 2026)

[25] Godot Engine contributors, "Setting up XR," Godot Engine Documentation. https://docs.godotengine.org/en/stable/tutorials/xr/setting_up_xr.html (accessed Nov. 15, 2026)

[26] The Khronos 3D Formats Working Group, "glTF 2.0 specification." https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html (accessed Nov. 15, 2026)

[27] World Health Organization, "Health-care waste," fact sheet. https://www.who.int/news-room/fact-sheets/detail/health-care-waste/

[28] J. Brooke, "SUS: A quick and dirty usability scale," in Usability Evaluation in Industry, P. W. Jordan et al., Eds., pp. 189-194, 1996.

[29] R. S. Kennedy, N. E. Lane, K. S. Berbaum, and M. G. Lilienthal, "Simulator sickness questionnaire: An enhanced method for quantifying simulator sickness," The International Journal of Aviation Psychology, vol. 3, no. 3, pp. 203–220, 1993. doi: [10.1207/s15327108ijap0303_3](https://doi.org/10.1207/s15327108ijap0303_3)

## APPENDIX A: Mandatory Project Report Supplement Form

### A.1 Basic Science, Mathematics, and Computer Engineering Foundations (PÇ2)

> *Explain which topics you learned in your basic science, mathematics, and computer engineering courses you used in carrying out the project, and for what purpose (course, topic, purpose).*

Table A1 relates the topics we applied to the specific engineering decisions they supported.

<a id="table-a1"></a>

**Table A1.** Course topics applied in Dryrun

| Course | Topic | Purpose in the project |
| --- | --- | --- |
| MATH 205 Basic Linear Algebra | Vectors, matrices and changes of basis | Convert between glTF and Unity coordinates and align the floor and walls of a room. |
| MATH 157/158 Calculus | Functions, derivatives and smooth curves | Control camera motion and represent speed and height during takeoff. |
| PHYS 131 Physics I | Speed, acceleration and units | Express walking speed, distance and scripted aircraft motion in consistent units. |
| CENG 235 Probability and Statistics | Sampling, means and medians | Select video frames, summarise image quality and interpret results. |
| CENG 236 Numerical Analysis | Least squares and numerical error | Understand camera estimation and fit the scale and floor of a captured room. |
| CENG 218 Data Structures | Lists, hash tables, trees and grids | Organise areas, locate models by hash and store a collision grid. |
| CENG 383 Algorithms | Search, graphs and greedy selection | Analyse the image matching graph and group nearby points on screen. |
| CENG 241 Object-Oriented Programming | Classes, interfaces and events | Build scene components, content packs and device state models in C#. |
| CENG 328 Operating Systems | Processes, files and concurrency | Start the scene engine as a child process and safely replace project files. |
| CENG 393 Computer Networks | HTTP, timeouts and client-server communication | Handle Gemini requests and communication with the local web studio. |
| CENG 396 Software Engineering | Requirements, tests and version control | Trace features to objectives, separate layers and integrate work from branches. |
| CENG 481 Artificial Neural Networks | Training, loss and held-out data | Use depth and vision models and evaluate Gaussian reconstruction on held-out images. |

### A.2 Independent & Lifelong Learning — Newly Learned Tools and Techniques (PÇ4, PÇ11)

> *Explain the techniques, resources, and tools that were not previously learned in any course but learned and used for the project.*

Table A2 summarises the tools and methods we learned independently. We used documentation to build small working examples, then checked each technique on the project scenes.

<a id="table-a2"></a>

**Table A2.** Independent learning and its application

| Tool or method | Application | Learning resources |
| --- | --- | --- |
| Unity 6, UI Toolkit and URP | Windows interface, lighting and scene rendering | Unity manuals and prototype experiments |
| glTF, GLB and glTFast | Loading models at runtime | Khronos specification and package documentation |
| Blender and Blender Python | Modelling the nursing room and automating scene construction | Blender manual and project scripts |
| React, TypeScript and Babylon.js | Building the first browser editor | Framework documentation |
| COLMAP and SfM | Estimating camera poses from video | COLMAP tutorial, papers and repeated recordings |
| Gaussian splatting with gsplat and Brush | Reconstructing a recorded room and comparing held-out views | Research papers, source repositories and controlled runs |
| LingBot-Map, Depth Anything V2 and Qwen2.5-VL | Estimating geometry and identifying objects | Papers, model descriptions and local experiments |
| Gemini API and structured output | Drafting lessons and answering questions | API documentation and checks on generated steps |
| Piper, Kokoro and whisper.cpp | Local speech synthesis and recognition | Tool repositories and integration trials |
| Windows DPAPI | Protecting credentials saved by the application | Microsoft documentation |
| Instructional design | Defining steps, hints, feedback and exam criteria | Literature review and prototype feedback |

One lesson from the reconstruction work was to check a visual impression against a measurement. A single rendered view can look convincing even when most of the recorded camera path is missing. We compared registration counts and held-out views before selecting the camera estimation method.

### A.3 Changes to Proposed Techniques, Resources, and Tools (PÇ4)

> *Explain whether there have been any changes to the techniques, resources, and tools specified in the project proposal document; if so, explain these changes along with the reasons for them.*

Yes. Our original concept evolved before the December proposal. By the time we prepared proposal v5.1, the Windows application and the first photo and video experiments already existed. Table A3 distinguishes those earlier decisions from the subsequent integration work completed by 22 December 2026.

<a id="table-a3"></a>

**Table A3.** Development changes and reasons, relative to the proposal

| Stage | Change | Reason |
| --- | --- | --- |
| Early concept | The initial website included logins, administration and statistics. We prioritised local Windows projects. | The team needed a complete lesson without a server. Instructor access to historical results remains planned. |
| Before v5.1 | We moved from Unity WebGL and a React/Babylon.js editor to Unity desktop. | Direct access to models and local files simplified preparation and left a path to VR. |
| Before v5.1 | We moved headset interaction to the second semester. | Desktop use let us exercise content and device rules while headset access was limited. |
| Before v5.1 | We moved from a single depth surface to modelled assets and Blender scenes. | The surface broke when the viewpoint changed. Added detail addressed supervisor feedback. |
| Before v5.1 | We updated Unity 6000.0 to 6000.6.7f1 and replaced Git LFS with regular Git storage for the shared models. | The newer packages supported rendering work. Keeping models in the repository simplified setup. |
| December integration | We connected the Quick and Detailed photo modes and the COLMAP/Brush video workflow to the application. | The comparison favoured COLMAP poses. The combined workflow added scale, collision and a project that the editor could open. |
| December integration | We combined the bed and cockpit scenarios in a common lesson model. | One runner supports scoring and editing across domains without duplicating the lesson logic. |
| December integration | Piko gained local voices and speech recognition alongside online options. | Installed voice tools allow local operation. Table 9 documents the online alternatives. |

The standalone scene generator also supports text input. The three creation routes discussed in this report describe the desktop interface.

### A.4 Limitations of Techniques, Resources, and Tools (PÇ4)

> *What kinds of limitations did the techniques, resources, and tools you used in the project have? Please explain whether you took these limitations into account while developing the project.*

Table A4 records the limits that affected implementation and the steps we took to address them.

<a id="table-a4"></a>

**Table A4.** Technical limitations and design responses

| Limitation | Action and remaining constraint |
| --- | --- |
| Blur, plain walls and rapid turns interrupt camera registration. | We select frames by motion and sharpness. The job stops below 70% registration and reports the failure. |
| A monocular recording lacks a reliable absolute scale. | We estimate the floor and assume a phone height of 1.5 m. An instructor must check known dimensions. |
| Gaussian splats do not define solid surfaces. | We generate a separate collision model using 10 cm cells. A measured walking route is still needed. |
| Parts of a room are hidden in a single photograph. | We expose the generated scene for inspection and revision before the instructor uses it in a lesson. |
| One laptop had 6 GB of graphics memory. | We used smaller local models, limited training to 1.2 million splats and scheduled one heavy job at a time. |
| The scene engine has several installation dependencies. | We kept ready-made scenes and GLB import available independently of reconstruction. |
| Online models may be unavailable or propose invalid actions. | We validate drafts, require instructor approval and score attempts through fixed rules. |
| Third-party assets have different licences. | We record source and licence information. The Charité model is restricted to non-commercial use. |
| Simulated device checks cannot establish learning outcomes. | We report technical performance and plan a separate user study with subject expertise. |

### A.5 Addressing Future Requirements (PÇ3)

> *Explain what you did to address requirements that may arise in the future for your project. (For example: What did you do to facilitate software maintenance for the project? How did you design the system you developed to handle future demand if usage increases significantly? Did you plan for extra capacity in the hardware design to accommodate additional demands?)*

#### Maintenance and Portability

We isolated device state and lesson rules from Unity so we can run regression checks without loading graphics. Module documentation identifies the files that each component owns. When the format changes, the reader converts earlier project data. A project folder carries its model assets and lesson definitions together.

#### New Domains and Headset Input

Content packs supply equipment actions and domain rules. The shared runner already processes the nursing and cockpit lessons. Because device commands are independent of mouse events, a VR input adapter can issue the same commands. We plan to compare the same bed exercise on both platforms.

#### Capacity and Larger Scenes

Each installation can use its own project folder. More independent learners therefore create no central scoring workload. A future results service could receive attempt records from each client. We currently limit a scene to 100 information points and 64 devices, and limit captured rooms to 1.2 million splats. We will review these limits after profiling larger scenes.

### A.6 Realistic Constraints and Conditions (PÇ3)

> *Taking into account the six types of constraints listed below, explain what realistic constraints were identified in the Project Proposal Form, what additional constraints arose during the project process, and what steps you took to overcome these constraints.*

#### A.6.1 Economic Constraints and Cost

The proposal limited the pilot to one nursing room and planned for a shared GPU workstation and a shared headset. We used existing computers, Blender, free development tools and local models. We kept the desktop exercises available while headset work was deferred. Online generation may incur usage costs. A payback estimate requires actual deployment and usage data.

#### A.6.2 Environmental Issues and Sustainability

The proposal identified Sustainable Development Goals 4, 8 and 9. Reusable lessons support vocational education (Goal 4), allow staff to rehearse equipment use before working on site (Goal 8) and turn captured rooms into reusable training resources (Goal 9). Reusing completed scenes limits repeated GPU work. The team has not measured energy savings or carbon emissions.

#### A.6.3 Manufacturability

We develop software for existing Windows computers and use a standard phone for capture. The build script produces a repeatable desktop package. The number of dependencies in the optional engine made installation a practical constraint. A clean installation test is still pending.

#### A.6.4 Health and Safety

The proposal called for simulated device actions and review by a nursing educator. We label values as illustrative and provide a reduced-motion option. Expert review is pending. For VR, we plan short sessions, seated use or a cleared area and a comfort assessment. The prototype provides practice only and has no medical certification.

#### A.6.5 Ethical and Legal Dimensions

The proposal requires approved, de-identified recordings and local processing for sensitive material. A workplace recording may reveal people, screens or patient information. We plan to use approved recordings without patients, review the data flows in Table 9 and consider Türkiye’s Personal Data Protection Law (KVKK, No. 6698) before deployment. We record asset licences and protect saved keys. The planned user study requires university approval.

#### A.6.6 Social and Political Dimensions

English and Turkish guidance support users with different language preferences. The desktop option allows sites with limited access to headsets to use the same exercises. We treat exam outcomes as feedback on practice. They cannot establish workplace competence. Instructors should adapt the content to local procedures and expectations.

### A.7 Individual Team Member Contributions (PÇ8)

> *Explain how each member of the project team contributed to the project (specify each member's name, role, completed tasks, and deliverables).*

Table A5 records the work completed through 22 December 2026. Several tasks involved integration across branches. The table identifies the principal deliverables associated with each member.

<a id="table-a5"></a>

**Table A5.** Individual contributions and deliverables

| Member | Role | Completed tasks | Deliverables |
| --- | --- | --- | --- |
| Hasan Durmuşoğlu 202111052 | Unity developer and 3D artist | Animated Piko, prepared hospital points, migrated to desktop, corrected the hospital floor, built the nursing room and integrated the November release. | Desktop foundation, nursing room and Literature and Technology Review |
| Alperen Kahveci 201911032 | Training and assistant developer | Implemented the bed handset, editable training and exam scenarios, Piko guidance, text and voice chat, local voices and in-room practice. | Bed lesson and exam, Piko guidance, speech features and nursing workflow guide |
| Erdinç Bartu Göker 202111054 | Equipment and media developer | Built device exercises, task editing, a library with four new devices, video playback, equipment sounds and offline voice hints. | Equipment practice module, device library and video player |
| Arif Kaan Yılmaz 202011027 | AI assistant developer | Connected Piko to Gemini, developed a five-question quiz and enabled camera navigation by chat command. | Piko chat integration, quiz and navigation |
| Yusuf Çağlayan 202211016 | Web developer and reconstruction researcher | Built the React/Babylon.js editor, integrated hospital points, compared camera and splat methods and prepared the 339-camera Brush model. | Web editor, research records, demo guide and wiki pages for the four course reports |
| Mehmet Yiğit İnci 202111067 | Application and scene engine developer | Created the first Unity prototype, operating room and cockpit. Built the photo and video engine, web studio, new interface, shared lesson model, takeoff task and key storage. | Scene engine, Dryrun interface, cockpit lesson, component architecture and scene generation report |
