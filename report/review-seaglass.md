# Independent Review — CS 320 Research Project

**Reviewer:** independent review subagent  
**Date checked:** 8 December 2026  
**Project topic:** CS 320 Topic 3, “Securing large language models and generative AI systems”  
**Artifacts reviewed:** `report/report.tex`, `report/report.pdf`, `report/slides.tex`, `report/slides.pdf`, `report/Final-Report.md`, `report/00-shared.md`, `report/01-data-training.md`, `report/02-model-weights.md`, `report/03-inference-app.md`, `report/04-governance-framework.md`, `report/sources.md`, and `Project Guidelines Fall 2026.docx`.  
**Restriction honoured:** no main source was edited; only this review file was created.

---

## 1. Scores

### 1.1 Report score: **78 / 100**

The report score applies the attached **research-project** rubric, not the separate programming-project rubric. Original report components total **100 marks**. Scores below reflect only what can be verified from the submitted artifacts; no mark is awarded for the unresolved placeholders.

| Rubric component | Weight | Score | Justification |
|---|---:|---:|---|
| Format — table of contents, references, formatting and font | 10 | **4** | Table of contents, 16 references, correct reference numbering, A4 PDF, single spacing, page format and word count are good. But required KFU cover page and research marking page are absent; rendered body is 10pt, not required 12pt; rendered family is Nimbus Roman (`NimbusRomNo9L`, TeX `ptm`), not embedded Times New Roman; output name is `report.pdf`, not `Project title.pdf`; output title metadata is empty. The artifact uses IEEEtran conference layout even though the guideline itself does not explicitly require IEEE, but verified numeric order and references are correct. |
| English language — grammar and spelling | 10 | **8** | Prose is generally accurate, clear and professional. No separate spell checker was installed; manual scan found no consequential report-prose error. Accuracy errors are scored under Contents, not hidden here. |
| Introduction | 10 | **9** | Background, context, problems, tools/technologies, strengths/weaknesses, lifecycle framing and conclusion/future-direction preview are present. Introduction’s security-deployment claims are supported, but one broad production-use sentence has no inline citation; that is scored under Contents. |
| Contents — analysis of related work and discussions | 60 | **49** | Strong four-part coverage, defence-in-depth synthesis, table, limitations and original framework. Full marks are reduced for verified corrections required on watermarking “attribution,” NIST GenAI categories, an incomplete author list, inaccurate query-throttling/output-perturbation wording, conclusion attribution, a coarse/wrong framework-mapping cell, uncited claims, omitted taxonomy dimensions, and consistency issues. Technical analysis itself is otherwise substantial and appropriately cautious. |
| Extra effort / own ideas | 10 | **8** | The proposed defence-in-depth framework, explicit residual risks, lifecycle synthesis, framework comparison, open-gap analysis and Table I are original synthesis rather than copied facts. No plagiarism evidence was found in available checks. A full external plagiarism scan was not run. |
| **Total** | **100** | **78** | Content is strong, but submission formatting, several verified factual/citation corrections, and placeholders must be fixed. |

**Conditions.** This is a score against the current artifacts, not a prediction of Blackboard grading. Replacing author placeholders, satisfying actual formatting requirements, and applying the Must-fix corrections would improve the score. The guideline itself contains conflicting plagiarism penalties (see M-15); no plagiarism penalty is assumed because no evidence of copying was verified.

### 1.2 Slides score: **70 / 100**

The attached research-presentation rubric has **50 marks**, not 100. Both a raw score and a normalized score are shown. The **70 / 100** headline is `2 × raw / 50`. **Q&A and live presentation skills cannot be verified from a PDF**; those components are provisional artifact-only scores, not evidence that delivery will succeed.

| Presentation rubric component | Original max | Artifact score | Normalized contribution | Justification |
|---|---:|---:|---:|---|
| Technical contents — comprehensiveness, clarity, accuracy | 20 | **16** | **32 / 40** | All report layers are represented; slides are concise and technically aligned. Verified losses: watermarking is called “for attribution”; a BadNets title abbreviates “Machine Learning” as “ML”; NIST taxonomy is oversimplified; framework mapping is coarse; authors/placeholders remain. Missing references affect support. |
| Questions and answers | 10 | **6 (provisional)** | **12 / 20** | A final **“Questions?”** slide is present and the deck covers enough material for Q&A. **Actual questions, answers, speaker readiness and responsiveness are unverified.** No Q&A script or anticipated-question backup was found in the deck. |
| Presentation skills | 10 | **6 (provisional)** | **12 / 20** | Structure, pacing cues and transitions in slide source are reasonable; title, outline, recurring frame, closing Q&A exist. **Actual vocal delivery, eye contact, timing, clarity, handling questions and speaker confidence cannot be assessed.** |
| Style and formatting | 10 | **7** | **14 / 20** | Output is valid **16:9 Beamer, 14 slides**, consistent Madrid styling, readable source tables, no LaTeX overfull/underfull warnings and no measured clipping. Losses: author placeholders; slide-1 duplicate date; slide-13 density; title-page footer repetition; **Small control** grammar; undefined **MI** abbreviation; possible print legibility needs visual checking. |
| **Raw total** | **50** | **35 (provisional)** | **70 / 100** | `16 + 6 + 6 + 7 = 35 / 50`; `35 × 2 = 70`. |

**Calculation note.** `16 + 6 + 6 + 7 = 35 / 50`; `35 × 2 = 70`. Normalized contributions `32 + 12 + 12 + 14 = 70`. Rounding is not applied twice. **Slides score: 70 / 100.**

> **Formatting scope.** The guideline assesses the four printed 10-mark presentation components above. Slides are **16:9** because the review task requests that check, not because the guideline explicitly prescribes an aspect ratio. **16:9** is output geometry, not a scoring component.

### 1.3 Actual guidelines versus current artifact

#### What the guideline actually says

Source: local `Project Guidelines Fall 2026.docx`, especially:

- **Course/project type.** CS 320, instructors Dr. Abdul Raouf Khan and Dr. Mona Ali; project worth **15 marks**; due **15 December 2026**. Research-based projects offer a choice of topics; **“Securing large language models and generative AI systems”** is one listed topic. Programming-based projects have separate scoring and are irrelevant here.
- **Research-based scoring.** **Report writing: 10 marks; Presentation: 5 marks.** The attached “Project Marking Guide (for Research based project)” totals **150**, scaled to **Grade for this Project: 15**. Its components are Format **10**, English language **10**, Introduction **10**, Contents / analysis / discussions **60**, Extra Effort / own ideas **10**, Presentation Technical contents **20**, Questions and answers **10**, Presentation skills **10**, Presentation Style and formatting **10**.
- **Required report outline.** Concise title; Introduction with background/context; Discussion section(s) identifying problems, tools/technologies and strengths/weaknesses; Conclusions restating major points and optional future directions; References. Strong coherence and flow. Table of contents is required by the marking criterion. **Cover page** is required, followed by **Project marking page**, and subsequent sections use **Times New Roman, font size 12, single line spacing.** Cover template says **King Faisal University**, **Department of Computer Sciences**, Title, **Project Report**, **Computer Security**, **CS 320**, four-row **Name | ID** table, **First Semester 2026-2027**; **Project Title** is to be inserted on the research marking page. The cover template at the end of the guidelines says **First Semester 2026-2027**, while the project preamble says First Semester 2026-2027.
- **Formatting/submission.** **PDF only**, **1500–2000 words**, printed document name **`Project title.pdf`**. One-letter/name placeholders in the template must be replaced in actual submission. Originality required: copied chunks, especially direct copying exceeding **10%**, are prohibited; proper citation is required.
- **Plagiarism conflict inside the guideline.** The prose copying/plagiarism clause says direct copying exceeding **10%** incurs **-4 marks**. The attached research marking table instead lists **-3** for reported plagiarism **10%–25%**, **-7** for **25%–40%**, and **-10** for **more than 40%**. The guideline does not explain which mechanism applies if both are active. The general programming table has still different penalties; it does not govern this research project.
- **Formatting requirement vs review-specific requirement.** The guideline itself does **not** explicitly say “IEEE.” It requires numbered/reference formatting only as marking format + references, with Times New Roman 12 single spacing. The review checklist supplied with this task separately requires **IEEE-style numbered references** and checks **first-citation numbering order**; those checks were applied. The artifact chooses `IEEEtran`, which is compatible in numbering but not automatically compatible with every wording/spacing requirement above.
- **Font size.** The guideline says **font size 12**. The current `\documentclass[a4paper,conference]{IEEEtran}` has **no `12pt` option**; `IEEEtran` supports `10pt`, `11pt`, `12pt`, `9pt` according to its class comments, but this artifact selects none. Rendered PDF verification finds body text at **10pt**, with smaller abstract/table material. The task’s hint that “the paper uses 10pt” is **correct**. It is a real guideline violation.
- **Page geometry.** Report PDF is **A4**, page size **595.276 × 841.89 pt**, 4 pages currently; `a4paper` is selected. The guideline does not prescribe a page count for this research report. Slides are **453.543 × 255.118 pt = 16:9**, 14 pages. No encryption or form is present.

#### Word count, counted independently

The requirement says **1500–2000 words**. Counts below are from actual `report.tex`, not merely `Final-Report.md`, after stripping LaTeX commands. Figures in parentheses are approximate only where explicitly stated.

1. **Custom stripped body count, excluding preamble, title, author, abstract, keywords, table of contents, tables and references:** **1,695 words**, including section headings.
2. **Same + abstract (144 words):** **1,839 words.**
3. **Same + abstract + keywords (16) + title (17):** **1,872 words.**
4. **Same as 3 + measured table-cell words (115):** **1,987 words.** This still excludes references and table-of-contents material.
5. **TeXcount:** `texcount report.tex` reports **1,816 text + 44 header + 3 caption = 1,863 counted words**; references are excluded. `texcount -sub=subsection` shows Introduction 209; A 274; B 335; C 344; D 358 including Table I; Conclusion 134; abstract/keyword material makes up the remaining file-level count. The Conclusion total above excludes headings in some per-section breakdowns; use the totals rather than adding incompatible breakdowns.
6. **Rendered PDF:** `pdftotext report.pdf - | wc -w` gives **2,586 words**, but this incorrectly adds references, rendered table-of-contents entries, table cells, running heads and abstract. It is not the body-prose count. **Final-Report.md** has **2,544 total words** including references + ToC + abstract; excluding references and rendered ToC scaffolding leaves **2,070**, and excluding abstract too leaves approximately **1,926**, subject to Markdown scanning conventions.

