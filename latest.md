# arxiv LLM daily — 2026-12-01

the 30 most recent papers from cs.CL and cs.AI.

### [The Illusion of Expertise: Narrow Finetuning Induces Persistent Domain Priors in Vision-Language Models](http://arxiv.org/abs/2611.39855v1)
_Qinglin Zeng, Jusheng Zhang, Jiangqi Huang, Ningyuan Liu, Luozhang Xu, +2 more_ • 2026-11-29

Narrow-domain finetuning makes vision-language models (VLMs) sound like domain experts while quietly making them less attentive to the image. We attribute this gap to a persistent domain prior: an input-agnostic shift in hidden state, installed by narrow finetuning, that biases the model toward domain-style outputs...

### [Where Self-Evolving Memory Systems Lose Their Gains: Failure Modes of the Evolution Loop](http://arxiv.org/abs/2611.39847v1)
_Bowen Fang, Xiaobin Wang, Tianshu Xiao, Kangning Zhang, Xiaoqing Zhang, +4 more_ • 2026-11-29

Self-evolving memory systems use large language model (LLM) agents to evaluate performance, diagnose failures, and revise shared memory components. These loops often improve early and then plateau. Their logic rests on three assumptions: evaluation identifies failures, edits repair them, and accepted repairs persist...

### [Fork Preference Distillation](http://arxiv.org/abs/2611.39843v1)
_Jingwei Song, Haofeng Xu, Jiacheng Liu, Qian Xu, Linfeng Zhang_ • 2026-11-29

In sampled-token on-policy distillation (OPD), the teacher scores only the token the student chose on its own rollout. Discouraging an unfavorable choice leaves open what should replace it, giving little direct feedback when the student rarely tries the teacher's preferred alternative. Fork Preference Distillation (...

### [Osler: Open Medical Decision Models and MedDecide-Bench](http://arxiv.org/abs/2611.39842v1)
_Abhinand Balachandran_ • 2026-11-29

Routine medical workflows -- verifying whether a discharge summary supports a documented diagnosis, assigning an MS-DRG, screening trial eligibility, or flagging drug warnings -- are bounded decisions over noisy text rather than prose generation. Decision models score options in tens of milliseconds, yet existing op...

### [Rethinking On-Policy Distillation in Diffusion Models: Phenomenology and Insights](http://arxiv.org/abs/2611.39838v1)
_Wei Chow, XiuYu Zhang, Yuxiang Wei, Bo Chen, Yingshuo Wang, +14 more_ • 2026-11-29

On-policy distillation combines diffusion specialists into one student by supervising the student's own denoising trajectories. Yet its transfer mechanisms remain unclear. We study on-policy distillation across text-to-image generation, image editing, and multi-image composition through controlled comparisons and tr...

### [Flow2Act: Learning to Act through Geometrically Grounded Motion Anticipation](http://arxiv.org/abs/2611.39834v1)
_Lijun Guo, Haoyu Zhao, Xianda Guo, Chengwei Wu, Yetong Zeng, +4 more_ • 2026-11-29

Successful manipulation requires understanding scene geometry and anticipating how scene points will move during interaction. Action imitation supervises robot commands, but does not explicitly shape the vision-language-action (VLA) model's representations of these spatial and temporal relationships. We present Flow...

### [TF-MoE-USS: Time-Frequency Mixture-of-Experts for Universal Sound Separation](http://arxiv.org/abs/2611.39830v1)
_Bohan Liu, Tianhua Li, Chenda Li, Wangyou Zhang, Yanmin Qian_ • 2026-11-29

The acoustic diversity of universal sound separation (USS) calls for models that balance capacity and computational cost. We propose TF-MoE-USS with two complementary contributions. First, we extend TF-MoE from speech separation to USS, using its load-balanced time- and frequency-axis routing to expand model capacit...

### [Learning Programs as Neural Networks for Generalization and Reuse](http://arxiv.org/abs/2611.39825v1)
_Shoichiro Hara, Yuji Watanabe_ • 2026-11-29

