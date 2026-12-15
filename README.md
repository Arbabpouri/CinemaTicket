# CinemaTicket

🎬 A starter Cinema Ticketing System backend built with **FastAPI** and **SQLAlchemy**.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-D71F00?logo=sqlalchemy&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

## Features

- **FastAPI Application**: Modular FastAPI setup with router registration (`app/settings/config.py`) and interactive OpenAPI/Swagger documentation.
- **User API Scaffold**: `POST /api/v1/users/` endpoint with Pydantic request/response schemas (`UserBase`, `UserIn`, `UserOut`).
- **Database Integration**: SQLAlchemy 2.0 `DeclarativeBase` setup with SQLite (`sqlite:///./database.db`), session management via `SessionLocal`, and a `get_db` dependency.
- **User Model**: SQLAlchemy `User` model mapped to the `users` table.

## Tech Stack

- **Framework**: [FastAPI](https://fastapi.tiangolo.com/)
- **ASGI Server**: [Uvicorn](https://www.uvicorn.org/)
- **ORM**: [SQLAlchemy](https://www.sqlalchemy.org/) (2.0 `DeclarativeBase` & `Mapped` columns)
- **Validation**: [Pydantic](https://docs.pydantic.dev/)
- **Database**: SQLite (default, with PostgreSQL connection string template in `database.py`)

## Project Structure

```text
CinemaTicket/
├── README.md
└── app/
    ├── main.py                  # Uvicorn entrypoint (runs main:app on 0.0.0.0:8000)
    ├── models/
    │   ├── __init__.py
    │   └── user.py              # SQLAlchemy User model (table: users)
    ├── routers/
    │   ├── __init__.py
    │   └── user.py              # User API router (POST /api/v1/users/)
    ├── schemas/
    │   ├── __init__.py
    │   └── user.py              # Pydantic schemas (UserBase, UserIn, UserOut)
    ├── settings/
    │   ├── __init__.py
    │   ├── config.py            # FastAPI app instance & router registration
    │   └── database.py          # SQLAlchemy engine, SessionLocal, and Base
    └── utils/
        ├── __init__.py
        └── dependencies.py      # get_db session dependency
```

## Getting Started

### Prerequisites

- Python 3.10+

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Arbabpouri/CinemaTicket.git
   cd CinemaTicket
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

3. Install the required packages:

   ```bash
   pip install fastapi uvicorn sqlalchemy pydantic
   ```

## Configuration

Database settings are defined in `app/settings/database.py`:

| Setting | Default Value | Description |
| :--- | :--- | :--- |
| `SQLALCHEMY_DATABASE_URL` | `sqlite:///./database.db` | SQLAlchemy database connection URL (PostgreSQL example commented out in `database.py`) |

## Usage

Because `app/main.py` uses module imports relative to `app/` (`settings`, `routers`, `schemas`, `utils`), run the server from inside the `app` directory:

```bash
cd app
python main.py
```

The API will be available at `http://localhost:8000` (bound to `0.0.0.0:8000` with auto-reload enabled).

- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`

### Available Endpoints

| Method | Path | Description |
| :--- | :--- | :--- |
| `POST` | `/api/v1/users/` | Create a user (`201 Created`, accepts `UserIn` JSON body) |
