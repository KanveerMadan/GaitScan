# Part 1: Novelty scan

Scope: the seven directions in the brief. Sources are listed as `N#` in [SOURCES.md](SOURCES.md), each with its read status.
- **[E]** is evidence from a source.
- **[I]** is my inference.
- Search coverage was web search plus arXiv (2022–2026 prioritised), on 2026-10-03.

Absence of a hit means "not found in this scan", not "does not exist". A senior researcher would run a proper systematic search before claiming firsts.

Verdict scale:
- **OPEN**: little prior work.
- **PARTIAL**: done, but a precise gap remains.
- **CROWDED**: well covered; drop or reframe.

---

## 1. Error prediction / uncertainty / QC for markerless clinical measurements

| Work | What it did | Data | Results | Limitations | Closeness to your idea |
|---|---|---|---|---|---|
| **Donahue et al. 2026** [N1] | Probabilistic **multiview** markerless mocap; variational inference over joint-angle trajectories gives per-joint/per-time confidence intervals; uncertainty used to filter unreliable data | 68 participants, 2 institutions; instrumented walkway + marker mocap | Calibration ECE generally < 0.1 for step/stride length and bias-corrected kinematics; median step/stride errors ~16/12 mm; kinematic errors 1.5–3.8°; predicted uncertainty "correlated strongly" with observed error | **Multiview** (needs several synchronised cameras); not phone-monocular; code availability not stated in abstract | **Very close in goal, different in setting.** This is the paper reviewers will compare you to. |
| **Cotton & Sinz 2025** [N2] | The method behind N1: confidence intervals from multiview reconstruction | Multiview lab data | CIs typically within 10–15 mm spatial error; a few degrees for joint angles | Multiview | Same group and approach as N1 |
| **Arumugam Jeeva et al. 2025** [N3] | Video quality assessment for observational gait scoring: multi-person, overlap, plane, zoom, resolution; random-forest final label | 230 clinical gait videos (one Argentine centre), MoveNet | 95% overall "good vs needs edit" accuracy | **Does not validate that quality predicts measurement error** (the authors say so); private data; rule thresholds empirical | **Close on rejection, but it classifies videos, not measurement error** |
| **Rode et al. 2025** [N4] | Benchmarked 18 2D and 26 3D monocular models (incl. BlazePose, RTMPose) vs mocap for clinical exercises, by view | 25 healthy adults, 4 cameras, 27-camera mocap | 2D knee flexion error 9.3–20°; best 2D (RTMPose) 72 mm per-joint error; strong view dependence | Dataset **not public**; no per-clip error prediction | Supplies the error landscape your predictor would learn from; does not predict it |
| **Chen et al. 2025** [N7] | Lateral vs frontal camera effect on 2D gait metrics vs 3D mocap (YOLOv8) | 18 subjects | Lateral better for sagittal metrics/step length; frontal better for symmetry/trunk (effect sizes δ 0.34–0.76) | Two views only; no prediction | View-angle evidence only |
| Generic pose-quality / failure prediction | Predicting OKS from features [N61, snippet]; keypoint self-consistency failure detection for **object** pose [N5] | COCO-style / object datasets | Learned failure detectors beat raw confidence (N5) | Not human gait; not clinical metrics | Methodological precedent only |

**[E]** MediaPipe's own visibility scores are a weak quality signal. A search snippet attributes the line "MediaPipe assigns relatively high scores to poorly detected points" to one paper; I could not confirm the source, so treat it as unverified.

**[I] Verdict: PARTIAL, and the gap is precise.** Uncertainty-aware markerless gait exists for **multiview** systems (N1, N2), and video-quality classifiers exist without error validation (N3). I found no work that:
1. predicts **per-clip, per-metric error** (cadence, step time, peak knee flexion) for **single-phone 2D** pose;
2. uses pose-agnostic quality features (visibility, jitter, bone-length variance, occlusion, apparent yaw, resolution, fps, compression);
3. is trained and evaluated against mocap with leave-subject-out splits;
4. reports calibration (coverage of predicted intervals) and selective-prediction (risk–coverage) curves.

**Gap strength: moderate–strong.** Risk: N1's group could publish a monocular version at any time.

## 2. Gait-event detection from 2D keypoints (learned vs heuristic)

