# Part 2: Dataset scan

Goal: public datasets with **synchronised RGB video + a ground-truth reference** for walking and/or functional tasks. Sources are `N#` in [SOURCES.md](SOURCES.md).
- "Not verified" means I could not confirm the field from the dataset's own documentation. Don't rely on it.
- **Nothing was downloaded.** All checks were from documentation pages, papers and HTTP status. Every candidate with video is far larger than 500 MB, so per the rules no samples were taken.

## Licence reminder for the experiments

Your plan has two different needs:
1. **Publishing results** (numbers, plots) computed on a dataset.
2. **Redistributing derived data**, e.g. MediaPipe landmarks, degraded videos, per-clip error labels, so others can reproduce or train the error model.

Several datasets allow (1) but not (2). In that case, release **code that regenerates** the derived data, not the data itself.

## Table

Columns follow the brief. "Usable for" means G = gait metrics, E = gait events, F = functional tests, D = degradation experiments.

| Name | Link | Access | Licence: publish results? / redistribute derived? | Subjects, population | Tasks | Camera views, resolution, fps | Reference (rate) | Video–reference sync | Size | Usable: G / E / F / D | Red flags |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **OpenCap lab validation** [N27, N69] | https://simtk.org/projects/opencap | Open download from SimTK (no login apparent) | "Apache 2.0 Use Agreement" for all OpenCap datasets [N69]. Publish: yes. Redistribute derived: Apache-2.0 permits, with attribution (verify the README in the download) | **10 healthy** adults | Walking, squats, **sit-to-stand**, drop jumps | **5 RGB cameras** [N69]; OpenCap records 720×1280 @ **60 Hz** [N27] (that the lab videos match is not verified); per-camera views (which is closest to sagittal) not verified | Marker mocap + force plates + EMG [N69, N27] (rates not verified) | Not verified (OpenCap syncs cameras by keypoint-velocity cross-correlation [N27]; video↔mocap method not verified) | Two versions, with and without video (sizes not verified) | G yes / E yes (force plates) / F partial (STS kinematics only, not scored tests) / D yes (60 fps base) | n = 10; identifiable video, so handle respectfully; 60 fps caps frame-rate experiments at ≤ 60 |
| **BioCV** (Bath) [N40] | https://researchdata.bath.ac.uk/1258/ (DOI 10.15125/BATH-01258) | **Access on request** (free; must agree to terms) | Documentation marked "All Rights Reserved"; use limited to biomechanics/machine-vision research; "not to be shared outside the dataset". Publish: yes (research use). Redistribute derived: **no** (assume prohibited) | **15 healthy** (7 M, 8 F) | Walking, running, jumping, hopping | **9 cameras** in a circle at waist height, **1920×1080 @ 200 fps**, wide-angle; participant ~500 px tall | Optical mocap (15 cameras) + force plates (rates not captured here) | Hardware-synchronised (LED sync file `led.c3d` per trial) | **15 × ~15 GB ≈ 225 GB** | G yes / E yes / F no / D **yes, best for frame-rate** (200 fps → 120/60/30/25/15) | Request process; huge; no redistribution; circular rig means no exact sagittal camera (pick the nearest); healthy only |
| **MoVi** [N33] | https://doi.org/10.5683/SP2/JRHDRN (Borealis) | Open download, file by file (no request) | Custom: non-commercial scientific research only; cite; **no distribution or sublicensing** | **90** healthy (60 F, 30 M) | 21 actions incl. **walking**, jogging, running, **sitting**, … | 2 stationary cameras 800×600 @ 30 fps + **2 hand-held iPhone 7, 1080p @ 30 fps** | Qualisys mocap **120 Hz** + 17-sensor IMU suit 120 Hz | Mocap triggers the cameras via ethernet; IMU aligned by cross-correlation | Very large: 1,044 video files of ~300–400 MB each | G yes (short walks in a 3×5 m volume) / E weak (no force plates) / F no / D yes (hand-held phones = real-world degradation) | Short walking volume (few strides); no redistribution; non-commercial |
| **VIDIMU** [N31] | https://zenodo.org/records/7681317 | Open download | **CC BY 4.0**: publish yes; redistribute derived yes (with attribution) | 54 healthy young adults; **16 with simultaneous video + IMU** | 13 daily activities incl. **walking**, line walking, **sit-to-stand** | Commodity/low-res webcam (resolution and fps **not verified**) | 5 IMUs → OpenSim joint angles (rate not verified) | Aligned using simultaneous-acquisition timing references | **42.9 GB** total (small-video archive 1.1 GB; analysis 88 MB) | G partial (IMU joint angles, not mocap) / E weak / F partial (STS) / D partial | Reference is IMU (its own error); camera view not verified; only 16 synced subjects |
| **Topham et al. 2023** (LJMU) [N42] | https://opendata.ljmu.ac.uk/id/eprint/133/ | Open download | **CC BY 4.0** | **64** participants | Casual walks, indoor + **outdoor**, clothing changes | 2 cameras; **8 viewing angles in 45° steps**; 30 fps; ~748,800 frames | Wearable digital goniometer (MOTI) on thigh, upper arm, head at **84 Hz**; 75-keypoint annotations | **Manual** synchronisation (start/stop cues, cropped) | **18 GB** | G weak (no mocap; segment angles only) / E no / F no / D **yes for view angle** | No mocap; manual sync; not a gait-metric gold standard |
| **GPJATK** [N34] | http://bytom.pja.edu.pl/projekty/hm-gpjatk/ | **Download URL returns 404** (2026-10-03) | Not verifiable (page gone) | 32 healthy | Overground walking (166 sequences) | 4 cameras, 960×540 @ 25 fps | Vicon 100 Hz | Synchronised and calibrated (paper) | 6.5 GB (paper) | **Unavailable**; was the Stenum 2021 benchmark [N11] | **Dead link.** Only usable if the authors re-host it (email them) |
| **Human3.6M** [N35] | http://vision.imar.ro/human3.6m/ | Registration from an academic address | Academic use only; must cite the specified papers; may not "sub-license or transfer the dataset". Publish: yes. Redistribute derived: **no** | 11 professional actors | 17 scenarios incl. **Walking**, Walking dog, Walking together, **Sitting on chair** | 4 calibrated cameras, **50 Hz**, "high-resolution" | Mocap (3D joints + angles) | Synchronised (dataset claim) | Large (not verified) | G weak (walking in a small studio, short paths) / E no (no force plates) / F weak (sitting) / D yes | Not gait-lab walking; academic-only; no redistribution |
| **TotalCapture** [N36] | https://cvssp.org/data/totalcapture/ | Registration; agreement signed by a senior representative of your organisation | Research only; no commercial use or redistribution; acknowledge | **5** subjects | ROM, **walking**, acting, freestyle | 8 HD cameras @ 60 Hz | Vicon + IMUs | Fully synchronised | ~1.9 M frames | G weak / E no / F no / D yes | Tiny n; heavy access process |
| **HumanEva-I** [N37] | http://vision.cs.brown.edu/humaneva/ | **Site unreachable** (2026-10-03) | Not verifiable | 4 | Walking + others | Multi-camera | Mocap | Synchronised (paper) | — | — | Unreachable; tiny |
| **CMU Graphics Lab MoCap** [N38] | http://mocap.cs.cmu.edu/ | Open | "May be copied, modified, or redistributed without permission" | Many | Many incl. walking | **Video availability and sync not verified** in this scan | Mocap | Not verified | — | Not usable until video sync is verified | Primarily a mocap library |
| **AddBiomechanics** [N39] | https://addbiomechanics.org/download_data.html | Open | CC BY 4.0 | 273 | Walking, running, others | **No RGB video** | Markers, GRF, IK/ID | — | Large (~4 h download at 50 Mbps) | **Not usable** for video benchmarks (useful only for reference-metric code) | No video |
| **One-Legged Stand Test (PhysioNet)** [N44] | https://physionet.org/content/olst-mocap-forceplate-radar/1.0/ | Open | CC BY 4.0 | 32 (15 young, 17 older) | One-legged stand (balance) | **No RGB video** (radar only) | Mocap 100 Hz, force plates 1200 Hz | — | 15.1 GB | **Not usable** for video | No video |
| **mobile-gaitlab / video-gaitlab (Kidziński 2020)** [N41] | https://simtk.org/projects/video-gaitlab | Open (SimTK) | Processed trajectories **CC BY-NC 2.0**; code Apache-2.0 with a pending Stanford patent | Children with **cerebral palsy** (1,026 patients in the paper; snippet) | Clinical gait | **Raw video not public**: OpenPose keypoints only | Lab-derived clinical gait parameters | Pre-aligned keypoints ↔ parameters | Not verified | G partial (keypoint → parameter learning) / E no / F no / D **no** (no pixels to degrade) | Can't run other pose models or degrade; non-commercial |
| **GAVD** [N43] | https://arxiv.org/abs/2407.04190 | Links to online videos | arXiv non-exclusive (paper); video rights belong to the original uploaders | > 400 subjects, 1,874 sequences | Normal/abnormal gait | In-the-wild online videos | **Clinical labels only** | — | — | Not usable for accuracy (no kinematic ground truth) | Third-party video rights |
| **VisionMD-Gait data** [N6] | https://github.com/mea-lab/GaitValidation | Open repo | Paper states CC BY-NC-ND 4.0; **repo has no licence file** | 34 (24 healthy, 10 dizziness) | Walking laps | Frontal smartphone; **only one demo video in repo**; feature outputs + sensor exports | Wearable sensors (Noraxon exports) | — | Small | Not usable for video benchmarks | No raw videos |
| **Datasets behind the FUNDAMENTALS_REVIEW validation studies** | — | — | — | — | — | — | — | — | — | — | Stenum 2021 → GPJATK (dead link); Yang & Park 2024 → "data contained within the article" [N21]; Menychtas 2023 → "will be made available by the authors" [N63]; Parati 2023 → "on reasonable request" [N64]; Rode 2025 → not public [N4]; Natraj 2025 → on request [N19]. **None is an open video + mocap download.** |

