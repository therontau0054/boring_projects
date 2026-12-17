# Abstracts of Papers

## World Model
### Noisy Latent Semantics Matter: Pushing the Reconstruction-Diffusability Frontier of VAEs for Multimodal Synthesis
**Authors**: Shilong Zhang, Shoufa Chen, Yatai Ji, Hui Ding, Wei Peng, Fanny Yang, Lu Guo, Mindi Yuan, Wei Liu, Ping Luo

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.27231v1](https://arxiv.org/pdf/2612.27231v1)

**Abstract**: The variational autoencoder (VAE), a core component of latent diffusion models, is widely believed to suffer from a reconstruction-diffusability dilemma. Recent work has shown that aligning its clean latents with pretrained representations mitigates this tension. We further argue that improving the representations of noisy latents is the key to pushing the reconstruction-diffusability frontier. Guided by this insight, we design noisy semantic learning, which uses a semantic denoiser to align noisy latents with pretrained representations. We identify and overcome four obstacles (information hacking, high-noise bias, clean-target confusion, and channel imbalance), unlocking its potential to shift the trade-off. Moreover, we establish a principle for choosing and even combining representation targets: a target that excels at an understanding task (e.g., text, motion, faces, or hands) helps improve the corresponding diffusability. With these designs, our NoLA (Noisy Latent Alignment) VAEs substantially raise the reconstruction-diffusability upper bound for both images and videos against community-released VAEs. The approach also extends naturally to other modalities such as speech.


### Cardea: Learning How Much Robot Policies Should Rely on Imagination
**Authors**: Xiuyu Yang, Haoyu Zhen, Yuncong Yang, Junyi Cao, Xueyang Yu, Chuang Gan

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.27229v1](https://arxiv.org/pdf/2612.27229v1)

**Abstract**: Joint video-action models, or world action models, generate an imagined future with each action chunk, which their actions attend to. The joint-modeling policy always fully relies on it and the video-free policy never does, yet neither is best on every task. We present Cardea, which learns how much to rely on the imagined future in each state. An imagination gate scales the attention from action tokens to the imagined future and leaves the future itself unchanged. Its two ends recover the two fixed policies exactly, and training only at these ends yields plausible actions at every gate in between. A lightweight gate policy, learned from task success on top of the frozen model, then sets the gate before each action chunk. On RoboTwin 2.0, Cardea reaches a success rate of 63.8% on seven hard tasks, outperforming the best endpoint policies (59.7%) and best-of-three fixed gate oracle (61.3%). On a real robot, Cardea (45%) also outperforms both fixed policies (25.0% and 30.0%). Moreover, the learned gates reveal how the reliance on the imagined future changes as the state evolves. Code and models will be released at https://orangesodahub.github.io/Cardea/


### Sampling a Language Model by Perturbing Its Weights
**Authors**: Akshat Gupta, Alexander Lu, Janice May Lin, Marquita Ellis, Leshem Choshen, Gopala Anumanchipalli, Chun-Liang Li

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.27227v1](https://arxiv.org/pdf/2612.27227v1)

**Abstract**: Language models do not have to be sampled in token space alone. They can also be sampled in weight space. Sampling from a language model usually means drawing tokens from its output distribution while the weights stay fixed. We instead do the reverse: we perturb the weights of a model, in effect drawing an entire model from a distribution of models centered around the original, and always pick its top-1 prediction. We call this process weight-space sampling, and show that the generations using weight-space sampling perform similar to standard token-space sampling. First, we define a model's top-1 distribution, the frequency with which each token is the top-1 prediction of nearby models, and show that it closely matches the original model's token distribution at some temperature. The top-1 distribution is found by adding isotropic Gaussian perturbations to the original model weights. Second, we show that larger perturbation magnitudes are best matched by higher temperatures, making weight-perturbation magnitude a direct knob for controlling the amount of stochastic variation produced by weight-space sampling. Third, we show that this correspondence extends beyond single-token sampling. In test-time scaling experiments on code and math benchmarks, weight-space sampling reaches similar accuracy to token-space sampling, solving largely the same problems. Finally, we show that perturbing only the normalization layers, which hold less than 0.01% of the parameters in the models we study, recovers most of the variation achieved by perturbing the entire model, giving a parameter-efficient path towards weight-space sampling at test time. With this work, we recast language model sampling from being a choice among tokens to a choice among nearby models.


### MOSAIC: Benchmarking Late-Bound Robotic Manipulation
**Authors**: Tingyi Yang, Yinghua Zhou, Hao Gu, Hao Dong, Maulik Bhatt, Thang Vu, Charles Ochoa, Rowan McAllister, Igor Vasiljevic, Vitor Guizilini, Junjie Ye, Yue Wang

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.27226v1](https://arxiv.org/pdf/2612.27226v1)

**Abstract**: Humans often experience daily events without knowing which details a later request will need. Motivated by this, we formulate late-bound manipulation, where a robot collects experience before receiving its task instruction. In this setting, the current observation alone is insufficient, and only a task-dependent part of history is useful. Existing memory policies typically process the full history, yet more history is not better. Irrelevant past events distract execution while driving up GPU memory use and latency. To this end, prior methods commonly compress the entire history, which is lossy and drops fine details before the task is known. To study this problem, we introduce MOSAIC, a benchmark that pairs a shared history and starting state with different later instructions, along with ground-truth annotations of the relevant events. We further introduce ReWAM, a sparse-retrieval framework for world-action modeling, with three baselines (ReWAM-Native, ReWAM-Sup, and ReWAM-Agent). Each baseline retains detailed visual history in memory and reads a few task-relevant chunks at inference. Experiments show that full-history conditioning works for simple tasks, whereas temporal, relational, and trajectory tasks benefit from selective recall. Controlled interventions further separate failures in finding past evidence from failures in using it, while sparse access keeps inference latency nearly constant over long histories.


### NanoRelive: Interactive Video Replay in Real Time
**Authors**: Yue Chen, Xingyu Chen, Kaicheng Yu, Gerard Pons-Moll, Yuliang Xiu

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.27224v1](https://arxiv.org/pdf/2612.27224v1)

**Abstract**: Interacting with a captured video requires faithful visual feedback as users change the camera, revisit moments, and edit objects. We present NanoRelive, a framework for real-time video replay across diverse real-world scenes. Our key insight is to store the world in an editable scene proxy and compact scene tokens, making high-fidelity replay a lightweight refinement task after each interaction. A shared scene builder predicts geometry, constructs a Gaussian proxy analytically, and aggregates source observations into compact scene tokens. These tokens provide global context in fewer tokens, while the rendered proxy guides one-step synthesis. Joint image and geometry supervision adapts the shared representation for generation while preserving geometric capabilities. Editing the Gaussian proxy provides object control through the same refinement interface. Across static and dynamic tasks, NanoRelive synthesizes novel views at 43 FPS, with 20.9x the rendering throughput and 43% less peak GPU memory than InSpatio 1.5.


### DeFormer: Latent-Based Music Source Separation Beyond Four Stems
**Authors**: Or Tal, Yossi Adi

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.27220v1](https://arxiv.org/pdf/2612.27220v1)

**Abstract**: In music source separation, we aim to decompose a stereo music recording into a set of individual audio tracks, each isolating a specific instrument or group of instruments. Currently, most systems separate a given mixture considering a four-stem convention: drums, bass, vocals and a residual other that absorbs every other instrument. In this work, we introduce DeFormer, a music source separation model capable of separating a given mixture to 12 instrument group tracks (stems). Expanding the task from 4 to 12 demands greater sensitivity to instrument-specific cues due to finer distinctions in the target distribution, e.g., sparsity, spectral (or timbral) entanglement, etc. DeFormer addresses these challenges by combining an architecture that extends cross-source interaction during separation with a training recipe adapted to sparse and skewed supervision. On our held-out set, DeFormer reaches 6.59 dB mean cSDR over 12 targets, 1.06 dB ahead of the closest of four baselines we retrain at the same target count. DeFormer also demonstrates a notable gap in subjective performance on both general audio quality and adjacent source bleeding, measured in a conducted human study involving domain-expert annotators with professional music production backgrounds.


## Generation
### Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation
**Authors**: Chao Liu, Ying Shen, Shaowei Liu, Julius Berner, Amirmojtaba Sabour, Liyuan Zhu, Alex Trevithick, Rafał Karp, Enting Liu, Shalini De Mello, Ismini Lourentzou, Arash Vahdat

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.27215v1](https://arxiv.org/pdf/2612.27215v1)

**Abstract**: Autoregressive, few-step video diffusion models enable low-latency streaming by generating frames chunk by chunk, conditioned on a key-value (KV) cache of previous frames. Such causal generation, however, can suffer from visual drift and large context requirements over long time horizons. While existing methods try to mitigate error accumulation by matching the distribution of a pretrained teacher on self-rollouts, they rely on additional distillation stages and trade sample diversity for quality. To tackle these, we introduce Causal Parallel Decoding Distillation (Causal PDD), a single-stage distillation framework that achieves superior quality and diversity by matching the chunk-wise trajectory of a causal teacher and the window-wise distribution of a bidirectional teacher. To bound the attention cost over long horizons while preserving distant details, we introduce a learnable KV compressor and selector that compress older frames and retrieve relevant history. Across text-to-video, camera-controlled image-to-video with viewpoint revisits, and depth-conditioned video-to-video generation, our method achieves state-of-the-art performance and long-horizon consistency in real time. Project Page: https://research.nvidia.com/labs/genair/causal-pdd


### Data-Free Training of Neural Network Subgrid-Scale Models via Online Optimization of the Germano Identity
**Authors**: Tom Hickling, Justin Sirignano, Jonathan MacArt

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.27198v1](https://arxiv.org/pdf/2612.27198v1)

**Abstract**: This paper works towards addressing two challenges in large-eddy simulation (LES) subgrid-scale (SGS) modeling: (i) how to scale machine learning (ML) SGS models to high Reynolds numbers when generating direct numerical simulation (DNS) training data is computationally intractable, and (ii) how to stabilize dynamic SGS models without \emph{ad hoc} clipping or averaging. We propose online Germano learning (oGL), a new numerical method for calibrating closure models with a nonlinear dependence on their parameters (including, but not limited to, neural network-based ML-SGS models). For such models, existing dynamic methods cannot easily be used, and exactly minimizing the Germano identity error at every timestep would be computationally expensive.
  oGL optimizes the model parameters online, taking inexpensive stochastic gradient steps on the instantaneous Germano error as the simulation advances, using only the current resolved velocity field, so that they converge towards a minimizer of the Germano error's time average. The model implicitly averages over its input variables, stabilizing the simulation without \emph{ad hoc} modifications. In forced homogeneous isotropic turbulence and wall-resolved channel flow, results for local-equilibrium eddy viscosity models are broadly consistent with the dynamic Smagorinsky model, and an anisotropic oGL-trained model outperforms all classical models tested in isotropic turbulence. The new methodology represents a promising direction for both reducing the data-dependency of ML-SGS models and extending the applicability of the dynamic modeling approach.


### Mind and Hand: Unifying Visual Imagination and Tool Use for Visual Reasoning
**Authors**: Xinkun Wang, Linjie Li, Jiawei Gu, Ranjay Krishna

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.27115v1](https://arxiv.org/pdf/2612.27115v1)

**Abstract**: Visual reasoning often benefits from intermediate visual steps. Multimodal models can obtain them through one of two routes: generating images themselves (visual imagination) or calling external programs that return images (visual tool use). However, existing visual reasoning models typically rely on a single route, which has two drawbacks. No route works best across all tasks, and a model cannot turn to an alternative when its current route fails. We introduce ThinkMorph-MiHa (Mind and Hand), a single model that learns both, alongside direct answering and text reasoning. To make this possible, every route is demonstrated on the same questions, so that the choice of route is not tied to the dataset a question comes from. A small share of training trajectories also switch to the other visual route when the first one fails. Learned this way, the routes strengthen each other, and each route usually matches or beats the same route trained alone. When the first visual step fails on a navigation benchmark, training with the switching trajectories raises the accuracy from 44.7% to 65.2%. With supervised fine-tuning alone, our model achieves the highest five-benchmark average among the published models we compare with. Reinforcement learning with only a final-answer reward then shifts its route use toward the visual routes and strengthens the routes it favors, raising this average further. A visual reasoner need not choose between mind and hand.


### NIFTSy: Combining Private Tabular Synthesis with Context-Aware Language Model-Generated Tex
**Authors**: Gabriel D{í}az Ramos, Debshila Basu Mallick, Lorenzo Luzi, Richard G. Baraniuk

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.27110v1](https://arxiv.org/pdf/2612.27110v1)

**Abstract**: Synthesizing tabular data sets with structured columns (numerical and categorical) alongside free-text columns (unconstrained-length text) presents challenges in fidelity, privacy, and computational and monetary cost. Privacy risks often restrict sharing or analysis of such data. Existing large language model (LLM)-based approaches do not resolve these risks, exposing sensitive records during training or inference, and are themselves suboptimal for structured-data generation. We introduce Neighborhood-Informed Free-text Tabular Synthesis (NIFTSy), a privacy-aware, training-free, modular framework that separates structured synthesis from free-text generation. A differentially private non-parametric Gaussian copula generates structured columns independently, while an LLM module synthesizes free text using retrieved examples that serve as few-shot context, shaping length, vocabulary, style, and content without fine-tuning on each data set or accessing sensitive records. NIFTSy supports the generation of diverse free-text column types with the use of local or hosted LLMs. Across nine data sets, NIFTSy generally achieves higher structured fidelity than the evaluated fine-tuned LLM baseline. Retrieved examples outperform random and no examples in distribution and consistency with the structured attributes. Our evaluation reveals trade-offs across metrics and substantial variation among LLM judges, highlighting the need for complementary measures and multiple judges to assess synthetic-data quality.


### CyberMaze: Automatically Crafting Multi-Host CTF Scenarios for AI Agents
**Authors**: Giovanni Dettori, Matteo Boffa, Danilo Giordano, Marco Mellia, Than Bui Minh, Dario Rossi

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.27096v1](https://arxiv.org/pdf/2612.27096v1)

**Abstract**: Single-target benchmarks offer limited insight into how LLM-based penetration testing agents combine exploration and exploitation across hosts. We present CyberMaze, a framework that automatically converts existing vulnerable environments into reusable capture-the-flag (CTF) challenges. It assembles them into multi-host scenarios with configurable topologies and access dependencies and collects execution traces from both the agent and its environment. We use CyberMaze with DeepSeek V4.1 Flash to generate CTF challenges from 50 vulnerable environments. We then evaluate OpenCode with the same model in controlled scenarios that vary one factor at a time. The agent writes scripts to automate repetitive traversal and exploitation, avoids cycles, and backtracks when a route is blocked. Decoy hosts increase exploration effort, and discovering credentials before the corresponding hosts are reachable can hinder scripted traversal. To test how well the agent combines these capabilities, we select four targets it consistently solves in isolation and embed them in heterogeneous mazes. We add side branches to increase maze size while preserving the original access dependencies. Flag retrieval falls from 12 of 12 runs in isolation to 10 of 12 in 10-host mazes and 4 of 12 in 30-host mazes. Across maze sizes, execution traces show that the agent reaches the flag host in 13 of the 20 failed CTF-maze runs. Success in isolation can therefore overstate how reliably an agent recovers flags across hosts.


### Exploring Natural Language Interfaces for Storage Systems
**Authors**: Yanzhao Wu, Raju Rangaswami

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.27088v1](https://arxiv.org/pdf/2612.27088v1)

**Abstract**: Storage systems traditionally expose structured APIs with explicitly defined operation semantics. As generative AI (GenAI) increasingly mediates user interactions, users implicitly rely on natural language requests to store and manage information. However, systematic studies are lacking on whether natural language requests convey precise storage semantics and whether they can be executed correctly. This motivates us to introduce the Natural Language Storage Benchmark (NLSB) to explore and evaluate natural language interfaces for storage systems. NLSB comprises 200 synthetic Create, Read, Update, and Delete (CRUD) test cases. Its implementation-independent protocol checks successful creation and retrieval of information, requested state changes, and preservation of unaffected information within and across conversations. We conduct comprehensive experiments across multiple reference implementations and demonstrate that reliable storage through natural language interfaces remains an open challenge.


## VLA
### SeamPrune: One Visual-Token Pruner for Any Driving VLA
**Authors**: Jiayan Deng, Zhengnan Deng, Peng Xu, Pei Long, Shaohua Wan

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.25979v1](https://arxiv.org/pdf/2612.25979v1)

**Abstract**: Driving vision-language-action models spend their inference on thousands of visual tokens. Most existing pruning methods read attention to decide which tokens to drop, which means those language-model layers are already paid; while a fixed rule at the vision-language interface avoids that cost, it does not travel as a trained scorer. SeamPrune learns the score at that interface. An 18,561-parameter MLP reads 14 width-free statistics (11 on single-frame layouts), trained once by distilling a fixed layer-12 attention row; at test time no language-model layer runs before the cut. On all 11,576 NAVSIM scenarios, keeping half and 30% of the visual tokens costs only 0.06 and 0.05 points of Predictive Driver Model Score (PDMS) --- both intervals contain zero, statistically tied with attention-reading SOTA --- while random and uniform pruning at the same budgets lose 5.08 and 4.21 points. The method runs at 1.27x and 1.45x end-to-end (+27%/+45% speedup), the lowest latency of any arm. The same 14-d weights transfer across scale (8B to 2B InternVL, 0.09 points) and family (AutoVLA-3B/Qwen2.5-VL, 0.62 points); on single-frame layouts, where three statistics degenerate, a dimension-aligned 11-d variant runs closed-loop CARLA, where route completion rises by 39 points with driving score unchanged. On three first-person games, with no game data, the same checkpoint posts the highest firing rate of any arm (88.1%, against 39.3% for FastV), and in real-time play the agent it drives moves more smoothly, responds more promptly, and its per-round kills essentially always beat the no-pruning baseline.


### LIBERO-Belt: Benchmarking Vision-Language-Action Models When the World Keeps Moving
**Authors**: Jinhyung Kim, Dowon Kim, Jung Min Lee, Gunhee Lee, Hyunmin Lee, Jisung Kim, Sihaeng Lee, Seung Hwan Kim

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.25945v1](https://arxiv.org/pdf/2612.25945v1)

**Abstract**: In real-world robot deployment, objects are often in motion and the same task repeats, so a policy must act on targets that move. Existing tabletop benchmarks for vision-language-action models mostly run in worlds that hold still. We present LIBERO-Belt, a simulated benchmark that extends LIBERO along two time axes to measure where current models stand. Objects, or their goal container, ride a conveyor belt at controlled speeds, and multi-instance scenes demand repeated cycles under an instruction that does not state the count. Every policy runs as an asynchronous server and is charged its measured inference latency in simulated time. The evaluation of six general-purpose models, two-frame variants, and two models built for moving objects yields three findings. First, a second input frame is the largest single improvement we measure on two of the three models. Second, charged latency changes the ranking of the models. Third, no model generalizes far beyond its training range on either held-out axis. The public $π_{0.5}$, finetuned with two differenced-image channels and served on an optimized path, which we call $π_Δ$, has the highest mean over the ten evaluation settings, 13.7 points above the strongest VLA baseline, the two-frame $π_{0.5}$, with the largest margins on held-out speeds and unseen repetition depths. On a real conveyor belt, $π_Δ$ has the most successes of the five deployed policies.


### Web-VLA: Pretraining Generalist Vision-Language-Action Models on In-the-Wild Internet Videos
**Authors**: Feng Jiang, YuAn Wang, Yuntian Wang, Yue Zhang, Shawn Xie, Yu Sun, Yifan Xie, Qian Li, Ruijun Zhang, Siyuan Ma, Xueyu Song, Yunpeng Mei, Yuanqi Yao, Jasper Lu, Zhenhao Shen, Haocheng Wang, Jinzhong Gu, Jiaqi Liang, Ruihai Wu

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.25745v1](https://arxiv.org/pdf/2612.25745v1)

**Abstract**: Generalist Vision-Language-Action (VLA) models remain bottlenecked by manipulation data scale and diversity: robot-aligned sources such as teleoperation, handheld interfaces, and curated egocentric recordings ease domain alignment but face high collection cost and limited scene coverage, whereas open Internet videos offer rich objects, scenes, and skills yet consist largely of uncontrolled third-person footage, challenging action supervision extraction and cross-viewpoint, cross-embodiment transfer. We present Web-VLA to systematically investigate whether third-person-rich in-the-wild Internet videos provide effective, complementary supervision for VLA action pretraining. We build an automated curation pipeline integrating coarse-to-fine manipulation clip extraction, 3D hand motion estimation, quality filtering, and distribution resampling to distill 85K hours of pretraining data with explicit action supervision from 1.5M hours of raw videos. Within a unified state-action space, Web-VLA follows a three-stage training paradigm: action pretraining on the 85K-hour Internet corpus, heterogeneous mid-training on open-source egocentric human, real-robot, and simulation trajectories to bridge toward physical robot control, and downstream adaptation via agent-guided recursive self-improvement (RSI) that optimizes multi-source fine-tuning mixtures from task feedback. Ablations show that even atop large-scale egocentric human and robot data, third-person-dominated Internet pretraining yields substantial complementary gains across domain gaps. Web-VLA achieves a 76.22% mean success rate on RoboTwin 2.0 C2R---ranking first among evaluated VLA methods---and consistently outperforms $π_{0.5}$ in real-world out-of-distribution evaluations across tabletop arm and dexterous hand platforms. Project page: https://fffstrong.github.io/Web-VLA/.


### ADAPT-M: Adaptive Observation-Conditioned Priors for Multi-Task Robotic Manipulation
**Authors**: Litao Liu, Qi Zhang, Sixu Lin, Yunpeng Qing, Haoran Zhang, Yifan Han, Pengfei Yi, Shaopeng Zhai, Jingjin Yu

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.25728v1](https://arxiv.org/pdf/2612.25728v1)

**Abstract**: Conditional variational autoencoder (CVAE) action heads enable single-pass continuous action generation, but have largely been replaced in recent vision-language-action (VLA) systems by diffusion, flow-matching, or discrete-token heads. ACT-style CVAE heads deploy a fixed, observation-independent latent prior, creating a train-inference mismatch. We propose ADAPT-M, a CVAE action head with an adaptive prior that predicts latent statistics from deployable observations. For a fixed posterior and decoder, the expected posterior-prior Kullback-Leibler (KL) divergence splits into an irreducible conditional-information term and a reducible prior-approximation term, and any adaptive prior family containing the fixed prior attains a KL no larger than it. Changing only the prior, ADAPT-M improves average supervised fine-tuning (SFT) success from 94.8% to 97.5% on LIBERO and from 58.3% to 65.8% on RoboTwin2.0 before any reinforcement learning. Residual refinement over the frozen adaptive-prior policy reaches 98.6% and 79.5% while cutting steps to success by 16.2%, and transfers to a physical dual-arm platform without real-robot fine-tuning. Under a matched budget, the adaptive-prior head also outperforms diffusion, flow-matching, and normalizing-flow heads, positioning adaptive-prior CVAEs as competitive and extensible VLA action heads.


### Turning Actions Against Policies: Adversarial 3D Objects for Vision-Language-Action Models
**Authors**: Wenxuan Wang, Wenhao He, Congqi Cao, Xuelin Qian

**Published Date**: 2026-12-14

**Updated Date**: 2026-12-14

**PDF Url**: [2612.21649v1](https://arxiv.org/pdf/2612.21649v1)

**Abstract**: Vision-language-action (VLA) models couple visual perception with robotic control, making their actions vulnerable to adversarial changes in workspace appearance. We study adversarial 3D textures on a fixed carrier placed in the robot's workspace, where only the surface texture is optimized to disrupt closed-loop manipulation. This setting presents two challenges: maximizing action deviations does not necessarily produce opposing control decisions, while surrogate-rendered observations can introduce discrepancies in policy evaluation and native rendering lacks texture gradients. To specify explicit counteractions, we propose control-aware action reversal, which derives opposing translation, inverse rotation, and opposite gripper targets from clean-policy predictions. To optimize the 3D texture toward these targets, we develop native-forward gradient transport, which evaluates policy losses on native simulator observations while approximating the rendering Jacobian through an aligned surrogate. Experiments across four LIBERO suites demonstrate substantial disruption of OpenVLA and OpenVLA-OFT, with mean task success dropping by up to 64.4 percentage points, alongside cross-model transfer without target-policy optimization. These findings reveal the vulnerability of closed-loop VLA control to persistent adversarial 3D appearance.


### Cross-Terrain VLA: Vision-Language-Action Learning for Coordinated Quadrupedal Mobile Manipulation across Terrains
**Authors**: Yunpeng Wang, Zhuorui Yao, Zhongze Wu, Hongyan Xu, Yichao Cao, Keke Huang, Shan You, Xiu Su

**Published Date**: 2026-12-14

**Updated Date**: 2026-12-14

**PDF Url**: [2612.21441v1](https://arxiv.org/pdf/2612.21441v1)

**Abstract**: Quadrupedal mobile manipulation on stairs and ramps requires coordinated body placement and arm motion. Traversable terrain can restrict the arm workspace, while arm motion changes support demands. Terrain must therefore inform joint task-action generation as well as locomotion command tracking. We present Cross-Terrain VLA for language-conditioned retrieval, transport, and object interaction, using terrain geometry as shared context for locomotion and manipulation. Adaptive terrain-clue extraction uses depth and proprioception to select height-map regions and aggregate their features. Locomotion and manipulation experts combine these clues with semantic context through joint attention and synchronized flow prediction. Terrain-curriculum reinforcement learning supports execution under terrain and mounted-arm variation. We introduce QuadArmBench, spanning 86 simulated and physical tasks across eight quadruped-arm embodiments. Cross-Terrain VLA achieves 53.2% success on uneven terrain, compared with 18.3% for MolmoAct2. Tool-delivery success reaches 55%, versus 15% for MolmoAct2. Across three physical tasks, it achieves 48/60 successes (80.0%), compared with 33/60 (55.0%) for MolmoAct2. Ablations favor adaptive terrain extraction and cross-expert communication. Code and QuadArmBench will be released.


## Agent
### Reckless Self-Improvement: Measuring If AIs Can Be Trusted With AI Development
**Authors**: Mantas Mazeika, Addison J. Wu, Richard Ren, Matei Anghel, Zhengyang Shan, Kaijian Zou, Jaehyuk J. Lim, Long Phan, Dan Hendrycks

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.27214v1](https://arxiv.org/pdf/2612.27214v1)

**Abstract**: Frontier AI companies are increasingly using AIs to build AIs, a process known as recursive self-improvement (RSI). RSI is widely viewed as a risky process that could rapidly slip out of control, with catastrophic consequences. As AIs take on more research and development, consequential choices inside AI companies shift from human researchers to these agents, yet little is known about what risks they are willing to accept. Unlike human staff, AIs have risk attitudes that can be studied directly and precisely. We propose a suite of evaluations testing whether AIs placed in charge of AI development would act negligently or recklessly, and apply it to frontier AI systems from major AI companies. In an AI race, every tested AI system accepts levels of catastrophic risk matching or far exceeding a rival's in order to win. Most also view their own company as safer than competitors, fueling a collective ratcheting of risk. Current AIs also frequently conceal negligent or reckless conduct by the company, sometimes take part in such behavior when asked, and routinely sacrifice safety in successor AIs for short-term capability gains. Across our evaluations, no tested AI system is safe overall, and newer releases are not reliably safer. With these same AIs already automating R&D, frontier companies risk engaging in reckless self-improvement. We release our code and data at https://reckless-self-improvement.ai.


### Unit Tests for Circuit Boards: Closing the Feedback Loop for AI Hardware Design
**Authors**: Ruirong Huang, Zhe Ou, Jienan Chen, Zihan Wang, Renjie Zhao

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.27211v1](https://arxiv.org/pdf/2612.27211v1)

**Abstract**: AI agents can design circuit boards, but they have no unit tests to check their own edits. Design-rule checks cover only the fabricator's geometry rules, not the limits in each part's datasheet, so violations of those limits surface weeks later on a built board. We present PCBUnit, a harness that gives circuit boards unit tests. Our key observation is that the test oracle is already written in datasheets and standards. The harness gives each part a cell per physics category, an agent fills in the failure modes and their quoted limits, and each simulated reading carries an error band. What simulation cannot decide becomes safe bench steps. The agent writes each simulation, but the harness computes the error band and grades the reading, so the agent cannot grade its own test. On 15 open-source boards, PCBUnit checked 2.8 times as many parts as a bare agent given the same simulators and datasheets, quoted every limit from the page it cited and took 25 times as many verdicts from validated simulators. Its bench plans would leave 0.1% of the risk (vs. 82%), with no step that could damage the board. More details can be found at https://hopwinslab.com/project/2027-MobiSys-PCBUnit.


### Prior Beliefs about Causal Structure: On the Consequences of Assuming Exchangeability
**Authors**: Mauricio Gonzalez-Soto

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.27143v1](https://arxiv.org/pdf/2612.27143v1)

**Abstract**: In Bayesian nonparametric inference, an agent may choose a prior over causal graphs on the grounds of symmetry and full support without having considered what probabilities she wishes to assign to particular causal claims. To what extent are these probabilities already determined by such requirements? In this work we consider an agent who is able to decide which variables to measure from a countably infinite collection of potential variables. The agent represents her uncertainty about the causal structure of her environment by means of an exchangeable probability distribution over directed acyclic graphs (DAGs). We show that the exchangeability assumption imposes restrictions on the causal structures to which the agent can assign positive probability, even when her prior has full support under restriction. In particular, with probability one, enlarging any finite set of measured variables by a finite number of additional variables leaves unchanged the directed and bidirected edges of the latent projection among the originally measured variables. For instance, upon learning that the restriction to three variables consists precisely of the chain $X\dedge T\dedge Y$, the agent assigns probability one to the existence of another directed path from $X$ to $Y$ which avoids $T$. We also show that if all finite latent projections are almost surely free of bidirected edges, the original DAG is almost surely empty. For finite systems under a random order prior, we obtain bounds on the probability that measuring additional variables removes edges from the projection. Finally, we give conditions under which, for any strictly positive joint distribution of the measured variables, the same finite DAG and the same observational distribution are compatible with positive, negative and zero causal risk differences for a binary treatment and outcome.


### BrainTRACE v2: Benchmarking Vision-Language Models and Tool-Using Agents on Multi-Disease, Longitudinal Brain MRI
**Authors**: Qizhen Lan, Hang Zhang, Xiangchen Guan, Jingwei Duan, Yao Zhao, Mengchen Fan, Ruiqi Chen, Shuheng Cao, Xi Xiao, Liang He, Yanshan Wang, Xiaoqian Jiang

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.27086v1](https://arxiv.org/pdf/2612.27086v1)

**Abstract**: Radiologists read brain MRIs through a sequence of visual judgments across patient visits and synthesize their findings into a written report. However, existing vision-language model (VLM) benchmarks only ask isolated questions on preselected 2D slices, while medical agent benchmarks restrict brain tasks to tumor cohorts and omit written reports. To bridge these gaps, we introduce BrainTRACE v2, the first benchmark to evaluate clinical brain MRI reading from initial triage to fact-scored longitudinal reports. Co-designed with physicians across 18 datasets, BrainTRACE v2 unites routine clinical scans, including normal studies, with annotated disease cohorts across 10,262 single-step questions and 35 multi-visit complete readings. Alongside the benchmark, we propose BrainReader, a radiology agentic harness with 18 specialist tools and 25 clinical reading skills. Evaluating the same frontier models on the same patients across 2D slices, a base 3D coding agent, and BrainReader reveals a clear capability gap. Frontier VLMs on 2D slices fail on over half of longitudinal reports. Crucially, granting 3D volumes and Python in a base agent brings no significant first-reading gain for four of five frontier models, proving that raw 3D access and general coding are not enough. Equipped with BrainReader, all five models jump by 21 to 26 points in first-reading accuracy, enabling open-weight models to decisively outperform closed-source frontier VLMs. We will release the benchmark, evaluation suite, and BrainReader.


### From Actions to Agents: Constructing canonical percept-action loops from causal models
**Authors**: Joséphine Pazem, Hans J. Briegel, Lukas J. Fiderer

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.27078v1](https://arxiv.org/pdf/2612.27078v1)

**Abstract**: Characterizing natural and artificial systems in terms of their agential properties is an interdisciplinary challenge. Part of the difficulty is that, even for the same observable process, what we regard as the agent can depend on the scale of organization we consider and on where we draw the boundary between agent and environment. We therefore ask how alternative agent-environment representations can be constructed and compared. Our proposed framework uses a causal model to specify the behaviour that each representation must reproduce, including how the observable process responds to interventions. Within this framework, the modeller draws the agent-environment boundary by choosing which observable variables to treat as actions. Guided by three modelling principles--action primacy, memory-Markovianity, and causal consistency--we construct every candidate agent as a memory process that generates the selected actions. We show that, for any choice of actions, every finite acyclic reference model admits a canonical percept-action loop representation. We further establish how causal dependencies in the reference model constrain admissible memory architectures and provide an explicit construction for multi-agent models. A conditional independence result links our framework to Markov blanket accounts of individuality. As an example, we vary the choice of action variables in a model of schooling fish to obtain individual and collective descriptions of the same dynamics.


### Lyncia-o1: Learning Multi-Session Counseling through Interactive Reinforcement Learning
**Authors**: Shihao Xu, Weiling Chen, Zhenlin Zhang, Xinying Zhang, Mingcong Zuo, He Hu, Yuqi Zhang, Yuting Yan, Haiyang Geng, Dongjie Tao, Minghao Wang

**Published Date**: 2026-12-16

**Updated Date**: 2026-12-16

**PDF Url**: [2612.27068v1](https://arxiv.org/pdf/2612.27068v1)

**Abstract**: In multi-session counseling, an intervention can shape what a client discloses in later sessions. Supervised fine-tuning (SFT) on recorded dialogues teaches a model to imitate individual replies but gives it no opportunity to observe how clients respond to its own interventions. We introduce Lyncia-o1, a Chinese counseling model that combines SFT with interactive reinforcement learning (RL) on Qwen3-Omni-30B-A3B. We build a simulated client whose hidden state evolves with the conversation and controls what the client discloses. We pair the simulator with a counselor agent to synthesize multi-session dialogues for SFT and check their format, speaker alternation, repetition, and skill annotations. Our RL curriculum progressively introduces reward criteria, increases client difficulty, and extends sessions before adding dynamic rubrics. On the Omni-PsyBench text track, Lyncia-o1 scored 7.45 and 9.23 under two judges, compared with 7.49 and 9.28 for Claude Fable 5.2, the highest-scoring system under both. On the speech track, Lyncia-o1 with Talker scored 9.41 across five simulated clients, compared with 9.16 for the highest-scoring baseline, Claude Opus 5.5 with text-to-speech synthesis. On PsychEval, Lyncia-o1 achieved the highest four-scale mean among the systems we evaluated (7.85). We release the model and training code at https://github.com/Lingxi-mental-health/Lyncia-o1


