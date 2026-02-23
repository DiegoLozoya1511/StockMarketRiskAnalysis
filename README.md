# StockMarketRiskAnalysis

A **Streamlit dashboard** for assessing company/stock risk using two classic credit-risk frameworks:

- **Altman Z-Score** (financial-statement ratio based distress model)
- **Merton structural model** (default probability derived from firm value dynamics)

The app pulls market/financial data via **Yahoo Finance (`yfinance`)**, computes model outputs per ticker, and visualizes results alongside a combined **credit decision** summary.

---

## Key functionality

### 1) Altman Z-Score analysis
For each ticker, the dashboard:
- Computes the **Altman Z-Score**
- Breaks down and displays the **ratio components** used in the score
- Provides visual comparisons across tickers:
  - **Z-Score comparison bar chart**
  - **Component “spider” (radar) charts** for ratio contributions

### 2) Merton default probability
For each ticker, the dashboard:
- Computes a **default probability** using the **Merton model**
- Displays per-ticker default probabilities in the UI

### 3) Combined credit decision
The dashboard combines outputs from:
- Altman Z-Score
- Merton default probability

…and produces a consolidated **credit decision analysis**, including:
- A visualization summarizing the combined risk assessment
- A Streamlit-rendered summary table via `CreditDecision`

---

## Tech stack / dependencies

- **Python**
- **Streamlit** (`streamlit`)
- Data + finance: `pandas`, `numpy`, `scipy`, `yfinance`
- Plotting: `matplotlib` (and Streamlit’s chart rendering)
- (Several supporting libraries are included in `requirements.txt`)

---

## Project entrypoint

The app runs from:

- `main.py` — Streamlit dashboard entrypoint

It relies on internal modules:

- `models.py` (or `models/`) providing: `Altman`, `Merton`, `CreditDecision`
- `visualizations.py` (or `visualizations/`) providing: `ModelsVisualization`

---

## Setup

### 1) Clone the repo

```bash
git clone https://github.com/DiegoLozoya1511/StockMarketRiskAnalysis.git
cd StockMarketRiskAnalysis
```

### 2) Create and activate a virtual environment (recommended)

**macOS / Linux**
```bash
python -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell)**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3) Install requirements

Create a `requirements.txt` with the versions below (or use the one already in the repo), then run:

```bash
pip install -r requirements.txt
```

---

## Run the dashboard

From the repository root (where `main.py` is located):

```bash
streamlit run main.py
```

Streamlit will print a local URL (commonly `http://localhost:8501`) to open in your browser.

---

## How to use

1. Enter ticker symbols in the input box (comma-separated), for example:
   - `AMT, AVGO, LLY, TSM, V, WMT`
2. Click **Run Analysis**
3. Review:
   - Altman Z-Score charts (comparison + components)
   - Merton default probabilities
   - Credit decision visualization and summary table

---

## Data source

This project uses **Yahoo Finance** through the `yfinance` Python package to retrieve market/financial data used by the models.

---

## References (as cited in the app)

- Slay, R. (2023). *Altman Z-Score Presentation* [PowerPoint slides]. ITESO - Universidad Jesuita de Guadalajara.
- Slay, R. (2023). *Merton model KMV: An introductory overview of the Merton model* [PowerPoint slides]. ITESO - Universidad Jesuita de Guadalajara.
- Yahoo Finance. (n.d.). Stock market data and financial information. Retrieved February 19, 2026, from https://finance.yahoo.com/

---

## Disclaimer

This dashboard is for educational/research purposes only and **does not constitute financial advice**. Model outputs are sensitive to assumptions and data quality; use responsibly.

---

## Author

**Diego Lozoya Morales**  