**Conclusion:** independently measured **core body prose is about 1,695 words; with abstract it is about 1,839; even the broader independent count remains inside 1,500–2,000.** Table cells and references should not be used to claim a separate excess. Any formatting repair must re-run the count because added cover/marking pages should not be included in the body count, while no body text should be dropped merely to make a rendered PDF page-count check pass.

#### Slides density check

Rendered per-slide word counts, including repeated footer text, are: **54, 34, 87, 61, 91, 83, 86, 78, 110, 81, 70, 72, 146, 25**. Sum **1,078**; mean **77.0**; maximum **146 on slide 13**. No slide exceeds approximately 150 printed words. Main bullet density is modest. Highest verified density is **slide 13 references**, followed by **slide 9 governance** and **slide 8 controls**. Slide 10 uses `\footnotesize`; slide 13 uses `\footnotesize` + `allowframebreaks`; slide 10 table has four content rows + header. Whether the smallest text is comfortable at projection/print size remains a **visual check**, not proven by absence of LaTeX overfull warnings.

---

## 2. Must-fix defects (numbered, by severity)

Severity meanings: **Critical** = submission/compliance blocker or a central factual error; **High** = likely marks loss or false attribution; **Medium** = verified correction or consistency defect; **Low** = localized polish.

### M-01 — **Critical** — Required KFU cover page and Research Project marking page are missing

**Locations**

- `report.tex`, lines 1–32: `\maketitle`, abstract, keywords, `\tableofcontents`; no cover-page insertion or marking-page insertion.
- Rendered `report.pdf`, page 1; document has only 4 content pages, none matching KFU cover or research marking template.
- Guideline sections **“Report and Presentation format”**, cover-page template at end, **“Project Marking Guide (for Research based project)”**.

**Verified requirement.** “The report should have a cover page given at the end followed by Project marking page (also included here).” Cover fields: King Faisal University; Department of Computer Sciences; Title; **Project Report**; **Computer Security**; **CS 320**; four Name/ID rows; **First Semester 2026-2027**. Page order requested: cover page → project marking page → subsequent sections; table of contents must be included in formatting. Research marking table fields and marks are listed in §1.3 above. **Not a web-fact issue; verified directly in the local guidelines.**

**Exact suggested change.** Before `\maketitle` (or before current `\tableofcontents`, with `\maketitle` moved onto a separate inner title page if desired), insert:

```latex
\begin{titlepage}
\centering
{\LARGE King Faisal University\par}
\vspace{0.5em}{\Large Department of Computer Sciences\par}
\vspace{1.5em}{\LARGE <Project title>\par}
\vspace{1.5em}{\large Project Report\par}
\vspace{1.5em}{\large Computer Security \quad CS 320\par}
\vspace{1.5em}{\large First Semester 2026-2027\par}
\vfill
\begin{tabular}{ll}
\textbf{Name} & \textbf{ID} \\ \hline
<Student 1 name> & <ID 1> \\
<Student 2 name> & <ID 2> \\
<Student 3 name> & <ID 3> \\
<Student 4 name> & <ID 4> \\
\end{tabular}
\end{titlepage}
```

Then insert a full page titled **Project Marking Guide (for Research based project)**, `Project Title: ________________`, and reproduce the attached table verbatim, including Format 10, English 10, Introduction 10, Contents 60, Extra Effort 10, Presentation Technical Contents 20, Questions and Answers 10, Presentation Skills 10, Style and Formatting 10, Total 150, Grade 15, plagiarism rows. Only after these pages put `\tableofcontents`. Keep table of contents enabled. Use the exact wording in the local guideline rather than the abbreviated skeleton above.

### M-02 — **Critical** — Placeholder authors and student IDs remain

**Locations**

- `report.tex`, lines 14–19: `Student 1`, `Student 2`, `Student 3`, `Student 4`; `Student IDs: [fill in]`.
- `slides.tex`, lines 15–16: `Student 1` … `Student 4`.
- Rendered `report.pdf`, page 1; rendered `slides.pdf`, slide 1.
- PDF `slides.pdf` metadata also has `Author: Student 1, Student 2, Student 3, Student 4`.
- Related unfilled fields to replace in M-01: `<Project title>`, `[fill in]`, cover `Title`, `Name`, `ID`, `Project Title`.

**Verified evidence.** Repository-wide scan finds `Student [1-4]` and `fill in` in `report.tex` and `slides.tex`; no real author names or IDs are supplied. The task explicitly notes that `Student 1..4` placeholders remain. **No web source can verify which real people should replace them.**

**Exact suggested change.** Replace report lines 14–19 with the four actual students’ names, actual student IDs, actual affiliation if different, and correct author order. Replace slides line 15 with `\author[CS 320]{Name 1 \and Name 2 \and Name 3 \and Name 4}` using actual names. Set PDF metadata, e.g. `\hypersetup{pdftitle={<Project title>},pdfauthor={<Name 1, Name 2, Name 3, Name 4>}}`. Fill every field added in M-01. Do **not** invent names or IDs.

### M-03 — **High** — Rendered formatting does not meet Times New Roman 12pt single-spaced requirement

**Locations**

- `report.tex`, line 1: `\documentclass[a4paper,conference]{IEEEtran}`; no `12pt`.
- `report.tex`, lines 1–32 and entire document; no Times New Roman font selection or `\linespread`/`\setstretch`.
- Rendered `report.pdf`, body pages; body font rendered at **10pt**; rendered family **NimbusRomNo9L** (TeX `ptm`, a Times-compatible font), not embedded **Times New Roman**. Abstract and Table I are smaller. PDF embedded fonts list `CLIAOG+NimbusRomNo9L-Regu`, `CASMUC+NimbusRomNo9L-Medi`, `LREKMX+NimbusRomNo9L-MediItal`, `NMQBVF+NimbusRomNo9L-ReguItal`.
- Guideline **“Report and Presentation format”**, verbatim: “Subsequent sections should be typed in TIMES NEW ROMAN, font size 12, single line spaced.”

**Verified evidence.** `IEEEtran.cls` says normal size default is 10pt and offers `12pt`; current artifact selects none. PDF content-stream checks show 10pt body, 9pt abstract, 8pt table; `pdffonts` shows Nimbus Roman, not Times New Roman. System font discovery finds `Times New Roman` installed in this environment, but it is not used. Single spacing is already in effect; it does not cure size/family conflict. **The guideline itself does not explicitly demand IEEE**, but `IEEEtran` numbering and reference style can remain if it can be reconfigured to the required fonts/spacing. 

**Exact suggested change.** Rebuild with a renderer that can select installed Times New Roman. For example, switch from pdfLaTeX to **XeLaTeX or LuaLaTeX**, use:

```latex
\documentclass[12pt,a4paper]{article} % or retain a compliant 12pt IEEEtran setup
\usepackage{fontspec}
\setmainfont{Times New Roman}
\usepackage{setspace}
\singlespacing
\linespread{1.0}\selectfont
```

If retaining `IEEEtran`, at minimum test `\documentclass[12pt,a4paper,conference]{IEEEtran}` and override IEEE font commands; **adding `12pt` alone is not proof** of Times New Roman. Keep body, abstract and ordinary table text at 12pt unless the guideline’s footnote exception applies; it does not. Verify with `pdffonts`, rendered font-size checks, page overflow, and re-check widows/orphans. Re-fit Table I and margins after changing font/size. Consult the instructor whether retaining IEEE’s two-column conference layout is acceptable; guideline wording shown above does not itself require two columns.

### M-04 — **High** — Watermarking is incorrectly described as “attribution”

**Locations**

- `report.tex`, **Model and Weights Security**, line 59; printed rendered PDF page 2, **B. Model and Weights Security**, “Mitigations”; `Final-Report.md`, **B. Model and Weights Security**, line 52.
- `slides.tex`, slide **6 “Model and Weights Threats”**, source lines 83–84; rendered slide **6**, **Defences**. Source keyword `watermarking for attribution`.
- Related accurate-but-less-specific mention: `report.tex` Table I line 94 says only “watermarking.”

**Verified evidence.** Reference [10], Kirchenbauer, Geiping, Wen, Katz, Miers & Goldstein, **“A Watermark for Large Language Models”**, ICML 2023, arXiv:2301.10226. The paper says watermarking embeds signals into generated text that are invisible to humans but algorithmically detectable; it proposes watermarking model output, mitigating misuse, detecting/auditing **machine-generated** text, and public watermark detection. The extracted paper contains **no “attribut*” claim**. Its stated goal is generated-text detection; it does not by itself identify **which model or vendor** generated a passage. Slides’ “for attribution” and report’s “supporting attribution” therefore overstate reference [10].

**Verification URLs.**  
- https://arxiv.org/abs/2301.10226  
- https://arxiv.org/pdf/2301.10226  
- https://proceedings.mlr.press/v202/kirchenbauer23a.html  
- https://icml.cc/virtual/2023/oral/25524

**Exact suggested change.** Replace report sentence portion:

```latex
watermarking \cite{ref10} embeds a detectable statistical signal supporting attribution of generated text;
```

with:

```latex
watermarking \cite{ref10} embeds a detectable statistical signal that can help identify LLM-generated text; it does not by itself establish which model produced it;
```

Replace slides `watermarking for attribution` with `watermarking for generated-text detection`. If attribution to a particular model is intended, add a **separately verified model-specific watermarking source**; reference [10] alone is insufficient. The word `attribution` in the abstract of a secondary source is not enough.

### M-05 — **High** — NIST taxonomy categories are inaccurate, including “abuse” vs verified “misuse enablement”

**Locations**

- `report.tex`, **Model and Weights Security**, line 57, sentence beginning “The adversarial machine learning taxonomy of Vassilev et al.”
- `Final-Report.md`, **B. Model and Weights Security**, line 50.
- Originating fragment `02-model-weights.md`, corresponding integrity paragraph.
- Consistent simplification on `slides.tex`, slide **9**, source line 133; rendered slide **9**; printed report §II-B. Correction on slides is **Should-fix S-01** if M-05 is limited to the concrete wording error; but the report wording itself is **Must-fix** because it asserts a wrong category.

