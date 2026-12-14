# Abstracts of Papers

## World Model
### Who Punishes LLM Alignment? User Characteristics and the Evaluation of Ethical Response Refusals
**Authors**: Stefan Pasch, Min Chul Cha

**Published Date**: 2026-12-11

**Updated Date**: 2026-12-11

**PDF Url**: [2612.18514v1](https://arxiv.org/pdf/2612.18514v1)

**Abstract**: Ethical response refusals are a key mechanism for aligning large language models (LLMs) with safety constraints, yet recent evidence shows that users systematically penalize such refusals in comparative evaluations. While this "refusal penalty" is well documented, little is known about why some users accept boundary-setting behavior more readily than others. Drawing on human-computer interaction research, we argue that responses to ethical refusals depend on users' evaluative priorities when interacting with LLMs. In particular, users differ in the extent to which they prioritize safety considerations versus instrumental response qualities such as helpfulness or fluency. We further examine whether usage intensity shapes these evaluations, as frequent users may develop stronger expectations of system utility and less need for model safety. Using the PRISM alignment dataset, we examine how these factors jointly shape refusal evaluations. Our results show that safety preferences significantly mitigate negative reactions to refusals, whereas preferences for instrumental qualities, helpfulness, fluency, or creativity, do not. Heavy users penalize refusals more strongly, an effect substantially mediated by lower safety preferences. These findings suggest that acceptance of safety-aligned behavior depends primarily on users' safety orientation rather than response quality preferences, highlighting the importance of user heterogeneity in evaluating aligned AI systems.


### Stroke-JEPA: Sketching the World One Stroke at a Time
**Authors**: Chaitat Utintu, Arkaprabha Basu, Yi-Zhe Song

**Published Date**: 2026-12-11

**Updated Date**: 2026-12-11

**PDF Url**: [2612.18513v1](https://arxiv.org/pdf/2612.18513v1)

**Abstract**: A photograph records how the world looks. A sketch records how a person builds a picture of it, one stroke at a time, deciding at every moment what to draw next. Every sketch is thus the recorded rollout of a human predictive process, with the state, the actions and the hierarchy on the page. Sequential and hierarchical JEPAs assume this structure, and images lack it: a sequential JEPA on images must invent an order, and a saliency order also picks the targets. Stroke-JEPA is a JEPA trained on this record. A causal context encoder reads strokes in drawing order, and a predictor, told only where the next stroke starts, regresses the full-attention target encoder's embedding of it. Without sequence-position embeddings, permuting a sketch changes the prediction trajectory but no target, so drawing order can be ablated alone: the human order is prominent among five. On Sketchy, a coarse predictor at part boundaries found from pen jumps forecasts the next part and the gist of the rest: a hierarchy whose slow timescale the drawing sets, with no part labels. Pre-trained on QuickDraw, Stroke-JEPA transfers to TU-Berlin and Sketchy better than raster JEPAs trained on the same sketches, with a third of their parameters and under a sixth of their compute on an average sketch, and it leads where the record matters: it recognises unfinished sketches earlier, spots a foreign stroke, matches strokes across views without training (96% vs. 79% Recall@1) and picks a sketch's missing stroke by prediction error (17% vs. 6% Top-1).


### Neural Motion Generator: Learning Ordered Multi-Goal Motion without Demonstrations
**Authors**: Chen Yang, Yueci Deng, Zhiyuan Hong, Xudong Han, Jian Chen, Jietao Chen, Kui Jia, Guiliang Liu

**Published Date**: 2026-12-11

**Updated Date**: 2026-12-11

**PDF Url**: [2612.18506v1](https://arxiv.org/pdf/2612.18506v1)

**Abstract**: Developing robotic controllers for multi-stage manipulation requires both efficient learning and precise, reactive motion execution. Existing neural motion planners rely on imitating costly trajectory datasets from offline solvers, while model-free reinforcement learning methods are sample-intensive and struggle to meet tight position and orientation tolerances across sequential stages. To address these limitations, we propose Neural Motion Generator (NMG), which trains one closed-loop policy per robot from scratch using only the robot's kinematic model to reach ordered sequences of joint-space and gripper goals without demonstrations. To construct feasible training tasks without an external planner, NMG reverses task generation by mapping bounded joint-space random walks through forward kinematics and discarding the paths, ensuring that every goal sequence is solvable with zero action labels. NMG then optimizes an active-goal Transformer via full-horizon pathwise analytic policy gradients (APG) across closed-loop rollouts, keeping per-step compute constant regardless of sequence length and satisfying strict multi-goal tolerances where PPO achieves less than 1% success under the same training budget. Evaluated zero-shot on unseen requests in our multi-arm benchmark (NMG-Bench) across 6- and 7-DoF arms, NMG exceeds 98% free-space arrival at 0.30 ms per control step, runs several times faster per query than GPU trajectory optimization, generalizes to longer unseen sequences, and recovers online from large joint disturbances. On multi-stage manipulation tasks, NMG matches trajectory optimization and differential inverse kinematics on 7-DoF pick-and-place and outperforms both on the non-redundant 6-DoF arm.


### SHADOW: Steering Generalist Humanoid Control through Terrain and Contact Gradients
**Authors**: Haitong He, Hairuo Wei, Xinrong Yang, Zikang Zhu, Yangsheng Ye, Qun Wang, Kecheng Qin, Zike Yan, Zhongyu Li

**Published Date**: 2026-12-11

**Updated Date**: 2026-12-11

**PDF Url**: [2612.18505v1](https://arxiv.org/pdf/2612.18505v1)

**Abstract**: Imitating human motion helps humanoid robots learn diverse whole-body skills. Most reference motions are recorded on flat ground, but uneven terrain requires adjustments to foot placement and timing. We hypothesize that terrain- and contact-related gradients help the robot make these adjustments. We present SHADOW, a single controller trained through a terrain-grounded differentiable world model using flat-ground references on independently sampled terrains. A planar foothold gradient guides the feet away from stair edges. At each rollout step, forward kinematics computes terrain geometry from the predicted pose, preserving the link gradient from contact rewards back to earlier actions. A contact head estimates the probability that each foot bears load, giving gait rewards a smooth signal. Training continues after falls, and a dense stand-up recovery cost helps the robot get back up. With the model fixed, blocking the link gradient reduced the cosine similarity between predicted and simulated changes in gait reward from 0.48 to 0.12 over 16 steps. Among separately trained height-map teachers, the teacher without this gradient had the lowest tracking success (84.3%, against 88.0% or more for the other variants). Our controller was trained using 44 flat-ground reference clips. Compared with P-BFM, it reduces root-relative MPJPE by 29% across seven terrain families on LaFAN. During stair descent, whole-sole support on steps across height changes rises from 55.2% to 78.3% across LaFAN and BONES-SEED. On LaFAN, five-second push recovery rises from 40.2% to 66.4%, with a lead of 31.8 percentage points under actuator randomization. The controller succeeds in 98.1% of 77,098 tracking trials covering 9,016 held-out BONES-SEED clips. A depth-image student runs on a physical Unitree G1, using onboard depth to sense the terrain as it walks, rolls, and flips.


### OpenPhysics-Bench: Measuring Autonomous AI Research at the Frontier of Physics
**Authors**: Yixiong Chen, Yue Ma, Shujia Liang, Bo Liu, Yichen Feng, Xinyi Bai, Yitong Li, Xinyang Han, Yuetai Li, Cara Li, Yiyou Sun, Sunan Xiang, Weichen Zhang, Zhuofeng Li, Bartłomiej Czech, Xiaoyan Fan, Huanhai Zhou, Uday Singh, Huta Banjade, Somnath Das, Kenneth Shum, Yunlin Peng, Kangkai Liang, Jionghao Wang, Kaouther Tlili, Liangchen Yan, Chenzhuo Xue, Yixian Chen, Hodjat Mariji, Yufeng Wang, Yuan He, Xiao Huang, Ke Lin, Ru Wang, Jinduo Zhang, Morteza Ahmadi, Lakhan Bainsla, Shizai Chu, Sergei Dyda, Paul Escapil-Inchauspé, Chao Han, Kangqiao Liu, Nisha Sheoran, Khuram Walayat, Chongyuan Xu, Saiyang Zhang, Chengqi Zhang, Zehong Zhao, Min Chen, Xiao Cui, Chan Li, Xinge Liu, Zheng Miao, Shang Wang, Fu Xu, Lida Xu, Zhongyi Yang, Allen Zang, Minhan Gao, Fubin Yan, Ruxuan Dong, Jingxu Xie, Liheng Lai, Anthony Qin, Yifan Wang, Ted Rothschild, Anwesha Mishra, Rudra Bharat, Muktahal Birring, Robert S. MacKay, Radha Poovendran, Péter Kránitz, Alan Yuille

**Published Date**: 2026-12-11

**Updated Date**: 2026-12-11

**PDF Url**: [2612.18501v1](https://arxiv.org/pdf/2612.18501v1)

**Abstract**: Can autonomous AI agents make verifiable advances on open problems in physics? Answering this question requires measuring scientific progress when the optimal solution is unknown. We introduce OpenPhysics-Bench, a benchmark of 50 research tasks across seven subdomains of physics, including 41 open research problems. Each task establishes a research reference from the literature or verified results and uses a programmatic verifier to measure further progress. The benchmark is validated through domain-expert review, adversarial verifier testing, and trajectory audits. Using OpenPhysics-Bench, we evaluate 20 model-harness configurations across 1,200 autonomous research runs, with a six-hour budget per task. AI agents advance beyond established research references on 30 of the 41 open problems. Agents are more successful at advancing existing results through rigorous proofs and certified computations than through new constructions or optimization. Beyond benchmark performance, these experiments yield 35 new scientific results identified through independent verification and literature comparison. Among them, agents establish optimal distances for seven quantum error-correcting code-table entries, rigorously prove the existence of periodic three-body orbits, and construct a configuration of five equal positive charges with more equilibrium points than conjectured by Maxwell.


### EO-DINO: Self-Distillation with No Labels for Earth Observation
**Authors**: Gajesh Ladhar, Shashank Vasisht, Bharati Khanijo, Prajwal S, Rohit Singh

**Published Date**: 2026-12-11

**Updated Date**: 2026-12-11

**PDF Url**: [2612.18500v1](https://arxiv.org/pdf/2612.18500v1)

**Abstract**: We introduce EO-DINO, an Earth observation foundation model that extends DINO-style self-distillation to optical and radar imagery through sensor-specific inputs and a shared encoder. The model combines a shared vision encoder with three lightweight sensor-specific input adapters. A wavelength-conditioned dynamic hypernetwork supports different optical band configurations when wavelengths are provided, such as Sentinel-2 and Landsat; dedicated RGB and convolutional SAR adapters process high-resolution RGB and dual-polarization radar imagery. Training follows a teacher-student framework using an exponential-moving-average teacher and augmented global and local views. Sketched Isotropic Gaussian Regularization (SIGReg) complements self-distillation by encouraging the learned image representations to follow an isotropic Gaussian distribution, while masked patch prediction preserves spatial information. Together, these objectives learn image-level and local representations without labels. Pretraining uses multispectral optical and dual-polarization SAR observations alongside sub-meter-resolution RGB imagery, without requiring paired acquisitions across sensors. Across 18 classification, segmentation, and change-detection tasks, EO-DINO achieves the best average rank among the evaluated models and leads on six tasks, supporting high-resolution RGB, multispectral, and radar inputs within one model.


## Generation
### Last-Iterate Central Limit Theorems for Stochastic Extragradient with Variable Stepsize Scaling in Bilinear Saddle-Point Optimization
**Authors**: Xiangjun Zhuang, Yuze Han, Jianxin Yin

**Published Date**: 2026-12-11

**Updated Date**: 2026-12-11

**PDF Url**: [2612.18494v1](https://arxiv.org/pdf/2612.18494v1)

**Abstract**: Minimax optimization provides a general framework for problems involving two groups of variables with opposing objectives. Even bilinear interaction between these variables can generate rotational dynamics. This can prevent standard stochastic algorithms from converging in the last-iterate sense. Stochastic extragradient with different stepsize scales for the exploration and update steps can address this issue and achieve last-iterate convergence. Existing results, however, mainly provide mean-squared error bounds and do not characterize the distribution of the last iterate.
  As a first step toward a distributional understanding of the last iterate, we focus on the most basic setting of unconstrained bilinear interaction. In the absence of constraints, this problem is more naturally formulated as a saddle-point problem than as a nested minimax problem. We establish last-iterate central limit theorems for stochastic extragradient with variable stepsize scaling and reveal the block-diagonal structure of the asymptotic covariance. To address the rotational dynamics, we introduce a complex-valued representation of the iterates and analyze the resulting covariance and pseudo-covariance. This representation distinguishes the scale and rotational effects and helps identify the form of the asymptotic covariance.


### Elements to Blocks: Extending RISC-V Vector Memory Operations for Efficient Indexed-Block Accesses
**Authors**: Bowen Wang, Diyou Shen, Chi Zhang, Angelo Garofalo, Luca Benini

**Published Date**: 2026-12-11

**Updated Date**: 2026-12-11

**PDF Url**: [2612.18491v1](https://arxiv.org/pdf/2612.18491v1)

**Abstract**: Indexed-block accesses, where each index identifies a contiguous sequence of elements in memory rather than a single element, arise in data-intensive workloads such as graph processing and LLM inference employing contextual sparsity and vector quantization. Efficient support for this access pattern requires block-granular indexed addressing with contiguous transfers across configurable block lengths. However, memory operations in vector ISAs, including Arm SVE, Intel AVX2, and RVV, are not tailored to this access pattern: existing element-wise indexed operations fail to exploit intra-block contiguity, repeated contiguous accesses incur per-block address-generation overhead, and indexed-segment operations impose restrictive segment sizes and register layouts.
  Leveraging RVV's extensibility, we propose indexed-block memory operations that transfer blocks of contiguous elements with configurable length between indexed memory locations and consecutive regions of a vector register group. To support the extension, we implement a block-aware vector load/store unit and compare indexed-block operations against optimized kernels that emulate the same access pattern using conventional RVV memory instructions. By sweeping block length, memory bandwidth and access latency, we identify the operating regimes in which indexed-block operations provide performance benefits and expose the microarchitectural factors that limit their gains. We integrate the extension into two open-source RVV processors spanning compact and scalable high-performance designs, and evaluate representative indexed-block workloads, achieving 1.22-8.32x speedup over optimized RVV baselines using conventional memory instructions. Implemented in TSMC 7 nm technology, the extension incurs 2.40% to 3.96% vector-unit area overhead without introducing a new critical timing path, while improving energy efficiency by 1.06-7.50x.


### AI for the Energy System - Review of a joint Workshop by IEA Wind Tasks 51 and 63
**Authors**: Giebel Gregor, Drax Caroline, M{ö}hrlen Corinna, Frank Helmut, Georges Kariniotakis, Browell Jethro, Bessa Ricardo Jorge, Lenaghan David, Yan Jie, Schicker Irene, Helist{ö} Niina, Holttinen Hannele

**Published Date**: 2026-12-11

**Updated Date**: 2026-12-11

**PDF Url**: [2612.18456v1](https://arxiv.org/pdf/2612.18456v1)

**Abstract**: This paper reports the findings of a workshop on AI in the Energy System held in April 2026 in Paris and organised jointly by IEA Wind Tasks 51 and 25/63. Electric grid systems aiming to operate with high penetrations of weatherdriven renewable generation and other weather-related components need interdisciplinary forecasting approaches to optimise system economics and reliability. Both Tasks are anchored in the IEA Wind Technology Collaboration Programme. Task 51 'Forecasting for the Weather Driven Energy System' maximises forecasting performance and value across a wider scope that includes PV, hydro, biomass, hydrogen, storage and collaboration with other IEA Technology Collaboration Programmes and IEC standardisation. Task 25/63 focuses on large-scale integration of variable renewables into power systems. The workshop addressed topics from AI weather prediction and AI-assisted downscaling to power-system management, privacy-preserving data sharing through federated learning, and opportunities for collaboration.


### Config2Weights: Generating LLM Initializations from Architecture Configurations
**Authors**: Bedionita Soro, Aoxuan Silvia Zhang, Bruno Andreis, Boris Knyazev, Song Chong, Sung Ju Hwang

**Published Date**: 2026-12-11

**Updated Date**: 2026-12-11

**PDF Url**: [2612.18451v1](https://arxiv.org/pdf/2612.18451v1)

**Abstract**: Training large language models (LLMs) from scratch remains prohibitively expensive, motivating growing interest in weight-space generative modeling as a route to direct parameter synthesis. Existing generative approaches, however, are largely confined to small vision models or model-specific, task-conditioned low-rank adapters, while heuristic model expansion methods rely on rigid, architecture-specific transformations. We propose Config2Weights, a generative initialization framework that learns from a collection of pretrained LLM weights to initialize new architectures conditioned on their architectural configuration, together with a task embedding when task information is available. Config2Weights comprises two complementary variants: a direct configuration-to-weight mapping, and a conditional latent flow that operates in the latent space of a pretrained conditional variational autoencoder over model weights. We evaluate Config2Weights on LoRA adapters and full-model weights in both in-distribution and out-of-distribution settings, including unseen architectures and configurations. On held-out Llama models, adapters generated by Config2Weights improve final HellaSwag accuracy over random initialization by up to 12.35 points. On full models, Config2Weights improves early pre-training over random initialization and remains competitive with existing weight-expansion methods. Against learned weight generators, it reaches 115.8--131.0 GPT-2 test perplexity versus 454.3--552.2 for LoGAH in our settings, generates functional policies for eight unseen robotic-policy architectures without fine-tuning, and exceeds Drag-and-Drop LLMs on held-out ARC-Challenge by more than 9 points with a single shared generator.


### ReachabilityBench: Diagnosing LLMs on Controlled Method-Reachability Tasks
**Authors**: Nolan Bizon, Romain Robbes, Thomas Degueule

**Published Date**: 2026-12-11

**Updated Date**: 2026-12-11

**PDF Url**: [2612.18450v1](https://arxiv.org/pdf/2612.18450v1)

**Abstract**: Large language models have been used for a variety of software engineering tasks. Existing benchmarks assess these models mostly based on the correctness of their answers.  However, such an assessment provides little information about why models produce correct or incorrect answers. In this paper, we present ReachabilityBench, a benchmark for investigating method reachability in Java programs. The benchmark consists of 1,232 Java classes and 46,656 method-reachability questions.  We construct the Java programs from call graphs produced by a configurable generation algorithm. The algorithm controls the structure of the programs, as well as the values used to evaluate conditions that govern method calls. We consider both the correctness of reachability answers and the validity of reported traces. Our results show that models achieve higher accuracy in answering reachability questions than in generating valid traces. We find that models struggle with more complex scenarios, involving conditionals, long distances, and larger context sizes.


### Fast Inference, Better Generalization: Region-Aware Supervision for World Action Models
**Authors**: Xiaoyang Liu, Xi Ye, Mengfei Xia, Jun Zhu

**Published Date**: 2026-12-11

**Updated Date**: 2026-12-11

**PDF Url**: [2612.18449v1](https://arxiv.org/pdf/2612.18449v1)

**Abstract**: Fast-WAM enables efficient robot control without generating future videos at inference, but exhibits weaker generalization than future-conditioned and joint-prediction variants on more challenging benchmarks such as LIBERO-Plus. We investigate a possible representation bottleneck through a controlled linear--quadratic--Gaussian (LQG) abstraction of Context learning. Within this bottleneck, action-relevant and nuisance information compete for capacity; emphasizing relevant future targets reduces action error. Inspired by this finding, we introduce RAS-WAM, which reweights region-normalized video velocity losses using task masks only during training. At a regional weight of $0.75$, RAS-WAM improves success rates on LIBERO-Plus and five-task RoboTwin by 8.42 and 4.40 percentage points, respectively, with unchanged model size and inference computation. Video diagnostics show that better control need not coincide with better future video fidelity.


## VLA
### Beyond Task Success in Language-Conditioned Robotics
**Authors**: Margareta A. Kulcsar, Ege Gursoy, Raffaella Bernardi, Alessandro Suglia, Stefania Bracci, Joao Cavalcanti Santos, Vincent Bonnet, Ludovic Righetti, Nicolas Mansard

**Published Date**: 2026-12-11

**Updated Date**: 2026-12-11

**PDF Url**: [2612.18169v1](https://arxiv.org/pdf/2612.18169v1)

**Abstract**: Natural language offers a way to connect human intentions with robot actions. Understanding this connection requires examining how instructions are represented and translated into behavior. We bring together two empirical studies that examine this process in learned policies and language-guided control. The first investigates language grounding after finetuning vision-language-action models (VLAs) on a pick-up task using simulated and real-robot demonstrations. Instruction words can become shortcuts to recorded motions, including when the attribute they describe is irrelevant to the required movement. The training prompts also shape whether language or vision supplies these motion cues. These findings motivate studying data biases, designing losses that encourage joint use of both modalities, and using targeted input interventions to assess grounding. The second study examines language-generated costs for a predictive robot controller. We compare pairs of costs generated for the same instruction that favor nearly the same motions in a shared set of examples. Replanning from the robot's current state appears to limit much of the resulting variation in motion. Selecting candidates by rank also produces more consistent task outcomes and better instruction adherence. Its effect on task completion depends on the availability of feasible motions, with gains when feasible motions are scarce and a possible trade-off between adherence and success in the confirmatory dense setting. The findings from these studies underscore the impact of language instructions on robot behavior alongside task performance.


### Visual State-Attention Stagnation for Detecting and Escaping VLA Failures
**Authors**: Hyeonbeom Choi, Daechul Ahn, Taewook Kang, Jonghyun Choi

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.16143v1](https://arxiv.org/pdf/2612.16143v1)

**Abstract**: Vision-Language-Action (VLA) models may enable general-purpose robotic manipulation, yet current state of the arts are often trapped in loops of ineffective actions, repeating similar actions from nearly unchanged observations until the execution budget runs out, leading to task failure. Existing approaches to detect or recover from failures typically rely on auxiliary models, labeled failure data, or repeated policy forward passes, limiting their practicality at deployment. In such loops, we instead look inside the policy and observe that its visual state and action-related visual attention jointly change little across decisions, a phenomenon we coin Visual State-Attention Stagnation (VSAS). Building on this, we propose a training-free failure detector that accumulates a per-decision VSAS score over time and raises a failure alarm when VSAS persists. To break these loops, we further propose AVS (Amplified Visual State), a training-free method that amplifies the small differences in the visual state, gated by the stagnation score, aiming to make the outcome of the policy's attempts stand out and shift its attention and, with it, its action. Experiments with four VLA policies show that our detector outperforms existing failure detectors, including training-based ones, and that AVS improves task success in in-distribution and out-of-distribution settings and on a real robot, rivaling training-based mitigation methods, both with a single forward pass per decision.


### Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models
**Authors**: Sohyun An, Jieyu Lin, Anxhelo Diko, Ziyun Li, Vikas Natesh, Gianmarco Ottavi, Ennio Salemi, Cho-Jui Hsieh, Yuchen Cui, Chiao Liu, Barbara De Salvo, Stefano Ambrogio

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.15996v1](https://arxiv.org/pdf/2612.15996v1)

**Abstract**: Vision-Language-Action (VLA) models benefit from complementary camera views that mitigate occlusions and limited visibility in robotic manipulation. However, conventional multi-view processing increases visual encoding costs and introduces numerous visual tokens into the large Vision-Language Model (VLM), substantially increasing computation during training and inference. We propose \textbf{Edge-Expert VLA (EE-VLA)}, an efficient and scalable framework that preserves the host VLA's original vision--language pathway while assigning lightweight visual experts to additional cameras. Each expert extracts a single compact token that directly conditions action generation, reducing visual encoding and action-side costs while bypassing the large VLM. These decoupled experts can operate in parallel with the host VLA's vision--language processing or be deployed near their respective cameras to further reduce central computational load. Across three manipulation benchmarks using GR00T N1.7 and $π_{0.5}$ models, EE-VLA achieves comparable or improved performance over conventional full multi-view processing. On RoboCasa-GR1-Tabletop-Tasks, five-camera EE-VLA achieves 66.3\% success rate with GR00T N1.7, compared with 66.1\% for conventional processing and 51.2\% for the single-camera baseline. With $π_{0.5}$, EE-VLA achieves 59.2\% versus 45.2\% for conventional processing. Scaling from one to five cameras increases inference FLOPs by only 25.0\% with EE-VLA, compared with 214.5\% conventionally, while also reducing training costs and inference latency. Further analyses reveal how complementary viewpoints improve robustness to camera disruptions and policy learning efficiency, and characterize the contribution of individual views to action prediction. Overall, EE-VLA provides a scalable approach to leveraging multi-view perception in VLA models with substantially reduced computational overhead.


### Showing Its Hand: Gradient Inversion Attacks Against Vision-Language-Action Models
**Authors**: Fei Wang

**Published Date**: 2026-12-09

**Updated Date**: 2026-12-09

**PDF Url**: [2612.15873v1](https://arxiv.org/pdf/2612.15873v1)

**Abstract**: Robots now learn their work from demonstrations recorded on factory floors, in hospitals and in homes, and federated fine-tuning promises that these recordings never leave the site: the vision-language-action (VLA) model travels, and only gradients come back. Whether those gradients keep the secret is an open question, because gradient inversion was developed on image classifiers, language models and small reinforcement-learning agents, and a VLA looks like a much harder target: it is large, pretrained and mostly frozen, and it buries its continuous actions under random noise that the client never shares. We present the first systematic study of gradient inversion against VLA policies and find that this protection is thinner than it looks. However large such a model is, its state and actions squeeze through a few small trained layers, and our action-pathway attack reads these layers one after another, solving for the client's secret randomness instead of guessing it. A demonstration then comes apart piece by piece: some parts fall to a single gradient, others stay locked until the attacker holds the right key, and noise that hides the robot's actions can still leave enough to tell which task it was performing.


### GeoAuto: Output-Level Geometry Supervision for Driving VLAs
**Authors**: Feng Qiao, Wei Liu, Mingdian Liu, Chongruo Wu, Chenxi Lin, Qirui Wu, Jinyun Zhou, Yikai Wang, Yifeng Xiong, Nathan Jacobs, Jian Huang, Xianming Liu, Hang Zhang

**Published Date**: 2026-12-09

**Updated Date**: 2026-12-09

**PDF Url**: [2612.15210v1](https://arxiv.org/pdf/2612.15210v1)

**Abstract**: Vision-Language-Action (VLA) models bring the world knowledge of vision-language models (VLMs) to end-to-end autonomous driving, but they are pre-trained on 2D image-text alignment and encode little metric 3D structure. Existing methods provide geometry to the VLM either at the input level, as LiDAR or estimated depth, or at the feature level, as the features of a frozen 3D foundation model. However, they share two drawbacks: the VLM receives geometry instead of learning it, and the external geometry source remains in the inference loop. GeoAuto instead supervises geometry at the output level: the VLM predicts a metric point map from its own visual tokens, and an occupancy expert predicts class-agnostic occupancy and its scene flow. The targets are built offline from LiDAR and 3D boxes, and all geometry heads are removed after training, so GeoAuto remains a camera-only VLA with the inputs and latency of its base model. In our ablation studies, output-level supervision improves planning at no inference cost, whereas input- and feature-level injection fail to improve planning despite adding 37-62% latency and nearly doubling memory usage. Moreover, output-level supervision is effective only when the target is class-agnostic and its gradients reach a fully trained vision encoder. GeoAuto achieves the best planning results among compared methods on nuScenes without ego status, the highest driving score on Bench2Drive, and the highest PDMS on NAVSIM.


### RoboEscape: A Physical Escape-Room Benchmark for Diagnosing Dual-System VLAs
**Authors**: Sungwoong Kim, Donghoon Kang, Jaemin Lee, Sangjun Park, Minhyeok Oh, Hoseok Lee, Jongmin Park, Taeheon Kim, Youngjae Yu

**Published Date**: 2026-12-09

**Updated Date**: 2026-12-09

**PDF Url**: [2612.14646v1](https://arxiv.org/pdf/2612.14646v1)

**Abstract**: A dual-system robot can fail because its planner chose the wrong subgoal or because its policy could not execute the right one, and end-to-end success does not tell the two apart. We present RoboEscape, a benchmark of chained escape-room puzzles in Isaac Sim in which a mobile manipulator must discover clues and prerequisites and then physically act on them. RoboEscape diagnoses failures in two ways: it replaces the planner (System 2) or the executor (System 1) with a privileged reference at the subgoal handoff, and it reports success along six difficulty axes rated by humans rather than derived from model success. With execution supplied by the reference, the best of eight VLM planners escape one scenario, but none solves more than one of five puzzles in another; learned VLA executors succeed on 43% to 73% of puzzle trials. RoboEscape Dojo (RED), the accompanying platform, drives the simulated and real FFW-SG2 through one LeRobot and ROS 2 interface.


## Agent
### HistoGym: Benchmarking Whole-Slide Navigation Agents Against Pathologists under an Observation Budget
**Authors**: Zhi-Bo Liu, Yuchen Zhang, Jia Shen, Jizhao Wang, Qidong Liu, Chen Li

**Published Date**: 2026-12-11

**Updated Date**: 2026-12-11

**PDF Url**: [2612.18471v1](https://arxiv.org/pdf/2612.18471v1)

**Abstract**: Pathologists find a lesion by viewing a small part of a slide at changing magnifications, whereas most models read every high-magnification tile. Navigation models are proliferating, but they were tested on different data and tasks and cannot be compared with one another or with pathologists. We formulate whole-slide navigation as a sequential decision problem on the image pyramid: an agent pans and zooms from a starting window to a tumour tile at twenty-fold magnification, and its cost is the number of tiles it views. We present HistoGym, an open benchmark with verified-solvable episodes at nine starting-window sizes and three lesion sizes on public breast-cancer lymph-node slides. It compares six families of methods with the recorded viewing of nineteen pathologists on the same slides. The results reveal a divide. Methods that score candidate regions with a tile-level tumour classifier find more lesions the more they view, reaching 87% near the budget at which pathologists bring the lesion into view in 77% of readings. Agents trained by reinforcement or imitation learning, or driven by vision-language models, find at most 24% of lesions from the whole slide, and all fall below 50% once the starting window reaches 8 mm. One low-magnification view shows whether tumour lies below it but not which way to move; direction comes from comparing candidates, which these agents do not learn. As this explanation predicts, scoring every tile at a magnification where small lesions are visible raises classifier-guided search from 34% to 87%. HistoGym is available on GitHub (https://github.com/zhibo-liu/histogym).


### An Epistemic First-Order Modal Logic for Actual Causality
**Authors**: Daxin Liu, Shakil M. Khan, Vaishak Belle, Yves Lespérance

**Published Date**: 2026-12-11

**Updated Date**: 2026-12-11

**PDF Url**: [2612.18425v1](https://arxiv.org/pdf/2612.18425v1)

**Abstract**: We introduce an epistemic first-order modal logic for reasoning about actual causality. Unlike previous attempts that involved second-order logical constructions in the language, our approach builds on the first-order modal logic ES. This allows for a significantly simpler account of knowledge and causality in dynamic contexts. We build on the definitions of actual causality from previous work while demonstrating that regression operators can be defined for our causal modality. Significantly, we show that reasoning about causal and epistemic modalities reduces to first-order reasoning without the need for second-order axioms and complex arguments based on Craig's Interpolation Lemma. Our formalism enables AI agents to epistemically reason about narratives, hypotheticals, and causation, crucial for anticipating and preventing harmful outcomes in responsible AI systems.


### Illusion of Progress: How a Single Bit of Feedback Can Overfit a Fixed Benchmark
**Authors**: Mateusz Gniewkowski, Tomasz Walkowiak, Paweł Walkowiak, Marek Klonowski

**Published Date**: 2026-12-11

**Updated Date**: 2026-12-11

**PDF Url**: [2612.18423v1](https://arxiv.org/pdf/2612.18423v1)

**Abstract**: A benchmark that repeatedly guides model choices serves as a validation set. We track the gap between benchmark and independent test accuracy in searches with random changes or classifier code written by Qwen3.8-27B. In a Transformer task with random labels, benchmark accuracy rises from 48.93% to 57.13% in eight rounds with one bit of feedback per round (whether the candidate beats the current model). Independent test accuracy stays near chance. On BANKING77, the gap grows even when candidates are chosen before scoring. Showing the Qwen agent public test scores alongside validation scores widens the gap between public and private test accuracy by 2.60 to 8.51 percentage points on four of five tasks. On a fixed 12-example BANKING77 batch, the Ladder rule reduces score inflation and accepts fewer changes, with little change in independent test accuracy. Compared with reusing the first batch, drawing fresh synthetic validation batches each round reduces the accuracy gap between that batch and a separate test set from the same generator. This holds on five text and two tabular tasks with random changes and on five text tasks with the agent. Fresh batches improve real test accuracy on three of seven tasks with random changes. With the agent, all five confidence intervals for this change include zero. When we can draw independent labeled examples from the target distribution, we can use successive batches for validation and draw the final test set after choosing the model.


### How Much Delegation State Must Language Model Agents Carry Across CLI and MCP Calls?
**Authors**: Haifeng Sun, Guojun Li

**Published Date**: 2026-12-11

**Updated Date**: 2026-12-11

**PDF Url**: [2612.18401v1](https://arxiv.org/pdf/2612.18401v1)

**Abstract**: Tasks for large language model agents now range from single tool calls to workflows that combine local tools with remote services. A command-line interface (CLI) lets an agent work with local files, run shell commands, and use Git. The Model Context Protocol (MCP) can connect the same agent to email, calendars, and cloud storage. These interfaces rely on different access checks. The operating system controls local file access. A remote MCP server using HTTP authorization checks the client's access token. Both checks can succeed even when sending a file twice exceeds the user's grant. We ask what an agent must remember when control passes between these tools and returns. Our monitor applies each executor's permissions during its call. It carries forward the quota already spent and the labels on private or untrusted inputs. For policies with independent recipient quotas, we derive the minimum number of states a handoff must distinguish when neither executor can consult earlier records. In a four-recipient example, the minimum rises from 5 states with no steps after return to 41 with one step and 626 with four. Independent checks confirm the predicted partitions in 728 uniform-quota and 7,680 restricted-return configurations. We also replay two models' recorded tool calls for 97 AgentDojo tasks. Under one fixed tool placement, permanently retaining each executor's restrictions blocks both schedules on 28 tasks. Limiting those restrictions to each call preserves both schedules on all 28.


### QiMeng-KernelAgent: Closing the Feedback-Action Loop for High-Performance Kernel Generation
**Authors**: Wenyi Li, Shaohui Peng, Jiangwei Liu, Rulan Ai, Yuanbo Wen, Pucheng Dang, Qi Guo, Yunji Chen, Ling Li

**Published Date**: 2026-12-11

**Updated Date**: 2026-12-11

**PDF Url**: [2612.18369v1](https://arxiv.org/pdf/2612.18369v1)

**Abstract**: High-performance GPU kernels are critical to modern AI systems, yet their development traditionally requires substantial hardware expertise. Recent large language model (LLM) agents can generate, validate, and optimize kernels using runtime and profiling feedback, but performance optimization remains token-intensive and often falls far short of expert practice. We find that the central bottleneck is a broken feedback-action loop: hardware profiles expose execution symptoms but do not provide a reliable causal mapping to bottlenecks or actionable program revisions. Consequently, existing agents largely perform black-box trial-and-error over an enormous, coupled CUDA optimization space, leading to redundant iterations and high token consumption. We propose QiMeng-KernelAgent, a dual-layer closed-loop framework that aligns performance feedback with targeted optimization actions. Its upper layer introduces PlanDSL, a domain-specific language that explicitly represents parallel decomposition, dataflow, and pipeline structure in a unified hardware-execution space. A Formal Performance Analyzer deterministically models data movement, computation, resource utilization, and pipeline overlap, enabling agents to diagnose structural bottlenecks and iteratively refine execution plans. Its lower layer freezes the optimized PlanDSL program and reliably lowers it into efficient CUDA implementations while preserving freedom for hardware-specific realization. Across kernels from FlashInferBench and KernelBench on NVIDIA A800 and H100 GPUs, QiMeng-KernelAgent achieves geometric-mean speedups of up to 5.24x over expert libraries and outperforms the strongest kernel agents by up to 2.64x. On a DSA kernel optimization task, QiMeng-KernelAgent reduces token consumption by 87.9% while delivering 1.62x the speedup of the strongest baseline.


### Constrained Online Feature Refreshing for Distributed Inference with Stale Inputs
**Authors**: Min-Su Kim, Seong-Ho Park, Hyun-Suk Lee

**Published Date**: 2026-12-11

**Updated Date**: 2026-12-11

**PDF Url**: [2612.18345v1](https://arxiv.org/pdf/2612.18345v1)

**Abstract**: Refreshing every feature before each prediction is costly when features are distributed across sensors, edge devices, agents, or remote feature stores. We study which stale features an inference node should refresh online under a communication budget when predicting from a cached vector. Freshness-based scheduling focuses on information age, while active feature acquisition typically treats features as one-shot missing variables. Local sensitivity and stale-gap growth bounds define an ideal stale-risk reduction reward. Since this reward is generally unknown before scheduling, our Lagrangian primal-dual algorithm uses bounded plug-in estimates of the corresponding scores. A priced trajectory-conditioned average-budget benchmark evaluates alternative actions on the scheduler-induced staleness trajectory. We bound the ideal reward gap by an online primal-dual optimization term plus a plug-in reward-error term uniform over feasible actions, without assuming any particular hand-crafted freshness or feature-importance surrogate is correct. In the linear random-walk case, the oracle score reduces to an AoI-like prediction-aware freshness score. Synthetic experiments validate the separation and budget regulation. On the CHL water-quality dataset, the proposed scheduler achieves 33.1\% lower normalized stale-input prediction discrepancy than LinUCB under the same communication budget.


