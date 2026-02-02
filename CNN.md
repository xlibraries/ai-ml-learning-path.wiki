# Convolutional Neural Network (CNN)

## Overview

A **Convolutional Neural Network (CNN)** exploits local structure and spatial
relationships in data.

Here, convolution is applied to a reshaped 2D vector to explicitly model
feature interactions.

---

## Architecture Summary

**Input:** `(B, 2)`  
**Reshaped:** `(B, 1, 1, 2)`  
**Output:** `(B, 1)`

```
Input (2)
  ↓ reshape
Fake Image (1×1×2)
  ↓
Conv2D (1 → 8, kernel 1×2)
  ↓
ReLU
  ↓
Flatten
  ↓
Linear (8 → 1)
  ↓
Sigmoid
```

---

## Key Insight

Each convolution filter learns:

\[
y_k = w_{k1} x_1 + w_{k2} x_2 + b_k
\]

Multiple filters capture different interaction patterns.

---

## Strengths

- Encodes feature relationships
- Strong inductive bias
- Parameter efficient

---

## Limitations

- Less flexible than MLP
- Requires reshaping tricks for non-spatial data

---

## Reference Implementation

See `cnn_model.py`.
