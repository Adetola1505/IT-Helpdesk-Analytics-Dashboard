
# 📊 IT Helpdesk Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge)

## Project Overview

An interactive IT service desk and incident management dashboard developed using Microsoft Power BI to analyze 100 support tickets, monitor operational performance, evaluate resolution efficiency, and identify opportunities for service improvement.

## Dashboard Preview

![IT Helpdesk Analytics Dashboard](dashboard-preview.png.png)

## Business Objectives

- Monitor IT support ticket volume and status.
- Identify unresolved and high-priority incidents.
- Evaluate ticket resolution efficiency.
- Analyze departmental support needs.
- Support data-driven IT operations decisions.

## Tools & Technologies

- Microsoft Power BI Desktop
- Microsoft Excel
- Power Query
- DAX (Data Analysis Expressions)
- Conditional Formatting
- Data Visualization

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Tickets | 100 |
| Closed Tickets | 52 |
| Open Tickets | 48 |
| Closure Rate | 52% |
| Average Resolution Time (Closed Tickets) | 8.44 |
| High-Priority Tickets | 28 |
| Medium-Priority Tickets | 36 |
| Low-Priority Tickets | 36 |

## Dashboard Features

- Five dynamic KPI cards
- Monthly ticket volume analysis
- Color-coded status and priority charts
- Interactive department, priority, and status filters
- Detailed ticket records with conditional formatting
- Custom DAX measures that respect filter context

## DAX Calculations

### Total Tickets

```dax
Total Tickets = DISTINCTCOUNT(Tickets[TICKETID])
```

### Closed Tickets

```dax
Closed Tickets =
COALESCE(
    CALCULATE(
        [Total Tickets],
        KEEPFILTERS(Tickets[STATUS] = "Closed")
    ),
    0
)
```

### Open Tickets

```dax
Open Tickets =
COALESCE(
    CALCULATE(
        [Total Tickets],
        KEEPFILTERS(Tickets[STATUS] = "Open")
    ),
    0
)
```

### Closure Rate

```dax
Closure Rate =
DIVIDE([Closed Tickets], [Total Tickets], 0)
```

### Average Resolution Time

```dax
Average Resolution Time =
CALCULATE(
    AVERAGE(Tickets[RESTIME]),
    KEEPFILTERS(Tickets[STATUS] = "Closed")
)
```

## Key Business Insights

- 52% of support tickets have been closed.
- 48% of tickets remain unresolved.
- High-priority incidents represent 28% of total tickets.
- Ticket volume increased from February to March.
- The average resolution time for closed tickets is 8.44.

## Business Recommendations

- Prioritize unresolved high-priority incidents.
- Investigate increases in monthly ticket volume.
- Monitor resolution performance across departments.
- Evaluate staffing and resource allocation.
- Establish service-level agreement (SLA) targets.

## Project Files

The repository includes:

- Interactive Power BI dashboard (.pbix)
- Excel ticket dataset
- Dashboard preview image
- PDF project report
- README documentation

## How to Use

1. Download the Power BI dashboard file.
2. Open the file using Microsoft Power BI Desktop.
3. Explore the dashboard using the interactive filters.
4. Review the KPIs, charts, and detailed ticket records.

## Skills Demonstrated

- Business Intelligence
- Data Analysis
- Data Transformation
- DAX and Filter Context Management
- KPI Development
- Dashboard Design
- IT Service Management Analytics
- Business Reporting
- Technical Documentation

## Author

**Maryam Adigun-Hammed**

Information Technology | Data Analytics | Business Intelligence

Kennesaw State University

[GitHub Profile](https://github.com/Adetola1505)
