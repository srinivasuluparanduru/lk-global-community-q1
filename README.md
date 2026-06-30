# lk-global-community-q1

A Dockerised Python (Flask) web application with a GitHub Actions CI pipeline.

## Endpoints

| Method | Path      | Description        |
|--------|-----------|--------------------|
| GET    | `/`       | Welcome message    |
| GET    | `/health` | Health check       |

## Local development

```bash
pip install -r requirements.txt
python app.py
```

## Run with Docker

```bash
docker build -t lk-global-community .
docker run -p 5000:5000 lk-global-community
```

## Run with Docker Compose

```bash
docker compose up
```

## Tests

```bash
pytest tests/
```

## CI pipeline

The GitHub Actions workflow (`.github/workflows/ci.yml`) runs on every push and pull request to `main`:

1. **test** – installs dependencies and runs `pytest`
2. **docker** – builds the Docker image and smoke-tests the `/health` endpoint