# Restaurant Management API

A REST API for a multi-restaurant food-ordering platform, built with **FastAPI** and **PostgreSQL**. The backend handles user authentication, restaurant membership and permissions, menus, order workflows, and delivery-person assignment.

This project focuses on practical backend engineering: relational data modeling, role-based access control, database constraints, migrations, and automated testing.

## Core Features

### Authentication and access control
- User registration and login using phone number or email.
- JWT bearer-token authentication.
- Password hashing with Argon2 via `pwdlib`.
- Role-based access for customers, platform administrators, and restaurant staff.
- Restaurant memberships distinguish owners, managers, and delivery personnel.

### Restaurant administration
- Platform administrators can create restaurants, assign owners, and activate or deactivate restaurants.
- Restaurant data and staff operations are scoped to the relevant restaurant.
- Database constraints enforce one owner per restaurant.
- A delivery person can be assigned to one restaurant at a time; the database enforces this rule.

### Menus and food items
- Restaurant-specific food listings.
- Create, update, and delete food items for authorized restaurant staff.
- Browse active restaurant menus, including search, category, price filtering, and price sorting.

### Orders and delivery
- Customers can create orders and manage order items.
- Order totals are calculated by the backend.
- Restaurant staff can manage orders for their restaurant.
- Delivery personnel can be assigned to orders and access their assigned delivery work.
- Order status transitions are restricted by the actor's role and the order workflow.

## Technology Stack

| Area | Tools |
|---|---|
| Language and API | Python, FastAPI |
| Database | PostgreSQL |
| ORM and migrations | SQLAlchemy, Alembic |
| Validation | Pydantic |
| Authentication | JWT, pwdlib (Argon2) |
| Testing | pytest, HTTPX |
| Code quality | Ruff |
| CI | GitHub Actions |

## Project Structure

```text
restaurant-app/
├── .github/
│   └── workflows/
│       └── ci.yml
├── backend/
│   ├── app/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── database.py
│   │   └── main.py
│   ├── alembic/
│   ├── scripts/
│   ├── tests/
│   └── requirements.txt
├── .env.example
└── README.md
```

## Run Locally

### Prerequisites
- Python 3.10 or newer
- PostgreSQL
- Git

### 1. Clone the repository

```bash
git clone https://github.com/ahlami24/restaurant-app.git
cd restaurant-app
```

### 2. Create and activate a virtual environment

From the repository root:

**Linux / macOS**
```bash
python3 -m venv backend/.venv
source backend/.venv/bin/activate
```

**Windows PowerShell**
```powershell
py -m venv backend/.venv
backend\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r backend/requirements.txt
```

### 4. Configure environment variables

Create a PostgreSQL database, for example:

```sql
CREATE DATABASE restaurant_db;
```

Copy the example environment file:

```bash
cp .env.example .env
```

Edit `.env` and set your PostgreSQL connection string and a strong, randomly generated secret key:

```env
DATABASE_URL=postgresql+psycopg2://USER:PASSWORD@localhost:5432/restaurant_db
SECRET_KEY=your_random_secret_key
```

Do not commit your real `.env` file or expose database credentials and secret keys.

### 5. Apply database migrations

```bash
cd backend
alembic upgrade head
```

### 6. Start the API

```bash
uvicorn app.main:app --reload
```

The API will be available at `http://127.0.0.1:8000`.

Interactive API documentation:
- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

### 7. Create the initial platform administrator

From the `backend/` directory:

```bash
python scripts/create_platform_admin.py
```

Follow the prompts to create the initial platform administrator account.

## Run Tests

From the `backend/` directory, with the required test environment variables configured:

```bash
python -m pytest -q
```

## Code Quality

From the `backend/` directory:

```bash
ruff check .
ruff format --check .
```

## Database Migrations

Alembic manages schema changes.

Apply migrations:

```bash
alembic upgrade head
```

Generate a migration after changing the SQLAlchemy models:

```bash
alembic revision --autogenerate -m "describe the schema change"
```

Review generated migration files before applying them.

## Continuous Integration

The GitHub Actions workflow runs on pull requests targeting `main`. It installs the backend dependencies, runs the test suite, and runs Ruff checks on changed Python files.

## Project Status

This is a backend development project. It is not presented as a deployed production service.

## Repository

[View the source code on GitHub](https://github.com/ahlami24/restaurant-app)
