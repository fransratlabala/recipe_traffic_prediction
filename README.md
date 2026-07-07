# 🍳 Recipe Site Traffic Predictor

An end-to-end machine learning solution designed to identify high-performing recipes for homepage placement, maximizing user engagement and site traffic.

---

## 📌 Executive Summary
This project frames homepage content selection as a binary classification problem (`1` = High Traffic, `0` = Not High Traffic). The final **Logistic Regression** model successfully achieves a balanced **F1-score of 0.80** for the high-traffic class, satisfying the business requirement to accurately identify popular recipes while minimizing the exposure of low-performing content.

---

## 📋 Business Objective
* **Goal**: Correctly identify popular recipes at least **80% of the time**.
* **Constraint**: Minimize false positives (predicting high traffic for a recipe that performs poorly).
* **Impact**: Optimize homepage real estate, improve content curation strategy, and boost overall platform user engagement.

---

## 📂 Dataset & Feature Overview
The dataset contains **947 records** tracking recipe characteristics and historical traffic performance.

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `recipe` | Numeric | Unique identifier for each recipe (Dropped during training). |
| `calories` | Numeric | Total calories per serving. |
| `carbohydrate` | Numeric | Total carbohydrates (g) per serving. |
| `sugar` | Numeric | Total sugar (g) per serving. |
| `protein` | Numeric | Total protein (g) per serving. |
| `category` | Categorical | Meal type (e.g., Pork, Potato, Breakfast, Beverages). |
| `servings` | Categorical/Numeric | Target yield count per recipe preparation. |
| `high_traffic` | Categorical (**Target**) | Traffic performance class (`1` = High, `0` = Not High). |

---

## 🛠️ Data Validation and Cleaning
The data pipeline implements structural transformations and imputations to fix inconsistencies:
* **Target Encoding**: Filled missing values in `high_traffic` as `0` (`Not High`) and mapped `High` to `1`.
* **String Cleaning**: Standardized anomalies in the `category` strings (e.g., removing trailing text variations).
* **Type Conversion**: Cleaned text qualifiers out of the `servings` column (e.g., removing `" as a snack"`) and cast the column into an integer feature space.
* **Context-Aware Imputation**: Fixed 52 missing entries across numerical features (`calories`, `carbohydrate`, `sugar`, `protein`) by replacing them with the **median value of their specific recipe category**.

---

## 📊 Key Exploratory Data Analysis (EDA) Insights

* **Target Variable Distribution**: Moderate imbalance present. **61%** of recipes are classified as `High Traffic` (`1`), while **39%** are classified as `Not High Traffic` (`0`).
* **Content Focus**: Chicken is the most frequently occurring recipe type in the dataset, signaling strong historic content production or user interest.
* **Category Traffic Dynamics**: Most food categories consistently attract high traffic. **Beverages** stand out as an operational outlier, generating significantly lower traffic levels across the board.
* **Feature Relationships**: No multicollinearity detected. Nutritional features (calories, carbohydrates, sugar, protein) show very weak correlations with each other (maximum correlation value of **0.18** between calories and protein). 
* **Nutritional Fingerprint**: High-traffic recipes feature higher median counts of calories, carbohydrates, and protein, combined with slightly lower sugar values. Popular recipes are characterized by **nutrient density** rather than sweetness.

---

## 🏗️ Model Architecture & Class Imbalance
Features pass through a robust engineering pipeline integrated directly into the classification workflows via `scikit-learn`:
* **Identifier Removal**: Dropped the `recipe` unique ID from the model training matrix since it contains no predictive value.
* **Class Imbalance Architecture**: Explored synthetic balance techniques (`class_weight='balanced'`). Ultimately, the baseline Logistic Regression model **without** class weighting delivered superior accuracy and a higher F1-score for the targeted business metric.

---

## 🤖 Model Development & Comparison

Two algorithms were trained and evaluated on an 80/20 train/test split. The performance breakdown for the **"High Traffic" (1)** target class is detailed below:

| Metric | Logistic Regression (Selected Model) | Random Forest Classifier (Comparison) |
| :--- | :---: | :---: |
| **Precision** | **0.78** *(Fewer False Positives)* | 0.73 |
| **Recall** | **0.81** *(Meets >80% Target)* | 0.85 |
| **F1-Score** | **0.80** | 0.79 |
| **Overall Accuracy** | **75%** | 73% |

### 🔍 Model Evaluation Analysis
* **Why Logistic Regression wins**: It strictly aligns with our primary Key Performance Indicator (KPI)—the **F1-score (0.80)**. It perfectly balances precision (`0.78`) and recall (`0.81`).
* **Why Random Forest was rejected**: While Random Forest achieved higher recall (`0.85`), its lower precision (`0.73`) creates a tendency to overpredict popularity, causing the site to mistakenly surface less engaging content on the homepage.

---

## 🚀 Production Curation & Ranking Pipeline
To fully leverage the chosen model, the engineering pipeline processes new recipe entries to output both binary predictions and absolute **probability scores**:
1. Incoming recipe features are scaled and transformed via the pipeline.
2. The model calculates the continuous probability of generating high site traffic (`0.0` → `1.0`).
3. Recipes are sorted in descending order by this score.
4. The system automatically extracts the **Top 10 Recipes** with the highest engagement potential for premium homepage placement, ensuring that content with the greatest potential is featured.

---

## 📈 Strategic Business Recommendations

1. **Production Pipeline Integration**: Embed the Logistic Regression pipeline directly into the Content Management System (CMS) to flag and prioritize high-potential recipes before scheduling publication.
2. **Implement Live A/B Testing**: Roll out model-driven homepage recommendations to 50% of site visitors against the traditional editorial selection team to measure real-world Click-Through Rates (CTR) and session lengths.
3. **Data Drift & Performance Monitoring**: Regularly retrain the model on fresh interaction data every quarter to adapt to seasonal culinary trends and evolving user behavior shifts.
4. **Feature Space Expansion**: Integrate external features into future model iterations, such as explicit user reviews, click histories, preparation times, and seasonal keywords.

