# System Architecture & Design Decisions

**Interactive VR Simulation — Workplace Studio**  
Çankaya University · CENG 407–408 · 2026–2027  
Evidence reviewed: **12 December 2026**

## 1. Architecture and version baseline

Workplace Studio separates obtaining an environment, authoring training content, and running a learner activity. Reconstruction should supply a reviewed workplace representation; it should not automatically determine equipment rules or instructional correctness.

Two application implementations and a separate reconstruction workstream currently exist. They share concepts, but not a verified end-to-end runtime or synchronization service.

| Baseline | Evidence |
| --- | --- |
| University `main`, `5748d4a` | Earlier Unity desktop/web sources and November documentation baseline. |
| University `release/workplace-studio-2026-12-07`, `9948e27` | More recent equipment practice, task authoring, training/exam, hotspot video, and Piko source inspected for this plan. |
| Local `video-to-3dgs-evaluation/combined-demo-20261207` | Completed combined-camera Brush training and comparison artifacts, inspected through run/verification records. Private inputs and visual outputs are not uploaded here. |

The November [Product Vision & Scope](Product-Vision-and-Scope) is unchanged. Its unverified-device note concerns the earlier examined baseline. The later release supplies additional code evidence. Some release architecture/README text and November test counts also predate newer changes: source presence is not a fresh acceptance result for the entire December release.

```mermaid
flowchart TB
    subgraph Browser[Earlier browser implementation]
        W[React and TypeScript UI] --> B[Babylon.js GLB preview]
        W --> L[Browser localStorage]
    end
    subgraph Desktop[Unity desktop implementation]
        U[UI Toolkit and desktop input] --> C[CSharp Core - data and task rules]
        U --> R[Runtime - glTFast and equipment presentation]
        C --> P[Local project folder and assets]
        R --> C
    end
    subgraph Research[Separate reconstruction experiments]
        I[Video frames] --> K[LingBot-Map or COLMAP experiments]
        K --> G[Gaussian training and Brush inspection]
    end
    G -. preparation and integration incomplete .-> R
    W -. shared concepts - transfer unverified .-> C
    C -. planned adaptation .-> X[VR client]
```

Solid lines describe relationships within implemented components or experiments. Dashed lines identify incomplete/planned boundaries, not a new API contract.

## 2. Browser editor and simulation preview

The earlier web application uses React, strict TypeScript, Vite, and Babylon.js. React owns screens, forms, selection, and serialized data. Babylon owns the engine, scene, model loading, camera, picking, and frame-based interaction. A shared workspace consumes `SceneDefinition` entries from a registry, avoiding an editor hardcoded for each GLB.

This division lets panels update without recreating the engine. Environment changes/unmounting clean up loaders, input handlers, observers, and render resources. Saved-view navigation returns completion/cancellation outcomes; a newer selection must not allow an old transition to open the wrong information card.

Browser simulation currently means environment exploration and authored-area/hotspot preview. It is distinct from the richer nursing task logic in Unity. Browser walking uses a reference floor and bounds; it does not establish collision against arbitrary walls or reconstructed equipment.

The project list uses `workplace-studio.projects.v1`; environment documents use `workplace-studio.environment-editor.v1.<encodedEnvironmentId>`. These are separate records. An environment document contains version, model identity/transform, zones, hotspots, and optional hierarchy data. Persistence is browser-origin-specific. Cloning Git does not transfer local annotations; cloud collaboration and automatic desktop migration are not verified features.

## 3. Unity desktop and the VR boundary

The newer application is under `Assets/_Project/Desktop`, using Unity/C#, UI Toolkit, and glTFast for local GLBs.

| Layer | Responsibility |
| --- | --- |
| Core | Serializable data, validation, hierarchy, file checks, equipment state, task definitions/evaluation without Unity scene-object dependencies. |
| Runtime | Input/navigation, loading, equipment presentation, information panels, video, and Piko presentation. |
| Editor/build tooling | Scene preparation and Windows build tasks. |
| Tests | .NET core checks and Unity runtime/adapter tests; recorded counts belong to their original versions. |

