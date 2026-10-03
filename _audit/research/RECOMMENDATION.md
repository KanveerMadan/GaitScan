# Part 4: Recommendation

Based on [NOVELTY_SCAN.md](NOVELTY_SCAN.md), [DATASETS.md](DATASETS.md) and [FEASIBILITY.md](FEASIBILITY.md). Sources are `N#` in [SOURCES.md](SOURCES.md). [E] is evidence, [I] is inference.

## Executive summary (15 lines)

1. **Most of the broad toolkit is already done.** OpenCap and OpenCap Monocular are more accurate (N27, N28); Sports2D is already the pip single-camera angle tool (N29); Ameya automates TUG, chair stands and SPPB at ICC ≥ 0.93 in 228 people (N13).
2. **Learned gait-event detection is crowded too** (Cotton 2022 trained on 7,000+ videos; VisionMD-Gait 2026), and heuristics already reach about 2 frames of error.
3. **Two gaps are real.** (a) How much budget-phone capture conditions (fps, resolution, compression, light, angle) degrade *gait-metric* error against mocap. Nobody has published controlled degradation curves; PoseBench measures image-level keypoint AP only.
4. (b) Predicting each single-phone clip's measurement error so unreliable recordings can be rejected. Calibrated uncertainty exists only for *multiview* systems (Donahue 2026).
5. **The strongest paper combines them.** Degradation curves for MediaPipe, RTMPose and ViTPose on public video + mocap data, plus a calibrated error predictor with a reject option, evaluated leave-subject-out.
6. **Data:** OpenCap lab data (open, Apache 2.0, video + mocap + force plates, walking + sit-to-stand, n = 10) is the primary set. BioCV (200 fps, on request, n = 15) is for frame-rate curves. MoVi (n = 90, hand-held iPhones) is for training the error model.
7. **Functional tests: no public video + ground-truth dataset exists for TUG, 30-s chair stand or balance.** They would need your own participants, and the area is crowded, so defer them. Sit-to-stand from OpenCap data is the only cheap proxy.
8. **Compute is not the bottleneck.** MediaPipe ran at ~74 fps on your M3. The full grid is tens of CPU-hours; ViTPose needs Colab GPU in chunks; the error model trains in minutes.
9. **The in-browser runtime is verified feasible.** MediaPipe Tasks web and Python load the same `.task` model files, and npm and PyPI are both at 1.0.1. There is no official mobile-browser speed benchmark, so measure it yourself.
10. **Pillar verdicts.** Measure: reframe to gait + optional sit-to-stand; drop TUG and balance for now. Know-when-wrong: keep, as the ML contribution. Prove-it: keep, as the paper. Repeat-measurement MDC study: later, with ethics approval.
11. **Main risks:** n = 10–15 per dataset (modest claims only); BioCV is gated and GPJATK (the classic side-view set) is offline; the Cotton/Donahue group could publish monocular uncertainty first.
12. **Mitigations:** OpenCap-only results are publishable alone; preprint by month 4; report confidence intervals; keep claims to "healthy adults, lab capture, synthetic degradation".
13. **By month 2:** a verified benchmark pipeline and clean-video baselines. **By month 4:** full curves, the error model, an arXiv preprint and a browser demo with a reliability flag. **By month 6:** submission, pip release, and a small real-phone check.
14. **Skip** OpenPose, AlphaPose (restrictive licences) and YOLO-pose (AGPL). **Don't pay an APC** unless waived; arXiv, CVPR workshop or EMBC, the Gait & Posture subscription route and JOSS are free or low cost.
15. **Net:** narrow the "mobility toolkit" to *"Know when your phone gait measurement is wrong"*: a benchmark plus calibrated reject option, shipped as a browser tool and a library.

---

## 1. Pillar verdicts

| Pillar | Verdict | Precise novel contribution (one sentence) |
|---|---|---|
| **1. Measure** | **Reframe** (narrow) | No research novelty on its own [E: N27–N29, N13]. It is the instrument: an on-device, browser-only, pinned-model pipeline for cadence, step/stride time and sagittal knee angle, with step length/speed only when calibrated. **Sit-to-stand timing** is optional because OpenCap data covers it. **TUG, 30-s chair stand and balance holds are dropped for now**: crowded [N13] and no public ground truth (DATASETS.md). |
| **2. Know when it's wrong** | **Keep: the ML contribution** | The first per-clip, per-metric error model for **single-phone 2D** gait measurement. It is trained against mocap on degraded and real-phone clips, outputs calibrated intervals (split-conformal) and a reject decision, and is evaluated with leave-subject-out coverage and risk–coverage curves. The closest work [N1, N2] is multiview only; [N3] classifies video quality without linking it to error. The **learned event detector is dropped as a contribution** [N6, N8, N9]: keep Zeni-style heuristics and report event-timing error as one outcome. |
| **3. Prove it** | **Keep: the paper.** Benchmark now; MDC study later | Controlled degradation curves (fps, resolution, compression, brightness/noise, camera yaw) for gait-metric error vs mocap across MediaPipe lite/full/heavy, RTMPose and ViTPose on the same synchronised clips. Nothing comparable was found [N4, N7, N19–N21]. The **between-day MDC study** is a genuine but data-dependent gap [N22–N24]. Defer it until ethics approval and participants exist. |

