# Floor Inventory Validation Platform

### Retail Inventory Verification & Operational Decision Support

<p align="center">
  <img src="assets/readme/hero_image.jpg" alt="Floor Inventory Validation Platform" width="780">
</p>

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
[![Streamlit](https://img.shields.io/badge/Streamlit-Live-FF4B4B?logo=streamlit&logoColor=white)](https://pos-option-count-app-yryunnktg2cxgfm3bh6ysf.streamlit.app/)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-150458?logo=pandas)
![Status](https://img.shields.io/badge/Status-Deployed-success)

**[Live Application & Sample Preview](https://pos-option-count-app-yryunnktg2cxgfm3bh6ysf.streamlit.app/)** · [Application Source](app.py) · [Reconciliation Engine](report_generator.py)

A product can be available in the stockroom yet absent from the sales floor — a potential missed selling opportunity.

Developed from my experience in retail visual merchandising, the **Floor Inventory Validation Platform** automates the POS Option Count audit by reconciling expected merchandise with physical barcode scans. It turns a labor-intensive verification exercise into a structured exception report, helping store teams identify missing styles, review unexpected merchandise and prioritize corrective actions.

## Project Snapshot

- **Validation time:** ~5 hours → ~30 minutes
- **Time reduction:** approximately 90% in my floor verification workflow
- **Inputs:** POS Option Count, floor barcode scans, Jesta product mapping
- **Outputs:** in-app operational dashboard and formatted Excel report
- **Deployment:** Streamlit Community Cloud

---

## The Business Challenge

Retail merchandising teams need to ensure that the intended assortment is represented on the sales floor. Manually comparing hundreds of expected styles against physical scans is repetitive and makes it difficult to distinguish meaningful execution gaps from scanning or data-quality issues.

The important question is not simply how much inventory a store has. It is **whether the merchandise expected to be displayed is actually represented on the floor, and which discrepancies should be investigated first**.

## From Scans to Store Actions

<p align="center">
  <img src="assets/readme/architecture_illustration.png" alt="Conceptual architecture: POS, barcode mapping and floor scans feed the validation engine and operational reporting" width="760">
</p>

*Conceptual illustration of the input-to-report workflow. The current application provides an in-app summary and Excel export; historical trend dashboards are a future enhancement.*

1. **Capture** — scan merchandise on the floor using a barcode scanner, then upload an Excel scan list or paste barcodes directly from a phone or notes app.
2. **Map** — reconcile barcode identifiers with vendor style codes using a Jesta mapping CSV. Multiple barcodes for a style are consolidated into one scanned product option.
3. **Compare** — identify expected styles found on the floor, expected styles not scanned and scanned styles absent from the POS expectation list. Flag duplicate scans and unmapped barcodes.
4. **Prioritize** — rank the highest-stock missing records for follow-up (up to 50 entries), using available quantity on hand as the prioritization signal.
5. **Act** — review the summary and export the item-level report so the team can investigate exceptions, replenish displays or correct assortment execution.

This is an option-level floor execution audit, not a unit-by-unit stock count. Results depend on the completeness of the physical scan and accuracy of the POS report and barcode mapping; a missing scan is a signal to investigate, not proof that an item is physically absent.

## Application Walkthrough

### Guided Input

The application accepts an XLSX POS report, a pasted barcode list or XLSX floor-scan file, and either the configured default mapping or an authorized replacement CSV.

<p align="center"><img src="assets/readme/Upload_Inventory_App.png" alt="Guided input interface for POS report, floor scans and barcode mapping" width="650"></p>

### Executive Summary & Priority Actions

Open the **Preview Example** tab in the [live application](https://pos-option-count-app-yryunnktg2cxgfm3bh6ysf.streamlit.app/) to explore the dashboard without uploading company files. The built-in example uses sample data:

<p align="center"><img src="assets/readme/inventory_sample_preview.jpg" alt="Sample dashboard: 542 expected styles, 511 scanned, 31 missing, 94.3% completion and priority missing products" width="720"></p>

Completion is calculated as unique expected styles found divided by unique expected styles in the POS report. Unexpected styles are tracked separately.

### Operational Action Report

The reconciliation engine assigns one of three statuses to each product record, with a corresponding operational action:

| Result | Recommended follow-up |
|---|---|
| Expected & found | No corrective action |
| Expected but not scanned | Verify floor placement, replenish or correct assortment execution |
| Scanned but not expected | Review placement or POS expectation |

The Excel workbook includes seven sheets: executive summary, priority missing, missing by department, missing by brand, unexpected by brand, unexpected by department and the full POS-versus-Floor report. Filters and status formatting make the output easy to review and hand over to the store team.

---

## Technical Implementation

- **[app.py](app.py)** — Streamlit interface, input validation, barcode-list preparation, mapping retrieval, report preview and Excel download.
- **[report_generator.py](report_generator.py)** — input schema checks, barcode-to-style reconciliation, deduplication, exception classification, KPI calculations, stock-on-hand ranking and multi-sheet Excel export.
- **Technology stack:** Python, Streamlit, Pandas, OpenPyXL, XlsxWriter and gdown.

### Input Requirements

| Input | Expected format |
|---|---|
| POS Option Count | XLSX, sheet named Master, headers on row 3, including VENDOR_STYLE_NO; QTY_ON_HAND supports priority ranking |
| Floor scan | XLSX with barcodes in the first column, or one numeric barcode per line (8, 12, 13 or 14 digits) when pasted |
| Jesta mapping | CSV with BAR_CODE_ID and VENDOR_STYLE_CODE; brand and description fields enrich reporting |

The application is designed for these specific export schemas; it does not query a live POS system. The configured mapping is loaded separately from the repository. Use only authorized data and mapping files. For exploration, use the sample preview instead of uploading operational records to the public deployment.

## Run Locally

```bash
git clone https://github.com/DiazIturbe/pos-option-count-app.git
cd pos-option-count-app
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

The activation command above is for macOS and Linux. The example preview requires no company files. To generate a report, supply compatible authorized inputs and either an available configured mapping or a replacement CSV.

## Repository Structure

```text
📁 assets/
├── 📁 readme/              Documentation visuals
└── 📄 hero_image.jpg      Application background
📁 .devcontainer/          Development environment configuration
📄 app.py                   Streamlit application
📄 report_generator.py      Validation and reporting engine
📄 requirements.txt         Python dependencies
📄 hero_image.jpg           Additional image asset
📄 .gitignore
📄 README.md
```

## Roadmap

- Synthetic test datasets and automated reconciliation tests
- Historical floor-execution trends and recurring exception analysis
- Multi-store comparisons and regional reporting
- Expanded priority logic using commercial metrics and merchandising context
- Additional report export formats and integrations

---

## Author

**Diego Díaz Iturbe**

Business Transformation · Data & Analytics · Digital Innovation

[Portfolio](https://impactomex.wixsite.com/eportfolio) · [LinkedIn](https://www.linkedin.com/in/diaziturbe/)