Separating device/task rules from presentation provides a starting point for future input adapters. It does not make screen panels or mouse interaction suitable for a headset automatically. XR rig, controller/hand interaction, stereo presentation, comfort, and actual-device performance remain to be implemented and checked. An older Unity WebGL bridge design is not evidence of a deployed React/Babylon bridge or VR client.

### Project files and coordinates

`TrainingProject` uses `formatVersion=1`: environment/model identity, SHA-256, overview, editor document, attribution, equipment definitions, and training/exam lists. The embedded editor document uses `schemaVersion=1` with areas, hotspots, and optional hierarchy data. Common concepts support compatibility work, while browser and desktop packaging/storage remain distinct.

Desktop save validates/copies assets before publishing `project.json`. GLBs use content-addressed filenames; the manifest is atomically replaced and the previous manifest retained. Release code also copies referenced local hotspot video before completing a save. Practice state and learner progress are session concerns, not an institutional results database.

glTF and Unity coordinate conventions differ. The coordinate adapter consistently applies the glTFast-related X reflection to camera poses and points and reverses it when saving. Area views remain in source scene space. Hotspots use model-root positions or node-local anchors for moving parts. Applying a second axis/scale conversion would break these relationships; physical scale still needs environment-specific verification.

## 4. Equipment, hotspots, and training logic

A hotspot locates contextual information; it does not itself implement a monitor, pump, bed, or assessment. Equipment definitions bind stable IDs/named model parts to device kinds. `EquipmentSession` owns state and command validation. Its `Performed` events carry actions, before/after state, and sequence; runtime components map these to visible controls and geometry.

The inspected release includes bed task definitions for hand hygiene, brake/curtain actions, height, backrest angle, and rails, alongside shared practice/task machinery. Separate training/exam lists and Unity test code cover editing, practising, and submitting a bed exam. This is stronger implementation evidence than an information-panel screenshot, but the selected task still needs rehearsal against the pinned build.

Task content and equipment state are related without being identical. The same action can support guided practice or an independent attempt. Correctness should follow defined task/device rules, not unrestricted conversational judgement. These simplified simulations do not establish clinical procedure validity or real-device fidelity.

Piko has local navigation/learning behaviour and optional online conversation in the release source. The documented online path sends conversation and hotspot context to an external service when configured. That boundary is separate from local task scoring, GLB loading, and reconstruction. Hotspot video has its own file/network path: desktop delivery is not a blanket guarantee that every function is offline.

## 5. Reconstruction progress and interpretation

LingBot-Map was investigated for learned scene/camera recovery. COLMAP provides a structure-from-motion route for registered poses and sparse structure. Earlier Gaussian experiments compared camera inputs under a common training setup; recent work uses Brush for Gaussian training/inspection. These are separate experimental paths, not a sequence of algorithms already integrated inside Workplace Studio.

The combined V2+V3 COLMAP reconstruction has **339 registered cameras**. The combined Brush model has **already completed training**: **12,000 steps**, **SH degree 3**, **1,199,999 Gaussians** (approximately 1.2 million). The recorded split is 305 training and 34 evaluation views. The trained PLY and a 235-versus-339-camera comparison exist locally. Reviewing or demonstrating these outputs requires no training restart.

Selected bed and desk views improved with additional coverage. Improvement is not uniform: ceiling/upper-wall artifacts remain. On the same 24 held-out V2 frames, the local record reports mean PSNR of approximately 27.07 dB for the older model and 26.73 dB for the combined model. Broader coverage does not imply globally sharper rendering. Source-view comparisons containing newly added training images are not independent generalization tests.

The comparison is a matched-camera tour rendered from actual model outputs, not an interactive Unity walk-through. Difficult viewpoints and visible failures are included. Reliable full-room navigation, collision geometry, and full Unity integration remain incomplete.

### Appearance is not usable geometry

Gaussian splats can reproduce appearance without closed, measurable surfaces. Floaters and poorly constrained ceilings do not provide collision response. Sparse COLMAP points and a trained PLY do not automatically yield an editable mesh, floor support, real scale, separated equipment, or navigation boundaries.

