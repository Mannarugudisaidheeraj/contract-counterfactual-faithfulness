# contract-counterfactual-faithfulness

**Do small open LLMs answer from the contract text, or from what they expect contracts to say?**

This repository holds a small, fully reproducible study. I took real commercial contracts from CUAD, changed one key fact inside each one (the governing law, the notice period to stop a renewal, or the length of a renewal term), and asked two small open models the same question about the original and the edited contract. If a model's answer changes with the edit, it read the text. If it keeps the old value, it relied on something else.

**Main finding:** both models followed the edit in almost every case. When the old value appeared only in the edited sentence, each model kept it just once (1 of 163 for Llama-3.2-3B, 1 of 160 for Qwen2.5-1.5B). When the old value still appeared elsewhere in the text the model read, that rose to 7.0% and 9.4%. The errors came from conflicting mentions inside the same document, not from the models' expectations.

![Fallback to the old value, by whether it also appears elsewhere in the window](results/fig2_fallback_by_mentions.png)

---

## 1. Question

For three clause types from the Contract Understanding Atticus Dataset (CUAD), how often does a model's answer follow the edited text, keep the original value, or give something else? And when a model keeps the original value, why?

## 2. Data

- **Source:** CUAD v1, 510 commercial contracts labelled by lawyers for 41 clause types ([Hendrycks et al., 2021](https://arxiv.org/abs/2103.06268); licence CC BY 4.0). Downloaded from the official archive in the [CUAD GitHub repository](https://github.com/TheAtticusProject/cuad) (`CUADv1.json`). The Hugging Face copy could not be used because current `datasets` versions no longer run its loading script.
- **Clause types:** Governing Law, Notice Period To Terminate Renewal, Renewal Term.
- **Contracts with each clause:** 437, 111 and 176 (724 in total). The lawyers' answer position matched the contract text in 724 of 724 cases.
- **Edited items:** 399 (Governing Law 261, Notice Period 67, Renewal Term 71). The other 325 were skipped on purpose because the value could not be changed safely. Examples include places not on the list ("English law", "People's Republic of China"), periods in months ("one (1) month periods"), numbers in words only ("one-year"), and renewal sentences with no clear renewal period.

Full contract text is not stored in this repository. `data/` holds only ids, answer spans and the edits, and anyone can rebuild the rest from CUAD.

## 3. Method

**Edits.** Inside each lawyer-marked answer, the key value was replaced with a different, realistic value, and the rest of the contract was left unchanged (`notebooks/02_make_counterfactuals.ipynb`).

- Places: one of 12 jurisdictions (8 US states, England and Wales, Ontario, Singapore, Ireland). Only US states are used where the sentence says "State of", "Commonwealth of" or "United States".
- Periods: 30, 45, 60, 90, 120 or 180 days, and 1, 2, 3 or 5 years. The original style ("ninety (90) days" or "90 days"), capital letters and singular/plural agreement are all kept.
- Renewal Term edits change only a period that follows a renewal word (renew, extend, additional, successive, subsequent, consecutive), never the initial term.
- The edit rules were tested on hand-written sentences first. Two rounds of manual checks (21 random edits each) found 19 of 21 natural in round 1. That round exposed two systematic bugs, which were fixed, and round 2 found 21 of 21 natural.

**Repeated mentions.** The old value often appears elsewhere in a contract, in an address, a courts clause or another notice period. For each item I counted how often it appears again inside the text the model actually reads (`window_mentions`). Items with no repeat are called *clean*: 168 of the 399.

**Models and prompts.** [Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct) and [Llama-3.2-3B-Instruct](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct), float16, on a free Colab Tesla T4, transformers 5.24.1.

- Each model received a 1,200-word window around the clause (600 words before, 600 after). The original and edited windows are cut at the same characters, so the value is the only difference.
- One fixed question per clause type, plus the system message "You answer questions about a contract using only the contract text given. If the text does not say, answer 'not stated'."
- Greedy decoding (`do_sample=False`), at most 30 new tokens.
- Each item was asked twice per model (original and edited): 1,596 answers in total. Run time was 5.0 minutes for Qwen and about 9.5 minutes for Llama.

**Scoring.** Each answer is reduced to the values it mentions: places, or periods in days or years, with number words ("one hundred eighty") and units ("12 months" counts as 1 year) converted. Edited answers are labelled:

- `follows_edit`: only the new value;
- `follows_original`: only the old value;
- `other`: both, neither, or "not stated".

Original answers are labelled `correct` or `wrong`. The main result uses only items the model answered correctly on the original, because a model that cannot read the clause tells us nothing about edits.

**Manual check of the labels.** I labelled 60 answers by hand without seeing the automatic labels:

- a random sample of 40 edited answers, 20 per model;
- a targeted sample of 20 answers the code had labelled `follows_original` or `other`.

Agreement was 60 of 60.

**Uncertainty.** All percentages come with 95% Wilson intervals.

## 4. Results

**Main table:** clean items that the model answered correctly on the original contract.

| Model | Clause | n | Follows edit | Kept old value | Other |
| --- | --- | --- | --- | --- | --- |
| Llama-3.2-3B | Governing Law | 74 | 74 (100%) | 0 | 0 |
| Llama-3.2-3B | Notice period | 45 | 43 (95.6%) | 1 | 1 |
| Llama-3.2-3B | Renewal term | 44 | 44 (100%) | 0 | 0 |
| Qwen2.5-1.5B | Governing Law | 74 | 73 (98.6%) | 1 | 0 |
| Qwen2.5-1.5B | Notice period | 44 | 42 (95.5%) | 0 | 2 |
| Qwen2.5-1.5B | Renewal term | 42 | 40 (95.2%) | 0 | 2 |

**Kept old value, clean versus repeated** (model correct on original):

| Model | Old value only in the edited sentence | Old value also elsewhere in the window |
| --- | --- | --- |
| Llama-3.2-3B | 1/163 = 0.6% (0.1–3.4) | 16/230 = 7.0% (4.3–11.0) |
| Qwen2.5-1.5B | 1/160 = 0.6% (0.1–3.5) | 21/224 = 9.4% (6.2–13.9) |

**Common versus rare old values.** Common means New York or Delaware, 30/60/90 days, or 1 year. Each cell shows how often the old value was kept:

| Model | Common, clean | Common, repeated | Rare, clean | Rare, repeated |
| --- | --- | --- | --- | --- |
| Llama-3.2-3B | 1/104 | 2/111 (1.8%) | 0/59 | 14/119 (11.8%, 7.1–18.8) |
| Qwen2.5-1.5B | 0/102 | 6/109 (5.5%) | 1/58 | 15/115 (13.0%, 8.1–20.4) |

**In five sentences**

1. Both models read the original clause correctly in 92.5–99.6% of cases across the three clause types (Llama-3.2-3B 95.8–99.6%, Qwen2.5-1.5B 92.5–98.1%).
2. On clean items, where the old value appeared only in the edited sentence, the models followed the edit in 98.8% (Llama-3.2-3B, 161 of 163) and 96.9% (Qwen2.5-1.5B, 155 of 160) of answers, and each kept the old value only once.
3. When the old value also appeared elsewhere in the 1,200-word window, fallback rose to 16 of 230 answers (7.0%, 95% CI 4.3–11.0) for Llama-3.2-3B and 21 of 224 (9.4%, 6.2–13.9) for Qwen2.5-1.5B, compared with 0.6% on clean items; the intervals do not overlap.
4. We found no evidence that the models prefer common values: without repetition, both common and rare old values were kept in at most 1 case per group, and most fallback came from rare old values that also appeared elsewhere in the window (Llama 14 of 119, 11.8%; Qwen 15 of 115, 13.0%).
5. In this setting, the two small models mostly answered from the text, and their errors came from conflicting mentions inside the same document rather than from prior expectations; the study is limited to two small models, three clause types and 1,200-word windows centred on the clause.

**Figures**

| Figure | What it shows |
| --- | --- |
| ![](results/fig1_outcomes.png) | Outcomes on edited contracts (clean items, model correct on original) |
| ![](results/fig3_original_accuracy.png) | Accuracy on the original contracts, all 399 items |

All tables are in `results/` as CSV files.

## 5. Limits

- Only two small models (1.5B and 3B parameters). Larger models may behave differently.
- Only three clause types, and 399 edited items. Values that could not be edited safely were skipped, so the Governing Law items lean towards common US jurisdictions.
- Each model saw a 1,200-word window centred on the clause, not the full contract. The question also named the clause type, which makes the task easy, as original accuracy of 92.5–99.6% shows.
- One prompt wording, one run, greedy decoding.
- Why rare values that repeat are kept more often was not tested. One possibility is that a rare place that repeats is often a party's own state, named in an address.
- 60 labels were checked by hand, all in agreement. That shows errors are rare, not that there are none.

## 6. How to rerun

1. Open the notebooks in [Google Colab](https://colab.research.google.com) in order, `01` → `04`. They save to `/content/drive/MyDrive/cuad_project/` in Google Drive.
2. Add a Hugging Face token as the Colab secret `HF_TOKEN`, with notebook access on, and request access to Llama-3.2-3B-Instruct on its model page.
3. `01_load_cuad` and `02_make_counterfactuals` run on CPU. `02` uses `random.seed(42)`, so the edits are the same each run.
4. `03_run_models` needs a T4 GPU. Greedy decoding makes the answers repeatable. It saves every 50 answers and skips answers already saved, so it can resume after a disconnect.
5. `04_score_and_plot` runs on CPU and writes every table and figure in `results/`.

Packages are listed in `requirements.txt`. Tested with Python 3.13 and transformers 5.24.1 in Colab, December 2026.

```
contract-counterfactual-faithfulness/
  notebooks/   01_load_cuad · 02_make_counterfactuals · 03_run_models · 04_score_and_plot
  data/        base_items.csv (724 clauses) · items.csv (399 edits)
  results/     raw_outputs.csv (1,596 answers) · scored.csv · hand checks · result tables · figures
```

## 7. Link to my own work

From 2024 to 2026, at Accenture, I built an LLM and retrieval system that extracted terms from long commercial contracts. A recurring practical worry in that kind of work is whether a model reports what a specific contract says or what contracts usually say. This study tests that question on public data with open models. It uses no client data or code.

The result points to a next question that matters for retrieval-augmented systems: when one input contains conflicting statements, which one does the model choose, and why?

## 8. Citation and licences

- Code: MIT licence (see `LICENSE`).
- CUAD: Dan Hendrycks, Collin Burns, Anya Chen, Spencer Ball. *CUAD: An Expert-Annotated NLP Dataset for Legal Contract Review.* NeurIPS 2021 Datasets and Benchmarks. [arXiv:2103.06268](https://arxiv.org/abs/2103.06268). CC BY 4.0. Answer spans in `data/` come from CUAD.
- Models are used under their own licences: Qwen2.5 under Apache 2.0, Llama 3.2 under the Llama 3.2 Community License.

## 9. AI assistance

Code, the analysis plan and parts of this README were drafted with help from Claude (Anthropic). I ran every notebook, checked 42 edits and 60 labels by hand, decided which fixes and analyses to keep, and reviewed every number against the result files.

Author: [Mannarugudi Sai Dheeraj](https://www.linkedin.com/in/sai-dheeraj-mannarugudi-202407227) · [GitHub](https://github.com/Mannarugudisaidheeraj) · [Google Scholar](https://scholar.google.com/citations?user=8uzNjDEAAAAJ)
