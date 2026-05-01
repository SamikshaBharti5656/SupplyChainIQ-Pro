# SupplyChainIQ Pro

An AI-powered Supply Chain Risk Intelligence Platform that identifies high-risk suppliers, analyzes geographic vulnerabilities, and supports data-driven decision-making using Machine Learning and Graph-based insights.

---

##  Problem Statement

Supply chains are highly interconnected systems. Delays, unreliable suppliers, and hidden dependencies can lead to major disruptions. This project helps organizations:

- Identify high-risk suppliers
- Analyze regional risk patterns
- Predict supplier risk using ML
- Support proactive decision-making

---

## Key Features

- KPI Dashboard (Suppliers, Risk, Delay)
- ML Model for Risk Prediction (Random Forest)
- Risk Visualization & Insights
- Location-wise Risk Analysis
- High-Risk Supplier Detection
- Knowledge Graph (Neo4j integration)

---

## Tech Stack

- Python (Pandas, NumPy)
- Scikit-learn (ML Model)
- Streamlit (Dashboard UI)
- Neo4j (Graph Database)

---

## How to Run

```bash
# Clone repo
git clone https://github.com/yourusername/SupplyChainIQ-Pro.git

# Activate environment
cd SupplyChainIQ-Pro
.venv\Scripts\activate

# Run dashboard
cd app
streamlit run dashboard.py
