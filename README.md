
# 📊 IT Help Desk Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-742774?style=for-the-badge)
![Data Analytics](https://img.shields.io/badge/Data%20Analytics-9370DB?style=for-the-badge)

## 📌 Project Overview

This project uses Microsoft Power BI to analyze IT service desk ticket data and evaluate operational performance.

The dashboard transforms raw ticket data into meaningful visualizations that support IT service management, performance monitoring, and data-driven decision-making.
## 📊 Dashboard Preview

![IT Service Desk Dashboard](dashboard-preview.png.png)

## 🎯 Business Objectives

- Evaluate IT help desk performance.
- Analyze average ticket resolution times.
- Identify trends in ticket volume.
- Monitor ticket distribution by priority and status.
- Support operational efficiency and resource allocation.

## 🛠️ Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Microsoft Excel | Source dataset |
| Power Query | Data cleaning and transformation |
| Data Visualization | Performance monitoring and reporting |

## 📊 Key Performance Indicators

- Average ticket resolution time
- Ticket distribution by priority
- Ticket distribution by status
- Ticket volume trends

## 🔍 Analytical Approach

1. Import the IT service dataset into Power BI.
2. Clean and transform the data using Power Query.
3. Identify relevant performance indicators.
4. Develop visualizations to explore ticket patterns.
5. Present operational metrics through a dashboard.

## 📈 Dashboard Preview

[View the Power BI Dashboard (PDF)](./First%20data%20SET.pdf)


## 📈 Key Performance Indicators (KPIs)

| Metric | Result |
|---|---:|
| Total Tickets | 100 |
| Closed Tickets | 52 |
| Open Tickets | 48 |
| Ticket Closure Rate | 52.00% |
| Average Resolution Time (Closed Tickets) | 8.44 |
| High-Priority Tickets | 28 |
| Medium-Priority Tickets | 36 |
| Low-Priority Tickets | 36 |

These KPIs provide insight into service desk
performance, ticket backlog, resolution efficiency,
and incident prioritization.

## 🧮 DAX Calculations

Custom DAX measures were developed to calculate performance metrics and dynamically respond to dashboard filters.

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
Closure Rate = DIVIDE([Closed Tickets], [Total Tickets], 0)
```

These measures demonstrate DAX proficiency, filter context management, conditional aggregation, and dynamic KPI reporting.
## 📁 Repository Contents

| File | Description |
|---|---|
| IT_Service_Data.xlsx | Source dataset |
| First data SET.pdf | Exported dashboard report |
| README.md | Project documentation |

## 📈 Key Findings

The analysis of 100 IT service tickets revealed the following:

| Performance Metric | Result |
|---|---:|
| Total Tickets | 100 |
| Closed Tickets | 52 |
| Open Tickets | 48 |
| Ticket Closure Rate | 52% |
| Average Resolution Time | 7.80 |
| High-Priority Tickets | 28% |
| Medium-Priority Tickets | 36% |
| Low-Priority Tickets | 36% |

### Analytical Insights

- 48% of tickets remain open, indicating a substantial unresolved workload.
- High-priority tickets account for 28% of all service requests.
- Medium- and low-priority tickets each represent 36% of total ticket volume.
- The ticket closure rate is 52%, highlighting an opportunity to investigate service desk efficiency.

## 💡 Business Recommendations

- Investigate the causes of unresolved tickets.
- Prioritize open high-priority service requests.
- Monitor ticket resolution times against service-level targets.
- Evaluate staffing and resource allocation based on ticket volume.
- Introduce regular performance reporting to track improvements.
## 💡 Business Applications

This dashboard can support IT service teams in:

- Monitoring service desk performance.
- Identifying potential resolution bottlenecks.
- Prioritizing support requests.
- Improving resource allocation.
- Making informed operational decisions.

## 🚀 Future Improvements

- Add service-level agreement (SLA) tracking.
- Analyze technician-level performance.
- Incorporate automated data refresh.
- Develop additional performance indicators.

## 👩🏽‍💻 Author

**Maryam Adigun Hammed**

Information Technology | Data Analytics | Business Intelligence

Kennesaw State University | Class of 2027

[GitHub Profile](https://github.com/Adetola1505)
