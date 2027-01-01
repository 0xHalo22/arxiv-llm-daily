# arxiv LLM daily — 2027-01-01

the 30 most recent papers from cs.CL and cs.AI.

### [Silent Influence: How Minimal Inter-Agent Context Shapes LLM Behavior](http://arxiv.org/abs/2612.51184v1)
_Samarth Raina, Vidhi Bhutani, Raj Milind Taware, Kartik Garg, Amit Dhanda, +3 more_ • 2026-12-31

Language models are increasingly deployed as agents that interact with other agents, raising the possibility that information from prior interactions may shape subsequent behavior. We investigate whether a minimal amount of inter-agent context is sufficient to produce such effects. We use evaluation as a controlled...

### [Sapience: A Hybrid Architecture for Long-Context Reasoning and Continual Learning](http://arxiv.org/abs/2612.51130v1)
_Oliver Zahn_ • 2026-12-31

Frontier models meet long inputs by widening the context window. Complementary learning systems theory predicts that a transformer alone is incomplete: like a neocortex without a hippocampus, one substrate cannot serve both fast episodic recall and slow generalization. In Sapience, a replaceable transformer reader w...

### [LaFree World Model: Label-Free Pretraining for Action-Conditioned JEPA World Models](http://arxiv.org/abs/2612.51122v1)
_Ciem Cornelissen, Sam Leroux, Pieter Simoens_ • 2026-12-31

World models that plan from images usually need an action label for every step of every episode. LaFreeWM needs labels for only a few: it trains a compact encoder and latent dynamics model end to end on unlabeled video and learns real actions afterwards. An inverse model names the change between two frames with a di...

### [Understanding State Tracking in Multimodal LLMs: A Study of Final-State Sufficiency in Graph Reasoning](http://arxiv.org/abs/2612.51117v1)
_Zixiang Xu, Yuyang Peng, Chenxiao Yu, Jiate Li, Yue Zhao_ • 2026-12-31

State tracking asks a model to answer questions about the state that a sequence of updates produces. A multimodal large language model can answer such a question correctly under two orders of the same updates even when the relative likelihood of the correct answer differs between them, which accuracy does not reveal...

### [Modeling Longitudinal Patient States with an EHR World Model](http://arxiv.org/abs/2612.51114v1)
_Zikun Wan, Pengcheng Qiu, Jiaen You, Hanyong Sun, Yanfeng Wang, +4 more_ • 2026-12-31

Medical world models offer a framework for representing evolving patient states and anticipating future clinical outcomes. Longitudinal electronic health records (EHRs) provide a rich foundation for this goal, but their long, irregular event sequences and heterogeneous measurements complicate patient-state modeling....

### [Sign-Symmetric Perturbation Credit for RLVR: Reward-Free Neutrality and Conflict Reasoning Without CoT Grading](http://arxiv.org/abs/2612.51113v1)
_Ziyang Xu, Haitian Zhong, Hao Zhou, Hao Qin, Chenhan Jin, +2 more_ • 2026-12-31

Outcome-supervised reinforcement learning with verifiable rewards (RLVR) improves reasoning without critics, yet uniform credit fails under perturbed premises by conflating prompt-coupled steps with boilerplate and triggering negative-sample entropy explosion, while chain-of-thought (CoT) grading risks obfuscation....

### [Forgetting Is the Easy Part: What Continual Learning Actually Requires, from Corrections to Shared Memory](http://arxiv.org/abs/2612.51103v1)
_Oliver Zahn_ • 2026-12-31

A deployed language model stays fixed, whereas the libraries and facts it was trained on continue to change. We ask what continued training from a store of versioned facts must contain for a model to retain prior knowledge, to learn that a fact has changed, and to apply the change. In our tests, retaining prior know...

### [Scaffolding Compression, Not Latent Composition: Controlled GRPO Token Squeezing on a Variable-Loop Transformer](http://arxiv.org/abs/2612.51096v1)
_Shivesh Rane_ • 2026-12-31

Variable-loop transformers spend test-time compute vertically by repeating a recurrent layer block L times per token, rather than horizontally via longer Chain-of-Thought (CoT) traces. One might expect length-penalized reinforcement learning (RL) to push multi-loop models (L>1) to shift sequential reasoning from tex...

### [Generalization Under Imperfect Geometry: An Empirical Study of LLM-Based Robot Coding Agents](http://arxiv.org/abs/2612.51095v1)
_Qingxiang Zhu, Junjie Lu, Chuheng Zhang, Yaowei Zheng, Chonghan Liu, +1 more_ • 2026-12-31

Code-based robot-use agents (RUAs) have achieved high success rates on manipulation benchmarks ranging from tabletop grasping to complex kitchen tasks. Humans continuously adjust their reach by observing their hands as they approach an object. In contrast, many RUAs rely on grasp points computed from depth measureme...

### [Same Procedure, Different Rules: Continuous Error-Driven Adaptation Across Contexts](http://arxiv.org/abs/2612.51092v1)
_Haozheng Du, Emily Lu, Hangfeng He_ • 2026-12-31

