# 📊 COVID-19 Data Analysis Using Python  
A complete exploratory analysis of COVID-19 cases across multiple countries, performed during the HexSoftwares Data Science Internship.

This project focuses on understanding the spread of COVID-19 using Python, uncovering trends, relationships, and patterns from real-world data.

---

## 🚀 Project Overview
This analysis explores COVID-19 case growth, deaths, and recovery rates across the following countries:  
**Nigeria, USA, India, UK, and Brazil.**

The project covers:
- Data cleaning & preprocessing  
- Exploratory data analysis (EDA)  
- Country comparison  
- Trend analysis for Nigeria  
- Correlation analysis  
- Visualizations using Matplotlib  

---

## 📁 Dataset  
File: **COVID19_Dataset.csv**

| Column | Description |
|--------|-------------|
| Date | Observation date |
| Country | Country name |
| New_Cases | New confirmed cases per day |
| Total_Cases | Cumulative confirmed cases |
| New_Deaths | New deaths per day |
| Total_Deaths | Cumulative deaths |
| New_Recovered | New recoveries |
| Total_Recovered | Cumulative recoveries |

---

## 🛠️ Tools & Libraries  
- Python  
- Pandas  
- Matplotlib  
- Google Colab  

---

## 📊 Key Visualizations  
Below are some of the major insights visualized in the project:

### **1️⃣ Total Cases by Country**
![Country Comparison](images/total_cases_comparison.png)

### **2️⃣ COVID-19 Trend in Nigeria**
![Nigeria Trend](images/nigeria_trend.png)

### **3️⃣ Correlation Between Variables**
![Correlation Matrix](images/correlation_matrix.png)

---

## 🔍 Insights  
- The USA, India, and Brazil recorded the highest case counts.  
- Nigeria showed a much flatter curve compared to other countries.  
- Strong positive correlation exists between total cases, deaths, and recoveries.  
- Global daily cases exhibited multiple waves throughout 2020.

---

## 📝 How to Run This Project  
1. Download the dataset or upload it in Google Colab.  
2. Open the notebook:  
   **`COVID19_Analysis_Submission.ipynb`**  
3. Upload the dataset with:

```python
from google.colab import files
uploaded = files.upload()

import pandas as pd
df = pd.read_csv(list(uploaded.keys())[0])
