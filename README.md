# Student CRUD API (FastAPI)

A simple RESTful API built using **FastAPI + SQLAlchemy + SQLite** that performs CRUD (Create, Read, Update, Delete) operations on Student records.

---

## Features

- Create Student
- Get All Students
- Get Student by ID
- Update Student
- Delete Student
- Interactive Swagger UI documentation
- SQLite database (auto-created)
- Proper error handling (404 if record not found)

---

## Tech Stack

- Python 3.9+
- FastAPI
- SQLAlchemy
- SQLite
- Uvicorn

---

## Project Structure
    student_api/
    ├── main.py
    ├── database.py
    ├── models.py
    ├── schemas.py
    ├── students.db (auto-created)
    └── README.md


---

## Installation & Setup

### Clone the Repository

```bash
git clone git@github.com:ruswin22/student_api.git
```
```bash
cd student_api
```
### Create a Virtual Environment
```bash
python -m venv venv
```
### Activate Virtual Environment
#### Windows
```ps
venv\Scripts\activate
```
#### Linux/MacOS
```bash
source venv/bin/activate
```
### Install requirements
```bash
pip install -r requirements.txt
```
### Run the app
```bash
uvicorn main:app --reload
```
### Swagger UI
http://127.0.0.1:8000/docs