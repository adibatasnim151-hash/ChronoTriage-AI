# ChronoTriage: Conformal Uncertainty-Aware Early Warning Engine

**ChronoTriage** detects silent clinical deterioration (Silent Hypoxia & Compensated Shock) in general hospital wards hours before static threshold systems (like UK NHS NEWS2) trigger an alarm.

## Key Innovations
1. **3-Hour Temporal Vital Dynamics:** Tracks rolling 3-hour velocity (`hr_vel_3h`, `spo2_vel_3h`), 6-hour volatility, Shock Index, and ROX Index instead of relying on single static snapshots.
2. **Split Conformal Prediction (Mathematical Safety):** Provides distribution-free 95% sensitivity guarantees (`🚨 CONFORMAL ALERT`) and automatically abstains during high uncertainty (`⚠️ ESCALATE TO DOCTOR`) to prevent dangerous false reassurance.
3. **Zero-Hardware Accessibility:** Runs on any ward tablet or smartphone using standard pulse oximeter and BP readings.

## How to Reproduce Evaluation (Seed = 42)
1. Open the `.ipynb` notebook in Google Colab or Jupyter Notebook.
2. Install dependencies: `pip install xgboost gradio plotly scikit-learn pandas numpy`
3. Run all cells (`Runtime > Run all`). The script generates a 1,500-patient physiological cohort (36,000 hourly records), calibrates conformal quantiles on 300 patients, and outputs held-out benchmark metrics on 300 test patients comparing **Hospital NEWS2** vs. **ChronoTriage**.

## Attribution
- **Algorithms:** XGBoost (`xgboost`), Split Conformal Prediction framework, and UK NHS NEWS2 scoring criteria.
- **Data:** Custom physiological time-series simulator modeled on clinical deterioration trajectories (seed=42).
