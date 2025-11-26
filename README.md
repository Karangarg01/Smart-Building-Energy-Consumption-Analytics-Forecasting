# Smart Building Energy Consumption Analytics & Forecasting

## Project Overview
This project focuses on analyzing smart building energy consumption patterns and forecasting future electricity usage using Power BI. The system provides key performance metrics that help in optimizing power usage, identifying high-impact variables such as temperature and household size, and reducing peak-hour load. The insights and predictions support data-driven energy management decisions—aligned with smart building sustainability goals.

---

## Objectives
- Monitor and visualize building-level energy consumption trends
- Identify usage patterns based on household size, AC availability, and temperature
- Analyze peak-hour energy load behavior
- Forecast future energy consumption to support demand planning and cost optimization

---

## Tech Stack
| Technology | Usage |
|------------|--------|
| **Power BI** | Dashboard & forecasting |
| **Power Query** | ETL (Extract, Transform & Load) |
| **DAX** | KPI calculations |
| **Data Modeling** | Star schema using DimDate |
| **CSV Dataset** | Historical energy logs |

---

## Dataset Description
Dataset includes smart home energy usage observations:

| Column Name | Description |
|------------|------------------------------|
| `Household_ID` | Unique ID per household |
| `Date` | Date of energy reading |
| `Energy_Consumption_kWh` | Total daily energy use |
| `Household_Size` | Number of residents |
| `Avg_Temperature_C` | Avg external temperature |
| `Has_AC` | AC usage flag (Yes/No) |
| `Peak_Hours_Usage_kWh` | Consumption during peak hours |

---

## Power BI Dashboard Features
| Feature | Description |
|--------|-------------|
| KPI Cards | Total energy usage, peak consumption, avg per household |
| Peak hour usage analysis | Identify high-demand time windows |
| AC vs non-AC comparison | Understand cooling system influence |
| Temperature vs consumption | Correlation visualization |
| Household size vs usage | Consumption scaling behavior |
| Forecasting | Future consumption projection |

---

## Forecasting
Power BI’s built-in time-series forecasting model was applied to peak-hour usage trends.
The dotted extended trend shows predicted future demand and confidence intervals.

**Use case goals:**
- Reduce peak-hour pressure on grids
- Enable proactive energy allocation & automation
- Support demand response strategies

---

## Key Insights
- **AC households consume significantly more energy**, indicating HVAC optimization opportunities.
- **Energy usage spikes between 6 PM – 10 PM**, confirming evening peak-hour load.
- **Higher temperature strongly correlates with increased usage**, driven by cooling appliance usage.
- **Bigger families (5–6 members) consume nearly 3× more power** than smaller households.
