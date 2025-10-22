# Problem 1 — Predictive Maintenance (2 hours)

**Context:** You're a data scientist at a discrete manufacturing plant. Sensors are streamed from multiple machine types on three plants. Leadership wants a simple, actionable model that flags machines likely to fail within the next 7 days so planners can schedule maintenance proactively.

**Your task:**
1. Build a binary classifier predicting `fail_within_7d` using `pm_failure_train.csv`.
2. Choose a validation strategy that reflects *time* (do not randomly mix old and recent data).
3. Tune and justify a baseline model.
4. Evaluate with **AUROC** and **PR-AUC**, and propose an operating threshold targeting **≤ 10% PPV drop across plants** (robustness).
5. Generate predictions (`probability of failure`) for `pm_failure_test.csv` and save as `pm_failure_predictions.csv` with columns:
   - `row_id` (the row number in the test file, starting at 0)
   - `prob_fail_7d` (0–1)

**Deliverables:**
- A short README describing: features you engineered, validation design, the chosen model/threshold, and what you’d deploy.
- A single `pm_failure_predictions.csv` file.
- (Optional) A SHAP or feature-importance plot and 2–3 error analyses (what patterns do false positives / negatives share?).

**Files provided:**
- `pm_failure_train.csv` — 12,000 rows with label
- `pm_failure_test.csv` — 3,000 rows without label

**Notes & constraints:**
- Expect mild missingness; handle it deliberately.
- Categorical features: `plant`, `machine_type`, `shift`, `operator_id`.
- Numeric sensors: `hours_since_maintenance`, `temp_c`, `vibration_rms`, `hydraulic_pressure_psi`, `humidity_pct`, `line_current_amp`, `ambient_noise_db`, `part_change_last_24h`.
- Use a **temporal** split (e.g., last 20–25% of timestamps as validation).

**Scoring rubric (guide):**
- Problem understanding & leakage control (20%)
- Validation design tied to time (20%)
- Model/feature engineering quality (25%)
- Clear metrics & thresholding rationale (20%)
- Communication & reproducibility (15%)
