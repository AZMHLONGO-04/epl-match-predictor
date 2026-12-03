---

### 3. `DECISIONS.md`

```markdown
# Architecture & Modeling Decisions

This log records key technical, data, and modeling decisions made during development, including context, options considered, and trade-offs.

---

## ADR-001: Repository Structure and Separation of Data Stages
* **Date:** 2026-12-03
* **Status:** Accepted
* **Context:** Football match prediction pipelines are prone to silent data leakage and irreproducible preprocessing when raw data, feature scripts, and evaluation logic are mixed together.
* **Options Considered:**
  1. Single monolithic script or notebook handling data loading, cleaning, and modeling together.
  2. Modular `src/` pipeline separating `ingest`, `features`, `train`, and `predict`, backed by immutable `data/raw/` and derived `data/processed/` directories.
* **Decision:** Adopt the modular directory layout (`src/`, `data/raw/`, `data/processed/`, `tests/`, `docs/`).
* **Consequences:** Slightly more initial boilerplate, but ensures raw historical CSVs remain untouched and makes unit-testing temporal feature boundaries straightforward.

## ADR-002: Chronological Evaluation Strategy
* **Date:** 2026-12-03
* **Status:** Accepted
* **Context:** Standard random train/test splitting allows future fixtures within a season to inform rolling form or team strength estimates for earlier matches.
* **Options Considered:**
  1. Random K-fold cross-validation across all historical matches.
  2. Strict chronological splits (training on earlier seasons/matchweeks and validating on subsequent unseen fixtures).
* **Decision:** Enforce time-ordered splits for all validation and test benchmarks.
* **Consequences:** Validation metrics will be lower and more realistic than shuffled splits, accurately reflecting real-world pre-kickoff prediction performance.