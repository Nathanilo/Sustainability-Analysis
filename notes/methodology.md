# Methodology

## Overview

This document explains the analytical approach, data decisions, segmentation logic, and assumptions behind the **Renewable Energy Effectiveness** analysis (2000–2019).

---

## 1. Scope & Data

### Time Period
- **2000 to 2019** — a full 20-year window chosen to capture the modern renewable energy era while avoiding COVID-19 disruptions, which would introduce anomalous drops in consumption and emissions unrelated to energy policy.

### Geographic Coverage
- **200+ countries** included in the global dataset.
- Country-level data used throughout; no sub-national or regional breakdowns.

### Key Variables
| Variable | Description |
|----------|-------------|
| `Total_CO2` | Total CO₂ emissions per country per year |
| `Energy consumption per capita` | Total energy consumed divided by population |
| `Renewable energy share (%)` | Renewable energy as a percentage of total energy consumption |
| `Carbon intensity` | CO₂ emitted per unit of economic output (GDP-based) |

> **Note:** "Renewable energy share" includes traditional biomass. In lower-income countries, this can inflate the renewable percentage without reflecting modern clean energy infrastructure.

---

## 2. Global Trend Analysis (Tab 1)

### Approach
Three metrics were tracked as annual global averages across all countries in the dataset:

- **Total CO₂ emissions** — summed globally per year
- **Average energy consumption per capita** — mean across all countries per year
- **Average renewable energy share** — mean percentage across all countries per year

### Key Observation
The global renewable share **declined by 3.19 percentage points** (from ~34% in 2000 to ~31% in 2019), despite widespread investment in renewable infrastructure. This is explained by energy demand growing faster than clean capacity was added — not by a reduction in absolute renewable output.

The 2008–2009 dip in per-capita consumption is attributed to the global financial crisis and is treated as a cyclical anomaly, not a structural shift.

---

## 3. Country-Level Champion Analysis (Tab 2)

### Ranking Methodology
Countries were ranked by their **net change in renewable energy share** (percentage points) between 2000 and 2019:

```
Renewable Growth = Renewable Share (2019) − Renewable Share (2000)
```

The **top 10 countries** by this metric were selected as "renewable champions."

### CO₂ Outcome Measurement
For each champion country, CO₂ change over the period was calculated as:

```
CO2_Change_Pct = (CO2_2019 − CO2_2000) / CO2_2000 × 100
```

A negative value = emissions reduction (success). A positive value = emissions increase (failure).

### Carbon Intensity
Used as a secondary lens to assess efficiency rather than raw volume. Useful for countries where economic output changed significantly over the period, as it separates energy policy effects from GDP growth effects.

### Success Rate Finding
Among the top 10 renewable growers, **4 countries reduced CO₂** and **3 countries increased CO₂** (3 were ambiguous/excluded from the binary count). This yields a **57% success rate**, establishing that renewable investment alone does not determine outcomes.

---

## 4. Segmentation Model (Tab 3)

### Rationale
The mixed results in Tab 2 motivated a structural explanation. The hypothesis was that a country's **energy consumption level** determines whether renewable investments translate into emission reductions.

### Segmentation Variables
Countries were classified on two dimensions, using **their average values across the full 2000–2019 period**:

- **X-axis**: Average energy consumption per capita
- **Y-axis**: Average renewable energy share

### Threshold: Median Split
The boundary between "high" and "low" on each axis was set at the **median** of the respective variable across all countries in the dataset. This creates a balanced segmentation without arbitrary absolute thresholds.

> This means "high consumption" and "low consumption" are relative to the global distribution — not absolute energy use levels.

### Four Profiles

| Quadrant | Label | Consumption | Renewables | Count | Share |
|----------|-------|-------------|------------|-------|-------|
| Q1 | Intensive | High | High | 4 | 2.3% |
| Q2 | Optimal | Low | High | 66 | 37.5% |
| Q3 | High Potential | Low | Low | 52 | 29.5% |
| Q4 | Avoid | High | Low | 54 | 30.7% |

**Total: 176 countries** (countries with insufficient data across the full period were excluded).

### Profile Interpretation
- **Q1 (Intensive)** — Achieving high renewable penetration under high consumption demand is extremely rare (only 4 countries globally). Large-scale projects may be viable but carry high risk.
- **Q2 (Optimal)** — The proven model. These countries controlled demand while scaling renewables. Denmark is the benchmark case.
- **Q3 (High Potential)** — Low consumption provides headroom for renewables to directly displace fossil fuels. These are the priority investment targets.
- **Q4 (Avoid)** — High demand with low renewables creates a volume problem renewables alone cannot solve. Bosnia exemplifies the failure mode: +17.7 pp of renewable growth still resulted in +50.9% CO₂ increase due to demand pressure.

---

## 5. Target Country Selection (Tab 3)

### Filter Criteria
From the 52 Q3 countries, candidates were filtered to those with **demonstrated CO₂ reductions** over the period — proof that the low-consumption context has already delivered results, not just theoretical potential.

### Final Candidates

| Country | CO₂ Change | Profile |
|---------|-----------|---------|
| Jamaica | −16.60% | Q3 |
| Cuba | −8.61% | Q3 |
| North Macedonia | −5.25% | Q3 |

**Average across three: −9.69% CO₂**

### Investment Decision
**Jamaica** was selected as the primary recommendation based on:
1. Best absolute CO₂ reduction among Q3 candidates (−16.60%)
2. Confirmed Q3 profile — controlled consumption base prevents the "Bosnia trap"
3. Replicability as a model for other Q3 countries (52 globally)

---

## 6. Limitations & Assumptions

| Item | Notes |
|------|-------|
| **Data ends at 2019** | Post-2019 developments (IRA, REPowerEU, accelerated solar deployment) are not reflected. Findings may underestimate current renewable momentum. |
| **Traditional biomass in renewable share** | Inflates renewable percentages in lower-income countries; does not always represent modern clean energy. |
| **Median split for segmentation** | "High" and "low" are relative to the global sample. Absolute thresholds would shift country classifications. |
| **Country-level averages** | Mask sub-national variation. A country with one high-consumption region and many low-consumption regions may be misclassified. |
| **Carbon intensity denominator** | GDP-based; shifts in economic structure (deindustrialisation, services growth) can reduce carbon intensity independently of energy policy. |
| **Causality** | This analysis is correlational. CO₂ reductions in Jamaica or Denmark cannot be attributed solely to renewable energy expansion; other policy, economic, and demographic factors contribute. |
| **Country exclusions** | Countries with incomplete data across 2000–2019 were excluded from the segmentation model, reducing coverage from 200+ to 176 countries. |

---

## 7. Tools

| Tool | Purpose |
|------|---------|
| Power BI Desktop | Dashboard development, DAX measures, data model |
| Power Query (M) | Data cleaning, reshaping, country normalization |
| DAX | KPI calculations, segmentation logic, period-over-period comparisons |