## 2. The single strongest paper

- **Working title:** *"Good enough to measure? Capture-quality degradation curves and calibrated failure prediction for single-smartphone markerless gait metrics."*
- **Research questions:**
  1. How do frame rate, resolution, compression, illumination/noise and camera yaw degrade the error of cadence, step/stride time, gait-event timing and peak sagittal knee flexion relative to marker mocap, and does this differ between pose models (MediaPipe lite/full/heavy, RTMPose, ViTPose)?
  2. Can a lightweight model using only pose-agnostic quality signals (visibility, jitter, bone-length variance, foot-keypoint dropout, apparent yaw, resolution, fps, bitrate) predict each clip's error well enough to give calibrated intervals and reject unreliable clips?
- **Datasets:**
  - OpenCap lab validation data (primary; walking + STS; force plates for events) [N27, N69];
  - BioCV for frame-rate curves from 200 fps [N40];
  - MoVi hand-held iPhone clips as "real-world" error-model training and test [N33].

  Report each dataset separately; don't pool them silently.
- **Methods:**
  - **Degradation:** ffmpeg-generated conditions applied one factor at a time, plus 3 combined "budget phone" presets. Camera yaw comes from the existing multi-camera views.
  - **Pipeline:** the same `gaitcore` v2 pipeline for every model, with Zeni-style events and peak knee flexion per stride.
  - **Reference metrics:** computed from mocap with the same definitions; events from force plates where available.
  - **Error model:** gradient-boosted quantile regression + split-conformal calibration; leave-one-subject-out (and leave-one-dataset-out as a stress test).
  - **Baselines:** raw MediaPipe visibility thresholding; a rule-based quality gate.
- **Metrics:**
  - MAE/RMSE and Bland–Altman bias ± LoA per metric and condition;
  - event timing error (ms) and missed/extra event rates;
  - degradation curves with bootstrap CIs over subjects;
  - for the predictor: Spearman correlation of predicted vs actual error, interval coverage at 80/90/95%, interval width, and risk–coverage / AURC for selective prediction.
- **Expected contribution:**
  1. Practical capture guidance with numbers ("≥ 30 fps and CRF ≤ 28 keep knee error within X°").
  2. A calibrated reject option for monocular phone gait.
  3. An open benchmark harness that regenerates all derived data from the original datasets, so licences are respected.
- **Why it isn't done:**
  - PoseBench degrades images but measures keypoint AP, not biomechanics [N20];
  - Natraj compared two existing setups, not controlled factors [N19];
  - view studies vary only the angle [N4, N7, N21];
  - calibrated uncertainty exists only for multiview systems [N1, N2];
  - the EVGS quality model wasn't validated against measurement error [N3].

  This scan found no paper combining controlled degradations, gait metrics against mocap, several pose models, and per-clip error prediction. It is not a systematic review, so search once more before submitting.
- **Honest limits to state:**
  - healthy adults in lab capture;
  - synthetic degradation ≠ real phone pipelines (rolling shutter, auto-exposure, stabilisation);
  - n = 10–15 per dataset;
  - no clinical populations.

## 3. Functional-test scope

| Test | Now | Later | Never/defer | Why |
|---|---|---|---|---|
| Sit-to-stand (repetition timing, trunk/knee kinematics) | **Optional, now** | — | — | Only test with public video + mocap + force plates (OpenCap lab, n = 10) [N27, N69] |
| 5× sit-to-stand total time | — | **Later** (own data) | — | OpenCap STS trials aren't a scored 5×STS; agreement claims need your participants. Ameya already reports ICC 0.995 [N13] |
| 30-s chair stand | — | Later (own data) | — | No public video ground truth; crowded [N13, N17, N18] |
| TUG | — | — | **Defer** | No public video ground truth; crowded [N13, N14, N16]; needs a turn and a 3 m walkway in your own study |
| Balance holds (4-stage) | — | — | **Defer** | No public video ground truth (the PhysioNet set has no video [N44]); SPPB stands already done [N13]; accelerometer apps exist [N66] |

