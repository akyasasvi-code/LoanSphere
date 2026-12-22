# LoanSphere Master Data Dictionary
This document describes the raw/staging and relational model layers used in the LoanSphere synthetic loan-origination project.
## Documentation scope
- Raw/staging columns are documented from the actual source CSV headers.
- Model columns follow the schema definitions used in Part 06.
- Relationships are extracted from the model's foreign-key declarations.
- This documentation does not create or load data into a database.
## Modelling conventions
| Item | Convention |
|---|---|
| Raw/staging fields | Documented as STRING, nullable |
| Model fields | Use schema-defined data types and nullability |
| Primary and foreign keys | Identified in key definitions |
| Amount fields | INR where specified by the column definition |
| Missing values | Empty CSV fields may represent missing values |
| Data origin | Synthetic simulation records |
## Table inventory
| Table | Kind | Grain | Model rows available |
|---|---|---|---:|
| `dim_applicant` | dimension | One row per resolved person (primary borrower, promoter or co-applicant). Duplicate leads resolve to the same person. | Not found |
| `dim_lender` | dimension | One row per fictional bank / HFC / NBFC. Identity only; ALL policy lives in bre_policy_config. | Not found |
| `dim_channel_partner` | dimension | One row per fictional DSA / fintech / digital partner. | Not found |
| `dim_date` | dimension | One row per calendar date (optional in Tableau, which handles dates natively). | Not found |
| `bridge_application_applicant` | bridge | One row per applicant role in an application (primary, co-applicant). Holds the declared / OCR / verified income split. | Not found |
| `fact_loan_application` | fact | One row per UNIQUE loan application (duplicate leads are NOT separate applications; they live in fact_lead). | Not found |
| `fact_lead` | fact | One row per lead submission (every submission is preserved, incl. duplicates and direct leads). | Not found |
| `fact_application_events` | fact | One row per application x funnel stage (with entry time, exit time, TAT and rework). | Not found |
| `fact_documents` | fact | One row per document in the OCR/IDP checklist, with form vs OCR vs corrected values kept side by side. | Not found |
| `fact_bureau` | fact | One row per bureau enquiry (primary applicant; only where the Bureau stage was reached). | Not found |
| `fact_bank_statement` | fact | One row per housing application's Bank Statement Analyzer result (primary applicant). | Not found |
| `fact_housing_loan` | fact | One row per housing-loan application. Source values and standardised values are held in separate columns. | Not found |
| `fact_construction_project` | fact | One row per construction project. | Not found |
| `fact_construction_finance` | fact | One row per construction-finance application. Project cost lives only in fact_construction_project. | Not found |
| `fact_project_stage` | fact | One row per project milestone, with planned vs actual disbursement. | Not found |
| `bre_policy_config` | config | Rule-level BRE policy, flattened from config/bre_config.json (the JSON remains the editable source). | Not found |
| `bre_decision_results` | fact | One row per application x applicable lender evaluation. | Not found |
| `bre_rule_trace` | fact | One row per rule evaluated within a decision (PASS / FAIL / REDUCED / SKIPPED / INFO). | Not found |
| `fact_loan_offers` | fact | One row per offer generated (eligible decisions for applications that reached Offer-stage completion). | Not found |
| `fact_disbursement` | fact | One row per disbursement transaction (housing: one; construction finance: one per released tranche). | Not found |
| `fact_commission` | fact | One row per partner commission transaction (one per disbursement of a partner-originated application). | Not found |
| `data_quality_issue_log` | audit | One row per detected data-quality issue per record (long format), with observed values before and after remediation. | Not found |
| `source_reference_register` | audit | Provenance of every external reference or assumption used. | Not found |