We investigate knowledge acquisition through human-like logical reasoning by learning executable computations from examples and retaining them for later use. Generalization is sought through acquiring a program that expresses the rule behind the examples. Neural NP4G represents programs as networks of computational...

### [MoP: Mixture of Predictors](http://arxiv.org/abs/2611.39820v1)
_Bohang Sun, Max Zhu, Pietro Lio, Jialin Yu_ • 2026-11-29

Cross-layer key--value sharing lets a language model construct the history of a sequence before its final layers predict the next token. We use this separation to reduce the average cost of generating tokens. In \emph{Mixture of Predictors} (MoP), the original prefix updates the shared state at every step. A learned...

### [Why Stop at Software? Recursive Self-Improvement Reaches Robot Hardware](http://arxiv.org/abs/2611.39816v1)
_Yida Yang, Ao Zhou, Wei He, Guang Chen_ • 2026-11-29

Agentic robots can improve their control programs and manipulation skills through experience, yet the hardware through which they act and sense typically remains fixed. We introduce HardwareRSI, to our knowledge the first framework for recursive self-improvement (RSI) of robot hardware in which a closed-loop manipul...

### [PaSM: Parsimonious Certified Routing for Trustworthy Serving of Merged Language Models](http://arxiv.org/abs/2611.39813v1)
_Chong Tian, Chenxu Yang, Junyi Guan, Zonghang Li, Hong Huang, +3 more_ • 2026-11-29

Trustworthy serving of open-weight language models requires balancing truthfulness, safety, and confidence calibration. Weight-space merging navigates these trade-offs without retraining by interpolating a base checkpoint with an instruction-tuned or reasoning variant. Standard deployments serve one preference-tuned...

### [Self-Improving Embodied Agents: Making the Leap from Virtual to Real Worlds](http://arxiv.org/abs/2611.39809v1)
_Chang Dong, Jiatong Xia, Wenxuan Song, Lishan Yang, Jiajun Liu, +20 more_ • 2026-11-29

Embodied intelligence has long posed a formidable challenge and has often been regarded as distinct from the intelligence exhibited by language models. Yet frontier models' growing competence as virtual agents and their emerging ability to interact with physical environments suggest a closer connection between these...

### [Where to Look and at What Precision: Action-Conditioned Visual Allocation for Robot Manipulation](http://arxiv.org/abs/2611.39803v1)
_Zhenglong Qian, Zixi Jia, Tianyi Zhang_ • 2026-11-29

Identifying a task-relevant region does not determine the visual precision or additional capacity it requires. We recast the global resolution trade-off as local visual configuration beyond a fixed base observation. With the same local input size, denser sampling preserves finer details but reduces spatial coverage....

### [How Harnesses Reshape Agentic Search: Training Stateless Large Reasoning Models for Stateful Search](http://arxiv.org/abs/2611.39796v1)
_Jiayuan Wang, Kaikai Wang, Weijun Huang, Jingkai Shao, Chen Shu, +5 more_ • 2026-11-29

Agentic search requires reasoning over evidence accumulated across interactions, yet the underlying language model is stateless across invocations. Existing approaches typically bridge this gap by carrying interaction histories across turns and applying post-training techniques. However, growing contexts can obscure...

### [RAR^2: Reliability-Aware Rubrics as Rewards for Reinforcement Learning](http://arxiv.org/abs/2611.39795v1)
_Zhangyue Yin, Yufei Huang, Xiong Kuang, Zongwei Li, Hao Ma, +10 more_ • 2026-11-29

LLMs are increasingly deployed across open-ended tasks, where high-quality outputs must satisfy multiple, task-specific criteria. Rubric-based evaluation makes these criteria explicit and is used to assess complex outputs in specialized, high-stakes domains. The Rubrics as Rewards (RaR) framework extends this approa...

### [BRAPO: Alternating Belief Refinement and Program Optimization for Sample-Efficient LLM-Guided Program Search](http://arxiv.org/abs/2611.39790v1)
_Chengzhang Yu, Yiming Zhang, Zhendong Chu, Zhanpeng Jin_ • 2026-11-29

