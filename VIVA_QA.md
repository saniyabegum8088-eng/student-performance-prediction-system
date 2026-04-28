# 🎓 Viva Q&A — Student Performance Prediction System
### BCA Final Year Project | Complete Viva Preparation Guide

---

## SECTION 1: PROJECT OVERVIEW

**Q1. What is the title of your project?**
> **Student Performance Prediction System using Machine Learning and Django.**
> It predicts a student's final exam score, grade, and academic risk level based on their attendance, internal marks, study hours, GPA, and other factors.

**Q2. Why did you choose this project?**
> Student failure or dropout can be identified early if we have a system that predicts performance. My project helps teachers take corrective action before exams using AI/ML predictions. It's practical, real-world relevant, and demonstrates both web development and ML skills.

**Q3. What is the main objective?**
> The main objectives are:
> 1. Predict student academic performance using Machine Learning
> 2. Provide role-based dashboards for Admin, Faculty, and Students
> 3. Generate analytics reports by degree program
> 4. Help faculty identify at-risk students early

**Q4. What degree programs does your system support?**
> BCA (Bachelor of Computer Applications), BBA (Bachelor of Business Administration), BCom (Bachelor of Commerce), and BSc (Bachelor of Science).

---

## SECTION 2: TECHNOLOGY STACK

**Q5. What technology stack did you use?**
> - **Backend:** Python 3.10 + Django 4.2
> - **Machine Learning:** Scikit-learn, Pandas, NumPy, Joblib
> - **Frontend:** HTML5, CSS3, Bootstrap 5, JavaScript, Chart.js
> - **Database:** SQLite
> - **Charts (training):** Matplotlib, Seaborn

