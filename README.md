# H1 2026 Student Accommodation Finance: supporting data

Study identifier: **SAF-H1-2026**. Published 12 September 2026. Activity window: 1 January–30 June 2026; evidence cutoff: 12 September 2026.

These are supporting files for the [H1 report](https://studentaccommodationfinance.co.uk/insights/h1-2026-student-accommodation-finance-report/), also archived at [Zenodo DOI 10.5281/zenodo.22733171](https://doi.org/10.5281/zenodo.22733171). This package represents the same study. Cite the original report and relevant underlying sources when using its evidence.

Report author: [Matt Lenzie, ORCID 0009-0007-6950-7669](https://orcid.org/0009-0007-6950-7669). This author-maintained record lists the existing report DOI and Student Accommodation Finance affiliation.

## Files and reading order

1. `methodology.md`: read first for population definitions, screening, dates, source attribution and exclusions.
2. `chart-data.csv`: 64 chart observations. UTF-8 with a byte-order mark; values retain their original units, currency symbols and rounding labels.
3. `database-evidence.json`: aggregate Companies House, planning and residential sold-price evidence, source vintages and verification hashes.

The three source files are copied byte-for-byte from the published release. This repository guide was adapted on 25 September 2026. The release is fixed; later evidence should be published as a separately identified update.

## Chart CSV dictionary

| Field | Meaning |
| --- | --- |
| `exhibit` | Exhibit identifier within the report. |
| `title` | Report exhibit title. |
| `row` | Category, period or scenario label. |
| `measure` | Metric or series label; interpret alongside the row. |
| `value` | Published display value, stored as text with units and rounding where applicable. |
| `scope_note` | Coverage and interpretation limitations that must accompany the observation. |

Do not sum mixed units or silently convert rounded investment values into precise amounts. A missing record or an unpublished counterparty is not a zero.

## JSON sections

`reportPeriod` and `compilationDate` define time coverage. `companiesHouse` describes screened charge instruments and their monthly/quarterly counts. `planning` records the observed application cohort and classifications. `sold` provides postal-town aggregates and the source vintage. `verification` contains hashes from the original publication workflow. `publicationScope` explains the aggregate-only release. These hashes are provenance information; their presence does not mean an independent reviewer accessed the private ledgers.

## Interpretation limits

- Residential sold evidence: 19,871 observed general residential transactions across eight exact postal towns. No student-property flag or PBSA valuation inference.
- Financing evidence: six selected announcements totalling £142.7m. Announcement amounts do not establish drawn lending, national market coverage or lender market shares.
- Charge evidence: 124 instruments across 57 screened companies. Instruments, companies and financing facilities are different units.
- Planning evidence: 116 observed H1-received records. Applications do not establish approvals, starts or net new beds.
- Private deal identities, record-level references and matching ledgers are not part of this public package. No synthetic transaction rows have been added.

## Reproduce the public-file checks

Run `python3 validate.py` with Python 3.9 or later. No packages or network access are needed. The script checks the source-file hashes, CSV structure and row count, H1 date coverage, charge totals, planning classification totals and postal-town sales totals. It prints a JSON result and exits with an error if a check fails.

These are checks of the published aggregates, not a recreation or independent audit of the private transaction extraction. Source hashes in `source-manifest.json` identify the frozen public release. `validate.py` was added for this repository; it is not the original extraction code.

For citation, use the associated report identified in `CITATION.cff`. Its Zenodo DOI identifies that report, not a new GitHub dataset DOI.

## Find the cited sources

Use the [H1 source register](https://airtable.com/appa4YdURfBffO3Zp/shrPh8xEHnCNy1SEF) to filter the report's 19 references by evidence family and open each original source beside the report section that uses it. It keeps the cited dates, observation periods and limits on interpretation together. The register is compiled from the same SAF-H1-2026 edition; its November link checks establish availability, not an independent audit of historical claims.

## Follow the evidence into a worked example

For a narrow, checked import that preserves display values and scope notes, use the [GitBook data reference](https://construction-capital.gitbook.io/student-accommodation-finance-data-reference). For the difference between activity dates and evidence publication, read the [date explainer](https://telegra.ph/Why-an-H1-finance-report-can-use-evidence-published-after-June-10-30).

The [Posit June-exclusion diagnostic](https://01a19b9d-0dff-28f1-f6ef-52427eb0117d.share.connect.posit.cloud/) uses these unchanged aggregates to examine town counts and shares. It is not a registration-lag correction or a recalculation of sale-price medians. The separate [refinance explorer](https://saf-h1-2026-refinance-explorer.streamlit.app/) illustrates valuation assumptions; it adds no observed lending data.

Use the [H1 research navigation guide](https://sites.google.com/view/saf-h1-2026-research-guide/home) to choose a reading copy, presentation or analytical resource. These companions share authorship and source evidence with SAF-H1-2026; they do not provide independent corroboration or new reuse rights.

Use the [Colab median aggregation notebook](https://colab.research.google.com/github/mattylll/saf-h1-2026-student-accommodation-finance-data/blob/main/notebooks/median-aggregation.ipynb) to see why count-weighting town medians cannot recover a pooled median. It preserves the real town summaries and separates two unitless teaching examples from the source records. The [notebook source](notebooks/median-aggregation.ipynb) includes tested, saved outputs.

The [student HMO comparable-sales guide](https://buttondown.com/studentaccommodationfinance/archive/buying-a-student-hmo-which-sold-prices-should-you/) compares all-residential and terraced medians and sample counts across the eight postal towns, then gives a six-item checklist for selecting property-level comparables. These are the same frozen general residential aggregates, not identified HMO transactions or a property valuation.

The [H1 student accommodation refinancing analysis](https://studentaccommodationfinance.wordpress.com/) explains the investment slowdown, selected financing activity and the effect of lower income and valuation on refinancing proceeds, with a worked repayment-gap example.

The [refurbishment income briefing](https://sway.cloud.microsoft/IgQ9XuyE9HgbyQCq) works backwards from the intended refinance to the annual net operating income needed to repay existing debt and further borrowing for works. Its scenarios are illustrative extensions of the report, not observed lending terms.

The [development loan net-proceeds note](https://hackmd.io/@qqppbi21S2-pW8pRex5ZzQ/BJyYkZy1me) calculates initial cash within a fixed repayment ceiling after a financed fee and monthly rolled-up interest. It includes checked Python and 12, 15 and 18-month illustrations. All inputs are hypothetical; it adds no observed transactions and does not model staged advances.

The [staged drawdown interest calculator](https://gitlab.com/commercialmortgagesbroker/saf-staged-drawdown-interest-calculator) models simple cash-serviced interest as principal rises in equal monthly stages, with a separate cash fee and extra months at full draw. The downloadable browser tool includes a monthly CSV and a portable independent calculation check. Its assumptions are invented; it does not estimate net proceeds, model interest roll-up or add observed lending evidence.

The [break-even occupancy budget](https://studentaccommodationfinance.mataroa.blog/blog/student-accommodation-break-even-occupancy/) calculates rent collection needed to cover specified operating costs and annual loan payments. It separates this from physical occupancy and shows an illustrative cover margin and cost stresses. All figures are hypothetical; an annual surplus does not establish monthly liquidity or lender approval.

The [monthly rent cash-flow budget](https://paper.wf/studentaccommodationfinance/student-accommodation-monthly-cash-flow-rent-instalments-and-loan-payments) follows three rent instalments against monthly operating bills and loan payments. Its dated scenarios calculate the opening cash needed when the first receipt arrives late, even though annual cash surplus is unchanged. It uses a separate hypothetical budget from the occupancy guide and includes a warning about shortfalls within a month.

The [refinance limits comparison](https://datastudio.google.com/reporting/4d6c1e6b-01fa-43df-9fe8-c4abd506d8ef/page/4V3EG) compares the lower of a loan-to-value cap and an annual interest-cover cap across 60 hypothetical combinations of NOI, valuation yield and interest rate. Its native table identifies the binding limit and the gap against a £3m repayment, with a separate public source Sheet containing the formulas. These are invented, interest-only teaching scenarios, not observed lender terms, available borrowing or new transaction evidence.

The [effective rent and NOI calculator](https://saf-effective-rent-noi-calculator.mattlenzie.chatgpt.site/) follows headline student rent through empty beds, rent-free concessions, unpaid rent and declared operating costs. It shows collected rent, effective rent per available bed-week and annual model NOI, with separate one-input stresses, a CSV download and a portable independent calculation check. All starting figures are hypothetical; the annual budget excludes debt payments and does not establish lender covenant income, property value or monthly liquidity.

Use the [refinance summary template](https://docs.google.com/document/d/e/2PACX-1vTzZq5PQ_Y0itzwZnoIaY-8hDUzZrve7ZnjENOZQCEGnoMOvRJBOrf3lJOVtXZHKS6hDLYk7d2bKSut/pub) to organise a property and borrowing request, distinguish contracted rent from collected cash, and record the income basis, existing debt, supporting documents and open questions. The public three-page master contains blank prompts; its Google Docs link lets a signed-in reader make a private working copy. It is a preparation aid for an initial discussion, not an application approval or additional transaction evidence.

## Rights

The original publication reserves copyright. Third-party source material remains subject to its original publishers' terms. This reader guide grants no new licence over the source files. All rights reserved. No open reuse licence is granted over the original source package; contact the publisher for permission where required. Third-party rights and applicable statutory rights remain unaffected.
