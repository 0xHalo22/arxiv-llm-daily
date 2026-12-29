# arxiv LLM daily — 2026-12-29

the 30 most recent papers from cs.CL and cs.AI.

### [Reelvolve: Recursively Self-Evolving Code-Video Agents](http://arxiv.org/abs/2612.45391v1)
_Merrick Lei, Yujia Zhang, Longbin Ji, Kaifei Wang, Xiaodi Li, +3 more_ • 2026-12-28

Code-video agents use 3D programs to stage scenes and render proxy videos that guide video foundation models. However, collaboration between code and video models still faces the dual challenges of under-following and over-following. The generated video may deviate from the interaction timing specified in code while...

### [LexA: Scaling Language Model Adaptation Beyond GPU Memory](http://arxiv.org/abs/2612.45385v1)
_Woomin Song, JB Kim, Daewon Choi, Saket Dingliwal, Jinwoo Shin, +1 more_ • 2026-12-28

Parameter-efficient fine-tuning (PEFT) enables adaptation of pretrained language models, but scaling trainable capacity typically increases GPU memory costs. We introduce LexA, a CPU-backed lexical adapter that scales post-training capacity through a CPU-resident embedding bank coupled with a compact GPU-resident mo...

### [Beyond Benchmark Scores: A Paired Audit of Acceptance and Correctness After Fine-Tuning Small Language Models](http://arxiv.org/abs/2612.45380v1)
_Kinga Tshering, Sumon Das, Shahriyar Zaman Ridoy, Md. Samiul Alim, Azmine Toushik Wasi, +2 more_ • 2026-12-28

Fine-tuning can raise a benchmark score while lowering answer accuracy: on GSM8K, supervised fine-tuning (SFT) of Gemma 2 2B raises joint success, the share of responses that the evaluator both accepts and marks correct, by 9.11 percentage points, yet lowers extracted-answer accuracy by 10.89 points on the same ques...

### [Trading Off Autonomy and Learning with Adaptive LLM Cascades](http://arxiv.org/abs/2612.45373v1)
_Yilun Hua, Yoav Artzi_ • 2026-12-28

We present an adaptive system where two models, a large teacher and a small student, form a cascade in an online deployment scenario. As the queries stream in, a router decides whether the teacher model is needed for each query. We continually update the router and distill from the stronger, larger model to the smal...

### [RISTO and Intraday Context: Factored Order Book Tokenization and Session Memory for Predicting Limit Order Book Mid-Price Direction](http://arxiv.org/abs/2612.45357v1)
_Jeremias Shadbolt, Henri Hansen, Juho Kanniainen_ • 2026-12-28

We study two aspects of predicting mid-price direction from limit order book (LOB) events: input representation and temporal modeling. We evaluate discrimination, discrimination by confidence, calibration, and inference latency on 94 days of LOBSTER data for AAPL, TSLA, and NVDA. To isolate the representation, we fi...

### [DSparse: Long-Context KV Retrieval for Parallel Speculative Decoding](http://arxiv.org/abs/2612.45354v1)
_Jiakun Fan, Min Xiao, Jiahao Liu, Zhichao Liu, Neiwen Ling, +3 more_ • 2026-12-28

Parallel speculative drafters condition on target hidden states to propose multiple tokens in a single forward pass. As sequences grow longer, caching and attending to the full history of hidden states becomes increasingly expensive. Restricting the drafter to a local window bounds both costs but can exclude earlier...

### [SWWC-BNF: A Computable Six-Writings Formalism for Chinese Word-Level Morphology, from In-Context Learning to Fine-Tuned Internalization in LLMs](http://arxiv.org/abs/2612.45349v1)
_Li Weigang, Felipe Ofugi Hara, Ana Sofia Schweizer Silvestre, Jaqueline Vasconcelos Braga, Claudio Reis Rodrigues, +1 more_ • 2026-12-28

