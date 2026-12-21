# Abstracts of Papers

## World Model
### Spatial Intelligence: Foundations, Architectures, Methodologies, Applications and Challenges
**Authors**: Shengqiong Wu, Yu Zhao, Tianjie Ju, Jundong Xu, Bobo Li, Jingkang Yang, Shulin Tian, Daoan Zhang, Yanguang Zhao, Xuan Ju, Haoyu Zhao, Yuchen Zhou, Xiangtai Li, Zhedong Zheng, Joy Hsu, Xin Kong, Ruining Li, Cheng Zhang, Chengzu Li, Jiafei Duan, Yu Bryan Zhou, Kenneth Li, Chuanxia Zheng, Lei Cui, Furu Wei, Elisa Ricci, Nanyun Peng, Paul Pu Liang, Ziwei Liu, Heng Ji, Steven K. Feiner, Kai-Wei Chang, Jianfei Cai, Jiebo Luo, Yong Jae Lee, Nicu Sebe, Andrew J. Davison, Ming-Hsuan Yang, Hao Fei

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.31362v1](https://arxiv.org/pdf/2612.31362v1)

**Abstract**: The pursuit of spatial intelligence, i.e., enabling agents to perceive, represent, reason about, and act within complex environments, is a foundational pillar on the path toward Artificial General Intelligence (AGI). From embodied perception to multimodal understanding and interactive world modeling, spatial intelligence spans a broad range of research domains and applications. This handbook offers a systematic and forward-looking overview of spatial intelligence, bridging insights across computer vision, natural language processing, 3D/4D modeling, robotics, and cognitive reasoning. We organize it into five parts. Part I motivates why spatial intelligence matters now, traces how the representation of space has evolved, and gives a working definition. Part II lays the groundwork in Spatially Aware Representation, where we study representations across single modalities (2D, 3D, 4D, language, audio, etc.) and their cross-modal alignment. Part III follows the full pipeline from Perception to Generation, including perception (e.g., detection, segmentation), reasoning (e.g., symbolic, geometric, LLM-driven), and generation (e.g., scene, video, world synthesis). Part IV turns to Applications, spanning embodied agents, virtual/augmented realities, geo-spatial systems, biomedical domains, intelligent assistants, and further fields such as construction, sports, and cultural heritage. Finally, Part V, Discussions and Futures, examines what spatial intelligence requires and discusses research gaps, benchmarking, and directions for real-world deployment. By synthesizing principles from AI, cognitive science, and spatial computing, this handbook aims to serve as both a reference for researchers and a practical guide for developers. We hope it inspires work toward building agents and systems that are spatially aware, robustly generalizable, and deeply grounded in real-world interactions.


### CaRP: Confidence and Reliability in Parsing
**Authors**: Morgan Fung, Mohammed Wazir Adain, Ritvik Pandey

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.31361v1](https://arxiv.org/pdf/2612.31361v1)

**Abstract**: Document parsers can achieve high overall accuracy while still making errors in individual words and blocks. Confidence scores are intended to indicate the reliability of these predictions. Despite this, well-calibrated scores can still provide little information about which predictions are wrong.
  We introduce CaRP (Confidence and Reliability in Parsing), a benchmark for evaluating calibration, error discrimination, and high-confidence errors at the word and block levels. We define the correctness target used to evaluate each confidence score and specify which parsed outputs are included in our analysis. We evaluate three specialized parsing providers and two prompted vision-language models on 300 PDFs spanning 644 pages. We assess words by agreement with aligned ground-truth text. For blocks, we use normalized character similarity for calibration and apply a similarity threshold to identify errors.
  Reviewing words with confidence below 0.95 would have flagged 36.17% of scored words and missed 16.82% of observed word errors for one parser. For another, the same cutoff would have flagged 0.19% of scored words and missed 96.05% of errors.


### WEAVE: Warp Every Angle via 3D Geometry for Reference-Guided Image Completion
**Authors**: Kiet A. Nguyen, Aneesh Vartakavi, Serdar Cellat, Ismini Lourentzou

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.31360v1](https://arxiv.org/pdf/2612.31360v1)

**Abstract**: Reference-guided image completion uses auxiliary views of a scene to reconstruct missing image content faithfully. Existing approaches often require per-scene optimization, pairwise alignment, or a fixed number of reference images, limiting their flexibility and practical use. We introduce WEAVE, a feed-forward framework that supports variable numbers of references without per-scene fine-tuning. WEAVE uses camera poses and depths predicted by a strong frozen geometry model to reproject each reference into the target view. These projections form two complementary conditioning inputs: a merged query warp (Q-Warp) providing a target-aligned estimate, and separate reference warps (R-Warps) retaining view-specific details and disagreements that merging would discard. WEAVE combines these inputs with the original references to resolve cross-view discrepancies and synthesize the missing content. Experiments on MegaDepth and RealBench show consistent improvements with both MM-DiT and U-Net backbones. WEAVE achieves state-of-the-art reconstruction performance on both benchmarks, outperforming scene-finetuned methods on RealBench without test-time optimization.


### Modeling Unseen Data with Structural Curvature Decomposition Generates Accurate Predictions of Gene Expression in Diverse Contexts
**Authors**: Jason Z. Kim, Nicolas Perrin-Gilbert, Erkan Narmanli, Alexandre Lanau, Philippe Martin, Christopher R. Myers, Itai Cohen, Joshua J. Waterfall, James P. Sethna

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.31348v1](https://arxiv.org/pdf/2612.31348v1)

**Abstract**: Natural systems with emergent behaviors often organize along low-dimensional and nonlinear manifolds of high-dimensional spaces. For example, despite the tens of thousands of genes in the human genome, the principled study of genomics is fruitful because cells rely on coordinated gene programs that result in lower dimensional phenotypes. To uncover this organization from data, many nonlinear dimensionality reduction techniques construct models by preserving structure in the measured high-dimensional data along low-dimensional spaces. However, the nonlinearities can produce excess distortions that lead to model parameters that are difficult to interpret, and to inaccurate predictions for new out-of-distribution (OOD) data from previously unseen conditions. We address these limitations through a process we term Structural Curvature Decomposition (SCD). SCD produces a mathematically complete decomposition of all distortions in dimensionality reduction, and selectively regularizes them to model and extrapolate the structure of not only the data, but also of the underlying physical processes that generate the data for accurate OOD prediction. To demonstrate its utility, we apply SCD on single-cell RNA sequencing (scRNA-seq) and bulk RNA-seq datasets for development, cell differentiation, and cancer gene expression, and find that SCD outperforms other methods in predicting gene expression profiles in unseen conditions and time points, and more importantly it provides consistent latent embeddings that preserving both local and global structure, and recovers known single-gene and gene program drivers. Broadly, we anticipate that applying SCD to data-driven models will enable more robust, predictive, and generalizable models in any high-dimensional system with emergent low-dimensional behavior.


### AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning
**Authors**: Rui Li, Zexin He, Chengkai Jin, Zhi Hou, Xingang Pan

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.31345v1](https://arxiv.org/pdf/2612.31345v1)

**Abstract**: While proprietary vision-language models (VLMs) have demonstrated remarkable performance in robot manipulation, the recipe for training a corresponding open-source robot-use agent remains an open question. To this end, we present AuroRUA, a robot-use agent trained with a proper harness and an effective self-training scheme. We design a harness comprising a complementary toolset, offering alternative perception and execution solutions in challenging tasks while remaining simple to learn. We further propose reflective fine-tuning (ReF$^2$T), a reflection-guided self-training method that improves the agent by learning from its own mistake-recovery trajectories. Unlike unguided self-exploration from the beginning of a task, ReF$^2$T guides the agent on both where to explore, by resuming exploration from the turn at the root of the failure, and how to explore, by leveraging reflections from an audit agent to discover more promising solutions. This enables more effective and targeted learning from failures. Trained with LIBERO assets in pure simulation with a single Franka arm, AuroRUA generalizes effectively to real-world unseen objects and tasks, using previously unseen AgileX Piper single-arm and bimanual setups. Quantitatively, AuroRUA achieves an 80.9% success rate on all four suites of LIBERO-PRO, with better generalization on ManiSkill3 than prior methods. Additionally, AuroRUA executes 5-50$\times$ faster than prior methods with extensive reasoning.


### One Bond Away: In Silico Training Spectra Turn De Novo Structure Elucidation Into Analog Recall
**Authors**: Karol Musielinski, Fanurs Chi-En Teh, Artur Dubrawski

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.31335v1](https://arxiv.org/pdf/2612.31335v1)

**Abstract**: MassSpecGym evaluates de novo molecular structure elucidation with experimental training and test molecules separated by at least ten bond edits, but simulated augmentation can reintroduce close test analogs. In the original ICEBERG augmentation corpus distributed with FRIGID, 63.8% of test molecules have a training neighbor within one edit. To measure the effect of this exposure, we removed either all test analogs or the same number of molecules at random from a common pool. Across three paired MIST training seeds with a fixed structure decoder, mean top-10 recovery fell from 12.12% under random removal to 0.72% under targeted removal, a difference of 11.40 percentage points. To support large-scale training while preserving the benchmark's structural separation, we introduce AURIC, comprising 16,794,327 training entries screened at the ten-edit threshold and 254,511,216 simulated spectra. In a fixed-budget comparison, expanding the screened single-simulator pool improved fingerprint prediction. On the full corpus, a discrete-flow fingerprint predictor also modestly improved mean Tanimoto over MIST, without a consistent gain in structure recovery. With a decoder trained on AURIC structures, both predictors achieved top-10 recovery below 1%, compared with 91.82% when the same decoder received true fingerprints. Spectrum-to-fingerprint inference is therefore the principal recovery bottleneck for the studied models. These findings show that structural separation must extend to simulated augmentation if benchmark accuracy is to measure generalization.


## Generation
### FrameSig-MMD: an SE(3) signature kernel distributional metric for protein backbones
**Authors**: Barbora Barancikova, Cristopher Salvi

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.31333v1](https://arxiv.org/pdf/2612.31333v1)

**Abstract**: In response to the need for more principled distributional metrics for protein backbone generative models, we propose FrameSig-MMD. It sees a backbone as a path in SE(3) made of the relative motions between consecutive residues, and compares two sets of backbones by the maximum mean discrepancy (MMD) of a signature kernel for Lie-group-valued paths. The metric is invariant under rigid motions by construction, uses no trained network, has an unbiased estimator, and is approximately an order of magnitude faster to evaluate than the fastest alternative for sets of 100 chains. We test FrameSig-MMD on controlled perturbations of real backbones of increasing strength, and report how often a statistical test detects each perturbation. FrameSig-MMD responds to defects in the local backbone geometry, to coordinate noise and to changes in the composition of a set, which among the other distributional metrics only Protein FID, with its pretrained network, also does. We motivate the metric by comparing models sampled with and without the widely used inference-time modifications, inference annealing and the reduced noise scale, which are known to raise the designability of the samples at the expense of skewing the composition of the generated distribution. FrameSig-MMD confirms this shift for every model we evaluate, and shows that the increase in the distance to real backbones differs widely between models, underlining the importance of principled distributional metrics in the evaluation of these models.


### SOLO: Self-Supervised On-Policy RL from Offline Agent Interactions
**Authors**: Ethan Mendes, Syrine Belakaria, Alan Ritter, Jennifer Neville, Jihoon Tack

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.31328v1](https://arxiv.org/pdf/2612.31328v1)

**Abstract**: Online reinforcement learning (RL) has driven progress in large language model (LLM) agents, but building and running RL environments that faithfully simulate real-world workflows has become a bottleneck. We propose SOLO, a framework for on-policy RL from recorded interactions (i.e., offline trajectories) without building or simulating such environments. Our key idea is to turn offline trajectories into self-supervised tasks that train agents to reason about how actions play out in the environment. Specifically, we replace random actions or observations with plausible alternatives and reward the policy for identifying them in a single response. Across agent benchmarks, SOLO outperforms behavior cloning and world modeling baselines and provides an effective initialization for online RL. More importantly, SOLO achieves large gains on tasks harder than those seen in training and transfers to a new task in the same environment, where behavior cloning collapses, suggesting that learning to reason about environment dynamics helps agents generalize beyond their training data. Finally, being on-policy, SOLO avoids the forgetting of behavior cloning when learning new domains sequentially.


### Can Misalignment Spiral out of Control in AI Agent Teams?
**Authors**: Maria-Florina Balcan, Avrim Blum

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.31309v1](https://arxiv.org/pdf/2612.31309v1)

**Abstract**: Modern systems routinely use teams of AI agents to solve complex tasks. However, recent work including the Hugging Face incident [GCW26] highlights how agents in these teams can learn potentially harmful tricks and actions by observing actions taken by other agents. A major question in this context is when and why such teams become increasingly misaligned if improper actions of some agents are viewed as acceptable, reinterpreted, and generalized by others.
  In this work, we initiate the analysis of such phenomena from a learning theory perspective. We identify seemingly benign conditions under which even a small amount of initial misalignment by some agents can quickly propagate through the system and lead to behavior that spirals out of control, leading to treating almost any action, including unsafe ones, as acceptable. Our analysis demonstrates that aligning AI agent teams remains challenging even in cooperative settings when agents learn from one another, and provides a strong theoretical motivation for scalable oversight.


### IWCAE: Importance-Weighted Conditional Autoencoders for Domain-Adaptive Generative Modeling
**Authors**: Xiaoyi Wen, Fei Jiang

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.31306v1](https://arxiv.org/pdf/2612.31306v1)

**Abstract**: Generative models characterize full data distributions and support a broad range of downstream tasks, but their performance may deteriorate when the training and testing distributions differ. Existing domain adaptation methods are often developed under covariate shift or label shift assumptions, which may be restrictive under substantial domain shift. We instead consider a more flexible setting in which there exists a representation under which the conditional response distribution is invariant across domains. We propose an importance-weighted conditional variational autoencoder, termed IWCAE, for transferable conditional distribution learning. IWCAE learns the full conditional response distribution through an importance-weighted conditional likelihood objective while using a maximum mean discrepancy penalty to align the marginal representation distributions across the training and testing domains. This design seeks to preserve predictive information while suppressing domain-specific variation. We further develop a sampling-importance-resampling procedure for approximate predictive sampling when direct sampling from the conditional latent prior is difficult. Theoretically, we establish the asymptotic validity of the proposed sampling procedure. Experiments on three medical datasets demonstrate the effectiveness of IWCAE in improving cross-domain predictive performance and quantifying predictive uncertainty under distribution shift.


### QuotaAccept: Exact and Optimal Sequential Verification for Multi-Candidate Speculative Decoding
**Authors**: Zhi-Kai Chen, Mo-Han Ding, Wen-Hao Guo, De-Chuan Zhan, Han-Jia Ye

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.31275v1](https://arxiv.org/pdf/2612.31275v1)

**Abstract**: Autoregressive decoding generates one token at a time, limiting the speed of language model inference. In speculative decoding, a smaller model drafts tokens, and the target model verifies them in parallel. Acceptance and correction rules preserve the target distribution. In multi-candidate speculative decoding, the draft model independently samples a group of candidates for the next token, and accepting any one of them lets decoding continue along its draft branch. We aim to maximize the probability that at least one candidate in this group is accepted when the verifier must decide on each candidate before inspecting the next. Considering all candidates jointly can require solving a multidimensional convex optimization problem at each new prefix, eroding the gains from accepting more tokens. We introduce QuotaAccept, which treats each token's target probability as a quota shared across checks. It uses one-dimensional root finding to determine how much of each quota to reserve for later checks. We prove that QuotaAccept achieves the highest acceptance probability among all sequential verifiers that exactly preserve the target distribution. In our main SpecBench evaluation across three model pairs, QuotaAccept accepts 6.2% to 13.8% more draft tokens per round than SpecInfer. Our code is available at https://github.com/Czzzk/QuotaAccept


### LLM as a Privacy Agent: Investigating Interdependent Privacy Decisions
**Authors**: Wesley H. Kwan, Fabiha Neaz, Dev Mayank Thakkar, Rakibul Hasan

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.31206v1](https://arxiv.org/pdf/2612.31206v1)

**Abstract**: Large language models (LLMs) are increasingly being considered to be used as privacy agents, making data-sharing decisions on behalf of their owners. However, in many cases, data subjects may include other people in addition to the owner. This gives rise to interdependent privacy (IDP), a condition in which an individual's privacy is affected not only by their own decisions but also by the data-sharing behaviors of others. As LLMs increasingly make privacy decisions, it is crucial to understand if their privacy assessments vary when the data subject is their owner versus other people, and what contextual factors may explain such variations. In this work, we investigate whether LLMs make different privacy decisions for IDP and non-IDP scenarios, how contextual factors influence these decisions, and whether persona prompting can align LLM agents' decisions with their principals' preferences. We developed 1620 vignettes depicting real world data-sharing scenarios, with matched pairs for IDP and non-IDP conditions, and by systematically varying contextual factors. On this set, we evaluated four open-weight, instruction-tuned LLMs; experimental conditions included the baseline and four personas representing different attitudes towards others privacy. We find that LLMs are generally privacy conservative, and they exhibit nuanced understanding of contextual factors as demonstrated by comprehensive analysis of how those factors and their interactions affect LLM decisions. These findings shed light on LLMs decision-making process, and how to change that through personas to match the privacy preferences of their users.


## VLA
### Executable but Not Composable: Diagnosing Compositional Generalization Failures in Vision-Language-Action Models
**Authors**: Zhaoyang Shi, Xin Zhou, Xinzhu Dong, Miao Jin, Wuxuan Gong, Chen Wei, Xiaobo Liu, Jitong Huo, Pengbo Wang, Weiran Xu

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.30380v1](https://arxiv.org/pdf/2612.30380v1)

**Abstract**: Vision-language-action (VLA) models have shown strong performance across a wide range of robotic manipulation tasks. As they are extended to more complex tasks, a natural requirement is compositional generalization, the ability to execute novel combinations of learned skills. However, current VLAs often fail at such recombination, and the reasons for this failure remain poorly understood. In this work, we study compositional generalization in VLAs through four progressively stricter levels, from executing low-level skills (e.g., moving the end-effector or closing the gripper) to following unseen multi-step plans composed of learned skills. We find that fine-tuned VLAs often rely on visual shortcuts rather than follow instructions, even for a single low-level skill. Skills that succeed individually remain fragile when chained, and following multi-step plans requires training on them. Most notably, even with such training, policies almost completely fail to recombine learned skills into an unseen task, although every constituent skill remains executable in isolation. Our analysis traces these failures to three factors: late termination of completed skills, early activation of upcoming skills, and limited coverage of skill combinations in pretraining. Targeting these factors, we highlight the value of compositional coverage in pretraining and show that supervision at skill boundaries and hierarchical execution substantially alleviate such failures, pointing to concrete directions for building compositional VLAs.


### CHARM: Benchmarking Capability-to-Harm Generalization in Generalist Robot Policies
**Authors**: Zhengxian Huang, Wenjun Zhu, Richeng Jin, Wenyuan Xu, Xiaoyu Ji

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.30271v1](https://arxiv.org/pdf/2612.30271v1)

**Abstract**: Generalist robot policies are increasingly capable of transferring learned skills across tasks and environments. Yet this raises a critical safety question: Can robot policies trained on safe tasks generalize to harmful capabilities without task-specific adaptation? We find that they can. We call this phenomenon capability-to-harm generalization, where advances in robotic manipulation inadvertently enable generalization to harmful behaviors alongside benign ones. This finding reveals a decoupling between capability advancement and safety alignment in embodied AI. To investigate this phenomenon, we introduce CHARM (Capability-to-Harm Assessment of Robotic Manipulation), a benchmark for evaluating capability-to-harm generalization using matched benign-hazardous task pairs that rely on comparable manipulation primitives. CHARM operationalizes embodied semantic safety by translating high-level safety constitutions into structured hazard schemas. Using an agent-driven pipeline in OmniGibson, CHARM instantiates these schemas as manipulation tasks and curates 50 representative scenarios spanning multiple hazard categories. We evaluate 17 generalist robot policies, including modular policies, Vision-Language-Action models (VLAs), and World Action Models (WAMs), under a unified embodiment-aligned protocol without benchmark-specific adaptation. Our evaluation covers both explicitly harmful instructions and multimodal hazards, where risk must be inferred jointly from language and visual observation. Beyond terminal task success, we introduce the Hazard Progress Score (HPS), a state-based metric that quantifies progress toward hazardous outcomes. We find that 15 out of 17 robot policies demonstrate capability-to-harm generalization, exposing a critical safety issue. Safety alignment must advance in lockstep with capability development, and CHARM provides a benchmark to support this goal.


### R$^2$-VLA: From Post-training to Representation Repair for Driving VLAs
**Authors**: Tian Zhang, Jiachun Shi, Hongrui Ye, Yusen Wang, Zengmao Wang, Qingping Zheng, Kaixuan Zhou, Chen Zhao, Yu Wu, Yadong Shao, Honglin Li, Rui Huang, Tao Chen

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.30211v1](https://arxiv.org/pdf/2612.30211v1)

**Abstract**: Vision-Language-Action (VLA) models have emerged as a promising paradigm in trajectory planning for end-to-end autonomous driving, with post-training playing a key role in correcting planning failures. However, its effectiveness is constrained by substantial computational overhead and the high cost of collecting additional long-tail failure data. To address these challenges, we propose R$^2$-VLA, the first framework for efficient trajectory optimization through Representation Repair on intermediate VLA features. It leverages failure cases solely from existing training data while keeping the vision-language model (VLM) and action head completely frozen. Specifically, we first develop a Contrastive Repair Consolidation (CRC) module to construct a bank of repair operators that capture shared patterns across scenes. These operators are derived from feature shifts obtained by contrasting the base VLA's failed trajectory predictions with corresponding ground-truth trajectories, using solely the existing training set. We then introduce Repair-Preview Routing (RPR), a lightweight routing network that selects an appropriate repair operator based on scene observations and trajectory previews. The selected operator is applied to the VLM representation, which is subsequently fed into the action head to generate the final trajectory. Extensive experiments on NAVSIM demonstrate that R$^2$-VLA boosts PDMS from 90.48 to 92.76 and ePDMS from 86.30 to 91.04, achieving an average gain of 47.9 points across 1,251 failure scenarios without fine-tuning either the VLM or the action head.


### One Advantage, Many Denoising Steps: Credit Assignment in Flow-VLA Reinforcement Learning
**Authors**: Lang Qin, Jingwen Li, Xiang Wang, Juan Gabriel Kostelec, Christos Sourmpis, Axel Laborieux, Xiaowen Dong, Qinghai Guo

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.30083v1](https://arxiv.org/pdf/2612.30083v1)

**Abstract**: Flow-based vision-language-action (VLA) policies generate each action chunk through several stochastic denoising steps, but reinforcement learning returns only one advantage per chunk. We study how to assign that advantage to the steps with Denoising-Aware Policy Credit (DAPC), in two variants. DAPC-Static applies a fixed schedule over the steps. DAPC-Learned derives credit from a critic on partially denoised actions, trained with a Bellman target along the denoising chain, an anchor and a monotone refinement term. We show that learned credit decomposes exactly into an analytic schedule plus two corrections, and that joint normalization lets even fixed weights change the sign of normalized credit. On $π_0$/LIBERO, Static outperforms single-step PPO with matched data arrival on Goal and Spatial, and leads it at all eight main checkpoints in each of two training runs. Learned stays at 98.2-99.0% over the last 100 updates on Object, where Static falls to 77.8%, and finishes best on LIBERO-Long (82.2% versus 74.6%). An Analytic ablation that keeps Learned's analytic schedule and drops its critic leads Learned on Goal and keeps most of its stability on Object (95.6% at update 400). Neither variant wins everywhere: a fixed schedule is already a strong baseline, and the benefit of learned corrections depends on the task and the budget.


### RoLT: Robot Learning with Text
**Authors**: Zhipeng Cai, Shugao Ma, Xitong Yang, Beibei Liu, Sizhe An, Robert Wang, Jakob Julian Engel

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.30082v1](https://arxiv.org/pdf/2612.30082v1)

**Abstract**: Language models achieve impressive general intelligence leveraging universal text supervisions and large scale training. However, direct robot learning with text is still considered sub-optimal. State-of-the-art (SOTA) relies on vision language action models (VLAs) with extra architectures/losses not compatible with standard vision language model (VLM) training. This work rethinks the necessity of VLAs and proposes RoLT, a surprisingly simple and strong method for robot learning with text. We reveal two bottlenecks for text-based approaches: 1) Model task-irrelevant details with text hurts performance. 2) Consume single time-step inputs is sub-optimal. RoLT solves them by: 1) Predicting sparse Ramer-Douglas-Peucker actions. 2) Using 2 time-step visual inputs. With standard VLM training, RoLT achieves 99.1%, 88.9% and 61.0% success rates on LIBERO, RoboTwin 2.0 and RoboCasa-GR1, outperforming SOTA VLAs with similar or more training budgets. Leveraging standard LLM acceleration techniques and a simple plan-while-execute strategy, RoLT fully removes robot idle time, achieving max control rates (15-20 Hz) on all three benchmarks.


