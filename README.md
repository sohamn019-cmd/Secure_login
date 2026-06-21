# Secure Login System

A secure login web app built with **Flask**, **SQLite**, and **bcrypt**.

## Features
- User Registration
- User Login
- Password Hashing with bcrypt
- Session Management
- Logout Feature
- Basic Input Validation
- SQL Injection Protection using parameterized queries

## Project Structure
```bash
secure-login-system/
│── app.py
│── requirements.txt
│── README.md
│── .gitignore
│── users.db (auto-created)
│
├── templates/
│   ├── base.html
│   ├── register.html
│   ├── login.html
│   └── dashboard.html
│
└── static/
    └── style.css
```

## Setup
### 1. Clone the repo
```bash
git clone <your-repo-url>
cd secure-login-system
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the app
```bash
python app.py
```

### 4. Open in browser
Go to:
```bash
http://127.0.0.1:5000
```

## Default Security Measures
- Passwords are hashed using bcrypt
- Database queries use placeholders (`?`) to reduce SQL injection risk
- Sessions are used for authenticated access
- Basic server-side validation for username, email, and password

## Notes
- Change `app.secret_key` before deploying to production.
- For production, use HTTPS and secure cookie settings.
