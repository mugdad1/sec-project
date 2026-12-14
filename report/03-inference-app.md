## Part 3 — Inference and Application Security

At inference time a model cannot reliably separate instructions from data: operator directives, user input, and retrieved content all arrive through the same token stream. Perez and Ribeiro (2022) demonstrated that deliberately crafted inputs can override an application's intended task, either redirecting the model toward an attacker-selected objective, termed goal hijacking, or inducing it to disclose the hidden instructions it was given, termed prompt leaking. Because no architectural boundary marks which span of text should be obeyed, the prompt interface itself becomes the attack surface rather than any single endpoint.

Indirect prompt injection removes the requirement that an attacker address the model directly. Greshake et al. (2023) showed that instructions concealed in documents, web pages, or other third-party material are executed once an LLM-integrated application ingests that material, letting the adversary act with the application's own permissions and connected tools. Retrieval pipelines, browsing features, and document summarisers therefore convert untrusted content into an instruction channel the operator does not control.

Jailbreaks target the alignment layer rather than application logic. Zou et al. (2023) optimised adversarial suffixes that transfer across distinct aligned models, indicating that refusal behaviour depends partly on surface token patterns and can be displaced by sequences carrying no coherent argument. Wei et al. (2023) attribute such failures to competing objectives, where helpfulness and safety pull against each other, and to mismatched generalisation, under which safety training covers familiar attack shapes far better than novel ones.

The OWASP Top 10 for LLM Applications locates the corresponding application risks in prompt injection (LLM01), sensitive information disclosure (LLM02), improper output handling (LLM05), excessive agency (LLM06), system prompt leakage (LLM07), and vector and embedding weaknesses (LLM08) (OWASP GenAI Security Project, 2025). Layered controls are the practical response: input and output filtering such as Llama Guard (Inan et al., 2023), privilege separation and least privilege for tools and credentials, sandboxed execution of tool calls, human approval before high-impact actions, and validation or encoding of model output before it reaches downstream systems. These controls are probabilistic and can be bypassed [12], [13], so they bound damage rather than certify safety. Inference security is therefore a continuous discipline that complements data- and model-layer controls.

## References (this part)

[1] F. Perez and I. Ribeiro, "Ignore previous prompt: Attack techniques for language models," in *Proc. NeurIPS ML Safety Workshop*, 2022, arXiv:2211.09527.

[2] K. Greshake, S. Abdelnabi, S. Mishra, C. Endres, T. Holz, and M. Fritz, "Not what you've signed up for: Compromising real-world LLM-integrated applications with indirect prompt injection," arXiv:2302.12173, 2023.

[3] A. Zou, Z. Wang, J. Z. Kolter, and M. Fredrikson, "Universal and transferable adversarial attacks on aligned language models," arXiv:2307.15043, 2023.

[4] A. Wei, N. Haghtalab, and J. Steinhardt, "Jailbroken: How does LLM safety training fail?" in *Proc. NeurIPS*, 2023, arXiv:2307.02483.

[5] OWASP GenAI Security Project, "OWASP Top 10 for LLM applications 2025," 2025. [Online]. Available: https://genai.owasp.org/llm-top-10/
