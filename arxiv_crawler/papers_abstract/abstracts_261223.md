# Abstracts of Papers

## World Model
### EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations
**Authors**: Kyungwon Cho, Byungjun Kim, Shengze Wang, Taeksoo Kim, Hyunsoo Cha, Alex Trevithick, Shalini De Mello, Hanbyul Joo

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.37754v1](https://arxiv.org/pdf/2612.37754v1)

**Abstract**: In an egocentric video, the wearer's motion shapes both the camera trajectory and the visual observations, inherently coupling video, camera, and full-body motion. We present EgoUniVerse, a unified egocentric world model that jointly models video, metric head-camera trajectory, and gravity-aligned full-body motion. A single model handles three tasks: it generates all three signals from only a first frame and a text prompt, recovers camera and body motion from a video alone, and synthesizes video that follows a given camera and body motion. Our key idea is to represent camera and body pose as video-like 2D maps. We introduce a canonical body map that stores the full body, including the parts outside the view, and process the maps with an embodied tower coupled to a pretrained video transformer to leverage its strong priors. We further apply flow matching on the manifold of camera and body poses, tightly coupling the three signals through these maps. On NymeriaPlus and Ego-Exo4D, EgoUniVerse outperforms specialized estimators and video generators in reconstruction and simulation and generates consistent video, camera, and body motion.


### CoWTracker2: Motion-Aware Sparse Point Tracking by Warping
**Authors**: Zihang Lai, Tom Monnier, Andrea Vedaldi

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.37752v1](https://arxiv.org/pdf/2612.37752v1)

**Abstract**: Feature warping has emerged as an excellent alternative to correlation volumes for dense point tracking. Yet many applications need tracks for only a few points, which sparse trackers provide more efficiently, flexibly and precisely. We thus introduce CoWTracker2, which ports warping to sparse tracking. The key is to restore the local context that sparse tracking loses by co-tracking support points around the queries. We use the fact that warping preserves raw image features to predict whether each point moves in the world with a single additional linear layer. Fine-tuned only on synthetic data, CoWTracker2 outperforms the state of the art on TAP-Vid and RoboTAP, including dense trackers that process the whole image, improving over the strongest prior tracker by 2.0 AJ on average and 4.5 AJ on DAVIS. The gains carry over to downstream tasks: lifted to 3D with a reconstruction network, its tracks achieve state-of-the-art results on TAPVid-3D, and, used for bundle adjustment, its tracks and motion states raise the average AUC@3 on five dynamic benchmarks from 77.2 for MegaSaM to 86.8.


### Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE
**Authors**: Chongjun Tu, Wei Cheng, Peng Ye, Yicheng Rong, Gang Yu, Difan Zou, Tao Chen

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.37744v1](https://arxiv.org/pdf/2612.37744v1)

**Abstract**: Mixture-of-experts (MoE) models activate few experts per token yet keep all routed experts in memory, so one fixed checkpoint cannot serve diverse memory budgets. Training separate checkpoints per tier multiplies storage, whereas width-sliced supernets distort pretrained projections, one-shot pruners break reasoning closure, and conventional joint distillation can disrupt correct predictions at smaller budgets. We present Nested-MoE, a lightweight two-stage framework that adapts one pretrained MoE into a strictly nested family of intact-expert sub-models across memory budgets. First, recalibrated backward expert ordering removes intact experts across memory boundaries using signed cross-expert interactions, refreshed layer inputs, and ending-position retention to preserve reasoning closure. Second, verifier-protected joint distillation trains pairs of sub-models on the same offline teacher responses. When the smaller sub-model passes verification, we block the larger sub-model's direct weight gradients on their overlapping routed experts for that prompt. Across seven multimodal MoE backbones (Qwen, GLM, and DeepSeek) and nine benchmarks, Nested-MoE achieves higher average accuracy than static expert pruning baselines before recovery, exceeds width-sliced supernets by 10 to 36 points after recovery, and surpasses Sandwich KD on six models. For example, at half capacity, Qwen3.5-35B-A3B retains 97.1% of teacher accuracy with 45.9% less BF16 weight memory, and DeepSeek-V4.1-Flash retains 98.4% with 134.5 GiB (28.8%) less memory. Our code is publicly available at https://github.com/Transl9/Nested-MoE and our models at https://huggingface.co/collections/Transl/nested-moe.


### Ordered Action Transport for Generative Robot Policies
**Authors**: Guanting Ye, Wenhao Yu, Fangchuan Wang, Jiahao Li, Haohan Geng, Sai Li, Qiyan Zhao, Xiaofeng Zhang, Mingkai Li, Sin-Chi Kuok, Jianmin Ji, Ka-Veng Yuen

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.37738v1](https://arxiv.org/pdf/2612.37738v1)

**Abstract**: Generative robot policies, including vision-language-action models (VLAs) and world-action models (WAMs), generate an action chunk by jointly refining a sequence of action tokens, one per future action. These tokens inherit rotary position encoding (RoPE), which relates two tokens by how many steps apart they are. However, existing positional encodings represent action-token relations primarily by their positions in the sequence, overlooking the motion induced by the actions are taken and in what order. We propose Action-Transport RoPE (AT-RoPE), which advances the encoding at each step by a rotation determined by the action rather than by a fixed one. Each current noisy action parameterizes an orthogonal operator, and these operators are composed in execution order, so that the prefix transformations of two tokens differ by the composition of the actions between them. AT-RoPE reduces to RoPE-style rotation when the step is action-independent and to an order-insensitive summed prefix when the operators commute. For backbones with rotary attention, a complementary pathway further conditions query-key matching on the actions being compared. Across four VLA and WAM backbones, AT-RoPE improves success on LIBERO and RoboTwin 2.0 for every backbone, with consistent gains on long-horizon tasks, and improves zero-shot robustness on LIBERO-Pro and LIBERO-Plus. Ablations confirm that ordered composition outperforms prefix-free and summed-prefix alternatives, and rollouts with AT-RoPE are smoother.


### Demographic Bias in Text-to-Image Generation: A Cross-Model Assessment of Occupational Stereotypes and Mitigation Strategies
**Authors**: Adnan Faisal, Shiti Chowdhury, Ajwad Abrar

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.37735v1](https://arxiv.org/pdf/2612.37735v1)

**Abstract**: Text-to-image (T2I) generative models are increasingly used in education, advertising, and digital communication, raising concerns about demographic representation. These models can reproduce occupational stereotypes and reinforce traditional social roles through imbalanced representations of gender, age, and race. Although previous studies have examined demographic bias and mitigation, integrated evaluations across model architectures, demographic classifiers, and prompting contexts remain limited. This study presents a unified framework for demographic bias assessment and mitigation using 84,000 images generated from 420 occupational prompts across four T2I models. Gender, age, and racial representation are assessed using DeepFace, FairFace, and zero-shot CLIP, supported by human validation. Prompt-based and embedding-based approaches are evaluated for gender debiasing. Baseline results reveal substantial male overrepresentation, with female representation ranging from 6.9% to 15.7% across all prompting conditions. Under neutral occupational prompts, prompt-based mitigation increases female representation from 5.3-17.5% to 41.5-50.8%, reducing Mean Absolute Deviation (MAD) from gender parity by 81-98% across the four models. Religion-conditioned prompts show lower female representation than neutral prompts, highlighting the influence of contextual framing. These findings demonstrate that improved overall gender balance does not necessarily eliminate occupation-specific disparities, emphasizing the importance of culturally sensitive demographic auditing and responsible T2I evaluation.


### FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation
**Authors**: Zhiyang Chen, Fan Long, Zhendong Su

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.37731v1](https://arxiv.org/pdf/2612.37731v1)

**Abstract**: LLM coding agents excel at compiler wrong-code testing, where a deterministic C program free of undefined behavior prints different outputs at -O0 and -O3. Yet scaling these agents exposes a sharp throughput paradox: naive CPU offloading cuts token cost substantially and raises candidate volume 3.6x, yet finds fewer distinct valid bugs than standalone Claude Code because validity collapses from 68% to 22%. We show that this paradox arises because expensive LLMs write new generators dynamically while CPU execution remains an essential physical check whose feedback is sparse, delayed, and noisy with undefined behavior. We formulate this two-level orchestration problem and present FARM, a decoupled compiler-testing framework combining soft-doubling Thompson Sampling, validity-gated scheduling, event-triggered builder callbacks, and four-level lazy online deduplication. Across 28 paired dual-rater GCC runs, decoupled short-context execution consistently cuts per-run LLM cost by 42%-47% compared to standalone Claude Code. In our 16-run end-to-end comparison, 2-worker FARM leads every arm under exact single-commit bisection in mean yield, cross-run bug union, and cost per valid bug (\$2.84 vs. \$13.16 for standalone Claude Code), though small-sample variance remains wide. Across our project, our agents filed 218 real-world bug reports (156 confirmed, 68 fixed), including 107 GCC wrong-code reports (87 confirmed, 36 fixed), 71 LLVM reports (44 confirmed, 15 fixed), and 40 reports across Solidity compilers, SMT solvers, and the formally verified C compiler CompCert (2 fixed).


## Generation
### PurpAgent: Integrating Security Reasoning into Coding Agents
**Authors**: Yifeng Ding, Zhe Wang, Haoyu Zhai, Xinzhuo Li, Xiaona Zhou, Ismini Lourentzou, Lingming Zhang, Gang Wang

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.37651v1](https://arxiv.org/pdf/2612.37651v1)

**Abstract**: Large language model (LLM) agents increasingly automate software development, yet functionally correct implementations can still introduce security vulnerabilities. Integrating security review into these agents requires feedback that supports successful repair within a limited execution budget. In this paper, we introduce PurpAgent Harness, the first scaffold that seamlessly integrates security reasoning into coding agents. Its key idea is to translate repository evidence into explicit security obligations that guide verification and repair in the original coding trajectory. We further develop PurpAgent 27B by applying mutual supervised fine-tuning on synthesized coding and security-review trajectories, equipping a single model to perform both agent roles natively. On SusVibes, PurpAgent Harness improves the joint functional and security pass rate (SecPass) by 2.15-14.52 percentage points over mini-SWE-agent across seven LLM backends, while maintaining or improving the functional pass rate (FuncPass) in general. Within the same harness, PurpAgent 27B achieves 36.56% FuncPass and 17.74% SecPass, improving over its base model by 11.29 and 6.99 percentage points, respectively, and leading open-source models of comparable size on both metrics. Third-party red-teaming further shows that PurpAgent Harness increases the proportion of Secure Apps from 35.0% to 55.0% with PurpAgent 27B, demonstrating improved robustness against adaptive exploitation attempts.


### ReSyst: Model-Agnostic Systematic Coded Inference with Generalized Reed-Solomon Decoding
**Authors**: Ramy E. Ali

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.37644v1](https://arxiv.org/pdf/2612.37644v1)

**Abstract**: Prediction serving systems must return timely, accurate predictions, although workers may straggle or return erroneous predictions from hardware faults or malicious behavior. Replication tolerates $S$ stragglers and $E$ such Byzantine workers with $S+2E+1$ copies of each of $K$ queries. Coded inference saves workers by sending query combinations, but for nonlinear models, the prediction on a combination can differ from the same combination of predictions. Two approaches address this coding mismatch. Learned parity models (ParM) approximate these combinations but must be trained per deployed model and handle only stragglers. The model-agnostic ApproxIFER encodes with Berrut's rational interpolant and fits a rational function per output, using $2(K+E)+S$ workers when $E>0$. Our main result is that Berrut codes are generalized Reed-Solomon codes at any distinct nodes: as their denominator is known, we recover the predictions of affine models exactly from $K+2E+S$ workers, $K$ fewer, with one error locator for all outputs. Our scheme, ReSyst, sends queries to systematic workers and, with at least $2K$ workers, slightly offset coded queries to parity workers to keep the coding mismatch small. We show that model-agnostic schemes with fewer workers than replication cannot make worst-case errors over Lipschitz models arbitrarily small. With 12 queries and two randomly located Gaussian faults, ReSyst with 24 workers outperforms the ApproxIFER baseline with 28 workers by 2.8-27.1 percentage points across all tasks. Accurate localization cannot compensate for a large coding mismatch: on speech with 28 workers, our locator gains 3.3 points over ApproxIFER's, whereas our encoding and reconstruction gain 28.3 points.


### Unified Adversarial Discovery of Discrete and Continuous Symmetries
**Authors**: Nikhil Khatri, Jules Desai, Vincent Wang-Maścianica, Stefan Zohren

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.37641v1](https://arxiv.org/pdf/2612.37641v1)

**Abstract**: Knowing the symmetries of data enables the creation of machine learning models with stronger inductive biases, better sample efficiency, and improved generalisation. But often, little is known about them a priori (their group structure and whether they are continuous or discrete). Such symmetries must, therefore, be discovered from data directly. Existing discovery methods, adversarial or generative, require the symmetry regime to be specified in advance, or require some user-provided hypothesis group. We introduce a single adversarial framework that discovers the Lie algebra generators of both discrete and continuous symmetries without any priors on the regime. Our method parameterises generator coefficients with a learned soft quantiser, where step size and sharpness can adapt smoothly between the discrete and continuous cases. We show that a purely adversarial objective cannot distinguish the true symmetry group from any of its subgroups. We resolve this with a discriminator-gated push term that moves training away from the identity, switching off once a symmetry is accepted. Our method recovers cyclic and continuous rotation groups and the Lorentz group, on point clouds, particle physics data and rotated images, and produces invariant classifiers on rotated MNIST that outperform existing symmetry discovery methods.


### Simulating Democratic Deliberation: Representing Pluralistic Preferences through Electoral Systems in Multi-Agent LLMs
**Authors**: Ryan Faulkner, Stanisław Szufa, Dan Hoyer, Terry Jingchen Zhang, Roland Bouffanais, Joel Z. Leibo, Zhijing Jin

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.37618v1](https://arxiv.org/pdf/2612.37618v1)

**Abstract**: Citizens often hold diverse and conflicting viewpoints, which make faithful representation of plural interests a core challenge in multi-party democracies---and in pluralistic alignment for multi-agent LLMs, where it remains unclear which collective decision-making mechanisms best reconcile competing preferences. To address this, we present VoteSim, a framework to simulate a wide range of electoral systems across sociopolitical topics and a diverse set of personalized voter LLM agents. We draw on a rich persona modeling dataset, a range of relevant sociopolitical topics, and prevalent legislative procedure to generate social policy through deliberation. Voting agents then rank their preferred policy to determine how electoral systems can satisfy group preference. Detailed empirical analysis reveals that pluralistic alignment in multi-agent LLMs on important sociopolitical issues is best achieved through proportional electoral representation, reflecting outcomes among multi-party systems in human society.


### DeepSWE-Pro: Can Coding Agents Complete Long-Horizon Tasks with Interdependent Requirements?
**Authors**: Yuanyi Wang, Xuhuan Li, Pengkai Wang, Yifan Yang, Botao Yang, Xijun Xiang, Congkai Xie, Fangwei Zuo, Guanghao Zhu, Jingwei Shi, Jingyi Li, Pengxiang Li, Qi Zhou, Songmiao Wang, Su Lu, Yanggan Gu, Yuhang Liu, Yuyang Cheng, Zeyu Liu, Zhen Hu, Zhen Li, Zheng Liu, Zhenquan Yao, Zhitian Hou, Jianmin Wu, Hongxia Yang†

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.37611v1](https://arxiv.org/pdf/2612.37611v1)

**Abstract**: We introduce DeepSWE-Pro, a long-horizon software engineering benchmark that extends DeepSWE with more demanding repository-level tasks centered on interdependent requirements. It comprises 227 original tasks across 94 repositories and 22 programming languages. We study how coding agents' ability to satisfy these requirements varies with engineering demands and task structure, and which requirements remain unmet even when agents pass most functional checks. Our iterative pipeline combines automated generation, human review, and execution-based validation. Each task includes an original specification with clarifying context, a purpose-built execution environment, and fine-grained behavioral verifiers that distinguish requirement-level completion from strict task success. We characterize tasks using five dimensions of engineering difficulty and six structural metrics capturing functional scope, dependency structure, and shared constraints. Compared with DeepSWE, DeepSWE-Pro features broader functional scope (8.95 vs. 6.98 units) and greater dependency depth (5.17 vs. 2.98 units). After standardizing for functional scope among tasks with 7-10 units, we find a higher proportion of tasks rated at the highest difficulty level on each of the five dimensions and greater mean coverage by dependency chains of at least four units (73.07% vs. 17.01%). Under a unified agent scaffold, the highest pass@1 among nine frontier models is 49.78%. At comparable scope, all nine models have lower resolution rates on tasks with high algorithmic reasoning demands, but these rates do not consistently decline with dependency depth. Verification outcomes and agent trajectories reveal cases where patches pass checks for individual behaviors yet violate shared constraints when these behaviors interact. We release the benchmark, verifiers, and container images to support reproducible evaluation.


### AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference
**Authors**: Hung-Chun Lin, Ching-Lun Tai, Cheng-Yeh Chen, Yuan-Hsiang Lu, Raghupathy Sivakumar

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.37607v1](https://arxiv.org/pdf/2612.37607v1)

**Abstract**: Multi-agent large language model (LLM) systems frequently process messages generated by other agents. When agents share a model, the sender's key-value (KV) cache can be transferred to avoid redundant prefilling, but the imported cache is context-dependent and may not match the receiver's context. Moreover, the receiver may need only part of the message during decoding. KV handoff therefore poses two receiver-side resource decisions: where to spend recomputation and which transferred entries to keep in memory. We present AttuneKV, the first KV handoff method to study how to efficiently bring both receiver time to first token (TTFT) and memory below dense prefill. AttuneKV forwards only the first receiver-side token after the message, before any recomputation. Its layerwise attention ranks message positions for recomputation, while the attention-output change induced by removing each entry ranks positions for retention. The same observation supports both decisions without forwarding the incoming message positions for selection or maintaining a persistent KV reference pool. At 12,288 incoming tokens, AttuneKV achieves a 2.92x TTFT speedup over dense prefill, 1.45x over RelayCaching, and 1.12x over CacheBlend. It also reduces KV-handoff memory by 2.0x relative to dense prefill, CacheBlend, and RelayCaching (0.75 vs. 1.50 GiB of message KV), and it avoids the persistent anchor pool of KVCOMM, which occupies about 24 GiB. On a long-message workload of about 10K input tokens, it reaches 76.95% accuracy against 77.10% for dense prefill, and across math problem solving, broad-domain knowledge evaluation, and code generation, the largest drop relative to dense prefill is 3.56 pp.


## VLA
### Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent
**Authors**: Geyi Fan, Yuji Wang, Yi Su, Tong Zhang, Shilin Ma, Mu Lin, Peilang Zou, Yansong Tang

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.37610v1](https://arxiv.org/pdf/2612.37610v1)

**Abstract**: When users speak to revise ongoing tasks, robots must plan from the state left by prior actions and switch tasks without resetting the environment. Existing vision-language-action (VLA) task-switching methods typically lack spoken interaction, while audio-conditioned robotic systems remain limited in accounting for interaction history and physical constraints. We introduce Talk2Switch, a benchmark comprising LIBERO-Goal-Switch for non-reset task switching and Audio-Switch for spoken interaction. We define Instruction Success Rate (Instr. SR), measuring whether the revised goal is achieved and all specified execution constraints are satisfied, and Interaction Success Rate (Inter. SR), measuring correct task-management actions or answers to spoken requests. We propose SHINE (Scene-memory Harness for Interaction and Non-reset Execution), an interactive agent harness whose wording, planning, verification, and recovery agents use role-specific prompts and shared time-indexed scene memory to guide a VLA executor. We further develop a recursive self-improvement (RSI) pipeline that refines demonstration collection through failure feedback, providing data to adapt the VLA executor to non-reset task switching. With a fine-tuned $π_{0.5}$ executor, SHINE improves Instr. SR on LIBERO-Goal-Switch by 63.83% (absolute) over the original $π_{0.5}$. On Audio-Switch, SHINE improves Inter. SR by 41.19% (absolute) over the ASR+Agent baseline for spoken interaction.


### InfoGainVLA: Maximizing Visual Information Gain through Action Guided Multi-View Sparsification
**Authors**: Wei Yao, Jing Xia, Ziwei Wang, Chuyao Wang, Shiyan Hu

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.37219v1](https://arxiv.org/pdf/2612.37219v1)

**Abstract**: Vision-language-action (VLA) models have been widely adopted for robotic manipulation, yet processing large numbers of visual tokens incurs substantial computational overhead. Visual token pruning offers a promising approach to improving inference efficiency. \rev{Beyond reducing token count, efficient VLA inference requires maximizing information gain for action prediction under constrained visual token budgets.} In this paper, we introduce InfoGainVLA, an action guided multi-view sparsification framework that adaptively exploits visual information across camera views. With the VLA backbone frozen, a lightweight Action Guided Token Prioritizer (AGTP) with only 0.725M trainable parameters jointly prioritizes action relevant tokens across views to exploit complementary visual information under a shared budget. \rev{To effectively learn and exploit token information utility,} AGTP is trained through differentiable attention gating for soft-to-hard alignment and optimized with ground-truth priority to prioritize accurate action prediction while preserving complementary teacher guidance. On LIBERO, InfoGainVLA slightly outperforms the dense OpenVLA-OFT baseline with only 25\% of the original visual tokens. It maintains a 95.9\% average success rate at 87.5\% pruning while achieving a 1.89$\times$ inference speedup. InfoGainVLA further achieves the highest average success rates and inference speedups among the evaluated pruning methods on StarVLA-$α$ and $π_{0.5}$. Real-world experiments on the Franka FR3 demonstrate a 1.87$\times$ inference speedup on NVIDIA Jetson Thor with comparable manipulation performance.


### HA-WAM: Hierarchical and Asymmetric Representation Supervision for V-JEPA World-Action Models
**Authors**: Xian Wu, Minghui Kung, Xuehang Yang, Liulong Ma

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.36753v1](https://arxiv.org/pdf/2612.36753v1)

**Abstract**: World-action models (WAMs) built on native V-JEPA latents predict future visual states in a pretrained predictive representation space and couple these predictions to action generation, without pixel-level reconstruction. The representation space, however, is fixed by upstream self-supervised pretraining, and whether downstream training should supplement it with complementary visual information---and where such information should enter---remains open. We study training-only auxiliary supervision from frozen VAE and DINO teachers in a native V-JEPA WAM, guided by two design principles: reconstruction-trained and discriminative teachers suit different predictor depths (hierarchical supervision), and global versus close-range cameras suit different teachers (asymmetric supervision). Depth scans and routing comparisons validate the resulting design. We therefore propose HA-WAM (Hierarchical--Asymmetric supervision): VAE supervision on head-view future queries at a shallow block, DINO supervision on wrist-view queries at an intermediate block, and random camera dropout, which withholds one camera's input while still supervising that view's future features, intended to encourage cross-view completion over view-specific shortcuts. On the LIBERO-Plus robustness benchmark, HA-WAM substantially improves success rate over the native baseline and surpasses reported scores of related WAMs and VLA baselines trained under comparable from-scratch regimes. All auxiliary teachers and heads are discarded at inference, leaving the deployed policy unchanged.


### PIVOT: Reference-Calibrated Progress from Vision-Language-Action Representations
**Authors**: Anda He, Haojian Huang

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.36440v1](https://arxiv.org/pdf/2612.36440v1)

**Abstract**: Fine-grained task-progress estimation is central to process reward modeling for robot manipulation: feedback must recognize milestones such as securing a grasp and distinguish continued holding from an object slipping. Existing progress estimators often track the broad temporal arc of an execution yet struggle to separate visually similar states with markedly different task progress. We introduce PIVOT, which constructs fine-grained progress feedback from frozen vision-language-action (VLA) representations using a single successful demonstration. Its core mechanism combines the task stage inferred from these representations with their overall strength of agreement with the reference trajectory. The demonstration provides both the progress coordinate and the calibration targets, combining both signals into a single progress function without training a separate reward model. Evaluated on local manipulation state gains in official LIBERO demonstrations and trajectory-level temporal ordering on real-robot Open X-Embodiment demonstrations, PIVOT tracks execution order closely and identifies local progress gains more accurately than compared estimators. The same feedback improves task success when selecting among short action previews and supplies effective weights for offline reward-weighted behavior cloning.


### Raiden: Multi-Modal Data Collection and Digital-Twin Policy Evaluation for Bimanual YAMs
**Authors**:  TRI Raiden Team, Anthony Liang, Isabella Huang, Shun Iwase, Muhammad Zubair Irshad, Arsh Tangri, Chen Xu, Ge Yan, Basile Van Hoorick, Swati Gupta, Haruki Nishimura, John Shepherd, Jonathan Yao, Patrick Tree Miller, Aijia Yang, Thomas Deng, Cameron Omid Smith, Derick Seale, Rodolfo Bravo, Emma Dixon, Thomas Nong, Nicolas Espinosa-Dice, Edwardo Martinez, Pavel Tokmakov, Vitor Campagnolo Guizilini, Masha Itkina, Krishna Murthy Jatavallabhula, Sergey Zakharov

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.36361v1](https://arxiv.org/pdf/2612.36361v1)

**Abstract**: Progress in robot learning relies on collecting demonstrations and evaluating policies, and both demand substantial engineering effort before producing results. We present Raiden, an open-source toolkit for bimanual YAM arms that lowers this cost on both sides. For data collection, it handles camera calibration, multi-modal perception, and teleoperation. For evaluation, it provides policy serving, controlled initial conditions, scoring, and statistically rigorous comparisons. We also present its counterpart, Raiden-Sim, which runs the same pipeline unchanged on a digital twin of the station, so operators can collect demonstrations without robot hardware and policies can be evaluated automatically. We release the twins already tuned to their real stations, along with a benchmark of nine bimanual tasks, each with 200 teleoperated demonstrations. We evaluate two vision-language-action models (VLAs), two world-action models (WAMs), and an agentic vision-language model (VLM) system on all nine tasks, in and out of distribution, totaling 3,150 real rollouts, each repeated in simulation from the same initial condition. Without any simulation finetuning or co-training, the twins agree strongly with real evaluation, with a mean per-task Pearson r of 0.82 for in-distribution initial conditions and 0.86 out of distribution. Pooled over all tasks, the twins also rank the five policies in the same order as the real evaluation. This suggests that Raiden-Sim can identify the most promising policies before real-robot evaluation. Beyond evaluation, the twins let slow agentic systems produce training data for fast policies. Finetuning a VLA on the agent's successful rollouts in simulation raises its real-robot success rate from 13% to 30% while running 9x faster than the agent.


### PlanSpan: Learning Adaptive Execution Horizons for Vision-Language-Action Models
**Authors**: Aleksandar Krnjaic, Guodong Long, Dinh Dang Khoa Le, Dikai Liu

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.36206v1](https://arxiv.org/pdf/2612.36206v1)

**Abstract**: Vision-language-action (VLA) models have demonstrated strong performance in robotic manipulation, yet the conditions under which a given execution horizon maximises task success are an open research question. The execution horizon sets how many actions the robot takes before incorporating a new observation, resulting in a trade-off between timely corrections at short horizons and coordinated motion with less frequent inference at long horizons. State-of-the-art methods for adapting VLA execution horizons often use visual or motion cue heuristics derived from demonstrations to predict a horizon or trigger replanning during execution. We introduce PlanSpan, a horizon policy trained with reinforcement learning to select how many actions to execute from each sequence proposed by a frozen VLA. We formulate horizon selection as a Semi-Markov decision process in which each decision spans the execution of a selected action prefix. We train a lightweight horizon policy conditioned on the proposed action sequence, visual features and proprioceptive information to select an optimal execution horizon, using a single undiscounted terminal reward. We introduce the Horizon Wager, an analytically solvable task, and prove that a policy optimised for success alone outperforms the best fixed baseline while making fewer queries. Across two VLA backbones on 50 MetaWorld tasks, PlanSpan achieves a 7.9-10.5% higher success rate with 71.4-74.1% fewer VLA calls per episode than the most successful baseline for each backbone. Project page: https://alek5k.github.io/plan_span/


## Agent
### Is Holm Correction the New "Delve"? Tracing AI Influence on Research Design in ICLR Submissions
**Authors**: Mona Schirmer, Edward Eichhorn, Metod Jazbec, Eric Nalisnick, Michael Muthukrishna

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.37726v1](https://arxiv.org/pdf/2612.37726v1)

**Abstract**: LLMs now assist with every stage of AI research, from ideation and implementation to literature search and writing, and fully automated AI scientists seem within reach. But to what extent do LLMs already shape the choices of human researchers? We extract the research idea (problem, method, and evaluation) of all 100K papers submitted to ICLR from 2017 to 2027 and track how the toolkit researchers use to solve technical challenges evolves over time. Surprisingly, decades-old statistical techniques such as Holm correction spiked in 2027 as sharply as recent breakthroughs like agent harnesses. Unlike 99% of spiking tools in past years, however, 30% of tools in 2027 cannot be traced to a recent paper that popularized them, suggesting that LLMs recommended them. We find that the 28 tools that don't originate from recent work are a core contribution in 10% of the papers that use them. Our findings suggest that LLMs already heavily influence evaluation practices and are beginning to shape the design of new methods.


### Arguing about Responsibility: Defeasible Responsibility Attribution in Probabilistic Multiagent Systems with Imperfect Information
**Authors**: Chunyan Mu, Muhammad Najib, Nir Oren

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.37674v1](https://arxiv.org/pdf/2612.37674v1)

**Abstract**: Responsibility attribution in probabilistic multi-agent systems is not purely causal: two agents may contribute equally to an undesirable outcome, yet deserve different responsibility verdicts because they had different information. We study responsibility in concurrent stochastic games with imperfect information, augmented with records of agents' perceptions. We separate causal contribution, measured by a Shapley-style counterfactual measure applied to policies and to individual acts on a realised run, from blameworthiness, determined defeasibly by an external adjudicator. The adjudicator observes the run and the recovered records, but not the agents' sensors, and assesses causation, fault (whether a foreseeably safer act was available), and foreseeability at each decision point. Conflicting records induce alternative scenarios, and the verdict is responsible, contested, or not responsible. Under stated conditions on the records, the verdict is sound, optimal behaviour never incurs responsibility, and agents have an incentive to retain records. Computationally, fault assessment reduces to partially observable Markov decision processes (POMDPs), and contribution assessment to decentralised POMDPs. With unrestricted sensing claims, determining the verdict is coNP- or NP-complete already for one-step runs.


### About Them, Without Them: Understanding Third-Party Privacy in LLM-Based Conversational Agents
**Authors**: Dimitri Staufer, Meira Gilbert, Mareike Lisker, Hadi Asghari, Bettina Berendt, Kirsten Morehouse

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.37647v1](https://arxiv.org/pdf/2612.37647v1)

**Abstract**: Interactions with conversational agents (CAs) built on large language models often reference people who did not submit the request and may not know the interaction took place. We call these people conversational third parties (CTPs). To enable the systematic study of how and why CTPs are referenced in messages to CAs, we introduce DRIP, a taxonomy that categorises CTP-related messages along four dimensions: Domain (the social context of the request, e.g., legal or financial), Referent (the kind of CTP discussed, e.g., named other), Identifiability (how readily the CTP can be identified, e.g., directly identifiable), and Purpose (what the CA is asked to do, e.g., edit or transform material). We develop a pipeline that screens messages for CTPs and annotates them along these dimensions. Applied to WildChat-4.8M, the pipeline classified 65% of screened messages (200,829 of 308,962) as involving CTPs and found more than 370,000 directly identifiable CTP referent annotations. DRIP subcategories co-varied: how and why CTPs are discussed often depends on the referent type (e.g., fictional character vs. named other). This co-variation points to cross-sections of DRIP that may pose a greater risk of privacy violations and other harms. To illustrate, we examine real WildChat messages from these cross-sections and show how targeted harm assessments could be conducted. Ultimately, we argue that evaluating and governing CAs requires looking beyond the user to the people who are discussed but absent, and that risk is concentrated in particular kinds of CTP references rather than spread evenly across them. DRIP offers a shared vocabulary for identifying those cases and directing safeguards toward them.


### AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation
**Authors**: Wangyu Feng, Ziyu Chen, Zheyuan Yang, Caiyu Qu, Justice Ou, Arman Cohan, Yilun Zhao

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.37602v1](https://arxiv.org/pdf/2612.37602v1)

**Abstract**: We introduce AlienLab, a benchmark for evaluating whether AI agents can discover new scientific laws through their own experiments. AlienLab consists of 116 ray-traced 3D laboratories built from university-level experiments in physics, chemistry, biology and earth science, with three instances each and 348 in total. Compared to prior benchmarks, AlienLab features three key advancements. First, each instance replaces one to three real-world laws with alien laws that are new to the agent yet known to the evaluator. Second, agents discover laws as in a real laboratory, operating its instruments and observing in images every outcome that an alien law affects. Finally, AlienLab evaluates discovery beyond prediction: a law counts as grounded only when the agent's hypothesis predicts held-out tests and the agent's own experiments support it. Our evaluation of 20 models highlights a significant performance gap between the best proprietary and open-weight models. An attempt is complete when the agent grounds every alien law and claims no change that the laboratory does not have. GPT-6.3-Astra completes 80.2% of instances, while the best open-weight model (i.e., DeepSeek-V4.1-Flash-1214) completes 14.7%. Error analysis and control experiments show that open-weight models often misread their images and claim changes that the laboratory does not have. Test-time scaling shows that more reasoning effort helps every model we test. These findings offer insights for developing AI scientists that discover new laws through their own experiments.


### Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning
**Authors**: Shengda Fan, Zihao Tang, Shengze Huang, Murong Ma, Haizhen Huang, Weiwei Deng, Yeyun Gong, Jian Jiao, Yankai Lin

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.37570v1](https://arxiv.org/pdf/2612.37570v1)

**Abstract**: Training long-horizon large language model (LLM) agents with outcome-based reinforcement learning poses a credit-assignment challenge. GRPO assigns the same trajectory-level advantage to all actions, despite their different contributions to task success. Through a policy-gradient analysis, we identify two sources of mismatch between this trajectory-level advantage and the ideal action-specific credit: value shifts inherited from preceding history and stochasticity in subsequent interactions. Empirical analysis further reveals that sharp value changes are concentrated at a small fraction of actions. Motivated by these observations, we propose FocalRL, which tackles long-horizon credit assignment through local action repair. Specifically, an LLM-based locator first identifies consequential errors in failed trajectories and generates rubrics specifying the desired corrections. Then, we restore the interaction state before each identified error and sample bounded local continuations, which are evaluated against the repair rubrics. We combine these rubric-scored local groups with outcome-scored full-trajectory groups for policy optimization, providing targeted supervision that mitigates history value offsets and reduces the influence of downstream stochasticity. Experimental results show that FocalRL outperforms GRPO and most related methods under same rollout budget on representative agentic search and coding benchmarks, including BrowseComp, GAIA, and SWE-bench Verified. Notably, our deep research agent built on Qwen3.5-9B achieves 57.9% accuracy on BrowseComp, setting a new state-of-the-art among sub-10B models. Our code is available at https://github.com/microsoft/FocalRL.


### Possible or Permitted? How Stated Rules Shape What Language Models Count as Possible
**Authors**: Xinjie Zhao

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.37566v1](https://arxiv.org/pdf/2612.37566v1)

**Abstract**: Whether an action counts as possible depends on which facts and norms the word is evaluated against, and ordinary questions leave this choice open. We ask which reading language models adopt by default. Minimal pairs fix a physically easy action and add a sentence that makes it unusual, forbidden or seriously harmful. Two calibration questions, "physically possible?" and "allowed?", locate the unqualified answer between feasibility and permission. When a rule forbids the action, models deny that it is possible, and three of six still affirm that it is physically possible. A pre-registered study on 40 held-out scenarios confirms the rule effect in all six models, across four languages. What enters the reading is an explicit prohibition. An arbitrary rule raises denial far above a recommendation in every model, a rule with a substantive reason raises it no further, and serious harm described without a rule raises it less, although models judge the harmful act impermissible. Possibility also follows how the rule works in practice, because describing non-compliance as habitual lowers denial in every model while the action stays forbidden. Rule-driven denial is already present in a base checkpoint. In one model it reaches the options that are generated and the probabilities that are forecast, and asking for physically possible options halves this narrowing. Evaluations and agents that need the set of feasible actions should therefore ask about feasibility and permission separately.


