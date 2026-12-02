# Containerizing Python Applications with Docker

Docker removes "it works on my machine" problems. Every service I deploy now ships as a container image.

## A production-ready Dockerfile for FastAPI

~~~dockerfile
# ---- Build stage ----
FROM python:3.12-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# ---- Runtime stage ----
FROM python:3.12-slim
WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
COPY --from=builder /install /usr/local
COPY . .
RUN useradd --create-home appuser
USER appuser
EXPOSE 8000
CMD ["gunicorn", "app.main:app", "-k", "uvicorn.workers.UvicornWorker", "-b", "0.0.0.0:8000", "-w", "4"]
~~~

### Why it's built this way

| Choice | Benefit |
|--------|---------|
| Multi-stage build | Smaller final image |
| slim base image | Fewer vulnerabilities, faster pulls |
| Copy requirements first | Better layer caching |
| Non-root user | Safer containers |
| PYTHONUNBUFFERED | Logs appear immediately |

## .dockerignore

~~~text
.git
__pycache__/
*.pyc
.venv/
.env
tests/
~~~

## Local stack with Docker Compose

~~~yaml
services:
  api:
    build: .
    ports: ["8000:8000"]
    env_file: .env
    depends_on: [db, redis]
  worker:
    build: .
    command: celery -A app.worker worker --loglevel=info
    depends_on: [redis]
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: example
    volumes: ["pgdata:/var/lib/postgresql/data"]
  redis:
    image: redis:7
volumes:
  pgdata:
~~~

One command — docker compose up — starts the API, worker, database, and cache.

## Useful commands

~~~bash
docker build -t my-api:1.0 .
docker run -p 8000:8000 --env-file .env my-api:1.0
docker logs -f <container>
docker exec -it <container> sh
~~~

## Tips

- Never bake secrets into images — pass them as environment variables
- Tag images with the git commit SHA for traceability
- Add a HEALTHCHECK or a /health endpoint

---
*Part of my [Backend Engineering Notes](./README.md) series.*
