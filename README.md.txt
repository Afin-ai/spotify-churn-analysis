# Spotify User Churn Analysis 🎧📉

This project analyses churn behaviour in a Spotify-like music streaming platform.  
It walks through an end-to-end data science workflow, including:

- Exploratory Data Analysis (EDA)
- Feature Engineering
- Multiple ML Classification Models
- Model Comparison
- Data Limitation Analysis
- Business Recommendations

The project intentionally highlights **why churn modelling is difficult with insufficient data** and what a company must track to build effective churn models.

---

## 📂 1. Project Structure
music_churn_project/
│
├── data/
│   └── spotify_churn_dataset.csv
│
├── notebooks/
│   └── 01_eda.ipynb
│
├── reports/
│   └── churn_summary.pdf (to be added)
│
└── README.md

---

## 📘 2. Dataset Overview

The dataset contains aggregated behavioural features about users, including:

- Gender  
- Country  
- Subscription Type  
- Listening Time  
- Songs Played Per Day  
- Skip Rate  
- Ads Listened Per Week  
- Device Type  
- Offline Listening  
- **Churn Indicator (`is_churned`)**

### ⚠️ Key Constraint  
The dataset contains **only aggregated features**, not time-series or session-level information.  
This severely limits the ability of ML models to predict churn accurately.

---

## 🔍 3. Exploratory Data Analysis (EDA)

Key observations from EDA:

- The dataset is moderately imbalanced (few churn cases).
- Listening time, songs per day, and skip rate are weak predictors individually.
- Feature distributions show high variance but limited separation between churned and non-churned users.
- Categorical features (subscription_type, device_type, country) appear more important than numeric ones.

EDA revealed that raw numeric features alone are **not** strong churn indicators.

---

## 🛠️ 4. Feature Engineering

Several higher-level behavioural features were engineered:

- **engagement_score**  
  Combines listening time, songs played, and offline listening.

- **skip_pressure**  
  Skip rate normalised by listening time.

- **ad_stress**  
  Ads per song played.

- **is_premium**  
  Binary premium indicator.

- **time_per_song**  
  Listening time per song played.

### Result:
Even engineered features remained **weakly correlated** with churn (all |corr| < 0.03).

---

## 🤖 5. Models Tested

Three baseline ML models were evaluated:

| Model                  | Accuracy | F1 Score | Churn Recall |
|------------------------|----------|----------|---------------|
| Logistic Regression     | ~0.72    | ~0.61    | **0.00**       |
| Random Forest           | ~0.72    | ~0.61    | **0.01**       |
| Gradient Boosting       | ~0.71    | ~0.60    | **0.00**       |

### 🎯 Interpretation
All models achieved apparently “good” accuracy by predicting nearly all cases as **non-churn** (majority class).  
However, they **failed completely** at predicting actual churn cases.

---

## ❗ 6. Why the Models Fail (Critical Data Limitation)

This is not a modelling problem — it is a **data problem**.

Real churn prediction requires **time-dependent behavioural signals**, such as:

- Recent activity drop-off  
- Listening streaks or breaks  
- Payment history  
- Subscription renewal behaviour  
- Session-level skip patterns  
- Customer support interactions  
- Days since last login  
- Playlist engagement  

None of these exist in the provided dataset.

The dataset captures *what the user generally does*,  
but **not how their behaviour changes before churn**, which is the most predictive signal.

---

## 💡 7. Business Insights

From the available data:

- Premium users churn far less than free-tier users.
- Users with low engagement_score are more likely to churn.
- High skip_rate combined with low listening_time may indicate disengaged users.

However, due to data constraints, these insights are weak compared to what a real streaming platform would normally track.

---

## 🧭 8. Future Work & Recommendations

To build a production-level churn model, Spotify should track:

1. **Time-series engagement metrics**  
2. **Billing and payment failures**
3. **Daily login streaks**
4. **Support ticket history**
5. **Skipped song reasons**
6. **Playlist interactions**
7. **User-level session logs**

On the modelling side:

- Sequence models (LSTM/GRU)
- Survival analysis (time-to-churn)
- Gradient boosting with richer features
- User clustering for segmentation

---

## 🚀 9. How to Run the Project

1. Clone the repository  
2. Install dependencies  
3. Open `notebooks/01_eda.ipynb`  
4. Run all cells in order  

---

## 🏁 10. Conclusion

This project demonstrates:

- Strong EDA and analytical reasoning  
- Honest technical evaluation  
- Ability to identify data limitations  
- Realistic business recommendations  
- End-to-end data science workflow  

Even though model performance is low,  
the project showcases **professional thinking**, not just modelling.