# Ranking webpages for human review

**A machine learning model that decides which webpages an editor should check first. It reached 0.94 Precision@50, against 0.76 for a simple rule, on clients it had never seen.**

[Read the paper](https://azizmessaoud.github.io/flyrank/paper/) · [Model notebook](work/notebooks/w05_model.ipynb) · [Validation notebook](work/notebooks/w06_validation_audit.ipynb) · [Full report](work/capstone_report.md)

Capstone of my Machine Learning Engineering internship at FlyRank AI (summer 2026), by [Aziz Messaoud](https://github.com/azizmessaoud).

## The problem

A content team has thousands of pages and time to review a few dozen. This project uses one day of search and analytics signals to rank pages by the Google clicks they are likely to get over the next seven days, so that people look at the most useful pages first. The model orders the queue. People make the decisions.

## Results

Both methods were tested on the same 1,583 pages from 8 clients that were kept out of training.

| Method | Precision@50 | Spearman | R² | MAE (clicks) |
|---|---:|---:|---:|---:|
| **Random Forest** | **0.94** | **0.714** | **0.498** | **2.51** |
| Rule: page age + visibility | 0.76 | 0.671 | 0.262 | 2.51 |

Precision@50 is the share of the top 50 pages that went on to get at least 8 clicks, the 75th percentile of the training data. The gain is in the ranking: the average click error is almost the same for both methods.

## How it works

```mermaid
flowchart LR
    A["Search and analytics data<br/>78.8M daily rows"] --> B["7 features<br/>31 March 2026"]
    B --> C["Random Forest<br/>150 trees"]
    C --> D["Ranked queue<br/>with reason codes"]
    D --> E["Human review"]
```

- **Data:** pseudonymised FlyRank warehouse, queried with DuckDB. After filtering, 13,385 pages from 29 clients.
- **Features:** impressions, clicks, average position, page views, sessions, search volume and content age.
- **Target:** Google Search clicks from 1 to 7 April 2026.

## Checks behind the result

- **Whole clients held out.** The model trains on 21 clients and is tested on 8 others, with no overlap.
- **No future data in the features.** Every feature is from 31 March, and April appears only in the target.
- **A deliberate leak test.** Adding the answer as a feature pushed R² from 0.57 to 0.996. That feature was then removed.
- **Baseline fixed first.** The rule was set before looking at the target.

## Limits

- The result covers one decision date and one following week, so it needs testing on other periods.
- The study is observational. It does not show that editing a page increases its traffic.
- One day of data misses later spikes in demand, which caused the largest errors.

## Run it

The sample pipeline runs on the anonymised data in this repository, with no account needed:

```bash
git clone https://github.com/azizmessaoud/flyrank.git
cd flyrank
pip install -r requirements.txt
python scripts/run_all.py
```

This runs FlyRank's starter exercise, which has a different target and different scores from the capstone. The capstone notebooks are saved with their outputs, so you can read them on GitHub. Running them again needs access to the [gated dataset](https://huggingface.co/datasets/FlyRank/internship-warehouse).

## Where to look

| Path | Content |
|---|---|
| [`work/notebooks/`](work/notebooks) | My analysis, from research question to action playbook |
| [`work/capstone_report.md`](work/capstone_report.md) | Written report |
| [`docs/paper/`](docs/paper) | Source of the published paper |
| [`scripts/`](scripts) | FlyRank's reference pipeline for the sample data |
| [`docs/internship-starter-guide.md`](docs/internship-starter-guide.md) | FlyRank's original starter guide |

**Tools:** Python, scikit-learn, DuckDB, SQL, Pandas, Jupyter.

## Credits

Built on FlyRank's internship starter repository and [dataset](https://huggingface.co/datasets/FlyRank/internship-warehouse). Code is under the [MIT License](LICENSE). Data is covered by [DATA_USE.md](DATA_USE.md).
