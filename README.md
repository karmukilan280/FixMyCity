# FixMyCity — Smart City Complaint Management System

FixMyCity is a Django-based web application designed to help citizens report public issues and track their complaints. It supports role-based dashboards, employee assignment, complaint tracking, and a public map of resolved complaints.

## Features

- Citizen registration and login
- Submit complaints with descriptions and images
- GPS-based location selection
- Zone-based complaint routing
- Role-based dashboards
- Employee assignment and complaint resolution
- Complaint tracking using ticket ID
- Public map of resolved complaints
- Progressive Web App (PWA) support

## Technologies Used

- **Frontend:** HTML, CSS, JavaScript, Bootstrap
- **Backend:** Python, Django
- **Database:** SQLite
- **Maps:** Leaflet

## Requirements

- Python 3.10 or newer
- Internet connection
- VS Code or Antigravity (optional)

## Installation and Setup

### 1. Download the project

Download and extract the FixMyCity project ZIP file.

### 2. Open the project

Open the extracted `FixMyCity_Complete_Project` folder in VS Code or Antigravity.

### 3. Create a virtual environment

```bash
py -m venv venv
```

Activate it on Windows:

```bash
.\venv\Scripts\activate
```

### 4. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Create database migrations

```bash
python manage.py makemigrations core
python manage.py migrate
```

### 6. Add demo data

```bash
python manage.py seed_demo
```

### 7. Run the application

```bash
python manage.py runserver
```

Open your browser and visit:

http://127.0.0.1:8000/

## Demo Login Details

All demo accounts use the password:

`FixMyCity123!`

| Role | Username |
|---|---|
| Citizen | citizen_demo |
| Employee | employee_demo |
| Sub-Admin | subadmin_demo |
| Admin | admin_demo |

To access Django administration, create a superuser:

```bash
python manage.py createsuperuser
```

Then visit:

http://127.0.0.1:8000/admin/

## Main Application URLs

| Page | URL |
|---|---|
| Home | `/` |
| Register | `/register/` |
| Login | `/login/` |
| Dashboard | `/dashboard/` |
| New Complaint | `/complaints/new/` |
| Track Complaint | `/track/` |
| Public Map | `/public-map/` |
| Admin | `/admin/` |

## Project Structure

```text
FixMyCity_Complete_Project/
│
├── manage.py
├── requirements.txt
├── README.md
│
├── fixmycity/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
└── core/
    ├── models.py
    ├── forms.py
    ├── views.py
    ├── admin.py
    ├── management/
    ├── templates/
    └── static/
```

## Academic Project Note

This project is developed for academic purposes. It provides a local-development implementation of a smart city complaint management system. Additional configuration, testing, and security improvements are required before production deployment.

## GitHub Repository

This project can be uploaded to GitHub for source-code sharing and version control.

**Project Name:** FixMyCity

**Project Type:** Web Application

**Backend:** Django (Python)
