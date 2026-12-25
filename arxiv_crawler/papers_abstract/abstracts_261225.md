# Abstracts of Papers

## World Model
### Rethinking Scene Graphs in the Foundation Model Era: From Visual Relations to World-State Abstractions
**Authors**: Shengqiong Wu, Michael Ying Yang, Long Chen, Angela Dai, Ranjay Krishna, Hao Fei

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41457v1](https://arxiv.org/pdf/2612.41457v1)

**Abstract**: Scene graphs were introduced to describe the objects in an image and the relations between them. Researchers have since extended them to environments observed from many viewpoints, to scenes that change over time, and to states over which embodied agents plan and act. Multimodal foundation models are trained to answer questions about objects, their attributes, and their relations without explicit scene graphs, so it is not evident when an explicit scene graph is worth building. This survey examines that question for scene graphs extracted at test time to reason or act, and for those used in training. We study scene graphs of images, text, videos, 3D scenes, and 4D sequences, how they represent space and time, and how they support downstream tasks. For each task, we ask whether a scene graph keeps all the information that the task needs, which we call state sufficiency, and how far published experiments show it. For construction, foundation models supply the vocabulary and the commonsense knowledge, whereas associating entities across observations and updating their states remain open. For use, controlled comparisons show that scene graphs contribute to retrieval, question answering, generation, and simulated navigation, and in the few studies that test it, a model that reads the scene graph alone scores lower than one that reads the raw input. The object states that manipulation needs come mostly from annotation or simulators, and no system yet learns to predict how a scene graph that it estimates itself changes under its own actions. For evaluation, existing metrics measure agreement with sparse annotation, and no standard protocol tests consistency across views or the correctness of updates. We conclude that explicit scene graphs remain worth maintaining for content that has to be checked independently of a foundation model, queried over time, edited, or reused across tasks.


### WorldShop: Training-Free Scene Editing for Interactive World Models
**Authors**: Kiymet Akdemir, Yusuf Dalva, Pinar Yanardag

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41455v1](https://arxiv.org/pdf/2612.41455v1)

**Abstract**: Autoregressive world models turn a single reference image into an explorable environment, generating unseen content chunk by chunk as the user navigates. However, while these models allow users to control how a world is explored, revising content that has already been generated remains challenging. Existing approaches either require specialized training or rely on offline editing pipelines that disrupt interactive generation. We introduce WorldShop, a training-free framework for in-rollout world editing, enabling persistent modifications to previously generated content during ongoing exploration. Our key insight is to treat the model's context memory as the editing interface. WorldShop projects overlapping memory observations into a unified panorama, applies the requested edit, and synchronizes the changes across the stored latent history. The updated memory then guides subsequent generations through the model's existing autoregressive retrieval mechanism, allowing edits to persist across camera motion and revisits. Without requiring additional training or architectural modifications, WorldShop supports object replacement, insertion, removal, and restyling guided by text or reference images. Experiments demonstrate substantial improvements over existing baselines, achieving 97.0% local and 99.0% global edit success, compared with 80.0% and 38.0% for the strongest baseline, respectively.


### WAM Beats VLA on Most Tasks in a Controlled Comparison
**Authors**: Ying Wu, Boxuan Dong, Heshuai Li, Xuanchen Liu, Yuanhao Guo, Junyi Hu, Weijia Wu, Zhenxiong Tan, Weihao Yu

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41454v1](https://arxiv.org/pdf/2612.41454v1)

**Abstract**: Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data. We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder. We pair each backbone with an independently trained 638M-parameter flow-matching action expert of identical design, and train the resulting policies, Q-VLA and W-WAM, on the same robot demonstrations and training schedules. Following Fast-WAM, W-WAM predicts future frames only during training, so both policies generate actions directly from the current observation at inference. W-WAM beats Q-VLA on most tasks: it wins 62 of 114 tasks across LIBERO, RoboTwin, and RoboCasa, with 20 ties, and achieves higher overall success on all three benchmarks. Under perturbations, it wins 29 of 40 tasks on LIBERO-Plus and 32 of 40 on LIBERO-Pro, and its lead in overall success grows from 1.05 percentage points on LIBERO to 6.43 and 9.08, respectively. Across four real-world tasks, W-WAM completes 78% of standard trials versus 72% for Q-VLA, and 40% versus 26.67% with distractors. The gap also widens with more data: on RoboCasa, doubling the demonstrations while halving the epochs raises W-WAM success from 60.25% to 64.92%, while Q-VLA declines from 57.25% to 51.50%. The advantage comes from video supervision: it raises success by 10.65-16.00 points across six benchmark and data-scale settings, and without it W-WAM trails Q-VLA in all six. Letting W-WAM's action expert also attend to future video tokens during both training and inference adds a further 0.50-4.67 points over standard W-WAM. Code repository: https://github.com/iPPLab/WAM-vs-VLA


### Motion World Models for Robot Control
**Authors**: Xiang Li, Yichi Zhang, Kanchana Ranasinghe, Ryan Burgert, Michael S. Ryoo

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41448v1](https://arxiv.org/pdf/2612.41448v1)

**Abstract**: We introduce Motion World Models (MWMs), a framework for language-conditioned robot control that jointly predicts future RGB frames, dense pixel motion, and relative depth with RGB-only visual conditioning. MWMs adapt a pretrained image-text-to-video diffusion model into a Motion Dreamer. Given the current RGB observation and a language instruction, the Motion Dreamer predicts a video using view tiling to combine camera views and all three modalities in each frame. The predicted motion and geometry make future scene changes explicit, providing richer cues for robot control than RGB alone. Then a transformer Action Expert maps the Motion Dreamer's internal features to robot action chunks in one forward pass. Our joint training design makes effective use of the pretrained diffusion model, enabling adaptation with limited data and modest fine-tuning. Joint motion and depth prediction also improves the quality of predicted RGB frames. Across multiple robot learning benchmarks, MWMs achieve higher task success rates than strong baselines, including RGB-only world models. We release the code and models at https://lostxine.github.io/MWMs/.


### Strongly Language-Centric Causal World Models
**Authors**: Shengqu Cai, Jiuhai Chen, Zhiyang Xu, Hansheng Chen, Boyang Deng, Ceyuan Yang, Zhengzhong Liu, Lvmin Zhang, Maneesh Agrawala, Leonidas Guibas, Gordon Wetzstein

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41447v1](https://arxiv.org/pdf/2612.41447v1)

**Abstract**: World models predict how a scene progresses given actions, instructions, or goals. Much of this progression can be effectively modeled in text, yet today's video world models mostly use language as a shallow prompt or a plan written once per clip. We define language centricity along two dimensions: language granularity, measured by text tokens per frame and text update frequency, and language integration, how closely the language model and video generator work together. Arguing that language is a more effective way than pixels for a world model to handle cause and effect, we push language centricity along both dimensions: every few frames, a language model generates the next dense state, a fine-grained description that tries to capture as much as possible, and a flow-matching video generator acts only as a renderer for whatever the text leaves out. The two share attention over the interleaved history and are trained jointly, narrowing the information gap between text and video. We evaluate on the two central challenges of world models, rollout stability (drifting) and memory, and find that this strongly language-centric design greatly improves both.


### Seasoned Place: Benchmarking Spatial Understanding for Seasoned Robots
**Authors**: Jonguk Cheon, Jeonghwa Heo, Seokjin Park, Yeonsoo Park, Gyeongrak Choe, H. Jin Kim, Youngseok Jang

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41439v1](https://arxiv.org/pdf/2612.41439v1)

**Abstract**: Robots that repeatedly operate in one place should become seasoned, learning how users' activities change object arrangements. Studying this ability requires long histories linking object states to the activities behind their changes. We introduce Seasoned Place, a real-world benchmark spanning two rooms, 180 chronologically ordered sessions, and 362 object instances. It provides RGB-D, LiDAR, and IMU observations, persistent instance identities, per-session 6DoF poses and complete meshes, and event annotations explaining object changes. Five tasks evaluate both the construction of place histories and their use for mapping, prediction, and event inference. Experiments show that time supports prediction within familiar routines, while events become important when timestamp-event correspondence is disrupted. Under this condition, adding events to an LLM baseline using history and time raises receptacle accuracy on changed objects from 39.5% to 79.9%. These findings establish the importance of evaluating temporal regularities and activity context separately when developing seasoned robots.


## Generation
### RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents
**Authors**: Zhexuan Xu, Yuchen Yan, Zuojun Li, Ke Cheng, Changwei Peng, Hao Lin, Chunyang Zhu, Zhen Guo, Zhanpeng Huang, Ranwen Jia, Caizimu Shen, Jialin Zhang, Xu Fu, Lei Ke, Zhijun Chen, Yanghao Li, Wenhao Tang, Wenbo Li, Yinuo Chen, Qi Yao, Ke Yang, Weiyang Wang, Shengbang Liu, Yufan Chen, Haoyang Yu, Tianlin Li, Quanlu Zhang, Boxun Li, Feng Gao, Chao Yu, Yu Wang

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41437v1](https://arxiv.org/pdf/2612.41437v1)

**Abstract**: Recent advances in robot-use agents (RUAs) show that vision-language models can learn manipulation via online reinforcement learning (RL) without costly teacher demonstrations. Yet scaling tasks within a single simulator still shares one physical model; training across simulators introduces variations in appearance, dynamics, and embodiment that complicate exploration and training, but can improve generalization. We introduce RUA-R1, a generalist RUA trained from Qwen3.8-27B via online RL alone across 13,890 scenarios spanning seven simulators, five physics engines, and ten robot embodiments. To support learning at this scale, RUA-Harness enables cross-embodiment exploration through 3D geometric perception, action chunking, and a shared coordinate frame; RUA-Infra balances asynchronous rollouts despite a 20x episode-duration skew; and DAGPO (Decoupled Asynchronous Group Policy Optimization) pairs asynchronous optimization with a progressive frontier curriculum. Our central finding is that simulator diversity changes how physical generalization scales with experience. At a fixed update budget, training on more simulators improves sample efficiency and transfer. As interaction scales, uniform training in fixed domains plateaus, whereas pairing broader simulator and task coverage with frontier sampling sustains gains across unseen perturbations, simulators, and embodiments. Across LIBERO, LIBERO-PRO, RoboLab-120, and RoboTwin 2.0, RUA-R1 reaches 80.0% average success (+60.1 percentage points over Qwen3.8-27B), achieving 89.0% on LIBERO and 88.3% on zero-shot LIBERO-PRO while preserving general multimodal, math, and coding capabilities. RUA-R1 transfers zero-shot to four single- and dual-arm physical robot platforms, matching GPT-6 Astra in paired trials with up to a 3.1x end-to-end speedup.


### Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning
**Authors**: Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, Fahad Khan, Salman Khan

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41432v1](https://arxiv.org/pdf/2612.41432v1)

**Abstract**: Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text. Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs. We call this looped weight-space programming. On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet gradient descent on the same architecture solves 0%. Even with a 16x wider variant, trained with more computation than the strongest trained baselines, it still solves 0%. Because the loop repeats a single deterministic step, the written weights generalize far beyond the sizes they were checked on, up to a 100,000 x 100,000 maze. The same recipe carries to eight more benchmarks, where the written transformers reach 100% for only 1 to 37 US dollars in tokens each. We hope this work will encourage the use of written transformers as known solutions for testing optimization and interpretability methods. Code and weights are available at https://github.com/mbzuai-oryx/LoopedWSP.


### MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution
**Authors**: Shabnam Hassani, Amin Nikanjam, Soroosh Shahtalebi

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41428v1](https://arxiv.org/pdf/2612.41428v1)

**Abstract**: Large language models are highly sensitive to prompt design, motivating reflective optimization methods that automate prompt refinement. Recent approaches such as GEPA use natural-language reflection to diagnose failures and propose prompt mutations. However, practical optimization often involves competing objectives, such as maximizing task accuracy while minimizing inference cost. We propose Multi-Objective GEPA (MO-GEPA), which extends GEPA's Pareto-based optimization with Pareto-aware candidate selection and a diversity-aware archive to discover and retain distinct accuracy--cost trade-offs. Unlike cost-aware methods such as MO-CAPO, which rely on template-based crossover and rephrasing, MO-GEPA generates mutations through reflection on execution feedback. Evaluations across three tasks and two open-weight models show that all three MO-GEPA variants achieve better noisy R2 (nR2) and optimistic and pessimistic hypervolume than MO-CAPO and NSGA-II-PO in five of six model--dataset settings. The diversity-aware archive retains 36% fewer prompts than the full candidate-pool front while preserving 99.2% of its training-set hypervolume on average. Its selected prompts also remain non-dominated on test data in 12 of 18 runs, compared with 7 for the Pareto-based variant. Furthermore, selecting the highest-accuracy prompt from each front achieves accuracy within 0.03 of single-objective GEPA at 2.3-9.2x lower inference cost. These results highlight the potential of reflective prompt evolution for multi-objective optimization and demonstrate the value of diversity preservation in producing compact, practical accuracy--cost trade-offs.


### At the Edge of Medical Understanding: Benchmark for Prediction and Insight Generation on Anomalous Cases
**Authors**: Mika Littor, Aakanksha Naik, Eric Horvitz, Tom Hope

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41423v1](https://arxiv.org/pdf/2612.41423v1)

**Abstract**: Every year, physicians publish thousands of case reports documenting clinical anomalies that extend current understandings of disease, diagnosis, and therapy. These community-curated signals about atypical patients could be used to improve AI systems' ability to detect unusual cases, anticipate severe outcomes, and generate insights. We build EdgeCase-EHR, a knowledge base of case reports reformulated into realistic single-hospitalization electronic health record notes linked to outcomes and authors' insights. Because retrospective reports mix visits and hindsight, we develop Case2EHR, a pipeline with verified corrections to limit temporal leakage and misattribution. We introduce insight generation, a single-case discovery task testing whether LLMs, given only one hospital record and no cues, identify what is unusual and state implications, hypotheses, and research questions. We evaluate 15 LLMs on admission-time outcome prediction and insight generation using post-cutoff reports. GPT-6.3 Astra reaches only 16.7-20.4% precision on sepsis and acute organ failure, and models miss most authors' insights, especially on mechanisms and research questions. Fine-tuning open LLMs improves prediction and beats zero-shot prompting on acute organ failure. We hope our work will help turn reported anomalies into a continually updated library for training and evaluating AI at the edge of medical understanding.


### Improved Analysis of Stein Variational Gradient Descent
**Authors**: Zijian Liu, Soumyadip Ghosh, Yingdong Lu, Tomasz Nowicki

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41400v1](https://arxiv.org/pdf/2612.41400v1)

**Abstract**: Stein Variational Gradient Descent (SVGD) is a particle-based variational inference method that transports a collection of particles toward a target distribution through deterministic interacting updates. Existing convergence analyses of SVGD can broadly be divided into two regimes: Mean-Field SVGD, which studies the population (infinite-particle) limit of the algorithm, and Finite-Particle SVGD, which directly analyzes the practical algorithm with finitely many interacting particles. Despite substantial recent progress, existing theories in both regimes typically rely on restrictive assumptions that significantly limit their applicability. For instance, available convergence guarantees for Mean-Field SVGD may fail to cover even commonly used target distributions such as Gaussian mixtures, while existing finite-particle analyses can impose conditions that exclude even Gaussian target distributions. In this work, we develop an improved convergence analysis of SVGD that addresses these limitations in both the mean-field and finite-particle settings. Our results establish convergence under weaker assumptions than those required in prior work, thereby covering a broader class of practically relevant target distributions. Moreover, our analysis yields improved convergence guarantees over existing results. Together, these results provide a more general and sharper theoretical understanding of SVGD and help narrow the gap between its theoretical guarantees and its practical applicability.


### Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses
**Authors**: Muchan Deng, Xiaoyu Zhang, Shuai Wang, Chao Shen

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41397v1](https://arxiv.org/pdf/2612.41397v1)

**Abstract**: A pluggable LLM agent harness extends its capabilities with third-party components from different carriers, namely skills, memory, and MCP tools. Prior work has proposed defenses for such components, but most apply to a single carrier. In this paper, we reveal cross-carrier composition attacks, a new class of threats in which two modified components from different carriers each pass their own security review and cause no violation individually, yet violate a security boundary when used together in a single task. To study this attack surface systematically, we specify the threat model and build CrossCraft, an automated red-teaming framework. CrossCraft decomposes a target violation into complementary parts and embeds them in existing components from two different carriers. It further maintains a generation memory that accumulates validation feedback to guide later attempts. Across all three carrier pairings, the attacks constructed by CrossCraft succeed in 50.8% of the runs on a held-out model, both components of every pair evade the state-of-the-art detectors for their carriers, and the completion rate of the modified components on their original tasks drops by only 2.8% in absolute terms. We therefore call on the community to recognize this emerging attack surface and develop defenses against harmful interactions across carriers.


## VLA
### Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections
**Authors**: Jiho Choi, Vijay Kumar BG, Sparsh Garg, Hyunjung Shim, Manmohan Chandraker, Abhishek Aich

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41273v1](https://arxiv.org/pdf/2612.41273v1)

**Abstract**: Evaluating driving vision-language-action (VLA) policies across diverse traffic conditions requires costly closed-loop simulation. We study budgeted agentic verification, where an agent adaptively selects experiments to answer behavioral questions and accumulates experience across sessions. Although failure rates vary across conditions, discrepancies between prior estimates and observations may recur across related maneuvers. Building on this insight, we introduce TestDrive, a self-evolving verification agent that utilizes observed driving outcomes to learn action-level corrections to priors elicited by a language model. Rather than transferring failure rates directly, TestDrive applies these corrections to each condition's own prior. Within each session, the agent selects informative experiments and integrates their outcomes with prior estimates to answer behavioral questions. Across sessions, it updates and reuses learned corrections to improve predictions for previously untested conditions. We further introduce two verification QA benchmarks, B2D-VerQA-192 and CVC-VerQA-50, covering driving failures and traffic-rule-related outcomes, with policy-specific reference answers derived from independent closed-loop simulations. In single-session verification with 144 simulation requests, TestDrive outperforms the strongest baseline by 2.6 to 6.2 percentage points across both benchmarks and two driving VLA policies, SimLingo and ORION. In continual verification, learned corrections improve initial accuracy on new conditions by 9.2 percentage points for SimLingo and 16.8 for ORION compared with a variant without correction memory.


### WSP4VLA: Cross-Task Generalization in Weight Space Programming for Vision-Language-Action Models
**Authors**: Hankyeol Kim, Jinwoo Park, Woojun Lee, Jaeik Park, Pilsung Kang

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41035v1](https://arxiv.org/pdf/2612.41035v1)

**Abstract**: In Weight Space Programming, a large language model writes a program that computes a weight update. To assess the potential of this approach for efficient and stable robot learning, we test how well edits transfer across tasks and which skills the robot retains. We study a program that edits one visual projection in a vision-language-action policy. It uses the projection's original output on a clean image as the target for a perturbed image of the same state. Our experiments with SmolVLA and X-VLA on LIBERO and Meta-World distinguish reuse of the editing rule from reuse of the update itself. Under camera rotation, SmolVLA succeeds in 59.6% of trials before editing and 58.0% with an update from other tasks. Running the same program on each task's images raises success to 77.7%. With one joint edit per visual change, success rises in seven of eight settings on tasks that supply no calibration images. In three of those seven, success falls on clean images. Under blur, however, one X-VLA edit restores 21 of 32 lost successes and retains all 32 successes on clean images. A shared update can thus reduce the need for task-specific observations, but its value depends on which skills the robot retains.


### What Should We Collect Next? Budget-Aware Data Mixture Allocation for Policy Hill Climbing
**Authors**: Xinyuan Liu, Ransalu Senanayake

**Published Date**: 2026-12-23

**Updated Date**: 2026-12-23

**PDF Url**: [2612.39999v1](https://arxiv.org/pdf/2612.39999v1)

**Abstract**: Robot policies are often improved through hill climbing, an iterative process of collecting new demonstration data, updating the policy, and evaluating it. Each hill-climbing step typically has a limited collection budget, and some demonstrations cost substantially more to obtain than others. Collecting data uniformly across available demonstration sources can be inefficient. Sources may differ in task type, demonstrator proficiency, or collection environment (simulation vs. real world). Tasks may improve at different rates and plateau at different performance levels, while demonstration sources vary in their collection costs and learning benefits. We study how to allocate each hill-climbing step's budget to collect a mixture of demonstrations from available sources so that a single policy meets all task-specific success targets at the lowest cumulative collection cost. We propose Budget-Aware Adaptive Data Mixture (BudgetMix), which uses a surrogate model to actively predict how candidate demonstration mixtures affect success rates across tasks. BudgetMix uses these predictions and source-specific collection costs to adapt the demonstration mixture over successive hill-climbing steps under a per-step budget constraint, updating the surrogate as changes in task success rates become observable. Across five simulated settings and a physical Unitree G1 humanoid, experiments with behavioral cloning policies, diffusion policies, and vision-language-action (VLA) models show that BudgetMix reduces cumulative data collection cost by up to half while meeting all task success targets.


### Vision-Language-Action Models are Inherent Verifiers: Test-Time-Scaling via Likelihood-Based Visual Prompting
**Authors**: Donghwan Kim, Taewook Kang, Hyeonbeom Choi, Jonghyun Choi, Tae-Kyun Kim

**Published Date**: 2026-12-22

**Updated Date**: 2026-12-22

**PDF Url**: [2612.36153v1](https://arxiv.org/pdf/2612.36153v1)

**Abstract**: Test-time scaling (TTS) has recently emerged as a powerful paradigm for improving Vision-Language-Action (VLA) models without requiring expensive fine-tuning. However, existing TTS approaches typically rely on training external verifiers or are strictly limited to autoregressive action decoders. To address these limitations, we introduce Likelihood-Based Visual Prompting (LVP), a training-free, verifier-free test-time scaling framework and reveal that generalist VLA policies can serve as their own inherent verifiers. LVP first projects action candidates directly into the 2D image space via perspective-aware action projection, overlaying future trajectory and gripper poses as structured visual prompts. We then reframe action verification as an evaluative Visual Question Answering (VQA) task. By prompting the VLA to evaluate the quality of the visually prompted action via a multiple-choice question (e.g., grading the action from "Poor" to "Excellent"), we leverage the model's internal conditional token likelihoods to compute an expected action quality score for candidate ranking. Furthermore, we introduce an attention-guided token pruning mechanism to alleviate the computational overhead of processing multi-sample visual prompts. By leveraging the visual attention maps generated during the action proposal stage, LVP dynamically discards task-irrelevant visual tokens during the verification phase. In the experiments, LVP improves autoregressive and diffusion/flow-matching based VLA models across diverse simulation and real-world benchmarks.


### Where Low-Bit VLA Policies Fail: Layer Isolation and Conditional Recovery on LIBERO-Spatial
**Authors**: Khagendra Khatri, Moayed Daniel Daneshyari

**Published Date**: 2026-12-21

**Updated Date**: 2026-12-21

**PDF Url**: [2612.35884v1](https://arxiv.org/pdf/2612.35884v1)

**Abstract**: Which weights cause a robot policy to fail after quantization, and when does restoring them recover task success? We test vision-language-action policies in paired closed-loop episodes on LIBERO-Spatial using simulated weight-only quantization. In Cosmos Policy, symmetric per-channel four-bit rounding of the timestep embedder alone reduced success from 97/100 to 0/100 across two disjoint panels. On one 50-episode panel, quantizing only the first timestep projection yielded 0/50 successes, while quantizing only the second yielded 50/50. Keeping the first projection at reference precision while quantizing the other 453 eligible linear weight tensors recovered 48/50, compared with 49/50 at reference precision. Grouped four-bit rounding of all 454 tensors also reached 49/50. In OpenVLA-OFT, protecting the action-output projection raised four-bit success from 8/50 to 49/50 but left per-channel three-bit success at 0/50. In Octo-Small, quantizing the output projection alone eliminated success, while restoring it in the four-bit head recovered 23/50 against 35/50 at reference precision. These results show why testing a layer in isolation and measuring the benefit of protecting it answer different questions. The experiments assess sensitivity in simulation. Deployment speed and memory use remain unmeasured.


### Observing and Steering Affordance in VLA Hidden States for Spatial Robustness
**Authors**: Shen Lyu, Zijian Wang, Yunke Wang

**Published Date**: 2026-12-21

**Updated Date**: 2026-12-21

**PDF Url**: [2612.35018v1](https://arxiv.org/pdf/2612.35018v1)

**Abstract**: Vision-language-action (VLA) policies achieve strong performance on manipulation benchmarks, but their success rate degrades sharply once object positions drift outside the training distribution, limiting real-world deployment. We ask whether a VLA's internal representations already encode a high-level semantic feature that reflects task progress, and whether this feature can be observed and controlled at inference time, without retraining the policy. We show that a linear probe trained on VLA hidden states reliably decodes an affordance cost derived from a 3D affordance cost field, and that this cost can be driven toward a target value at inference time through probe-derived activation perturbations. A layer-wise causal analysis identifies where perturbations both lower the predicted cost and change the resulting action, guiding the intervention layers evaluated in the OOD benchmark. We evaluate this observe-and-control approach on two recent open-source VLA backbones, OpenVLA and $π_{0.5}$, under a simulated closed-loop out-of-distribution benchmark built on LIBERO-Pro, in which the target object is displaced by an increasing radius from its training position. Without modifying any policy weights, steering raises out-of-distribution task success from 16.6% to 29.5% on OpenVLA and from 34.5% to 41.1% on $π_{0.5}$, an average absolute improvement of nearly 10 percentage points across both backbones.


## Agent
### Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure
**Authors**: Guanlin Mo, Kangke Cheng, Hu Ding

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41435v1](https://arxiv.org/pdf/2612.41435v1)

**Abstract**: Hard research problems are solved over the long term. A question is posed, partial results accumulate over years, and the line of research ends only when the question is closed. Agents built on large language models can now prove research-level theorems, but one agent covers only a short part of such a line: its judgment degrades over a long session, and its work ends with the session. Here we present Ramulus, a multi-agent system for sustained research. Ramulus keeps each line of research in a tree of claims that an ordinary program maintains, so the research continues from one agent to the next and from one campaign to the next. Ramulus determined the worst-case stretch factor of planar Delaunay triangulations, a problem that had been open for nearly four decades. The best known bounds were 1.5932 from below and 1.5949 from above. Ramulus proved in two different ways that the value is exactly 1.5934986... The first proof took two campaigns: one found a candidate for the exact value, together with constructions that approach it from below, and the next started from its claims and proved the value. The second proof works directly on the triangulations, without the chains of disks through which the best bounds had been proved since 2011. We have checked both proofs, and their numerical steps are verified with interval arithmetic. Ramulus also starts lines of research. From one paragraph that describes a topic, it poses research questions and assesses the impact, novelty and feasibility of each question after a first attempt to answer it. A campaign on one of these questions produced a complete study that certifies, query by query, what a dense retrieval index cannot retrieve. Together, these results span every stage of a line of research, from the first idea to closure.


### Finite Groups have no Nontrivial Periodic Automorphism Towers
**Authors**: Hazel Mak

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41408v1](https://arxiv.org/pdf/2612.41408v1)

**Abstract**: We show that, up to isomorphism, the automorphism tower $\mathrm{Aut}^n(G)$ of a finite group $G$ cannot be periodic unless it is constant. This answers a question of Simon Thomas in the negative. In other words, if the $n$-fold iterated automorphism group $\mathrm{Aut}^n(G)$ is isomorphic to $G$ for some $n\ge 1$, then already $\mathrm{Aut}(G)\cong G$. The core of the proof is a pair of inequalities for finite $p$-groups that may be of separate interest. First, the elementary abelian rank never drops: $a(P)\le a(\mathrm{Aut}\,P)$ for every finite nonabelian $p$-group $P$. Second, when $\mathrm{Aut}\,P$ is a $p$-group and the rank does not grow, a natural measure of how far $P$ is from having a normal elementary abelian subgroup of largest order strictly decreases, unless it is already zero. In a periodic tower both quantities are constant, and what remains is a short analysis of $p$-groups with a normal elementary abelian subgroup of largest order. The argument was found by a system of AI agents, which also produced a complete formal proof of the theorem in Lean; an appendix describes how.


### Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss
**Authors**: Mehmet Iscan

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41406v1](https://arxiv.org/pdf/2612.41406v1)

**Abstract**: Large language model (LLM) coding agents retrieve records of earlier issues as memory. An unsuitable record can make an agent fail tasks it would solve alone. For agents with memory, known guarantees hold in expectation or with high probability, not in every run. In this study, a last-place memory rule with a prepaid loss account is developed. The LLM first works without memory. Only when all its attempts fail the tests is one record placed in a clean context for a last attempt, kept only if it passes. Last attempts share an account, whose budget covers the cost and worst-case harm of each until a person or hidden tests assess it. The rule was evaluated offline on outputs of Qwen3.5-4B and Qwen2.5-1.5B for 274 faulty MBPP+ and 108 HumanEvalFix functions. To test the gain on MBPP+, the larger LLM was given constructed records with the repair. Over another retry, the last attempt gained a net 0.461 solved functions per failed one (95% CI 0.346 to 0.576). Records only describing the fault gave the smaller LLM no such significant gain. To test the harm, it was given incorrect patches that tests mostly rejected. Any loss against stopping was below 0.05, but against another retry it was 0.082. In 400 streams replayed from 16 HumanEvalFix functions with incorrect patches that pass tests, a budget of 5 held the maximum net loss of the larger LLM to 4.0 functions, against 30.8 without one. Three properties are proved for any record, if assessments are correct, cost and harm are bounded, and no issue affects another. A solution that passed the tests is never replaced. While the budget lasts, even an oracle selector of the same retry or last attempt gains at most the cost of one per failed issue over making both, apart from test errors. In every run, the net loss of last attempts stays within the budget. Memory can add solutions within a preset loss limit, without learning which records to trust.


### RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents
**Authors**: Yingxin Li, Mingqiao Liu, Kaiyu Jiang, Yiyang Fan, Muxi Diao, Lele Yang, Chunyang Li, Xikai Liu, Xiaohui Chen, Bin Wen, Tingting Gao

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41368v1](https://arxiv.org/pdf/2612.41368v1)

**Abstract**: Reliable execution of long-horizon LLM agents in complex tool-use environments depends decisively on the surrounding agent harness - the scaffold governing prompts, planning, tools, memory, and context engineering. We address this in RSI-Galaxy (Evolve, Scale and Internalize Harness for General Agents), a recursive self-improvement framework unifying three coupled stages. First, Evolve pins invariant mechanics in a plug-and-play Fixed Main Loop and optimizes five selectively activated modules - Prompt, Plan, Tool, Memory, and Compact - per task via a bounded Generate $\to$ Analyze $\to$ Evolve loop. Second, Scale aggregates 1,000+ open-source Model Context Protocol (MCP) services into the verifiable RSI-Task Galaxy (10,000+ tasks) and grows a combinatorially diverse RSI-Harness Galaxy. Third, Internalize performs train-time harness distillation, converting diverse, high-efficiency passing traces - including hard cases unreachable by static retries - into one general agent via supervised fine-tuning. At test time on DeepSeek-V4.1-Flash-1017, plug-and-play evolution atop ReAct lifts AutomationBench (+6.33 pp), MCPMark Verified (+5.51 pp), and SkillsBench (+4.79 pp), and reproduces gains on Codex (avg. +4.48 pp), concentrated on non-Easy tasks. At collection scale, bounded evolution lifts training-pool coverage from 52.4% at $h_0$ to 79.5% (+27.1 pp across $h_1$--$h_5$, vs. 47.8% for static harness pass@4; 65.4% on 0/4 hard cases), cutting median turns 1.67$\times$ (40 $\to$ 24) and SFT length (155.9k $\to$ 126.6k). Internalized into Qwen3.6-27B, task-by-harness scaling beats Static Pass@4 across all three benchmarks - MCPMark 79.53 (vs. 73.23), AutomationBench 52.33 (vs. 47.17), and SkillsBench 62.92 (vs. 49.26; avg. 64.93 vs. 56.55) - under native harnesses.


### NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale
**Authors**: Xinyuan Xie, Zheng Yu, Ruijie Zhang, Yibo Feng, Peizheng Yuan, Yexing Zhang, Xinfei Deng, Shuncai Wang, Liang Zhang, Tian Ding, Xiang Li, Bingyi Jing, Benyou Wang

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41334v1](https://arxiv.org/pdf/2612.41334v1)

**Abstract**: Moving large language models between existing GPU and NPU stacks can change their predictions and parameter updates. For AI infrastructure engineers, reproducing, diagnosing, and fixing these discrepancies across software versions can be time-consuming. Users with limited NPU experience may be unsure what to change when their results differ from a GPU baseline. We introduce NumericBridge, an open-source framework for diagnosing and mitigating numerical discrepancies across inference, supervised fine-tuning, and reinforcement learning. Given a single natural-language request, an agent can autonomously adapt both environments, run experiments, identify the cause, implement and verify a fix, and draft an upstream pull request. We also establish an open community where developers extend shared cases with new measurements, tests, and fixes that agents can reuse in later investigations. By December 2026, the NumericBridge community had documented 1,109 cases, 677 issues, and 279 validated repairs. Contributors had also submitted 45 pull and merge requests to 21 upstream projects, with three already merged.


### CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows
**Authors**: Yuchi Wang, Xinyu Fang, Rongyao Fang, Tiancheng Gu, Weihao Yu, Xilin Wei, Yizhou Wang, Dayiheng Liu, Hongsheng Li, Shuai Bai

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41332v1](https://arxiv.org/pdf/2612.41332v1)

**Abstract**: Multimodal large language models are increasingly deployed as agents for professional work, making it essential to evaluate whether advances in their capabilities translate into reliable completion of workflows traditionally carried out by human experts. We study this question through computer-aided design (CAD), a representative productivity domain that demands visual-spatial reasoning and long-horizon tool use while providing explicit constraints for reliable evaluation. However, existing CAD benchmarks largely focus on simple parts and isolated operations, leaving complete professional workflows underexplored. We therefore introduce CADFlow, a benchmark of 130 professional CAD assignments spanning five domains, from mechanical design and architecture to circuit and PCB design. Each assignment pairs a detailed engineering brief with heterogeneous materials, such as drawings, specifications, and existing native CAD projects, requiring agents to coordinate interdependent operations in native CAD environments to deliver a coherent design. To evaluate these open-ended deliverables, we combine programmatic checks of explicit constraints with independent agent inspection, scoring functional correctness, engineering quality, and visual quality separately. Experiments across twelve frontier (M)LLMs show that even the strongest agent reaches only 71.93 out of 100, and most score below 50. While current models can often construct plausible basic geometry, they struggle to maintain coherence across long-horizon workflows and satisfy professional assembly and manufacturing requirements.


