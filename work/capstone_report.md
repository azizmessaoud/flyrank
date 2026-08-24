# Ranking Webpages for Human Review

- **Author:** Aziz Messaoud
- **Lane:** Content Performance Prediction
- **Paper:** ML-11 research paper, built from the ML-10 Content Action Playbook
- **Repository:** [azizmessaoud/flyrank](https://github.com/azizmessaoud/flyrank)
- **Decision date:** March 31, 2026
- **Outcome window:** April 1–7, 2026

## Abstract

This project asks whether webpage content can be ranked more usefully for editorial review using signals available at the end of a single decision day. The analysis uses the pseudonymized FlyRank internship warehouse, with March 31, 2026 observations as features and the following seven days of Google Search Console clicks as the outcome. I compare a transparent stale-plus-visible baseline with a Random Forest regressor and evaluate both on a grouped holdout in which entire clients are kept out of training. On 1,583 held-out rows from 8 unseen clients, the Random Forest achieved an observed R² of 0.50, MAE of 2.51 clicks, and Precision@50 of 0.94 versus 0.76 for the baseline in the completed model-comparison run. The result is directional decision-support evidence for prioritizing human review, not a causal estimate of refresh impact, a promise of traffic growth, or an autonomous content system.

## 1. Introduction / Problem statement

An editorial team can have more anonymized content records to investigate than it can review at once. The practical decision is therefore **which pages should a human review first**, not whether a page is universally good or bad. The output is a ranked queue with reason codes and action labels; the cost of a wrong call is wasted editorial time or a missed investigation.

The research question is: **Can same-day performance and content metadata rank pages for a more useful next-seven-day review queue than a transparent age-plus-visibility rule?** The model is a prioritization signal. It does not attempt to reverse-engineer Google or claim that editing a page causes traffic growth.

## 2. Data

The analysis uses release `v20260703` of the gated [FlyRank ML Internship warehouse](https://huggingface.co/datasets/FlyRank/internship-warehouse), a pseudonymized warehouse-shaped dataset of approximately 81.8 million rows. The primary daily fact table contains 78,835,655 rows at the client-content-day grain; supporting tables describe content metadata and query-level records.

The feature boundary is the completed **March 31, 2026** observation. The label is the sum of Google Search Console clicks for the same client-content pair from **April 1–7, 2026**, retained only when all seven future dates have GSC data available. These counts refer to different stages: the 13,385-row frame supports model comparison, its 1,583-row grouped holdout supports validation, and the 2,051-row complete-label frame generates the final action queue for 15 clients. June 2026 remains sealed for later validation.

The final model uses same-day `gsc_impressions`, `gsc_clicks`, `gsc_avg_position`, `ga4_pageviews`, `ga4_sessions`, `search_volume`, and `content_age_days`. Rows with unavailable GSC or GA4 measurements, missing content update dates, missing search volume, or incomplete seven-day labels are excluded rather than treated as measured zeros. Pseudonymous IDs and dates are used for joins, grouping, and temporal checks only. Client names, domains, URLs, titles, raw queries, and private identifiers are excluded from this public artifact.

## 3. Methodology

The target is `gsc_clicks_next_7d`: observed GSC clicks over April 1–7 for a client-content pair. Features are information available at the end of March 31. This is an observational count prediction used for ranking, not a treatment-effect estimate. Availability flags distinguish missing measurements from zero activity, and client grouping tests transfer to unseen clients.

The transparent baseline combines capped content age and same-day search visibility:

```text
staleness_score  = clipped content_age_days / 365
visibility_score = clipped GSC impressions / 99th-percentile cap
priority_score   = 100 × (0.60 × staleness_score + 0.40 × visibility_score)
```

It is fixed before the label is used and evaluated on the same held-out rows. For count-scale R², MAE, and RMSE, the baseline score is calibrated with a one-variable linear regression fit on training rows only; ranking metrics use the raw baseline score.

The paper’s held-out comparison uses the Week-5 model configuration: a Random Forest with 150 trees, maximum depth 14, minimum leaf size 3, `random_state=42`, and training-median imputation. The ML-10 action playbook separately uses its fixed 100-tree, depth-10 configuration for in-sample ranking only; that queue configuration is not a new validation score. `GroupShuffleSplit` keeps entire clients in either train or test: 11,802 training rows across 21 clients and 1,583 test rows across 8 unseen clients, with zero client overlap.

Leakage checks confirm that April appears only in label construction, every feature row is March 31, no label-derived/future/trend/product-flag/AI field enters the model matrix, and no identifier is used as a predictor. A deliberately leaked label feature produced an inflated score and was removed before the honest run.

## 4. Results

Both methods were evaluated on the same grouped-client holdout:

| Method | R² | MAE | RMSE | Spearman rank |
|---|---:|---:|---:|---:|
| Random Forest | 0.4977 | 2.5072 | 4.0569 | 0.7142 |
| Week-4 baseline | 0.2621 | 2.5129 | 4.9168 | 0.6711 |

At the top of the queue, Precision@50 was **0.94** for the Random Forest versus **0.76** for the baseline, using the training 75th-percentile threshold of 8 clicks. The held-out count outcome mean was 3.42 clicks; this is the base-rate context for the thresholded result. Precision@50 measures concentration of higher observed outcomes near the top, not the percentage of pages that will grow after editing.

![Action mix](figures/action_distribution.png)

*The eligible playbook is intentionally conservative: most rows are monitored, while 16 are marked Optimize for human review.*

![Priority score distribution](figures/priority_score_distribution.png)

*Priority scores are concentrated at the low end, with a smaller high-priority tail for triage.*

The model-comparison run reports R² 0.4977 and MAE 2.5072. The separate validation-audit receipt reports R² 0.5199 and MAE 2.4661; these are retained separately because they come from different notebook configurations or reruns, and neither is silently substituted for the other. Permutation importance placed same-day GSC impressions and GSC clicks highest; content age was close to neutral in this run. The largest errors show that a one-day snapshot misses later demand spikes and other unobserved changes.

## 5. Limitations & honest framing

This is observational analysis, not a randomized test of whether refreshing content causes more traffic. A grouped client split is more realistic for unseen-client transfer than a random row split, but one decision date and one outcome week do not establish production performance. The model estimates clicks, not revenue, and predicted clicks are not guaranteed outcomes.

The public claim is deliberately narrow: on 1,583 held-out rows from 8 unseen clients, the Random Forest showed an observed R² of approximately 0.50 and MAE of 2.51 for the April 1–7 GSC-click outcome using March 31 signals, compared with the transparent baseline on the same holdout. This is directional, decision-support evidence that should be validated across additional time periods before broader use.

## 6. Ranked recommendations

The resulting action playbook contains 2,051 eligible rows: 2,035 `MONITOR` and 16 `OPTIMIZE`; 50 top-ranked rows are marked for human review. No rows are automatically published or changed.

1. **Review the top-ranked queue first.** The model concentrated higher observed outcomes near the top in the completed holdout.
2. **Inspect visible, aging content.** Treat the combination as a reason to investigate, not proof of a refresh win.
3. **Investigate sparse or low-visibility items cautiously.** Missingness and low impressions can make a score less reliable.
4. **Read the reason code and confidence note.** The queue should remain understandable to the person making the editorial decision.
5. **Monitor before expanding use.** Track holdout MAE, R², source availability, drift, and human rejection of recommendations.

No `REFRESH_REVIEW` rows were produced because no stale records survived the final complete-label eligibility filters. The CPC-based click-value proxy is context, not revenue. The labels are workflow suggestions and do not replace editorial, legal, accessibility, or brand review.

## 7. Artifacts

This paper embeds the action-playbook distribution, priority-score distribution, model-versus-baseline metrics table, and supporting aggregate results. The notebooks and metrics receipt are available in the repository. Row-level queue outputs are regenerated locally and are not published.

## 8. Reproducibility

The complete work is in the public [repository](https://github.com/azizmessaoud/flyrank). The analysis sequence is [ML-02 question](notebooks/w01_research_question.ipynb), [ML-03 framing](notebooks/w02_ml_task_framing.ipynb), [ML-04 data contract](notebooks/w03_data_contract.ipynb), [ML-05 leakage check](notebooks/w03_feature_leakage_check.ipynb), [ML-06 signal audit](notebooks/w04_signal_audit.ipynb), [ML-07 baseline](notebooks/w04_baseline_score.ipynb), [ML-08 model](notebooks/w05_model.ipynb), [ML-09 validation](notebooks/w06_validation_audit.ipynb), and [ML-10 playbook](notebooks/w07_action_playbook.ipynb). The paper companion is [capstone.ipynb](notebooks/capstone.ipynb).

Aggregate artifacts are [action mix](figures/action_distribution.png), [priority-score distribution](figures/priority_score_distribution.png), and the [metrics receipt](outputs/action_playbook_metrics.json). Row-level queue output is regenerated locally and ignored by Git. The warehouse notebooks require approved gated access and an `HF_TOKEN` supplied through the environment or notebook secret; no token is stored here. Randomized model steps use seed 42. The reference sample pipeline can be rerun with `pip install -r requirements.txt` followed by `python scripts/run_all.py`.

## 9. Acknowledgments & data credit

Built on the [FlyRank ML Internship dataset](https://flyrank.ai). I acknowledge FlyRank for providing a pseudonymized warehouse release for anonymized research and education use. Raw data is not redistributed, and this paper contains no client-identifying information.
