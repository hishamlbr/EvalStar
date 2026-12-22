# ⭐ EvalStar

**A gamified web application for student assessment, based on a star reward system.**

EvalStar was developed as a supervised personal project (PPE) at CRMEF during the 2024–2025 academic year, under the supervision of Hassan Razouki. It explores a simple idea: what if assessment gave students immediate, motivating feedback instead of a delayed numerical grade?

## 🎯 The problem

Traditional paper-based assessment has well-known limits:

- Preparing and marking tests takes teachers a long time.
- Students wait days for their results, so feedback loses its formative value.
- Repeated numerical grades can demotivate students, especially in diagnostic assessments that do not count toward their average.
- Paper copies make it hard to track each student's progress over time.

## 💡 The solution

EvalStar turns assessment into a motivating experience:

- Teachers create multiple-choice assessments (**tasks**) and assign them to one or more student groups, with a maximum number of stars and an optional deadline.
- Students answer the questions and immediately see how many **stars** they earned, with a performance message.
- A **class ranking** with a podium encourages friendly competition and self-improvement.
- Dashboards give administrators, teachers and students a clear view of activity and performance.
- The same platform supports **diagnostic, formative and summative** assessment.

Stars are a simple, universal symbol: collecting them feels rewarding, and earning 4 out of 5 stars is more motivating than receiving 16 out of 20.

## 📸 Screenshots

| Login | Administrator dashboard |
|---|---|
| ![Login page](docs/screenshots/login.jpg) | ![Administrator dashboard](docs/screenshots/admin-dashboard.jpg) |

| Teacher dashboard | Assessment management |
|---|---|
| ![Teacher dashboard](docs/screenshots/teacher-dashboard.jpg) | ![Assessment management](docs/screenshots/assessment-management.jpg) |

| Student dashboard | Star reward after an assessment |
|---|---|
| ![Student dashboard](docs/screenshots/student-dashboard.jpg) | ![Star reward](docs/screenshots/star-reward.jpg) |

**Class ranking and podium**

![Class ranking and podium](docs/screenshots/class-ranking.jpg)

## 👥 User roles

### Administrator
- Dashboard with key statistics: students, teachers, total and completed assessments, distribution of students by level, top students
- Management of teachers, students, school levels, groups, subjects and administrators

### Teacher
- Dashboard with assigned groups, created assessments, student count and average performance in stars
- Creation, editing and deletion of assessments and their questions
- Assignment of assessments to groups, with maximum stars and deadlines
- Consultation of students by group and identification of top performers

### Student
- Personal dashboard: completed assessments, total stars earned, class progress
- List of available and completed assessments
- Interactive assessment page with immediate star feedback after submission
- Full class ranking with rank, stars earned, performance percentage and a top-3 podium

## 🛠️ Tech stack

| Layer | Technologies |
|---|---|
| Back end | Laravel (PHP), REST API, Laravel Sanctum token authentication |
| Front end | React, Material UI (MUI), React Router, Axios, Chart.js, Formik & Yup |
| Database | MySQL |
| Local environment | XAMPP (Apache, MySQL, PHP) |
| API testing | Postman |

## 🏗️ Architecture

EvalStar follows a decoupled architecture:

- The **Laravel back end** exposes a REST API (`routes/api.php`) protected by Sanctum authentication, with an additional middleware check for administrator routes. Each entity has its own controller: `AuthController`, `AdminController`, `TeacherController`, `StudentController`, `LevelController`, `GroupController`, `SubjectController` and `TaskController`.
- The **React front end** (`evalstar-frontend/`) is a single-page application with dedicated pages for each role, consuming the API.
- The **MySQL database** models levels, groups, subjects, teachers, students, tasks, questions, answers, student submissions and earned stars, enabling detailed tracking of every answer.

## 🚀 Getting started

### Prerequisites

- PHP and Composer
- Node.js and npm
- MySQL (for example through XAMPP)

### Back end

```bash
git clone https://github.com/hishamlbr/EvalStar.git
cd EvalStar
composer install
cp .env.example .env
php artisan key:generate
```

Configure your database connection in the `.env` file, then run:

```bash
php artisan migrate
php artisan serve
```

### Front end

```bash
cd evalstar-frontend
npm install
npm start
```

## 🔭 Future improvements

- Detailed feedback after each question, turning assessment into a learning tool
- New question types: multiple-answer questions, short open answers, drag-and-drop activities
- A learning-resources module (slides, PDF lessons, video capsules) linked to assessments
- Automatic notifications for students and teachers
- A longitudinal dashboard showing each student's star progression over time

## 👨‍🏫 Author

**Hicham Labrahmi** — Computer Science Teacher, Master's student in Web Intelligence & Data Science.

- [GitHub](https://github.com/hishamlbr)
- [LinkedIn](https://www.linkedin.com/in/hicham-labrahmi-5609b1292/)
