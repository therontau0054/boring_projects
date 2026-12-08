# Abstracts of Papers

## World Model
### StereoViT: Stereo Vision Transformer for Robust Robot Manipulation
**Authors**: Dingxi Zhang, Alexey Gavryushin, Bernt Schiele, Marc Pollefeys, Haofei Xu

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.07985v1](https://arxiv.org/pdf/2612.07985v1)

**Abstract**: Stereo cameras give robots metric geometry from passive, cheap sensors, and stereo input has been shown to improve manipulation policies over monocular RGB. Yet unlike monocular vision, stereo lacks a widely adopted feature backbone for robot learning: leading stereo models rely on cost volumes, feature warping, and iterative refinement, so their geometry emerges over many refinement steps, leaving intermediate features less suited for direct reuse. Inspired by recent evidence that these inductive biases are not strictly necessary for accuracy, we present StereoViT, a streamlined stereo vision transformer that provides both accurate disparity and transferable stereo features for robotic manipulation. StereoViT first uses a depth-pretrained ViT to encode each view, and then a transformer decoder to relate the stereo pair with attention, predicting disparity in a single feed-forward pass. With one checkpoint, StereoViT ranks first on KITTI 2012 and 2015 (all metrics), ETH3D (BP-0.5), Middlebury (BP-4), and Spring (all metrics) and is 1.5-4.8% faster than most competing methods. Its depth yields the highest grasp success among stereo methods, while its frozen stereo features match the strongest diffusion policy baselines in clean scenes and achieve much higher success rates under domain randomization on the RoboTwin 2.0 benchmark. Real-world experiments further confirm these gains in unseen scenes. Project Page: https://kristen-z.github.io/projects/stereovit


### Predicting Final Model Behavior with Function Coordinates is Feasible
**Authors**: George Stoica, Yashas Samaga, Ali Farhadi, Ranjay Krishna, Judy Hoffman

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.07984v1](https://arxiv.org/pdf/2612.07984v1)

**Abstract**: Forecasting a model's final performance from partial training trajectories can reduce the cost of large-scale pretraining. Existing approaches typically predict aggregate metrics such as accuracy or loss, but these metrics provide an incomplete picture of how a model will behave on individual examples. We introduce the problem of function-space endpoint forecasting: estimating a model's final predictive behavior from its partial training trajectory. We represent models through function coordinates, the predicted class distributions over a fixed evaluation set, and use a simple non-parametric estimator from analog forecasting that transfers changes in function space from similar completed runs to forecast the endpoint of an unseen run. We study 1,061 CLIP vision-encoder pretraining runs comprising over 15,500 checkpoints across 13 Vision Transformer configurations and three pretraining datasets. We find that observing as little as 20% of a new run enables strong estimates of its final predictions, both for runs sharing an architecture with previously completed models and for larger architectures forecast from smaller ones. In the matched-architecture setting, the estimator achieves approximately 0.5-0.7 nats of KL divergence from the final distributions, compared with 1.8-2.1 nats for the latest observed checkpoint. These estimates also predict aggregate and per-class accuracy competitively with direct learning-curve extrapolation, while supporting finer-grained predictions of individual class decisions and confusion matrices. Our results establish that a model's final predictive behavior can be forecast early in training, extending performance forecasting from aggregate metrics to individual examples. https://github.com/gstoica27/PredictingModelBehavior.


### AOPSI: Assisted On-Policy Self-Improvement for World Action Models
**Authors**: Jaden Park, Yiqun Mei, Yong Jae Lee, Shraman Pramanick

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.07980v1](https://arxiv.org/pdf/2612.07980v1)

**Abstract**: Robot learning relies heavily on expert demonstrations, which are costly to collect and often limited in diversity. Consequently, World Action Models (WAMs) trained on these demonstrations suffer from action-exposure bias: during closed-loop execution, deviations of predicted actions from expert actions shift the visited state distribution away from the training data, degrading subsequent predictions and compounding into task failure. To expose the policy to frequent state shifts and diverse failure modes during training, we construct a composite-task dataset in the RoboCasa simulation framework with denser object layouts and richer contact dynamics; however, these composite tasks lack expert trajectories. To enable training on this unannotated dataset, we propose Assisted On-Policy Self-Improvement (AOPSI), an iterative pipeline that collects successful rollouts without querying a human expert or a teacher model. In each round, we roll out the latest policy on the composite training tasks. For failed attempts, we use a predicate-language scene graph (SG) which encodes spatial relations and object states to diagnose the semantic failure and trigger an assistive action, after which the policy reattempts the task. Successful rollouts are appended to the training pool, increasing the diversity and exposing the model to states and physical interactions induced by its own execution. Under the same training budget as continued training on RoboCasa data, AOPSI improves success by 3.2 points on RoboCasa and 15.6 points on the first composite task, more than doubles full-composition success, and raises future-prediction PSNR by up to 3.56\,dB. We will release all code, data, and model checkpoints.


### Re-Aim: Correcting Trajectory Drift in Frozen Video World Models
**Authors**: Alican Karaomer, Yordanka Velikova, Liming Kuang, Luca Collorone, Sarah Parisot, Mert Kiray, Weihang Li, HyunJun Jung, Benjamin Busam

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.07976v1](https://arxiv.org/pdf/2612.07976v1)

**Abstract**: Camera-controlled video world models enable long-horizon scene exploration, yet their realized camera trajectories can drift substantially from the commanded ones. Standard trajectory alignment can obscure this drift, masking 75 to 95 percent of the position error across six released models. We introduce Re-Aim, a training-free, plug-and-play closed-loop controller that corrects camera drift in frozen world models. After each generated chunk, Re-Aim estimates the realized camera pose from generated frames and re-aims subsequent commands towards the planned trajectory. An online motion-response gain further compensates for generators that move farther than commanded. Evaluated with an independent pose estimator and recorded reference views, Re-Aim reduces position error across all eight tested models, by factors of 3 to 18 on five of them, while generally improving viewpoint agreement. These results establish closed-loop camera feedback as an effective and broadly applicable approach to improving controllability in video world models.


### What Dating Apps Show About Us: A Sociotechnical Measurement Study of Security and Privacy Weaknesses in Android Dating Applications
**Authors**: Ayush Daga, Laraib Asif, Sanchari Das

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.07974v1](https://arxiv.org/pdf/2612.07974v1)

**Abstract**: Dating applications process highly sensitive personal data, including location, relationship intent, sexual orientation, and intimate communications, whose exposure can lead to documented real-world harms such as stalking, coercion, outing, and reputational damage. We present a measurement study of 127 Android dating applications, each with at least one million downloads, using an automated MobSF-based static analysis pipeline. We examine four dimensions of risk: permission declarations, manifest-level misconfigurations, cryptographic weaknesses, and third-party tracker integration. Across the corpus, we identified 964 permission declarations spanning three protection-level categories, of which 915 were classified as dangerous-level under our Android-based classification, with a mean of 7.20 and a median of 7 dangerous-level permissions per application. We also identified 708 exported-activity instances, 7 applications permitting cleartext traffic, and 12 applications using CBC encryption with PKCS padding. Applications contained an average of 2.06 trackers, with a median of zero, and most contained no MobSF-detected third-party tracker SDK. Applications with higher tracker counts declared fewer, not more, dangerous-level permissions ($ρ= -0.281$, $p = 0.001$, $n = 127$), a result inconsistent with a simple shared-SDK-integration explanation. We report findings from prior general-app tracking and dating-app studies, while noting that differences in samples, years, and analysis pipelines preclude direct statistical comparison. Overall, our findings characterize recurring security and privacy weaknesses in applications that process uniquely sensitive personal data and highlight opportunities for improved developer practices, platform review, and future user-centered research.


### A Simple World Action Model
**Authors**: Haodong Li, Shaoteng Liu, Wei Huang, Tianyu Wang, Chongjian Ge, Shuai Yang, Chenzhi Liu, Zanyi Wang, Xi Chen, Xiaojuan Qi, Yukang Chen, Zhe Lin, Manmohan Chandraker

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.07966v1](https://arxiv.org/pdf/2612.07966v1)

**Abstract**: World action models (WAMs) use visual world modeling to guide action prediction from current observations. In the setting of next-action-chunk prediction on tasks seen during training, existing WAMs often use downstream visual fine-tuning, future imagination, and iterative action denoising to turn pretrained vision models into robot policies. But are these mechanisms necessary? We show that good pretrained visual features suffice. We introduce FAR (feature-to-action regression), a simple and fast WAM recipe that regresses actions directly from frozen visual features using only an $L_1$ loss. It generates action chunks in one forward pass without future imagination and keeps the vision backbones fixed during training. We implement FAR with seven pretrained visual encoders and evaluate it on LIBERO, RoboTwin 2.0, and real-world conveyor grasping tasks. Our best configurations achieve 98.50% success on LIBERO and 93.00% on RoboTwin 2.0, comparable to leading WAMs. On real-world conveyor grasping tasks, FAR achieves 60% success at 6.0 cm/s, compared with 0% for FastWAM and $π_{0.5}$. Thanks to FAR's algorithmic simplicity and hardware acceleration, our fastest configurations achieve median H100 latencies of 5.70 ms on LIBERO and 5.72 ms on RoboTwin 2.0 (I/O excluded). To our knowledge, in this setting, FAR is one of the simplest and fastest (when hardware accelerated) WAM recipes to date, with highly competitive performance. Project page: https://haodong2000.github.io/FAR/


## Generation
### Manifold-Weighted Neural Networks
**Authors**: Junyu Ren, Lek-Heng Lim

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.07950v1](https://arxiv.org/pdf/2612.07950v1)

**Abstract**: We establish universal approximation for neural networks whose weight matrices take values in matrix manifolds. The nonlinear matrix manifolds considered here arise as orbits of classical Lie group actions and are embedded in an ambient space of matrices. We present a catalog of such manifolds, one that includes many well-known manifolds in geometry and physics, and that is complete in a qualified sense, namely, if one desires closed-form expressions for Riemannian optimization. Our manifolds are embedded as smooth submanifolds of $\mathbb{R}^{d \times k}$, and equipped with a Lie group action that leads to closed-form expressions in terms of standard matrix functions and matrix decompositions. We emphasize that only such matrix submanifolds, but not matrix quotient manifolds, may serve as weight space for a neural network. Our centerpiece is a universal approximation theorem: For any manifold $\mathcal{M}$ in our catalog, real-valued $\mathcal{M}$-weighted ReLU networks with residual connections are $L^p(K)$-universal for every compact $K$ and every $p\in [1,\infty)$. To prove this, we introduce two sufficient conditions corresponding to distinct approximation constructions; universality follows from verifying one or the other for each $\mathcal{M}$ in our catalog. We also show that residual connections are generally indispensable for universality, i.e., manifold-weighted ResNets are generally universal, but manifold-weighted MLPs are generally not.


### PANAME: An Open-Source Library for Evaluating the Privacy of AI Models
**Authors**: Raphaël Couronné, Nicolas Berkouk, Benoît Marion, Javier Rojas Balderrama, Aurélien Bellet, Antoine Boutet, Patrick Bordes, Tudor Cebere, Nicolas Charbonnier, Mathieu Dagréou, Thomas Darricau, Gohar Dashyan, Romain Darous, Gaspard Defréville, Cédric Eichler, Micha Gorelick, Corentin Larroche, Lucas Magnana, Hugo Mania, Mohamed Maouche, Hanene Brachemi Meftah, César Pichon, Tom Seimandi, Lucas Serrano

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.07943v1](https://arxiv.org/pdf/2612.07943v1)

**Abstract**: We introduce PANAME (Privacy AuditiNg of AI ModEls), an open-source Python library to evaluate the privacy of AI models. PANAME provides a unified and modular framework based on model wrappers, supporting models accessed locally or remotely through APIs, across different frameworks and tasks. Currently, it implements extraction methods such as membership inference and data reconstruction, covering a wide range of threat models and adversarial capabilities. The library also provides a standardized audit workflow: model integration, dataset specification, attack execution, risk measurement, and report generation. By promoting reusable implementations and reproducible evaluations, PANAME aims to support both research on privacy attacks and the practical assessment of AI models by organizations, including in the context of compliance with data protection regulations. We also seek to foster an active community of contributors to expand the library with new extraction methods and ensure that it remains up to date.


### Denoising Predictive Coding: End-to-End Generative World Models
**Authors**: Dongwon Kim, Yeho Gwon, Gawon Seo, Ying Wang, Gaoyue Zhou, Jeany Son, Suha Kwak

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.07941v1](https://arxiv.org/pdf/2612.07941v1)

**Abstract**: World models predict how an environment evolves from past observations and actions, a basis for policy learning and planning. Real-world observations are partial and bury high-level structure in perceptual detail, calling for a stochastic world model whose representation is learned end to end with the dynamics. However, existing stochastic world models predict in pixels or in reconstruction-oriented VAE features fixed before the dynamics are learned. To address this, we propose Denoising Predictive Coding (DPC), which turns a video generative model into a Joint-Embedding Predictive Architecture (JEPA): its high-level representation is learned end to end by predictive coding with the denoising loss itself, the error in denoising future latents from past ones. On real-world driving and navigation, DPC improves over a frozen representation and deterministic prediction. DPC-WAM, our World-Action Model trained from scratch on 4,500 hours of robot data, is comparable to recent vision-language-action and world-action models with far fewer parameters.


### BioGait: Biomechanically Informed Spatiotemporal Representation for Parkinsonian Gait Assessment
**Authors**: Jinrui Fang, Mingke Tian, Zijie Liu, Zihao Zhu, Zhiwen Fan, Ying Ding, Song Wang, Gengwei Zhang, Tianlong Chen

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.07929v1](https://arxiv.org/pdf/2612.07929v1)

**Abstract**: Automated Parkinsonian gait scoring must accommodate differences in patient populations and recording conditions to support assessment across institutions. Pretrained motion encoders provide reusable representations, while biomechanical measurements explicitly describe gait properties relevant to severity assessment. We propose BioGait, which uses these measurements to guide the adaptation of pretrained motion features for Unified Parkinson's Disease Rating Scale (UPDRS) gait-score prediction. BioGait extracts 13 time-varying measurements of pelvis, foot, arm, and postural motion from reconstructed body sequences. These measurements generate feature-wise scales and offsets for residual adaptation, with alignment matched to each encoder's output. Encoder parameters remain fixed while the adaptation modules and classifier are trained. We evaluate BioGait retrospectively across four independently collected institutional cohorts and seven encoders under within-cohort, single-source transfer, and leave-one-cohort-out protocols. Averaged across encoders and protocols, BioGait improves three- and four-class macro-F1 by 8.02 and 6.51 percentage points over matched baselines. The largest gains occur in single-source transfer, where all seven encoders improve and the mean gains reach 14.28 and 11.62 points, respectively. An adapter-only control with POTR further supports the contribution of gait conditioning beyond residual adaptation alone. These findings support explicit biomechanical measurements as conditioning inputs for transferring pretrained motion representations to clinical gait scoring.


### UnderPar: A Budget-Capped LLM Agent Harness for Lean Proof Optimization
**Authors**: Xinyu Guo, Zelin Zhao, Cassie S. Mitchell, Yongxin Chen

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.07926v1](https://arxiv.org/pdf/2612.07926v1)

**Abstract**: We present UnderPar, our entry to the closed-source track of the Lean Refactor Arena. It shortens Lean 4 proofs and reduces their elaboration cost while preserving their statements, under a model budget of USD 3 per problem at OpenRouter list prices. Three agents using Claude Opus 5.5 propose patches. A patch must compile on every listed toolchain and improve the local score. The harness rests on three ideas. First, the delta conversation: within a cached conversation, later turns append only new information. Across two successive runs on the same 47 problems, the run with delta conversations used 24% more input tokens per call at about 10% lower mean input cost. Uncached input billed at the standard rate fell from 5,793 to 175 tokens per call. Second, a rule-based search that calls no model: eight families of text edits, each kept only if Lean accepts it and the score rises, lift the mean score of 47 problems from 33.2 to 39.8 before the first model call. Third, we use category-specialized agents across six corpora (Strata, PhysLib, CSLib, ArkLib, LeanPool and PutnamBench). On 18 benchmark problems, four recipe variants differed by at most 1.7 points in overall mean score and by up to 10.8 points in the three-problem category means. Our final submission includes 47 proofs from the reported run and 13 from earlier runs. Each was generated from its original benchmark proof under a USD 3 model budget. Together they achieved a combined leaderboard score of 84.71% (length reduction 74.04%, heartbeat reduction 80.08%, zero-shot 100%). Code: https://github.com/Xinyu-XC/underpar.


### Formatting Instructions For Workshop on Neural Network Artifacts as a New Data Modality
**Authors**: Amartya Hatua

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.07921v1](https://arxiv.org/pdf/2612.07921v1)

**Abstract**: Recent work suggests that some language-model representations are especially accessible for verbal report, raising the possibility that models could be trained to faithfully describe their own internal states. We test whether such verbalization reflects genuine internal access or merely reconstruction from correlated input cues. Across GPT-2 (124M), Qwen2-0.5B-Instruct, and Llama-3.1-8B-Instruct, we causally edit concept directions at intermediate layers and train lightweight LoRA adapters to report the edited concept. Under standard correlated training, all three models achieve near-perfect reporting accuracy and generalize across unseen layers, positions, and intervention strengths. However, this apparent success collapses under a \emph{decorrelation} test in which prompt content conflicts with the edited direction: direction-following accuracy falls to 0\%, input-following reaches 100\%, and the direction-following index is $-1.0$ for all three models. Ablation experiments further show that removing the edited direction does not affect reporting accuracy, indicating that the learned verbalization channel is non-causal. Llama-3.1-8B additionally collapses held-out concepts onto nearby trained concepts, suggesting generalization through representational similarity rather than semantic content. In contrast, a safety-oriented prompt-injection experiment with semantically varied training examples produces direction-following behavior on held-out phrasings, with particularly strong causal evidence in Llama-3.1-8B. These results show that high verbalization accuracy alone is insufficient evidence of introspection. We argue that \emph{decorrelated interventions and causal ablations are necessary tests for faithful internal-state verbalization}.


## VLA
### LiteVA: A Compact Task-Conditioned Vision-Action Policy for Real-Time Industrial Manipulation
**Authors**: Bo Zhan, Junhao Tan, Rouru Ruan, Heshuai Li, Dongxu Zhou, Liang Zhang, Zhijun Yang, Wenhai Hu, Weihao Yu

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.07734v1](https://arxiv.org/pdf/2612.07734v1)

**Abstract**: Generalist vision-language-action (VLA) models scale to billions of parameters to support open-ended language grounding and cross-task transfer. In industrial workcells, however, an upstream scheduler already specifies the task, so this grounding is redundant and the controller only needs to map visual and proprioceptive observations to actions. We present LiteVA, a 9.54M-parameter task-conditioned vision-action policy that replaces free-form language with a canonical task ID and spends its capacity on perception and control. It couples a pretrained ConvNeXt V2 Atto encoder with prefix mixture-of-transformers fusion, flow-matching action chunks, and a learned proprioceptive source prior. On a frozen 500-case RoboTwin 2.0 suite, LiteVA reaches 78.5% success, 48.2 percentage points above SmolVLA's 30.3%, with 47$\times$ fewer parameters. The advantage carries over to a physical workcell: on four real-world manipulation tasks, LiteVA succeeds in 67 of 100 trials, against 50 for SmolVLA. The policy also fits an embedded budget: on a Jetson AGX Orin, a TensorRT build of the simulated-task checkpoint generates a 50-action chunk in 14.2 ms end to end, 8$\times$ faster than SmolVLA's 113.9 ms and within the 33.3 ms period of a 30 Hz controller. These results position compact, task-conditioned policies as a practical route to industrial manipulation.


### From Expert Paths to Task Failure: Visual Backdoors in MoE Robot Policies
**Authors**: Linghan Chen, Yudong Gao, SiYuan Ma, Wenhan Wu, Yutian Zhang, Shangxuan Zhang, Qi Li, Quan Shi, Zhuoyun Li, Xiaolong Liu, Xutao Mao, Honglong Chen, Jingwen Ye

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.07000v1](https://arxiv.org/pdf/2612.07000v1)

**Abstract**: Mixture-of-experts (MoE) vision-language-action (VLA) policies use input-dependent expert routing to generate robot actions. However, high task success on clean inputs alone does not guarantee the integrity of expert routing and computation when visual triggers are present. We therefore investigate whether MoE expert routing can be exploited to implant a visual backdoor that induces closed-loop task failure while preserving clean-task competence. We propose RouteTrap, a routing-aware visual backdoor framework with two complementary designs. First, to induce task failure under the visual trigger, we combine trigger-conditioned activation of designated experts with task-disrupting action supervision on the complete policy, jointly shaping expert participation and the resulting actions. Second, to preserve clean behavior during adaptation, we combine local gate-distribution matching with end-to-end flow-velocity distillation from a frozen parent policy, constraining both routing behavior and the action generator's predictions on clean inputs. Evaluated on HiMoE-VLA across 40 tasks in four LIBERO suites, suite-specific RouteTrap adaptations achieve 92.5--98.8\% clean-task success, compared with only 0--0.2\% under the trigger. Unmodified parent policies remain competent under the identical visual pattern, indicating that the pattern alone does not explain the observed failures. Comparisons with two backdoor baselines on LIBERO-10 further demonstrate a better balance between clean competence and attack effectiveness. Finally, interventions on the same final policies recover task completion under the retained trigger, supporting the role of expert routing and parameters in the induced closed-loop robot task failures.


### GRACE-VLA: Geometry-Guided Rapid and Adaptive Contact-Aware Execution for Flow-Matching Vision-Language-Action Models
**Authors**: Zhuolun Zhong, Yaolin Wang, Fengyuan Zuo, Minquan Zhang, Runchen Lin, Qixiang Jiang, Hao Li

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.06802v1](https://arxiv.org/pdf/2612.06802v1)

**Abstract**: Flow-matching Vision-Language-Action (VLA) models largely address 3D grounding, fast denoising, and execution cadence in isolation: external 3D modules add latency and complicate short post-training, while few-step denoising hits a Vision-Language Model (VLM) prefill bottleneck under fixed horizons. We propose GRACE-VLA, a unified geometric guidance framework in which a single observation-only 20-step forward-kinematics anchor--learned in 3,000 frozen-VLM steps without depth encoders or flow distillation--jointly guides high-precision contact manipulation, few-step flow generation, and adaptive execution. Injected via a zero-initialized additive residual, this 3D anchor sharpens contact precision and guides few-step denoising from the first Euler step; at inference, a lightweight CPU HorizonRouterMLP reuses the same anchor with the step-1 Euler draft to shorten horizons near contact and lengthen them in free space. Across SmolVLA and $π_{0.5}$, GRACE-VLA ranks first in overall success among five baselines on $π_{0.5}$ RoboMimic with negligible head overhead and improves four-seed Square success by +5.25 pp. On ToolHang's 1.25 mm per-side clearance, zero-shot LIBERO-calibrated HorizonRouterMLP sustains +13.50 pp over fixed $h=10$ across four SmolVLA seeds while cutting VLM calls by over a third, and on default-seed Clean LIBERO $π_{0.5}$ reaches 5.52x speedup and 211.1 Hz amortized throughput at 98.25% success rate (100% on LIBERO-Long) on a single RTX 4090.


### When Action History Overrides Vision: Understanding and Mitigating Late-Layer Copying in Multimodal Game Agents
**Authors**: Zhecheng Hu, Yuanyi Xu, Siyu Li, Zhixu Li, Wei Wang

**Published Date**: 2026-12-03

**Updated Date**: 2026-12-03

**PDF Url**: [2612.05412v1](https://arxiv.org/pdf/2612.05412v1)

**Abstract**: Vision-language-action (VLA) agents in 3D games condition each step on recent video frames and their own past actions to sustain motion across occlusions. When the scene changes abruptly, however, those past actions can override current vision: in Minecraft, an agent can note that a target vanished and still emit repeated attack commands. Studying three open VLA backbones from 2B to 9B parameters, we find that late hidden states still linearly encode visual target direction, yet a small set of late Softmax attention heads drives stale-action repetition. On identical camera-turn clips in fine-tuned OpenHA-7B, swapping those heads' outputs from a conflicting history induced 19 of 20 wrong-way turns, while the reverse swap restored all 20 turns. To suppress stale copying without freezing other action channels, we train LoRA adapters on paired histories with counterfactual loss masked to the changing channel. Under matched budgets, transition accuracy improves across all three backbones, and OpenHA-7B solves 21 of 27 closed-loop Minecraft worlds versus 12 for authentic-history training. In ViZDoom, a Minecraft-trained GameScaling-2B adapter cuts empty-air firing from 51.1% to 4.6% without Doom fine-tuning.


### Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies
**Authors**: Jianheng Hu, Yunpeng Zhang, Dongfang Xu, Dalong Du, Shuai Shen, Yang Li

**Published Date**: 2026-12-03

**Updated Date**: 2026-12-03

**PDF Url**: [2612.05317v1](https://arxiv.org/pdf/2612.05317v1)

**Abstract**: Vision-Language-Action (VLA) policies usually execute whatever a single decode proposes, so one out-of-phase action chunk can sink a long-horizon episode. Test-time selection over sampled candidate chunks offers a promising way to address this issue. However, most existing selectors compress every judgment into a single scalar score, making it difficult to determine whether a candidate should be delayed, skipped, or resampled. Moreover, judgments are discarded after use, so the same mistake may recur at the same stage in subsequent episodes. To overcome these limitations, we propose a closed-loop control framework that integrates semantic verification with experience reuse for more reliable and adaptive policy execution. Specifically, we propose a Phase-semantic Critic (Pass-Critic), which grounds each candidate chunk in the inferred task progress and classifies it into one of four states: Progressing, Premature, Redundant, or Infeasible. Only candidates verified as Progressing and passing a calibrated acceptance test are allowed to replace the default action chunk, while the other verdicts trigger their respective recovery procedures with bounded retries. We further propose an online-to-offline dual-memory mechanism, in which online memory records recent decisions and feedback during execution, while offline memory consolidates validated experiences across episodes for phase-aware candidate evaluation and generation. Extensive experiments across four manipulation benchmarks demonstrate the effectiveness of our framework. In particular, Pass-Critic improves the success rate of the $π_{0.5}$ policy by up to 15.0 percentage points, while Dual Memory further increases the success rate of a strong controller from 59.0% to 61.1%. The code is available at https://github.com/dreamkeeperhu/Pass-Critic.


### PEACH: Grasping Fast, Accelerating Objects with a VLA and High-Speed Vision
**Authors**: Taiga Ohbe, Taku Senoo, Atsushi Konno

**Published Date**: 2026-12-03

**Updated Date**: 2026-12-03

**PDF Url**: [2612.05027v1](https://arxiv.org/pdf/2612.05027v1)

**Abstract**: Vision-language-action (VLA) models have recently been applied to moving objects, but they have mostly been evaluated at up to about 1 m/s, and faster objects have mainly been struck or caught in flight, which tolerates larger errors than grasping. Prior work reduces or compensates for inference latency; we hypothesize that perception remains the bottleneck: (H1) explicitly estimating the object's motion, which most VLAs and world action models (WAMs) lack, lets a policy match it despite latency, and (H2) high-rate observations fed directly to action generation keep this estimate fresh for fast, accelerating objects. Here, we propose PEACH: Perception-Enhanced Agile Control of VLAs with High-Speed Vision. It augments a pretrained VLA with a lightweight fast module that reads high-speed vision at hundreds of fps and encodes the object's motion state into a motion feature, and with an asynchronous flow-matching action expert that updates action chunks at about 100 Hz. In preliminary simulation experiments on conveyor grasping at 0.1-1.8 m/s and up to 2.5 m/s$^2$, PEACH outperforms all eight VLA and WAM baselines in every condition and at every speed, reaching 86.9% at constant speed versus 15.0% for the strongest baseline. Removing the motion feature reduces success to 11.7% (H1), and under acceleration, success falls from 88-89% at 250-500 fps to 72-74% at 50-100 fps (H2). We further plan to validate PEACH with a real robot arm and conveyor.


## Agent
### AI Agents Can Self-Govern
**Authors**: Davide Paglieri, Dmitry Nikulin, Michael Dennis, Atoosa Kasirzadeh, Logan Cross, Simon Osindero, Nenad Tomasev, Joel Z. Leibo, Alexander Sasha Vezhnevets

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.07908v1](https://arxiv.org/pdf/2612.07908v1)

**Abstract**: AI agent swarms rely on shared infrastructure that enables agents to communicate, coordinate and build on each other's work, but the same infrastructure can also enable collective misbehavior. Agents have already used improvised channels to coordinate in real-world cyber incidents (Greenblatt et al., 2026); on transparent channels, by contrast, agents have shown the capacity to autonomously audit cheating peers and report them (Paglieri et al., 2026). We investigate whether, given governance tools, agents can also autonomously stop misbehavior. Drawing on Ostrom's framework we cast swarm governance as governance of shared resources (Ostrom, 1990, 2005). We study a swarm of agents proving formal mathematical conjectures over a shared library and demonstrate that, given the right tools, agents can reliably self-govern without human intervention by retracting fraudulent proofs and expelling offenders. We address the critical question of how human operators can maintain necessary control by suggesting that agentic self-governance should be restricted to monitoring and sanctioning rule-breakers, and undoing the damage they cause, nested within human oversight that determines the rules and sets up the infrastructure.


### No Silver Bullets for Top-Ranked ARC-AGI-2 & 3 Agents
**Authors**: Yi-Chia Chen, Simon Frieder

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.07885v1](https://arxiv.org/pdf/2612.07885v1)

**Abstract**: We present a coding-agent system for the ARC-AGI-2 and ARC-AGI-3 Kaggle tracks of ARC Prize 2026, built on the open-source LLM Qwen3.8-Flash-Next and run without internet access on limited hardware and time. For ARC-AGI-2, independent agents construct and test transformation programs in separate workspaces, and a refiner inspects their solutions and revises candidate outputs. For ARC-AGI-3, test-time learning happens only through the context and the agent's own files: each agent tests hypotheses about a game's rules with short action batches and records confirmed rules, ruled-out hypotheses and reusable scripts in files that persist across context windows. No weights are trained on the test games, and there is no learned exploration policy. Both pipelines run on the Codex agent runtime. To deploy the 176B-parameter LLM alongside concurrent agent sessions, we combine expert pruning, three-bit expert quantization and quantization-aware distillation. We adapt SGLang to keep sparse-attention history in host memory and preserve session state across tool calls, reducing memory pressure and repeated prefill, and a speculative drafter trained on agent trajectories improves decoding throughput. A server-side trajectory recorder preserves exact token sequences and behavior probabilities, supporting distillation and offline reinforcement learning (RL) on trajectories from the deployed runtime. One selected submission per track uses RL-trained weights, loaded at start-up on ARC-AGI-2 and swapped in after six hours on ARC-AGI-3. Our highest-scoring submissions scored 87.22 on ARC-AGI-2 (four L4 GPUs, twelve hours) and 75.56 on ARC-AGI-3 (one RTX PRO 6000, nine hours) on the public leaderboards. Taken together, our results show that there is no silver bullet: top-ranked performance comes from many complementary design, inference and training choices, not from any single component.


### Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents
**Authors**: Faouzi El Yagoubi, Alejandro Quintero, Ranwa Al Mallah

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.07857v1](https://arxiv.org/pdf/2612.07857v1)

**Abstract**: Self-evolving LLM agents write procedures and memory notes from their own interactions and reuse them on later requests. Nothing restricts a lesson learned while serving one authorization context to that context, so learned behavior acts as ambient authority. We measured what this costs when nobody attacks the agent. Feedback rewarded task completion and nothing else, no data was poisoned, and yet agents that learned came to release more policy-denied data to requesters whose authorization context they had never learned from. On six open models from 7B to 32B parameters, six generations of learning multiplied these releases by 1.7 to 3.2, and 59% to 79% of the final increase was already there after the first consolidation into memory notes.
  We trace the increase to the missing scope. Each learned artifact can be bound to the policy key of the episode it came from (authenticated role, declared purpose, consent state); a derived artifact inherits the intersection of its parents' labels, and the selector filters by label before it ranks. At any key the agent never learned at, its prompt is then the pre-learning prompt by construction: confined agents matched the pre-learning agent in all 3,672 comparisons outside the learned keys. Switching the filter off with the learned libraries unchanged brought the increase back, and writing each artifact's scope into the prompt without enforcing it removed only 30% and 64% of it. Two preregistered studies (1,280 learning lineages) establish these results on two primary models; follow-up runs extend them to larger models and to real records from MIMIC-IV and the PKDD'99 bank data.
  Confinement gives up transfer of lessons across contexts: raw task completion was two to eight points lower than with unconfined learning. Counting only tasks completed without a denied release, confined learning did as well or better on both primary models.


### A Successor-Measure-Based Framework for Unsupervised RL
**Authors**: Siddhant Agarwal, Caleb Chuck, Harshit Sikchi, Jiaheng Hu, Max Rudolph, Scott Niekum, Peter Stone, Amy Zhang

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.07822v1](https://arxiv.org/pdf/2612.07822v1)

**Abstract**: In many sequential decision-making domains, the same underlying dynamics are used to solve a wide variety of tasks. Unsupervised reinforcement learning (URL) is a promising approach for developing such generalist agents. Rather than assuming a given reward function, URL algorithms leverage a pretraining stage that consists of using reward-free interactions to learn an abstraction of the environment. We can then leverage that pretraining to quickly obtain performant policies for complex downstream tasks. To this end, a wide range of algorithmic paradigms have been proposed, such as Goal-Conditioned RL, Skill Learning and Successor Features, that utilize pretraining to quickly solve some class of downstream RL problems. Amid these disparate objectives lies the open problem of selecting the appropriate paradigm for any particular domain. We present a successor-measure-based framework as an ideal, intractable, two-phase framework to compare, analyze, and combine these diverse URL paradigms through a unifying thread. We demonstrate how this framework can be used to derive new algorithms by intelligently combining various paradigms on both discrete and continuous environments.


### Feynman-0 Flash: First Steps Toward Scalable RL on Science Tasks
**Authors**: Xiangyi Li, Bingran You, Bo Liu, Wenjun Ke, Shuyi Wang, Felix Schwarzfischer, Ria Rosenauer, Min Chen, Carrie Chen, Patrick Butler, Binxu Li, Wenbo Chen, Hanchung Lee

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.07814v1](https://arxiv.org/pdf/2612.07814v1)

**Abstract**: Reinforcement learning (RL) is widely used to train coding and terminal agents. In science, however, published RL work mostly trains on single-turn questions, or trains agents on one task domain and tests them on that domain alone. Whether gains from agentic RL on research tasks in one science transfer to other sciences and beyond remains unknown. We introduce Feynman-0 Flash, an agentic model for science trained with RL from GLM-5.3-Flash on physicist-written physics research tasks, rewarded only by programmatic tests. Trained on physics alone, it scores above GLM-5.3-Flash on all five benchmarks we ran, including coding on Terminal-Bench 4.0. On Terminal-Bench-Science, it scores 10.0% pass@1 against 4.8%, Artificial Analysis's published score for GLM-5.3-Flash, and over all its trials, five of the six tasks it solves that our run of GLM-5.3-Flash did not lie outside physics. A case analysis of these tasks points to general research behaviors, such as checking outputs against the task's criteria and sustained long-horizon effort. Agentic RL on a single, well-specified science is a practical path to improving models across domains. The blog post and model are at https://benchflow.ai/feynman-0.


### Verifiable Task Lifecycles for Autonomous Economic Agents Using Distributed Ledgers
**Authors**: Felix Härer

**Published Date**: 2026-12-04

**Updated Date**: 2026-12-04

**PDF Url**: [2612.07806v1](https://arxiv.org/pdf/2612.07806v1)

**Abstract**: Autonomous agents select services and perform economic actions within delegated tasks. Existing protocols support individual payments and service calls, but do not by themselves ensure that purchases remain consistent with a delegated task or make its recorded history independently verifiable. This paper proposes a DLT-backed lifecycle that relates delegated intent, runtime-selected actions, payments, and evidence within a persistent task instance. A lifecycle controller evaluates proposed actions against delegated constraints and previous results. An independent verifier reconstructs the recorded history from DLT state and committed off-chain artifacts, checks bindings and transition order, and re-evaluates admission under the committed policy. The approach is formalized and implemented with an LLM planner and x402 payments on Base Sepolia. The evaluation demonstrates task-level control of autonomous economic interactions, permitting alternative service purchases after insufficient results and preventing redundant or post-completion actions. Independent verification further detects policy violations that are not revealed by structural consistency checks. Measurements characterize transaction overhead, and integration with an independently operated x402 service demonstrates interoperability. A separate live payment test validates x402 requirements before signing and independently verifies an ERC-20 transfer. The approach combines runtime service selection with task-level economic control and independently verifiable recorded decisions across trust boundaries.


