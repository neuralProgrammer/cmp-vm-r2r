# CMP Virtual Metrology & Run-to-Run (R2R) Control Simulation

Virtual metrology (VM) pipeline for Chemical Mechanical Planarization (CMP) Average Material Removal Rate (`AVG_REMOVAL_RATE`) and a trace-driven Run-to-Run (R2R) polish-time control simulation using the PHM Society 2016 Data Challenge dataset.

> **Simulation Disclosure:** The R2R control results come from a **trace-driven simulation** on a held-out historical series, not a live closed-loop fab deployment.

## Computed Results (`artifacts/resume_facts.md`)

- **Dataset & Split:** Engineered `142` per-(wafer, stage) sensor and consumable-usage features across `1977` chronologically ordered CMP runs (`1680` dev, `297` untouched holdout; `5`-fold expanding walk-forward with a `20`-wafer gap).
- **Virtual Metrology Accuracy:** LightGBM with sparse metrology lags (`N=1`) achieved mean walk-forward `RMSE 6.0409` (`R^2 0.8634`) vs. Ridge `RMSE 7.5815` and EWMA `RMSE 23.9100`; untouched holdout walk-forward VM achieved `RMSE 5.0714`, `MAE 4.0305`, `R^2 0.9676`.
- **Uncertainty & Explainability:** Time-ordered split conformal intervals (`90%` nominal) achieved `0.995` empirical coverage (`±13.13` half-width); physical sensor-group SHAP rankings achieved `0.9643` mean pairwise Spearman correlation across walk-forward folds.
- **Robustness & SPC:** Test-time sensor-dropout stress testing identified `USAGE_OF_DRESSER_TABLE` as the highest-impact channel (`+2.4407` RMSE, `+34.97%`); residual SPC (Western Electric Rules 1 & 2) recorded `0.0240` in-control false-alarm rate.
- **Trace-Driven R2R Control Simulation (`N=5`, `lambda=0.3`, `80.0%` metrology saved):** VM + EWMA bias correction achieved removal-error std `55.277` (`95%` block-bootstrap CI `[48.535, 60.500]`), reducing std by `82.43%` vs. fixed-time (`314.699`) and `81.44%` vs. sparse EWMA (`297.908`).

## Repository Structure

- `CMP-VirtualMeteo.ipynb` — End-to-end discovery, feature engineering, modeling, conformal prediction, SHAP, dropout, SPC, and R2R simulation notebook.
- `src/` — Reusable VM and R2R control functions (`__init__.py`, `vm_r2r.py`).
- `tests/` — Unit tests for leakage, walk-forward gap, conformal quantiles, and R2R control (`test_vm_r2r.py`).
- `artifacts/` — Exported `metrics.json` and `resume_facts.md`.
- `data/` — Local PHM 2016 dataset (`phm2016/`, ignored by Git).

## Run Tests

```bash
pytest -v