## Functional tests: the clear answer

**No public dataset combines RGB video with a ground-truth reference for TUG, 30-s chair stand, or balance holds.**
- The public TUG datasets are **IMU-only** (UMATUG, the Mendeley fall-risk set) [N45].
- The public balance dataset has **no video** [N44].
- The closest is **sit-to-stand with mocap + force plates** in the **OpenCap lab data** (n = 10) [N27, N69]. It supports STS kinematics and per-repetition timing from force plates. It does not support a scored 30-s or 5× test.

So functional tests require your own data collection, with ethics approval and consent, if you want any accuracy claim. Given that the field is also CROWDED (NOVELTY_SCAN §3), defer them.

## Top 3 for Pillars 1–3

1. **OpenCap lab validation data**: primary benchmark.
   - It is the only open-download dataset with phone-class video (60 fps), marker mocap **and force plates** for walking and sit-to-stand.
   - It has a permissive licence (Apache 2.0 use agreement) and five views, so view angle can be studied.
   - It supports all three pillars: gait metrics, events from force plates, degradation from a 60 fps base, and STS as a later functional-test proxy.
   - Weakness: n = 10. Use leave-one-subject-out evaluation and report CIs.
   - **First task:** download the no-video version (smaller), read the README, and confirm the per-camera views, mocap rate and sync. Several fields above are not verified.
