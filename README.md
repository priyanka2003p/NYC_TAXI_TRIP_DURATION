# NYC_TAXI_TRIP_DURATION
# 🚖 NYC Taxi Trip Duration Prediction – Jan 2025

**📅 Dataset:** NYC Yellow Taxi - January 2025  
**📦 File Used:** `yellow_tripdata_2025-01.parquet`  
**📊 Rows Processed:** ~3.4 million  
**🔬 Sample Used for Modeling:** 1000 rows  
**📁 Output CSV for Power BI:** `dashboard/nyc_taxi_sample.csv`  
**🎯 Goal:** Predict the duration of a taxi trip using trip metadata and visualize insights in Power BI.

---

## 🔧 Tech Stack

- Python
- Pandas, Matplotlib, Seaborn
- Scikit-learn
- PyArrow (for Parquet file support)
- Power BI (for dashboarding)

---

## ✅ Project Steps

### 1️⃣ Data Loading & Cleaning

- Loaded Parquet file using Pandas
- Parsed and cleaned timestamp columns (`pickup`, `dropoff`)
- Calculated `trip_duration_mins` from timestamps
- Removed rows with invalid or extreme durations (<1 or >120 mins)

---

### 2️⃣ Sampling

- Randomly sampled 1000 rows for lightweight analysis and modeling

---

### 3️⃣ Exploratory Data Analysis (EDA)

Analyzed the sample using the following visualizations:

- 📈 **Trip Duration Distribution**
- 🕒 **Average Duration by Hour of Day**
- 📅 **Average Duration by Day of Week**
- 👥 **Passenger Count Distribution**
- 📍 **Trip Distance Distribution**

---

### 4️⃣ Feature Engineering

- Extracted time-based features: `hour`, `day`, `is_weekend`
- One-hot encoded categorical variables: `VendorID`, `payment_type`
- Scaled numerical features using `MinMaxScaler`:
  - `trip_distance`
  - `passenger_count`

---

### 5️⃣ Model Building & Evaluation

Trained two regression models:

| Model             | MAE (minutes) |
|------------------|----------------|
| Linear Regression | ~5–6 mins      |
| Random Forest     | ✅ ~2.8 mins   |

Used **Mean Absolute Error (MAE)** as the evaluation metric.

---

### 6️⃣ Export for Power BI

- Exported cleaned and enriched sample to CSV:
  - File: `dashboard/nyc_taxi_sample.csv`
- Included predicted durations from best model (Random Forest)

---

## 📂 File Structure

