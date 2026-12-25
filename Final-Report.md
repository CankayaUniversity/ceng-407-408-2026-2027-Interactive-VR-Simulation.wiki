# CENG 407 Final Report

Çankaya University · Computer Engineering · CENG 407 · Fall 2026–2027 · 25 December 2026

**Project:** Interactive VR Simulation, Dryrun (formerly Workplace Studio)

**Team:** Hasan Durmuşoğlu (202111052), Alperen Kahveci (201911032), Erdinç Bartu Göker (202111054), Arif Kaan Yılmaz (202011027), Yusuf Çağlayan (202211016), Mehmet Yiğit İnci (202111067)

**Advisor:** Gül Tokdemir

**[Read the full report (PDF, 42 pages)](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/wiki/files/CENG407_Final_Report_Dryrun.pdf)**

The report includes Appendix A, which is also available separately as the [Project Report Appendix](Project-Report-Appendix).

## Abstract

New employees often have limited access to the rooms and equipment they need for supervised practice. We developed Dryrun, formerly Workplace Studio, a Windows application that lets instructors create interactive training scenarios without programming. Instructors can import a 3D model, generate a scene from a photograph or reconstruct a room from a phone video. They can add equipment, define tasks and use the same scenario for guided practice and an exam without hints.

The default nursing room contains seven devices. Instructors can add a hand-rub dispenser from the library. A cockpit takeoff lesson uses the same training model. For video reconstruction, Dryrun estimates camera poses with COLMAP, trains a Gaussian splat model with Brush and builds a separate collision model for navigation.

In an early experiment on one recording, denser sampling with exhaustive matching increased the proportion of registered frames from 29.7% (38/128) to 64.6% (235/364). The current pipeline requires at least 70% registration. In CENG 408, we plan to evaluate learning outcomes, review the scenarios with a nursing educator and test the application on a virtual reality headset.

**Key words:** simulation-based training, nursing education, 3D reconstruction, Gaussian splatting, virtual reality

## Contents

- 1\. Introduction (p. 1)
  - 1.1 Project Background and Problem Statement (p. 1)
  - 1.2 Solution and Contribution (p. 1)
  - 1.3 Objectives and Scope (p. 1)
- 2\. Literature Search (p. 2)
  - 2.1 Simulation in Nursing Education (p. 2)
  - 2.2 Immersion and Instruction (p. 2)
  - 2.3 Authoring Tools (p. 2)
  - 2.4 Comparison with Existing Products (p. 3)
  - 2.5 Reconstruction from Images (p. 3)
- 3\. Summary (p. 4)
  - 3.1 Conceptual Solution (p. 4)
  - 3.2 Technology Used (p. 4)
- 4\. Software Requirements Specification (p. 5)
  - 4.1 Purpose and Product Scope (p. 5)
  - 4.2 Users and Use Cases (p. 5)
  - 4.3 Assumptions and Dependencies (p. 5)
  - 4.4 Functional Requirements (p. 6)
  - 4.5 External Interfaces (p. 6)
  - 4.6 Performance and Software Quality (p. 7)
  - 4.7 Glossary and Design Constraints (p. 7)
- 5\. Software Design Description (p. 8)
  - 5.1 Deployment and Architecture (p. 8)
  - 5.2 Project Data and Training Model (p. 9)
  - 5.3 Device Actions and Assessment (p. 9)
  - 5.4 Design Decisions (p. 10)
  - 5.5 Use Case Realisation (p. 10)
  - 5.6 Interface Design (p. 11)
  - 5.7 Nursing Skills Room (p. 12)
  - 5.8 Cockpit Takeoff Lesson (p. 13)
  - 5.9 Authoring and Instructor Review (p. 14)
  - 5.10 Guidance, Speech and Data Transfers (p. 15)
  - 5.11 Scene Generation from a Photograph (p. 16)
  - 5.12 Video Reconstruction and Walkable Geometry (p. 17)
- 6\. Test Plan (p. 18)
  - 6.1 Version Control and Test Scope (p. 18)
  - 6.2 Features and Acceptance Criteria (p. 18)
  - 6.3 Detailed Test Cases (p. 19)
  - 6.4 Reconstruction Experiment Design (p. 19)
  - 6.5 Exit Criteria and Exclusions (p. 19)
- 7\. Test Results (p. 20)
  - 7.1 Individual Checks and Release Results (p. 20)
  - 7.2 Coverage and Remaining Checks (p. 20)
  - 7.3 Performance Measurements (p. 21)
  - 7.4 Assessment Against the Display Target (p. 21)
  - 7.5 Camera Registration and Image Quality (p. 22)
  - 7.6 Additional Coverage with a Second Recording (p. 23)
  - 7.7 Discussion of Findings (p. 23)
  - 7.8 Exit Criteria and Known Problems (p. 24)
  - 7.9 Readiness for Demonstration (p. 24)
- 8\. Conclusions (p. 25)
  - 8.1 Engineering Outcomes (p. 25)
  - 8.2 Development Process (p. 25)
  - 8.3 Responsibilities and Risk Management (p. 26)
  - 8.4 CENG 408 Evaluation Plan (p. 27)
- Acknowledgement (p. 27)
- Use of AI Tools (p. 27)
- References (p. 28)
- APPENDIX A: Mandatory Project Report Supplement Form (p. 30)
  - A.1 Basic Science, Mathematics, and Computer Engineering Foundations (PÇ2) (p. 30)
  - A.2 Independent & Lifelong Learning — Newly Learned Tools and Techniques (PÇ4, PÇ11) (p. 31)
  - A.3 Changes to Proposed Techniques, Resources, and Tools (PÇ4) (p. 32)
  - A.4 Limitations of Techniques, Resources, and Tools (PÇ4) (p. 33)
  - A.5 Addressing Future Requirements (PÇ3) (p. 34)
  - A.6 Realistic Constraints and Conditions (PÇ3) (p. 34)
  - A.7 Individual Team Member Contributions (PÇ8) (p. 36)
