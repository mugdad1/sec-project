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

Generative AI based on large language models has moved quickly from research prototypes to production systems. Organisations in finance, healthcare, and education now deploy assistants that summarise documents, answer customer queries, and call external tools. This adoption widens the attack surface: the model consumes untrusted text, produces text that other systems may execute, and can act through APIs with real privileges (Greshake et al., 2023; OWASP, 2025).

Research on LLM security has grown rapidly but remains fragmented. Individual studies examine particular attacks or evaluate particular defences. Practitioners need an integrated view that connects these findings across the life cycle of a system. Standards such as the NIST adversarial-machine-learning taxonomy provide a shared vocabulary (Vassilev et al., 2025), and the NIST AI Risk Management Framework describes how risk should be governed (Tabassi, 2023), but neither supplies a complete engineering recipe for a deployed LLM application.

This report addresses that gap with a lifecycle analysis. It asks three questions: what are the main threats at each layer of an LLM system, which defences are available, and where do those defences fall short? Section II answers these questions layer by layer—data and training, model and weights, inference and application—then examines the governance and evaluation practices that cut across all three. Section III draws the findings together and identifies directions for future work.

## III. Conclusion

This report examined LLM security as a lifecycle problem spanning data, model, inference, and governance. At the data layer, poisoning and memorisation threaten both integrity and privacy; at the model layer, extraction, membership inference, and backdoors threaten confidentiality and behaviour; at the inference layer, prompt injection and jailbreaking threaten control of the application. Governance frameworks give organisations a structure for managing these risks, but they do not supply guarantees.

The central finding is that no single defence is sufficient. Effective protection requires defence in depth: layer-specific controls combined with continuous evaluation, red teaming, and monitoring. Future work should develop standardised benchmarks, improve the robustness of guardrails, and extend security analysis to agentic and multimodal systems. As LLMs take on greater autonomy, security must be designed in from the beginning rather than added after deployment.
