# CI/CD Pipelines for Python Apps with GitHub Actions

A good pipeline runs tests on every change and deploys automatically when code is merged. Here's a pipeline I'd use for a FastAPI or Django service.

## Pipeline stages

~~~text
push / PR ──► Lint ──► Test ──► Build image ──► Push to registry ──► Deploy
~~~

## Workflow file

~~~yaml
name: CI/CD

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: postgres
        ports: ["5432:5432"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install -r requirements.txt -r requirements-dev.txt
      - run: ruff check .
      - run: pytest --cov=app --cov-report=term-missing

  build-and-deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_DEPLOY_ROLE }}
          aws-region: ap-south-1
      - uses: aws-actions/amazon-ecr-login@v2
      - run: |
          IMAGE=${{ secrets.ECR_REPO }}:${{ github.sha }}
          docker build -t $IMAGE .
          docker push $IMAGE
      - run: echo "Deploy step - e.g. kubectl set image or ECS update-service"
~~~

## What makes this pipeline solid

| Practice | Why |
|----------|-----|
| Lint + tests on every PR | Bugs caught before review |
| Real Postgres service container | Tests match production |
| pip caching | Faster builds |
| Image tagged with commit SHA | Every deploy is traceable and reversible |
| OIDC role instead of AWS keys | No long-lived secrets in GitHub |
| Deploy only from main | Predictable releases |

## Tips

- Keep pipelines **fast** (under 10 minutes) or developers stop waiting for them
- Add **branch protection**: require CI to pass before merging
- Run database **migrations** as a separate, explicit step
- Notify the team on failed deployments

---
*Part of my [Backend Engineering Notes](./README.md) series.*
