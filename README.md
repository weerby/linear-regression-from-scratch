# linear-regression-from-scratch
Salary prediction using Linear Regression implemented from scratch with NumPy and Gradient Descent.
# Salary Prediction – Linear Regression From Scratch

## Overview

This project implements Linear Regression from scratch using Python and NumPy to predict salary based on years of experience.

The main goal is to understand the mathematical foundations and practical implementation of Linear Regression without using pre-built regression models.

## Dataset

- Source: [Salary Dataset on Kaggle](https://www.kaggle.com/datasets/rsadiq/salary/data)
- Feature: Years of Experience
- Target: Salary

## Implementation

- Data exploration
- Train-test split
- Feature and target standardization
- Linear Regression from scratch
- Cost function
- Gradient computation
- Batch Gradient Descent
- Learning rate experimentation
- Model evaluation using MSE, RMSE and R²
- Salary prediction on new data

## Results

| Metric | Training Set | Test Set |
|---|---:|---:|
| MSE | 0.028364 | 0.051203 |
| RMSE | 0.168416 | 0.226282 |
| R² | 0.971636 | 0.891423 |

MSE and RMSE are calculated on standardized targets.

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn (data preprocessing and splitting)
- Kaggle Notebook

## Project Structure

- `salary_prediction.ipynb`: Complete implementation and evaluation.
- `README.md`: Project documentation.

## Learning Objectives

This project is part of my Machine Learning learning journey after completing Course 1 of Andrew Ng's Machine Learning Specialization.
