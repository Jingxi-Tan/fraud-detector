# 🚨 Transaction Fraud Detector

A Python-based rule-based fraud detection system that automatically scans bank transactions and flags suspicious activity using statistical analysis and business rules.

Built as a pre-university portfolio project while preparing for a Fintech degree.

---

## 🔍 How it works

Every transaction is scored across 4 detection rules:

| Rule | What it detects |
|---|---|
| 📊 Large Amount | Transactions exceeding 1.5 standard deviations above average |
| 🌙 Late Night | Transactions between 12am and 5am |
| 🔁 Duplicate | Same amount charged twice on the same date |
| ❓ Unknown Merchant | Merchant not found in trusted list |

Each rule adds 1 point to a **fraud score (0–4)**:

| Score | Risk Level | Action |
|---|---|---|
| 0 | 🟢 CLEAN | No action |
| 1 | 🟠 LOW | Monitor |
| 2 | 🟡 MEDIUM | Flag for review |
| 3–4 | 🔴 HIGH | Block immediately |

---

## 📸 Sample Output

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| Python 3 | Core programming language |
| pandas | Data manipulation and analysis |
| matplotlib | Data visualisation |
| Google Colab | Development environment |
| openpyxl | Excel export |

---

## 📁 Project Structure

---

## 🚀 How to run

1. Open `fraud_detector.ipynb` in Google Colab
2. Run all cells in order
3. View real-time alerts in the output
4. Download the generated Excel report

---

## 📈 Sample Results

- **15 transactions** scanned
- **2 HIGH risk** flagged and blocked
- **1 MEDIUM risk** flagged for review
- **4 CLEAN** transactions verified safe

---

## 💡 Key concepts demonstrated

- Statistical anomaly detection (2-sigma rule)
- Rule-based scoring engine
- Real-time alerting system
- Professional report generation

---

## 👤 About

Built by Jingxi-Tan — Foundation in Arts graduate preparing for a Fintech degree at APU.

🔗 [Bank Statement Analyser]() | [LinkedIn]()
### Fraud Detection Chart
![Fraud Detection](fraud_detection.png)

### Real-time Alert Example
