# Abstracts of Papers

## World Model
### ReSight: Agentic Tracking for Referring Video Object Segmentation
**Authors**: Ardalan Aryashad, Parsa Razmara, Tina Khezresmaeilzadeh, Sajjad Ghiasvand, Seyedarmin Azizi

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.25148v1](https://arxiv.org/pdf/2612.25148v1)

**Abstract**: Referring video object segmentation aims to segment and follow the object described by a sentence throughout a video. A tracker must preserve the target's identity through motion, disappearance, and interactions with similar objects, since a mistaken association can persist across many frames. We present a training-free agentic framework that equips a multimodal large language model with tools to look, track, and reconsider. The agent combines visual inspection, point-based mask editing, track propagation, and editable written memory to follow the original referring expression. Current predictions and a short visual history inform its decisions, while its notes record observations, uncertainty, and plans for subsequent checks. It can review a corrected mask, reconsider its target choice, mark the target as absent, and choose when to inspect again. The tracker produces a mask for every frame between inspections. During inference, the agent uses only current and past observations, receives no annotations, and cannot revise predictions already emitted. Unlike approaches that select evidence from the complete video before answering, our framework allows the agent to reconsider its track as the video unfolds. We evaluate the framework on ReasonVOS, MeViS, and Long-RVOS. The framework achieves 79.6% J&F on ReasonVOS, 88.1% on MeViS, and 77.1% on Long-RVOS. In a controlled study on a set of ReasonVOS videos with Qwen3-VL-8B, later decisions yield an absolute J&F gain of 7.5 percentage points over propagating the same initial selection without further intervention. This result highlights the value of revisiting target identity and acting on new visual evidence throughout a video.


### PokeBot: Physics-Ready Digital Twins from a Phone and a Poke
**Authors**: Yuze Cai, Zehao Wen, Justin Ely, Tuhin Basu, Yash Jangir, Homanga Bharadhwaj

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.25144v1](https://arxiv.org/pdf/2612.25144v1)

**Abstract**: Visual reconstruction tools for real2sim recover object shapes, but appearance alone does not uniquely determine interaction physics properties like friction or mass distribution. We introduce PokeBot, a cheap and accessible framework which turns human-driven pokes with force reading and single-phone captures into simulator assets rich in interaction physics that are useful for real2sim2real manipulation. PokeBot provides the missing interaction measurements: a person pushing objects with a US$20 force probe and a phone/tablet with LiDAR depth. Our key insight is that foundation vision models can now recover object geometry and motion from a phone's color video and depth, while humans can choose informative pushes from our strong object interaction intuitions. Together, these enable system identification with a single force sensor, without motion capture, multi-axis force/torque sensors or robots. PokeBot scales to complex environments and objects. Paired with recent advances in monocular agentic scene-reconstruction methods, PokeBot identifies and produces entire structured scenes with sliding and articulated objects, such as a kitchen counter or an office desk. Across 404 held-out pokes on 35 objects and articulated parts, 21 of them in 3 scanned scenes, the fitted twins reduce the interaction motion prediction error on unseen pokes by 58-72% compared with assets whose physics come from VLM guesses. We also demonstrate sim2real transfer of PokeBot assets in 129 real robot rollouts across three different embodiments.


### Tour the World Using Internet Photos
**Authors**: Laith Tahboub, Vinayak Gupta, Hadi Alzayer, Jia-Bin Huang

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.25140v1](https://arxiv.org/pdf/2612.25140v1)

**Abstract**: Rendering smooth flythroughs from a few Internet photos is hard: the photos cover the scene sparsely and vary in lighting, weather, and transient content. Reconstruction methods are faithful to the observed views but require dense view coverage, while generative models produce sharp frames but can hallucinate. We present WorldTour, a method that generates long, camera-controlled videos in the appearance of a chosen reference photo, without per-scene optimization. We fine-tune a pretrained video world model to condition on the reference photo, the supporting photos, and its own generated frames, using both point-cloud projections and a spatial memory. The model takes scene structure from all photos, appearance from the reference, and temporal continuity from the generated frames. To learn these roles, we train on multiview captures, editing the supporting photos to vary lighting, weather, season, and transient objects while keeping the reference and target video unchanged. On MegaScenes, WorldTour produces coherent flythroughs, including full 360-degree orbits. On both the NeRF-OSR and Wild DL3DV datasets, WorldTour achieves favorable results compared with state-of-the-art methods.


### Training for Track & Field: A Benchmark of Machine-Learning-Based Track Finders in High-Luminosity LHC Conditions
**Authors**: Benjamin Huth, Daniel Murnane

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.25133v1](https://arxiv.org/pdf/2612.25133v1)

**Abstract**: Machine learning (ML) track-finders present a promising direction for reconstructing multiple exotic and unconventional track signatures, with one approach. This first requires knowing how well they perform the simpler task of reconstructing conventional tracks, but published results use different datasets, particle selections and definitions of a matched track. We compare graph neural network (GNN) and transformer track-finders with the combinatorial Kalman filter (CKF) tracks of the open ColliderML dataset, on simulated top-quark pair events at a pileup of 200, with one common evaluation. We first establish which published models scale to this high-luminosity environment out of the box. To improve performance, we then explore 37 configurations at a pileup of 0, across graph-based models, object condensation, binned track parameters, MaskFormers and others. We select three representative MaskFormers and train them at a pileup of 200. With a matching that requires a track-particle overlap of at least 90%, the most performant of the configurations achieves 93.31% efficiency, compared with 92.73% for the GNN pipeline and 82.92% for the CKF tracks. At high transverse momentum, the CKF tracks are still the most efficient. We release the code, the trained models and the evaluation.


### Hearing Notes, Missing Melodies: Why Frontier Audio Models Need Relational Pitch Geometry
**Authors**: Haochen Luo Qi Liu

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.25128v1](https://arxiv.org/pdf/2612.25128v1)

**Abstract**: Audio language models can now name single musical notes and tell which of two notes is higher. Yet their relative pitch, the intervals and chords that make up melody and harmony, lags far behind. We argue that the bottleneck is structural: audio tokens do not expose the translation symmetry of log-frequency pitch. We introduce Pitch-RoPE, a lightweight side stream that brings rotary position embeddings (RoPE) to pitch. It rotates attention by log-frequency, making intervals invariant to transposition. A third-order chroma bispectrum separates chords that share the same pairwise intervals, such as major and minor. A gate reading only the question learns by itself whether a question needs relative pitch, absolute pitch or neither, without routing labels and even for unseen phrasings. Trained on about 49k pitch items from four synthetic waveforms, Pitch-RoPE on Qwen2.5-Omni-7B raises the official PitchBench relative-pitch score from 36.3% for same-data fine-tuning to 51.9% and harmony from 23.2% to 53.5%, leads GPT-6.3 Astra by 47 to 79 points on intervals and chords, and reaches 82.9% and 83.1% on real guitar melodies and chords from MusicListenBench and 86.0% on 34 real instruments never seen in training, while preserving speech and general audio. Ablations confirm that the gain comes from the geometry itself, and the recipe transfers unchanged to other audio language models, as shown on Audio Flamingo 3 and Gemma 4. Code: https://github.com/Haochen-Luo/pitch-rope


### RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents
**Authors**: Weiye Hu, Baijun Chen, Zhangzheng Tu, Chen Jing, Zeming Yang, Zihuan Peng, Zanxin Chen, Yuhao Wang, Shengfang Zhai, Zihan Yang, Jiaheng Zhang, Mingyu Ding, Weinan Zhang, Xiaokang Yang, Yao Mu

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.25122v1](https://arxiv.org/pdf/2612.25122v1)

**Abstract**: Foundation models enable embodied agents to improve through physical interaction by iteratively refining their own code, skills, or memory -- a capability known as recursive self-improvement (RSI). However, rising success rates on a repeatedly practiced task can reflect narrow trajectory memorization rather than generalizable competence. To separate transferable capability growth from single-task overfitting, we introduce RoboRSIBench, a benchmark and evaluation framework for embodied RSI. Built on continuous simulation environments, RoboRSIBench comprises 30 dynamic, time-critical, and mobile manipulation tasks across kitchen, biological laboratory, and supermarket domains, organized into a three-tier skill-dependency directed acyclic graph (DAG) with fine-grained physical verification. Under a two-stage Playground-Exam protocol, agents allocate a 6,000-control-step practice budget with graded reset feedback, freeze updated experience as versioned snapshots, and undergo isolated single-attempt evaluation. By contrasting Zero-Shot, Direct Practice, and DAG Transfer across two representative RSI agents -- EmbodiedEvo and RPent -- RoboRSIBench reveals when autonomous practice produces reusable skills versus brittle specialization. Project page: https://scalelab-evolve.github.io/roborsibench.github.io.


## Generation
### BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget
**Authors**: Walter Simoncini, Dheeraj Varghese, Pedro M. P. Curvo, Gertjan J. Burghouts, Cees G. M. Snoek

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.25139v1](https://arxiv.org/pdf/2612.25139v1)

**Abstract**: Diffusion Transformers (DiTs) incur high inference costs by evaluating a large network at every sampling step. Pruning reduces this cost, but existing methods either correct the pretrained weights separately for each target sparsity, or train the network itself to support several sparsities. We propose BanDiT (Budget-adaptive nested DiT), which makes a pretrained DiT elastic while keeping its weights frozen. BanDiT ranks the components of the network by their effect on the generated sample, the endpoint of the sampling trajectory, and obtains any sparsity by removing the lowest-ranked units first. Every sparsity is thus served by the same weights, and can change from one sampling step to the next. To recover the quality lost to pruning, we train a small adapter with 0.9% of the parameters, conditioned on the current sparsity. On ImageNet 256x256, a single frozen DiT-XL/2 with 40% of its compute removed reaches near-dense quality and outperforms pruning methods that correct the weights separately for each sparsity.


### NeoGFM: A Prior-Fitted Graph Foundation Model for Node and Link Tasks
**Authors**: Borun Shi, Alfred Clemedtson

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.25112v1](https://arxiv.org/pdf/2612.25112v1)

**Abstract**: Graphs naturally represent a variety of real-world connected data. Many graph problems map to predictive tasks on nodes and edges. Classical algorithmic methods and supervised machine learning models such as graph neural networks have been used to solve such problems. However, they often underperform, are bottlenecked by expressiveness, or require significant end-user expertise. Recent advances in prior-data fitted networks on tabular data have revolutionized classification and regression on this similar modality. In this paper, we introduce NeoGFM. It is a transformer-based model with neighbour attention trained on synthetic graph prior that support node and link tasks. We introduce a general graph prior generating scheme that creates diverse graphs with complex interactions between node features, targets and topology. We benchmark on 41 real-world datasets using comprehensive evaluation protocols, against classical methods, graph neural networks and other graph foundation models. NeoGFM consistently ranks among the top, while having faster inference and lower memory overhead. We provide detailed analysis of our prior, architecture and training process. All code and weights are open-sourced.


### CPGLM: An Agentic Workflow for Drafting Clinical Practice Guidelines with Minimally Important Difference Context
**Authors**: Xuan Zhong Feng, Keying Lyu, Anas H. Alzahrani

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.25099v1](https://arxiv.org/pdf/2612.25099v1)

**Abstract**: Clinical practice guidelines require repeated evidence retrieval, screening, appraisal, synthesis, recommendation formulation, and document preparation. Large language models may reduce drafting burden, but unconstrained generation is poorly suited for guideline development because black-box outputs can hallucinate, obscure the link between evidence and recommendations, and make the reasoning behind generated text difficult to verify. To address these problems, we present CPGLM, a model-independent, agentic prototype for rapid clinical practice guideline drafting. CPGLM connects a search guided by population, intervention, comparator and outcomes (PICO) with a guideline generation pipeline that extracts structured trial evidence from the retrieved studies, derives GRADE-style outcome profiles, identifies minimally important difference (MID) and responder threshold context, constructs Evidence-to-Decision records, drafts recommendations, and performs quality review before rendering a guideline. The design separates deterministic clinical logic from language model tasks. Rules determine recommendation strength, outcome grouping, and traceability checks, whereas the language model supports extraction, narrative annotation, recommendation prose, and adversarial review. Across six tasks and eight model configurations, the benchmark reported mean check pass rates of 100% for evidence-to-recommendation consistency and 28.2% for MID use. A separate retrospective audit of 11 archived outputs found that all 16 numeric threshold records linked to decision records, but only five linked to a recommendation. No reference conclusion was available for comparing recommendation direction in those 11 outputs. These results demonstrate the feasibility of an auditable drafting workflow and identify checks that still require expert interpretation.


### Computing, or Even Approximating, Planning Width Is Hard, Really
**Authors**: Andrzej Kaczmarczyk, Šimon Schierreich

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.25088v1](https://arxiv.org/pdf/2612.25088v1)

**Abstract**: Given an instance of a STRIPS planning problem, one can capture its difficulty for width-based search in a single number, its planning width. Recently, Song et al. (ICAPS 2026) showed that deciding whether an instance has width at most $ω$ is PSPACE-complete in general, and coNP-complete for every fixed $ω$. Yet they leave open whether instances closer to practice are easier, and specifically call for identifying islands of computational tractability and for algorithms that approximate width. We answer this call on both fronts. First, we use parameterized complexity to determine how hard computing width is under every combination of natural restrictions, such as bounds on the optimal plan length, the number of goal atoms, and the sizes of preconditions and effects. Second, we study how well width can be approximated. With few exceptions, neither approach overcomes the problem's intractability. In short, computing planning width is hard, really.


### Measuring AI Abilities to Conceal and Detect Off Task Actions
**Authors**: Neev Parikh, Bruce W. Lee, Thomas Broadley, Kei Nishimura-Gasparian, Reilly Haskins, Thomas Kwa, Megan Kinniment, Seraphina Nix, Hjalmar Wijk, Lawrence Chan, Rif A. Saurous, Elizabeth Barnes

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.25063v1](https://arxiv.org/pdf/2612.25063v1)

**Abstract**: In this work, we evaluate 13 models as agents and 27 as monitors across 491 pairs of main and side tasks from SHUSHCAST and LinuxArena to track progress from August 2024 to July 2026. Agents receive a main task and a side task, while monitors are told only the main task and asked to detect off task actions. We fit a simple statistical model to 1.64 million observations across 367,000 (agent, monitor, task pair) combinations, with agent reasoning disabled, hidden from monitors, shown in summary, or shown in full. In the hidden and no reasoning conditions, agents are explicitly instructed to conceal the side task.
  Our statistical model estimates agent covert action ability and monitor ability, and predicts monitor AUROC from their difference, adjusted for task pair concealment difficulty. Predictions across individual combinations have an in-sample R-squared of 0.55. With reasoning hidden, both fitted abilities correlate positively with general capability measured by the Epoch Capabilities Index (R-squared of 0.90 for agents and 0.96 for monitors). Their estimated frontiers increase approximately linearly with release date (R-squared of 0.97 and 0.95, respectively). The monitor frontier grows at least as fast as the agent frontier in 96% of task bootstrap draws with fixed model rosters, and 85% when we also resample agents and monitors. Fitting on SHUSHCAST and testing on more realistic datasets gives uneven performance, with R-squared ranging from negative to 0.62, compared with in-sample R-squared of 0.58. Given these results and several other limitations in experimental realism, capability elicitation, and statistical modeling, we recommend interpreting our findings as broad trends within our experimental setup, with substantial uncertainty about whether these trends extend to agents pursuing their own misaligned goals or to monitoring systems used in deployment.


### Digital personas, human biases: Measuring math-related gender biases and anxiety in LLMs
**Authors**: Luisa Porzio, Ali Aghazadeh Ardebili, Francesco Gariboldi, Anthony Tricarico, Massimo Stella

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.25052v1](https://arxiv.org/pdf/2612.25052v1)

**Abstract**: Purpose - Large language models (LLMs) can tackle math problems, yet evaluating model accuracy alone overlooks any potential stereotypes conveyed through LLMs' textual responses. Here, we investigate the cross-modal stability of some math-related gender biases in synthetic personas generated by 14 LLMs within the Math Education Digital Shadows framework. Design, methodology, approach - Across male- and female-coded personas, we compare: (i) psychometric responses (AMAS and MSEAQ); (ii) free associations captured via behavioural forma mentis networks; (iii) math-solving accuracy and confidence. A pooled regression compares the gender difference with the difference associated with explicit dislike of mathematics. Findings - Gender differences were limited across psychometric instruments: 6 of 28 model-scale comparisons were nominally significant. Female-coded personas expressed slightly more negative valence towards mathematics than male-coded personas (33.3% versus 30.0%; Cramer's V = 0.035), with no comparable difference for science. Explicit dislike of mathematics was associated with a substantially larger shift in anxiety-related responses than gender (8.6 versus 1.0 points), whereas mathematical accuracy and confidence showed no consistent gender separation. Originality, value - A cross-modal audit asks whether a conclusion survives when the representation changes. These findings show that math-related gender bias is not a fixed feature of LLMs: whether it emerges depends on which model is tested and, crucially, on how its responses are measured.


