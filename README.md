# ClassicModels Data Warehouse & Business Intelligence Solution

## Overview

This project demonstrates the design and implementation of a complete Data Warehousing and Business Intelligence solution using the ClassicModels dataset. The solution transforms operational transactional data into a centralized analytical platform that supports multidimensional analysis, business reporting, and data-driven decision-making.

The project covers the entire Business Intelligence lifecycle, from source data extraction and ETL processing to data warehouse design, OLAP cube development, and interactive reporting.

---

## Architecture

Source Systems
↓
Staging Area
↓
Data Warehouse
↓
SSAS Cube
↓
Power BI Reports

---

## Technologies Used

* Microsoft SQL Server
* SQL Server Integration Services (SSIS)
* SQL Server Analysis Services (SSAS)
* Power BI
* SQL
* Dimensional Modeling
* ETL Development
* OLAP Analytics

---

## Project Components

### 1. Source Layer

The solution uses the ClassicModels OLTP database as the primary data source.

Data sources include:

* ClassicModels transactional database
* Customer address flat file (`customers_address.txt`)
* Date dimension source (`DimDate.sql`)

---

### 2. Staging Layer

A dedicated staging database was created to isolate operational systems from analytical workloads.

The staging area is responsible for:

* Receiving extracted source data
* Performing preliminary data validation
* Supporting ETL processing
* Reducing dependency on operational databases

---

### 3. Data Warehouse Design

A Star Schema dimensional model was designed to optimize analytical performance and simplify reporting.

### Fact Table

#### FactSales

Measures include:

* Sales Count
* Line Amount
* Total Paid Amount
* Balance Amount
* Processing Time Metrics

### Dimension Tables

#### DimCustomer

Customer information and location details.

#### DimProduct

Product information and product line hierarchy.

#### DimEmployee

Sales representative information.

#### DimOffice

Office and geographical information.

#### DimPayment

Payment transaction details.

#### DimDate

Calendar hierarchy for time-based analysis.

---

## ETL Implementation (SSIS)

SQL Server Integration Services (SSIS) was used to implement the ETL process.

### ETL Activities

* Data Extraction
* Data Cleansing
* Data Type Conversion
* Lookup Transformations
* Surrogate Key Generation
* Slowly Changing Dimension (SCD) Handling
* Fact Table Loading

### ETL Workflow

1. Extract data from source systems.
2. Load data into staging tables.
3. Transform and cleanse data.
4. Load dimension tables.
5. Load fact tables.
6. Update accumulating fact records.

---

## OLAP Cube Development (SSAS)

A multidimensional cube was developed using SQL Server Analysis Services (SSAS).

### Cube Features

* FactSales measures
* Customer analysis
* Product analysis
* Employee analysis
* Office analysis
* Payment analysis
* Time-based analysis

### Time Hierarchy

Year → Quarter → Month → Day

### Supported OLAP Operations

* Roll-Up
* Drill-Down
* Slice
* Dice
* Pivot

The cube enables fast analytical queries across multiple business dimensions.

---

## Power BI Reporting

Power BI was connected directly to the SSAS cube to create interactive dashboards and reports.

### Reports Developed

### Customer Sales Analysis

Analyzes customer purchasing behavior across different time periods.

### Product Performance Analysis

Identifies product sales trends and performance over time.

### Revenue Trend Analysis

Visualizes business performance using calendar hierarchies.

### Customer Drill-Through Report

Provides detailed transaction-level analysis for individual customers.

---

## Screenshots

### Star Schema

(Add Screenshot)

### SSIS ETL Workflow

(Add Screenshot)

### SSAS Cube Structure

(Add Screenshot)

### Power BI Dashboard

(Add Screenshot)

---

## Key Learning Outcomes

Through this project, I gained practical experience in:

* Data Warehouse Architecture
* Dimensional Modeling
* Star Schema Design
* ETL Development using SSIS
* Slowly Changing Dimensions (SCD)
* OLAP Cube Development using SSAS
* Business Intelligence Reporting
* Power BI Dashboard Development
* Analytical Data Modeling

---

## Repository Structure

```text
classicmodels-data-warehouse-bi/
│
├── docs/
├── database/
├── ssis/
├── ssas/
├── powerbi/
├── screenshots/
└── data/
```

---

## Future Improvements

* Incremental ETL Loading
* Advanced KPI Dashboards
* Predictive Analytics Integration
* Real-Time Data Processing
* Cloud-Based Data Warehouse Deployment

---

## Conclusion

This project demonstrates the complete implementation of a Business Intelligence solution using SQL Server technologies and Power BI. The solution successfully transforms operational data into meaningful insights through dimensional modeling, ETL processing, OLAP analysis, and interactive reporting.

The project provided valuable hands-on experience in Data Warehousing, Business Intelligence, and Analytics Engineering while applying industry-standard tools and methodologies.