**Q6. Why did you use Django?**
> Django is a high-level Python web framework that follows the MVT (Model-View-Template) pattern. It provides:
> - Built-in authentication and admin panel
> - ORM for database operations without SQL
> - Secure by default (CSRF protection, SQL injection prevention)
> - Fast development with DRY (Don't Repeat Yourself) principle

**Q7. Why SQLite?**
> SQLite is a file-based, serverless database perfect for development and small-scale projects. It requires no separate installation, stores everything in a single `.db` file, and Django supports it out of the box. For production, it can be easily switched to PostgreSQL or MySQL.

---

## SECTION 3: MACHINE LEARNING

**Q8. What ML algorithms did you use?**
> I trained three supervised ML models:
> 1. **Linear Regression** — predicts continuous values using a linear equation
> 2. **Decision Tree Regressor** — makes predictions by splitting data on feature thresholds
> 3. **Random Forest Regressor** — an ensemble of 100 decision trees, most accurate

**Q9. What is supervised learning?**
> Supervised learning is a type of ML where the model is trained on labeled data — meaning we provide both the input features and the expected output. The model learns the relationship between inputs and outputs. In my project, I train on student features (attendance, marks, etc.) and the final exam score as output.

**Q10. What features does your ML model use?**
> 6 input features:
> 1. `attendance_percentage` — % of classes attended
> 2. `internal_marks` — midterm/internal score (0–100)
> 3. `study_hours_per_day` — daily study hours
> 4. `previous_gpa` — last semester GPA (0–10)
> 5. `assignment_score` — average assignment score
> 6. `extra_curricular` — number of extracurricular activities

**Q11. What is the target variable?**
> The **final exam score** (a continuous value from 0 to 100). This is a regression problem.

**Q12. What is Linear Regression?**
> Linear Regression models the relationship between inputs (X) and output (Y) as a linear equation:
> `Y = b0 + b1*X1 + b2*X2 + ... + bn*Xn`
> It finds the best-fit line by minimizing Mean Squared Error. Simple but effective for linearly related data.

**Q13. What is a Decision Tree?**
> A Decision Tree splits the data recursively based on feature thresholds. Each internal node is a condition (e.g., attendance > 75?), each branch is a decision, and leaf nodes contain predictions. It's interpretable but can overfit deep trees.

**Q14. What is Random Forest?**
> Random Forest is an ensemble method that builds 100+ decision trees on random subsets of data (bagging) and averages their predictions. This reduces overfitting and improves accuracy compared to a single Decision Tree. It's the most powerful model in my project.

**Q15. What is R² Score?**
> R² (R-squared or Coefficient of Determination) measures how well the model explains the variance in the data. Range: 0 to 1.
> - R² = 1.0 → perfect predictions
> - R² = 0.97 → model explains 97% of variance (my Linear Regression result)

**Q16. What is RMSE?**
> RMSE (Root Mean Squared Error) measures the average prediction error in the same units as the output. Lower is better.
> `RMSE = √(Σ(actual - predicted)² / n)`

**Q17. What is MAE?**
> MAE (Mean Absolute Error) is the average of absolute differences between actual and predicted values. Less sensitive to outliers than RMSE.

**Q18. How did you evaluate your models?**
> I used a 80/20 train-test split. For each model I calculated:
> - R² Score (accuracy measure)
> - RMSE (error in score points)
> - MAE (mean absolute error)
> The model with the highest R² is automatically selected as "best" and saved.

**Q19. What is StandardScaler?**
> StandardScaler normalizes features to have mean=0 and standard deviation=1. This is important because features like GPA (0–10) and marks (0–100) have different scales, which can bias distance-based algorithms. It's saved along with the model to transform new inputs identically.

**Q20. How did you save the ML model?**
> I used **Joblib** (`joblib.dump`) to serialize the trained model and scaler to `.pkl` files in `ml_model/saved_models/`. When making a prediction, I load them with `joblib.load()`.

**Q21. What is your training dataset?**
> I generated a synthetic dataset of **300 student records** using Python's `random` and `numpy` libraries (`dataset/generate_dataset.py`). The records are realistic and correlated — for example, students with higher attendance and study hours get higher scores.

---

## SECTION 4: DJANGO & WEB DEVELOPMENT

**Q22. What is the MVT pattern in Django?**
> MVT stands for Model-View-Template:
> - **Model** — data layer (Python class → database table)
> - **View** — business logic layer (processes requests, returns responses)
> - **Template** — presentation layer (HTML files with Django template tags)

**Q23. What is an ORM?**
> ORM (Object-Relational Mapper) lets you interact with the database using Python objects instead of SQL. For example, `Student.objects.filter(degree__name='BCA')` generates the SQL automatically.

**Q24. Explain your database models.**
> - **CustomUser** (accounts): extends AbstractUser, adds `role` field (admin/faculty/student)
> - **Course** (students): stores degree programs (BCA, BBA, BCom, BSc)
> - **Student** (students): stores student profile, linked to Course
> - **PerformanceData** (students): stores semester-wise academic data
> - **PredictionResult** (predictions): stores each prediction made by the ML model
> - **ModelPerformance** (predictions): stores training metrics for each ML model

**Q25. What is Django's `@login_required` decorator?**
> It's a decorator that prevents unauthenticated users from accessing a view. If not logged in, the user is redirected to the login page. Example: `@login_required(login_url='/accounts/login/')`.

**Q26. What is CSRF protection?**
> CSRF (Cross-Site Request Forgery) is an attack where a malicious site tricks a user's browser into making unauthorized requests. Django prevents this by embedding a secret `{% csrf_token %}` in every form. If the token is missing or wrong, Django rejects the request with a 403 error.

**Q27. What is a management command in Django?**
> Custom management commands extend `python manage.py`. I created two:
> - `python manage.py seed_data` — creates demo users and students
> - `python manage.py train_model` — trains the ML models

**Q28. How does role-based access work?**
> My `CustomUser` model has a `role` field with choices: `admin`, `faculty`, `student`. I added `is_admin_user` and `is_faculty` properties. Views check `request.user.role` and redirect users to their specific dashboard. Decorators ensure only authorized users can access certain views.

---

## SECTION 5: FEATURES

**Q29. What are the main features?**
> 1. **Authentication** — login/logout with role-based redirection
> 2. **Student Management** — add, edit, view, delete students; CSV upload
> 3. **Performance Data** — enter semester-wise academic data
> 4. **AI Prediction** — predict score, grade, risk with 3 ML models
> 5. **Prediction History** — filter by degree, grade, risk
> 6. **Admin Dashboard** — analytics with Chart.js charts
> 7. **Reports** — degree-wise performance, model accuracy charts
> 8. **Model Evaluation** — R², RMSE, MAE for all 3 models

**Q30. What charts have you used?**
> I used **Chart.js** on the frontend for:
> - Bar charts (students by degree, GPA comparison, model accuracy)
> - Doughnut charts (grade distribution)
> - Pie charts (risk level distribution)
> - Line charts (student performance timeline)
> - Radar chart (input feature analysis on result page)
>
> For ML training, I used **Matplotlib/Seaborn** to generate static comparison charts saved to the server.

---

## SECTION 6: SYSTEM DESIGN

**Q31. Explain the prediction flow.**
> 1. User fills the prediction form (student + 6 features)
> 2. Form data is validated and sent to the `predict` view
> 3. View calls `ml_model/predict.py` which loads the best `.pkl` model
> 4. Input is scaled using the saved StandardScaler
> 5. Model predicts the final score
> 6. Grade and risk level are computed from the score
> 7. Suggestions are generated based on weaknesses
> 8. `PredictionResult` is saved to the database
> 9. User is redirected to the result page

**Q32. How do you handle CSV upload?**
> The admin can upload a CSV file via the Upload Dataset page. Django processes the file using Pandas, previews the first 10 rows, and saves it to the `media/datasets/` folder. The data can be used for retraining the model.

---

## SECTION 7: FUTURE SCOPE

**Q33. What are the limitations?**
> 1. Uses synthetic training data (real institutional data would improve accuracy)
> 2. No email notification system
> 3. Prediction based on fixed 6 features; more features could improve accuracy
> 4. SQLite not suitable for large-scale production (should use PostgreSQL)

**Q34. What improvements can be made?**
> 1. Use **Neural Networks** (TensorFlow) for better accuracy on large datasets
> 2. Add **email alerts** when a student is flagged as High Risk
> 3. Integrate **real exam data** from college ERP systems
> 4. Add **PDF report generation** for student performance reports
> 5. Develop a **mobile app** (React Native / Flutter)
> 6. Deploy to cloud (AWS / Heroku / Railway)
