# ❤️ Heart Disease Prediction Using Machine Learning

A Machine Learning-based web application built using **Python, Streamlit, Scikit-learn, Pandas, and Joblib** to predict the risk of heart disease based on user-provided health parameters.

The application uses a trained **K-Nearest Neighbors (KNN)** model to classify the input data and display the prediction through an interactive Streamlit interface.

## 🚀 Features

- Interactive web interface using Streamlit.
- Predicts heart disease risk using a trained KNN model.
- Accepts multiple health-related inputs.
- Handles categorical variables using one-hot encoded columns.
- Uses a pre-trained scaler for feature scaling.
- Loads saved ML models using Joblib.
- Displays prediction results instantly.

## 🛠️ Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation
- **Scikit-learn** – Machine Learning
- **Streamlit** – Web application interface
- **Joblib** – Model serialization and loading

## 📋 Input Features

The application takes the following inputs:

| Feature | Description |
|---|---|
| Age | Patient's age |
| Sex | Male or Female |
| Chest Pain Type | ATA, NAP, TA, ASY |
| Resting BP | Resting blood pressure |
| Cholesterol | Cholesterol level |
| Fasting BS | Fasting blood sugar |
| Resting ECG | ECG results |
| Max HR | Maximum heart rate |
| Exercise Angina | Exercise-induced angina |
| Oldpeak | ST depression |
| ST Slope | Up, Flat, Down |

## 📂 Project Structure

```text
Heart-Disease-Prediction/
│
├── app.py
├── knn_heart.pkl
├── scaler.pkl
├── columns.pkl
├── requirements.txt
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_LINK
```

### 2. Navigate to the project folder

```bash
cd Heart-Disease-Prediction
```

### 3. Create a virtual environment (Optional)

```bash
python3 -m venv venv
```

Activate it:

**Mac/Linux:**
```bash
source venv/bin/activate
```

**Windows:**
```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
streamlit run app.py
```

The application will open in your browser at:

```text
http://localhost:8501
```

## 🧠 Machine Learning Workflow

1. Data Collection
2. Data Cleaning and Preprocessing
3. Feature Encoding
4. Feature Scaling
5. K-Nearest Neighbors (KNN) Model Training
6. Model Saving using Joblib
7. Model Loading and Prediction
8. Result Visualization using Streamlit

## 💾 Model Files

- `knn_heart.pkl` – Trained KNN classification model.
- `scaler.pkl` – Saved feature scaler.
- `columns.pkl` – Expected feature columns for prediction.

## ⚠️ Disclaimer

This project is developed for **educational and learning purposes only**. Its predictions are not medically validated and must not be used for actual diagnosis or treatment decisions. Always consult a qualified healthcare professional for medical advice.

## 👨‍💻 Author

**Dr. Nitin**

Machine Learning | Python | Data Science | Streamlit

---

⭐ If you find this project interesting, consider giving the repository a star!
