# Apollo Hospital — Time Series Demand Forecasting

**Author:** Duy Nguyen | **Published:** April 2026

A time series analysis and forecasting project applied to daily breakfast food demand at Apollo Hospital Bangalore. Four models are benchmarked — Simple Exponential Smoothing, Holt's, Holt-Winters', and ARIMA — with performance evaluated using Mean Absolute Percentage Error (MAPE) on a held-out test set.

---

## Case Background

Apollo Hospital at Bannerghatta Road, Bangalore is a 250-bed tertiary care facility serving approximately 230 in-patients per day. The hospital's Food and Beverages (F&B) division was routinely preparing over 20% more food than required, with waste on some days exceeding 50–60% of prepared quantities. Food wastage represented roughly 4% of total hospital operating costs.

The problem stemmed from an ad hoc estimation process where quantities were determined informally by the head chef, with a blanket 10% safety buffer applied on top of already-inflated estimates. Patient food orders were collected manually on paper forms, making systematic demand tracking difficult.

To solve this, hospital management collaborated with the Indian Institute of Management Bangalore to build a data-driven forecasting system. The objective was to predict demand for each food item **1–2 days ahead** — the lead time required for vegetable and perishable procurement — enabling accurate ordering and dramatically reducing waste.

---

## Dataset

- **Source:** Apollo Hospital Bangalore breakfast service records
- **Period:** October 1, 2012 – January 23, 2013 (115 daily observations)
- **Target:** `Chutney` — the highest-volume breakfast item (~131 portions/day on average)
- **Features:** Daily breakfast occupancy and portion counts for 7 food items (Idly, Dosa, Chutney, Sambar, Continental Breakfast, North Indian Breakfast, Omelette)

---

## Models

| Model | Description |
|---|---|
| Simple Exponential Smoothing (SES) | Weighted average with α = 0.1; no trend or seasonal terms |
| Holt's Double Exponential Smoothing | Adds an optimized additive trend component |
| Holt-Winters' Triple Exponential Smoothing | Adds multiplicative weekly seasonality (period = 7) |
| ARIMA | Auto-selected via stepwise AIC minimization using `pmdarima` |

---

## Results

### Forecast Comparison — All Four Models

![Model Comparison](assets/model_comparison.png)

*Black line: actual demand. Dashed colored lines: test-period forecasts. Vertical dotted line: train/test split.*

### MAPE Performance

| Model | MAPE |
|---|---|
| ARIMA (auto-selected) | ~4.8% |
| Simple Exponential Smoothing | ~6.4% |
| Holt's Double Exponential Smoothing | ~16.4% |
| Holt-Winters' Triple Exponential Smoothing | ~20.1% |

---

## Key Findings

**ARIMA is the recommended model** for operational deployment at Apollo Hospital.

It achieves the lowest MAPE (~4.8%), meaning the average forecast error is fewer than 7 portions on a daily baseline of ~131 — well within the range needed to guide procurement decisions. The model's advantage comes from its data-driven selection of lag structure via `auto_arima`, which captures short-range autocorrelation in the demand series without imposing unnecessary trend or seasonal components.

Counterintuitively, adding complexity hurt performance for exponential smoothing: Holt's and Holt-Winters' models both performed worse than simple SES. This is because the Chutney series is largely stationary and mean-reverting — confirmed by the ADF test (p < 0.001) — making trend and seasonal components sources of overfitting rather than signal. ARIMA avoids this by learning the appropriate structure from the data.

For production use, the ARIMA model should be re-trained periodically as new demand data accumulates, and extended to cover all food items. Incorporating breakfast occupancy as an exogenous variable (ARIMAX/SARIMAX) is a natural next step that may further improve accuracy.

---

## Repository Structure

```
Apollo-Hospital_Time-Series-Forecasting/
├── Apollo_Hospital_Demand_Forecasting.ipynb   # Main analysis notebook (executed)
├── apollo_data.xls                            # Raw dataset
├── assets/
│   └── model_comparison.png                   # Final forecast comparison chart
├── requirements.txt
└── .gitignore
```

---

## How to Run

**1. Clone the repository**

```bash
git clone https://github.com/duydnguyenn/Apollo-Hospital_Time-Series-Forecasting.git
cd Apollo-Hospital_Time-Series-Forecasting
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Launch the notebook**

```bash
jupyter notebook Apollo_Hospital_Demand_Forecasting.ipynb
```

Run all cells from top to bottom. The final comparison chart will be saved to `assets/model_comparison.png`.
