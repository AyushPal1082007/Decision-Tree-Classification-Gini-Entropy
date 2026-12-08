# Breast Cancer Classification using Decision Trees

## Overview

This project explores Decision Tree Classification using two different splitting criteria: Gini Impurity and Entropy.

Both classifiers are trained on the Breast Cancer dataset to understand how different splitting methods affect classification performance. The project also includes visualizations of the decision trees and a comparison of their accuracy.

## Objectives

- Understand the working of Decision Tree Classification.
- Explore Gini Impurity and Entropy as splitting criteria.
- Train and evaluate two Decision Tree models.
- Compare classification performance.
- Visualize the decision trees and model predictions.

## Dataset

The project uses the Breast Cancer dataset stored in `data.csv`.

- **Target column:** `diagnosis`
- **Input features:** Remaining relevant columns
- **Removed columns:** `id` and unnamed columns, if present
- **Training data:** 80%
- **Testing data:** 20%

Stratified sampling is used to maintain the class distribution in the training and testing sets.

## Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Models Implemented

### 1. Decision Tree using Gini Impurity

The first classifier uses Gini Impurity to select the best feature splits. It is configured with a maximum tree depth of 4.

### 2. Decision Tree using Entropy

The second classifier uses Entropy as its splitting criterion. It is also limited to a maximum depth of 4, allowing a fair comparison between the two models.

Both classifiers are implemented using Scikit-learn's `DecisionTreeClassifier`.

## Project Workflow

1. Load and inspect the dataset.
2. Separate the input features and target variable.
3. Remove unnecessary columns.
4. Split the data into training and testing sets.
5. Train the Gini-based Decision Tree.
6. Train the Entropy-based Decision Tree.
7. Generate predictions using both models.
8. Evaluate performance using accuracy and classification reports.
9. Visualize the decision trees and compare their results.

## Evaluation Metrics

The notebook uses:

- Accuracy
- Precision
- Recall
- F1-score
- Classification Report

A confusion matrix is also generated for the Gini-based classifier.

## Visualizations

- Gini-based Decision Tree structure.
- Entropy-based Decision Tree structure.
- Confusion Matrix for the Gini model.
- Bar chart comparing the test accuracy of both models.

## Key Learnings

- Understanding how Decision Trees make predictions.
- Difference between Gini Impurity and Entropy.
- How splitting criteria influence tree construction.
- Importance of controlling tree depth.
- Evaluating classification models using different metrics.
- Using visualizations to understand model behaviour.

## How to Run

1. Clone this repository.
2. Install the required libraries:

   ```bash
   pip install pandas matplotlib scikit-learn jupyter
   ```

3. Keep `data.csv` in the same directory as the notebook.
4. Open the notebook using Jupyter Notebook.
5. Run all cells.

## Conclusion

This project provides a practical comparison of two Decision Tree classification approaches using Gini Impurity and Entropy. By training both models on the same dataset and comparing their evaluation metrics, it helps illustrate how different splitting criteria influence the classification process.
