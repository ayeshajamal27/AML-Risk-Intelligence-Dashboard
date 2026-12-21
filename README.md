# AML-Risk-Intelligence-Dashboard
This project develops an interactive Anti-Money Laundering (AML) Analytics and Risk Intelligence Dashboard using Microsoft Power BI. It focuses on analyzing fraudulent transaction patterns, identifying suspicious payment behaviors, investigating cross-border financial activities, and assessing account-level risk.
Financial institutions process large volumes of transactions involving multiple accounts, countries, payment methods, and financial relationships. Identifying potentially suspicious activities within these transactions is challenging, particularly when money laundering involves multiple accounts, different geographical locations, and complex transaction patterns. The dashboard transforms transaction-level data into actionable analytical insights, helping financial analysts and investigators explore potential money laundering patterns and prioritize suspicious accounts and transactions for further investigation.

## Research Problem

This project addresses the following research problems:

* How can fraudulent transactions be distinguished from legitimate financial activities?

* Which payment methods are more frequently associated with fraudulent transactions?

* Which money laundering typologies contribute most significantly to suspicious transaction activity?

* How do fraudulent transaction patterns differ across countries?

* Which international transaction corridors exhibit higher concentrations of suspicious activity?

* Which sender and receiver accounts demonstrate potentially suspicious transaction behaviors?

* How can transaction characteristics be combined to develop account-level risk indicators?

* How can interactive dashboards support financial crime investigation and risk-based monitoring?

## Key Performance Indicators

## Dashboard Features 

## Tools & Technologies
 
 * Microsoft Power BI
* Power Query (for data preparation, if used in the project)
* DAX (for measures and KPI calculations, if used in the project)
* GitHub for version control and project sharing
* 
## Repository Structure

```text
project/
├── notebooks/
│   ├── centrality_analysis.ipynb          # Directed transaction graph construction and centrality measures
│   ├── resilience_analysis.ipynb          # Random and targeted node removal, LCC and fragmentation     
├── utils/
│   ├── environment.yml                    # libraries required
│   └── License                             
├── plots/                                 # Output figures 
PhonePe-Analysis/
│
├── Phonepe_Analysis.pbip
│
├── Phonepe_Analysis.Report/
│   ├── definition/
│   └── ...
│
├── Phonepe_Analysis.SemanticModel/
│   ├── definition/
│   └── ...
│
├── dashboard-preview.png
│
└── README.md             

## How to view the Dashboard

1. Download or clone this repository.
2. Extract the downloaded ZIP file, if applicable.
3. Locate the .pbip project file.
4. Open the .pbip file using Microsoft Power BI Desktop.
5. If prompted, configure the data source or update the file paths.
6. Refresh the data if the source files are available.
7. Explore the dashboard using the interactive filters.

## Author
