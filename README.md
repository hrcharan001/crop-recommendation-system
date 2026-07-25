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

## 🚀 Features

- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Machine Learning Model Training
- Random Forest Classification
- Model Accuracy Evaluation
- Model Serialization using Joblib
- Interactive Streamlit Web Application
- Real-time Crop Prediction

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

### Why Random Forest?

- High Accuracy
- Handles Non-linear Data
- Robust to Noise
- Prevents Overfitting
- Fast Prediction

---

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

## ▶️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Crop-Recommendation-System.git
```

Move into the project folder

```bash
cd Crop-Recommendation-System
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the Streamlit application

```bash
streamlit run app.py
```

The application will open automatically in your browser.

---

## 📷 Application Preview

<img src="images/app_screenshot.png" width="900">

---

## 🎯 Future Enhancements

- Weather API Integration
- Fertilizer Recommendation
- Soil Health Analysis
- Crop Yield Prediction
- Disease Detection
- Mobile Application Deployment

---

## 👨‍💻 Author

**Hari Charan K**

Data Science & Machine Learning Enthusiast

GitHub: https://github.com/yourusername

LinkedIn: https://linkedin.com/in/yourprofile

---

## 📄 License

This project is developed for educational and assessment purposes.
