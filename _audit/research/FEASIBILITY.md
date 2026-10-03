# Part 3: Feasibility checks

Sources: `N#` in [SOURCES.md](SOURCES.md). [E] is evidence, [I] is inference. "Anecdotal" marks forum/issue reports.

## 1. MediaPipe Pose Landmarker for Web (Tasks API)

| Question | Answer | Basis |
|---|---|---|
| Does it run in mobile browsers? | **Yes, officially.** The web sample's prerequisites are "a device that can access the web using Chrome, Firefox, or Safari" and "for iOS devices, iOS 16 or later". The web guide documents IMAGE and VIDEO running modes and `detectForVideo` with timestamps. | [E] N46c (sample README), N46b |
| Mid-range Android specifically? | **No official mid-range Android browser benchmark exists.** The official guides contain **no latency tables** (checked: none on the overview or web pages). | [E] N46a, N46b |
| Reported frame rates | Native, not browser (2020 BlazePose blog): Pixel 4 CPU lite ~30 fps, full ~15 fps; GPU lite ~40+ fps, full ~25+ fps. Browser rates on mid-range Android: **no official numbers**. A GitHub issue reports GPU delegate giving no speed-up in one setup (anecdotal). | [E] N47; anecdotal N70 |
| Measured on *your* laptop | Legacy `mp.solutions.pose` (full) decoded and processed 505 frames of the 480p sample clip in 6.84 s, **≈ 74 fps on the Apple M3** (8 GB) | [E] `_audit/probes/out_profile_walk01.txt` (this repo) |
| UI blocking | `detect()`/`detectForVideo()` run synchronously and block the UI thread; the guide recommends a Web Worker | [E] N46b |
| Same outputs as Python? | Yes in structure: both return 33 landmarks in **normalised image coordinates** with `visibility` and `presence`, plus **world landmarks** in metres (hip-midpoint origin), plus optional segmentation masks | [E] N46a, N46b |
| Same model in both? | **Yes, verifiably.** The official web sample loads `…/pose_landmarker/pose_landmarker_{lite,full,heavy}/float16/1/pose_landmarker_*.task` from `storage.googleapis.com`. The official Python/Raspberry Pi sample downloads the **same** `pose_landmarker_heavy/float16/1/…task` URL. | [E] N46c |
| Same library version in both? | npm `@mediapipe/tasks-vision` **1.0.1** and PyPI `mediapipe` **1.0.1**, both current on 2026-10-03, so they can be pinned to the same release | [E] N46d |
| Identical numbers across runtimes? | **Not guaranteed, unverified.** WASM CPU vs WebGL/WebGPU vs Python CPU delegates can differ numerically. | [I] Add a golden equivalence test (same clip → per-landmark max diff) and report it. If they differ, the error model must be trained on landmarks from the deployed runtime. |

**Implication for GaitScan [I]:**
- Pin the `.task` file (model version `float16/1` plus SHA-256) and the library version in both runtimes.
- Run the benchmark in Python for throughput.
- Check equivalence on a fixed clip set in a headless browser (Playwright) before any accuracy claim is attached to the browser app.
- **Note:** the repo currently pins legacy `mediapipe==0.10.9` (the old `solutions` API). Moving to 1.0.1 Tasks is already in the V2 plan, and it also clears the two protobuf advisories.

## 2. Alternative pose models for the benchmark

| Model | Licence | Laptop CPU? | Colab? | In-browser? | Notes |
|---|---|---|---|---|---|
| **MediaPipe Pose Landmarker** (lite/full/heavy) | Apache-2.0 (google-ai-edge; model card not re-checked) | Yes (≈ 74 fps measured, full, legacy API) | Yes | **Yes** (official) | 33 landmarks incl. heel and foot index (useful for events) |
| **RTMPose** (MMPose) | Apache-2.0 [N50] | **Yes**: RTMPose-m "90+ FPS" on an i7-11700; -s "200+"; -t "300+" (excludes detector) [N48] | Yes | **Not officially** (ONNX export exists [N48]; onnxruntime-web is plausible but unverified) | 17 COCO keypoints by default (no heel). Use RTMW/whole-body or Halpe-26 variants for feet (verify) |
| **rtmlib** | Apache-2.0 [N50] | Yes (lightweight RTMPose inference without the MMPose stack) | Yes | No | Easiest way to run RTMPose on a laptop. Used by Sports2D (per Sports2D docs; not re-verified) |
| **ViTPose** (S/B/L/H) | Apache-2.0 [N49] | Impractical for full video at scale [I] | **Yes (GPU)** | No | COCO AP 73.8–79.1 [N49]; also the keypoint detector inside OpenCap Monocular [N28c] |
| **HRNet** | MIT [N50] (repo last pushed 2021) | Slow [I] | Yes | No | Used by OpenCap [N27]; older |
| **OpenPose** | **Custom non-commercial** (GitHub: NOASSERTION) [N50] | Slow on CPU | Yes (GPU) | No | Historical baseline (Stenum 2021); licence restricts reuse |
| **AlphaPose** | Custom (NOASSERTION) [N50] | — | Yes | No | Licence unclear, so avoid |
| **MoveNet / BlazePose (TF.js)** | Apache-2.0 (tfjs-models) [N50] | Yes | Yes | **Yes** | A second in-browser option for a browser-only comparison |
| **YOLO-pose (Ultralytics)** | **AGPL-3.0** [N50] | Yes | Yes | Via export | AGPL is a problem for a permissively licensed library, so avoid |

