# Pneumonia Detection from Chest X-Ray Images Using Deep Learning

## 📌 Project Overview

Pneumonia Detection from Chest X-Ray Images is a Deep Learning-based image classification project that aims to identify pneumonia from chest X-ray images.

The project uses Convolutional Neural Networks (CNNs) to analyze chest X-ray images and classify them into two categories: **NORMAL** and **PNEUMONIA**.

The objective is to explore how Deep Learning and computer vision techniques can support medical image analysis and assist in the identification of pneumonia-related patterns.

> **Disclaimer:** This project is developed for educational and research purposes only. It is not a medical diagnostic tool and should not be used as a substitute for professional medical evaluation.

## 🎯 Objectives

- Classify chest X-ray images into Normal and Pneumonia categories.
- Apply Deep Learning techniques to medical image classification.
- Learn feature extraction and classification using CNN architectures.
- Evaluate model performance using classification metrics.
- Explore AI applications in healthcare and medical image analysis.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| TensorFlow | Deep Learning framework |
| Keras | Model development |
| CNN | Image feature extraction and classification |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Scikit-learn | Model evaluation |
| Jupyter Notebook | Development environment |

## 📂 Dataset

The project uses a Chest X-ray dataset containing images of normal lungs and lungs affected by pneumonia.

The dataset is organized into three subsets:

```text
chest_xray/
│
├── train/
│   ├── NORMAL/
│   └── PNEUMONIA/
│
├── val/
│   ├── NORMAL/
│   └── PNEUMONIA/
│
└── test/
    ├── NORMAL/
    └── PNEUMONIA/
```

### Dataset Classes

- **NORMAL:** Chest X-ray images representing normal lungs.
- **PNEUMONIA:** Chest X-ray images associated with pneumonia.

## 🧠 Model Architecture

The project uses a Convolutional Neural Network (CNN) for image classification.

CNNs are effective for image analysis because they automatically learn spatial features such as edges, textures, and patterns from images.

### Workflow

1. Load chest X-ray images from the dataset.
2. Resize images to a consistent input dimension.
3. Normalize pixel values.
4. Extract relevant image features using convolutional layers.
5. Apply pooling layers to reduce spatial dimensions.
6. Use fully connected layers for classification.
7. Predict whether the image belongs to the Normal or Pneumonia class.

## ⚙️ Data Preprocessing

- Image resizing to a consistent dimension.
- Pixel normalization.
- Dataset organization into training, validation, and testing sets.
- Image loading and batching using TensorFlow.
- Class label encoding for binary classification.

## 📊 Model Evaluation

The model performance can be evaluated using the following metrics:

| Metric | Description |
|---|---|
| Accuracy | Overall percentage of correct predictions |
| Precision | Correct pneumonia predictions among all predicted pneumonia cases |
| Recall | Percentage of actual pneumonia cases correctly identified |
| F1-Score | Harmonic mean of precision and recall |
| Confusion Matrix | Visual representation of correct and incorrect classifications |

For medical image classification, recall and false-negative analysis are particularly important because incorrectly classifying a pneumonia case as normal can have serious implications.

## 🚀 Features

- Automated chest X-ray image classification.
- Binary classification of Normal and Pneumonia images.
- CNN-based feature extraction.
- Deep Learning-based image analysis.
- Model evaluation using multiple performance metrics.

## 💻 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/pneumonia-detection.git
```

### 2. Navigate to the Project Directory

```bash
cd pneumonia-detection
```

### 3. Install Dependencies

```bash
pip install tensorflow numpy matplotlib scikit-learn
```

### 4. Prepare the Dataset

Download the chest X-ray dataset and organize it into training, validation, and testing folders according to the structure described above.

### 5. Run the Project

Open the Jupyter Notebook in Jupyter Notebook or VS Code.

Execute the notebook cells to perform preprocessing, model training, and evaluation.

## 🔮 Future Enhancements

- Implement Transfer Learning using MobileNetV2, ResNet, or EfficientNet.
- Develop a web application for uploading and classifying X-ray images.
- Add Grad-CAM visualization to explain model predictions.
- Improve model generalization using data augmentation.
- Evaluate model performance across different datasets.
- Explore explainable AI techniques for medical image classification.

## 👩‍💻 Author

Harshitha

B.Tech – Computer Science and Engineering  
Specialization: Artificial Intelligence and Machine Learning

## 📚 References

- [TensorFlow Image Classification Tutorial](https://www.tensorflow.org/tutorials/images/classification)
- [TensorFlow Transfer Learning Guide](https://www.tensorflow.org/tutorials/images/transfer_learning)
- [Chest X-Ray Images (Pneumonia) Dataset – Kaggle](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)

---

**Disclaimer:** This project is intended for educational and research purposes only and is not validated for clinical use.
