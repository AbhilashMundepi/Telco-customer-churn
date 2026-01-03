print('''
Customer churn is a major challenge for telecom companies. This project focuses on analyzing customer data and building machine learning models to predict whether a customer will churn or not, helping businesses take proactive retention measures.

 The project covers:

 Data cleaning and preprocessing

 Exploratory Data Analysis (EDA)

 Model building using multiple ML algorithms

 Model evaluation and comparison

 📁 Dataset

 Dataset Name: Telco Customer Churn

 Source: IBM Sample Dataset

 Target Variable: Churn

 Yes → Customer left the service

 No → Customer stayed

 🛠️ Technologies Used

 Programming Language: Python

 Libraries:

 pandas

 numpy

 matplotlib

 seaborn

 scikit-learn

 Platform: Google Colab

 🔍 Exploratory Data Analysis (EDA)

 Key EDA steps performed:

 Checked missing and invalid values

 Analyzed churn distribution

 Visualized churn by:

 Contract type

 Tenure

 Monthly charges

 📌 Key Insights

 Customers with month-to-month contracts show higher churn.

 Short-tenure customers are more likely to churn.

 Higher monthly charges increase churn probability.

 ⚙️ Data Preprocessing

 Removed irrelevant column (customerID)

 Converted TotalCharges to numeric and handled missing values

Encoded categorical variables using LabelEncoder

 Scaled features for Logistic Regression

 🤖 Model Building

 Two machine learning models were trained:

 1️⃣ Logistic Regression

 Simple and interpretable baseline model

 Requires feature scaling

 2️⃣ Random Forest Classifier

 Handles non-linear relationships

 Captures complex feature interactions

 📈 Model Evaluation Metrics

 Models were evaluated using:

 Accuracy

 Precision

 Recall

 F1-score

 📊 Performance Summary
  Model       	                   Accuracy	            F1 Score
 Logistic Regression	             Moderate	            Moderate
 Random Forest	                   Higher	              Higher

 📌
 ✅ Best Model

 Random Forest Classifier performed better due to:

  Higher F1-score

 Better handling of feature interactions

 Improved churn prediction on imbalanced data

 🎯 Optional Improvement

 Hyperparameter tuning was applied to Random Forest to further improve performance.

 Future improvements may include:

 ROC-AUC optimization

 Feature importance analysis

 SMOTE for class imbalance

 🚀 How to Run the Project

 Open Google Colab or Jupyter Notebook

 Upload the dataset (Telco-Customer-Churn.csv)

 Run the notebook cells sequentially

 View model performance and insights

 📌 Conclusion

 This project demonstrates a complete end-to-end machine learning pipeline for churn prediction, from raw data to model evaluation. It highlights how data-driven insights can help telecom companies reduce customer churn.

 👤 Author

 Abhilash Mundepi
 📧 Email: abhilashmundepi895@gmail.com
''')
     