**Recommended benchmark set [I]:**
- **MediaPipe lite/full/heavy**: the deployment target.
- **RTMPose-m via rtmlib**: the strongest CPU-friendly open model.
- **ViTPose-B on Colab**: the "high-accuracy reference", if Colab time allows.

That gives three families and three permissive licences. Skip OpenPose and AlphaPose (licences) and YOLO-pose (AGPL).

## 3. Compute reality

All figures are **estimates [I]**. Assumptions are stated so you can rescale them.

**Workload sketch (OpenCap lab data):**
- 10 subjects × walking + STS × ~3 trials × 2 views nearest to sagittal ≈ 120 clips.
- At ~5 s × 60 fps ≈ 300 frames per clip, that's ≈ 36k frames per clean pass.

**Degradation grid:** one-factor-at-a-time, not full factorial:
- frame rate: 60/30/25/15;
- resolution: 1080/720/480/360 long side;
- H.264 CRF: 18/28/35/42;
- brightness/gamma + noise: 3 levels;
- yaw: from the 5 cameras;
- plus 3 "budget-phone" combined presets.

That's ≈ 20 conditions. Lower fps reduces frames, so ≈ 0.5–0.7 M frames per model.

**Throughput:**
- MediaPipe full ≈ 74 fps measured here, so ≈ 2–3 CPU-hours per pass.
- Lite is faster; heavy is several times slower (unverified), roughly 6–12 h.
- RTMPose-m on CPU: the same order as MediaPipe (the 90+ fps figure excludes the person detector [N48]).
- ViTPose-B: Colab GPU only. Free-tier session limits and GPU availability vary and are **unverified**, so run in resumable chunks and cache landmarks.

**Adding datasets:**
- BioCV (15 subjects, 200 fps source): decimating to ≤ 60 fps keeps the frame count similar per condition, roughly 1.5–2× the OpenCap workload.
- MoVi: process only the walking and sitting clips from the 2 phone views.

**Error-prediction model:**
- A few thousand (clip, condition, model) rows × ~30 features.
- Gradient boosting, quantile regression and split-conformal intervals train in **seconds to minutes on the laptop**.
- A tiny 1D-CNN event detector, if you keep it as an ablation, takes minutes on CPU.

**Storage:**
- Never store degraded videos. Degrade on the fly with ffmpeg, run pose, and cache only landmarks (33 × 4 floats × frames, i.e. kilobytes per clip).
- Raw dataset storage is the real constraint. BioCV ≈ 225 GB, so process one subject at a time on an external drive and delete raw files after caching landmarks (licence permitting; you keep only derived numbers locally, never redistributed).

**Verdict [I]:** feasible on the M3 laptop plus free Colab. Expect **tens of CPU-hours** spread over overnight runs for the full grid. No paid GPU is needed unless ViTPose-L/H is added.

The binding constraints are **your hours** and **dataset download and storage**, not FLOPs.

## 4. Venues (2027)

Fees and deadlines change. "Unverified" means I could not open the official page.

| Venue | Scope fit | Typical review time | Open-access fee | Deadline |
|---|---|---|---|---|
| **arXiv** (cs.CV / eess.IV) | Any. Post first, to timestamp the work | Moderation ~1–2 days (unverified) | Free | Rolling |
| **JOSS** (Journal of Open Source Software) [N57] | The pip library itself (research software) | Open GitHub review; duration not stated | **Free** (diamond OA) | Rolling. **Requires ≥ 6 months of public development history** and evidence of research impact; not eligible for thin wrappers or pre-trained models |
| **IEEE EMBC 2027** [N55] | Strong fit (biomedical signal/vision, short paper) | Conference cycle | No APC; **full conference registration required** ("student rates do not support a full paper", EMBC 2026 CFP) | Conference **11–15 July 2027, Singapore**. **Submission deadline unverified**: the 2027 CFP doesn't list it yet; EMBC 2026 asked for 4–7 page full papers with no deadline extensions |
| **CVPR 2027 workshops** (e.g. CV in Sports, CV for clinical translation, PhysHuman; all ran in 2026) [N56] | Good fit for a degradation/benchmark paper | Workshop cycle, ~1–2 months (unverified) | No APC; workshop registration (unverified) | CVPR 2027 is **20–25 June 2027, Seattle** (snippet-level). Main-track deadline 16 Nov 2026 (snippet). **2027 workshop list and deadlines unverified**; workshops usually announce early in the year |
| **Sensors** (MDPI) | Good fit for validation/benchmark | Fast (unverified) | **CHF 2,600** (snippet; official page blocked) | Rolling |
| **JMIR Formative Research** [N51] | Fits a feasibility/validation study with a human component | Not stated | **US$2,500** (official page; a snippet said $1,500, which is wrong) + 7% non-card surcharge | Rolling |
| **PLOS ONE** | Fits rigorous small studies; methodological soundness, not novelty | Months (unverified) | **US$2,477** (snippet; official page blocked); fee-assistance programme exists (snippet) | Rolling |
| **Gait & Posture** (Elsevier) | Best domain fit; harder | Months (unverified) | Subscription route **free**; optional OA ≈ US$3,890 (snippet) | Rolling |

**[I] Realistic sequence:**
1. arXiv preprint around month 4.
2. Submit to a CVPR 2027 workshop (if a matching one is announced) **or** EMBC 2027 (if the deadline falls after your preprint), with Gait & Posture (free subscription route) as the journal target.
3. JOSS once the library has six months of public history.

**[I] Avoid paying an APC as a student unless a waiver applies.** Gait & Posture's subscription route and PLOS's fee assistance are the zero- or low-cost journal options.