Agents deployed across organizations face a structured stability-plasticity problem. They must reuse common procedures while keeping policy exceptions local, since a repair that works in one organization can violate the rules of another. We introduce the Scoped Error Repair Graph (SERG), a correction layer that uses...

### [Understanding the Principles and Techniques of Efficient LLM Inference](http://arxiv.org/abs/2612.51084v1)
_Zhenyu Wang, Shahriar Nirjon_ • 2026-12-31

On the same phone, a language model can process a prompt faster on the GPU and generate subsequent tokens faster on the CPU. On a server, batch size offers a way to balance aggregate throughput and responsiveness for individual users. We analyze how computation and memory traffic shape large language model (LLM) inf...

### [When Does Scheduling Help? Rules, Fixed Periods and a Learning Agent for Delta-CRDT Synchronization on Battery-Constrained Replicas](http://arxiv.org/abs/2612.51079v1)
_Y. Santhosh Ashish, Ireddi Rakshitha, Yashwanth Devavarapu_ • 2026-12-31

Phones and other battery-powered devices that share data without a dependable network must decide when to send as well as what. Delta-state CRDTs reduce what replicas exchange but leave the timing open. We compare four ways to choose it: immediate synchronization, a fixed period that counts contacts, a rule-based co...

### [PersonalOSWorld: Benchmarking Persistent Personal Agents in Real Computer Environments](http://arxiv.org/abs/2612.51073v1)
_Zheng Jiang, Fang Niu, Deyao Hong, Yong Yan, Houde Qian, +3 more_ • 2026-12-31

AI agents are increasingly expected to act as persistent personal stewards rather than single-episode task solvers, yet existing benchmarks either test history-free single-session GUIs or abstract personal life into text and mock APIs. We introduce PersonalOSWorld, an executable benchmark for evaluating persistent p...

### [Retrieve, Expand, Decide: A Modular Design Framework for Long-Term Memory Access](http://arxiv.org/abs/2612.51072v1)
_Achira Lin, Chao Zhang_ • 2026-12-31

Long-term memory systems have moved well beyond single-step retrieval, yet the retriever remains virtually the only reusable component, leaving strong mechanisms across systems unable to work together. We propose RED, a framework partitioning memory access by consumed inputs and output purpose into three independent...

### [Evolving Physics Simulators via Next-Frame Prediction with Agent Swarms](http://arxiv.org/abs/2612.51061v1)
_Lunjun Zhang, Jimmy Ba_ • 2026-12-31

Humans develop a mechanistic model of the physical world through interpretable theories, and improve them with data using the scientific method. Video world models also improve with data, but store their knowledge in weights rather than verifiable symbolic laws. How can a physics simulator, which expresses such laws...

### [Fighting Goodhart's Law: Measuring Generalization Surprise in AI](http://arxiv.org/abs/2612.51058v1)
_Lexin Zhou, Michel Liao, Ruiyu Wang, Kaiqu Liang, Boyi Wei, +29 more_ • 2026-12-31

AI evaluation shapes users', researchers', and policymakers' expectations of AI systems, yet the evaluation literature often overlooks evaluating AI systems' difficult-to-predict generalization. To address this, we introduce generalization surprise, a metric approximating how surprised people would be by an AI syste...

### [Peacodec: Automatic Compressor Discovery with AI](http://arxiv.org/abs/2612.51042v1)
_Dongyin Hu, Mingmin Zhao_ • 2026-12-31

Scalable learning for AI and sensing poses new challenges for efficient storage and transfer that existing approaches fail to fully address. We present Peacodec, an open-source tool with which AI agents automatically discover compressors. Provided with representative data from a target modality, a rate-fidelity spec...

### [When Does Merging by Language Help? Translated Copies in Multilingual Retrieval Evaluation](http://arxiv.org/abs/2612.51008v1)
_Ahsanul Karim Raiyan, Oishee Debnath, Raiyan Ahmed, Sayed Ashraful Islam Opin, Mohammed Rayyanul Haque, +1 more_ • 2026-12-31

Dense multilingual retrievers often prefer documents in the language of the query, and corrections for this bias are often tested on translated collections, where every language holds a copy of the answer. We ask how much a result on such data depends on the copies. Our probe is a classic baseline without parameters...

### [When Does Prediction Help Planning? A Survey of World Models for Language Agents](http://arxiv.org/abs/2612.51004v1)
_Tusher Bhomik, Soumik Bhattacharjee_ • 2026-12-31

Language agents use world models to anticipate the consequences of actions, plan, and learn policies. It remains unclear how reliably predictive fidelity guides model selection. We classify 126 studies by world model construction, utilization, and application domain. We examine prediction metrics and conduct an expl...

### [SuperMem: Omni-Native Super-Hypergraph Memory for LLM Agents](http://arxiv.org/abs/2612.51000v1)
_Haoran Luo, Yifan Zhu, Mohan Zhu, Kaiwen Xue, Fangyu Hao, +2 more_ • 2026-12-31

Long-term memory lets a frozen large language model (LLM) agent answer from experience beyond its context window, which is increasingly omni-modal: text, images, audio and video. Agent memory has grown from flat stores to hypergraphs and from text to all modalities, yet hypergraph memories index only text, while all...

