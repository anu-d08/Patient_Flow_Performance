Data Preparation Steps

Project: Patient Flow & Efficiency Performance Dashboard
Raw file: Hospital_ER.csv
Clean table: Clean_Data

 Objective

Transform raw ER visit data into a validated, analysis-ready dataset for patient flow, wait-time, and satisfaction analysis in Excel.

 Main Cleaning Steps

Import Raw Data: Loaded Hospital Emergency Room.csv via Power Query.

Standardize Headers: Renamed fields for clarity (e.g., HERD2Patient_Admis → Admitted_Flag).

Set Data Types:

Date → Visit_Date • Time → Visit_Time

Numeric → Wait_Time_Min, Age, Satisfaction_Score

Text → Gender, Race, Referred_Department, Admitted_Flag

Handle Missing Values:

Gender/Race → Unknown •Department → None •Satisfaction → monthly median

Remove Duplicates: On Visit_ID or (Date,Time,Gender,Age).

Normalize Admissions:
=IF(Admitted_Raw="TRUE","Admitted","Not Admitted")

Add SLA Flag (30 min rule):
=IF(Wait_Time_Min<=30,"On-Time","Delayed")

Create Age Bands: 0–9, 10–19, … , 80+.

Validate Ranges:

Wait_Time_Min ≤ 240 •Age ≤ 110 •Satisfaction 1–5

 Derived Metrics
Metric	Formula
Avg Wait Time	=AVERAGE(Wait_Time_Min)
On-Time %	=AVERAGE(--(OnTime_Flag="On-Time"))
Admitted %	=AVERAGE(--(Admitted_Flag="Admitted"))
Satisfaction	=AVERAGE(Satisfaction_Score)
 
Calendar Table (Static Date Generator)

A simple Calendar Table was created using List.Dates() to power month and year slicers in the dashboard.
It is purely structural — no transformation logic applied.

let
    // Generate dates for 2023–2024
    Source   = List.Dates(#date(2023, 1, 1), 731, #duration(1, 0, 0, 0)),
    Calendar = Table.FromList(Source, Splitter.SplitByNothing(), {"Date"})
in
    Calendar


Converted list → table and changed column type to Date

Named the query Calendar

Added to Data Model

Created relationship:
Calendar[Date] → Raw_Data[Visit_Date] (One-to-Many)

Purpose: Provides continuous date range for time slicers.

 Outputs

Cleaned dataset → Clean_Data sheet in Excel

Linked Calendar table for date-based filtering

Validated KPIs (Patients, Wait Time, On-Time %, Satisfaction %)

Disclaimer

All datasets are fully anonymized and used solely for demonstration purposes.

Analyst: Anu D| Data Analyst – Process Optimization & Reporting