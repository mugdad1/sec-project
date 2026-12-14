# Securing Large Language Models and Generative AI Systems: A Lifecycle Analysis of Threats, Defences, and Open Gaps

**Course:** CS 320 Computer Security  
**Department of Computer Sciences, King Faisal University**  
**First Semester 2026–2027**

## Table of Contents

Abstract  
I. Introduction  
II. Discussion and Analysis of Related Work  
A. Data and Training-Time Security  
B. Model and Weights Security  
C. Inference and Application Security  
D. Governance, Evaluation, and a Lifecycle Framework  
III. Conclusion  
References


## Abstract

Generative AI systems built on large language models (LLMs) are now embedded in search, coding, and customer service, making their security a systems problem rather than a model-only concern. This report examines the principal threats to LLM-based systems and the controls proposed to counter them. It organises the discussion around three technical layers—training data, model weights, and inference-time applications—showing that each exposes distinct attacks: data poisoning and memorisation, model extraction and membership inference, and prompt injection and jailbreaking. It then reviews governance frameworks, including the NIST AI Risk Management Framework, the NIST adversarial-machine-learning taxonomy, the OWASP Top 10 for LLM Applications, and MITRE ATLAS. The report argues that no single control is sufficient and proposes a defence-in-depth view combining layer-specific mitigations with continuous risk management and red teaming. It closes with open problems, notably weak benchmarks and evolving attacks on agentic and multimodal systems.

## I. Introduction

Generative AI based on large language models has moved quickly from research prototypes to production systems. Organisations in finance, healthcare, and education now deploy assistants that summarise documents, answer customer queries, and call external tools. This adoption widens the attack surface: the model consumes untrusted text, produces text that other systems may execute, and can act through APIs with real privileges [1], [2].

Research on LLM security has grown rapidly but remains fragmented. Individual studies examine particular attacks or evaluate particular defences. Practitioners need an integrated view that connects these findings across the life cycle of a system. Standards such as the NIST adversarial-machine-learning taxonomy provide a shared vocabulary [3], and the NIST AI Risk Management Framework describes how risk should be governed [4], but neither supplies a complete engineering recipe for a deployed LLM application.

This report addresses that gap with a lifecycle analysis. It asks three questions: what are the main threats at each layer of an LLM system, which defences are available, and where do those defences fall short? Section II answers these questions layer by layer—data and training, model and weights, inference and application—then examines the governance and evaluation practices that cut across all three. Section III draws the findings together and identifies directions for future work.

## II. Discussion and Analysis of Related Work

### A. Data and Training-Time Security

Large language models are only as trustworthy as the data used to train them. Because modern models are trained on web-scale corpora that are crawled, filtered, and reused with limited human review, the training pipeline is a broad attack surface rather than a passive input. NIST's adversarial machine-learning taxonomy classifies poisoning as a life-cycle attack in which an adversary deliberately corrupts training data to influence later model behaviour [3], and OWASP ranks data and model poisoning among the top LLM risks for 2025 [2].

Poisoning is not only theoretical. Carlini et al. [5] show that web-scale datasets can be poisoned practically and at low cost, for example by purchasing expired domains whose content is later scraped or by exploiting periodically refreshed snapshots of widely used datasets. An attacker who controls a small fraction of the corpus can therefore steer model behaviour, degrade accuracy, or plant hidden associations that surface only for specific inputs. The same corpus creates a privacy problem: models can memorise and later reproduce fragments of their training data, including sensitive text, turning the training set into a potential disclosure channel [6].

Defences operate at the data layer. Organisations can document data provenance, restrict crawling to trusted sources, filter and deduplicate content, remove sensitive records before training, and probe for memorisation with extraction methods [6]. These controls reduce risk but do not remove it: web-scale data is difficult to audit completely, and a poisoned or memorised association may remain latent until a specific prompt activates it.

The implication is that LLM security begins before a model is trained. Data-layer controls are necessary but insufficient, so they must be combined with protections at the model and inference layers.

