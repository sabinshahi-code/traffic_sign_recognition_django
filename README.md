# 🚦 Traffic Sign Recognition Django App

A Django-based app to detect traffic sign, trained on German Traffic Sign Recognition Benchmark (GTSRB) dataset. The application allows users to upload traffic sign images and get predictions, along with an interactive quiz module for learning.

## 🔍 Features

* Traffic sign classification using a trained ML model
* Interactive quiz system (based on Django quiz module)
* Clean and user-friendly interface
* Educational tool for learning traffic signs

## 🧠 Dataset

* Trained on the German Traffic Sign Recognition Benchmark (GTSRB) dataset from Kaggle

## 🧩 Quiz Module

* Integrated using: https://github.com/tomwalker/django_quiz
* Author: Tom Walker

## ⚙️ Tech Stack

* Django (Backend)
* HTML, CSS, JavaScript (Frontend)
* TensorFlow / Keras (Model)

## 📸 Screenshots

![Home Page](screenshots/homepage.png)
![Prediction Page](screenshots/predict.png)
![Quiz Page](screenshots/quiz_section.png)

## 🚀 Installation

```bash
git clone https://github.com/sabinshahi-code/traffic_sign_recognition_django.git
cd traffic_sign_recognition_django
pip install -r requirements.txt
python manage.py runserver
```

## 📌 Future Improvements

* Improve model accuracy
* Add real-time detection
* Deploy online (Heroku / AWS)

## 📜 License

This project is for educational purposes.
