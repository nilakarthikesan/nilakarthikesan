# Nila Karthikesan

I'm a security engineer at Pinterest and a computer science master's student at Georgia Tech, specializing in artificial intelligence.

At Pinterest, I work on cloud governance, Terraform automation, employee access tooling, and centralized audit logging across AWS and GCP. I collaborate with vendors and internal engineering teams to integrate security tooling and roll out infrastructure security controls.

I'm interested in the safety and reliability of AI systems. My work at Georgia Tech includes agent evaluation and interactive 3D reconstruction visualization; my robotics experience includes policy training and evaluation in simulation.

My current research direction is paired agent evaluation: measuring wrong decisions separately from claim grounding, and checking whether useful context is preserved. The implemented context-integrity extension has synthetic fixtures and a scorer; matched live-model experiments remain pending.

## Selected projects

- [Resource-Constrained Qubit Readout](https://github.com/nilakarthikesan/resource-constrained-qubit-readout): Implemented five float64 readout baselines on 8,192 held-out QICK measurement records, with frozen models and provenance checks. Offline subset evaluation; calibration/precision sweeps and hardware validation remain pending.

- [SafeLattice](https://github.com/nilakarthikesan/claw-eval-safelattice): Information-flow scoring for language model agent traces, developed as an extension of Claw-Eval.
- [Never Trust the Context](https://github.com/nilakarthikesan/never-trust-the-context): A policy prototype for controlling how language model agents use untrusted context, with offline evaluation fixtures and regression tests.
- [Grasp Recovery under Delayed Feedback](https://github.com/nilakarthikesan/grasp-recovery-under-delayed-feedback): Implemented a MuJoCo evaluation of grasp-recovery interventions under stale observations and response delay, with 400 pilot episodes and 88,728 matched branches. Preliminary simulation results show no completion advantage from latency-aware remedy selection over the latency-agnostic baseline.
- [Grasp Failure and Recovery](https://github.com/nilakarthikesan/grasp-failure-recovery): MuJoCo grasping infrastructure and HUG integration diagnostics. Failure prediction and recovery experiments under changing mass and friction are in development.
- [LeRobot Behavior Cloning Evaluation](https://github.com/nilakarthikesan/lerobot-bc-eval): ACT and Diffusion Policy training, checkpoint comparisons, and simulation evaluation.
- [GTSfM Visualization](https://github.com/nilakarthikesan/visualization-gtsfm-paper): Interactive 3D reconstruction visualization, including hierarchical merge playback.
- [Franka IK and Viser](https://github.com/nilakarthikesan/franka-ik-viser): Damped least-squares inverse kinematics, joint-limit handling, and interactive visualization for a Franka arm.

## Exploratory research workbench

These projects are in progress, using original synthetic fixtures, deterministic baselines and small CPU checks. Independent validation and real-model studies remain future work.

- [Chip Memory Lab](https://github.com/nilakarthikesan/chip-memory-lab): Prefix-cache experiments, capacity accounting and analytic data-movement scenarios, with a CPU toy-attention correctness check.
- [Culture Data Lab](https://github.com/nilakarthikesan/culture-data-lab): Annotation disagreement and chronological forecast baselines for synthetic creative-content feedback.
- [Narrative Context Lab](https://github.com/nilakarthikesan/narrative-context-lab): Controlled original stories testing framing sensitivity, explicit-rule compliance and evidence provenance.
- [Health Context Lab](https://github.com/nilakarthikesan/health-context-lab): Synthetic research-record corrections, unresolved evidence and action authorization; domain review pending.

## Engineering experience

- **Pinterest — Software Engineer, Security Platform** (October 2025–present): Cloud governance, Terraform automation, access tooling, and audit logging across AWS and GCP.
- **GEICO — Software Engineer** (May 2024–October 2025): Infrastructure APIs and server-inventory data pipelines using React, GraphQL, PostgreSQL, and Python.
- **Palantir — Software Engineering Fellow** (December 2023–January 2024): A fellowship focused on backend services, containerization, and deployment workflows.
- **Comcast — Software Engineering Intern, Applied AI** (May–August 2023): CLIP-based content moderation and retrieval using Flask, React, Elasticsearch, Docker, and Kubernetes.

## Publication

I coauthored *Hierarchical Structure-from-Motion Scales FeedForward Reconstruction*, presented at the [ECCV 2026 SfM-DL workshop](https://sfm-dl.fbk.eu/). My contribution focused on interactive reconstruction visualization and supporting software.

## Contact

[LinkedIn](https://www.linkedin.com/in/nila-karthikesan/)
