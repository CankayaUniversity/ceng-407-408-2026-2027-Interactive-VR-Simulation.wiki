# Project Plan

**Interactive VR Simulation — Workplace Studio**  
Çankaya University · CENG 407–408 · 2026–2027  
Planning baseline: **12 December 2026**

## 1. Purpose and delivery boundary

Workplace Studio aims to connect real-world environment generation, instructor authoring, and first-person training. Photographs or video are one input route; reviewed existing 3D models are another. The nursing pilot provides a bounded setting for equipment recognition, guided practice, and an independently completed task.

The [Product Vision & Scope](Product-Vision-and-Scope) defines the two-semester direction. This plan concentrates on remaining CENG 407 work and the 28 December proof of concept. That demonstration is not a commitment to fully automatic photorealistic reconstruction, arbitrary-room navigation, or a completed VR product.

## 2. Progress at the planning baseline

| Workstream | Evidence and present position | Remaining boundary |
| --- | --- | --- |
| Browser authoring | React/TypeScript and Babylon.js: shared editor, areas, saved views, hotspots, preview, browser-local persistence. Earlier validation records exist. | Project-list and environment records are separate. Automatic browser-to-Unity transfer is unverified; walking is a limited prototype. |
| Unity desktop | Earlier local GLB loading, hierarchical areas, hotspots, project saving/reopening, and first-person controls. The 7 December release source adds equipment practice, editable tasks, training/exam, videos, and Piko work. | Not all release functionality is on `main`. Rehearsal must use a pinned build and its own project copies. |
| Reconstruction | Combined V2+V3 COLMAP: 339 registered cameras. Brush training completed at 12,000 steps, SH3, 1,199,999 Gaussians. A 235/339 comparison exists. | Ceiling/upper-wall artifacts remain. Full-room navigation, collision mesh, and full Unity integration are incomplete. |
| Documentation | November literature and vision reports are published. This plan and the architecture report establish the December baseline. | Appendix, final report, demo evidence, and unresolved-work record remain due. |
| VR and processing | VR and local/online reconstruction remain objectives. Optional online Piko conversation exists in release source. | Chat is not a reconstruction service. No verified headset acceptance or complete reconstruction service integration is established here. |

