<div align="center">

# 🛡️ Hybrid ML + Signature NIDS

### Two detection engines. One clearer view of network threats.

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-dashboard-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-classification-F7931E?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Open the dashboard](https://img.shields.io/badge/Live%20Dashboard-open-18A999?logo=render&logoColor=white)](https://dualguard.onrender.com/)

**A network intrusion detection project combining machine-learning classification, explainable signature rules, a Flask API, and an interactive alert dashboard.**

[🚀 Quick start](#-quick-start) · [🧠 How it works](#-how-it-works) · [📊 Dashboard](#-dashboard) · [🔌 API](#-api) · [🗺️ Roadmap](#️-roadmap)

</div>

---

## 👀 At a glance

| 🔍 Detection | 🧠 Classification | 📈 Visibility | 💾 History |
|---|---|---|---|
| Deterministic flow signatures | Random Forest by default; optional XGBoost | Flask dashboard with charts and KPIs | SQLite alert log |

Dual-Guard inspects network flows with **both a rule engine and an ML classifier**, then combines their verdicts into an alert decision. The dashboard lets you simulate traffic or upload a flow CSV for analysis.

> **Dataset note:** With no CIC-IDS2017 CSVs in `data/`, training uses generated synthetic flows. Their patterns are intentionally simple, so near-perfect metrics on synthetic data are not evidence of real-world detection quality.

---

## 🧠 How it works

```mermaid
flowchart LR
    A[Flow input<br/>CSV · JSON · simulation] --> B[Feature preparation]
    B --> C[Signature rules]
    B --> D[Trained ML model]
    C --> E{Combine verdicts}
    D --> E
    E --> F[Label · engine · confidence · severity]
    F --> G[(SQLite alert history)]
    G --> H[Flask API]
    H --> I[Interactive dashboard]
```

### Verdicts at a glance

| Engine result | What it means |
|---|---|
| `consensus` | A signature and the ML model agree on the attack class |
| `signature` | A signature matches, but the ML model predicts a different class |
| `ml` | The model predicts a non-benign class above its confidence threshold |
| `none` | No alert was raised |

The included signatures cover SYN-flood-like activity, TCP SYN scans, and SSH/FTP brute-force patterns. The model and label mapping also support the classes listed below.

---

## ✨ What you can do

<details open>
<summary><strong>🧪 Try the detector</strong></summary>

- Generate synthetic flows from the dashboard or API.
- Upload a CSV of network-flow records.
- Submit flow records as JSON to the analyze endpoint.

</details>

<details>
<summary><strong>📊 Explore results</strong></summary>

- Inspect flow and alert totals, alert rate, and top alert sources.
- Compare consensus, signature-only, and ML-only detections.
- Review attack-category and alert-timeline charts.
- Browse recent alerts and model evaluation metrics.

</details>

<details>
<summary><strong>🎓 Train and evaluate</strong></summary>

- Train from CIC-IDS2017 MachineLearningCVE CSVs.
- Use generated synthetic flows when no CSV files are present.
- Select Random Forest or optional XGBoost training.
- Review metrics and the confusion matrix in the dashboard.

</details>

---

## ⚡ Quick start

### 1. Get the code and install dependencies

```bash
git clone https://github.com/Sumit-Chand/Dual-Guard.git
cd Dual-Guard
python -m venv .venv
```

Activate the virtual environment, then install the project requirements:

```bash
# Linux / macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1

pip install -r requirements.txt
```

### 2. Train the model

```bash
python train.py
```

By default, the script reads `./data/*.csv` when present; otherwise, it generates synthetic flows. It saves the trained model and evaluation metrics under `models/`.

To train with XGBoost (XGBoost is already included in `requirements.txt`):

```bash
python train.py --model xgb
```

### 3. Start the dashboard

```bash
python app.py
```

Open **[http://127.0.0.1:5000](http://127.0.0.1:5000)** in your browser. Use **Simulate 500 flows** to try the dashboard, or upload a flow CSV.

---

## 📊 Dashboard

The dashboard includes:

| View | Details |
|---|---|
| Flow KPIs | Total flows inspected, alerts raised, and flagged-flow share |
| Detection breakdown | Counts attributed to consensus, signatures, or ML |
| Charts | Alerts by attack type and alert activity over time |
| Recent alerts | Severity, class, engine, rule, source, target, and confidence |
| Model evaluation | Accuracy, precision, recall, F1-score, and confusion matrix |

The dashboard refreshes its alert statistics automatically while open.

---

## 📥 Use CIC-IDS2017 data

1. Download the **MachineLearningCVE** CSVs from the [UNB CIC-IDS2017 dataset page](https://www.unb.ca/cic/datasets/ids-2017.html).
2. Put the CSV files in the repository's `data/` directory.
3. Train the model again:

```bash
python train.py
```

> [!IMPORTANT]
> Synthetic data is useful for trying the application, not for estimating real detection quality. Use CIC-IDS2017 or an appropriately collected, labeled dataset for meaningful evaluation.

> [!WARNING]
> Signature thresholds are starter rules. Re-check and tune `nids.SIGNATURES` using representative, authorized traffic before relying on alerts.

---

## 🔌 API

The Flask app exposes these endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/stats` | Aggregate flow and alert statistics |
| `GET` | `/api/alerts?limit=50` | Recent alerts (maximum limit: 500) |
| `GET` | `/api/metrics` | Training metrics from `models/metrics.json` |
| `POST` | `/api/simulate` | Generate and inspect synthetic flows; JSON body may include `n` (up to 5000) |
| `POST` | `/api/upload` | Analyze a CSV uploaded as multipart field `file` |
| `POST` | `/api/analyze` | Analyze a JSON list of flow records |
| `POST` | `/api/clear` | Clear stored alerts and flow counters |

For `/api/analyze`, include all feature columns defined by `nids.FEATURES`. For CSV uploads, include the same columns; a `Label` column is optional.

Example simulation request:

```bash
curl -X POST http://127.0.0.1:5000/api/simulate \
  -H 'Content-Type: application/json' \
  -d '{"n":500}'
```

---

## 🧪 Supported labels

| Class | Severity |
|---|---|
| `BENIGN` | Info |
| `DoS` | High |
| `BruteForce` | High |
| `WebAttack` | High |
| `PortScan` | Medium |
| `Bot` | Critical |

---

## 🗂️ Project map

```text
Dual-Guard/
├── app.py                  # Flask dashboard and API
├── nids.py                 # Features, signatures, detector, SQLite alert store
├── train.py                # Training and evaluation pipeline
├── requirements.txt        # Python dependencies
├── models/                 # Trained model and evaluation metrics
└── templates/
    └── index.html          # Interactive dashboard
```

---

## 🗺️ Roadmap

| Stage | Component | Status |
|---:|---|---|
| 1.0 | Preprocessing and ML baseline | ✅ Included |
| 2.0 | Signature rule engine | ✅ Included |
| 3.0 | Hybrid detector and consensus | ✅ Included |
| 4.0 | Flask API and dashboard | ✅ Included |
| 5.0 | SQLite alert history | ✅ Included |
| 6.0 | Live capture via Scapy/CICFlowMeter | 🛣️ Not included yet |

Planned live-capture direction:

```text
Scapy / CICFlowMeter → flow features → POST /api/analyze → alert dashboard
```

---

## 🧰 Tech stack

`Python` · `Flask` · `pandas` · `NumPy` · `scikit-learn` · `Joblib` · `SQLite` · `Chart.js`

XGBoost is an optional training choice with `--model xgb`. It is listed in `requirements.txt`, so it is included by the standard installation command.

---

## 🤝 Contributing

Ideas, bug reports, and pull requests are welcome. For changes to detection logic, include a short explanation of the rule or model behavior and how you evaluated it.

---

## 👤 Author

**Sumit Chand** · [GitHub profile](https://github.com/Sumit-Chand)

<div align="center">

---

**Built for exploring explainable, hybrid network intrusion detection.**

</div>

updated by rahul
