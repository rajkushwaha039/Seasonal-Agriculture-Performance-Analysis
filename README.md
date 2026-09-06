# 🌾 Seasonal Agriculture Performance Analysis

A data analytics project exploring how agricultural performance — yield, resource usage, and economic outcomes — varies across the **Kharif, Rabi, and Zaid** cropping seasons in India.

> **VOIS AICTE Batch 1 (2026–2027) — Major Project**
> **Author:** Himanshu Kumar

---

## 📌 Overview

Agricultural performance is shaped by seasonal variation in weather, soil conditions, farming practices, resource use, and market forces. Raw agricultural data, on its own, doesn't clearly explain how performance shifts from one season to another.

This project analyzes a farm-level dataset spanning **8 Indian states**, **8 crops**, and **3 seasons** to uncover meaningful seasonal patterns, trends, relationships, and differences in agricultural performance — and to turn those findings into evidence-based recommendations.

## 🎯 Objective

- Explore, clean, and prepare the seasonal agriculture dataset
- Examine how agricultural performance varies across seasons
- Identify seasonal patterns and relationships between environment, resource use, yield, and economics
- Compare crops, states, and irrigation methods across seasons
- Apply statistical tests to validate observed differences
- Draw data-driven conclusions and recommendations for seasonal agricultural planning

## ❓ Key Analytical Questions

1. How does yield and production vary across seasons?
2. What environmental conditions (rainfall, temperature, humidity) characterize each season?
3. How does resource usage (fertilizer, pesticide, water) differ by season?
4. Are there significant relationships between environmental conditions and yield?
5. How do economic outcomes (cost, revenue, profit) vary across seasons?
6. Which crops and states perform best in which season?
7. Does irrigation method affect yield and water efficiency across seasons?
8. Are disease/pest risks and yield differences across seasons statistically significant?
9. What actionable recommendations emerge for seasonal agricultural planning?

## 📂 Repository Contents

```
├── Seasonal_Agriculture_Performance_Analysis.ipynb   # Main analysis notebook (Google Colab-ready)
├── seasonal_agriculture_performance_dataset.csv      # Source dataset
└── README.md                                         # Project documentation
```

## 📊 Dataset

The dataset contains **4,000 farm-level records** with **28 columns**, covering:

| Category | Example Columns |
|---|---|
| **Location & Crop** | `State`, `District`, `Crop`, `Season` |
| **Environmental** | `Rainfall_mm`, `Avg_Temperature_C`, `Humidity_pct`, `Sunlight_Hours_Day` |
| **Soil** | `Soil_pH`, `Soil_Moisture_pct`, `Nitrogen_kg_ha`, `Phosphorus_kg_ha`, `Potassium_kg_ha` |
| **Farming Practices** | `Irrigation_Method`, `Fertilizer_kg_ha`, `Pesticide_Litre_ha`, `Seed_Quality_Score` |
| **Yield & Production** | `Yield_Tonnes_Ha`, `Production_Tonnes` |
| **Economics** | `Market_Price_INR_Tonne`, `Total_Cost_INR`, `Revenue_INR`, `Profit_INR` |
| **Water & Risk** | `Water_Used_m3`, `Water_Efficiency_t_per_1000m3`, `Disease_Pest_Risk_pct` |

## 🛠️ Methodology

1. **Data Understanding** — shape, data types, summary statistics, category checks
2. **Data Cleaning** — missing value imputation (Season + Crop-wise median), duplicate checks, outlier investigation (e.g. confirming high Sugarcane yields are genuine, not errors)
3. **Feature Engineering** — profit margin, cost/revenue per hectare, total NPK applied
4. **Exploratory Data Analysis** — distribution plots, seasonal boxplots, heatmaps across crop × season and state × season
5. **Statistical Testing** — one-way ANOVA (yield and profit across seasons), Pearson correlation (rainfall vs. yield)
6. **Insights & Recommendations** — evidence-based conclusions for seasonal agricultural planning

## 🔍 Key Findings

- **Distinct seasonal climates:** Kharif is the wettest and most humid (~852 mm rainfall), Rabi is cooler and drier, and Zaid is the hottest and driest (~299 mm rainfall).
- **Yield is driven more by crop type than by season** — the ANOVA test found no statistically significant yield difference across seasons overall (p ≈ 0.23), since crop identity dominates yield magnitude.
- **Profit differs significantly by season** (ANOVA p < 0.0001) — Kharif is the most profitable on average, while Zaid trends toward a net loss.
- **Weather variables show weak correlation with yield**; yield tracks more closely with profit (r ≈ 0.49) and water usage (r ≈ 0.39) than with rainfall, temperature, or humidity.
- **Input intensity (fertilizer, pesticide, seed quality) shows almost no linear relationship with yield**, suggesting diminishing returns from blanket high dosing.

*(See the notebook for full visualizations, heatmaps, and statistical outputs.)*

## 💻 Tech Stack

- **Python 3**
- `pandas`, `numpy` — data handling
- `matplotlib`, `seaborn` — visualization
- `scipy` — statistical testing
- **Google Colab / Jupyter Notebook**

## 🚀 How to Run

### Option 1: Google Colab (recommended)
1. Open [Google Colab]([https://colab.research.google.com/](https://colab.research.google.com/drive/1X0mVhq_ScxrKT2f37D4m3wcUK5pygQt1?usp=sharing))
2. Upload `Seasonal_Agriculture_Performance_Analysis.ipynb`
3. Run the setup cell, then either:
   - Upload `seasonal_agriculture_performance_dataset.csv` using the provided file-upload cell, or
   - Mount Google Drive and update the file path
4. Run all cells from top to bottom

### Option 2: Local Jupyter Notebook
```bash
git clone https://github.com/himashush0/Seasonal-Agriculture-Performance-Analysis.git
cd Seasonal-Agriculture-Performance-Analysis
pip install pandas numpy matplotlib seaborn scipy jupyter
jupyter notebook Seasonal_Agriculture_Performance_Analysis.ipynb
```

## 📈 Sample Visualizations

The notebook includes:
- Seasonal distribution plots for rainfall, temperature, humidity, and sunlight
- Yield and production comparisons across seasons
- Resource usage (fertilizer, pesticide, water, irrigation method) by season
- Crop × Season and State × Season performance heatmaps
- Correlation heatmap of environmental, resource, and outcome variables
- Statistical test results (ANOVA, Pearson correlation)

## 📝 Conclusion

Seasonal differences in agricultural performance are real, but concentrated in **environmental conditions and economic outcomes rather than raw yield alone**. These evidence-based findings support season- and crop-specific planning, targeted irrigation investment, and more efficient input use for better agricultural decision-making.

## 👤 Author

**Himanshu Kumar**
VOIS AICTE Batch 1, 2026–2027

---

⭐ If you found this project useful, consider giving it a star!
