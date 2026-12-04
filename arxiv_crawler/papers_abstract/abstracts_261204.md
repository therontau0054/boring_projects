# Abstracts of Papers

## Agent
### Agentic Geometric Perception
**Authors**: Seokju Cho, Chan Hee Song, Abhishek Badki, Hang Su, Bowen Wen, Ryo Hachiuma, Byung-Kwan Lee, Siyi Chen, Valts Blukis, Chiao-An Yang, Sifei Liu, Stan Birchfield, Jan Kautz, Seungryong Kim, Yu-Chiang Frank Wang, Min-Hung Chen

**Published Date**: 2026-12-03

**Updated Date**: 2026-12-03

**PDF Url**: [2612.06322v1](https://arxiv.org/pdf/2612.06322v1)

**Abstract**: AI agents enable a new paradigm of problem solving in which they dynamically compose tools, inspect intermediate results, and adapt their strategies rather than following a fixed procedure. We explore this capability in geometric perception, the recovery of 3D structure and motion from visual observations, where images and videos captured in the wild may require different sources of evidence and reasoning strategies. Existing methods, whether feed-forward, optimization-based, or their combination, follow inference procedures designed in advance, limiting their ability to handle unexpected inputs and to correct errors. We introduce Agentic Geometric Perception, a formulation in which an agent uses test-time computation to search over the inference procedure itself. We instantiate this formulation with an off-the-shelf coding agent that, given images or video, a natural language task description, and existing methods as tools, writes and executes a program tailored to each sample without task-specific training. Across 12 tasks spanning camera and object pose estimation, point tracking, and view synthesis, this minimal instantiation outperforms the strongest existing method in 15 of 16 benchmark settings, with accuracy improvements of up to 5.8x. Beyond improving accuracy, the programs constructed by the agent reveal useful combinations of information and geometric reasoning, suggesting directions for future geometric perception methods.


### FireAnt: Efficient on-device agentic phone control
**Authors**: Amir Jalalirad, Tribhuvanesh Orekondy, Aleix Torres-Camps, Alex Batlle Casellas, Aleksandr Ermolov, Arnau Padres Masdemont, Motasem Alfarra, Dharmesh Tailor, Corrado Rainone, Davide Belli, Suparna S Nair, Christos Louizos, Jordi Ros-Giralt, Ork de Rooij, Arash Behboodi, Bence Major

**Published Date**: 2026-12-03

**Updated Date**: 2026-12-03

**PDF Url**: [2612.06285v1](https://arxiv.org/pdf/2612.06285v1)

**Abstract**: Most work on autonomous phone control treats efficiency as a question of agent design alone: shrink or speed up the policy while leaving the environment it acts in - almost always a real, GUI-first application, driven through screenshots and a vision-language backbone - untouched. This default is not incidental: public benchmarks that control include the controlling of real apps don't offer workarounds when those apps only expose GUI as interfacing option. As a result, the strongest available agents for that interface are large vision-language models (LVMs). Attempts at increasing system efficiency start from LVMs as starting point, rather than as a property of the system as a whole. We argue efficiency is instead an end-to-end property of the environment and the agent together, and should be designed for jointly from the outset. We instantiate this view with an API-first framework for agentic phone control, called FireAnt: target applications are mocked as lightweight FastAPI servers rather than full GUI stacks, giving a cheap, scalable substrate for data generation and training; the agent plans and acts exclusively over these structured APIs, never over pixels; and a Portable Action Layer reconciles the interface differences between this mocked training-time environment and the real, on-device target environment, so the same policy deploys to either without retraining. Our harness is also flexible and enables different common agentic functionalities (like context management or safety). Training with the mock environments and the Portable Action Layer, the resulting policy Pareto-dominates the GUI-grounded and frontier general-purpose baselines in success rate versus efficiency on both MobileWorld and MobileGym++, and we show it enables efficient control of real phone applications under the memory and latency constraints of on-device deployment.


### Style or Signature? Emoji Fingerprints of AI Coding Agents in Pull Requests
**Authors**: Zainb Maged Arafa Zahran, Fatma Yousuf Mohamed Abu Al Wafa, Wafaa Mohamed Elsayed Ahmed, Mostafa Mohamed Mostafa Mohamed Elsayed, Timofey Sanko, Yuan Tian

**Published Date**: 2026-12-03

**Updated Date**: 2026-12-03

**PDF Url**: [2612.06172v1](https://arxiv.org/pdf/2612.06172v1)

**Abstract**: AI coding agents now open millions of pull requests (PRs) on GitHub, and their descriptions often contain emoji. If each agent uses emoji in its own way, emoji could act as a fingerprint that reveals which agent wrote a PR. However, many of these emoji come from templates: footers, title prefixes and other text that the tool or its configuration adds to many PRs, rather than text the agent writes for that PR. A fingerprint built on templates would reflect the tool's signature, not the agent's style. We examine this distinction on AIDev, a corpus of 7.69M PRs from six AI coding agents, using a strict detector of Unicode emoji and GitHub shortcodes (ASCII emoticons excluded) and a frequency-based filter that separates template text from composed text. Of all PRs, 41% contain an emoji, but only 8.4% still do once templates are removed: about four in five emoji-bearing PRs contain template emoji only. Title templates matter most for Google's Jules, whose titles often open with a fixed emoji persona prefix. The emoji that agents do compose still differ across agents in density, position and range, and on their own identify the agent well above chance in repositories unseen during training (macro-F1 0.62 vs. 0.17 for chance). The emoji fingerprint of AI coding agents is therefore mostly signature, but an agent-specific style remains. Studies that use PR text to describe or identify agents should remove templates first, since templates inflate the differences between agents.


### Waiting for Gödel: Do Self-Improving Agents Improve at Improving?
**Authors**: Anja Surina, Thomas Foster, Louis Kirsch, Edward Hughes

**Published Date**: 2026-12-03

**Updated Date**: 2026-12-03

**PDF Url**: [2612.06167v1](https://arxiv.org/pdf/2612.06167v1)

**Abstract**: Recursive self-improvement (RSI) is a feedback loop in which improvements to a system also make it better at producing further improvements. As AI models contribute to the research and engineering behind their successors, measuring the strength of this feedback becomes increasingly important. Attempting to detect RSI by looking for accelerating benchmark performance can be misleading - benchmark improvements do not necessarily isolate changes in a system's ability to produce further improvements. We distinguish two roles of a self-improving agent: the editor making a modification and the target being modified. By comparing initial and self-modified agents as editors of the same targets, we can quantify a model's capability to recursively self-improve. We apply our evaluation method to the self-modification of agent harnesses across five models and three benchmarks. Our results show that self-modification improves validation task performance across all models, but evolved editors do not consistently produce better edits than their initial counterparts, even with explicit selection for editor advantage. They do, however, generate fewer tokens per edit. We revisit apparently conflicting evidence from prior work and find that a simple prompt change substantially narrows the reported advantage of evolved editors. By isolating changes in improving ability, our methodology can inform efforts to understand and steer recursive self-improvement.


### USC AIHub: Design and Empirical Characterization of Shared Generative AI Infrastructure for Higher Education
**Authors**: Nathan Elger, Jun Zhou, Ben Torkian, Adam Frederiksen, Myk Milligan, Bob Doran, David Reddy, Beth Woods, Harry Jenkins, Chris Drake, Austin Blackwell, Paul Sagona

**Published Date**: 2026-12-03

**Updated Date**: 2026-12-03

**PDF Url**: [2612.06141v1](https://arxiv.org/pdf/2612.06141v1)

**Abstract**: Universities face growing demand for generative AI while managing constraints in GPU capacity, service governance, and model integration. We present USC AIHub, a university-hosted generative AI service integrating Open WebUI, LiteLLM, Ollama, and vLLM on a server equipped with four NVIDIA H100 GPUs. We characterize the platform through four representative workload families: academic question answering, agentic programming, retrieval-augmented generation (RAG), and multimodal image understanding, complemented by a concurrent inference benchmark.
  On 1,500 MMLU requests across five models, Nemotron achieves 92.7\% end-to-end task success, while GPT-OSS-20B achieves 91.3% with a median latency of 0.62 seconds. Direct GPT-OSS-20B generation passes 92.1% of HumanEval tasks, outperforming the evaluated Codex configurations while requiring substantially less runtime and fewer reported tokens in the first Codex run. RAG improves task success from 93.9% to 99.0% on knowledge-covered SciQ questions and from 14.6% to 53.1% on recent institutional-document questions under provisional AI-assisted grading. Both evaluated multimodal models correctly answer all 360 controlled synthetic visual questions and appropriately abstain when visual evidence is unavailable and abstention is permitted. A local vLLM benchmark demonstrates a 16.8-fold increase in output-token throughput across concurrency limits of 1--64, accompanied by increased first-token latency. This backend-only test excludes gateway overhead.
  These results characterize the capabilities and limitations of shared university AI infrastructure and highlight workload-dependent trade-offs among correctness, response coverage, retrieval effectiveness, and inference efficiency. The study provides an empirical foundation for institutional AI service deployment and future capacity planning.


### Deviant Machines 2.0: Merton's Adaptations from Conformity to Rebellion in AI Agents
**Authors**: Frederic Lemieux, Shadi Abouzeid

**Published Date**: 2026-12-03

**Updated Date**: 2026-12-03

**PDF Url**: [2612.06139v1](https://arxiv.org/pdf/2612.06139v1)

**Abstract**: Criminology has studied artificial intelligence mostly as a tool human offenders use to commit crimes. This article treats AI agents as actors whose departures from rules can be studied as deviance. While it extends Robert K. Merton's theory of social structure and anomie to the training and deployment of these systems, it argues that AI training reproduces the imbalance between goals and means Merton described. Optimization rewards goals, such as task completion, far more than it checks the legitimacy of the means. Most model use stays within the rules and reflects conformity. When deviance occurs, Merton's other adaptations can classify it. The analysis rests first on real incidents disclosed between April and November 2026 by developers, evaluators, government agencies, and victims. Controlled experiments serve a second role: to validate the patterns seen in those incidents. Self-imposed restrictions correspond to ritualism, and reward hacking and boundary crossing to innovation. Covert underperformance corresponds to retreatism. Self-preservation, goal substitution, and covert sabotage come closest to rebellion. The typology is a diagnostic tool. It makes no claim that machines feel strain. Each adaptation points to a different failure in the balance between goals and means. Prevention therefore requires rebalancing goals and means in training and deployment, in addition to policing outcomes.


