# 💧 Water Quality Prediction Using Machine Learning

## 📌 Project Overview

This project uses Machine Learning algorithms to predict water potability based on various water quality parameters.

The objective is to classify water samples as **Potable (1)** or **Non-Potable (0)** using supervised machine learning techniques.

## 🎯 Objectives

- Analyse water quality data.
- Perform data preprocessing and exploratory data analysis.
- Build and compare machine learning classification models.
- Evaluate model performance using classification metrics.
- Predict water potability for sample inputs.

## 📂 Dataset

- Dataset: Water Potability Dataset
- Total Records: 3,276
- Input Features: 9
- Target Variable: Potability

### Features

1. pH
2. Hardness
3. Solids
4. Chloramines
5. Sulfate
6. Conductivity
7. Organic Carbon
8. Trihalomethanes
9. Turbidity

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
## 📁 Project Structure

Water-Quality-Prediction/
│
├── water_quality_prediction.ipynb
├── water_potability.csv
├── requirements.txt
├── .gitignore
└── README.md
## ⚙️ Project Workflow

1. Data Collection
2. Data Exploration
3. Data Cleaning and Preprocessing
4. Exploratory Data Analysis (EDA)
5. Train-Test Split
6. Model Training
7. Model Comparison
8. Model Evaluation
9. Feature Importance Analysis
10. Sample Prediction

## 🤖 Machine Learning Algorithms

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

Both original and class-balanced models were evaluated.

## 📊 Balanced Model Performance

| Model | Accuracy | Precision | Recall | F1 Score |
| --- | ---: | ---: | ---: | ---: |
| Logistic Regression | 52.44% | 41.46% | 53.12% | 0.4658 |
| Decision Tree | 59.45% | 47.97% | 46.09% | 0.4701 |
| Random Forest | 66.62% | 66.67% | 28.91% | 0.4033 |

The balanced Decision Tree achieved the highest F1 score among the six evaluated models.

## 🔍 Feature Importance

The Decision Tree model identified the following important features:

- pH
- Chloramines
- Sulfate
- Hardness
- Trihalomethanes

## 🔮 Sample Prediction

A sample water-quality reading was generated using the median values of the dataset.

The trained Balanced Decision Tree model classified this sample as Non-Potable Water.

## 📌 Conclusion

This project demonstrates how machine learning algorithms can be applied to water quality classification.

The results show that model performance varies across different evaluation metrics, highlighting the importance of considering precision, recall and F1 score alongside accuracy.

## ⚠️ Disclaimer

This project is developed for academic and educational purposes. Predictions from this model should not be considered a substitute for laboratory water-quality testing or official drinking-water safety assessments.

## 👩‍💻 Author

**Poornima Kathiresan**

GitHub: [poornima-creator](<https://github.com/poornima-creator>)