**Verified evidence.** NIST AI **100-2e2025**, *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations*, Vassilev, Oprea, Fordyce, Anderson, Davies & Hamin, March 2025, DOI `10.6028/NIST.AI.100-2e2025`. The GenAI taxonomy in Fig. 2 and §3.1 lists **availability breakdowns**, **integrity violations**, **privacy compromises**, and additional **misuse enablement**; separate supply-chain attacks are also covered. It lists attack classes including **Data Poisoning**, **Backdoor Poisoning**, **Targeted Poisoning**, **Model Poisoning**, **Evasion**, **Prompt Injection**, **Indirect Prompt Injection**, **Prompt Extraction**, **Data Extraction**, **Membership Inference**, **Model Extraction**, **Misaligned Outputs**, and **Supply Chain**. The rendered NIST PDF uses **“misuse enablement,”** not “abuse.” PDF metadata contains keyword “abuse,” but the taxonomy body says misuse. Predictive AI has evasion/poisoning/privacy; GenAI also has misuse enablement. There is no verified “abuse category” matching the report wording.

**Verification URLs.**  
- https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf  
- https://csrc.nist.gov/pubs/ai/100/2/e2025/final  
- https://doi.org/10.6028/NIST.AI.100-2e2025

**Exact suggested change.** Replace `evasion, privacy, and abuse categories` with **`evasion, poisoning, privacy, misuse-enablement, and supply-chain categories`**. If matching NIST’s own GenAI wording exactly, say:

```latex
...maps attacks to life-cycle stage and to availability-breakdown, integrity-violation, privacy-compromise, misuse-enablement, and supply-chain categories, including evasion, poisoning, backdoor, extraction, injection, and prompt-leakage attack classes...
```

Keep `misuse enablement` spelling used in NIST, not `misuse-enablement`, if quoting. Replace slides line 133 `goals, and capabilities` only after applying S-01; do not propagate `abuse`.

### M-06 — **Medium** — Citation [12] omits two verified co-authors

**Locations**

- `report.tex`, reference **[12]**, lines 129–129 in source (actual line **129**; the reference itself begins `\bibitem{ref12}`); rendered `report.pdf`, **References [12]**, page 3.
- `Final-Report.md`, **References [12]**.
- `sources.md`, source pack item **12**.
- In-text uses at `report.tex` line 68 + table line 95 are not the error; first-citation order is otherwise correct.

**Verified evidence.** Paper title **“Universal and Transferable Adversarial Attacks on Aligned Language Models”**; arXiv **2307.15043**. Verified author list: **Andy Zou, Zifan Wang, Nicholas Carlini, Milad Nasr, J. Zico Kolter, Matt Fredrikson**. Current reference lists only Zou, Wang, Kolter, Fredrikson. Source pack currently also lists only those four. This is not a rendering-order problem; the bibliographic content itself is incomplete. `slides.tex` uses `A. Zou et al.`, which is not false but less complete.

**Verification URLs.**  
- https://arxiv.org/abs/2307.15043  
- https://arxiv.org/pdf/2307.15043  
- https://arxiv.org/html/2307.15043v2  
- official repository mirror: https://github.com/shangobashi/Universal-and-Transferable-Adversarial-Attacks-on-Aligned-Language-Models

**Exact suggested change.** Replace reference [12] author prefix with:

```latex
A. Zou, Z. Wang, N. Carlini, M. Nasr, J. Z. Kolter, and M. Fredrikson,
```

i.e. full rendered name initials **A. Zou, Z. Wang, N. Carlini, M. Nasr, J. Z. Kolter, and M. Fredrikson**. Correct `sources.md` item 12 to the same six authors. No change to first-citation order is needed. Slides `A. Zou et al.` may remain.

### M-07 — **High** — Slides invoke five sources absent from “Selected References”

**Locations**

- `slides.tex`, rendered slide **6**, line 84: **Kirchenbauer et al., 2023** (watermarking).  
- `slides.tex`, rendered slide **8**, line 105: **Llama Guard**.  
- `slides.tex`, rendered slide **9**, line 132: **Tabassi, 2023 / NIST AI RMF 1.0**.  
- `slides.tex`, rendered slide **9**, line 135 + slides **10–12**: **MITRE ATLAS**.  
- `slides.tex`, rendered slide **9**, line 136: **Perez et al., 2022** (automated red teaming).  
- Reference frame `slides.tex`, rendered slide **13**, source lines 192–204; currently only nine entries, listed in **§3 Verified-correct items**. `allowframebreaks` can create an extra references page when entries are added.

**Verified evidence.** Full rendered slide scan finds no matching entries. Main report has these references, but slides are being reviewed separately. Verified source details:

1. **Kirchenbauer et al.** John Kirchenbauer, Jonas Geiping, Yuxin Wen, Jonathan Katz, Ian Miers, Tom Goldstein; “A Watermark for Large Language Models”; ICML 2023; arXiv:2301.10226. https://arxiv.org/abs/2301.10226 and https://proceedings.mlr.press/v202/kirchenbauer23a.html
2. **Llama Guard.** Hakan Inan, Kartikeya Upasani, Jianfeng Chi, et al.; “Llama Guard: LLM-based Input-Output Safeguard for Human-AI Conversations”; arXiv:2312.06674 (2023). https://arxiv.org/abs/2312.06674
3. **NIST AI RMF 1.0.** Elham Tabassi; “Artificial Intelligence Risk Management Framework (AI RMF 1.0)”; NIST AI 100-1; January 2023; DOI `10.6028/NIST.AI.100-1`. https://nvlpubs.nist.gov/nistpubs/ai/nist.ai.100-1.pdf and https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10
4. **MITRE ATLAS.** MITRE; “ATLAS: Adversarial Threat Landscape for Artificial-Intelligence Systems”; https://atlas.mitre.org/ . ATLAS is a public knowledge base of adversary tactics/techniques targeting AI systems; a secondary GitHub mirror is https://github.com/mitre-atlas/atlas-data but the official URL should be cited.
5. **Perez et al.** Ethan Perez, Saffron Huang, Francis Song, Trevor Cai, Roman Ring, John Aslanides, Amelia Glaese, Nat McAleese, Geoffrey Irving; “Red Teaming Language Models with Language Models”; EMNLP 2022. https://aclanthology.org/2022.emnlp-main.225/ and https://aclanthology.org/2022.emnlp-main.225.pdf

**Exact suggested change.** Add five `\bibitem`s to the existing `thebibliography`, using verified details above. Keep `[allowframebreaks]`. Short forms such as `H. Inan et al.` are acceptable for slides if at least one complete scholarly reference for each source is retained. Also add explicit `(Kirchenbauer et al., 2023)`, `(Inan et al., 2023)`, `(Tabassi, 2023)`, `(MITRE, n.d.)`, `(Perez et al., 2022)`, `(Kirchenbauer et al., 2023)`, `(MITRE, n.d.)`, `(Vassilev et al., 2025)` markers where claims are made; at minimum, ensure each source invoked can be found in **Selected References**.

### M-08 — **Medium** — Slides’ BadNets title says “ML” instead of “Machine Learning”

**Locations**

- `slides.tex`, slide **13**, source line 199, `gu17`.  
- Rendered slide **13**.  
- In-text slide **6** says “BadNets,” so the discrepancy is in reference title.

**Verified evidence.** Actual paper title, verified at arXiv **1708.06733**: **“BadNets: Identifying Vulnerabilities in the Machine Learning Model Supply Chain.”** Tianyu Gu, Brendan Dolan-Gavitt, Siddharth Garg, 2017. Current slide reads **“BadNets: Identifying Vulnerabilities in the ML Model Supply Chain.”** `report.tex` reference [9] line 123 has the correct full phrase **“machine learning”** (case differences are harmless); `Final-Report.md` [9] is also correct.

**Verification URLs.**  
- https://arxiv.org/abs/1708.06733  
- https://arxiv.org/pdf/1708.06733

**Exact suggested change.** Replace `BadNets: Identifying Vulnerabilities in the ML Model Supply Chain` with **`BadNets: Identifying Vulnerabilities in the Machine Learning Model Supply Chain`.**

### M-09 — **Medium** — Model-extraction mitigation claim confuses extraction cost with inference cost and misstates output perturbation

**Locations**

- `report.tex`, **Model and Weights Security**, line 59; `Final-Report.md`, **B.**, line 52.  
- Printed rendered PDF page 2.  
- Slides slide **6** has shorter query-throttling/output-perturbation wording and should remain consistent with corrected report.

**Verified evidence.** Current sentence says query throttling, monitoring and output perturbation “raise the cost of extraction and inference.” Query throttling/rate limiting can constrain or slow queries; output perturbation/noise/rounding can reduce extraction fidelity; monitoring can detect anomalous querying. Nothing here verifies that ordinary **inference** outputs are degraded by query throttling or that “cost of inference” is raised for the defender. Monitoring itself adds operational cost but is not an extraction attacker’s per-query cost. Core paper verified: Tramèr et al., “Stealing Machine Learning Models via Prediction APIs,” USENIX Security 2016; its discussion includes query budgets and rounding/truncation of confidences as possible defenses, not a proof that every perturbation raises both extraction and inference cost. Query throttling can reduce availability for legitimate users; output changes can trade utility against protection. NIST emphasizes trade-offs; it does not verify this report’s exact shorthand.

**Verification URLs.**  
- https://www.usenix.org/conference/usenixsecurity16/technical-sessions/presentation/tramer  
- https://www.usenix.org/system/files/conference/usenixsecurity16/sec16_paper_tramer.pdf  
- https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf  
- https://learn.microsoft.com/en-us/security/engineering/threat-modeling-aiml (rate-limit queries; one of several verification URLs, not a substitute for primary source)

**Exact suggested change.** Replace the clause with:

```latex
Query throttling limits query volume, output perturbation can reduce extraction fidelity, and monitoring can detect anomalous querying; these measures increase some extraction costs but do not verify legitimate inference quality or eliminate extraction risk.
```

Separately say `Monitoring improves detection; query throttling trades extraction resistance against availability; output perturbation trades privacy protection against utility.` Do not say query throttling or output perturbation raises inference cost.

### M-10 — **Medium** — Conclusion attributes all model-layer confidentiality/behaviour loss to backdoors; integrity vs confidentiality needs correction

**Locations**

- `report.tex`, **Conclusion**, line 102.  
- `Final-Report.md`, **III. Conclusion**.  
- Printed rendered PDF page 3.  
- Consistent but shorter slide conclusion slide **12** does not make this exact false attribution; keep report/slides synchronized after correction.

