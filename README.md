# Deexen Backend API

Deexen is an AI-powered IDE backend designed for robust project management, secure authentication, and seamless AI integration. Built with **FastAPI**, **SQLAlchemy**, and **Authlib**, it provides a scalable foundation for modern web-based development environments.

## 🚀 Key Features

-   **🔐 Secure Authentication**: JWT-based login/registration with encrypted password hashing (Bcrypt).
-   **🌐 OAuth 2.0 Integration**: Out-of-the-box support for **GitHub** and **Google** social logins.
-   **📁 Project & File Management**: High-performance CRUD operations for managing user workspaces, directories, and file trees.
-   **🤖 AI Services**: Integrated AI router for handling specialized development tasks (e.g., code analysis, generation).
-   **🔀 Database Flexibility**: Support for both **SQLite** (development) and **MySQL** (production) via SQLAlchemy ORM.
-   **🛡️ Enterprise Security**: CORS protection, session management for OAuth, and modular security middleware.
-   **📑 Auto-generated Documentation**: Interactive API documentation via Swagger UI.

## 🛠️ Tech Stack

-   **Backend Framework**: [FastAPI](https://fastapi.tiangolo.com/)
-   **ORM**: [SQLAlchemy](https://www.sqlalchemy.org/)
-   **Validation**: [Pydantic](https://docs.pydantic.dev/)
-   **Authentication**: `python-jose`, `passlib[bcrypt]`
-   **OAuth**: `Authlib`
-   **AI Integration**: `google-generativeai` (Gemini API)
-   **Database Drivers**: `mysql-connector-python`
-   **Asynchronous I/O**: `uvicorn`, `httpx`

## 📁 Project Structure

```text
backend/
├── app/
│   ├── models/       # Database entities (User, Project, File)
│   ├── routes/       # API endpoints (Auth, AI, Projects, OAuth)
│   ├── schemas/      # Pydantic data validation models
│   ├── database.py   # Database configuration & session management
│   └── main.py       # FastAPI application entry point
├── tests/            # Automated test suite
├── .env.example      # Template for environment variables
├── requirements.txt  # Project dependencies
└── update_schema.py  # Database migration & schema utility
```

## 📋 Prerequisites

-   Python 3.9+
-   MySQL Instance (Optional, default uses SQLite)
-   GitHub/Google OAuth credentials (for social login)

## 🏗️ Installation & Setup

1. **Clone and navigate**:
    ```bash
    cd backend/backend
    ```

2. **Setup virtual environment**:
    ```bash
    python -m venv .venv
    # Windows:
    .venv\Scripts\activate
    # macOS/Linux:
    source .venv/bin/activate
    ```

3. **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

4. **Environment Configuration**:
    Create a `.env` file from the example:
    ```bash
    cp .env.example .env
    ```
    Configure your `.env` with appropriate keys:
    ```env
    # Security
    SECRET_KEY=your_secret_key
    
    # OAuth Keys
    GITHUB_CLIENT_ID=your_client_id
    GITHUB_CLIENT_SECRET=your_client_secret
    GOOGLE_CLIENT_ID=your_client_id
    GOOGLE_CLIENT_SECRET=your_client_secret

    # URLs
    FRONTEND_URL=http://localhost:5173
    
    # Database URLs
    # SQLite (Default):
    DATABASE_URL=sqlite:///./deexen_demo.db
    # For MySQL:
    # DATABASE_URL=mysql+mysqlconnector://user:pass@localhost/db
    ```

## 🏃 Running the Application

Start the development server with hot-reload enabled:

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

-   **Interactive API Docs**: [http://localhost:8000/docs](http://localhost:8000/docs) (Swagger)
-   **Alternative Docs**: [http://localhost:8000/redoc](http://localhost:8000/redoc) (ReDoc)

## 🛠️ Database Management

To update the database schema or run migrations:

```bash
python update_schema.py
```

## 🧪 Testing

Run the test suite using pytest:

```bash
pytest tests/
```
