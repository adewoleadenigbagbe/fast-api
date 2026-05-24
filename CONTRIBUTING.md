# Contributing to FastAPI Application

Thank you for your interest in contributing! Here are some guidelines to follow.

## Development Setup

1. Clone the repository
2. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   pip install -e ".[dev]"
   ```

4. Copy `.env.example` to `.env` and configure as needed:
   ```bash
   cp .env.example .env
   ```

## Running the Application

### Using Python directly:
```bash
python app/main.py
```

### Using Uvicorn:
```bash
uvicorn app.main:app --reload
```

### Using Docker:
```bash
docker-compose up
```

The API will be available at `http://localhost:8000`

## Code Style

This project uses:
- **Black** for code formatting
- **isort** for import sorting
- **flake8** for linting
- **mypy** for type checking

Format your code before committing:
```bash
black app tests
isort app tests
```

Check for issues:
```bash
flake8 app tests
mypy app
```

## Testing

Run tests with:
```bash
pytest
```

Run tests with coverage:
```bash
pytest --cov=app --cov-report=html
```

## Commit Guidelines

- Use clear, descriptive commit messages
- Reference issues when applicable
- Keep commits focused and atomic

## Pull Request Process

1. Create a branch from `develop`
2. Make your changes
3. Add tests for new functionality
4. Run all checks locally
5. Push your branch and create a PR
6. Wait for CI/CD to pass
7. Request review

## Questions?

Feel free to open an issue for any questions or suggestions.
