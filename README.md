# Perceptron — Digit Recognition (Mathematical Notes)

## Overview
This project explores the perceptron algorithm and simple neural network approaches for digit classification (e.g., MNIST-like datasets). The README summarizes perceptron updates, multiclass extensions, convergence properties, and practical considerations.

## Binary Perceptron
Given labeled data (x_i, y_i) with y_i ∈ {+1, -1}, the perceptron learns weights w by the online update rule:
- Initialize w ← 0 (or small random).
- For each example i, predict \(\hat y = \mathrm{sign}(w^T x_i)\). If \(\hat y \ne y_i\), update:
$$
w \leftarrow w + y_i x_i.
$$
This modifies the hyperplane to reduce the error on the misclassified example.

### Convergence Theorem
If the data are linearly separable with margin γ>0 and all examples have bounded norm ||x_i|| ≤ R, the perceptron makes at most \((R/\gamma)^2\) mistakes before converging to a separating hyperplane.

## Multiclass Perceptron
Use one-vs-all or a weight matrix W ∈ R^{K×d} (K classes). Predict class k = argmax_j (w_j^T x). On mistake (true class a, predicted b):
$$
w_a \leftarrow w_a + x, \quad w_b \leftarrow w_b - x.
$$

## Practical Points for Digit Recognition
- Data preprocessing (normalization, PCA) helps with linear separability.
- Perceptron is fast but limited; often replaced by logistic regression or neural networks for higher accuracy.
- Use pocket algorithm to keep best-performing weights when data non-separable.

## Extensions
- Multilayer perceptron (neural network) with gradient-based training.
- Regularization and averaged perceptron variants.

## Files
See NeuralNetwork.ipynb and digits.mat for experiments.