| Work | What it did | Data | Results | Limitations | Closeness |
|---|---|---|---|---|---|
| **Cotton et al. 2022 ("Transforming Gait")** [N9] | A transformer maps 3D joint trajectories (from monocular video) + height to foot contact/off events and spatiotemporal parameters | **>7,000 monocular videos** from an instrumented gait lab | "Accurate" event timing (numbers not in abstract) | Clinical lab data, not public (unverified) | **Directly covers it**, at a scale you can't match |
| **VisionMD-Gait 2026** [N6] | Open-source, **runs locally**; MeTRAbs 3D pose + gait transformer for foot-contact events; frontal-view smartphone video | 24 healthy + 10 vestibular-dizziness participants; wearable sensors as reference | Temporal parameters MAE < 1%; all parameters MAE < 10%; r 0.70–1.00 | Frontal view; licence CC BY-NC-ND; excludes turns | Deployed learned-event pipeline already exists |
| **Zhang et al. 2025** [N8] | 7 kinematic event methods (incl. Zeni) vs LSTM | 4,363 cycles, 588 able-bodied (modality not stated in abstract) | Zeni best heuristic; LSTM "comparable", no systematic bias | Probably marker data, not video | Shows learned ≈ Zeni, not better |
| **Stenum et al. 2021/2024** [N11, N12] | Heuristic events from 2D OpenPose, sagittal | GPJATK (31 healthy); 95 incl. stroke/PD | Temporal error ~20 ms (≈2 mocap frames); step time ≤ 0.01 s sagittal | Heuristic, 25–30 fps | The baseline that already works |
| Le & Pham 2024 [N10] | Transformer from single-view RGB → walking speed, GDI, knee flexion | Public CP dataset (N41 keypoints) | "Surpasses SOTA" (no number in abstract) | Clinical parameters, not events | Adjacent |

**[I] Verdict: CROWDED** as a standalone contribution.
- Heuristics already reach about 2 frames of error on side view [N11].
- Learned models exist at scale [N9] and in deployed open tools [N6].
- An LSTM was "comparable", not better, than Zeni [N8].

The only remaining gap is **weak**: robustness of event detection at low fps or heavy compression. It belongs *inside* direction 4 as one measured outcome, not as its own paper.

## 3. Automated TUG, 30-s chair stand, 5×STS and balance tests

| Work | Tests | System | Population | Reference | Results |
|---|---|---|---|---|---|
| **Bertrand et al. 2026 (Ameya)** [N13] | TUG, 30s-STS, 5×STS, SPPB (side-by-side, semi-tandem, tandem stands, gait speed) | **LiDAR iPad**, on-device real-time + cloud sync | **n = 228**, chronic disease, mean age 61.6 | Certified exercise physiologist + stopwatch | ICC: TUG 0.962, 30s-STS 0.928, 5×STS 0.995, gait speed 0.868, tandem 0.812; SPPB κ = 0.808; 1.3% data loss (dark/loose clothing) |
| **Boswell et al. 2023** [N15] | 5×STS at home | Phone video + OpenPose, web tool | n = 405, nationwide | Outcomes (OA status etc.) | Max trunk angle associated with OA (snippet-level) |
| **Kamnardsiri et al. 2023** [N14] | TUG subtasks | Single lateral camera, 60 Hz, background subtraction | 20 older adults (validity), 10 (reliability) | 10-camera mocap | Walking subtasks r 0.75–0.91; sit-to-stand r ≈ 0.67; ICC 0.72–0.98 |
| Banarjee et al. 2025 [N16] | TUG subtasks | GoPro, AlphaPose + MotionBERT | 17 older adults | Manual coding | ρ = 0.479 (abstract only) |
| JNER 2026 [N17]; Ann Biomed Eng 2025 [N18] | 30s-STS | Phone video (Keypoint R-CNN) / single smartphone | (snippet) | (snippet) | ICC(3,1) ≈ 0.95 for cycle times (snippet-level) |
| OpenCap [N27] / OpenCap Monocular [N28] | Sit-to-stand kinetics | 2 phones / 1 phone | 10 healthy (lab) | Mocap + force plates | Kinematics MAE 4.7° for STS (2-phone) |
| Accelerometer apps [N65, N66] | TUG, balance (Sway) | Phone IMU (not video) | Older adults | Sensor/force plate | r ≈ 0.99 (TUG duration) |

**[I] Verdict: CROWDED.**
- TUG and chair-stand timing from phone or camera is solved well enough: ICC ≥ 0.93 against a clinician in n = 228 [N13]. Timing is an easy target.
- Balance holds are covered by SPPB stands in N13 and by accelerometer apps.

**Remaining gap (weak–moderate):** an open-source, browser-only, phone-camera implementation with published agreement. That is engineering, not research novelty. There is also **no public video + ground-truth dataset** for these tests (see DATASETS.md), so any claim would need your own participants.

## 4. Robustness to real-world capture conditions

