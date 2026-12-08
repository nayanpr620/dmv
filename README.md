# Data Management Experiments

Two reproducible Pandas experiments based on the selected topics from the supplied list. Both datasets are synthetic; no personal or production data is used.

## Requirements

- Python 3.10 or later
- Install dependencies with `python3 -m pip install -r requirements.txt`

## Experiment 1: CSV and JSON with Pandas

Run from the repository root:

```bash
python3 experiment_01/explore_data.py
```

The script creates 180 synthetic orders in CSV and nested JSON formats, normalizes both with Pandas, asserts that the resulting tables match, audits missing/duplicate values, and plots sales summaries.

Key files:

- `experiment_01/Experiment_1_CSV_JSON_Pandas_Report.pdf` - detailed report, graphs, run results, and complete source code
- `experiment_01/data/` - generated CSV and JSON source data
- `experiment_01/outputs/analysis_output.txt` - console-style results
- `experiment_01/outputs/figures/` - standalone graph images

## Experiment 2: The Five Vs of Big Data

Run from the repository root:

```bash
python3 experiment_02/five_vs_audit.py
```

The script simulates 15,000 events across web, mobile, and store channels. It measures data volume and 30-minute arrival rates, summarizes sources and event types, injects known data-quality faults, validates the records, and calculates purchase value from valid events only. Quality checks can overlap. The volume and throughput are local simulation metrics, not production-scale benchmarks.

Key files:

- `experiment_02/Experiment_2_Five_Vs_Audit_Report.pdf` - detailed report, graphs, audit rules, run results, and complete source code
- `experiment_02/data/` - generated CSV and nested JSON Lines event data
- `experiment_02/outputs/analysis_output.txt` - console-style results
- `experiment_02/outputs/quality_issues.csv` - counts by validation check
- `experiment_02/outputs/figures/` - standalone graph images

## Reproducibility

Both generators use fixed NumPy random seeds. Running them again recreates the input data, text outputs, graph images, and PDFs.