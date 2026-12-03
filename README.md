# epl-match-predictor
English Premier League 3-way match outcome predictor built in Python.
## Project Status
**In Progress (Day 1):** Repository scaffolded, Python environment configured, and project documentation logs initialized.

## Architecture & Repository Layout
```text
epl-match-predictor/
├── data/
│   ├── raw/          # Immutable historical match CSVs
│   └── processed/    # Leakage-safe feature tables
├── docs/             # Architecture notes, plots, and evaluation artifacts
├── src/              # Ingestion, feature engineering, training, and inference modules
├── tests/            # Data integrity and temporal leakage tests
├── DECISIONS.md      # Architecture Decision Records (ADRs)
├── JOURNAL.md        # Dated build, experimentation, and debugging log
└── requirements.txt  # Python dependencies
