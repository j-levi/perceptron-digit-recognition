# Perceptron — Digit Recognition

## Overview
This project uses the classic perceptron as a baseline for handwritten digit recognition and contrasts it with simple neural network extensions. Everything is kept light on math so you can focus on intuition and practical behavior.

## What the perceptron does
- Treats each image as a feature vector and learns a linear boundary between classes.
- Updates weights online whenever it makes a mistake, nudging the boundary toward the correct label.
- Works best when classes are roughly linearly separable; struggles when features overlap heavily.

## Multiclass setup
- One-vs-all or a small weight matrix can cover all digits at once.
- On a wrong prediction, boost the correct class weights and dampen the predicted class weights.

## Practical tips for digits
- Normalize or whiten pixels; optional PCA helps when dimensions are high.
- Keep a “pocket” model of the best-performing weights if the data are not perfectly separable.
- Compare against logistic regression or a tiny multilayer perceptron to see where linear methods fall short.

## Files
- `NeuralNetwork.ipynb`: experiments with perceptron training loops, misclassification analysis, and simple neural nets.
- `digits.mat`: dataset used in the notebook.
