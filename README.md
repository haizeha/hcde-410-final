# hcde-410-final

Final project for HCDE 410 (University of Washington, 2026). This project analyzes Google Play reviews of Tinder, Bumble, and Hinge to explore how each app's design choices relate to the complaints users raise.

**The full report is [`final_report.ipynb`](final_report.ipynb).** Earlier milestones (proposal A4 and study plan A5) are in [`proposal.ipynb`](proposal.ipynb).

## Key findings
- Tinder reviews complain about account bans three to four times as often as Bumble or Hinge reviews (12.1% vs. 2.8% and 4.0%).
- Safety complaints are rare on all three apps (about 2%); Bumble's women-message-first design shows no safety advantage in reviews.
- Tinder's fake-profile complaints did not drop in the six months after Photo Verification launched in 2020.

## How to reproduce
1. Open `final_report.ipynb` in Jupyter (Python 3).
2. Run **Kernel → Restart Kernel and Run All Cells**. The first code cell installs `kagglehub`, `langdetect`, and `openpyxl`. `pandas`, `numpy`, `matplotlib`, `scipy`, and `scikit-learn` are also required.
3. The raw data downloads automatically from Kaggle with `kagglehub`. All sampling steps use fixed random seeds.

Language detection takes a few minutes. If `sample_reviews.csv` is present, the notebook loads it instead of rebuilding the sample, so review IDs match the labeled file.

## Files
| File | Description |
|---|---|
| `final_report.ipynb` | Final report: code, analysis, and write-up |
| `proposal.ipynb` | A4 proposal and A5 study plan |
| `sample_reviews.csv` | 12,000-review sample (reviewer names removed) |
| `hcde410_labeled.xlsx` | 300 labeled reviews with dev/test split |
| `rq1_complaints_by_app.png` | Main figure |
| `LICENSE` | MIT License for the code in this repository |

## Data and license
Data: [Dating Apps Reviews 2017–2022 (all Regions)](https://www.kaggle.com/datasets/sidharthkriplani/datingappreviews) on Kaggle, released under **CC0: Public Domain**. The reviews were originally posted publicly on the Google Play Store. Reviewer names are removed before any analysis and are not included in any file in this repository.

The MIT License in this repository covers my code and writing, not the original review data.

## AI use
I used Claude for checking grammar, writing code, and troubleshooting. Details are in the AI use statement at the end of the report.
