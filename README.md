# Fashion MNIST Classification using CNN (PyTorch)

## Overview
Image classification model built using Convolutional Neural Network (CNN) 
in PyTorch on the Fashion MNIST dataset. The model classifies clothing items 
into 10 categories achieving **92.42% accuracy** on the test set.

## Dataset
- **Fashion MNIST** — 70,000 grayscale images (28x28)
- 60,000 training images, 10,000 test images
- 10 classes: T-shirt, Trouser, Pullover, Dress, Coat, Sandal, Shirt, 
  Sneaker, Bag, Ankle boot

## Model Architecture
- 2x Convolutional Layers (feature extraction)
- MaxPooling Layers (dimensionality reduction)
- Fully Connected Layers (classification)
- Dropout (prevent overfitting)
- ReLU Activation

## Tech Stack
- Python
- PyTorch
- Torchvision

## Results
| Metric | Value |
|--------|-------|
| Test Accuracy | 92.42% |
| Epochs | 20 |
| Optimizer | Adam |
| Loss Function | CrossEntropyLoss |

## How to Run
```bash
pip install torch torchvision
python fashion_mnist.py
```

## Future Improvements
- Add data augmentation for higher accuracy
- Experiment with deeper architectures like ResNet
- Try learning rate scheduling
