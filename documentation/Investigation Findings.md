# Employee Flows | Investigation Findings

## Workforce findings

No workforce findings have been established. The setup reviewed documentation. No underlying employee records or aggregate results were queried or reconciled for this investigation.

## Evidence reviewed and gaps

| Evidence | What it supports | Interpretation limit and follow-up |
|---|---|---|
| [Investigation Brief](<Employee Flows Investigation Brief.md>) | Original business questions and proposed analyses. The [Decision Log](<Decision Log.md>) records current scope. | Test source access, completeness and population against [BL-001](Backlog.md#bl-001). |
| [Canonical dictionary](<../../HR_Data_Dictionary/documentation/HR Data and Metrics Dictionary.md>) | Shared business meanings and confirmation status, including the permanent new-hire retention calculation and the Business Unit privacy rule. | Check the scope of each entry and resolve the project choices in the [Decision Log](<Decision Log.md#open-decisions>). |
| [HR Metrics Dictionary Mapping](<../../SM_HR_Metrics_Model/documentation/HR Metrics Dictionary Mapping.md>) | Documented mappings and Actuals grain of Month × Business Unit × Gender. | Reconcile the values needed for each analysis using the [BL-002 specification](Backlog.md#bl-002). Validate the separate Country staging and model through [BL-004](Backlog.md#bl-004) and [BL-005](Backlog.md#bl-005). Detailed analyses may require employment spells or other worker-level records. |
| [Measure Library comparison checks](<../../SM_HR_Metrics_Model/documentation/Measure Library.md#comparison-validation-coverage>) | The model owner records Full Business comparison checks involving January and February 2022 and selector checks through an October 2026 Actuals horizon. | These are scoped historical checks. Continuous coverage per metric and the latest complete period for this investigation are open in [BL-001](Backlog.md#bl-001). |

## Finding record

Use one record per validated aggregate finding and link to reproducible evidence at the appropriate access level. Record evidence gaps and hypotheses as follow-up work.

| Field | What to record |
|---|---|
| Finding ID and observation | Stable ID and the quantified pattern, with counts, relevant denominators and rates. |
| Reporting period | Label the event interval, snapshot date or qualifying period, including duration and completeness where relevant. |
| Population and scope | Eligible population, exclusions, reporting level, assignment rule and privacy treatment. |
| Comparison | Comparator population or period, its components, and any changes in scope or coverage. |
| Source and validation | Evidence link, source model or analysis dataset and version, query or filter selections needed to reproduce the result, calculation reference, reconciliation result and verification date. |
| Interpretation limits | Missingness, comparability, suppression, confounders and evidence for or against any proposed driver. |
| Follow-up | Backlog link, evidence or decision needed and responsible role. Record any strategy or goal-setting implication for discussion. |

For credible driver analysis, use corroborating evidence such as workforce plans, known organisational changes, exit feedback or onboarding feedback. Recorded exit reasons describe reported categories and may provide leads for further inquiry.
