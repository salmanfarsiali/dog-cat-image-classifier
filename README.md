# 🐶 Dog vs Cat Image Classifier

A deep learning project focused on classifying images of dogs and cats using Convolutional Neural Networks (CNNs) and Transfer Learning.

This project explores how different deep learning architectures perform on the same binary image classification task. Instead of relying on a single model, I experimented with three approaches: building a custom CNN from scratch, using MobileNetV2 for feature extraction, and fine-tuning a pretrained EfficientNetB0 model.

The goal was not only to achieve good classification accuracy but also to understand the differences between these approaches and evaluate their performance through practical experiments.

## 🎯 Project Objectives

- Build a custom CNN for dog and cat image classification.
- Prepare and preprocess image datasets using TensorFlow.
- Apply data augmentation to improve model generalization.
- Explore transfer learning using pretrained CNN architectures.
- Compare feature extraction and full fine-tuning.
- Evaluate models using multiple classification metrics.
- Perform error analysis to understand incorrect predictions.

## 🏗️ Project Architecture

The project follows a complete image classification workflow:

1. **Dataset Preparation:** Load dog and cat images, resize them to 224 × 224, split training data into 80% training and 20% validation, and normalize pixel values.
2. **Data Augmentation:** Apply random horizontal flipping, rotation, zoom, and contrast adjustments to introduce image variations.
3. **Custom CNN:** Build a CNN from scratch using convolutional layers, batch normalization, max pooling, dropout, and a sigmoid classification output.
4. **Feature Extraction:** Use pretrained MobileNetV2 with ImageNet weights, freeze its backbone, and train a newly added classification head.
5. **Full Fine-Tuning:** Use pretrained EfficientNetB0 and unfreeze its backbone to adapt the entire network to the target dataset.
6. **Model Evaluation:** Compare all three models using training and validation metrics, test accuracy, precision, recall, and F1 score.
7. **Error Analysis:** Generate classification reports, confusion matrices, and visualizations of incorrectly classified images.

## 🧠 Models Implemented

### 1. Custom CNN
Built from scratch with three convolutional blocks containing 32, 64, and 128 filters. Batch normalization and dropout are used to improve training stability and reduce overfitting.

### 2. MobileNetV2 – Feature Extraction
Used pretrained ImageNet weights as a fixed feature extractor. The backbone remains frozen while only the new classification head is trained.

### 3. EfficientNetB0 – Full Fine-Tuning
Used a pretrained EfficientNetB0 architecture and unfroze its backbone to allow the entire network to learn task-specific features.

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook / Google Colab

## 📊 Model Performance

The following results were obtained from evaluating the three models on the 5,000-image test dataset.

| Metric | Custom CNN | MobileNetV2 | EfficientNetB0 |
|---|---:|---:|---:|
| Test Accuracy | 82.66% | 72.34% | **98.58%** |
| Test Precision | 85.12% | 71.37% | **98.72%** |
| Test Recall | 79.16% | 74.60% | **98.44%** |
| Test F1 Score | 82.03% | 72.95% | **98.58%** |
| Test Loss | 0.3811 | 0.5407 | **0.0361** |

### Key Findings

- EfficientNetB0 achieved the best overall test performance.
- MobileNetV2 feature extraction was the most computationally efficient training approach because its pretrained backbone was frozen.
- The custom CNN provided a useful baseline for understanding how a CNN learns image features from scratch.
- Full fine-tuning demonstrated the benefits of adapting pretrained weights to a specific classification task.

## 🔍 Error Analysis

To better understand model behavior, I implemented a reusable error analysis function.

It includes:

- Classification reports.
- Confusion matrices.
- Actual versus predicted labels.
- Prediction confidence.
- Visualization of incorrectly classified images.

The fine-tuned EfficientNetB0 model produced only 71 incorrect predictions out of 5,000 test images.

This step helped make the evaluation more meaningful than looking at accuracy alone.

## ⚙️ Training Configuration

- Image Size: 224 × 224
- Batch Size: 32
- Training / Validation Split: 80% / 20%
- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Output Activation: Sigmoid
- Maximum Epochs: 20
- Early Stopping: Validation loss monitoring with patience of 3 epochs and best-weight restoration.

## 📁 Project Structure

```text
dog-cat-image-classifier/
│
├── results/
│   ├── confusion_matrix.png
│   ├── model_comparison.png
│   ├── training_accuracy.png
│   └── training_loss.png
│
├── .gitignore
├── README.md
├── dog_cat_image_classifier.ipynb
└── requirements.txt
```

### 📂 Directory Overview

- **results/** – Contains model evaluation plots, training accuracy, training loss, and confusion matrix visualizations.
- **.gitignore** – Specifies files and directories Git should ignore.
- **README.md** – Project overview, architecture, technologies, and documentation.
- **dog_cat_image_classifier.ipynb** – Main Jupyter Notebook containing data preprocessing, model training, evaluation, and comparison.
- **requirements.txt** – Lists the Python libraries required to run the project.

## 💡 What I Learned

Working on this project helped me understand that building an image classifier involves much more than simply creating a neural network.

I got practical experience with image preprocessing, augmentation pipelines, CNN architecture design, transfer learning, and full fine-tuning.

One of the most interesting parts was comparing MobileNetV2 and EfficientNetB0. Although feature extraction was computationally efficient, full fine-tuning achieved significantly better results in this experiment.

I also learned the importance of evaluating models using precision, recall, F1 score, and confusion matrices rather than relying entirely on accuracy.

Overall, this project strengthened my understanding of deep learning and gave me practical experience with end-to-end computer vision workflows.

---

**Project Focus:** Deep Learning | Computer Vision | CNN | Transfer Learning | Image Classification
