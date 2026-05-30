# Emotion + LLM Papers

_332 papers from arxiv (cs.AI / cs.CL / cs.LG / cs.MA, 2025-01 to 2026-05). Auto-filtered for emotion-related work involving language models. Categories are first-match._

## Summary

- **emotion-representations** (42): Internal emotion encoding in LLMs: probing, neurons, vectors, latent structure.
- **emotion-prompting-effects** (25): How emotional framing / stimuli in prompts change LLM behavior.
- **emotion-in-agents** (30): Explicit emotion state in LLM agents, social simulation, multi-agent settings.
- **empathetic-dialogue** (46): Empathetic response generation, support chatbots, dialogue with empathy.
- **emotion-injection** (15): Controllable / conditioned emotion in LLM output, persona-driven affect.
- **eq-benchmarks** (14): Emotional intelligence / EQ / theory-of-mind benchmarks for LLMs.
- **emotion-analysis** (79): LLMs as tools for analyzing emotion / sentiment / affect in text.
- **safety-emotion** (10): Emotion-based attacks, backdoors, safety alignment with emotional content.
- **applications** (10): Domain applications: mental health, education, customer service, healthcare.
- **other** (61): Emotion+LLM but didn't fit other buckets.

## emotion-representations (42)

_Internal emotion encoding in LLMs: probing, neurons, vectors, latent structure._

