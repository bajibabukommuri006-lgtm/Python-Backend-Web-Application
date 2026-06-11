# Python-Backend-Web-Application
# 🐍 Python Backend Web Application — REST API

A backend web application built with **Django REST Framework** featuring secure JWT authentication, database integration, and fully tested API endpoints.

---

## 🚀 Live Demo
> 🔗 [Coming Soon — Deploying on Railway]

---

## 📌 Features

- ✅ RESTful API endpoints built with Django REST Framework (DRF)
- ✅ JWT-based Authentication & Authorization (login, token refresh, protected routes)
- ✅ MySQL & PostgreSQL database integration via Django ORM
- ✅ Optimized SQL queries with normalized data models
- ✅ API tested with Postman (all endpoints validated)
- ✅ Modular, scalable code architecture

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.x |
| Framework | Django, Django REST Framework |
| Database | MySQL / PostgreSQL |
| Authentication | JWT (djangorestframework-simplejwt) |
| API Testing | Postman |
| Version Control | Git & GitHub |

---

## 📁 Project Structure

```
project/
│
├── app/                  # Main Django app
│   ├── models.py         # Database models
│   ├── views.py          # API views
│   ├── serializers.py    # DRF serializers
│   └── urls.py           # App URL routing
│
├── project/
│   ├── settings.py       # Project settings
│   └── urls.py           # Main URL config
│
├── requirements.txt      # Python dependencies
├── manage.py
└── README.md
```

---

## ⚙️ Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/bajibabukommuri/<your-repo-name>.git
cd <your-repo-name>
```

### 2. Create virtual environment
```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure environment variables
Create a `.env` file in the root directory:
```
SECRET_KEY=your_django_secret_key
DEBUG=True
DATABASE_NAME=your_db_name
DATABASE_USER=your_db_user
DATABASE_PASSWORD=your_db_password
DATABASE_HOST=localhost
DATABASE_PORT=5432
```

### 5. Run migrations
```bash
python manage.py migrate
```

### 6. Start the server
```bash
python manage.py runserver
```

API will be available at: `http://127.0.0.1:8000/`

---

## 📬 API Endpoints

| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| POST | `/api/auth/register/` | Register new user | ❌ |
| POST | `/api/auth/login/` | Login & get JWT token | ❌ |
| POST | `/api/auth/token/refresh/` | Refresh JWT token | ❌ |
| GET | `/api/items/` | List all items | ✅ |
| POST | `/api/items/` | Create new item | ✅ |
| GET | `/api/items/<id>/` | Get item by ID | ✅ |
| PUT | `/api/items/<id>/` | Update item | ✅ |
| DELETE | `/api/items/<id>/` | Delete item | ✅ |

---

## 🔐 Authentication Flow

```
1. POST /api/auth/register/   → Create account
2. POST /api/auth/login/      → Get access + refresh tokens
3. Add header to requests:    Authorization: Bearer <access_token>
4. POST /api/auth/token/refresh/ → Get new access token when expired
```

---

## 📷 Screenshots

> *(Add Postman screenshots here — shows your API working)*

---

## 📦 Requirements

```
django
djangorestframework
djangorestframework-simplejwt
psycopg2-binary
mysqlclient
python-dotenv
```

---

## 👨‍💻 Author

**Kommuri Baji Babu**
- 📧 bajibabukommuri006@gmail.com
- 🔗 [LinkedIn](https://linkedin.com/in/kommuri-baji-babu-490b32283)
- 🐙 [GitHub](https://github.com/bajibabukommuri)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
