🚀 XGBOOST CLASSIFIER – EMPLOYEE ATTRITION PREDICTION



MACHINE LEARNING ALGORITHMS SERIES – PROJECT 13



\---



📌 PROJECT OVERVIEW



This project predicts whether an employee is likely to leave an organization using the XGBoost Classification Algorithm.



The project uses the IBM HR Analytics Employee Attrition dataset and applies machine learning techniques to analyze employee-related factors.



🎯 PROJECT OBJECTIVES



\- Predict employee attrition.

\- Analyze important factors affecting employee turnover.

\- Build an XGBoost classification model.

\- Improve model performance using hyperparameter tuning.

\- Compare baseline and tuned models.



📂 DATASET INFORMATION



Dataset: IBM HR Analytics Employee Attrition



Target Column: Attrition



\- No – 0

\- Yes – 1



🛠️ TECHNOLOGIES USED



\- Python

\- NumPy

\- Pandas

\- Matplotlib

\- Seaborn

\- Scikit-learn

\- XGBoost

\- Joblib

\- Jupyter Notebook



🔍 DATA PREPROCESSING



\- Checked missing values.

\- Checked duplicate records.

\- Removed unnecessary columns.

\- Converted categorical variables using One-Hot Encoding.

\- Converted target values into numerical format.

\- Split data into training and testing sets.

\- Used stratified sampling to maintain class distribution.



🤖 MACHINE LEARNING ALGORITHM



XGBOOST CLASSIFIER



XGBoost is an advanced ensemble learning algorithm based on Gradient Boosting.



It combines multiple decision trees to improve prediction performance.



📊 MODEL PERFORMANCE



BASELINE XGBOOST MODEL



Evaluation Metric| Score

Accuracy| 80.61%

Precision| 0.4000

Recall| 0.4255

F1 Score| 0.4124



TUNED XGBOOST MODEL



Evaluation Metric| Score

Accuracy| 80.95%

Precision| 0.4151

Recall| 0.4681

F1 Score| 0.4400

ROC-AUC| 0.7743



⚙️ HYPERPARAMETER TUNING



Used GridSearchCV with 5-fold cross-validation.



Best Parameters:



\- Learning Rate: 0.05

\- Max Depth: 3

\- Number of Estimators: 200

\- Subsample: 0.8



Best Cross-Validation F1 Score: 0.5509



📈 VISUALIZATIONS



The project includes:



\- Attrition Distribution

\- Age Distribution

\- Monthly Income Distribution

\- Job Satisfaction vs Attrition

\- Overtime vs Attrition

\- Department vs Attrition

\- Correlation Heatmap

\- Confusion Matrix

\- ROC Curve

\- Feature Importance

\- Model Accuracy Comparison



💾 SAVED MODELS



\- "xgboost\_baseline\_model.pkl"

\- "xgboost\_tuned\_model.pkl"



📁 PROJECT STRUCTURE



XGBoost\_Employee\_Attrition\_Prediction\_13/

│

├── dataset/

│   └── employee\_attrition.csv

│

├── notebooks/

│   └── XGBoost\_Employee\_Attrition\_Prediction.ipynb

│

├── graphs/

│

├── model/

│   ├── xgboost\_baseline\_model.pkl

│   └── xgboost\_tuned\_model.pkl

│

├── reports/

│

├── requirements.txt

├── .gitignore

└── README.md



▶️ HOW TO RUN THE PROJECT



Step 1: Clone the repository.



Step 2: Install the required libraries.



pip install -r requirements.txt



Step 3: Open Jupyter Notebook.



jupyter notebook



Step 4: Open the notebook:



"XGBoost\_Employee\_Attrition\_Prediction.ipynb"



Step 5: Run all cells.



📚 KEY LEARNINGS



\- Understanding XGBoost Classification.

\- Handling imbalanced datasets.

\- One-Hot Encoding.

\- Model evaluation.

\- Confusion Matrix and ROC-AUC.

\- Feature Importance.

\- Hyperparameter tuning using GridSearchCV.

\- Comparing baseline and tuned models.



⚠️ DISCLAIMER



This project is developed for educational and learning purposes only. Predictions should not be used as the sole basis for real employee hiring, retention, or termination decisions.



👩‍💻 MACHINE LEARNING ALGORITHMS SERIES



PROJECT 13 – XGBOOST CLASSIFIER



Learning Machine Learning, One Algorithm at a Time! 🚀

