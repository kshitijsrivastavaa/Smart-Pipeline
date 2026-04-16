# Smart Pipeline 🚀

A production-style Flask backend pipeline for automated weather data ingestion, processing, and storage. Designed with a modular architecture, database integration, and monitoring endpoints, this project reflects real-world backend system design.

---

## 🔧 Tech Stack

* **Backend:** Python, Flask
* **Database:** SQLite (via SQLAlchemy ORM)
* **DevOps:** Docker, Docker Compose
* **Architecture:** Flask App Factory Pattern

---

## ⚙️ Features

* 📥 Automated weather data ingestion pipeline
* ⚙️ Data processing and transformation logic
* 🗄️ Persistent storage using SQLAlchemy ORM
* 📊 Logging system for tracking pipeline execution
* ❤️ Health check API for monitoring service status
* 🧩 Modular and scalable backend architecture

---

## 🚀 Getting Started

### 1️⃣ Clone Repository

```bash
git clone https://github.com/<your-username>/smart-pipeline.git
cd smart_pipeline
```

### 2️⃣ Setup Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3️⃣ Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 4️⃣ Setup Environment Variables

```bash
cp .env.example .env
```

### 5️⃣ Run the Application

```bash
python run.py
```

---

## 📡 API Endpoints

| Endpoint  | Method | Description                 |
| --------- | ------ | --------------------------- |
| `/health` | GET    | Check service health status |

---

## 📁 Project Structure

```
smart_pipeline/
│── app/
│   ├── models/        # Database models
│   ├── routes/        # API routes
│   ├── services/      # Business logic
│   └── __init__.py    # App factory
│
│── migrations/        # Database migrations
│── tests/             # Unit tests
│── run.py             # Application entry point
│── requirements.txt   # Dependencies
│── Dockerfile
│── docker-compose.yml
```

---

## 🐳 Docker Support

Run the application using Docker:

```bash
docker-compose up --build
```

---

## 📌 Future Improvements

* Add pipeline execution endpoints (`/pipeline/run`)
* Implement authentication & authorization
* Build frontend dashboard (React)
* Deploy on AWS / GCP
* Add task scheduling (Celery / Cron jobs)

---

## 👨‍💻 Author

**Kshitij Srivastava**

---

## ⭐ Notes

This project demonstrates backend engineering concepts such as:

* API design
* Modular architecture
* Database integration
* Pipeline processing

It is intended as a **portfolio-ready backend system** for learning and showcasing skills.
