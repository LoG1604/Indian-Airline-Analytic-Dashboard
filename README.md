<p align="center">
  <img src="assets/banner.svg" alt="India Airline Analysis: animated banner cycling through Air India, SpiceJet, Akasa Air, Star Air and IndiGo" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI dashboard">
  <img src="https://img.shields.io/badge/Domain-Aviation-12335c?style=for-the-badge" alt="Aviation">
</p>

## About

A **dynamic Power BI dashboard** comparing five Indian airlines: **Air India, IndiGo, SpiceJet, Akasa Air and Star Air**. The plane and KPI cards change with the airline you select.

## Dashboard preview

<p align="center"><img src="assets/overview.png" alt="Air India view with passenger capacity, CO2 per passenger, fuel efficiency and average flight duration" width="100%"></p>
<p align="center"><img src="assets/charts.png" alt="Airline ratings, monthly passenger trend, passengers by airline and estimated profit" width="100%"></p>

## Questions it answers

1. Which airline do customers rate highest?
2. Which airline carries the most passengers?
3. How does passenger traffic change month to month?
4. How is estimated profit split across airlines?
5. What are each airline's capacity, CO₂ per passenger, fuel efficiency and average flight duration?

## Workflow

```mermaid
flowchart LR
    A[Raw data] --> B[Cleaning] --> C[Data model] --> D[Measures] --> E[Dashboard]
```

## Key findings

- **Ratings:** Air India ranks first, just ahead of IndiGo. SpiceJet is lowest.
- **Passengers:** IndiGo (about 2.0M) and Air India (about 1.9M) each carry more than twice as many as SpiceJet or Akasa Air. Star Air is far smaller.
- **Seasonality:** Traffic peaks around April and May every year, with the highest point in 2026 at just over 60K.
- **Profit:** Of the 18.41bn estimated total, the largest share is 11.7bn (61.6%), followed by 4.46bn (23.5%).

## Run it

1. Clone or download this repo.
2. Open the dashboard file in Power BI Desktop.
3. Use the slicers to filter and compare.

## Author

**Lakshay**, Delhi, India
