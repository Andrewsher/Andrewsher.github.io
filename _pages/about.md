---
permalink: /
title: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a Ph.D. student in Biomedical Informatics at Stony Brook University. My research spans LLM safety, generative modeling for medical imaging, and efficient multimodal learning. I am interested in understanding how models learn and transfer behavior, and in building methods that make them more reliable and computationally efficient.

Before starting my Ph.D., I worked on data and machine learning systems at Stori and Amazon. I received my master's degree in Computer Science from the University of Chinese Academy of Sciences and my bachelor's degree in Electrical Engineering from Zhejiang University.

[Resume]({{ '/files/Resume.pdf' | relative_url }}) · [Google Scholar](https://scholar.google.com/citations?user=H6mDo6MAAAAJ) · [GitHub](https://github.com/Andrewsher)

## Research

- **LLM safety and distillation.** I study whether on-policy distillation can transfer backdoors alongside intended model behavior. In experiments with Qwen2.5, we observed attack success rates rise from 3% to 70%. I built the training and evaluation pipeline in veRL and investigated a defense strategy that delayed backdoor transfer.
- **Generative models for MRI reconstruction.** I investigate the connection between unrolled reconstruction networks and conditional probability flow ODEs. This work develops an ODE-consistent training objective, with improvements over E2E-VarNet on the BrainWeb dataset.
- **Efficient multimodal models for pathology.** I work on slide-level token compression and query-aware routing for pathology MLLMs. Our approach reduced GPU memory usage by 38.9% and TFLOPs by 81.9%, with a 1.5-point accuracy drop in our evaluation.

## Selected Papers

<p class="publication-legend">Full publication list: <a href="https://scholar.google.com/citations?user=H6mDo6MAAAAJ">Google Scholar</a>. † Equal contribution.</p>

<div class="publication-list">
  <article class="publication">
    <h3 class="publication__title"><a href="https://arxiv.org/abs/2610.07654">Does On-Policy Distillation for Safety Pose Backdoor Risks?</a></h3>
    <p class="publication__authors">Jian Luo<sup>†</sup>, <strong>Kehan Qi<sup>†</sup></strong>, Qingqiao Hu, Meilong Xu, Jiacheng Qiu, Weimin Lyu, Jiawei Zhou, and Chao Chen.</p>
    <p class="publication__venue"><strong>Preprint, 2026</strong> · arXiv:2610.07654 · <a href="https://arxiv.org/abs/2610.07654" aria-label="Backdoor risks paper">[Paper]</a> <a href="https://arxiv.org/pdf/2610.07654" aria-label="Backdoor risks paper PDF">[PDF]</a></p>
  </article>
  <article class="publication">
    <h3 class="publication__title"><a href="https://arxiv.org/abs/2512.03020">FLAT: FLow-Aligned Training of Unrolled Networks for MRI Reconstruction</a></h3>
    <p class="publication__authors"><strong>Kehan Qi</strong>, Saumya Gupta, Xiaoling Hu, Qingqiao Hu, Weimin Lyu, Yicun Wang, and Chao Chen.</p>
    <p class="publication__venue"><strong>Preprint, 2025</strong> (revised 2026) · arXiv:2512.03020 · <a href="https://arxiv.org/abs/2512.03020" aria-label="FLAT paper">[Paper]</a> <a href="https://arxiv.org/pdf/2512.03020" aria-label="FLAT paper PDF">[PDF]</a></p>
  </article>
  <article class="publication">
    <h3 class="publication__title"><a href="https://arxiv.org/abs/2512.05391">LoC-Path: Learning to Compress for Pathology Multimodal Large Language Models</a></h3>
    <p class="publication__authors">Qingqiao Hu, Weimin Lyu, Meilong Xu, Xiaoling Hu, <strong>Kehan Qi</strong>, Saumya Gupta, Jiawei Zhou, and Chao Chen.</p>
    <p class="publication__venue"><strong><abbr title="IEEE/CVF Winter Conference on Applications of Computer Vision">WACV</abbr> 2027</strong> (accepted) · arXiv:2512.05391 · <a href="https://arxiv.org/abs/2512.05391" aria-label="LoC-Path paper">[Paper]</a> <a href="https://arxiv.org/pdf/2512.05391" aria-label="LoC-Path paper PDF">[PDF]</a> <a href="https://github.com/WinstonHuTiger/loc_path" aria-label="LoC-Path source code">[Code]</a></p>
  </article>
</div>

## Industry Experience

- **Stori — Software Engineer, Data / ML Systems** · Apr 2023 – Jul 2024  
  Built real-time data and ML infrastructure for transaction-level risk control on AWS, supporting inference at approximately 100 ms p95 latency. Established engineering standards and mentored two junior engineers.
- **Amazon — Software Development Engineer, Data / ML Systems** · Aug 2021 – Feb 2023  
  Built distributed pipelines for ML prediction ingestion and financial impact analysis, including Spark workflows that processed approximately 10 billion records in 20 minutes.
- **Tencent — Research Intern** · Jun 2020 – Sep 2020  
  Developed a landmark-based neural network for CT registration quality assessment.