**Verified evidence.** Current report says “at the model layer, extraction, membership inference, and backdoors threaten confidentiality and behaviour.” Verified mapping: **Tramèr model extraction** reconstructs functionally equivalent models / confidential model information; **Shokri membership inference** leaks whether individual records participated in training; **Carlini memorisation** can reveal training data; **BadNets backdoor poisoning** causes attacker-chosen outputs on trigger-bearing samples, i.e. integrity/behaviour, and in NIST GenAI also availability/privacy/misuse in some backdoor variants. It is not accurate to make “backdoors” a cause of **confidentiality** in this blanket phrase. Backdoors can coexist with privacy attacks, but confidentiality for this sentence comes from extraction/membership inference/data extraction, not backdooring itself.

**Verification URLs.**  
- https://www.usenix.org/conference/usenixsecurity16/technical-sessions/presentation/tramer  
- https://www.computer.org/csdl/proceedings-article/sp/2017/07958568/12OmNBUAvVc  
- https://arxiv.org/abs/1708.06733  
- https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf

**Exact suggested change.** Replace model-layer clause with:

```latex
at the model layer, extraction and membership inference threaten confidentiality, while backdoors threaten integrity and attacker-controlled behaviour;
```

If citing NIST’s broader GenAI backdoor variants, say `backdoors can also affect availability or privacy in specific variants`, rather than silently broadening the claim.

### M-11 — **Low/Medium** — Slide grammar error: “Small control of the corpus”

**Locations**

- `slides.tex`, slide **5 “Data and Training-Time Threats”**, source line 66.  
- Rendered slide **5**.  
- Corresponding report sentence at `report.tex` line 46 says “An attacker who controls a small fraction of the corpus,” which is accurate.

**Verified evidence.** “Small control of the corpus” is grammatically incomplete and does not precisely state what is small. Verified Carlini et al. 2024 says minuscule amounts of adversarial noise can suffice; paper also discusses attackers controlling a fraction of public datasets. https://arxiv.org/abs/2302.10149 and https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf (NIST data-poisoning discussion).

**Exact suggested change.** Replace with one of:

```latex
\item A small attacker-controlled fraction of the corpus can steer behaviour, degrade accuracy, or plant hidden associations.
```

or, matching verified paper wording, `\item Minuscule amounts of adversarial poisoning can introduce targeted mistakes; larger poisoned fractions can have broader effects.` Keep “small fraction” rather than a numeric percentage unless a verified numeric claim from the paper is added.

### M-12 — **Medium** — Output PDF filename does not follow `Project title.pdf`

**Locations**

- Current rendered output `report/report.pdf`; current source build output `report.pdf`.  
- Guideline **Submission requirements**, `Project title.pdf`.  
- Current paper title `report.tex` line 12; current actual PDF title metadata empty.  
- Slides output `slides.pdf` is not necessarily the Blackboard report filename; ensure the **report** PDF follows naming rule.

**Verified requirement.** “Project reports must be named using the following name convention: `Project title.pdf`.” Submit PDF only. No web verification is required. Current `pdfinfo` shows output `report.pdf`, empty `Title`, `Author`, `Subject`, `Keywords`; output `report.pdf` does not contain the project title.

**Exact suggested change.** Build/copy the report as **`Securing Large Language Models and Generative AI Systems.pdf`** (shorten concise title if desired, using the same title on cover and PDF), not `report.pdf`. Remove/avoid submitting source `.tex`, `.md`, `.log`, `.aux`, rendered samples, or the `for seeing only dont use/` directory. Set PDF title metadata separately; renaming a file does not fill `pdfinfo.Title`. Check that no other `report.pdf` is accidentally submitted. Shorten title only if keeping it consistent with cover, slides and PDF name.

### M-13 — **Medium** — Required printed formatting conflicts are not just template preferences

**Locations**

- `report.tex` line 1 + document body; guideline **Report and Presentation format**.  
- Specific sub-issues are M-03; this finding captures remaining explicit checklist mismatches.

**Exact suggested change.** Produce a submission-checklist PDF in this order: required cover → research marking page → table of contents → Introduction → Discussion → Conclusion → References. Body and ordinary tables **Times New Roman**, **12pt**, **single line spacing**. PDF only. **1500–2000 body words**. Project title concise. References included and correctly numbered in **first-citation order**. Originality check run. Confirm no `Student N`, `[fill in]`, `Title`, `Name`, `ID`, `Project Title`, or `[fill]`. Confirm printed PDF, not just `.tex`, has all inserted pages. If instructor confirms IEEE style, retain IEEE numbering but explicitly reconcile IEEEtran defaults with guideline’s Times New Roman 12pt; guideline excerpt itself does not mention IEEE.

### M-14 — **Medium** — Part-level markdown references are inconsistent even though Final-Report is corrected

**Locations**

- `03-inference-app.md`, **Inference** body: `[12]`, `[13]`, but local **References** lists only `[1]`–`[5]`; first `[12]`/`[13]` inference concern.  
- `04-governance-framework.md`, local References `[1]`–`[5]`, while body + table use `[3]`, `[2]`, `[15]`, `[16]`, `[4]`, etc.; `02-model-weights.md` uses `[1]`–`[6]`, not global `[3]`, `[4]`, `[5]`, `[6]`, `[7]`, `[8]`, `[9]`, `[10]`; `01-data-training.md` uses author-year not numeric.  
- `Final-Report.md`, verified corrected `[1]`–`[16]`, first-citation order; `report.tex`, verified corrected `ref1`–`ref16`.  
- `sources.md`, source pack numbering `[1]`–`[16]`, not necessarily final report numbering; source item [12] incomplete as in M-06.

**Verified evidence.** Automated scan compares citations in each body with local listed references. Fragment files are apparently parts requiring renumbering, not standalone final papers; nevertheless, current inconsistencies can cause accidental reassembly errors. The **rendered deliverable is not wrong**, because `Final-Report.md` + `report.tex` are corrected. 

**Exact suggested change.** Do not patch rendered `report.tex`. If these part files will be reused, mark them “fragments; references are renumbered in Final-Report,” or renumber each fragment locally / convert all to unique keys. Ensure any rebuild reads only corrected `Final-Report.md`/`report.tex`, not raw parts. Re-run first-citation scan after assembly. (No source was edited in this review.)

### M-15 — **Conflicting requirement inside guidelines** — Plagiarism penalties are not mutually exclusive as printed

**Locations**

- Guideline **Copying/Plagiarism** prose.  
- Guideline **Project Marking Guide (for Research based project)**, `Plagiarism report more than 10% to 25%`, `more than 25% to 40%`, `more than 40%`, penalty cells.  
- Attached **Programming Project** table also lists different penalties, but it does not govern this research project.  
- This review found **no verified copying** in current report/slides; this finding is about the guideline, not an allegation.

**Verified requirement conflict.** Prose: if evidence of copying/pasting chunks exists and direct copying exceeds **10%**, **-4 marks**. Research marking table: **-3** for reported plagiarism **10%–25%**, **-7** for **25%–40%**, **-10** for **more than 40%**. It also says properly cited references are allowed and direct copying of several sentences/paragraphs is not. Programming marking table would use -5/-10/-20 but is for a different project type.

**Exact suggested change.** No artifact change can resolve ambiguity. Ask instructor which penalty mechanism applies; in the meantime run a plagiarism report on body prose (excluding references) and keep direct copying below **10%**, with properly verified citations. Since even the prose rule would impose -4 above 10%, do not rely on choosing the milder marking-table penalty. Ensure no `for seeing only dont use/` sample material was copied. A no-match check against supplied samples is not a full plagiarism scan.

---

## 3. Should-fix improvements (numbered)

### S-01 — Complete NIST taxonomy dimensions; distinguish attack classes from objectives

**Locations.** `report.tex` line 75; `Final-Report.md` **D**; `slides.tex`, slide **9**, line 133. **Verified.** NIST AI 100-2e2025 introduction says taxonomy includes key types of ML, life-cycle stage, **attacker goals, objectives, capabilities, knowledge**; GenAI taxonomy in Fig. 2 organizes first by system property/objective and outer-layer adversary capabilities, with attack classes as callouts; generated-AI attacks are also assigned life-cycle stage in taxonomy index. Current report says `life-cycle stage, attacker goals, capabilities, knowledge`, which is true but incomplete; slides says only `life-cycle stage, goals, capabilities`. **URLs.** https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf , https://csrc.nist.gov/pubs/ai/100/2/e2025/final .  
**Suggested change.** Replace with `attacks by life-cycle stage, attacker goals and objectives, capabilities, knowledge, and attack class; in GenAI, objectives map to availability, integrity, privacy, and misuse-enablement violations.` On slides retain only `stage, goals/objectives, capabilities, knowledge`, dropping nothing needed.

### S-02 — Make framework-mapping cells precise rather than blanket OWASP/NIST shorthand

**Locations.** `report.tex`, Table I line **94**, source cell `OWASP LLM03; NIST evasion and privacy`; rendered Table I row **Model and weights**; `slides.tex`, slide **10**, `Model & weights`; `Final-Report.md`, Table 1. Similar shorthand in Table I lines 93–96. **Verified.**

- OWASP **LLM03:2025 Supply Chain** covers contaminated/third-party models, tampering/poisoning, unsafe checkpoints/supply chain; it is not the sole OWASP mapping for all model/weights threats.  
- OWASP **LLM04:2025 Data and Model Poisoning** covers poisoning.  
- OWASP **LLM02:2025 Sensitive Information Disclosure** includes training-data/model inversion and sensitive output disclosure; it is relevant to membership inference / extraction concerns.  
- OWASP **LLM10:2025 Unbounded Consumption** says attacks can steal intellectual property by cloning model behavior / model theft and resource exploitation; relevant to extraction only insofar as uncontrolled query volume enables it.  
- NIST model extraction + membership inference are **privacy** attacks (`NISTAML.031`, `NISTAML.033`, etc.); BadNets backdoor poisoning + model poisoning are **poisoning** attacks (`NISTAML.023`, `NISTAML.026`, `NISTAML.051`, etc.); trojaned checkpoints also touch **supply chain**; evasion is a separate integrity attack not enough by itself.  
- OWASP LLM numbering checked against official 2025 list, not inferred.

**URLs.** https://genai.owasp.org/llm-top-10/ ; https://genai.owasp.org/llmrisk/llm032025-supply-chain/ ; https://genai.owasp.org/llmrisk/llm022025-sensitive-information-disclosure/ ; https://genai.owasp.org/llmrisk/llm102025-unbounded-consumption/ ; https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf .  
**Suggested change.** Split Model & weights row into `Extraction`, `Membership inference`, `Trojaned checkpoint`, or replace mapping cell with verified concise mapping: `Extraction → OWASP LLM10 + NIST privacy/model-extraction; membership inference → OWASP LLM02 + NIST privacy; trojaned checkpoint → OWASP LLM03/LLM04 + NIST backdoor/model poisoning + supply chain.` **Do not replace `OWASP LLM03; NIST evasion and privacy` with another shorthand unless every listed threat maps.** Check Data row `NIST poisoning and privacy`, Inference row `OWASP LLM01/LLM02/LLM05–LLM08`, Governance row against actual IDs at print time. If printed OWASP **2026** will be used, re-check numbering because OWASP now lists separate 2026 material; this review checks the requested **2025** list.

