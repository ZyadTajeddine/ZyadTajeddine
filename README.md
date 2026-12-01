<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="Zyad Tajeddine — M.Sc. student at EPFL, Lausanne. Machine learning, foundation models and computer systems." src="./assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/zyad-tajeddine-b41262347/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Zyad%20Tajeddine-0B1F3A?style=flat-square"></a>
  <a href="mailto:zyad.tajeddine@epfl.ch"><img alt="Email" src="https://img.shields.io/badge/Email-zyad.tajeddine%40epfl.ch-0B1F3A?style=flat-square"></a>
  <img alt="Open to Summer 2027 internships" src="https://img.shields.io/badge/Open%20to-Summer%202027%20internships-0E7490?style=flat-square">
</p>

<p align="center">
  <a href="#about">About</a> ·
  <a href="#research--academic-experience">Research</a> ·
  <a href="#featured-projects">Projects</a> ·
  <a href="#technical-skills">Skills</a> ·
  <a href="#education">Education</a> ·
  <a href="#connect">Connect</a>
</p>

## About

I'm a first-year M.Sc. student at **EPFL** with a B.Sc. in Communication Systems. My work sits between **machine learning** and **computer systems**: multimodal foundation models and data pipelines on one side, computer architecture and microarchitectural security on the other. I care about controlled experiments and results that can be reproduced.

<table>
  <tr>
    <td><b>Education</b></td>
    <td>M.Sc. student, EPFL (Year 1) · B.Sc. Communication Systems, EPFL</td>
  </tr>
  <tr>
    <td><b>Research</b></td>
    <td>DHLAB — foundation model for the EPFL campus (data pipeline)<br>VCA Lab — Spectre &amp; cache side-channel attacks (B.Sc. project)</td>
  </tr>
  <tr>
    <td><b>Teaching</b></td>
    <td>Student Teaching Assistant, EPFL · Incoming TA for CS-233 Introduction to Machine Learning</td>
  </tr>
  <tr>
    <td><b>Interests</b></td>
    <td>AI &amp; ML · Foundation models · Computer systems &amp; architecture · Software &amp; data engineering · Security · Networks · FinTech</td>
  </tr>
  <tr>
    <td><b>Looking for</b></td>
    <td>Summer 2027 internships — machine learning, software engineering, data, FinTech</td>
  </tr>
  <tr>
    <td><b>Languages</b></td>
    <td>French · English · Arabic</td>
  </tr>
</table>

## Research & Academic Experience

### Research Project — Digital Humanities Lab (DHLAB), EPFL
**A Foundation Model for the Campus** · Sep 2026 – present

- Towards a digital twin of the EPFL campus: a single foundation model over heterogeneous campus data (building geometry, mobility, timetables, dining activity).
- **My contribution:** the data pipeline that prepares and aligns these sources into model-ready inputs.

`Foundation Models` `Digital Twin` `Data Engineering` `Data Pipelines`

### Bachelor Project — VCA Lab, EPFL
**Spectre & Cache Side-Channel Attacks** · Spring 2026 · Supervisor: Prof. Thomas Bourgeat

