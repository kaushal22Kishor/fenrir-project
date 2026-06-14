# Fenrir Project – Instructions
## Online Gaming Website Data Analysis

---

### Overview

This document provides step-by-step instructions for completing the Fenrir data
analysis project. Follow each part in order. Do not skip steps, as each part
depends on the output of the previous one.

---

### Prerequisites

Before you begin, ensure you have the following installed:

- **Python 3.9+** with libraries: `pandas`, `openpyxl`, `matplotlib`, `seaborn`, `reportlab`
- **Microsoft Excel** (or LibreOffice Calc for XLSX editing)
- **Git** and a **GitHub account**
- The raw data file provided by the client (e.g., `Fenrir_RawOrders_2025.csv`)

Install Python dependencies:

```bash
pip install pandas openpyxl matplotlib seaborn reportlab
```

---

### Part 1 – Data Cleaning

**Goal:** Produce `Fenrir_Data_CleanedOrders_v1.csv`

**Steps:**

1. Load the raw CSV into a pandas DataFrame.
2. **Remove duplicates:** Drop rows where `order_id` is duplicated; keep the first occurrence.
3. **Standardise dates:** Convert all values in `order_date` to the format `YYYY-MM-DD`.
   - Handle formats such as `DD/MM/YYYY`, `MM-DD-YYYY`, `Month DD, YYYY`, etc.
4. **Normalise player type:** In the `player_type` column, map all variations to either `New` or `Returning`.
   - Examples: `"new"`, `"NEW"`, `"first time"` → `New`
   - Examples: `"returning"`, `"loyal"`, `"repeat"` → `Returning`
5. **Fill blank totals:** Where `total_amount` is null or blank, recalculate as `unit_price × quantity`.
6. **Verify month coverage:** Confirm records exist for all 12 months (January–December 2025).
7. **Preserve headers:** Do not rename any original column.
8. Export the result as `Fenrir_Data_CleanedOrders_v1.csv` (UTF-8, comma-delimited).

**Acceptance check:**
- Zero duplicate `order_id` values
- All dates in `YYYY-MM-DD` format
- `player_type` contains only `New` / `Returning`
- No blank `total_amount` values
- All 12 months present

---

### Part 2 – Analysis Workbook

**Goal:** Produce `Fenrir_Analysis_Workbook_v1.xlsx`

**Steps:**

1. Open the cleaned CSV in Excel (or use `openpyxl` / `pandas` to build programmatically).
2. Create a sheet named **`KPI Summary`** containing:
   - Total Revenue (sum of `total_amount`)
   - Total Orders (count of `order_id`)
   - Average Order Value (Total Revenue ÷ Total Orders)
   - Returning Player Rate (% of orders where `player_type` = `Returning`)
   - Subscription Order Share (% of orders where product/order type = subscription)
3. Create a sheet named **`Pivot – Category`**: revenue grouped by product category.
4. Create a sheet named **`Pivot – Month`**: revenue grouped by month (Jan–Dec).
5. Create a sheet named **`Data Dictionary`** with two columns: `Column Name` and `Description` — define every column in the cleaned dataset.
6. Create a sheet named **`Dashboard`**:
   - Include at least one chart or KPI visual.
   - Add at least one **slicer or dropdown filter** (e.g., filter by Month, Region, or Category).
7. Save as `Fenrir_Analysis_Workbook_v1.xlsx`.

---

### Part 3 – Chart Exports

**Goal:** Produce exactly **6 PNG chart files**

Generate each chart from the cleaned data or workbook pivots and export as PNG (minimum resolution: 1200 × 800 px).

| File Name                       | Chart Type              | Data Source              |
|---------------------------------|-------------------------|--------------------------|
| `chart_monthly_revenue.png`     | Line or bar chart       | Revenue by month         |
| `chart_revenue_by_category.png` | Bar or pie chart        | Revenue by category      |
| `chart_new_vs_returning.png`    | Stacked bar / donut     | Player type breakdown    |
| `chart_revenue_by_region.png`   | Horizontal bar chart    | Revenue by region        |
| `chart_channel_split.png`       | Donut or bar chart      | Web vs Mobile App orders |
| `chart_top_products.png`        | Horizontal bar chart    | Top 10 products          |

**Brand palette to use:**

```
Deep Navy      : #0D1B2A  (backgrounds / bars)
Electric Purple: #7B2FBE  (primary accent)
Neon Green     : #39FF14  (highlight / callout)
Dark Charcoal  : #1C1C2E  (chart background)
White          : #FFFFFF  (axis labels / titles)
```

**Each chart must include:**
- A descriptive title
- Labelled axes (where applicable)
- A legend (where applicable)
- No overlapping text

---

### Part 4 – Insights Report

**Goal:** Produce `Fenrir_Insights_Report_v1.pdf`

**Steps:**

1. Write a report of **2–3 pages** in plain, non-technical English.
2. **Structure:**
   - **Page 1 – Executive Summary:** What was the business goal and what data was analysed?
   - **Page 2 – Key Findings:** Top two revenue months, leading product category, best region, dominant channel, and New vs Returning split.
   - **Page 3 – Recommendations:** At least three specific, data-backed recommendations for Q1 2026.
3. Embed or reference relevant charts where helpful.
4. Export as `Fenrir_Insights_Report_v1.pdf`.

**Report must name:**
- The top 2 revenue months by name (e.g., "November and December contributed 34% of annual revenue")
- The leading product category
- At least 3 recommendations with supporting data

---

### Folder Structure & Submission

Organise all files inside a single folder named `kaushal_kishor/`:

```
kaushal_kishor/
│
├── overview.txt
├── scope_of_work.txt
├── assets.pdf
├── reference_image.png
├── instructions.md
└── rubrics.txt
```

**Submission Steps:**

1. Initialise a local Git repository inside the folder (or the parent directory).
2. Add all files and commit:
   ```bash
   git init
   git add .
   git commit -m "Fenrir Project – Initial submission"
   ```
3. Push to a **public** GitHub repository.
4. Verify:
   - Repository visibility is set to **Public**
   - All 6 required files are present
   - File names match exactly (case-sensitive)
5. Submit the GitHub repository URL at:
   **https://forms.gle/a5Q8Tm1tPh49N3ws5**

---

### Notes

- Do not rename required files; names are case-sensitive.
- PNG format is mandatory for `reference_image.png` — JPG/JPEG will not be accepted.
- PDF format is mandatory for `assets.pdf`.
- If any acceptance criterion is not met, the submission will be marked incomplete.
