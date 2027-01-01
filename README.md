# 🌳 Decision Tree Classification – Machine Learning

## 📌 Project Overview

This project demonstrates the implementation of a **Decision Tree Classifier** using Python and Scikit-learn.

The objective is to understand how a Decision Tree algorithm makes predictions based on input features and how changing the tree depth affects model complexity and decision-making.

The project uses student performance data to predict whether a student will pass or fail based on study hours and attendance.

## 🎯 Project Objectives

- Understand the working of the Decision Tree Classification algorithm.
- Implement a Decision Tree using Scikit-learn.
- Predict student performance based on study hours.
- Evaluate model performance using classification metrics.
- Visualize decision-making using tree diagrams.
- Understand the impact of `max_depth` on model complexity.
- Explore underfitting, good fit, and overfitting.

## 🛠️ Technologies & Libraries Used

- Python
- Pandas – Data manipulation
- Matplotlib – Data visualization
- Scikit-learn – Machine Learning
- Jupyter Notebook – Development environment

## 📂 Dataset Description

The project uses two datasets.

### Dataset 1: Student Performance

| Feature | Description |
|---|---|
| Hours | Number of study hours |
| Pass | Target variable (0 = Fail, 1 = Pass) |

### Dataset 2: Student Performance with Attendance

| Feature | Description |
|---|---|
| Hours | Number of study hours |
| Attendance | Student attendance percentage |
| Pass | Target variable (0 = Fail, 1 = Pass) |

The second dataset helps demonstrate how a Decision Tree works with multiple input features.

## ⚙️ Project Implementation

### 1. Data Preparation
- Created sample datasets using Pandas.
- Separated independent variables (X) and dependent variable (y).
- Examined the shape and data types of the variables.

### 2. Model Training
Implemented the Decision Tree Classifier using:

`DecisionTreeClassifier(random_state=42)`

The `random_state` parameter ensures reproducibility.

### 3. Prediction
Used the trained model to predict student results for different study hours, including:

- 3 hours
- 7 hours
- 4.5 hours

### 4. Model Evaluation

Evaluated predictions using the following metrics:

- **Accuracy:** Measures overall prediction correctness.
- **Confusion Matrix:** Shows correct and incorrect classifications.
- **Precision:** Measures how many predicted positive cases are actually positive.
- **Recall:** Measures how many actual positive cases are correctly identified.
- **F1-Score:** Harmonic mean of precision and recall.

### 5. Decision Tree Visualization

Visualized the trained decision tree using Matplotlib and Scikit-learn's `plot_tree()` function.

### 6. Understanding Tree Depth

Compared different tree configurations:

| Tree Configuration | Purpose |
|---|---|
| max_depth = 1 | Understand a simple decision tree |
| max_depth = 2 | Explore additional decision levels |
| max_depth = 3 | Observe increased tree complexity |
| max_depth = 10 | Explore a deeper tree |
| max_depth = None | Allow the tree to grow without a specified depth limit |

## 📊 Key Concepts Learned

**Decision Tree:** A supervised machine learning algorithm that makes predictions using a sequence of feature-based decisions.

**Root Node:** The starting point of the decision tree.

**Decision Node:** A node where the data is split based on a condition.

**Leaf Node:** The final node that provides the prediction.

**Gini Impurity:** A measure used to evaluate the impurity of a node.

**Overfitting:** When a model learns the training data too closely and may perform poorly on unseen data.

**Underfitting:** When a model is too simple to capture the underlying patterns in the data.

## 📈 Learning Outcomes

- Developed practical understanding of Decision Tree Classification.
- Learned how to train and test a classification model.
- Understood the importance of classification evaluation metrics.
- Explored how tree depth influences model complexity.
- Learned to interpret decision tree visualizations.
- Gained practical exposure to supervised machine learning.

## 🚀 How to Run This Project

1. Clone the repository:

   ```bash
   git clone https://github.com/anujbhatt30/Decision-Tree-Classification.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Decision-Tree-Classification
   ```

3. Install the required libraries:

   ```bash
   pip install pandas matplotlib scikit-learn jupyter
   ```

4. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open the `decision tree.ipynb` notebook and run the cells.

## 👨‍💻 Author

**Anuj Bhatt**

MBA – Artificial Intelligence & Data Science

GitHub: [anujbhatt30](https://github.com/anujbhatt30)

---

⭐ If you find this project useful, consider giving the repository a star!

#MachineLearning #DecisionTree #Python #ScikitLearn #DataScience #ArtificialIntelligence #Classification