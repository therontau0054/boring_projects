# Abstracts of Papers

## World Model
### Threat Protection Configuration for AI-Assisted Programming
**Authors**: Chao Zhang, Abe Davis

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.49152v1](https://arxiv.org/pdf/2612.49152v1)

**Abstract**: AI coding assistants reduce programming effort, but over-reliance on them can bypass the attention, understanding, and judgment that programmers would otherwise exercise when writing code themselves. A programmer prompting an AI may reasonably want to finish the task at hand with little effort, even when longer-term goals, such as learning and software quality, call for more. Other stakeholders, such as instructors, mentors, and team leads, often share these goals but have little direct control over how the AI is used. We investigate how stakeholders can articulate their concerns as threat models and use them to configure AI coding assistants with protections for those longer-term goals. Through a three-stage design process involving a survey, co-design sessions, and expert interviews, we developed Threat Protection Configurations (TPCs), a framework in which stakeholders define threat models and connect them with interventions and responses. Our design process identified two classes of threats: knowledge threats, which concern what programmers should retain or understand, and implementation threats, which concern software properties that demand human judgment. We operationalized these findings in a toolkit for authoring and testing TPCs. In a first-use study, 12 participants built threat models from their goals, prior problems, workflow boundaries, and ways programmers might circumvent protections. The results suggest that stakeholders can use TPCs to express context-dependent protections, while also revealing deployment challenges around circumvention and privacy.


### Weight-Space 3D Object Localization on Real-World NeRFs
**Authors**: Azeez Abdikarim, Simon Matern, Olaf Hellwich

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.49149v1](https://arxiv.org/pdf/2612.49149v1)

**Abstract**: We extend weight-space learning to 3D object localization in real-world scenes. We focus on a triplane-based NeRF (Tri-MipRF) because it trains quickly, reconstructs scenes with high quality, and stores axis-aligned feature planes (mipmaps) that preserve spatial locality. Adapted image-based encoders can use these mipmaps to predict 3D bounding boxes directly from the weights of the implicit neural representation. To study this at scale, we fit 12,491 Tri-MipRF models to real-world Objectron scenes. Our best supervised weight-space reader encodes each feature plane with a separate ImageNet-initialized ResNet-50, concatenates the three embeddings with a class "query", and predicts the box with a single head. Across three seeds it reaches $0.301\pm0.002$ mean 3D IoU on 2,514 test scenes, with 60.2% of predictions above 0.25 IoU and 14.4% above 0.50. We compare this direct readout with two ways of using the fitted field itself. Render-and-detect runs MediaPipe, the image-based 3D detector released with Objectron, on 2 to 32 rendered views. On the 1,288 test scenes in the four supported categories, our reader takes 11.5 ms per scene. At four views, render-and-detect achieves higher mean 3D IoU (0.351 versus 0.301) but takes 450 ms, 39 times as long as reading the planes. At 32 views it takes about 3 s. At every view budget we test, our reader places more boxes above 0.25 IoU than render-and-detect, though fewer above 0.50. Query-and-detect instead samples the field's density on a dense grid and trains a PointNet to localize the object from those points. Our reader beats PointNet on every accuracy metric at a similar speed. The field's MLP weights also support localization, although adding an MLP reader to a shared plane encoder yields little change in mean IoU. These results quantify the tradeoff between fast localization from stored feature planes and tighter boxes from rendered views.


### Steering and certified editing with nearest prototypes
**Authors**: Akshay Balsubramani

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.49148v1](https://arxiv.org/pdf/2612.49148v1)

**Abstract**: Editing a fact in a language model, or steering its hidden states, can disturb answers that should stay the same. We limit this with a few stored points in the model's representation space, called prototypes. To edit a fact, we store points for its subject and a vector that brings out the new answer. A vector is added only where a text's representation comes close to a stored point, and it is the vector of the nearest one. Each point's radius is half its distance to the closest reference text whose predictions must not change, so no radius is trained or tuned. One run of the unedited model shows which prompts are reached by an edit. All others are certified: up to rounding, their predictions stay the same, so only the reached ones need a new test. After $2{,}000$ CounterFact edits, Llama-3-8B-Instruct prefers the new answer to the old one on $96\%$ of rephrased questions, and its score on questions about related subjects falls by two percentage points. Only two of the published editors we compare match both scores, and they change the model's weights. The edits also work in three mixture-of-experts models. To steer a model that sorts texts into classes, we push its hidden states, so that chosen texts get a new label while the others keep theirs. Here the prototypes are the average hidden states of the classes, and a text's distances to them predict the strongest push that leaves its label unchanged. In two 7B models, with $95\%$ of these labels kept on average, this prediction and the model's confidence together allow more of the harmless pushes than the confidence alone.


### Loocas: a skillful small looped neural network for global weather forecasting
**Authors**: Zhanxiang Hua, Chengqian Ma

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.49145v1](https://arxiv.org/pdf/2612.49145v1)

**Abstract**: A numerical weather model forecasts the atmosphere by applying the same equations again and again. Learned transformer weather models have mostly taken another path to skill: they stack more layers, each with its own weights, and have grown to hundreds of millions or billions of parameters. We ask whether a learned model can also gain depth by reuse. In every forecast step, Loocas passes the state of the atmosphere four times through the same few blocks: two Transformer blocks that connect all places on the globe, and two convolutional blocks that refine the fine detail. It predicts 69 variables on a global 1.4° grid with only 9.9 million parameters. In controlled experiments, training the loop with a fixed number of passes gives 3 to 5% lower errors than drawing the number at random. At equal size, the looped model is about 2% more accurate than one without shared weights. Letting the loop also work at full grid resolution lowers the error by a further 6% without additional parameters. One small noise layer, with 0.7% of the parameters, acts in every pass and turns the deterministic forecast into an ensemble. On WeatherBench 2 for 2020, the 50-member ensemble has a lower CRPS than the operational IFS-ENS for 96% of the evaluated variables and lead times from day 1 to 10, and its CRPS is about 5% lower on average. The deterministic forecast has a lower RMSE than IFS-HRES for all of these variables and lead times. For the Atlantic hurricanes of 2020, the ensemble's track errors are 16 to 32% smaller than those of IFS-ENS during the first three days. Loocas lies on the Pareto frontier of size, speed and skill: every model in our comparison that is more accurate is also larger and slower. It computes 50 ten-day forecasts in 23 seconds on one Nvidia A100 GPU, or in 12 seconds with our custom inference engine. Project page: https://zhanxianghua.github.io/loocas/


### Evaluating Compression Techniques for 3D Gaussian Splatting-based Immersive Scene Streaming over 5G/B5G Networks
**Authors**: Jhojan Asdrubal Orozco Mompotes, Andres Felipe Muñoz Prado, Daniela Andrea Diaz Medina, Carlos Hernan Tobar Arteaga

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.49141v1](https://arxiv.org/pdf/2612.49141v1)

**Abstract**: Immersive 3D scene streaming over fifth-generation and beyond (5G/B5G) networks is expected to support demanding applications such as extended reality, holographic communication,and interactive volumetric visualization.Gaussian-based scene representations, including 3D Gaussian Splatting and its dynamic extensions, provide high visual quality and real-time rendering capabilities, but their deployment over mobile networks remains constrained by large data volumes, reconstruction complexity,and stringent delivery requirements.In this context, compression is essential not only to reduce storage and transmission overhead, but also to enable scalable immersive content delivery under bandwidth and concurrency constraints. This paper presents an end-to-end evaluation of compression-aware delivery strategies for Gaussian-based immersive scene streaming over a free5GC-based 5G/B5G user-plane platform. The evaluation considers application-layer HTTP delivery through the Data Network--UPF--gNB/RAN--UE path and compares compact model-level delivery with expanded sequence delivery, where dynamic scenes are reconstructed as multiple PLY files before transmission.This setup makes it possible to analyze how compression level, delivery format, user-plane forwarding, GTP tunneling, bandwidth availability, and concurrent access affect streaming performance.The results show that delivery format is a dominant factor in end-to-end behavior:compact model-level representations and compressed scene formats reduce transmission overhead, download time, and playback interruptions, whereas expanded reconstructed sequences remain less scalable even under high-bandwidth conditions.These findings demonstrate that efficient immersive scene streaming over 5G/B5G networks requires compression-aware delivery mechanisms that jointly account for representation size, content organization, and user-plane transmission behavior.


### Do We Need Agents at Test Time? Rethinking Agentic Vision-and-Language Navigation
**Authors**: Liwei Zhu, Sen Wang, Leyan Zhou, Yunfei Bao, Miao Kang, Jie Wang, Sanping Zhou

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.49133v1](https://arxiv.org/pdf/2612.49133v1)

**Abstract**: Does adaptive navigation require a planning agent at test time? Existing agentic vision-and-language navigation (VLN) methods rely on online reasoning to orchestrate skills, verify task progress, and recover from deviations. We observe that, while navigation tasks vary, much of their decision logic is shared across instructions and environments. This motivates \textbf{A2G} (\textbf{A}gents to \textbf{G}raphs), a framework that shifts agentic reasoning from online decision-making to offline policy construction. A2G compiles navigation experience into a reusable, executable policy graph through offline multi-agent collaboration. By tracing failures along graph dependencies and jointly revising skill interfaces, completion criteria, and recovery branches, agents iteratively refine the graph while keeping all underlying models frozen. At deployment, the graph remains fixed, yet its execution path adapts to real-time observations without online agent calls. Using only 5\% of the R2R-CE training split, A2G achieves a success rate of \textbf{82.1\%} on monocular R2R-CE Val-Unseen, surpassing all prior methods with \textbf{zero online planning-agent calls}. To better serve the embodied AI community, all code, compiled policy graphs, and the complete real-world deployment code for the Unitree G1 humanoid robot will be publicly released.


## Generation
### AnthroVLA: Towards Human-Like Whole-Body Intelligence
**Authors**: Xuchuan Chen, Zekun Qi, Yintianrun Zhang, Ruixi Yu, Dairu Liu, Luyang Niu, Yuxuan Wan, Weiheng Liu, Zekai Li, Chenghuai Lin, Yingsheng Zhang, Zhuo Cao, He Wang, Li Yi

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.49157v1](https://arxiv.org/pdf/2612.49157v1)

**Abstract**: Humanoid loco-manipulation systems have steadily improved in task success, yet on real robots their motion often remains jerky, pauses between action chunks, and deviates from the planned trajectory during locomotion. Humans, in contrast, show whole-body intelligence (WBI): spatially, they coordinate the whole body to accomplish a task, and temporally, they move smoothly and continuously. We present AnthroVLA, a humanoid loco-manipulation system aimed at human-like WBI. Since a task constrains the body only through hand-object contact and foot placement, its high-level policy, System 1 (S1), predicts only the poses of the wrists and ankles and is pretrained on about 50,000 hours of egocentric human video. Its whole-body tracker, System 0 (S0), is trained once on over 4,000 hours of human motion and generates human-like motion for the rest of the body. Because a walking robot predicts each action chunk in a body frame that keeps moving while the chunk is executed and continued, anchored real-time chunking (A-RTC) executes each chunk in the frame in which it was predicted and transitions to the next without pausing. We show that this requires localization to be consistent between training and deployment, not accurate, so that leg odometry suffices. On a Unitree G1, AnthroVLA completes four loco-manipulation tasks, learned from 200 robot and 1,000 human demonstrations each, with a mean success rate of 82.5% and chains all four in one episode. Its motion is smoother than human teleoperation of the same robot, and A-RTC transitions between chunks as smoothly as within them, whereas common execution schemes jump about ten times more in simulation.


### In-context calibration enables universal motor decoding across individuals, tasks and species
**Authors**: Mu Nan, Changmin Chen, Chenghan Xie, Yujie Sun, Yiheng Zhang, Chunfeng Song, Michael Häusser, Zhiguo Zhang, He Cui, Andrew F. Luo

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.49156v1](https://arxiv.org/pdf/2612.49156v1)

**Abstract**: Motor decoders translate brain activity into movement, yet recorded neural populations rarely share a fixed correspondence across individuals or remain stable over time. As a result, even large pretrained motor decoders require fine-tuning or new unit embeddings whenever a subject, task or session changes. Here we introduce PANEA, a motor decoder that generalizes to novel brains across species without fine-tuning. By combining in-context estimation with population functional inversion, PANEA adapts to new subjects without any weight updates. Given a few calibration trials pairing neural activity with movement, an in-context estimator infers a functional descriptor independently for each unit or channel. A temporal decoder then performs population functional inversion, combining incoming neural activity with the calibration context to predict continuous movement in a single forward pass. Pretrained solely on macaque motor-execution recordings and simulated trajectories, PANEA transferred directly to unseen macaques, novel effectors and clinical human motor imagery. Across all nine offline velocity benchmarks, it ranked first with ten calibration trials and widened its lead under 75% channel loss. Crucially, calibration takes under 2s, orders of magnitude faster than fine-tuning competing neural decoders. PANEA also generalized to unobserved movement directions and reoriented the output coordinate frame using calibration labels alone. Without explicit supervision, the inferred descriptors combined with linear probing reproduced the directional tuning of actual neural responses across species, while population states aligned macaques and humans in a shared low-dimensional subspace. By replacing parameter optimization with in-context inference, PANEA offers a data-efficient, fine-tuning-free framework for generalizable motor decoding.


### FocusBranch 2: Fast Few-Pixel Robustness Verification on GPUs
**Authors**: Renwei Deng, Yang He, Linyi Li

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.49125v1](https://arxiv.org/pdf/2612.49125v1)

**Abstract**: Changing a few pixels can be enough to flip an image classifier's prediction. Proving that no such perturbation exists is a combinatorial problem: even for five pixels, an MNIST image has over $10^{12}$ sets of pixels to rule out. FocusBranch tackles this problem by branch-and-bound over nodes, i.e., sets of perturbed images, and verifies more instances than earlier tools. However, its evaluation took hundreds of GPU-hours and still left 12% of the instances unresolved. We present FocusBranch 2, a re-engineered implementation that accelerates every stage of the verification process. (1) For searching nodes, it vectorizes the generator of covering blocks on the GPUs, and uses an Apriori join for building the next level of concrete nodes, which reduces the complexity from quadratic to almost linear. (2) For bounding nodes, it uses two fused kernels that read the coefficients of affine bounds only once, one for $\ell_0$ concretization and one for ReLU back-substitution. It also adopts existing techniques, namely sparse back-substitution, pruning of stable neurons, and interval bounds. (3) For solving the remaining hard nodes, it splits their input boxes, which considerably reduces the reliance on a mixed-integer programming solver. On the same benchmark and GPU type, FocusBranch 2 verifies all instances that FocusBranch does, 8.2x faster in total running time. Among the 389 instances left unresolved by FocusBranch, FocusBranch 2 verifies 218 and refutes 29.


### An Optimal Memory Lower Bound for Learning Parity with Noise
**Authors**: Alexander A. Sherstov, Andrey A. Storozhenko

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.49123v1](https://arxiv.org/pdf/2612.49123v1)

**Abstract**: In the parity learning problem, an unknown vector $x\in\mathbb{F}_2^n$ is to be recovered from a stream of random linear equations in $x$. In a seminal paper, Raz (FOCS 2016) proved that every learner requires $Ω(n^2)$ bits of memory or $2^{Ω(n)}$ equations. Garg, Kothari, Liu, and Raz (RANDOM 2021) considered the fundamental problem of learning parity with noise, where each equation is correct with probability $(1+ε)/2$. They proved a lower bound of $Ω(n^2/ε)$ bits of memory or $2^{Ω(n)}$ equations, and they conjectured that the memory requirement is in fact $Ω(n^2/ε^2)$.
  We prove this conjecture. Specifically, we prove that for all $0<ε\le1$, every learner that recovers $x$ with probability at least $2^{-n/200}$ uses $Ω(n^2/ε^2)$ bits of memory or $2^{Ω(n)}$ equations. Our memory bound is tight up to a constant factor for all $ε\ge2^{-n/201}$. Our method applies more generally to an arbitrary concept class, given by a matrix with $\pm1$ entries whose columns are the concepts and whose rows are the questions that a sample can ask. Suppose that for every submatrix with at least a $2^{-k}$ fraction of the rows and at least a $2^{-d}$ fraction of the columns, the average of the entries has absolute value at most $2^{-r}$. We prove that learning a random concept from samples that are correct with probability $(1+ε)/2$ requires $Ω((k+r)(d+r)/ε^2)$ bits of memory or $2^{Ω(r)}$ samples, as compared with the previous best memory bound of $Ω(kd/ε)$, and we show that both bounds in our result are optimal for matrices in general. As an application, we obtain a memory lower bound for learning sparse parities with noise that is tight up to a logarithmic factor.


### GraphSim: A Library for GNN-based Rigid-Body Physics Prediction
**Authors**: Zongyao Yi, Joachim Hertzberg, Martin Atzmueller

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.49119v1](https://arxiv.org/pdf/2612.49119v1)

**Abstract**: Graph neural network (GNN) simulators predict the motion of rigid objects in contact by encoding a scene as a graph of interacting mesh or object nodes and processing it with message passing. This encode-process-decode pipeline is shared by several published methods, but only as separate codebases, if publicly available at all, which makes them hard to compare and benchmark. We present GraphSim, a PyTorch library in which these GNN models share one common pipeline with interchangeable graph building methods and decoding specifications. The models can therefore be directly compared and serve as baselines for new methods. Furthermore, the pipeline is designed for batched simulation in practical robotics use cases, such as sampling-based MPC and filtering. GraphSim currently supports two types of scenarios: colliding rigid objects under gravity and robotic contact-rich manipulation. For the rigid-fall scenario, we adapt the Kubric MOVi dataset generator for training and develop a physical plausibility probe suite for evaluation, extending the evaluation metrics beyond trajectory-level accuracy. To demonstrate its application on robotic manipulation, GraphSim integrates the simulation pipeline with an MPC agent and a particle filter for control and state estimation in a peg insertion task. Code and datasets are publicly available as open source.


### Generic Identification in Tree-Shaped Structural Causal Models: A Complete Graphical Criterion
**Authors**: Benito van der Zander

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.49087v1](https://arxiv.org/pdf/2612.49087v1)

**Abstract**: In a linear structural causal model, every directed edge carries a direct causal effect, and confounding is modeled by correlated error terms (bidirected edges). An effect is generically identifiable if, for almost all parameter values, it can be recovered from the covariances of the observed variables. For models whose directed edges form a tree, recent randomized polynomial-time algorithms decide whether an effect generically has one, two, or infinitely many solutions, i.e., values consistent with these covariances. However, they rely on polynomial identity testing and do not explain why an effect has one solution and not two. We give the first complete graphical criterion for the number of solutions of every effect in these models. It yields the first deterministic polynomial-time algorithm, which takes time O(n^2) for n variables and evaluates no polynomial. Instrumental variables determine some effects. For the others, each component of missing bidirected edges yields quadratic equations. A change of variables relative to one solution, which need not be known, turns them into linear equations for the other solutions. We count how many left-hand sides are linearly independent, allowing only constant coefficients: we split every node into copies, one for each way it sees its neighbors, and then subtract the number of bipartite components from the number of nodes. If this count is below the number of unknowns, the effects have infinitely many solutions. If both are equal, they have two, unless the original component is bipartite and splitting only one side gives a smaller count. In all other cases, they have one. For a single cycle of missing edges, the criterion is especially simple and explains six exceptional cases in path graphs found by enumeration. We also compute all solutions: a unique one is a rational function of the covariances, while two require a square root.


## VLA
### Adversarially Robust Failure Monitoring for Vision--Language--Action Policies
**Authors**: Amirmohammad Farzaneh, Osvaldo Simeone

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.48217v1](https://arxiv.org/pdf/2612.48217v1)

**Abstract**: Vision-language-action (VLA) policies map camera images and natural-language instructions to robot actions, enabling a single model to perform a wide range of manipulation tasks. Runtime failure monitors are needed to promptly detect executions that are likely to be unsuccessful without repeatedly interrupting successful ones. Existing monitors, such as SAFE, control the probability of a false alarm via conformal calibration, assuming that successful calibration and test rollouts are exchangeable. However, this guarantee may not hold under inference-time adversarial attacks to the VLA, which indirectly modify the inputs of the failure detector. Furthermore, conformal calibration requires a sufficiently large number of successful calibration rollouts, which may be costly to collect for robotic rollouts. We introduce two complementary monitoring schemes. ARMOR calibrates the alarm threshold on certified upper bounds of the rollout scores, guaranteeing false-alarm control for all perturbations within a declared budget, which can be calibrated from data so as to cover the direct effect of attacks on the VLA with high probability. AVERSE accumulates likelihood-ratio evidence against a family of models. Unlike ARMOR, AVERSE controls the probability of false alarm without requiring exchangeable calibration data, as long as the true distribution of successful scores under the given attack belongs to the assumed family. Experiments on the LIBERO simulator with OpenVLA under the known, non-adaptive patch attacks of Wang et al. (2025) demonstrate that the empirical false-alarm rate of SAFE exceeds its nominal level on five of the six attacks, while ARMOR and AVERSE keep it below the nominal level on all of them. Furthermore, AVERSE is shown to detect failures without requiring held-out calibration data, in a regime in which conformal thresholds of SAFE and ARMOR are infinite.


### BasisMerge: Continual Merging of Vision-Language-Action Policies with Protected Singular Subspaces
**Authors**: Weidong Wang, Yifan Han, Ruojiang Bai, Lu Yin, Hanqing Wang, Weiyu Guo, Qianyi Cai, Keyu Zhu, Weiqing Shen, Wenzhao Lian

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.47872v1](https://arxiv.org/pdf/2612.47872v1)

**Abstract**: Merging multi-task vision-language-action (VLA) policies adapted from a common base lets a robot acquire new skills without jointly retraining its backbone on earlier demonstrations. Under a fixed rank budget, however, each new update can displace directions that earlier policies rely on. Even when a direction is preserved, the shared backbone's response along it may already differ from the response an earlier action head was trained to use. We propose BasisMerge, a framework that uses the accumulated update as the reference for merging and each source update as the reference for execution. During merging, BasisMerge protects the dominant left and right singular subspaces of the accumulated update. For these fixed subspaces, we derive the compatible residual that minimizes Frobenius reconstruction error within the remaining rank budget. To construct each execution branch, we use the source update's right singular vectors as input directions and retain the shared response wherever its weighted reconstruction cost is lower than the cost of suppressing it. A prototype router selects the resulting branch from the initial images and instruction. Extensive evaluations on LIBERO, LIBERO-Plus, RoboTwin 2.0, and real-world multi-task manipulation demonstrate that BasisMerge integrates skills into a shared weight update while maintaining strong performance across tasks, embodiments, and environments.


### Robustness Margins for Local Visual Perturbations in Vision-Language-Action Policies with Flow Matching
**Authors**: Matthew H. Taylor, Hongzhan Yu, Sicun Gao

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.47505v1](https://arxiv.org/pdf/2612.47505v1)

**Abstract**: Vision-language-action (VLA) policies often remain effective under visual disturbances such as changes in lighting, but it is not well understood why their behavior is insensitive to some perturbations and highly sensitive to others. As a first step toward understanding this robustness, we study a more local question: given a fixed observation and a perturbation to its visual conditioning, how much can the distribution of executed action chunks change? We formulate this question probabilistically and derive a local bound on the shift of the action distribution under small perturbations. The bound depends on the magnitude and direction of the input perturbation together with the sensitivity of the policy's flow to its conditioning variable, characterized through the Jacobian. This provides a way to relate perturbations in observation space to changes in the distribution of sampled actions without making assumptions about downstream task success. We empirically study this relationship in LIBERO using several classes of visual perturbations and compare the predicted sensitivity with the observed shifts in action distributions. Our results provide an initial framework for analyzing VLA robustness through the geometry of how conditioning perturbations propagate through the generative action policy.


### What Clean Demonstrations Cannot Teach: Identifiability, Variance, and Contact Stability in Source-Only Bimanual Manipulation
**Authors**: Shaokai Wu, Yong Deng, Zeyu Huang, Yubo Dong, Yue Ding, He Zhang, Hongtao Lu

**Published Date**: 2026-12-29

**Updated Date**: 2026-12-29

**PDF Url**: [2612.47340v1](https://arxiv.org/pdf/2612.47340v1)

**Abstract**: Vision-language-action (VLA) flow policies trained solely on clean white-table demonstrations degrade sharply under unseen textures, coupled lighting, 3D clutter, and shifted support heights. Adapting a chunked flow policy from clean data alone leaves four failure modes unresolved: constant source height and white tabletops yield zero height-sensitivity gradient or local stereo disparity information; regressing altered views onto uncoupled action targets collapses conditional action variance; independent Gaussian draws across overlapping chunks create seam discrepancies while standardized 6D rotation coordinates penalize redundant Gram-Schmidt directions; and persistent tracking bias contributes quadratically to pre-contact error covariance. We present HY-VLA-Geo, a source-only bimanual flow and control framework that keeps the VLM architecture unchanged. HY-VLA-Geo combines training-only metric 3D losses with minimum-perturbation stereo support-height transport, 10-step Euler trajectory distillation across tabletop appearance and verified 3D clutter, shared-noise cross-chunk alignment, and event-triggered pre-contact horizon switching. On the 50-task RoboTwin 2.0 Clean2Random benchmark (2,500 shared target states, no target-domain demonstrations), HY-VLA-Geo raises success from 66.40% for our aligned baseline (60.40% unaligned) to 79.08% (+12.68 pp, cluster 95% CI [+9.44, +16.24] pp, improving 42/50 tasks). Evaluated with a physical $\mathrm{SE}(3)$ tool-sphere pose metric and shared-state pre-contact replays, the sampled trajectory draw accounts for 43.1% of outcome variance across all 300 states and 73.6% on history-matched forks.


### When and How to Apply Visual Instructions for Vision-Language-Action Models
**Authors**: Aleksander Wojsz, Franciszek Sobota, Marek Cygan, Markus Wulfmeier, Mateusz Wyszyński

**Published Date**: 2026-12-29

**Updated Date**: 2026-12-29

**PDF Url**: [2612.46896v1](https://arxiv.org/pdf/2612.46896v1)

**Abstract**: Vision-Language-Action (VLA) models require precise task instructions to reliably control robots. Visual instructions can reduce the ambiguity of language inputs and improve steerability by marking targets directly in camera images, but their effectiveness depends on when and how targets are marked. We systematically ablate instruction timing, shape, delivery format, and view coverage in simulation, using existing policy image inputs without architectural changes. Live markers updated at every observation substantially outperform static, first-frame markers. Short delays have little effect, enabling computationally complex live annotations, whereas delays of several seconds make policies trained with live markers perform worse than policies trained and evaluated with static markers. Across policy backbones and tasks, marker shape interacts with policy and task characteristics, with masks and bounding boxes providing reliable overlay choices. We further compare overlays, blur, blackout, and separate-image instructions, as well as which camera views carry them. On three real-robot tasks, visual instructions consistently improve performance over language alone. These results establish the practical benefits of visual steering and identify temporal alignment and visual design as key factors in reliable robot control.


### Keep What You Know, Fix As You Go: Evolving Vision-Language-Action Models Beyond Demonstrations
**Authors**: Mingxi Jiang, Zikang Chen, Xinran Yu, Yasutaka Narazaki, Ziying Song

**Published Date**: 2026-12-29

**Updated Date**: 2026-12-29

**PDF Url**: [2612.46774v1](https://arxiv.org/pdf/2612.46774v1)

**Abstract**: Self-training from verifiable outcome rewards has substantially improved the reasoning capabilities of large language models, yet directly applying this paradigm to recursive self-improvement (RSI) of generalist Vision-Language-Action (VLA) policies often induces performance degradation and skill forgetting. We trace this collapse to two coupled mechanisms: binary outcomes confound valid prefixes with post-divergence errors, driving prefix erosion under clipped outcome-broadcast RL; meanwhile, self-collected wins skew toward easy tasks and bend shared velocity fields inside a single Action Expert. We propose SOLVER, a scale-free framework updating a single Action-Expert LoRA from binary outcomes without test-time overhead by uniting divergence splitting with a proprioceptive gripper guard, competence-gated velocity anchoring under a Flow-ODE Grönwall bound, and multi-anchor polar-cone dual-QP consolidation. Across diverse VLA scales, manipulation suites, and zero-shot counterfactual transfer, SOLVER sustains monotonic recursive gains while curbing forgetting and compact-model collapse.


## Agent
### Understanding Hidden-State Structure for Latent Communication in Multi-Agent LLMs
**Authors**: Weibo Li, Xiyang Hu

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.49102v1](https://arxiv.org/pdf/2612.49102v1)

**Abstract**: Latent communication methods for multi-agent LLMs often split hidden states into shared and private components, yet how agents' internal representations differ, how shared context reshapes them, and whether private-labeled features capture agent-specific information remain unclear. We study three same-model agents on GSM8K and MATH. After answering independently, each agent answers again after reading its own prior answer (own history), one shared answer, or all three answers. We compare their final-layer, last-token states by within-question dispersion and by the share of variance outside a shared linear subspace. First, relative to own history, reading all three answers brings states substantially closer and sharply reduces variance outside the shared subspace, largely because agents share more linear directions (with a smaller drop remaining when subspace dimension is held fixed). Second, alignment requires neither longer contexts nor changing answers: one shared answer of similar length aligns states even more strongly, and states still move closer when all final answers already agree. Third, sparse-dictionary features labeled private do not consistently follow these shifts, vary with initialization and threshold, and affect all three agents nearly equally; on synthetic data, even dictionaries that accurately recover ground-truth factors mislabel most of them under an absolute threshold yet label all of them correctly under a relative rule. A private label alone therefore does not show that a feature carries agent-specific information.


### Meta-Rubrics: Learning to Discover Rubrics at Deployment for Efficient Task Adaptation
**Authors**: Anikait Singh, Chelsea Finn, Aviral Kumar, Rémi Munos

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.49083v1](https://arxiv.org/pdf/2612.49083v1)

**Abstract**: Large language model (LLM) agents are increasingly deployed in open-ended environments where task objectives are under-specified and no task-specific evaluator is available. Reinforcement learning (RL) and inference-time search have driven major gains in verifiable domains such as math and coding, but these gains rely on a verification-generation (VG) gap: checking a solution is easier than producing one. In open-ended tasks, however, this gap cannot be assumed, because a verifier must first infer what constitutes success. This raises a central question: can an agent construct or widen such a gap at deployment time from a small amount of environment interaction and use this gap to aid policy adaptation? We formulate this as a reward discovery setting and propose a framework, Meta-Rubrics, which infers a reward function, represented as a natural-language rubric, which can accurately assign credit to guide policy behavior at deployment time. In this framework, a rubric generator infers task-specific evaluation criteria, and an LLM judge applies these criteria to produce scalar scores and criterion-level feedback for candidate trajectories. The generator and judge are jointly optimized with RL over branched rollouts so that induced scores recover oracle reward orderings on held-out trajectories. At deployment time, this inferred reward can rank candidate responses or supply a signal for lightweight policy optimization with RL. We evaluate Meta-Rubrics on user simulation in Human-LM and curating data for a language model for an unseen task with a fixed fine-tuning budget. In both settings, Meta-Rubrics outperforms the highest non-oracle adaptation approaches such as in-context learning, evolutionary search, and rubric-based fine-tuning baselines.


### Return to the Rules: Black-Box LLMs Synthesizing Self-Evolving White-Box Decision Strategies on AI-Esport Bench
**Authors**: Chuyu Ma, Shangzhe Ning, Weiyu Ma, Zikang Li, Xinyu Cui, Jian Zhao

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.49047v1](https://arxiv.org/pdf/2612.49047v1)

**Abstract**: Deep reinforcement learning produces strong game players that are hard to audit or repair, while hand-written rules are inspectable yet bounded by manual authoring complexity. We study Return to the Rules as an offline decision-optimization paradigm in program space: building on pretrained priors, a coding agent writes, tests, and evolves a standalone rule policy through local practice and log inspection, then freezes the code for real-time play with zero LLM calls. AI-Esport Bench evaluates submitted policies in direct relative competition across seven games in four genres and 124,568 matches, avoiding the ceiling saturation of static benchmarks and pushing evaluation beyond fixed-specification coding tasks such as SWE-bench. GPT-6.3 Astra ranks first in all seven games it entered, with development-stage wins against Hokoff DRL agents and a 353-line Honor of Kings policy executing 600 official matches at zero online API cost. Joint code and action-log audits expose silent zero-exception defects such as 80,640 empty-board finishes and identify four failure modes where valid code still loses: semantic grounding, priority ordering, cross-rule coupling, and evidence-driven iteration. Finally, replaying 16 Battlegrounds policies against a shared reference table (Base-H) reverses 12 of 64 cross-cohort comparisons, including both cohort champions. Together, offline code-space optimization, white-box auditing, and calibrated relative arenas chart an inspectable, non-saturating path for complex decision-making. Policies, prompts, and replays are available at https://zgca-ai-game.cn/


### Asking or Confirming? How People and Simulated Users Answer AI Agents' Clarifying Questions
**Authors**: Zihan Chen, Di Zhu, Zixuan Li, Lei Nico Zheng

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.49042v1](https://arxiv.org/pdf/2612.49042v1)

**Abstract**: AI agents built on large language models (LLMs) stop to ask clarifying questions when a request is underspecified. Often the question is a multiple-choice menu. The agent writes the options itself, usually puts its favourite first, and may mark it as recommended. So is the agent asking or confirming? We study the answers to 21,289 such questions that agents put to more than 3,000 people in two public logs, SWE-chat and Agent Arena. Developers working with coding agents take the agent's first option in 59% of the questions. They answer something else in 31% and leave 10% open. For general users, the three shares are 33%, 46% and 21%. We then give a sample of the same questions to LLM-based user simulators. People often leave the menu: they type their own answer or give none. Developers do so in 17% of the sampled questions and general users in 34%. Three Claude models acting as the user do so in at most 4%, even when told how often people do. This accounts for most of their surplus of first options. Once on the menu, Claude Opus 5.6 takes the first option about as often as people. The assistant bias of simulated users looks like siding with the agent, but it is mostly a user who never walks away. Asked for probabilities instead of an answer, Opus predicts which option a person will take better than fixed answer rates do. When an agent asks several questions at once, people mostly leave or keep the menu for all of them. A user simulator should therefore decide about the menu first, mostly once for all questions asked together, and only then choose options. The probabilities also rank an agent's interruptions by how likely a different answer is. Skipping the lowest-ranked quarter keeps 91% (developers) and 85% (general users) of those with a different answer. Evaluations with simulated users should report two baselines that need no model: the first-option rule and fixed answer rates.


### LOOM: A General-Purpose Data System Design for Pushing Verifiable Environments to the Capability Frontier
**Authors**: Weijun Zeng, Jiani Li

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.48987v1](https://arxiv.org/pdf/2612.48987v1)

**Abstract**: Agents increasingly handle end-to-end engineering tasks across model development, from data preparation and environment setup to training and evaluation. What agents can learn from execution feedback depends on what we can verify. Existing verifiable data pipelines couple an environment, task generator, and grader to one capability or benchmark, limiting reuse, while mining only historical records narrows the tasks derivable from real environments. Expanding verifiable capabilities is therefore central to agent training data.
  We present LOOM, a general-purpose data system for verifiable tasks that decouples execution environments, synthesis steps, and task definitions so agents can build environments, generate tasks, and verify them at scale. The environment pipeline turns each GitHub repository into a Super Docker image restoring multiple revisions; once validated offline, one image supports many tasks. All task types share one synthesis and verification process. Agents encode a target capability or benchmark in a versioned evaluation adapter specifying the deliverable, verification conditions, and quality requirements. Existing adapters scan new repositories for tasks, and adding a capability requires only a new adapter.
  We instantiate LOOM for repository-level software engineering with ten adapters, including bug repair, feature development, refactoring, dependency migration, and test engineering. Across 1,000 paired repositories, Super Docker raised 24-month continuous offline build coverage from 32.0% to 82.1% over latest-commit images. We delivered 1,284 verifiable tasks from 358 repositories across nine languages at an estimated DeepSeek V4.1 Flash API cost of USD 0.067 per repository recipe and USD 1.51 per task (USD 1.57 with solver trials), and designed LoomBench, a multilingual benchmark holding out repository families across all ten capabilities.


### Pretraining and Fine-Tuning Behaviour Language Models for Goal-Conditioned Control
**Authors**: Piotr Bednarski, Maciej Pająk, Przemek Witaszczyk

**Published Date**: 2026-12-30

**Updated Date**: 2026-12-30

**PDF Url**: [2612.48956v1](https://arxiv.org/pdf/2612.48956v1)

**Abstract**: Large language models are pretrained on next-token prediction and refined by reinforcement learning, a procedure that does not require the data to be language. We apply it to the behaviour of an agent and ask whether the resulting model can control the agent. The data originate from a synthetic crafting world, designed for this purpose, in which every move and every action is a single token and any episode can be replayed and verified exactly. A 290M-parameter decoder is pretrained from scratch on two million goal-conditioned episodes constructed by a planner, without exploration, rewards or observations of the world. Prompted with a list of goals, the model completes 19.5% of held-out missions, each comprising about seventeen goals and two thousand tokens, in a single attempt and without violating any rule. Within 64 attempts it solves 99% of them. The position of the agent, which is never given to the model, can be read out linearly from its activations. Fine-tuning with Group Relative Policy Optimization, rewarded by the world's replay checker, raises single-attempt success to 50% (41 to 53% across three pretraining runs), and about half of this gain can also be obtained by continuing pretraining on complete episodes. On a larger pool of goals, fine-tuning improves success on all five independently generated worlds, by 8.9 percentage points on average. It acts mainly by making single attempts more reliable, with no measurable dependence on the form of the reward, whereas imitation of the model's own successes yields a much smaller gain. Missions containing pairs of goals that were withheld from training are solved 40 to 45% less often, a deficit that persists after fine-tuning. The results indicate that the training procedure of language models transfers to the open-loop control of an agent in a known, deterministic world.


