# GEMF paper: contributions, evidence and code map

This guide turns the published paper into a navigable technical record. It separates official test
results from validation analysis and points each reproducibility claim to the corresponding code or
artifact in this repository.

## Publication

**Gemini-Enriched Probabilistic Modeling for Multimodal Sexism Characterization in Memes**

Sergio Ortiz Montesinos and Fernando Martínez Gómez

Working Notes of CLEF 2026, EXIST Lab, Task 2

- [Published paper](https://clef-staging.pages.dev/paper174.pdf)
- [Official EXIST 2026 overview](https://clef-staging.pages.dev/paper152.pdf)
- [Repository PDF](../paper/gemf-clef-2026.pdf)
- [Citation metadata](../CITATION.cff)

## What GEMF contributes

1. **Gemini as a semantic mediator.** Gemini is called offline once per meme and converts the
   relationship between image, OCR, irony and cultural context into structured text and
   task-specific probabilities. It supports the supervised model; it does not act as the final
   black-box classifier.
2. **Learning with disagreement.** Training targets retain the empirical distribution of six human
   annotations instead of collapsing them to a majority label. This aligns training with the soft
   evaluation setting and keeps uncertainty visible.
3. **Controlled multimodal fusion.** XLM-RoBERTa or multilingual Longformer encodes OCR plus Gemini
   text. The representation is fused with set-pooled EEG and Ekman emotion features.
4. **Heads that follow task semantics.** GEMF uses a binary head for Task 2.1, a hierarchical
   sexism/intention head for Task 2.2 and a conditional multi-label head for Task 2.3.
5. **Calibration-aware evaluation.** The work distinguishes probability quality from thresholded
   decisions and reports calibration, ablations and failure analysis in addition to leaderboard
   positions.

## Official results

The following are official all-instances PyEvALL results, not validation estimates:

| Subtask and setting | Best run | Official position | Main reported metric |
|---|---|---:|---:|
| Task 2.1 binary, soft | `Ordantis_1` | **#1 / 144** | ICM-Soft 0.7206 |
| Task 2.2 intention, soft | `Ordantis_1` | **#1 / 117** | ICM-Soft 0.0114 |
| Task 2.2 intention, hard | `Ordantis_3` | **#1 / 186** | ICM-Hard 0.3709; F1 0.6158 |
| Task 2.1 binary, hard | `Ordantis_2` | #3 / 217 | ICM-Hard 0.4079; F1-YES 0.8006 |
| Task 2.3 categories, soft | `Ordantis_1` | #10 / 118 | ICM-Soft-Norm 0.2516 |
| Task 2.3 categories, hard | `Ordantis_1` | #132 / 187 | F1 0.3790 |

See [`results/RESULTS.md`](../results/RESULTS.md) for every submitted run and language split,
[`results/`](../results/) for the official spreadsheets and [`submissions/`](../submissions/) for
the 18 submitted output files.

## Validation evidence behind the design

These values explain model selection and must not be presented as official test scores:

- Replacing the raw ViT branch with Gemini-enriched semantic text raised Task 2.1 validation AUC
  from **0.741 to 0.880**.
- The final Task 2.1 model-Gemini blend reached validation AUC **0.889**.
- Removing EEG and Ekman from the full GEMF model reduced the selected validation metric by roughly
  2–3 points across Tasks 2.1, 2.2 and 2.3.
- Per-class Platt scaling reduced validation ECE in Tasks 2.2 and 2.3, but the paper explicitly
  treats these same-split calibration gains as optimistic upper bounds.

The analysis artifacts behind calibration, ablation and error analysis are under
[`src/analysis/results/`](../src/analysis/results/).

## Main engineering decisions

| Decision | Evidence and rationale |
|---|---|
| Soft targets instead of majority voting | Preserves annotator disagreement and matches soft evaluation. |
| Gemini text instead of raw ViT as the main visual signal | The semantic-text view delivered the largest validation gain. |
| Masked mean pooling | More stable than first-token pooling during warm-up and fine-tuning. |
| Longformer only for long enriched inputs | Reduces truncation; it was not universally better than XLM-R. |
| Keep EEG; remove eye-tracking and heart rate | EEG added a small complementary signal; the other branches did not justify their complexity. |
| Hierarchical Task 2.2 head | Treats NO as absence of sexism before separating DIRECT and JUDGEMENTAL intention. |
| Conditional Task 2.3 head | Suppresses category probabilities when a meme is likely non-sexist. |
| Diverse submitted variants | Hard and soft metrics reward different behaviour, so one configuration was not best everywhere. |

## What failed and why it matters

Task 2.3 hard is the main negative result. The same underlying probabilities ranked **10/118** in
soft evaluation but **132/187** after binarization. The paper attributes the gap to two connected
problems:

- per-category thresholds and minority sampling overfit the 598-meme validation split;
- independent sigmoid heads do not represent label dependencies, especially the hub role of
  `STEREOTYPING-DOMINANCE`.

This is documented as a post-processing and structured multi-label limitation rather than hidden
behind the stronger Task 2.1 and Task 2.2 results.

## Limitations and responsible use

- GEMF depends on one external multimodal interpreter, so systematic Gemini biases or blind spots
  may propagate into the enriched representation.
- Gemini can be locally overconfident. Its reasoning and descriptions are auxiliary model inputs,
  not verified explanations or ground truth.
- The architecture has only been evaluated on EXIST 2026 in English and Spanish.
- Annotator disagreement is represented through aggregated soft labels; predictions are not
  conditioned on annotator groups.
- Reproducing the complete pipeline requires access to a compatible multimodal model for the
  offline enrichment stage.
- The work analyses harmful and sexist content. Outputs should not be used as autonomous moderation
  decisions without human review and external validation.

## Future work proposed in the paper

- model category relations through classifier chains, graph-based label dependencies or structured
  multi-label layers;
- distil Gemini's privileged training information into a local student that does not need an
  external LLM at inference;
- compare multiple visual-language interpreters instead of relying on one model;
- evaluate few-shot prompting and more structured evidence extraction;
- train with losses better aligned to ICM-Soft and make threshold selection cross-validated;
- model disagreement through annotator-group-conditioned distributions;
- test cross-dataset and cross-language generalization.

## Paper-to-repository map

| Paper content | Repository evidence |
|---|---|
| Task definition and soft targets | [`src/data.py`](../src/data.py), [`src/dataset.py`](../src/dataset.py) |
| Gemini offline enrichment | [`src/precompute_gemini.py`](../src/precompute_gemini.py), [`docs/gemini_prompt.md`](gemini_prompt.md) |
| EEG, Ekman and modality handling | [`src/precompute_emotions.py`](../src/precompute_emotions.py), [`src/models.py`](../src/models.py) |
| GEMF fusion and task heads | [`src/models.py`](../src/models.py), [`docs/architecture.md`](architecture.md) |
| Training protocol | [`src/train.py`](../src/train.py), [`src/run_full.py`](../src/run_full.py) |
| Submitted model variants | [`docs/runs.md`](runs.md), [`src/task21_*.py`](../src), [`src/task22_*.py`](../src), [`src/task23_*.py`](../src) |
| Official leaderboards | [`results/RESULTS.md`](../results/RESULTS.md), [`results/`](../results/) |
| Submitted predictions | [`submissions/`](../submissions/) |
| Calibration, ablation and Task 2.3 error analysis | [`src/analysis/results/`](../src/analysis/results/) |
| Full reproduction procedure | [`docs/reproducibility.md`](reproducibility.md) |

## Measured computational cost

The paper reports a one-off Gemini precomputation over **5,037 memes** taking approximately
**73.7 minutes** and about **$47 in API usage**, covered by welcome credit. It reports a single
NVIDIA RTX 4500 Ada (25.3 GB) for experiments and deliberately does not estimate unmeasured total
GPU-hours, FLOPs or energy.

Those figures describe the published experiment; they are not a promise of current provider pricing
or runtime.