## Relationships
| From table | From column | To table | To column | Nullable |
|---|---|---|---|---|
| `bridge_application_applicant` | `application_id` | `fact_loan_application` | `application_id` | No |
| `bridge_application_applicant` | `applicant_id` | `dim_applicant` | `applicant_id` | No |
| `fact_loan_application` | `primary_applicant_id` | `dim_applicant` | `applicant_id` | No |
| `fact_loan_application` | `originating_dsa_id` | `dim_channel_partner` | `dsa_id` | Yes |
| `fact_loan_application` | `selected_offer_id` | `fact_loan_offers` | `offer_id` | Yes |
| `fact_lead` | `application_id` | `fact_loan_application` | `application_id` | No |
| `fact_lead` | `applicant_id` | `dim_applicant` | `applicant_id` | No |
| `fact_lead` | `dsa_id` | `dim_channel_partner` | `dsa_id` | Yes |
| `fact_lead` | `duplicate_of_lead_id` | `fact_lead` | `lead_id` | Yes |
| `fact_application_events` | `application_id` | `fact_loan_application` | `application_id` | No |
| `fact_documents` | `application_id` | `fact_loan_application` | `application_id` | No |
| `fact_documents` | `applicant_id` | `dim_applicant` | `applicant_id` | No |
| `fact_bureau` | `application_id` | `fact_loan_application` | `application_id` | No |
| `fact_bureau` | `applicant_id` | `dim_applicant` | `applicant_id` | No |
| `fact_bank_statement` | `application_id` | `fact_loan_application` | `application_id` | No |
| `fact_bank_statement` | `applicant_id` | `dim_applicant` | `applicant_id` | No |
| `fact_housing_loan` | `application_id` | `fact_loan_application` | `application_id` | No |
| `fact_construction_project` | `application_id` | `fact_loan_application` | `application_id` | No |
| `fact_construction_finance` | `application_id` | `fact_loan_application` | `application_id` | No |
| `fact_construction_finance` | `project_id` | `fact_construction_project` | `project_id` | No |
| `fact_project_stage` | `project_id` | `fact_construction_project` | `project_id` | No |
| `fact_project_stage` | `application_id` | `fact_loan_application` | `application_id` | No |
| `bre_policy_config` | `lender_id` | `dim_lender` | `lender_id` | Yes |
| `bre_decision_results` | `application_id` | `fact_loan_application` | `application_id` | No |
| `bre_decision_results` | `lender_id` | `dim_lender` | `lender_id` | No |
| `bre_rule_trace` | `decision_id` | `bre_decision_results` | `decision_id` | No |
| `fact_loan_offers` | `application_id` | `fact_loan_application` | `application_id` | No |
| `fact_loan_offers` | `lender_id` | `dim_lender` | `lender_id` | No |
| `fact_loan_offers` | `decision_id` | `bre_decision_results` | `decision_id` | No |
| `fact_disbursement` | `application_id` | `fact_loan_application` | `application_id` | No |
| `fact_disbursement` | `lender_id` | `dim_lender` | `lender_id` | No |
| `fact_disbursement` | `project_stage_id` | `fact_project_stage` | `project_stage_id` | Yes |
| `fact_commission` | `application_id` | `fact_loan_application` | `application_id` | No |
| `fact_commission` | `dsa_id` | `dim_channel_partner` | `dsa_id` | No |
| `fact_commission` | `disbursement_id` | `fact_disbursement` | `disbursement_id` | No |

## Table and column definitions
### `dim_applicant`
**Kind:** dimension  
**Grain:** One row per resolved person (primary borrower, promoter or co-applicant). Duplicate leads resolve to the same person.  
Identity keys are stored hashed/masked so duplicates can be detected without exposing PAN/mobile.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `applicant_id` | STRING | No | PK | regex:^APL\d{6}$ | Unique person ID |
| `applicant_name` | STRING | Yes | :: text |  |  |
| `applicant_type` | STRING | No | :: category | Promoter = construction-finance borrower |  |
| `age` | INT64 | Yes | :: count | Age in years at application; NULL for co-applicants (not captured) |  |
| `date_of_birth` | DATE | Yes | :: date |  |  |
| `employment_type` | STRING | Yes | :: category | Standardised employment type; NULL for co-applicants |  |
| `city` | STRING | Yes | :: category |  |  |
| `state` | STRING | Yes | :: category |  |  |
| `pan_masked` | STRING | Yes | :: text | First 5 + last char of PAN; middle masked |  |
| `pan_hash` | STRING | Yes | :: text |  |  |
| `mobile_hash` | STRING | Yes | :: text |  |  |
| `pan_available` | BOOL | Yes | :: flag |  |  |
| `aadhaar_available` | BOOL | Yes | :: flag |  |  |
| `source_type` | STRING | No | :: category | Always SYNTHETIC |  |
| `created_at` | TIMESTAMP | No | :: ts |  |  |

### `dim_lender`
**Kind:** dimension  
**Grain:** One row per fictional bank / HFC / NBFC. Identity only; ALL policy lives in bre_policy_config.  
Illustrative lenders, not real institutions.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `lender_id` | STRING | No | PK | regex:^L\d{2}$ | Lender ID |
| `lender_name` | STRING | No | :: text |  |  |
| `lender_type` | STRING | No | :: category | Lender type |  |
| `supports_housing` | BOOL | No | :: flag |  |  |
| `supports_construction_finance` | BOOL | No | :: flag |  |  |
| `policy_note` | STRING | No | :: text |  |  |
| `source_type` | STRING | No | :: category | Always SYNTHETIC |  |
| `created_at` | TIMESTAMP | No | :: ts |  |  |

