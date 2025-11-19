🏥 Medicine Recommendation System

A Flask-based web application that predicts diseases from user symptoms and provides detailed description, precautions, medications, diet recommendations, and workouts.
It uses a machine learning SVC model, a MySQL database, and a simple login/signup authentication system.

🚀 Features

🔍 Disease Prediction using SVC ML model

🤧 Symptom Input (comma-separated)

📝 Disease Description Display

💊 Medication Suggestions

🍽️ Diet Recommendations

🏋️ Workout Suggestions

⚠️ Precautions List

👤 User Authentication (Login & Signup with hashed passwords)

🗄️ MySQL Database Integration

🌐 Flask Web UI

/project
│── main.py                # Main Flask application
│── medicine.sql           # Complete database schema + data
│── models/
│      └── svc.pkl         # ML model file
│── templates/
│      ├── index.html
│      ├── login.html
│      ├── signup.html
│      ├── about.html
│      ├── contact.html
│      ├── developer.html
│      └── blog.html
│── static/
│      └── (CSS, JS, Images)


Installation & Setup

1️⃣ Clone the Repository

git clone <your-repo-link>
cd your-project

Install Dependencies
pip install -r requirements.txt

3️⃣ Setup Database

Import medicine.sql into phpMyAdmin or MySQL Workbench
Database name: medicine

Update Database Credentials
In main.py, check this function:
def get_db_connection():
    return mysql.connector.connect(
        host='localhost',
        user='root',
        password='', 
        database='medicine'
    )
Update as needed.

Run the Application
python main.py

App will run at:
👉 http://127.0.0.1:5000/

Machine Learning Model

Model Used: Support Vector Classifier (SVC)

Input: Binary vector of symptoms

Output: Disease label

Model stored in /models/svc.pkl

Database Tables

symptom_severity

precautions_df

workout_df

medications

diets

description

users (for authentication)

All included inside medicine.sql.

🧑‍💻 Developed By

Akshata Shinde
MCA Student | JSS Shri Manjunatheshwara Institute
Passionate about ML, Data Science & Web Development ❤️

📜 License
This project is open-source and free to use.

⭐ If you like this project...

Don’t forget to star ⭐ the repository on GitHub!
