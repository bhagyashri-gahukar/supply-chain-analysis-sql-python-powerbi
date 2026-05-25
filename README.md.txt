# Supply Chain & Logistics Performance Analysis

## 📌 Project Overview
This project focuses on optimizing supply chain operations and logistics performance using data-driven insights. By analyzing historical shipment and order data, the project identifies critical risk factors contributing to delivery delays, analyzes profitability across different shipping modes, and implements a Machine Learning model to predict late delivery risks.

---

## 🛠️ Tech Stack & Tools Used
- **Data Analytics / Modeling:** Python (Pandas, NumPy, Scikit-Learn)
- **Data Visualization:** Matplotlib, Seaborn
- **Business Intelligence:** Power BI (`Supply_Chain_And_Logistics_Dashboard.pbix`)
- **Machine Learning Model:** Random Forest Classifier (Balanced Accuracy: 74%)

---

## 📂 Project Structure
This repository contains the following components:
- 📊 **`Supply_Chain_And_Logistics_Dashboard.pbix`** - Interactive Power BI dashboard mapping out operational KPIs.
- 📓 **`Complete_Supply_Chain_Analysis_Report.ipynb`** - Jupyter Notebook containing data cleaning, Exploratory Data Analysis (EDA), and machine learning model implementation.
- 📁 **`Dataset/`** - Directory containing `DataCoSupplyChainDataset.csv`.
- 🖼️ **`Images/`** - High-quality charts, graphs, and insights extracted from the analysis.

---

## 📊 Key Visualizations & Data Insights

Here are the critical analysis findings from the logistics data:

### 1. Delivery Status and Risk Distribution
![Delay Distribution](Images/Delay_Distribution.png)
*This visualization highlights the standard proportion of delayed vs. on-time deliveries within the operational pipeline.*

### 2. Profit Analysis by Delay Days
![Profit Analysis](Images/Profit_Analysis_by_Delay_days.png)
*Analysis displaying how extended shipping delays impact overall profit margins per order.*

### 3. Weekly Delay Trends
![Delay by Day of Week](Images/Delay_%20by_day_of_week.png)
*A day-wise breakdown illustrating which specific days of the week experience the highest percentage of late shipments.*

### 4. Categorical Insights & Operational Trends
<p align="center">
  <img src="Images/Pie_chart.png" width="30%" />
  <img src="Images/bar_graph.png" width="30%" />
  <img src="Images/line_graph%20-%20Copy.png" width="35%" />
</p>
*Categorical evaluation via pie charts, bar charts, and line graphs to pinpoint high-risk shipment categories and structural bottlenecks.*

---

## 🤖 Machine Learning Model Performance
To dynamically mitigate logistics risks, a **Random Forest Classifier** was implemented to predict the `Late_delivery_risk`:
- **Overall Accuracy:** 74%
- **Precision:** 0.79 (Class 1 - Late Risk)
- **Recall:** 0.75 (Class 1 - Late Risk)
- **F1-Score:** 0.77

The model successfully balances identifying high-risk orders while minimizing false positives, allowing operations teams to proactively prioritize critical shipments.

---

## 📈 Executive Summary of Insights
1. **Delay Factors:** Shipping categories and specific weekdays significantly influence delay probabilities. Targeting these specific sectors can drastically boost on-time completion rates.
2. **Financial Impact:** Operational delays show a clear correlation with degraded order profits, emphasizing the financial incentive for process optimization.
3. **Predictive Action:** Utilizing the machine learning model allows logistics managers to flag order risks at the point of booking rather than after shipment creation.

---

## 🚀 How to Run the Project
1. Clone this repository to your local machine.
2. Ensure your folder structure matches the layout with all graphs inside the `Images` directory.
3. Open `Complete_Supply_Chain_Analysis_Report.ipynb` in your Jupyter Notebook environment to inspect the data preprocessing steps and ML training.
4. Launch `Supply_Chain_And_Logistics_Dashboard.pbix` in Power BI Desktop to interact with the visualizations.