### S-03 — Add citations or explicitly label recommendations for currently uncited claims

**Verified scope.** “Uncited” does not automatically mean false; several items are reasonable recommendations. But factual claims need sources. Locations below are exact. 

1. `report.tex` **line 34**, Introduction: production deployment; organisations in finance/healthcare/education; assistants; summarisation; customer queries; tool calls. **Verified external examples**, but no inline citation. URLs: https://www.zendesk.com/blog/ai/productivity/large-language-models/ ; https://pmc.ncbi.nlm.nih.gov/articles/PMC11080827/ ; https://genai.owasp.org/llm-top-10/ . **Suggested change.** Cite a verified industry/OWASP source or write `For example, organisations...` without implying measured universality. Cite [1]/[2] already loaded for untrusted input + privileges if adding support.  
2. `report.tex` **line 44**, A: web-scale crawled/filtered/reused corpora with limited human review. Currently partly supported by [3]/[5], but not explicitly in those cells. **Verified** Carlini poisoning paper says web-scale internet crawls, infeasible manual curation, quantity-over-quality. URL https://arxiv.org/abs/2302.10149 . **Suggested change.** Add `\cite{ref5}` to this sentence; check first-citation order (ref5 already first-cited on same/earlier? In rendered report ref5 first appears after ref2/ref3; adding citation to earlier line would shift IEEE numbering; re-run order scan).  
3. `report.tex` **line 44**, poisoning objectives + `line 46`, exact attack variants. [5] is cited, but verified paper attacks are **split-view** and **frontrunning**, plus expired-domain and Wikipedia mechanisms. **Suggested change.** Name verified attack names + don’t say “hidden associations” are proven unless citing backdoor poisoning [ref3]. No new source needed if [5] + [3] are attached.  
4. `report.tex` **line 48**, A: provenance, restricted crawling, filtering, deduplication, sensitive-record removal, extraction/memorisation testing. [6] currently attached but does not verify every recommendation. **Verified related sources** OWASP LLM03 + LLM04 + NIST backdoor/poisoning mitigations. URLs https://genai.owasp.org/llmrisk/llm032025-supply-chain/ ; https://genai.owasp.org/llmrisk/llm042025-data-and-model-poisoning/ ; https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf . **Suggested change.** Cite [2]/[3] for LLM04 + provenance + filtering, or add a separately verified source; explicitly label provenance/deduplication/sensitive removal as recommended controls if no verified page-level source is retained.  
5. `report.tex` **line 53**, B: model-weight commercial value + statistical traces + security boundary. Partly supported by [6]-[9], but no citation attached in this paragraph. **Suggested change.** Cite [6] for training-data traces, [7]/[8] for confidentiality concerns, [9]/[3] for integrity/supply-chain. Verify NIST AI100-2 supply-chain + GenAI privacy sections. URL https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf .  
6. `report.tex` **line 57**, B: pretrained checkpoints + provenance verification; **line 59**, backdoor scanning + provenance checks. [9] verifies BadNets, [3] verifies poisoning/supply-chain, but backdoor-scanning tools/techniques are not verified by a primary source in `sources.md`. **Verified related source** NIST backdoor poisoning mitigations discusses data sanitization, trigger reconstruction, model inspection/sanitization; OWASP supply-chain checks; it does not verify a product called `backdoor scanning`. URLs https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf ; https://genai.owasp.org/llmrisk/llm032025-supply-chain/ . **Suggested change.** Say `model inspection/sanitization and provenance/integrity checks` rather than promising a `backdoor scanner`, or add verified tool citation.  
7. `report.tex` **line 70**, C: privilege separation; least privilege; sandboxing; human approval; output validation/encoding; Llama Guard + guardrails. Llama Guard [14] verified; OWASP LLM01/LLM05/LLM06 checked. **Suggested change.** Cite [2] + [14] + any verified sandbox/output-encoding source; label architectural recommendations separately. Human approval maps verified OWASP LLM06 **Require user approval**. URLs https://genai.owasp.org/llmrisk/llm062025-excessive-agency/ ; https://genai.owasp.org/llmrisk/llm052025-improper-output-handling/ ; https://arxiv.org/abs/2312.06674 .  
8. `report.tex` **line 70**, claim `These controls ... can be bypassed [12],[13]`. [12] proves adversarial suffixes can induce objectionable output in tested aligned models; [13] analyzes why safety training fails. They do not test **every** listed output filter, privilege control or sandbox. OWASP verifies guardrails/system-prompt restrictions can be bypassed. **Suggested change.** Change `These controls are probabilistic and can be bypassed` to `Guardrails are probabilistic and can fail; OWASP notes that prompt-injection prevention cannot be guaranteed and system-prompt restrictions can be bypassed. Other controls reduce consequence and must not rely on perfect classification.` Cite [2],[12],[13] + verified guardrail paper only where applicable. URLs https://genai.owasp.org/llmrisk/llm01-prompt-injection/ ; https://genai.owasp.org/llmrisk/llm072025-system-prompt-leakage/ ; https://arxiv.org/abs/2307.15043 .  
9. `report.tex` **lines 73–81**, D/Governance + Table I: NIST functions verified; OWASP verified; ATLAS verified; red teaming verified; proposed defence-in-depth + recurring testing + documented risk + monitoring are synthesis. Specific cells `OWASP LLM04; NIST poisoning and privacy`, `OWASP LLM03; NIST evasion and privacy`, `NIST poisoning and privacy`, etc. require correction under S-02. Not every evaluative sentence needs external citation, but attach verified sources to external factual claims; leave proposals explicitly marked as proposed.  
10. `slides.tex`, slide **3**: production/lifecycle, one channel, execution, privileges, web-scale, memorisation, transfer, core claim. Most have source on later slides but not inline on slide 3. **Suggested change.** Add short source labels, e.g. `(Greshake et al., 2023; Perez & Ribeiro, 2022)`, `(Carlini et al., 2021)`, `(Zou et al., 2023)`, `(Carlini et al., 2024)`, rather than leaving factual claims unattributed.  
11. `slides.tex`, slide **5**: attacker fraction + defences + residual risk. Carlini + provenance source only on first + last lines. **Suggested change.** Put `(Carlini et al., 2024)` on attacker-fraction line; verify OWASP/NIST sources for defence list.  
12. `slides.tex`, slide **6**: query throttling + output perturbation + monitoring + backdoor scanning + provenance checks; only watermarking is cited. **Suggested change.** Cite verified model-extraction paper + NIST/OWASP for query limiting/output trade-offs; say `model inspection/sanitization` if no verified `backdoor scanning` source.  
13. `slides.tex`, slide **8**: Llama Guard + all technical controls. **Suggested change.** Add `(Inan et al., 2023)` to Llama Guard; cite OWASP LLM01/LLM05/LLM06 for controls or mark `Recommended controls`.  
14. `slides.tex`, slides **9–12**, Final-Report **D/Conclusion**: `Attacks evolve faster than controls`; `benchmarks immature`; `agentic/multimodal`; `no single defence`; `continuous process`. These are report synthesis, but factual catalogue claims need verified citations. Verified: NIST AI100-2 §4 evaluation discusses lack of reliable benchmarks; NIST says multimodal attacks; OWASP has separate **Agentic Top 10 2026** and LLM **multimodal** notes; OWASP LLM applies to LLM systems; **agentic/multimodal coverage gap** is verified as a current separate-catalogue fact, not as “nothing exists.” URLs https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf ; https://genai.owasp.org/top-10-for-agentic-applications-2026/ ; https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/ ; https://genai.owasp.org/llmrisk/llm01-prompt-injection/ .  
15. `report.tex` **lines 115–137**, References. **Citation correctness.** All 16 report references are cited, none are uncited, order is correct; but not every bibliographic field required for full IEEE style is present. M-06 corrects missing authors. Other improvements: verified title capitalization; actual title for ref11 is **`Ignore Previous Prompt: Attack Techniques For Language Models`**, current sentence-case title is not a factual error but can match original; ref9 actual title capitalization; ref3 actual title. Add publisher `arXiv`, arXiv URLs, DOI, conference pages, article numbers, volume/issue where available; italicize venue names in manual `\bibitem`s; preserve accents (`Tramèr`, `Erlingsson`, etc.). Verified ref1 URL https://arxiv.org/abs/2302.12173 ; ref5 https://arxiv.org/abs/2302.10149 ; ref6 https://www.usenix.org/conference/usenixsecurity21/presentation/carlini-extracting ; ref11 https://arxiv.org/abs/2211.09527 ; ref16 https://aclanthology.org/2022.emnlp-main.225/ .

### S-04 — Preserve verified IEEE first-citation order after every insertion

**Location.** `report.tex`, all `\cite`s + lines 106–139; `Final-Report.md`, all `[n]` + References; `slides.tex`, author-year vs numbered distinction. **Verified currently correct.** Source-order scan finds first occurrences `ref1`→`ref16` in exactly order 1→16; bibliography `ref1`→`ref16`; all 16 cited; no missing key; no undefined/citation warnings; rendered first occurrences `[1]`…`[16]` in correct order. `Final-Report.md` first occurrences `[1]`…`[16]`; listed `[1]`…`[16]`. **Caution.** The `table*` float prints Table I on rendered page 4 while references print on page 3; printed order can differ from printed-position order, but IEEE numbering follows source/first-citation order, which is correct. **Suggested change.** After adding any new factual citation or correcting M-06, re-run source-order scan and rebuild twice; don’t renumber manually without checking which citation appears first. Slides are author-year, not required to match report numeric order, but all sources in M-07 must be added.

### S-05 — Reformat Table I for legibility; investigate 12 underfull boxes

