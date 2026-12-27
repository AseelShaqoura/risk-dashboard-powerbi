# Risk Dashboard — Power BI Starter Package

A ready-to-build package for a **health-risk Power BI dashboard**: a clean risk dataset in Excel, a matching Power BI theme, and a step-by-step Arabic guide with DAX measures, page layout, slicers and design settings.

> The package contains everything needed to assemble the report in **Power BI Desktop**; the `.pbix` file itself is not included — follow the guide (it takes only a few minutes).

---

## What's inside

| File | Purpose |
|---|---|
| `DASHBOARD_RISK_DASHBOARD.xlsx` | Dataset — sheet **`RiskData`** (70 records) with risk level, age group, sex, country, year, qualification, category, incidence status and rating |
| `PowerBI_Risk_Theme.json` | Power BI theme file (`View → Themes → Browse for themes`) |
| `PowerBI_Risk_Dashboard_Guide.md` | Step-by-step build guide (Arabic): import & data types, DAX measures, visuals, slicers, design, refresh & documented results |

## Snapshot of the current data

| Metric | Value |
|---|---|
| Total records | **70** |
| Deaths | **52** |
| Live cases | **18** |
| High-risk records | **19** |
| Mean age | **60.7 years** |
| Mean rating | **89.04** |
| Top country by records | **Egypt — 29 records** |
| Largest age group | **60–69 — 23 records** |

## DAX measures (included in the guide)

| Measure | Definition (Arabic measure names as in the guide) |
|---|---|
| `إجمالي السجلات` | `COUNTROWS(RiskData)` |
| `متوسط التقييم` | `AVERAGE(RiskData[التقييم])` |
| `متوسط العمر` | `AVERAGE(RiskData[Age])` |
| `مخاطر مرتفعة` | `CALCULATE(COUNTROWS(RiskData), RiskData[Risk Level] = "High Risk")` |
| `معدل الوفيات` | Deaths ÷ total records (`DIVIDE`) |
| `نسبة الإناث` | `FEMALE` records ÷ total records (`DIVIDE`) |
| `نسبة المخاطر المرتفعة` | High-risk records ÷ total records (`DIVIDE`) |
| `ترتيب العمر` | Sort column for age groups (`<30` → `70+`), so charts don't sort alphabetically |

## Dashboard layout (from the guide)

- **KPI cards:** total records · mean rating · mean age · high-risk count · death rate.
- **Risk level** donut (Low / Medium / High) and **incidence status** donut (Death / Live).
- **Country** bar chart, **age group** column chart (sorted by the age-order column), **yearly trend** line chart, **sex** chart.
- **Slicers:** country, risk level, incidence status, sex, age group, incidence year, category, qualification.
- **Design:** 16:9 page, light background `#F4F7FA`, navy headings `#17324D`, RTL Arabic layout.

## How to build

1. Open **Power BI Desktop → Get data → Excel workbook** → select `DASHBOARD_RISK_DASHBOARD.xlsx` → load the **`RiskData`** sheet → rename the table to `RiskData`.
2. In Power Query, set types: `التقييم` decimal, `Incidence  year` whole number, `Age` whole number, the rest text.
3. **View → Themes → Browse for themes** → choose `PowerBI_Risk_Theme.json`.
4. Add the measures above via **Modeling → New measure**, then place the visuals and slicers as described in `PowerBI_Risk_Dashboard_Guide.md`.
5. To refresh later: update the Excel sheet (add new rows inside the `RiskData` table), save, and press **Refresh** in Power BI.

## Notes

- The dataset is a small practice dataset (70 records) intended to demonstrate the full build process: data typing, DAX measures, sort-column logic, RTL layout and slicer design.
- Figures shown above are computed directly from the `RiskData` sheet.
