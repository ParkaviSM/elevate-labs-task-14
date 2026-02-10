Titanic Survival Prediction – Machine Learning Project
📌 Project Overview

This project focuses on building and evaluating multiple machine learning models to predict passenger survival on the Titanic dataset. The goal is to compare different algorithms using the same preprocessing steps and select the best-performing model based on evaluation metrics.

The entire workflow—data preprocessing, model training, evaluation, and selection—is implemented in a Jupyter Notebook.

📂 Project Structure
├── Task_14.ipynb      # Jupyter Notebook containing data analysis and ML models
├── train.csv          # Titanic training dataset
└── README.md          # Project documentation

📊 Dataset

Source: Titanic Dataset (commonly used for binary classification tasks)

File: train.csv

Target Variable: Survived

0 → Did not survive

1 → Survived

Key Features

Passenger class (Pclass)

Sex

Age

Fare

Number of siblings/spouses aboard

Number of parents/children aboard

Embarkation port

⚙️ Workflow

Data Loading

Load the dataset from train.csv

Data Preprocessing

Handle missing values

Encode categorical features

Feature scaling (if required)

Model Training

Train multiple machine learning models

Model Evaluation

Compare models using accuracy and other metrics

Model Selection

Select the best-performing model based on generalization performance

🧠 Machine Learning Models

The notebook explores and compares multiple models, such as:

Logistic Regression

Decision Tree

Random Forest

Other classification algorithms (as implemented in the notebook)

🛠️ Technologies Used

Python

Jupyter Notebook

Pandas

NumPy

Scikit-learn

Matplotlib / Seaborn (for visualization)

▶️ How to Run the Project

Clone the repository:

git clone <your-repo-link>


Install required libraries:

pip install pandas numpy scikit-learn matplotlib seaborn


Open the notebook:

jupyter notebook Task_14.ipynb


Run all cells to reproduce the results.

✅ Results

Multiple models were trained and evaluated using the same preprocessing pipeline. Based on evaluation metrics and overall performance, the best model was selected for future use.
