
# DS201 Capstone 4: Introduction to Machine Learning

**Author:** Nick Blalock  
**Institution:** Lafayette College  
**Course:** DS201

## Project Overview

The purpose of this project is to explore fundamental machine
learning concepts through regression and image classification.
The project examines how model complexity, data preprocessing,
regularization, and dataset difficulty affect predictive
performance and the ability of a model to generalize to unseen data.

## Google Colab Notebook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nblalock14/Capstone_4_Machine_Learning/blob/main/Blalock_Capstone_4_DS201.ipynb)

[View Completed Notebook on GitHub](https://github.com/nblalock14/Capstone_4_Machine_Learning/blob/main/Blalock_Capstone_4_DS201.ipynb)


## Video Walkthrough

[Watch my Capstone 4 Video on YouTube](https://youtu.be/TAbveqoDvRI)

The video provides a walkthrough of the completed notebook,
explaining the machine learning concepts, visualizations,
performance metrics, and conclusions from both parts of
the project.

## Part 1: Polynomial Regression

The first part of the project uses a synthetic dataset to
examine the relationship between model complexity and predictive
performance.

The analysis includes:

- Generating a synthetic dataset with random noise.
- Splitting data into training and testing sets.
- Scaling data through standardization.
- Training polynomial regression models of degrees 1, 5, and 20.
- Identifying underfitting and overfitting.
- Applying Ridge regularization to reduce overfitting.

### Regression Results

| Model | Training R² | Testing R² |
| --- | ---: | ---: |
| Degree 1 | 0.6065 | 0.5951 |
| Degree 5 | 0.8119 | 0.8766 |
| Degree 20 | 0.8364 | -0.1491 |
| Degree 20 with Ridge | 0.8172 | 0.8672 |

The degree 1 model demonstrates underfitting because it is
too simple to capture the underlying nonlinear relationship.
The degree 5 model achieves the highest testing R², while
the degree 20 model demonstrates overfitting.

Applying Ridge regularization significantly improves the
degree 20 model's testing performance by penalizing large
coefficients and reducing its sensitivity to random noise.

## Part 2: Image Classification with Neural Networks

The second part of the project compares simple and deeper
feedforward neural networks using the MNIST and Fashion
MNIST datasets.

The analysis includes:

- Loading and preprocessing image datasets.
- Normalizing pixel values.
- Training a simple neural network with one hidden layer.
- Training a deeper neural network with three hidden layers.
- Comparing training and testing accuracy.
- Evaluating the impact of dataset complexity on performance.

### Neural Network Results

| Dataset | Model | Training Accuracy | Testing Accuracy |
| --- | --- | ---: | ---: |
| MNIST | Simple NN | 97.94% | 96.81% |
| MNIST | Deeper NN | 99.18% | 97.83% |
| Fashion MNIST | Simple NN | 88.60% | 86.50% |
| Fashion MNIST | Deeper NN | 89.82% | 87.28% |

The deeper neural network achieved higher testing accuracy
on both datasets. However, both architectures performed
considerably worse on Fashion MNIST because of the increased
difficulty of distinguishing between clothing categories.

## Key Findings

- Data splitting is necessary to evaluate generalization.
- Data scaling improves numerical stability and model training.
- Insufficient model complexity can result in underfitting.
- Excessive model complexity can result in overfitting.
- Ridge regularization improves generalization by penalizing
  large coefficients.
- Deeper neural networks can learn more complex relationships.
- Dataset complexity plays a significant role in predictive
  performance.

## Tools and Technologies

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow and Keras

## Conclusion

This project demonstrates that increasing model complexity
can improve predictive performance, but excessive complexity
can also lead to overfitting. The results emphasize the
importance of balancing model complexity with generalization,
while also considering the difficulty and characteristics
of the dataset.

## Acknowledgments

The original instructional notebook was provided by
Professor Christian Lopez at Lafayette College.

[Original Course Notebook Repository](https://github.com/lopezbec/intro_python_notebooks)
