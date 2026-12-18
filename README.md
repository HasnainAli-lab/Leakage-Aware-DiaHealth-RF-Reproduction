# CS877 Deliverable 3: DiaHealth reproduction and evaluation (Muhammad Hasnain Ali, 624370)

Release tag: `d3-final`

## Data
DiaHealth, Mendeley Data, DOI 10.17632/7m7555vgrn.1. Place `Diabetes_Final_Data_V2.csv` in the working folder. The data are not redistributed here.

## Environment
Google Colab CPU, Python 3, scikit-learn 1.6.1, imbalanced-learn, lime, matplotlib, pandas. Run `pip install lime imbalanced-learn` first.

## How to regenerate each table and figure
Run `UPdated_Project.ipynb` from top to bottom. Each cell is named in the notebook header. Outputs are saved to `results/` (CSV) and `figures/` (PNG).

| Report item | Content | Notebook cell (header) | Output file |
|---|---|---|---|
| Table 1 | Steps in authors' code not in the paper | Documentation (Step 2b markdown) | none |
| Table 2 | Reproduction of paper Tables 2, 3, 5 (9 features, seed 42) | Step 2b (authors' pipeline) | printed |
| Table 3 (9-feature rows) | RF, 15 seeds, both orders | Step 7, section A | `results/A_15seeds_all_models.csv` |
| Table 3 (14-feature rows) | Initial attempt, 15 seeds | Step 5, section B (initial attempt) | printed |
| Table 4 | Five models, 15 seeds, both orders | Step 7, section A | `results/A_15seeds_all_models.csv` |
| Table 5 | Cost (time, latency, memory, size) | Step 7, section F | `results/F_cost_9feat.csv` |
| Table 6 | Hyperparameter sensitivity | Step 7, section B | `results/B_sensitivity_9feat.csv` |
| Table 7 | Ablation | Step 7, section C | `results/C_ablation_9feat.csv` |
| Table 8 | Confusion counts | Step 7, section E | `results/E_confusion_9feat.csv` |
| Figure 1 | Confusion matrices | Step 7, section E | `figures/E2_confusion_9feat.png` |
| Table 9 | Class-balance sweep (5 seeds) | Final experiments (Step 5b) | printed |
| 5x2 CV (text, 4.3.2) | Repeated cross-validation, fair order | Final experiments (Step 5b) | printed |
| Table 10 | Threshold choice, 5-fold, 3 seeds | Step 7, section D | `results/D_threshold_5fold_9feat.csv` |
| Table 11 | Robustness to noise and missingness | Step 7, section D | `results/D_robustness_fair_smote_9feat.csv` |
| Cost summary (4.3.3) | Run timing | Step 7 printed footer | printed |

## Notes
- Steps 3, 4 and 5 and `model.pkl` / `app.py` use the 14-feature "initial attempt" pipeline. They are kept for transparency. The deployed Streamlit app is the 14-feature model.
- Figures `figures/A_class_balance.png` to `figures/H_leakage_check.png` (except `E2_confusion_9feat.png`) come from the initial attempt.
- Random seeds: 0 to 14 for the 15-seed analyses; 42 for single-run tables; 0 to 2 for threshold and robustness (5-fold).
- Decision Tree and Random Forest are seeded in this implementation; the authors' original code is not seeded for these two models.

## Limitation
No 2024-or-later method evaluated on DiaHealth was found, so the comparison required by the brief is not included.
