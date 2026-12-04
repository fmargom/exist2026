# GEMF — Multimodal AI for Detecting Sexism in Memes (EXIST 2026)

**1st-place international competition system & CLEF 2026 published paper by [Fernando Martínez Gómez](https://github.com/fmargom) and Sergio Ortiz Montesinos (Team Ordantis).**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.11](https://img.shields.io/badge/python-3.11-blue.svg)](https://www.python.org/)
[![Published paper](https://img.shields.io/badge/paper-CLEF%202026-b31b1b.svg)](https://clef-staging.pages.dev/paper174.pdf)
[![Official results](https://img.shields.io/badge/results-EXIST%202026-0b6e4f.svg)](https://clef-staging.pages.dev/paper152.pdf)
[![Ranked #1](https://img.shields.io/badge/EXIST%202026-Ranked%20%231-gold.svg)](results/RESULTS.md)

> ## 🥇 #1 Ranked System at EXIST 2026 (Task 2)
> Out of more than 100+ international submissions across **English and Spanish**, our system ranked **1st place overall** in three official leaderboard tracks:
> - **Task 2.1 — Sexism Detection (Soft):** **1st of 144**
> - **Task 2.2 — Author Intention Classification (Soft):** **1st of 117**
> - **Task 2.2 — Author Intention Classification (Hard):** **1st of 186**
>
> Full leaderboard results in [`results/RESULTS.md`](results/RESULTS.md) and the [official EXIST 2026 overview](https://clef-staging.pages.dev/paper152.pdf).

---

## 🎯 What This Project Does (In Plain English)

Internet memes are tricky for AI because their meaning rarely comes from text alone—it depends on **visual context, irony, cultural references, and tone**.

**GEMF** (*Gemini-Enriched Multimodal Fusion*) is an AI system built for the **EXIST 2026** international challenge that analyzes bilingual (**English & Spanish**) memes to determine:
1. **Is the meme sexist?** (Task 2.1)
2. **What is the author's intention?** — e.g., direct hostility vs. reporting/judging sexism (Task 2.2)
3. **What type of sexism is present?** — e.g., stereotyping, objectification, or dominance (Task 2.3)

### The Core Idea
Instead of asking a single AI model to guess from raw pixels, we designed a **two-step human-like workflow**:
- **Step 1 — Visual & Cultural Translation:** We use **Google Gemini** offline to "read" each meme like a human analyst—describing the image, explaining any irony or hidden context, and flagging potential sexism cues.
- **Step 2 — Multimodal Fusion & Calibrated Decision:** We combine that rich text explanation with the meme's on-screen text (OCR), **multilingual language models** (XLM-RoBERTa / Longformer), **emotion signals**, and **human brainwave (EEG) data** to make a well-calibrated probability prediction.
- **Learning with Disagreement:** Because people don't always agree on whether a meme is sexist, our models train on the *distribution of human opinions* (6 annotators per meme) rather than forcing a single yes/no label.

---

## 🧠 What This Project Demonstrates (For Recruiters)

This project showcases my experience taking a complex **Applied AI & Research** problem from initial hypothesis to a **#1 ranked, peer-reviewed system**:

- **Multimodal AI & NLP Engineering:** Built end-to-end deep learning pipelines combining vision-language models (**Google Gemini**), multilingual Transformers (**XLM-RoBERTa**, **Longformer**), and tabular/physiological signals (**EEG** + **Ekman emotions**) in **PyTorch**.
- **Smart LLM System Design:** Used Gemini as a *semantic mediator* rather than a black-box classifier—boosting validation AUC from **0.741 to 0.880** while keeping inference reproducible and cost-controlled (~$47 one-off precomputation for 5,037 memes).
- **Probabilistic Modeling & Calibration:** Trained models to output trustworthy probabilities (evaluated with ECE, MCE, and Brier score) and designed custom task-specific heads for hierarchical and multi-label problems.
- **Data-Driven Experimentation & Honest Error Analysis:** Conducted systematic ablations, demographic mixed-effects analysis, and post-hoc failure diagnostics—identifying threshold overfitting vs. model quality in Task 2.3.
- **Scientific Communication & Reproducibility:** Co-authored and published the full methodology at **CLEF 2026** ([published PDF](https://clef-staging.pages.dev/paper174.pdf)), complete with clean code, cached precomputations, and full reproducibility docs.

---

## 🛠️ Tech Stack

| Area | Technologies & Methods |
|---|---|
| **Deep Learning & NLP** | `PyTorch` · `Transformers (XLM-RoBERTa, Multilingual Longformer, ViT)` |
| **Multimodal & Generative AI** | `Google Gemini` (offline semantic enrichment & probability blending) |
| **Machine Learning & Stats** | `Scikit-learn` · `Calibration (ECE/Brier)` · `Set Attention Pooling` · `Soft-Label Learning` |
| **Evaluation & Tooling** | `Python 3.11` · `PyEvALL` · `CUDA / BF16` · `Git` |

---

## 📄 Published Paper

**"Gemini-Enriched Probabilistic Modeling for Multimodal Sexism Characterization in Memes"**  
*Sergio Ortiz Montesinos, Fernando Martínez Gómez — UPV / Ordantis (CLEF 2026 Working Notes)*

> 📄 [Published paper](https://clef-staging.pages.dev/paper174.pdf) ·
> [Repository copy](paper/gemf-clef-2026.pdf) ·
> [Paper-to-code guide](docs/paper-summary.md) ·
> [Technical report (Spanish)](docs/informe_es.md)

---

## 🔄 Architecture (GEMF)

```mermaid
flowchart TD
    IMG["Meme image"] --> GEM["Gemini (OFFLINE) — one call per meme<br/>description · sexism analysis · reasoning<br/>intention / irony cues · zero-shot probs"]
    OCR["OCR text"] --> CC["concat: OCR + enriched text"]
    GEM -->|enriched text| CC
    CC --> ENC["XLM-RoBERTa (max 512)<br/>or mult. Longformer (max 1100)<br/>+ masked mean pooling"]
    ENC --> HT["h_text ∈ ℝ⁷⁶⁸"]
    EEG["EEG { subjects }"] --> SAP["Set Attention Pooling"] --> HE["h_EEG ∈ ℝ²⁵⁶"]
    EK["Ekman emotions"] --> P7["7-dim probs"] --> HM["h_emo ∈ ℝ⁷"]
    GEM -.->|numeric features / probs| GF["Gemini features<br/>(+ optional probability blend)"]
    HT --> FUSE["Concatenation + shared MLP trunk<br/>ℝ¹⁰³¹ / ℝ¹⁰³⁸ / ℝ¹⁰³⁷"]
    HE --> FUSE
    HM --> FUSE
    GF -.-> FUSE
    FUSE --> H21["2.1 Binary head<br/>P(YES) = σ(·)"]
    FUSE --> H22["2.2 Hierarchical head<br/>P(NO) = 1 − pₛ ; DIRECT / JUDG"]
    FUSE --> H23["2.3 Conditional multi-label head<br/>P(cᵢ) = P(sexist) · P(cᵢ | sexist)"]
    classDef gemini fill:#e8ddff,stroke:#7c4dff,color:#000
    classDef head fill:#dff5e1,stroke:#2e9e50,color:#000
    class GEM,GF gemini
    class H21,H22,H23 head
```

See [`docs/architecture.md`](docs/architecture.md) for the full technical breakdown and fusion dimensions.

---

## 📊 Official Results Summary

| Subtask · Setting | Best Run | ALL | ES | EN | Key Metric (ALL) |
|---|---|---|---|---|---|
| **2.1 Binary — Soft** | `Ordantis_1` (Gemini blend) | **1 / 144** | **1 / 142** | **1 / 142** | ICM-Soft 0.7206 |
| **2.2 Intention — Soft** | `Ordantis_1` (raw blend) | **1 / 117** | **1 / 115** | **1 / 115** | ICM-Soft 0.0114 |
| **2.2 Intention — Hard** | `Ordantis_3` (model–Gemini blend) | **1 / 186** | **1 / 184** | **1 / 184** | ICM-Hard 0.3709, F1 0.616 |
| 2.1 Binary — Hard | `Ordantis_2` (Longformer) | 3 / 217 | 2 / 215 | 4 / 215 | ICM-Hard 0.4079, F1-YES 0.801 |
| 2.3 Categories — Soft | `Ordantis_1` (Longformer) | 10 / 118 | 10 / 116 | 14 / 116 | ICM-Soft-Norm 0.2516 |
| 2.3 Categories — Hard | `Ordantis_1` | 132 / 187 | 134 / 185 | 133 / 185 | F1 0.379 |

---

## 📁 Repository Structure

```
exist2026/
├── README.md
├── requirements.txt        # Python dependencies
├── .env.example            # Template for the Gemini API key (copy to .env)
├── paper/                  # Published CLEF 2026 paper
├── results/                # Official EXIST 2026 leaderboards (xlsx) + RESULTS.md summary
├── submissions/            # The 18 final Ordantis run files
├── docs/                   # Architecture, paper-to-code guide, reproducibility, run mappings
└── src/                    # Data loading, models, training, inference, precomputation & analysis
```

> Full file-by-file details and run mappings are available in [`docs/runs.md`](docs/runs.md) and [`docs/reproducibility.md`](docs/reproducibility.md).

---

## ⚙️ Quick Start & Reproduction

```bash
git clone https://github.com/fmargom/exist2026.git
cd exist2026
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

1. **Dataset:** The EXIST 2026 dataset is not redistributable. Request it from the [organizers](http://nlp.uned.es/exist2026/) and place it under `datos/` (auto-detected by `src/config.py`).
2. **Gemini API Key (optional):** Copy `.env.example` to `.env` and set `GEMINI_API_KEY`. If omitted, the pipeline falls back to non-Gemini features.
3. **Run:**
   ```bash
   cd src
   python precompute_emotions.py          # Ekman emotion features
   python precompute_gemini.py            # Offline Gemini enrichment (cached)
   DRY_RUN=1 python run_full.py           # Quick end-to-end smoke test
   python task21_max512_R.py              # Example: Task 2.1 #1 soft run
   ```

---

## 👤 Authors & Contact

- **Fernando Martínez Gómez** — [GitHub](https://github.com/fmargom) · [LinkedIn](https://www.linkedin.com/in/fmargom/) · [Email](mailto:fermago2005@gmail.com)
- **Sergio Ortiz Montesinos**

---

## 📚 Citation & License

```bibtex
@inproceedings{ortiz2026gemf,
  title     = {Gemini-Enriched Probabilistic Modeling for Multimodal Sexism Characterization in Memes},
  author    = {Ortiz Montesinos, Sergio and Mart{\'i}nez G{\'o}mez, Fernando},
  booktitle = {Working Notes of CLEF 2026 -- Conference and Labs of the Evaluation Forum},
  year      = {2026},
  url       = {https://clef-staging.pages.dev/paper174.pdf}
}
```

**License:** Code: [MIT](LICENSE) · Dataset: EXIST 2026 organizers' terms · Paper: CC BY 4.0.

*Responsible-AI Note: This project studies the detection of sexism in memes. Model outputs are auxiliary research signals, not ground truth. Generative-AI assistants were used for grammar, translation, and debugging under author supervision.*