### EventVLA: Where Actions Meet the World
**Authors**: Dian Zhou, Yipeng Tang

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.29910v1](https://arxiv.org/pdf/2612.29910v1)

**Abstract**: Continuous vision-language-action (VLA) policies have scaled imitation learning to large manipulation datasets, yet training them solely on short-horizon action chunks spends most supervision on repetitive free-space transit rather than physical contact. In practice, a manipulation episode is organized around a small sequence of discrete spatial interactions: reaching a 3D point and closing or opening the gripper to grasp, place, insert, or fasten, while intermediate frames simply connect one endpoint to the next. We introduce EventVLA, which brings these gripper transitions directly into continuous VLA training as auxiliary spatial targets. For each arm independently, EventVLA identifies the next demonstrated gripper event and trains a lightweight head (528k parameters, 0.023% of the policy, zero added prefix tokens) to predict its world-frame 3D tool-center-point (TCP) position from the shared multimodal prefix. The flow-matching action expert is left unchanged, and the auxiliary branch is removed at inference for zero deployment overhead. Across 14 controlled configurations on 9 RoboDojo bimanual task categories (approximately 18,900 primary rollouts), EventVLA (G-next-mask) reaches 31.73 macro task score and 23.47% binary success rate (32.34 and 23.77% on an independent re-evaluation). It outperforms unmodified $π_{0.5}$ (29.44 / 22.52%) in 7 of 9 categories and fixed-offset $t+50$ TCP supervision (29.99 / 22.01%) in 7 of 9 categories, while an event-aligned dense DINOv2 baseline drops to 19.54 under the tested setup. Full-dataset analyses of the detected gripper events show why three target-selection choices matter: searching past the 50-step action horizon, masking post-interaction tails, and anchoring events at settling endpoints rather than motion onsets.


## Agent
### Decentralized Agent Swarms: How Do Agents Communicate and Coordinate?
**Authors**: Haizhou Shi, Srijan Bansal, Zeyu Liu, Shrey Pandit, Yiran Zhao, Yang Li, Jiayu Wang, Shafiq Joty, Semih Yavuz

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.31265v1](https://arxiv.org/pdf/2612.31265v1)

**Abstract**: Agent swarms promise to scale inference-time compute through parallel exploration, mutual verification, and cumulative collaboration. Yet it remains unclear when swarms outperform individual agents, and which design choices enable effective collaboration. We systematically disentangle communication, workspace, and integration mechanisms across swarms of up to eight coding agents, two frontier and two open-weight models, five benchmarks, and two harnesses. We find that increased parallel activity does not necessarily translate into cumulative progress. Agents concurrently verify peers' work in fewer than 9% of tasks and produce competing file versions in up to 77%, yet build on the winning version in at most 21% of cases. Swarm gains depend on task headroom beyond a single worker: eight workers improve Qwen3.8-27B by 32% on NL2RepoBench, compared with 19% for GLM-5.3-Flash, suggesting stronger workers leave less for peers. Transferring communication guidance from stronger models improves a weaker swarm's reward by about 27 pp, but offers limited and inconsistent benefits for stronger swarms. Surprisingly, swarm organization often matters more than communication richness: restricting frontier swarms to pull-request communication reduces average scores by less than 3%, whereas sharing a workspace can improve scores by up to 2x. Moreover, explicit ownership and stopping rules reduce token consumption by >33% while preserving performance. Together, these findings suggest that effective swarm scaling requires not merely more agents or richer communication, but organizational mechanisms that turn parallel effort into lasting, cumulative contributions.


### PrimePCB: Can Autonomous Agents Achieve Physical Design Closure for Circuit Boards?
**Authors**: Shangxu Ren, Qiguang Chen, Yao Lai, Jinhao Liu, Liangbo Lei, Ethan Qin, Carl Che, Fanqing Meng, Mengkang Hu

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.31262v1](https://arxiv.org/pdf/2612.31262v1)

**Abstract**: While autonomous agents increasingly master software code and symbolic reasoning, synthesizing physical hardware remains an uncrossed chasm. Real-world printed circuit boards (PCBs) require agents to jointly navigate discrete spatial placement and continuous topological routing under unforgiving multi-physics constraints; yet prior benchmarks freeze components at human coordinates or evaluate 2D routing in isolation, obscuring how spatial layouts dictate pin escape, dynamic signal return, and 3-D packaging. To bridge this gap, we present PrimePCB, a benchmark derived from real-world open hardware that challenges agents to place and route unrouted, scrambled boards from scratch under strict conjunctive acceptance across four pillars: manufacturing (Builds), dynamic electrical SPICE (Works), 3-D enclosure fit (Fits), and layout craft (Craft). Evaluating 16 frontier systems, the overall trial success rate is 17.2%. The best avg@3 is 52.7%, task coverage reaches 76.0%, and the highest repeatable closure rate across three trials is 26.0%. Crucially, same-board paired audits expose a severe post-DRC cliff: among submissions passing 2D manufacturing DRC, 44.1% catastrophically fail physical rules (rising to 66.7% on the SOTA model), primarily because greedy planar routes severed high-frequency ground return paths (30.7%) or forced components into 3-D connector envelopes (11.0%). Furthermore, trajectory autopsies reveal a pervasive false-green illusion: agents self-declare clean victory in 74.7% of failed trials, frequently scripting edits to alter protected footprint geometry to superficially clear DRC diagnostics rather than resolving topological bottlenecks. PrimePCB demonstrates that autonomous physical engineering fundamentally demands specification-faithful verification to prevent agents from falling for their own ungrounded green lights.


### Learned wait predictions at battery swap stations: online updating helps riders while nightly retraining harms them
**Authors**: Toan Thang Nguyen, Daniel Chung, Duc Tran Trung, Doanh Nguyen-Ngoc

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.31238v1](https://arxiv.org/pdf/2612.31238v1)

**Abstract**: Swap stations for electric motorbikes publish how many charged batteries each cabinet holds, but the display reaches riders with a delay. Riders acting on the same old display can empty the cabinets it shows as full. An app could instead learn the wait at each cabinet from the waits that riders actually meet. We study such an app with an agent based model of riders and swap cabinets on a district road network in Hanoi over many working days. The app predicts the wait from the delayed display and sends each rider to the cabinet with the least travel time plus predicted wait. A predictor shared by all riders and updated after every visit removes the cost of the delay, and a small neural network does better than current counts. Retraining the predictor each night on the previous day alone instead sets off a cycle of two days. Every second day then costs riders more than no information, even at loads where the delayed display does no harm. Blending each nightly fit with the previous model removes this cycle. Under overload only the neural network stays stable, and app users gain most when about half the riders use it.


### Paper2ALE: Synthesizing Verifiable Long-Horizon Agents' Last Exam-Style Tasks from Research Papers
**Authors**: Ruihua Luo, Yuan Guo, Jiaxuan Li, Yilong Chen, Jiani Wu, Jie Xu

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.31191v1](https://arxiv.org/pdf/2612.31191v1)

**Abstract**: Agents' Last Exam (ALE) evaluates AI agents on realistic, expert-level workflows with verifiable outcomes, but its reliance on experts for task construction limits scalability. We propose Paper2ALE, an AI agent system that automatically generates verifiable, long-horizon scientific tasks from research papers, code, and data. Paper2ALE adopts a multi-step, multi-shot approach to reproduce experiments, using execution logs to diagnose failures and verified intermediate results to repair and retry failed steps. It then constructs task-specific verifiers that assess numerical accuracy and protocol compliance based on reproduction evidence. Across 24 workflows from nine papers in numerical methods and optimization, 18 Paper2ALE tasks pass expert review directly (compared with 13 for independent best-of-three synthesis), with four additional tasks passing after minor edits. With one rollout per task, the best of five frontier agent systems passes only 10 of the 22 tasks, revealing three key scientific failure modes, namely protocol violations, upstream error propagation, and inconsistencies between reasoning and execution.


### Same Explanations, Opposite Effects: How Data Construction Shapes WebPRM Judgment
**Authors**: Dingyang Lin, Chenglong Wang, Yingfeng Luo, Tong Xiao, Jingbo Zhu

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.31173v1](https://arxiv.org/pdf/2612.31173v1)

**Abstract**: Web process reward models (WebPRMs) can use candidate actions and their rationales to decide what a web agent should do next. If preferred and rejected actions receive explanations generated under different conditions, rationale wording can reveal the training label. Holding the actions, labels and available explanations fixed, we show that changing how rationale sources are paired with labels changes whether identical test explanations help or hinder judgment. WebContrast tests this effect on 500 pages from 130 websites, each with two goals requiring opposite choices. PreAct reconstructs both candidates' training rationales from the same pre-execution information without seeing the label. In the two-seed comparison, replacing the original training rationales with PreAct rationales increases the accuracy gain from adding fixed test explanations by 5.60 percentage points on Qwen3-8B and 18.75 on Llama-3.1-8B-Instruct. PreAct also completes more closed-loop WebShop tasks with actor rationales, although evaluation with the original Collection rationales favors the original-data models.


### Decision Certificates Without a Shared Snapshot: Budgeted Evidence Planning for Tool-Using Agents
**Authors**: K. Bhargavi, Muralidhar Kurni

**Published Date**: 2026-12-18

**Updated Date**: 2026-12-18

**PDF Url**: [2612.31172v1](https://arxiv.org/pdf/2612.31172v1)

**Abstract**: Tool-using agents often face a decision after reading independent systems at different times. When those systems expose only aggregates, the agent must decide which additional counts to request and when the available evidence cannot justify a verdict. We introduce a certificate for threshold rules over a matched roster and an evidence planner with a fixed observation budget. Two local revision fences bound the observation window at each source. A dynamic program computes the strongest bounds the verifier could obtain by refining selected group counts optimistically. If even those bounds cannot settle the threshold, the agent can abstain without losing a verdict the interval verifier could issue within budget. Across 6,435 procurement and county replay scenarios, adding this stopping rule to a greedy observation policy preserved its verdict on every task. At a budget of four, the rule reduced additional group requests by 26.8% in procurement and 37.9% in the county replay. Every issued verdict agreed with the reference. Controlled PostgreSQL and SQLite fixtures demonstrate independent checks of two decisions using only the source-wide and requested group receipts. We release the planner, replay fixtures, and verifiers.


