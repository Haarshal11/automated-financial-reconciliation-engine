# Automated Bank-to-GL Financial Reconciliation Engine (Python + Excel)

## Executive Summary
* **Business Problem:** Manual month-end Bank Statement vs. General Ledger (GL) reconciliations in spreadsheets are slow and prone to missed breaks, duplicate postings, and unexplained variances.
* **Solution:** Built an automated Python (`pandas`, `numpy`, `openpyxl`) reconciliation pipeline that matches 1,000+ bank and GL transactions via outer joins, isolates 4 break categories, and exports an audit-ready, formatted 3-tab Excel workbook.
* **Control Outcome:** Achieved a **94.0% auto-match rate**, automatically flagged **70 exceptions** (25 amount mismatches, 20 timing differences, 15 unrecorded GL entries, and 10 duplicate GL postings), and proved a **0.00 unexplained variance** through an automated Reconciliation Control Bridge.

---

## Break Categories Automated
1. **Missing in GL:** Transactions present in the bank statement but unrecorded in the General Ledger *(Action: GL Ops — Pass Journal Entry)*.
2. **Amount Mismatch:** Matching transaction IDs with fee or data-entry discrepancies *(Action: Treasury / Fee Audit)*.
3. **Timing Difference:** Valid entries posted in the GL with a T+3 settlement lag *(Action: GL Ops — Monitor T+3)*.
4. **Duplicate in GL:** Identical transaction IDs booked twice in the ledger *(Action: GL Ops — Reverse Duplicate)*.

---

## Report Preview

### Executive Summary & Control Bridge
*Proves `Bank Movement − GL Movement` is 100% explained by identified breaks (`0.00` unexplained variance), with action-owner mapping and accounting formatting.*

![Executive Summary](recon_executive_summary.png)

### Exception Break Report
*Row-level audit trail of every mismatched, missing, delayed, and duplicate entry ready for operations sign-off.*

![Exception Break Report](recon_exception_report.png)

---

## How to Run
1. Install dependencies: `pip install pandas numpy openpyxl`
2. Run the script: `python reconciliation_engine.py`
3. The script generates `bank_statement.csv`, `general_ledger.csv`, and the formatted `Reconciliation_Report.xlsx` output.

## Repository Structure
* `reconciliation_engine.py` — End-to-end data simulation, outer-join reconciliation logic, and `openpyxl` Excel formatting script.
* `Reconciliation_Report.xlsx` — Sample 3-tab output (`Executive_Summary`, `Exception_Break_Report`, `Matched_Records`).
* `recon_executive_summary.png` — Screenshot of the Executive Summary & Control Bridge tab.
* `recon_exception_report.png` — Screenshot of the Exception Break Report tab.
