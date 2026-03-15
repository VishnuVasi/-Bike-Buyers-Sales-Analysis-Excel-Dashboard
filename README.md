# 🚲 Bike Buyers Sales Analysis — Excel Dashboard

An end-to-end Excel data analysis project exploring what customer segments are most likely to purchase a bike, using demographic and behavioural data across 1,000 customers.

---

## 📌 Project Overview

This project involved taking a raw, unformatted dataset and transforming it into a clean, interactive Excel dashboard — covering the full analyst workflow: data cleaning → feature engineering → pivot analysis → dashboard visualisation.

**Business Question:** Which customer profiles are most likely to purchase a bike, and what factors drive that decision?

---

## 🗂️ Workbook Structure

| Sheet | Description |
|---|---|
| **OG Sheet** | Raw, uncleaned source data |
| **Working Sheet** | Cleaned data with engineered features |
| **Pivot Tables** | Three pivot tables analysing purchase behaviour |
| **Dashboard** | Interactive visual dashboard with slicers |

---

## 🔧 What I Did

### 1. Data Cleaning (Working Sheet)
- Expanded shorthand values: `M` → `Married`, `S` → `Single`, `F` → `Female`, `M` → `Male`
- Standardised the `Commute Distance` column — renamed `10+` to `More Than 10 Miles` for consistent sort order
- Formatted the `Income` column for readability
- Removed duplicates and checked for nulls across all 13 columns

### 2. Feature Engineering
- Created a new **Age Brackets** column using a nested `IF` formula to segment customers into three groups:
  - `Young` — under 31
  - `Middle Age` — 31 to 54
  - `Old` — 55 and above

### 3. Pivot Table Analysis
Built three pivot tables to answer specific business questions:

**Pivot 1 — Average Income by Gender & Purchase Decision**
Analysed whether income levels differ between customers who bought a bike vs those who didn't, broken down by gender.

**Pivot 2 — Purchase Rate by Commute Distance**
Examined how commute distance influences bike purchase likelihood.

| Commute Distance | Purchased (Yes) | Did Not Purchase (No) |
|---|---|---|
| 0–1 Miles | 200 | 166 |
| 1–2 Miles | 77 | 92 |
| 2–5 Miles | 95 | 67 |
| 5–10 Miles | 76 | 116 |
| More Than 10 Miles | 33 | 78 |

> Customers commuting 0–1 miles and 2–5 miles showed the highest purchase rates, suggesting bikes are preferred for short-to-medium commutes.

**Pivot 3 — Purchase Rate by Age Bracket**
Analysed which age group buys bikes most frequently.

| Age Group | Purchased (Yes) | Did Not Purchase (No) |
|---|---|---|
| Middle Age | 332 | 282 |
| Old | 110 | 166 |
| Young | 39 | 71 |

> Middle Age customers (31–54) were the dominant buyers, accounting for 69% of all purchases.

### 4. Dashboard
Built an interactive Excel dashboard with:
- Bar/line charts visualising all three pivot analyses
- Slicers for filtering by **Marital Status**, **Region**, and **Education**

---

## 📊 Key Findings

- **Middle-aged customers** (31–54) are the highest-converting segment — 54% of that age group purchased a bike
- **Short commuters** (0–1 miles) were the top buyers, likely using bikes for daily last-mile travel
- **Older customers** (55+) had the lowest conversion rate at ~40%, despite higher income levels in some cases
- Gender had a negligible impact on purchase rate (48.9% female vs 47.4% male)

---

## 🛠️ Tools Used

- Microsoft Excel
  - Data cleaning & transformation
  - Nested `IF` formulas for feature engineering
  - Pivot Tables & Pivot Charts
  - Slicers for interactivity

---

## 📁 Dataset

- **Source:** Sample bike buyer demographic dataset (1,000 rows)
- **Columns:** ID, Marital Status, Gender, Income, Children, Education, Occupation, Home Owner, Cars, Commute Distance, Region, Age, Purchased Bike
- **Engineered:** Age Brackets (derived column)

---

## 🔗 View the Spreadsheet

[Open in Google Sheets](https://docs.google.com/spreadsheets/d/15qUdkFDkGV-GLiZLaqxp7pwMxB5uZIM0/)

---

*Project by [Vasanth M](https://github.com/01Vasanth2001)*
