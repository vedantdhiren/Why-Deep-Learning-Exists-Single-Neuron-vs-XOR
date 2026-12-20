# Why Deep Learning Exists: Single Neuron vs. XOR
Built in December 2026 by Vedant Dhirenkumar Patel

A pure-Python machine learning experiment built from scratch using straight-line math.

![Decision Boundaries](xor_decision_boundary.png)

## The Question
Can a single artificial neuron (a Perceptron) learn every basic logic rule?

## The Math Behind One Neuron
A single neuron draws one straight line on a 2D graph:
`z = w1 * x1 + w2 * x2 + b`

If `z > 0`, it predicts `1` (Yes). Otherwise, it predicts `0` (No).
Every time it guesses wrong, it nudges its slope (`w1`, `w2`) and intercept (`b`) toward the right answer:

```python
error = actual - predicted
w1 = w1 + learning_rate * error * x1
w2 = w2 + learning_rate * error * x2
b  = b  + learning_rate * error
```

## What Happened
* **AND & OR (100%):** One straight line easily separates the `0`s and `1`s.
* **XOR (50%):** Because the `1`s sit on opposite corners, no single straight line can separate them—the neuron gets stuck guessing.
* **XOR with 2 Layers (100%):** Adding a second layer lets the network combine two straight lines into a bent boundary, solving XOR completely.

## Files
* `why-deep-learning-exists-single-neuron-vs-xor.ipynb` — Full Python code and plots.
