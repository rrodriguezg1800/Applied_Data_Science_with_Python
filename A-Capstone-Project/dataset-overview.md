# Telecom Dataset Overview

The capstone notebook expects two local CSV files representing an anonymized telecommunications customer dataset:

| File | Expected contents |
|---|---|
| `Client.csv` | Customer/account-level attributes |
| `Record.csv` | Usage, billing, and service-history attributes, including a churn outcome |

The supplied notes described the data as approximately 100,000 customer records with close to 100 fields. Treat those figures as approximate and verify the actual files before analysis.

## Known field examples

The original field notes describe examples such as:

- `churn`: a churn indicator associated with a stated observation window;
- `months`: time in service;
- `rev_Mean`, `mou_Mean`, and `totmrc_Mean`: revenue, usage, and recurring-charge summaries;
- `drop_vce_Mean` and `custcare_Mean`: call-quality and customer-support activity summaries;
- `eqpdays`: age of the current equipment; and
- `Customer_ID`: an identifier whose availability and join behavior should be checked.

Field definitions may be incomplete or ambiguous. Confirm types, units, missingness, key uniqueness, and observation windows from the actual files rather than assuming a definition from its name. Handle sensitive or demographic attributes carefully and document their use.

## Data access and responsible use

The files are intentionally not included in this repository. Their original source, license, and redistribution permissions have not been established here. Obtain them only from an authorized provider, review the terms and privacy obligations, and keep them local in the `telecom/` directory. Do not commit raw records, personal information, or derived data that could identify an individual.
