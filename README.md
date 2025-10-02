# Facial Recognition System

A deep learning-based facial recognition project for automated face identification and classification. Developed using Python, TensorFlow, and Keras, this system demonstrates image preprocessing, augmentation, and convolutional neural network design, providing robust results for real-world face recognition on custom datasets.

## Project Overview

This project applies convolutional neural networks (CNNs) to classify facial images from two classes using a custom face dataset. The solution encompasses dataset handling, image augmentation, data generators, model training with regularization and callbacks, and model evaluation with analysis of accuracy metrics.

## Features

- **Custom Dataset Support:** Easily adaptable to any folder-based image dataset with multiple classes.
- **Data Augmentation:** ImageDataGenerator handles rotation, shifts, shear, zoom, and flips to improve generalization.
- **CNN Architecture:** Deep network with multiple Conv2D, MaxPooling, Dense, and Dropout layers for feature learning.
- **Training Optimization:** Uses ReduceLROnPlateau and EarlyStopping callbacks to avoid overfitting.
- **Performance Evaluation:** Includes scripts to visualize training/validation accuracy and loss across epochs.
- **High Accuracy:** Achieves test accuracy over 82% on validation images.

## File Structure

| File                           | Description                                    |
|--------------------------------|------------------------------------------------|
| Facial-Recognition-System.ipynb | Jupyter notebook with code, outputs, and explanations |

## Getting Started

### Prerequisites

- Python 3.x
- TensorFlow and Keras
- numpy, matplotlib
- Folder-based dataset (organized by class folders)

Install dependencies using pip:

pip install tensorflow numpy matplotlib


### Dataset Preparation

- Organize your images as:
  - `Dataset/TrainingDataset/Class1`
  - `Dataset/TrainingDataset/Class2`
  - `Dataset/TestingDataset/Class1`
  - `Dataset/TestingDataset/Class2`
- Update paths in the notebook for your training, augmented, and testing directories.

### Running the Notebook

1. Open `Facial-Recognition-System.ipynb` in JupyterLab, VS Code, or Google Colab.
2. Run all cells sequentially:
    - Import libraries
    - Mount data
    - Augment images (if needed)
    - Prepare generators
    - Define and train the CNN
    - Evaluate the model
    - Visualize statistics

## Model Details

- **Architecture:**
  - 3× Conv2D + MaxPooling2D layers
  - Flatten + Dense(128) + Dropout(0.5)
  - Output: Dense(1, activation="sigmoid") for binary classification

- **Training:**
  - Adam optimizer, learning rate 0.0001
  - Loss: binary_crossentropy
  - Augmented data input with rescaling, rotation, shift, zoom, flip

- **Callbacks:**
  - ReduceLROnPlateau (monitor loss, reduce LR on plateau)
  - EarlyStopping (monitor val_loss, stop early to prevent overfitting)

## Example Results

- Dataset: Classes "Vivek" and "Ankit"
- Training accuracy: Up to 89%
- Validation accuracy: Up to 84%
- Test accuracy (final): 82.5%

Accuracy and loss graphs are generated at the end of the notebook for model performance analysis.

## Visualization

- Training/Validation accuracy plots
- Training/Validation loss plots
- Model evaluation metrics printed in output cells

## Usage

- Adapt for more classes by changing `class_mode` to "categorical".
- Deploy trained model for real-time face classification in apps (optional).
- Extend for multi-class recognition, face detection, or custom feature extraction.

## License

Specify license (MIT, GPL, etc.).

---

*Developed as part of Machine Learning CS503 Assignment. M.Tech Artificial Intelligence, IIT Ropar.*