### `dim_channel_partner`
**Kind:** dimension  
**Grain:** One row per fictional DSA / fintech / digital partner.  
dsa_id values equal the partner_id used in the raw layer (P001...), preserving traceability.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `dsa_id` | STRING | No | PK | regex:^P\d{3}$ | Partner ID |
| `dsa_name` | STRING | No | :: text |  |  |
| `channel_type` | STRING | No | :: category | Aggregator in raw maps to Digital Partner |  |
| `city` | STRING | Yes | :: category |  |  |
| `tier` | STRING | No | :: category | Commission tier |  |
| `commission_rate_housing_pct` | NUMERIC | No | :: pct | Illustrative commission on disbursed housing amount |  |
| `commission_rate_cf_pct` | NUMERIC | No | :: pct | Illustrative commission on released CF tranches |  |
| `onboarding_date` | DATE | Yes | :: date |  |  |
| `partner_status` | STRING | No | :: category | Partner status |  |
| `source_type` | STRING | No | :: category | Always SYNTHETIC |  |
| `created_at` | TIMESTAMP | No | :: ts |  |  |

### `dim_date`
**Kind:** dimension  
**Grain:** One row per calendar date (optional in Tableau, which handles dates natively).  
Covers all application, event and CF milestone dates.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `date_key` | INT64 | No | PK | range:20000101-20991231 | YYYYMMDD |
| `calendar_date` | DATE | No | :: date |  |  |
| `year` | INT64 | No | :: count |  |  |
| `quarter` | INT64 | No | :: count | Calendar quarter |  |
| `month` | INT64 | No | :: count | Month number |  |
| `month_name` | STRING | No | :: category |  |  |
| `week_number` | INT64 | No | :: count | ISO week number |  |
| `day_name` | STRING | No | :: category |  |  |
| `is_weekend` | BOOL | No | :: flag |  |  |

### `bridge_application_applicant`
**Kind:** bridge  
**Grain:** One row per applicant role in an application (primary, co-applicant). Holds the declared / OCR / verified income split.  
Composite PK application_id + applicant_id.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `application_id` | STRING | No | PK+FK:fact_loan_application.application_id | :: Application |  |
| `applicant_id` | STRING | No | PK+FK:dim_applicant.applicant_id | :: Applicant |  |
| `applicant_role` | STRING | No | :: category | Role in the application |  |
| `declared_monthly_income_inr` | NUMERIC | Yes | :: amount_inr | Income stated on the form, normalised to monthly INR; NULL if not provided |  |
| `ocr_monthly_income_inr` | NUMERIC | Yes | :: amount_inr | Income extracted by OCR/IDP (monthly basis); NULL if not extracted |  |
| `verified_monthly_income_inr` | NUMERIC | Yes | :: amount_inr | Income after OCR-vs-form reconciliation; NULL if not verified |  |
| `income_used_in_bre_inr` | NUMERIC | Yes | :: amount_inr | Income actually passed to the BRE (co-applicant gap = 0) |  |
| `income_recon_status` | STRING | Yes | :: category | Outcome of income reconciliation (see remediation R10) |  |
| `income_share_pct` | NUMERIC | Yes | :: pct | Share of household income used in BRE |  |
| `data_gap_flag` | BOOL | No | :: flag |  |  |

