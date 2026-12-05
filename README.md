# Customer Behaviour Segmentation (Project 04 — CadetX)

## Project Overview
This project segments EV charging hubs into distinct operational and customer personas using `ev_charging_dataset.xlsx` (43 charging stations across regions)[span_1](start_span)[span_1](end_span)[span_2](start_span)[span_2](end_span)[span_3](start_span)[span_3](end_span). Using Python (`pandas`, `numpy`, `scikit-learn`) and Power BI, the workflow engineers station maturity and regional capacity benchmarks, applies **K-Means** and **DBSCAN** clustering, assigns business personas, and delivers an interactive segmentation dashboard[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span)[span_6](start_span)[span_6](end_span).

---

## Repository Contents
* `Project4_Customer_Behaviour_Segmentation.ipynb` — End-to-end Python notebook for data preparation, feature engineering, K-Means & DBSCAN clustering, persona assignment, and summary exports[span_7](start_span)[span_7](end_span)[span_8](start_span)[span_8](end_span).
* `Project4_Feature_Engineered_Stations.csv` — Station-level dataset enriched with regional benchmarks, capacity shares, cluster labels, and assigned personas[span_9](start_span)[span_9](end_span).
* `Project4_Segment_Revenue_Usage_Summary.csv` — Aggregated segment KPIs comparing station count, charger capacity, estimated daily kWh, and monthly revenue share[span_10](start_span)[span_10](end_span).
* `Project4_Customer_Segmentation.pbix` — Interactive Power BI dashboard visualizing segment performance, cluster separation, and regional filters[span_11](start_span)[span_11](end_span)[span_12](start_span)[span_12](end_span).

---

## Methodology
1. **Feature Engineering:** Computed `station_age_yrs`, regional aggregates (`region_total_chargers`, `region_station_count`, `region_avg_chargers`), relative capacity ratios (`charger_share_in_region`, `charger_vs_region_avg`), and estimated daily kWh and monthly revenue metrics.
2. **Clustering Models:**
   * **K-Means (`k = 4`):** Standardized continuous features via `StandardScaler` and segmented hubs into four behavioral tiers (Silhouette Score: `0.339`)[span_13](start_span)[span_13](end_span).
   * **DBSCAN (`eps = 1.3`, `min_samples = 2`):** Identified dense hub clusters alongside `5` anomalous/outlier stations (`DBSCAN_Cluster = -1`)[span_14](start_span)[span_14](end_span).
3. **Persona Mapping:** Ranked clusters by average charger capacity and usage intensity into four operational personas[span_15](start_span)[span_15](end_span)[span_16](start_span)[span_16](end_span).

---

## Key Segment Insights
| Customer Persona | Stations | Total Chargers | Est. Daily kWh | Revenue Share |
| :--- | :---: | :---: | :---: | :---: |
| **High-Frequency Power Hubs** | 13 | 77 | 9,240.0 | **38.69%** |
| **Public / Regional Hubs** | 13 | 47 | 5,640.0 | **23.62%** |
| **Daily Commuter Hubs** | 10 | 44 | 5,280.0 | **22.11%** |
| **One-Time / Low-Volume Hubs** | 7 | 31 | 3,720.0 | **15.58%** |[span_17](start_span)[span_17](end_span)

---

## Strategic Recommendations
* **Protect Core Revenue Drivers:** Prioritize preventive maintenance, charger uptime SLAs, and capacity expansion across **High-Frequency Power Hubs** (`38.69%` of estimated monthly revenue) and review the `5` **DBSCAN outlier stations** for specialized operational needs[span_18](start_span)[span_18](end_span).
* **Boost Mid-Tier Utilization:** Introduce commuter peak-hour incentives and regional app visibility across **Public / Regional Hubs** and **Daily Commuter Hubs** to increase repeat charging volume.

---

## Tools & Technologies
* **Python:** `pandas`, `numpy`, `scikit-learn` (StandardScaler, K-Means, DBSCAN, Silhouette Score)
* **BI & Visualization:** Microsoft Power BI Desktop
*
