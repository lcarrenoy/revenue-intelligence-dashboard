# revenue-intelligence-dashboard

> Revenue analytics platform: cohorts, churn, CAC/LTV, variance analysis. Advanced SQL (CTEs, window functions) in dbt. Looker as FAANG-standard presentation layer.

**Stack:** BigQuery · Snowflake · dbt · Looker · Power BI · SQL CTEs · Window Functions

**KPIs:** Looker LookML · dbt tested · CAC/LTV/Churn

---

## Problem Statement

<!-- Describe the business problem this project solves -->

## Architecture

```mermaid
flowchart TD
    subgraph Ingestion
        A[Data Sources] --> B[Raw Layer]
    end
    subgraph Processing
        B --> C[Transform / Model]
        C --> D[Output / Features]
    end
    subgraph Serving
        D --> E[API / Dashboard]
        E --> F[Monitoring]
    end
```

## Tech Decisions & Trade-offs

| Decision | Choice | Reason |
|----------|--------|--------|
|          |        |        |

## Results

| Metric | Value |
|--------|-------|
| KPI 1  | —     |
| KPI 2  | —     |

## How to Run

```bash
git clone https://github.com/lcarrenoy/revenue-intelligence-dashboard.git
cd revenue-intelligence-dashboard
uv sync
cp .env.example .env
uv run python src/main.py
```

---

*Part of [Luis Carreño's Portfolio](https://github.com/lcarrenoy) · AI Engineer · Financial Engineering · Score 9.8/10*