### B. Model and Weights Security

Model weights concentrate both commercial value and statistical traces of the data used to produce them, which makes the model artefact a security boundary in its own right rather than a passive component behind a perimeter. Tramèr et al. [7] demonstrated that an adversary restricted to a prediction interface can still reconstruct a functionally equivalent model, so that extraction compromises the confidentiality of the owner's intellectual property and simultaneously supplies a substitute platform for later attacks. That study examined smaller classifiers, so the LLM risk is extrapolated rather than measured.

That same interface leaks information about individual training records. Membership inference, formalised by Shokri et al. [8], uses observable model outputs to decide whether a given record participated in training, effectively turning a routine prediction service into a privacy oracle. Carlini et al. [6] carried the concern into large language models by showing that such models can reproduce sensitive training text, which makes memorisation an extraction channel with direct consequences for personal data.

Integrity failures frequently originate upstream. Gu et al. [9] showed with BadNets that an outsourced model can be trojaned: it behaves normally until a trigger is supplied, then emits attacker-chosen output. Where pretrained checkpoints are downloaded and adapted rather than trained in-house, trust in a model artefact becomes an assumption requiring verification instead of inheritance. The adversarial machine learning taxonomy of Vassilev et al. [3] places such attacks alongside evasion, privacy, and abuse categories and maps each to the life-cycle stage where it occurs.

Mitigations are real but bounded. Query throttling, monitoring, and output perturbation raise the cost of extraction and inference; watermarking [10] embeds a detectable statistical signal supporting attribution of generated text; backdoor scanning and provenance checks screen contaminated checkpoints. Each reduces risk without removing it, since adversaries adapt, controls trade utility against protection, and rare triggers remain statistically hard to detect.

Model-layer assurance therefore requires that weights, and the behaviour they expose through APIs, be governed as assets across acquisition, training, and serving; LLM security is a life-cycle property, not a filter applied at deployment.

### C. Inference and Application Security

At inference time a model cannot reliably separate instructions from data: operator directives, user input, and retrieved content all arrive through the same token stream. Perez and Ribeiro [11] demonstrated that deliberately crafted inputs can override an application's intended task, either redirecting the model toward an attacker-selected objective, termed goal hijacking, or inducing it to disclose the hidden instructions it was given, termed prompt leaking. Because no architectural boundary marks which span of text should be obeyed, the prompt interface itself becomes the attack surface rather than any single endpoint.

Indirect prompt injection removes the requirement that an attacker address the model directly. Greshake et al. [1] showed that instructions concealed in documents, web pages, or other third-party material are executed once an LLM-integrated application ingests that material, letting the adversary act with the application's own permissions and connected tools. Retrieval pipelines, browsing features, and document summarisers therefore convert untrusted content into an instruction channel the operator does not control.

Jailbreaks target the alignment layer rather than application logic. Zou et al. [12] optimised adversarial suffixes that transfer across distinct aligned models, indicating that refusal behaviour depends partly on surface token patterns and can be displaced by sequences carrying no coherent argument. Wei et al. [13] attribute such failures to competing objectives, where helpfulness and safety pull against each other, and to mismatched generalisation, under which safety training covers familiar attack shapes far better than novel ones.

The OWASP Top 10 for LLM Applications locates the corresponding application risks in prompt injection (LLM01), sensitive information disclosure (LLM02), improper output handling (LLM05), excessive agency (LLM06), system prompt leakage (LLM07), and vector and embedding weaknesses (LLM08) [2]. Layered controls are the practical response: input and output filtering such as Llama Guard [14], privilege separation and least privilege for tools and credentials, sandboxed execution of tool calls, human approval before high-impact actions, and validation or encoding of model output before it reaches downstream systems. These controls are probabilistic and can be bypassed [12], [13], so they bound damage rather than certify safety. Inference security is therefore a continuous discipline that complements data- and model-layer controls.

### D. Governance, Evaluation, and a Lifecycle Framework

