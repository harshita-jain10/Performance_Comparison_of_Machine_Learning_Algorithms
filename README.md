# Performance Comparison of Machine Learning Algorithms on Titanic Dataset

## Project Overview
This project compares the performance of different Machine Learning algorithms on the Titanic dataset. The objective is to evaluate and identify the best-performing model using performance metrics such as Accuracy Score and F1 Score.

## Objective
The objective of this project is to:
- Apply multiple Machine Learning algorithms
- Compare their predictive performance
- Evaluate models using Accuracy and F1 Score
- Identify the best-performing algorithm

## Dataset
- Dataset Name: Titanic Dataset
- Source: Kaggle
- Problem Type: Binary Classification (Survival Prediction)

## Data Preprocessing
The following preprocessing steps were performed:

- Handling missing values
- Removing unnecessary columns
- Encoding categorical variables
- Splitting dataset into training and testing sets

## Algorithms Used
The following Machine Learning algorithms were implemented:

1. Logistic Regression  
2. K-Nearest Neighbors (KNN)  
3. Decision Tree  

## Evaluation Metrics
Models were evaluated using:

- Accuracy Score
- F1 Score
- Classification Report
- Confusion Matrix

## Performance Comparison

| Algorithm | Accuracy | F1 Score |
|------------|-----------|-----------|
| Logistic Regression | 1.00 | 1.00 |
| KNN | 0.63 | 0.41 |
| Decision Tree | 1.00 | 1.00 |

## Output Screenshots

### Performance Comparison Table
![Comparison Table](images/comparison_table.png)

### Accuracy Comparison Graph
![Accuracy Graph](images/accuracy_graph.png)

### Classification Report
![Classification Report](images/classification_report.png)

### Confusion Matrix
![Confusion Matrix](images/confusion_matrix.png)

## Conclusion
The performance of Logistic Regression, KNN, and Decision Tree algorithms was compared using Accuracy and F1 Score. Logistic Regression and Decision Tree achieved the highest performance, while KNN showed comparatively lower accuracy and F1 Score. Therefore, Logistic Regression and Decision Tree can be considered the best-performing models for this dataset.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Repository Structure
project/
│
├── project.ipynb
├── README.md
└── images/
       ├── comparison_table.png
       ├── accuracy_graph.png
       ├── classification_report.png
       └── confusion_matrix.png

## Author
Harshita Jain