**Locations.** `report.tex`, Table I lines **83–99**; rendered Table I on **page 4**; `report.log`. **Verified log facts.** `report.log` contains **12 Underfull \hbox** warnings, **0 Overfull \hbox**, **0 Overfull \vbox** (no Overfull lines at all); no undefined references or multiply-defined-label warnings; no printed clipping found by rendering + complete text extraction + bounding checks. Underfull entries are mostly heavy wrapping in narrow table cells (`memorisation`, `sensitive`, `Inference`, `jailbreaks`, `guardrails`, `unmanaged`, etc.) plus references at lines 107–108,129–130,135–136; `report.log` sources inside table lines 93–96. **Not verified.** Actual rendered visual legibility cannot be checked because image input is unavailable. **Suggested change.** Render page 4 at print projection size and inspect. Widen columns / make table full `\textwidth`, sum column widths to `1.0\textwidth`, reduce padding, shorten cell phrases, or split into two tables. Ensure 8pt/`\footnotesize` remains readable; currently `\footnotesize` + five `p` columns + `\tabcolsep=4pt` creates heavy wrapping. Rebuild; accept badness if no overfull **and** visual readability passes. Apply harmless `\emergencystretch` or `\sloppy` only if needed; it does not itself improve print legibility. Check table after changing font to 12pt under M-03. Do not hide warnings without checking output.

### S-06 — Check widow/orphan lines accurately; current automated check finds none but visual confirmation remains

**Location.** Rendered `report.pdf`, pages 1–4; `report.log`. **Verified.** LaTeX has non-zero `\widowpenalty`, `\clubpenalty`, `\displaywidowpenalty`; IEEEtran output routine uses high club/widow penalties; current `\raggedbottom`. Boundary scan of rendered lines/blocks at every column/page transition finds **no clear single-line widow/orphan paragraph blocks**; no LaTeX widow warning exists in log (LaTeX does not emit ordinary widow warnings by default). **Not verified.** Visual inspection unavailable. **Suggested change.** After M-03 formatting changes, render at final page size, inspect each column/page break, and check both left+right columns. If found, adjust local `\enlargethispage{1\baselineskip}`, shorten/lengthen one preceding phrase, insert `\needspace`, or `\vspace`; do not hide a widow by creating overfull/clipped output. Re-run log scan. No current Must-fix widow defect is claimed.

### S-07 — Slides slide 13 references are dense; split if actual projection readability fails

**Locations.** Slide **13 “Selected References I”**; `slides.tex`, lines 192–205; rendered slide 13. **Verified measurable facts.** Slide has **146 printed words incl. footer** (approximately 130–135 excluding repeated footer); currently **nine** references; `\footnotesize`; `allowframebreaks`; rendered lines for last reference end at y=232.9pt; footer begins at y=241.1pt; no measured clipping or overfull warnings; no horizontal overflow. **Not verified.** Actual legibility. **Suggested change.** Since M-07 adds five verified sources, split **Selected References** across two or three frames with 6–7 references per slide, keep `\footnotesize` only if readable, or reduce to shorter `et al.` forms + arXiv/DOI identifiers. Retain `allowframebreaks`. Keep references after Q&A content rearranged appropriately; title currently says **Selected References I** but there is no **References II**, which becomes correct only after splitting. Renumber final slides automatically.

### S-08 — Review slide 10 + slide 9 + slide 8 table/block density at final projection size

**Locations.** Slide **10**, `\footnotesize`, four columns + header, 81 printed words; slide **9**, 110 printed words; slide **8**, 78 printed words. **Verified.** No overfull/underfull output; table cells are wrapping; no printed clipping in bounding scan; source table widths sum `2.4 + 3.4 + 4.6 + 3.0 = 13.4cm`, less than text width; slide 10 uses `arraystretch=1.4`. Slide 10 `MI` is used but not expanded on that slide; report expands membership inference but slide 4/6 already do. **Suggested change.** Replace `MI` with `Membership inference`; verify projector legibility. Shorten verbose cells (`Extraction; membership inference; trojaned checkpoints`, `Provenance, filtering, extraction tests`, `RMF cycle, ATLAS, red teaming`) rather than reducing font. Consider moving one row to slide 11 if rendered lines are too small. Print one slide at 1280×720 and inspect.

### S-09 — Slide 1 duplicate date; title-page/footer repetition

**Location.** Slide **1**, `slides.tex`, `\date{...}` line 17 + `\titlepage` lines 21–23; rendered slide 1. **Verified.** Titlepage prints `CS 320 Computer Security — December 2026`; infolines footer prints short date `CS 320 Computer Security — December 2026` + page number. Thus date appears twice on slide 1. On all slides footer contains author short, title short, date, frame number. **Suggested change.** Simplest: `\begin{frame}[plain] \titlepage \end{frame}` for slide 1, or retain footer but remove `\date{}` from titlepage / set shorter `\date[December 2026]{...}` for footer while using `\titlepage` content carefully. Beamer `\date[short]{long}` can distinguish footer short date; if titlepage also prints long date, `[plain]` is cleanest. Keep `\insertshortdate{}` only in footer on content slides.

### S-10 — Synchronize `agentic` vs `autonomous` terminology

**Locations.** Slide **11**, lines **173** + **176**: earlier `Agentic ... current catalogues`, future work `autonomous ... systems`; report uses `agentic` throughout. `slides.tex` Conclusion slide 12 says autonomous actions? No; check rendered slide 11 only. **Suggested change.** Change slide 11 line 176 `autonomous and multimodal systems` → **`agentic and multimodal systems`.** Keep agentic terminology in report + slides + conclusion. Check new verified **OWASP Top 10 for Agentic Applications 2026** separate catalogue if mentioning; if scoring only OWASP LLM Applications 2025, say `current catalogues may need separate agentic checks`, not `not yet fully capture` unqualified. 

### S-11 — Check PDF title + author + hyperlinks + accessibility; `pdfinfo` fields currently empty

**Locations.** `report.tex` lines 1–22; rendered `report.pdf`; `slides.pdf`. **Verified.** `report.pdf` `pdfinfo`: Title/Author/Subject/Keywords empty; Creator `LaTeX with hyperref`; not tagged. `slides.pdf` author placeholders; slides title/subtitle present. No JavaScript; not encrypted. **Suggested change.** Add `\hypersetup{pdftitle={...}, pdfauthor={...}, pdfsubject={CS 320 research report}, pdfkeywords={...}}`; fill names. Rebuild. Optionally enable tagged PDF only if instructor requires accessibility; guideline does not. Check hyperlinks resolve; broken rendering due hyphenation in `\url` can be improved with `xurl`, without creating overfull. Do not claim PDF/UA unless actually tested.

### S-12 — Tighten title concision; keep report/slides/Final-Report titles synchronized

**Locations.** `report.tex` line 12; `slides.tex` line 13 + line 14; `Final-Report.md` title; rendered titles; required output name. **Verified.** Current report title **`Securing Large Language Models and Generative AI Systems: A Lifecycle Analysis of Threats, Defences, and Open Gaps`** (17 words); slides use shorter title + subtitle; guideline says title `must convey what the report is about but must be very concise.` No factual error. **Suggested change.** Consider main title **`Securing Large Language Models and Generative AI Systems`**, subtitle `A Lifecycle Analysis...` only in slides; synchronize `Final-Report.md`, cover, slides, PDF output name. If full current title is accepted, leave it. Consistency check body promises vs actual OWASP/NIST coverage, not just titles.

### S-13 — Confirm originality + verify currently uncited sources against `sources.md` policy

**Locations.** `sources.md` preamble says “Report text must cite only these”; `sources.md` verified source pack. **Verified.** No `for seeing only dont use/` sample chunks match report/slides in an 8-word shingle scan against supplied **My Project** + **My Presentation** samples. All currently numbered report references are in source-pack-style verified sources; several proposed additions in S-03/M-07 are verified directly with web search but are **not** currently in `sources.md`. **Conflict.** If `sources.md` truly restricts report text to its list, adding any external verified source requires adding it to `sources.md`; but if M-07 adds slides references absent there, update source pack. **Suggested change.** Do not cite anything “from memory.” Verify every URL + title + author + venue + year + version; append verified sources to `sources.md` before rebuilding; run full plagiarism scan on body prose; keep no more than 10% direct copying; distinguish paraphrase + own synthesis + properly cited quotations. No sample under `for seeing only dont use/` may be copied.

### S-14 — Re-check guidelines wording that differs from IEEE habits

**Locations.** Guideline vs `report.tex`. **Verified.** Guideline does not say IEEE explicitly; it says references + formatting + font + table of contents + Times New Roman 12 single-spaced. It says `Title –Must convey...`, `Conclusions`, not `Conclusion`; report uses `Conclusion`, acceptable. It says `Discussion`, report uses `Discussion and Analysis of Related Work`, acceptable. `First Semester 2026-2027` on cover; preamble currently has `First Semester 2026--2027`, acceptable LaTeX rendering, but no cover. It says `Computer Security` + `CS 320`; report currently says `CS 320 Computer Security`, but no cover. It says `Project Report`, absent. **Suggested change.** Build exact cover + marking skeleton in M-01; ask instructor if IEEEtran conflicts with TNR12 single-column requirement; don’t infer requirements not printed.

### S-15 — Add explicit accuracy note separating verified facts, synthesis, uncited recommendations

**Locations.** `report.tex`, especially §II-D + Conclusion; slides; `Final-Report.md`. **Verified.** Facts with sources are generally accurate except M-04/M-05/M-06/M-09/M-10; proposals are mostly correctly introduced as proposed. But some factual claims are uncited as in S-03, and some printed “Framework mapping” cells are shorthand. **Suggested change.** Prefix proposal cells `Proposed mapping`, `Proposed controls`, `Recommendation`, etc.; footnote that verified source details can change (OWASP currently lists 2026; NIST has planning note / errata); don’t say `current catalogues do not fully capture` without checking separate agentic/multimodal catalogues. Keep honest hedge at report §II-B `LLM risk is extrapolated rather than measured`, which is verified-correct.

---

## 4. Verified-correct items (do not “fix” these)

### 4.1 Requirements and scope

1. **Project selection.** Topic 3 is expressly listed in research topic 3; title and content match `Securing large language models and generative AI systems`.  
2. **Research vs programming.** Scoring applies research **Report writing 10 + Presentation 5 = 15**, not programming 7.5+7.5. Attached research table’s 150 points scales to 15; `Grade for this Project` says 15.  
3. **Formatting words that *are* satisfied.** PDF output exists; A4 `report.pdf`; `a4paper` + `IEEEtran`; page size verified; output `slides.pdf` is 16:9; `single line spacing` is in effect in IEEEtran; **font size issue is separate**; originality scan in §S-13 did not find sample copying.  
4. **Body word count.** Independent counts in §1.3 show core body prose + abstract inside **1500–2000**, not relying on references/rendered PDF total. No content needs to be cut for word count.  
5. **Table of contents.** `report.tex` line 32 has `\tableofcontents`; rendered PDF **Contents** page lists Introduction, §II + A–D, Conclusion, References with page numbers; `Final-Report.md` has a matching handwritten ToC. No undefined-reference or rerun warnings.  
6. **Required report structure.** Concise title; Introduction background/context; problem focus; tools/technologies; strengths/weaknesses; Discussion subsections; Conclusion restating major points; future directions; References.  
7. **No sample copying.** No 8-word matching shingle found against supplied `My Project نموذج للاطلاع فقط.pdf`, `My Presentation.pdf`, or `conference-template-a4.docx` template checks where applicable. Samples under `for seeing only dont use/` were not used as sources.  
8. **Not confusing confidential sample directory.** README states samples under `for seeing only dont use/` must not be copied; current artifacts do not copy them.