Governance supplies the organising logic that technical controls alone cannot provide. The NIST AI Risk Management Framework treats risk as a continuous cycle rather than a single audit: the Govern function establishes accountability, policy, and risk tolerance; Map characterises context and surfaces risks; Measure quantifies and tracks them; and Manage prioritises, responds, and allocates resources [4]. Because these functions are intended to be revisited as systems and threats change, they suit generative models, whose behaviour shifts with data, fine-tuning, and deployment context.

The NIST adversarial machine-learning taxonomy arranges attacks by life-cycle stage, attacker goals, capabilities, and knowledge, giving defenders a structured way to judge which threats apply at which point and which mitigations are proportionate [3]. Developer-facing catalogues complement this abstraction: the OWASP Top 10 for LLM Applications enumerates practical failure classes such as prompt injection, sensitive information disclosure, supply chain compromise, and excessive agency [2], while MITRE ATLAS maintains a living record of adversary tactics and techniques observed against AI systems, supporting threat modelling that stays current as adversary behaviour evolves [15]. NIST AI 100-2 is descriptive, OWASP is prescriptive but application-centric, and MITRE ATLAS is adversary-centric; only their combination covers life-cycle stage, application failure mode, and observed attacker technique [3], [2], [15].

Frameworks describe risks but do not discover them; red teaming does. Structured adversarial probing, including automated red teaming in which language models generate test cases against other language models, exposes failure modes before deployment at a scale manual testing cannot reach [16]. Findings should feed back into the Map and Measure functions rather than ending in a report.

Together these elements support a defence-in-depth framework joining the three technical layers to governance and evaluation. Controls at the data, model, and inference layers are treated as mutually reinforcing rather than substitutable, and each is wrapped by continuous monitoring, documented risk decisions, and recurring adversarial testing. Table 1 summarises the resulting coverage.

**Table 1.** Proposed defence-in-depth coverage.

| Layer | Representative threats | Example controls | Residual risk | Framework mapping |
|---|---|---|---|---|
| Data and training | Poisoning; memorisation of sensitive text [5], [6] | Provenance tracking; content filtering; extraction testing [6] | Poisoned or memorised associations may remain latent | OWASP LLM04; NIST poisoning and privacy |
| Model and weights | Extraction; membership inference; trojaned checkpoints [7], [8], [9] | Query throttling; output perturbation; watermarking; provenance checks [10] | Adversaries adapt; utility–protection trade-off | OWASP LLM03; NIST evasion and privacy |
| Inference and application | Direct and indirect prompt injection; jailbreaks [11], [1], [12], [13] | Input/output guardrails; least privilege; sandboxing; approval gates [14] | Guardrails remain probabilistic and bypassable | OWASP LLM01, LLM02, LLM05–LLM08 |
| Governance and evaluation | Unmanaged, evolving risk across all layers | NIST AI RMF cycle; ATLAS threat modelling; red teaming [4], [3], [15], [16] | Benchmarks remain immature; attacks outpace controls | NIST AI RMF; MITRE ATLAS |

Several gaps persist: attacks outpace controls, benchmarks for comparing defences remain immature, safety and utility trade off against one another, and agentic and multimodal systems raise risks that current catalogues do not yet fully capture. The framework makes lifecycle coverage explicit and auditable and confirms that securing generative AI is a continuing process.

## III. Conclusion

This report examined LLM security as a lifecycle problem spanning data, model, inference, and governance. At the data layer, poisoning and memorisation threaten both integrity and privacy; at the model layer, extraction, membership inference, and backdoors threaten confidentiality and behaviour; at the inference layer, prompt injection and jailbreaking threaten control of the application. Governance frameworks give organisations a structure for managing these risks, but they do not supply guarantees.

The central finding is that no single defence is sufficient. Effective protection requires defence in depth: layer-specific controls combined with continuous evaluation, red teaming, and monitoring. Future work should develop standardised benchmarks, improve the robustness of guardrails, and extend security analysis to agentic and multimodal systems. As LLMs take on greater autonomy, security must be designed in from the beginning rather than added after deployment.

