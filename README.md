# Titanic Dataset Analysis & Interactive Dashboard (Final Practical Exam)

## Overview

This project analyzes a synthetic Titanic dataset (2,500 rows, 12 columns) as part of the Final Practical Exam spreadsheet workbook (Archana_kushvaha_ExcelDashboard.xlsx). It covers the complete data analysis workflow—from data import and cleaning to pivot tables, advanced formulas, visualizations, and an interactive dashboard.

### Dataset Details

Source File: titanic_dataset_2500.csv

Total Records: 2,500 passengers

Total Columns: 12 (PassengerId, Survived, Pclass, Name, Sex, Age, SibSp, Parch, Ticket, Fare, Cabin, Embarked)

Missing Values (Raw Data):

Age: 475 missing

Cabin: 1,913 missing

Embarked: 5 missing

### Workbook Structure

The Excel/Google Sheets workbook is organized into the following sheets:

Raw_Data: Original unmodified Titanic dataset (2,500 rows).

Clean_Data: Cleaned dataset with missing values handled, proper data formatting, and helper columns created using advanced formulas.

Pivot_Tables: Summary tables analyzing survival rates, class distribution, embarkation ports, and age groups.

Dashboard: Interactive dashboard featuring KPI cards, charts, and slicers for dynamic filtering.

Documentation: In-sheet summary of cleaning steps, formulas used, and dashboard instructions.

### Tasks Completed

###### 1. Dataset Selection & Import

Imported titanic_dataset_2500.csv into the workbook and saved the original copy in Raw_Data.

###### 2. Data Cleaning & Preparation

Created a working copy named Clean_Data.

Checked and removed duplicate records.

Handled missing values:

Age: Imputed blank cells with the column Mean (average age).

Embarked: Imputed blank cells with the Mode (S – Southampton).

Cabin: Replaced blank values with Unknown.

Applied proper data types and formatting:

Fare: Currency / Number (2 decimal places)

Age: Number (1 decimal place)

PassengerId, Survived, Pclass, SibSp, Parch: Whole Numbers

###### 3. Pivot Tables

Created summary pivot tables in the Pivot_Tables sheet:

Survival by Gender: Passenger count and average survival rate by Sex.

Survival by Class: Passenger count split by Pclass and Survived.

Passengers by Embarked Port: Passenger count and average Fare by Embarked.

Survival by Age Group: Survival count and rate across Age_Group.

###### 4. Advanced Formulas

Added helper columns in Clean_Data using Excel/Google Sheets formulas:

Survival Status (IF): =IF(B2=1, "Survived", "Did Not Survive")

Age Group (Nested IF): =IF(F2<12, "Child", IF(F2<18, "Teen", IF(F2<60, "Adult", "Senior")))

Class Label (Nested IF): =IF(C2=1, "1st Class", IF(C2=2, "2nd Class", "3rd Class"))

Family Size: =G2+H2+1

Travel Type (IF): =IF(G2+H2=0, "Solo", "Family")

Port Name Lookup (VLOOKUP / INDEX-MATCH): Mapped S, C, Q to Southampton, Cherbourg, and Queenstown.

###### 5. Data Visualization & Conditional Formatting

Column/Bar Chart: Survival Rate by Gender

Stacked Column Chart: Passenger Count by Pclass and Survived

Pie/Donut Chart: Passenger Distribution by Embarked Port

Column Chart: Survival Count by Age_Group

Conditional Formatting: Applied Color Scale to Fare and color-coded status rules for Survived (Green) vs. Did Not Survive (Red).

###### 6. Interactive Dashboard

KPI Cards:

Total Passengers: =COUNTA(Clean_Data!A2:A2501)

Survival Rate: =AVERAGE(Clean_Data!B2:B2501)

Total Survived: =SUM(Clean_Data!B2:B2501)

Average Fare: =AVERAGE(Clean_Data!J2:J2501)

Interactive Slicers: Added slicers for Sex, Pclass, and Embarked connected to the pivot tables and charts.

(Note: Since this dataset does not contain a Date/Time column, slicers on Age_Group and Pclass are used in place of a Timeline control.)

How to Use the Dashboard

Open Archana_kushvaha_ExcelDashboard.xlsx and navigate to the Dashboard sheet.

Click any button on the Slicers (Sex, Pclass, Embarked) to filter the KPIs and charts dynamically.

Click the Clear Filter icon on a slicer to reset the view to all 2,500 passengers.

###### Author
Archana Kushvaha