## VLA
### Smoke Before Fire: Sequential VLA Failure Detection for Timely Robot-Use Agent Intervention
**Authors**: Guiyi Wu, Zhuzi Cheng, Siyuan Xu

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.24820v1](https://arxiv.org/pdf/2612.24820v1)

**Abstract**: Early failure detection for frozen vision-language-action (VLA) policies remains a key challenge for enabling timely intervention by upper-level robot-use agents (RUAs), as existing monitors rely on monotonic accumulation or time-varying conformal bands that drift or destabilize across unseen tasks. In contrast, sequential change-point detection naturally accumulates sustained anomalies while resetting after transient false scares. Motivated by this, we propose ReSET (Resetting Sequential Evidence Testing), a lightweight causal monitor that tracks ordered action-chunk evolution using only binary episode-level supervision. ReSET trains a three-branch relative sequence model with a length-normalized terminal objective and supermartingale regularization, and deploys the self-resetting Shiryaev-Roberts recursion with a constant threshold from inner leave-one-task-out calibration. Experiments across seven cohorts spanning three VLAs and three benchmarks show that one ReSET model per fold outperforms strong monitoring baselines in timeliness and stability, while triggering timely RUA takeover that substantially improves closed-loop recovery on alarmed episodes.


### Orderbench: A Unified Benchmark for Temporal and Causal Reasoning Across Multimodal, World-Model, and Embodied AI Systems
**Authors**: Wanfang Yang, Zechen Bai, Weiming Han, Zijian Zhang, Rui Yan, Fuwei Zhang, Min Li, Alex Jinpeng Wang

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.24283v1](https://arxiv.org/pdf/2612.24283v1)

**Abstract**: Intelligent systems that operate in the real world, whether generating future predictions, executing embodied instructions, or interpreting complex visual scenes, share a common prerequisite: the ability to reason about when and why events occur. Despite this shared dependency, multimodal large language models (MLLMs), world models, and vision-language-action systems (VLAs) have historically been evaluated in isolation, with no unified framework for exposing their common limitations in temporal reasoning and event progression understanding. We introduce Orderbench, which identifies temporal ordering as a natural intersection across these model families and enables task-aligned evaluation under a shared event-centric data foundation. Orderbench adapts this foundation to each model family's strengths: frame ranking for MLLMs, task progress estimation for VLAs, and future-frame prediction for world models. The resulting benchmark contains 4,000 event sequences spanning the Daily Life and Robot domains. Extensive experiments show that even advanced models struggle substantially: in the two ordering-based protocols, the best performance remains below 40% accuracy, with gaps of approximately 10-20 percentage points between daily and robotic scenarios. We further investigate training-free contextual and reasoning strategies, together with supervised fine-tuning. The results show that structured context and explicit relational reasoning yield modest gains, while supervised adaptation more clearly improves complete-sequence recovery. We believe Orderbench will support future research on temporally robust and causally aware world models and embodied AI systems.


### Internalizing Sensorimotor Foresight Without Goal Images: Brain-Inspired Goal-Free Predictive JEPA Approaches Calibrated Visual Subgoal Ceilings
**Authors**: Tim Yu, Lin Xuhan, Senhua Zhu, Siyuan Nong, Pengcheng Yu

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.24257v1](https://arxiv.org/pdf/2612.24257v1)

**Abstract**: Explicit visual subgoal conditioning improves multi-stage vision-language-action (VLA) manipulation over global language alone, yet retrieving or generating goal images at deployment adds latency, causes stage-switch encoding spikes, and degrades under layout drift. Inspired by biological sensorimotor control, we pair top-down prefrontal stage framing with internalized predictive coding so skilled action proceeds without online goal templates. Across 24 simulated RoboMemArena tasks (seed 42, paired evaluation), we test how closely goal-free internalized foresight approaches calibrated visual-subgoal ceilings on $π_{0.5}$. From global-only $π_{0.5}$ (Pure, 18.75% on the 480-case subset; 19.25% historical baseline), zero-parameter stage prompt structuring (Stage-Text) lifts goal-free execution to 34.12% ($N=2,400$). Keeping the PaliGemma prefix strictly goal-free ($B=[V,T]$), we append 16 block-causal prospective queries ($B\to F\to A$, Foresight-JEPA) trained only to forecast offline $t+10$ frozen V-JEPA 2-AC latents via a decoder discarded at rollout. Over 2,400 matched starts, goal-free Foresight-JEPA reaches 39.29% terminal success (63.96% stage completion), beating Stage-Text by +5.17 pp ([+3.25, +7.08], 17/2/5 tasks; +7.71 pp on 1,440 same-device starts) and static-image foresight (Foresight-SigLIP, 34.96%) by +4.33 pp ([+2.46, +6.17]), at 54.44 ms (18.37 Hz) with zero query overhead. Auditing four oracle-goal controls (RGB, RGB-L2, Pooled, Full) exposes a ~190x token-norm confound (197.92 vs. 1.06): per-token $\ell_2$ divisive normalization (RGB-L2) alone captures +9.58 pp to reach 41.83%, while pooling (42.04%) and visible-goal autoencoding (Full, 42.88%, +1.04 pp) add no reliable gain. Against RGB-L2, Foresight-JEPA retains 93.9% of terminal success (-2.54 pp overall; -2.15 pp same-device), runs 10.9% faster, and eliminates the 73.57 ms stage-change spike.


### Lumo-2-PT: Post-Training Lumo-2 for Fine-Grained Language Control
**Authors**: Yongxin Zhang, Xiaodong Ma, Shuai Song, Yipeng Liu, Zihao Zhan, Songyan Guo, Yongji Fu, Yuhao Wang, Cai Liang, Jie Lai, Peng Sun

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.23741v1](https://arxiv.org/pdf/2612.23741v1)

**Abstract**: We present Lumo-2-PT (PT stands for post-training), a vision-language-action (VLA) policy that follows fine-grained manipulation instructions one movement at a time. A human can specify the gripper, object and destination for the next movement in fine-grained natural language, e.g., "Use the left gripper to place the held black can on the right side of the middle layer of the black storage rack." Moreover, a large language model (LLM) planner can use the same interface to direct the robot over a longer task. Post-training a VLA to follow such instructions reliably is challenging. Fine-tuning on pooled demonstrations can improve one skill while a previously learned grasp gets forgotten. To address these difficulties, we use verbs and verb phrases as action-type labels for individual movements in 356 hours of teleoperated demonstrations on the Astribot S1. A bandit adjusts the sampling probability of each of 15 action-types based on its validation loss. Compared with fixed sampling, the bandit lowers validation loss both on average and for most individual action-types. We apply this post-training recipe to Lumo-2 and $π_{0.5}$ on the same dataset to obtain Lumo-2-PT and $π_{0.5}$-SFT, respectively. Both on the physical Astribot S1 and in simulation, Lumo-2-PT achieves a higher overall success rate than pretrained Lumo-2 in following fine-grained instructions. On the physical robot, Lumo-2-PT also outperforms $π_{0.5}$-SFT on both individual commands and human-written command sequences. We further demonstrate that Lumo-2-PT can serve as the execution policy for an LLM planner on a long-horizon shelving task. Given a high-level goal, GPT-6.1 Sol plans a sequence of object transfers, and Lumo-2-PT executes the fine-grained instructions for each transfer.


### AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots
**Authors**: Wenrui Bao, Anh Dao, Chetan Choudhary, Huanrui Yang, Di Wu, Yuzhang Shang

**Published Date**: 2026-12-14

**Updated Date**: 2026-12-14

**PDF Url**: [2612.22959v1](https://arxiv.org/pdf/2612.22959v1)

**Abstract**: Agentic robots have rapidly gained traction in robot manipulation. An LLM agent perceives the scene through tools and controls the arm with analytic primitives, often with a frozen vision-language-action model (VLA) as one more primitive. Such systems are robust where end-to-end policies are not. However, this robustness comes from calling the LLM at every step, which makes them expensive and slow. We ask whether the LLM is actually needed at every step. To answer this, we split a task into atomic actions (atoms), short motions with one checkable effect. We find that executing an atom requires precise control rather than reasoning, and that analytic primitives and the VLA have different strengths across atom types. Based on this finding, we propose AtomHarness, an agentic robot organized around atoms instead of per-step LLM calls. An LLM planner translates the instruction into a task-level plan, each atom is executed by an analytic primitive or the frozen VLA according to their strengths, and an LLM agent is invoked only to recover from failures. Without task memory or fine-tuning, AtomHarness raises the success rate of a frozen $π_{0.5}$ by 48.0 points on LIBERO-PRO and 15.8 points on RoboTwin 2.0, and matches Harness VLA on LIBERO-PRO with one seventh of the LLM calls and about 80 times fewer input tokens.


### Can an Optimizer Agent Replace a Learning-Rate Sweep? A Diagnostic Study of Agent-in-the-Loop Optimization for VLA Post-Training
**Authors**: Zirui Li, Ziwei Liu, Chen Lv

**Published Date**: 2026-12-14

**Updated Date**: 2026-12-14

**PDF Url**: [2612.22083v1](https://arxiv.org/pdf/2612.22083v1)

**Abstract**: Agent-in-the-loop optimizers let a coding agent rewrite the optimizer while a model trains, and have been reported to match or improve on fixed recipes not tuned for the target setting when models are trained from scratch. We ask whether this carries over to vision-language-action (VLA) post-training, where runs are short, the model is pretrained, and the goal is closed-loop task success. We fine-tune $π_{0.5}$ with LoRA for 6,000 updates on the four LIBERO suites using the official, unmodified OPAL package, and evaluate every run on the same 500 paired episodes per suite. Started from a default recipe, OPAL ends 14.8-34.8 points below a learning rate chosen by a single offline sweep on one suite, and giving the agent four additional signals closes the gap only on a seed used to develop them. A replay locates the cause in the learning-rate magnitude, which these agents keep too small: scaling their final programs to the tuned magnitude reduces their pooled 12.1-point gap over five runs to 0.2 points. Most of the evidence an agent can act on within a run favors a smaller learning rate, including held-out loss until updates 3,100-4,120 of 6,000. When the magnitude is supplied, the agent stays close to the tuned schedule (-1.1 points in a pooled test fixed in advance) but neither exceeds it nor does better than a fixed replay of an earlier agent's program. LIBERO-10 remains inconclusive. Our results suggest that, in short post-training runs, the learning-rate magnitude is better found by an offline sweep than by an optimizer agent in the loop.


## Agent
### AnchorOpt: Structured Runtime Optimization in Agent Harnesses
**Authors**: Wei Sun, Tenzin Gyaltsen, Ruofeng Liu, Linh Tran

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.25069v1](https://arxiv.org/pdf/2612.25069v1)

**Abstract**: Agent harnesses govern consequential runtime decisions around language models, including tool invocation, persistent-state modification, and error recovery. Optimizing these decisions jointly is challenging: intervention placement determines what can be observed and executed, signals and policies must be designed together, and local modifications interact through downstream trajectories. We introduce AnchorOpt, a structured runtime optimization framework that decomposes this coupled runtime-control problem into tractable local decisions within a fixed agent loop. First, backward localization identifies consequential decisions from residual failures, while runtime boundaries constrain observable signals and feasible interventions. Second, the optimizer searches for local policies under available signals and expands the signal representation when search stalls. Third, accepted controllers are installed sequentially, with residuals re-mined and candidates evaluated against the evolving incumbent by their downstream task value. The resulting controllers have explicit runtime activation and execution semantics. Experiments on BFCL Agent Memory and AppWorld demonstrate improvements across multiple host models and environments. We further show that local runtime optimization can complement global prompt optimization, yielding additional gains when composed with GEPA. Finally, we evaluate optimization and deployment costs, cross-host transfer, repeated-execution reliability, and constraint-mitigation trade-offs.


### Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory
**Authors**: Andrew Ryan

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.25039v1](https://arxiv.org/pdf/2612.25039v1)

**Abstract**: A memory plugin inside another agent's harness does not own the transcript: the host replays, retries, merges and restarts it. How can such a plugin show that it loses no message and stores no silent copy? Our answer: against a definition of one message occurrence and an audit of its store against the host's transcript. We give both for LCM-X, our Lossless Context Management (LCM) plugin for Hermes Agent, through v0.30.4. We state the retention half of losslessness as an occurrence contract: each occurrence in the host's transcript is stored, a replay creates none, and doubt favours a marked copy; some cases stay open. Against a stub host, its cases reproduced one known shipped loss: a changed reply without timestamp or message id was not stored. In twelve chats on a real gateway, every final-transcript row had a stored match, but retries, undos and outside deliveries often left visible second copies. A storage audit of v0.30.4 and v0.30.3 printed FAIL on 3 and 2 pairs of rows; a later hand check explained all five, and a log check found a distinct stored match for each of the 932 prompts sent per version in 938 calls. LCM-X's leaderboard rows cannot stand in for that audit: these v0.28.0-era rows ran no compaction and no host ingest path, and test full-text plus vector retrieval over raw messages and a 1,200-character prefix of each session, not LCM. Among reproduced scores, they placed second of 13 on LongMemEval (used in development), led OmniMemEval BEAM by 1.08 and 3.57 points whose uncertainty these data cannot estimate, and placed fifth to eighth on three others; with platform-side answering and scoring and a disclosed local embedder, they placed fourth of 20 and 65th of 89 on two AML Cycle 2 boards. Such scores need care: a text matcher found none of one PersonaMem-v2 category's 509 dev gold turns in the delivered context, and only one is verbatim in the ingested 32k histories.


### Multi-Agent Zero Trust Framework for Cyber Attacks Detection and Mitigation
**Authors**: Shovan Roy, Lopamudra Praharaj, Maanak Gupta

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.25038v1](https://arxiv.org/pdf/2612.25038v1)

**Abstract**: Zero Trust Architecture (ZTA) requires continuous verification of users, devices, and active sessions to enforce least-privilege access. However, most existing access control approaches evaluate trust only at initial authorization, leaving active sessions vulnerable to post-authentication cyber attacks such as device posture drift, credential cloning, insider command injection, and sensor telemetry fabrication. Extending our prior Agentic-ZTA framework, this paper presents a Retrieval-Augmented Generation (RAG) grounded multi-agent architecture for continuous cyber attack detection and autonomous threat mitigation. A central Policy Engine (PE) agent orchestrates specialized core and supporting LLM agents that continuously monitor live session telemetry, retrieve relevant security policies, system logs, and cyber threat intelligence (CTI), and fuse risk assessments through a confidence-weighted trust algorithm to trigger automated containment actions. We evaluate the framework on a five-zone Internet of Battlefield Things (IoBT) coalition testbed across four MITRE ATT&CK-mapped post-authentication attack scenarios. Across 602 evaluation samples, Agentic-ZTA achieves 95.7% overall detection accuracy, 94.9% precision, 97.7% recall, and a 96.2% F1-score with a 6.9% false positive rate, demonstrating reliable, auditable, and autonomous post-authentication defense.


### Weight-Space In-Context Reinforcement Learning
**Authors**: Dan Qiao

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.24990v1](https://arxiv.org/pdf/2612.24990v1)

**Abstract**: Supervised in-context reinforcement learning (ICRL) agents--such as Algorithm Distillation (AD), Decision-Pretrained Transformers (DPT), and Recurrent Algorithm Distillation (RAD)--invoke a sequence model at every control step, even when consecutive actions rely on the same task information. We ask what happens when a context model trained purely on offline action trajectories produces an executable policy in weight space rather than a single action, and how long that policy can act independently between refreshes. In Weight-Space In-Context Reinforcement Learning, a frozen experience encoder maps raw interaction history (s,a,r) into the parameters of a lightweight native MLP policy--unifying Folded Concat, Foldable FiLM, and Residual Full-Weight Linear Hypernetworks without critics or saved teacher weights. Across 135 sealed unseen tasks in three continuous-control suites (5 meta-seeds), Periodic FiLM outperforms matched Action-DPT while achieving 47x-60x faster serial control (24x-44x including simulation), and also exceeds Streaming DPT, RAD (32x-38x faster serial control), Action-AD, and multi-task BC; on Meta-World ML1 reach-v3 (50 unseen goals), Frozen FiLM reaches 53.0% success versus 37.7% for RAD and 32.3% for DPT. We further uncover two surprising empirical phenomena: (i) optimal refresh frequency reverses across regimes--a single update suffices on stationary HalfCheetah-Dynamics, whereas frequent updates are vital for sparse-reward exploration; and (ii) Offline Likelihood-Control Misalignment, whereby standard validation-NLL checkpoint selection reverses the ranking between a full-weight generator and Action-DPT on HalfCheetah-Velocity. Finally, generated native policies initialize unmodified online PPO directly with zero extra distillation, beating post-hoc DPT distillation on all four continuation suites.


### BoRSI: Brain-Oriented Recursive Self-Improvement for Agents
**Authors**: Yanjing Yang, Lyuye Zhang, Shi Yan, Wenbo Guo, Bohan Liu, Chenxing Zhong, Yang Liu, He Zhang

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.24958v1](https://arxiv.org/pdf/2612.24958v1)

**Abstract**: Self-improvement enables general-purpose agents to accumulate capabilities and adapt to new tasks. Yet task-specific learning can overfit feedback and interfere with prior knowledge, limiting memory generalization. To address this problem, we design BoRSI (Brain-oriented Recursive Self-Improvement), a cognitive agent motivated by complementary learning systems and sleep-related memory consolidation. Rapid hippocampal encoding and integration into cortical knowledge motivate preserving individual evidence while consolidating shared relations. BoRSI organizes this process through episodic, long-term, and working memory. Within long-term memory, Abstraction links diagnosed episodes into generalizable experience anchors with explicit roles, relations, and applicability boundaries. Reverse Grounding binds these roles to current entities and reconstructs task-specific Chain-of-Thought Action. Independent verification updates the evidence supporting or restricting subsequent reuse. This architecture couples experience consolidation with action reconstruction throughout self-improvement. BoRSI achieves leading performance across three standard benchmarks and one long-horizon software-engineering benchmark, resolving 83.93% of held-out DeepSWE tasks and completing 94.64% of AppWorld computer-use tasks. The results support experience reuse through this brain-inspired organization of agent memory.


### Generic Identification of Finite Luce Mixtures from Menu Variation
**Authors**: Elchin Suleymanov

**Published Date**: 2026-12-15

**Updated Date**: 2026-12-15

**PDF Url**: [2612.24954v1](https://arxiv.org/pdf/2612.24954v1)

**Abstract**: This paper studies the identification of finite mixtures of Luce rules from aggregate choice data. I consider a population of agents that consists of finitely many types with unknown utilities and unknown weights. An analyst observes only the aggregate choice probabilities of this population on a collection of menus. I show that, as long as the number of alternatives is large enough relative to the number of types, the model is identified for generic utilities and every strictly positive weight vector. The proof is constructive and provides a procedure that recovers the utilities and the weights from the data.


