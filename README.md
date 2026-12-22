# LoanSphere
## Synthetic Loan Origination, Data Quality & Portfolio Analytics

LoanSphere is an end-to-end analytics portfolio project that simulates a loan-origination lifecycle and analyses portfolio, lender, partner, and data-quality outcomes.

**All entities, applicants, policies, and outcomes are fictional simulation data.** The project is for learning and technical demonstration; it does not represent real lending decisions or actual financial-institution policies.

## Project workflow

| Part | Workstream |
|---|---|
| 01 | Synthetic Raw Data Generation |
| 02 | Data Cleaning & Remediation |
| 03 | Lender Policies & Business Rules Engine |
| 04 | Application Journey Simulation |
| 05 | Portfolio Analysis |
| 06 | Relational Model Construction |
| 07 | Data Dictionary Generation |
| 10 | Power BI Dashboard Development |

Parts 08 and 09 are intentionally omitted from this portfolio workflow.

## Technology

Python (pandas, NumPy, Matplotlib, Seaborn, SciPy, scikit-learn), CSV, Google Colab, and Microsoft Power BI Desktop.

## Planned Power BI pages

1. Executive Overview
2. Portfolio Analysis
3. Application Funnel
4. Lender Performance
5. Partner Performance
6. Data Quality Monitoring

## Repository contents

- `notebooks/`: reproducible development notebooks
- `schema/`: schema definition and data dictionary
- `documentation/`: project notes and validation summaries
- `presentations/`: stage walkthrough presentations
- `outputs/charts/`: selected analytical visuals
- `powerbi/`: report screenshots and, after review, the PBIX deliverable

Large applicant-level datasets, intermediate model tables, simulation ground-truth files, and the PBIX file are intentionally excluded from this public curated repository pending a separate review.

## Notebook references

The notebooks are also available in Google Colab:

- [Part 01 – Synthetic Raw Data Generation](https://colab.research.google.com/drive/1NJ_aslFAVNwCmFgJQA4eHzFio1Ak16z_?usp=sharing)
- [Part 02 – Data Cleaning and Remediation](https://colab.research.google.com/drive/12xL1jWG-oaTvcg06wNNf72PjiZLnSbAp?usp=sharing)
- [Part 03 – Lender Policies and BRE](https://colab.research.google.com/drive/1p3BhbZ5hy-Xd_y0Cnfm4rUleZabGb6H1?usp=sharing)
- [Part 04 – Application Journey Simulation](https://colab.research.google.com/drive/1cmYzuPNl-hfF4034QYeSApBdMcFqlX20?usp=sharing)
- [Part 05 – Portfolio Analysis](https://colab.research.google.com/drive/1VlVOkyTFsoXECvK4uf-HvqC6Ah2WbAEd?usp=sharing)
- [Part 06 – Relational Model Construction](https://colab.research.google.com/drive/1pphWAYIsz2maj8wHrnT8S7TyO6kduqm2?usp=sharing)
- [Part 07 – Data Dictionary Generation](https://colab.research.google.com/drive/1VIlmBfmrYFxbtotIzDOZof4tgAuLuGLO?usp=sharing)
- [Schema Definition](https://colab.research.google.com/drive/1pAML2v4044IovW2VOM0C5bgfRHJOkVTG?usp=sharing)

## Data handling

Do not commit credentials, personal information, private source files, or large intermediate datasets. Review sample data and notebook outputs before publishing. The repository is curated to showcase methodology and documentation without exposing full record-level extracts.

## Status

Parts 01–07 have been developed. Power BI dashboard development and final validation are in progress.
