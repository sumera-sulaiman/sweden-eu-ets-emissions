# Sweden's EU ETS emissions by sector, 2013–2025

How much do Sweden's biggest industrial sites emit, which sectors lead, and how has that changed over 13 years? I used the EU Emissions Trading System (EU ETS) verified emissions data to find out, with Python for the analysis and Power BI for the dashboard.

![Power BI dashboard](images/powerbi_dashboard.png)

## Key findings

- **Emissions fell by about 20%.** Swedish industrial sites in the EU ETS went from 20.1 Mt CO₂e in 2013 to 16.2 Mt CO₂e in 2025.
- **Just 10 sites make up about 60% of the total.** SSAB Luleå alone emitted 2.9 Mt in 2025.
- **Steel looks like it rose 45%, but mostly it didn't.** The steel sector went from 3.35 Mt (2013) to 4.86 Mt (2025). Most of that jump comes from how the data is recorded. A Luleå power plant (Luleå KVV) disappears from the data after 2019, while SSAB Luleå's emissions rise at the same time. Taken together, the two went from 3.2 Mt in 2018 to 2.9 Mt in 2025.
- **One of the top 10 sites is in Linköping, where I'm based.** Gärstadverket, the city's waste-to-energy plant, emitted 0.32 Mt in 2025, mainly from fossil plastic in waste.

![Summary of findings](images/linkedin_summary.png)

## What I did

1. Loaded the European Commission's 2025 verified emissions file (about 19,000 installations across the EU ETS)
2. Filtered to Sweden (950 rows) and turned text entries such as "Excluded" into empty values, so only real numbers are counted
3. Matched each installation's activity code to its sector name
4. Left out aviation (code 10) and maritime (code 50), since they are not fixed sites in Sweden
5. Calculated totals by sector and by year (2013–2025) and found the top 10 sites
6. Saved the cleaned data as a CSV and built a Power BI dashboard on it (Power Query unpivoting, a DAX measure and Top N filters)

## Files

| File | What it is |
|---|---|
| `sweden-eu-ets-emissions-by-sector.ipynb` | The Python notebook (pandas) |
| `data/sweden_ets_sites_2013_2025.csv` | Cleaned data, Swedish stationary sites, 2013–2025 |
| `images/powerbi_dashboard.png` | The Power BI dashboard |
| `images/linkedin_summary.png` | One-page summary of the findings |

The notebook is also on Kaggle, where you can run it in the browser.
👉 [View the notebook on Kaggle](https://www.kaggle.com/code/sumeras/sweden-eu-ets-emissions-by-sector)

## Data source

European Commission, EU ETS verified emissions for 2025 (`verified_emissions_2025_en.xlsx`), from the Union Registry. [Publication of the Verified Emissions Report 2025](https://climate.ec.europa.eu/news-other-reads/news/publication-verified-emissions-report-2025-2026-02-18_en)

The raw file is not included here because of its size. Download it from the European Commission to rerun the notebook.

## Limitations

- Covers only installations in the EU ETS, not all of Sweden's emissions
- Changes in how sites are registered (such as Luleå KVV) can look like real changes in emissions, so sector trends need checking site by site
- Verified emissions are reported by the operators and checked by accredited verifiers. I used them as published.

## Tools

Python (pandas) · Kaggle · Power BI (Power Query, DAX)

---

*A self-directed learning project by Sumera Sulaiman S, MSc Science for Sustainable Development, Linköping University.*
