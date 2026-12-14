## Part 1 — Data and Training-Time Security

Large language models are only as trustworthy as the data used to train them. Because modern models are trained on web-scale corpora that are crawled, filtered, and reused with limited human review, the training pipeline is a broad attack surface rather than a passive input. NIST's adversarial machine-learning taxonomy classifies poisoning as a life-cycle attack in which an adversary deliberately corrupts training data to influence later model behaviour (Vassilev et al., 2025), and OWASP ranks data and model poisoning among the top LLM risks for 2025 (OWASP, 2025).

Poisoning is not only theoretical. Carlini et al. (2024) show that web-scale datasets can be poisoned practically and at low cost, for example by purchasing expired domains whose content is later scraped or by exploiting periodically refreshed snapshots of widely used datasets. An attacker who controls a small fraction of the corpus can therefore steer model behaviour, degrade accuracy, or plant hidden associations that surface only for specific inputs. The same corpus creates a privacy problem: models can memorise and later reproduce fragments of their training data, including sensitive text, turning the training set into a potential disclosure channel (Carlini et al., 2021).

Defences operate at the data layer. Organisations can document data provenance, restrict crawling to trusted sources, filter and deduplicate content, remove sensitive records before training, and probe for memorisation with extraction methods (Carlini et al., 2021). These controls reduce risk but do not remove it: web-scale data is difficult to audit completely, and a poisoned or memorised association may remain latent until a specific prompt activates it.

The implication is that LLM security begins before a model is trained. Data-layer controls are necessary but insufficient, so they must be combined with protections at the model and inference layers.

## References (this part)

Carlini, N., Tramèr, F., Wallace, E., Jagielski, M., Herbert-Voss, A., Lee, K., Roberts, A., Brown, T., Song, D., Erlingsson, Ú., Oprea, A., and Raffel, C. (2021). "Extracting Training Data from Large Language Models." USENIX Security Symposium. arXiv:2012.07805.

Carlini, N., Jagielski, M., Choquette-Choo, C. A., Paleka, D., Pearce, W., Anderson, H., Terzis, A., Thomas, K., and Tramèr, F. (2024). "Poisoning Web-Scale Training Datasets is Practical." IEEE Symposium on Security and Privacy. arXiv:2302.10149.

NIST (2025). Vassilev, A., Oprea, A., Fordyce, A., Anderson, H., Davies, X., and Hamin, M. "Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations." NIST AI 100-2e2025. https://doi.org/10.6028/NIST.AI.100-2e2025

OWASP (2025). OWASP GenAI Security Project. "OWASP Top 10 for LLM Applications 2025." https://genai.owasp.org/llm-top-10/
