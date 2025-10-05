# CIFAR-10 Image Classification with CNN

A deep learning project that implements a Convolutional Neural Network (CNN) using TensorFlow/Keras to classify images from the CIFAR-10 dataset with high accuracy.

## Overview

This project builds and trains a CNN model using TensorFlow's Functional API to classify images into 10 different categories from the CIFAR-10 dataset. The model architecture includes multiple convolutional blocks with batch normalization and dropout for improved generalization.

## Dataset

**CIFAR-10** consists of 60,000 32x32 color images in 10 classes:
- Airplane
- Automobile
- Bird
- Cat
- Deer
- Dog
- Frog
- Horse
- Ship
- Truck

The dataset is split into:
- Training set: 50,000 images
- Test set: 10,000 images

## Model Architecture

The CNN model features:

1. **Three Convolutional Blocks**, each containing:
   - Two Conv2D layers (32, 64, and 128 filters respectively)
   - Batch Normalization after each convolutional layer
   - MaxPooling2D for spatial dimension reduction
   - Dropout (25%) for regularization

2. **Fully Connected Layers**:
   - Flatten layer
   - Dense layer with 512 units and ReLU activation
   - Batch Normalization
   - Dropout (50%)
   - Output layer with 10 units and softmax activation

## Requirements

```bash
tensorflow>=2.0.0
numpy
matplotlib
seaborn
scikit-learn
```

## Installation

```bash
pip install tensorflow numpy matplotlib seaborn scikit-learn
```

## Usage

Simply run the Python script:

```bash
python cifar10_classifier.py
```

The script will:
1. Download and preprocess the CIFAR-10 dataset
2. Build the CNN model
3. Train for 20 epochs with 20% validation split
4. Evaluate on the test set
5. Display performance metrics and visualizations

## Training Configuration

- **Optimizer**: Adam
- **Loss Function**: Sparse Categorical Crossentropy
- **Batch Size**: 64
- **Epochs**: 20
- **Validation Split**: 20% of training data

## Output

The script provides:

1. **Model Summary**: Architecture overview with parameter counts
2. **Training Progress**: Real-time accuracy and loss metrics
3. **Test Performance**: Final accuracy and loss on test set
4. **Classification Report**: Precision, recall, and F1-score for each class
5. **Visualizations**:
   - Training/Validation accuracy curves
   - Training/Validation loss curves
   - Confusion matrix heatmap

## Expected Performance

With the current architecture and hyperparameters, you can expect:
- Test accuracy: ~85-90% (may vary based on training run)
- Training time: 10-20 minutes on GPU, longer on CPU

## Model Features

- **Batch Normalization**: Stabilizes learning and allows higher learning rates
- **Dropout Regularization**: Prevents overfitting
- **Data Normalization**: Pixel values scaled to [0, 1] range
- **Functional API**: Flexible model building approach

## Future Improvements

Potential enhancements to boost performance:
- Data augmentation (rotation, flipping, zooming)
- Learning rate scheduling
- Deeper architectures or residual connections
- Transfer learning with pre-trained models
- Hyperparameter tuning

## License

This project is open source and available for educational purposes.

## Acknowledgments

- CIFAR-10 dataset by Alex Krizhevsky, Vinod Nair, and Geoffrey Hinton
- TensorFlow and Keras teams for the excellent deep learning framework
