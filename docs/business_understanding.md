# Business Understanding

## 1. Business Context

Upstream oil and gas operations involve extracting hydrocarbons from
reservoirs through producing wells. Production teams need to understand
not only total production, but also differences between wells, operating
availability, production efficiency, and changes in produced-fluid
behavior over time.

A production analytics dashboard can support questions such as:

-   Which wells contribute the most oil?
-   How has oil production changed over the field life?
-   How efficiently are wells operating?
-   How many production days does each well have?
-   Is gas production changing relative to oil production?
-   Is water production becoming more significant relative to oil
    production?

------------------------------------------------------------------------

## 2. Business Objective

The objective of this project is to build an analytical view of upstream
production performance that combines:

1.  field-level production KPIs,
2.  well-level production contribution,
3.  operating-time indicators,
4.  gas-oil relationship,
5.  water-oil relationship, and
6.  cloud-based analytical querying.

The goal is not to build a reservoir simulation or
production-forecasting system. It is a production analytics and
visualization project.

------------------------------------------------------------------------

## 3. Stakeholder Perspective

The intended dashboard audience is a hypothetical upstream
production/operations stakeholder who wants a concise view of production
performance.

The dashboard should therefore:

-   prioritize actionable questions,
-   avoid unnecessary technical complexity,
-   use understandable titles and units,
-   allow well-level filtering,
-   distinguish field-level trends from well-level performance,
-   avoid visuals that require extensive explanation.

------------------------------------------------------------------------

## 4. Key Business Questions

### Production

-   What is the total oil, gas and water production?
-   How many wells are producing?
-   How has oil production changed over time?
-   Which wells contribute the most oil?

### Operational performance

-   How many hours are wells typically on stream?
-   What is the average well uptime?
-   Which wells have lower uptime?
-   Which wells have longer production histories?

### Fluid behavior

-   How does gas production compare with oil production over time?
-   How does water production compare with oil production over time?

------------------------------------------------------------------------

## 5. KPIs and Business Meaning

| KPI | Meaning |
|---|---|
| Total Oil Production | Aggregate oil volume represented in the analytical dataset |
| Total Gas Production | Aggregate gas volume represented in the analytical dataset |
| Total Water Production | Aggregate water volume represented in the analytical dataset |
| Producing Wells | Number of wells represented as producing in the performance view |
| Field Gas-Oil Ratio | Aggregate gas volume divided by aggregate oil volume |
| Average Well Uptime | Average of well-level on-stream hours divided by theoretical available hours |
| Average On-Stream Hours | Average recorded operating time |
| Production Days | Number of distinct production dates represented |

------------------------------------------------------------------------

## 6. Analytical Interpretation Principles

The dashboard is designed to identify patterns and candidates for
investigation. It does not establish causality.

For example:

-   A high Field Gas-Oil Ratio should not automatically be interpreted as proof of
    reservoir pressure depletion.
-   A high water-oil ratio should not automatically mean a well is
    underperforming.
-   Lower uptime should be treated as an operational indicator that may
    warrant investigation.
-   Production contribution should be interpreted together with
    operating history and efficiency metrics.

This distinction is important for an interview-defensible portfolio
project.
