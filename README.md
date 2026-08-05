# Student Performance Prediction in Online Courses Using Machine Learning Algorithms

## Project Overview

Student Performance Prediction in Online Courses is a Machine Learning based web application developed to predict and analyze student performance using online learning activity data.

The system analyzes student assessment scores, demographic information, and Virtual Learning Environment (VLE) interactions to understand student learning patterns and predict performance outcomes.

The application provides a user-friendly web interface with separate dashboards for Remote Users and Service Providers. Users can view student information, search student details, upload datasets, and analyze performance prediction results.

---

# Objectives

- To predict student performance using Machine Learning techniques.
- To analyze student learning behavior from online course activity data.
- To identify patterns in student academic performance.
- To provide an interactive platform for student performance analysis.
- To integrate Machine Learning models with a Django web application.

---

# Technologies Used

## Programming Language

- Python

## Web Framework

- Django

## Frontend Technologies

- HTML
- CSS
- JavaScript

## Database

- MySQL

## Machine Learning Libraries

- Pandas
- NumPy
- Scikit-learn
- Openpyxl

## Development Tools

- Visual Studio Code
- Jupyter Notebook

---

# Dataset Used

## Open University Learning Analytics Dataset (OULAD)

The project uses the Open University Learning Analytics Dataset (OULAD).

The dataset contains information about students enrolled in online courses and includes:

- Student demographic details
- Assessment information
- Student registration details
- Virtual Learning Environment (VLE) interactions
- Student activity records

The dataset is used to analyze student behavior and predict performance based on different learning activities.

---

# Machine Learning Algorithms Used

## Random Forest Regression

Random Forest Regression is used to predict student performance based on different student-related features.

It combines multiple decision trees to improve prediction accuracy and analyze complex relationships between student activities and assessment performance.

## K-Nearest Neighbors (KNN)

K-Nearest Neighbors algorithm is used to analyze similar student patterns based on available student features.

It helps in identifying relationships between student data points and supports performance analysis.

---

# Application Features

## Remote User Features

- User registration and login.
- View student information.
- Search student details.
- View performance prediction results.
- Analyze student performance information.

## Service Provider Features

- Service provider login.
- Service provider dashboard.
- Upload student datasets.
- View all student performance details.
- Manage student records.
- Analyze student performance information.

---

# Project Workflow

1. User logs into the application.
2. Service Provider uploads student dataset.
3. The system preprocesses and analyzes the uploaded data.
4. Machine Learning models process student information.
5. Performance prediction is generated.
6. Results are displayed through the Django web application.

---

# Project Structure

```text
Student_Performance_Prediction
│
├── Database
│
├── students_performance_prediction
│
├── Templates
│
├── Static
│
├── Screenshots
│
├── manage.py
│
└── requirements.txt
```

---

# Installation and Setup

## Step 1: Clone Repository

```bash
git clone <repository-url>
```

## Step 2: Navigate to Project Directory

```bash
cd Student_Performance_Prediction
```

## Step 3: Create Virtual Environment

```bash
python -m venv venv
```

## Step 4: Activate Virtual Environment

For Windows:

```bash
venv\Scripts\activate
```

## Step 5: Install Required Packages

```bash
pip install -r requirements.txt
```

## Step 6: Configure Database

Make sure MySQL is installed and running.

Update MySQL database details in Django `settings.py` file according to your database configuration.

## Step 7: Apply Database Migration

```bash
python manage.py migrate
```

## Step 8: Create Superuser (Optional)

```bash
python manage.py createsuperuser
```

## Step 9: Run Django Server

```bash
python manage.py runserver
```

## Step 10: Open Application

Open your browser and visit:

```text
http://127.0.0.1:8000/
```

---

# Requirements

Required Python packages:

- Django
- Pandas
- NumPy
- Scikit-learn
- Openpyxl
- MySQL Connector

---

# Screenshots

## Login Page

![Login Page](Screenshots/login.png)

## Remote User Dashboard

![Remote User Dashboard](Screenshots/remote_user_dashboard.png)

## Student Details Page

![Student Details](Screenshots/student_details.png)

## Performance Prediction Page

![Performance Prediction](Screenshots/performance_prediction.png)

## Service Provider Dashboard

![Service Provider Dashboard](Screenshots/service_provider_dashboard.png)

## Dataset Upload Page

![Dataset Upload](Screenshots/upload_dataset.png)


---

# Future Enhancements

- Deploy the application on cloud platforms.
- Implement advanced Machine Learning and Deep Learning models.
- Add real-time student performance monitoring.
- Improve visualization using advanced analytics dashboards.
- Develop mobile application support.

---

# Conclusion

This project demonstrates the application of Machine Learning techniques in the education domain. By analyzing online learning data, the system helps in predicting and understanding student performance patterns.

The integration of Machine Learning models with the Django framework provides an efficient platform for managing student information, analyzing learning activities, and generating performance insights.