### 4.2 IEEE numbered references and citation correctness

1. **Manual IEEEtran bibliography.** `\begin{thebibliography}{16}` + `\bibitem{ref1}`…`\bibitem{ref16}` + `\cite`, numbered rendering; `Final-Report.md` uses `[1]`…`[16]`.  
2. **First-citation order.** Source scan in report `report.tex` finds first occurrences in precisely order `ref1, ref2, … ref16`; bibliography order `ref1`…`ref16`. `Final-Report.md` finds first numeric occurrences `[1]`…`[16]`; references list `[1]`…`[16]`. Comma-separated citations are expanded for checking; order inside a group does not affect first occurrence.  
3. **No key problems.** All 16 references are cited; no uncited bibitem; no `\cite` key without `\bibitem`; no undefined-citation LaTeX warning; no missing reference number in rendered extraction.  
4. **Reference numbering is stable.** First occurrences in rendered body are `[1]`, `[2]`, … `[16]`; printed references `[1]`…`[16]`. Table I citations are already numbered to match; `table*` placement does not renumber.  
5. **Reference [1] Greshake.** Title `Not what you've signed up for: Compromising real-world LLM-integrated applications with indirect prompt injection`; authors K. Greshake, S. Abdelnabi, S. Mishra, C. Endres, T. Holz, M. Fritz; arXiv 2302.12173 (2023). Verified. URL https://arxiv.org/abs/2302.12173 .  
6. **Reference [2] OWASP.** `OWASP GenAI Security Project`, **OWASP Top 10 for LLM Applications 2025**, 2025, https://genai.owasp.org/llm-top-10/ . Verified list **LLM01 Prompt Injection; LLM02 Sensitive Information Disclosure; LLM03 Supply Chain; LLM04 Data and Model Poisoning; LLM05 Improper Output Handling; LLM06 Excessive Agency; LLM07 System Prompt Leakage; LLM08 Vector and Embedding Weaknesses; LLM09 Misinformation; LLM10 Unbounded Consumption.**  
7. **Reference [3] NIST AI 100-2e2025.** Title verified; six listed authors verified; initials `A. Fordyce` correspond to verified **Alie Fordyce**; NIST AI **100-2e2025**; March 2025; DOI **10.6028/NIST.AI.100-2e2025**. Verified. URL https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf .  
8. **Reference [4] NIST AI RMF 1.0.** E. Tabassi (Elham Tabassi); NIST AI **100-1**; `Artificial Intelligence Risk Management Framework (AI RMF 1.0)`; January 2023; DOI **10.6028/NIST.AI.100-1**. Verified. URL https://nvlpubs.nist.gov/nistpubs/ai/nist.ai.100-1.pdf ; https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10 .  
9. **Reference [5] Carlini poisoning.** `Poisoning Web-Scale Training Datasets is Practical`; verified authors N. Carlini, M. Jagielski, C. A. Choquette-Choo, D. Paleka, W. Pearce, H. Anderson, A. Terzis, K. Thomas, F. Tramèr; IEEE S&P 2024; arXiv 2302.10149. **Paper’s own verified attacks:** split-view poisoning via mutable internet content incl. purchasing expired domains; frontrunning poisoning against periodically snapshotted crowdsourced content incl. Wikipedia; practical immediate attacks; low cost; small poisoned fraction; targeted mistakes. Verified. URLs https://arxiv.org/abs/2302.10149 ; https://arxiv.org/pdf/2302.10149 ; https://ieeexplore.ieee.org/abstract/document/10646610 .  
10. **Reference [6] Carlini extraction.** `Extracting Training Data from Large Language Models`; verified authors N. Carlini, F. Tramèr, E. Wallace, M. Jagielski, A. Herbert-Voss, K. Lee, A. Roberts, T. Brown, D. Song, Ú. Erlingsson, A. Oprea, C. Raffel; USENIX Security 2021; arXiv 2012.07805. Claim memorisation / verbatim recovery / sensitive data verified. URL https://www.usenix.org/conference/usenixsecurity21/presentation/carlini-extracting ; https://www.usenix.org/system/files/sec21-carlini-extracting.pdf .  
11. **Reference [7] Tramèr model extraction.** `Stealing Machine Learning Models via Prediction APIs`; F. Tramèr, F. Zhang, A. Juels, M. K. Reiter, T. Ristenpart; USENIX Security 2016. Black-box query attacks reconstruct equivalent / near-equivalent or functionally equivalent models; paper studied logistic regression, neural networks, decision trees and online services; it did **not** measure every LLM. Report’s explicit `smaller classifiers ... LLM risk extrapolated rather than measured` is **verified-correct**. URL https://www.usenix.org/conference/usenixsecurity16/technical-sessions/presentation/tramer ; PDF https://www.usenix.org/system/files/conference/usenixsecurity16/sec16_paper_tramer.pdf .  
12. **Reference [8] Shokri membership inference.** `Membership Inference Attacks Against Machine Learning Models`; R. Shokri, M. Stronati, C. Song, V. Shmatikov; IEEE S&P 2017. Black-box membership inference for individual training records verified. URL https://www.computer.org/csdl/proceedings-article/sp/2017/07958568/12OmNBUAvVc ; arXiv https://arxiv.org/abs/1610.05820 .  
13. **Reference [9] BadNets.** `BadNets: Identifying Vulnerabilities in the Machine Learning Model Supply Chain`; T. Gu, B. Dolan-Gavitt, S. Garg; arXiv 1708.06733 (2017). Report has correct words/case; claim normal behavior until attacker trigger, attacker-chosen output, poisoned/outsourced checkpoint verified. URL https://arxiv.org/abs/1708.06733 ; PDF https://arxiv.org/pdf/1708.06733 . **Slides title is separate M-08.**  
14. **Reference [10] Kirchenbauer watermark.** Verified title/authors/venue; claim must be narrowed per M-04.  
15. **Reference [11] Perez & Ribeiro.** `Ignore Previous Prompt: Attack Techniques For Language Models`; Fábio Perez + Ian Ribeiro; NeurIPS ML Safety Workshop 2022; arXiv 2211.09527. **Goal hijacking** = redirect output toward attacker-selected objective; **prompt leaking** = disclose hidden instructions. Current sentence-case title in rendered references is not false. URL https://arxiv.org/abs/2211.09527 ; workshop verification https://ae.studio/research/prompt-injection ; http://github.com/agencyenterprise/PromptInject .  
16. **Reference [12] Zou et al.** Title + arXiv + year + existing authors correct; incomplete authors M-06; transfer verified to black-box publicly released LLMs incl. ChatGPT/Bard/Claude + open-source LLMs in paper abstract.  
17. **Reference [13] Wei et al.** `Jailbroken: How Does LLM Safety Training Fail?`; A. Wei, N. Haghtalab, J. Steinhardt; NeurIPS 2023; arXiv 2307.02483. **Competing objectives** verified; **mismatched generalization** verified (report’s British `generalisation` in prose is correct; reference title no issue). URL https://arxiv.org/abs/2307.02483 ; https://proceedings.neurips.cc/paper_files/paper/2023/hash/fd6613131889a4b656206c50a8bd7790-Paper-Conference.pdf .  
18. **Reference [14] Llama Guard.** Verified title `Llama Guard: LLM-based Input-Output Safeguard for Human-AI Conversations`; H. Inan, K. Upasani (Kartikeya Upasani), J. Chi (Jianfeng Chi), et al.; arXiv 2312.06674 (2023). Input + output safeguard; prompt/response classification; customization verified. URL https://arxiv.org/abs/2312.06674 .  
19. **Reference [15] MITRE ATLAS.** `ATLAS: Adversarial Threat Landscape for Artificial-Intelligence Systems`; MITRE; https://atlas.mitre.org/ . Knowledge base of adversary tactics, techniques, observed/real-world cases for AI/ML systems; verified. **Slides M-07 adds it.**  
20. **Reference [16] Perez et al.** `Red Teaming Language Models with Language Models`; E. Perez, S. Huang, F. Song, T. Cai, R. Ring, J. Aslanides, A. Glaese, N. McAleese, G. Irving; EMNLP 2022. Language-model-generated test cases against target language models; classifier/evaluation scaling verified. URL https://aclanthology.org/2022.emnlp-main.225/ ; PDF https://aclanthology.org/2022.emnlp-main.225.pdf .  
21. **Sources pack.** `sources.md` contains verified source list + identifiers and LLM01–LLM10; all currently rendered references correspond to verified sources. Exception M-06.  
22. **Slides’ currently correct references.** Slide 13 currently correctly includes [renders as bullets, not numeric] Carlini24, Carlini21, Tramer16, Shokri17, Gu17 with **Machine Learning abbreviation error M-08**, Greshake23, Zou23 `et al.`, Vassilev25, OWASP25. Slide 13 does **not** currently include broken numeric keys; missing references M-07.

### 4.3 NIST + OWASP + framework facts verified correct

