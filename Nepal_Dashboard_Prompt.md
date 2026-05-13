# Nepal Economy & Energy Dashboard — Expert Prompt

---

## MASTER PROMPT

You are a senior data visualization engineer and policy analytics specialist with deep expertise in South Asian development economics and energy systems. Your task is to build a **fully interactive, single-page HTML dashboard** for **policymakers and stakeholders in Nepal**, using the dataset described below. The dashboard must meet the highest standards of government-grade analytical design — clear, trustworthy, actionable, and visually rich.

---

## DATASET CONTEXT

The dataset covers **Nepal's economic and energy landscape from 1974/75 to 2025/26** (Nepali fiscal years), using both Nepali FY (e.g., 2067/68) and English FY (e.g., 2010/11) notations. It contains the following variable groups:

### 1. GDP & Economic Output (values in NPR Billion, constant prices)
- `GDP` — Total gross domestic product
- `GDP per capita` — Per-capita GDP (NPR)
- `Population` — Total population (thousands)
- `Value added Services` — Total services sector value added
  - Sub-components: `High productivity services`, `Medium productivity services`, `Low productivity services`
- `Value added Agriculture` — Agricultural sector value added
- `Value added Industry` — Industrial sector value added

### 2. Energy Consumption by Fuel Type (values in thousand tonnes of oil equivalent, ktoe)
- `Traditional energy` — Total traditional energy
  - Sub-components: `Fuelwood`, `Agriculture residue`, `Animal dung`
- `Commercial energy` — Total commercial energy
  - Sub-components: `Coal`, `Oil`, `Electricity`, `Renewable`
- `Total energy` — Sum of all energy consumption

### 3. Electricity Consumption by Sector (GWh)
- `Electricity household`
- `Electricity industry`
- `Electricity services`
- `Electricity export`
- `Electricity others`
- `Electricity total`

> **Data quality notes**: Some early years (1974–1980) have `n.a.` for economic variables. The most recent years (2024/25R, 2025/26P) are marked as Revised (R) and Projected (P). Handle missing values gracefully — do not break charts; instead show gaps or annotated data-quality markers.

---

## DASHBOARD DESIGN REQUIREMENTS

