# Beyond IP Octets: Behavioural Profiling and Ensemble Anomaly Detection of Honeypot Attackers

This project groups honeypot attackers by what they actually do, scores how unusual each one is, and checks those scores against attackers whose behaviour is known in advance.

It started as a re-implementation of the INDICON 2024 paper *Cyber Threat Prediction and Assessment with Machine Learning Approaches*. That paper clustered attacker IPs using only the four octets of the IP address. Here, every IP gets a behaviour profile instead (volume, port diversity, protocols, targeted services, timing), and the original octet clustering is kept as a baseline for comparison.

## What the notebook does

1. Downloads a honeypot dataset (AWS 2013 or T-Pot 2026) and cleans it.
2. Builds one behaviour profile per attacker IP.
3. Re-runs the INDICON 2024 octet clustering as a baseline.
4. Clusters attackers with K-Means, GMM and (optionally) HDBSCAN, picking k with the elbow rule on CH, DB, silhouette and BIC.
5. Scores every IP with seven anomaly detectors: K-Means distance, GMM, Isolation Forest, LOF, One-Class SVM, an autoencoder, and a rank-averaged ensemble.
6. Injects synthetic attackers of five known types and measures how well each detector ranks them (ROC-AUC, PR-AUC), with Friedman and Holm-corrected Wilcoxon tests.
7. Runs an ablation over feature groups and checks stability across seeds and bootstrap samples.
8. Tests two prediction tasks on a time split: whether an attacker comes back, and daily attack volume for the last 30 days.
9. Explains the results with candidate MITRE ATT&CK mappings, t-SNE plots and per-IP case studies.
10. Optionally checks the detectors on labelled CIC-IDS2017 PortScan flows.
11. Includes a real-time demo: a replay of unseen traffic, a file-watching live monitor, and an interactive world threat map.

## Datasets

| Option (`DATASET`) | Source | Notes |
|---|---|---|
| `aws2013` | [Kaggle: AWS Honeypot Attack Data](https://www.kaggle.com/datasets/casimian2000/aws-honeypot-attack-data) | Firewall packet logs, March to September 2013, 451,581 records |
| `tpot2026` | [Hugging Face: pyToshka/attacks-monthly](https://huggingface.co/datasets/pyToshka/attacks-monthly) | T-Pot honeypot application logs (Cowrie, Honeytrap and others), about 1.4 GB on first download |
| `tpot2026_suricata` | Same as above | Suricata connection records; the closest match to the AWS packet logs |

Both are downloaded automatically by the notebook. P0f, Fatt and Suricata records are dropped from the `tpot2026` view because they describe connections the honeypots already log.

CIC-IDS2017 is optional. To use it, place `Friday-WorkingHours-Afternoon-PortScan.pcap_ISCX.csv` next to the notebook. If the file is missing, that section is skipped.

## Injected attacker types

| Type | Behaviour | Candidate ATT&CK technique |
|---|---|---|
| port_scanner | many ports, very fast | T1046 / T1595.001 |
| slow_bruteforce | SSH/Telnet a few times a day for weeks | T1110 |
| host_sweeper | same SMB port on every honeypot | T1021.002 / T1210 |
| udp_flood | many UDP packets in a short time | T1498 |
| low_slow_scanner | a few ports spread over many days | T1595 |

Each type is injected at a high and a low (harder to spot) intensity.

## Getting started

The notebook runs on Google Colab or locally with Python 3.10+.

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install numpy pandas scipy scikit-learn matplotlib seaborn kagglehub huggingface_hub pyarrow
jupyter notebook Honeypot_Threat_Research.ipynb
```

All settings live in the first code cell (Section 0):

```python
DATASET = "aws2013"        # or "tpot2026", "tpot2026_suricata"
QUICK_RUN = True           # True for a fast test, False for the full run
RANDOM_STATE = 42
ANOMALY_TOP_PERCENT = 5    # top 5% of scores are flagged
```

With `QUICK_RUN = True` the notebook uses 3 seeds and k from 2 to 12. Set it to `False` for the final numbers (10 seeds, k from 2 to 20).

If Kaggle asks for a login, create an API token on kaggle.com (Settings, then API, then Create New Token) and run the commented lines at the top of the download cell once.

## Outputs

Results go into a separate folder for each dataset:

```
results_<dataset>/    CSV tables and a short text summary of key numbers
figures_<dataset>/    all plots
```

## Reading the results

The ensemble risk score is a percentile rank, not a probability. The top 5% are flagged by definition, so the notebook does not report "accuracy". Detector quality comes from the injected-attacker PR-AUC, the ablation, the stability checks and the prediction tasks.

The injected attackers are synthetic. CIC-IDS2017 gives a check on real labelled traffic.

The MITRE ATT&CK mapping is based on the targeted service only, so treat it as a list of candidate techniques.

## Repository layout

```
Honeypot_Threat_Research.ipynb   main notebook
README.md
results_<dataset>/               created when you run the notebook
figures_<dataset>/               created when you run the notebook
```

## Baseline

This work builds on and compares against:

> *Cyber Threat Prediction and Assessment with Machine Learning Approaches*, INDICON 2024. (Add the full author list, DOI and page numbers here.)

The author of this repository is not an author of that paper.

## Author

Ankit Singh, M.Tech, IIT Kanpur

## License

Add a license of your choice (MIT is a common pick for research code).
