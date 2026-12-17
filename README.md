# Invoice-Reconciliation-Automation
Automated invoice reconciliation using Google Sheets and Google Apps Script, reducing processing time and identifying billing discrepancies.
# Invoice Reconciliation Automation

An AI-assisted billing automation project developed for a
commercial retail and logistics environment.

## Project Overview

I developed an automated invoice reconciliation workflow to address operational inefficiencies, identify billing discrepancies and improve financial accuracy in a retail shipping environment.

The solution reduced invoice reconciliation time from four hours to approximately 45 minutes per invoice while helping recover revenue through the identification of billing errors.

## Business Impact

| Metric | Result |
|---|---|
| Previous processing time | 240 minutes |
| Current processing time | 45 minutes |
| Processing time reduction | 81.25% |
| Time saved per invoice | 3 hours 15 minutes |
| Estimated annual time savings | 169 hours* |

*Based on one invoice reconciliation per week for 52 weeks.

## Technologies Used

- Google Sheets
- Google Apps Script
- Google Sheets formulas
- IMPORTRANGE
- ChatGPT for AI-assisted development

## The Problem

Weekly carrier invoices contain multiple shipment transactions that require reconciliation against internal shipment records.

Manual reconciliation involved:

- Matching individual tracking numbers
- Comparing invoiced charges against shipment records
- Reviewing applicable discounts and incentives
- Identifying unexpected billing adjustments
- Investigating discrepancies requiring further action

This process was time-consuming and created opportunities for billing errors to go undetected.

## The Solution

I designed and implemented a reconciliation workflow that consolidates shipment records and carrier invoice data within Google Sheets.

The workflow uses Google Apps Script and spreadsheet formulas to automate repetitive matching and comparison tasks, allowing more time to be allocated to investigating billing exceptions.

## Workflow

1. Import carrier invoice data.
2. Retrieve internal shipment records.
3. Match transactions using tracking numbers.
4. Compare invoice charges against internal records.
5. Identify discrepancies requiring investigation.
6. Review exceptions and determine corrective action.

## Sample Reconciliation

The following fictional data illustrates the reconciliation process.

|Invoice Week|Tracking Number|Pickup Date|Service Type|Invoice Section|Weight|Receiver|UPS Billed Total|UPS Incentive Total|Incentive Percentage|Matched Tracking Number|Matched PSO# or Item#|Match Status|Service Type|Package Type|Retail Fee|Reconcile Reason|
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
|MMDDYYY|1ZXXXXXXXXXXXXXXXX|MMDDYYY|Worldwide Express Saver|Outbound/Worldwide Service|0|Jane Smith|x|Y|Z|1ZXXXXXXXXXXXXXXXX|56947|Exact match|ES|L|a|Flag: incentive % < 45%|
|MMDDYYY|1ZXXXXXXXXXXXXXXXX|MMDDYYY|Express Save|Adjustments|9|Jason Williams|x|Y|Z|1ZXXXXXXXXXXXXXXXX|L-4961|Exact match|ES|B|a|Retail Fee < UPS Billed|
|MMDDYYY|1ZXXXXXXXXXXXXXXXX|MMDDYYY|Expedited|Inbound/UPS Returns|15|Peter Case|x|Y|Z|1ZXXXXXXXXXXXXXXXX|LP-256|No Match Found|ED|B|a|Flag: incentive % < 45%|
|MMDDYYY|1ZXXXXXXXXXXXXXXXX|MMDDYYY|Standard|Void Credits|48|James Yates|x|Y|Z|1ZXXXXXXXXXXXXXXXX|E-2627|No Match Found|S|P|a|Retail Fee < UPS Billed|

A variance triggers further investigation to determine whether the additional charge is legitimate or requiresa billing correction.

## My Contribution

- Identified the operational problem
- Defined reconciliation requirements and business rules
- Designed the spreadsheet structure
- Used AI-assisted development to implement automation
- Reviewed and interpreted generated scripts
- Tested the workflow against operational data
- Investigated exceptions and refined the process
- Implemented the solution in daily business operations

## Key Lessons

- Automation is most effective when business rules are
  clearly defined.
- Billing discrepancies require contextual investigation.
- Exception-based review improves operational efficiency.
- Human oversight remains important in financial workflows.
- AI-assisted development can make automation accessible
  to business professionals with limited programming experience.

## Future Improvements

- SQL-based transaction reconciliation
- Automated exception notifications
- Historical billing discrepancy analysis
- Interactive reporting dashboards
- Automated PDF invoice data extraction

## Confidentiality

This repository documents a real operational project.

All sample data is fictional. Production source code,
customer information, commercial agreements and proprietary
business records are excluded for confidentiality.
