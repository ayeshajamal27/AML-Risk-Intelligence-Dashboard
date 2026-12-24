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

The dashboard incorporates a set of Key Performance Indicators (KPIs) to provide an overview of transaction activity, identify suspicious financial behaviour, and support the analysis of potential money laundering patterns.

1. Transaction Overview KPIs

2. Payment types and Laundering Typology KPIs

3. Cross-Border Transaction KPIs

4. Account-Level Risk KPIs

## Dashboard Features 

The Power BI dashboard is organised into dedicated analytical sections, allowing users to explore money laundering activity from different perspectives.

1. AML Overview

Provides a high-level summary of the dataset and its transaction activity through KPI cards, charts, and trend analysis. It enables users to compare fraudulent and normal transactions, examine transaction amounts, and identify general patterns in the data.

2. Payment Type and Laundering Typology Analysis

Enables users to investigate the relationship between payment methods and money laundering typologies. Interactive charts allow comparisons of fraudulent transaction counts and amounts across payment categories and laundering patterns.

3. Cross-Border Transaction Analysis

Focuses on international financial flows by examining sender and receiver countries. This section supports the identification of significant transaction corridors, cross-border activity, and countries involved in fraudulent transaction flows.

4. Account-Level Risk Analysis

Provides an account-centric perspective by examining transaction behaviour, fraudulent activity, counterparties, and cross-border exposure. Account rankings and risk indicators help highlight accounts that may require closer examination.

## Tools & Technologies
 
 * Microsoft Power BI
* Power Query (for data preparation, if used in the project)
* DAX (for measures and KPI calculations)
* GitHub for version control and project sharing
  
## Repository Structure

```text
project/
├── dashboard/
│   ├── .pbib                     
├── screensots/
│   ├── 01-Overview.png                    
│   └── 02-Payment-Typology.png 
    └── 03-Cross-Border.png
    └── 04-Account-level Analysis.png
│
├── data/
│   └── README.md 
├── LICENSE
│
└── README.md             
```

## How to view the Dashboard

1. Download or clone this repository.
2. Extract the downloaded ZIP file, if applicable.
3. Locate the .pbip project file.
4. Open the .pbip file using Microsoft Power BI Desktop.
5. If prompted, configure the data source or update the file paths.
6. Refresh the data if the source files are available.
7. Explore the dashboard using the interactive filters.

**Data Availability**

The dataset used in this research is publicly available and can be accessed from its original source.

Dataset source: [(https://www.kaggle.com/datasets/berkanoztas/synthetic-transaction-monitoring-dataset-aml/data)]

Access: Publicly available.

## Author

For questions regarding the project:

Ayesha Jamal [(ayeshajamal27@gmail.com)]
