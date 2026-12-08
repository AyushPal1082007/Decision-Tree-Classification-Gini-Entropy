# Decision Tree Classification using Gini and Entropy

## Project Overview

This project explores Decision Tree Classification using two different splitting criteria: Gini Impurity and Entropy.

Both models are trained on the Breast Cancer Wisconsin dataset to understand how different impurity measures influence the decision-making process and classification performance.

## Objectives

- Understand how Decision Tree classifiers work.
- Implement CART using Gini Impurity.
- Build an entropy-based, ID3-style decision tree.
- Evaluate both models using classification metrics.
- Visualize the trained trees and compare their performance.

## Dataset

**Breast Cancer Wisconsin Dataset**

The dataset is loaded from `decision_tree_data.csv`.

- `target` is the classification label.
- Remaining columns are used as input features.
- The data is divided into training and testing sets using an 80:20 split.
- Stratified sampling maintains the class distribution across both sets.

## Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Load the dataset and inspect its structure.
2. Separate the input features and target column.
3. Split the data into training and testing sets.
4. Train a CART Decision Tree using Gini Impurity.
5. Train an entropy-based Decision Tree for comparison.
6. Generate predictions and evaluate both classifiers.
7. Visualize the decision trees and compare test accuracy.

## Models Implemented

### 1. CART with Gini Impurity

The CART classifier uses Gini Impurity to select feature splits. The model is configured with a maximum depth of 4.

### 2. Entropy-Based Decision Tree

The second classifier uses Entropy as its splitting criterion. It demonstrates the ID3-style approach using scikit-learn.

Note: This is an entropy-based demonstration, not a manual implementation of the original ID3 algorithm.

## Evaluation

The notebook evaluates the models using:

- Accuracy
- Precision
- Recall
- F1-score
- Classification Report
- Confusion Matrix (CART model)

## Visualizations

- Decision tree structure using Gini Impurity.
- Decision tree structure using Entropy.
- Confusion matrix for the CART classifier.
- Bar chart comparing the test accuracy of both models.

## How to Run

1. Clone this repository.
2. Install the required libraries:

   ```bash
   pip install pandas matplotlib scikit-learn jupyter
   ```

3. Make sure `decision_tree_data.csv` is available in the `datasets` folder.
4. Open the notebook in Jupyter Notebook.
5. Run all cells in sequence.

## Key Learnings

- How decision trees divide data using feature-based conditions.
- Difference between Gini Impurity and Entropy.
- Role of Information Gain in selecting splits.
- How tree depth affects model complexity.
- How to evaluate and visualize classification models.

## Conclusion

This project provides a practical comparison of Gini-based and entropy-based Decision Tree classifiers. It demonstrates how different splitting criteria can be used to build classification models and how their performance can be evaluated using scikit-learn.
