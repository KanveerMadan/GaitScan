# Sources: Novelty & Dataset Scan (2026-10-03)

Read status:
- **[read: full]**: I opened the article/page itself. For journal articles this means the full text, via the publisher page, PMC, or the Europe PMC full-text XML API. Extraction was done with a fetch tool, so the full article was processed but not every line was read by me personally.
- **[read: abstract]**: only the abstract or landing page (usually arXiv `/abs/`).
- **[snippet only]**: only a search-engine snippet or third-party summary. Treat the details as unverified.
- **[checked]**: a link or metadata check (HTTP status, GitHub API, package registry), not the content.

IDs (N#) are referenced from the other files in this folder.

## Uncertainty, error prediction, quality control (Direction 1)
- **N1** Donahue S, et al. *Calibrated Uncertainty for Trustworthy Clinical Gait Analysis Using Probabilistic Multiview Markerless Motion Capture.* arXiv 2601.22412 (v1 2026-01-29, v2 2026-05-29); EMBC special issue. https://arxiv.org/abs/2601.22412 **[read: abstract]**
- **N2** Cotton RJ, Sinz F. *Biomechanical Reconstruction with Confidence Intervals from Multiview Markerless Motion Capture.* arXiv 2502.06486 (2025-02-10). https://arxiv.org/abs/2502.06486 **[read: abstract]**
- **N3** Arumugam Jeeva R, et al. *Automated Video Quality Assessment for the Edinburgh Visual Gait Score (EVGS).* Methods Protoc 2025;8(4):71. https://pmc.ncbi.nlm.nih.gov/articles/PMC12286148/ **[read: full]**
- **N4** Rode et al. *Assessment of monocular human pose estimation models for clinical movement analysis.* Sci Rep 2025. https://pmc.ncbi.nlm.nih.gov/articles/PMC12589393/ **[read: full]**
- **N5** Chan R. *Detecting Pose Estimation Failures via Keypoint Self-Consistency.* arXiv 2608.03516 (2026-08-04); object pose, not human. https://arxiv.org/abs/2608.03516 **[read: abstract]**
- **N7** Chen D, Peng H, Hu Y, Cheung KMC. *Selecting Optimal Camera Views for Gait Analysis: A Multi-Metric Assessment of 2D Projections.* arXiv 2509.17805 (2025-09-22). https://arxiv.org/abs/2509.17805 **[read: abstract]**
- **N61** *Learning to Acquire the Quality of Human Pose Estimation* (pose quality / OKS prediction), TCSVT 2020. https://gcatnjust.github.io/ChenGong/paper/zhao_tcsvt20.pdf **[snippet only]**

## Gait events from keypoints (Direction 2)
- **N8** Zhang L, et al. *Detecting Heel Strike and toe off Events Using Kinematic Methods and LSTM Models.* arXiv 2503.00794 (v1 2025-03-02; ICARM 2026). https://arxiv.org/abs/2503.00794 **[read: abstract]** (input modality not stated in the abstract)
- **N9** Cotton RJ, McClerklin E, Cimorelli A, Patel A, Karakostas T. *Transforming Gait: Video-Based Spatiotemporal Gait Analysis.* EMBC 2022; arXiv 2203.09371. https://arxiv.org/abs/2203.09371 **[read: abstract]**
- **N10** Le QHT, Pham HH. *Learning to Estimate Critical Gait Parameters from Single-View RGB Videos with Transformer-Based Attention Network.* ISBI 2024; arXiv 2312.00398. https://arxiv.org/abs/2312.00398 **[read: abstract]**
- **N62** *Validation of portable in-clinic video-based gait analysis for prosthesis users.* Sci Rep 2024. https://www.nature.com/articles/s41598-024-53217-7 **[snippet only]** (page blocked)

## Benchmarks and validations of monocular gait measurement
- **N11** Stenum J, Rossi C, Roemmich RT. *Two-dimensional video-based analysis of human gait using pose estimation.* PLoS Comput Biol 2021. https://journals.plos.org/ploscompbiol/article?id=10.1371%2Fjournal.pcbi.1008935 (full text via Europe PMC PMC8099131) **[read: full]**
- **N12** Stenum J, et al. *Clinical gait analysis using video-based pose estimation: Multiple perspectives, clinical populations, and measuring change.* PLOS Digit Health 2024. https://journals.plos.org/digitalhealth/article?id=10.1371%2Fjournal.pdig.0000467 **[read: full]**
- **N19** Natraj et al. *3D pose estimation for scalable remote gait kinematics assessment.* npj Digit Med 2025. https://pmc.ncbi.nlm.nih.gov/articles/PMC12800279/ **[read: full]**
- **N20** Ma S, Zhang J, Cao Q, Tao D. *PoseBench: Benchmarking the Robustness of Pose Estimation Models under Corruptions.* arXiv 2406.14367. https://arxiv.org/abs/2406.14367 **[read: abstract]**
- **N21** Yang J, Park K. *Improving Gait Analysis Techniques with Markerless Pose Estimation Based on Smartphone Location.* Bioengineering 2024. https://pmc.ncbi.nlm.nih.gov/articles/PMC10886083/ **[read: full]** (data statement: "Data are contained within the article")
- **N58** *Application of video frame interpolation to markerless, single-camera gait analysis.* https://www.researchgate.net/publication/370382633_Application_of_video_frame_interpolation_to_markerless_single-camera_gait_analysis **[snippet only]**
- **N59** *Influence of the Camera Viewing Angle on OpenPose Validity in Motion Analysis.* https://www.researchgate.net/publication/388511770_Influence_of_the_Camera_Viewing_Angle_on_OpenPose_Validity_in_Motion_Analysis **[snippet only]**
- **N63** Menychtas D, et al. *Gait analysis comparison between manual marking, 2D pose estimation algorithms, and 3D marker-based system.* Front Rehabil Sci 2023. https://pmc.ncbi.nlm.nih.gov/articles/PMC10511642/ **[read: full]** (data "will be made available by the authors", i.e. on request)
- **N64** Parati M, et al. Sensors 2023 (video goniometer apps). https://pmc.ncbi.nlm.nih.gov/articles/PMC9960424/ **[read: full]** (data "available on reasonable request")

## Functional tests (Direction 3)
- **N13** Bertrand JK, et al. *Validation of a markerless motion capture app for automated scoring of sit-to-stand, timed up and go, and short physical performance battery tests in adults with chronic disease.* PLOS Digit Health 2026;5(1):e0001172. https://pmc.ncbi.nlm.nih.gov/articles/PMC12773808/ **[read: full]**
- **N14** Kamnardsiri T, et al. *Conventional video-based system for measuring the subtask speed of the Timed Up and Go Test in older adults.* PLoS One 2023. https://pmc.ncbi.nlm.nih.gov/articles/PMC10237454/ **[read: full]**
- **N15** Boswell MA, et al. *Smartphone videos of the sit-to-stand test predict osteoarthritis and health outcomes in a nationwide study.* npj Digit Med 2023. https://www.nature.com/articles/s41746-023-00775-1 **[snippet only]**
- **N16** Banarjee et al. *Validation of Computer Vision for Segmenting Timed Up and Go Subtasks from Conventional Video Recordings.* Innov Aging 2025 (conference abstract). https://pmc.ncbi.nlm.nih.gov/articles/PMC12762308 **[read: full]**
- **N17** *Quantitative assessment of the 30-second sit-to-stand test using computer vision technology for physical therapists.* J NeuroEng Rehabil 2026. https://link.springer.com/article/10.1186/s12984-026-01970-3 **[snippet only]**
- **N18** *Cycle Metrics and Strategy Detection for Automated Chair Sit-to-Stand Test Analysis Employing a Single Smartphone.* Ann Biomed Eng 2025. https://link.springer.com/article/10.1007/s10439-025-03943-4 **[snippet only]**
- **N65** *A Smartphone-Based Timed Up and Go Test Self-Assessment for Older Adults* (accelerometer). JMIR Aging 2025. https://pmc.ncbi.nlm.nih.gov/articles/PMC11951819/ **[snippet only]**
- **N66** Sway Balance test–retest (accelerometer). https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9667020/ **[snippet only]**

## Reliability / MDC (Direction 5)
- **N22** de Borba EF, et al. *Effect of Walking Speed on the Reliability of a Smartphone-Based Markerless Gait Analysis System.* Sensors 2025;25(20):6474. https://pmc.ncbi.nlm.nih.gov/articles/PMC12568194 **[read: full]**
- **N23** *Smartphone-Based Markerless Motion Capture for Spatiotemporal Gait Assessment: Applied Within-Session Reliability and Comparability of OpenCap Versus OptoGait.* https://pmc.ncbi.nlm.nih.gov/articles/PMC12944509/ **[read: full]**
- **N24** *Repeatability and minimal detectable change including clothing effects for smartphone-based 3D markerless motion capture.* J Biomech 2024. https://www.sciencedirect.com/science/article/pii/S0021929024003592 **[snippet only]** (page 403)
- **N25** *Validity and Reliability of a Smartphone-Based Gait Assessment in Measuring Temporal Gait Parameters* (phone IMU, not video). https://pmc.ncbi.nlm.nih.gov/articles/PMC12294008/ **[read: full]**

## Low-resource settings (Direction 6)
- **N26** Darici O, Cabak C, Wong JD. *A low-cost markerless motion capture system to automate functional gait assessment: Feasibility study.* PLoS One 2026. https://pmc.ncbi.nlm.nih.gov/articles/PMC13229360/ **[read: full]**
- **N67** *Smartphone-based gait analysis with rhythmic auditory cueing discriminates cognitive impairment stages in a resource-limited African setting.* Age Ageing 2026. https://academic.oup.com/ageing/article-abstract/55/4/afag098/8658474 **[snippet only]** (sensor modality unverified)
- **N68** *Video-Based Gait Assessment Using Machine Learning to Classify Age and Sex in Low-Resource Settings.* JMIR Form Res 2026. https://formative.jmir.org/2026/1/e76755 **[snippet only]** (page content did not load)

## Competitor tools (Direction 7)
- **N27** Uhlrich SD, et al. *OpenCap: Human movement dynamics from smartphone videos.* PLoS Comput Biol 2023 (full text via Europe PMC PMC10586693). https://journals.plos.org/ploscompbiol/article?id=10.1371%2Fjournal.pcbi.1011462 **[read: full]**
- **N28a** Gilon S, Miller EY, Uhlrich SD. *OpenCap Monocular.* arXiv 2603.24733 (2026-03-25). https://www.alphaxiv.org/abs/2603.24733 **[read: abstract]**
- **N28b** OpenCap Monocular project page. https://utahmobl.github.io/OpenCap-monocular-project-page/ **[read: full]**
- **N28c** `utahmobl/opencap-monocular` repository (PolyForm Noncommercial 1.0.0). https://github.com/utahmobl/opencap-monocular **[read: full]** (README)
- **N60** `opencap-org/opencap-core` (Apache-2.0, GitHub API) **[checked]**. https://github.com/opencap-org/opencap-core
- **N6** Liu S, Wong A, Chen S, Antonelli PJ, Guarín DL. *VisionMD-Gait: scalable clinical gait assessment from smartphone videos.* Sci Rep 2026;16:4711. https://pmc.ncbi.nlm.nih.gov/articles/PMC12868619/ **[read: full]**; data repo https://github.com/mea-lab/GaitValidation **[read: full]** (README + folder listing; no repo licence set)
- **N29** Pagnon D, Kim H. *Sports2D: Compute 2D human pose and angles from a video or a webcam.* JOSS 2024, doi:10.21105/joss.06849. https://joss.theoj.org/papers/1d525bbb2695c88c6ebbf2297bd35897 **[read: abstract]**; repo README https://github.com/davidpagnon/Sports2D **[read: full]** (BSD-3-Clause per GitHub API; PyPI `sports2d` 0.8.34 **[checked]**)
- **N30** Pose2Sim (BSD-3-Clause) https://github.com/perfanalytics/pose2sim **[checked]**; FreeMoCap (AGPL-3.0) https://github.com/freemocap/freemocap **[checked]**

## Datasets (Part 2)
- **N31** VIDIMU: Zenodo record https://zenodo.org/records/7681317 **[read: full]**; Sci Data 2023 paper https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10516922/ **[snippet only]**
- **N32** Medrano-Paredes et al. *Paving the Way Towards Kinematic Assessment Using Monocular Video…* arXiv 2510.02264. https://arxiv.org/abs/2510.02264 **[read: abstract]**
- **N33** MoVi: Ghorbani S, et al. PLoS ONE 2021. https://pmc.ncbi.nlm.nih.gov/articles/PMC8211257/ **[read: full]**; Borealis dataverse https://borealisdata.ca/dataset.xhtml?persistentId=doi:10.5683/SP2/JRHDRN **[read: full]**
- **N34** GPJATK: *Calibrated and synchronized multi-view video and motion capture dataset for evaluation of gait recognition.* Multimed Tools Appl 2019. https://link.springer.com/article/10.1007/s11042-019-07945-y **[snippet only]**; download URL http://bytom.pja.edu.pl/projekty/hm-gpjatk/ **[checked: HTTP 404 on 2026-10-03]**
- **N35** Human3.6M EULA https://vision.imar.ro/human3.6m/eula.php **[read: full]**; description http://vision.imar.ro/human3.6m/description.php **[read: full]**
- **N36** TotalCapture https://cvssp.org/data/totalcapture/ **[read: full]**
- **N37** HumanEva http://vision.cs.brown.edu/humaneva/ **[checked: unreachable 2026-10-03]**; paper https://www.cs.ubc.ca/~lsigal/Publications/EHuM_Journal_noformat.pdf **[snippet only]**
- **N38** CMU Graphics Lab MoCap FAQ http://mocap.cs.cmu.edu/faqs.php **[read: full]**
- **N39** AddBiomechanics download page https://addbiomechanics.org/download_data.html **[read: full]**
- **N40** Evans M, Needham L, Wade L, et al. *Synchronised Video, Motion Capture and Force Plate Dataset for Validating Markerless Human Movement Analysis* (BioCV). Sci Data 2024 (full text via Europe PMC PMC11604968) **[read: full]**; archive https://researchdata.bath.ac.uk/1258/ **[read: full]**
- **N41** Kidziński Ł, et al. Nat Commun 2020. https://www.nature.com/articles/s41467-020-17807-z **[snippet only]**; SimTK video-gaitlab https://simtk.org/projects/video-gaitlab **[read: full]**; repo https://github.com/stanfordnmbl/mobile-gaitlab **[read: full]**
- **N42** Topham LK, et al. *A diverse and multi-modal gait dataset of indoor and outdoor walks acquired using multiple cameras and sensors.* Sci Data 2023 (Europe PMC PMC10220063) **[read: full]**; LJMU repository https://opendata.ljmu.ac.uk/id/eprint/133/ **[read: full]**
- **N43** Ranjan R, et al. *Computer Vision for Clinical Gait Analysis: A Gait Abnormality Video Dataset (GAVD).* arXiv 2407.04190. https://arxiv.org/abs/2407.04190 **[read: abstract]**
- **N44** One-Legged Stand Test dataset (mocap + force plate + radar), PhysioNet. https://physionet.org/content/olst-mocap-forceplate-radar/1.0/ **[read: full]**
- **N45** UMATUG (IMU iTUG). https://pmc.ncbi.nlm.nih.gov/articles/PMC11239478/ **[snippet only]**; TUG fall-risk IMU dataset (Mendeley) https://data.mendeley.com/datasets/78mw556vjc/4 **[snippet only]**
- **N69** OpenCap data on SimTK https://simtk.org/projects/opencap **[read: full]** (project page; README/file sizes not opened)

## Feasibility (Part 3)
- **N46a** Google AI Edge. *Pose landmark detection guide.* https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker **[read: full]**
- **N46b** *Pose landmark detection guide for Web.* https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker/web_js **[read: full]**
- **N46c** Official web sample `src/tasks/pose-landmarker.ts` (model URLs), https://github.com/google-ai-edge/mediapipe-samples-web **[read: full]** (via GitHub API); Raspberry Pi sample `setup.sh`, https://github.com/google-ai-edge/mediapipe-samples **[read: full]**; web sample README (browser prerequisites) **[read: full]**
- **N46d** npm `@mediapipe/tasks-vision` 1.0.1 and PyPI `mediapipe` 1.0.1 **[checked]** (registries, 2026-10-03)
- **N47** Google Research blog. *On-device, Real-time Body Pose Tracking with MediaPipe BlazePose* (2020-08-13). https://research.google/blog/on-device-real-time-body-pose-tracking-with-mediapipe-blazepose/ **[read: full]**
- **N48** RTMPose (MMPose project README). https://github.com/open-mmlab/mmpose/tree/main/projects/rtmpose **[read: full]**
- **N49** ViTPose repository. https://github.com/ViTAE-Transformer/ViTPose **[read: full]**
- **N50** Licence and activity metadata via the GitHub API for open-mmlab/mmpose (Apache-2.0), CMU-Perceptual-Computing-Lab/openpose (custom, NOASSERTION), HRNet/HRNet-Human-Pose-Estimation (MIT), tensorflow/tfjs-models (Apache-2.0), MVIG-SJTU/AlphaPose (NOASSERTION), Tau-J/rtmlib (Apache-2.0), ultralytics/ultralytics (AGPL-3.0) **[checked]**
- **N70** GitHub issue: *GPU for pose detection enabled but no performance increase* (MediaPipe #6041). https://github.com/google-ai-edge/mediapipe/issues/6041 **[snippet only]** (anecdotal)

## Venues
- **N51** JMIR Formative Research, Article Processing Fees. https://formative.jmir.org/about-journal/article-processing-fees **[read: full]**
- **N52** MDPI Sensors APC page https://www.mdpi.com/journal/sensors/apc **[snippet only]** (official page returned 403 to me)
- **N53** PLOS fees https://plos.org/fees/ **[snippet only]** (403)
- **N54** Gait & Posture open-access options https://www.sciencedirect.com/journal/gait-and-posture/publish/open-access-options **[snippet only]**
- **N55** EMBC 2027 https://embc.embs.org/2027/ **[read: full]**; EMBC 2026 call for papers https://embc.embs.org/2026/papers/ **[read: full]**
- **N56** CVPR 2027 call for papers https://cvpr.thecvf.com/Conferences/2027/CallForPapers **[snippet only]**; CVPR 2026 workshop list https://openaccess.thecvf.com/CVPR2026_workshops/menu **[read: full]**
- **N57** JOSS, About. https://joss.theoj.org/about **[read: full]**

## Internal
- `_audit/FUNDAMENTALS_REVIEW.md`, `_audit/REBUILD_PLAN_V2_PROPOSAL.md` (read in full before this scan).
