# Power BI DAX Methodology

## 1. Overview

DAX (Data Analysis Expressions) was used in Power BI to create calculated measures for the final dashboard.

The measures focus on production ratios and operational performance.

The main calculated measures documented here are:

* Gas-Oil Ratio (GOR)
* Water-Oil Ratio (WOR)
* Average Well Uptime

The calculations use the daily production data and respond dynamically to Power BI filters such as well selection.

---

## 2. Gas-Oil Ratio

### Business Definition

Gas-Oil Ratio (GOR) represents the volume of gas produced relative to the volume of oil produced.

It is calculated as:

```text
GOR = Total Gas Production / Total Oil Production
```

### DAX

```DAX
GOR =
DIVIDE(
    SUM(daily_production[gas_volume]),
    SUM(daily_production[oil_volume]),
    0
)
```

### Interpretation

A higher Gas-Oil Ratio indicates a greater volume of gas produced relative to oil production.

The measure is calculated dynamically based on the selected data context. Therefore, selecting a particular well or time period changes the resulting ratio.

---

## 3. Water-Oil Ratio

### Business Definition

Water-Oil Ratio (WOR) represents the volume of produced water relative to the volume of produced oil.

It is calculated as:

```text
WOR = Total Water Production / Total Oil Production
```

### DAX

```DAX
Water-Oil Ratio =
DIVIDE(
    SUM(daily_production[water_volume]),
    SUM(daily_production[oil_volume])
)
```

### Interpretation

The measure provides additional context about produced fluid behavior.

The corresponding dashboard visual shows the Water-Oil Ratio trend over time at the field level.

---

## 4. Average Well Uptime

### Business Definition

Well uptime represents the proportion of available time during which a well was operating.

For each well:

```text
Well Uptime =
Total On-Stream Hours /
(Total Production Days × 24)
```

The final dashboard KPI represents the **average of the individual well uptime percentages**.

### DAX

```DAX
Average Well Uptime % =
AVERAGEX(
    VALUES(daily_production[wellbore_name]),
    DIVIDE(
        CALCULATE(SUM(daily_production[on_stream_hours])),
        CALCULATE(DISTINCTCOUNT(daily_production[date])) * 24,
        0
    )
)
```

### Why `AVERAGEX` is used

The calculation first evaluates uptime separately for each well.

`VALUES(daily_production[wellbore_name])` creates the set of wells in the current filter context.

For each well, the measure calculates:

```text
On-Stream Hours
÷
Available Hours
```

The resulting well-level percentages are then averaged.

This produces the final dashboard KPI of approximately:

**79.5%**

---

## 5. Uptime Aggregation Consideration

Two different aggregation approaches were encountered during the analysis.

### Well-level average

The final dashboard uses the average of individual well uptime percentages:

**79.5%**

This treats each producing well as an individual unit of comparison.

### Field-level calculation

An alternative calculation divides total on-stream hours across the field by the total available hours across the field.

This produced approximately:

**81.8%**

This calculation is also mathematically valid, but it answers a slightly different question because wells with more observations or available hours have greater influence on the result.

For the final dashboard, **79.5% was selected** because the analysis is intended to compare well-level operational performance and then summarize the average well uptime.

---

## 6. Filter Context

The DAX measures are designed to respond to the Power BI filter context.

For example, when a specific well is selected using the wellbore slicer, the calculations are evaluated using the relevant records for that selection.

This allows the same measures to support both:

* Field-level analysis
* Well-level analysis

The measures can therefore be reused across different dashboard views without creating separate calculations for every well.

---

## 7. Summary

The DAX methodology supports the operational analysis presented in the Power BI dashboard.

| Measure               | Purpose                                                |
| --------------------- | ------------------------------------------------------ |
| Gas-Oil Ratio         | Measures gas production relative to oil production     |
| Water-Oil Ratio       | Measures produced water relative to oil production     |
| Average Well Uptime % | Measures average operational availability across wells |

The measures were intentionally kept focused on descriptive and diagnostic analytics rather than forecasting or predictive modeling.
