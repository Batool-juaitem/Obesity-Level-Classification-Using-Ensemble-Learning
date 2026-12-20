# Obesity Level Classification Using Ensemble Learning

## 1. Project Overview

This project focuses on multiclass classification of obesity levels using machine learning, neural networks, and ensemble learning techniques.

The main objectives are to compare five optimization algorithms, train three different machine learning classifiers, and combine their predictions using a Soft Voting Ensemble Classifier.

## 2. Dataset Description

- **Dataset:** Obesity Levels Classification Dataset
- **Total Records:** 2,111
- **Total Features:** 17
- **Target Variable:** `NObeyesdad`
- **Number of Classes:** 7
- **Training Samples:** 1,688
- **Testing Samples:** 423

### Target Classes

1. Insufficient Weight
2. Normal Weight
3. Overweight Level I
4. Overweight Level II
5. Obesity Type I
6. Obesity Type II
7. Obesity Type III

## 3. Optimization Algorithms

Five optimization algorithms were implemented using a Neural Network model:

1. Gradient Descent (Full-Batch)
2. Stochastic Gradient Descent (SGD)
3. Mini-Batch Gradient Descent
4. RMSprop
5. Adam

Each optimizer was evaluated using the same dataset and classification metrics.

### Optimizer Performance Results

| Optimizer | Accuracy | Precision | Recall | F1-Score | Log Loss |
|---|---:|---:|---:|---:|---:|
| Gradient Descent | 0.2553 | 0.2390 | 0.2553 | 0.2111 | 1.9041 |
| SGD | 0.9362 | 0.9373 | 0.9362 | 0.9366 | 0.1804 |
| Mini-Batch GD | 0.7825 | 0.7818 | 0.7825 | 0.7747 | 0.6531 |
| RMSprop | 0.9291 | 0.9309 | 0.9291 | 0.9285 | 0.1658 |
| Adam | 0.9314 | 0.9330 | 0.9314 | 0.9315 | 0.1613 |

**Best Optimizer:** Stochastic Gradient Descent (SGD), achieving an accuracy of **93.62%** and an F1-score of **93.66%**.

## 4. Machine Learning Models

Three classification models were trained:

- **Random Forest:** Uses multiple decision trees to perform classification.
- **Support Vector Machine (SVM):** Uses an RBF kernel to distinguish between classes.
- **K-Nearest Neighbors (KNN):** Classifies samples based on their nearest neighbors.

### Individual Model Results

| Model | Accuracy | Precision | Recall | F1-Score | Log Loss |
|---|---:|---:|---:|---:|---:|
| Random Forest | 0.9291 | 0.9347 | 0.9291 | 0.9306 | 0.3083 |
| SVM | 0.9338 | 0.9349 | 0.9338 | 0.9342 | 0.1822 |
| KNN | 0.8534 | 0.8495 | 0.8534 | 0.8456 | 1.5400 |

## 5. Ensemble Learning – Soft Voting Classifier

A Soft Voting Classifier was developed to combine the predictions of the three trained models:

- Random Forest
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)

The Soft Voting approach combines the predicted class probabilities of the individual classifiers to generate the final prediction.

### Soft Voting Results

| Metric | Score |
|---|---:|
| Accuracy | 0.9314 |
| Precision | 0.9322 |
| Recall | 0.9314 |
| F1-Score | 0.9317 |
| Log Loss | 0.2547 |

## 6. Performance Analysis

The experimental results show that:

- SGD achieved the highest accuracy among the five optimization algorithms, with **93.62%**.
- SVM achieved the highest accuracy among the three individual machine learning models, with **93.38%**.
- The Soft Voting Classifier achieved an accuracy of **93.14%**.
- KNN achieved an accuracy of **85.34%**.
- Full-Batch Gradient Descent achieved the lowest accuracy, indicating that its training configuration did not perform as effectively as the other optimizers.

Although Soft Voting performed well, SVM achieved a slightly higher individual accuracy.

## 7. Evaluation Metrics

The following metrics were used to evaluate model performance:

- **Accuracy:** Measures the proportion of correctly classified samples.
- **Precision:** Measures how many predicted positive classifications were correct.
- **Recall:** Measures how many actual class samples were correctly identified.
- **F1-Score:** Represents the balance between precision and recall.
- **Log Loss:** Evaluates the quality of predicted class probabilities.

Precision, Recall, and F1-Score were calculated using weighted averaging.

## 8. Project Structure

```text
Obesity_Multiclass_Ensemble_Learning/
│
├── 01-gradient-descent.ipynb
├── 02-stochastic-gradient-descent.ipynb
├── 03-mini-batch-gradient-descent.ipynb
├── 04-rmsprop.ipynb
├── 05-adam.ipynb
├── three-models-and-voting.ipynb
│
└── README.md
```

## 9. Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- TensorFlow / Keras
- Matplotlib
- Jupyter Notebook
- Kaggle

## 10. Conclusion

This project demonstrates the application of optimization algorithms and ensemble learning techniques to multiclass obesity level classification.

Five optimization algorithms were compared using a Neural Network, while three machine learning classifiers were trained and evaluated separately.

The results show that SGD performed best among the tested optimizers, while SVM achieved the highest accuracy among the individual machine learning models. The Soft Voting Classifier also achieved strong classification performance by combining the predictions of Random Forest, SVM, and KNN.

Overall, the project provides a comparison of different optimization strategies and machine learning approaches for multiclass classification.

---

**Project Type:** Multiclass Classification | Ensemble Learning | Machine Learning