The older vision report records an implementation gap concerning four pilot devices. The later release contains equipment/task code absent from that earlier examined baseline. This version difference is recorded without rewriting the November report. The release README also retains older setup wording and November test counts; those do not certify subsequent changes. See the [architecture evidence trail](System-Architecture-and-Design-Decisions#8-evidence-and-source-trail).

## 3. Work packages and dependencies

| Package | Output | Dependency and completion evidence |
| --- | --- | --- |
| WP1 — Documentation | Published Home, plan, architecture, and limitation notes. | Existing reports/sources; verify links/rendering and unchanged November report bytes. |
| WP2 — Desktop baseline | Pinned Windows build and a copied nursing project with one agreed task. | Release source and permitted models; record commit, build procedure, machine, save/reopen result. |
| WP3 — Training rehearsal | Instructor edits a supported task; learner completes practice and exam; correct/wrong submissions checked. | WP2; record actual results, reset/input/focus behaviour, and persistence. |
| WP4 — Reconstruction evidence | Existing comparison, model settings, observed improvements and failures. | Existing trained outputs, without retraining; check playback, preserve models, keep private captures local. |
| WP5 — Geometry feasibility | Decision on a measured floor/wall proxy and bounded navigation route. | WP4, measurements, and renderer/import decision. Neither proxy nor Gaussian Unity import is complete. |
| WP6 — Submission | Appendix, final report, acceptance record, demo script, backup presentation. | WP1–WP4; include WP5 only after its review gate passes. Report failures and untested cases. |

WP2 and WP4 can proceed independently. WP3 needs a stable desktop build. WP5 must not block a working desktop demonstration: improved splat appearance is insufficient evidence to close it.

## 4. Team coordination and iteration

The six members and supervisor are listed on [Home](Home#project-team). Existing documentation does not establish a complete named allocation for these packages. At the next coordination check, confirm a primary contributor and reviewer for each package; no personal assignment is invented here.

Each remaining change should have an observable outcome, such as reopening an authored task or correctly rejecting a wrong exam submission. Use the appropriate feature/release workflow for implementation, preserve existing data, and review shared task/navigation changes before including them in the demo. Documentation publication remains in the separate Wiki repository.

At each check-in, record source commit, change, actual checks, and blockers. Resolve version differences before carrying test results between builds. Freeze demonstration content early enough to rehearse it; compilation alone is not acceptance.

## 5. Milestones and remaining schedule

These are the supplied course deadlines, distinct from actual completion dates.

| Deliverable | Deadline | Position on 12 December |
| --- | --- | --- |
| Literature & Technology Review | 15 November 2026 | Published baseline retained |
| Product Vision & Scope | 29 November 2026 | Published baseline retained |
| Project Plan | 13 December 2026 | December Wiki deliverable |
| System Architecture & Design Decisions | 13 December 2026 | December Wiki deliverable |
| Project Report Appendix | 25 December 2026 | Evidence, checks, and limitations to consolidate |
| Final Report Submission | 25 December 2026 | Implemented work and remaining scope to consolidate |
| Proof of Concept Demo | 28 December 2026 | Bounded desktop demo plus separate reconstruction evidence |

The working windows below are proposed allocations, not claims of completed checks or confirmed individual availability.

```mermaid
gantt
    title Remaining CENG 407 work - December 2026
    dateFormat YYYY-MM-DD
    axisFormat %d Dec
    section Documentation
    Wiki deliverables and review :2026-12-12, 2d
    Appendix and final report :2026-12-18, 7d
    Report submission :milestone, 2026-12-25, 0d
    section Proof of concept
    Pin build and rehearse task :2026-12-14, 4d
    Review reconstruction and geometry option :2026-12-14, 5d
    Acceptance checks and evidence :2026-12-18, 5d
    Freeze and rehearse backups :2026-12-23, 5d
    Demonstration :milestone, 2026-12-28, 0d
```

By 18 December, decide whether the proxy/navigation experiment is small and testable enough. Without measurements, a reproducible import, and a successful bounded walk test, exclude it from the integrated demo. By 23 December, freeze the selected build/projects. Use the remaining time for evidence, corrections, and rehearsal.

CENG 408 should continue reconstruction-to-runtime preparation, common desktop/VR content, headset input/comfort, and broader evaluation. Spring dates, hardware, and numerical acceptance thresholds remain to be agreed.

## 6. Risks and fallback paths

| Risk | Mitigation and fallback |
| --- | --- |
| Reconstruction artifacts/missing surfaces | Preserve trained models and show ceiling failures. Review measured proxy geometry separately; use the comparison rather than claim unrestricted walking. |
| Release/main or project mismatch | Pin commit and rehearse with copies. Do not merge or migrate as an incidental documentation action. |
| Model size, GPU, demo machine | Check the actual presentation machine. Keep permitted nursing assets and existing comparison playback as separate fallback paths. |
| Online chat unavailable | Run equipment, task, and scoring locally. Treat chat as optional; omit credentials/private conversations from evidence. |
| Unreliable task/navigation | Reduce to one verified task and reviewed route; report unsupported cases rather than add untested features. |
| Content/asset approval | Use approved material and domain-reviewed wording. Do not publish private room imagery or claim clinical competence. |
| Coordination/late edits | Confirm owners/reviewers, coordinate shared files, review against the frozen demo, and retain a known working copy. |

## 7. Acceptance and the 28 December demonstration

Existing tests and reports identify checks to repeat. This documentation update is not a new Unity run, headset test, or educational-effectiveness study.

| Check | Evidence required before the demo | Vision link |
| --- | --- | --- |
| Authoring/persistence | Open a permitted project; edit area/hotspot and supported task; save/reopen without content loss. Check invalid input without overwriting originals. | O2, O6; SC2 |
| Equipment/task | Complete one selected task; check guided/independent modes, reset, correct and wrong submissions on the pinned build. | O4; SC4 |
| Navigation/input | Complete a bounded route; verify UI text focus and Escape release. Record geometry failures; free camera is not a collision test. | O3; partial SC3 |
| Reconstruction | Play the existing matched comparison; identify improvements and ceiling failures; preserve model settings and camera-path provenance. | O1, O6; partial SC1 |
| Optional online functions | Separate local commands from online answers; state data movement; retain a key-free core demonstration. | O6; partial SC6 |

Begin the presentation with an instructor editing a supported nursing task and information point, then saving/reopening. A learner performs guided practice and submits an independent attempt. Next, show the existing reconstruction comparison and explain the missing geometry/interaction layer.

Only include a proxy experiment if its measured geometry and route pass the review gate. Otherwise show it as a proposal. A desktop task plus a separate comparison demonstrates two workstreams, not a finished capture-to-VR pipeline. SC5 (headset consistency), complete SC1, and full-room SC3 remain open.

[Home](Home) · [Architecture](System-Architecture-and-Design-Decisions) · [Product objectives and success criteria](Product-Vision-and-Scope)
