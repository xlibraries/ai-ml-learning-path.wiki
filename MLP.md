# Multilayer Perceptron (MLP)

## Overview

A **Multilayer Perceptron (MLP)** is a fully connected feed-forward neural network.
It is the most fundamental neural architecture and serves as a universal function
approximator when equipped with non-linear activation functions.

In this project, the MLP is used for **binary classification on low-dimensional inputs**.

---

## Architecture Summary

**Input:**  
- Shape: `(B, 2)`  

**Output:**  
- Shape: `(B, 1)`  
- Probability ∈ (0, 1)

**Layer Stack:**

```
Input (2)
  ↓
Linear (2 → 32)
  ↓
ReLU
  ↓
Linear (32 → 32)
  ↓
ReLU
  ↓
Linear (32 → 1)
  ↓
Sigmoid
```

---

## Mathematical Formulation

\[
\hat{y} = \sigma (
W_3 \cdot \sigma (
W_2 \cdot \sigma (
W_1 \cdot x + b_1
) + b_2
) + b_3
)
\]

---

## Strengths

- Simple and general
- Strong baseline model
- Easy to debug

---

## Limitations

- No spatial inductive bias
- Parameters scale poorly with dimension

---

## Reference Implementation

See `model.py`.
