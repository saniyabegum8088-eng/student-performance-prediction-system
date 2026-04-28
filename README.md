# 🎓 Student Performance Prediction System
### BCA Final Year Project | Django + Machine Learning

---

## 📋 Project Overview

An AI-powered web application that predicts student academic performance using Machine Learning. Built with Django 4.2 and Scikit-learn, featuring a premium dark-themed UI with real-time Chart.js analytics.

**Predicted Output:** Final score (0–100), Grade (A/B/C/F), Risk Level (Low/Medium/High), and improvement suggestions.

---

## ⚡ Quick Start (3 Commands)

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Setup database + demo data + train ML model
python manage.py migrate
python manage.py seed_data
python manage.py train_model

# 3. Run the server
python manage.py runserver
```

Open **http://127.0.0.1:8000** in your browser.

### Demo Login Credentials
| Role    | Username   | Password    |
|---------|------------|-------------|
| Admin   | `admin`    | `admin123`  |
| Faculty | `faculty1` | `faculty123`|

---

## 🏗️ Project Structure

```
student_prediction_system/      ← Root project folder
│
├── student_prediction_system/  ← Django settings
│   ├── settings.py
│   └── urls.py
│
├── accounts/                   ← User auth & roles (Admin/Faculty/Student)
│   ├── models.py               ← CustomUser model
│   ├── views.py                ← Login, logout, register, dashboard routing
│   └── urls.py
│
├── students/                   ← Student & performance data management
│   ├── models.py               ← Course, Student, PerformanceData
│   ├── views.py                ← CRUD + CSV upload
│   ├── forms.py
│   └── management/commands/
│       ├── seed_data.py        ← Populates demo data
│       └── train_model.py      ← Triggers ML training
│
├── predictions/                ← ML prediction engine
│   ├── models.py               ← PredictionResult, ModelPerformance
│   ├── views.py                ← Predict, history, model evaluation
│   └── forms.py
│
├── reports/                    ← Analytics & reporting
│   └── views.py                ← Overview, degree-wise, model accuracy
│
├── dashboard/                  ← Role-based dashboard routing
│   └── views.py
│
├── ml_model/                   ← Machine Learning engine
│   ├── train_model.py          ← Trains 3 models (LR, DT, RF)
│   ├── predict.py              ← Inference engine
│   └── saved_models/           ← Saved .pkl files (auto-generated)
│
├── dataset/
│   ├── generate_dataset.py     ← Generates 300 synthetic records
│   └── student_dataset.csv     ← Training data
│
├── templates/                  ← HTML templates
│   ├── base.html               ← Master layout with sidebar
│   ├── accounts/               ← login.html, register.html
│   ├── dashboard/              ← admin/faculty/student dashboards
│   ├── students/               ← list, detail, form, upload
│   ├── predictions/            ← predict, result, history, evaluation
│   └── reports/                ← overview, degree report, model accuracy
│
├── static/css/main.css         ← Premium dark "Nebula" design system
├── requirements.txt
└── manage.py
```

---

## 🤖 Machine Learning Pipeline

### Features Used (6 inputs)
| Feature | Description | Range |
|---------|-------------|-------|
| `attendance_percentage` | Class attendance | 0–100% |
| `internal_marks` | Internal/midterm score | 0–100 |
| `study_hours_per_day` | Daily study hours | 0–12 |
| `previous_gpa` | Last semester GPA | 0–10 |
| `assignment_score` | Assignment average | 0–100 |
| `extra_curricular` | Activity count | 0–5 |

### Models Trained
| Model | Description | Typical R² |
|-------|-------------|-----------|
| **Linear Regression** | Simple linear mapping | ~0.97 |
| **Decision Tree** | Rule-based tree | ~0.94 |
| **Random Forest** | Ensemble of 100 trees | ~0.96 |

The **best model** is automatically saved and used for predictions.

### Grade Logic
| Score | Grade | Description |
|-------|-------|-------------|
| ≥ 75 | A | First Class |
| ≥ 60 | B | Second Class |
| ≥ 40 | C | Pass Class |
| < 40 | F | Fail |

---

## 🧑‍💻 Role-Based Access

| Feature | Admin | Faculty | Student |
|---------|-------|---------|---------|
| View all students | ✅ | ✅ | ❌ |
| Add/Edit students | ✅ | ✅ | ❌ |
| Make predictions | ✅ | ✅ | View own |
| Upload CSV dataset | ✅ | ❌ | ❌ |
| Manage users | ✅ | ❌ | ❌ |
| View reports | ✅ | ✅ | Own only |
| Model evaluation | ✅ | ✅ | ❌ |

---

## 🛠️ Technology Stack

- **Backend:** Python 3.10+, Django 4.2
- **ML:** Scikit-learn, Pandas, NumPy, Joblib
- **Charts:** Matplotlib, Seaborn (training), Chart.js (frontend)
- **Frontend:** HTML5, CSS3, Bootstrap 5, JavaScript
- **Database:** SQLite (default)
- **Auth:** Django built-in + custom role system

---

## 📦 Management Commands

```bash
python manage.py seed_data      # Create demo users + sample students
python manage.py train_model    # Train all 3 ML models → saves .pkl files
python manage.py makemigrations # Create DB migrations
python manage.py migrate        # Apply migrations
python manage.py collectstatic  # Collect static files
```

---

## 📊 Degree Programs Supported

- **BCA** — Bachelor of Computer Applications
- **BBA** — Bachelor of Business Administration
- **BCom** — Bachelor of Commerce
- **BSc** — Bachelor of Science

---

## 🔗 Key URLs

| URL | Description |
|-----|-------------|
| `/` | Redirects to dashboard |
| `/accounts/login/` | Login page |
| `/dashboard/admin/` | Admin analytics dashboard |
| `/students/` | Student list |
| `/predictions/predict/` | Make new prediction |
| `/predictions/history/` | All predictions |
| `/predictions/model-evaluation/` | ML model metrics |
| `/reports/` | Performance reports |
| `/admin/` | Django admin panel |
