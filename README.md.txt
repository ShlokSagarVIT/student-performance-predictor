# Student Performance Predictor

**Domain:** Education  
**Course Fit:** Fundamentals in AI & ML / Intro to Problem Solving

## Project Summary
A simple ML + Flask web application that predicts whether a student will pass their exam based on academic and demographic inputs.

## Features
- Trains a Random Forest classifier  
- Saves the model as `model/rf_model.pkl`  
- Web interface built with Flask  
- Study suggestion engine  

## Setup
python -m venv venv
source venv/bin/activate # Windows: venv\Scripts\activate
pip install -r requirements.txt
python model_train.py
python app.py


## Folder Structure
student-performance-predictor/
├── app.py
├── model_train.py
├── dataset_sample.csv
├── model/
│ └── rf_model.pkl
├── templates/
│ ├── base.html
│ ├── index.html
│ └── result.html
├── static/
│ └── style.css
├── screenshots/
├── recordings/
├── requirements.txt
├── README.md
└── report.md
