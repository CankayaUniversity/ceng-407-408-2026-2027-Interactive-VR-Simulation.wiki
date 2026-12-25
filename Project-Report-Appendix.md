# CENG 407 Project Report Appendix

Çankaya University · Faculty of Engineering · Computer Engineering Department

**Project:** Interactive VR Simulation, Dryrun (formerly Workplace Studio)

**Course:** CENG 407, Innovative System Design and Development I · Version 1 · Fall 2026–2027 · 25 December 2026

**Team:** Hasan Durmuşoğlu (202111052), Alperen Kahveci (201911032), Erdinç Bartu Göker (202111054), Arif Kaan Yılmaz (202011027), Yusuf Çağlayan (202211016), Mehmet Yiğit İnci (202111067)

**Advisor:** Gül Tokdemir

[PDF version](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/wiki/files/CENG407_Project_Report_Appendix.pdf) · This is Appendix A of the [Final Report](Final-Report). Numbered tables and sections without the letter A are in that report.

<details>
<summary>Contents, figures and tables</summary>

- [APPENDIX A: Mandatory Project Report Supplement Form](#appendix-a-mandatory-project-report-supplement-form)
  - [A.1 Basic Science, Mathematics, and Computer Engineering Foundations (PÇ2)](#a1-basic-science-mathematics-and-computer-engineering-foundations-pç2)
  - [A.2 Independent & Lifelong Learning — Newly Learned Tools and Techniques (PÇ4, PÇ11)](#a2-independent--lifelong-learning--newly-learned-tools-and-techniques-pç4-pç11)
  - [A.3 Changes to Proposed Techniques, Resources, and Tools (PÇ4)](#a3-changes-to-proposed-techniques-resources-and-tools-pç4)
  - [A.4 Limitations of Techniques, Resources, and Tools (PÇ4)](#a4-limitations-of-techniques-resources-and-tools-pç4)
  - [A.5 Addressing Future Requirements (PÇ3)](#a5-addressing-future-requirements-pç3)
  - [A.6 Realistic Constraints and Conditions (PÇ3)](#a6-realistic-constraints-and-conditions-pç3)
  - [A.7 Individual Team Member Contributions (PÇ8)](#a7-individual-team-member-contributions-pç8)

**Tables**

- [Table A1 Course topics applied in Dryrun](#table-a1)
- [Table A2 Independent learning and its application](#table-a2)
- [Table A3 Development changes and reasons, relative to the proposal](#table-a3)
- [Table A4 Technical limitations and design responses](#table-a4)
- [Table A5 Individual contributions and deliverables](#table-a5)

</details>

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
