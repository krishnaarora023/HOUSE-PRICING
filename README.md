# 🏠 House Price Analysis & Prediction

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![Seaborn](https://img.shields.io/badge/Visualization-Seaborn-orange)
![Scikit-Learn](https://img.shields.io/badge/Machine%20Learning-Linear%20Regression-red)

A **Data Analysis and Machine Learning project** that explores housing data, performs **data cleaning, visualization, and predictive modeling** to understand the factors that influence house prices.

This project was developed using **Python in Google Colab**.

---

# 📌 Project Overview

The objective of this project is to:

✔ Clean and preprocess housing data  
✔ Explore relationships between house features and prices  
✔ Visualize important patterns in the dataset  
✔ Build a **Multiple Linear Regression model** to predict house prices  

---

# 📂 Project Structure

```
HOUSE-PRICING
│
├── Housing.csv
├── cleaned_housing.csv
├── house-price.ipynb
├── README.md
│
└── images
    ├── price_distribution.png
    ├── area_vs_price.png
    ├── bedrooms_vs_price.png
    ├── bathrooms_vs_price.png
    ├── ac_vs_price.png
    ├── parking_vs_price.png
    ├── correlation_heatmap.png
    ├── feature_boxplot.png
    ├── outlier_boxplot.png
    ├── actual_vs_predicted.png
```

---

# 📊 Dataset Information

The dataset contains information about houses such as:

| Feature | Description |
|------|------|
| price | House price (Target Variable) |
| area | Size of the house |
| bedrooms | Number of bedrooms |
| bathrooms | Number of bathrooms |
| stories | Number of floors |
| mainroad | Whether house is on main road |
| guestroom | Guest room availability |
| basement | Basement availability |
| airconditioning | AC availability |
| parking | Number of parking spaces |
| prefarea | Preferred area |
| furnishingstatus | Furnishing type |

---

# 🧹 Data Cleaning

The following preprocessing steps were applied:

✔ Checked for missing values  
✔ Checked duplicate records  
✔ Converted **yes/no categorical columns into numerical values (1/0)**  
✔ Applied **One-Hot Encoding** on `furnishingstatus`  
✔ Removed **price outliers using the IQR method**

Outlier Formula used:

```
Lower Fence = Q1 - 1.5 * IQR  
Upper Fence = Q3 + 1.5 * IQR
```

---

# 📊 Exploratory Data Analysis

Visualizations were created to understand relationships between variables.

---

# 📈 Visualizations

## Price Distribution

<img width="686" height="470" alt="download" src="https://github.com/user-attachments/assets/456f7927-ca74-4a3a-ab21-2477d4d5d25f" />

Shows how house prices are distributed across the dataset.

---

## Area vs Price

<img width="691" height="470" alt="download (1)" src="https://github.com/user-attachments/assets/e59b00a2-f5cf-44c2-be09-f7458e6ee502" />

Larger houses generally tend to have higher prices.

---

## Bedrooms vs Price

<img width="691" height="470" alt="download (2)" src="https://github.com/user-attachments/assets/865c154f-da7a-4165-b6de-c8b64d27d908" />


Shows how the number of bedrooms affects house prices.

---

## Bathrooms vs Price

<img width="691" height="470" alt="download (3)" src="https://github.com/user-attachments/assets/a3bf4984-5a66-4bc8-9723-fcbcd38be9ff" />


Houses with more bathrooms generally have higher prices.

---

## Air Conditioning vs Price

<img width="691" height="470" alt="download (4)" src="https://github.com/user-attachments/assets/669fc193-6098-4517-9a3d-78d23844713e" />


Properties with air conditioning often have higher values.

---

## Parking vs Price

<img width="691" height="470" alt="download (5)" src="https://github.com/user-attachments/assets/a5535bef-253b-47db-96f7-16c6c0afc557" />


Parking availability contributes to property value.

---

## Correlation Heatmap

<img width="976" height="735" alt="download (6)" src="https://github.com/user-attachments/assets/da623029-ff04-45a3-8b84-f275152dd7c0" />


Displays correlations between all numerical variables.

---

## Feature Distribution Boxplot

<img width="1049" height="521" alt="download (7)" src="https://github.com/user-attachments/assets/cb171d64-5a80-43d7-811a-2379f806acc1" />


Used to detect potential outliers in the dataset.

---

## Outlier Detection (Price)

<img width="954" height="525" alt="download (8)" src="https://github.com/user-attachments/assets/c02f8967-e6ac-4ca9-be8e-3e3614ce71a8" />


Price outliers were detected and removed using the **IQR method**.

---

# 🤖 Machine Learning Model

The model used in this project:

## Multiple Linear Regression

The model predicts **house prices** using multiple independent variables.

### Libraries Used

```
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
```

---

# 📏 Model Evaluation

The model performance was evaluated using:

| Metric | Description |
|------|------|
| MSE | Mean Squared Error |
| RMSE | Root Mean Squared Error |
| R² Score | Model accuracy measure |

Visualization of predictions:

## Actual vs Predicted Prices

<img width="523" height="393" alt="download (9)" src="https://github.com/user-attachments/assets/2403d26e-6224-4d31-bdb3-0ed154e19567" />


This scatter plot compares **actual house prices with predicted prices**.

---

# 📊 Key Insights

📌 **Area** has a strong influence on house price.

📌 Houses with **more bathrooms and stories** tend to have higher prices.

📌 **Air conditioning and parking availability** increase property value.

📌 Removing outliers improves model stability.

---

# 🛠 Technologies Used

| Tool | Purpose |
|-----|------|
| Python | Programming |
| Pandas | Data cleaning |
| NumPy | Numerical computation |
| Seaborn | Statistical visualization |
| Matplotlib | Data plotting |
| Scikit-Learn | Machine learning |
| Google Colab | Development environment |

---

# 🚀 How to Run the Project

### 1️⃣ Clone the Repository

```
git clone https://github.com/krishnaarora023/HOUSE-PRICING.git
```

### 2️⃣ Open the Project

```
cd HOUSE-PRICING
```

### 3️⃣ Install Required Libraries

```
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 4️⃣ Run the Notebook

Open:

```
house-price.ipynb
```

Run all cells to reproduce the analysis.

---

# 📷 Project Workflow

```
Dataset
   ↓
Data Cleaning
   ↓
Exploratory Data Analysis
   ↓
Visualization
   ↓
Linear Regression Model
   ↓
Model Evaluation
   ↓
Insights
```

---

# 👨‍💻 Author

**Krishna Arora**

Aspiring **Data Analyst / Data Scientist**

💻 Python | 📊 Data Analysis | 📈 Visualization | 🤖 Machine Learning

Linkedin
www.linkedin.com/in/krishna-arora-14ba6631b

---

# ⭐ Support

If you found this project useful, please **star ⭐ the repository**.
