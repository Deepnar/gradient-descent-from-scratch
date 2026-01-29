# Linear Regression from Scratch (Gradient Descent)

This project implements **linear regression from first principles**, without using any machine learning libraries.
The goal is to deeply understand how gradient descent optimizes model parameters rather than treating ML as a black box.

## What This Project Demonstrates
- Mathematical formulation of linear regression
- Mean Squared Error (MSE) as a loss function
- Manual computation of gradients
- Iterative parameter updates using gradient descent
- Convergence behavior of optimization algorithms

## Model Definition
The model is defined as:

y = w·x + b

Where:
- w is the weight (slope)
- b is the bias (intercept)

## Optimization
- Loss Function: Mean Squared Error (MSE)
- Optimization Method: Batch Gradient Descent
- Parameters initialized manually
- Gradients computed analytically (no autograd)

## Dataset
A small synthetic dataset is used to keep the focus on **learning dynamics** rather than data complexity:

x = [1, 2, 3, 4]  
y = [3, 5, 7, 9]  (y = 2x + 1)

## Results
After sufficient training iterations:
- The learned weight converges close to 2
- The bias converges close to 1
- Loss decreases steadily, demonstrating successful optimization

## Why This Matters
Understanding optimization and gradients at this level is foundational for:
- Neural networks
- Backpropagation
- Modern deep learning frameworks like PyTorch

This project serves as a conceptual bridge between mathematics and practical machine learning.
