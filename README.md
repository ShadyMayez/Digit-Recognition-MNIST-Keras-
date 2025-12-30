# Digit Recognition with Keras (MNIST Dataset)

## Project Overview and Purpose
This project implements a neural network to recognize handwritten digits (0-9) using the classic MNIST dataset. It serves as an essential introduction to image classification, covering the end-to-end pipeline from data loading and pixel normalization to model evaluation using accuracy and loss metrics.

## Key Technologies and Libraries
- **Deep Learning Framework**: `Keras` / `TensorFlow`
- **Data Manipulation**: `NumPy`, `Pandas`
- **Visualization**: `Matplotlib`

## Methodology and Workflow
### 1. Data Acquisition & Exploration
- [cite_start]**Dataset**: MNIST dataset consisting of 60,000 training images and 10,000 test images of 28x28 grayscale digits[cite: 1, 33].
- [cite_start]**Visualization**: Sample images were displayed using `Matplotlib` to verify data integrity before training[cite: 36, 38].

### 2. Data Preprocessing
- [cite_start]**Reshaping**: Flattened the 28x28 pixel matrices into 784-element 1D vectors for input into the neural network[cite: 54, 59].
- [cite_start]**Normalization**: Scaled pixel values from the original range [0, 255] to [0.0, 1.0] to improve training speed and stability[cite: 35, 67].

### 3. Model Architecture & Training
- [cite_start]**Framework**: Built using the `Keras` Sequential API[cite: 24].
- **Training Configuration**: 
  - [cite_start]**Batch Size**: 32[cite: 11].
  - [cite_start]**Epochs**: 10[cite: 11].
  - [cite_start]**Optimization**: The model uses automated gradient descent to minimize loss over 1,313 steps per epoch[cite: 11].


## Results and Insights
- [cite_start]**High Accuracy**: The model achieved a training accuracy of approximately **99.3%** and a validation accuracy of **96.8%**[cite: 11].
- [cite_start]**Performance Monitoring**: Training history (accuracy and loss) was tracked and visualized using a `Pandas` DataFrame to identify the optimal stopping point and prevent overfitting[cite: 11].

## How to Run
1. Install the necessary dependencies:
   ```bash
   pip install -r requirements.txt
