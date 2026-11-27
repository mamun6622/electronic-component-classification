# 🔌 Electronic Component Image Classification

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer_Vision-green?logo=opencv)
![Deep Learning](https://img.shields.io/badge/Deep-Learning-orange)
![Status](https://img.shields.io/badge/Project-Completed-success)

## 📌 About The Project

This project is a multiclass image classification system for electronic components, developed using Python and a Convolutional Neural Network (CNN).

In electronics factories and repair shops, mixed components must be sorted by hand. This model recognizes a component from a photo so sorting can be automated.

The model classifies images into four categories:

- Resistor
- Capacitor
- Transistor
- IC Chip

## 🚀 Features

- Multiclass classification (4 classes) with a softmax output layer
- Data augmentation using ImageDataGenerator
- Image preprocessing using OpenCV
- Image resizing (128 × 128 pixels)
- Image normalization
- Dataset splitting into training, validation, and testing sets

## 🛠️ Technologies Used

- Python
- OpenCV
- NumPy
- Scikit-learn
- TensorFlow / Keras
- Matplotlib

## 📂 Project Structure

```text
dlProject/
│
├── origin/                              # Original images
│   ├── 0/                               # Resistor
│   ├── 1/                               # Capacitor
│   ├── 2/                               # Transistor
│   └── 3/                               # IC Chip
│
├── aug/                                 # Augmented images (generated)
├── predict/                             # Images for prediction
│
├── Image Generator New(Multi).ipynb     # Data augmentation
├── New Fit(Multi).ipynb                 # Model training
├── Predict new(Multi).ipynb             # Prediction
└── README.md
```

## 📊 Dataset Information

The dataset contains four classes:

| Class | Label |
|:---|:---:|
| Resistor | 0 |
| Capacitor | 1 |
| Transistor | 2 |
| IC Chip | 3 |

### Image Preprocessing

1. Load images using OpenCV.
2. Resize images to 128 × 128 pixels.
3. Convert images into NumPy arrays.
4. Normalize pixel values between 0 and 1.
5. Split the dataset into training, validation, and testing sets.

## 🧠 Model

| Layer | Details |
|:---|:---|
| Conv2D | 32 filters, 3×3, ReLU |
| MaxPooling2D | 2×2 |
| Conv2D | 64 filters, 3×3, ReLU |
| MaxPooling2D | 2×2 |
| Dropout | 0.25 |
| Flatten | |
| Dense | 128, ReLU |
| Dropout | 0.5 |
| Dense | 4, Softmax |

- Loss: `sparse_categorical_crossentropy`
- Optimizer: `adam`

## ▶️ Run the Project

1. Put the original images in `origin/0` to `origin/3`.
2. Run `Image Generator New(Multi).ipynb` to create augmented images in `aug/`.
3. Run `New Fit(Multi).ipynb` to train and save `model_trained_data_multi.h5`.
4. Put test images in `predict/` and run `Predict new(Multi).ipynb`.

## 📈 Model Evaluation

The model can be evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