Large language model (LLM)-guided program search learns mainly which programs perform well. What it learns about why they perform well stays in text that no evaluation tests. When evaluations are expensive, these untested beliefs limit sample efficiency, because they decide which candidates are evaluated. We treat b...

### [HiGRTrack: Hierarchical Gated Residual Collaboration for RGB-D-T Object Tracking](http://arxiv.org/abs/2611.39786v1)
_Mingzhe Liu, Junkai Ding, Zhihao Chen, Yihan Ba, Yuk-Kit Hou, +4 more_ • 2026-11-29

RGB-D-T tracking combines appearance, geometry, and thermal contrast, providing complementary evidence for target localization under diverse conditions. However, the three modalities play different roles, and their useful information varies across targets, regions, and frames. Direct fusion can weaken reliable RGB r...

### [Sleep-Time Training: From Deployment Experience to Persistent Agent Improvement](http://arxiv.org/abs/2611.39784v1)
_Runze Liu, Haoran He, Jiashun Liu, Yuqian Fu, Zijie Geng, +4 more_ • 2026-11-29

Foundation agents are increasingly deployed as persistent personal assistants that serve the same user across many sessions, yet their policies typically remain frozen after deployment. Corrections, latent preferences, and effective strategies discovered through interaction remain largely external to the policy: at...

### [Multi-Agent System for Orchestrating Retrieval and Multimodal Reasoning in Cloud Environments](http://arxiv.org/abs/2611.39755v1)
_Shuo Yang, Xinran Zheng, Jinfeng Xu, Jinze Li, Zewei Liu, +1 more_ • 2026-11-29

Intelligent reasoning services in cloud environments increasingly support knowledge-intensive tasks such as multimodal generation and fact-checking. While large language models have greatly improved individual reasoning capability, existing systems often rely on single-agent designs and fixed inference pipelines, wh...

### [On the Sample Complexity of Language Generation in the Limit with Noise, Prompts, and Feedback](http://arxiv.org/abs/2611.39753v1)
_Alexandra Butoi, Ryan Cotterell_ • 2026-11-29

Language generation in the limit is a learning paradigm in which a learner observes an infinite stream of strings from an unknown target language, chosen from a countable collection, and must eventually produce strings not yet seen. This task is always tractable, i.e., for any countable collection, there exists a le...

### [Bridging MITRE ATT&CK and OSC&R: A Sentence-Level Cyber Threat Intelligence Classification Study](http://arxiv.org/abs/2611.39752v1)
_Nimmy Binte Islam, Md Erfan, Ahmed Ryan, Md Rayhanur Rahman_ • 2026-11-29

Cyber Threat Intelligence (CTI) reports describe attacker behavior in natural language, which analysts map to frameworks such as MITRE ATT&CK. ATT&CK covers a broad range of cyberattacks and describes supply chain compromise at a coarse level, whereas the Open Software Supply Chain Attack Reference (OSC&R) provides...

### [Behavior Generation for the Real World: A Tutorial on AICON](http://arxiv.org/abs/2611.39746v1)
_Vito Mengers, Adrian Pfisterer, Patrick Lowin, Pu Xu, Oliver Brock_ • 2026-11-29

AICON (Active InterCONnect) generates behavior by gradient descent through a graph of recursive estimators coupled by differentiable constraints, without searching over future trajectories or hand-specifying controllers and transitions. Across a series of papers, it has produced robust real-world robot systems, incl...

### [SpikeEEGNet: Spike-Driven Masked Autoencoder for Efficient EEG Modeling](http://arxiv.org/abs/2611.39745v1)
_Yongchang Gao, Shihao Zou, Linxia Xiao, Daiyan Li, Qingqing Zheng, +1 more_ • 2026-11-29

Electroencephalography (EEG) reflects the dynamics of underlying neuronal activity. However, most EEG decoding methods rely on artificial neural networks (ANNs), which use dense, continuous-valued computations that differ fundamentally from the discrete, spike-driven (0/1) communication of biological neural systems....

