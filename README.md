# Deep Learning Assignment

This repository contains two deep learning implementations: a Multilayer Perceptron (MLP) from scratch and a Convolutional Neural Network (CNN) using TensorFlow.

## Project Overview

This assignment demonstrates implementation of neural network architectures for image classification tasks using the MNIST and Fashion-MNIST datasets.

## Files

### 1. `mlp_scratch.py`
**Multilayer Perceptron Implementation from Scratch**

A complete implementation of a feedforward neural network built using only NumPy, without any deep learning frameworks.

**Architecture:**
- Input Layer: 784 neurons (28×28 flattened MNIST images)
- Hidden Layer 1: 128 neurons with ReLU activation
- Hidden Layer 2: 64 neurons with ReLU activation
- Output Layer: 10 neurons with Softmax activation

**Key Features:**
- Data preprocessing and normalization
- He initialization for weight initialization
- Forward propagation with ReLU and Softmax activations
- Backpropagation with chain rule implementation
- Mini-batch Stochastic Gradient Descent (SGD) optimization
- Cross-entropy loss function
- Categorical classification on MNIST dataset
- Training/validation metrics and visualization

**Dependencies:**
- NumPy
- Matplotlib
- TensorFlow/Keras (for data loading only)
- Scikit-learn (for metrics and train-test split)
- Seaborn (for visualization)

**Usage:**
```bash
python mlp_scratch.py
```

The script trains the MLP on MNIST data for 20 epochs and displays:
- Training and validation loss curves
- Validation accuracy progression
- Classification report
- Confusion matrix

### 2. `cnn_implementation.py`
**Convolutional Neural Network using TensorFlow/Keras**

A modern CNN implementation using TensorFlow/Keras for image classification on the Fashion-MNIST dataset.

**Architecture:**
- Input: 28×28 grayscale images with data augmentation
- Convolutional Block 1: 32 filters (3×3) with MaxPooling
- Convolutional Block 2: 64 filters (3×3) with MaxPooling
- Convolutional Block 3: 128 filters (3×3) with MaxPooling
- Dense Layer 1: 256 neurons with ReLU + L2 regularization + Dropout (0.5)
- Dense Layer 2: 128 neurons with ReLU + L2 regularization + Dropout (0.3)
- Output Layer: 10 neurons with Softmax activation

**Key Features:**
- Data augmentation (random flip, rotation, zoom)
- L2 regularization for preventing overfitting
- Dropout for regularization
- Early stopping based on validation loss
- Learning rate reduction on plateau
- Adam optimizer
- Categorical cross-entropy loss

**Dependencies:**
- TensorFlow >= 2.0
- NumPy
- Matplotlib

**Usage:**
```bash
python cnn_implementation.py
```

The script trains the CNN on Fashion-MNIST data with:
- Automatic early stopping
- Learning rate scheduling
- Training and validation metrics visualization
- Model performance evaluation

## Requirements

Install all dependencies using:

```bash
pip install tensorflow numpy matplotlib scikit-learn seaborn
```

Or use the requirements.txt file:

```bash
pip install -r requirements.txt
```

## Key Differences

| Aspect | MLP (From Scratch) | CNN (TensorFlow) |
|--------|-------------------|-----------------|
| Framework | NumPy only | TensorFlow/Keras |
| Dataset | MNIST | Fashion-MNIST |
| Architecture | 2 hidden layers | 3 conv blocks + 2 dense |
| Regularization | None | L2 + Dropout |
| Data Augmentation | No | Yes |
| Optimization | SGD | Adam |
| Training Strategy | Basic | Advanced (early stopping, LR decay) |

## Results

### MLP from Scratch
- Trains on MNIST dataset for 20 epochs
- Achieves reasonable accuracy with simple architecture
- Demonstrates core neural network concepts

### CNN with TensorFlow
- Trains on Fashion-MNIST dataset with modern techniques
- Utilizes data augmentation and regularization
- Implements early stopping and learning rate scheduling
- More robust to overfitting

## Author

Developed as part of a Deep Learning assignment to understand both fundamental and applied neural network concepts.

## License

This project is provided for educational purposes.