### [OmniPlex-RL: Context Compaction for Native Omni-Modal Agentic Reinforcement Learning](http://arxiv.org/abs/2612.50992v1)
_Haoran Luo, Shangyang Wu, Ziyue Zhu, Qika Lin, Jiapu Wang, +2 more_ • 2026-12-31

Omni-modal agents answer questions from text corpora, knowledge bases, long documents and audio-video streams, reading their evidence natively as pixels, pages, frames and sound. Existing methods improve what such agents look at with active perception and reinforcement learning (RL) and what they keep with context c...

### [From Pixels to Features: Rethinking Visual Compression for Multimodal Embeddings](http://arxiv.org/abs/2612.50987v1)
_Hongli Wen, Zhinan Xie, Xing Lan, Qinghao Hu, Jian Cheng, +1 more_ • 2026-12-31

Multimodal embedding models encode images, text, and documents into a shared space, but long visual sequences impose substantial encoding costs. Pruning methods that require attention maps, class tokens, or a paired retrieval query restrict compression to particular architectures or input configurations. We analyze...

### [Before Declaring a Winner in LLM Evaluation: The Power Limits of Two Aggregate Scores](http://arxiv.org/abs/2612.50984v1)
_Hongwei Zhang, Xixin Wu, Helen Meng_ • 2026-12-31

When two language models are evaluated on the same benchmark subset, their scores generally do not reveal how often exactly one model succeeds. We quantify how omitting this disagreement count limits the probability of identifying the full-benchmark winner. For a prespecified pair evaluated on a uniform sample drawn...

### [Allowable Heating Ratio: A Measurable Criterion for the Reentry Corridor of Reusable Spacecraft](http://arxiv.org/abs/2612.50978v1)
_Hao Sun, Honghao Yue_ • 2026-12-31

A spacecraft returning from orbit must stay within a reentry corridor, and limits on heating and load set its lower boundary. The corridor is usually drawn for new tiles. A tile that has flown has spent part of its life, and its surface may have changed so that the same flow heats it more. This paper defines the all...

### [Robust-RSI: Fault Repair in Autonomous Model Training for Recursive Self-Improvement](http://arxiv.org/abs/2612.50976v1)
_Zeyi Chen, Enqi Cai, Weifan Yu, Zihan Ding, Lejun Zhang, +9 more_ • 2026-12-31

Autonomous model training offers a promising path toward recursive self-improvement (RSI). As agents train stronger models, the training pipelines behind them become the foundation for subsequent rounds, carrying forward any unnoticed faults. Does optimizing for model performance also lead agents to correct faults i...

### [Physical RSI Gym: An Evaluation Framework for Physical Recursive-Self-Improvement](http://arxiv.org/abs/2612.50975v1)
_Fan Yang, Junsong Wu, Yihui Cai, Chenyang Fu, Ruiyuan Zhang, +14 more_ • 2026-12-31

Recent advances in physical recursive self-improvement (RSI) have demonstrated the potential of robot-use agent (RUA) to improve autonomously through physical interaction. However, systematic evaluation remains challenging because existing methods typically rely on their own frameworks. Moreover, prior evaluations p...

### [Learning What to Improve: Group-Level Gap Detection for Self-Evolving Agents](http://arxiv.org/abs/2612.50973v1)
_Florin Cuconasu, Kwei-Herng Lai, Mohammad Alqudah_ • 2026-12-31

Self-evolving agents update themselves from experience, but doing so presupposes a signal (e.g., a reward, test, or evaluator) that already states what the agent should improve. This signal is harder to obtain when an agent serves a group rather than a single user: evidence for a shortfall is often distributed acros...

### [Decision Boundaries and Selective Risk in Reasoning Verification](http://arxiv.org/abs/2612.50972v1)
_Haitian Zhong, Ziyang Xu_ • 2026-12-31

A reasoning verifier may confidently reject a correct proof even when it ranks every correct proof above every flawed one. We study policies that defer verdicts nearest a score threshold and trust both tails. Moving the threshold changes which verdicts are wrong and when errors enter the risk-coverage curve. At a sm...

### [Tangra: Adaptive Bidirectional Activation Compression for Attention-FFN Disaggregated MoE Serving](http://arxiv.org/abs/2612.50965v1)
_Johnson Umeike, Lindsey Song, Shubh Sharma, Bahar Asgari_ • 2026-12-31

Attention-FFN disaggregation (AFD) serves mixture-of-experts (MoE) models by partitioning attention and feed-forward network (FFN) execution onto separate GPU pools. In every MoE layer, activations traverse the network to the FFN pool, and expert outputs return. Most prior activation-compression schemes either compr...

### [Cut without warning: long inputs erase safety rules in local language model programs](http://arxiv.org/abs/2612.50961v1)
_Stanley Nwakamma_ • 2026-12-31

Developers who run language models locally put their safety rules in the system prompt, at the start of the input. When the input is longer than the context window, some programs cut the start off and answer anyway. We test what six local programs do with an overlong prompt, and measure what the cut does to rule fol...

_snapshot taken at 2027-01-01T20:59:45+00:00_