## References

[1] K. Greshake, S. Abdelnabi, S. Mishra, C. Endres, T. Holz, and M. Fritz, "Not what you've signed up for: Compromising real-world LLM-integrated applications with indirect prompt injection," arXiv:2302.12173, 2023.

[2] OWASP GenAI Security Project, "OWASP Top 10 for LLM Applications 2025," 2025. [Online]. Available: https://genai.owasp.org/llm-top-10/. Accessed: Dec. 8, 2026.

[3] A. Vassilev, A. Oprea, A. Fordyce, H. Anderson, X. Davies, and M. Hamin, "Adversarial machine learning: A taxonomy and terminology of attacks and mitigations," NIST AI 100-2e2025, National Institute of Standards and Technology, Gaithersburg, MD, USA, Mar. 2025, doi: 10.6028/NIST.AI.100-2e2025.

[4] E. Tabassi, "Artificial Intelligence Risk Management Framework (AI RMF 1.0)," NIST AI 100-1, National Institute of Standards and Technology, Gaithersburg, MD, USA, Jan. 2023, doi: 10.6028/NIST.AI.100-1.

[5] N. Carlini, M. Jagielski, C. A. Choquette-Choo, D. Paleka, W. Pearce, H. Anderson, A. Terzis, K. Thomas, and F. Tramèr, "Poisoning web-scale training datasets is practical," in Proc. IEEE Symp. Security and Privacy (SP), 2024. arXiv:2302.10149.

[6] N. Carlini, F. Tramèr, E. Wallace, M. Jagielski, A. Herbert-Voss, K. Lee, A. Roberts, T. Brown, D. Song, Ú. Erlingsson, A. Oprea, and C. Raffel, "Extracting training data from large language models," in Proc. USENIX Security Symp., 2021. arXiv:2012.07805.

[7] F. Tramèr, F. Zhang, A. Juels, M. K. Reiter, and T. Ristenpart, "Stealing machine learning models via prediction APIs," in Proc. USENIX Security Symp., 2016.

[8] R. Shokri, M. Stronati, C. Song, and V. Shmatikov, "Membership inference attacks against machine learning models," in Proc. IEEE Symp. Security and Privacy (SP), 2017.

[9] T. Gu, B. Dolan-Gavitt, and S. Garg, "BadNets: Identifying vulnerabilities in the machine learning model supply chain," arXiv:1708.06733, 2017.

[10] J. Kirchenbauer, J. Geiping, Y. Wen, J. Katz, I. Miers, and T. Goldstein, "A watermark for large language models," in Proc. Int. Conf. Machine Learning (ICML), 2023. arXiv:2301.10226.

[11] F. Perez and I. Ribeiro, "Ignore previous prompt: Attack techniques for language models," in Proc. NeurIPS ML Safety Workshop, 2022. arXiv:2211.09527.

[12] A. Zou, Z. Wang, J. Z. Kolter, and M. Fredrikson, "Universal and transferable adversarial attacks on aligned language models," arXiv:2307.15043, 2023.

[13] A. Wei, N. Haghtalab, and J. Steinhardt, "Jailbroken: How does LLM safety training fail?" in Proc. NeurIPS, 2023. arXiv:2307.02483.

[14] H. Inan, K. Upasani, J. Chi, et al., "Llama Guard: LLM-based input-output safeguard for human-AI conversations," arXiv:2312.06674, 2023.

[15] MITRE, "ATLAS: Adversarial Threat Landscape for Artificial-Intelligence Systems." [Online]. Available: https://atlas.mitre.org/. Accessed: Dec. 8, 2026.

[16] E. Perez, S. Huang, F. Song, T. Cai, R. Ring, J. Aslanides, A. Glaese, N. McAleese, and G. Irving, "Red teaming language models with language models," in Proc. Conf. Empirical Methods in Natural Language Processing (EMNLP), 2022.
