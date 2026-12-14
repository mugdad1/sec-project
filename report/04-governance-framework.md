## Part 4 — Governance, Evaluation, and a Lifecycle Framework

Governance supplies the organising logic that technical controls alone cannot provide. The NIST AI Risk Management Framework treats risk as a continuous cycle rather than a single audit: the Govern function establishes accountability, policy, and risk tolerance; Map characterises context and surfaces risks; Measure quantifies and tracks them; and Manage prioritises, responds, and allocates resources (Tabassi, 2023). Because these functions are intended to be revisited as systems and threats change, they suit generative models, whose behaviour shifts with data, fine-tuning, and deployment context.

The NIST adversarial machine-learning taxonomy arranges attacks by life-cycle stage, attacker goals, capabilities, and knowledge, giving defenders a structured way to judge which threats apply at which point and which mitigations are proportionate (Vassilev et al., 2025). Developer-facing catalogues complement this abstraction: the OWASP Top 10 for LLM Applications enumerates practical failure classes such as prompt injection, sensitive information disclosure, supply chain compromise, and excessive agency (OWASP, 2025), while MITRE ATLAS maintains a living record of adversary tactics and techniques observed against AI systems, supporting threat modelling that stays current as adversary behaviour evolves (MITRE, n.d.). NIST AI 100-2 is descriptive, OWASP is prescriptive but application-centric, and MITRE ATLAS is adversary-centric; only their combination covers life-cycle stage, application failure mode, and observed attacker technique [3], [2], [15].

Frameworks describe risks but do not discover them; red teaming does. Structured adversarial probing, including automated red teaming in which language models generate test cases against other language models, exposes failure modes before deployment at a scale manual testing cannot reach (Perez et al., 2022). Findings should feed back into the Map and Measure functions rather than ending in a report.

Together these elements support a defence-in-depth framework joining the three technical layers to governance and evaluation. Controls at the data, model, and inference layers are treated as mutually reinforcing rather than substitutable, and each is wrapped by continuous monitoring, documented risk decisions, and recurring adversarial testing. Table 1 summarises the resulting coverage.

**Table 1.** Proposed defence-in-depth coverage.

| Layer | Representative threats | Example controls | Residual risk | Framework mapping |
|---|---|---|---|---|
| Data and training | Poisoning; memorisation of sensitive text [5], [6] | Provenance tracking; content filtering; extraction testing [6] | Poisoned or memorised associations may remain latent | OWASP LLM04; NIST poisoning and privacy |
| Model and weights | Extraction; membership inference; trojaned checkpoints [7], [8], [9] | Query throttling; output perturbation; watermarking; provenance checks [10] | Adversaries adapt; utility–protection trade-off | OWASP LLM03; NIST evasion and privacy |
| Inference and application | Direct and indirect prompt injection; jailbreaks [11], [1], [12], [13] | Input/output guardrails; least privilege; sandboxing; approval gates [14] | Guardrails remain probabilistic and bypassable | OWASP LLM01, LLM02, LLM05–LLM08 |
| Governance and evaluation | Unmanaged, evolving risk across all layers | NIST AI RMF cycle; ATLAS threat modelling; red teaming [4], [3], [15], [16] | Benchmarks remain immature; attacks outpace controls | NIST AI RMF; MITRE ATLAS |

Several gaps persist: attacks outpace controls, benchmarks for comparing defences remain immature, safety and utility trade off against one another, and agentic and multimodal systems raise risks that current catalogues do not yet fully capture. The framework makes lifecycle coverage explicit and auditable and confirms that securing generative AI is a continuing process.

## References (this part)

[1] E. Tabassi, "Artificial Intelligence Risk Management Framework (AI RMF 1.0)," NIST AI 100-1, National Institute of Standards and Technology, Gaithersburg, MD, USA, Jan. 2023, doi: 10.6028/NIST.AI.100-1.

[2] A. Vassilev, A. Oprea, A. Fordyce, H. Anderson, X. Davies, and M. Hamin, "Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations," NIST AI 100-2e2025, National Institute of Standards and Technology, Gaithersburg, MD, USA, Mar. 2025, doi: 10.6028/NIST.AI.100-2e2025.

[3] OWASP GenAI Security Project, "OWASP Top 10 for LLM Applications 2025," 2025. [Online]. Available: https://genai.owasp.org/llm-top-10/

[4] MITRE, "ATLAS: Adversarial Threat Landscape for Artificial-Intelligence Systems." [Online]. Available: https://atlas.mitre.org/

[5] E. Perez, S. Huang, F. Song, T. Cai, R. Ring, J. Aslanides, A. Glaese, N. McAleese, and G. Irving, "Red Teaming Language Models with Language Models," in *Proc. Conf. Empirical Methods in Natural Language Processing (EMNLP)*, 2022.