2. **BioCV**: the degradation workhorse.
   - 200 fps HD from 9 hardware-synchronised cameras plus force plates is ideal for **controlled frame-rate curves** (200 → 15 fps by decimation) and for ground-truth gait events.
   - 15 subjects adds to OpenCap's 10.
   - Costs: an access request; ~225 GB (work subject by subject or camera by camera, which is within the rules as long as nothing is committed); no redistribution of derived data.
3. **MoVi**: scale and realism for the error-prediction model.
   - 90 subjects with mocap, plus **hand-held iPhone** video: real camera shake and phone compression.
   - That is exactly the variation an error predictor must learn, and 90 subjects make leave-subject-out training credible.
   - Weaknesses: short walks in a 3×5 m volume (few strides), no force plates (events from mocap foot markers instead), non-commercial, no redistribution.

**Honourable mentions:**
- **VIDIMU** (CC BY 4.0, includes sit-to-stand; IMU reference) is useful as a secondary, fully redistributable set.
- **Topham 2023** (CC BY 4.0, 8 view angles, 64 participants) is useful only for view-angle robustness of *detection* and stability, because it has no mocap.

**[I] Dataset risk summary:**
- The single best side-view benchmark (GPJATK) is offline.
- The best high-fps set (BioCV) is gated.
- The largest set (MoVi) has short walks.

The plan must not depend on a dataset you haven't yet downloaded and inspected. Month 1 starts with verifying OpenCap.
