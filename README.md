# MVAD: A Benchmark Dataset for Multimodal AI-Generated Video-Audio Detection

## News
The MVAD dataset has been adopted as the official dataset for the “IJCAI 2026 DDL 2.0 Competition Track 2 | DDL-GAV: Universal AIGC Audio-Video Forgery Detection Challenge”, jointly organized with Ant Digital Technologies at the CCF-A top conference IJCAI. The competition link is as follows: https://www.codabench.org/competitions/15769 . Everyone is welcome to actively participate!

MVAD is a general-purpose benchmark dataset for detecting AI-generated multimodal video–audio content.

![MVAD statistics](imgs/stastics.png)

**Paper:** [MVAD on arXiv](https://arxiv.org/pdf/2512.00336)

## MVAD Dataset Download

- [ModelScope](https://modelscope.cn/datasets/MengxueBoBo/MVAD)
- [Hugging Face](https://huggingface.co/datasets/mengxuebobo/MVAD)

The training and test data have been fully uploaded. The previous version had copyright issues; please use the current version. Use of source materials remains subject to their applicable licenses and platform policies.

## Dataset Overview

MVAD spans 25 generation methods, four content categories (humans, animals, objects, and environmental scenes), and two visual styles (realistic and anime).

MVAD contains **120,338 video–audio pairs**, including 61,000 real–real pairs and 59,338 pairs with at least one generated modality. The four authenticity patterns are real video–real audio (R–R), real video–fake audio (R–F), fake video–real audio (F–R), and fake video–fake audio (F–F).

The training and test pools below are illustrative allocations from the supplementary material. Users may select samples and define splits suited to their evaluation protocols; the paper describes the splits used in its experiments. A dash means no samples in that pool. For cascaded generation, the source lists the video source or generator followed by the audio generator.

### Dataset Statistics

| Video source / generator and audio generator | Modality | Length | Train | Test |
|---|---|---:|---:|---:|
| UGC-Video | R–R | 10–60 s | – | 1,000 |
| HumoSet | R–R | 10 s | – | 10,000 |
| HarmonySet | R–R | 10–60 s | 20,000 | – |
| TalkVid | R–R | 3 s | 30,000 | – |
| MSVD & AudioX | R–F | 1–10 s | – | 984 |
| MSVD & MMAudio | R–F | 1–10 s | – | 984 |
| MSVD & FoleyCrafter | R–F | 1–10 s | – | 984 |
| MSVD & Hunyuan-Foley | R–F | 1–10 s | – | 984 |
| OpenVid-1M & AudioX | R–F | 1–10 s | 2,000 | – |
| OpenVid-1M & MMAudio | R–F | 1–10 s | 2,000 | – |
| OpenVid-1M & FoleyCrafter | R–F | 1–10 s | 2,000 | – |
| OpenVid-1M & Hunyuan-Foley | R–F | 1–10 s | 2,000 | – |
| InternVid-10M & AudioX | R–F | 1–10 s | 2,000 | – |
| InternVid-10M & MMAudio | R–F | 1–10 s | 2,000 | – |
| InternVid-10M & FoleyCrafter | R–F | 1–10 s | 2,000 | – |
| InternVid-10M & Hunyuan-Foley | R–F | 1–10 s | 2,000 | – |
| MSR-VTT & AudioX | R–F | 1–10 s | 2,000 | – |
| MSR-VTT & MMAudio | R–F | 1–10 s | 2,000 | – |
| MSR-VTT & FoleyCrafter | R–F | 1–10 s | 2,000 | – |
| MSR-VTT & Hunyuan-Foley | R–F | 1–10 s | 2,000 | – |
| Pika & AudioX | F–F | 3–5 s | – | 166 |
| Pika & MMAudio | F–F | 3–5 s | – | 166 |
| Pika & FoleyCrafter | F–F | 3–5 s | – | 166 |
| Pika & Hunyuan-Foley | F–F | 3–5 s | – | 166 |
| Vidu Q2 | F–F | 2–5 s | – | 805 |
| Wan 2.6 | F–F | 2–5 s | – | 821 |
| Seedance 1.5 Pro | F–F | 5 s | – | 521 |
| Seedance 2.0 | F–F | 5 s | – | 210 |
| Kling 3.0 | F–F | 5/10 s | – | 542 |
| Veo 3 | F–F | 10–60 s | – | 41 |
| JiMeng & AudioX | F–F | 5–10 s | 1,191 | – |
| JiMeng & MMAudio | F–F | 5–10 s | 1,191 | – |
| JiMeng & FoleyCrafter | F–F | 5–10 s | 1,191 | – |
| JiMeng & Hunyuan-Foley | F–F | 5–10 s | 1,191 | – |
| Kling O1 & AudioX | F–F | 4 s | 1,100 | – |
| Kling O1 & MMAudio | F–F | 4 s | 1,100 | – |
| Kling O1 & FoleyCrafter | F–F | 4 s | 1,100 | – |
| Kling O1 & Hunyuan-Foley | F–F | 4 s | 1,100 | – |
| Sora2 | F–F | 5–10 s | 5,000 | – |
| Kling 2.1 | F–F | 5–10 s | 513 | – |
| Kling 1.6 | F–F | 5–10 s | 324 | – |
| Kling 2.6 | F–F | 5–10 s | 1,902 | – |
| Kling 2.5 Turbo | F–F | 5–10 s | 297 | – |
| Wan 2.1 | F–R | 3 s | – | 500 |
| Kling-Avatar | F–R | 5–10 s | – | 300 |
| Hunyuan-Avatar | F–R | 5–10 s | – | 200 |
| Kling 3.0 Omni | F–R | 5–10 s | – | 198 |
| Seedance 2.0 | F–R | 5–10 s | – | 200 |
| Vidu Q3 | F–R | 10 s | – | 200 |
| Wan 2.7 | F–R | 10 s | – | 200 |
| HuMo | F–R | 3 s | 8,800 | – |
| **Total** | | | **100,000** | **20,338** |

| Authenticity pattern | Total |
|---|---:|
| R–R | 61,000 |
| R–F | 27,936 |
| F–F | 20,804 |
| F–R | 10,598 |
| **Total** | **120,338** |

### Demos of four multimodal video-audio data types
#### Fake Video - Fake Audio
![animal](demos/Fake_Fake/fake_fake_animal.gif)
[demo_animal](https://github.com/HuMengXue0104/MVAD/blob/main/demos/Fake_Fake/fake_fake_animal.mp4)
![scene](demos/Fake_Fake/fake_fake_scene.gif)
[demo_scene](https://github.com/HuMengXue0104/MVAD/blob/main/demos/Fake_Fake/fake_fake_scene.mp4)
![object](demos/Fake_Fake/fake_fake_object.gif)
[demo_object](https://github.com/HuMengXue0104/MVAD/blob/main/demos/Fake_Fake/fake_fake_object.mp4)
![human](demos/Fake_Fake/fake_fake_human.gif)
[demo_human](https://github.com/HuMengXue0104/MVAD/blob/main/demos/Fake_Fake/fake_fake_human.mp4)
#### Real Video - Fake Audio
![scene](demos/Real_Fake/real_fake_scene.gif)
[demo_scene](https://github.com/HuMengXue0104/MVAD/blob/main/demos/Real_Fake/real_fake_scene.mp4)
![human](demos/Real_Fake/real_fake_human.gif)
[demo_human](https://github.com/HuMengXue0104/MVAD/blob/main/demos/Real_Fake/real_fake_human.mp4)
#### Fake Video - Real Audio
![animal](demos/Fake_Real/fake_real_animal.gif)
[demo_animal](https://github.com/HuMengXue0104/MVAD/blob/main/demos/Fake_Real/fake_real_animal.mp4)
![scene](demos/Fake_Real/fake_real_scene.gif)
[demo_scene](https://github.com/HuMengXue0104/MVAD/blob/main/demos/Fake_Real/fake_real_scene.mp4)
![object](demos/Fake_Real/fake_real_object.gif)
[demo_object](https://github.com/HuMengXue0104/MVAD/blob/main/demos/Fake_Real/fake_real_object.mp4)
![human](demos/Fake_Real/fake_real_human.gif)
[demo_human](https://github.com/HuMengXue0104/MVAD/blob/main/demos/Fake_Real/fake_real_human.mp4)
#### Real Video - Real Audio
![animal](demos/Real_Real/real_real_animal.gif)
[demo_animal](https://github.com/HuMengXue0104/MVAD/blob/main/demos/Real_Real/real_real_animal.mp4)
![human](demos/Real_Real/real_real_human.gif)
[demo_human](https://github.com/HuMengXue0104/MVAD/blob/main/demos/Real_Real/real_real_human.mp4)
