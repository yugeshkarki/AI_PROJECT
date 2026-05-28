# 🚗 Car Price Analysis (EDA Project)

A data analysis project that explores a used car dataset to understand the key factors affecting car prices using Python and data visualization techniques.

---

## 📊 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on a used car dataset to extract insights about pricing trends, mileage impact, fuel type, transmission, and manufacturing year.

The goal is to clean raw data, analyze patterns, and visualize relationships between features.

---

## 🛠️ Technologies Used

* Python 🐍
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Regex (for data cleaning)

---

## 📂 Dataset Information

The dataset contains information about used cars such as:

* Car Name
* Price
* Fuel Type
* Transmission Type
* Manufacturing Year
* Mileage
* Engine Capacity (CC)
* Kilometer Run
* Colour

---

## 🧹 Data Cleaning Steps

* Handled missing values using median and mode
* Standardized inconsistent text values (e.g., Transmission types)
* Extracted numeric values from text fields (Price, Engine, Kilometer Run)
* Converted data types for analysis
* Removed duplicate records
* Handled noisy and inconsistent data entries

---

## 📈 Exploratory Data Analysis

The following analyses were performed:

* Distribution of car prices
* Relationship between price and manufacturing year
* Relationship between price and mileage
* Impact of fuel type on price
* Impact of transmission type on price
* Correlation analysis between numerical features

---

## 🔍 Key Insights

* Car prices are **right-skewed**, with most vehicles in lower price ranges
* Newer cars tend to have **higher market value**
* Higher mileage leads to **lower car prices (depreciation effect)**
* Diesel vehicles generally have **higher average prices than petrol vehicles**
* 4WD vehicles are typically **more expensive than 2WD vehicles**

---

## 📊 Visualizations

The project includes:

* Histogram: Car Price Distribution
* Scatter Plot: Price vs Manufacturing Year
* Scatter Plot: Price vs Kilometer Run
* Bar Chart: Fuel Type vs Average Price
* Bar Chart: Transmission Type vs Average Price
* Heatmap: Correlation Matrix

---

## 📌 Key Learnings

* Real-world data cleaning techniques
* Handling messy and inconsistent datasets
* Feature extraction using regex
* Data visualization and storytelling
* Understanding depreciation trends in cars

---

## 🚀 How to Run This Project

```bash id="run_steps_001"
git clone https://github.com/your-username/car-eda-project.git
cd car-eda-project
pip install -r requirements.txt
jupyter notebook
```

---

## 👨‍💻 Author

**Yugesh Karki**
BIT Student | Aspiring Data Scientist & AI Developer

---

⭐ If you like this project, don’t forget to star the repository!
