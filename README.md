# titanic-data-cleaning-and-summary-it-hunar
Week 1 Task (IT Hunar Internship): Titanic dataset cleaning, feature engineering, summary formulas, charts, and key insights in Google Sheets / Excel.
# Titanic Dataset — Cleaning & Summary (Week 1 Task)

**IT Hunar Internship — Data Analytics Week 1 Task**

This repository contains the cleaned and analyzed Titanic dataset (`da-w1-titanic-completed.xlsx`) along with the original raw data (`titanic.csv`).

## Project Overview
The goal of this task was to clean the raw Titanic passenger dataset, engineer new features, build dynamic summary tables using spreadsheet formulas, visualize survival trends, and extract key data-driven insights.

## What's Inside the Workbook
- **`raw` sheet:** Untouched original Titanic dataset (891 passenger records).
- **`clean` sheet:** Cleaned dataset with:
  - Missing values handled and documented:
    - `Age` (177 blanks) filled with median (`28`).
    - `Cabin` (687 blanks) filled with `'Unknown'`.
    - `Embarked` (2 blanks) filled with mode (`'S'`).
  - **3 New Engineered Columns (Formulas):**
    - `Title` (extracted from passenger names: Mr, Mrs, Miss, Master, Other)
    - `AgeGroup` (Child, Teen, Adult, Senior)
    - `FamilySize` (`SibSp + Parch + 1`)
- **`Summary` sheet:** Dynamic summary tables built with `COUNTIF`, `COUNTIFS`, `AVERAGEIF`, and `AVERAGEIFS` formulas plus 2 charts:
  - Survival Rate by Sex
  - Survival Rate by Class
- **`Insights` sheet:** 5 key findings supported by exact figures from the data.

## Key Insights
1. **Overall Survival Rate:** Out of 891 passengers, 342 survived (**38.4%**).
2. **Gender Gap:** Females had a **74.2%** survival rate (233/314), while males had only **18.9%** (109/577).
3. **Class Impact:** 1st class passengers survived at **63.0%**, 2nd class at **47.3%**, and 3rd class at just **24.2%**.
4. **Age Priority:** Children (`<13`) had the highest survival rate at **58.0%** (40/69), compared to Teens (**47.7%**), Adults (**36.4%**), and Seniors (**26.9%**).
5. **Combined Effect:** 1st class women survived at **96.8%**, whereas only **13.5%** of 3rd class men survived.

## Tools Used
- Google Sheets / Microsoft Excel
- Formulas (`COUNTIF`, `COUNTIFS`, `AVERAGEIF`, `AVERAGEIFS`, `IF`, `ISNUMBER`, `SEARCH`)
