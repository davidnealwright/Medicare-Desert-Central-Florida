# Medicare Desert: Primary Care Access in Central Florida

**Analyzing primary care gaps for Medicare beneficiaries across five Central Florida counties**

![Dashboard Overview](dashboard/screenshots/01_dashboard.png)

---

## The Question

Does every Medicare beneficiary in Central Florida have meaningful access to a primary care provider — or are some communities being left behind?

This project investigates that question using federal enrollment and provider data across five counties: **Lake, Orange, Seminole, Volusia, and Sumter**.

---

## Key Findings

- **36,535 primary care providers** across the five-county study area
- **702,075 Medicare beneficiaries** across the five-county study area
- **Seminole County is a statistical outlier** — dramatically fewer providers per 1,000 beneficiaries than any neighboring county, despite being surrounded by suburban density
- **Southwest Volusia County** (DeLand, Orange City, Deltona, DeBary) emerges as the clearest geographic Medicare Desert — large beneficiary population, sparse provider coverage, and limited proximity to major hospital systems
- **Sumter County** (~67% Medicare penetration due to The Villages) shows adequate provider ratios, suggesting retirement-community economics drive supply
- Provider clustering near Orange County hospital systems appears to artificially deflate Seminole County's accessible supply — providers are technically in the county but concentrated near the Orange County border

![ZIP Code Bubble Map](dashboard/screenshots/02_zip_map.png)

---

## Data Sources

| Dataset | Source | Records |
|---|---|---|
| National Plan and Provider Enumeration System (NPPES) | CMS | 634,992 Florida providers extracted; 36,535 matched to five-county study area |
| Physician and Other Practitioner Enrollment File (PPEF) | CMS | Medicare-enrolled providers |
| Medicare Monthly Enrollment | CMS | 702,075 beneficiaries, Feb 2026 |
| ZCTA-to-County Crosswalk | U.S. Census Bureau | 88.9% match rate |

---

## Methodology

1. **Extraction** — Processed the 11GB NPPES national file using chunked pandas iteration to isolate 634,992 Florida providers
2. **Enrollment join** — Joined NPPES to CMS PPEF data to filter for active Medicare-enrolled primary care providers
3. **Geographic mapping** — Mapped ZIP codes to five target counties using Census ZCTA-to-county crosswalk
4. **Ratio calculation** — Calculated providers per 1,000 beneficiaries at both county and ZIP code level
5. **Visualization** — Built interactive Power BI dashboard with county comparison charts and ZIP-level bubble map

---

## Tools & Technologies

- **Python / pandas** — data extraction, cleaning, and joins
- **Power BI Desktop** — dashboard and visualizations
- **CMS Open Data** — primary data source
- **U.S. Census Bureau** — geographic crosswalk

---

## Repository Structure

```
medicare-desert-central-florida/
├── README.md
├── dashboard/
│   ├── Medicare_Desert_Dashboard.pbix
│   └── screenshots/
│       ├── 01_dashboard.png
│       └── 02_zip_map.png
├── data/
│   ├── providers_5county_final.csv
│   ├── Medicare_Monthly_Enrollment_Feb_2026.xlsx
│   └── ppef_florida_primarycare_clean.xlsx
└── notebooks/
```

---

## Background & Motivation

This project grew out of 18 months of direct Medicare sales experience in Central Florida. Working with beneficiaries across the region, a pattern became clear: the assumption that primary care is equally accessible across suburban counties does not match the reality on the ground — particularly in communities west of Daytona Beach and in Seminole County neighborhoods distant from major hospital corridors.

The data confirms what those conversations suggested.

---

## Author

**David Neal Wright**
Data Analyst | Healthcare Analytics | Power BI | Python | SQL
[GitHub](https://github.com/davidnealwright) | [LinkedIn](https://linkedin.com/in/davidnealwright)

---

*Data current as of February 2026. Project is actively developed.*
