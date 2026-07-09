# Network Intrusion Detection (CICIDS2017)

Classifying network traffic flows as benign or malicious, using real, labeled flow-level data — and being honest about where the resulting model is strong versus where it actually isn't.

## Problem Definition

**Domain:** Network security / intrusion detection systems (IDS)

**Task:** Binary classification — given a network flow's aggregated features (duration, packet/byte counts, TCP flag counts, timing statistics, etc.), predict **BENIGN** vs. **ATTACK**.

**Dataset:** [CICIDS2017](https://www.unb.ca/cic/datasets/ids-2017.html) (Canadian Institute for Cybersecurity, UNB) — 5 days of realistic network traffic, pre-processed into flow-level records via CICFlowMeter. Contains benign traffic plus modern attacks: DoS/DDoS (Hulk, GoldenEye, Slowloris, Slowhttptest), Brute Force (FTP/SSH-Patator), Web Attacks (SQL Injection, XSS, Brute Force), Infiltration, Bot, and PortScan.

**Why this dataset fits the problem:** it's flow-level (matching how real IDS/SIEM tooling actually operates, not raw packet parsing), it has realistic and varied modern attack types rather than a single narrow scenario, and — most importantly — it reproduces the central challenge of real-world intrusion detection: **severe, uneven class imbalance**, including attack types with only a handful of examples. See [`data/README.md`](data/README.md) for the full data dictionary and download instructions.

**Success criterion:** Precision, Recall, and F1 (not accuracy — a model that always predicts BENIGN would score ~83% accuracy while catching zero attacks), plus ROC-AUC and PR-AUC for threshold-independent comparison. Recall is weighted especially heavily given a missed attack is costlier than a false alarm.

## Results (held-out 20% test set, stratified split)

| Model | Precision | Recall | F1 | ROC-AUC | PR-AUC | Train Time |
|---|---|---|---|---|---|---|
| **XGBoost** | 0.9944 | **0.9998** | **0.9971** | **1.0000** | **0.9999** | **79.6s** |
| Random Forest | **0.9965** | 0.9949 | 0.9957 | 0.9998 | 0.9982 | 982.9s |
| Logistic Regression | 0.7456 | 0.9765 | 0.8456 | 0.9878 | 0.9465 | 178.4s |
| One-Class SVM (unsupervised) | 0.7013 | 0.5840 | 0.6373 | 0.7725 | 0.5973 | 2.9s |
| Isolation Forest (unsupervised) | 0.5251 | 0.4261 | 0.4704 | 0.8048 | 0.5023 | 4.0s |

**XGBoost wins on F1 and is ~12x faster to train than Random Forest** — a genuinely relevant finding for a real deployment decision, not just an accuracy leaderboard.

## The headline: not just "99.7% F1"

XGBoost's aggregate score is excellent but uneven. Breaking down false negatives by attack type reveals the model is near-perfect on high-volume attacks and **unreliable on the rarest ones**:

| Attack type | Miss rate | Flows in full dataset |
|---|---|---|
| **Infiltration** | **50.00%** | 36 |
| **Heartbleed** | **33.33%** | 11 |
| Bot | 1.04% | 1,966 |
| Web Attack - XSS | 0.84% | 652 |
| Web Attack - Brute Force | 0.32% | 1,507 |
| DoS GoldenEye | 0.10% | 10,293 |
| DDoS | 0.01% | 128,027 |

Infiltration and Heartbleed are both the rarest classes *and* arguably the most severe (Heartbleed is a critical-severity CVE; Infiltration implies an attacker already has a foothold on the network). A single aggregate F1 number would badly overstate this model's reliability against the threats that matter most — this is the real limitation worth stating plainly, not burying.

**Feature importance is also concentrated**, not spread thin: `Bwd Packet Length Std` alone carries 31.6% of XGBoost's total importance, with the top 3 features accounting for 73.4%. This reflects a real, explainable behavioral signal (benign traffic has tightly-clustered response packet sizes; attack traffic — especially scanning/flooding — is far more erratic), confirmed visually in the feature distribution plot and corroborated by the same feature ranking highly in Random Forest and Logistic Regression independently. Still, this concentration is worth flagging as an external-validity caveat: a model leaning this heavily on 3 features may be more sensitive to a different network's baseline traffic patterns than one drawing on broader evidence.

## Repository Structure

```
.
├── data/
│   ├── README.md              # data dictionary + Kaggle download instructions
│   └── raw/                   # 8 CICIDS2017 CSVs (gitignored - see data/README.md)
├── notebooks/
│   ├── 00_setup_and_data_loading.ipynb
│   ├── 01_eda.ipynb
│   ├── 02_modeling.ipynb
│   └── 03_diagnostics.ipynb
├── models/                     # trained model artifacts (gitignored - reproduce via notebooks)
├── output/
│   ├── figures/                 # all saved plots
│   └── model_comparison_results.csv
├── tests/
│   └── test_data_loading.py
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

## How to Run

1. Create and activate a virtual environment, then install dependencies:
   ```powershell
   python -m venv nids-env
   nids-env\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
2. Download the CICIDS2017 CSVs into `data/raw/` — see [`data/README.md`](data/README.md) for the exact source and steps.
3. Run the notebooks in order: `00` → `01` → `02` → `03`. Each one loads what it needs from the previous notebook's saved output (Parquet checkpoints, joblib model files) — no notebook re-runs a prior one's work.

**Runtime note:** `02_modeling.ipynb` trains 5 models on ~2M rows; Random Forest alone takes ~16 minutes. Budget 20-30 minutes for that notebook specifically.

## Methodology Notes — decisions made from evidence, not assumed upfront

- **Deduplication (10.95% of rows removed) was investigated before being applied**, not applied by default. Duplicates were found to concentrate heavily in PortScan and DoS Hulk (96% of all attack-side duplicates) — a real, expected consequence of how those attacks behave (repetitive probing/flooding), not a data quality bug. Dropped anyway to prevent train/test leakage from identical rows landing in both splits, a deliberate precision-over-completeness tradeoff stated explicitly here rather than hidden.
- **Class imbalance (~5:1 after cleaning) handled via `class_weight='balanced'` / `scale_pos_weight`**, not SMOTE — chosen as the simpler first approach and validated against real precision/recall results rather than assumed necessary.
- **19 features dropped** (12 near-zero-variance, 7 exact duplicates via perfect 1.0 correlation) out of the original 78; the remaining ~32 feature pairs with 0.95-0.999 correlation were deliberately left in, since tree-based models tolerate moderate multicollinearity well (confirmed not to matter for XGBoost/RF, but shown to visibly distort Logistic Regression's individual coefficients).
- **One-Class SVM trained on a 20,000-row benign subsample**, not the full ~1.7M — SVM training scales poorly (~O(n²)) and doesn't fit a full run on this dataset size on standard hardware. Stated directly as a compute-constraint compromise, not hidden.
- **Isolation Forest uses `contamination='auto'`** rather than the dataset's known ~17% attack rate — a real deployment scoring genuinely new traffic wouldn't know the true attack rate in advance, so hardcoding it here would be a subtle form of leakage.

## Where a Model Like This Gets Deployed

- **Network perimeter monitoring** — scoring flows near-real-time, flagging suspicious ones for SOC analyst review (the classic NIDS use case, behavior-based rather than signature-based).
- **Cloud flow-log scoring** — AWS VPC Flow Logs / Azure NSG Flow Logs / GCP Flow Logs already export this exact kind of flow metadata; a model like this could run as a serverless job scoring logs as they land.
- **SOC alert triage** — feeding a ranked queue to human analysts rather than fully automated blocking, given false positives are a real cost.
- **Threat hunting** — batch-run over historical flow logs after a suspected breach, to establish how far back an attacker's traffic pattern extends.
