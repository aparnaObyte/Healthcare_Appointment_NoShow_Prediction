# Healthcare Appointment No-Show Prediction & Analytics

This project combines statistical analysis, machine learning, and interactive visualization into a single decision-support tool designed to help healthcare clinics reduce appointment no-show rates, minimize wasted clinical capacity, and optimize scheduling efficiencies.

## 📊 Project Overview
Using a public dataset of roughly 110,000 medical appointment records from Brazil, this project engineers critical features (such as waiting days and weekday trends) and trains a Decision Tree Classifier to predict high-risk appointments. The predictions and risk probabilities are then integrated into an interactive Power BI dashboard for live clinical decision support.

### Key Metrics Achieved
* **Total Appointments Analyzed:** 72K
* **Overall No-Show Rate:** 28.52%
* **Model Recall Rate:** 66.26% (Optimized from near-zero recall by resolving class imbalance)

---

## 🛠️ Tools & Technologies Used
* **Python (Pandas, Scikit-learn):** Data cleaning, feature engineering, and Decision Tree model training.
* **Jupyter Notebook:** Exploratory data analysis (EDA) and model development.
* **Power BI Desktop:** Interactive dashboarding, DAX measures, and conditional formatting.
* **Dataset Source:** Kaggle (Medical Appointment No-Shows).

---

## 📈 Key Insights & Findings
* **SMS Reminders:** Patients without SMS reminders show higher no-show rates, proving reminders are a highly actionable, low-cost intervention lever.
* **Weekday Trends:** No-show rates dip mid-week and spike on Fridays and Saturdays.
* **Health Conditions:** There is a wide variance (23% to 39%) in no-show rates across different chronic conditions (hypertension, diabetes, alcoholism), indicating a need for tailored outreach.
* **Gender:** Showed minimal difference (29% male vs. 28% female), meaning it is not a strong predictor on its own.

---

## 🚀 Optimization Recommendations for Clinics
1. **Automate High-Risk Outreach:** Expand SMS reminder coverage to all patients and prioritize manual follow-up calls for appointments flagged as high-risk by the model.
2. **Proactive Scheduling:** Use the model’s predicted probabilities to double-confirm or lightly overbook appointments that have high no-show risk scores.
3. **Buffer Capacity:** Build larger scheduling buffers on Fridays and Saturdays to protect clinical capacity against historical no-show spikes.

---

## 📂 Steps to Replicate
1. **Data Prep:** Clean raw CSV data, standardize column formats, and drop invalid rows (e.g., negative ages).
2. **Feature Engineering:** Create `waiting_days`, `appointment_weekday`, and fix binned `age_group` variables.
3. **Model Training:** Run the Decision Tree script. Note: Ensure `class_weight='balanced'` and `max_depth=7` are set to handle data imbalance effectively.
4. **Dashboarding:** Export predictions to CSV and load them into the provided Power BI template to view the interactive slicers.