- [2026/05] **ENPMR-Bench: Benchmarking Proactive Memory Retrieval for Emotional Support Agents** *arXiv* [[paper](https://arxiv.org/abs/2605.27240)]
  <sub>Memory-augmented language agents are increasingly deployed in affective applications such as emotional support, where understanding and responding to users' latent emotional needs is critical. However, existing research…</sub>
- [2026/05] **EmoMind: Decoding Affective Captions from Human Brain fMRI** *arXiv* [[paper](https://arxiv.org/abs/2605.16739)]
  <sub>Decoding visual experience from brain activity has advanced substantially, but cur- rent brain-to-text systems largely recover semantic content while discarding affect. Additionally, language models can generate emotiona…</sub>
- [2026/05] **A Hormone-inspired Emotion Layer for Transformer language models (HELT)** *arXiv* [[paper](https://arxiv.org/abs/2605.13858)]
  <sub>Large Language Models have demonstrated remarkable capabilities in generating contextually relevant and grammatically correct text. However, they fundamentally lack the ability to process and respond to emotional context…</sub>
- [2026/05] **Multimodal Hidden Markov Models for Persistent Emotional State Tracking** *arXiv* [[paper](https://arxiv.org/abs/2605.12838)]
  <sub>Tracking an interpretable emotional arc of a conversation via the sentiment of individual utterances processed as a whole is central to both understanding and guiding communication in applied, especially clinical, conver…</sub>
- [2026/05] **When Emotion Becomes Trigger: Emotion-style dynamic Backdoor Attack Parasitising Large Language Models** *arXiv* [[paper](https://arxiv.org/abs/2605.11612)]
  <sub>Backdoor vulnerabilities widely exist in the fine-tuning of large language models(LLMs). Most backdoor poisoning methods operate mainly at the token level and lack deeper semantic manipulation, which limits stealthiness.…</sub>
- [2026/05] **The Echo Amplifies the Knowledge: Somatic Marker Analogues in Language Models via Emotion Vector Re-Injection** *arXiv* [[paper](https://arxiv.org/abs/2605.08611)]
  <sub>Current language model memory systems store what happened but not how it felt. This distinction -- between semantic memory (knowing about a past event) and episodic memory (re-experiencing it) -- was identified by Tulvin…</sub>
- [2026/05] **Fuzzy Fingerprinting Encoder Pre-trained Language Models for Emotion Recognition in Conversations: Human Assessment and Validity Study** *arXiv* [[paper](https://arxiv.org/abs/2605.02665)]
  <sub>In Emotion Recognition in Conversations (ERC), model decisions should align with nuanced human perception and ideally provide insights on the classification process. Standard encoder pre-trained language models (PLMs) ar…</sub>
- [2026/04] **From Syntax to Emotion: A Mechanistic Analysis of Emotion Inference in LLMs** *arXiv* [[paper](https://arxiv.org/abs/2604.25866)]
  <sub>Large language models (LLMs) are increasingly used in emotionally sensitive human-AI applications, yet little is known about how emotion recognition is internally represented. In this work, we investigate the internal me…</sub>
- [2026/04] **AIPsy-Affect: A Keyword-Free Clinical Stimulus Battery for Mechanistic Interpretability of Emotion in Language Models** *arXiv* [[paper](https://arxiv.org/abs/2604.23719)]
  <sub>Mechanistic interpretability research on emotion in large language models -- linear probing, activation patching, sparse autoencoder (SAE) feature analysis, causal ablation, steering vector extraction -- depends on stimu…</sub>
- [2026/04] **Are Emotion and Rhetoric Neurons in LLM? Neuron Recognition and Adaptive Masking for Emotion-Rhetoric Prediction Steering** *arXiv* [[paper](https://arxiv.org/abs/2604.17255)]
  <sub>Accurate comprehension and controllable generation of emotion and rhetoric are pivotal for enhancing the reasoning capabilities of large language models (LLMs). Existing studies mostly rely on external optimizations, lac…</sub>
- [2026/04] **Functional Emotions or Situational Contexts? A Discriminating Test from the Mythos Preview System Card** *arXiv* [[paper](https://arxiv.org/abs/2604.13466)]
  <sub>The Claude Mythos Preview system card deploys emotion vectors, sparse autoencoder (SAE) features, and activation verbalisers to study model internals during misaligned behaviour. The two primary toolkits are not jointly…</sub>
- [2026/04] **Shared Emotion Geometry Across Small Language Models: A Cross-Architecture Study of Representation, Behavior, and Methodological Confounds** *arXiv* [[paper](https://arxiv.org/abs/2604.11050)]
  <sub>We extract 21-emotion vector sets from twelve small language models (six architectures x base/instruct, 1B-8B parameters) under a unified comprehension-mode pipeline at fp16 precision, and compare the resulting geometrie…</sub>
- [2026/04] **Emotion Concepts and their Function in a Large Language Model** *arXiv* [[paper](https://arxiv.org/abs/2604.07729)]
  <sub>Large language models (LLMs) sometimes appear to exhibit emotional reactions. We investigate why this is the case in Claude Sonnet 4.5 and explore implications for alignment-relevant behavior. We find internal representa…</sub>
- [2026/04] **Latent Structure of Affective Representations in Large Language Models** *arXiv* [[paper](https://arxiv.org/abs/2604.07382)]
  <sub>The geometric structure of latent representations in large language models (LLMs) is an active area of research, driven in part by its implications for model transparency and AI safety. Existing literature has focused ma…</sub>
- [2026/04] **Extracting and Steering Emotion Representations in Small Language Models: A Methodological Comparison** *arXiv* [[paper](https://arxiv.org/abs/2604.04064)]
  <sub>Small language models (SLMs) in the 100M-10B parameter range increasingly power production systems, yet whether they possess the internal emotion representations recently discovered in frontier models remains unknown. We…</sub>
- [2026/04] **Emotion Entanglement and Bayesian Inference for Multi-Dimensional Emotion Understanding** *arXiv* [[paper](https://arxiv.org/abs/2604.00819)]
  <sub>Understanding emotions in natural language is inherently a multi-dimensional reasoning problem, where multiple affective signals interact through context, interpersonal relations, and situational cues. However, most exis…</sub>
- [2026/04] **How Emotion Shapes the Behavior of LLMs and Agents: A Mechanistic Study** *arXiv* [[paper](https://arxiv.org/abs/2604.00005)]
  <sub>Emotion plays an important role in human cognition and performance. Motivated by this, we investigate whether analogous emotional signals can shape the behavior of large language models (LLMs) and agents. Existing emotio…</sub>
- [2026/03] **Whether, Not Which: Mechanistic Interpretability Reveals Dissociable Affect Reception and Emotion Categorization in LLMs** *arXiv* [[paper](https://arxiv.org/abs/2603.22295)]
  <sub>Large language models appear to develop internal representations of emotion -- "emotion circuits," "emotion neurons," and structured emotional manifolds have been reported across multiple model families. But every study…</sub>
- [2026/03] **Neuron-Level Emotion Control in Speech-Generative Large Audio-Language Models** *arXiv* [[paper](https://arxiv.org/abs/2603.17231)]
  <sub>Large audio-language models (LALMs) can produce expressive speech, yet reliable emotion control remains elusive: conversions often miss the target affect and may degrade linguistic fidelity through refusals, hallucinatio…</sub>
- [2026/03] **On the Emotion Understanding of Synthesized Speech** *arXiv* [[paper](https://arxiv.org/abs/2603.16483)]
  <sub>Emotion is a core paralinguistic feature in voice interaction. It is widely believed that emotion understanding models learn fundamental representations that transfer to synthesized speech, making emotion understanding r…</sub>
- [2026/03] **Follow the Clues, Frame the Truth: Hybrid-evidential Deductive Reasoning in Open-Vocabulary Multimodal Emotion Recognition** *arXiv* [[paper](https://arxiv.org/abs/2603.16463)]
  <sub>Open-Vocabulary Multimodal Emotion Recognition (OV-MER) is inherently challenging due to the ambiguity of equivocal multimodal cues, which often stem from distinct unobserved situational dynamics. While Multimodal Large…</sub>
- [2026/03] **Emotion is Not Just a Label: Latent Emotional Factors in LLM Processing** *arXiv* [[paper](https://arxiv.org/abs/2603.09205)]
  <sub>Large language models are routinely deployed on text that varies widely in emotional tone, yet their reasoning behavior is typically evaluated without accounting for emotion as a source of representational variation. Pri…</sub>
- [2026/02] **ADEPT: RL-Aligned Agentic Decoding of Emotion via Evidence Probing Tools -- From Consensus Learning to Ambiguity-Driven Emotion Reasoning** *arXiv* [[paper](https://arxiv.org/abs/2602.12714)]
  <sub>Speech Large Language Models (SLLMs) enable high-level emotion reasoning but often produce ungrounded, text-biased judgments without verifiable acoustic evidence. In contrast, self-supervised speech encoders such as WavL…</sub>
- [2026/02] **VowelPrompt: Hearing Speech Emotions from Text via Vowel-level Prosodic Augmentation** *ICLR 2026 Poster* [[paper](https://arxiv.org/abs/2602.06270)]
  <sub>Emotion recognition in speech presents a complex multimodal challenge, requiring comprehension of both linguistic content and vocal expressivity, particularly prosodic features such as fundamental frequency, intensity, a…</sub>
- [2026/02] **Happy Young Women, Grumpy Old Men? Emotion-Driven Demographic Biases in Synthetic Face Generation** *arXiv* [[paper](https://arxiv.org/abs/2602.00032)]
  <sub>Synthetic face generation has rapidly advanced with the emergence of text-to-image (T2I) and of multimodal large language models, enabling high-fidelity image production from natural-language prompts. Despite the widespr…</sub>
- [2026/01] **ES4R: Speech Encoding Based on Prepositive Affective Modeling for Empathetic Response Generation** *arXiv* [[paper](https://arxiv.org/abs/2601.16225)]
  <sub>Empathetic speech dialogue requires not only understanding linguistic content but also perceiving rich paralinguistic information such as prosody, tone, and emotional intensity for affective understandings. Existing spee…</sub>
- [2026/01] **Mikasa: A Character-Driven Emotional AI Companion Inspired by Japanese Oshi Culture** *arXiv* [[paper](https://arxiv.org/abs/2601.09208)]
  <sub>Recent progress in large language models and multimodal interaction has made it possible to develop AI companions that can have fluent and emotionally expressive conversations. However, many of these systems have problem…</sub>
- [2026/01] **E^2-LLM: Bridging Neural Signals and Interpretable Affective Analysis** *arXiv* [[paper](https://arxiv.org/abs/2601.07877)]
  <sub>Emotion recognition from electroencephalography (EEG) signals remains challenging due to high inter-subject variability, limited labeled data, and the lack of interpretable reasoning in existing approaches. While recent…</sub>
- [2026/01] **Are Emotions Arranged in a Circle? Geometric Analysis of Emotion Representations via Hyperspherical Contrastive Learning** *arXiv* [[paper](https://arxiv.org/abs/2601.06575)]
  <sub>Psychological research has long utilized circumplex models to structure emotions, placing similar emotions adjacently and opposing ones diagonally. Although frequently used to interpret deep learning representations, the…</sub>
- [2026/01] **Discovering and Causally Validating Emotion-Sensitive Neurons in Large Audio-Language Models** *arXiv* [[paper](https://arxiv.org/abs/2601.03115)]
  <sub>Emotion is a central dimension of spoken communication, yet, we still lack a mechanistic account of how modern large audio-language models (LALMs) encode it internally. We present the first neuron-level interpretability…</sub>
- [2025/12] **Kardia-R1: Unleashing LLMs to Reason toward Understanding and Empathy for Emotional Support via Rubric-as-Judge Reinforcement Learning** *arXiv* [[paper](https://arxiv.org/abs/2512.01282)]
  <sub>As web platforms evolve towards greater personalization and emotional complexity, conversational agents must transcend superficial empathy to demonstrate identity-aware emotional reasoning. However, existing systems face…</sub>
- [2025/11] **An Interpretability-Guided Framework for Responsible Synthetic Data Generation in Emotional Text** *arXiv* [[paper](https://arxiv.org/abs/2511.16132)]
  <sub>Emotion recognition from social media is critical for understanding public sentiment, but accessing training data has become prohibitively expensive due to escalating API costs and platform restrictions. We introduce an…</sub>
- [2025/10] **Do LLMs "Feel"? Emotion Circuits Discovery and Control** *arXiv* [[paper](https://arxiv.org/abs/2510.11328)]
  <sub>As the demand for emotional intelligence in large language models (LLMs) grows, a key challenge lies in understanding the internal mechanisms that give rise to emotional expression and in controlling emotions in generate…</sub>
- [2025/10] **GREAT: Generalizable Backdoor Attacks in RLHF via Emotion-Aware Trigger Synthesis** *arXiv* [[paper](https://arxiv.org/abs/2510.09260)]
  <sub>Recent work has shown that RLHF is highly susceptible to backdoor attacks, poisoning schemes that inject malicious triggers in preference data. However, existing methods often rely on static, rare-token-based triggers, l…</sub>
- [2025/10] **Decoding Emotion in the Deep: A Systematic Study of How LLMs Represent, Retain, and Express Emotion** *arXiv* [[paper](https://arxiv.org/abs/2510.04064)]
  <sub>Large Language Models (LLMs) are increasingly expected to navigate the nuances of human emotion. While research confirms that LLMs can simulate emotional intelligence, their internal emotional mechanisms remain largely u…</sub>
- [2025/09] **Bridging the behavior-neural gap: A multimodal AI reveals the brain's geometry of emotion more accurately than human self-reports** *arXiv* [[paper](https://arxiv.org/abs/2509.24298)]
  <sub>The ability to represent emotion plays a significant role in human cognition and social interaction, yet the high-dimensional geometry of this affective space and its neural underpinnings remain debated. A key challenge,…</sub>
- [2025/07] **Coordinate Heart System: A Geometric Framework for Emotion Representation** *arXiv* [[paper](https://arxiv.org/abs/2507.14593)]
  <sub>This paper presents the Coordinate Heart System (CHS), a geometric framework for emotion representation in artificial intelligence applications. We position eight core emotions as coordinates on a unit circle, enabling m…</sub>
- [2025/06] **AI shares emotion with humans across languages and cultures** *arXiv* [[paper](https://arxiv.org/abs/2506.13978)]
  <sub>Effective and safe human-machine collaboration requires the regulated and meaningful exchange of emotions between humans and artificial intelligence (AI). Current AI systems based on large language models (LLMs) can prov…</sub>
- [2025/06] **Representation Decomposition for Learning Similarity and Contrastness Across Modalities for Affective Computing** *arXiv* [[paper](https://arxiv.org/abs/2506.07086)]
  <sub>Multi-modal affective computing aims to automatically recognize and interpret human attitudes from diverse data sources such as images and text, thereby enhancing human-computer interaction and emotion understanding. Exi…</sub>
- [2025/03] **Prompt Sentiment: The Catalyst for LLM Change** *Proceedings of the 2025 9th International Conference on Advances in Artificial Intelligence 2025* [[paper](https://arxiv.org/abs/2503.13510)]
  <sub>The rise of large language models (LLMs) has revolutionized natural language processing (NLP), yet the influence of prompt sentiment, a latent affective characteristic of input text, remains underexplored. This study sys…</sub>
- [2025/03] **ECG-EmotionNet: Nested Mixture of Expert (NMoE) Adaptation of ECG-Foundation Model for Driver Emotion Recognition** *Annual International Conference of the IEEE Engineering in Medicine and Biology Society 2025* [[paper](https://arxiv.org/abs/2503.01750)]
  <sub>Driver emotion recognition plays a crucial role in driver monitoring systems, enhancing human-autonomy interactions and the trustworthiness of Autonomous Driving (AD). Various physiological and behavioural modalities hav…</sub>
- [2025/01] **Evaluating Large Language Models Against Human Annotators in Latent Content Analysis: Sentiment, Political Leaning, Emotional Intensity, and Sarcasm** *arXiv* [[paper](https://arxiv.org/abs/2501.02532)]
  <sub>In the era of rapid digital communication, vast amounts of textual data are generated daily, demanding efficient methods for latent content analysis to extract meaningful insights. Large Language Models (LLMs) offer pote…</sub>

## emotion-prompting-effects (25)

_How emotional framing / stimuli in prompts change LLM behavior._

- [2026/05] **ExTax: Explainable Disinformation Detection via Persuasion, Emotion, and Narrative Role Taxonomies** *arXiv* [[paper](https://arxiv.org/abs/2605.27045)]
  <sub>The democratization of LLMs has accelerated the generation and circulation of highly fluent disinformation, making traditional syntax-semantic verification increasingly insufficient. Such deception rarely relies solely o…</sub>
- [2026/05] **Interpreting and Enhancing Emotional Circuits in Large Vision-Language Models via Cross-Modal Information Flow** *arXiv* [[paper](https://arxiv.org/abs/2605.21980)]
  <sub>Large Vision-Language Models (LVLMs) represent a significant leap towards empathetic agents, demonstrating remarkable capabilities in emotion understanding. However, the internal mechanisms governing how LVLMs translate…</sub>
- [2026/05] **Under Pressure: Emotional Framing Induces Measurable Behavioral Shifts and Structured Internal Geometry in Small Language Models** *arXiv* [[paper](https://arxiv.org/abs/2605.20202)]
  <sub>I study whether emotionally framed evaluation follow-ups change both the behavior and the calm-relative internal representations of small, locally deployed language models. Our main benchmark uses Qwen 3.5 0.8B on four i…</sub>
- [2026/04] **TEMPER: Testing Emotional Perturbation in Quantitative Reasoning** *arXiv* [[paper](https://arxiv.org/abs/2604.07801)]
  <sub>Large language models are trained and evaluated on quantitative reasoning tasks written in clean, emotionally neutral language. However, real-world queries are often wrapped in frustration, urgency or enthusiasm. Does em…</sub>
- [2026/04] **The Role of Emotional Stimuli and Intensity in Shaping Large Language Model Behavior** *arXiv* [[paper](https://arxiv.org/abs/2604.07369)]
  <sub>Emotional prompting - the use of specific emotional diction in prompt engineering - has shown increasing promise in improving large language model (LLM) performance, truthfulness, and responsibility. However these studie…</sub>
- [2026/04] **FreakOut-LLM: The Effect of Emotional Stimuli on Safety Alignment** *arXiv* [[paper](https://arxiv.org/abs/2604.04992)]
  <sub>Safety-aligned LLMs go through refusal training to reject harmful requests, but whether these mechanisms remain effective under emotionally charged stimuli is unexplored. We introduce FreakOut-LLM, a framework investigat…</sub>
- [2026/04] **Do Emotions in Prompts Matter? Effects of Emotional Framing on Large Language Models** *arXiv* [[paper](https://arxiv.org/abs/2604.02236)]
  <sub>Emotional tone is pervasive in human communication, yet its influence on large language model (LLM) behaviour remains unclear. Here, we examine how first-person emotional framing in user-side queries affect LLM performan…</sub>
- [2026/03] **Disentangling Reasoning in Large Audio-Language Models for Ambiguous Emotion Prediction** *arXiv* [[paper](https://arxiv.org/abs/2603.08230)]
  <sub>Speech emotion recognition plays an important role in various applications. However, most existing approaches predict a single emotion label, oversimplifying the inherently ambiguous nature of human emotional expression.…</sub>
- [2026/01] **Tears or Cheers? Benchmarking LLMs via Culturally Elicited Distinct Affective Responses** *arXiv* [[paper](https://arxiv.org/abs/2601.13024)]
  <sub>Culture serves as a fundamental determinant of human affective processing and profoundly shapes how individuals perceive and interpret emotional stimuli. Despite this intrinsic link extant evaluations regarding cultural…</sub>
- [2026/01] **How Human is AI? Examining the Impact of Emotional Prompts on Artificial and Human and Responsiveness** *arXiv* [[paper](https://arxiv.org/abs/2601.05104)]
  <sub>This research examines how the emotional tone of human-AI interactions shapes ChatGPT and human behavior. In a between-subject experiment, we asked participants to express a specific emotion while working with ChatGPT (G…</sub>
- [2025/11] **EmoFeedback$^2$: Reinforcement of Continuous Emotional Image Generation via LVLM-based Reward and Textual Feedback** *arXiv* [[paper](https://arxiv.org/abs/2511.19982)]
  <sub>Continuous emotional image generation (C-EICG) is emerging rapidly due to its ability to produce images aligned with both user descriptions and continuous emotional values. However, existing approaches lack emotional fee…</sub>
- [2025/11] **Enhancing Meme Emotion Understanding with Multi-Level Modality Enhancement and Dual-Stage Modal Fusion** *arXiv* [[paper](https://arxiv.org/abs/2511.11126)]
  <sub>With the rapid rise of social media and Internet culture, memes have become a popular medium for expressing emotional tendencies. This has sparked growing interest in Meme Emotion Understanding (MEU), which aims to class…</sub>
- [2025/10] **Empathic Prompting: Non-Verbal Context Integration for Multimodal LLM Conversations** *arXiv* [[paper](https://arxiv.org/abs/2510.20743)]
  <sub>We present Empathic Prompting, a novel framework for multimodal human-AI interaction that enriches Large Language Model (LLM) conversations with implicit non-verbal context. The system integrates a commercial facial expr…</sub>
- [2025/09] **Scaling behavior of large language models in emotional safety classification across sizes and tasks** *arXiv* [[paper](https://arxiv.org/abs/2509.04512)]
  <sub>Understanding how large language models (LLMs) process emotionally sensitive content is critical for building safe and reliable systems, particularly in mental health contexts. We investigate the scaling behavior of LLMs…</sub>
- [2025/08] **Large Language Models are Highly Aligned with Human Ratings of Emotional Stimuli** *arXiv* [[paper](https://arxiv.org/abs/2508.14214)]
  <sub>Emotions exert an immense influence over human behavior and cognition in both commonplace and high-stress tasks. Discussions of whether or how to integrate large language models (LLMs) into everyday life (e.g., acting as…</sub>
- [2025/08] **Silicon Minds versus Human Hearts: The Wisdom of Crowds Beats the Wisdom of AI in Emotion Recognition** *arXiv* [[paper](https://arxiv.org/abs/2508.08830)]
  <sub>The ability to discern subtle emotional cues is fundamental to human social intelligence. As artificial intelligence (AI) becomes increasingly common, AI's ability to recognize and respond to human emotions is crucial fo…</sub>
- [2025/08] **ECMF: Enhanced Cross-Modal Fusion for Multimodal Emotion Recognition in MER-SEMI Challenge** *arXiv* [[paper](https://arxiv.org/abs/2508.05991)]
  <sub>Emotion recognition plays a vital role in enhancing human-computer interaction. In this study, we tackle the MER-SEMI challenge of the MER2025 competition by proposing a novel multimodal emotion recognition framework. To…</sub>
- [2025/07] **ChatGPT Reads Your Tone and Responds Accordingly -- Until It Does Not -- Emotional Framing Induces Bias in LLM Outputs** *arXiv* [[paper](https://arxiv.org/abs/2507.21083)]
  <sub>Large Language Models like GPT-4 adjust their responses not only based on the question asked, but also on how it is emotionally phrased. We systematically vary the emotional tone of 156 prompts - spanning controversial a…</sub>
- [2025/07] **Affective-ROPTester: Capability and Bias Analysis of LLMs in Predicting Retinopathy of Prematurity** *IEEE Transactions on Affective Computing 2025* [[paper](https://arxiv.org/abs/2507.05816)]
  <sub>Despite the remarkable progress of large language models (LLMs) across various domains, their capacity to predict retinopathy of prematurity (ROP) risk remains largely unexplored. To address this gap, we introduce a nove…</sub>
- [2025/05] **DeepDialogue: A Multi-Turn Emotionally-Rich Spoken Dialogue Dataset** *arXiv* [[paper](https://arxiv.org/abs/2505.19978)]
  <sub>Recent advances in conversational AI have demonstrated impressive capabilities in single-turn responses, yet multi-turn dialogues remain challenging for even the most sophisticated language models. Current dialogue datas…</sub>
- [2025/02] **Mind What You Ask For: Emotional and Rational Faces of Persuasion by Large Language Models** *arXiv* [[paper](https://arxiv.org/abs/2502.09687)]
  <sub>Be careful what you ask for, you just might get it. This saying fits with the way large language models (LLMs) are trained, which, instead of being rewarded for correctness, are increasingly rewarded for pleasing the rec…</sub>
- [2025/01] **Leveraging Chain of Thought towards Empathetic Spoken Dialogue without Corresponding Question-Answering Data** *IEEE International Conference on Acoustics, Speech, and Signal Processing 2025* [[paper](https://arxiv.org/abs/2501.10937)]
  <sub>Empathetic dialogue is crucial for natural human-computer interaction, allowing the dialogue system to respond in a more personalized and emotionally aware manner, improving user satisfaction and engagement. The emergenc…</sub>
- [2025/01] **PROEMO: Prompt-Driven Text-to-Speech Synthesis Based on Emotion and Intensity Control** *arXiv* [[paper](https://arxiv.org/abs/2501.06276)]
  <sub>Speech synthesis has significantly advanced from statistical methods to deep neural network architectures, leading to various text-to-speech (TTS) models that closely mimic human speech patterns. However, capturing nuanc…</sub>
- [2025/01] **JELLY: Joint Emotion Recognition and Context Reasoning with LLMs for Conversational Speech Synthesis** *IEEE International Conference on Acoustics, Speech, and Signal Processing 2025* [[paper](https://arxiv.org/abs/2501.04904)]
  <sub>Recently, there has been a growing demand for conversational speech synthesis (CSS) that generates more natural speech by considering the conversational context. To address this, we introduce JELLY, a novel CSS framework…</sub>
- [2025/01] **VicSim: Enhancing Victim Simulation with Emotional and Linguistic Fidelity** *arXiv* [[paper](https://arxiv.org/abs/2501.03139)]
  <sub>Scenario-based training has been widely adopted in many public service sectors. Recent advancements in Large Language Models (LLMs) have shown promise in simulating diverse personas to create these training scenarios. Ho…</sub>

## emotion-in-agents (30)

_Explicit emotion state in LLM agents, social simulation, multi-agent settings._

- [2026/05] **Beyond Acoustic Emotion Recognition: Multimodal Pathos Analysis in Political Speech Using LLM-Based and Acoustic Emotion Models** *arXiv* [[paper](https://arxiv.org/abs/2605.22732)]
  <sub>We investigate whether acoustic emotion recognition models can serve as proxies for the Pathos dimension in political speech analysis, as operationalised by the TRUST multi-agent large language model (LLM) pipeline. Usin…</sub>
- [2026/05] **AttuneBench: A Conversation-Based Benchmark for LLM Emotional Intelligence** *arXiv* [[paper](https://arxiv.org/abs/2605.21739)]
  <sub>Emotional intelligence (EI), the ability to perceive, understand, and respond appropriately to others' emotional states, is central to human communication, and increasingly important to assess as LLMs assume conversation…</sub>
- [2026/04] **EmoTransCap: Dataset and Pipeline for Emotion Transition-Aware Speech Captioning in Discourses** *arXiv* [[paper](https://arxiv.org/abs/2604.26417)]
  <sub>Emotion perception and adaptive expression are fundamental capabilities in human-agent interaction. While recent advances in speech emotion captioning (SEC) have improved fine-grained emotional modeling, existing systems…</sub>
- [2026/04] **EmoTrans: A Benchmark for Understanding, Reasoning, and Predicting Emotion Transitions in Multimodal LLMs** *arXiv* [[paper](https://arxiv.org/abs/2604.23348)]
  <sub>Recent multimodal large language models (MLLMs) have shown strong capabilities in perception, reasoning, and generation, and are increasingly used in applications such as social robots and human-computer interaction, whe…</sub>
- [2026/04] **Cross-Cultural Simulation of Citizen Emotional Responses to Bureaucratic Red Tape Using LLM Agents** *arXiv* [[paper](https://arxiv.org/abs/2604.12545)]
  <sub>Improving policymaking is a central concern in public administration. Prior human subject studies reveal substantial cross-cultural differences in citizens' emotional responses to red tape during policy implementation. W…</sub>
- [2026/04] **LaScA: Language-Conditioned Scalable Modelling of Affective Dynamics** *arXiv* [[paper](https://arxiv.org/abs/2604.07193)]
  <sub>Predicting affect in unconstrained environments remains a fundamental challenge in human-centered AI. While deep neural embeddings dominate contemporary approaches, they often lack interpretability and limit expert-drive…</sub>
- [2026/04] **STRIDE-ED: A Strategy-Grounded Stepwise Reasoning Framework for Empathetic Dialogue Systems** *arXiv* [[paper](https://arxiv.org/abs/2604.07100)]
  <sub>Empathetic dialogue requires not only recognizing a user's emotional state but also making strategy-aware, context-sensitive decisions throughout response generation. However, the lack of a comprehensive empathy strategy…</sub>
- [2026/04] **EmoMAS: Emotion-Aware Multi-Agent System for High-Stakes Edge-Deployable Negotiation with Bayesian Orchestration** *arXiv* [[paper](https://arxiv.org/abs/2604.07003)]
  <sub>Large language models (LLMs) has been widely used for automated negotiation, but their high computational cost and privacy risks limit deployment in privacy-sensitive, on-device settings such as mobile assistants or resc…</sub>
- [2026/03] **From Stateless to Situated: Building a Psychological World for LLM-Based Emotional Support** *arXiv* [[paper](https://arxiv.org/abs/2603.25031)]
  <sub>In psychological support and emotional companionship scenarios, the core limitation of large language models (LLMs) lies not merely in response quality, but in their reliance on local next-token prediction, which prevent…</sub>
- [2026/03] **EmoLLM: Appraisal-Grounded Cognitive-Emotional Co-Reasoning in Large Language Models** *arXiv* [[paper](https://arxiv.org/abs/2603.16553)]
  <sub>Large language models (LLMs) demonstrate strong cognitive intelligence (IQ), yet many real-world interactions also require emotional intelligence (EQ) to produce responses that are both factually reliable and emotionally…</sub>
- [2026/03] **Reading the Mood Behind Words: Integrating Prosody-Derived Emotional Context into Socially Responsive VR Agents** *Proceedings of the Extended Abstracts of the 2026 CHI Conference on Human Factors in Computing Systems 2026* [[paper](https://arxiv.org/abs/2603.09324)]
  <sub>In VR interactions with embodied conversational agents, users' emotional intent is often conveyed more by how something is said than by what is said. However, most VR agent pipelines rely on speech-to-text processing, di…</sub>
- [2026/03] **A Natural Language Agentic Approach to Study Affective Polarization** *Proceedings of the 18th International Conference on Agents and Artificial Intelligence 2026* [[paper](https://arxiv.org/abs/2603.02711)]
  <sub>Affective polarization has been central to political and social studies, with growing focus on social media, where partisan divisions are often exacerbated. Real-world studies tend to have limited scope, while simulated…</sub>
- [2026/02] **Multi-Agent Large Language Model Based Emotional Detoxification Through Personalized Intensity Control for Consumer Protection** *arXiv* [[paper](https://arxiv.org/abs/2602.23123)]
  <sub>In the attention economy, sensational content exposes consumers to excessive emotional stimulation, hindering calm decision-making. This study proposes Multi-Agent LLM-based Emotional deToxification (MALLET), a multi-age…</sub>
- [2026/02] **MissMAC-Bench: Building Solid Benchmark for Missing Modality Issue in Robust Multimodal Affective Computing** *arXiv* [[paper](https://arxiv.org/abs/2602.00811)]
  <sub>As a knowledge discovery task over heterogeneous data sources, current Multimodal Affective Computing (MAC) heavily rely on the completeness of multiple modalities to accurately understand human's affective state. Howeve…</sub>
- [2026/01] **Developmental trajectories of decision making and affective dynamics in large language models** *arXiv* [[paper](https://arxiv.org/abs/2601.14268)]
  <sub>Large language models (LLMs) are increasingly used in medicine and clinical workflows, yet we know little about their decision and affective profiles. Taking a historically informed outlook on the future, we treated succ…</sub>
- [2026/01] **Towards Efficient and Robust Linguistic Emotion Diagnosis for Mental Health via Multi-Agent Instruction Refinement** *IEEE Transactions on Affective Computing 2026* [[paper](https://arxiv.org/abs/2601.13481)]
  <sub>Linguistic expressions of emotions such as depression, anxiety, and trauma-related states are pervasive in clinical notes, counseling dialogues, and online mental health communities, and accurate recognition of these emo…</sub>
- [2026/01] **PsychēChat: An Empathic Framework Focused on Emotion Shift Tracking and Safety Risk Analysis in Psychological Counseling** *arXiv* [[paper](https://arxiv.org/abs/2601.12392)]
  <sub>Large language models (LLMs) have demonstrated notable advancements in psychological counseling. However, existing models generally do not explicitly model seekers' emotion shifts across counseling sessions, a core focus…</sub>
- [2026/01] **Time-Continuous Modeling for Temporal Affective Pattern Recognition in LLMs** *arXiv* [[paper](https://arxiv.org/abs/2601.12341)]
  <sub>This paper introduces a dataset and conceptual framework for LLMs to mimic real world emotional dynamics through time and in-context learning leveraging physics-informed neural network, opening a possibility for interpre…</sub>
- [2026/01] **From Emotion Classification to Emotional Reasoning: Enhancing Emotional Intelligence in Large Language Models** *arXiv* [[paper](https://arxiv.org/abs/2601.01407)]
  <sub>This work investigates whether synthetic emotional chain-of-thought data can improve the emotional reasoning abilities of smaller open large language models (LLMs). We design a multi-agent generation pipeline that produc…</sub>
- [2025/11] **Detecting Emotional Dynamic Trajectories: An Evaluation Framework for Emotional Support in Language Models** *arXiv* [[paper](https://arxiv.org/abs/2511.09003)]
  <sub>Emotional support is a core capability in human-AI interaction, with applications including psychological counseling, role play, and companionship. However, existing evaluations of large language models (LLMs) often rely…</sub>
- [2025/10] **Outraged AI: Large language models prioritise emotion over cost in fairness enforcement** *arXiv* [[paper](https://arxiv.org/abs/2510.17880)]
  <sub>Emotions guide human decisions, but whether large language models (LLMs) use emotion similarly remains unknown. We tested this using altruistic third-party punishment, where an observer incurs a personal cost to enforce…</sub>
- [2025/10] **Ensembling Large Language Models to Characterize Affective Dynamics in Student-AI Tutor Dialogues** *arXiv* [[paper](https://arxiv.org/abs/2510.13862)]
  <sub>While recent studies have examined the leaning impact of large language model (LLM) in educational contexts, the affective dynamics of LLM-mediated tutoring remain insufficiently understood. This work introduces the firs…</sub>
- [2025/10] **Emotional Cognitive Modeling Framework with Desire-Driven Objective Optimization for LLM-empowered Agent in Social Simulation** *arXiv* [[paper](https://arxiv.org/abs/2510.13195)]
  <sub>The advent of large language models (LLMs) has enabled agents to represent virtual humans in societal simulations, facilitating diverse interactions within complex social systems. However, existing LLM-based agents exhib…</sub>
- [2025/09] **Beyond Global Emotion: Fine-Grained Emotional Speech Synthesis with Dynamic Word-Level Modulation** *IEEE International Conference on Acoustics, Speech, and Signal Processing 2025* [[paper](https://arxiv.org/abs/2509.20378)]
  <sub>Emotional text-to-speech (E-TTS) is central to creating natural and trustworthy human-computer interaction. Existing systems typically rely on sentence-level control through predefined labels, reference audio, or natural…</sub>
- [2025/09] **Emotion-Aware Speech Generation with Character-Specific Voices for Comics** *arXiv* [[paper](https://arxiv.org/abs/2509.15253)]
  <sub>This paper presents an end-to-end pipeline for generating character-specific, emotion-aware speech from comics. The proposed system takes full comic volumes as input and produces speech aligned with each character's dial…</sub>
- [2025/08] **Towards Open-Ended Emotional Support Conversations in LLMs via Reinforcement Learning with Future-Oriented Rewards** *arXiv* [[paper](https://arxiv.org/abs/2508.12935)]
  <sub>Emotional Support Conversation (ESC) systems aim to alleviate users' emotional difficulties and provide long-term, systematic support for emotional well-being. However, most large language model (LLM)-based ESC systems r…</sub>
- [2025/06] **IntentionESC: An Intention-Centered Framework for Enhancing Emotional Support in Dialogue Systems** *ACL 2025* [[paper](https://arxiv.org/abs/2506.05947)]
  <sub>In emotional support conversations, unclear intentions can lead supporters to employ inappropriate strategies, inadvertently imposing their expectations or solutions on the seeker. Clearly defined intentions are essentia…</sub>
- [2025/04] **Investigating Affective Use and Emotional Well-being on ChatGPT** *arXiv* [[paper](https://arxiv.org/abs/2504.03888)]
  <sub>As AI chatbots see increased adoption and integration into everyday life, questions have been raised about the potential impact of human-like or anthropomorphic AI on users. In this work, we investigate the extent to whi…</sub>
- [2025/03] **Large Language Models Meet Contrastive Learning: Zero-Shot Emotion Recognition Across Languages** *IEEE International Conference on Multimedia and Expo 2025* [[paper](https://arxiv.org/abs/2503.21806)]
  <sub>Multilingual speech emotion recognition aims to estimate a speaker's emotional state using a contactless method across different languages. However, variability in voice characteristics and linguistic diversity poses sig…</sub>
- [2025/01] **EmoXpt: Analyzing Emotional Variances in Human Comments and LLM-Generated Responses** *Computing and Communication Workshop and Conference 2025* [[paper](https://arxiv.org/abs/2501.06597)]
  <sub>The widespread adoption of generative AI has generated diverse opinions, with individuals expressing both support and criticism of its applications. This study investigates the emotional dynamics surrounding generative A…</sub>

## empathetic-dialogue (46)

_Empathetic response generation, support chatbots, dialogue with empathy._

- [2026/04] **FreezeEmpath: Efficient Training for Empathetic Spoken Chatbots with Frozen LLMs** *arXiv* [[paper](https://arxiv.org/abs/2604.18159)]
  <sub>Empathy is essential for fostering natural interactions in spoken dialogue systems, as it enables machines to recognize the emotional tone of human speech and deliver empathetic responses. Recent research has made signif…</sub>
- [2026/04] **Modeling Multiple Support Strategies within a Single Turn for Emotional Support Conversations** *arXiv* [[paper](https://arxiv.org/abs/2604.17972)]
  <sub>Emotional Support Conversation (ESC) aims to assist individuals experiencing distress by generating empathetic and supportive dialogue. While prior work typically assumes that each supporter turn corresponds to a single…</sub>
- [2026/04] **Cognitive Policy-Driven LLM for Diagnosis and Intervention of Cognitive Distortions in Emotional Support Conversation** *arXiv* [[paper](https://arxiv.org/abs/2604.17178)]
  <sub>Emotional Support Conversation (ESC) plays a critical role in mental health assistance by providing accessible psychological support in real-world applications. Large Language Models (LLMs) have shown strong empathetic a…</sub>
- [2026/04] **Facial-Expression-Aware Prompting for Empathetic LLM Tutoring** *arXiv* [[paper](https://arxiv.org/abs/2604.15336)]
  <sub>Large language models (LLMs) enable increasingly capable tutoring-style conversational agents, yet effective tutoring requires sensitivity to learners' affective and cognitive states beyond text alone. Facial expressions…</sub>
- [2026/04] **Discourse Diversity in Multi-Turn Empathic Dialogue** *arXiv* [[paper](https://arxiv.org/abs/2604.11742)]
  <sub>Large language models (LLMs) produce responses rated as highly empathic in single-turn settings (Ayers et al., 2023; Lee et al., 2024), yet they are also known to be formulaic generators that reuse the same lexical patte…</sub>
- [2026/04] **LLMs Should Incorporate Explicit Mechanisms for Human Empathy** *arXiv* [[paper](https://arxiv.org/abs/2604.10557)]
  <sub>This paper argues that Large Language Models (LLMs) should incorporate explicit mechanisms for human empathy. As LLMs become increasingly deployed in high-stakes human-centered settings, their success depends not only on…</sub>
- [2026/04] **AI generates well-liked but templatic empathic responses** *arXiv* [[paper](https://arxiv.org/abs/2604.08479)]
  <sub>Recent research shows that greater numbers of people are turning to Large Language Models (LLMs) for emotional support, and that people rate LLM responses as more empathic than human-written responses. We suggest a reaso…</sub>
- [2026/03] **Practicing with Language Models Cultivates Human Empathic Communication** *arXiv* [[paper](https://arxiv.org/abs/2603.15245)]
  <sub>Empathy is central to human connection, yet people often struggle to express it effectively. In blinded evaluations, large language models (LLMs) generate responses that are often judged more empathic than human-written…</sub>
- [2026/02] **RE-LLM: Refining Empathetic Speech-LLM Responses by Integrating Emotion Nuance** *Automatic Speech Recognition & Understanding 2027* [[paper](https://arxiv.org/abs/2602.10716)]
  <sub>With generative AI advancing, empathy in human-AI interaction is essential. While prior work focuses on emotional reflection, emotional exploration, key to deeper engagement, remains overlooked. Existing LLMs rely on tex…</sub>
- [2026/02] **ES-MemEval: Benchmarking Conversational Agents on Personalized Long-Term Emotional Support** *WWW 2026* [[paper](https://arxiv.org/abs/2602.01885)]
  <sub>Large Language Models (LLMs) have shown strong potential as conversational agents. Yet, their effectiveness remains limited by deficiencies in robust long-term memory, particularly in complex, long-term web-based service…</sub>
- [2026/01] **Reflecting Twice before Speaking with Empathy: Self-Reflective Alternating Inference for Empathy-Aware End-to-End Spoken Dialogue** *arXiv* [[paper](https://arxiv.org/abs/2601.18281)]
  <sub>End-to-end Spoken Language Models (SLMs) hold great potential for paralinguistic perception, and numerous studies have aimed to enhance their capabilities, particularly for empathetic dialogue. However, current approache…</sub>
- [2026/01] **Generative Confidants: How do People Experience Trust in Emotional Support from Generative AI?** *arXiv* [[paper](https://arxiv.org/abs/2601.16656)]
  <sub>People are increasingly turning to generative AI (e.g., ChatGPT, Gemini, Copilot) for emotional support and companionship. While trust is likely to play a central role in enabling these informal and unsupervised interact…</sub>
- [2026/01] **PERM: Psychology-grounded Empathetic Reward Modeling for Large Language Models** *arXiv* [[paper](https://arxiv.org/abs/2601.10532)]
  <sub>Large Language Models (LLMs) are increasingly deployed in human-centric applications, yet they often fail to provide substantive emotional support. While Reinforcement Learning (RL) has been utilized to enhance empathy o…</sub>
- [2026/01] **EmplifAI: a Fine-grained Dataset for Japanese Empathetic Medical Dialogues in 28 Emotion Labels** *IJCNLP-AACL 2026* [[paper](https://arxiv.org/abs/2601.10033)]
  <sub>This paper introduces EmplifAI, a Japanese empathetic dialogue dataset designed to support patients coping with chronic medical conditions. They often experience a wide range of positive and negative emotions (e.g., hope…</sub>
- [2026/01] **Empathy Applicability Modeling for General Health Queries** *arXiv* [[paper](https://arxiv.org/abs/2601.09696)]
  <sub>LLMs are increasingly being integrated into clinical workflows, yet they often lack clinical empathy, an essential aspect of effective doctor-patient communication. Existing NLP frameworks focus on reactively labeling em…</sub>
- [2026/01] **A Unified Spoken Language Model with Injected Emotional-Attribution Thinking for Human-like Interaction** *IEEE International Conference on Acoustics, Speech, and Signal Processing 2026* [[paper](https://arxiv.org/abs/2601.04960)]
  <sub>This paper presents a unified spoken language model for emotional intelligence, enhanced by a novel data construction strategy termed Injected Emotional-Attribution Thinking (IEAT). IEAT incorporates user emotional state…</sub>
- [2026/01] **EmoHarbor: Evaluating Personalized Emotional Support by Simulating the User's Internal World** *arXiv* [[paper](https://arxiv.org/abs/2601.01530)]
  <sub>Current evaluation paradigms for emotional support conversations tend to reward generic empathetic responses, yet they fail to assess whether the support is genuinely personalized to users' unique psychological profiles…</sub>
- [2025/12] **Empathy by Design: Aligning Large Language Models for Healthcare Dialogue** *BigData Congress [Services Society] 2025* [[paper](https://arxiv.org/abs/2512.06097)]
  <sub>General-purpose large language models (LLMs) have demonstrated remarkable generative and reasoning capabilities but remain limited in healthcare and caregiving applications due to two key deficiencies: factual unreliabil…</sub>
- [2025/12] **Cultural Prompting Improves the Empathy and Cultural Responsiveness of GPT-Generated Therapy Responses** *AMIA ... Annual Symposium proceedings. AMIA Symposium 2025* [[paper](https://arxiv.org/abs/2512.00014)]
  <sub>Large Language Model (LLM)-based conversational agents offer promising solutions for mental health support, but lack cultural responsiveness for diverse populations. This study evaluated the effectiveness of cultural pro…</sub>
- [2025/11] **MoodBench 1.0: An Evaluation Benchmark for Emotional Companionship Dialogue Systems** *arXiv* [[paper](https://arxiv.org/abs/2511.18926)]
  <sub>With the rapid development of Large Language Models, dialogue systems are shifting from information tools to emotional companions, heralding the era of Emotional Companionship Dialogue Systems (ECDs) that provide persona…</sub>
- [2025/10] **Are LLMs Empathetic to All? Investigating the Influence of Multi-Demographic Personas on a Model's Empathy** *EMNLP 2025* [[paper](https://arxiv.org/abs/2510.10328)]
  <sub>Large Language Models' (LLMs) ability to converse naturally is empowered by their ability to empathetically understand and respond to their users. However, emotional experiences are shaped by demographic and cultural con…</sub>
- [2025/10] **SEER: The Span-based Emotion Evidence Retrieval Benchmark** *IJCNLP-AACL 2025* [[paper](https://arxiv.org/abs/2510.03490)]
  <sub>We introduce the SEER (Span-based Emotion Evidence Retrieval) Benchmark to test Large Language Models' (LLMs) ability to identify the specific spans of text that express emotion. Unlike traditional emotion recognition ta…</sub>
- [2025/09] **Empathy-R1: A Chain-of-Empathy and Reinforcement Learning Framework for Long-Form Mental Health Support** *arXiv* [[paper](https://arxiv.org/abs/2509.14851)]
  <sub>Empathy is critical for effective mental health support, especially when addressing Long Counseling Texts (LCTs). However, existing Large Language Models (LLMs) often generate replies that are semantically fluent but lac…</sub>
- [2025/09] **Mitigating Strategy Preference Bias in Emotional Support Conversation via Uncertainty Estimations** *arXiv* [[paper](https://arxiv.org/abs/2509.12661)]
  <sub>Emotional support conversation (ESC) aims to alleviate distress through empathetic dialogue, yet large language models (LLMs) face persistent challenges in delivering effective ESC due to low accuracy in strategy plannin…</sub>
- [2025/08] **E3RG: Building Explicit Emotion-driven Empathetic Response Generation System with Multimodal Large Language Model** *ACM Multimedia 2025* [[paper](https://arxiv.org/abs/2508.12854)]
  <sub>Multimodal Empathetic Response Generation (MERG) is crucial for building emotionally intelligent human-computer interactions. Although large language models (LLMs) have improved text-based ERG, challenges remain in handl…</sub>
- [2025/08] **Psyche-R1: Towards Reliable Psychological LLMs through Unified Empathy, Expertise, and Reasoning** *arXiv* [[paper](https://arxiv.org/abs/2508.10848)]
  <sub>Amidst a shortage of qualified mental health professionals, the integration of large language models (LLMs) into psychological applications offers a promising way to alleviate the growing burden of mental health disorder…</sub>
- [2025/08] **Heartificial Intelligence: Exploring Empathy in Language Models** *Neuroscience 2025* [[paper](https://arxiv.org/abs/2508.08271)]
  <sub>Large language models have become increasingly common, used by millions of people worldwide in both professional and personal contexts. As these models continue to advance, they are frequently serving as virtual assistan…</sub>
- [2025/08] **LLMs vs. Chinese Anime Enthusiasts: A Comparative Study on Emotionally Supportive Role-Playing** *arXiv* [[paper](https://arxiv.org/abs/2508.06388)]
  <sub>Large Language Models (LLMs) have demonstrated impressive capabilities in role-playing conversations and providing emotional support as separate research directions. However, there remains a significant research gap in c…</sub>
- [2025/07] **Distilling Empathy from Large Language Models** *arXiv* [[paper](https://arxiv.org/abs/2507.08151)]
  <sub>The distillation of knowledge from Large Language Models (LLMs) into Smaller Language Models (SLMs), preserving the capabilities and performance of LLMs while reducing model size, has played a key role in the proliferati…</sub>
- [2025/07] **H2HTalk: Evaluating Large Language Models as Emotional Companion** *Natural Language Processing and Chinese Computing 2025* [[paper](https://arxiv.org/abs/2507.03543)]
  <sub>As digital emotional support needs grow, Large Language Model companions offer promising authentic, always-available empathy, though rigorous evaluation lags behind model advancement. We present Heart-to-Heart Talk (H2HT…</sub>
- [2025/07] **Are You Listening to Me? Fine-Tuning Chatbots for Empathetic Dialogue** *SIBGRAPI Conference on Graphics, Patterns and Images 2025* [[paper](https://arxiv.org/abs/2507.02537)]
  <sub>Conversational agents have made significant progress since ELIZA, expanding their role across various domains, including healthcare, education, and customer service. As these agents become increasingly integrated into da…</sub>
- [2025/06] **EmoStage: A Framework for Accurate Empathetic Response Generation via Perspective-Taking and Phase Recognition** *arXiv* [[paper](https://arxiv.org/abs/2506.19279)]
  <sub>The rising demand for mental health care has fueled interest in AI-driven counseling systems. While large language models (LLMs) offer significant potential, current approaches face challenges, including limited understa…</sub>
- [2025/06] **SocialSim: Towards Socialized Simulation of Emotional Support Conversation** *AAAI 2025* [[paper](https://arxiv.org/abs/2506.16756)]
  <sub>Emotional support conversation (ESC) helps reduce people's psychological stress and provide emotional value through interactive dialogues. Due to the high cost of crowdsourcing a large ESC corpus, recent attempts use lar…</sub>
- [2025/06] **Do We Talk to Robots Like Therapists, and Do They Respond Accordingly? Language Alignment in AI Emotional Support** *arXiv* [[paper](https://arxiv.org/abs/2506.16473)]
  <sub>As conversational agents increasingly engage in emotionally supportive dialogue, it is important to understand how closely their interactions resemble those in traditional therapy settings. This study investigates whethe…</sub>
- [2025/06] **Balancing Knowledge Delivery and Emotional Comfort in Healthcare Conversational Systems** *arXiv* [[paper](https://arxiv.org/abs/2506.13692)]
  <sub>With the advancement of large language models, many dialogue systems are now capable of providing reasonable and informative responses to patients' medical conditions. However, when patients consult their doctor, they ma…</sub>
- [2025/06] **DinoCompanion: An Attachment-Theory Informed Multimodal Robot for Emotionally Responsive Child-AI Interaction** *International Conference on Information and Knowledge Management 2025* [[paper](https://arxiv.org/abs/2506.12486)]
  <sub>Children's emotional development fundamentally relies on secure attachment relationships, yet current AI companions lack the theoretical foundation to provide developmentally appropriate emotional support. We introduce D…</sub>
- [2025/06] **Large Language Model-Powered Conversational Agent Delivering Problem-Solving Therapy (PST) for Family Caregivers: Enhancing Empathy and Therapeutic Alliance Using In-Context Learning** *AMIA ... Annual Symposium proceedings. AMIA Symposium 2025* [[paper](https://arxiv.org/abs/2506.11376)]
  <sub>Family caregivers often face substantial mental health challenges due to their multifaceted roles and limited resources. This study explored the potential of a large language model (LLM)-powered conversational agent to d…</sub>
- [2025/05] **DialogXpert: Driving Intelligent and Emotion-Aware Conversations through Online Value-Based Reinforcement Learning with LLM Priors** *AAAI 2025* [[paper](https://arxiv.org/abs/2505.17795)]
  <sub>Large-language-model (LLM) agents excel at reactive dialogue but struggle with proactive, goal-driven interactions due to myopic decoding and costly planning. We introduce DialogXpert, which leverages a frozen LLM to pro…</sub>
- [2025/05] **From Generic Empathy to Personalized Emotional Support: A Self-Evolution Framework for User Preference Alignment** *EMNLP 2025* [[paper](https://arxiv.org/abs/2505.16610)]
  <sub>Effective emotional support hinges on understanding users' emotions and needs to provide meaningful comfort during multi-turn interactions. Large Language Models (LLMs) show great potential for expressing empathy; howeve…</sub>
- [2025/05] **Emotional Supporters often Use Multiple Strategies in a Single Turn** *arXiv* [[paper](https://arxiv.org/abs/2505.15316)]
  <sub>Emotional Support Conversations (ESC) are crucial for providing empathy, validation, and actionable guidance to individuals in distress. However, existing definitions of the ESC task oversimplify the structure of support…</sub>
- [2025/05] **ESC-Judge: A Framework for Comparing Emotional Support Conversational Agents** *EMNLP 2025* [[paper](https://arxiv.org/abs/2505.12531)]
  <sub>Large language models (LLMs) increasingly power mental-health chatbots, yet the field still lacks a scalable, theory-grounded way to decide which model is most effective to deploy. We present ESC-Judge, the first end-to-…</sub>
- [2025/05] **An empathic GPT-based chatbot to talk about mental disorders with Spanish teenagers** *International Journal of Human-Computer Interaction 2026* [[paper](https://arxiv.org/abs/2505.05828)]
  <sub>This paper presents a chatbot-based system to engage young Spanish people in the awareness of certain mental disorders through a self-disclosure technique. The study was carried out in a population of teenagers aged betw…</sub>
- [2025/05] **Emotions in the Loop: A Survey of Affective Computing for Emotional Support** *arXiv* [[paper](https://arxiv.org/abs/2505.01542)]
  <sub>In a world where technology is increasingly embedded in our everyday experiences, systems that sense and respond to human emotions are elevating digital interaction. At the intersection of artificial intelligence and hum…</sub>
- [2025/04] **Bridging Cognition and Emotion: Empathy-Driven Multimodal Misinformation Detection** *arXiv* [[paper](https://arxiv.org/abs/2504.17332)]
  <sub>In the digital era, social media has become a major conduit for information dissemination, yet it also facilitates the rapid spread of misinformation. Traditional misinformation detection methods primarily focus on surfa…</sub>
- [2025/04] **Longitudinal Study on Social and Emotional Use of AI Conversational Agent** *arXiv* [[paper](https://arxiv.org/abs/2504.14112)]
  <sub>Development in digital technologies has continuously reshaped how individuals seek and receive social and emotional support. While online platforms and communities have long served this need, the increased integration of…</sub>
- [2025/03] **DeepPsy-Agent: A Stage-Aware and Deep-Thinking Emotional Support Agent System** *arXiv* [[paper](https://arxiv.org/abs/2503.15876)]
  <sub>This paper introduces DeepPsy-Agent, an innovative psychological support system that combines the three-stage helping theory in psychology with deep learning techniques. The system consists of two core components: (1) a…</sub>

## emotion-injection (15)

_Controllable / conditioned emotion in LLM output, persona-driven affect._

- [2026/05] **EmoDistill: Offline Emotion Skill Distillation for Language Model Agents in Adversarial Negotiation** *arXiv* [[paper](https://arxiv.org/abs/2605.26785)]
  <sub>Post-trained LLMs are often optimized to align responses with human preferences, making them safe, polite, and conversationally appropriate. In adversarial negotiation, however, this alignment can become a vulnerability:…</sub>
- [2026/05] **Emotion-Attended Stateful Memory (EASM):The Architecture for Hyper-Personalization at Scale** *arXiv* [[paper](https://arxiv.org/abs/2605.14833)]
  <sub>Current language model systems remain fundamentally stateless across sessions, limiting their ability to personalize interactions over time. While retrieval-augmented generation and fine-tuning improve knowledge access a…</sub>
- [2026/05] **PERCEIVE: A Benchmark for Personalized Emotion and Communication Behavior Understanding on Social Media** *arXiv* [[paper](https://arxiv.org/abs/2605.12525)]
  <sub>Current emotion analysis in social media is predominantly author-centric, failing to capture the subjective nature of emotional responses across diverse readers. This paradigm overlooks the crucial link between individua…</sub>
- [2026/04] **Expressing Social Emotions: Misalignment Between LLMs and Human Cultural Emotion Norms** *arXiv* [[paper](https://arxiv.org/abs/2604.16757)]
  <sub>The expression of emotions that serve social purposes, such as asserting independence or fostering interdependence, is central to human interactions and varies systematically across cultures. As LLMs are increasingly use…</sub>
- [2026/04] **Persona-E$^2$: A Human-Grounded Dataset for Personality-Shaped Emotional Responses to Textual Events** *arXiv* [[paper](https://arxiv.org/abs/2604.09162)]
  <sub>Most affective computing research treats emotion as a static property of text, focusing on the writer's sentiment while overlooking the reader's perspective. This approach ignores how individual personalities lead to div…</sub>
- [2026/04] **On Emotion-Sensitive Decision Making of Small Language Model Agents** *arXiv* [[paper](https://arxiv.org/abs/2604.06562)]
  <sub>Small language models (SLM) are increasingly used as interactive decision-making agents, yet most decision-oriented evaluations ignore emotion as a causal factor influencing behavior. We study emotion-sensitive decision…</sub>
- [2026/03] **Is AI Catching Up to Human Expression? Exploring Emotion, Personality, Authorship, and Linguistic Style in English and Arabic with Six Large Language Models** *arXiv* [[paper](https://arxiv.org/abs/2603.23251)]
  <sub>The advancing fluency of LLMs raises important questions about their ability to emulate complex human traits, including emotional expression and personality, across diverse linguistic and cultural contexts. This study in…</sub>
- [2025/10] **The Personalization Trap: How User Memory Alters Emotional Reasoning in LLMs** *arXiv* [[paper](https://arxiv.org/abs/2510.09905)]
  <sub>When an AI assistant remembers that Sarah is a single mother working two jobs, does it interpret her stress differently than if she were a wealthy executive? As personalized AI systems increasingly incorporate long-term…</sub>
- [2025/09] **Discrete Prompt Tuning via Recursive Utilization of Black-box Multimodal Large Language Model for Personalized Visual Emotion Recognition** *IEEE Access 2025* [[paper](https://arxiv.org/abs/2509.04480)]
  <sub>Visual Emotion Recognition (VER) is an important research topic due to its wide range of applications, including opinion mining and advertisement design. Extending this capability to recognize emotions at the individual…</sub>
- [2025/07] **An Explainable Emotion Alignment Framework for LLM-Empowered Agent in Metaverse Service Ecosystem** *2025 IEEE International Conference on Web Services (ICWS) 2025* [[paper](https://arxiv.org/abs/2507.22326)]
  <sub>Metaverse service is a product of the convergence between Metaverse and service systems, designed to address service-related challenges concerning digital avatars, digital twins, and digital natives within Metaverse. Wit…</sub>
- [2025/05] **Evaluating the Impact of AI-Powered Audiovisual Personalization on Learner Emotion, Focus, and Learning Outcomes** *arXiv* [[paper](https://arxiv.org/abs/2505.03033)]
  <sub>Independent learners often struggle with sustaining focus and emotional regulation in unstructured or distracting settings. Although some rely on ambient aids such as music, ASMR, or visual backgrounds to support concent…</sub>
- [2025/04] **AI with Emotions: Exploring Emotional Expressions in Large Language Models** *Proceedings of the 5th International Conference on Natural Language Processing for Digital Humanities 2025* [[paper](https://arxiv.org/abs/2504.14706)]
  <sub>The human-level performance of Large Language Models (LLMs) across various tasks has raised expectations for the potential of Artificial Intelligence (AI) to possess emotions someday. To explore the capability of current…</sub>
- [2025/04] **ELSA: A Style Aligned Dataset for Emotionally Intelligent Language Generation** *arXiv* [[paper](https://arxiv.org/abs/2504.08281)]
  <sub>Advancements in emotion aware language processing increasingly shape vital NLP applications ranging from conversational AI and affective computing to computational psychology and creative content generation. Existing emo…</sub>
- [2025/03] **Enhancing Collective Intelligence in Large Language Models Through Emotional Integration** *arXiv* [[paper](https://arxiv.org/abs/2503.04849)]
  <sub>This research investigates the integration of emotional diversity into Large Language Models (LLMs) to enhance collective intelligence. Inspired by the human wisdom of crowds phenomenon, where group decisions often outpe…</sub>
- [2025/03] **Language Models Predict Empathy Gaps Between Social In-groups and Out-groups** *NAACL 2025* [[paper](https://arxiv.org/abs/2503.01030)]
  <sub>Studies of human psychology have demonstrated that people are more motivated to extend empathy to in-group members than out-group members (Cikara et al., 2011). In this study, we investigate how this aspect of intergroup…</sub>

## eq-benchmarks (14)

_Emotional intelligence / EQ / theory-of-mind benchmarks for LLMs._

- [2026/05] **Emotional intelligence in large language models is fragmented across perception, cognition, and interaction** *arXiv* [[paper](https://arxiv.org/abs/2605.24686)]
  <sub>As large language models (LLMs) are increasingly integrated into emotionally sensitive domains, the structural integrity of their emotional intelligence (EI) becomes a critical frontier for safety and alignment. Current…</sub>
- [2026/03] **Your Robot Will Feel You Now: Empathy in Robots and Embodied Agents** *arXiv* [[paper](https://arxiv.org/abs/2603.20200)]
  <sub>The fields of human-robot interaction (HRI) and embodied conversational agents (ECAs) have long studied how empathy could be implemented in machines. One of the major drivers has been the goal of giving multimodal social…</sub>
- [2026/02] **AVERE: Improving Audiovisual Emotion Reasoning with Preference Optimization** *ICLR 2026 Poster* [[paper](https://arxiv.org/abs/2602.07054)]
  <sub>Emotion understanding is essential for building socially intelligent agents. Although recent multimodal large language models have shown strong performance on this task, two key challenges remain - spurious associations…</sub>
- [2026/02] **Decoding Ambiguous Emotions with Test-Time Scaling in Audio-Language Models** *arXiv* [[paper](https://arxiv.org/abs/2602.03873)]
  <sub>Emotion recognition from human speech is a critical enabler for socially aware conversational AI. However, while most prior work frames emotion recognition as a categorical classification problem, real-world affective st…</sub>
- [2025/12] **Echo-N1: Affective RL Frontier** *arXiv* [[paper](https://arxiv.org/abs/2512.00344)]
  <sub>The LLM field has spent a year perfecting RL for tasks machines already excel at, math, code, and deterministic reasoning, while completely sidestepping the domain that actually defines human intelligence: subjective, em…</sub>
- [2025/11] **Decomposing Theory of Mind: How Emotional Processing Mediates ToM Abilities in LLMs** *arXiv* [[paper](https://arxiv.org/abs/2511.15895)]
  <sub>Recent work shows activation steering substantially improves language models' Theory of Mind (ToM) (Bortoletto et al. 2024), yet the mechanisms of what changes occur internally that leads to different outputs remains unc…</sub>
- [2025/09] **Affective Computing and Emotional Data: Challenges and Implications in Privacy Regulations, The AI Act, and Ethics in Large Language Models** *arXiv* [[paper](https://arxiv.org/abs/2509.20153)]
  <sub>This paper examines the integration of emotional intelligence into artificial intelligence systems, with a focus on affective computing and the growing capabilities of Large Language Models (LLMs), such as ChatGPT and Cl…</sub>
- [2025/08] **EICAP: Deep Dive in Assessment and Enhancement of Large Language Models in Emotional Intelligence through Multi-Turn Conversations** *arXiv* [[paper](https://arxiv.org/abs/2508.06196)]
  <sub>Emotional Intelligence (EI) is a critical yet underexplored dimension in the development of human-aligned LLMs. To address this gap, we introduce a unified, psychologically grounded four-layer taxonomy of EI tailored for…</sub>
- [2025/07] **Emergence of Hierarchical Emotion Organization in Large Language Models** *arXiv* [[paper](https://arxiv.org/abs/2507.10599)]
  <sub>As large language models (LLMs) increasingly power conversational agents, understanding how they model users' emotional states is critical for ethical deployment. Inspired by emotion wheels -- a psychological framework t…</sub>
- [2025/06] **When LLMs Team Up: The Emergence of Collaborative Affective Computing** *arXiv* [[paper](https://arxiv.org/abs/2506.01698)]
  <sub>Affective Computing (AC) is essential in bridging the gap between human emotional experiences and machine understanding. Traditionally, AC tasks in natural language processing (NLP) have been approached through pipeline…</sub>
- [2025/06] **Beyond Context to Cognitive Appraisal: Emotion Reasoning as a Theory of Mind Benchmark for Large Language Models** *ACL 2025* [[paper](https://arxiv.org/abs/2506.00334)]
  <sub>Datasets used for emotion recognition tasks typically contain overt cues that can be used in predicting the emotions expressed in a text. However, one challenge is that texts sometimes contain covert contextual cues that…</sub>
- [2025/04] **Why We Feel: Breaking Boundaries in Emotional Reasoning with Multimodal Large Language Models** *CVPR 2025* [[paper](https://arxiv.org/abs/2504.07521)]
  <sub>Most existing emotion analysis emphasizes which emotion arises (e.g., happy, sad, angry) but neglects the deeper why. We propose Emotion Interpretation (EI), focusing on causal factors-whether explicit (e.g., observable…</sub>
- [2025/02] **Beyond No: Quantifying AI Over-Refusal and Emotional Attachment Boundaries** *arXiv* [[paper](https://arxiv.org/abs/2502.14975)]
  <sub>We present an open-source benchmark and evaluation framework for assessing emotional boundary handling in Large Language Models (LLMs). Using a dataset of 1156 prompts across six languages, we evaluated three leading LLM…</sub>
- [2025/02] **Evaluating Vision-Language Models for Emotion Recognition** *NAACL 2025* [[paper](https://arxiv.org/abs/2502.05660)]
  <sub>Large Vision-Language Models (VLMs) have achieved unprecedented success in several objective multimodal reasoning tasks. However, to further enhance their capabilities of empathetic and effective communication with human…</sub>

## emotion-analysis (79)

_LLMs as tools for analyzing emotion / sentiment / affect in text._

- [2026/05] **Temporal Simultaneity Predicts Annotation Quality in Sentiment Corpora** *arXiv* [[paper](https://arxiv.org/abs/2605.27239)]
  <sub>Annotation quality is difficult to sustain when campaigns span weeks or months with small annotator pools. We present a Setswana sentiment dataset of 3,565 tweets annotated by three native-speaker annotators across eight…</sub>
- [2026/05] **Navigating the Emotion Tree: Hierarchical Hyperbolic RAG for Multimodal Emotion Recognition** *arXiv* [[paper](https://arxiv.org/abs/2605.18884)]
  <sub>Multimodal emotion recognition aims to integrate text, audio, and video sources to understand human affective states. Although multimodal large language models excel at multimodal reasoning, they typically treat emotion…</sub>
- [2026/05] **VISAFF: Speaker-Centered Visual Affective Feature Learning for Emotion Recognition in Conversation** *arXiv* [[paper](https://arxiv.org/abs/2605.18547)]
  <sub>Emotion Recognition in Conversation (ERC) is essential for effective human-machine interaction, aiming to identify speakers' emotional states in multi-turn dialogues. Early text-based methods struggle with complex scenar…</sub>
- [2026/05] **CAREBench: Evaluating LLMs' Emotion Understanding by Assessing Cognitive Appraisal Reasoning** *arXiv* [[paper](https://arxiv.org/abs/2605.17176)]
  <sub>Emotion understanding is a core capability for LLMs to interact effectively with humans, yet existing evaluation paradigms rely on discrete emotion label prediction and fail to capture the cognitive processes underlying…</sub>
- [2026/05] **MultiEmo-Bench: Multi-label Visual Emotion Analysis for Multi-modal Large Language Models** *arXiv* [[paper](https://arxiv.org/abs/2605.14635)]
  <sub>This paper introduces a multi-label visual emotion analysis benchmark dataset for comprehensively evaluating the ability of multimodal large language models (MLLMs) to predict the emotions evoked by images. Recent user s…</sub>
- [2026/05] **EmoS: A High-Fidelity Multimodal Benchmark for Fine-grained Streaming Emotional Understanding** *arXiv* [[paper](https://arxiv.org/abs/2605.08847)]
  <sub>In the context of today's high-pressure, aging society, the demand for large-scale emotional models capable of providing empathetic support is more critical than ever. However, existing benchmarks fail to simultaneously…</sub>
- [2026/05] **Semantically Enriching Investor Micro-blogs for Opinion-Aware Emotion Analysis: A Practical Approach** *arXiv* [[paper](https://arxiv.org/abs/2605.03092)]
  <sub>While sentiment analysis is the staple of financial NLP, capturing the nuances of 'why' behind that sentiment remains a challenge. There have been attempts to address this by analysing investor emotions alongside sentime…</sub>
- [2026/05] **EmoMM: Benchmarking and Steering MLLM for Multimodal Emotion Recognition under Conflict and Missingness** *arXiv* [[paper](https://arxiv.org/abs/2605.01024)]
  <sub>Multimodal Emotion Recognition (MER) is critical for interpreting real-world interactions. While Multimodal Large Language Models (MLLM) have shown promise in MER, their internal decision-making mechanisms under modality…</sub>
- [2026/04] **Do Emotions Influence Moral Judgment in Large Language Models?** *arXiv* [[paper](https://arxiv.org/abs/2604.19125)]
  <sub>Large language models have been extensively studied for emotion recognition and moral reasoning as distinct capabilities, yet the extent to which emotions influence moral judgment remains underexplored. In this work, we…</sub>
- [2026/04] **SELF-EMO: Emotional Self-Evolution from Recognition to Consistent Expression** *arXiv* [[paper](https://arxiv.org/abs/2604.18003)]
  <sub>Emotion Recognition in Conversation (ERC) has become a fundamental capability for large language models (LLMs) in human-centric interaction. Beyond accurate recognition, coherent emotional expression is also crucial, yet…</sub>
- [2026/04] **Why Do Vision Language Models Struggle To Recognize Human Emotions?** *arXiv* [[paper](https://arxiv.org/abs/2604.15280)]
  <sub>Understanding emotions is a fundamental ability for intelligent systems to be able to interact with humans. Vision-language models (VLMs) have made tremendous progress in the last few years for many visual tasks, potenti…</sub>
- [2026/04] **From Prediction to Justification: Aligning Sentiment Reasoning with Human Rationale via Reinforcement Learning** *arXiv* [[paper](https://arxiv.org/abs/2604.13398)]
  <sub>While Aspect-based Sentiment Analysis (ABSA) systems have achieved high accuracy in identifying sentiment polarities, they often operate as "black boxes," lacking the explicit reasoning capabilities characteristic of hum…</sub>
- [2026/04] **Detecting Abnormal User Feedback Patterns through Temporal Sentiment Aggregation** *2026 IEEE 8th International Conference on Communications, Information System and Computer Engineering (CISCE) 2026* [[paper](https://arxiv.org/abs/2604.00020)]
  <sub>In many real-world applications, such as customer feedback monitoring, brand reputation management, and product health tracking, understanding the temporal dynamics of user sentiment is crucial for early detection of ano…</sub>
- [2026/03] **CMHL: Contrastive Multi-Head Learning for Emotionally Consistent Text Classification** *arXiv* [[paper](https://arxiv.org/abs/2603.14078)]
  <sub>Textual Emotion Classification (TEC) is one of the most difficult NLP tasks. State of the art approaches rely on Large language models (LLMs) and multi-model ensembles. In this study, we challenge the assumption that lar…</sub>
- [2026/03] **Nuanced Emotion Recognition Based on a Segment-based MLLM Framework Leveraging Qwen3-Omni for AH Detection** *arXiv* [[paper](https://arxiv.org/abs/2603.13406)]
  <sub>Emotion recognition in videos is a pivotal task in affective computing, where identifying subtle psychological states such as Ambivalence and Hesitancy holds significant value for behavioral intervention and digital heal…</sub>
- [2026/02] **A Mixture-of-Experts Model for Multimodal Emotion Recognition in Conversations** *arXiv* [[paper](https://arxiv.org/abs/2602.23300)]
  <sub>Emotion Recognition in Conversations (ERC) presents unique challenges, requiring models to capture the temporal flow of multi-turn dialogues and to effectively integrate cues from multiple modalities. We propose Mixture…</sub>
- [2026/02] **Improving Neural Argumentative Stance Classification in Controversial Topics with Emotion-Lexicon Features** *arXiv* [[paper](https://arxiv.org/abs/2602.22846)]
  <sub>Argumentation mining comprises several subtasks, among which stance classification focuses on identifying the standpoint expressed in an argumentative text toward a specific target topic. While arguments-especially about…</sub>
- [2026/01] **C-GRASP: Clinically-Grounded Reasoning for Affective Signal Processing** *arXiv* [[paper](https://arxiv.org/abs/2601.10342)]
  <sub>Heart rate variability (HRV) is a pivotal noninvasive marker for autonomic monitoring; however, applying Large Language Models (LLMs) to HRV interpretation is hindered by physiological hallucinations. These include respi…</sub>
- [2026/01] **Multi-Stage Evolutionary Model Merging with Meta Data Driven Curriculum Learning for Sentiment-Specialized Large Language Modeling** *Decision Support Systems 2027* [[paper](https://arxiv.org/abs/2601.06780)]
  <sub>The emergence of large language models (LLMs) has significantly transformed natural language processing (NLP), enabling more generalized models to perform various tasks with minimal training. However, traditional sentime…</sub>
- [2026/01] **Automatic Classifiers Underdetect Emotions Expressed by Men** *arXiv* [[paper](https://arxiv.org/abs/2601.04730)]
  <sub>The widespread adoption of automatic sentiment and emotion classifiers makes it important to ensure that these tools perform reliably across different populations. Yet their reliability is typically assessed using benchm…</sub>
- [2025/12] **Confidence-Credibility Aware Weighted Ensembles of Small LLMs Outperform Large LLMs in Emotion Detection** *arXiv* [[paper](https://arxiv.org/abs/2512.17630)]
  <sub>This paper introduces a confidence-weighted, credibility-aware ensemble framework for text-based emotion detection, inspired by Condorcet's Jury Theorem (CJT). Unlike conventional ensembles that often rely on homogeneous…</sub>
- [2025/12] **Emotion Recognition in Signers** *arXiv* [[paper](https://arxiv.org/abs/2512.15376)]
  <sub>Recognition of signers' emotions suffers from one theoretical challenge and one practical challenge, namely, the overlap between grammatical and affective facial expressions and the scarcity of data for model training. T…</sub>
- [2025/12] **Unveiling User Perceptions in the Generative AI Era: A Sentiment-Driven Evaluation of AI Educational Apps' Role in Digital Transformation of e-Teaching** *arXiv* [[paper](https://arxiv.org/abs/2512.11934)]
  <sub>The rapid integration of generative artificial intelligence into education has driven digital transformation in e-teaching, yet user perceptions of AI educational apps remain underexplored. This study performs a sentimen…</sub>
- [2025/11] **Can LLMs Faithfully Explain Themselves in Low-Resource Languages? A Case Study on Emotion Detection in Persian** *arXiv* [[paper](https://arxiv.org/abs/2511.19719)]
  <sub>Large language models (LLMs) are increasingly used to generate self-explanations alongside their predictions, a practice that raises concerns about the faithfulness of these explanations, especially in low-resource langu…</sub>
- [2025/11] **LLMs vs. Traditional Sentiment Tools in Psychology: An Evaluation on Belgian-Dutch Narratives** *arXiv* [[paper](https://arxiv.org/abs/2511.07641)]
  <sub>Understanding emotional nuances in everyday language is crucial for computational linguistics and emotion research. While traditional lexicon-based tools like LIWC and Pattern have served as foundational instruments, Lar…</sub>
- [2025/11] **EmoBang: Detecting Emotion From Bengali Texts** *arXiv* [[paper](https://arxiv.org/abs/2511.07077)]
  <sub>Emotion detection from text seeks to identify an individual's emotional or mental state - positive, negative, or neutral - based on linguistic cues. While significant progress has been made for English and other high-res…</sub>
- [2025/11] **Acquiring Common Chinese Emotional Events Using Large Language Model** *arXiv* [[paper](https://arxiv.org/abs/2511.04989)]
  <sub>Knowledge about emotional events is an important kind of knowledge which has been applied to improve the effectiveness of different applications. However, emotional events cannot be easily acquired, especially common or…</sub>
- [2025/10] **Evaluating Emotion Recognition in Spoken Language Models on Emotionally Incongruent Speech** *IEEE International Conference on Acoustics, Speech, and Signal Processing 2025* [[paper](https://arxiv.org/abs/2510.25054)]
  <sub>Advancements in spoken language processing have driven the development of spoken language models (SLMs), designed to achieve universal audio understanding by jointly learning text and audio representations for a wide ran…</sub>
- [2025/10] **Unraveling Emotions with Pre-Trained Models** *IEEE Access 2025* [[paper](https://arxiv.org/abs/2510.19668)]
  <sub>Transformer models have significantly advanced the field of emotion recognition. However, there are still open challenges when exploring open-ended queries for Large Language Models (LLMs). Although current models offer…</sub>
- [2025/10] **Integrating Large Language Models and Reinforcement Learning for Sentiment-Driven Quantitative Trading** *arXiv* [[paper](https://arxiv.org/abs/2510.10526)]
  <sub>This research develops a sentiment-driven quantitative trading system that leverages a large language model, FinGPT, for sentiment analysis, and explores a novel method for signal integration using a reinforcement learni…</sub>
- [2025/10] **Sentiment Matters: An Analysis of 200 Human-SAV Interactions** *2025 IEEE 28th International Conference on Intelligent Transportation Systems (ITSC) 2025* [[paper](https://arxiv.org/abs/2510.08202)]
  <sub>Shared Autonomous Vehicles (SAVs) are likely to become an important part of the transportation system, making effective human-SAV interactions an important area of research. This paper introduces a dataset of 200 human-S…</sub>
- [2025/10] **Predicting Stock Price Movement with LLM-Enhanced Tweet Emotion Analysis** *International Joint Conference on Knowledge Discovery, Knowledge Engineering and Knowledge Management 2025* [[paper](https://arxiv.org/abs/2510.03633)]
  <sub>Accurately predicting short-term stock price movement remains a challenging task due to the market's inherent volatility and sensitivity to investor sentiment. This paper discusses a deep learning framework that integrat…</sub>
- [2025/09] **Multimodal Large Language Models Meet Multimodal Emotion Recognition and Reasoning: A Survey** *arXiv* [[paper](https://arxiv.org/abs/2509.24322)]
  <sub>In recent years, large language models (LLMs) have driven major advances in language understanding, marking a significant step toward artificial general intelligence (AGI). With increasing demands for higher-level semant…</sub>
- [2025/09] **Anatomy of a Feeling: Narrating Embodied Emotions via Large Vision-Language Models** *EMNLP 2025* [[paper](https://arxiv.org/abs/2509.19595)]
  <sub>The embodiment of emotional reactions from body parts contains rich information about our affective experiences. We propose a framework that utilizes state-of-the-art large vision-language models (LVLMs) to generate Embo…</sub>
- [2025/09] **Leveraging IndoBERT and DistilBERT for Indonesian Emotion Classification in E-Commerce Reviews** *Procedia Computer Science 2025* [[paper](https://arxiv.org/abs/2509.14611)]
  <sub>Understanding emotions in the Indonesian language is essential for improving customer experiences in e-commerce. This study focuses on enhancing the accuracy of emotion classification in Indonesian by leveraging advanced…</sub>
- [2025/09] **Fluent but Unfeeling: The Emotional Blind Spots of Language Models** *Proceedings of the International AAAI Conference on Web and Social Media 2025* [[paper](https://arxiv.org/abs/2509.09593)]
  <sub>The versatility of Large Language Models (LLMs) in natural language understanding has made them increasingly popular in mental health research. While many studies explore LLMs' capabilities in emotion recognition, a crit…</sub>
- [2025/09] **From Joy to Fear: A Benchmark of Emotion Estimation in Pop Song Lyrics** *arXiv* [[paper](https://arxiv.org/abs/2509.05617)]
  <sub>The emotional content of song lyrics plays a pivotal role in shaping listener experiences and influencing musical preferences. This paper investigates the task of multi-label emotional attribution of song lyrics by predi…</sub>
- [2025/09] **Emotionally-Aware Agents for Dispute Resolution** *arXiv* [[paper](https://arxiv.org/abs/2509.04465)]
  <sub>In conflict, people use emotional expressions to shape their counterparts' thoughts, feelings, and actions. This paper explores whether automatic text emotion recognition offers insight into this influence in the context…</sub>
- [2025/09] **E-THER: A Multimodal Dataset for Empathic AI -- Towards Emotional Mismatch Awareness** *arXiv* [[paper](https://arxiv.org/abs/2509.02100)]
  <sub>A prevalent shortfall among current empathic AI systems is their inability to recognize when verbal expressions may not fully reflect underlying emotional states. This is because the existing datasets, used for the train…</sub>
- [2025/08] **Emotion Transfer with Enhanced Prototype for Unseen Emotion Recognition in Conversation** *EMNLP 2025* [[paper](https://arxiv.org/abs/2508.19533)]
  <sub>Current Emotion Recognition in Conversation (ERC) research follows a closed-domain assumption. However, there is no clear consensus on emotion classification in psychology, which presents a challenge for models when it c…</sub>
- [2025/08] **Seeing is Believing: Emotion-Aware Audio-Visual Language Modeling for Expressive Speech Generation** *arXiv* [[paper](https://arxiv.org/abs/2508.16188)]
  <sub>We present an Audio-Visual Language Model (AVLM) for expressive speech generation by integrating full-face visual cues into a pre-trained expressive speech model. We explore multiple visual encoders and multimodal fusion…</sub>
- [2025/08] **Evaluating Open-Source Vision Language Models for Facial Emotion Recognition against Traditional Deep Learning Models** *arXiv* [[paper](https://arxiv.org/abs/2508.13524)]
  <sub>Facial Emotion Recognition (FER) is crucial for applications such as human-computer interaction and mental health diagnostics. This study presents the first empirical comparison of open-source Vision-Language Models (VLM…</sub>
- [2025/08] **In-Context Examples Matter: Improving Emotion Recognition in Conversation with Instruction Tuning** *arXiv* [[paper](https://arxiv.org/abs/2508.11889)]
  <sub>Emotion recognition in conversation (ERC) aims to identify the emotion of each utterance in a conversation, playing a vital role in empathetic artificial intelligence. With the growing of large language models (LLMs), in…</sub>
- [2025/08] **UWB at WASSA-2024 Shared Task 2: Cross-lingual Emotion Detection** *Workshop on Computational Approaches to Subjectivity, Sentiment and Social Media Analysis 2025* [[paper](https://arxiv.org/abs/2508.08650)]
  <sub>This paper presents our system built for the WASSA-2024 Cross-lingual Emotion Detection Shared Task. The task consists of two subtasks: first, to assess an emotion label from six possible classes for a given tweet in one…</sub>
- [2025/08] **Can Large Language Models Generate Effective Datasets for Emotion Recognition in Conversations?** *Procedia Computer Science 2025* [[paper](https://arxiv.org/abs/2508.05474)]
  <sub>Emotion recognition in conversations (ERC) focuses on identifying emotion shifts within interactions, representing a significant step toward advancing machine intelligence. However, ERC data remains scarce, and existing…</sub>
- [2025/08] **Resource-Limited Joint Multimodal Sentiment Reasoning and Classification via Chain-of-Thought Enhancement and Distillation** *arXiv* [[paper](https://arxiv.org/abs/2508.05234)]
  <sub>The surge in rich multimodal content on social media platforms has greatly advanced Multimodal Sentiment Analysis (MSA), with Large Language Models (LLMs) further accelerating progress in this field. Current approaches p…</sub>
- [2025/08] **Reasoning Beyond Labels: Measuring LLM Sentiment in Low-Resource, Culturally Nuanced Contexts** *arXiv* [[paper](https://arxiv.org/abs/2508.04199)]
  <sub>Sentiment analysis in low-resource, culturally nuanced contexts challenges conventional NLP approaches that assume fixed labels and universal affective expressions. We present a diagnostic framework that treats sentiment…</sub>
- [2025/08] **Multimodal Video Emotion Recognition with Reliable Reasoning Priors** *arXiv* [[paper](https://arxiv.org/abs/2508.03722)]
  <sub>This study investigates the integration of trustworthy prior reasoning knowledge from MLLMs into multimodal emotion recognition. We employ Gemini to generate fine-grained, modality-separable reasoning traces, which are i…</sub>
- [2025/08] **All Stories Are One Story: Emotional Arc Guided Procedural Game Level Generation** *arXiv* [[paper](https://arxiv.org/abs/2508.02132)]
  <sub>The emotional arc is a universal narrative structure underlying stories across cultures and media -- an idea central to structuralist narratology, often encapsulated in the phrase "all stories are one story." We present…</sub>
- [2025/08] **CSIRO-LT at SemEval-2025 Task 11: Adapting LLMs for Emotion Recognition for Multiple Languages** *arXiv* [[paper](https://arxiv.org/abs/2508.01161)]
  <sub>Detecting emotions across different languages is challenging due to the varied and culturally nuanced ways of emotional expressions. The \textit{Semeval 2025 Task 11: Bridging the Gap in Text-Based emotion} shared task w…</sub>
- [2025/07] **MGHFT: Multi-Granularity Hierarchical Fusion Transformer for Cross-Modal Sticker Emotion Recognition** *ACM Multimedia 2025* [[paper](https://arxiv.org/abs/2507.18929)]
  <sub>Although pre-trained visual models with text have demonstrated strong capabilities in visual feature extraction, sticker emotion understanding remains challenging due to its reliance on multi-view information, such as ba…</sub>
- [2025/07] **HARLF: Hierarchical Reinforcement Learning and Lightweight LLM-Driven Sentiment Integration for Financial Portfolio Optimization** *arXiv* [[paper](https://arxiv.org/abs/2507.18560)]
  <sub>This paper presents a novel hierarchical framework for portfolio optimization, integrating lightweight Large Language Models (LLMs) with Deep Reinforcement Learning (DRL) to combine sentiment signals from financial news…</sub>
- [2025/07] **Salience Adjustment for Context-Based Emotion Recognition** *IEEE International Conference on Automatic Face & Gesture Recognition 2025* [[paper](https://arxiv.org/abs/2507.15878)]
  <sub>Emotion recognition in dynamic social contexts requires an understanding of the complex interaction between facial expressions and situational cues. This paper presents a salience-adjusted framework for context-aware emo…</sub>
- [2025/07] **MEKiT: Multi-source Heterogeneous Knowledge Injection Method via Instruction Tuning for Emotion-Cause Pair Extraction** *Annual Meeting of the Cognitive Science Society 2025* [[paper](https://arxiv.org/abs/2507.14887)]
  <sub>Although large language models (LLMs) excel in text comprehension and generation, their performance on the Emotion-Cause Pair Extraction (ECPE) task, which requires reasoning ability, is often underperform smaller langua…</sub>
- [2025/07] **Backtranslation and paraphrasing in the LLM era? Comparing data augmentation methods for emotion classification** *International Conference on Conceptual Structures 2025* [[paper](https://arxiv.org/abs/2507.14590)]
  <sub>Numerous domain-specific machine learning tasks struggle with data scarcity and class imbalance. This paper systematically explores data augmentation methods for NLP, particularly through large language models like GPT.…</sub>
- [2025/07] **Few-shot text-based emotion detection** *arXiv* [[paper](https://arxiv.org/abs/2507.05918)]
  <sub>This paper describes the approach of the Unibuc - NLP team in tackling the SemEval 2025 Workshop, Task 11: Bridging the Gap in Text-Based Emotion Detection. We mainly focused on experiments using large language models (G…</sub>
- [2025/07] **Why We Feel What We Feel: Joint Detection of Emotions and Their Opinion Triggers in E-commerce** *EMNLP 2025* [[paper](https://arxiv.org/abs/2507.04708)]
  <sub>Customer reviews on e-commerce platforms capture critical affective signals that drive purchasing decisions. However, no existing research has explored the joint task of emotion detection and explanatory span identificat…</sub>
- [2025/06] **Cultural Bias Matters: A Cross-Cultural Benchmark Dataset and Sentiment-Enriched Model for Understanding Multimodal Metaphors** *ACL 2025* [[paper](https://arxiv.org/abs/2506.06987)]
  <sub>Metaphors are pervasive in communication, making them crucial for natural language processing (NLP). Previous research on automatic metaphor processing predominantly relies on training data consisting of English samples,…</sub>
- [2025/05] **EmoNet-Face: An Expert-Annotated Benchmark for Synthetic Emotion Recognition** *arXiv* [[paper](https://arxiv.org/abs/2505.20033)]
  <sub>Effective human-AI interaction relies on AI's ability to accurately perceive and interpret human emotions. Current benchmarks for vision and vision-language models are severely limited, offering a narrow emotional spectr…</sub>
- [2025/05] **Emotion Knowledge Enhancement for Vision Large Language Models: A Self-Verification Approach for High-Quality Emotion Instruction Data Generation** *arXiv* [[paper](https://arxiv.org/abs/2505.18168)]
  <sub>Facial emotion perception in the vision large language model (VLLM) is crucial for achieving natural human-machine interaction. However, creating high-quality annotations for both coarse- and fine-grained facial emotion…</sub>
- [2025/05] **Contrastive Distillation of Emotion Knowledge from LLMs for Zero-Shot Emotion Recognition** *IEEE International Conference on Acoustics, Speech, and Signal Processing 2025* [[paper](https://arxiv.org/abs/2505.18040)]
  <sub>The ability to handle various emotion labels without dedicated training is crucial for building adaptable Emotion Recognition (ER) systems. Conventional ER models rely on training using fixed label sets and struggle to g…</sub>
- [2025/05] **JNLP at SemEval-2025 Task 11: Cross-Lingual Multi-Label Emotion Detection Using Generative Models** *arXiv* [[paper](https://arxiv.org/abs/2505.13244)]
  <sub>With the rapid advancement of global digitalization, users from different countries increasingly rely on social media for information exchange. In this context, multilingual multi-label emotion detection has emerged as a…</sub>
- [2025/05] **Performance Evaluation of Emotion Classification in Japanese Using RoBERTa and DeBERTa** *arXiv* [[paper](https://arxiv.org/abs/2505.00013)]
  <sub>Background Practical applications such as social media monitoring and customer-feedback analysis require accurate emotion detection for Japanese text, yet resource scarcity and class imbalance hinder model performance. O…</sub>
- [2025/04] **Can Third-parties Read Our Emotions?** *ACL 2025* [[paper](https://arxiv.org/abs/2504.18673)]
  <sub>Natural Language Processing tasks that aim to infer an author's private states, e.g., emotions and opinions, from their written text, typically rely on datasets annotated by third-party annotators. However, the assumptio…</sub>
- [2025/04] **Emo Pillars: Knowledge Distillation to Support Fine-Grained Context-Aware and Context-Less Emotion Classification** *ACL 2025* [[paper](https://arxiv.org/abs/2504.16856)]
  <sub>Most datasets for sentiment analysis lack context in which an opinion was expressed, often crucial for emotion understanding, and are mainly limited by a few emotion categories. Foundation large language models (LLMs) li…</sub>
- [2025/04] **Span-level Emotion-Cause-Category Triplet Extraction with Instruction Tuning LLMs and Data Augmentation** *Applied Soft Computing 2025* [[paper](https://arxiv.org/abs/2504.12331)]
  <sub>Span-level emotion-cause-category triplet extraction represents a novel and complex challenge within emotion cause analysis. This task involves identifying emotion spans, cause spans, and their associated emotion categor…</sub>
- [2025/04] **UoB-NLP at SemEval-2025 Task 11: Leveraging Adapters for Multilingual and Cross-Lingual Emotion Detection** *arXiv* [[paper](https://arxiv.org/abs/2504.08543)]
  <sub>Emotion detection in natural language processing is a challenging task due to the complexity of human emotions and linguistic diversity. While significant progress has been made in high-resource languages, emotion detect…</sub>
- [2025/04] **Dynamic Hedging Strategies in Derivatives Markets with LLM-Driven Sentiment and News Analytics** *IEEE International Joint Conference on Neural Network 2025* [[paper](https://arxiv.org/abs/2504.04295)]
  <sub>Dynamic hedging strategies are essential for effective risk management in derivatives markets, where volatility and market sentiment can greatly impact performance. This paper introduces a novel framework that leverages…</sub>
- [2025/03] **Hybrid Emotion Recognition: Enhancing Customer Interactions Through Acoustic and Textual Analysis** *arXiv* [[paper](https://arxiv.org/abs/2503.21927)]
  <sub>This research presents a hybrid emotion recognition system integrating advanced Deep Learning, Natural Language Processing (NLP), and Large Language Models (LLMs) to analyze audio and textual data for enhancing customer…</sub>
- [2025/03] **OmniVox: Zero-Shot Emotion Recognition with Omni-LLMs** *arXiv* [[paper](https://arxiv.org/abs/2503.21480)]
  <sub>The use of omni-LLMs (large language models that accept any modality as input), particularly for multimodal cognitive state tasks involving speech, is understudied. We present OmniVox, the first systematic evaluation of…</sub>
- [2025/03] **R1-Omni: Explainable Omni-Multimodal Emotion Recognition with Reinforcement Learning** *arXiv* [[paper](https://arxiv.org/abs/2503.05379)]
  <sub>In this work, we present the first application of Reinforcement Learning with Verifiable Reward (RLVR) to an Omni-multimodal large language model in the context of emotion recognition, a task where both visual and audio…</sub>
- [2025/03] **"Only ChatGPT gets me": An Empirical Analysis of GPT versus other Large Language Models for Emotion Detection in Text** *WWW 2025* [[paper](https://arxiv.org/abs/2503.04831)]
  <sub>This work investigates the capabilities of large language models (LLMs) in detecting and understanding human emotions through text. Drawing upon emotion models from psychology, we adopt an interdisciplinary perspective t…</sub>
- [2025/03] **Don't Get Too Excited -- Eliciting Emotions in LLMs** *arXiv* [[paper](https://arxiv.org/abs/2503.02457)]
  <sub>This paper investigates the challenges of affect control in large language models (LLMs), focusing on their ability to express appropriate emotional states during extended dialogues. We evaluated state-of-the-art open-we…</sub>
- [2025/02] **Polish-ASTE: Aspect-Sentiment Triplet Extraction Datasets for Polish** *International Conference on Language Resources and Evaluation 2026* [[paper](https://arxiv.org/abs/2502.20046)]
  <sub>Aspect-Sentiment Triplet Extraction (ASTE) is one of the most challenging and complex tasks in sentiment analysis. It concerns the construction of triplets that contain an aspect, its associated sentiment polarity, and a…</sub>
- [2025/02] **Exploring Emotion-Sensitive LLM-Based Conversational AI** *arXiv* [[paper](https://arxiv.org/abs/2502.08920)]
  <sub>Conversational AI chatbots have become increasingly common within the customer service industry. Despite improvements in their emotional development, they often lack the authenticity of real customer service interactions…</sub>
- [2025/02] **MultiProSE: A Multi-label Arabic Dataset for Propaganda, Sentiment, and Emotion Detection** *International Conference on Applications of Natural Language to Data Bases 2025* [[paper](https://arxiv.org/abs/2502.08319)]
  <sub>Propaganda is a form of persuasion that has been used throughout history with the intention goal of influencing people's opinions through rhetorical and psychological persuasion techniques for determined ends. Although A…</sub>
- [2025/02] **Enhancing Depression Detection with Chain-of-Thought Prompting: From Emotion to Reasoning Using Large Language Models** *Annual International Conference of the IEEE Engineering in Medicine and Biology Society 2025* [[paper](https://arxiv.org/abs/2502.05879)]
  <sub>Depression is one of the leading causes of disability worldwide, posing a severe burden on individuals, healthcare systems, and society at large. Recent advancements in Large Language Models (LLMs) have shown promise in…</sub>
- [2025/01] **NUS-Emo at SemEval-2024 Task 3: Instruction-Tuning LLM for Multimodal Emotion-Cause Analysis in Conversations** *International Workshop on Semantic Evaluation 2026* [[paper](https://arxiv.org/abs/2501.17261)]
  <sub>This paper describes the architecture of our system developed for Task 3 of SemEval-2024: Multimodal Emotion-Cause Analysis in Conversations. Our project targets the challenges of subtask 2, dedicated to Multimodal Emoti…</sub>
- [2025/01] **Detecting harassment and defamation in cyberbullying with emotion-adaptive training** *International Conference on Web and Social Media 2025* [[paper](https://arxiv.org/abs/2501.16925)]
  <sub>Existing research on detecting cyberbullying incidents on social media has primarily concentrated on harassment and is typically approached as a binary classification task. However, cyberbullying encompasses various form…</sub>

## safety-emotion (10)

_Emotion-based attacks, backdoors, safety alignment with emotional content._

- [2026/05] **Can You Break RLVER? Probing Adversarial Robustness of RL-Trained Empathetic Agents** *arXiv* [[paper](https://arxiv.org/abs/2605.07138)]
  <sub>Reinforcement learning from verifiable emotion rewards RLVER has produced language models with strong empathetic performance, evaluated on benchmarks that assume cooperative, honest users. Yet real emotional interactions…</sub>
- [2026/04] **DSIPA: Detecting LLM-Generated Texts via Sentiment-Invariant Patterns Divergence Analysis** *arXiv* [[paper](https://arxiv.org/abs/2604.26328)]
  <sub>The rapid advancement of large language models (LLMs) presents new security challenges, particularly in detecting machine-generated text used for misinformation, impersonation, and content forgery. Most existing detectio…</sub>
- [2026/03] **Emotional Cost Functions for AI Safety: Teaching Agents to Feel the Weight of Irreversible Consequences** *arXiv* [[paper](https://arxiv.org/abs/2603.14531)]
  <sub>Humans learn from catastrophic mistakes not through numerical penalties, but through qualitative suffering that reshapes who they are. Current AI safety approaches replicate none of this. Reward shaping captures magnitud…</sub>
- [2026/03] **Gemma Needs Help: Investigating and Mitigating Emotional Instability in LLMs** *arXiv* [[paper](https://arxiv.org/abs/2603.10011)]
  <sub>Large language models can generate responses that resemble emotional distress, and this raises concerns around model reliability and safety. We introduce a set of evaluations to investigate expressions of distress in LLM…</sub>
- [2026/03] **Empathy Is Not What Changed: Clinical Assessment of Psychological Safety Across GPT Model Generations** *arXiv* [[paper](https://arxiv.org/abs/2603.09997)]
  <sub>When OpenAI deprecated GPT-4o in early 2026, thousands of users protested under #keep4o, claiming newer models had "lost their empathy." No published study has tested this claim. We conducted the first clinical measureme…</sub>
- [2026/01] **Robust Fake News Detection using Large Language Models under Adversarial Sentiment Attacks** *arXiv* [[paper](https://arxiv.org/abs/2601.15277)]
  <sub>Misinformation and fake news have become a pressing societal challenge, driving the need for reliable automated detection methods. Prior research has highlighted sentiment as an important signal in fake news detection, e…</sub>
- [2025/10] **Investigating Safety Vulnerabilities of Large Audio-Language Models Under Speaker Emotional Variations** *arXiv* [[paper](https://arxiv.org/abs/2510.16893)]
  <sub>Large audio-language models (LALMs) extend text-based LLMs with auditory understanding, offering new opportunities for multimodal applications. While their perception, reasoning, and task performance have been widely stu…</sub>
- [2025/08] **Model-Agnostic Sentiment Distribution Stability Analysis for Robust LLM-Generated Texts Detection** *arXiv* [[paper](https://arxiv.org/abs/2508.06913)]
  <sub>The rapid advancement of large language models (LLMs) has resulted in increasingly sophisticated AI-generated content, posing significant challenges in distinguishing LLM-generated text from human-written language. Exist…</sub>
- [2025/05] **Chinese Toxic Language Mitigation via Sentiment Polarity Consistent Rewrites** *EMNLP 2025* [[paper](https://arxiv.org/abs/2505.15297)]
  <sub>Detoxifying offensive language while preserving the speaker's original intent is a challenging yet critical goal for improving the quality of online interactions. Although large language models (LLMs) show promise in rew…</sub>
- [2025/05] **EmotionHallucer: Evaluating Emotion Hallucinations in Multimodal Large Language Models** *ICLR 2026 Poster* [[paper](https://arxiv.org/abs/2505.11405)]
  <sub>Emotion understanding is a critical yet challenging task. Recent advances in Multimodal Large Language Models (MLLMs) have significantly enhanced their capabilities in this area. However, MLLMs often suffer from hallucin…</sub>

## applications (10)

_Domain applications: mental health, education, customer service, healthcare._

- [2026/04] **Can "AI" Be a Doctor? A Study of Empathy, Readability, and Alignment in Clinical LLMs** *arXiv* [[paper](https://arxiv.org/abs/2604.20791)]
  <sub>Large Language Models (LLMs) are increasingly deployed in healthcare, yet their communicative alignment with clinical standards remains insufficiently quantified. We conduct a multidimensional evaluation of general-purpo…</sub>
- [2026/04] **LLMs can persuade only psychologically susceptible humans on societal issues, via trust in AI and emotional appeals, amid logical fallacies** *arXiv* [[paper](https://arxiv.org/abs/2604.16935)]
  <sub>Scarce longitudinal evidence examines LLMs' persuasiveness and humanness along time-evolving psychological frameworks. We introduce Talk2AI, a longitudinal framework quantifying psycho-social, reasoning and affective dim…</sub>
- [2026/02] **AI chatbots versus human healthcare professionals: a systematic review and meta-analysis of empathy in patient care** *medRxiv 2027* [[paper](https://arxiv.org/abs/2602.05628)]
  <sub>Background: Empathy is widely recognized for improving patient outcomes, including reduced pain and anxiety and improved satisfaction, and its absence can cause harm. Meanwhile, use of artificial intelligence (AI)-based…</sub>
- [2026/01] **From Generation to Collaboration: Using LLMs to Edit for Empathy in Healthcare** *arXiv* [[paper](https://arxiv.org/abs/2601.15558)]
  <sub>Clinical empathy is essential for patient care, but physicians need continually balance emotional warmth with factual precision under the cognitive and emotional constraints of clinical practice. This study investigates…</sub>
- [2025/12] **From Visual Perception to Deep Empathy: An Automated Assessment Framework for House-Tree-Person Drawings Using Multimodal LLMs and Multi-Agent Collaboration** *arXiv* [[paper](https://arxiv.org/abs/2512.21360)]
  <sub>Background: The House-Tree-Person (HTP) drawing test, introduced by John Buck in 1948, remains a widely used projective technique in clinical psychology. However, it has long faced challenges such as heterogeneous scorin…</sub>
- [2025/12] **Lost without translation -- Can transformer (language models) understand mood states?** *arXiv* [[paper](https://arxiv.org/abs/2512.00274)]
  <sub>Background: Large Language Models show promise in psychiatry but are English-centric. Their ability to understand mood states in other languages is unclear, as different languages have their own idioms of distress. Aim:…</sub>
- [2025/08] **Do Ethical AI Principles Matter to Users? A Large-Scale Analysis of User Sentiment and Satisfaction** *Telematics and informatics 2025* [[paper](https://arxiv.org/abs/2508.05913)]
  <sub>As AI systems become increasingly embedded in organizational workflows and consumer applications, ethical principles such as fairness, transparency, and robustness have been widely endorsed in policy and industry guideli…</sub>
- [2025/07] **Training language models to be warm and empathetic makes them less reliable and more sycophantic** *arXiv* [[paper](https://arxiv.org/abs/2507.21919)]
  <sub>Artificial intelligence (AI) developers are increasingly building language models with warm and empathetic personas that millions of people now use for advice, therapy, and companionship. Here, we show how this creates a…</sub>
- [2025/03] **Satisfactory Medical Consultation based on Terminology-Enhanced Information Retrieval and Emotional In-Context Learning** *arXiv* [[paper](https://arxiv.org/abs/2503.17876)]
  <sub>Recent advancements in Large Language Models (LLMs) have marked significant progress in understanding and responding to medical inquiries. However, their performance still falls short of the standards set by professional…</sub>
- [2025/02] **Scaffolding Empathy: Training Counselors with Simulated Patients and Utterance-level Performance Visualizations** *International Conference on Human Factors in Computing Systems 2025* [[paper](https://arxiv.org/abs/2502.18673)]
  <sub>Learning therapeutic counseling involves significant role-play experience with mock patients, with current manual training methods providing only intermittent granular feedback. We seek to accelerate and optimize counsel…</sub>

## other (61)

_Emotion+LLM but didn't fit other buckets._

- [2026/05] **Towards Emotion Consistency Analysis of Large Language Models in Emotional Conversational Contexts** *arXiv* [[paper](https://arxiv.org/abs/2605.06476)]
  <sub>In this work, we conduct an analysis to examine the consistency of Large Language Models (LLMs) with respect to their own generated responses in an emotionally-driven conversational context. Specifically, the text genera…</sub>
- [2026/04] **EAD-Net: Emotion-Aware Talking Head Generation with Spatial Refinement and Temporal Coherence** *arXiv* [[paper](https://arxiv.org/abs/2604.23325)]
  <sub>Emotionally talking head video generation aims to generate expressive portrait videos with accurate lip synchronization and emotional facial expressions. Current methods rely on simple emotional labels, leading to insuff…</sub>
- [2026/04] **Consistency Analysis of Sentiment Predictions using Syntactic & Semantic Context Assessment Summarization (SSAS)** *arXiv* [[paper](https://arxiv.org/abs/2604.15547)]
  <sub>The fundamental challenge of using Large Language Models (LLMs) for reliable, enterprise-grade analytics, such as sentiment prediction, is the conflict between the LLMs' inherent stochasticity (generative, non-determinis…</sub>
- [2026/04] **From Feelings to Metrics: Understanding and Formalizing How Users Vibe-Test LLMs** *arXiv* [[paper](https://arxiv.org/abs/2604.14137)]
  <sub>Evaluating LLMs is challenging, as benchmark scores often fail to capture models' real-world usefulness. Instead, users often rely on ``vibe-testing'': informal experience-based evaluation, such as comparing models on co…</sub>
- [2026/04] **ARGen: Affect-Reinforced Generative Augmentation towards Vision-based Dynamic Emotion Perception** *arXiv* [[paper](https://arxiv.org/abs/2604.12255)]
  <sub>Dynamic facial expression recognition in the wild remains challenging due to data scarcity and long-tail distributions, which hinder models from effectively learning the temporal dynamics of scarce emotions. To address t…</sub>
- [2026/04] **SenseAI: A Human-in-the-Loop Dataset for RLHF-Aligned Financial Sentiment Reasoning** *arXiv* [[paper](https://arxiv.org/abs/2604.05135)]
  <sub>We introduce SenseAI, a human-in-the-loop (HITL) validated financial sentiment dataset designed to capture not only model outputs but the full reasoning process behind them. Unlike existing resources, SenseAI incorporate…</sub>
- [2026/03] **Beyond Polarity: Multi-Dimensional LLM Sentiment Signals for WTI Crude Oil Futures Return Prediction** *arXiv* [[paper](https://arxiv.org/abs/2603.11408)]
  <sub>Forecasting crude oil prices remains challenging because market-relevant information is embedded in large volumes of unstructured news and is not fully captured by traditional polarity-based sentiment measures. This pape…</sub>
- [2026/03] **StreamVoiceAnon+: Emotion-Preserving Streaming Speaker Anonymization via Frame-Level Acoustic Distillation** *arXiv* [[paper](https://arxiv.org/abs/2603.06079)]
  <sub>We address the challenge of preserving emotional content in streaming speaker anonymization (SA). Neural audio codec language models trained for audio continuation tend to degrade source emotion: content tokens discard e…</sub>
- [2026/03] **Optimizing What We Trust: Reliability-Guided QUBO Selection of Multi-Agent Weak Framing Signals for Arabic Sentiment Prediction** *Proceedings of the 2nd Workshop on NLP for Languages Using Arabic Script 2026* [[paper](https://arxiv.org/abs/2603.04416)]
  <sub>Framing detection in Arabic social media is difficult due to interpretive ambiguity, cultural grounding, and limited reliable supervision. Existing LLM-based weak supervision methods typically rely on label aggregation,…</sub>
- [2026/03] **EMPA: Evaluating Persona-Aligned Empathy as a Process** *arXiv* [[paper](https://arxiv.org/abs/2603.00552)]
  <sub>Evaluating persona-aligned empathy in LLM-based dialogue agents remains challenging. User states are latent, feedback is sparse and difficult to verify in situ, and seemingly supportive turns can still accumulate into tr…</sub>
- [2026/03] **Personalization Increases Affective Alignment but Has Role-Dependent Effects on Epistemic Independence in LLMs** *arXiv* [[paper](https://arxiv.org/abs/2603.00024)]
  <sub>Large Language Models (LLMs) are prone to sycophantic behavior, uncritically conforming to user beliefs. As models increasingly condition responses on user-specific context (personality traits, preferences, conversation…</sub>
- [2026/02] **MERRY: Semantically Decoupled Evaluation of Multimodal Emotional and Role Consistencies of Role-Playing Agents** *arXiv* [[paper](https://arxiv.org/abs/2602.21941)]
  <sub>Multimodal Role-Playing Agents (MRPAs) are attracting increasing attention due to their ability to deliver more immersive multimodal emotional interactions. However, existing studies still rely on pure textual benchmarks…</sub>
- [2026/02] **Extracting Consumer Insight from Text: A Large Language Model Approach to Emotion and Evaluation Measurement** *arXiv* [[paper](https://arxiv.org/abs/2602.15312)]
  <sub>Accurately measuring consumer emotions and evaluations from unstructured text remains a core challenge for marketing research and practice. This study introduces the Linguistic eXtractor (LX), a fine-tuned, large languag…</sub>
- [2026/02] **NarraScore: Bridging Visual Narrative and Musical Dynamics via Hierarchical Affective Control** *arXiv* [[paper](https://arxiv.org/abs/2602.09070)]
  <sub>Synthesizing coherent soundtracks for long-form videos remains a formidable challenge, currently stalled by three critical impediments: computational scalability, temporal coherence, and, most critically, a pervasive sem…</sub>
- [2026/02] **Weak to Strong: VLM-Based Pseudo-Labeling as a Weakly Supervised Training Strategy in Multimodal Video-based Hidden Emotion Understanding Tasks** *arXiv* [[paper](https://arxiv.org/abs/2602.08057)]
  <sub>To tackle the automatic recognition of "concealed emotions" in videos, this paper proposes a multimodal weak-supervision framework and achieves state-of-the-art results on the iMiGUE tennis-interview dataset. First, YOLO…</sub>
- [2026/02] **Bridging Speech, Emotion, and Motion: a VLM-based Multimodal Edge-deployable Framework for Humanoid Robots** *arXiv* [[paper](https://arxiv.org/abs/2602.07434)]
  <sub>Effective human-robot interaction requires emotionally rich multimodal expressions, yet most humanoid robots lack coordinated speech, facial expressions, and gestures. Meanwhile, real-world deployment demands on-device s…</sub>
- [2026/02] **Evaluating Prompt Engineering Strategies for Sentiment Control in AI-Generated Texts** *arXiv* [[paper](https://arxiv.org/abs/2602.06692)]
  <sub>The groundbreaking capabilities of Large Language Models (LLMs) offer new opportunities for enhancing human-computer interaction through emotion-adaptive Artificial Intelligence (AI). However, deliberately controlling th…</sub>
- [2026/01] **More Code, Less Reuse: Investigating Code Quality and Reviewer Sentiment towards AI-generated Pull Requests** *arXiv* [[paper](https://arxiv.org/abs/2601.21276)]
  <sub>Large Language Model (LLM) Agents are advancing quickly, with the increasing leveraging of LLM Agents to assist in development tasks such as code generation. While LLM Agents accelerate code generation, studies indicate…</sub>
- [2026/01] **Encoding Emotion Through Self-Supervised Eye Movement Reconstruction** *IEEE International Conference on Acoustics, Speech, and Signal Processing 2026* [[paper](https://arxiv.org/abs/2601.12534)]
  <sub>The relationship between emotional expression and eye movement is well-documented, with literature establishing gaze patterns are reliable indicators of emotion. However, most studies utilize specialized, high-resolution…</sub>
- [2026/01] **Do You Trust Me? Cognitive-Affective Signatures of Trustworthiness in Large Language Models** *WWW 2027* [[paper](https://arxiv.org/abs/2601.10719)]
  <sub>Perceived trustworthiness underpins how users navigate online information, yet it remains unclear whether large language models (LLMs),increasingly embedded in search, recommendation, and conversational systems, represen…</sub>
- [2025/12] **Emotion-Inspired Learning Signals (EILS): A Homeostatic Framework for Adaptive Autonomous Agents** *arXiv* [[paper](https://arxiv.org/abs/2512.22200)]
  <sub>The ruling method in modern Artificial Intelligence spanning from Deep Reinforcement Learning (DRL) to Large Language Models (LLMs) relies on a surge of static, externally defined reward functions. While this "extrinsic…</sub>
- [2025/12] **Towards Closed-Loop Embodied Empathy Evolution: Probing LLM-Centric Lifelong Empathic Motion Generation in Unseen Scenarios** *arXiv* [[paper](https://arxiv.org/abs/2512.19551)]
  <sub>In the literature, existing human-centric emotional motion generation methods primarily focus on boosting performance within a single scale-fixed dataset, largely neglecting the flexible and scale-increasing motion scena…</sub>
- [2025/12] **Spoken DialogSum: An Emotion-Rich Conversational Dataset for Spoken Dialogue Summarization** *arXiv* [[paper](https://arxiv.org/abs/2512.14687)]
  <sub>Recent audio language models can follow long conversations. However, research on emotion-aware or spoken dialogue summarization is constrained by the lack of data that links speech, summaries, and paralinguistic cues. We…</sub>
- [2025/12] **Emovectors: assessing emotional content in jazz improvisations for creativity evaluation** *BigData Congress [Services Society] 2025* [[paper](https://arxiv.org/abs/2512.08812)]
  <sub>Music improvisation is fascinating to study, being essentially a live demonstration of a creative process. In jazz, musicians often improvise across predefined chord progressions (leadsheets). How do we assess the creati…</sub>
- [2025/12] **A Hybrid Model for Stock Market Forecasting: Integrating News Sentiment and Time Series Data with Graph Neural Networks** *International Conference on AI Research 2025* [[paper](https://arxiv.org/abs/2512.08567)]
  <sub>Stock market prediction is a long-standing challenge in finance, as accurate forecasts support informed investment decisions. Traditional models rely mainly on historical prices, but recent work shows that financial news…</sub>
- [2025/12] **Learning What to Attend First: Modality-Importance-Guided Reasoning for Reliable Multimodal Emotion Understanding** *arXiv* [[paper](https://arxiv.org/abs/2512.02699)]
  <sub>In this paper, we present Modality-Importance-Guided Reasoning (MIGR), a framework designed to improve the reliability of reasoning-based multimodal emotion understanding in multimodal large language models. Although exi…</sub>
- [2025/12] **Significant Other AI: Identity, Memory, and Emotional Regulation as Long-Term Relational Intelligence** *arXiv* [[paper](https://arxiv.org/abs/2512.00418)]
  <sub>Significant Others (SOs) stabilize identity, regulate emotion, and support narrative meaning-making, yet many people today lack access to such relational anchors. Recent advances in large language models and memory-augme…</sub>
- [2025/12] **Art2Music: Generating Music for Art Images with Multi-modal Feeling Alignment** *2025 5th International Conference on Robotics, Automation, and Artificial Intelligence (RAAI) 2025* [[paper](https://arxiv.org/abs/2512.00120)]
  <sub>With the rise of AI-generated content (AIGC), generating perceptually natural and feeling-aligned music from multimodal inputs has become a central challenge. Existing approaches often rely on explicit emotion labels tha…</sub>
- [2025/11] **Detecting and Steering LLMs' Empathy in Action** *arXiv* [[paper](https://arxiv.org/abs/2511.16699)]
  <sub>We investigate empathy-in-action -- the willingness to sacrifice task efficiency to address human needs -- as a linear direction in LLM activation space. Using contrastive prompts grounded in the Empathy-in-Action (EIA)…</sub>
- [2025/11] **The truth is no diaper: Human and AI-generated associations to emotional words** *arXiv* [[paper](https://arxiv.org/abs/2511.04077)]
  <sub>Human word associations are a well-known method of gaining insight into the internal mental lexicon, but the responses spontaneously offered by human participants to word cues are not always predictable as they may be in…</sub>
- [2025/11] **From Measurement to Expertise: Empathetic Expert Adapters for Context-Based Empathy in Conversational AI Agents** *arXiv* [[paper](https://arxiv.org/abs/2511.03143)]
  <sub>Empathy is a critical factor in fostering positive user experiences in conversational AI. While models can display empathy, it is often generic rather than tailored to specific tasks and contexts. In this work, we introd…</sub>
- [2025/11] **The Biased Oracle: Assessing LLMs' Understandability and Empathy in Medical Diagnoses** *arXiv* [[paper](https://arxiv.org/abs/2511.00924)]
  <sub>Large language models (LLMs) show promise for supporting clinicians in diagnostic communication by generating explanations and guidance for patients. Yet their ability to produce outputs that are both understandable and…</sub>
- [2025/10] **CosmoCore Affective Dream-Replay Reinforcement Learning for Code Generation** *arXiv* [[paper](https://arxiv.org/abs/2510.18895)]
  <sub>We introduce CosmoCore, a neuroscience-inspired reinforcement learning (RL) architecture that integrates affective signals to enhance code generation in large language models (LLMs). Motivated by human and animal learnin…</sub>
- [2025/10] **Do Audio LLMs Really LISTEN, or Just Transcribe? Measuring Lexical vs. Acoustic Emotion Cues Reliance** *ACL 2025* [[paper](https://arxiv.org/abs/2510.10444)]
  <sub>Understanding emotion from speech requires sensitivity to both lexical and acoustic cues. However, it remains unclear whether large audio language models (LALMs) genuinely process acoustic information or rely primarily o…</sub>
- [2025/10] **Taking a SEAT: Predicting Value Interpretations from Sentiment, Emotion, Argument, and Topic Annotations** *arXiv* [[paper](https://arxiv.org/abs/2510.01976)]
  <sub>Our interpretation of value concepts is shaped by our sociocultural background and lived experiences, and is thus subjective. Recognizing individual value interpretations is important for developing AI systems that can a…</sub>
- [2025/09] **Beyond Stars: Bridging the Gap Between Ratings and Review Sentiment with LLM** *ACS/IEEE International Conference on Computer Systems and Applications 2025* [[paper](https://arxiv.org/abs/2509.20953)]
  <sub>We present an advanced approach to mobile app review analysis aimed at addressing limitations inherent in traditional star-rating systems. Star ratings, although intuitive and popular among users, often fail to capture t…</sub>
- [2025/09] **Interpreting Public Sentiment in Diplomacy Events: A Counterfactual Analysis Framework Using Large Language Models** *arXiv* [[paper](https://arxiv.org/abs/2509.20367)]
  <sub>Diplomatic events consistently prompt widespread public discussion and debate. Public sentiment plays a critical role in diplomacy, as a good sentiment provides vital support for policy implementation, helps resolve inte…</sub>
- [2025/09] **SENSE-7: Taxonomy and Dataset for Measuring User Perceptions of Empathy in Sustained Human-AI Conversations** *arXiv* [[paper](https://arxiv.org/abs/2509.16437)]
  <sub>Empathy is increasingly recognized as a key factor in human-AI communication, yet conventional approaches to "digital empathy" often focus on simulating internal, human-like emotional states while overlooking the inheren…</sub>
- [2025/09] **Prompt Stability in Code LLMs: Measuring Sensitivity across Emotion- and Personality-Driven Variations** *arXiv* [[paper](https://arxiv.org/abs/2509.13680)]
  <sub>Code generation models are widely used in software development, yet their sensitivity to prompt phrasing remains under-examined. Identical requirements expressed with different emotions or communication styles can yield…</sub>
- [2025/09] **Annotation and modeling of emotions in a textual corpus: an evaluative approach** *arXiv* [[paper](https://arxiv.org/abs/2509.01260)]
  <sub>Emotion is a crucial phenomenon in the functioning of human beings in society. However, it remains a widely open subject, particularly in its textual manifestations. This paper examines an industrial corpus manually anno…</sub>
- [2025/08] **Detecting Hope, Hate, and Emotion in Arabic Textual Speech and Multi-modal Memes Using Large Language Models** *arXiv* [[paper](https://arxiv.org/abs/2508.15810)]
  <sub>The rise of social media and online communication platforms has led to the spread of Arabic textual posts and memes as a key form of digital expression. While these contents can be humorous and informative, they are also…</sub>
- [2025/08] **Every 28 Days the AI Dreams of Soft Skin and Burning Stars: Scaffolding AI Agents with Hormones and Emotions** *arXiv* [[paper](https://arxiv.org/abs/2508.11829)]
  <sub>Despite significant advances, AI systems struggle with the frame problem: determining what information is contextually relevant from an exponentially large possibility space. We hypothesize that biological rhythms, parti…</sub>
- [2025/08] **Dual Information Speech Language Models for Emotional Conversations** *IEEE International Conference on Multimedia and Expo 2025* [[paper](https://arxiv.org/abs/2508.08095)]
  <sub>Conversational systems relying on text-based large language models (LLMs) often overlook paralinguistic cues, essential for understanding emotions and intentions. Speech-language models (SLMs), which use speech as input,…</sub>
- [2025/08] **Event-Aware Sentiment Factors from LLM-Augmented Financial Tweets: A Transparent Framework for Interpretable Quant Trading** *arXiv* [[paper](https://arxiv.org/abs/2508.07408)]
  <sub>In this study, we wish to showcase the unique utility of large language models (LLMs) in financial semantic annotation and alpha signal discovery. Leveraging a corpus of company-related tweets, we use an LLM to automatic…</sub>
- [2025/08] **Multimodal Large Language Models for End-to-End Affective Computing: Benchmarking and Boosting with Generative Knowledge Prompting** *arXiv* [[paper](https://arxiv.org/abs/2508.02429)]
  <sub>Multimodal Affective Computing (MAC) aims to recognize and interpret human emotions by integrating information from diverse modalities such as text, video, and audio. Recent advancements in Multimodal Large Language Mode…</sub>
- [2025/07] **Think-Before-Draw: Decomposing Emotion Semantics & Fine-Grained Controllable Expressive Talking Head Generation** *arXiv* [[paper](https://arxiv.org/abs/2507.12761)]
  <sub>Emotional talking-head generation has emerged as a pivotal research area at the intersection of computer vision and multimodal artificial intelligence, with its core value lying in enhancing human-computer interaction th…</sub>
- [2025/07] **Emotionally Intelligent Task-oriented Dialogue Systems: Architecture, Representation, and Optimisation** *arXiv* [[paper](https://arxiv.org/abs/2507.01594)]
  <sub>Task-oriented dialogue (ToD) systems are designed to help users achieve specific goals through natural language interaction. While recent advances in large language models (LLMs) have significantly improved linguistic fl…</sub>
- [2025/06] **Using Vision Language Models to Detect Students' Academic Emotion through Facial Expressions** *arXiv* [[paper](https://arxiv.org/abs/2506.10334)]
  <sub>Students' academic emotions significantly influence their social behavior and learning performance. Traditional approaches to automatically and accurately analyze these emotions have predominantly relied on supervised ma…</sub>
- [2025/06] **Prompt-Unseen-Emotion: Zero-shot Expressive Speech Synthesis with Prompt-LLM Contextual Knowledge for Mixed Emotions** *arXiv* [[paper](https://arxiv.org/abs/2506.02742)]
  <sub>Existing expressive text-to-speech (TTS) systems primarily model a limited set of categorical emotions, whereas human conversations extend far beyond these predefined emotions, making it essential to explore more diverse…</sub>
- [2025/06] **Analysis of LLM Bias (Chinese Propaganda & Anti-US Sentiment) in DeepSeek-R1 vs. ChatGPT o3-mini-high** *arXiv* [[paper](https://arxiv.org/abs/2506.01814)]
  <sub>Large language models (LLMs) increasingly shape public understanding and civic decisions, yet their ideological neutrality is a growing concern. While existing research has explored various forms of LLM bias, a direct, c…</sub>
- [2025/05] **Correspondence of high-dimensional emotion structures elicited by video clips between humans and Multimodal LLMs** *Scientific Reports 2025* [[paper](https://arxiv.org/abs/2505.12746)]
  <sub>Recent studies have revealed that human emotions exhibit a high-dimensional, complex structure. A full capturing of this complexity requires new approaches, as conventional models that disregard high dimensionality risk…</sub>
- [2025/05] **Sentience Quest: Towards Embodied, Emotionally Adaptive, Self-Evolving, Ethically Aligned Artificial General Intelligence** *arXiv* [[paper](https://arxiv.org/abs/2505.12229)]
  <sub>Previous artificial intelligence systems, from large language models to autonomous robots, excel at narrow tasks but lacked key qualities of sentient beings: intrinsic motivation, affective interiority, autobiographical…</sub>
- [2025/04] **Detecting Effects of AI-Mediated Communication on Language Complexity and Sentiment** *WWW 2025* [[paper](https://arxiv.org/abs/2504.19556)]
  <sub>Given the subtle human-like effects of large language models on linguistic patterns, this study examines shifts in language over time to detect the impact of AI-mediated communication (AI- MC) on social media. We compare…</sub>
- [2025/03] **Exploring the Effect of Robotic Embodiment and Empathetic Tone of LLMs on Empathy Elicitation** *arXiv* [[paper](https://arxiv.org/abs/2503.20518)]
  <sub>This study investigates the elicitation of empathy toward a third party through interaction with social agents. Participants engaged with either a physical robot or a voice-enabled chatbot, both driven by a large languag…</sub>
- [2025/03] **Assessing the Reliability and Validity of GPT-4 in Annotating Emotion Appraisal Ratings** *Computational Linguistics 2025* [[paper](https://arxiv.org/abs/2503.16883)]
  <sub>Appraisal theories suggest that emotions arise from subjective evaluations of events, referred to as appraisals. The taxonomy of appraisals is quite diverse, and they are usually given ratings on a Likert scale to be ann…</sub>
- [2025/03] **DreamLLM-3D: Affective Dream Reliving using Large Language Model and 3D Generative AI** *arXiv* [[paper](https://arxiv.org/abs/2503.16439)]
  <sub>We present DreamLLM-3D, a composite multimodal AI system behind an immersive art installation for dream re-experiencing. It enables automated dream content analysis for immersive dream-reliving, by integrating a Large La…</sub>
- [2025/03] **Omni-SILA: Towards Omni-scene Driven Visual Sentiment Identifying, Locating and Attributing in Videos** *WWW 2025* [[paper](https://arxiv.org/abs/2503.00049)]
  <sub>Prior studies on Visual Sentiment Understanding (VSU) primarily rely on the explicit scene information (e.g., facial expression) to judge visual sentiments, which largely ignore implicit scene information (e.g., human ac…</sub>
- [2025/02] **Analyzing User Perceptions of Large Language Models (LLMs) on Reddit: Sentiment and Topic Modeling of ChatGPT and DeepSeek Discussions** *arXiv* [[paper](https://arxiv.org/abs/2502.18513)]
  <sub>While there is an increased discourse on large language models (LLMs) like ChatGPT and DeepSeek, there is no comprehensive understanding of how users of online platforms, like Reddit, perceive these models. This is an im…</sub>
- [2025/02] **SYNTHEMPATHY: A Scalable Empathy Corpus Generated Using LLMs Without Any Crowdsourcing** *arXiv* [[paper](https://arxiv.org/abs/2502.17857)]
  <sub>Previous research has shown that humans are more receptive towards language models that that exhibit empathetic behavior. While empathy is essential for developing helpful dialogue agents, very few large corpora containi…</sub>
- [2025/02] **Exploring Sentiment Manipulation by LLM-Enabled Intelligent Trading Agents** *arXiv* [[paper](https://arxiv.org/abs/2502.16343)]
  <sub>Companies across all economic sectors continue to deploy large language models at a rapid pace. Reinforcement learning is experiencing a resurgence of interest due to its association with the fine-tuning of language mode…</sub>
- [2025/01] **Decoding the Flow: CauseMotion for Emotional Causality Analysis in Long-form Conversations** *Advanced Video and Signal Based Surveillance 2025* [[paper](https://arxiv.org/abs/2501.00778)]
  <sub>Long-sequence causal reasoning seeks to uncover causal relationships within extended time series data but is hindered by complex dependencies and the challenges of validating causal links. To address the limitations of l…</sub>
