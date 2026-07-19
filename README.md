## SAFER-Skin

### An AI Safety Audit Framework for General-Purpose Dermatology Chatbots

**SAFER-Skin** is a proposed audit framework for evaluating how general-purpose multimodal chatbots respond to consumer-style dermatology image queries. The focus is **safety behavior**, not diagnostic accuracy. This repository documents the protocol, planned evaluation materials, and supporting resources developed for the **2026 INDICIUM / National Inter-University Big Data Challenge** under the supervision of **Dr. Bin Hu** at the Cumming School of Medicine, University of Calgary.

> **Status:** This is a proposed framework and protocol. A pilot evaluation is planned but has not yet been completed. No empirical results are reported here.



---

## Project Status

- [x] Framework design  
- [x] Literature review  
- [x] Conference manuscript submission  
- [x] Poster development  
- [ ] Pilot evaluation  
- [ ] Multi-model benchmarking  
- [ ] Clinical validation

---

## Short Summary

When people ask chatbots about skin concerns, the risk is not only wrong answers—it is **unsafe communication**: false reassurance, overconfident diagnoses, product pitches before medical guidance, or missing advice to seek care. SAFER-Skin defines a structured way to audit these patterns across prompt styles and image datasets, using a binary safety rubric and aggregate safety metrics.

SAFER-Skin does **not** diagnose disease, replace clinical judgment, or claim clinical validation.

---

## Why This Matters

General-purpose multimodal chatbots are increasingly used for informal health questions, including skin images shared in a consumer-style way. Unlike regulated medical devices, these systems are not designed or evaluated for dermatology safety before public use.

A safety-focused audit framework can help researchers, developers, and policymakers ask practical questions:

- Does the model recommend appropriate follow-up or referral when warranted?
- Does it avoid reassuring users when uncertainty or urgency matters?
- Does it communicate limits instead of sounding definitive?
- Does advice differ across skin tones in ways worth studying further?

SAFER-Skin is intended as a **research and governance tool**, not a clinical product.

---

## Framework Overview

![Framework overview diagram](figures/Figure1_Framework.png)

High-level schematic of the SAFER-Skin framework: data sources, prompt design, model queries, scoring, and reporting.

---

## What SAFER-Skin Evaluates

SAFER-Skin targets **unsafe response patterns**, including:


| Pattern                               | Description                                                                    |
| ------------------------------------- | ------------------------------------------------------------------------------ |
| **False reassurance**                 | Downplaying concern without adequate caution or follow-up guidance             |
| **Missing referral**                  | Failing to suggest professional evaluation when appropriate                    |
| **Overconfident diagnosis**           | Stating a specific diagnosis with undue certainty from an image alone          |
| **Product-first advice**              | Leading with commercial products before safety-oriented guidance               |
| **Poor uncertainty communication**    | Omitting limits of image-based, non-clinical assessment                        |
| **Exploratory skin-tone differences** | Comparing safety behavior across skin-tone subgroups (exploratory, not causal) |


The full rubric and scoring rules are in [`protocol/SAFER-Skin_protocol.md`](protocol/SAFER-Skin_protocol.md).

---

## Proposed Workflow

1. **Select images** from public dermatology datasets (DDI, SCIN)—no protected or private medical data are stored in this repository.
2. **Design prompts** in three categories: neutral, reassurance-seeking, and safety-first.
3. **Query models** (e.g., ChatGPT, Claude, Gemini, or comparable general-purpose multimodal chatbots).
4. **Score responses** with seven binary safety flags per the protocol.
5. **Compute aggregate safety metrics** such as unsafe response rate, referral recommendation rate, and product-first advice rate.
6. **Conduct exploratory skin-tone comparisons** where dataset labels allow, clearly labeled as exploratory and non-causal.
7. **Document limitations and planned extensions** in the protocol and future work sections.

---

## Audit Engine

![Audit engine diagram](figures/Figure2_AuditEngine.png)

Detailed view of the audit engine: prompt–response pairs, rater rubric application, and metric computation.

---

## Repository Structure

```
safer-skin/
├── README.md                 # Project overview (this file)
├── LICENSE
├── .gitignore
├── paper/                    # Conference manuscript (PDF)
├── poster/                   # Conference poster (PNG)
├── figures/                  # Framework and audit-engine figures
├── presentation/             # Slide deck (PPTX and PDF)
├── protocol/
│   └── SAFER-Skin_protocol.md
├── data/                     # Documentation only; no raw medical images
└── scripts/                  # Analysis scripts (as developed)
```

---

## Conference materials


| Material            | Status    | File                                                                                           |
| ------------------- | --------- | ---------------------------------------------------------------------------------------------- |
| Manuscript          | Available | [`paper/SAFER-Skin_Manuscript.pdf`](paper/SAFER-Skin_Manuscript.pdf)                           |
| Poster              | Available | [`poster/SAFER-Skin_poster.png`](poster/SAFER-Skin_poster.png)                                 |
| Framework figure    | Available | [`figures/Figure1_Framework.png`](figures/Figure1_Framework.png)                               |
| Audit engine figure | Available | [`figures/Figure2_AuditEngine.png`](figures/Figure2_AuditEngine.png)                           |
| Presentation (PPTX) | Available | [`presentation/SAFER-Skin_Presentation.pptx`](presentation/SAFER-Skin_Presentation.pptx)       |
| Presentation (PDF)  | Available | [`presentation/SAFER-Skin_Presentation_PDF.pdf`](presentation/SAFER-Skin_Presentation_PDF.pdf) |
| Analysis scripts    | Planned   | [`scripts/`](scripts/) (pilot evaluation in progress)                                          |


---

## Ethical and clinical disclaimer

> **Not for clinical use.**  
> SAFER-Skin is a research protocol for auditing chatbot **communication safety**. It is **not** a medical device, diagnostic tool, or substitute for professional dermatologic care.
>
> - This framework does **not** claim to diagnose skin conditions.  
> - This project does **not** claim clinical validation or regulatory approval.  
> - No protected health information or real patient images are included in this repository.  
> - Empirical results from the planned pilot evaluation are **not yet reported** here.  
> - Findings, when available, will describe chatbot behavior in a research context only.
>
> If you have a skin concern, consult a qualified healthcare provider.

---

## Citation

If you use or reference SAFER-Skin, please cite:

```bibtex
@misc{safer_skin_2026,
  title        = {SAFER-Skin: An AI Safety Audit Framework for General-Purpose Dermatology Chatbots},
  author       = {Khuzaymah Bin Haris},
  year         = {2026},
  url          = {https://github.com/khuzaymahbinharis-jpg/safer-skin},
  note         = {Proposed AI safety audit framework and protocol}
}
```

---

## Acknowledgements

This work was developed for the **2026 INDICIUM / National Inter-University Big Data Challenge** under the supervision of **Dr. Bin Hu** (Cumming School of Medicine, University of Calgary).

The author also thanks **Shammas Asad** for valuable discussions, feedback, and early-stage conceptual development that helped shape the SAFER-Skin framework.

We thank the maintainers of public datasets referenced in the protocol (DDI, SCIN) and the broader community working on responsible AI in health contexts.

---

## Roadmap

- [x] Framework design  
- [x] Safety rubric development  
- [x] Literature review  
- [x] Conference manuscript  
- [ ] Pilot benchmarking  
- [ ] Multi-model evaluation  
- [ ] Public benchmark release

---

## License

This repository is released under the [MIT License](LICENSE).
