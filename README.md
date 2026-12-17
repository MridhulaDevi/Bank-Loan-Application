<div align="center">

# Loan Application & Pre-Screening Management

### Digital Loan Origination & Financial Operations Platform

A low-code FinTech application designed to streamline
loan application intake, applicant information management,
financial data collection, KYC documentation,
and operational analytics.

![Zoho Creator](https://img.shields.io/badge/Platform-Zoho_Creator-E42527?style=for-the-badge)
![FinTech](https://img.shields.io/badge/Domain-FinTech-16A34A?style=for-the-badge)
![Low Code](https://img.shields.io/badge/Development-Low_Code-2563EB?style=for-the-badge)
![Analytics](https://img.shields.io/badge/Features-Data_Analytics-7C3AED?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-1.0-0F172A?style=for-the-badge)

**Digital Lending · Business Process Automation · Financial Analytics**

</div>

---

## Overview

Loan Application & Pre-Screening Management is a low-code
financial application developed using Zoho Creator to
digitize the initial stages of the loan application process.

The platform centralizes applicant information, employment
details, financial liabilities, loan requirements,
supporting documents, co-applicant information,
and applicant declarations within a unified system.

It combines structured data collection, relational data
modelling, formula-based calculations, automated email
communication, configurable permission profiles,
and multidimensional reporting.

The project demonstrates the application of low-code
engineering principles to real-world banking and
financial service requirements.

---

## Project at a Glance

| Component | Implementation |
| :--- | :--- |
| Domain | Banking and Financial Technology |
| Development Platform | Zoho Creator |
| Application Forms | 2 interconnected forms |
| Subforms | 1 co-applicant subform |
| Reports | 10 reports |
| Report Types | 8 distinct report types |
| Dashboard | Loan Command Center |
| Form Workflows | 2 configured workflows |
| Permission Profiles | 5 profiles |
| Organizational Role | CEO |
| Document Management | Images, files, audio and video |
| Application Identification | Auto-generated ID and QR code |
| Device Configuration | Web, mobile and tablet |

---

## Business Problem

Traditional loan application intake often involves
paper-based documentation, repetitive data entry,
fragmented applicant records, and limited visibility
into submitted applications.

These challenges can result in:

- Inconsistent applicant information.
- Manual document collection.
- Difficulty managing co-applicant records.
- Limited visibility into financial data.
- Inefficient applicant follow-up.
- Fragmented branch-level information.
- Time-consuming operational reporting.

This application provides a centralized digital foundation
for loan intake and preliminary financial assessment.

---

## Key Features

### 1. Digital Loan Application Management

A comprehensive application form captures:

- Applicant identity and personal information.
- Date of birth and PAN details.
- Email address and contact number.
- Residential address and geographic coordinates.
- Employment type and monthly income.
- Existing financial liabilities.
- Loan purpose and requested loan amount.
- Preferred callback time.
- Credit bureau check consent.

The structured form organizes financial information
into logical sections for improved data management.

### 2. Multiple Loan Categories

The application supports four loan categories:

| Loan Category | Purpose |
| :--- | :--- |
| Home Loan | Residential property financing |
| Education Loan | Educational expenses |
| Bike Loan | Two-wheeler financing |
| Car Loan | Automobile financing |

Loan categories are also used in application grouping,
search functionality, and dashboard visualizations.

### 3. Financial Pre-Screening Data Collection

The application captures financial attributes relevant
to preliminary loan assessment:

- Monthly income.
- Employment classification.
- Existing loan liabilities.
- Debt-to-income ratio.
- Existing loan relationship with the bank.
- Requested loan amount.
- Loan tenure in months.
- Offered interest rate.

A configurable formula field demonstrates automatic
financial calculations based on loan parameters.

These features establish a foundation for future
eligibility assessment and lending decision workflows.

### 4. KYC Documentation & Multimedia Support

The platform supports digital collection of
applicant verification materials.

| Input Type | Application |
| :--- | :--- |
| Image Upload | Applicant photograph |
| File Upload | Income proof documents |
| URL | Property listing reference |
| Video | Property walkthrough, up to 30 seconds |
| Audio | Loan purpose voice note, up to 60 seconds |
| Address | Residential address and coordinates |
| Signature | Electronic signature capture |

This demonstrates the integration of structured and
unstructured data within a single business application.

### 5. Co-Applicant Management

Implemented a grid-based subform to capture
multiple co-applicants within a loan application.

The subform supports:

- Co-applicant name.
- Additional text information.
- Salary details in INR.
- Multiple co-applicant entries.

This demonstrates one-to-many data modelling using
Zoho Creator's nested form architecture.

### 6. Branch Management

A dedicated branch master form maintains
branch information.

- Centralized branch records.
- Lookup-based association with loan applications.
- Reusable branch information.
- Dedicated branch management report.

The relational structure provides a foundation
for branch-oriented financial operations.

### 7. Digital Declaration & Application Identification

- Rich-text loan terms and declarations.
- Applicant signature capture.
- System-generated submission timestamp.
- Auto-incremented loan application identifier.
- QR code generated from the application ID.

The QR code provides a machine-readable reference
for identifying individual loan application records.

### 8. Automated Email Communication

Configured a form-triggered email workflow to notify
applicants when a new loan application is submitted.

The workflow demonstrates:

- Event-driven automation.
- Dynamic recipient selection.
- HTML-formatted email content.
- Integration with Zoho Creator's email capabilities.

### 9. Multidimensional Reporting

The application contains 10 reports across
8 distinct report types, enabling different
perspectives of the same operational dataset.

- List reports.
- Spreadsheet reports.
- Kanban reports.
- Calendar reports.
- Geographic map reports.
- Timeline reports.
- Pivot charts.
- Pivot tables.

### 10. Loan Command Center

A centralized dashboard combines financial data,
application management, and visual analytics.

Dashboard components include:

- Total requested loan amount KPI.
- Minimum monthly income gauge.
- Loan-type chart using monthly income data.
- Employment category ranking board.
- Loan-type search functionality.
- Embedded loan application form.
- Embedded application records report.
- Email action interface component.

The dashboard consolidates application intake
and operational reporting into a single workspace.

---

## Technology Stack

| Technology | Purpose |
| :--- | :--- |
| Zoho Creator | Low-code application development |
| Zoho DataScript (.ds) | Application definition and configuration |
| ZML | Dashboard layout and component configuration |
| Creator Formula Fields | Parameter-based financial calculations |
| Creator Workflows | Event-driven business automation |
| Creator Lookups | Relational data modelling |
| Creator Subforms | Nested co-applicant records |
| Creator Reports | Operational reporting and visualization |
| Creator Permissions | Configurable access profiles |
| QR Code Fields | Application identification |
| Email Automation | Applicant communication |
| GitHub | Application source documentation |

---

## System Architecture

```mermaid
flowchart TD
    A[Loan Applicant] --> B[Zoho Creator Application]
    C[Application Administrator] --> B

    B --> D[Loan Application Form]
    B --> E[Branch Master Form]

    D --> F[Personal and Contact Information]
    D --> G[Financial Information]
    D --> H[KYC Documents and Multimedia]
    D --> I[Co-Applicant Subform]
    D --> J[Loan Terms and Declaration]

    E --> D

    D --> K[Formula-Based Calculations]
    D --> L[Application ID and QR Code]
    D --> M[Email Workflow]
    D --> N[Application Records]

    N --> O[Operational Reports]
    N --> P[Loan Command Center]

    O --> Q[Financial and Operational Analytics]
    P --> Q
```

The architecture leverages Zoho Creator's managed
application infrastructure to integrate data capture,
business logic, reporting, and user interfaces without
a separately maintained frontend or backend server.

---

## Application Workflow

```mermaid
flowchart TD
    A[Open Loan Application] --> B[Enter Personal Details]
    B --> C[Enter Employment and Income Details]
    C --> D[Select Loan Category]
    D --> E[Provide Financial Information]
    E --> F[Upload Supporting Documents]
    F --> G[Select Branch]
    G --> H[Add Co-Applicants if Applicable]
    H --> I[Enter Loan Terms]
    I --> J[Capture Consent and Signature]
    J --> K[Submit Application]
    K --> L[Generate Application ID and QR Code]
    K --> M[Applicant Email Notification]
    K --> N[Store Application Record]
    N --> O[Reports and Dashboard]
    O --> P[Preliminary Manual Review]
```

---

## Data Model

| Entity | Responsibility |
| :--- | :--- |
| `Loan_Application_Form` | Central applicant and loan information |
| `branvchess` | Branch master records |
| `SubForm` | Nested co-applicant information |

### Entity Relationships

```mermaid
erDiagram
    BRANCH ||--o{ LOAN_APPLICATION : associated_with
    LOAN_APPLICATION ||--o{ CO_APPLICANT : contains

    BRANCH {
        string ID
        string branch_name
    }

    LOAN_APPLICATION {
        int Loan_Application_ID
        string Applicant_Name
        string Employment_Type
        decimal Monthly_Income
        string Loan_Type
        decimal Loan_Amount_Requested
        int Standard_Tenure_Month
        decimal Interest_Rate_Offered
        decimal Debt_To_Income_Ratio
        datetime Application_Submitted_On
    }

    CO_APPLICANT {
        string co_applicant_name
        string additional_information
        decimal salary
    }
```

The diagram represents the conceptual relationships
implemented through Creator lookup fields and subforms.

---

## Reporting Architecture

| Report | Type | Purpose |
| :--- | :--- | :--- |
| Loan Application Form Report | List | Complete application records |
| Branch Report | List | Branch master information |
| All Loan Applications | List | Centralized application monitoring |
| Loan Applications Spreadsheet | Spreadsheet | Tabular financial data review |
| Loan Status Kanban | Kanban | Application grouping by loan type |
| Callback Schedule Calendar | Calendar | Submission-date view with callback time |
| Applicant Residential Map | Map | Geographic applicant visualization |
| Application Activity Timeline | Timeline | Chronological application tracking |
| Application Activity Pivot | Pivot Chart | Multidimensional data visualization |
| Pivot Table | Pivot Table | Aggregated financial data analysis |

---

## Dashboard Components

| Component | Implementation |
| :--- | :--- |
| KPI Panel | Sum of requested loan amounts |
| Gauge | Minimum monthly income |
| Pie Chart | Monthly income data grouped by loan type |
| Search Bar | Loan-type-based record search |
| Embedded Form | Direct application submission |
| Ranking Board | Application count grouped by employment type |
| Embedded Report | Centralized application records |
| Email Button | Interface placeholder for document reminders |

---

## Access Control Configuration

The application defines five permission profiles
and an organizational role.

| Profile | Intended Access |
| :--- | :--- |
| Read | Read-oriented application access |
| Write | Write-oriented application access |
| Developer | Application development and configuration |
| Administrator | Administrative permissions |
| Customer | Customer portal add and view permissions |
| CEO Role | Organization-wide data visibility |

Selected applicant fields are explicitly marked
as personal data in the application definition.

Permission profiles demonstrate the foundation
of role-oriented enterprise application design.

Production deployment requires additional verification
of record-level access and sensitive data permissions.

---

## Cross-Platform Configuration

The application includes separate interface
configurations for:

- Desktop web browsers.
- Mobile devices.
- Tablets.

Device-specific layouts, typography, themes,
and form label placement demonstrate adaptive
low-code application configuration.

---

## Engineering Highlights

### Enterprise Form Engineering

Designed a comprehensive financial application form
using multiple specialized field types, structured
sections, mandatory inputs, lookup relationships,
and nested subforms.

### Relational Data Modelling

Connected branch master records with loan applications
and implemented one-to-many co-applicant relationships.

### Business Process Automation

Configured event-driven applicant email notifications
and form-level field rules.

### Financial Application Development

Modelled income, liabilities, loan amounts, tenure,
interest rates, and preliminary assessment attributes.

### Data Visualization

Implemented eight report types, financial KPI
components, geographic visualization, pivot analytics,
and employment-based application grouping.

### Document Management

Integrated image, file, audio, video, URL,
and electronic signature fields within a unified
financial application workflow.

### Enterprise Access Configuration

Defined multiple permission profiles and organizational
roles while identifying selected personal data fields.

---

## Business Value

The application is designed to support:

- Centralized loan application intake.
- Reduced dependence on paper-based records.
- Structured financial information collection.
- Digital supporting document management.
- Improved application traceability.
- Geographic applicant visualization.
- Operational reporting and analytics.
- Consistent applicant communication.
- Future integration with lending assessment systems.

---

## Getting Started

### Prerequisites

- Zoho Creator account.
- Supported web browser.
- Application import permissions.
- Access to the required Zoho Creator features.

### Application Setup

1. Clone or download this repository.
2. Locate the exported `.ds` application definition.
3. Import the application into Zoho Creator using
   its supported application import functionality.
4. Review the forms, reports, workflows, and dashboard.
5. Configure email sender settings and permissions.
6. Populate branch master records.
7. Submit a sample application using fictional data.
8. Explore the reports and Loan Command Center.

> This is a cloud-based Zoho Creator application.
> It does not require a conventional local server,
> package installation, or database setup.
> Feature availability may depend on the Zoho plan.

---

## Repository Contents

The exported Zoho Creator application definition
contains the project's:

- Form schemas and field configurations.
- Branch lookup relationships.
- Co-applicant subform structure.
- Financial formula configuration.
- Report definitions.
- Dashboard ZML configuration.
- Workflow definitions.
- Permission profiles.
- Web, mobile, and tablet configurations.

---

## Current Scope & Limitations

This version focuses on digital loan intake,
pre-screening data collection, and operational reporting.

It is a financial application prototype rather than
a production-ready lending decision system.

The current implementation does not include:

- Live credit bureau integration.
- Automated loan approval or rejection.
- Verified KYC identity authentication.
- Automated credit risk scoring.
- Loan disbursement or repayment processing.
- Production-grade regulatory compliance validation.

The existing financial formula and date-of-birth
field rule require further validation before use
in actual lending operations.

---

## Future Enhancements

- Standard amortization-based EMI calculator.
- Automated debt-to-income ratio calculation.
- Dynamic age and eligibility validation.
- Rule-based loan eligibility engine.
- Credit bureau API integration.
- Automated KYC verification.
- Multi-stage loan approval workflows.
- Document verification and reminder automation.
- Dedicated loan officer workspace.
- Branch-wise performance analytics.
- Loan status tracking and audit trails.
- Risk assessment and underwriting analytics.

---

## Skills Demonstrated

`Low-Code Application Development`
`Zoho Creator`
`FinTech Application Development`
`Business Process Automation`
`Financial Data Modelling`
`Relational Data Modelling`
`Form Engineering`
`Workflow Configuration`
`Dashboard Development`
`Data Visualization`
`Pivot Analytics`
`Document Management`
`Access Control`
`ZML`
`Enterprise Application Design`

---

## Developer

**Mridhula Devi M**

B.E. Computer Science and Engineering  
Rajalakshmi Engineering College, Chennai

Software Development | Low-Code Engineering |
Process Automation | Enterprise Applications

[Portfolio](https://mridhuladevi.github.io) ·
[LinkedIn](https://www.linkedin.com/in/mridhula-devi-m-123bb92a6) ·
[GitHub](https://github.com/MridhulaDevi) ·
[Email](mailto:mridhuladevi29@gmail.com)

---

<div align="center">

**Designed and developed by Mridhula Devi M**

*Digitizing financial operations through low-code
engineering and data-driven application design.*

</div>