## 4. Risks and mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| **OpenCap data doesn't match expectations** (views not near-sagittal, sync or rates unclear) | Medium (several fields unverified) | High | **Week 1:** download the no-video version + README and verify before building anything. Fall back to MoVi + BioCV. |
| **BioCV access delayed or refused** | Medium | Medium | Request it in week 1. The paper stands on OpenCap + MoVi; BioCV only strengthens the frame-rate curve. |
| **GPJATK offline** (the classic side-view benchmark) | Already true | Low–medium | Email the authors; if re-hosted, add as a Stenum-comparable set. |
| **Novelty overlap** (Cotton/Donahue group publishes monocular uncertainty, or a degradation paper appears) | Medium | High | Preprint by month 4. Keep the degradation-curve half, which is useful even if the predictor half is scooped. Re-search arXiv monthly. |
| **Small n**, so the error model overfits | High | Medium | Leave-subject-out; simple models (GBM, linear quantile); conformal calibration; report CIs; claim "within these datasets". |
| **Synthetic ≠ real phone degradation** | Certain | Medium | Name it as a limitation. In months 5–6, add a small real-phone check (several phones, a few consenting volunteers, ethics approval if publishing human data) with no mocap. Compare against your own 120/240-fps reference recording for timing metrics only. |
| **Licence violations** (redistributing derived data from BioCV/MoVi/Human3.6M) | Medium if careless | High | Release code + manifests that regenerate the derived data. Publish only results for non-redistributable sets. Keep OpenCap/VIDIMU-derived data (permissive) as the shareable demo. |
| **Compute or storage** (BioCV ~225 GB, Colab limits) | Medium | Low–medium | Process subject by subject; cache landmarks only; ViTPose optional. |
| **Time** (10–15 h/week, college load) | High | High | Hard scope: no functional tests, no MDC study, no SaaS features until the preprint exists. Every month ends with a committed, showable artefact. |
| **Browser-runtime numbers differ from Python** | Medium | Medium | Golden equivalence test (same clip, Playwright, per-landmark max diff). If they differ, train/evaluate the error model on browser-runtime landmarks for the demo. |

## 5. Order of work (4–6 months at 10–15 h/week)

The principle: every month ends with something showable, and the preprint comes before any product polish.

**Month 1: data and pipeline truth (~50 h)**
- Week 1:
  - download the OpenCap lab data (no-video version first) and verify views, rates, sync and README;
  - request BioCV access;
  - pick the MoVi walking/sitting subset.
- Weeks 1–2: move `gaitcore` to MediaPipe Tasks 1.0.1 with a pinned `.task` + SHA-256 (already in the V2 plan; also clears the protobuf advisories).
- Weeks 2–4:
  - mocap → reference metrics (same definitions);
  - video → landmarks → metrics;
  - an alignment check;
  - the first clean-video accuracy table for MediaPipe full vs mocap on OpenCap walking.
- **Showable:** the benchmark repo plus a baseline table that reproduces the order of magnitude in Stenum 2021/2024 [N11, N12].

**Month 2: models and degradations (~50 h)**
- RTMPose (rtmlib) and MediaPipe lite/heavy; ViTPose on Colab if time allows.
- ffmpeg degradation harness (one factor at a time + presets); landmark cache.
- First degradation curves (fps, CRF, resolution) on OpenCap.
- **Showable (by end of month 2):** a figure of "knee-angle and cadence error vs frame rate/compression for 3–5 models" plus a blog-style README.

**Month 3: error prediction (~50 h)**
- Feature extraction (quality signals); GBM quantile model; split-conformal intervals; leave-subject-out.
- Risk–coverage and coverage plots; comparison with visibility-threshold and rule-gate baselines.
- Add BioCV frame-rate curves if access has arrived; MoVi as the real-world test.
- **Showable:** the predictor's calibration results.

**Month 4: preprint + demo (~50 h)**
- Write and post the **arXiv preprint**.
- Browser demo: MediaPipe Tasks Web in a Web Worker + quality features + the error model (exported to ONNX or reimplemented: a small GBM or linear model). Shows per-metric values with intervals or "unreliable: re-record because …".
- Golden test for browser vs Python landmarks.
- **Showable (by end of month 4):** a preprint link plus a live demo URL. This is the MS-application artefact.

**Month 5: submission + release (~45 h)**
- Submit to a CVPR 2027 workshop or EMBC 2027 (whichever deadline fits; both unverified) or Gait & Posture.
- Publish the pip package (`gaitcore` + benchmark CLI).
- Small real-phone check with no mocap, timing metrics vs a high-fps reference recording, consenting volunteers.

**Month 6: buffer and next step (~40 h)**
- Revisions; README validation table; JOSS submission once the repo has ≥ 6 months of public history [N57].
- If time and ethics allow, start planning the between-day MDC study (direction 5), possibly in an Indian setting (direction 6), as the follow-up paper.

**Realistically done:**
- **Month 2:** verified pipeline, baseline accuracy, first degradation curves.
- **Month 4:** preprint + working browser tool with a reliability flag.
- **Month 6:** submitted paper, pip release, real-phone sanity data, MDC study planned.

## What I need from you

1. Confirm that you can store about 50–250 GB locally or externally (BioCV is optional).
2. Confirm that the ~50 h/month assumption is realistic.
3. Say whether a supervisor or co-author is available. It matters for workshop and journal credibility, and for any human-subject follow-up.
