# 🐱🐶 Cat vs Dog Image Classification using CNN

A Deep Learning project that classifies images as **Cat** or **Dog** using a Convolutional Neural Network (CNN) built with TensorFlow/Keras. The project also includes model evaluation, feature map visualization, and a Flask API for prediction.

---

## 📌 Project Overview

This project uses a Convolutional Neural Network (CNN) to classify images into two categories:

- 🐱 Cat
- 🐶 Dog

The model is trained using image datasets and can predict whether an input image belongs to a cat or a dog. A Flask API is provided to serve the trained model.

---

## 🚀 Features

- Binary image classification
- CNN model built using TensorFlow/Keras
- Image preprocessing
- Model training and validation
- Performance evaluation
- Confusion Matrix visualization
- Feature Map visualization
- Flask REST API for prediction
- Easy deployment

---

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Seaborn
- OpenCV
- Flask

---

## 📂 Project Structure

```
Cat-vs-Dog-CNN/
│
├── dataset/
│   ├── train/
│   │   ├── cat/
│   │   └── dog/
│   ├── validation/
│   └── test/
│
├── model/
│   └── cat_vs_dog_model.h5
│
├── app_flask.py
├── train_model.py
├── predict.py
├── requirements.txt
├── README.md
│
├── results/
│   ├── confusion_matrix.png
│   ├── conv2d_1_feature_maps.png
│   ├── conv2d_2_feature_maps.png
│   └── conv2d_3_feature_maps.png
```

---

## 📦 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Cat-vs-Dog-CNN.git
```

Move into the project folder

```bash
cd Cat-vs-Dog-CNN
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Train the Model

```bash
python train_model.py
```

After training, the model will be saved as

```
cat_vs_dog_model.h5
```

---

## ▶️ Run Flask API

```bash
python app_flask.py
```

Server will start at

```
http://127.0.0.1:5000/
```

---

## API Endpoint

### POST

```
/predict
```

### Request

Upload an image file.

### Response

```json
{
  "prediction": "Dog",
  "probability": 0.94
}
```

---

# Model Architecture

The CNN model consists of:

- Input Layer
- Convolution Layer
- ReLU Activation
- Max Pooling
- Multiple CNN Blocks
- Flatten Layer
- Dense Layer
- Output Layer (Sigmoid)

---

# Performance Evaluation

## Confusion Matrix

| Actual | Predicted Cat | Predicted Dog |
|---------|--------------:|--------------:|
| Cat | 901 | 110 |
| Dog | 243 | 769 |

### Interpretation

- Correctly classified Cats = **901**
- Cats predicted as Dogs = **110**
- Dogs predicted as Cats = **243**
- Correctly classified Dogs = **769**

The model performs well in identifying both classes with good classification accuracy.

---

# Feature Map Visualization

The feature maps show what the CNN learns at different convolutional layers.

### Conv2D Layer 1

- Detects edges
- Detects textures
- Detects simple shapes

### Conv2D Layer 2

- Detects ears
- Detects face
- Detects body structure

### Conv2D Layer 3

- Learns high-level features
- Distinguishes cat from dog
- Focuses on important object regions

---

# Sample Results

Prediction Example

```
Input Image

↓

CNN Model

↓

Prediction

Dog

Confidence

94%
```

---

# Future Improvements

- Increase dataset size
- Apply Data Augmentation
- Transfer Learning (ResNet50, VGG16, EfficientNet)
- Hyperparameter tuning
- Deploy using Streamlit
- Docker deployment
- Cloud deployment (AWS, Azure, GCP)

---

# Requirements

```
tensorflow
keras
numpy
matplotlib
seaborn
opencv-python
flask
pillow
```

Install using

```bash
pip install tensorflow keras numpy matplotlib seaborn opencv-python flask pillow
```

---

# Results Summary

| Metric | Value |
|---------|--------|
| Model | CNN |
| Classes | Cat, Dog |
| Input Size | 128 × 128 |
| Output | Binary Classification |
| Framework | TensorFlow/Keras |
| API | Flask |

---

# Author

**Savitri Naik**

---

# License

This project is developed for educational and learning purposes.
