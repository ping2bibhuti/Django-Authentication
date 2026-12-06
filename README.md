# Django Authentication

## Project Overview
This is a Django-based Authentication project that demonstrates user authentication and login functionality using Python and Django.

## Technologies Used
- Python
- Django 6.1.4
- HTML5
- CSS3
- Bootstrap 5
- SQLite3

## Project Features
- Custom Login Page
- User Authentication
- Username and Password Validation
- Django Templates
- Static Files Integration
- SQLite Database

## Project Structure

```text
Django-with-authentication/
│
├── home/
│   ├── migrations/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
│
├── static/
├── templates/
│   ├── index.html
│   └── login.html
│
├── userproject/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── db.sqlite3
├── manage.py
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/ping2bibhuti/Django-Authentication.git
```

### 2. Navigate to Project Folder

```bash
cd Django-Authentication
```

### 3. Create Virtual Environment

```bash
python -m venv myenv
```

### 4. Activate Virtual Environment

Windows:

```bash
myenv\Scripts\activate
```

### 5. Install Django

```bash
pip install django
```

### 6. Apply Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 7. Run Development Server

```bash
python manage.py runserver
```

### 8. Open Application

http://127.0.0.1:8000/

## Author
Bibhuti Bhusan Choudhury