1. **NIST AI RMF functions.** `Govern`, `Map`, `Measure`, `Manage`; continuous/iterative cycle; risk management throughout AI lifecycle. Report’s condensed descriptions verified. **Govern:** cultivate risk culture; policies; accountability; roles; training; risk tolerance; assess impacts; monitoring; third-party; documentation; report wording `Govern function establishes accountability, policy, risk tolerance` is accurate. **Map:** context; intended purposes; impacts; stakeholders; risks incl. to users/others; characterizes; sources verified. **Measure:** analyze, quantify, benchmark, monitor, evaluate metrics; track. **Manage:** prioritize; treat; respond; recover; communicate; monitor; improve; allocate resources. No claim that NIST mandates one order; report says cycle.  
2. **NIST AI100-2 facts.** `Adversarial Machine Learning`, `Taxonomy and Terminology`, `Attacks and Mitigations`; life-cycle; attacker goals/objectives/capabilities/knowledge; GenAI + PredAI; data poisoning; backdoor; evasion; privacy; extraction; prompt injection; indirect prompt injection; misuse; supply chain; mitigation limitations; multimodal + agentic-related discussion in challenges. **Simplicity omission** S-01. **Terminology issue** M-05.  
3. **OWASP facts.** Correct 2025 numbering LLM01–LLM10; verified official titles. Correct in-text numbering at report line 70 + Table I + slides slides 7,10: LLM01, LLM02, LLM05–LLM08, LLM03, LLM04, LLM06, LLM07, LLM08 etc. **Correct claims.** LLM01 prompt injection incl direct/indirect; LLM02 sensitive info; LLM03 supply chain; LLM04 data/model poisoning; LLM05 improper output handling; LLM06 excessive agency; LLM07 system prompt leakage; LLM08 vector/embedding weaknesses; output filtering can reduce risk but prompt injection cannot simply be fully prevented; OWASP recommends least privilege, minimize extension functionality, output validation, human approval; output sanitization relevant.  
4. **Framework comparison.** The report/slides characterization `NIST AI 100-2 is descriptive`, `OWASP is prescriptive but application-centric`, `MITRE ATLAS is adversary-centric`, `only combination covers stage, failure mode, technique` is a reasoned synthesis; no web source verified every word of that phrase. The **existence and scope** of NIST + OWASP + ATLAS were verified; the characterization should not be marked as a quote from those projects.  
5. **Red teaming.** Verified LM-generated test cases against target LM; generated test cases; automated scaling vs human test cases; findings can feed risk management. Report correctly recommends iterative `Map` + `Measure`, monitoring, documented risk, recurring testing. It doesn’t claim red teaming proves safety.  
6. **Defence in depth.** Layered controls + no single defence sufficient + continuous evaluation + governance; consistent across report + slides + conclusion. Not contradicted by verified sources.

### 4.4 Technical content verified correct

1. **Shared token stream.** LLM applications blur data/instruction; direct + indirect prompt injection; operator/system instructions, user data, retrieved content all model-visible; no reliable architectural boundary marks which span to obey; external content can carry instructions. Verified against Perez & Ribeiro + Greshake + OWASP.  
2. **Indirect injection.** Instructions in documents, web pages, email/retrieved content/third-party material can execute when ingested; adversary can act with application permissions and connected tools; retrieval, browsing, document summarisation expand attack surface.  
3. **Direct injection.** Crafted user input can override task; goal hijacking; prompt leaking; system-prompt leakage; report carefully says attempts, not guaranteed compromise.  
4. **Jailbreaks.** Adversarial suffixes transfer across distinct aligned models; jailbreaking disregards safety; competing objectives; mismatched generalization; verified against Zou + Wei + OWASP.  
5. **Data poisoning.** Training data poisoning can affect pretraining/fine-tuning/embedding; integrity + availability; targeted + backdoor + model poisoning; triggers; poisoned checkpoint; expired-domain + periodic-snapshot mechanisms.  
6. **Poisoning details.** Small fraction can introduce targeted mistakes / steer / degrade / hidden trigger; not every poisoning attack requires majority; not every attack succeeds; report doesn’t claim inevitability.  
7. **Memorisation/privacy.** Training data can be memorised + reproduced; sensitive + verbatim + personal data; membership inference can reveal participation but does not automatically recover full record; report distinguishes memorisation extraction vs membership inference.  
8. **Model extraction.** Black-box prediction APIs can reconstruct functionally equivalent model; confidentiality + IP + enabling later attacks; verified; report accurately notes verified source tested smaller classifiers + LLM extrapolation.  
9. **Backdoors.** Normal behavior except trigger; attacker-chosen output; poisoned training + contaminated checkpoint + model poisoning; trigger + provenance + inspection/sanitization.  
10. **Data controls.** Provenance, trusted sources, filtering, deduplication, sensitive removal, memorisation testing, content filtering; verified relevant sources; which combination is mandated by course is not claimed.  
11. **Model controls.** Query throttling, rate limits, output perturbation, monitoring, watermarking, provenance/integrity checks, backdoor inspection/sanitization; watermark scope narrowed M-04; query claim narrowed M-09.  
12. **Application controls.** Input/output guardrails incl Llama Guard; least privilege; privilege separation; sandboxed tools; human approval; output validation + safe encoding; monitoring; bound damage not certify safety; output handling vs prompt injection distinction.  
13. **Governance + scope.** Data + model + inference + governance; distinct threats/controls; residual risks; safety-utility trade-off; attacks evolve; benchmarks weak; agentic + multimodal; verified-correct caveats. **Do not “fix”** honest limitations merely because defences are not complete.  
14. **Slides/report consistency that is already correct.** Same title/subtitle family; same four students placeholder structure; same lifecycle claim; same layers; same threat names; same controls; same OWASP IDs; same NIST frameworks; same residual risks; same no-single-defence conclusion; same future directions; report references provide fuller support.  
15. **Slides formatting currently correct.** `aspectratio=169`; no navigation symbols; consistent `Madrid`; title + outline + sections + conclusion + Q&A + references; `\tableofcontents`; `booktabs`; column widths sum safely on slide 10; no overfull/underfull; no clipping in available PDF extraction + bounding checks; all currently rendered content appears present. **Visual check remains.**  

### 4.5 LaTeX diagnostics verified

- `report.log`, `slides.log`: no `Undefined citation`, `Undefined reference`, `Label ... multiply defined`, missing `\end`, or `Overfull` output in final logs; rendered references/citations complete.  
- `report.log`: **12 Underfull \hbox**, **0 Overfull \hbox**, **0 Overfull \vbox**; no output truncation detected. `report.log` table + reference hyphenation issues are log-quality notes; no current proof of visual overflow.  
- `slides.log`: **0 Overfull**, **0 Underfull**; generated `slides.snm` empty but `slides.nav`, `slides.toc`, `slides.out` present; outline output complete.  
- `report.pdfinfo` + `slides.pdfinfo` equivalent `pdfinfo`: valid PDFs, not encrypted; A4 report; slides page size correct; no JavaScript.  
- `report.pdf` + `slides.pdf` extracted with `pdftotext -layout`; source scanned with `nl`; rendered to PNG; bounding boxes checked; exact source lines verified.  
- No `report.tex`, `slides.tex`, part markdown, `Final-Report.md`, `sources.md`, samples, guidelines or other project source was edited.

---

## 5. Anything unverified

1. **Visual rendering.** PNG pages/slides were rendered at 110 dpi report / 90 dpi slides + slide bounding checks, but this model does not support image input. An attempted image read returned `Cannot read ... (this model does not support image input)`. **Cannot truly inspect pixels, font appearance, color contrast, alignment aesthetics, table readability at projection size, printed widow placement, or slide readability.** No OCR was used. What is verified is valid rendering, complete extracted text, source content, log diagnostics, bounding boxes, font family/size, and measurable density. S-05/S-06/S-07/S-08 require human visual check.  
2. **Actual presentation delivery.** Slides contain no recorded speech. **Cannot verify actual Q&A content, answer quality, speaker responsiveness, vocal clarity, pacing, eye contact, timing, handling pressure, teaching skill, style in live delivery, or presenter readiness.** Presentation components in §1.2 are explicitly provisional artifact-only scores.  
3. **Speaker notes / Q&A backup.** None found in `slides.tex`. Cannot verify anything supplied separately to instructor.  
4. **Full plagiarism check.** No commercial plagiarism service / full web-corpus scan was run. Verified no copying from supplied samples; verified current facts and references; cannot prove originality beyond checking what was available.  
5. **Instructor interpretation.** Guideline conflicts requiring confirmation: (a) research plagiarism penalty prose -4 vs marking-table -3/-7/-10 vs programming -5/-10/-20; (b) whether IEEE two-column `IEEEtran` is acceptable despite no explicit guideline IEEE requirement; (c) whether any IEEE footnote exception permits abstract/table text below 12pt; (d) whether title-page content and cover-page order in M-01 matches instructor template; (e) conflict between requested aspect ratio/checks and actual guideline, where actual guideline does not state slides aspect ratio.  
6. **Not every external source on web verified.** The report’s factual claims relevant to listed defects + all 16 references were checked with web search / official PDFs / project pages. Suggested extra sources in S-03 are verified URLs but **not** claimed to satisfy `sources.md` policy until added + rechecked. Claims explicitly labelled synthesis/proposed are not asserted to be directly verified. SearXNG reported some unavailable engines (Brave/CAPTCHA/rate-limit, Wikidata access denied, some timeouts); official pages/PDFs/ACL Anthology/arXiv/NIST/USENIX sources supplied sufficient verification for listed findings.  
7. **Exact legal/title details outside scope.** KFU logo/artwork, instructor signature fields, Blackboard submission mechanics, current course roster, student names/IDs, and actual Blackboard plagiarism report are unknown. No invented values supplied.  
8. **Web version volatility.** OWASP currently lists a separate **2026** edition + Agentic Top 10; verified claims here concern the requested/current **OWASP Top 10 for LLM Applications 2025**. If instructor requires 2026, re-check numbering/titles; no silent switch was made. NIST PDF includes a planning note about identified errata; claims checked against accessible March 2025 NIST AI 100-2e2025, not a later revision.  
9. **No claim of absolute safety.** Scoring reflects current artifacts. Actual examiners may weight placeholders, guideline conflicts, IEEE style details, or presentation observation differently.

---

## 6. Recommended repair order

1. Fill author + IDs + project title; insert required KFU cover + research marking pages; rename PDF; set PDF metadata.  
2. Apply verified corrections M-04 through M-12 (watermark scope, NIST categories, Zou authors, slides references, BadNets title, mitigation wording, conclusion attribution, grammar).  
3. Resolve M-03 actual **Times New Roman 12pt single-spaced** requirement with renderer test; rebuild; re-check no overflow, page breaks, table legibility, widows.  
4. Re-run IEEE first-citation scan + rendered citation scan + undefined-reference checks. Re-run body word count 1500–2000 after inserted material.  
5. Rebuild slides; add M-07 references; apply S-01/S-02/S-08/S-09/S-10; split references if needed; inspect actual projection.  
6. Synchronize `report.tex`, `Final-Report.md`, slides, `sources.md`, slide title + report title + output filename; correct part-level references if reused.  
7. Run originality check; verify no `for seeing only dont use/` samples; confirm no unverified factual additions. Submit PDF only, named `Project title.pdf`, in required order.
