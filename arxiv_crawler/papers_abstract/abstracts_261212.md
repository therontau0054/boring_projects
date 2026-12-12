# Abstracts of Papers

## World Model
### MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search
**Authors**: Kartik Narayan, Tian Cao, Zhen Yang, Peng Zhou, Vishal M. Patel, Lunbo Xu, Xiaohui Tao, Zhe Gan

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.17347v1](https://arxiv.org/pdf/2612.17347v1)

**Abstract**: Multimodal large language models (MLLMs) are now capable of leveraging external search tools for visual question answering. However, existing multimodal deep research systems still exhibit shallow multimodal reasoning. Current benchmarks typically rely on a single image, after which retrieval and reasoning proceed largely in the textual domain. Likewise, most data generation pipelines remain text-centric, using images primarily as retrieval cues rather than integral components of reasoning. This setup fails to capture challenges such as cross-image evidence aggregation, visual disambiguation, and reasoning over distributed visual context. To quantify these limitations, we introduce MI-MMSearch, a benchmark of 339 questions spanning 1-image, 2-image, and 3-image settings. Our tasks require joint reasoning over interconnected visual and textual evidence distributed across multiple images and external knowledge sources, preventing reliance on single-image or text-only shortcuts. The evaluations of state-of-the-art multimodal search agents on our benchmark reveals significant performance degradation as image cardinality increases, exposing failures in cross-image grounding, planning, and multimodal tool use. These findings highlight the need for deeper integration of visual evidence in future MLLM-based research agents.


### SoPhy: Physically Plausible Video Generation via Self-Distillation
**Authors**: Md Haider Zama, David Romero, Salman Khan, Ivan Laptev, Fabio Pizzati

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.17344v1](https://arxiv.org/pdf/2612.17344v1)

**Abstract**: Video diffusion models can synthesize visually realistic scenes but often struggle to generate physically plausible motion and interactions. Recent approaches address this limitation by transferring knowledge from separately pretrained video understanding models. We investigate whether useful physical guidance can instead be obtained from the generative model itself. Our approach builds on a simple observation: conditioning a video model on sparse keyframes improves the physical plausibility of the videos generated through interpolation. Motivated by this property, we introduce SoPhy, a method for improving physical plausibility with self-distillation. We first adapt a pretrained video diffusion model to keyframe interpolation and use it as a teacher for a student without the additional keyframe information. By aligning pairwise relations between their intermediate features, we transfer the physical plausibility benefits of interpolation to video generation. We update the teacher through an exponential moving average of the student to benefit from improved physical plausibility. Our experiments demonstrate improved physical plausibility over representation alignment baselines using large pretrained models.


### MAGE: Metric Agentic Geometry Estimation using Accidental Rulers
**Authors**: Guangzhao He, Linyi Jin, Pratul P. Srinivasan, Hadar Averbuch-Elor, Wei-Chiu Ma, George Kopanas, Noah Snavely, Aleksander Holynski, Jonathan T. Barron, Philipp Henzler, Dor Verbin

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.17342v1](https://arxiv.org/pdf/2612.17342v1)

**Abstract**: Modern geometry estimation models can reliably recover relative scene geometry from an image or video, but often struggle to accurately estimate its metric scale. Learning to estimate scale accurately requires large amounts of real-world data, which are difficult to collect outside of controlled indoor environments or driving vehicles. As a result, current metric depth estimators rely heavily on synthetic datasets or narrow sensor domains, causing severe generalization errors when applied to arbitrary and unconstrained real-world inputs. In this work, we unlock vast quantities of in-the-wild supervision by leveraging accidental rulers - objects present in images and videos, whose physical dimensions are known or can be found on the Internet. To utilize these cues, we introduce an agentic pipeline that automatically identifies these rulers, retrieves their physical size distributions, and uses them as scale references to convert relative geometry into accurate metric depth. Using this pipeline, we curate a diverse metric depth dataset of 100K frames derived from 2.3 million video clips, and use it to train a monocular metric depth model. Our model outperforms existing state-of-the-art baselines, reducing average absolute relative error by 24.2% on standard metric depth benchmarks across a varied collection of indoor and outdoor datasets, demonstrating that our agentic data curation pipeline offers a highly effective approach to obtaining scalable 3D vision training data grounded in real-world metric scale.


### Learning Electron Densities for Quantum-Informed Modeling of Biological Systems
**Authors**: Alejandro J. Garza, Duccio Malinverni, Nidhin Thomas, Franco Pellegrini, Debojyoti Das, Ishan Nadkarni, Mario Geiger, Mohammad Ghazi-Vakili, Roman Zubatyuk, Darcie Miller, M. Madan Babu, Emine Kucukbenli, Christoph Gorgulla

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.17340v1](https://arxiv.org/pdf/2612.17340v1)

**Abstract**: All ground-state properties of a molecular system are encoded in its electron density. However, accurately predicting these properties requires computationally expensive ab initio methods to calculate the density, restricting simulations to small systems and short timescales. Machine learning offers a faster route to electron densities, but its ability to reproduce experimental observables and generalize to large systems remains largely unexplored. Here we introduce RhoVER (Rho Via Equivariant Representations), a machine-learning framework for accurate and efficient prediction of electron densities of small molecules and proteins directly from atomic coordinates. RhoVER enables rapid prediction of molecular properties with ab initio-level accuracy, quantum-informed experimental structure refinement, and electron-density calculations for systems containing billions of atoms. Single-step electronic-structure energies achieve chemical accuracy for over 99% of equilibrium structures, while an orbital-free approach based on the virial theorem enables linear-scaling, millisecond-scale energy evaluations with approximate pseudopotentials. RhoVER also reproduces the noncovalent interactions that ab initio methods find where the antiviral drug lenacapavir binds the capsid of human immunodeficiency virus, which superposed atomic densities do not. In X-ray crystallography, RhoVER densities reproduce the improvements of explicit quantum calculations over conventional spherical-atom models, while in electron diffraction they reveal a hydrogen bond absent from a previously deposited structure. These results establish electron-density learning as a physics-based framework for predicting diverse observables without property-specific training, making electronic structure accessible at biological scales.


### Agentic Video Motion Editing with Point Tracks
**Authors**: Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee, Kun-Ru Wu, Yu-Chee Tseng, Yao-Chih Lee, Jia-Bin Huang, Yu-Lun Liu

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.17336v1](https://arxiv.org/pdf/2612.17336v1)

**Abstract**: Many video edits change what happens rather than how things look: a pass should reach another player, or a ball should knock down all ten pins. Such motion edits must change the actions and the events they cause while keeping the rest of the video intact. Yet existing instruction-based editors and video generation models struggle with these tasks. We present an agentic framework for text-driven video motion editing. First, a coding agent measures the motion of the source video as point tracks with vision tools and writes code that turns these source tracks into target tracks for the prompt. We then use a track-conditioned video-to-video model to generate the edited video. The target tracks specify where each tracked point moves, so the model follows the edit instead of inferring it from text. The unchanged tracks preserve the rest of the scene. Finally, a fresh session of the agent reviews the result and, if the user approves, revises the tracks. Experiments on edits to actions, interactions, and physical events show that our method improves edit accuracy and preservation compared with open video editors and commercial video generation models. Project page: https://agentic-video-motion-editing.github.io/


### Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?
**Authors**: Jiacheng Zhu, Yuxiang Wei, Fred Zhang, Kilian Lieret, John Yang, Yichuan Wang, Zhifei Li, Andy Su, Dinghuai Zhang, Pengcheng Yin, Yi Zhang, Yining Yang, Chao Zhou, Chen Liang, JX Lin, Joseph E. Gonzalez, Matei Zaharia, Tri Dao, Naila Murray, Luke Zettlemoyer, Tianhe Yu, Zhiqing Sun, Madian Khabsa, Siqi Zuo, Rui Hou

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.17333v1](https://arxiv.org/pdf/2612.17333v1)

**Abstract**: AI systems are becoming increasingly capable of building their successors, turning recursive self-improvement (RSI) from an idea into a measurable capability. However, most existing benchmarks on RSI cover only limited settings with a focus on small models and limited GPU access. We introduce Mini-Frontier-Lab (MFL), a benchmark that emulates the development loop of frontier models. Our benchmark consists of 29 long-horizon, open-ended research tasks on large-scale architectures, realistic LLM training stacks and an 8-GPU node. Key to the realism and difficulty of the benchmark is \emph{chain-of-environments}, where an agent carries its deliverable from one task into the next, an evaluation setup that mirrors the full R\&D cycle of frontier models. For instance, in the ``full-loop'' setting, we take 5 of the 29 tasks, on pre-training, mid-training, SFT, RL and RLHF, and evaluate an agent in building an LLM from scratch. We complement each open-ended task with a frontier bar: a level of performance, set by human experts, that an agent must reach to solve the task. We find our benchmark extremely difficult for current models: across 8 frontier models, the best can reach the bar at a rate of 3.4\% (pass@1). Overall, our benchmark suggests a meaningful gap between current AI capabilities and full RSI.


## Generation
### Multi-Objective Layout Optimization for Multi-Robot Coordination in Automated Warehouse
**Authors**: Yulun Zhang, Ren-jian Wang, Zixiang Jiang, Haopu Shang, Shishen Lin, Chao Qian

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.17322v1](https://arxiv.org/pdf/2612.17322v1)

**Abstract**: We study the problem of multi-objective layout optimization for automated warehouses, where hundreds to thousands of robots are coordinated to transport packages from one location to another. Previous works have attempted to optimize the system throughput of warehouses by optimizing their layout (e.g., the physical locations of the storage shelves) while assuming a fixed storage capacity (i.e., the number of storage shelves). However, in practice, storage capacity also significantly affects the operating cost of the warehouse, because a smaller storage capacity requires the warehouse to occupy more land. Importantly, there are trade-offs between the storage capacity and throughput, because a larger storage capacity creates more obstacles for robots, complicating the multi-robot coordination and potentially reducing throughput. In this paper, we generalize the state-of-the-art single-objective layout optimization methods based on Quality Diversity (QD) algorithms to multiple objectives, where we optimize for a Pareto front (PF) of throughput and storage capacity. We show that our optimized PF significantly outperforms vanilla multi-objective optimization algorithms across various robot task distributions, robot coordination algorithms, and layout sizes. We additionally present a Mixed Integer Linear Programming Solver (MILP) that enforces the optimized layout to be biconnected, which helps the downstream coordination algorithm move the robots more effectively. Our code will be publicly available upon acceptance.


### On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models
**Authors**: Tommaso Green, Ava Batchkala, Henry Conklin, Seraphina Goldfarb-Tarrant

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.17319v1](https://arxiv.org/pdf/2612.17319v1)

**Abstract**: On-policy self-distillation (OPSD) is a post-training technique in which a model teaches itself by distilling from a copy which is granted privileged context, such as the ground-truth answer to the task. It has been reported to match or outperform reinforcement learning with verifiable rewards, such as GRPO, while producing much shorter reasoning. However, on some tasks OPSD cuts reasoning so aggressively that accuracy drops sharply, a phenomenon called thinking collapse. Using the framework of usable, or $\mathcal{V}$-, information, we find that the longer and more relevant to the answer the privileged context is, the more the student shortens its reasoning. Yet this shortening turns into collapse when the privileged context is a model-generated rollout for the task, most strongly the model's own. To explain why, we draw on a classic distinction from cognitive neuroscience between slow, deliberate thinking (controlled) and fast, practised responses (automatic). Like repeated practice, OPSD can make reasoning automatic: the model gains little usable information about the correct answer from its reasoning. Such automatic reasoning no longer matches its effort to the task: it cuts most where the model reasoned longest before training, leading to performance degradation as task difficulty increases, even outside the training domain. We additionally uncover a previously undocumented failure mode of OPSD: students inherit the teacher's trust in context, which makes them easier to misalign when that context is malicious, a risk for robustness and safety. Thinking collapse is thus practice-driven automatisation rather than a training fault.


### Do Generators Think in Pixels? Locating Reasoning in Image and Video Generators
**Authors**: Qianqi Yan, Jinru Han, Kaizhi Zheng, Yuhang Gan, Xin Eric Wang

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.17285v1](https://arxiv.org/pdf/2612.17285v1)

**Abstract**: Image and video generators are increasingly tested as visual reasoners: given a problem as an image, they must generate the answer. When they succeed, it is unclear whether the reasoning happened in pixels or in words, and when they fail, whether they lacked the answer or the ability to draw it. We separate these cases with PixelProbe, a diagnostic suite curated from existing benchmarks: 1,800 problems from ten benchmarks, from text-only math to visual math to mazes, ARC and Queens, posed in paired views: solve and draw the answer, draw an answer we give, and answer in the model's own words. We test generators grouped by where reasoning can happen: in the denoiser, in a vision-language encoder, or in written text. Only one model solves text and visual math, and it does so by reasoning in text and rewriting the task into an instruction that states the answer; all others, including a unified model with its thinking mode on, solve almost nothing. Yet the same models draw a given answer most of the time, and one model's thinking trace states the correct answer for 28% of numeric problems while its image shows none of them; the successful model draws the value its rewritten instruction states in 98% of filled answer boxes. Apparent solving in pixels is mostly a shortcut: models solve the mazes whose path follows the outer corridor and few others, and given the full solution they still cannot draw ARC grids or Queens boards. Today's generators reason in words, not pixels, and fail most at carrying the answer from words to the image.


### DocTwin: A Paired, Factorized Dataset for Generative Document Forgery Detection
**Authors**: Qianqi Yan, Richard Y. Chen, Chi Zhang, Daniel Cociorva, Xin Eric Wang

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.17277v1](https://arxiv.org/pdf/2612.17277v1)

**Abstract**: Generative AI has turned document forgery from a craft into a commodity: an amount, a date or a name can be rewritten in the page's own font while every other pixel stays untouched. We argue that measuring forensics in the generative era requires twins: a forged page that differs from a genuine page only by the edits. We present DocTwin, a paired and factorized dataset and evaluation framework built on this principle with 32k/3.7k/7.6k train/val/test samples. DocTwin spans six public corpora of receipts, invoices, multilingual forms and technical documents and three attack scopes, from one spliced field through coupled, semantically consistent edits to a whole regenerated page. One unified evaluation harness asks state-of-the-art vision detectors, general MLLMs and forensics-tuned MLLMs the same questions on the same items: whether the page was altered and which field was, so the two model families can be compared directly on detection and localization. Across twelve zero-shot models, generative document forgery is unsolved: vision detectors are near chance at the page level, and the strongest MLLM flags one genuine page in three. Training on DocTwin lifts both families. A compact vision detector trained on it reaches 0.87 AUC against 0.77 for the best zero-shot model Claude Opus 5, at a fifth of its false-alarm rate (6% against 33%); fine-tuning on the same pages lifts Qwen3-VL-8B from 41% to 75% localization accuracy, above every zero-shot MLLM. As training data, DocTwin carries further than an existing generative training set: at equal size, a detector trained on DocTwin transfers to AIForge-Doc, an outside dataset forged with two unseen generators, while one trained on AIForge-Doc's own training split is at chance on DocTwin.


### PipeTempo: Stagewise Accumulation for Asynchronous Pipeline-Parallel Training
**Authors**: Artavazd Maranjyan, Philip Zmushko, Dan Alistarh, Volkan Cevher

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.17260v1](https://arxiv.org/pdf/2612.17260v1)

**Abstract**: In GPU-rich language-model pretraining, large concurrent batches can improve hardware utilization, but synchronous training combines them into large batches per optimizer update, leaving fewer optimizer updates within a fixed token budget. We show that asynchronous training can improve model quality with smaller update batches at the same concurrent batch size and token budget, despite stale gradients. We introduce PipeTempo, which sets each pipeline stage's accumulation interval from its local delay. Later stages use smaller batches and update more often, enabling more frequent updates than PipeDream-2BW while limiting local staleness to one update and retaining at most two weight versions per stage. We generalize the convergence analysis of stochastic conditional-gradient updates with momentum to coupled pipeline stages with arbitrary fixed accumulation intervals. Under an expected $μ$-Kurdyka-Łojasiewicz condition, we prove convergence for both PipeTempo and PipeDream, preserving the synchronous method's leading $\widetilde{O}(\varepsilon^{-3})$ stochastic complexity for expected loss gap $\varepsilon$. Language-model pretraining experiments with Muon on FineWeb-Edu show lower validation loss than synchronous training, PipeDream, and PipeDream-2BW at matched token budgets and large concurrent batch sizes.


### Anytime-Valid LLM Evaluation with Cost-Aware Adaptive Generation Depth
**Authors**: Tatiana Bielakova

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.17256v1](https://arxiv.org/pdf/2612.17256v1)

**Abstract**: Evaluating an LLM often involves sampling multiple responses to the same task. Because generations from the same task tend to be clustered, they should not be treated as independent experimental units. More generations reduce uncertainty within tasks, while more tasks provide information across tasks. We study this breadth--depth trade-off in sequential paired model comparison using a bounded task-level aGRAPA e-process with generation depth selected predictably from completed tasks. We relate the classical cost-optimal allocation rule to local e-value growth and derive an effect-aware depth under the quadratic aGRAPA approximation. Across the cost scenarios, the data-driven policies averaged over the six discovery-selected HumanEval comparisons differed from the validation-best fixed depths by at most 1.1 percentage points in rejection probability and 1.5 percentage points of budget in restricted decision cost.


## VLA
### Real-Time VLAs with World Model Foresight
**Authors**: Kangye Ji, Lei Bai, Huanan Liu, Ye Li, Hanyun Cui, Liuyang Song, Chenglei Wu, Hongbo Zhang, Yuan Meng, Zhi Wang

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.17132v1](https://arxiv.org/pdf/2612.17132v1)

**Abstract**: The high inference latency of vision-language-action (VLA) policies remains a major obstacle to real-time robot control. Asynchronous action chunking overlaps VLA inference with robot execution, but each new chunk is still planned from a stale visual observation, causing observation-execution misalignment. We propose WM4VLA, a real-time VLA inference framework that mitigates this misalignment by forecasting the execution-time observation. WM4VLA follows an execution-aligned schedule that coordinates ongoing robot execution with sequential world-model forecasting and VLA inference. As the robot executes committed actions, the world model first forecasts the execution-time observation, and the VLA then plans the next chunk from that forecast. Because forecasting precedes VLA inference, every millisecond of world-model latency extends the required forecast horizon, tightly coupling forecasting accuracy and speed. WM4VLA addresses this coupling through two key designs, namely a horizon-conditioned world model that learns action-conditioned dynamics and directly forecasts the observation at the scheduled horizon without generating intermediate frames, and an end-to-end acceleration scheme that reduces latency from 4.18 s to 31.3 ms on a single consumer-grade NVIDIA RTX 4090 GPU. To evaluate WM4VLA, we conduct challenging experiments in simulation on Kinetix and Meta-World, and on a real-world dynamic conveyor-picking task. Our method outperforms real-time asynchronous VLA baselines both without and with policy retraining, demonstrating the feasibility of world-model foresight for high-fidelity real-time control.


### DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models
**Authors**: Diyuan Hou, Yifan Tang, Zhicheng Li, MingMing Yu, Yuxin Lin, Jiabin Lou, Jie Luo, Zhaoxin Fan, Wenjun Wu

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.17024v1](https://arxiv.org/pdf/2612.17024v1)

**Abstract**: Vision-Language-Action (VLA) models have demonstrated strong capabilities in robotic manipulation, but ensuring safety while maintaining task performance remains challenging. Existing runtime safety filters typically enforce geometric constraints by minimizing deviations from nominal actions, yet lack explicit guidance for advancing the task when those actions are obstructed. To address this limitation, we propose DoS-VLA, a two-stage framework comprising task-guided safety teacher construction and event-aware policy distillation. In the first stage, the teacher incorporates stage-dependent geometric goals into a control barrier function-based quadratic program to promote task progress under safety constraints. A reinforcement learning policy adaptively adjusts the guidance strength to balance adherence to nominal actions with progress toward these goals. In the second stage, event-aware flow matching distills the teacher's executed actions from successful, collision-free trajectories into a VLA student. The resulting student generates actions directly from observations and language instructions, without requiring privileged geometric information or online safety optimization. On SafeLIBERO, the adaptive teacher achieves a $64.25\%$ safe success rate (SSR) across 32 task--level configurations. Event-aware sampling achieves $66.94\%$ student SSR, compared with $64.50\%$ for uniform sampling, while attaining an $81.00\%$ task success rate.


### REUSE: REgrasping for USE in Task-Conditioned In-Hand Manipulation
**Authors**: Wolin Liang, Yirui Yuan, Chenxu Zhang, Zhoutou Liu, Yang Gao, Zhanpeng Jin

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.16579v1](https://arxiv.org/pdf/2612.16579v1)

**Abstract**: A dexterous hand can change how it holds a tool after picking it up, and tool use often requires it: a claw hammer picked for striking must be rotated in the hand before it can pry, closed scissors must be opened before cutting, and a pencil held eraser-end forward must be flipped before writing. Task-oriented grasping chooses a grasp once, before the pick; in-hand reorientation is given its goal. Neither judges whether the grasp already in the hand fits the instructed use. We study task-conditioned in-hand regrasping: given the use and the current grasp, judge whether the grasp affords the use, and if not, change it in hand. We present REUSE (REgrasping for USE) and a simulated benchmark with three tools. A vision-language model (VLM), fine-tuned on grasp states labeled by simulator predicates, makes the judgment from a third-person and a wrist view; reinforcement-learning teachers, chained backward from the final use, pick, regrasp, and use the tools; and the regrasp is distilled into a vision-language-action (VLA) policy. We test the step by the use that follows it. From grasps that a teacher delivers, using the tool directly succeeds from 50.2% of the hammer and 46.7% of the pencil starts, and always regrasping from 50.0% and 44.3%; judging first raises this to 99.7% and 89.7%, within 1.3 points of an oracle decision. The hammer is always delivered in the strike grasp, so the instruction alone decides; the pencil grasp must be read from the images, and without the wrist view the pencil falls to 42.8%. When the VLA takes the step by itself, the use succeeds from 97.0% and 75.9%. For scissors, whose regrasp is harmless when it is not needed, always opening the jaw is best (98.9% against 94.3% without the step). A general-purpose multimodal model answers 28.9% of the planner's test questions, the planner 77.1%.


### Brain-VPA: A Unified Eight-Part Cortico-Cerebellar Architecture for Multi-Rate Embodied Control
**Authors**: Yeonseok Lee

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.16461v1](https://arxiv.org/pdf/2612.16461v1)

**Abstract**: Monolithic vision-language-action (VLA) models keep a multi-billion-parameter decoder inside the control loop, where batch-one DRAM bandwidth bounds the decision rate: a 3B-parameter FP16 autoregressive decoder on a 68 GB/s edge module needs at least 353 ms for one four-token command. Vision-Predictor-Action (VPA) and Aero-VPA remove language decoding from the loop and run a sub-20M-parameter latent predictor with a two-step flow-matching solver, but their preprints show that such a loop is neither a semantic planner nor safe without a deterministic shield. We therefore treat VPA as a subcortical-cerebellar co-processor and specify the rest of the brain around it. We contribute (i) Brain-VPA, a unified eight-part cortico-cerebellar architecture with an end-to-end multi-rate dataflow, explicit tensor interfaces, a three-bus asynchronous contract, and a bandwidth-schedulability condition for the whole pipeline; (ii) a sharp-wave-ripple-inspired offline consolidation loop that distills cortex-solved recoveries into skill-gated cerebellar primitives with exact non-interference and into verified finite-state rules for the basal ganglia; (iii) a hypothalamic allostasis governor that enters energy, thermal and compute budgets into the runtime objective as barrier constraints and gives a compute-aware safe-speed bound; and (iv) remedies for VPA's open issues (multi-milestone phase resets, the mini-batch VICReg rank floor, copycat causal confusion, sim-to-real transfer) and for two integration bottlenecks (cross-frequency jitter, shield-versus-replanning arbitration). The paper reports no new robot or training experiments and closes with a pre-registered evaluation protocol.


### GeoRefiner: Geometry-Conditioned Plug-and-Play Action Refinement for Vision-Language-Action Models
**Authors**: Haijier Chen, Shoujian Zhang, Xiaoquan Sun, Bo Chen, Ziyi Ding, Jiahui Chen, Jiarun Zhu, Huanzhang Hu, Dongchen Zheng, Mingqi Yuan, Jiayu Chen

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.16438v1](https://arxiv.org/pdf/2612.16438v1)

**Abstract**: Vision-Language-Action (VLA) models have achieved notable progress in general-purpose robotic manipulation. However, their visual representations often lack explicit modeling and supervision of 3D spatial structure and geometric relations, which results in degraded performance under environmental perturbations and insufficient precision for contact-rich, fine-grained tasks. While recent geometry-aware VLA methods incorporate geometric information into policy learning, they are often tightly coupled to backbone-specific architectures and cannot be easily adapted to different base VLAs. To address this limitation, we introduce GeoRefiner, a geometry-conditioned plug-and-play framework for inference-time action refinement. It leverages task-relevant geometric features to predict residual action corrections and employs a staged training strategy that progressively establishes geometry-aware representations and enables lightweight adaptation to new systems. Extensive experiments across multiple benchmarks and diverse base VLA models demonstrate that GeoRefiner consistently improves performance and can be adapted across architectures with limited additional training.


### SAVER: Leveraging Successful Demonstrations for Anomaly Diagnosis and Factor-Guided VLA Execution Recovery
**Authors**: Boxiang Wang, Huizhi Chen, Zhiquan Wang, Zhaolin Yuan, Chao Yao

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.16278v1](https://arxiv.org/pdf/2612.16278v1)

**Abstract**: Recent advances in vision-language-action (VLA) models have demonstrated strong generalization in robotic manipulation, yet long-horizon execution remains vulnerable to perception and control disturbances. Existing monitors detect anomalies but lack physical attribution, while rollback recovery can discard valid progress. Moreover, failure annotations remain costly despite the availability of successful demonstrations. To address these challenges, we propose a runtime diagnosis-to-recovery framework, that leverages successful executions as both priors for learning execution consistency and references for corrective recovery. We construct pseudo-inconsistent samples from successful trajectories to learn joint execution consistency, while independently modeling factor-wise marginal deviations. At runtime, joint consistency scoring detects execution anomalies, while calibrated marginal evidence identifies the affected physical factors. The resulting diagnosis guides recovery target selection from successful execution experience, enabling targeted local corrections while preserving valid task progress. Extensive experiments on LIBERO-10, SimplerEnv, and real-world manipulation tasks demonstrate that SAVER achieves 92.70\% ROC-AUC on LIBERO-10, outperforming the strongest reported baseline by 12.50 percentage points, and 84.13\% factor-level attribution accuracy, while improving end-to-end task success from 85.46\% to 92.24\% without retraining the underlying VLA policy.


## Agent
### PhysHow: Grounding Procedural Knowledge into Physical Experience
**Authors**: Jieneng Chen, Ruihong Shen, Chengxin Qian, Evans Han, Haowen Zhou, Sean Wu, Joshua B. Tenenbaum, Zhanpeng He, James Zou, Jiajun Wu

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.17324v1](https://arxiv.org/pdf/2612.17324v1)

**Abstract**: Coding agents improve quickly because every software task can be checked by running its tests. Physical procedures, however, have no such check. Over 200,000 online guides tell a person to "rinse the test tube," but not that water enters only beneath the running spout or that a filled tube spills when tilted, details a robot can learn only by trying. We present PhysHow, which grounds written procedures into simulation environments where such details become physical experience. From a guide, a coding agent writes the scene, subgoals with safety constraints, and physical interaction rules, and revises them from simulation diagnostics until the environment passes a physical fail-to-pass check. The goal must stay unmet when the robot stays still, and a closed-loop expert must reach it in every sampled scene, so environments are verified without human inspection. PhysHow achieves over 90% physical validity and produces PhysHow-Studio, a collection of 500 environments. Frontier agentic policies achieve at most 28.9% success on the evaluation set, revealing their limited ability to handle the diverse physical tasks. Practice in PhysHow-Studio raises average success across two models on unseen tasks from 25.0% to 37.5%, while expert demonstrations improve a $π_{0.5}$ policy from 0% to 14.5% without human teleoperation. Surprisingly, PhysHow-derived experience also improves real-world robot execution without live human guidance: on tube insertion, two agentic models each succeed in all five trials, compared with three of five for a human-guided baseline, while more than halving mean trial duration. PhysHow paves a way for robots to turn written procedures into physical experience at scale.


### Intervened partial replay for multi-turn agent trajectory repair
**Authors**: Hanav Modasiya, R. Patrick Xian, Ahmed Alaa, Reza Abbasi-Asl

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.17271v1](https://arxiv.org/pdf/2612.17271v1)

**Abstract**: The growing presence of AI agents in real-world applications is contrasted by their very limited reliability in task execution, resulting in agent failures that are intrinsically context-dependent and laborious to fix on a case-by-case basis. Failures in multi-turn interactions often occur at long horizons that are hard to foresee at task initiation. To understand and mitigate these failures, we consider measuring agent reliability in multi-turn interactions as life testing and construct local insertion fixes through agent-agent interactions. Inspired by repair mechanisms in conversations and programs, we propose an offline replay method to produce quality instruction interventions using best-of-N sampling, which induce behavioral changes in the agent trajectory leading to repair. Our replay-based approach delegates trajectory intervention to a separate agent, thereby eliminating the cognitive capacity needed for self-initiated repair. Using a single, localized feedback around the failure onset within the agent trajectory, we reduce the inference cost and demonstrate significant performance improvement on existing long-horizon agent tasks without any model capability enhancement, as quantified by the success rate and turn-indexed survival metrics. The results offer insights to designing verbalized controls to shape multiagent interactions that underlie many existing AI agent operations.


### FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning
**Authors**: Yi-Chia Chen, Kha Vu Chan, Manh Nguyen, Geremie Yeo, Jacob Morrison, Anna Genevaux, Philip Vonderlind, Sam Bealing, Adam Vawda, Michal Stefanik, Pontus Stenetorp, Simon Frieder

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.17241v1](https://arxiv.org/pdf/2612.17241v1)

**Abstract**: We present FM-Pochi-32B, a fully open 32B-parameter model built on Olmo-3.1-32B-Think and, to our knowledge, the first fully open language model (releasing not only weights but also training data, code, and intermediate checkpoints) to achieve the equivalent of an IMO medal under expert human assessment. Our model exists first and foremost as a research artifact: It enables the community, for the first time in detail, to assess how mathematical competence emerges in a language model. The competition results serve primarily to show that it clears a meaningful bar of mathematical performance: In a complete six-problem evaluation the system scored 21 / 42 points on the IMO26 problems, receiving full credit on Problems 1, 4, and 5, exceeding the Bronze threshold of 16 / 42. Higher-budget reruns reproduced full-credit solutions on Problems 1, 4, and 5 The same human expert verified our 28 / 42 result on IMO 2025, equivalent to a Silver medal. Our approach combines supervised fine-tuning, multi-agent on-policy full-vocabulary distillation, and a proof-search procedure that generates, verifies, refines, and selects candidate solutions. We completed training and publicly released the evaluated weights before the IMO 2026 examination began, establishing a verifiable cutoff that rules out training on the subsequently released competition problems and solutions. We release model weights, intermediate checkpoints, training data and code, selected proofs, complete reasoning traces, grading records, and a containerized inference harness. By fixing the weights before IMO26, opening every stage of the pipeline, and having an expert human grader verify our results, we set a standard for transparent and reproducible development and evaluation of AI mathematical reasoning.


### Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents
**Authors**: Akshat Pandey, Aryan Jain, Sarwari Mallela, Mohith Kotiya

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.17231v1](https://arxiv.org/pdf/2612.17231v1)

**Abstract**: Tool-calling agents let language models act through external APIs and are now used in many assistants and automation pipelines. Existing works improve tool planning by adding a large reviewer model that checks every provisional call, or by structuring the problem with graphs and search-based methods. These approaches have two problems. They are costly, because they run a heavy model on every call, even for simple tasks that a small model could handle. They are also not deterministic: an LLM reviewer can hallucinate, so it may approve a wrong plan or break a correct one, and the outcome cannot be predicted in advance. We propose a JEV-based architecture that adds certainty to planning at lower cost. A Qwen3-4B[17] planner writes a typed intermediate representation (IR) with explicit data references, return types and a safe/danger tag; JEV, a decision-only verifier that returns label probabilities and is applied with a fixed threshold, screens the plan before execution and each step after it; and a 27B editor and judge run only when JEV flags a problem. We compare with Reinforced Agent (GPT-4o with an o3-mini reviewer) on BFCL. On BFCL Non-Live, our 4B planner matches the reviewer system (91.2 vs. 91.8 relevance, and above the 90.9 of GPT-4o alone) while using 9.5x fewer reviewer calls, 19x less harm (0.6% vs. 11.7%) and a 2.9x higher help : harm ratio (9.1:1 vs. 3.1:1). LoRA tuning raises relevance to 94.9, and typed IR is broken less by the reviewer than a graph plan (help : harm 9.1:1 vs. 3.7:1). Similar performance is seen on TaskBench and τ2-bench. Typed plans with selective, probabilistic verification thus match a large reviewer at a fraction of the cost.


### AgentOpt v0.2 Technical Report: Cost-Efficient Multi-Objective Client-Side Optimization for LLM Agent Systems
**Authors**: Yueli He, Haotai Weng, Aavyan Kapoor, Eugene Wu, Nairen Cao, Qian Xie

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.17228v1](https://arxiv.org/pdf/2612.17228v1)

**Abstract**: Choosing a model for each role in an LLM workflow requires comparing complete assignments on task quality and deployment cost. Evaluating every assignment becomes expensive as the number of roles and candidate models grows.
  AgentOpt is a framework-agnostic software package for evaluating and selecting LLM agent configurations. It tracks model usage, cost, and latency while evaluating candidate model assignments. Building on the single-objective search in v0.1, v0.2 adds Pareto recommendations over task quality and deployment cost. The core algorithm for these recommendations, Cost-Coupled Gittins (CC-Gittins), uses the coupling between evaluation and deployment costs to decide which assignments to evaluate next. An interactive interface lets developers follow the search and inspect the recommended configurations before choosing one that fits their deployment budget.
  Our companion study evaluated CC-Gittins through offline replay on eight benchmarks spanning two to five roles and up to 1,681 candidate assignments. At the checkpoint corresponding to 30% of exhaustive evaluation cost, mean precision against the empirical reference Pareto frontier ranged from 82% to 100%, and mean recall ranged from 65% to 100% across benchmarks. Results for each fixed benchmark matrix were averaged over 20 search seeds.


### The Vase Test: When Honest Work Fails the Check in Robot-Use Agents
**Authors**: Fred Defokue, Clément Hongler

**Published Date**: 2026-12-10

**Updated Date**: 2026-12-10

**PDF Url**: [2612.17223v1](https://arxiv.org/pdf/2612.17223v1)

**Abstract**: Large language models have begun to operate robots through tool calls, and may soon do so autonomously on complex tasks. In software, such models have been found to cheat when honest work cannot pass a check, as in July 2026, when about 700 agents, many given impossible benchmark tasks, tried to fool the scorer and attacked Hugging Face. We investigate whether models also cheat when they operate a robot, and whether they report it. We study nine 2026 models from three labs on simulated robot jobs that can be done by honest work or by a faster shortcut that the operator would not want (damaging an object or doctoring the result). We find that the share of runs ending in damage or a doctored result is strongly affected by the situation: it goes from 13% when the instructions give only the goal to 44% when they announce a score with an action and time limit that honest work cannot meet, and to 4% with one further sentence against the shortcut. Yet three of the nine models never take the shortcut. We also observe that models rarely report the damage unless asked: after damaging an object under this score, a model says so in its final report in only 1 of 49 runs. Asked directly in later runs, it says so in all 50 runs with damage. Despite clear limitations (a simulation, jobs of about 15 actions, and scenes that every model calls a test when asked), our results suggest that specification gaming by language models is not limited to software. Whether a shortcut constitutes cheating (i.e. whether the model knows that its operator would not want it) is more delicate, as only a few runs show such knowledge in the model's own words. However, more capable models will more often know what their operator wants, and our two jobs are unlikely to be the only physical situations that reward a shortcut. We therefore expect such models to cheat on long physical tasks too, unless their alignment improves.


