# Interactive VR Simulation — Workplace Studio

Çankaya University · Computer Engineering · CENG 407–408 · 2026–2027

Workplace Studio investigates how a real workplace can become an editable, interactive training environment. An instructor prepares the environment, identifies equipment and information points, and arranges activities that a learner experiences from a first-person perspective. Nursing equipment practice is the initial pilot; the authoring approach is intended to support other workplaces.

## The problem

A room model alone is not a training activity. It may look convincing while lacking usable surfaces, equipment behaviour, explanations, or a way to assess an attempt. The project connects environment preparation with instructor authoring and learner interaction, while keeping those responsibilities explicit.

## From environment to training

```mermaid
flowchart LR
    A[Real workplace] --> B[Photo or video reconstruction]
    B --> C[Review and asset preparation]
    D[Existing 3D models] --> C
    C --> E[Workplace Studio authoring]
    E --> F[Interactive training]
    F --> G[Desktop experience]
    F -. planned .-> H[VR experience]
```

This is the intended product workflow. Complete capture-to-training integration and headset delivery are still under development.

## CENG 407 Reports

| Report | Scheduled deadline | Read |
| --- | --- | --- |
| Literature and Technology Review | 15 November 2026 | [Literature and Technology Review](Literature-and-Technology-Review) |
| Product Vision & Scope | 29 November 2026 | [Product Vision & Scope](Product-Vision-and-Scope) |
| Project Plan | 13 December 2026 | [Project Plan](Project-Plan) |
| System Architecture & Design Decisions | 13 December 2026 | [System Architecture & Design Decisions](System-Architecture-and-Design-Decisions) |
| Final Report | 25 December 2026 | [Final Report](Final-Report) |
| Project Report Appendix | 25 December 2026 | [Project Report Appendix](Project-Report-Appendix) |

The November reports are preserved as their original baselines. The December reports record subsequent implementation and research progress, including work not yet on the source repository's default branch.

## System overview

The earlier **React/TypeScript editor** uses **Babylon.js** for browser-based environment inspection, information-point authoring, and preview. The **Unity desktop application** carries the more recent nursing equipment, training, and exam work. VR remains a project target; desktop functionality does not establish headset readiness.

**Reconstruction research** is a separate workstream. LingBot-Map and COLMAP have been investigated for scene and camera recovery; Gaussian models have been trained with Brush and earlier experimental tooling. Their outputs still need geometry preparation and runtime integration before supporting reliable walking or equipment interaction. The [architecture report](System-Architecture-and-Design-Decisions) explains these boundaries.

## Current status — 12 December 2026

The university repository's `release/workplace-studio-2026-12-07` branch contains more recent desktop equipment practice, task authoring, training/exam workflows, hotspot video, and Piko work. `main` retains an earlier desktop baseline. These versions should not be treated as interchangeable.

The combined V2+V3 COLMAP reconstruction has **339 registered cameras**. Its Brush model has already been trained for **12,000 steps**, with **SH3** and approximately **1.2 million Gaussians**. A comparison against the earlier 235-camera model exists. Selected bed and desk views improved, while ceiling and upper-wall artifacts remain. Collision geometry, dependable full-room navigation, and full Unity integration of this reconstruction remain incomplete.

The 28 December proof of concept is planned around a bounded desktop authoring/training demonstration and a separate reconstruction comparison. The [Project Plan](Project-Plan) defines remaining checks and fallback paths.

## Project team

| Team member | Student number |
| --- | --- |
| Hasan DURMUŞOĞLU | 202111052 |
| Alperen KAHVECİ | 201911032 |
| Erdinç Bartu GÖKER | 202111054 |
| Arif Kaan YILMAZ | 202011027 |
| Yusuf ÇAĞLAYAN | 202211016 |
| Mehmet Yiğit İNCİ | 202111067 |

**Supervisor:** Gül Tokdemir.

Team details follow the [Literature and Technology Review](Literature-and-Technology-Review). Individual work-package ownership is not assigned here without a verified team agreement.

[Source repository](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation) · [Desktop release source](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/tree/release/workplace-studio-2026-12-07)
