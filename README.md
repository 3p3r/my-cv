[Download resume (PDF)](https://github.com/3p3r/my-cv/releases/download/nightly/Sepehr_Laal_CV.pdf)

# Portfolio of Sepehr Laal

First-author researcher and patent holder with an M.Sc. in Signal Processing and 10+ years engineering cloud applications, AI/ML/RL infrastructure and real-time sensing systems.

- Email: [agent@3p3r.com](mailto:agent@3p3r.com)
- Location: Portland, OR
- Website: [3p3r.com](https://3p3r.com/)
- [Github](https://github.com/3p3r)
- [Social](https://x.com/3p3r_)
- [ORCID](https://orcid.org/0000-0003-3165-4245)


# Experience
## **Sparse Dynamics**, *Owner* -- Portland, OR

2026 – present

- Founded Sparse Dynamics LLC and built [Aegis](https://aegisfw.com/), an on-device AI firewall that screens text, images and agent tool calls on a Hailo-10H USB accelerator (8 GB).

- Built and shipped 18 safety classifiers for prompt injection, jailbreaks, PII, NSFW content, risky agent tool calls and data exfiltration, each gated on held-out benchmarks and published with model cards and license audits on [Hugging Face](https://huggingface.co/3p3r).

- Trained quantization-aware LoRA adapters on Qwen2-1.5B, including one five-task adapter shared by every heavy text classifier, and compiled them with the Hailo Dataflow Compiler.

- Found and fixed an LM-head accumulator overflow in the compiled LLM that turned confident answers into their opposite on the chip, by tracing the quantized model layer by layer in the compiler's emulator.

- Fine-tuned MiniLM, MobileNetV2 and SigLIP2 classifiers and compiled them with mixed 8/16-bit precision, keeping on-device accuracy within about one point of float.

- Designed four all-in-one configurations that keep every classifier resident on one device at once (about 50 ms per light text request), plus a describe-then-judge image route built on Qwen2-VL-2B.

- Built an INT8 exfiltration detector that runs inside the Linux kernel through eBPF (about 4 µs per step), bit-identical across NumPy, C and eBPF.

- Patched HailoRT (C++) so loaded models no longer keep a host copy, cutting host memory by up to 12x (2.4 GB to 0.2 GB) for Raspberry Pi-class hosts.

- Directed a team of AI coding agents (Claude Code) across a three-machine fleet (RTX 3090, Strix Halo mini PC, accelerator host): set the evaluation gates, data rules and ship criteria, and reviewed every result.



## **Citibank, N.A.**, *Senior VP of AI/ML Engineering and RL Infrastructure* -- Portland, OR

2025 – present

- Deployed and managed a multi-tenant n8n infrastructure on OpenShift.

- Designed and implemented a scalable topology of LiteLLM deployments to standardize model access across orgs.

- Architected and implemented a multi-tenant RL infrastructure to facilitate workflows of AI/ML engineers.

- Architected and deployed shared agentic coding and data-conversion services, enabling 10,000+ engineers to incorporate AI into their workflows.

- Deployed isolated browser-automation infrastructure for agentic browsing and data extraction.

- Integrated model evaluation into AI workflows and gateways to support transparent evaluation and fine-tuning.

- Deployed prompt-caching services to reduce inference cost and latency across organizations.

- Mentored junior engineers on AI/ML infrastructure, system design, and engineering practices.



## **Citibank, N.A.**, *Senior VP of Cloud Security and Infrastructure* -- Portland, OR

2020 – 2025

- Designed, implemented and maintained a transparent Guardrail service for bank's AWS account inventory.

- 4+ years of maintaining and operating a development kit for cloud engineers to create and deploy new guardrails.

- Designed, architected, and implemented a sub-millisecond LALR parser engine that reduced the cost of processing billions of AWS Event Rules across all AWS accounts by approximately $1M per month, using Tree-Sitter and Rust.

- Mentored and trained junior engineers on AWS security, infrastructure best practices, and their journey into FinServ cloud ops and engineering excellence.



## **Monada Inc.**, *Programming Language Architect* -- Tel Aviv, Israel

2022 – 2023

- Architected and delivered the [first version of the WingLang syntax reference](https://github.com/winglang/wing/pull/148), a commercial programming language for building polyglot cloud applications.

- Researched and implemented a transparent type system for WingLang to interoperate with the JSII ecosystem.

- Collaborated with engineers and researchers across the world to build the WingLang compiler and runtime, implementing the core specification.



## **Stelligent Systems LLC.**, *DevOps Automation Engineer II* -- Portland, OR

2019 – 2020

- Architected an AWS solution for Schneider Electric involving AWS Direct Connect, legacy system APIs, incident response, telemetry, and AWS Cognito bridged with enterprise authentication in a 100% Lambda serverless environment.

- Architected an AWS solution for First Republic Bank involving AWS S3, AWS CloudWatch, AWS Cloudtrail and automated threat intelligence pipelines using AWS Lambda and AWS Step Functions.

- Led development of [Stelligent Mutato](https://github.com/stelligent/mutato), a serverless framework for deploying containerized applications into any AWS account in a Heroku-like workflow; patterns later appeared in the official AWS CDK pipelines module.



## **RootStream LLC.**, *Co-Founder and CTO* -- San Francisco, CA

2018 – 2019

- Helped DotDotDash deploy RootStream, a low-latency WebRTC video streaming platform.

- Architected and implemented a serverless WebRTC video ingestion platform on AWS Lambda.

- Optimized the Chromium build pipeline using Docker, reducing overhead from hours to minutes.

- Ingested large volumes of video into S3 with Kinesis Video Streams and ran inference on it in realtime, with SQS and API Gateway WebSockets replacing Socket.IO in the serverless stack.



## **Virtulabs LLC.**, *Software Consulting and Contracting* -- San Francisco, CA

2017 – 2019

- Developed medical mixed-reality training and visualization experiences with HoloLens and Unity3D.

- Built shared augmented-reality experiences with ARCore Cloud Anchors and Vuforia.

- Developed a health-behavior mobile app that rewards physical activity for Semler Heart using Expo and React Native.



## **AWS Elemental Technologies**, *Software Development Engineer II* -- Portland, OR

2017 – 2018

- Led R&D of an automated golden-ear testing system for audio encoders, discovering decades-old defects in legacy encoders and contributing to sole-inventor patent [US 11,134,279 B1](https://patents.google.com/patent/US11134279B1/en) for media fingerprinting validation.

- Implemented Waveprint, an efficient wavelet-based audio fingerprinting system in CUDA C++.

- Implemented new features and fixed bugs in the Elemental Live product.



## **Helios Interactive PDX**, *Software Engineer* -- Portland, OR

2015 – 2017

- Built an ASP.NET MVC CMS with multi-zone replicated SQL Server and offline support.

- Built multi-computer synchronized video playback for video walls with GStreamer, and realtime IoT applications over RabbitMQ and MQTT with limited connectivity.

- Developed realtime renderers and shaders (GLSL, HLSL, NVIDIA Cg) and Unity3D software for live events and exhibitions.



## **Downstream PDX**, *Junior Software Engineer* -- Portland, OR

2014 – 2015

- Worked on a multi-computer renderer that drove massive pixel spaces across networked PCs with NVIDIA GPUs, producing frame-accurate video for live events and exhibitions.

- Worked on the low-level NTP synchronization that kept video playback in sync across PCs.

- Added multimedia support to the renderer with FFmpeg, VLC and GStreamer, in C++11, Cinder, OpenFrameworks and OpenGL.



# Education
## **Portland State University**, MSc. in *Signal Processing* -- Portland, OR

**MSc.**


2019 – 2023

- Thesis: [BodySLAM](https://pdxscholar.library.pdx.edu/open_access_etds/6412/), a SLAM method for tracking human kinematics; advisor James McNames

- First-author article in Sensors (Dec 2022) based on thesis research



## **Portland State University**, BSc. in *Electrical Engineering* -- Portland, OR

**BSc.**


2016 – 2018

- Dean's Scholarship, Maseeh College of Engineering; awarded twice



## **Portland Community College**, ASc. in *General Engineering* -- Portland, OR

**ASc.**


2013 – 2015



# Publications
## **BodySLAM: Feasibility of Tracking Human Kinematics with Simultaneous Localization and Mapping (SLAM)**

Apr 2023

Thesis version of Sensors (2022) article; advisor James McNames

*Sepehr Laal*

[10.15760/etd.3557](https://doi.org/10.15760/etd.3557) (M.S. Thesis, Portland State University, ECE)



## **Feasibility of Tracking Human Kinematics with Simultaneous Localization and Mapping**

Dec 2022

Journal article from thesis research (Special Issue on Smart and Personalized Healthcare); first author; PSU ECE

*Sepehr Laal*, Paul Vasilyev, Sean Pearson, Mateo Aboy, James McNames

[10.3390/s22239378](https://doi.org/10.3390/s22239378) (Sensors 2022, 22(23), 9378)



## **Validation of Media Using Fingerprinting**

Sept 2021

Granted patent for media validation using wavelet decomposition fingerprinting; sole inventor; AWS Elemental

*Sepehr Laal*

[patents.google.com/patent/US11134279B1/en](https://patents.google.com/patent/US11134279B1/en) (US 11,134,279 B1, Amazon Technologies Inc)



# Honors and Awards
- [Aegis: The AI Firewall](https://www.kickstarter.com/projects/3p3r/aegis-the-ai-firewall) - successfully funded Kickstarter campaign (2026)

- My code runs in space! Every time you watch a video streamed live from the International Space Station, its audio encoder received a patch from me before it went to space.

- Dean's Scholarship, Maseeh College of Engineering, Portland State University - awarded twice (2016-2018)

# Open Source Projects
## **[Sparse Dynamics](https://sparsedynamix.com/)**

2026

Antivirus and anti prompt injection tooling for AI harnesses - [Guardian](https://github.com/Sparse-Dynamix/guardian) CLI scans agent skills before execution; [Trypanophobe](https://github.com/Sparse-Dynamix/trypanophobe) reference backend for policy and enforcement; Paladin (kernel-level harness safety) in development



## **[Tree Sitter EventRule](https://github.com/3p3r/tree-sitter-eventrule)**

2023

Tree-sitter grammar for AWS EventBridge event patterns; ships `rule2rego`, a compiler that transpiles Event Rules to OPA Rego policies on the fly



## **[LibSLAM](https://github.com/3p3r/libslam)**

2018

Heavily modified ORB-SLAM2 packaged as a reusable Linux library; foundational visual-SLAM infrastructure for the BodySLAM human-kinematics research



## **[Particle Filter Localization](https://github.com/3p3r/pf-localization)**

2017

CUDA particle-filter library for real-time camera pose estimation on checkerboard scenes without PnP; MATLAB orchestration, adapted from JEI 2014 camera-tracking research - written from scratch with custom CUDA kernels



## **[Cinder Wavelets](https://github.com/3p3r/cinder_wavelets)**

2016

Real-time wavelet decomposition in Cinder with side-by-side FFT visualization; early signal-processing work related to later audio-fingerprinting research



## **[LiveCam](https://github.com/3p3r/livecam)**

2016

Open-source high performance video streaming system built with GStreamer and Node.js



## **[Cinder Doppler](https://github.com/3p3r/cinder_doppler)**

2015

Implementation of Microsoft Research's SoundWave technique for motion tracking from Doppler shifts in reflected audio



# Invited Talks
- [CDK-Web and managing infrastructure directly in browser](https://www.cdkday.com/2022/) - CDK Day 2022, May 2022

- Hosted a technical webinar and prepared hackathon materials for First Republic Bank - San Francisco, 2019

# Certifications
- AWS Certified DevOps Engineer Professional (2019) - Verification RNXRXBF1F2QE1C59

- AWS Certified Developer Associate (2019) - Verification 02514XVKMJBQQ2WS

# Skills
**Primary Languages:** ANSI C / C++, Python, JavaScript, TypeScript, Rust

**Other Languages:** PHP, GLSL, HLSL, Cg, C#, Shell, Matlab

**Tooling & Libraries:** Unity3D, UE4, ASP.NET, React, React Native, Expo SDK, CUDA, MQTT, RabbitMQ, WebSockets, OpenGL, GStreamer, FFmpeg, DroneCI, CircleCI, Jenkins, Git, GitHub

**Containers & Sandboxing:** Docker, ECS, ECR, WASM, Web Workers, Landlock

**Databases:** MongoDB, DocumentDB, MySQL, MSSQL, SQLite, PostgreSQL, Redis

**Operating Systems:** Ubuntu, Amazon Linux, CentOS, Red Hat Enterprise Linux, Windows

**Cloud Infrastructure:** CloudFormation, AWS CDK, Azure, GCP, Alibaba, Terraform, Pulumi

**AI Harness & RL Infrastructure:** LiteLLM, n8n, OpenCode, OpenChamber, DeepEval, Prompt Caching, Cloakbrowser, RLHF, RL

**AI Local Inference:** Ollama, vLLM, Qwen family, Gemma, llamafile, Llama.cpp, HF transformers, Hailo-10H (Dataflow Compiler, HailoRT), QAT, LoRA, eBPF