### `fact_loan_application`
**Kind:** fact  
**Grain:** One row per UNIQUE loan application (duplicate leads are NOT separate applications; they live in fact_lead).  
Current status only; history is in fact_application_events.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `application_id` | STRING | No | PK | regex:^APP\d{6}$ | Application ID |
| `loan_type` | STRING | No | :: category | Product |  |
| `application_date` | DATE | No | :: date |  |  |
| `primary_applicant_id` | STRING | No | FK:dim_applicant.applicant_id | :: Primary applicant / promoter |  |
| `originating_dsa_id` | STRING | Yes | FK:dim_channel_partner.dsa_id | :: Partner that submitted the first lead; NULL for direct / unattributed |  |
| `source_channel` | STRING | No | :: category | Standardised channel (Unattributed = partner channel but no partner ID) |  |
| `source_system` | STRING | No | :: category | Derived from channel (Direct Digital split web/mobile by seeded draw) |  |
| `city` | STRING | No | :: category |  |  |
| `state` | STRING | No | :: category |  |  |
| `requested_amount_inr` | NUMERIC | Yes | :: amount_inr | Requested loan amount in INR; NULL only when the source unit could not be inferred (rule R03c) |  |
| `selected_offer_id` | STRING | Yes | FK:fact_loan_offers.offer_id | :: Offer taken forward (routed offer); NULL if no offer generated |  |
| `application_status` | STRING | No | :: category | Current status, re-derived from the event history (Lead and Eligible reserved, unused by simulation) |  |
| `application_status_source` | STRING | No | :: category | Status exactly as recorded by the source system (kept so the correction is visible; ~3% disagreed with the history) |  |
| `final_stage_passed` | STRING | No | :: category |  |  |
| `drop_stage` | STRING | Yes | :: category |  |  |
| `drop_reason` | STRING | Yes | :: text |  |  |
| `needs_manual_review` | BOOL | No | :: flag |  |  |
| `dq_issue_count` | INT64 | No | :: count | Number of data-quality flags on the record |  |
| `total_tat_days` | NUMERIC | Yes | :: number | Lead creation to last completed event |  |
| `anomaly_score` | NUMERIC | Yes | :: ratio | Isolation Forest anomaly score (higher = more unusual); NULL for duplicate leads |  |
| `is_statistical_outlier` | BOOL | No | :: flag |  |  |
| `source_type` | STRING | No | :: category | Always SYNTHETIC |  |
| `created_at` | TIMESTAMP | No | :: ts |  |  |
| `updated_at` | TIMESTAMP | No | :: ts |  |  |

