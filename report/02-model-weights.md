## Part 2 — Model and Weights Security

Model weights concentrate both commercial value and statistical traces of the data used to produce them, which makes the model artefact a security boundary in its own right rather than a passive component behind a perimeter. Tramèr et al. (2016) demonstrated that an adversary restricted to a prediction interface can still reconstruct a functionally equivalent model, so that extraction compromises the confidentiality of the owner's intellectual property and simultaneously supplies a substitute platform for later attacks. That study examined smaller classifiers, so the LLM risk is extrapolated rather than measured.

That same interface leaks information about individual training records. Membership inference, formalised by Shokri et al. (2017), uses observable model outputs to decide whether a given record participated in training, effectively turning a routine prediction service into a privacy oracle. Carlini et al. (2021) carried the concern into large language models by showing that such models can reproduce sensitive training text, which makes memorisation an extraction channel with direct consequences for personal data.

Integrity failures frequently originate upstream. Gu et al. (2017) showed with BadNets that an outsourced model can be trojaned: it behaves normally until a trigger is supplied, then emits attacker-chosen output. Where pretrained checkpoints are downloaded and adapted rather than trained in-house, trust in a model artefact becomes an assumption requiring verification instead of inheritance. The adversarial machine learning taxonomy of Vassilev et al. (2025) places such attacks alongside evasion, privacy, and abuse categories and maps each to the life-cycle stage where it occurs.

Mitigations are real but bounded. Query throttling, monitoring, and output perturbation raise the cost of extraction and inference; watermarking (Kirchenbauer et al., 2023) embeds a detectable statistical signal supporting attribution of generated text; backdoor scanning and provenance checks screen contaminated checkpoints. Each reduces risk without removing it, since adversaries adapt, controls trade utility against protection, and rare triggers remain statistically hard to detect.

Model-layer assurance therefore requires that weights, and the behaviour they expose through APIs, be governed as assets across acquisition, training, and serving; LLM security is a life-cycle property, not a filter applied at deployment.

## References (this part)

[1] F. Tramèr, F. Zhang, A. Juels, M. K. Reiter, and T. Ristenpart, "Stealing machine learning models via prediction APIs," in *Proc. USENIX Security Symp.*, 2016.

[2] R. Shokri, M. Stronati, C. Song, and V. Shmatikov, "Membership inference attacks against machine learning models," in *Proc. IEEE Symp. Security and Privacy (SP)*, 2017.

[3] N. Carlini, F. Tramèr, E. Wallace, M. Jagielski, A. Herbert-Voss, K. Lee, A. Roberts, T. Brown, D. Song, Ú. Erlingsson, A. Oprea, and C. Raffel, "Extracting training data from large language models," in *Proc. USENIX Security Symp.*, 2021. arXiv:2012.07805.

[4] T. Gu, B. Dolan-Gavitt, and S. Garg, "BadNets: Identifying vulnerabilities in the machine learning model supply chain," arXiv:1708.06733, 2017.

[5] J. Kirchenbauer, J. Geiping, Y. Wen, J. Katz, I. Miers, and T. Goldstein, "A watermark for large language models," in *Proc. Int. Conf. Machine Learning (ICML)*, 2023. arXiv:2301.10226.

[6] A. Vassilev, A. Oprea, A. Fordyce, H. Anderson, X. Davies, and M. Hamin, "Adversarial machine learning: A taxonomy and terminology of attacks and mitigations," NIST AI 100-2e2025, National Institute of Standards and Technology, Gaithersburg, MD, USA, Mar. 2025, doi: 10.6028/NIST.AI.100-2e2025.
