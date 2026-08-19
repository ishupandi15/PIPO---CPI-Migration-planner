# PI/PO → CPI Migration Planner

A lightweight portfolio project for analyzing **SAP PI/PO integration inventories** and preparing interfaces for migration to **SAP Integration Suite / CPI**.

Upload a CSV or Excel file, generate a migration plan, review deterministic risk scores, and prioritize interfaces into migration waves.

> **Portfolio note:** The built-in sample data is fully synthetic. This public version does not contain employer-specific systems, project data, environment IDs, endpoints, or internal architecture information.

## Key Features

- CSV and XLSX upload
- Flexible / fuzzy column matching
- Deterministic 8-factor risk scoring
- Low, Medium, and High risk classification
- Wave 1, Wave 2, and Deep Review prioritization
- Interactive system/platform dashboard
- Migration effort estimates
- Suggested interface and mapping names
- Jira-ready migration summaries
- Migration test checklists
- Search and filtering
- CSV and JSON export

## Risk Scoring

Each interface is evaluated using 8 factors:

```text
Risk Score =
  Size                    0–2
+ Connector Complexity    0–2
+ Message Volume          0–2
+ External Systems        0–1
+ Business Weight         0–2
+ Transformation / Delta  0–1
+ Missing Fields          0–2
+ Category Impact         0–1
```

Maximum score: **13**

| Score | Risk |
|---|---|
| 0–3 | Low |
| 4–6 | Medium |
| 7–13 | High |

The score breakdown is displayed for each interface so the result is easy to review and explain.

## Migration Waves

| Wave | General Rule | Purpose |
|---|---|---|
| **Wave 1** | Low risk, no critical missing fields, XS/S/M | Quick-win candidates |
| **Wave 2** | Standard migration effort | Main migration workload |
| **Deep Review** | High risk or 2+ critical missing fields | Architecture / specialized review |

## Smart Upload

The planner does not require one exact spreadsheet layout. It recognizes common variations such as:

```text
Integration Scenario / Interface Name / Name
Sender / Source / Source System
Receiver / Target / Target System
Adapter / Connector / Protocol
Message Volume / Volume / Message Count
Business Weight / Priority / Criticality
```

## Example Workflow

```text
Upload CSV / XLSX
      ↓
Map available columns
      ↓
Calculate risk scores
      ↓
Assign migration waves
      ↓
Review dashboard and interface details
      ↓
Export CSV / JSON
```

## Technology

- HTML
- CSS
- Vanilla JavaScript
- SheetJS for Excel parsing
- SVG-based visualizations

The scoring and analysis run in the browser. No application backend or database is required.

## Getting Started

1. Open `index.html` in a modern browser.
2. Upload your own sanitized CSV/XLSX file or use the built-in synthetic sample data.
3. Click **Generate migration plan**.
4. Review risk, wave, effort, and score breakdowns.
5. Export the results as CSV or JSON.

## Public Sample Data

`sample-data.csv` contains synthetic integration examples using public platform/product names. It is included only to demonstrate how the planner works.

## Disclaimer

This project is a **migration-planning prototype and portfolio demonstration**. The scoring model is intended to support prioritization and discussion; it does not replace architecture, security, business, or production-readiness review.
