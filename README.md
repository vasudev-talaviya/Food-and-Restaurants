<div align="center">

<img src="./icon.png" alt="Zomato Food Delivery Analysis" width="220" />

# Zomato Food Delivery Data Analysis

**Data Quality Assessment, Cleaning & Preprocessing Pipeline**

*Adani Institute of Digital Technology Management (AIDTM) · Artificial Intelligence & Data Science · Group No. 2*

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458?logo=pandas&logoColor=white)
![Records](https://img.shields.io/badge/Cleaned%20Records-43%2C853%20(96.20%25)-059669)
![Completeness](https://img.shields.io/badge/Completeness-100%25-059669)

</div>

---

## Overview

This project analyzes food delivery operations in the context of **Zomato** using [`Food And Delivery Analysis.ipynb`](./Food%20And%20Delivery%20Analysis.ipynb). The current notebook implements a comprehensive **data quality audit, cleaning, standardization, and preprocessing pipeline** that transforms the raw delivery operations dataset into an analysis-ready CSV (`Cleaned_Data/cleaned_food_delivery_data.csv`).

### Project Objective

The broader academic study aims to investigate Zomato food delivery operations—including delivery partner demographics, customer ratings, traffic density, weather conditions, vehicle condition, order types, festival demand, and multiple deliveries—through:

1. Data quality assessment & preprocessing *(completed in current notebook)*
2. Exploratory data analysis (EDA) *(planned)*
3. Statistical analysis & hypothesis testing *(planned)*
4. Operational insights & business recommendations *(planned)*

---

## Key Results at a Glance

| Metric | Raw Dataset | Cleaned Dataset |
| :--- | ---: | ---: |
| **Records (Rows)** | 45,584 | **43,853** |
| **Features (Columns)** | 20 | **20** |
| **Records Removed** | — | 1,731 (3.80%) |
| **Data Retention** | — | **96.20%** |
| **Missing Cells** | 9,131 (across 8 columns) | **0** |
| **Rows With ≥ 1 Missing Value** | 4,225 (9.27%) | **0** |
| **Duplicate Order IDs** | 0 | **0** |
| **Date Range** | 44 unique dates | `2022-02-11` to `2022-04-06` |
| **Unique Delivery Personnel** | — | 1,320 |
| **Delivery Time (`Time_taken (min)`)** | — | 10–54 min (mean 26.29, median 26.0) |

---

## Repository Structure

```text
Food-and-Restaurants/
├── Data/
│   └── Zomato/
│       └── Zomato Dataset.csv              # Raw dataset (45,584 × 20)
├── Cleaned_Data/
│   └── cleaned_food_delivery_data.csv      # Cleaned output dataset (43,853 × 20)
├── Food And Delivery Analysis.ipynb        # Main analysis & preprocessing notebook
├── icon.png                                # Project banner/logo used in notebook & README
├── link.txt                                # External dataset source URLs
├── requirements.txt                        # Python package dependencies
├── .gitignore                              # Git ignore rules (venv/, .ipynb_checkpoints/)
└── README.md                               # Project documentation
```

---

## Dataset Sources

As listed in [`link.txt`](./link.txt):

- **Kaggle:** [Zomato Delivery Operations Analytics Dataset](https://www.kaggle.com/datasets/saurabhbadole/zomato-delivery-operations-analytics-dataset)
- **Hugging Face:** [Samruddhi-Desai / zomato_delivery_EDA](https://huggingface.co/datasets/Samruddhi-Desai/zomato_delivery_EDA)

### Data Dictionary (20 Features)

| # | Feature Name | Final Dtype | Description |
| :-: | :--- | :--- | :--- |
| 1 | `ID` | `object` | Unique order identifier |
| 2 | `Delivery_person_ID` | `object` | Unique delivery partner identifier |
| 3 | `Delivery_person_Age` | `float64` | Age of the delivery partner in years (`20`–`39` after cleaning) |
| 4 | `Delivery_person_Ratings` | `float64` | Customer service rating (`2.5`–`5.0` after cleaning) |
| 5 | `Restaurant_latitude` | `float64` | Restaurant latitude in decimal degrees |
| 6 | `Restaurant_longitude` | `float64` | Restaurant longitude in decimal degrees |
| 7 | `Delivery_location_latitude` | `float64` | Customer delivery latitude in decimal degrees |
| 8 | `Delivery_location_longitude` | `float64` | Customer delivery longitude in decimal degrees |
| 9 | `Order_Date` | `datetime64[ns]` | Date on which the order was placed |
| 10 | `Time_Orderd` | `timedelta64[ns]` | Time when the order was placed |
| 11 | `Time_Order_picked` | `timedelta64[ns]` | Time when the order was picked up from the restaurant |
| 12 | `Weather_conditions` | `object` | `Cloudy`, `Fog`, `Sandstorms`, `Stormy`, `Sunny`, `Windy` |
| 13 | `Road_traffic_density` | `object` | Ordinal congestion level: `Low`, `Medium`, `High`, `Jam` |
| 14 | `Vehicle_condition` | `int64` | Ordinal vehicle condition code (`0` = Poor, `1` = Fair, `2` = Good; `3` = Excellent in dictionary, not present in cleaned data) |
| 15 | `Type_of_order` | `object` | `Buffet`, `Drinks`, `Meal`, `Snack` |
| 16 | `Type_of_vehicle` | `object` | `electric_scooter`, `motorcycle`, `scooter` |
| 17 | `multiple_deliveries` | `float64` | Additional deliveries handled (`0`, `1`, `2`, `3`) |
| 18 | `Festival` | `object` | Whether the order occurred on a festival date (`Yes` / `No`) |
| 19 | `City` | `object` | Area classification: `Metropolitian`, `Urban`, `Semi-Urban` |
| 20 | `Time_taken (min)` | `int64` | Total recorded delivery duration in minutes |

> **Note:** The spelling `Metropolitian` in `City` and `Time_Orderd` in the timestamp column are preserved exactly as in the source CSV.

---

## Data Cleaning & Preprocessing Workflow

All transformations in [`Food And Delivery Analysis.ipynb`](./Food%20And%20Delivery%20Analysis.ipynb) are performed on a copy (`data_copy`) so the raw file remains untouched.

### 1. Missing Value Standardization & Initial Audit
- Stripped leading/trailing whitespace across all `object` columns.
- Replaced non-standard placeholders (`NaN`, `nan`, `NULL`, `null`, `None`, `?`, `''`) with `np.nan`.
- Identified **9,131 missing cells** across **8 columns** (note: dropping all incomplete rows upfront was avoided to prevent unnecessary data loss):

| Column | Raw Missing Count | % of Raw Rows |
| :--- | ---: | ---: |
| `Delivery_person_Ratings` | 1,908 | 4.19% |
| `Delivery_person_Age` | 1,854 | 4.07% |
| `Time_Orderd` | 1,731 | 3.80% |
| `City` | 1,200 | 2.63% |
| `multiple_deliveries` | 993 | 2.18% |
| `Weather_conditions` | 616 | 1.35% |
| `Road_traffic_density` | 601 | 1.32% |
| `Festival` | 228 | 0.50% |

- Verified **0 duplicate order IDs** (`data_copy.duplicated(subset=['ID']).sum() == 0`).

### 2. Data Type & Temporal Standardization
- Enforced numeric conversion (`pd.to_numeric(..., errors="coerce")`) for `Delivery_person_Age`, `Delivery_person_Ratings`, and `multiple_deliveries`.
- Parsed `Order_Date` (`%d-%m-%Y`) into `datetime64[ns]`.
- Implemented a custom `standardize_time()` helper to normalize mixed time formats in `Time_Orderd` and `Time_Order_picked` into `timedelta64[ns]`:
  - **Excel-style fractional day values** (e.g., `0.458333333`, `0.75`, `1`) → converted via `round(value * 1440)` minutes
  - **`HH:MM`** → padded to `HH:MM:00`
  - **`HH:MM:SS`** (including post-midnight entries like `24:05:00`, `24:10:00`, `24:15:00`) → parsed directly as timedeltas

### 3. Missing `Time_Orderd` & Anomaly Removal
- Dropped the **1,731 records (3.80%)** with missing `Time_Orderd` rather than fabricating timestamps.
- This single step also eliminated:
  - All remaining nulls in `Weather_conditions` (616 → 0) and `Road_traffic_density` (601 → 0)
  - Outlier/anomalous entries observed in the raw dataset, including `Delivery_person_Age` values of `15` and `50`, and `Delivery_person_Ratings` values of `6.0`

### 4. Distribution-Based Numerical Imputation
Remaining numerical nulls were visualized with KDE histograms before and after imputation:

| Feature | Missing Count (after timestamp drop) | Strategy | Imputed Value |
| :--- | ---: | :--- | ---: |
| `Delivery_person_Age` | 214 | Median (robust to uniform spread / extremes) | `30.0` |
| `Delivery_person_Ratings` | 268 | Median (robust to negative skew) | `4.7` |
| `multiple_deliveries` | 943 | Mode (dominant discrete count) | `1.0` |

### 5. Geographical Sign Standardization
- Applied `.abs()` to `Restaurant_latitude` to resolve **431** negative latitude entries under the assumption of sign-entry errors within India.

### 6. Festival Calendar Standardization
- Applied domain-knowledge, calendar-based classification across **8 major Indian festival dates** in March–April 2022:

| Date | Festival(s) | Total `Yes` Records |
| :--- | :--- | ---: |
| `2022-03-01` | Maha Shivaratri | 1,081 |
| `2022-03-17` | Holika Dahan | 1,085 |
| `2022-03-18` | Holi | 933 |
| `2022-04-02` | Gudi Padwa, Ugadi, Cheti Chand, Chaitra Navratri | 949 |
| `2022-04-03` | Chaitra Navratri | 1,138 |
| `2022-04-04` | Chaitra Navratri | 910 |
| `2022-04-05` | Chaitra Navratri | 1,109 |
| `2022-04-06` | Chaitra Navratri | 920 |

- Reclassified **7,927** conflicting `"No"` records and **44** missing records on those dates to `"Yes"`.
- Filled the remaining **175** missing `Festival` entries with `"No"`.
- Final distribution: **`No`: 35,025** · **`Yes`: 8,828** (0 missing values).

### 7. Group-Based `City` Imputation
- Grouped records by `(Restaurant_latitude, Restaurant_longitude)` and imputed missing `City` values using the unique group mode (no hardcoded city labels or thresholds).
- Successfully imputed **1,144 / 1,144** missing values (**0 remaining**).
- Cross-checked imputed indices and matching `Delivery_person_ID` records manually.
- Final distribution: **`Metropolitian`: 33,940** · **`Urban`: 9,757** · **`Semi-Urban`: 156**.

### 8. Export & Validation
- Verified `0` missing values across all 20 columns and final shape `(43853, 20)`.
- Exported without the DataFrame index to `./Cleaned_Data/cleaned_food_delivery_data.csv`.

---

## Final Data Type Breakdown

| Data Type | Feature Count | Share | Analytical Role |
| :--- | :---: | :---: | :--- |
| `object` | 8 | 40% | Identifiers & categorical features |
| `float64` | 7 | 35% | Numerical & geographical coordinates |
| `int64` | 2 | 10% | Ordinal condition & target delivery time |
| `timedelta64[ns]` | 2 | 10% | Order & pickup time |
| `datetime64[ns]` | 1 | 5% | Order date |
| **Total** | **20** | **100%** | Complete schema preserved |

---

## Known Limitations & Data Caveats

As documented in the notebook's assessment report (plus verification checks on the CSVs):

- **Coordinate validation pending:** While 431 negative `Restaurant_latitude` values were converted via `.abs()`, the dataset still contains **162 negative `Restaurant_longitude` values** and **3,640 zero (`0.0`) `Restaurant_latitude` values**; coordinate accuracy should be validated before distance calculations (e.g., Haversine distance).
- **Festival rule assumptions:** Calendar-based reclassification assumes nationwide observance across the 8 selected dates and treats remaining missing values as non-festival days; regional participation and the original operational definition of `Festival` may differ.
- **City imputation is statistical:** Records sharing identical coordinates can show mixed city labels, so group-mode estimates are not independently verified ground truth.
- **Missingness bias not yet tested:** Dropping 1,731 records with missing `Time_Orderd` represents a small share (3.80%), though potential bias against specific cities, weather, or traffic conditions has not been formally assessed.
- **CSV serialization:** When reloading `cleaned_food_delivery_data.csv`, `Order_Date`, `Time_Orderd`, and `Time_Order_picked` load back as strings and should be re-parsed as `datetime` / `timedelta` for temporal analysis.

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/vasudev-talaviya/Food-and-Restaurants.git
cd Food-and-Restaurants
```

### 2. Set Up a Virtual Environment & Install Dependencies

On Windows (PowerShell):

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

On macOS / Linux:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

**Dependencies (`requirements.txt`):** `numpy`, `pandas`, `matplotlib`, `seaborn`, `plotly`, `scipy`, `notebook`.

### 3. Run the Notebook

```bash
jupyter notebook "Food And Delivery Analysis.ipynb"
```

Execute all cells sequentially to reproduce the cleaning pipeline and regenerate `Cleaned_Data/cleaned_food_delivery_data.csv`.

---

## Next Steps

- Perform geospatial validation and distance feature engineering (after handling zero/negative coordinates).
- Conduct full **Exploratory Data Analysis (EDA)** on delivery time drivers (traffic, weather, city, ratings, vehicle condition, multiple deliveries, festivals, and time-of-day patterns).
- Run **statistical analysis & hypothesis testing** (e.g., ANOVA, t-tests, chi-square, correlation tests) using `scipy.stats`.
- Document key operational insights, risk factors, and actionable recommendations.

---

## Team — Group No. 2

| Sr. No. | Team Member |
| :-: | :--- |
| 01 | Vasudev |
| 02 | Ronak |
| 03 | Nitya |
| 04 | Nisargi |

---

<div align="center">

<sub>Academic Case Study · Artificial Intelligence & Data Science · Adani Institute of Digital Technology Management (AIDTM)</sub>

</div>