| Work | What was varied | Outcome measured | Systematic curves? |
|---|---|---|---|
| **PoseBench** [N20] | 10 corruptions × 5 severities (blur, noise, JPEG, pixelate, brightness/darkness, contrast, masks) | **Image-level keypoint AP** on COCO/OCHuman (60 models) | Yes, but **not biomechanical or gait metrics** |
| **Natraj et al. 2025** [N19] | Two existing recording setups (1080p@50 vs 576p@25) | 3D joint position error in spinal-cord-injury gait | **No**: two setups, not controlled (the authors state they did not vary compression or lighting) |
| **Yang & Park 2024** [N21] | 5 phone positions (lateral, front/rear diagonal) | Hip/knee/ankle MAE (MediaPipe) | View only |
| **Chen et al. 2025** [N7] | Lateral vs frontal | 2D gait metrics | View only |
| **Rode et al. 2025** [N4] | 4 camera views | 2D/3D joint errors, 44 models | View only; private data |
| Video frame interpolation for gait [N58] | Frame rate (interpolated) | Gait parameters | Snippet only, unverified |
| Stenum 2021 [N11] | None (25 fps, 960×540 only) | — | — |

**[I] Verdict: PARTIAL, leaning OPEN.** I found:
- image-level corruption benchmarks [N20];
- view-angle studies [N4, N7, N21];
- one two-setup comparison [N19].

I found **no study that applies controlled, graded degradations to the same synchronised clips and reports error curves for gait metrics against mocap**, across several pose models including MediaPipe. The degradations in question are frame rate, resolution, compression bitrate, brightness/noise, and camera yaw/height.

**Gap strength: strong** for the synthetic part, which is cheap to run on public data. The caveat is that synthetic degradation is not the same as a real budget phone: rolling shutter, auto-exposure, stabilisation and denoising are not simulated. Say so, and ideally add a small real-phone check.

## 5. Test–retest reliability and MDC for longitudinal tracking

| Work | System | Design | Results |
|---|---|---|---|
| J Biomech 2024 (OpenCap repeatability, clothing) [N24] | OpenCap (2 iPhones) | Test–retest, 20 healthy, walking + STS, two clothing conditions | RMSD 2.8° walking, 3.3° STS (snippet-level) |
| de Borba et al. 2025 [N22] | OpenCap, 2 iPhones at 120 Hz | 15 healthy, 3 speeds, within-session | Stride-length ICC 0.97–0.99; hip ROM ICC 0.67–0.71; ankle ROM 0.48–0.70; waveform RMSE < 2° |
| OpenCap vs OptoGait [N23] | OpenCap, 2 iPhones at 60 Hz | 39 healthy, within-session | Cadence ICC 0.917, speed 0.835; systematic biases vs OptoGait (+0.11 m/s speed) |
| Phone IMU study [N25] | Waist-worn phone IMU | 26 young adults, 1–4 weeks apart | Step/stride time ICC 0.83–0.85; toe-off-based parameters poor |
| VisionMD-Gait [N6] | Single phone, frontal | Validity only | — |

**[I] Verdict: PARTIAL.**
- Multi-phone OpenCap reliability is being covered, mostly *within* session.
- I found **no between-day test–retest/MDC study of a single-phone, 2D, on-device pipeline** in home-like conditions.

**Gap strength: moderate.** It is useful for the longitudinal pillar but needs your own participants, ethics approval and two sessions, so it is not achievable from public data.

## 6. Low-resource or Indian-setting studies

- **[E]** Darici et al. 2026 [N26]: three webcams costing under CAD 200 + MediaPipe/FreeMoCap automate the Functional Gait Assessment, with validation n = 3 and FGA n = 5 older adults, in Canada. Data on Dryad.
- **[E]** There are snippet-level hits for an African cognitive-impairment smartphone gait study [N67] (modality unverified) and a JMIR "low-resource settings" MediaPipe study [N68] (content not loaded).
- **[E]** I found **no Indian validation study of markerless video gait** in this scan. A 2024 Chinese smartphone-monocular study turned up instead (HGcnMLP; snippet only, not included).

**[I] Verdict: OPEN by absence, but weak as a research contribution on its own.** "Same validation, Indian participants" is a setting, not a method. It strengthens a reliability study (direction 5) or a real-phone check (direction 4); it doesn't carry a paper.

## 7. Closest overall competitors to the full toolkit

