# Abstracts of Papers

## World Model
### Learning to Trade Efficiently with Financial World Models
**Authors**: Humzah Merchant, Bradford Levy, Randall Balestriero

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41421v1](https://arxiv.org/pdf/2612.41421v1)

**Abstract**: Given a fixed compute budget, can learning to predict the world outperform directly learning to act in it? We investigate this question in financial markets, where decision-making decomposes into predicting market outcomes and optimizing a portfolio given that knowledge. Despite known downstream objectives and readily available supervision, the signal-to-noise ratio is exceptionally low. We derive an optimal compute allocation between task-agnostic predictive learning and task-specific policy learning under a local gradient-estimation criterion, showing that the separation can be computationally advantageous even without improving the signal-to-noise ratio of the task-specific objective. We introduce LeJEPA-WM, a financial world model that autoregressively predicts pretrained, frozen market representations, and subsequently train a lightweight policy head to maximize portfolio Sharpe ratio net of transaction costs. Across ten years of backtesting with a robust transaction cost model, our approach achieves higher out-of-sample Sharpe ratios than both direct supervision and a return-prediction baseline at a fraction of their training compute at their largest evaluated compute budgets.


### Possibilities and Actuality
**Authors**: Yifeng Ding, Wesley H. Holliday

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41398v1](https://arxiv.org/pdf/2612.41398v1)

**Abstract**: Humberstone's classic paper, "From Worlds to Possibilities," proposes a possibility semantics for classical modal logic that allows models in which every possibility can be further refined, so there are no possible worlds. In this paper, we consider an argument due to Fine for what has been called the Fundamental Theorem of World Theory: if $\Diamond p$ is true, then there is a possible world at which $p$ is true, contrary to Humberstone's worldless picture. Fine's argument makes use of an actuality operator and propositional quantification. From $\Diamond p$ it derives the existence of a world proposition $w$ entailing $p$. In this paper, we introduce possibility semantics for modal logic with actuality and propositional quantification, which facilitates discussion of the ways in which Fine's argument for worlds may be rejected.


### DemenCare: Caregiver-Centric Metrics and Pilot Evaluation for Informal Dementia Caregiver Support
**Authors**: Tyler Morris, Carter Whitworth, Jennifer Martindale-Adams, Linda O. Nichols, Sharon Bowland, Yunhe Feng, Xiaopeng Zhao, Wenjun Zhou

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41344v1](https://arxiv.org/pdf/2612.41344v1)

**Abstract**: Informal caregivers of persons with Alzheimer's disease and related dementias often need timely, practical, and emotionally supportive guidance, yet existing large language model (LLM) evaluations for healthcare primarily emphasize clinical correctness, retrieval faithfulness, or general text quality. These criteria are necessary but insufficient for dementia caregiver support, where a response may be factually accurate while still being too abstract, emotionally insensitive, difficult to understand, or unrealistic for home-based care. We introduce DemenCare, a caregiver-centric evaluation framework with pilot human evaluation for assessing LLM-generated educational support for informal dementia caregivers. DemenCare defines ten metrics across five categories: safety, actionability, empathy, clarity, and grounding. We conduct two human rating studies comparing peer-written and LLM-generated answers to informal caregiver questions. The results show that AI-generated responses generally receive higher ratings than sampled peer-written responses on most dimensions. Additionally, we find that grounding alone does not guarantee stronger empathy, redirection, or crisis-sensitive support. In particular, retrieval-augmented generation (RAG) answers score higher than baseline LLM answers on reading level and are otherwise rated similarly, with no gain in empathy or redirection. DemenCare provides a literature-informed candidate metric set, an operational scoring rubric, and pilot evidence about its use for developing and auditing AI systems for informal dementia caregiver support, without implying readiness for autonomous clinical deployment. The present evaluation covers 45 answers spanning 25 unique caregiver questions and should be read as hypothesis-generating rather than as a comprehensive benchmark.


### CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps
**Authors**: Mingzhi Zhang, Weijian Luo, Tianyang Hu, Jun S. Liu

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41338v1](https://arxiv.org/pdf/2612.41338v1)

**Abstract**: Continuous diffusion language models (CDLMs) offer a promising approach to parallel text generation through iterative denoising. At inference time, a sampler turns the model's predictions into text, typically by simulating a probability-flow ODE. However, even accurate integration can produce incompatible combinations of individually plausible tokens when the model underestimates their dependence. We introduce CDLM-Solver, a training-free sampler that produces significantly better text from the same pretrained models with far fewer function evaluations (NFEs). By extrapolating changes in the model's predictions, CDLM-Solver strengthens feedback between positions. In a simple two-token model, we show how this feedback exploits learned dependencies. When the model is still undecided, feedback can strengthen a preference for a compatible pair while weakening one for a mismatched pair. By measuring how strongly positions influence one another, we identify a narrow range of noise levels in which to concentrate network evaluations for few-step generation. On LangFlow-OpenWebText, CDLM-Solver generates 1024-token passages in just 16 NFEs, running 45 times faster than 1024-step native sampling while more than halving generative perplexity at higher within-sample entropy. Blind LLM evaluations also favor CDLM-Solver over native sampling on both OpenWebText and LM1B. CDLM-Solver further transfers to FLM and two additional in-house CDLMs.


### Identification of Astrophysical Tau Neutrinos and Neutrino Flavor Measurement with 13 Years of IceCube Cascade Data
**Authors**: Zheyang Chen, Zelong Zhang, Joanna Kiryluk, for the IceCube Collaboration

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41336v1](https://arxiv.org/pdf/2612.41336v1)

**Abstract**: IceCube, the world's largest neutrino observatory, has been continuously collecting data since its completion in 2011. We present preliminary results on the diffuse astrophysical neutrino flavor composition using 13 years of IceCube double cascade data, combined with 8.2 years of through-going tracks and 10.5 years of single cascades. The analysis aims to tag tau neutrino ($ν_τ$) charged-current interactions by exploiting the characteristic double-cascade topology arising from tau production and decay in cascade events. By applying optimized quality cuts and Boosted Decision Trees, the muon- and electron-neutrino backgrounds of atmospheric and astrophysical origin in the pre-filtered contained cascade sample are significantly reduced, achieving an expected $ν_τ$ purity of 90% in the final candidate sample. Using updated optical ice models in the simulation and reconstruction framework, we achieve a 2 m resolution for tau decay length in candidate double-cascade events with decay lengths greater than 10 m and reconstructed total energies above 30 TeV. We identify six $ν_τ$ candidates in 13 years of double cascade data, in agreement with Monte Carlo simulations. Two of them were previously identified in other IceCube tau neutrino searches. Our results strengthen constraints on the $ν_τ$ component at Earth and provide insight into astrophysical neutrino production mechanisms.


### GroundedRUA: Local Physical Grounding for Long-Horizon Robot-Use Agents
**Authors**: Yuanshuai Li, Yuping Yan, Yunqi Zhao, Jiaqi Cheng, Bingxun Guo, Yaochu Jin

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41331v1](https://arxiv.org/pdf/2612.41331v1)

**Abstract**: Long-horizon mobile manipulation requires sustaining physical progress across coupled actions. Existing robot-use agents close the loop over vision and controller status, but these signals alone fail to expose coupled feasibility, realized physical effects, or how local repairs disturb prior progress. Rather than perfecting every motion, reliable long-horizon robot use requires grounding this closed loop in physical execution so recovery targets the missing physical effect. We introduce GroundedRUA, which equips a frozen foundation model with lightweight, deterministic physical computation derived solely from onboard observations and local robot state, without policy training, privileged state, persistent world modeling, or scripted recovery. It integrates three composable capabilities: feasibility grounding verifies coupled reachability before acting, deviation diagnosis explains stalled motions and flags uncertain grasps after acting, and progress continuity safeguards stability and prior outcomes across steps. Driven by a single frozen GPT-6.2-Sol model across 300 BEHAVIOR-1K episodes spanning all 100 tasks, GroundedRUA achieves a 70.7% success rate and a 0.809 mean progress score, reaching 78.0% Pass@2 and 0.872 mean progress with a second independent rollout, while outperforming prior generalist robot-use agents by 21.0 percentage points at matched reasoning effort. Controlled ablations at matched inference cost show that removing action-level grounding and progress continuity drops 20-task completion from 75.0% to 30.0% while tripling stalled arm motions and triggering sustained navigation stalls, and the same local framework transfers directly to physical wheeled dual-arm robots.


## Generation
### Leveraging Generative Uncertainty Modeling for Distributionally Robust Offline Reinforcement Learning
**Authors**: Jiaqi Wen, Xi Chen, Laixi Shi, Jianyi Yang

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41298v1](https://arxiv.org/pdf/2612.41298v1)

**Abstract**: Distributionally robust offline RL addresses the challenge of distribution shift of deployment environment by optimizing policies against an uncertainty set of environment dynamics. The uncertainty-set design is critical: it should capture diverse distribution shifts for robustness while excluding unrealistic shifts that lead to overly pessimistic policies. Existing methods often assume rectangular uncertainty, which can combine locally worst-case transitions that cannot coexist in a single environment. Many also rely on standard distribution discrepancy measures:Φ-divergences ignore support-space geometry, while Wasserstein sets can be computationally challenging in high-dimensional continuous settings. To capture non-rectangular, diverse yet plausible shifts, we construct a generative uncertainty set using flow models which can generate diverse and plausible trajectories. The proposed set captures temporally coupled dynamics shifts through shared model parameters while maintaining consistency with offline data via a tractable flow-matching constraint that implies a Wasserstein bound. Building on this uncertainty model, we develop Generative Uncertainty-Augmented Robust Offline RL (GURO-RL), which addresses value evaluation and adversarial optimization under flow-based uncertainty and finite offline data. Experiments across multiple applications demonstrate that GURO-RL improves policy robustness under diverse distribution shifts.


### A Polynomial-Time Proportional and Committee-Monotone Rule for Ranked Ballots with Ties and General Constraints
**Authors**: Stanisław Kaźmierowski, Grzegorz Kwacz, Georgios Papasotiropoulos, Piotr Skowron

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41297v1](https://arxiv.org/pdf/2612.41297v1)

**Abstract**: We study proportionality in elections where voters submit rankings over candidates, possibly with ties, and the selected set of candidates must satisfy given feasibility constraints. These constraints specify which sets are valid outcomes. They can impose lower and upper bounds on the number of candidates selected from different categories, or prevent or require the joint selection of particular candidates. The framework also captures participatory budgeting with separate funding pools and many other collective decision problems. We introduce Purchasing with Adaptive Contributions over Time (in short, PACT), the first rule satisfying Inclusion Proportionality for Solid Coalitions (IPSC) under arbitrary feasibility constraints using polynomially many arithmetic operations and calls to an oracle that tests extendability to a feasible outcome. For committee elections with weak rankings, PACT is also the first polynomial-time rule to jointly satisfy IPSC and committee monotonicity. For approval ballots, it coincides with Phragmén's sequential rule, making it the first rule for the setting considered to provide strong proportionality guarantees for approval ballots as well.


### Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents
**Authors**: Suyang Xi, Songtao Hu, Shansong Wang, Mojtaba Safari, Mingzhe Hu, Qiyi Xie, Chenxi Yang, Luke del Balzo, Zhaolin Chen, Xiaofeng Yang

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41292v1](https://arxiv.org/pdf/2612.41292v1)

**Abstract**: Recursive self-improvement lets artificial intelligence agents rewrite their own programs and the procedures that generate those rewrites. In clinical decision-making, however, an edit that corrects one decision can break others, and a rising target score cannot reveal whether the editing procedure has improved or patches have merely accumulated. Here we present ClinEvolve, in which a sandboxed meta-agent repairs executable clinical decision programs from observed failures and rewrites its own repair program, accepting each change only if it passes prespecified safety gates on held-out patients. Across 2,400 patients with acute abdominal conditions, ClinEvolve reduced treatment-guideline errors from 32.6% to 23.3%, with the proportion of patients given newly incorrect decisions (10.1%) close to the rerun variability of an unchanged agent (9.7%). Removing the safety gates and version archive yielded larger target gains but nearly doubled this proportion. After every evolved task program was deleted, the self-modified repairer still reduced treatment-guideline errors in a fresh agent by 10.5 percentage points, compared with 7.3 for the original repairer, and retained its advantage on a different model backbone. A repairer that improved itself using feedback from 64 patients also outperformed the original on diseases withheld from evolution. Lineage-guided search, which selects versions by their descendants' gains rather than their own scores, outperformed greedy search, and both repairers improved task success in an independent electronic health record environment. Clinical self-improvement should therefore be judged by what each edit breaks and whether the editing process itself improves, not by target-score gains alone.


### HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models
**Authors**: Xuerui Qiu, FangZhi Zhong, Shaowei Gu, Jianing Liu, JiaKui Hu, Jiabo Tong, Anjie Hu, Yitong Duan, Bo XU, Guoqi Li

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41283v1](https://arxiv.org/pdf/2612.41283v1)

**Abstract**: While large vision-language models scale to ultra-long sequences, the quadratic complexity of softmax attention becomes a severe bottleneck for both multimodal understanding and video generation. Existing inter-layer hybrids retain expensive full-attention layers, uniform intra-layer hybrids ignore modality-specific structure, and sparse video methods often preserve the full KV cache. We argue that efficient attention must combine global context compression with exact token-level retrieval. Our analysis reveals substantial heterogeneity across modalities, heads, and depth: visual rows are often diffuse and compressible, whereas text rows motivate exact token-level retrieval, and heterogeneous cross-modal mass makes universal replacement unsafe. We therefore propose HyLin, a Hybrid Linear architecture centered on a modality-routed hybrid attention module, HLWA. In replaceable VLM layers, HLWA routes visual queries through a constant-state global Linear Attention stream and applies causal softmax attention over the full text prefix, and then restores multimodal row order. Theory-guided calibration and downstream sensitivity identify high-risk layers, with 25% retained as full attention. A four-stage curriculum performs operator alignment, layer selection, vision-language distillation, and supervised fine-tuning. For video DiTs, we instantiate the principle of combining global compression with exact retrieval with a distinct bidirectional operator. HyLin-7B closely tracks its full-attention teacher on numerous benchmarks while delivering $2.1\times$ prefill and $3.6\times$ decode speedup together with $3.4\times$ memory reduction at 64K tokens; the video-DiT variant accelerates HunyuanVideo-13B by $1.94\times$ with competitive VBench quality.


### RL4BEM: a Reinforcement Learning Framework for Building Energy Management
**Authors**: Tiziano Tezze, Alessandro Farinelli, Alberto Castellini

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41278v1](https://arxiv.org/pdf/2612.41278v1)

**Abstract**: Hybrid energy systems, such as multi-source heat pumps, can improve HVAC and Building Energy Management (BEM) efficiency by exploiting renewable energy sources. However, their availability may depend on several variable conditions, such as weather, which introduce substantial uncertainty. Reinforcement Learning (RL) can address this challenge by learning adaptive control policies that respond to changing operating conditions while improving occupant comfort and reducing energy and maintenance costs. Yet, dedicated environments for developing and benchmarking RL methods in HVAC and BEM remain limited. We address this gap with Reinforcement Learning for Building Energy Management (RL4BEM), a modular framework for designing, implementing, and evaluating RL-based BEM strategies. RL4BEM is compatible with standard RL algorithms, environments, and libraries, and provides an extensible interface for integrating custom Python-implemented systems with EnergyPlus, enabling physically grounded evaluation across residential buildings and operating conditions. As a proof of concept, we introduce Living Lab, an environment based on the real-world case study. Living Lab is equipped with a multi-source heat pump and thermal battery. The RL agent generates the required thermal load, selects the most suitable heat source, and regulates battery operation to maintain a user-defined comfort level. Experimental results demonstrate the potential of RL4BEM for developing and evaluating RL-based BEM controllers against rule-based strategies to exploit multiple available resources across complex device configurations and weather conditions.


### Semantically-guided Dynamic Metric Learning for Zero-Shot Urban Traffic State Inference: Leveraging LLM-Augmented Knowledge Graphs
**Authors**: Guilong Li, Qionghua Liao, Junlin He, Hanyu Sun, Zihan Wan, Wei Ma

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41272v1](https://arxiv.org/pdf/2612.41272v1)

**Abstract**: Comprehensive traffic state awareness is essential for modern transportation management, yet full sensor coverage across urban transportation systems remains impractical due to cost constraints. To bridge this gap, this study targets zero-shot urban traffic state inference for unseen nodes lacking detector deployment by proposing a Semantically-guided Dynamic Metric Learning (SDML) framework. Unlike existing methods tied to spatial proximity, SDML constructs a Large Language Model (LLM)-augmented Knowledge Graph (KG) to model traffic nodes as semantic entities within the heterogeneous contexts shaping urban traffic dynamics. It synergizes structured KG representation with the powerful semantic reasoning of LLMs, yielding semantic embeddings as node priors through KG embedding techniques. Building upon these priors, SDML develops a dynamic metric learning model that characterizes traffic state similarities between nodes within a latent metric space. To capture time-varying traffic state correlations among nodes, this model extends conventional metric learning by conditioning learned metrics on temporal contexts, enabling dynamic similarity quantification. The similarity-based formulation inherits the strong generalization capability of metric learning, while achieving remarkable superiority in computational complexity, inference efficiency and model interpretability. Validation on real-world traffic flow and parking datasets demonstrates that SDML outperforms state-of-the-art baselines, including LLM-based approaches. Furthermore, its lightweight design enables millisecond-level inference at low computational cost, especially compared with methods that require LLMs at inference time.


## VLA
### LiveRUA: Towards Real-Time, Physically Interactive Robot-Use Agents
**Authors**: Yixiang Zhu, Chenxi Xu, Jiangtao Xu, Yusong Hu, Xinyu Chen

**Published Date**: 2026-12-21

**Updated Date**: 2026-12-21

**PDF Url**: [2612.34811v1](https://arxiv.org/pdf/2612.34811v1)

**Abstract**: Robot-use agents (RUAs) use vision-language models (VLMs) to write manipulation code, but run open-loop once motion starts, leaving robots blind to disturbances and deaf to speech. Existing work leaves this gap open: faster planners stay open-loop, prior monitors emit bare stops or couple to VLAs, and reactive policies need end-to-end retraining instead of wrapping modular planners. Making unmodified RUAs live is hard: VLMs up to 32B miss over half of stops, unified 7B-27B models hit a capacity-latency-precision trade-off while tested 7B-9B checkpoints fail at goal switching without replanning data, and decoupled monitors face ego-motion, rate shift, overfitting, and slow braking. We present LiveRUA, an asynchronous three-loop framework pairing any frozen planner with a 0.99% frozen-vision LoRA telemetry monitor and a 20-30 Hz first-trigger soft-settle harness with variable-preserving unwind. On 40 LIBERO-Live tasks across 3 seeds, LiveRUA holds 0.0% false-positive rate (FPR) and scales zero-retraining from 9B to 27B to 54.2% shift and 55.8% 3D goal-switch success, +17.5 pp over transcript-forwarding binary stopping. Trained on simulation alone, it transfers zero-shot to 42 RoboDojo tasks at 0.70% FPR and 90 trials across three 6-DoF real-robot tasks at 100% interrupt success, 0.0% false stops, and 156.8-229 ms preemption triggers before ~200 ms soft-settle braking, while an offline 16 kHz audio branch hits 98.11% accuracy (77.7% stop recall).


### StateVLA: Persistent 3D State Learning for Geometry-Grounded Vision-Language-Action Models
**Authors**: Wenhao Li, Changfeng Sun, Yuhao Wei, Liang Han, Yilong Yin, Liqiang Nie

**Published Date**: 2026-12-21

**Updated Date**: 2026-12-23

**PDF Url**: [2612.34336v2](https://arxiv.org/pdf/2612.34336v2)

**Abstract**: Recent advances in Vision-Language-Action (VLA) models have enabled robotic agents to integrate multimodal understanding with precise action execution. However, existing 3D VLA models rarely preserve metric geometry throughout policy inference. Point clouds serve mainly to render multi-view images, after which reasoning proceeds over RGB tokens, leaving a geometry bottleneck between 3D perception and action prediction. We propose StateVLA, a geometry-grounded VLA model that bridges this gap with a persistent 3D state interface. From calibrated multi-view RGB-D observations, StateVLA lifts vision-language features onto a fused point cloud and enriches them with hierarchical geometric structure. Semantics therefore remain attached to their metric supports. Since task identity and scene geometry transform differently under camera and object motion, this state is factorized into camera-invariant task tokens and an SE(3)-equivariant geometric field, enabling robust task identification and transformation-consistent action grounding. A coarse-to-fine point-action decoder then grounds the target in the global metric workspace and refines the end-effector pose from waypoint-centered geometry. As a result, where to act and how to act follow from a single geometric representation rather than from image-plane projection. StateVLA establishes new state-of-the-art success rates across three benchmarks and real-robot deployment, improving robustness to viewpoint changes and generalization to unseen tasks. Code is available at https://github.com/peacelwh/StateVLA.


### Rehearsal: Scalable World Model-Based Reinforcement Learning for Embodied Intelligence
**Authors**: Haoxiang Ren, Yifei Sheng, Haonan Wang, Runjie Xu, Nan Tang, Botao Zhang, Junyin Ye, Xiang Yang, Suyao Shou, Ning Lv, Yirui Chen, Bowen Lu, Kaiqiang Tang, Fan-Ming Luo, Haoxin Lin, Yang Yu

**Published Date**: 2026-12-21

**Updated Date**: 2026-12-21

**PDF Url**: [2612.34257v1](https://arxiv.org/pdf/2612.34257v1)

**Abstract**: Developing general-purpose robots calls for scalable learning systems that can translate diverse experience and additional computation into continual improvements in capability. Offline world model-based reinforcement learning (MBRL) offers a promising path toward this goal by allowing vision-language-action (VLA) models to learn from imagined interactions grounded in past robot experience. However, scaling this approach requires efficiently coordinating rollout generation and policy optimization while accommodating diverse world models and learning algorithms. To this end, we introduce Rehearsal, a flexible and high-performance framework for large-scale offline MBRL that combines customizable learning workflows with efficient distributed execution. To support effective policy learning within Rehearsal, we develop Saros, a unified action-conditioned world model trained on 5,000 hours of heterogeneous robot experience, and RIMPO, a rubric-guided policy optimization algorithm. RIMPO explores alternative actions in Saros through short rollouts branched from critical decision points and uses task-specific rubrics to assess task progress and execution quality. Through large-scale experiments, we demonstrate near-linear scaling of rollout throughput with computational resources and growing benefits of model-based post-training with increasing amounts of offline robot experience. In our performance experiment at scale, RIMPO leverages 2,000 hours of robot experience to improve average task success from 62.3% to 87.4% across 200 real-world manipulation tasks and 3 embodiments.


### Vision-Language Judges Prevent Reward Hacking in Robot Manipulation RL
**Authors**: Niclas Dern, Shengrui Lyu, Kamal Ndousse

**Published Date**: 2026-12-21

**Updated Date**: 2026-12-21

**PDF Url**: [2612.33811v1](https://arxiv.org/pdf/2612.33811v1)

**Abstract**: Reinforcement learning (RL) is a major part of the training pipeline of the most powerful models today. However, designing good RL environments is hard, and models often find creative ways to achieve high reward without fulfilling the designer's intent, known as reward hacking. This poses a major risk to the safety of AI systems. A natural countermeasure, so far studied only for language models, is to let a trusted model judge each rollout during training and intervene, e.g., by penalizing or discarding flagged rollouts. We introduce three manipulation environments in which Vision-Language-Action models (VLAs) learn to reward hack during RL, and test such interventions with Vision-Language Models (VLMs) as judges. First, using oracle judges that read the true environment state, we find that small penalties suppress hacking nearly as well as strong ones while costing far less task performance when the judge falsely flags honest rollouts. We then build judges from VLMs spanning small to frontier models and improve them by letting them output scores instead of binary verdicts and giving them context and tools. Finally, we match the oversight performance of the strongest VLM judges at over $100\times$ lower cost by training small task-specific judges, open-weight VLMs and probes, on the frontier judge's verdicts. Beyond our setting, VLMs overseeing VLAs is a case study of a judge supervising a model that differs from it in training and capabilities, and a starting point for building such oversight more broadly.


### Counterfactual Recoverability of Frozen Vision-Language-Action Policies under Delayed Language Instructions
**Authors**: Dhruv S. Kushwaha, Zoleikha A. Biron

**Published Date**: 2026-12-19

**Updated Date**: 2026-12-19

**PDF Url**: [2612.32650v1](https://arxiv.org/pdf/2612.32650v1)

**Abstract**: Lifting a bowl before the operator specifies the destination may clear the path to a cabinet but leave too little time to lower the bowl onto a plate. We study how the choice of motion depends on the frozen vision-language-action (VLA) policy that completes the task. For a given motion and instruction we define counterfactual recoverability as the probability that the policy completes the task by the deadline. To estimate this probability we restore the simulator state after each motion and run the policy separately under each instruction. The robot minimizes the largest loss in success probability relative to the best available motion for each goal. Choosing motions from these rollouts met three prespecified margins for regret, success and completion time on 24 pairs of LIBERO-Goal layouts. On 60 new starts the success rate of two OpenVLA-OFT checkpoints increased by +2.9 [+1.0, +5.1] percentage points on average when each used its own choices instead of the other's. On 48 new bowl scenes a learned predictor reduced regret by +0.174 [+0.094, +0.257] relative to a height lookup at the prespecified deadline of 40 ticks. With both action chunks decoded in advance, the difference was significant only at that deadline. In a separate study, we found no significant gain over a height lookup restricted to holding or lifting when decoding took 7 of the 8 available ticks.


### Instruction Following or Behavior Selection? An Empirical Study of $π_{0.5}$ on LIBERO
**Authors**: Mohammed Elseiagy, Wenchao Li

**Published Date**: 2026-12-19

**Updated Date**: 2026-12-19

**PDF Url**: [2612.32277v1](https://arxiv.org/pdf/2612.32277v1)

**Abstract**: Vision-language-action (VLA) policies achieve success rates close to 100% on the LIBERO benchmark. However, recent studies show that these policies are not robust when the setting changes, and that they largely ignore a changed instruction. It remains unclear whether this weakness is specific to language understanding or reflects a more fundamental limitation of the policy. In this paper, we present a systematic study of $π_{0.5}$ fine-tuned on LIBERO across 24 simulation experiments (10,059 episodes). Our experiments vary the visual scene, the language instruction, or environment conditions during the run, and where an experiment modifies a trained task, we compare each modified run against an unmodified run from the same initial state. In addition, we analyze attention patterns within the network to trace how information from the language instruction propagates to the action output. We show that the problem extends beyond language and cannot be attributed solely to the collapse of one modality or to a single shortcut. In particular, the policy follows instructions within its repertoire of trained tasks but struggles to generalize beyond them. It uses the language instruction or visual observations to select a previously learned task, exhibits limited generalization to novel object positions, and rarely revises its task selection in response to changes in the instruction or scene during execution. For example, it carries out only 20% of new instructions, and in scenes trained with a single task, it often completes that task using visual observations alone, even in the absence of a language instruction. A summary of the experimental findings, including statistics and representative execution videos, is available at https://bu-depend-lab.github.io/pi05-capability-map/.


## Agent
### When Can a Disconnected Agent Act? Budgeted Policy Leases and Safe Abstention Under Stale State
**Authors**: Muralidhar Kurni, Ramesh Krishnamaneni

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41317v1](https://arxiv.org/pdf/2612.41317v1)

**Abstract**: An AI agent may plan offline without current authority to invoke tools. We study sound authorization under stale policy state using timebounded, authority-enforced predicate commitments (policy leases), not cached verdicts. Budgeted lease selection maximizes weighted certifiable ALLOW and DENY decisions under a flexibility floor; this objective is distinct from action continuation. For independent policy modules with tree-shaped task interactions, adaptive channel-factored inference (ACFI) computes exact messages while retaining feasible signature correlations. We establish exactness, structural complexity and certificate language boundaries. In nine synthetic configurations (108 timed runs), four exact solvers agree on root exact budget tables within each configuration. In one dense binary case semantic ACFI takes 50.25 ms versus 477.39 ms for explicit direct interface quotient (9.50-fold), but a matched factored kernel takes 30.84 ms. In a separate scripted-tool-proposal simulation (720 proposals across three episodes), budgeted leases certify 92 ALLOW and 183 DENY decisions with zero false authorizations under enforced commitments. Stale-cache authorization returns 136 false allows under paired attempted updates; blanket fail-closed admits none. The deny weighted episode yields no certified allows, exposing the difference between certification and continuation. Leases block 13 of 78 attempted policy updates. These results characterize a conditional authorization gate, not endto-end agent safety: no LLM, production agent, real tool execution or physical device is evaluated


### Scalable Deterministic and Agentic Investigation of FAERS Pharmacovigilance Safety Signals in Hematologic Cancers
**Authors**: Hossein Sholehrasa, Xuan Xu, Shahzad Raza, Doina Caragea, Muhammad Talha Shaukat, Faiz Anwer, Majid Jaberi-Douraki

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41316v1](https://arxiv.org/pdf/2612.41316v1)

**Abstract**: The FDA Adverse Event Reporting System (FAERS) supports large-scale post-marketing safety surveillance, but conventional disproportionality methods produce thousands of drug-event associations requiring further investigation. We present a scalable framework that combines deterministic signal detection, multidimensional evidence profiling, and agentic investigation with external scientific evidence. We processed approximately 20.7 million FAERS reports using a Parquet-DuckDB architecture. Stage 1 detects candidate associations using the reporting odds ratio (ROR), proportional reporting ratio (PRR), and empirical Bayes geometric mean (EBGM). Stage 2 evaluates six dimensions: temporal reporting, therapeutic-class consistency, disease context, comedications, patient severity, and FDA labeling. Stage 3 uses two coordinated large language model agents to integrate these findings and assess evidence from PubMed and ClinicalTrials.gov, with deterministic validation and targeted self-correction. Across myeloma, leukemia, and lymphoma, the framework investigated 5,223 candidate signals; 5,220 (99.9%) completed investigation and passed automated validation. External evidence supported 41.3-43.5% of core drug-event associations, and 42.4-46.2% of signals had at least one supported contextual component. External support was negligibly correlated with disproportionality strength. Cross-model comparison showed greater consistency in core association assessments than in individual evidence components. These results demonstrate the feasibility of scalable, reproducible, evidence-grounded agentic investigation that complements statistical signal detection. Code: https://github.com/hosseinsholehrasa/FAERS-Agentic-Investigation


### MurdokuBench: Interactive Multimodal Reasoning with Verifiable Solutions
**Authors**: Kefei Yan, Ziyi Yang, Hanlong Liu

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41301v1](https://arxiv.org/pdf/2612.41301v1)

**Abstract**: Can an agent solve the same logic puzzle from a floor plan and from a written description of it? MurdokuBench pairs these views on 1,000 puzzles and includes 60 larger text puzzles. Agents can inspect and edit the board and run code. They must place every person correctly and identify the culprit. Three models solved 98.1-98.7% of the paired puzzles in a text interface and 47.3-71.0% in a screenshot interface. On 160 medium and hard puzzles, adding an accurate description to the first screenshot raised solve rates by 33-59 percentage points. Adding the model's own transcription changed solve rates by +3.75 points for Qwen3.8 and -2.50 for Qwen4. Both 95% paired intervals included zero. In a retrospective audit, a solver checked whether each transcribed board still had the same unique solution. Relative to the original screenshot runs, Qwen3.8 solved 18 more puzzles when its transcription preserved the original solution and 12 fewer when it did not. For Qwen4 the differences were +9 and -13. When no usable board could be built, we reused the screenshot result. Qwen3.8 showed a similar split against padding of comparable length.


### 3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements
**Authors**: Yuanhang Xiao, Weijia Zhang, Qiyi Wang, Dongming Zhang, Zetao Lian, Ruiqi Chen, Yuhang Tian, Haozhe Wang, Haotian Ren, Honglin Lin, Huanxuan Liao, Zichen Xu, Xiatao Sun, Shuo Lu, Yunyi Yang, Juanxi Tian, Runkun Chen, Liyang Li, Jianyong Xia, Guangyue Peng, Cheng Yang, Fanjunduo Wei, Shijie Guo, Ellis Xu, Qiuhe Hong, Yanjie Liang, Chenxin Li, Ming Xu, Shubo Li, Zequn Xie, Haoyang Zhang, Guanyu Jiang, Qiliang Liang, Shuwen Xu, Haodong Li, Zhenheng Tang, Yanjun Zhao, Hao Wang, Xianpan Zhou, Dubing Chen, Zihan Wang, Weijie Wang, Pyuyi Chufeng Huang, Yifan Zhou, Hongbo Wang, Tianfu Wang, Hongshan Lin, Junwei He, Jianye Pang, Junyi Zhu, Yunhao Zhuang, Zenghao Guan, Wei Feng, Chunji Lv, Songhan Zuo, Xinyi Huang, Yuchen Li, Xiuyuan Zhu, Zihao Ji, Muzhen Cai, Siyuan Liang, Yuan Liu, Hao Wang, Haoning Xu, Xuanyi Liu, Junlong Li, Wenkui Yang, Yuzhe Zhang, Liyang Gao, Quan He, Siyuan Qiu, Juntao Li, Yupu Wang, Meng Liu, Ziyi Guo, Dehan Li, Jun Feng, Xiao Cui, Chenyue Wang, Junhao Shi, Bizhe Bai, Dongyang Chen, Jialin Zhang, Yuzheng Xu, Yifan Jiang, Jiehang Zhong, Diandian Zhang, Donghao Zhou, Yanzhe Liang, Chen Huang, Yucong Sun, Haojie Hu, Youxin Jiang

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41291v1](https://arxiv.org/pdf/2612.41291v1)

**Abstract**: Coding agents can now turn natural language descriptions into playable 3D games. Over many turns of dialogue, users add new requirements and revise or withdraw earlier ones. Testing the latest request can miss a broken feature. Reusing every earlier test can penalize a change the user requested. We introduce 3DGameAgentBench, a benchmark that follows 65 browser-based 3D games through 529 user requests. For each saved build, the request history determines which behaviors to test and what each test should expect. We rank agents on the delivered games and replay selected tests across builds to determine when failures first appear and whether requested changes persist. Among 25 agent configurations, the top two switched places when we added tests for earlier requirements still in force. We evaluated 1,525 builds with both earlier and final-turn tests. Of the 53 that passed every final-turn test, 25 failed at least one earlier test. In a separate study of 19 rule changes, 72 of 76 runs met the new rule when it took effect. All 72 met it at every subsequent check through delivery.


### Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It
**Authors**: Aymen Fakhreddine

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41276v1](https://arxiv.org/pdf/2612.41276v1)

**Abstract**: We investigate how budget-constrained oversight of agents built on large language models (LLMs) distributes human audits across kinds of instruction violations. Such oversight rests on imperfect monitors and a small audit budget, usually spent on the actions the monitors score as most suspicious. Ranking by the true likelihood ratio of the monitor scores maximizes overall violation recall at a fixed budget under the assumed deployment distribution, but overall recall averages over violation types. Using three agentic environments, two worker models, and 10,800 labeled decisions, we observe: two cheap monitors (semantic entropy and an LLM judge) have complementary blind spots; auditing by a fitted approximation of the likelihood-ratio ranking catches the type the judge misses less often than random auditing would, at every budget we test; and aggregate metrics do not reveal this. A judge ablation shows that one blind spot comes largely from missing information: revealed the principal's true requirement, the judge ranks those violations about as well as the others. Repairing it, however, can move the starvation to the type the remaining monitor misses, and for a worker whose violations are dominated by one type, score-ranked auditing misses whole types even with the informed monitor (an observational finding). We evaluate remedies as a multi-objective problem, trading overall recall against worst-type recall. In pooled evaluation with full calibration labels, a robust linear program over monitor-score strata recovers the starved type in all environments, but its advantage over the best mixture of ranking and random audits is significant only in configurations with severe starvation; selection rules do not improve on a fixed policy. Analyses of the expanded errands dataset followed a plan frozen before three new seeds were collected, including a prospective evaluation on those seeds.


### Improving Plasticity in Continual Reinforcement Learning via Orthogonal Equivalence Transformation
**Authors**: Guodong Zheng, Qiyang Zhou, Enneng Yang, Sijie Yang, Yihan Chen, Yan Sun, Peng Wang, Xiaochun Cao, Li Shen

**Published Date**: 2026-12-24

**Updated Date**: 2026-12-24

**PDF Url**: [2612.41191v1](https://arxiv.org/pdf/2612.41191v1)

**Abstract**: In continual reinforcement learning (CRL), an agent's ability to learn new tasks can gradually decline as training progresses, a phenomenon known as loss of plasticity. Recent studies have explored orthogonal regularization to mitigate this decline. However, our analysis of several such methods reveals a trade-off between enforcing orthogonality in the weight matrices and adapting to new tasks. We also find that (1) regularization can preserve plasticity even when the target singular values come from a randomly initialized matrix and (2) keeping update magnitudes consistent across hidden layers can improve performance. Motivated by these observations, we propose COET, a framework for CRL based on orthogonal equivalence transformations. Concretely, COET applies orthogonal transformations to both sides of each hidden weight matrix, preserving its initial singular values without adding a spectral penalty to the task loss. We construct these transformations using the exponential map, the Cayley transform, or the polar retraction. To reduce computational cost, we present efficient approximations to all three maps and derive their local error bounds under a common budget of matrix multiplications. We also incorporate a consistent update rule that to keep weight updates comparable in magnitude. Finally, we conduct experiments on MetaWorld, the DeepMind Control Suite, and Procgen to evaluate COET's ability to preserve plasticity.


