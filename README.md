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
| 08 | Power BI Dashboard Development |

## Technology

Python (pandas, NumPy, Matplotlib, Seaborn, SciPy, scikit-learn), CSV, Google Colab, and Microsoft Power BI Desktop.

## Power BI report pages

1. Executive Overview
2. Portfolio Analysis
3. Application Funnel
4. Lender Performance
5. Partner Performance

## Repository structure

The repository is organised by project workstream. The following tree lists the project files and their exact filenames.

```text
LoanSphere/
├── README.md
├── .gitignore
│
├── Charts/
│   ├── 01_funnel_by_product.png
│   ├── 02_dq_defects_by_rule.png
│   ├── 03_partner_issue_heatmap.png
│   ├── 04_lender_reject_heatmap.png
│   ├── 05_lender_comparison.png
│   ├── 06_distributions.png
│   ├── 07_tat_manual_review.png
│   └── 08_partner_segments.png
│
├── Code/
│   ├── LoanSphere_Part_01_Synthetic_Raw_Data_Generation.ipynb
│   ├── LoanSphere_Part_02_Data_Cleaning_and_Remediation.ipynb
│   ├── LoanSphere_Part_03_Lender_Policies_and_BRE.ipynb
│   ├── LoanSphere_Part_04_Application_Journey_Simulation.ipynb
│   ├── LoanSphere_Part_05_Portfolio_Analysis.ipynb
│   ├── LoanSphere_Part_06_Relational_Model_Construction.ipynb
│   ├── LoanSphere_Part_07_Data_Dictionary_Generation.ipynb
│   └── LoanSphere_schema_def.ipynb
│
├── Config/
│   └── bre_config.json
│
├── Data/
│   ├── raw/
│   │   ├── applications_raw.csv
│   │   ├── application_status_raw.csv
│   │   ├── cf_stage_plan_raw.csv
│   │   ├── document_checklist_raw.csv
│   │   ├── dsa_partners_raw.csv
│   │   └── journey_events_raw.csv
│   │
│   ├── clean/
│   │   ├── applications_clean.csv
│   │   ├── application_outcomes.csv
│   │   ├── application_status_clean.csv
│   │   ├── bre_rule_trace.csv
│   │   ├── cf_stage_disbursement.csv
│   │   ├── cf_stage_plan_clean.csv
│   │   ├── document_checklist_clean.csv
│   │   ├── dq_log.csv
│   │   ├── dsa_partners_clean.csv
│   │   ├── journey_events_clean.csv
│   │   ├── journey_issue_records.csv
│   │   ├── offers.csv
│   │   └── Part 02 dq_log.csv
│   │
│   └── ground_truth/
│       ├── injected_duplicate_leads_SIMULATION_TRUTH.csv
│       └── partner_error_propensity_SIMULATION_PARAM.csv
│
├── Docs/
│   ├── dq_reconciliation.csv
│   ├── insights_summary.json
│   ├── model_validation_report.csv
│   └── remediation_accuracy.csv
│
├── LoanSphere_PowerBI.pbix
│
├── Model/
│   ├── bre_decision_results.csv
│   ├── bre_policy_config.csv
│   ├── bre_rule_trace.csv
│   ├── bridge_application_applicant.csv
│   ├── data_quality_issue_log.csv
│   ├── dim_applicant.csv
│   ├── dim_channel_partner.csv
│   ├── dim_date.csv
│   ├── dim_lender.csv
│   ├── fact_application_events.csv
│   ├── fact_bank_statement.csv
│   ├── fact_bureau.csv
│   ├── fact_commission.csv
│   ├── fact_construction_finance.csv
│   ├── fact_construction_project.csv
│   ├── fact_disbursement.csv
│   ├── fact_documents.csv
│   ├── fact_housing_loan.csv
│   ├── fact_lead.csv
│   ├── fact_loan_application.csv
│   ├── fact_loan_offers.csv
│   ├── fact_project_stage.csv
│   └── source_reference_register.csv
│
├── PPT/
│   ├── LoanSphere_Part_01_End_to_End_Code_Walkthrough.pptx
│   ├── LoanSphere_Part_02_End_to_End_Code_Walkthrough.pptx
│   ├── LoanSphere_Part_03_End_to_End_Code_Walkthrough.pptx
│   ├── LoanSphere_Part_04_End_to_End_Code_Walkthrough.pptx
│   ├── LoanSphere_Part_05_Portfolio_Analysis_End_to_End_Walkthrough.pptx
│   ├── LoanSphere_Part_06_End_to_End_Code_Walkthrough.pptx
│   └── LoanSphere_Part_07_End_to_End_Code_Walkthrough.pptx
│
├── schema/
│   ├── loansphere_data_dictionary.csv
│   ├── LOANSPHERE_DATA_DICTIONARY.md
│   └── relationships.csv
│
└── Tableau_Extract/
    ├── applications_final.csv
    ├── cf_stage_disbursement.csv
    ├── channel_summary.csv
    ├── document_checklist.csv
    ├── dq_flag_impact.csv
    ├── dq_log.csv
    ├── funnel_events.csv
    ├── lender_summary.csv
    ├── offers.csv
    ├── partners.csv
    ├── partner_scorecard.csv
    └── statistical_tests.csv
```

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

## Data and simulation notes

The datasets, applicant profiles, lenders, partners, policies, and outcomes are synthetic. Ground-truth files contain simulation reference information used to assess generated data and remediation logic. Lender rules are illustrative simulation assumptions.

## Project status

Parts 01–07 have been developed. Power BI dashboard development and final validation are in progress.
