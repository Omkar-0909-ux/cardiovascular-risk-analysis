# Cardiovascular Risk Analysis Project

## 📊 Project Overview
This project analyzes cardiovascular disease risk factors using a dataset of 5,500 patients. The analysis explores relationships between lifestyle factors, health metrics, and heart disease risk levels.

## 🎯 Objectives
- Understand the distribution of cardiovascular risk in the patient population
- Identify key risk factors associated with heart disease
- Analyze the impact of lifestyle choices on cardiovascular health
- Visualize patterns and correlations in health data

## 📁 Dataset Information
- **Total Patients:** 5,500
- **Features:** 17 columns including demographics, vital signs, and lifestyle factors
- **Target Variable:** Risk Category (Low, Medium, High)

### Key Features:
- **Demographics:** Age, Patient ID
- **Vital Signs:** Blood Pressure (Systolic/Diastolic), Resting Heart Rate, BMI, Cholesterol
- **Lifestyle Factors:** Smoking Status, Physical Activity, Daily Steps, Sleep Hours, Diet Quality, Alcohol Consumption, Stress Level
- **Family History:** Heart Disease History

## 🔍 Key Findings

### Risk Distribution
- **Low Risk:** Younger patients with healthy lifestyle habits
- **Medium Risk:** Mixed demographics with moderate risk factors
- **High Risk:** Older patients with multiple risk factors (smoking, high BP, poor diet)

### Major Risk Factors Identified:
1. **Age:** Strong correlation with increased risk
2. **Smoking:** Current smokers show significantly higher risk
3. **High Blood Pressure:** Direct correlation with risk category
4. **High Cholesterol:** Elevated levels in high-risk patients
5. **Low Physical Activity:** Sedentary lifestyle increases risk
6. **Poor Diet Quality:** Lower diet scores in high-risk group
7. **Family History:** Genetic predisposition impacts risk

### Lifestyle Impact:
- High-risk patients average fewer daily steps
- Lower exercise hours per week in high-risk group
- Poor sleep patterns associated with increased risk
- Higher stress levels correlate with elevated risk

## 📈 Visualizations Created
1. Risk Category Distribution
2. Correlation Heatmap
3. Age Analysis by Risk Category
4. Lifestyle Factors Comparison
5. Smoking Impact Analysis
6. Blood Pressure Analysis
7. Cholesterol Levels
8. BMI Distribution
9. Comprehensive Dashboard

## 🛠️ Tools & Technologies
- **Python 3.11+**
- **Libraries:**
  - pandas - Data manipulation
  - numpy - Numerical operations
  - matplotlib - Data visualization
  - seaborn - Statistical graphics

## 📂 Project Structure
```
cardiovascular_risk_analysis/
│
├── cardiovascular_analysis.ipynb    # Main analysis notebook
├── cardiovascular_risk_dataset.csv  # Original dataset
├── cardiovascular_risk_summary.csv  # Summary statistics
├── visualizations/                   # All generated charts
│   ├── 01_risk_distribution.png
│   ├── 02_correlation_heatmap.png
│   ├── 03_age_analysis.png
│   ├── 04_lifestyle_factors.png
│   └── 05_smoking_analysis.png
└── README.md                         # This file
```

## 💡 Insights & Recommendations

### For Healthcare Providers:
- Focus preventive care on patients 50+ years old
- Implement smoking cessation programs
- Monitor blood pressure and cholesterol regularly
- Promote physical activity and healthy diet

### For Patients:
- Maintain regular exercise (150+ minutes/week)
- Quit smoking or avoid starting
- Monitor blood pressure and cholesterol
- Maintain healthy BMI (18.5-24.9)
- Get adequate sleep (7-9 hours)
- Manage stress effectively
- Limit alcohol consumption

## 🚀 Future Improvements
- Machine learning model for risk prediction
- Interactive dashboard with Plotly/Dash
- Time-series analysis if longitudinal data available
- Regional/demographic comparison analysis

## 👤 Author
Created as a data analysis portfolio project

## 📝 License
This project is for educational and portfolio purposes.

## 🙏 Acknowledgments
Dataset source: Cardiovascular Risk Dataset
Tools: Python, Jupyter Notebook, VS Code

---
**Note:** This analysis is for educational purposes and should not replace professional medical advice.
