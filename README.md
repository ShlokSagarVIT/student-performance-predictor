# 🎓 Student Performance Predictor  
A machine-learning powered web application that predicts whether a student will pass their exam based on academic and behavioral inputs. The project also provides personalized study suggestions.

---

## 📌 Domain  
**Education**

## 📌 Ideal For  
- Fundamentals of AI & ML  
- Introduction to Problem Solving  
- Mini-projects / Portfolio Projects  

---

# 🚀 Project Overview  
This project uses a **Random Forest Classifier** trained on a small dataset to predict student exam outcomes (Pass/Fail).  
A **Flask web app** takes user input and displays:  
- ✔ Prediction  
- ✔ Confidence score (optional)  
- ✔ Personalized study suggestions  

---

# 📁 Folder Structure  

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

---

# 🧠 Machine Learning Model  

### 🔹 Algorithm Used  
**RandomForestClassifier** (scikit-learn)  

### 🔹 Input Features  
- Age  
- Weekly study time  
- Number of past failures  
- Absences  
- Previous grade  

### 🔹 Output  
- `1` → Pass  
- `0` → Fail  

---

# 🛠️ Installation & Setup

### 1️⃣ Create Virtual Environment  

### 2️⃣ Activate It  
Windows:  
Mac/Linux:  

### 3️⃣ Install Dependencies  

### 4️⃣ Train the Model  

### 5️⃣ Run the Web App  

Open in your browser:  
👉 http://127.0.0.1:5000/

---

# 📊 How It Works  

1. User enters academic details in the form  
2. The trained ML model processes the input  
3. The app predicts pass/fail  
4. A suggestion engine gives study tips such as:  
   - Improve attendance  
   - Increase weekly study time  
   - Strengthen fundamentals  

---

# 🧪 Screenshots & Recordings  
Add these to:  
- `/screenshots`  
- `/recordings`

---

# 📘 Report  
A complete project report template is included in `report.md`.

---

# 🔮 Future Improvements  
- Use a real dataset (UCI Student Performance)  
- Add charts/data visualization  
- Deploy to cloud (Render / Railway)  
- Add login & database support  

---

# ❤️ Credits  
Created by **Shlok Sagar**  
This project is for learning and academic demonstration purposes.