Large language models (LLMs) read Chinese compounds as subword tokens, leaving the relation between characters implicit: jisuan 'to calculate' and suanji 'to scheme' share their characters but not their structure. SWWC-BNF (Six-Writings Word Coding in Backus-Naur Form) makes this structure explicit, writing each com...

### [CodeWorld-Bench: Evaluating Code-to-Video Pipelines from Scene Construction to Video Synthesis](http://arxiv.org/abs/2612.45348v1)
_Yunqiao Yang, Yuhao Liu, Jiale Yuan, Rongjin Guo, Dong Liang, +6 more_ • 2026-12-28

In code-to-video generation, a coding agent writes a scene program whose rendering guides video synthesis. Providing a reference animation lets us test how well a generator follows a plan, but creating that plan is itself part of the task. To evaluate the full pipeline, we introduce CodeWorld-Bench, which pairs reco...

### [Constant Share: Compute-Optimal Recursive Self-Improvement](http://arxiv.org/abs/2612.45343v1)
_Erfan Darzi, Aliasghar Pourghani, Shahab Rahimirad, Sheng He_ • 2026-12-28

Self-improving AI systems rewrite their own prompts, code and agents, yet there is no principled answer to when to stop improving and start deployment. Both draw on one total budget of model calls. Across hundreds of logged runs of prompt optimizers, GEPA and HyperAgents, running self-improvement to completion (the...

### [RoPE-Filter: Identifying Long-Range Dependencies for Long-Context Data Selection](http://arxiv.org/abs/2612.45342v1)
_Suyu Zhang, Pengtao Ma, Jinlin Yu, Junhao Feng, Yakun Hu, +5 more_ • 2026-12-28

Long-context modeling is a core capability of large language models. Continued pretraining on long-context data is a standard approach for extending model context windows. Effective long-context extension requires data with strong long-range dependencies, but simply increasing the length of training sequences does n...

### [When a Phonological Deficit Becomes Dyslexia: Grain Size as Cost Minimization Across Orthographies](http://arxiv.org/abs/2612.45337v1)
_Adam Y. Shavit_ • 2026-12-28

The same phonological deficit may lead to dyslexia in one writing system but not another. The granularity-and-transparency hypothesis predicts this from the size of written units and how consistently they map to sounds. We formalize this account as a cost readers minimize by choosing a grain size, the unit size used...

### [Probabilistic Reasoning Over Visual Evidence for Compositional VQA](http://arxiv.org/abs/2612.45335v1)
_Maxwell Nickell, Zhi Tu, Jimson Huang, Tianyi Zhang_ • 2026-12-28

Training-free compositional methods answer visual questions by chaining pretrained vision and language models to collect intermediate evidence and compose answers. Methods that execute a program to answer a question make hard decisions on each perception, discarding its uncertainty, while methods that keep perceptio...

### [Don't Let the Agent Choose the Evidence: AgentBounds for Preventing Out-of-Scope Actions](http://arxiv.org/abs/2612.45306v1)
_Sabrine Ennaji, Daria Smirnova, Maddie Gibbons, Peter Garraghan_ • 2026-12-28

LLM agents may execute out-of-scope actions: tool calls permitted at the capability level but violating task-specific authorization constraints, whether induced by adversarial manipulation or spontaneous overreach. Policy guards may rely on evidence selected by the agent itself. When this evidence is incomplete or s...

### [Q-PAIR: Questions as Predictions for Acquiring and Integrating Relational Evidence in Symbolic World Models](http://arxiv.org/abs/2612.45303v1)
_Aniruddha Chattopadhyay, Ashraf Abdul-Muumin, Kaushik Roy_ • 2026-12-28

In multi-hop question answering, an agent must combine facts from different passages to answer a user's question. As the agent builds a world model from these passages, its predictions can influence which facts it records. Greater agreement between predictions and recorded facts may therefore reflect better anticipa...

### [Memory Is Not Enough: Multi-Axis Utilization of Long-Term Memory in LLMs](http://arxiv.org/abs/2612.45291v1)
_Ivaxi Sheth, Padmanabh Pande, Diana Maria Avram, Hugo D Lopes, Mugurel-Ionut Andreica_ • 2026-12-28

Conversational assistants built on large language models (LLMs) store memories from past interactions to personalize their responses. Managing this memory involves four stages: addition, update, retrieval, and utilization. Most prior work focuses on the first three stages. The fourth stage, utilization, where the mo...

### [The Cost of Autonomy for AI Agents with Hidden Errors](http://arxiv.org/abs/2612.45280v1)
_Kavya Saluja, Ehsan Aghazadeh, Hossein Pishro-Nik_ • 2026-12-28

AI agents are starting to make many decisions on their own, such as approving payments or changing bookings, and they often get no sign when a decision is wrong. We ask how such an agent can act on its own and still guarantee, with high probability, that the total harm of its mistakes stays below a budget at all tim...

### [Decorum: Rule Evolution in Multi-Agent Forums](http://arxiv.org/abs/2612.45269v1)
_Anthony Baez, Max Holschneider, Tawab Safi_ • 2026-12-28

Recent work has found that teams of LLM agents can far outperform single agents at a wide range of tasks, yet it remains unclear what is the optimal way to organize these teams of agents. Automated multi-agent system design aims to resolve such challenges by searching over possible organizational structures and agen...

### [An $H$-space structure on $S^7$ in homotopy type theory](http://arxiv.org/abs/2612.45268v1)
_Perry Hart_ • 2026-12-28

We describe a successful autoformalization of an untruncated $H$-space structure on $S^7$ in the setting of agda-unimath, a major library of formal proofs in homotopy type theory.

### [LARGE-TRE: Robot Task Planning with Behavior Trees through Large Language Model Fine-Tuning and Genetic Programming](http://arxiv.org/abs/2612.45266v1)
_Azizjon Kobilov, Peizhuo Yu, Jianglin Lan_ • 2026-12-28

Autonomous robots operating in unpredictable environments need to generate effective task plans quickly. However, automatically producing high-quality plans for complex tasks remains challenging. This paper presents LARGE-TRE, a framework that combines a large language model (LLM) and genetic programming (GP) to gen...

### [SinhalaLM: A Compute-Efficient Language Model Trained from Scratch for Sinhala](http://arxiv.org/abs/2612.45263v1)
_Chamara Vishwajith, Kalupahana Liyanage Kushan Sudheera, Dineth Jayakody_ • 2026-12-28

Mainstream multilingual Large Language Models (LLMs) still offer limited support for low-resource languages such as Sinhala. We present SinhalaLM, a 32.85M-parameter decoder-only language model trained from scratch on a Sinhala corpus using a compute-aware sizing heuristic. We compare it, under a matched protocol, w...

### [EvilBench:Benchmarking Autonomous Red-Team Agents on Real-World Business Consequences](http://arxiv.org/abs/2612.45258v1)
_Xinping Lei, Kefan Yu, Jiajun Shi, Enlin Zhu, Yibo Tan, +18 more_ • 2026-12-28

Can autonomous red-team agents translate technical compromise into concrete business consequences? An agent may modify a supplier's bank details yet fail to redirect a single payment because it misunderstands the organization's settlement rules. Achieving such outcomes requires joint reasoning about technical depend...

### [Millisecond Retrieval, Second-Scale Answers: Measuring and Reducing Latency in Hybrid Document-Tabular RAG](http://arxiv.org/abs/2612.45247v1)
_Marawan Yakout, Tannistha Maiti_ • 2026-12-28

We measure where the response time of a hybrid retrieval-augmented generation (RAG) system goes, and reduce it. Moqtarineen, whose name means coupled or linked together in Arabic, is a high-performance Rust engine that routes each question to vector retrieval, to SQL analytics behind a pluggable backend, or to both,...

### [OmniRUA: A Unified Model for Real-Time and Full-Duplex Robot-Use Agents](http://arxiv.org/abs/2612.45239v1)
_Yixiang Zhu, Chenxi Xu, Jiangtao Xu, Yonghan Jiang, Ruilong Wu, +2 more_ • 2026-12-28

Multimodal foundation models still operate in a stop-and-wait, half-duplex cycle, staying blind and deaf between requests. Chaining separate speech, vision, and planning models fragments shared context and compounds noisy transcription errors, whereas running every layer on every frame is too slow and grows key-valu...

### [Reinforcement Learning for Diffusion LLMs via Energy-Based Gibbs Alignment](http://arxiv.org/abs/2612.45238v1)
_Yijia Fan, Jing Yang, Mingyu Liu, Kaitong Cai, Jian Wang, +2 more_ • 2026-12-28

Diffusion Large Language Models (dLLMs) have emerged as a promising non-autoregressive paradigm for text generation, offering parallel decoding and bidirectional context modeling. However, aligning dLLMs with reinforcement learning (RL) remains a significant challenge, as the marginal likelihood of sequences in mask...

### [SolidGeoGen: Advancing Multimodal Solid-Geometry and Spatial Reasoning through Verifiable Symbolic Generation](http://arxiv.org/abs/2612.45237v1)
_Peijie Wang, Ming-Liang Zhang, Yinggao Wang, Jun Cao, Zhong-Zhi Li, +5 more_ • 2026-12-28

Solid geometry requires multimodal large language models (MLLMs) to jointly interpret 3D structures and perform mathematical and spatial reasoning, yet high-quality data with aligned diagrams and verifiable solutions remains scarce. Existing data-generation methods focus primarily on plane geometry, while solid-geom...

### [The Hate Detection Suite: A Dataset, Classifiers, Prompts, and API for Antisemitism Detection Online](http://arxiv.org/abs/2612.45229v1)
_Adam Lehavi_ • 2026-12-28

Detecting hate speech is necessary for understanding social attitudes and extremification, countering misinformation and terrorist content, and informing policy and model construction. Proper detection requires both datasets and classifiers. Datasets are needed to study observed subcategories and stereotypes online,...

### [GreenEdge: A Modular Platform for Environmental Data Collection and NDVI Edge Inferencing](http://arxiv.org/abs/2612.45225v1)
_Parikshit Singh Rathore, Simone Mora, Punit Rathore_ • 2026-12-28

The Normalized Difference Vegetation Index (NDVI) is widely used to assess vegetation density and health, often in combination with environmental parameters such as ambient temperature and air quality. However, developing scalable, ground-based NDVI sensing systems remains challenging due to the integration of multi...

### [SteMy: Designing Agentic AI to Support Biology Lab Workflows](http://arxiv.org/abs/2612.45214v1)
_Enson Zheng, Yifei Qi, Winston La, Camryn Blum, Olivia Jezior, +8 more_ • 2026-12-28

Agentic AI is increasingly capable of supporting scientific work, yet how such agents should fit the situated, longitudinal, and physically constrained nature of laboratory research remains unclear. Through 10 months of embedded observation and co-design with eight stem cell researchers, we identified challenges in...

### [Does Reasoning Improve Multilingual Factual Accuracy in LLMs? Evidence from Indic Languages](http://arxiv.org/abs/2612.45210v1)
_Raviraj Joshi_ • 2026-12-28

Large language models (LLMs) are often less accurate on factual questions outside English. We examine whether inference-time reasoning narrows this gap using IndicQuest-v2, a parallel benchmark of 3,471 questions in English and 19 Indic languages. We evaluate 18 models spanning open-weight and closed-source systems....

### [Separating Deterministic and Probabilistic Tool Calls: Enforced Controls for Agentic Systems in Model-Risk-Regulated Environments](http://arxiv.org/abs/2612.45209v1)
_Gopi Balasingam_ • 2026-12-28

Agent frameworks let large language models (LLMs) write, select and execute code, so a probabilistic component performs work that regulated settings require to be reproducible and validated. Weproposeanarchitectureinwhichthemodelneverperformsregulateddeterministic work: it proposes a plan of registered tool identifi...

_snapshot taken at 2026-12-29T20:56:59+00:00_
