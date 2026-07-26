# 🌾 Crop Recommendation System

A Machine Learning-based Crop Recommendation System that predicts the most suitable crop to cultivate based on soil nutrients and environmental conditions. The project is built using Python, Scikit-learn, and Streamlit to provide an interactive user interface for real-time crop prediction.

---

## 📌 Project Overview

Choosing the right crop based on soil composition and climatic conditions is essential for maximizing agricultural productivity. This project uses a trained Random Forest Classification model to recommend the most appropriate crop using the following input parameters:

- Nitrogen (N)
- Phosphorus (P)
- Potassium (K)
- Temperature (°C)
- Humidity (%)
- Soil pH
- Rainfall (mm)

The trained model predicts the most suitable crop with an accuracy of **99.70%**.

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Streamlit
- Joblib

---

## 📂 Project Structure

```
Crop_Recommendation_System/
│
├── app.py
├── crop_recommendation_model.pkl
├── label_encoder.pkl
├── merged_crop_dataset.csv
├── requirements.txt
├── README.md
└── Crop_Recommendation.ipynb
```

---

## 📊 Dataset

The dataset contains soil nutrient values and environmental conditions.

### Input Features

| Feature | Description |
|----------|-------------|
| N | Nitrogen Content |
| P | Phosphorus Content |
| K | Potassium Content |
| Temperature | Temperature (°C) |
| Humidity | Relative Humidity (%) |
| pH | Soil pH Value |
| Rainfall | Rainfall (mm) |

### Target

- Recommended Crop

---

## 🤖 Machine Learning Model

**Algorithm Used**

- Random Forest Classifier

## 📈 Model Performance

| Metric | Value |
|---------|-------|
| Accuracy | **99.70%** |

The model was evaluated using:

- Accuracy Score
- Classification Report
- Confusion Matrix

---

## 💻 User Interface

The application provides an interactive Streamlit interface where users can enter:

- Nitrogen
- Phosphorus
- Potassium
- Temperature
- Humidity
- Soil pH
- Rainfall

After clicking the **Recommend Crop** button, the system predicts the most suitable crop.

---

