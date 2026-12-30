# 🔐 Password Strength Predictor

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?logo=angular&logoColor=white)

A web application that predicts password strength using a trained Machine Learning classification model. It combines a **FastAPI** backend with an interactive **Angular** frontend.

## 📑 Table of Contents

- [Application Preview](#-application-preview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Machine Learning Workflow](#-machine-learning-workflow)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Model Evaluation](#-model-evaluation)
- [Author](#-author)

## 🖼 Application Preview

### Home Page

<img width="758" height="523" alt="Home page of the application" src="https://github.com/user-attachments/assets/f02c9655-616e-412d-8d0c-738318810f42" />

### Password Strength Prediction

<img width="777" height="481" alt="Password strength prediction result" src="https://github.com/user-attachments/assets/10118344-0d8e-4b71-849b-00adb7237545" />

### API Documentation

<img width="813" height="149" alt="FastAPI interactive documentation" src="https://github.com/user-attachments/assets/cc856ece-c699-4f1a-85dd-6400813274cf" />

## ✨ Features

- Password strength prediction with a trained Machine Learning model
- Data preprocessing and model training
- REST API built with FastAPI
- Interactive web interface built with Angular
- Frontend and backend communication over HTTP

> **Note:** This is a demonstration project. Avoid entering your real passwords.

## 🛠 Tech Stack

| Layer | Technologies |
|---|---|
| Backend | Python, FastAPI, Pydantic |
| Machine Learning | Scikit-learn, Pandas, Joblib |
| Frontend | Angular, TypeScript, HTML, CSS |

## 🧠 Machine Learning Workflow

The notebook [`password_strength_prediction.ipynb`](notebooks/password_strength_prediction.ipynb) and its dataset [`data.csv`](notebooks/data.csv) are in the `notebooks/` folder.

1. Data collection and exploration
2. Data preprocessing
3. Feature preparation
4. Train/test split
5. Model training with Scikit-learn (supervised classification)
6. Model evaluation
7. Model serialization with Joblib
8. Integration into the FastAPI backend

## 📁 Project Structure

```text
password-strength-predictor/
├── .github/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── schemas/
│   │   ├── services/
│   │   └── main.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   ├── angular.json
│   └── package.json
├── notebooks/
│   ├── data.csv
│   └── password_strength_prediction.ipynb
├── .gitignore
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Git
- Python 3 and pip
- Node.js and npm

### 1. Clone the repository

```bash
git clone https://github.com/nassihi/password-strength-predictor.git
cd password-strength-predictor
```

### 2. Run the backend

```bash
cd backend
python -m venv .venv
```

Activate the virtual environment:

```bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

Install the dependencies and start the server:

```bash
pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```

API documentation: http://127.0.0.1:8000/docs

### 3. Run the frontend

In a second terminal, from the project root:

```bash
cd frontend
npm install
npx ng serve
```

Application: http://localhost:4200

## 📊 Model Evaluation

The model was evaluated in the [notebook](notebooks/password_strength_prediction.ipynb) using:

- **Accuracy:** the proportion of passwords whose strength is correctly predicted.
- **Confusion Matrix:** correct and incorrect predictions for each strength class.
- **Actual vs. Predicted (bar chart):** a comparison between the real and predicted classes.

<!-- Add your accuracy score and chart images, then uncomment
**Accuracy:** XX %

### Confusion Matrix
![Confusion matrix](PASTE_IMAGE_URL)

### Actual vs. Predicted
![Actual vs. predicted bar chart](PASTE_IMAGE_URL)
-->

## 👩‍💻 Author

**Zineb NASSIHI**
Software Development | Machine Learning | Data Science

GitHub: [@nassihi](https://github.com/nassihi)