- How speculative execution leaks data through the cache, and how far speculation barriers stop it: proofs of concept in C, measured on three platforms → [project details](#spectre--cache-side-channels).

`Computer Architecture` `Microarchitectural Security` `Side-Channel Attacks` `Cache Architecture`

### Teaching — EPFL

- **Student Teaching Assistant** · Fall 2026 — CS-119 Information, Computation, Communication: exam grading and student support in computer science.
- **Teaching Assistant, CS-233 Introduction to Machine Learning** · Spring 2027 (incoming) — selected to join the course's TA team.

## Featured Projects

### Spectre & Cache Side-Channels
Bachelor project · VCA Lab, EPFL · Spring 2026<br>
[**Project site**](https://zyadtajeddine.github.io/spectre-cache-epfl/) · [Repository](https://github.com/ZyadTajeddine/spectre-cache-epfl)

*Can speculative execution still leak secrets through the cache when speculation barriers exist?*

- Implemented **Flush+Reload** and a **Spectre v1** proof of concept in C with x86 intrinsics (`clflush`, `rdtscp`, `lfence`).
- Benchmarked three environments: **WSL2**, **native Linux with kernel mitigations**, and **native Linux with mitigations off** (prefetcher disabled, core pinned).
- Cache hit/miss latency ratio of **5.0× to 8.3×** depending on the environment. The proof of concept recovered up to **25/25** secret characters (WSL2) and **20/25** (Linux, mitigations off), and was **fully blocked** on patched Linux (0/14).
- Inserting `LFENCE` cut leakage by **94–99%** over 20-run validation experiments.
- Negative results documented too: classic Spectre v1 failing under kernel mitigations, prefetcher artifacts on native Linux.

`C` `x86 intrinsics` `Linux` `WSL2` `HTML/CSS/JS`

### nano4M — Structured Masking for Multimodal Foundation Models
COM-304 Foundation Models · EPFL · Spring 2026 · Team of 4<br>
[**Project site**](https://zyadtajeddine.github.io/nano4m-site/) · [Site repository](https://github.com/ZyadTajeddine/nano4m-site) · [Team codebase](https://github.com/idk558/IA_Extension_Project_Masking-Strategies)

*Does the masking policy of a 4M-style multimodal model change what it learns to generate?*

- Compared **5 masking policies** (random baseline, text span, image block, fully structured, mixed) on **MultiCLEVR** (RGB, depth, surface normals, captions), with architecture, data and compute held fixed: **5B tokens, ~38k steps** per run.
- **My part, with one teammate:** implemented the span, block and mixed masking primitives and ran the controlled training experiments on EPFL's SCITAS cluster (2× NVIDIA L40), with W&B logging and checkpointing.
- **Findings:** no single best policy. Mixed masking was best for image → text (BLEU-4 69.64, CIDEr 37.55); text-span masking was best for text → image (CLEVR fidelity 0.474 vs 0.423 for the baseline). Training loss alone did not predict generation quality.

`PyTorch` `Transformers` `Multimodal Learning` `HPC / SCITAS` `Weights & Biases`

### More projects

- **Domino — DeFi risk radar** · 24-hour EPFL hackathon, Belem Capital track · Oct 2026<br>
  Web app that reads an Aave position, maps its protocol dependencies and recommends *stay / reduce / exit*. My part: the data layer and a Monte Carlo market-risk module. `Python` `FastAPI` `React`
- **Distributed key-value store**<br>
  Dynamo-inspired store with consistent hashing, replication and quorum reads/writes. `Distributed Systems`
- **Multicycle RISC-V processor**<br>
  RV32I multicycle CPU designed in Verilog. `Verilog` `RISC-V` `Computer Architecture`
- **Wikispeedia analysis** · Applied Data Analysis (CS-401) · in progress<br>
  Team data-analysis project on the Wikispeedia dataset of human navigation paths through Wikipedia. `Python` `Data Analysis`

## Technical Skills

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py,c,cpp,java,scala,js,html,css,pytorch,linux,bash,git,github,vscode,latex&perline=8&theme=dark">
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=py,c,cpp,java,scala,js,html,css,pytorch,linux,bash,git,github,vscode,latex&perline=8&theme=light">
    <img alt="Python, C, C++, Java, Scala, JavaScript, HTML, CSS, PyTorch, Linux, Bash, Git, GitHub, VS Code, LaTeX" src="https://skillicons.dev/icons?i=py,c,cpp,java,scala,js,html,css,pytorch,linux,bash,git,github,vscode,latex&perline=8&theme=dark">
  </picture>
</p>

| Area | Stack |
|:--|:--|
| **Programming languages** | Python · C · C++ · Java · Scala · JavaScript · RISC-V assembly · Verilog · VHDL |
| **AI & machine learning** | PyTorch · Transformer encoder–decoders · multimodal masked modeling (4M / nano4M) · Hugging Face · Weights & Biases |
| **Data engineering** | Data pipelines over heterogeneous sources · pandas · NumPy · Matplotlib · GPU training jobs on HPC clusters (SCITAS) |
| **Software engineering** | Git-based workflows · object-oriented (Java) and functional (Scala) programming · static web apps (HTML/CSS/JS, GitHub Pages) |
| **Systems & architecture** | Cache side channels · x86 intrinsics · Linux performance experiments (kernel mitigations, MSRs, core pinning) · hardware design (Verilog, Verilator, GTKWave) · distributed systems |
| **Developer tools** | Git · GitHub · Linux · Bash · WSL2 · VS Code · LaTeX |

## Current Focus

- **Foundation models on real-world data** — building the campus data pipeline at DHLAB.
- **Machine learning** — getting ready to TA CS-233 Introduction to Machine Learning.
- **Computer systems & security** — computer architecture, microarchitectural attacks and their mitigations.
- **FinTech** — data and risk modeling for financial systems, e.g. DeFi position risk.

## Education

**EPFL — École polytechnique fédérale de Lausanne** · Lausanne, Switzerland

- **M.Sc.**, School of Computer and Communication Sciences · Year 1 · Sep 2026 – present
- **B.Sc. in Communication Systems** · completed 2026 · Bachelor project in hardware security (VCA Lab)
- Selected coursework: Machine Learning · Applied Data Analysis · Foundation Models · Advanced Computer Networks · Computer Architecture

## Connect

- **LinkedIn** — [linkedin.com/in/zyad-tajeddine-b41262347](https://www.linkedin.com/in/zyad-tajeddine-b41262347/)
- **Email** — [zyad.tajeddine@epfl.ch](mailto:zyad.tajeddine@epfl.ch)
- **Project sites** — [Spectre & Cache Side-Channels](https://zyadtajeddine.github.io/spectre-cache-epfl/) · [nano4M Structured Masking](https://zyadtajeddine.github.io/nano4m-site/)