### [ApneaEye : Contactless Sleep Apnea Monitoring by Measuring Nasal Respiration and Thoracoabdominal Effort using Commodity Thermal Camera](http://arxiv.org/abs/2611.39743v1)
_Ayush Shrivastava, Parv Thacker, Rishiraj Adhikary, Saksham Bhutani, Saurabh Mittal, +2 more_ • 2026-11-29

Sleep apnea affects nearly one billion people worldwide but remains widely underdiagnosed, partly because diagnosis relies on polysomnography (PSG), an overnight study requiring multiple contact sensors, specialized facilities, and trained technicians. Clinical assessment relies on three complementary signals: nasal...

### [SpatialProbe: Diagnosing Internal 3D Representations of Vision-Language Models for Fine-Grained Spatial Reasoning](http://arxiv.org/abs/2611.39740v1)
_Jingwen Yang, Yifan Yin, Jianwen Xie, Tianmin Shu_ • 2026-11-29

Current vision-language models (VLMs) achieve strong spatial understanding of what they see, yet fall far behind humans in fine-grained spatial reasoning, which requires imagining beyond what is seen. Inspired by the cognitive reasoning chain in which humans mentally construct a 3D representation of the scene, opera...

### [Mitigating Data Scarcity for Low-Resource Discourse Classification via Large Language Model-Driven Cross-Lingual Synthetic Generation](http://arxiv.org/abs/2611.39731v1)
_Muhammad Owais Mahmood, Syed Ali Ahmed, Hassaan Muhammad Khan, Bahram Khan Baloch, Muhammad Ibrahim Chhipa_ • 2026-11-29

Urdu discourse-relation classification is limited by the lack of annotated training data. This study examines whether synthetic examples generated by large language models can support the task when Urdu annotations are unavailable. Examples from the English Penn Discourse Treebank 3.0 provide few-shot anchors for ge...

### [Screenshots Are Not State: Transactional Verification and Compilation for GUI Agents](http://arxiv.org/abs/2611.39728v1)
_Richard Abrich_ • 2026-11-29

GUI agents still fail silently on multi-step enterprise tasks, reporting completion when a form was never submitted, a required tab or file was missed, a record was duplicated after a crash, or a policy was violated. Adding a vision-language critic before every step backfires for two structural reasons: small per-st...

### [BanTMedQA: A Multimodal Benchmark for Open-Ended Bangla Medical Question Answering](http://arxiv.org/abs/2611.39723v1)
_Rafid Ahmed, Md. Faiyaz Abdullah Sayeedi, Fariha Anjum Shifa, Mir Sazzat Hossain, Faria Iffat Reshma, +3 more_ • 2026-11-29

Large Language Models (LLMs) now perform strongly on medical licensing exams, but solving multiple-choice questions is very different from helping real patients. This is especially important in low-income countries like Bangladesh where doctor shortages and long waiting times make healthcare difficult to access. AI...

### [CSBench: Evaluating Project-Level System Construction in Computer Science](http://arxiv.org/abs/2611.39717v1)
_Hongli Yu, Huang-ang Gao, Botian Wang, Hanlin Wu, YiFei Wang, +10 more_ • 2026-11-29

While LLM-based coding agents have advanced to repository-scale engineering, existing benchmarks predominantly focus on software maintenance, overlooking the foundational capability of system construction. We introduce CSBench, a benchmark evaluating project-level Spec-to-Code implementation across core computer sci...

### [Rules of Thumb for Decision Models: What Makes Performance Better (or Worse)](http://arxiv.org/abs/2611.39712v1)
_Benjamin Jacob Bodner_ • 2026-11-29

Text-focused typed decision models take a text and a list of options and return a probability for each option, but which changes to a request make them more or less accurate? We screened 60 techniques on TypeSafe's Jev, then re-tested the key ones on 12 datasets (8 public, 4 private) with 8 different decision models...

_snapshot taken at 2026-12-01T04:11:35+00:00_
