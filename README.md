# Mental Health Score Predictor

A machine learning-based web application that predicts a user's mental health score based on lifestyle, academic habits, social media usage, sleep, physical activity, and stress levels.

## Overview

The Mental Health Score Predictor uses a trained machine learning model to estimate a mental health score from user-provided information.

The project combines a **FastAPI backend** with a web-based frontend to collect user inputs and display predictions.

> **Disclaimer:** This application is intended for educational and informational purposes only. It is not a medical diagnostic tool and should not replace professional mental health advice or assessment.

## Features

- Predicts a mental health score using a trained machine learning model.
- Collects personal, academic, and lifestyle information.
- Uses FastAPI to provide a prediction API.
- Accepts JSON input through a REST API.
- Includes a web frontend for user interaction.
- Supports deployment using Render.

## Input Features

The model uses the following information:

| Feature | Description |
|---|---|
| Age | User's age |
| Gender | Male or Female |
| Country | User's country |
| Academic Level | Undergraduate, Graduate, or High School |
| Most Used Platform | Social media platform used most frequently |
| Purpose of Use | Networking, Education, Entertainment, or News |
| Average Daily Usage Hours | Daily social media usage |
| Daily Unlocks | Number of times the device is unlocked daily |
| Study Hours | Daily study time |
| Physical Activity Hours | Daily physical activity |
| Sleep Hours Per Night | Average nightly sleep |
| Stress Level | Low, Medium, High, or Very High |

## Technologies Used

- Python
- FastAPI
- Scikit-learn
- Pandas
- NumPy
- Joblib
- HTML, CSS, and JavaScript
- Uvicorn
- Render

## Project Structure

```text
Mental_Health_Score/
│
├── main.py
├── Mental_Health_Model.pkl
├── requirements.txt
├── .python-version
├── index.html
└── README.md
```

*Note: Adjust the structure above if your frontend files are stored in separate folders.*

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/BigHighBoy/Mental_Health_Score.git
cd Mental_Health_Score
```

### 2. Create a virtual environment

```bash
python -m venv mental_health
```

Activate it on Windows:

```powershell
.\mental_health\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the FastAPI application

```bash
uvicorn main:app --reload
```

The backend will be available at:

```text
http://127.0.0.1:8000
```

## API Usage

### Home Endpoint

**GET /**

Returns a welcome message.

### Prediction Endpoint

**POST /predict**

Accepts user information in JSON format and returns the predicted mental health score.

Example request:

```json
{
  "age": 21,
  "gender": "Male",
  "country": "India",
  "academic_level": "Undergraduate",
  "most_used_platform": "Instagram",
  "purpose_of_use": "Entertainment",
  "avg_daily_usage_hours": 4.5,
  "daily_unlocks": 80,
  "study_hours": 5,
  "physical_activity_hours": 1,
  "sleep_hours_per_night": 7,
  "stress_level": "Medium"
}
```

Example response:

```json
{
  "predicted_mental_health_score": 7.25
}
```

*The response above is illustrative; actual predictions depend on the trained model and input data.*

## Model Information

The application loads a pre-trained machine learning model from:

```text
Mental_Health_Model.pkl
```

The model is loaded using Joblib and used by the FastAPI backend to generate predictions.

For compatibility, use the same Scikit-learn version used when the model was trained. This project currently targets:

```text
scikit-learn==1.6.1
```

## Deployment

The application can be deployed using [Render](https://render.com/).

Suggested configuration:

**Build Command**

```bash
pip install -r requirements.txt
```

**Start Command**

```bash
uvicorn main:app --host 0.0.0.0 --port $PORT
```

Ensure that the Python version and machine learning dependencies are compatible with the saved model.

## Author

**BigHighBoy**

GitHub: https://github.com/BigHighBoy

## License

This project is available for educational and learning purposes. Add a LICENSE file to the repository if you want to specify formal reuse and distribution terms.