### `fact_lead`
**Kind:** fact  
**Grain:** One row per lead submission (every submission is preserved, incl. duplicates and direct leads).  
Renamed from fact_dsa_lead and widened to all channels; dsa_id nullable.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `lead_id` | STRING | No | PK | regex:^LEAD\d{6}$ | Unique submission ID |
| `raw_application_id` | STRING | No | :: id | ID of the raw-layer row this submission came from |  |
| `application_id` | STRING | No | FK:fact_loan_application.application_id | :: Master application (duplicates point to the first lead's application) |  |
| `applicant_id` | STRING | No | FK:dim_applicant.applicant_id | :: Resolved applicant |  |
| `dsa_id` | STRING | Yes | FK:dim_channel_partner.dsa_id | :: Partner on THIS submission; may differ from the master (channel conflict) |  |
| `source_channel` | STRING | No | :: category | Standardised channel |  |
| `lead_date` | DATE | No | :: date |  |  |
| `lead_reference` | STRING | Yes | :: text |  |  |
| `lead_status` | STRING | No | :: category | Converted = application submitted; Duplicate = later lead for same borrower |  |
| `duplicate_flag` | BOOL | No | :: flag |  |  |
| `duplicate_of_lead_id` | STRING | Yes | FK:fact_lead.lead_id | :: First lead for this borrower |  |
| `channel_conflict` | BOOL | No | :: flag |  |  |
| `source_type` | STRING | No | :: category | Always SYNTHETIC |  |

### `fact_application_events`
**Kind:** fact  
**Grain:** One row per application x funnel stage (with entry time, exit time, TAT and rework).  
BSA and Underwriting are not simulated as separate stages; BRE evaluation + offer generation is the 'Offer' stage.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `event_id` | STRING | No | PK | regex:^EVT\d{7}$ | Event ID |
| `application_id` | STRING | No | FK:fact_loan_application.application_id | :: Application |  |
| `stage_name` | STRING | No | :: category | Funnel stage |  |
| `stage_entered_at` | TIMESTAMP | No | :: ts |  |  |
| `event_date` | TIMESTAMP | No | :: ts |  |  |
| `stage_status` | STRING | No | :: category | Stage outcome |  |
| `tat_hours` | NUMERIC | Yes | :: number | Stage turnaround time (base + rework) |  |
| `rework_hours` | NUMERIC | Yes | :: number | Part of TAT caused by data-quality / document rework |  |
| `exception_reason` | STRING | Yes | :: text |  |  |
| `exception_group` | STRING | Yes | :: category |  |  |
| `is_imputed` | BOOL | No | :: flag |  |  |
| `event_source` | STRING | No | :: category | Simulated LOS event |  |
| `source_type` | STRING | No | :: category | Always SYNTHETIC |  |

### `fact_documents`
**Kind:** fact  
**Grain:** One row per document in the OCR/IDP checklist, with form vs OCR vs corrected values kept side by side.  
Original (form_value) is never overwritten; corrected_value holds the approved fix.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `document_id` | STRING | No | PK | regex:^DOC\d{8}$ | Document ID |
| `application_id` | STRING | No | FK:fact_loan_application.application_id | :: Application |  |
| `applicant_id` | STRING | No | FK:dim_applicant.applicant_id | :: Applicant the document belongs to |  |
| `document_type` | STRING | No | :: category |  |  |
| `is_required` | BOOL | No | :: flag |  |  |
| `document_status` | STRING | No | :: category | Checklist status |  |
| `received_date` | DATE | Yes | :: date |  |  |
| `form_value` | STRING | Yes | :: text |  |  |
| `ocr_value` | STRING | Yes | :: text |  |  |
| `ocr_match_status` | STRING | No | :: category | Form vs OCR comparison |  |
| `verification_status` | STRING | No | :: category | Verification outcome |  |
| `mismatch_reason` | STRING | Yes | :: text |  |  |
| `corrected_value` | STRING | Yes | :: text |  |  |
| `correction_method` | STRING | Yes | :: category | How the correction was made |  |
| `idp_extracted` | BOOL | No | :: flag |  |  |
| `idp_confidence` | NUMERIC | Yes | :: ratio | IDP confidence |  |
| `is_blocking_gap` | BOOL | No | :: flag |  |  |

### `fact_bureau`
**Kind:** fact  
**Grain:** One row per bureau enquiry (primary applicant; only where the Bureau stage was reached).  
Bureau score is stored here once; no copies elsewhere.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `bureau_record_id` | STRING | No | PK | regex:^BUR\d{6}$ | Bureau record ID |
| `application_id` | STRING | No | FK:fact_loan_application.application_id | :: Application |  |
| `applicant_id` | STRING | No | FK:dim_applicant.applicant_id | :: Applicant |  |
| `bureau_score_raw` | INT64 | Yes | :: count |  |  |
| `bureau_score` | INT64 | Yes | :: count | Cleaned score; NULL for no history / invalid |  |
| `bureau_status` | STRING | No | :: category | Pull outcome |  |
| `report_date` | DATE | Yes | :: date |  |  |
| `enquiry_count` | INT64 | Yes | :: count |  |  |

### `fact_bank_statement`
**Kind:** fact  
**Grain:** One row per housing application's Bank Statement Analyzer result (primary applicant).  
monthly_obligation_inr is the declared existing EMI (proxy), not derived from statements.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `bsa_id` | STRING | No | PK | regex:^BSA\d{6}$ | BSA record ID |
| `application_id` | STRING | No | FK:fact_loan_application.application_id | :: Application |  |
| `applicant_id` | STRING | No | FK:dim_applicant.applicant_id | :: Applicant |  |
| `monthly_credit_inr` | NUMERIC | Yes | :: amount_inr | Average monthly credits |  |
| `monthly_obligation_inr` | NUMERIC | Yes | :: amount_inr | Declared existing EMI (proxy) |  |
| `average_balance_inr` | NUMERIC | Yes | :: amount_inr | Average EOD balance |  |
| `cheque_bounces_6m` | INT64 | Yes | :: count | Cheque bounces in last 6 months |  |
| `analysis_status` | STRING | No | :: category | BSA outcome |  |
| `bsa_exception` | STRING | Yes | :: text |  |  |

### `fact_housing_loan`
**Kind:** fact  
**Grain:** One row per housing-loan application. Source values and standardised values are held in separate columns.  
Standardised LTV / FOIR are computed in the clean layer, not trusted from the source.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `application_id` | STRING | No | PK+FK:fact_loan_application.application_id | :: Application |  |
| `property_value_inr` | NUMERIC | Yes | :: amount_inr | Property value, normalised to INR |  |
| `loan_amount_requested_inr` | NUMERIC | Yes | :: amount_inr | Requested loan, normalised to INR |  |
| `tenure_months` | INT64 | Yes | :: count | Requested tenure in months |  |
| `quoted_roi_pct` | NUMERIC | Yes | :: pct | ROI quoted to the customer, as percentage points |  |
| `existing_emi_inr` | NUMERIC | Yes | :: amount_inr | Existing monthly EMI obligations |  |
| `source_ltv_pct` | NUMERIC | Yes | :: pct |  |  |
| `source_foir_pct` | NUMERIC | Yes | :: pct |  |  |
| `ltv_pct` | NUMERIC | Yes | :: pct | Standardised LTV = loan / property value |  |
| `proposed_emi_ref_inr` | NUMERIC | Yes | :: amount_inr |  |  |
| `foir_ref_pct` | NUMERIC | Yes | :: pct |  |  |

### `fact_construction_project`
**Kind:** fact  
**Grain:** One row per construction project.  
project_name, project_type, completion_pct and current_stage are generated at model-build time (seed 11); they are not in the raw extract.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `project_id` | STRING | No | PK | regex:^PRJ\d{6}$ | Project ID |
| `application_id` | STRING | No | FK:fact_loan_application.application_id | :: Application |  |
| `project_name` | STRING | No | :: text |  |  |
| `city` | STRING | No | :: category |  |  |
| `project_cost_inr` | NUMERIC | Yes | :: amount_inr | Total project cost in INR |  |
| `project_duration_months` | INT64 | Yes | :: count | Planned construction duration |  |
| `project_type` | STRING | No | :: category | Project type |  |
| `current_stage` | STRING | No | :: category | Derived from completion_pct |  |
| `completion_pct` | NUMERIC | No | :: pct | Physical completion |  |

### `fact_construction_finance`
**Kind:** fact  
**Grain:** One row per construction-finance application. Project cost lives only in fact_construction_project.  
Removed duplicate project_cost_inr from the original draft.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `application_id` | STRING | No | PK+FK:fact_loan_application.application_id | :: Application |  |
| `project_id` | STRING | No | FK:fact_construction_project.project_id | :: Project |  |
| `promoter_equity_inr` | NUMERIC | Yes | :: amount_inr |  |  |
| `requested_finance_inr` | NUMERIC | Yes | :: amount_inr |  |  |
| `dscr` | NUMERIC | Yes | :: ratio | Debt service coverage ratio |  |
| `collateral_value_inr` | NUMERIC | Yes | :: amount_inr |  |  |
| `rera_status` | STRING | No | :: category | Applied maps to Pending; Not Applicable maps to Not Required |  |
| `rera_number` | STRING | Yes | :: text |  |  |
| `rera_verified` | BOOL | No | :: flag |  |  |
| `approval_status` | STRING | No | :: category | Statutory approvals (Partial added to original draft) |  |
| `promoter_equity_pct` | NUMERIC | Yes | :: pct | Equity / project cost |  |
| `ltc_pct` | NUMERIC | Yes | :: pct | Loan / project cost |  |
| `collateral_coverage_x` | NUMERIC | Yes | :: ratio |  |  |

### `fact_project_stage`
**Kind:** fact  
**Grain:** One row per project milestone, with planned vs actual disbursement.  
Actual disbursement is NULL until the application is disbursed.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `project_stage_id` | STRING | No | PK | regex:^PST\d{7}$ | Milestone ID |
| `project_id` | STRING | No | FK:fact_construction_project.project_id | :: Project |  |
| `application_id` | STRING | No | FK:fact_loan_application.application_id | :: Application |  |
| `stage_name` | STRING | No | :: category | Milestone |  |
| `stage_group` | STRING | No | :: category | Grouping used in the original draft |  |
| `planned_pct` | NUMERIC | No | :: pct | Share of the sanction planned for this milestone (rescaled to total 100) |  |
| `plan_basis` | STRING | No | :: category | Amount the plan is computed on |  |
| `planned_disbursement_inr` | NUMERIC | Yes | :: amount_inr |  |  |
| `actual_disbursement_inr` | NUMERIC | Yes | :: amount_inr |  |  |
| `due_date` | DATE | Yes | :: date |  |  |
| `stage_completion_pct` | NUMERIC | Yes | :: pct | 100 if released, 0 if scheduled, NULL if delayed (not simulated) |  |
| `stage_status` | STRING | No | :: category | Milestone status |  |
| `certification_status` | STRING | No | :: category | Milestone certification |  |

### `bre_policy_config`
**Kind:** config  
**Grain:** Rule-level BRE policy, flattened from config/bre_config.json (the JSON remains the editable source).  
One policy set only (no versioning). Supports slabs and pricing spreads, which one-row-per-lender cannot express.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `policy_row_id` | STRING | No | PK | regex:^PR\d{5}$ | Row ID |
| `policy_id` | STRING | No | :: id |  |  |
| `lender_id` | STRING | Yes | FK:dim_lender.lender_id | :: NULL for global rules |  |
| `loan_type` | STRING | Yes | :: category | NULL for global rules |  |
| `rule_code` | STRING | No | :: category |  |  |
| `parameter_name` | STRING | No | :: text |  |  |
| `slab_min` | NUMERIC | Yes | :: number |  |  |
| `slab_max` | NUMERIC | Yes | :: number |  |  |
| `parameter_value` | NUMERIC | Yes | :: number |  |  |
| `parameter_text` | STRING | Yes | :: text |  |  |
| `config_ref` | STRING | No | :: text |  |  |

### `bre_decision_results`
**Kind:** fact  
**Grain:** One row per application x applicable lender evaluation.  
evaluated_in_funnel = the application actually reached the Offer stage; FALSE rows are what-if evaluations.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `decision_id` | STRING | No | PK | regex:^DEC\d{7}$ | Decision ID |
| `application_id` | STRING | No | FK:fact_loan_application.application_id | :: Application |  |
| `lender_id` | STRING | No | FK:dim_lender.lender_id | :: Lender |  |
| `policy_id` | STRING | No | :: id |  |  |
| `loan_type` | STRING | No | :: category | Product |  |
| `evaluated_in_funnel` | BOOL | No | :: flag |  |  |
| `eligibility_status` | STRING | No | :: category | BRE outcome (Review not used) |  |
| `offer_type` | STRING | No | :: category | Full = >=99% of ask; Reduced = >= min fulfilment |  |
| `requested_amount_inr` | NUMERIC | Yes | :: amount_inr |  |  |
| `eligible_amount_inr` | NUMERIC | No | :: amount_inr |  |  |
| `fulfilment_pct` | NUMERIC | No | :: pct | Eligible / requested |  |
| `roi_pct` | NUMERIC | Yes | :: pct |  |  |
| `tenure_months` | INT64 | Yes | :: count |  |  |
| `emi_inr` | NUMERIC | Yes | :: amount_inr |  |  |
| `foir_pct` | NUMERIC | Yes | :: pct |  |  |
| `binding_constraint` | STRING | Yes | :: category | Constraint that limited the amount |  |
| `decision_reason` | STRING | No | :: category |  |  |
| `failed_rules` | STRING | Yes | :: text |  |  |
| `offer_rank` | INT64 | Yes | :: count |  |  |
| `is_routed` | BOOL | No | :: flag |  |  |
| `decision_timestamp` | TIMESTAMP | Yes | :: ts |  |  |

### `bre_rule_trace`
**Kind:** fact  
**Grain:** One row per rule evaluated within a decision (PASS / FAIL / REDUCED / SKIPPED / INFO).  
Makes every lender decision traceable to a configurable rule.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `trace_id` | STRING | No | PK | regex:^TRC\d{8}$ | Trace row ID |
| `decision_id` | STRING | No | FK:bre_decision_results.decision_id | :: Decision |  |
| `rule_seq` | INT64 | No | :: count |  |  |
| `rule_code` | STRING | No | :: category |  |  |
| `rule_result` | STRING | No | :: category | Rule outcome |  |
| `observed_value` | STRING | Yes | :: text |  |  |
| `threshold_value` | STRING | Yes | :: text |  |  |
| `config_ref` | STRING | Yes | :: text |  |  |
| `reject_code` | STRING | Yes | :: category |  |  |

### `fact_loan_offers`
**Kind:** fact  
**Grain:** One row per offer generated (eligible decisions for applications that reached Offer-stage completion).  
Simplification: the customer takes the routed (rank 1) offer.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `offer_id` | STRING | No | PK | regex:^OFR\d{7}$ | Offer ID |
| `application_id` | STRING | No | FK:fact_loan_application.application_id | :: Application |  |
| `lender_id` | STRING | No | FK:dim_lender.lender_id | :: Lender |  |
| `decision_id` | STRING | No | FK:bre_decision_results.decision_id | :: Decision behind the offer |  |
| `offered_amount_inr` | NUMERIC | No | :: amount_inr |  |  |
| `offered_roi_pct` | NUMERIC | No | :: pct |  |  |
| `offered_tenure_months` | INT64 | No | :: count |  |  |
| `estimated_emi_inr` | NUMERIC | Yes | :: amount_inr |  |  |
| `offer_rank` | INT64 | No | :: count | 1 = routed offer |  |
| `is_routed` | BOOL | No | :: flag |  |  |
| `offer_status` | STRING | No | :: category | Outcome of the offer |  |

### `fact_disbursement`
**Kind:** fact  
**Grain:** One row per disbursement transaction (housing: one; construction finance: one per released tranche).  
Failed / Reversed statuses are not simulated.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `disbursement_id` | STRING | No | PK | regex:^DSB\d{6}$ | Disbursement ID |
| `application_id` | STRING | No | FK:fact_loan_application.application_id | :: Application |  |
| `lender_id` | STRING | No | FK:dim_lender.lender_id | :: Disbursing lender |  |
| `project_stage_id` | STRING | Yes | FK:fact_project_stage.project_stage_id | :: Milestone released (CF only) |  |
| `disbursed_amount_inr` | NUMERIC | No | :: amount_inr | Transaction amount |  |
| `disbursement_date` | DATE | No | :: date |  |  |
| `disbursement_status` | STRING | No | :: category | Transaction status |  |

### `fact_commission`
**Kind:** fact  
**Grain:** One row per partner commission transaction (one per disbursement of a partner-originated application).  
Commission = partner rate x disbursed amount; Paid if disbursed more than 30 days before the snapshot.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `commission_id` | STRING | No | PK | regex:^COM\d{6}$ | Commission ID |
| `application_id` | STRING | No | FK:fact_loan_application.application_id | :: Application |  |
| `dsa_id` | STRING | No | FK:dim_channel_partner.dsa_id | :: Partner paid |  |
| `disbursement_id` | STRING | No | FK:fact_disbursement.disbursement_id | :: Disbursement earning the commission |  |
| `commission_basis_inr` | NUMERIC | No | :: amount_inr |  |  |
| `commission_rate_pct` | NUMERIC | No | :: pct | Rate applied |  |
| `commission_amount_inr` | NUMERIC | No | :: amount_inr |  |  |
| `commission_status` | STRING | No | :: category | Payout status |  |

### `data_quality_issue_log`
**Kind:** audit  
**Grain:** One row per detected data-quality issue per record (long format), with observed values before and after remediation.  
Raw rows are never changed; this log is the audit trail. record_id is the RAW-layer key.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `issue_id` | STRING | No | PK | regex:^DQI\d{7}$ | Issue ID |
| `rule_id` | STRING | No | :: id |  |  |
| `table_name` | STRING | No | :: category | Raw-layer table |  |
| `record_id` | STRING | No | :: text |  |  |
| `column_name` | STRING | Yes | :: text |  |  |
| `issue_type` | STRING | No | :: category |  |  |
| `handling` | STRING | No | :: category | AUTO = fixed by rule; FLAG = manual review; EXCLUDE = excluded from metrics |  |
| `observed_before` | STRING | Yes | :: text |  |  |
| `observed_after` | STRING | Yes | :: text |  |  |
| `remediation_status` | STRING | No | :: category | Current status |  |
| `detected_by` | STRING | No | :: category | Detector |  |

### `source_reference_register`
**Kind:** audit  
**Grain:** Provenance of every external reference or assumption used.  
No external dataset was ingested; entries state the basis honestly.

| Column | Type | Nullable | Key | Validation rule | Description |
|---|---|---|---|---|---|
| `source_id` | STRING | No | PK | regex:^S\d{2}$ | Source ID |
| `source_name` | STRING | No | :: text |  |  |
| `source_type` | STRING | No | :: category | Kind of source |  |
| `source_period` | STRING | Yes | :: text |  |  |
| `source_url` | STRING | Yes | :: text |  |  |
| `fields_used` | STRING | No | :: text |  |  |
| `limitations` | STRING | No | :: text |  |  |
| `retrieval_date` | DATE | Yes | :: date |  |  |
| `verification_note` | STRING | No | :: text |  |  |

## Raw/staging table definitions
- `stg_applications_raw` (`applications_raw.csv`): 42 columns. Application records as received from the simulated origination process.
- `stg_dsa_partners_raw` (`dsa_partners_raw.csv`): 9 columns. Channel partner and DSA master records as received.
- `stg_document_checklist_raw` (`document_checklist_raw.csv`): 7 columns. Document checklist and document-processing records as received.
- `stg_cf_stage_plan_raw` (`cf_stage_plan_raw.csv`): 4 columns. Construction-finance project stage plan records as received.
- `stg_journey_events_raw` (`journey_events_raw.csv`): 9 columns. Application lifecycle event records before journey remediation.
- `stg_application_status_raw` (`application_status_raw.csv`): 2 columns. Application status records before journey remediation.

## Interpretation and limitations
All applicants, lenders, channel partners, identifiers and financial records are fictional. The model and its documentation demonstrate data engineering, relational modelling and documentation techniques. They do not represent actual lending institution policies or real-world portfolio performance.
