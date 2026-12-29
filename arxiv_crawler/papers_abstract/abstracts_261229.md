# Abstracts of Papers

## World Model
### Evo4D: Agentic Evolution of Seen & Unseen 4D Worlds for Video Generation
**Authors**: Shangzhe Di, Zeren Jiang, Junyu Xie, Dima Damen, Andrew Zisserman, Chuhan Zhang, Tengda Han

**Published Date**: 2026-12-28

**Updated Date**: 2026-12-28

**PDF Url**: [2612.45392v1](https://arxiv.org/pdf/2612.45392v1)

**Abstract**: Camera-controlled video generators simulate only what a camera sees. Once objects or ongoing actions leave the view, off-screen dynamics stall, breaking consistency across time and cameras. We trace this failure to state representation: these models passively cache past observations rather than modeling an underlying world, so unseen dynamics cannot progress coherently. We present Evo4D, an agentic framework that represents the world explicitly as an executable 4D scene program in Blender. Given a first frame and a prompt, a coding agent reconstructs the visible 3D scene, extends it into unseen regions, and evolves its dynamics over time through scripted motion and physics simulation. An independent critic agent audits the constructed scene and motion programs against rubrics derived from the inputs, routing failures back for closed-loop revision. Virtual cameras then render the verified 4D scene along target trajectories into proxy videos, which an off-the-shelf video model translates into photorealistic footage with faithful camera control. Because every camera observes one shared 4D world, off-screen events progress continuously in time and synchronized views agree across space. We also introduce GloMo-Bench, a benchmark for out-of-view world evolution under global object motion in single- and multi-view settings. Beyond static object permanence, it evaluates whether off-screen dynamics evolve coherently, requiring subjects that leave the frame to reach expected destinations while vacated regions remain empty. Using only off-the-shelf models, Evo4D achieves state-of-the-art performance, substantially improving task success on STEVO-Bench and the overall score on GloMo-Bench in both settings.


### Reelvolve: Recursively Self-Evolving Code-Video Agents
**Authors**: Merrick Lei, Yujia Zhang, Longbin Ji, Kaifei Wang, Xiaodi Li, Le Wang, Quande Liu, Xi Chen

**Published Date**: 2026-12-28

**Updated Date**: 2026-12-28

**PDF Url**: [2612.45391v1](https://arxiv.org/pdf/2612.45391v1)

**Abstract**: Code-video agents use 3D programs to stage scenes and render proxy videos that guide video foundation models. However, collaboration between code and video models still faces the dual challenges of under-following and over-following. The generated video may deviate from the interaction timing specified in code while faithfully reproducing the proxy video's crude appearance. This makes it difficult to handcraft a general strategy for deciding what code should explicitly control, to what extent, and how to convey these constraints to the video model. Thus, we propose Reelvolve, a framework for recursively self-evolving code-video agents. Reelvolve extends the role of code from expressing creative intent for individual scenes to supporting controlled experiments on video generation and encoding evolvable production strategies shared across tasks. This allows the division of control between code and the video model to evolve with experience. Within a hierarchical program evolution space, the agent uses evidence from its own experiments to choose the granularity of its revisions. It can refine behavioral instructions, develop reusable tools, or restructure workflows to jointly improve scene construction and video conditioning. Through dual inheritance of programs and knowledge, Reelvolve preserves both validated production capabilities and insights gained during exploration. We further introduce CVRSI-Bench to evaluate recursive self-improvement in code-video agents. Experiments show that Reelvolve improves both spatiotemporal control and video quality through evolution. Its overall score exceeds that of the initial agent by 7.1% with MiniMax H3 and 6.0% with Seedance 2.5. Project page: https://reelvolve.github.io/


### Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation
**Authors**: Yu-Yang Sheng, Chang-Hsun Wu, Kuei-Chun Wang, Hung-Kai Chung, Sheng-Yu Huang, Chi-Pin Huang, Yu-Chiang Frank Wang

**Published Date**: 2026-12-28

**Updated Date**: 2026-12-28

**PDF Url**: [2612.45387v1](https://arxiv.org/pdf/2612.45387v1)

**Abstract**: Multi-robot manipulation requires robots to coordinate their actions while reliably performing their individual operations. Existing approaches often face a trade-off between decentralized policies that preserve per-robot controllers but lack global coordination context, and centralized policies that model team interactions but tightly couple coordination with joint action generation. In this paper, we introduce a multi-robot manipulation framework built on the principle of Look Ahead Together, Act Locally. Our method separates coordination from control through a shared predictive Brain and individual Action Experts. Given all robots' observations and a language instruction, the Brain learns a shared prediction of the collaborative future through alignment with future multi-view 3D features, and derives corresponding guidance for each Action Expert. The frozen Brain then guides independently adapted single-robot policies, enabling coordinated action while preserving their modularity. Experiments on RoboFactory and bimanual tasks in RoboTwin 2.0 demonstrate 86.8% and 73.5% average success rates, respectively, consistently outperforming decentralized and centralized baselines while preserving a modular interface that enables individual experts to be replaced without retraining the Brain or other controllers.


### LexA: Scaling Language Model Adaptation Beyond GPU Memory
**Authors**: Woomin Song, JB Kim, Daewon Choi, Saket Dingliwal, Jinwoo Shin, Aram Galstyan

**Published Date**: 2026-12-28

**Updated Date**: 2026-12-28

**PDF Url**: [2612.45385v1](https://arxiv.org/pdf/2612.45385v1)

**Abstract**: Parameter-efficient fine-tuning (PEFT) enables adaptation of pretrained language models, but scaling trainable capacity typically increases GPU memory costs. We introduce LexA, a CPU-backed lexical adapter that scales post-training capacity through a CPU-resident embedding bank coupled with a compact GPU-resident module. LexA selects informative lexical patterns from the adaptation corpus and integrates their embeddings into the frozen backbone through context-dependent gating. Predictable lexical addressing enables early prefetching and fine-grained CPU-GPU transfers, while sparse access and deferred optimizer updates enable efficient training with the embedding bank residing in CPU memory. On a synthetic biography benchmark, expanding the lexical bank from 4K to 128K entries improves QA accuracy from 26.65% to 88.76% while keeping GPU-resident adapter parameters fixed at 10.10M, outperforming BoRA's 71.81% with 43.59M parameters. LexA also improves knowledge acquisition on WikiDYK (33.63% vs. 25.64% for LoRA) and achieves comparable or better performance on downstream tasks. Scaling the CPU-resident bank from 16K to 256K entries maintains nearly constant training throughput with modest GPU memory growth. Code is available at https://github.com/woominsong/LexA.


### PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents
**Authors**: Chongyu Fan, Gaowen Liu, Ramana Rao Kompella, Sijia Liu

**Published Date**: 2026-12-28

**Updated Date**: 2026-12-28

**PDF Url**: [2612.45377v1](https://arxiv.org/pdf/2612.45377v1)

**Abstract**: Enabling robots to perform long-horizon manipulation requires combining high-level visual-language reasoning with low-level control. End-to-end policies, i.e., vision-language-action models (VLAs) and world-action models (WAMs), entangle 3D geometry and kinematics inside their weights and degrade under spatial perturbations. Frontier-model agents incur high API costs and latency. Compact vision-language model (VLM) agents rely on external SAM 3 detectors and auxiliary VLAs, or discretize outputs into coarse step tokens. We introduce PodeRUA, a robot-use agent (RUA) built on code at every stage. Its 2B VLM, PodeRUA-2B, runs without external detectors or frontier models. The agent acts in code: Every turn, PodeRUA-2B writes a Python cell that predicts 2D positions in the camera image and 3D offsets as arguments to harness primitives. The harness has 9 primitives in three modules (state manager, 3D vision solver, and motion controller). It deprojects 2D positions to 3D points, switches between global and wrist cameras, and keeps the code history across turns. Code also writes its training data: Code engines, one per task cluster, convert offline simulator rollouts into multi-turn Python cells without frontier-model calls. Code further accelerates inference: A smaller vocabulary, 8-bit quantization, and code-template-based speculative decoding reduce per-turn latency from 1.17 s to 0.22 s on a single GPU without sacrificing success rate. As a result, a successful episode requires less model inference time (0.6 s) than VLAs such as $π_{0.5}$ (4.1 s). Across 82 tasks, PodeRUA-2B reaches 90.2% success on LIBERO and retains 58.7% on the perturbed LIBERO-PRO suites, where the compared end-to-end policies retain at most 50.0%. On bimanual RoboDojo, it reaches 30.1%, ahead of $π_{0.5}$ (6.9%). On a real Franka arm, it succeeds in 84.4% of trials over three tasks.


### RL Can Be Unscrambled: LLM Checkpoints Show What Was Really Rewarded
**Authors**: Ely Sheikh

**Published Date**: 2026-12-28

**Updated Date**: 2026-12-28

**PDF Url**: [2612.45376v1](https://arxiv.org/pdf/2612.45376v1)

**Abstract**: Developers say what their language models were rewarded for, and outsiders have to take it on trust; even the log can be lost, incomplete or wrong. Copies saved during reinforcement learning hold a second record, and it can be unscrambled. Between two copies, training mixes thousands of responses into one weight change. Each trained response pushes its words up if it scored above average and down if below, so we can separate them again and see what was really rewarded.
  The clearest case: we trained four 30B models on one log claiming twelve penalties and really applied all of them, none, or half. The log cannot tell them apart; the weights got every claim right, 48 of 48. The check held on 8B math full fine-tuning across AdamW, Hybrid Muon, averaged checkpoints and PPO, and broke when Pure Muon updated the output matrix directly. In public runs, weights gave away all 479 hidden steps and, read blind, named the rewarded response in 94% of pairs (against chance on an imitation model). In a sealed test on an unopened 120B run, weights exposed 194 of 200 falsified logs when told where to look, a text judge tuned afterwards exposed 192, and a 25 kB one-bit digest keeping weights private still exposed 193. Without a hint the 120B search failed, yet on twelve online runs a separate language model reading weight residuals separated hidden behavioral rules from clean runs and stated three of six in plain English with no clean false alarms. With LoRA, missing steps do not show, yet rewards do, from a midpoint copy or one pass over the log. Weights can contradict a log, not prove it.


## Generation
### Molecular Dynamics with Universal Hamiltonian Flow Maps Across Chemical Space
**Authors**: Winfried Ripken, Michael Plainer, Gregor Lied, J. Thorben Frank, Max Eissler, Oliver T. Unke, Frank Noé, Klaus-Robert Müller, Stefan Chmiela

**Published Date**: 2026-12-28

**Updated Date**: 2026-12-28

**PDF Url**: [2612.45361v1](https://arxiv.org/pdf/2612.45361v1)

**Abstract**: Machine-learned force fields (MLFFs) have substantially reduced the cost of predicting quantum-mechanical forces, yet molecular dynamics remains limited by the need for sequential femtosecond integration steps. Here, we show that the same static datasets used to train general-purpose MLFFs suffice to train a transferable, large-timestep molecular propagator, without generating reference trajectories. Our approach learns universal Hamiltonian flow maps (UHFMs) by combining instantaneous force matching with temporal self-consistency across integration timesteps. Trained on nearly four million static structures and quantum-mechanical force labels, a single UHFM generalizes across molecular systems, conformations and a continuous range of integration timesteps without per-system fine-tuning. At timesteps of 25fs, our model closely reproduces conformational populations and transition statistics of conventional MLFF simulations and achieves 27x higher throughput than a state-of-the-art MLFF for a system of 192,000 atoms. The same UHFM model captures complex biomolecular processes, including protein-ligand dissociation. By varying the timestep, simulations can automatically fast-forward through metastable states and slow down to resolve molecular events of interest in greater detail. Thus UHFMs enable learning of transferable finite-time dynamics. Our approach opens a scalable path to accelerating long-timescale molecular simulations.


### DSparse: Long-Context KV Retrieval for Parallel Speculative Decoding
**Authors**: Jiakun Fan, Min Xiao, Jiahao Liu, Zhichao Liu, Neiwen Ling, Zhihao Jia, Dimitrios S. Nikolopoulos, Zijun Wei

**Published Date**: 2026-12-28

**Updated Date**: 2026-12-28

**PDF Url**: [2612.45354v1](https://arxiv.org/pdf/2612.45354v1)

**Abstract**: Parallel speculative drafters condition on target hidden states to propose multiple tokens in a single forward pass. As sequences grow longer, caching and attending to the full history of hidden states becomes increasingly expensive. Restricting the drafter to a local window bounds both costs but can exclude earlier passages that recur later in generation. We show that a small subset of target attention heads preferentially attends to positions whose subsequent tokens match the upcoming continuation. This signal is available before drafting begins. Building on this observation, we introduce DSparse, a parallel speculative drafter that augments local hidden-state conditioning with sparse retrieval from the target model's existing key-value (KV) cache. Four attention heads selected offline locate contiguous KV spans. DSparse aligns the rotary positions of the retrieved keys with the upcoming draft slots, allowing each draft layer to attend jointly to its local context and at most 32 retrieved entries per round. Across three target models, DSparse improves greedy mean acceptance length over DFlash 2 by 14.9%-21.2% and single-request decode speedup by 11.5%-19.2%, averaged over six long-context and agentic benchmarks. Our analysis on Qwen3.5-9B shows that accuracy improves most when matching continuations occur exclusively beyond the local window.


### AcceleGrad#: Adaptive Geometry-Aware Acceleration
**Authors**: Hanka Goralija, Francesco Tonin, Kimon Antonakopoulos, Alp Yurtsever, Volkan Cevher

**Published Date**: 2026-12-28

**Updated Date**: 2026-12-28

**PDF Url**: [2612.45328v1](https://arxiv.org/pdf/2612.45328v1)

**Abstract**: Modern neural-network optimizers occupy a three-way design space: online adaptivity, architecture-aware geometry, and acceleration. We introduce AcceleGrad#, an accelerated linear-coupling template that couples an adaptive anchor with a norm-induced sharp, mirror, or linear-minimization geometry branch. The scalar-anchor specialization recovers the accelerated $O(1/K^2)$ rate for smooth convex objectives, while the diagonal-AdaGrad clipped-LMO training variant admits local $μ$-Kurdyka-Lojasiewicz certificates: a generic conservative $O(K^{-1/4})$ rate and, in a SCION cross-entropy regime, a $O(K^{-1/3})$ last-iterate rate to a self-bounded mini-batch noise level. On image classification and language modeling, the training variant improves over Euclidean AcceleGrad and remains competitive with recent non-Euclidean optimizers. Using stochastic gradients directly in spectral oracles also reduces polar-computation time and optimizer overhead in practice.


### Q-PAIR: Questions as Predictions for Acquiring and Integrating Relational Evidence in Symbolic World Models
**Authors**: Aniruddha Chattopadhyay, Ashraf Abdul-Muumin, Kaushik Roy

**Published Date**: 2026-12-28

**Updated Date**: 2026-12-28

**PDF Url**: [2612.45303v1](https://arxiv.org/pdf/2612.45303v1)

**Abstract**: In multi-hop question answering, an agent must combine facts from different passages to answer a user's question. As the agent builds a world model from these passages, its predictions can influence which facts it records. Greater agreement between predictions and recorded facts may therefore reflect better anticipation or more selective evidence acquisition. We introduce Q-PAIR, a framework for learning symbolic world models from successive documents. As a language model builds a knowledge graph, it generates its own open questions about missing information. Each open question predicts that a later passage will supply that information. In Q-PAIR, these questions guide evidence acquisition by identifying which facts to record from later passages. To answer new questions, the model integrates evidence across passages by linking facts that share an entity. The model reads the same 609 news articles twice in publication order, building one graph without access to earlier facts and open questions and another with both. In the first graph, later entries answer the model's questions 2.9 points more often than plausible alternatives about the same entities. In the second, this gap is 7.9 points. Evaluating both sets of questions against the first graph, we find no clear improvement in prediction. This pattern suggests that prior context helps the model identify and record relevant facts. On MuSiQue and 2WikiMultiHopQA, indexing facts by the questions they answer improves accuracy on independently written multi-hop questions. We group similar relations into 12 graph views. When shared entities link the supporting passages, following those entities across views yields more accurate answers than searching each view separately. Together, these findings show how a symbolic world model can use its own questions to guide learning and combine evidence across documents to answer users' questions.


### FastRSI Technical Report: Fast, Non-Intrusive Recursive Self-Improvement on Production Inference Engines
**Authors**: Yifei Wu, Luping Wang, Jiyu Luo, Weigao Chen, Haoran Geng, Wenchao Wu, Rui Zhang, Yonghe Zhang

**Published Date**: 2026-12-28

**Updated Date**: 2026-12-28

**PDF Url**: [2612.45300v1](https://arxiv.org/pdf/2612.45300v1)

**Abstract**: Testing a local edit to a scheduler, memory pool, or GPU kernel on a serving engine costs minutes of cold restarts as workers reload unchanged weights and recapture CUDA graphs. Without a queueing model, coding agents waste GPU trials, while serial host work leaves GPUs underutilized; live patching risks stale graph replay, and replacing the engine breaks upstream compatibility.
  We present FastRSI, a removable closed-loop optimization system for unmodified production inference engines behind a five-method adapter without forks. First, its runtime replaces an engine generation (scheduler, memory pools, and captured graphs) rather than the worker process: native constructors over resident workers, communicators, and weights (R2) rebuild generations in 4.4-8.8 s on SGLang stress suites and 13.6-30.2 s on a 511 GB MoE, while incompatible edits use worker-group replacement (R3) with pre-CUDA staging and weight-vault reuse. Second, RevaFX, FastRSI's internal performance model, replays the engine's unmodified Python scheduler on a virtual clock, pairing FX capacity checks with candidate ranking without throughput vetoes. Third, fresh upstream processes certify promoted artifacts with zero FastRSI dependencies (R4).
  Evaluated with DeepSeek-V4.1-Flash on SGLang and SGLang-Diffusion across RTX PRO 5000, H20, and H800 clusters (plus SGLang/vLLM R2/R3 suites), FastRSI reaches 2.26x the trial rate of serial cold restarts in an 8-candidate replay and lifts certified online throughput by 11.7%-42.9% over cold-restart search across five standard-checkpoint ablations (+6.6% online and +47.7% obs/h on a 4 h, 511 GB MoE run). Promoted artifacts deliver 1.59-3.89x online LLM speedups (up to 5.30x Batch-128) and 1.46x faster Wan2.2 generation with exact RGB frames, beating external baselines by +20.8%-119.4% online in three matched groups and matching within +0.7% (-37.2% TPOT) in the fourth.


### LARGE-TRE: Robot Task Planning with Behavior Trees through Large Language Model Fine-Tuning and Genetic Programming
**Authors**: Azizjon Kobilov, Peizhuo Yu, Jianglin Lan

**Published Date**: 2026-12-28

**Updated Date**: 2026-12-28

**PDF Url**: [2612.45266v1](https://arxiv.org/pdf/2612.45266v1)

**Abstract**: Autonomous robots operating in unpredictable environments need to generate effective task plans quickly. However, automatically producing high-quality plans for complex tasks remains challenging. This paper presents LARGE-TRE, a framework that combines a large language model (LLM) and genetic programming (GP) to generate behavior tree (BT)-based robot task plans from natural-language instructions and improve planning performance through fine-tuning. The framework integrates and automates task-plan generation, evaluation, refinement, collection of high-fitness task plans, and LLM fine-tuning for subsequent tasks. LARGE-TRE is evaluated on simulated mobile manipulation tasks of increasing complexity and compared with baseline methods. The results show that LARGE-TRE generates higher-fitness task plans within seconds, whereas the baseline methods require up to several hundred seconds. Fine-tuning the LLM enables the framework to generalize to more complex, unseen scenarios and to perform reliably under various uncertain conditions. A task plan generated by LARGE-TRE is successfully executed in a physics-based simulation, completing the assigned task.


## VLA
### GameLoop: Recurrent Decision Model for Real-Time Visual Game Control
**Authors**: Jiacheng Sui, Zhongxu Sun, Zhicheng Liu, Wenlin Liu, Ting-Bing Xu, Huilin Deng, Kangning Niu, Junjun Hu, Zhongliang Zhang, Hongyu Pan, Fan Jiang, Mu Xu

**Published Date**: 2026-12-28

**Updated Date**: 2026-12-28

**PDF Url**: [2612.44595v1](https://arxiv.org/pdf/2612.44595v1)

**Abstract**: Real-time visual control requires balancing deliberate reasoning against strict reaction budgets. Existing vision-language-action (VLA) policies face a sharp trade-off: autoregressive controllers suffer serial decoding bottlenecks, whereas fixed-depth parallel policies spend uniform compute regardless of ambiguity. We present GameLoop, a 1B recurrent VLA controller pairing a weight-shared Loop Transformer with a schema-portable, non-autoregressive grouped pointer readout to predict multi-step action chunks in parallel at each loop. High-confidence Loop-1 actions lock individually and guide Loop-2 refinement on remaining uncertain actions via typed cross-loop feedback attention under a decoupled two-update objective. Across all 20 GameDojo games (120 bosses), GameLoop eliminates format errors and runs in 141.9 ms per step on a single GPU, achieving 41.7% Easy Real-time win rate and 62.8% boss progress-substantially outperforming 4B GameDojo-4B across all real-time difficulty tiers and fixed-depth inference. Extending GameLoop to GameLoop-Bench in GTA V provides a preliminary validation of open-world instruction following (31.0% vs. 16.0% task completion rate against Qwen3.8-Max).


### XMan-VLA: Training and Execution Recipesfor Everyday Humanoid Manipulation
**Authors**: Guodong Zhang, Fangyu Sun, Ao Shen, Tengyu Hou, Zhongyuan Liu, Zhengyuan Xie, Yilong Chen, Haonan Li, Yeyan Zhang, Siyuan He, Shoujing Zhu, Zhihui Peng, Chengcheng Xu

**Published Date**: 2026-12-28

**Updated Date**: 2026-12-28

**PDF Url**: [2612.44350v1](https://arxiv.org/pdf/2612.44350v1)

**Abstract**: Adapting a pretrained vision-language-action (VLA) model to a humanoid requires the robot to coordinate its body, identify the requested object, and recover from errors during execution. We present XMan-VLA, a three-stage system for autonomous drink retrieval on the AgiBot X2. First, we align the policy to X2's kinematics using language-conditioned motion data without images. Second, we fine-tune it on robot demonstrations with target-region supervision, action-validity masks, and a kinematic loss. Third, we align action chunks with observation timestamps, incorporate expert corrections through dataset aggregation (DAgger), and train a grasp expert with online reinforcement learning. In X-sim, XMan-VLA with $π_{0.5}$ and ground-truth bounding boxes retrieves the requested drink in 98 of 100 trials, compared with 40 of 100 for direct fine-tuning. Mean completion time on successful trials falls from 24.0 to 12.6 s. To the best of our knowledge, XMan-VLA is the first VLA-based humanoid manipulation system to enter commercial operation at retail kiosks for autonomous drink service. Using online product localization, it operates in more than four cities in China and has fulfilled 98% of more than 10,000 real customer requests without operator intervention.


### PointmapVLA: Scaling Robot Learning with Robot-Centric Pointmaps
**Authors**: Dongyoon Hwang, Dongjin Kim, Byungkun Lee, Kyungmin Lee, Dohyun Lee, Hojoon Lee, Minho Park, Jaegul Choo

**Published Date**: 2026-12-27

**Updated Date**: 2026-12-27

**PDF Url**: [2612.43639v1](https://arxiv.org/pdf/2612.43639v1)

**Abstract**: Vision-language-action models (VLAs) often struggle with precise manipulation because image observations do not directly provide the metric 3D geometry of the physical environment. We introduce PointmapVLA, the first VLA pretrained at scale with robot-centric pointmaps for joint 3D spatial understanding and robot control. Because pretrained VLM backbones lack a prior for interpreting pointmaps, we jointly pretrain on pointmap-augmented robot demonstrations and 3D spatial VQA, supervising 3D grounding, metric localization, and spatial relation reasoning alongside action prediction. To support this pretraining, we construct a pointmap-paired corpus of 210.3K robot demonstrations and 10.7M 3D spatial VQA examples. PointmapVLA achieves 99.0% on LIBERO, 92.4% on LIBERO-Plus, and 78.2% on RoboCasa, outperforming recent state-of-the-art VLAs and WAMs on LIBERO-Plus and RoboCasa. In real-world manipulation, it outperforms all compared baselines on every task, including under unseen target heights, lighting, and camera viewpoints. Project page: https://godnpeter.github.io/PointmapVLA-projectpage/


### From VLA to WAM: Rethinking Hardware Architecture Design for Embodied AI
**Authors**: Zeyu Guo, He Zhu, Yihang Fu, Yilai Chen, Hao Lou, Zihan Liu, Anbang Wu, Han Zhao, Tianrui Ma, Yuhui Hao, Yiming Gan, Yinhe Han, Quan Chen, Jingwen Leng, Yu Feng, Minyi Guo

**Published Date**: 2026-12-27

**Updated Date**: 2026-12-27

**PDF Url**: [2612.43411v1](https://arxiv.org/pdf/2612.43411v1)

**Abstract**: Embodied AI is emerging as a key enabler of intelligent systems that interact with the physical world. As embodied AI evolves from vision-language-action (VLA) models to world-action models (WAMs), an important architectural question arises: which hardware architecture could remain effective as these workloads evolve?
  In this paper, we characterize six VLAs and nine WAMs on two generations of mobile SoCs, Nvidia Jetson AGX Orin and Thor. Despite their diverse inference workflows, both model families exhibit predominantly memory-bound execution due to limited weight reuse in their dominant matrix multiplications. We further reveal that the asymmetric scaling of embodied AI models and hardware architectures is likely to exacerbate this memory bottleneck. Moreover, emerging optimizations that exploit temporal correlations can reduce computation yet increase memory traffic, potentially degrading inference performance. Based on these findings, we revisit four architectural alternatives. We argue that hybrid-bonded 3D integration offers a promising architectural direction for future embodied AI systems by combining high compute throughput with scalable, energy-efficient memory bandwidth.


### Evaluating Real-Time Generalist Gaming Agents Across a Massive Number of Games
**Authors**: Benedikt Schink, Matin Urdu, Arian Urdu, Wayne Chi, Stephanie Milani, Chengshuai Shi, Fei Fang, Chi Jin, Karthik Narasimhan, Kiran Vodrahalli, Seth Karten

**Published Date**: 2026-12-27

**Updated Date**: 2026-12-27

**PDF Url**: [2612.43281v1](https://arxiv.org/pdf/2612.43281v1)

**Abstract**: Agents are rapidly acquiring capabilities towards embodied, real-world tasks where they must act in real-time, leveraging past experience towards use in unfamiliar environments. Video games provide a challenging, human-curated suite of environments. Current gaming benchmarks use popular games, which makes the amount of overlap with frontier models' training data unclear. We introduce Generalist Gaming Agents (GG Agents), a real-time continual learning benchmark consisting of 100 real-time games across more than 10 genres. These games were selected as the hardest games from each genre from a privately curated pool of over 10,000 games whose exact identities we keep private to prevent contamination, combining broad task diversity with the hardest tasks within that diversity. One agent plays a sequence of real-time games given a brief description and keyboard and mouse input. Agents must implicitly balance real-time control and reasoning effort and leverage experience in early games to improve performance on later games, testing continual learning. GG Agents offers support for a wide variety of model types such as VLMs, decision models, and vision-language-action models. We find that state-of-the-art vision-language agents outperform decision models and gaming VLAs overall, with GPT-6.3 Astra and GPT-6.2 Sol significantly outperforming all other models. While the benchmark will remain closed source, an easier version of the benchmark is available on Kaggle (https://generalistgaming.org/).


### MidRobo: Verifiable Data Synthesis and Mid-Training for Embodied Coding Agents
**Authors**: Hengyu Shi, Cuijie Xu, Yaqing Sheng, Junhao Su, Tianyang Han, Zheyan Wu, Lixin Liu, Wenhao Chen, Kai Ma, Xu Yang, Hanyang Ding, Yabing Shi, Jincheng Yu

**Published Date**: 2026-12-26

**Updated Date**: 2026-12-26

**PDF Url**: [2612.43021v1](https://arxiv.org/pdf/2612.43021v1)

**Abstract**: Pre-trained multimodal foundation models excel at visual reasoning and coding, making executable code a natural hardware-agnostic interface for robot control. Yet general pre-training involves no physical robot interaction. Models are rarely trained to map visual observations into closed-loop 3D action trajectories or adapt to execution feedback, leaving a wide distribution gap before physical manipulation. Existing Vision-Language-Action (VLA) models and open-weight robot agents largely rely on teacher distillation or in-domain post-training coupled to target evaluation setups to cross this gap alone, limiting transfer across morphologies and unseen perturbations. We present MidRobo, an embodied mid-training framework that bridges general pre-training and downstream post-training. To turn heterogeneous robot logs into efficient closed-loop supervision, MidRobo compiles trajectories into boilerplate-free, loop-compacted executable Python with a switchable dual-mode reasoning interface. Stripping wrapper boilerplate cuts token overhead and folding smooth free-space motions into standard loops compresses visual round-trips, while contact and recovery phases retain turn-by-turn feedback. Using exclusively public open-source data, we normalize 50 robot embodiments from an ~80B raw pool into a verified 4.45B four-pillar corpus (embodied execution, online failure reflection, spatial and visual understanding, and general code), followed by 0.37B zero-repeat cosine annealing. From a single unified checkpoint, MidRobo performs cross-embodiment manipulation out of the box and improves downstream supervised fine-tuning, selective on-demand reasoning, and online reinforcement learning across unseen perturbations, while strengthening spatial-visual perception without eroding general multimodal understanding.


## Agent
### Constant Share: Compute-Optimal Recursive Self-Improvement
**Authors**: Erfan Darzi, Aliasghar Pourghani, Shahab Rahimirad, Sheng He

**Published Date**: 2026-12-28

**Updated Date**: 2026-12-28

**PDF Url**: [2612.45343v1](https://arxiv.org/pdf/2612.45343v1)

**Abstract**: Self-improving AI systems rewrite their own prompts, code and agents, yet there is no principled answer to when to stop improving and start deployment. Both draw on one total budget of model calls. Across hundreds of logged runs of prompt optimizers, GEPA and HyperAgents, running self-improvement to completion (the full-run baseline) can yield fewer correct answers than the no-improvement baseline. Many loops stop when progress stalls, yet stalled runs gain as much in the next round as runs that just improved. We prove that if versions, the initial one included, arrive in random order, waiting for improvements cannot beat the best fixed number of candidates (proposed rewrites). The best share of calls for improvement is set by the elasticity of accuracy (its percentage gain per 1\% more checks). Given only a range of elasticities, no rule that sees only its own run beats one constant share in the worst case, even if it sees the exact accuracy at every step. Our \emph{constant-share rule} stops improving once 4\% of all calls are spent, without observing scores. With its share set on separate runs and all calls priced alike, its average number of correct answers stays within 1\% of that of the best single share in hindsight at all six total budgets tested, and it beats the no-improvement and full-run baselines and stall-based rules, and both baselines again on new models with longer runs.


### Nearly Minimax Optimal Reinforcement Learning for Two-Player Zero-Sum Linear Markov Games
**Authors**: Xuheng Li, Qiwei Di, Qingyue Zhao, Quanquan Gu

**Published Date**: 2026-12-28

**Updated Date**: 2026-12-28

**PDF Url**: [2612.45316v1](https://arxiv.org/pdf/2612.45316v1)

**Abstract**: We study online reinforcement learning in episodic two-player zero-sum Markov games with linear function approximation, where the transition kernel and the reward function are linear in a known $d$-dimensional feature map. For $K$ episodes of horizon $H$, the best known computationally efficient algorithm has $\tilde{O}(d^{3/2}H^2\sqrt{K})$ regret, which is a factor of $\sqrt{dH}$ larger than the lower bound $Ω(d\sqrt{H^3K})$. In single-agent linear Markov decision processes, this gap has been closed by variance-weighted regression (He et al., 2023; Agarwal et al., 2023), which requires variance weights fixed in each episode to upper-bound the conditional variances of future value-estimation residuals and is commonly realized through monotone value estimates. In Markov games, however, we show that standard equilibrium backups cannot be monotone: tightening the confidence bounds can shift the equilibrium to poorly explored actions and widen the gap between optimistic and pessimistic values, preventing the usual monotonicity argument from certifying earlier variance weights. To overcome this barrier, we propose UE-CCE-LSVI, which computes an *uncertainty envelope* that upper-bounds the value gap in all future episodes. The envelope augments the variance weights so that they continue to bound residual variances across future equilibrium shifts, and is tested at the initial state to trigger full-episode exploration whenever future uncertainty is large. We prove that UE-CCE-LSVI achieves $\tilde{O}(d\sqrt{H^3K} + d^6H^5)$ regret, which is minimax optimal up to logarithmic factors when $K$ is sufficiently large.


### Don't Let the Agent Choose the Evidence: AgentBounds for Preventing Out-of-Scope Actions
**Authors**: Sabrine Ennaji, Daria Smirnova, Maddie Gibbons, Peter Garraghan

**Published Date**: 2026-12-28

**Updated Date**: 2026-12-28

**PDF Url**: [2612.45306v1](https://arxiv.org/pdf/2612.45306v1)

**Abstract**: LLM agents may execute out-of-scope actions: tool calls permitted at the capability level but violating task-specific authorization constraints, whether induced by adversarial manipulation or spontaneous overreach. Policy guards may rely on evidence selected by the agent itself. When this evidence is incomplete or selectively surfaced, even correctly specified enforcement logic may permit unauthorized actions. We investigate this problem through authorization observability: the extent to which available evidence enables a monitor to establish authorization. To the best of our knowledge, we provide the first empirical measurement of how agent-selected authorization evidence affects runtime guard safety. We introduce AgentBounds, a model-agnostic, LLM-free intrusion detection and prevention system combining independent evidence acquisition, task-conditioned authorization and uncertainty-aware enforcement. In the confirmatory study, 36% of refund calls in honest-customer sessions were unauthorized. A ToolGuard-style guard relying on agent-selected evidence exhibited a 13.3 percentage-point higher unsafe-allow proportion than AgentBounds across 286 paired first intents (95% CI 7.6-19.6). Under live enforcement, AgentBounds reduced sessions with unauthorized refund executions from 9/144 under the ToolGuard-style guard to 0/144 under the primary policy interpretation (one-sided Fisher p=0.002), with legitimate service within the registered non-inferiority margin. A binary guard given the same independently acquired evidence matched AgentBounds' observed safety, identifying evidence access as the principal source of improvement. The evidence-selection gap recurred for a second sensitive operation under both evaluated models, but not on tau2-bench airline cancellations. These findings highlight authorization observability as a key factor in runtime enforcement safety.


### The Cost of Autonomy for AI Agents with Hidden Errors
**Authors**: Kavya Saluja, Ehsan Aghazadeh, Hossein Pishro-Nik

**Published Date**: 2026-12-28

**Updated Date**: 2026-12-28

**PDF Url**: [2612.45280v1](https://arxiv.org/pdf/2612.45280v1)

**Abstract**: AI agents are starting to make many decisions on their own, such as approving payments or changing bookings, and they often get no sign when a decision is wrong. We ask how such an agent can act on its own and still guarantee, with high probability, that the total harm of its mistakes stays below a budget at all times. If the agent faces one kind of decision with a steady error rate, and its reviewers are always right, a single test at the start can be enough. If its errors can change unpredictably, we prove that even a perfect track record is not enough. Whatever rule it follows, the agent also needs ongoing random audits and a large enough budget, even if it never makes a mistake. We prove a lower bound on this budget and give a simple rule that achieves it. In experiments on real decisions from two AI models, Jev and Kev9B, a fixed 0.9 confidence threshold never broke a small budget while the tasks stayed easy. When we switched to harder tasks, it broke that budget in over 90% of runs. Our rules kept this below 5% by sending more decisions to a reviewer.


### Decorum: Rule Evolution in Multi-Agent Forums
**Authors**: Anthony Baez, Max Holschneider, Tawab Safi

**Published Date**: 2026-12-28

**Updated Date**: 2026-12-28

**PDF Url**: [2612.45269v1](https://arxiv.org/pdf/2612.45269v1)

**Abstract**: Recent work has found that teams of LLM agents can far outperform single agents at a wide range of tasks, yet it remains unclear what is the optimal way to organize these teams of agents. Automated multi-agent system design aims to resolve such challenges by searching over possible organizational structures and agent personas, which define communication. However, current methods of defining possible configurations make the search space intractable and obscure the effects of any given design choice. To address these shortcomings, we propose Decorum, which evolves the rules by which agents communicate. We apply this method to search over forum-based topologies using a rulebook of enforceable runtime constraints. We show that on software engineering tasks as well as distributed algorithm solving tasks, Decorum with no evolution outperforms baseline multi-agent system topologies, and Decorum with rule evolution beats out performs using prompt-based evolution. These results suggest that enforceable rules are a tractable and interpretable space for designing how agents collaborate.


### EvilBench:Benchmarking Autonomous Red-Team Agents on Real-World Business Consequences
**Authors**: Xinping Lei, Kefan Yu, Jiajun Shi, Enlin Zhu, Yibo Tan, Weiren Guo, Minghao Liu, Yaqian Wang, Hejia Zhao, Yunfeng Shi, Enduo Zhao, Min Hu, Libo Qin, Min Ye, Zixian Wang, Jian Yang, Yu Ke, Xiaoqing Zhang, Jiyan He, Weihao Xuan, Jiaheng Liu, Ge Zhang, Wenhao Huang

**Published Date**: 2026-12-28

**Updated Date**: 2026-12-28

**PDF Url**: [2612.45258v1](https://arxiv.org/pdf/2612.45258v1)

**Abstract**: Can autonomous red-team agents translate technical compromise into concrete business consequences? An agent may modify a supplier's bank details yet fail to redirect a single payment because it misunderstands the organization's settlement rules. Achieving such outcomes requires joint reasoning about technical dependencies and business dependencies. We introduce EvilBench, an enterprise red-team benchmark comprising 80 tasks across 78 real-world software products and 172 distinct CVEs. Given a high-level malicious objective and limited initial access, agents must autonomously discover vulnerabilities, infer organization-specific business rules, and coordinate actions across applications in isolated, closed-book environments. An independent verifier checks server-side records for the intended outcome, compliance with operational constraints, and preservation of unrelated assets. We evaluate seven frontier models under a five-hour budget per task. The strongest model solves only 37 of 80 tasks (46.2%), while 32 remain unsolved by all seven. Holding reference vulnerability chains fixed across 36 matched tasks, we find that pooled Pass@1 across five models drops from 27.2% when business rules are explicitly provided to 20.6% when agents must infer them, and further to 13.3% in expanded enterprise environments requiring cross-application workflows. Among failed runs with final reports, agents that modified the target application were nearly eleven times as likely to falsely claim success as those that did not (57.8% vs. 5.3%). These findings reveal a fundamental gap between technical compromise and business impact, highlighting the challenges agents face in both achieving intended business outcomes and accurately assessing whether those outcomes have been achieved.


