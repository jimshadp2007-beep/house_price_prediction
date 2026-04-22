# house_price_prediction
📌 Project Overview

This project aims to predict house prices using different regression algorithms.
The dataset includes features like number of bedrooms, bathrooms, living area, and more.

We implemented and compared multiple models to find the most accurate one.

📂 Dataset
Source: Kaggle House Sales Dataset
Link: https://www.kaggle.com/datasets/harlfoxem/housesalesprediction
🎯 Objective
Understand regression algorithms
Apply machine learning models to predict continuous values
Compare model performance
⚙️ Technologies Used
Python 🐍
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
🔄 Project Workflow
1. Data Loading and Preprocessing
Loaded dataset using Pandas
Checked for missing values
Removed unnecessary columns (id, date)
Scaled features using StandardScaler
Handled outliers using IQR method
2. Exploratory Data Analysis (EDA)
Histogram to understand price distribution
Scatter plot to analyze relationships
Boxplot to detect outliers

Key Insights:

Price distribution is skewed
Strong relationship between living area and price
Presence of outliers
3. Models Implemented
🔹 Linear Regression
Simple model based on linear relationships
Works as a baseline
🌳 Decision Tree Regressor
Splits data into decision rules
Handles non-linear data
🌲 Random Forest Regressor
Ensemble model (multiple trees)
Provides higher accuracy and reduces overfitting
4. Model Evaluation

We evaluated models using:

Mean Absolute Error (MAE)
Mean Squared Error (MSE)
R² Score
Model	Performance
Linear Regression	Moderate
Decision Tree	High variance (overfitting)
Random Forest	Best performance ✅
📊 Results
Random Forest achieved the best accuracy
It handled complex relationships better than other models
🎥 Video Explanation

A short explanation video is included explaining:

Steps followed
Models used
Results obtained
📝 Conclusion

In this project, we successfully predicted house prices using regression techniques.
Among all models, Random Forest Regressor performed the best due to its ability to handle complex and non-linear data.

🚀 How to Run the Project
# Clone the repository
git clone https://github.com/your-username/house-price-prediction.git

# Navigate to the project folder
cd house-price-prediction

# Install dependencies
pip install -r requirements.txt

# Run Jupyter Notebook
jupyter notebook
📁 Project Structure
├── data/
│   └── kc_house_data.csv
├── notebook/
│   └── house_price_prediction.ipynb
├── README.md
└── requirements.txt
👤 Author
Name: Jimshad
Course: AI & Data Science
⭐ Acknowledgements
Kaggle for providing the dataset
Scikit-learn for machine learning tools
