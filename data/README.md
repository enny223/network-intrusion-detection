# Data

**Source:** [CICIDS2017](https://www.unb.ca/cic/datasets/ids-2017.html) (Canadian Institute for Cybersecurity, University of New Brunswick)
Sharafaldin, I., Lashkari, A.H., Ghorbani, A.A. (2018). *Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization.* ICISSP.

Mirror used for this project (original UNB source requires an access request form):
**https://www.kaggle.com/datasets/chethuhn/network-intrusion-dataset**

## How to obtain

1. Create a free Kaggle account (if you don't have one) and sign in
2. Download the dataset from the link above (~225MB zip)
3. Extract it — you should get a `MachineLearningCVE` folder containing 8 CSVs
4. Move the 8 CSVs directly into `data/raw/` (no subfolder)

Expected files:
```
Monday-WorkingHours.pcap_ISCX.csv
Tuesday-WorkingHours.pcap_ISCX.csv
Wednesday-workingHours.pcap_ISCX.csv
Thursday-WorkingHours-Morning-WebAttacks.pcap_ISCX.csv
Thursday-WorkingHours-Afternoon-Infilteration.pcap_ISCX.csv
Friday-WorkingHours-Morning.pcap_ISCX.csv
Friday-WorkingHours-Afternoon-PortScan.pcap_ISCX.csv
Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv
```

`data/raw/` is gitignored — these files (~225MB uncompressed) are too large to comfortably version in Git. `notebooks/00_setup_and_data_loading.ipynb` loads them and produces the processed Parquet checkpoints used by every notebook after it.

## Data dictionary (summary)

Each row is one **network flow** (a summarized connection between two hosts), extracted from raw packet captures via [CICFlowMeter](https://github.com/ahlashkari/CICFlowMeter). ~78 numeric features per flow, covering:

| Category | Example columns |
|---|---|
| Identifiers | Destination Port, Protocol |
| Volume | Total Fwd/Bwd Packets, Total Length of Fwd/Bwd Packets |
| Packet size stats | Fwd/Bwd Packet Length Max/Min/Mean/Std, Average Packet Size |
| Timing | Flow Duration, Flow IAT Mean/Std/Max/Min, Fwd/Bwd IAT stats |
| Rate | Flow Bytes/s, Flow Packets/s |
| TCP flags | FIN/SYN/RST/PSH/ACK/URG/CWE/ECE Flag Count |
| Window/segment | Init_Win_bytes_forward/backward, Subflow stats |
| Activity | Active/Idle Mean/Std/Max/Min |
| **Label** | Multi-class attack label (`BENIGN`, `DoS Hulk`, `PortScan`, `DDoS`, etc.) |

See `notebooks/01_eda.ipynb` for the full column list, the near-zero-variance/redundant columns identified and removed, and the exact class balance found in this data.

**Known data quality issues found during EDA (see `01_eda.ipynb` for full detail), fixed in-notebook:**
- Web Attack subtype labels have a character-encoding bug in the source CSVs (mis-decoded separator character) — normalized during cleaning.
- A small number of rows (~0.15% combined) have missing or infinite values in the two rate-based columns (`Flow Bytes/s`, `Flow Packets/s`), caused by divide-by-zero when Flow Duration = 0 — dropped.
- ~11% of rows are exact duplicates, concentrated in PortScan and DoS Hulk (a real consequence of those attacks' repetitive nature) — dropped to prevent train/test leakage.