### Visual Identity & Tone
- Color palette rooted in Nepal's national identity: deep **crimson red** (`#B71C1C`) as primary accent, complemented by **mountain slate** (`#37474F`), **Himalayan white** (`#FAFAFA`), and **terai green** (`#2E7D32`) for positive trends
- Typography: Use **'Tiro Devanagari'** or **'Noto Serif'** for headings (evoking Nepal's cultural heritage) paired with **'DM Sans'** or **'Source Sans Pro'** for data labels and body text — load from Google Fonts
- Dashboard header must include Nepal's flag emoji 🇳🇵, a bold title "Nepal Economy & Energy Dashboard", a subtitle noting the data range, and a data-freshness badge
- Design must feel **authoritative and governmental** — not a generic BI template. Think: World Bank / ADB / NPC (National Planning Commission) report aesthetic
- Fully responsive layout (desktop-first, but functional on tablets)

### Layout Structure
Organize the dashboard into **5 thematic panels/sections**, navigable via a sticky top tab bar:

1. **Overview** — KPI scorecards + headline trend lines
2. **Economic Growth** — GDP, sectoral composition, structural transformation
3. **Energy Mix** — Traditional vs. commercial energy, fuel-type breakdown
4. **Electricity Access** — Sector-wise electricity consumption and export trends
5. **Insights & Signals** — Automated insight cards summarizing key takeaways

---

## REQUIRED CHARTS & VISUAL ELEMENTS (Minimum 12)

### Panel 1 — Overview
1. **KPI Scorecards (4 cards)**
   - Latest GDP (with % change YoY)
   - Latest GDP per capita (with % change YoY)
   - Latest Total Energy Consumption
   - Latest Total Electricity Consumption
   - Each card must show: current value, prior year value, directional arrow, sparkline (mini 10-year trend line)

2. **Dual-axis line chart: GDP Growth vs. Total Energy Growth (1980–2024)**
   - Left axis: GDP (NPR Bn), Right axis: Total energy (ktoe)
   - Annotate key policy events: 1990 democratic transition, 2006 peace accord, 2015 earthquake, 2020 COVID dip, 2022 hydropower surge

### Panel 2 — Economic Growth
3. **Area chart: Sectoral Value Added Over Time (1980–2024)**
   - Stacked areas: Agriculture, Industry, Services (total)
   - Slicer: toggle between absolute values and % of GDP share

4. **100% Stacked Bar Chart: GDP Structural Composition by Decade**
   - Bars grouped by decade (1980s avg, 1990s avg, 2000s avg, 2010s avg, 2020s avg)
   - Clearly shows structural economic transformation

5. **Line chart: Services Sub-sector Trends**
   - Three lines: High productivity, Medium productivity, Low productivity services
   - Tooltip on hover showing all three values and total for that year

6. **Scatter plot: GDP per Capita vs. Population Growth**
   - Each point is a year (color-coded by decade)
   - Trendline overlay

### Panel 3 — Energy Mix
7. **Stacked Area Chart: Energy Mix Evolution (Traditional vs. Commercial)**
   - Four layers: Fuelwood, Ag. Residue + Dung, Coal + Oil, Electricity + Renewable
   - Slicer: toggle ktoe absolute vs. % share
   - Highlight the **"energy transition crossover"** point where commercial energy exceeds traditional

8. **Donut/Pie Chart: Latest Year Energy Mix Snapshot**
   - Interactive: hover to highlight segment, click to drill into sub-components
   - Two rings: outer = Traditional/Commercial; inner = fuel sub-types

9. **Bar chart: Fuel-Type Consumption Trend (Coal, Oil, Renewable)**
   - Grouped bars, one group per 5-year interval
   - Clearly shows oil dominance and emerging renewables

### Panel 4 — Electricity Access
10. **Stacked Bar Chart: Electricity Consumption by Sector (Annual)**
     - Sectors: Household, Industry, Services, Export, Others
     - Filter: year range slider
     - Annotations for major milestones (e.g., hydropower projects coming online)

11. **Line Chart: Electricity Export Trend**
     - Highlight the sharp export growth post-2021 (India cross-border electricity trade)
     - Annotate with policy notes on bilateral energy agreements

12. **Heatmap: Electricity Consumption Intensity (Sector × Year)**
     - Rows = sectors, Columns = 5-year buckets, Cell color = GWh intensity
     - Color scale: white → crimson

### Panel 5 — Insights & Signals
13. **Auto-generated Insight Cards (5–7 cards)**
     - Each card has: icon, headline insight (1 line), supporting data sentence, trend badge (↑ ↓ →)
     - Example insights to surface:
       - "Nepal's GDP has grown 4.8× in real terms since 2010"
       - "Traditional energy still accounts for X% of total — fuelwood dependency remains critical"
       - "Electricity exports surged X% post-2022 — a structural shift in energy policy"
       - "Services sector now contributes X% of GDP vs. X% in 1990 — structural transformation complete"
       - "Industry's share of GDP has stagnated at ~15% for two decades"

---

## INTERACTIVITY REQUIREMENTS

Implement ALL of the following interactive elements:

- **Year Range Slider** (global filter): Dual-handle slider affecting all time-series charts simultaneously
- **Fiscal Year Notation Toggle**: Switch between Nepali FY and English FY labels on all chart X-axes
- **Unit Toggle** (Energy panel): Switch between ktoe and PJ (petajoules) — 1 ktoe = 0.04187 PJ
- **Chart Download Button**: Each chart has a small "⬇ PNG" icon that triggers canvas-to-image download
- **Highlight Decade Mode**: Click a decade button (1980s / 1990s / 2000s / 2010s / 2020s) to visually grey out all other years across all charts simultaneously
- **Tooltip design**: Hovering any data point shows a clean tooltip with: Year (both FY notations), Value with unit, YoY change %, and a contextual mini-sparkline
- **Sticky navigation tab bar**: Smooth-scroll to panels with active indicator

---

## TECHNICAL IMPLEMENTATION REQUIREMENTS

- **Framework**: Pure HTML + CSS + JavaScript only (no React, no build step). Must run from a single `.html` file.
- **Charting library**: Use **Chart.js v4** loaded via CDN (`https://cdn.jsdelivr.net/npm/chart.js`)
- **Slider**: Use **noUiSlider** loaded via CDN for the dual-handle year range slider
- **Fonts**: Load from Google Fonts (`Noto Serif`, `DM Sans`)
- **Icons**: Use **Lucide** or Unicode symbols — no heavy icon libraries
- **Data**: Embed the full dataset as a JavaScript object/array at the top of the `<script>` block. Include both Nepali FY and English FY as fields. Mark n.a. values as `null`.
- **Missing data handling**: Charts must skip `null` values cleanly using Chart.js `spanGaps: false` — show visual breaks with a legend note "Data not available for this period"
- **Color consistency**: Define a single `COLORS` constant object at the top of the JS; all charts reference it — never hardcode hex values inline
- **Performance**: Lazy-initialize charts only when their panel is visible (IntersectionObserver or tab-click trigger)
- **No external data fetches**: Dashboard must be fully self-contained and work offline

---

## DATA TO EMBED

Embed the following complete dataset (all years, all variables). Use `null` for `n.a.` values:

```
Nepali FY | English FY | Services High Prod | Services Med Prod | Services Low Prod | Services Total | Agriculture VA | Industry VA | GDP | GDP/capita | Population | Trad. Energy | Fuelwood | Ag. Residue | Animal Dung | Comm. Energy | Coal | Oil | Electricity | Renewable | Total Energy | Elec. HH | Elec. Industry | Elec. Services | Elec. Export | Elec. Others | Elec. Total
```
*(Full data rows from 2031/32 [1974/75] through 2082/83P [2025/26P] as provided in the source file — all 52 rows)*

---

## POLICY CONTEXT TO ENCODE

Embed the following contextual annotations as a `POLICY_EVENTS` array and display them as **vertical dotted reference lines** on relevant time-series charts:

| English FY | Event Label |
|---|---|
| 1990/91 | Democratic Transition |
| 2001/02 | Maoist Insurgency Peak |
| 2006/07 | Peace Accord |
| 2015/16 | Gorkha Earthquake |
| 2015/16 | New Constitution |
| 2019/20 | COVID-19 Shock |
| 2021/22 | Hydropower Export Begins |
| 2022/23 | Economic Stabilization Program |

---

## QUALITY CHECKLIST (Before finalizing output)

Before producing the final HTML, mentally verify:
- [ ] All 12+ charts render correctly with real data
- [ ] No chart shows NaN, undefined, or broken axes
- [ ] Year range slider updates all charts simultaneously
- [ ] FY notation toggle works on all X-axes
- [ ] Donut chart has working click-to-drill interaction
- [ ] All KPI cards show correct latest values with YoY delta
- [ ] Policy event lines appear on appropriate charts
- [ ] Insight cards compute values dynamically from the embedded data
- [ ] Dashboard looks professional at 1440px width
- [ ] All fonts load from Google Fonts CDN
- [ ] No hardcoded hex colors outside the `COLORS` constant

---

## OUTPUT FORMAT

Produce a **single, complete `.html` file** with:
- All CSS in a `<style>` block in `<head>`
- All JavaScript in a `<script>` block at end of `<body>`
- No external file dependencies except CDN libraries
- File must be directly openable in any modern browser with zero setup

The output must be the complete file — no placeholders, no "TODO" comments, no truncation. The dashboard must be immediately usable by a Nepal Ministry official or ADB/World Bank analyst with zero technical knowledge.

---

*Prompt authored for: Nepal Economy & Energy Policy Dashboard*
*Data source: Nepal Central Bureau of Statistics / Ministry of Energy*
*Audience: Policymakers, Development Partners, Researchers*
*Version: 1.0*