| Tool | Status | What it measures | Claimed errors | Licence | Functional tests? | Processing |
|---|---|---|---|---|---|---|
| **OpenCap** [N27, N60] | Peer-reviewed 2023, maintained (repo pushed 2026-10) | 3D kinematics + dynamics from **≥ 2 iOS devices** | Kinematics MAE 4.5° overall (walking 4.1°, STS 4.7°) vs mocap; 10 healthy | Code Apache-2.0; free cloud for research | STS, squat, drop jump (kinematics/kinetics, not scored tests) | **Cloud** |
| **OpenCap Monocular** [N28a–c] | **Preprint** (2026-03-25); repo public | 3D kinematics + kinetics from **one** static phone video | 4.8° MAE rotations, 3.4 cm pelvis; within 1° of 2-camera OpenCap | **PolyForm Noncommercial 1.0.0** (+ SMPL licence restrictions) | Validated: walking, STS, squats; "jumping not supported" | App + web + **secure cloud**; local install needs NVIDIA GPU |
| **VisionMD-Gait** [N6] | Peer-reviewed 2026 | Spatiotemporal gait from **frontal** phone video | Temporal MAE < 1%; all < 10% | CC BY-NC-ND 4.0 (per paper) | No | **Local** desktop app |
| **Sports2D** [N29] | JOSS 2024; pip `sports2d` 0.8.34; active | 2D keypoints + joint/segment angles from one video/webcam (RTMPose); optional OpenSim IK | No validation numbers on the JOSS landing page | **BSD-3-Clause** | No | Local Python |
| **Pose2Sim** [N30] | Active | Multiview → OpenSim | — | BSD-3-Clause | No | Local |
| **FreeMoCap** [N30, N26] | Active, large community | Multi-webcam mocap | — | AGPL-3.0 | Used for FGA in N26 | Local |
| **Ameya** [N13] | Peer-reviewed 2026; research app | TUG, STS, SPPB on **LiDAR iPad** | ICC 0.81–0.995 vs clinician | Not open (commercial status unclear) | **Yes** | On-device + cloud sync |

**[I] Verdict for the full toolkit: CROWDED** as "a tool that measures gait and functional tests from phone video":
- OpenCap and OpenCap Monocular are more accurate (3D, kinetics);
- Sports2D already is the pip-installable single-camera angle library;
- Ameya does functional tests;
- VisionMD-Gait already runs locally.

**What's still unclaimed:**
1. **Browser-only, on-device** processing with no install and no GPU; none of the above does this. This is an engineering differentiator, not a research one.
2. **A per-measurement reliability flag** with measured calibration, which none of the monocular tools provides (direction 1).
3. **Published degradation curves** telling users what phone settings are good enough (direction 4).

---

## Novelty matrix

| # | Direction | Verdict | Closest work | Precise gap you could fill | Gap strength |
|---|---|---|---|---|---|
| 1 | Error prediction / uncertainty / QC | **PARTIAL** | Donahue 2026 [N1] (multiview probabilistic, calibrated); EVGS quality classifier [N3] | Per-clip, per-metric error prediction and calibrated reject option for **single-phone 2D** gait metrics, trained on mocap-referenced clips with leave-subject-out evaluation; risk–coverage + interval coverage reported | **Moderate–strong** |
| 2 | Learned gait events from 2D keypoints | **CROWDED** | Cotton 2022 [N9]; VisionMD-Gait [N6]; Zhang 2025 [N8]; Stenum heuristics [N11] | Only: event-timing robustness under low fps/compression. Fold it into #4 | **Weak** |
| 3 | Automated TUG / chair stand / balance | **CROWDED** | Ameya, n = 228, ICC ≥ 0.93 [N13]; Boswell n = 405 [N15]; Kamnardsiri [N14] | Open-source, browser-only implementation with published agreement. Engineering, and needs your own data (no public video + ground-truth dataset) | **Weak** |
| 4 | Robustness to capture conditions | **PARTIAL → OPEN** | PoseBench (image AP) [N20]; Natraj (two setups) [N19]; view studies [N4, N7, N21] | Controlled, graded degradation curves (fps, resolution, bitrate, brightness/noise, yaw/height) of **gait-metric error vs mocap**, multiple pose models incl. MediaPipe lite/full/heavy, on the same synchronised clips | **Strong** |
| 5 | Test–retest / MDC across sessions | **PARTIAL** | OpenCap repeatability [N24]; de Borba [N22]; OpenCap vs OptoGait [N23] | Between-day test–retest + MDC for a **single-phone 2D on-device** pipeline in home-like conditions | **Moderate** (needs own participants) |
| 6 | Low-resource / Indian setting | **OPEN** (by absence) | Darici low-cost webcams [N26] | First Indian-setting validation/reliability data for phone markerless gait | **Weak alone**; moderate as part of #5 |
| 7 | Overall toolkit competitors | **CROWDED** | OpenCap, OpenCap Monocular, Sports2D, VisionMD-Gait, Ameya | Browser-only on-device + per-measurement reliability flag + published degradation guidance | **Moderate**, mainly through #1 and #4 |

**Bottom line [I]:** the research contribution is directions **4 + 1 together**: "how much does capture quality hurt, and can we tell when it did?" Everything else is either done (2, 3, 7) or needs data you don't have yet (5, 6).
