# Loan Default Data Analysis

Power BI analytics exploring borrower demographics, loan characteristics, financial risk metrics, and default patterns across 255,347 loan records.

## Repository Structure

- `Datasource/`
  - `Loan_default.csv` — 255,347 borrower loan records across 19 columns (`~26.35 MiB`).
  - `column_definitions.xlsx` — Dataset description and definitions for all 19 fields.
- `PowerBI Dashboard/`
  - `Loan Dashboard.pbix` — 3-page Power BI report with embedded data model:
    - **Loan Default & Overview** (6 visuals)
    - **Applicant Demographics & Financial Profile** (6 visuals)
    - **Financial Risk Metrics** (5 visuals)
- `assets/`
  - `loan_default_overview.png`, `applicant_demographics_financial_profile.jpg`, `financial_risk_metrics.jpg` — Rendered Power BI dashboard views.

> **Note:** `Datasource/Loan_default.xlsx` (an identical Excel copy of `Loan_default.csv`) is ignored via `.gitignore` to avoid pushing redundant ~29.8 MB binary data to GitHub.

## Dashboard View

### 1. Loan Default & Overview
![Loan Default & Overview](assets/loan_default_overview.png)

### 2. Applicant Demographics & Financial Profile
![Applicant Demographics & Financial Profile](assets/applicant_demographics_financial_profile.jpg)

### 3. Financial Risk Metrics
![Financial Risk Metrics](assets/financial_risk_metrics.jpg)

## Data Dictionary

| Column | Description |
| --- | --- |
| `LoanID` | Unique identifier for each loan |
| `Age` | Borrower's age when the loan was issued |
| `Income` | Borrower's annual income |
| `LoanAmount` | Requested or approved loan amount |
| `CreditScore` | Creditworthiness score (typically 300–850) |
| `MonthsEmployed` | Months employed at current job/employer |
| `NumCreditLines` | Number of active credit lines at application |
| `InterestRate` | Annual percentage rate (APR) |
| `LoanTerm` | Repayment term in months |
| `DTIRatio` | Debt-to-Income ratio |
| `Education` | Highest completed education level |
| `EmploymentType` | Employment category (Full-time, Part-time, Self-employed, etc.) |
| `MaritalStatus` | Marital status |
| `HasMortgage` | Whether the borrower has an existing mortgage (`Yes`/`No`) |
| `HasDependents` | Whether the borrower supports dependents (`Yes`/`No`) |
| `LoanPurpose` | Primary reason for the loan |
| `HasCoSigner` | Whether the loan has a co-signer (`Yes`/`No`) |
| `Default` | Default indicator (`1`/`0`) |
| `Loan Date (DD/MM/YYYY)` | Loan origination date |

## Usage

Open `PowerBI Dashboard/Loan Dashboard.pbix` in Power BI Desktop to explore the interactive pages.