A candidate next step is a hybrid scene: retain the trained result as a visual layer and add a separately measured floor/wall/ceiling proxy for missing planar surfaces and movement constraints. This remains a proposal, not a completed mesh. The Unity Gaussian renderer/import choice is open. A reviewed existing nursing GLB remains the practical desktop proof-of-concept route.

## 6. Decisions and unresolved choices

| Decision/boundary | Reason and consequence | Status |
| --- | --- | --- |
| Shared web editor/registry | Reuse authoring/navigation across GLBs. | Implemented in web prototype. |
| Separate Core rules and Unity presentation | Test state/task logic independently of mesh clicks and display mode. | Present; headset adaptation open. |
| Local GLB/project baseline | Explicit files, asset checks, reviewed content; no implied browser synchronization. | Implemented; each asset needs review. |
| Preserve source coordinates/stable IDs | Avoid camera/point drift and broken equipment bindings. | Implemented conventions; scale is environment-specific. |
| Reconstruction as separate producer | Keep lessons independent of one model/algorithm. | Experiments exist; automatic pipeline incomplete. |
| Reuse existing trained outputs | Training is complete; current gaps concern surfaces, coverage, and runtime integration. | No retraining in the December plan. |
| Conversation outside deterministic scoring | Network availability/generated text must not decide a defined task's result. | Separate source responsibilities; rehearsal required. |
| Gate proxy/navigation work | Collision requires measured surfaces and tested movement, not appearance alone. | Proposed feasibility gate. |

Open decisions include Gaussian rendering/import, measured proxy alignment, the first validated reconstruction-to-editor handoff, browser/Unity interchange checks, headset/input choice, and local versus approved remote reconstruction. This report introduces no new backend API, automatic conversion service, or cloud persistence contract.

## 7. Practical proof of concept and verification

Use two bounded paths for 28 December: a pinned Unity release with a reviewed nursing environment/task, and the existing reconstruction comparison. A proxy experiment can join only after measured geometry and a bounded route pass the [Project Plan](Project-Plan) gate.

Checks should cover model/project identity, source/runtime coordinates, persistence, equipment commands, correct/wrong submissions, UI focus/movement, and load cancellation. Compare reconstructions under the same camera path, retaining settings. New-view robustness and collision require separate evaluation; actual headset testing is required before claiming VR completion.

No fresh Unity run, clinical evaluation, or headset performance test is reported by this documentation update. Existing tests/validation notes identify checks to rerun against the chosen build.

## 8. Evidence and source trail

- [Main baseline](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/tree/5748d4ada05bb18ed6cf592d4f4df39d5b7f6e71) and [inspected release](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/tree/9948e277f308bca0c9fc136beffee63b6596b1c2).
- [Desktop architecture notes](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/9948e277f308bca0c9fc136beffee63b6596b1c2/docs/DESKTOP_ARCHITECTURE.md), read alongside newer source rather than as an exhaustive current feature list.
- [Core](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/tree/9948e277f308bca0c9fc136beffee63b6596b1c2/Assets/_Project/Desktop/Core), [Runtime](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/tree/9948e277f308bca0c9fc136beffee63b6596b1c2/Assets/_Project/Desktop/Runtime), and [Unity nursing tests](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/blob/9948e277f308bca0c9fc136beffee63b6596b1c2/Assets/_Project/Desktop/Tests/Editor/NursingRoomTests.cs).
- [Web source](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/tree/5748d4ada05bb18ed6cf592d4f4df39d5b7f6e71/web-editor/src), compared with the accessible local web workspace and its storage/navigation contracts.
- [Earlier research archive](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Interactive-VR-Simulation/tree/research/monocular-3d-reconstruction), which predates the combined Brush result.
- December records inspected locally: `combined-demo-20261207/training/quality/run.json`, `verified.json`, `demo/common-heldout-metrics.json`, `DANISMAN_OZETI_TR.txt`, and existing model/demo files. These substantiate settings and limits; private imagery, camera data, models, and machine-specific paths are not uploaded here.

[Home](Home) · [Project Plan](Project-Plan) · [Literature and Technology Review](Literature-and-Technology-Review)
