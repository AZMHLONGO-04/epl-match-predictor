# Build & Experiment Journal

Dated engineering log tracking milestones, data discoveries, bugs encountered, and next steps.

---

## 2026-12-03 — Day 1: Repository Setup & Engineering Scaffolding
* **Goal:** Initialize the GitHub repository, configure Visual Studio 2022 Folder View, and establish documentation logs before writing pipeline code.
* **What Changed:**
  * Created public GitHub repository `epl-match-predictor` with Python `.gitignore`.
  * Scaffolded `data/raw/`, `data/processed/`, `docs/`, `src/`, and `tests/` directories.
  * Initialized `requirements.txt`, `README.md`, `DECISIONS.md`, and `JOURNAL.md`.
* **Issues & Notes:** Visual Studio 2022 Folder View *New Item* dialog initially showed "No items found" until switching template filters; resolved and created Markdown files directly in the root workspace.
* **Next Step (Day 2):** Configure the local `.venv` Python environment in Visual Studio 2022, install `requirements.txt`, and source multi-season historical Premier League match CSVs into `data/raw/`.