# AWS TP — FastAPI Users API

A small layered REST API built with **FastAPI** and **SQLAlchemy** for managing users, backed by PostgreSQL. It follows a tutorial-style structure with models, schemas, CRUD helpers, and a database session layer.

## Features
- Create a user (with duplicate login check)
- List users with `skip`/`limit` pagination
- Get a user by ID
- Pydantic request/response schemas
- SQLAlchemy models and CRUD functions
- PostgreSQL database configuration

## Tech Stack
- Python
- FastAPI
- SQLAlchemy
- Pydantic
- PostgreSQL
- Uvicorn

## Project Structure
~~~
aws-tp/
├── __init__.py
├── main.py       # FastAPI app and routes
├── models.py     # SQLAlchemy models
├── schemas.py    # Pydantic schemas
├── crud.py       # Database operations
└── database.py   # Engine, session, Base
~~~

## Getting Started

Update the placeholder `SQLALCHEMY_DATABASE_URL` in `database.py` with your PostgreSQL connection string.

~~~bash
python -m venv .venv
source .venv/bin/activate
pip install fastapi "uvicorn[standard]" sqlalchemy psycopg2-binary pydantic
~~~

Because `main.py` uses package-relative imports, run it as a package (for example, keep the folder named `aws_tp` and run from its parent directory):

~~~bash
uvicorn aws_tp.main:app --reload
~~~

Open http://127.0.0.1:8000/docs for the interactive API documentation.

> **Note:** Password hashing in `crud.py` is a placeholder for learning purposes — replace it with a real hashing algorithm before using in production.

## Author
**Amir El Ouni (AMIROUNI)** — [GitHub](https://github.com/AMIROUNI)
