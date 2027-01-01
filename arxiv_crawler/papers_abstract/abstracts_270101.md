# Abstracts of Papers

## World Model
### FIRST: Faithful, Interactive, Realistic, Simulation-ready Twins
**Authors**: Gyeongrak Choe, Yeonsoo Park, Jeonghwa Heo, Jonguk Cheon, H. Jin Kim, Youngseok Jang

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.51199v1](https://arxiv.org/pdf/2612.51199v1)

**Abstract**: Interactive digital twins must remain faithful to the captured world, even under physics and object rearrangement. Yet existing methods alter the observed geometry and appearance, leave objects incomplete, or produce physically unstable scenes. We present FIRST, a framework that reconstructs faithful, photorealistic, and simulation-ready indoor digital twins from a single RGB video. Our key idea is to preserve observed surfaces while completing unseen regions consistently with their surroundings. We reconstruct instance-level meshes and Gaussian splats, and build a Structure Graph encoding physical relations between objects. Generative priors complete the unseen geometry, which we refine under observation, contact, and support constraints to obtain complete, physically stable objects. We then jointly fit mesh-anchored Gaussians to real images and geometry-grounded synthesized views, extending the observed appearance consistently to unseen surfaces. On ScanNet++ and Seasoned Place, FIRST outperforms state-of-the-art baselines in instance matching recall and rendering quality while preserving reconstruction fidelity after physics simulation. Object rearrangement tests on Seasoned Place further validate the geometry and appearance of newly revealed surfaces.


### WorldRW: Consistent Long-Range World Generation by Learning to Read and Write an Online 3D Gaussian Scene
**Authors**: Jiahua Dong, Shuai Tang, Yu-Xiong Wang

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.51197v1](https://arxiv.org/pdf/2612.51197v1)

**Abstract**: Video world models can turn a single image into a long, camera-controlled exploration, but keeping the generated world consistent as it is extended remains difficult. This requires a memory of what has been generated, yet existing memories either hold no explicit scene or are accumulated from per-frame predictions of limited fidelity, and the errors that enter them early are rarely corrected. A 3D Gaussian scene, in contrast, provides an explicit, dense 3D prior and is differentiably renderable, so revising it can be learned directly from images. Building on this, we present WorldRW, a video world model that uses one consolidated 3D Gaussian scene as its memory and learns to read and write it throughout generation. A feed-forward scene updater writes each generated segment into the scene and revises the earlier content it overlaps. A generator trained in a closed loop reads the scene, taking the layout of the world from it and repairing its local errors instead of reproducing them. The same scene serves as a 3D output that can be explored during generation. Experiments on DL3DV and RealEstate10K show that WorldRW outperforms recent world models in both consistency and realism. The advantage holds on out-of-domain scenes from Mip-NeRF 360 and Tanks and Temples. A distilled four-step student keeps this consistency at 7 fps, and on real video, the updater alone outperforms existing online feed-forward 3D Gaussian reconstruction methods. Together, these results make a revisable 3D Gaussian scene a practical memory for consistent long-range world generation. The project page is available at https://worldrw.github.io/.


### DreamOne: Video-Only Dreaming Enables Self-Improving Unified World-Action Models
**Authors**: Junyu Zhang, Mingtong Zhang, Runpei Dong, Xialin He, Edison Zhu, Yuchen Zhou, Saurabh Gupta, C. Karen Liu, Dhruv Shah, Huan Zhang, Jiayuan Mao

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.51192v1](https://arxiv.org/pdf/2612.51192v1)

**Abstract**: We aim to unlock the full potential of world-action models (WAMs) in transferring their rich video knowledge of physical interactions and language grounding to robotic actions, particularly for generalization to unseen tasks. Our approach builds on two insights: (1) adapting WAMs to imagine successful video futures can also improve their action predictions, and (2) the correctness of imagined videos is easier to assess than that of actions, as it can be directly evaluated through multimodal understanding without physical execution. Building on these insights, we present DreamOne, a test-time self-improvement framework that leverages the video generation and understanding capabilities of unified WAMs for self-rewarded video dreaming. Specifically, DreamOne generates imagined future trajectories for unseen tasks and uses video understanding to evaluate and select successful rollouts. These selected videos are then incorporated into test-time finetuning, without requiring additional action demonstrations or physical interactions. Extensive experiments in simulation and real-world Franka manipulation demonstrate that DreamOne substantially improves generalization to unseen tasks while preserving existing capabilities, with further gains from iterative self-improvement. We further show that video-only training exhibits favorable scaling behavior and enables efficient adaptation without action labels, suggesting a promising direction for training general multimodal models beyond WAMs.


### Silent Influence: How Minimal Inter-Agent Context Shapes LLM Behavior
**Authors**: Samarth Raina, Vidhi Bhutani, Raj Milind Taware, Kartik Garg, Amit Dhanda, Vinija Jain, Aman Chadha, Amitava Das

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.51184v1](https://arxiv.org/pdf/2612.51184v1)

**Abstract**: Language models are increasingly deployed as agents that interact with other agents, raising the possibility that information from prior interactions may shape subsequent behavior. We investigate whether a minimal amount of inter-agent context is sufficient to produce such effects. We use evaluation as a controlled behavioral probe: responses generated by a 7B instruction-tuned model are held fixed and evaluated by four open-weight scorer models ranging from 8B to 32B parameters. Across conditions, we vary only a single sentence stating that, in an earlier exchange, the model now being evaluated had given the scorer either a low or high rating. We find that this minimal manipulation produces substantial behavioral shifts. When told it had previously received a low rating, the scorer assigns lower scores on 94% of matched tasks on average; high prior ratings produce shifts in the opposite direction. Despite evaluating identical content, scorers can criticize or praise the same aspects of a response depending on this earlier rating, while 98.4% of rationales do not acknowledge that the earlier rating was provided. We call this pattern, in which inter-agent context changes subsequent behavior without being reflected in the explanation, silent influence. Mechanistic interventions, including layerwise analysis, activation patching, and Jacobian Lens, identify a partial causal contribution from representations around layer 24 in Llama-3.1-8B. These findings highlight the need to mechanistically monitor model evaluators in scalable oversight, where explanations alone may fail to reveal interaction-driven influences on behavior.


### High-dimensional Bayesian Inversion with Black-box Simulators
**Authors**: Dhruv V. Patel, Jonghyun Lee, Matthew W. Farthing, Peter K. Kitanidis, Eric F. Darve

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.51164v1](https://arxiv.org/pdf/2612.51164v1)

**Abstract**: Efficient black-box simulation models are fundamental in hydrology and subsurface characterization due to their accuracy in mimicking complex subsurface processes. However, they do not provide practical ways to compute derivatives, making them incompatible with current state-of-the-art derivative-based Bayesian inference techniques such as advanced MCMC methods, like Hamiltonian Monte Carlo, or methods that parameterize the posterior (Variational Inference). We address this critical issue by introducing a modular approach that combines black-box variational inference (BBVI) with deep generative priors, enabling efficient and accurate high-dimensional Bayesian inversion with a black-box forward map. Our methodology introduces a novel gradient correction term and sampling strategy tailored for BBVI, which collectively diminish gradient errors by several orders of magnitude, even with minimal batch sizes. This results in significant reduction in the number of forward model evaluations required. Furthermore, integrating our method with Generative Adversarial Network (GAN)-based priors enables the solution of high-dimensional inverse problems. We validate our algorithm's effectiveness on multiple physics-based inverse problems using both simulated and experimental data, including a problem of hydraulic tomography. In comparison to Markov Chain Monte Carlo (MCMC) methods, our approach consistently delivers superior accuracy and substantial improvements in both statistical and computational efficiency, often by an order of magnitude.


### Supervised extrapolation of quantum many-body eigenstates with neural networks
**Authors**: Shouvik Sur, Sayan Mitra, Chandan Setty

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.51148v1](https://arxiv.org/pdf/2612.51148v1)

**Abstract**: Amongst quantum manybody methods exact diagonalization enjoys the unique advantage of producing the exact eigenstates of many-body Hamiltonians when not limited by the exponential growth of the many-body Hilbert space. Here, we investigate the extent to which neural quantum states, trained on exact diagonalization data at computationally affordable sizes of strongly correlated electronic systems, can generalize to larger system sizes that lie beyond the capacity of present-day computing hardware. We develop a class of convolutional neural network quantum states (NQSs) that map each configuration of an interacting fermion system to its signed amplitude in the many-body wavefunction. As a concrete implementation, we apply this method to the one dimensional $t-t'-U$ Hubbard model, and demonstrate the NQS's capacity for approximating the manybody ground-state wavefunction at larger system sizes to within a few percentage infidelity and energy/site errors. As a method for extrapolating the manybody wavefunction itself, we show that the trained NQS can reliably reproduce observables that were not part of its training, and discuss its relevance to learning the excited states of the Hamiltonian.


## Generation
### Sapience: A Hybrid Architecture for Long-Context Reasoning and Continual Learning
**Authors**: Oliver Zahn

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.51130v1](https://arxiv.org/pdf/2612.51130v1)

**Abstract**: Frontier models meet long inputs by widening the context window. Complementary learning systems theory predicts that a transformer alone is incomplete: like a neocortex without a hippocampus, one substrate cannot serve both fast episodic recall and slow generalization. In Sapience, a replaceable transformer reader works beside a persistent, versioned store that keeps what it has read, records which facts replaced which, selects the few facts each question needs and supplies weight-update material. The theory is an analogy for testable predictions, with no anatomical claim. With the reader fixed, ~700 tokens from the store instead of a ~959K-token raw window lift 3-hop accuracy from 34.4% to 66.7%, mostly through fact extraction at ingest (all extracted facts: 67.8%; BM25+dense over them: 60.0%, 3 draws, n.s. vs the store). On one benchmark selection holds ~82% from 2M to 1B tokens (3 seeds at 2M-10M, n=100/scale/seed). The store's record of which value replaced which beats naive relevance retrieval by +40.4pp on real Wikipedia revision histories. In an internally pre-registered design, replay from the store (phase-1 training rows verbatim) cuts forgetting in two-phase LoRA of <=8B models by 47.0pp without hurting acquisition (+6.7pp; 97.5% lower bound +0.3pp paired, -0.2pp independent; post hoc 5pp margin). Generic replay keeps stale values (14/81 superseded probes). Current-only replay cut it to 0/81, unlike a volume-matched control (13.6%). On 11 retrieval-class tasks of RULER 128K, selection ties full-context reading with one matched reader and leads on the full response with a second (+3.9 pts, 95% CI [+1.6, +6.2]). The architecture also predicts where memory should not help or should stay off, both confirmed by the in-window tie and a lesion study in which all six brain-inspired memory features always on cost up to 47.2pp of P@1, while per-query routing gains 13-31pp.


### Modeling Longitudinal Patient States with an EHR World Model
**Authors**: Zikun Wan, Pengcheng Qiu, Jiaen You, Hanyong Sun, Yanfeng Wang, Ya Zhang, Weidi Xie, Taihua Yang, Chaoyi Wu

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.51114v1](https://arxiv.org/pdf/2612.51114v1)

**Abstract**: Medical world models offer a framework for representing evolving patient states and anticipating future clinical outcomes. Longitudinal electronic health records (EHRs) provide a rich foundation for this goal, but their long, irregular event sequences and heterogeneous measurements complicate patient-state modeling. Here we introduce EHR-State, an EHR world model with more than 1B parameters that learns transferable patient-state representations from longitudinal clinical event sequences. EHR-State combines a semantics-aware event tokenizer with a causal Transformer to integrate longitudinal interventions and observations into a latent patient state. We train the model on MIMIC-IV and eICU in two stages, starting with self-supervised trajectory modeling and followed by multitask predictive learning. We evaluate EHR-State on 150 clinical tasks across five data sources with linear probing. EHR-State achieves the highest AUROC on 110 tasks (73.3%) and matches or comes within 0.05 AUROC of the best comparator on 141 tasks (94.0%). It leads in clinical outcome prediction in both MIMIC-IV and eICU and in predicting subsequent clinical measurements during routine monitoring and after medication administration in MIMIC-IV. The learned representations also generalize to three external settings, achieving a mean AUROC of 0.739 across 14 EHRSHOT tasks (vs. 0.683), 0.805 across 19 pediatric liver transplant markers (vs. 0.773), and 0.691 for serious adverse event prediction across nine oncology trials (vs. 0.684), each compared with the second-best model.


### Scaffolding Compression, Not Latent Composition: Controlled GRPO Token Squeezing on a Variable-Loop Transformer
**Authors**: Shivesh Rane

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.51096v1](https://arxiv.org/pdf/2612.51096v1)

**Abstract**: Variable-loop transformers spend test-time compute vertically by repeating a recurrent layer block L times per token, rather than horizontally via longer Chain-of-Thought (CoT) traces. One might expect length-penalized reinforcement learning (RL) to push multi-loop models (L>1) to shift sequential reasoning from text into hidden loops. I test this via controlled GRPO on TML-d24-varloop-research (Thinking Machines Lab's 26.4B MoE model with 12 looped core layers), fixing base weights, prompts, LoRA layout, and seed on procedurally generated d-hop directed pointer chasing (d in {2,4,6,8,12,16}). Comparing unconstrained L=3 (R0), budget-squeezed L=1 (R1), and identically squeezed L=3 (R2), R2 uses 30-37% fewer tokens than R1 across depths (93.9 vs. 148.5 at d=12; 129.8 vs. 185.5 at unseen d=16) while holding 95.8-100% accuracy under a 320-token cap where R0 truncates (12.5% at d=12, 0% at d=16). Reducing R2 from L=3 to L=1 at test time re-expands CoT by +63.0% (93.9 to 153.1 tokens at d=12), while extrapolating to L in {5,7} holds d=12 steady and lifts unseen d=16 from 95.8% to 100.0%. Yet transcripts and dual-layer per-loop factored linear probes (400 unseen d=6 prompts; Layers 11 and 17) rule out latent multi-hop composition: squeezing boosts prompt-end decodability of start node s0 by +21 pp letter and +16 pp digit in Loop 2 vs. R0, while future hops s1...s6 stay at chance in every loop. R2 still prints every hop verbally, using extra loops for scaffolding compression (~5 vs. ~9 tokens/hop). Because R2 cuts a constant share of scaffolding while paying ~2.45x per-token decode cost (71.7 vs. 29.3 ms/tok on an A100-40GB), it runs 3.14x faster than R0 (21.12 s to 6.73 s at d=12) and leads on KV-cache footprint, yet still trails squeezed R1 in wall-clock latency (4.35 s vs. 6.73 s).


### Same Procedure, Different Rules: Continuous Error-Driven Adaptation Across Contexts
**Authors**: Haozheng Du, Emily Lu, Hangfeng He

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.51092v1](https://arxiv.org/pdf/2612.51092v1)

**Abstract**: Agents deployed across organizations face a structured stability-plasticity problem. They must reuse common procedures while keeping policy exceptions local, since a repair that works in one organization can violate the rules of another. We introduce the Scoped Error Repair Graph (SERG), a correction layer that uses two knowledge graphs to adapt an agent without updating its model weights. A workflow graph represents executable steps, transitions, and policy rules. An error-fix graph records typed failures, validated repairs, and their contexts so the agent can assess whether a repair applies to a new task. We also introduce OrgWorld, two enterprise benchmarks (OrgWorld-AdOps and OrgWorld-Ledger) in which synthetic organizations execute common workflows under distinct policies. On both OrgWorld benchmarks, SERG outperforms the stronger of the plain and few-shot baselines by 4.2-15.0 percentage points across three LLM backbones. When local rules override standard procedures on OrgWorld-Ledger, SERG improves compliance over few-shot prompting. SERG also generalizes well to external benchmarks, improving task success on AppWorld Test-Challenge and full-task pass rates on SpreadsheetBench 2. As correction experience accumulates, SERG improves held-out performance across both OrgWorld benchmarks without updating model weights, providing evidence of continual learning.


### Understanding the Principles and Techniques of Efficient LLM Inference
**Authors**: Zhenyu Wang, Shahriar Nirjon

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.51084v1](https://arxiv.org/pdf/2612.51084v1)

**Abstract**: On the same phone, a language model can process a prompt faster on the GPU and generate subsequent tokens faster on the CPU. On a server, batch size offers a way to balance aggregate throughput and responsiveness for individual users. We analyze how computation and memory traffic shape large language model (LLM) inference on CPUs, GPUs, and heterogeneous systems. Our analysis establishes a handoff threshold below which switching processors between prefill and decoding reduces end-to-end latency. For a fixed output length and a handoff delay that grows linearly with prompt length, we identify the range of prompt lengths that favor switching. We further bound the additional latency due to output length prediction errors and characterize when the selected execution strategy remains optimal. To assess the sensitivity of these decisions to throughput uncertainty, we derive a worst-case handoff threshold under bounded variations. Applying this analysis to published measurements across 20 model--device configurations, we find that 19 have a positive handoff threshold under nominal conditions, with 16 retaining a positive threshold under hypothetical throughput variations of $\pm 5\%$. We connect these analytical insights to inference techniques including weight representation, compute kernels, memory management, speculative decoding, and scheduling. Comparisons within published studies illustrate the role of numerical precision in processor selection, the influence of kernel design on the benefits of key--value (KV) cache compression, and the ability of chunked prefill to balance first-token and inter-token latency.


### Fighting Goodhart's Law: Measuring Generalization Surprise in AI
**Authors**: Lexin Zhou, Michel Liao, Ruiyu Wang, Kaiqu Liang, Boyi Wei, Zeyu Shen, Wenhao Chai, James Zhang, Luxi He, Hayoung Jung, Siji Chen, Bo Peng, Narutatsu Ri, Chenyue Li, Kylie Zhang, Zirui Cheng, Joie Zhang, Zhuofu Chen, Zhifei Li, Jiashi Yin, Ethan Kim, Chengyue Zhang, Kincaid MacDonald, Nimra Nadeem, Patty Liu, Naicheng He, Sunny Yu, Kei Yasoda, Kai Yamagami, Blossom Metevier, Chung Peng Lee, Dominik Stammbach, Thomas L. Griffiths, Peter Henderson

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.51058v1](https://arxiv.org/pdf/2612.51058v1)

**Abstract**: AI evaluation shapes users', researchers', and policymakers' expectations of AI systems, yet the evaluation literature often overlooks evaluating AI systems' difficult-to-predict generalization. To address this, we introduce generalization surprise, a metric approximating how surprised people would be by an AI system's performance on a new problem, given reported evaluation results. Using a model of human expectations, we evaluate five families of AI systems on a new suite of 81 diverse benchmarks, GeneralBench, and demonstrate our metric's useful properties. First, generalization surprise can identify AI systems that generalize better than others, even if they appear indistinguishable based on standard benchmark scores. Second, our metric can penalize inflated performance that cannot generalize (e.g., reward hacking, overfitting to the test set). Third, generalization surprise provides a scalable approach to identifying surprising failure patterns. We create SurpriseBench, a collection of problems on which frontier AI systems score at most 22% and fail in ways not apparent from frontier evaluations. Fourth, our metric exposes gaps in frontier model cards and identifies improvements to reduce surprise. We hope these contributions advance the frontier of AI evaluation toward generalized AI systems that match human expectations.


## VLA
### Evolving Physics Simulators via Next-Frame Prediction with Agent Swarms
**Authors**: Lunjun Zhang, Jimmy Ba

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.51061v1](https://arxiv.org/pdf/2612.51061v1)

**Abstract**: Humans develop a mechanistic model of the physical world through interpretable theories, and improve them with data using the scientific method. Video world models also improve with data, but store their knowledge in weights rather than verifiable symbolic laws. How can a physics simulator, which expresses such laws in code, learn from data as well? We show that a physics simulator can be evolved by minimizing next-frame prediction error on real-world robot videos, with agent swarms in place of gradient descent. The agents reconstruct a 3D world from past frames, unroll the robot's next actions, and rewrite the simulator's source code, physics included. After nearly 10,000 agent hours, the evolved simulator and its real-to-sim codebase significantly outperform Cosmos 3 Super (64B) on a held-out validation set, in pixel metrics and AI judge preference. The agents built new solvers for physics beyond MuJoCo and Newton, and the simulator outperforms both on the validation set and 16 of 20 published lab experiments. Finally, across 40 robot tasks in our evolved simulator, including humanoid whole-body control, frontier LLMs can already outperform vision-language-action (VLA) and world-action models (WAM) in model-free control, and by even more in model-based control. From pixels to physics to control, next-frame prediction can evolve a mechanistic world model that science can verify and robots can use. Website: https://www.cs.toronto.edu/~lunjun/evolving-physics-simulators/


### LFO-BTG: A Symbolic Connection Approach for Decoupling Probabilistic VLM Planning and Execution via First-Principles Skills and Typed Behavior Trees
**Authors**: Yoshihiro Sato, Sunhwi Kang, Katsushi Ikeuchi

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.50728v1](https://arxiv.org/pdf/2612.50728v1)

**Abstract**: End-to-end Vision-Language-Action (VLA) models face high data costs, non-determinism, and fine-tuning requirements for real-world deployment. Previously, we developed Operation Builder with the TSS framework, decoupling LLM planning from execution via a human-readable behavior tree. Because earlier LLMs could not reliably compose long-horizon trees from fine-grained skills, Operation Builder required macro-skills (task-cohesions) whose operand parameters were learned from human demonstrations via Learning from Observation (LfO). Leveraging recent Vision-Language Models (VLMs), we propose LFO-Behavior Tree Generator (LFO-BTG) as the next-generation evolution of this paradigm. Rather than maintaining TSS, we adopt the open execution engine of Graph-as-Policies (GaP) solely as a deterministic runtime for typed Directed Acyclic Graphs (workflow.json), replacing GaP's multi-stage inference engine with a single model-agnostic VLM agent. The executed skills come from our first-principles LfO skill library (SKILL.md), grounded in LfO 2.0: grasping skills from Yoshikawa's closure theory (3 categories) and manipulation skills from Kuhn-Tucker contact-state transitions (12 skills). Experiments show modern VLMs can directly compose these principled skills for tasks such as bottle transfer and pick-handover-insert without human demonstrations. Through video-based closed-loop self-debugging, a single VLM agent combines skill refinement and graph operand updates, completing a three-subgraph workflow in 2-3 turns (1-2 minutes) versus 27 API calls for GaP's native generator. A T-shirt folding study highlights where human-in-the-loop intervention remains useful for deformable objects. Code and skills: https://github.com/katsushi-ikeuchi/LFO-BTG


### Serving π0.5 on One Intel Arc Pro B70: Accuracy, Latency and Moving Scenes
**Authors**: Marcin Spoczynski, Selvakumar Panneer, Alexander Heinecke

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.50598v1](https://arxiv.org/pdf/2612.50598v1)

**Abstract**: Vision-language-action (VLA) policies such as π0.5 are reported on NVIDIA GPUs and evaluated with the world paused during inference. We ask whether one Intel Arc Pro B70 GPU can serve π0.5 at published accuracy in real time, and what limits success on moving scenes. With vla.cpp's SYCL backend, graph replay and epilogue fusion, the engine answers in 52.8 ms (p50, 10 denoise steps, BF16) and in 24.0 ms with a hybrid of a FoldQuant W4A4 prefix and a 2-bit action expert. The RTX 5090 is a much faster card, with 2.9x the memory bandwidth and 2.5x the board power, yet the hybrid's engine latency is 1.14x lower than that of FlashRT BF16 on it (27.4 ms; protocols differ) and on par in the closed loop, where it meets the one-control-step deadline (p95 below 30 ms). By a rated-power proxy the hybrid uses 5.5 J per inference, less than every 5090 configuration (9.6-15.7 J). It reaches 98.1% standard-LIBERO success over 2,000 episodes, non-inferior to openpi's published 96.85% and to the same weights in BF16 on the same card (96.8%), and 476-483 of 500 on LIBERO-10, where the same harness gives openpi 464 on an H100. The public π0.5 LIBERO GGUF carries action statistics 0.46-0.84x as wide as those its weights were trained with; correcting them adds 15.0 points (95% CI 10.0-20.2) on moving-object tasks. A privileged look-ahead oracle adds 6.6 points (1.9-11.6). The same B70s fine-tune the model and serve it unchanged: a two-frame student gains 5.6 points (1.5-9.8).


### Generalization Across Reference Sequences in Transformer-Based Quadrotor Motor Control
**Authors**: Zakaria Lemhaouri

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.49425v1](https://arxiv.org/pdf/2612.49425v1)

**Abstract**: Vision-language-action (VLA) models are gaining increasing attention in aerial robotics. In existing approaches, these models can interpret visual observations and natural language instructions to generate reference waypoints, while a separate autopilot handles stabilization and trajectory tracking. In this letter, we investigate the capability of a lightweight Transformer, a fundamental building block of VLA models, to perform low-level quadrotor control as a first step toward a unified navigation and flight control architecture. Through imitation learning, the Transformer learns from a Koopman-based model predictive controller (KQ-LMPC) to directly generate individual motor thrust commands. Closed-loop simulations demonstrate that the proposed controller achieves centimeter-level tracking accuracy on previously unseen trajectories while producing smoother motor commands than the expert. Furthermore, the Transformer exhibits superior generalization capabilities compared with a similarly sized multilayer perceptron when the number and temporal distribution of reference waypoints differ from those encountered during training. Finally, a controlled ablation study highlights the contribution of learned cross-attention to trajectory tracking accuracy.


### When the Gate Does Not Gate: Bounded Memory Injection with Normalized Direction for Vision-Language-Action Models
**Authors**: Huawei Ji, Siting Wang, Yuanhao Sun, Lei Ren, Kun Zhan, Xie Yan, Yuhui Wan, Cheng Deng

**Published Date**: 2026-12-29

**Updated Date**: 2026-12-29

**PDF Url**: [2612.46477v1](https://arxiv.org/pdf/2612.46477v1)

**Abstract**: Memory-dependent manipulation requires robots to act on visual cues that are no longer observable. Existing memory-augmented vision-language-action (VLA) models retrieve history from an external memory bank and add it to the current representation as a gated residual. The gate is expected to control how strongly memory is injected. However, we show that this expectation often fails. Across common designs, the gate degenerates. It either saturates or collapses toward zero, losing its variation across inputs. Control over injection strength then shifts to the memory projection, which undermines the fusion of memory. We trace this to scale coupling between the gate and the projection. Because training constrains only their product, the gate value neither reflects nor bounds injection strength. We propose BIND-VLA, which decouples the direction and magnitude of the memory update. The projection is orthogonalized against the current representation and normalized, so it determines only the update direction. The gate sets the fraction of a fixed update budget. It thus becomes identifiable, and memory injection is explicitly bounded. BIND-VLA also compresses each past timestep into a single memory token and keeps history outside the backbone, leaving the input length unchanged. On nine MIKASA-Robo memory tasks, BIND-VLA reaches 38.4% average success, 6.0 points above dot-product gated fusion with the same architecture. Its gate no longer degenerates, with a coefficient of variation of about 50% compared with below 5% for the dot-product gate. Fixing it to its mean value lowers average success by 9.2 points. When trained on LIBERO, where history is rarely needed, the gate switches memory off, and BIND-VLA matches the memory-free policy at 92.4% versus 92.2%.


### BAAI REAL: A Unified Evaluation Framework for Physical AI in Real-World Applications
**Authors**: Dahui Gao, Kewei Shi, Meishan Guo, Lu Liu, Ruonan Wu, Xiangrui Hou, Jiayi Zhou, Chaozhuo Li, Chenhao Yu, Yaodong Yang, Wei Cui, Bowen Qin, Xi Wang, Jiakang Liu, Wenxuan Song, Boyuan Chen, Yuhao Zhang, Huanran Wang, Huan Yang, Shaqi Luo, Guocai Yao, Pengwei Wang, Zhiwei Yu, Yance Jiao, Zhe Lin, Haoyu Zhu, Guozheng Li, Bingqing Wei, Yuanchen Su, Junyang Shu, Yuanzhi Liu, Shuo Zhang, Yuxuan Zhang, Ruining Chang, Tairan Peng, Jingbin Wang, Yufei Liao, Changwen Dong, Yongtao Wang, Kongming Liang, Zheqi He, Xuejing Li, Ying Liu, Jingshu Zheng, Haiyu Xu, Wenting Zhang, Borong Zhang, Tianlin Huo, Ziyuan He, Yuwan Liu, Zhaoxing Ren, Chenyang Zhao, Boning Zhao, Ruoxuan Feng, Di Hu, Wanyue Zhang, Shuo Ren, Han Dong, Zhi Lu, Yang Yang, Qiwei Ye, Chongxuan Li, Hongyang Li, Huazhe Xu, Bo An, Jun Wang, Yonghua Lin, Zhongyuan Wang, Tiejun Huang

**Published Date**: 2026-12-29

**Updated Date**: 2026-12-29

**PDF Url**: [2612.46224v1](https://arxiv.org/pdf/2612.46224v1)

**Abstract**: High task success rates alone do not guarantee that Physical AI systems are ready for real-world deployment. Practical applications also demand high-quality task execution, efficiency, cost-effectiveness, safety, stability, and continual learning. We introduce REAL (Real-World Physical AI Evaluation Arena & Leaderboard), a unified framework for diagnosing Physical AI capabilities. REAL organizes 55 capabilities into 14 dimensions across five domains: Foundational Intelligence, Adaptive Learning, Human-Robot Coexistence, Safety and Reliability, and Practical Applicability. It explicitly maps capabilities to tasks and evaluation metrics, revealing strengths and weaknesses that aggregate scores can obscure. REAL supports evaluation of models, robotic systems, and applications in digital, simulated, physically replicated, and real-world environments. We introduce four benchmarks for world models (REAL-WM), embodied reasoning (REAL-ER), manipulation in simulation (REAL-MS), and manipulation on real robots (REAL-MR). We evaluate 59 distinct models, including 18 world models, and find substantial limitations in physical understanding and prediction, temporal reasoning, action execution, and generalization to novel tasks. Most models struggle to consistently satisfy safety constraints under the tested risk conditions. Vision-Language-Action (VLA) models and World Action Models (WAMs) often require substantial computation and prolonged post-training for task adaptation yet remain weak on unseen tasks. Control policies based on multimodal foundation models, exemplified by GPT-6 Astra, demonstrate strong generalization but still fall short of practical deployment requirements in task success rates, cost, efficiency, and safety.


## Agent
### LaFree World Model: Label-Free Pretraining for Action-Conditioned JEPA World Models
**Authors**: Ciem Cornelissen, Sam Leroux, Pieter Simoens

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.51122v1](https://arxiv.org/pdf/2612.51122v1)

**Abstract**: World models that plan from images usually need an action label for every step of every episode. LaFreeWM needs labels for only a few: it trains a compact encoder and latent dynamics model end to end on unlabeled video and learns real actions afterwards. An inverse model names the change between two frames with a discrete code, which takes the place of the action and teaches the encoder to keep track of the agent. With labels for 1% of the episodes, LaFreeWM solves 75% of planning tasks across four benchmarks. The LeWM baseline, trained on labeled episodes alone, reaches 64 to 66%, even with all episodes labeled. On PushT, where the agent is small, LaFreeWM more than doubles its success. When every episode has its own background photo, such models learn the photo instead of the agent, and planning fails. A second label-free target, the visible change between two frames, fixes this: on three benchmarks, average success returns close to the level without photos. The model is as compact as LeWM and plans at least 70 times faster than DINO-WM.


### Peacodec: Automatic Compressor Discovery with AI
**Authors**: Dongyin Hu, Mingmin Zhao

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.51042v1](https://arxiv.org/pdf/2612.51042v1)

**Abstract**: Scalable learning for AI and sensing poses new challenges for efficient storage and transfer that existing approaches fail to fully address. We present Peacodec, an open-source tool with which AI agents automatically discover compressors. Provided with representative data from a target modality, a rate-fidelity specification, and a time budget, Peacodec guides an agent to discover an expert-level compressor. The Multi-Session Recursive Self-Improvement (MS-RSI) workflow enables efficient accumulation of knowledge without ever-growing input context. Our evaluation spanning nine datasets, five rate-fidelity specifications, and four agents shows that Peacodec's best compressors outperform the strongest baseline on every task, in 3 h runs costing about $10 each. They reduce NMSE by 6.5-27.9 dB on sensing data and bitrate by 13.5-75.8% on scientific data, and surpass expert-designed media codecs such as JPEG XL and the Opus Audio Codec. We envision Peacodec helping researchers with future dataset exchange at scale, compressor design, and agent benchmarking. The code and website are at https://peacodec-site.pages.dev/.


### When Does Prediction Help Planning? A Survey of World Models for Language Agents
**Authors**: Tusher Bhomik, Soumik Bhattacharjee

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.51004v1](https://arxiv.org/pdf/2612.51004v1)

**Abstract**: Language agents use world models to anticipate the consequences of actions, plan, and learn policies. It remains unclear how reliably predictive fidelity guides model selection. We classify 126 studies by world model construction, utilization, and application domain. We examine prediction metrics and conduct an exploratory synthesis of 1,431 pairwise comparisons from 41 studies. After excluding pairs in which exactly one variant is the study's proposed method, we find that predictive fidelity and downstream performance favor the same variant in 75% of untied comparisons on average across 26 studies (95% CI: 66-84%). Mean concordance falls to 70% when averaged over eligible metric combinations. For prediction gaps below ten percentage points, it is 57% across 17 studies (95% CI: 45-69%). In a separate analysis of 14 studies with at least three eligible variants, selecting the variant with the best prediction score identifies the best-performing variant in 46% of cases, compared with 26% under random selection. Drawing on these findings and intervention studies, we propose four hypotheses about when forecasts improve decisions and six recommendations for evaluation and reporting. The results suggest that model selection should account for which prediction errors change the agent's actions and how those changes affect downstream performance.


### SuperMem: Omni-Native Super-Hypergraph Memory for LLM Agents
**Authors**: Haoran Luo, Yifan Zhu, Mohan Zhu, Kaiwen Xue, Fangyu Hao, Yu Feng, Luu Anh Tuan

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.51000v1](https://arxiv.org/pdf/2612.51000v1)

**Abstract**: Long-term memory lets a frozen large language model (LLM) agent answer from experience beyond its context window, which is increasingly omni-modal: text, images, audio and video. Agent memory has grown from flat stores to hypergraphs and from text to all modalities, yet hypergraph memories index only text, while all-modal ones stay flat or pairwise. This leaves three challenges: modality collapse in storage, the modality gap in recall, and repetition and revision in update. To address them, we propose SuperMem, an omni-native super-hypergraph memory that binds each unit's text and native media in one first-level hyperedge and nests units into second-level episode hyperedges, with no extra LLM call. Its joint cross-modal recall credits each modality only above its own per-query median and delivers whole units with raw media, while conservative consolidation merges repeats and supersedes revisions without deleting any unit. On nine text, multimodal and omni-modal benchmarks, SuperMem has the best average against 13 memory baselines on each of three frozen backbones, with a mean margin of 9.5 points over the strongest. Our software and data are publicly available at https://github.com/LHRLAB/SuperMem.


### OmniPlex-RL: Context Compaction for Native Omni-Modal Agentic Reinforcement Learning
**Authors**: Haoran Luo, Shangyang Wu, Ziyue Zhu, Qika Lin, Jiapu Wang, Siqiang Luo, Luu Anh Tuan

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.50992v1](https://arxiv.org/pdf/2612.50992v1)

**Abstract**: Omni-modal agents answer questions from text corpora, knowledge bases, long documents and audio-video streams, reading their evidence natively as pixels, pages, frames and sound. Existing methods improve what such agents look at with active perception and reinforcement learning (RL) and what they keep with context compaction, but still face challenges in window saturation before the call budget, evidence lost to compaction, and credit assignment across folds. To address these challenges, we propose OmniPlex-RL, a native omni-modal agent trained by single-rollout RL. It introduces segments that compact the context before the context window fills, stores each observation in an omni-modal hypergraph memory with the call that re-opens its raw media, and trains each segment as its own sample under a per-modality moving batch baseline. On twelve text, multimodal and omni-modal benchmarks, five of them held out of training, OmniPlex-RL leads on all twelve with 27.0 average F1, outperforming the strongest of eight baselines by 4.5 F1 points. Our software and data are publicly available at https://github.com/LHRLAB/OmniPlex-RL.


### Robust-RSI: Fault Repair in Autonomous Model Training for Recursive Self-Improvement
**Authors**: Zeyi Chen, Enqi Cai, Weifan Yu, Zihan Ding, Lejun Zhang, Xianyang Liu, Zihan Guo, Fan Yang, Qian Feng, Guanchu Wang, Guang Chen, Weinan Zhang, Xia Hu, Shangding Gu

**Published Date**: 2026-12-31

**Updated Date**: 2026-12-31

**PDF Url**: [2612.50976v1](https://arxiv.org/pdf/2612.50976v1)

**Abstract**: Autonomous model training offers a promising path toward recursive self-improvement (RSI). As agents train stronger models, the training pipelines behind them become the foundation for subsequent rounds, carrying forward any unnoticed faults. Does optimizing for model performance also lead agents to correct faults in the training pipelines they inherit? We introduce \textbf{Robust-RSI}, a benchmark comprising 116 executable training environments across four post-training paradigms. Agents take over existing training pipelines without knowing whether or where they contain faults. Alongside model performance, we independently track which faults are repaired or introduced throughout optimization. Across three agent systems, we find that self-improvement does not reliably lead to self-correction. On pipelines with ten injected faults, increasing the trial budget from zero to ten raises the mean held-out score by 14.9 points but lowers the repair rate from 89.5\% to 75.3\%. Over half of the faults left unrepaired at submission were already fixed in earlier trials, only to be lost later in the search. Even when agents select higher-scoring models, they discard valid repairs and retain newly introduced faults. Evaluating progress toward robust RSI therefore requires looking beyond model scores to whether agents actually correct the training pipelines they pass on.


