# FastAPI Production-Ready Application

A production-ready FastAPI application with best practices, including async database operations, authentication, testing, Docker support, and CI/CD workflows.

## Features

- ✅ **Modern Python Stack**: FastAPI + SQLAlchemy + Pydantic
- ✅ **Async/Await**: Fully asynchronous application
- ✅ **Database**: SQLAlchemy ORM with async support (PostgreSQL/SQLite)
- ✅ **Authentication**: JWT-based authentication with bcrypt password hashing
- ✅ **Structured Codebase**: Models, schemas, services, and API endpoints organized by concern
- ✅ **Configuration Management**: Environment-based configuration
- ✅ **Logging**: Structured logging with rotation and file output
- ✅ **Error Handling**: Comprehensive error handling and validation
- ✅ **CORS Middleware**: Configurable CORS support
- ✅ **Testing**: Pytest with async support and fixtures
- ✅ **Code Quality**: Black, isort, flake8, mypy
- ✅ **Docker Support**: Multi-stage Dockerfile and docker-compose
- ✅ **CI/CD**: GitHub Actions workflow for automated testing
- ✅ **API Documentation**: Auto-generated Swagger/OpenAPI docs
- ✅ **Health Checks**: Built-in health check endpoint

## Project Structure

```
fast-api/
├── app/
│   ├── api/
│   │   └── v1/
│   │       ├── endpoints/
│   │       │   └── users.py          # User endpoints
│   │       └── __init__.py
│   ├── core/
│   │   ├── config.py                 # Settings management
│   │   ├── logging.py                # Logging configuration
│   │   └── security.py               # Authentication utilities
│   ├── db/
│   │   ├── base.py                   # SQLAlchemy declarative base
│   │   └── database.py               # Database session management
│   ├── models/
│   │   ├── __init__.py
│   │   └── user.py                   # User model
│   ├── schemas/
│   │   ├── __init__.py
│   │   └── user.py                   # User Pydantic schemas
│   ├── services/
│   │   ├── __init__.py
│   │   └── user.py                   # User business logic
│   ├── __init__.py
│   └── main.py                       # Application entry point
├── tests/
│   ├── conftest.py                   # Pytest configuration
│   ├── test_health.py                # Health check tests
│   └── __init__.py
├── .github/
│   └── workflows/
│       └── ci.yml                    # CI/CD pipeline
├── .env.example                      # Environment variables template
├── .gitignore
├── Dockerfile                        # Docker image definition
├── docker-compose.yml                # Docker compose for development
├── requirements.txt                  # Python dependencies
├── pyproject.toml                    # Project metadata and tool config
├── CONTRIBUTING.md                   # Contribution guidelines
└── README.md                         # This file
```

## Quick Start

### Prerequisites

- Python 3.10+
- PostgreSQL (optional, SQLite used by default)
- Docker & Docker Compose (optional)

### Installation

1. **Clone and setup environment:**
   ```bash
   cd fast-api
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment:**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. **Run the application:**
   ```bash
   python app/main.py
   # or
   uvicorn app.main:app --reload
   ```

5. **Access the API:**
   - API: http://localhost:8000
   - Swagger UI: http://localhost:8000/docs
   - ReDoc: http://localhost:8000/redoc
   - Health: http://localhost:8000/health

### Using Docker

```bash
docker-compose up
```

The application will be available at `http://localhost:8000`

## Configuration

Configuration is managed via environment variables in `.env`. See `.env.example` for all available options:

- `APP_NAME`: Application name
- `DEBUG`: Enable debug mode
- `DATABASE_URL`: Database connection URL
- `SECRET_KEY`: JWT secret key (change in production!)
- `CORS_ORIGINS`: Allowed CORS origins

## API Endpoints

### Health Check
```
GET /health
```

### Users
```
POST /api/v1/users           # Create user
GET /api/v1/users/{user_id}  # Get user
PUT /api/v1/users/{user_id}  # Update user
DELETE /api/v1/users/{user_id} # Delete user
```

## Development

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=app --cov-report=html

# Run specific test file
pytest tests/test_health.py -v
```

### Code Quality

```bash
# Format code
black app tests
isort app tests

# Check formatting
black --check app tests

# Lint
flake8 app tests

# Type check
mypy app
```

### Database Migrations

To add migrations with Alembic (not included by default):

```bash
pip install alembic
alembic init alembic
```

See [Alembic documentation](https://alembic.sqlalchemy.org/) for usage.

## Authentication

The application includes JWT-based authentication:

1. **Create a user:**
   ```bash
   curl -X POST "http://localhost:8000/api/v1/users" \
     -H "Content-Type: application/json" \
     -d '{"email":"user@example.com","full_name":"John Doe","password":"password123"}'
   ```

2. **Use the JWT token in headers:**
   ```bash
   curl -H "Authorization: Bearer <token>" http://localhost:8000/api/v1/users/1
   ```

## Production Deployment

### Before deploying:

1. **Change SECRET_KEY**: Generate a strong random key
2. **Update CORS_ORIGINS**: Set to your domain(s)
3. **Use PostgreSQL**: Replace SQLite with PostgreSQL for production
4. **Enable HTTPS**: Use a reverse proxy (nginx, Traefik)
5. **Setup monitoring**: Add APM, logging aggregation
6. **Use Gunicorn**: Instead of Uvicorn for production ASGI server

### Example Gunicorn command:
```bash
pip install gunicorn
gunicorn app.main:app -w 4 -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

## Monitoring & Logging

Logs are written to:
- `stdout`: Console output
- `logs/app.log`: Rotating file logs

Configure logging in `app/core/logging.py`

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

See [LICENSE](LICENSE) file.

## Resources

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [SQLAlchemy Documentation](https://docs.sqlalchemy.org/)
- [Pydantic Documentation](https://docs.pydantic.dev/)
- [Python Async/Await](https://docs.python.org/3/library/asyncio.html)

## Support

For issues or questions, please create an issue in the repository.
