# 🛍️ Flipkart Product Image Classifier

![Deep Learning](https://img.shields.io/badge/Deep%20Learning-CNN-2874F0?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.x-FFE500?style=for-the-badge&logo=python&logoColor=172337)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)

**A Convolutional Neural Network (CNN) based image classification project for categorising e-commerce products into 9 categories.**

---

## 📌 About the Project

This project focuses on building a deep learning model that automatically classifies e-commerce product images into their respective categories.

Using a CNN built with TensorFlow and Keras, the model learns visual features such as edges, textures, shapes and patterns to distinguish between different product categories.

The project applies concepts learned in Machine Learning and Deep Learning, from image preprocessing to model training and evaluation.

## 🎯 Project Objectives

- Build an image classification model using CNN.
- Understand and implement convolution and max pooling.
- Preprocess and normalise product images.
- Train and evaluate a multi-class classification model.
- Analyse model performance and classification errors.
- Make predictions on individual product images.

## 🗂️ Dataset

**Dataset:** [E-commerce Product Images 18K – Kaggle](https://www.kaggle.com/datasets/fatihkgg/ecommerce-product-images-18k)

The dataset contains 18,175 product images organised into three splits:

| Dataset Split | Number of Images |
|:---|---:|
| Training | 13,992 |
| Validation | 3,632 |
| Check | 551 |
| **Total** | **18,175** |

### Product Categories

1. Baby Products
2. Beauty & Health
3. Clothing, Accessories & Jewellery
4. Electronics
5. Grocery
6. Hobby, Arts & Stationery
7. Home & Kitchen Tools
8. Pet Supplies
9. Sports & Outdoor

## ⚙️ Tech Stack

| Technology | Purpose |
|:---|:---|
| Python | Programming language |
| TensorFlow & Keras | CNN development and training |
| NumPy | Numerical operations |
| Pandas | Dataset analysis |
| Matplotlib & Seaborn | Visualisation |
| Pillow (PIL) | Image handling |
| Scikit-learn | Classification metrics |
| Google Colab | Development and training |

## 🧠 Model Architecture

A Sequential CNN architecture was implemented:

```text
Input Image (128 × 128 × 3)
          |
     Conv2D (32)
          |
    MaxPooling2D
          |
     Conv2D (64)
          |
    MaxPooling2D
          |
     Conv2D (128)
          |
    MaxPooling2D
          |
       Flatten
          |
    Dense (128, ReLU)
          |
     Dropout (0.3)
          |
    Dense (9, Softmax)
          |
    Predicted Category
```

**Compilation:**

- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Evaluation Metric: Accuracy

## 🔍 Project Workflow

1. Dataset loading and directory inspection.
2. Image count analysis across dataset splits.
3. Image resizing to 128 × 128 pixels.
4. Pixel normalisation using Rescaling (1./255).
5. CNN architecture development.
6. Model training and validation.
7. Training and validation loss analysis.
8. Predictions and classification report.
9. Confusion matrix visualisation.
10. Misclassified image inspection.
11. Individual product image prediction.
12. Independent evaluation using the check dataset.

## 📊 Model Evaluation

Model performance is explored using:

- Training and validation loss curves.
- Validation accuracy and loss.
- Classification report (Precision, Recall and F1-score).
- Confusion matrix.
- Misclassified image visualisation.
- Check dataset evaluation.
- Single-image prediction with confidence score.

*Actual evaluation metrics can be added after final evaluation.*

## 📚 Key Learning Outcomes

Through this project, I gained practical experience in:

- Understanding how CNNs extract visual features.
- Implementing convolution and max pooling.
- Working with image datasets and preprocessing pipelines.
- Building and training neural networks using TensorFlow/Keras.
- Understanding loss functions, optimizers and validation.
- Evaluating multi-class classification models.
- Analysing misclassifications and model behaviour.
- Making predictions on unseen product images.

## 🚀 How to Run

1. Clone or download this repository.
2. Download the dataset from the Kaggle link provided above.
3. Open the project notebook in Google Colab.
4. Upload the dataset ZIP to the Colab runtime.
5. Update the dataset ZIP path in the notebook.
6. Run the notebook cells in order.

> **Note:** The dataset is not included in this repository. Users must download it independently from its original source.

## 📁 Repository Structure

```text
Machine-Learning-Portfolio/
│
├── README.md
│
└── Flipkart-Product-Image-Classifier.ipynb
```

## 👩‍💻 Author

Developed as a hands-on Deep Learning project to apply and strengthen practical knowledge of CNNs, image preprocessing and model evaluation.

---

**Built with Python, TensorFlow & curiosity 💛💙**
