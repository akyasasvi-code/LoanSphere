# LoanSphere
## Synthetic Loan Origination, Data Quality & Portfolio Analytics

LoanSphere is an end-to-end analytics portfolio project that simulates a multi-lender loan origination ecosystem. It follows applications from partner sourcing and initial submission through data validation, lender eligibility assessment, offer generation, application journey tracking and disbursement. The project combines data engineering practices, business-rule simulation, data quality analysis, portfolio analytics and business intelligence reporting.

**Simulation disclaimer:** Applicants, partners, lenders, policies and outcomes are fictional. The project is intended for learning and technical demonstration; it does not represent real lending decisions, actual financial institutions or real lender policies.

## Business problem

A multi-lender loan origination process involves data arriving from different sourcing partners and moving through multiple operational stages. Inconsistent input records, duplicate submissions, incomplete documentation and varying lender eligibility criteria can make it difficult to maintain reliable reporting and understand portfolio performance.

LoanSphere models these challenges in a simulated environment and demonstrates how structured data preparation, validation, business rules and analytics can support operational monitoring and business decisions.

## Project objective

The objective is to build an end-to-end analytical view of a simulated loan origination process by:

- Generating interconnected loan application and partner datasets.
- Identifying and remediating data quality issues.
- Applying configurable lender eligibility and business rules.
- Simulating application lifecycle events and disbursement outcomes.
- Analysing portfolio, lender and sourcing-partner performance.
- Building a relational data model and documenting its structure.
- Presenting business metrics through Power BI dashboards.

## Project scope

| Workstream | Scope |
|---|---|
| 01 — Synthetic Raw Data Generation | Generate application, partner and supporting operational datasets. |
| 02 — Data Cleaning & Remediation | Profile records, identify data quality issues and apply remediation rules. |
| 03 — Lender Policies & Business Rules Engine | Evaluate application eligibility against configurable simulated lender policies. |
| 04 — Application Journey Simulation | Simulate application lifecycle events, stage progression and outcomes. |
| 05 — Portfolio Analysis | Prepare portfolio-level, lender-level and partner-level analytical outputs. |
| 06 — Relational Model Construction | Build and validate a relational model for the simulated loan ecosystem. |
| 07 — Data Dictionary Generation | Document table structures, fields, relationships and validation definitions. |
| 08 — Power BI Dashboard Development | Develop business reporting pages for executive, portfolio, funnel, lender and partner analysis. |

## Dataset overview

The project uses interconnected synthetic datasets designed to represent a multi-lender loan origination workflow.

| Component | Overview |
|---|---|
| Loan applications | 5,000 base applications across Housing and Construction Finance, with additional duplicate lead submissions introduced for data quality scenarios. |
| Sourcing partners | 20 simulated partners across DSA, Fintech and Aggregator channels. |
| Lenders | 6 fictional lending institutions with configurable eligibility policies. |
| Application journey | 8 lifecycle stages, from Lead Created through Disbursed. |
| Business rules | Configurable lender policy criteria and rule evaluation traces. |
| Relational model | 23 tables covering applications, applicants, lenders, partners, offers, events and related entities. |
| Data quality scenarios | Simulated duplicates and other controlled data defects used to test validation and remediation. |

All dataset counts and scenarios describe the generated simulation data and may change if the notebooks are rerun with different settings.

## Key business metrics

The analytical outputs and Power BI report focus on metrics such as:

- **Application volume:** total and unique applications, including product and channel breakdowns.
- **Application funnel:** stage-wise application counts, progression and drop-offs.
- **Approval and disbursement:** approval rate, disbursement rate and disbursed application volume.
- **Disbursement value:** total amount disbursed and comparisons across lenders and products.
- **Turnaround time:** average recorded time to disbursement and stage-level turnaround analysis.
- **Lender performance:** applications evaluated, eligibility rate, offered interest rates and disbursement outcomes.
- **Partner performance:** partner conversion, sourcing quality and partner-level risk indicators.
- **Data quality:** defect categories, rule-level issues and the impact of data quality flags.

Metric definitions should be interpreted in the context of the synthetic data and the calculation logic in the analytical outputs.

## Architecture and workflow

The project follows a staged workflow from data generation to business reporting:

```text
Synthetic Source Data
        |
        v
Data Cleaning & Remediation
        |
        v
Lender Policies & Business Rules Engine
        |
        v
Application Journey Simulation
        |
        v
Portfolio Analysis & Analytical Extracts
        |
        v
Relational Model & Data Dictionary
        |
        v
Power BI Business Reporting
```

### Power BI report pages

1. Executive Overview
2. Portfolio Analysis
3. Application Funnel
4. Lender Performance
5. Partner Performance

## Technology

- **Programming and analysis:** Python, pandas, NumPy
- **Visualisation and statistics:** Matplotlib, Seaborn, SciPy
- **Machine learning library exposure:** scikit-learn
- **Development environment:** Google Colab, Jupyter Notebook
- **Data formats:** CSV, JSON
- **Business intelligence:** Microsoft Power BI Desktop

## How to run the project

The project notebooks are available in Google Colab. Use the following order to follow the development workflow:

1. Open the Part 01 notebook and run the synthetic data generation workflow.
2. Run Part 02 to clean and remediate the generated source data.
3. Run Part 03 to configure and evaluate the simulated lender business rules.
4. Run Part 04 to simulate application journey events and outcomes.
5. Run Part 05 to generate portfolio analysis outputs and analytical extracts.
6. Run Part 06 to construct and validate the relational model.
7. Run Part 07 to generate the data dictionary and relationship documentation.
8. Open the Power BI report in Power BI Desktop and connect or refresh the required project extracts as configured in the report.

**Environment:** The notebooks are designed for Google Colab. Install or import the libraries specified in each notebook. Run the notebooks in sequence so that the required input files are generated before downstream stages are executed. If running locally, update file paths to match your local project directory.

## Skills demonstrated

- Python-based data preparation and analysis
- Pandas and NumPy for data manipulation
- Data profiling, validation and quality remediation
- Business rules and eligibility logic
- Synthetic data generation and simulation
- Exploratory data analysis and statistical analysis
- Portfolio and operational KPI development
- Relational data modelling and data dictionary documentation
- Power BI reporting and dashboard development
- Translating operational scenarios into business metrics and insights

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

The datasets, applicant profiles, lenders, partners, policies and outcomes are synthetic. Ground-truth files contain simulation reference information used to assess generated data and remediation logic. Lender rules are illustrative simulation assumptions.
