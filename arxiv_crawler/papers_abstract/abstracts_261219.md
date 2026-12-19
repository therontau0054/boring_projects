# Abstracts of Papers

## World Model
### AMoMo: The Future as a Query for World Motion Models
**Authors**: Xiaoqian Liang, Hongyuan Chen, Yongshan Zhu, Binbin Huang, Anpei Chen

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29449v1](https://arxiv.org/pdf/2612.29449v1)

**Abstract**: We introduce AMoMo, a world motion model that uses the future as a query to predict contact and the subsequent metric 3D motion from a single RGB image and a language instruction. In one forward pass of a pretrained video diffusion transformer, we aggregate the attention from future tokens to the observed tokens on the image grid and fuse it with instruction-conditioned features from observed frame, without generating any future image. A decoder combines this readout with the observed depth to predict a heatmap and a depth map for each waypoint, and camera geometry lifts them into 3D. We train the decoder jointly with LoRA adapters in the video DiT, using trajectory supervision only. Across seven test sets, AMoMo lowers the average displacement error to 13.8 cm from 24.7 cm for the strongest baseline, and runs in 0.35 s per prediction. The code and data are available at https://yubel426.github.io/AMoMo


### Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring
**Authors**: Umair Nawaz, Ufaq Khan, Abdelrahman M. Shaker, Muhammad Haris Khan, Salman Khan, Fahad Shahbaz Khan

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29444v1](https://arxiv.org/pdf/2612.29444v1)

**Abstract**: Video world models require many expensive neural evaluations along their sampling trajectories. Caching skips some of them, but each approximate output alters the subsequent trajectory, and its error is unobservable precisely when the evaluation is skipped. We introduce the Defect-Adaptive Reanchoring Controller (DARC), a training-free method that uses every fresh evaluation twice: as an anchor for predicting complete model outputs, and as feedback on the forecast it replaces. DARC predicts outputs from recent anchors using latent-state and timestep geometry, calibrates this predictor from pre-call forecast errors, and reanchors once accumulated exposure indicates that further prediction is unreliable. It adds no neural evaluation on skipped steps and leaves the native schedule and solver unchanged. Its routing signal tracks the reuse error more closely than those of prior caches (Spearman $ρ{=}0.95$ against each method's own error, versus at most $0.50$, and $0.61$ against a common error, versus at most $0.36$). Across four world-model families and seven benchmarks, DARC is faster and more energy-efficient than prior caches on every family, reaching 2.4-3.0$\times$ end-to-end speedup with 59-70\% lower energy on the edge-class Jetson AGX Thor and up to 3.8$\times$ across five GPU platforms, with near-reference quality. When all caches are tuned to the same speed, DARC stays closest to the unaccelerated model on all seven benchmarks.


### Feed-forward Novel View Synthesis using Latent Representations for In-the-Wild Images
**Authors**: Jameel Hassan, Vishal M. Patel

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29443v1](https://arxiv.org/pdf/2612.29443v1)

**Abstract**: Recent feed-forward models have shown promise for novel view synthesis (NVS) from unconstrained photo collections. However, existing training setups offer limited coverage of real-world appearance variation, transient occlusion, or diverse source-view configurations, while differences in evaluation protocols complicate comparisons. We introduce the Wild-NVS dataset and benchmark, curated from internet photo collections, with a sampling strategy that constructs source--target view sets using bidirectional covisibility, joint target coverage, and viewpoint diversity. The benchmark provides scene-level splits and fixed evaluation protocols across multiple source-view counts. We also propose Wild-NVS, a feed-forward model that synthesizes target views from latent representations. It combines bottlenecked appearance conditioning with a learned transient prediction head that guides source-feature suppression before decoding. Experiments on Wild-NVS and PhotoTourism demonstrate consistent improvements over existing deterministic feed-forward methods for in-the-wild NVS, with improved appearance modeling and reduced transient artifacts. Our models and dataset will be made public.


### DriveMirror: Benchmarking Executable Driving Scene Construction from Video and Language
**Authors**: Xin Zhou, Zongchuang Zhao, Zhibo Yang, Zhaohai Li, Dingkang Liang, Xiang Bai

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29442v1](https://arxiv.org/pdf/2612.29442v1)

**Abstract**: Coding agents can build 3D scenes through executable programs, but their ability to construct dynamic driving scenes from visual and textual inputs has not been systematically evaluated. Unlike static objects or rooms, driving scenes require separating ego and participant motion, preserving traffic interactions, and keeping motion plausible beyond the camera view. We therefore introduce DriveMirror, a benchmark for constructing executable Blender scenes from complex real-world driving clips. Two tasks separate replication from imagination. Video-to-code (V2C) provides a front-camera video, while image-and-text-to-code (IT2C) provides the first frame, a detailed description, and the future ego trajectory. Each agent builds its scene from scratch and is scored by time-windowed fidelity rubrics, bird's-eye-view plausibility rubrics, and reference measures of geometry, appearance, and V2C ego trajectory. Across 15 frontier agents, fidelity rubric pass rates peak at 59.4% in V2C and 71.0% in IT2C, and plausibility at 40.0% and 53.7%. Metric 3D understanding and whole-scene consistency emerge as key bottlenecks for current foundation models. Closed-loop policy tests and fine-tuning further show that edited scenes can serve as controllable testbeds and targeted training data for driving policies. We hope DriveMirror will foster coding agents capable of rebuilding the physical world as executable scenes.


### MEO-WM: Multi-view Efficiency-Oriented World Model for Better Zero-Shot Robotic Planning
**Authors**: Yiwei Lyu, Stefano Ambrogio, Ziyun Li, Anxhelo Diko, Honglak Lee, Todd C. Hollon, Chiao Liu, Barbara De Salvo, Jieyu Lin

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29441v1](https://arxiv.org/pdf/2612.29441v1)

**Abstract**: Zero-shot robotic planning with latent world models is a promising approach towards enabling manipulation without task-specific training. Existing approaches typically rely on a single camera view, limiting the precision of three-dimensional perception and robustness to occlusion. Extending these models to multiple views can improve planning accuracy, but substantially increases computational cost, making repeated world-model inference prohibitively expensive. In this work, we introduce Multi-view Efficiency-Oriented World Model (MEO-WM), an efficient action-conditioned V-JEPA-based world model that jointly predicts future representations of multiple camera views using a computationally efficient predictor architecture. MEO-WM achieves approximately 6x lower predictor FLOPs than a naive three-view extension of V-JEPA-AC baseline, while requiring 2x less predictor computation than the original single-view V-JEPA-AC. Extensive experiments on both simulated and real-world robotic environments demonstrate that MEO-WM maintains strong planning accuracy and task success rates while reducing inference latency. Furthermore, we introduce Dynamic View Weighting (DVW), which adaptively adjusts the relative contributions of individual views to the planning objective to enable non-greedy, U-shaped manipulation trajectories without explicitly specified intermediate subgoals or hierarchical planning. Together, our results demonstrate that MEO-WM can simultaneously improve planning accuracy, computational efficiency, and task-solving capabilities for zero-shot robotic manipulation.


### Joint Discrete Diffusion
**Authors**: Andreas Bjerregaard, Ole Winther

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29437v1](https://arxiv.org/pdf/2612.29437v1)

**Abstract**: Discrete diffusion language models can generate many tokens in parallel, but typically sample each token independently within a step. Quality breaks down drastically at low step counts, motivating tractable models of the joint token distribution. We introduce joint discrete diffusion (JoDD), which adds a small linear-chain conditional random field (CRF) head to a frozen diffusion backbone to model the joint distribution over missing tokens with exact full-vocabulary normalization, marginalization, and sampling. Two ideas make this work in practice: a low-rank contextual parameterization of the pairwise transitions that adds little overhead, and a reveal-all objective that scores all missing tokens at once. Standard small-reveal ELBO training rarely reveals neighboring tokens together and therefore weakly supervises token dependence; reveal-all training removes this bottleneck and lets a single head work on any denoising budget. Across four frozen backbones (iLLaDA, Dream, MDLM, and Duo), a single $\sim$100k-parameter head outperforms native decoding in half the steps ($1.9\times$ throughput) and matched token entropy. From human text-arena evaluations on iLLaDA, reviewers strongly prefer JoDD over both a $1.7\times$ slower finetuned model and other joint approaches. Finally, a single cross-domain shared head extends these gains to math and code, matching finetuned accuracy roughly $1.2\times$ faster --- tasks where sampling multiple tokens per step is inherently difficult.


## Generation
### Inside a Visual Token: Modeling Bit Dependencies with Walsh Amplitudes
**Authors**: Zehao Chen, Guojun Liu

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29435v1](https://arxiv.org/pdf/2612.29435v1)

**Abstract**: Multiplying exact bit marginals can still underestimate the probability of common visual tokens. WalshDeg2 models the bits jointly by reweighting a learned product distribution with squared degree-two Walsh amplitudes and a positive tail. One network pass per context branch supports exact likelihoods and $O(Mk^2)$ sampling for $M$ channels and $k$ bits. On two frozen Imagenette contexts, four channels recover about 74% of the validation NLL gain from independent bits to bit autoregression, versus 28% for a parameter-matched Bernoulli mixture. On frozen BitDance-B and H, the gated eight-channel head generates single images about four times as fast as official 20-step diffusion on an RTX 4090 at a cost of about one ImageNet-1k FID point.


### DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models
**Authors**: Jungwon Choi, Saehoon Kim, Byungseok Roh, Juho Lee

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29415v1](https://arxiv.org/pdf/2612.29415v1)

**Abstract**: Full-duplex spoken dialogue models listen and speak at once, and every audio frame of both speakers appends key-value states to the cache, so its memory grows with elapsed session time, even during silence, rather than only with the amount of speech exchanged. We first analyze what this cache holds on two full-duplex models, MiniCPM-o 4.5 and Raon-SpeechChat. The cost of losing a token depends not only on its recency and accumulated attention but also on its content and on whether the token belongs to the user or to the agent. Eviction under a budget can also leave the model taking the turn while the reply loses its content, a failure that the next-token loss tracks poorly because the loss scores a given reply token by token rather than the reply that the model generates under eviction. We propose DuplexKV, a lightweight $L_0$-Gate trained jointly with the backbone under a fixed cache budget with an $L_0$-regularized objective and combined with attention and recency at inference, together with Judged Eviction Tuning (JET), which tunes the gate on an LLM judge's verdicts about the replies the model generates. On the user interruption task of Full-Duplex-Bench, DuplexKV with JET attains the highest judge score among prior eviction policies on both backbones even at small budgets, responding to almost every interruption, and its advantage grows as conversations become longer.


### What Your Policy Cannot See: Robot Data Curation via Observability Estimation
**Authors**: Tian Gao, Zhengxu Yan, Anubha Mahajan, Rohan Tan Bhowmik, Joey Hejna, Dorsa Sadigh, Chelsea Finn

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29411v1](https://arxiv.org/pdf/2612.29411v1)

**Abstract**: Robot imitation learning performance depends critically on the quality of demonstration data. Even successful demonstrations may omit action-relevant information, an aspect of data quality that remains underexplored in robot data curation. We introduce FOCUS, an information-theoretic framework for quantifying observability in offline robot demonstrations, defined as the extent to which policy observations contain the action-relevant information needed to determine an appropriate action. Our key idea is to test whether an auxiliary observation provides information about the demonstration action beyond what is contained in the policy observation. We instantiate this idea using conditional mutual information between the auxiliary observation and actions given policy observations. We use the resulting observability scores to rank demonstrations, filter those with low observability, and train imitation learning policies on the retained data. Empirically, our scores generally rank demonstrations in agreement with human observability judgments across two simulated and four real-robot manipulation tasks. Across six manipulation tasks, FOCUS improves closed-loop policy success by an average of 20.5 percentage points over training on the full dataset while retaining only 60% of the demonstrations.


### Ask Twice: Bidirectional Cross-Encoder Scoring for Faithfulness Evaluation
**Authors**: Arnav Mantro, Leslie Barrett

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29410v1](https://arxiv.org/pdf/2612.29410v1)

**Abstract**: Current LLM-based question answering systems provide cited evidence for their claims. However, determining whether each claim within the generated responses is fully supported by its cited evidence is still an ongoing research problem. The task of evaluating attribution quality, or faithfulness to the source text, goes beyond the traditional idea of lexical matching used for relevance in early QA tasks, and the use of lexical models based on semantic distance or word overlap has declined in favor of NLI-based models and large fine-tuned models. The larger fine-tuned models tend to perform best on current special-purpose benchmarks such as AttributionBench despite struggling with OOD data. Still, exactly why human judgments of faithfulness should align better with LLM evaluators than those based on lexical entailment has never been fully explained. We address the problem with current entailment models by introducing bidirectionality and codifying that idea into a new evaluation modeling approach. We show that this approach is both lightweight and extensible yet competitive with SOTA LLM-based methods, avoiding the pitfalls of both standard NLI and word-overlap approaches. We further show that our model architecture is motivated by a deeper understanding of the gap between lexical distance and faithful claim attribution, exposing the conceptual mechanism behind attribution quality evaluation.


### Minimal Front-Door Adjustment Sets: Fast Algorithms for a Generalized Complete Criterion
**Authors**: Benito van der Zander, Esfandiar Mohammadi, Maciej Liśkiewicz

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29405v1](https://arxiv.org/pdf/2612.29405v1)

**Abstract**: Front-door adjustment identifies causal effects from observational data even when the treatment and the outcome share unobserved confounders. Pearl's front-door criterion gives sufficient, but not necessary, graphical conditions for the validity of the front-door formula. Recently, Wu and Robeva proposed a generalized front-door criterion that admits strictly more front-door adjustment sets. We study its algorithmic aspects and reduce it to d-separation statements.
  This yields linear-time algorithms for testing a given set, for finding an adjustment set, and for finding a minimal adjustment set, all under constraints $\bI \subseteq \bZ \subseteq \bR$, an $O(n(n+m))$ algorithm for finding an adjustment set of minimum size, and algorithms enumerating all adjustment sets and all minimal adjustment sets with delay $O(n(n+m))$. In contrast to Pearl's criterion, the generalized criterion is therefore not only more widely applicable, but also algorithmically simpler.
  We extend the criterion and all algorithms to CPDAGs, with the same running times, and to MAGs and PAGs, after a preprocessing step that takes time $O(k(n+m))$ for $k$ children of the treatments.
  Combined with a recent complete criterion of Freni, Henckel and Weichwald, our results show that the minimal generalized front-door sets are exactly the minimal sets for which the front-door formula identifies the causal effect, in all these graph classes. Hence, our algorithms also find minimal and minimum identifying sets and list all minimal ones.
  Our techniques also improve the algorithms for finding a minimum d-separator or covariate adjustment set and for enumerating all minimal ones: our running time and delay time of $O(n(n+m))$ are never worse than the previously known bounds and better for sparse graphs.


### CRISP: Validity Criteria for Intervention-Based Chain-of-Thought Faithfulness
**Authors**: Soroosh Tayebi Arasteh, Andreas Maier, Daniel Truhn

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29399v1](https://arxiv.org/pdf/2612.29399v1)

**Abstract**: Intervention-based measures assess chain-of-thought faithfulness by supplying a modified reasoning chain to a model and recording the answer change. The answer change is interpretable only where a teacher-forced replay of the model's unmodified chain reproduces its answer under free generation and the intervention changes what the chain implies. Neither assumption is usually tested. We introduce CRISP, a Controlled Reasoning Intervention with a Style-matched Perturbation. One generator writes a semantics-preserving control and a targeted semantic perturbation at approximately matched length and style. The ratio of the accuracy drop to the control's accuracy above chance has reference points at 0 and 1 and needs no baseline. Replay validity requires this replay to reproduce the model's answer. Intervention validity requires the perturbation to lower an evaluator's answer recovery. Both criteria apply to any teacher-forced intervention. Across 15 models and 9 benchmarks at a 128-token answer budget, 30/135 pairs fail replay validity and 26 more fail intervention validity. At a 4,096-token budget, we decode 22 of the failing pairs a second time. All 22 pass replay validity. So the criterion detected an answer budget that was too small. Under the small budget, the truncation baseline is negative on 6 of the failing pairs. On the pairs that fail intervention validity, the perturbation changed the recoverable answer on 28% of the checked items per pair, with an effect of 0.605 on these items. On pairs that pass both criteria, the share was 55% and the effect was 0.746. In a test on 16 such pairs of 4 models, removing the answer statements from the chains reduced the clinical estimates by 45%. At the cost of one teacher-forced condition and 3 evaluator calls per checked item, a study can establish that its numbers are interpretable before using them.


## VLA
### SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation
**Authors**: Hao Chen, Guodong Lv, Kewei Zhang, Wenbo Huang, Yintianrun Zhang, Daquan Zhou

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29342v1](https://arxiv.org/pdf/2612.29342v1)

**Abstract**: While robot-use agents (RUAs) generalize broadly across tasks but run slowly, world-action models (WAMs) are better suited for fast, domain-specific execution. Yet recent WAMs rely on multi-billion-parameter pretrained video or vision-language backbones, incurring heavy inference latency that hinders high-frequency closed-loop control on consumer GPUs. To find the most efficient form of a WAM, we present SwiftWAM (and its low-latency asynchronous variant SwiftWAM-Async), a minimal latent flow-matching WAM trained from scratch on frozen compact visual features. At each step, SwiftWAM advances dense near-term and sparse far-horizon slots with a single rolling denoising step and passes only the near-term plan to a language-blind inverse dynamics model (IDM), while natively supporting feature canonicalization and full-episode memory. On RoboTwin 2.0 C2R, SwiftWAM outperforms matched from-scratch baselines across clean, 2D-augmented, and same-trajectory 3D re-rendered protocols, reaching 78.7% average and surpassing several multi-billion pretrained models (including $π_{0.5}$ fine-tuned on the same 3D re-rendered data). Across the LIBERO family, a 0.85B SwiftWAM outperforms all standard-trained pretrained models on natural-language paraphrasing without paraphrase augmentation (80.7%), matches or surpasses the 12.4B Fast-WAM across visual perturbation, relayout, and paraphrase suites, and reaches 97.1% on LIBERO-Para with SwiftWAM-Async. With full-episode history, a 55M-WM SwiftWAM reaches 66.4% on MIKASA-Robo-VLA hidden-cue tasks, outperforming the memory-augmented MME-VLA baseline (21.0%). Deployed on a single RTX 4090, a 0.63B SwiftWAM-Async runs closed-loop at 15-30 Hz, smoothly completing long-horizon manipulation tasks.


### Closed-Loop Post-Training of Flow-Matching Policies for Autonomous Driving
**Authors**: Yuxiao Chen, Maximilian Igl, Peter Karkus, Alexander Naumann, Jef Packer, Bertrand Douillard, Michael Watson, Lan Feng, Boris Ivanovic, Marco Pavone

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29249v1](https://arxiv.org/pdf/2612.29249v1)

**Abstract**: End-to-end driving policies are mostly trained by behavior cloning (BC) with human data. When such a policy drives on its own, small mistakes can take it into states its demonstrations rarely cover, and errors compound. Closed-loop training addresses this mismatch but remains rare for two reasons: scalable infrastructure is lacking, and the training recipe is tricky, especially for flow-matching (FM) action heads widely used by the strongest driving policies. We address both. First, we build a scalable, model-agnostic closed-loop training infrastructure, supporting the high throughput needed for post-training large end-to-end AV policies such as VLAs. Second, we show that strong FM policies can be post-trained effectively in closed loop, both with the policy-gradient method Flow-GRPO and with closed-loop supervised finetuning (CL-SFT). We then introduce Corrected Self-Distillation (CSD), a new CL-SFT recipe that constructs target for self-distillation. In particular, one variant derives the target from expert demonstration, and we name it Expert CSD (E-CSD). Another variant derives the target from customized rewards, and is named Reward CSD (R-CSD). R-CSD checks the policy's own plans against scene geometry and recorded actor futures, repairs or retargets failed plans, and distills the policy with them. In the AlpaSim simulator, R-CSD raises the average distance traveled per incident of Alpamayo 2 Edge, a strong base VLA policy, by 2.6$\times$ and improves the success rate in stop sign scenarios by 6$\times$ with less than 3% of the BC compute budget. The result shows that closed-loop training can unlock significant improvement even over strong base AV policies after BC plateaus.


### DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising
**Authors**: Yuanhao Guo, Junhao Tan, Hejun Zhang, Boxuan Dong, Bin Xiao, Junyi Hu, Zhenxiong Tan, Weihao Yu

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29037v1](https://arxiv.org/pdf/2612.29037v1)

**Abstract**: Flow-matching action experts in world action models (WAMs) and vision-language-action models (VLAs) typically generate action chunks through iterative denoising. Can direct prediction reduce computation while preserving control performance? We introduce DirectAct, a deterministic approach that preserves the architecture of both the conditioning backbone and the action expert. We set the projected action content embeddings to zero and directly supervise the full action chunk using robot demonstrations. DirectAct requires a single forward pass, with no noise sampling, velocity integration, or teacher distillation. We compare action generation methods in two Mixture-of-Transformers (MoT) models, Fast-WAM and a $π$-style VLA based on $π_{0.5}$. We match training data and budgets within each setting and retain the video prediction objective in Fast-WAM. On Fast-WAM/RoboTwin, both one-step integration of conventional flow matching and MeanFlow trail the ten-step baseline by over 12 percentage points in mean success rate, whereas DirectAct falls short by less than 0.25 points. On $π$-style VLA/LIBERO, DirectAct trails the best method by just 0.5 percentage points. With Fast-WAM, DirectAct and ten-step flow matching achieve similar mean success rates across four real-world Franka tasks. On RoboTwin, DirectAct also reaches high closed-loop success rates earlier in training than the ten-step baseline. In controlled multi-route tests, DirectAct achieves comparable or higher closed-loop success than ten-step flow matching when each scene has one demonstrated route. Relative to ten-step flow matching, DirectAct speeds up the action expert by $7.74$ to $9.47\times$ and the full policy by $1.19$ to $1.98\times$ at a similar cost per training update. In both architectures, direct prediction combines strong control performance with efficient learning and inference without iterative denoising.


### Native-RUA: Learning to Use Robots Beyond Action Policies
**Authors**: Zidong Wang, Bolun Wang, Zile Wang, Runjia Qian, Guanjie Chen, Fan Xie, Xiaoyang Tang, Yaokun Li, Yuhan Zhou, Xingyu Lai, Zeyu Lu, Xiangyuan Xue, Fan Wu, Yunyi Li, Zexiang Liu, Fei Kang, Mengyin An, Yaohui Wang, Wanli Ouyang, Yang Liu, Yangguang Li

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.28879v1](https://arxiv.org/pdf/2612.28879v1)

**Abstract**: Robot manipulation requires precise motion and the ability to revise a plan when the scene changes or a motion fails. Vision-language-action (VLA) and world-action models (WAMs) learn short-horizon actions. Robot-use agents extend pretrained vision-language models (VLMs) to multi-turn control, often delegating perception and grasping to external modules or producing step-level actions with limited access to calibrated 3D geometry. We present \textbf{Native-RUA}, an open-weight VLM post-trained to write executable Python subgoals from RGB views and robot state. The VLM localizes targets in 2D, and calibrated camera geometry lifts those points to 3D anchors for object-relative motion. Guarded execution returns fresh observations and structured receipts at subgoal completion or motion anomalies. State-versioned memory carries forward usable 3D anchors and marks older observations for refresh after the scene changes. We curate robot trajectories and train the VLM to use general robot primitives through continual pre-training, supervised fine-tuning (SFT), and iterative online reinforcement learning with consolidation SFT. Native-RUA-9B achieves 51.3\% success on RoboDojo, 55.6\% on randomized RoboTwin~2.0 scenes after clean-only training, and 84.4\% mean success across LIBERO, LIBERO-PRO, and LIBERO-Plus. Physical dual-arm demonstrations show the runtime operating on calibrated hardware.
  Keywords: Robot-use-agent, Agentic embodied intelligence.


### SOFT-VLA: Vision-Language-Action Policy for Proprioception-free Soft Robot Control and Continual Manipulation
**Authors**: Nilay Kushawaha, Carlo Alessi, Satvik Sharma, Lorenzo Natale, Egidio Falotico, Fares Abu Dakka

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.28667v1](https://arxiv.org/pdf/2612.28667v1)

**Abstract**: Control and manipulation with soft robots remain challenging because their complex deformations are difficult to model, and mechanically transparent proprioceptive sensors are difficult to integrate. To address these challenges, we intro- duce SOFT-VLA, a compact multimodal policy that predicts sequences of pneumatic pressure changes from visual obser- vations, task-specific goals, and previous pressure commands. The framework requires no proprioceptive feedback, physical markers, embedded sensors, or explicit robot model. We train and evaluate SOFT-VLA in MuJoCo using a two-module AM I- Support soft robotic arm with a gripper on two tasks: (i) visual trajectory tracking conditioned on future goal images, and (ii) continual pick-and-place conditioned on natural-language instructions. SOFT-VLA tracks six held-out shapes with a mean error of 1.60 mm and achieves 83.3% accuracy across the three-object pick-and-place task, retaining previously learned skills through demonstration replay. Across both tasks, SOFT- VLA outperforms Diffusion Policy and Robotics Diffusion Transformer, achieving lower tracking error and higher pick- and-place success with substantially less training time.


### Dependency-guided Partitioning and Scheduling for Accelerating Vision-Language-Action Inference
**Authors**: Whoi Ree Ha, Tackgeun You, Hwasup Lim

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.28082v1](https://arxiv.org/pdf/2612.28082v1)

**Abstract**: Diffusion-based vision-language-action (VLA) models incur substantial computation and data movement during iterative action generation, challenging real-time robot control. Identifying reusable computation across these iterations is difficult because reuse boundaries depend on model-specific attention and conditioning mechanisms. We introduce VLA-DPS, a dependency-guided partitioning and scheduling framework for accelerating VLA inference without approximating the original computation. Starting from annotated inputs, VLA-DPS propagates dependencies through a captured dataflow graph to extract reusable and atomic subgraphs, minimizing redundancy as well as enhancing pipeline flexibility. Its runtime manages boundary tensors and overlaps subgraph execution while preserving the original intermediate and output values. Evaluated on LIBERO and DROID, VLA-DPS achieves average amortized inference speedups of 1.82$\times$, 1.73$\times$, and 1.45$\times$ for GR00T-N1.6, GR00T-N1.7, and $π_{0.5}$, respectively.


## Agent
### FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation
**Authors**: Qingle Liu, Chunyu Liu, Wenyi Li, Deyao Hong, Yong Yan, Kaicheng Yang, Kaituo Feng, Mingju Gao, Zheng Jiang, Yizhe Chi, Youjie Zheng, Zhikai Wang, Jinxi Li, Cheng Qian, Shulin Tian, Bingxiang He, Xiangyang Wang, Lang Feng, Siqi Zhong, Qiran Liu, Calvin Xiao, Kaisen Yang, Huan-ang Gao

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29424v1](https://arxiv.org/pdf/2612.29424v1)

**Abstract**: Real-world video production requires an agent to close the entire loop: comprehend raw multimodal footage, plan cuts, invoke code or editing tools, and render a finished video. Existing benchmarks, however, isolate visual subtasks, short-clip diffusion edits, or text-only proxies. We introduce FrontierCutBench, an end-to-end benchmark of 225 real-world tasks across 9 categories spanning everyday post-production on short-to-long audiovisual footage alongside frontier Code2Video and programmatic creation, with editable project delivery and an analyzable evaluation protocol. Tasks are organized into three tiers of ground-truth determinacy: Deterministic tasks graded programmatically against exact targets (L1), Reference-Guided tasks combining reference checks with independent defect deduction (L2), and Open-Ended tasks evaluated through evidence-grounded rubrics calibrated to human judgment (L3). Across 13 evaluated agents, no system reaches 60/100 overall. Manus 2.0 ranks first overall, followed closely by GPT-6.3-astra and Gemini 4 Neon in the leading tier, with clear specialization across creative narrative editing (Manus 2.0), exact restoration and Code2Video synthesis (GPT-6.3-astra), and balanced cross-tier execution (Gemini 4 Neon). Across the vast majority of evaluated agents, programmatic video creation consistently outpaces real-footage post-production and long-horizon cutting, revealing fine-grained spatiotemporal precision and sustained narrative control as the decisive bottlenecks ahead.


### Teaming Without Capitulation: Measuring How Human-AI Teams Co-Adapt
**Authors**: Matthew Gombolay

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29398v1](https://arxiv.org/pdf/2612.29398v1)

**Abstract**: A long-standing goal of human--machine teaming is a team that performs better than its best member. Yet, a meta-analysis of 106 experiments found that human--AI teams, on average, outperform the human alone (Hedges' g = 0.64) while underperforming the better of the human and the AI (g = -0.23). We propose a novel mathematical framework for human--machine teaming in which co-adaptation itself can make teaming hard. We model a team as two partners who each adapt to the other through a mental model of the other. We build on a decomposition of game dynamics from the study of learning in multi-agent systems. Our key insight is that the team's joint update splits into a pull toward equilibrium and a curl, a rotation that appears when the two mental models disagree, even when both partners share the goal. Misaligned goals also create curl when the partners' models of the task let their actions interact. When the disagreement is large enough, the curl turns the team around its equilibrium on every round, and with large enough steps the team spirals outward. We show that settling, model repair, and continued responsiveness are distinct properties of a team. We derive a correction that the robot alone applies, which lets the team settle at larger step sizes under stated conditions without changing either partner's model. We also construct two teams whose object settles at the same final position, one in which both partners keep adapting and one in which the human holds a fixed push. These results motivate evaluating how a team adapted alongside its task performance. We propose a model-dependent teaming index and call for experiments that test whether the model describes how people and agents adapt. Connections to over-reliance, sycophancy, and algorithm aversion, the tendency to abandon an algorithm after seeing the algorithm err, remain hypotheses rather than explanations of prior findings.


### Measurement Is Not Enough: Causal Verification of Agentic AI Responsibility
**Authors**: Sebastian Benthall

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29395v1](https://arxiv.org/pdf/2612.29395v1)

**Abstract**: Agentic AI acts autonomously in the world on behalf of users, and thus raises principal-agent problems, which the legal system addresses through duties of loyalty and care. Corresponding proposals to govern agentic AI work only if loyalty and care can be verified by an external auditor. We ask under what conditions an external verifier can determine that an agentic AI system is loyal or careful. We model the system, its user, and its environment as a structural causal model and define loyalty and care as properties of interventional distributions on the model. Our analysis shows what a verifier must know to identify these properties. We show that observations of the deployed system are not enough, even with unlimited data, and that a user's own observations are insufficient. When there is a lack of overlap in realized variables under alternate deployments, additional knowledge about harness or world mechanisms is needed for verification. We illustrate the results with a chatbot that fails a user in crisis and a harness that inserts advertising into an otherwise loyal model's recommendations.


### Benchmarking Embodied Fluid Intelligence
**Authors**: Boyang Deng, Carl Vondrick, Raja Giryes, Santhosh Kumar Ramakrishnan, Kevin Chen, Gordon Wetzstein, Philipp Krähenbühl, Vladlen Koltun

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29393v1](https://arxiv.org/pdf/2612.29393v1)

**Abstract**: We study embodied fluid intelligence, the capacity to efficiently infer and exploit the actionable structure of an unfamiliar environment from first-person perspective in immersive three-dimensional environments. We present Flint, a benchmark of 283 physical puzzles staged in immersive environments. The agent perceives each environment from first-person perspective, using vision, with no privileged information. The agent must infer the environment's objective from the layout and appearance of the environment itself -- and then achieve the objective by physically manipulating the environment's mechanisms. Our experimental results indicate that embodied fluid intelligence in frontier models has undergone a dramatic transformation. The success rate of frontier models on Flint went from 25.6% for Claude Opus 4.8 (released in late May 2026) to 98.1% for Gemini 4 Neon (released in November 2026) -- a 39x reduction in failure rate in six months. In comparison, human testers solved 92.9% of Flint environments on average. We perform extensive analyses that shed light on this transformation and highlight opportunities for further advancing embodied fluid intelligence.


### Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving
**Authors**: Akshat Valse, Mahdi Samani, Ali Jannesari

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29390v1](https://arxiv.org/pdf/2612.29390v1)

**Abstract**: Multi-turn LLM agents resend growing contexts each turn, relying on GPU prefix caches to bypass redundant prefill. Above an engine's cache-disabled (all-miss) throughput, steady-state service requires high KV-cache hit rates. On SGLang and vLLM under FCFS scheduling above this rate, a 1-minute surge of 200 sessions triggered persistent KV-cache thrashing almost devoid of hits to run end (30/30 initial 7B/8B runs; 8/8 on a 48 GB A40), multiplying median session latency by at least $20.8$-$35.4\times$ where reached and uncached prefill tokens by $9.5$-$25.9\times$. Spreading those 200 sessions over 10 or 30 minutes still collapsed throughput across A100 and A40 runs, and on 4-GPU TP4 32B all 8 surge runs lost hits (5 meeting its queue-growth rule), whereas baselines kept hits. In an FCFS/LRU queueing model, we prove the stability threshold equals all-miss capacity regardless of hit cost: below it follow-ups hit; above it hits cease and queues grow linearly. Fine post-surge cuts on SGLang localize the received-load recovery boundary to $1.0055\times$ the all-miss rate ($[0.9709, 1.0371]$), matching $1.019$ from measured deep-queue speed. Bounding concurrent sessions prevented thrashing via lossless queuing (30/30 runs) or shedding, and a mid-overload pausing cap restored hits across A100, A40, and 4/4 TP4 32B runs, while shedding and parking yielded higher on-time goodput. Under processor sharing in the model, a pool-sized non-pausing cap $n^*$ eliminates collapse at all rates and stabilizes queues below a closed-form rate. Across four A100 replicas, load-aware escape routing cascaded a 400-session surge to all 4 replicas (3/3), inflating median latency $13.7\times$ and uncached prefill $7.8\times$ over per-replica caps that kept hits cluster-wide (3/3); in our $R$-replica model, pooled per-replica $n^*$ gating eliminates collapse at all rates.


### Self-Induced Livelock in LLM Agent Harnesses
**Authors**: Xin Xu, Yuxiang Liu, Yang Liu, Jiayu Lu

**Published Date**: 2026-12-17

**Updated Date**: 2026-12-17

**PDF Url**: [2612.29384v1](https://arxiv.org/pdf/2612.29384v1)

**Abstract**: A coding agent can read the right files yet never see them together. Its harness calls the language model and runs its tools. To shorten the conversation, the harness replaces older messages with a summary. This compaction can discard a file the model needs. Reading it again can trigger another compaction that discards a different file. We replaced the model with a script that reads missing files and acts as soon as they are present. We call a cycle that traps even this script a self-induced livelock. Our analysis shows when a summary's list of completed steps leaves too little space for the next step. From harness code and request sizes measured in a calibration run, we predicted which settings would let the script finish. Predictions registered before testing new file counts or sizes matched 60 of 62 outcomes. We reproduced loops in six released harnesses at selected settings. Four kept looping until our timers expired (180 seconds in the pi harness). The other two hit limits on agent steps or retries after oversized requests. In one run the Hermes harness sent 132 million input tokens (word fragments) without a result. Our monitor looks for new text from unseen tool calls or writes with a new combination of tool and arguments. On held-out settings it stopped all 48 scripted loops. It let all 48 control runs finish. It forwarded 86.8% to 99.8% fewer tokens on loops than unguarded runs. Separately, we varied the size at which pi compacts. The reference was pi's size estimate after the script's last read. GPT-5-mini looped until stopped in 11 of 40 runs below that reference and none of 40 above it. Across 20 harnesses, a language model classified 2,452 of 6,011 issue reports as loop-related. Their share of all issues more than doubled from 2025Q1 to 2026Q3. After each of 46 changes to loop limits with at least three weeks of follow-up, users reported the targeted loop type.


