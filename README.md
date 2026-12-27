# TP DevOps — API Catalogue

![CI](https://github.com/dhiaselmi1/tp-devops/actions/workflows/ci.yml/badge.svg)

API REST (FastAPI + PostgreSQL) servant de fil rouge aux TP CI/CD, Docker et Kubernetes du cours
DevOps. Le compte rendu complet (preuves, captures, réponses) est dans [`RENDU.md`](RENDU.md).

## Lancer le projet

**En local (sans base externe) :**
```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

**Avec Docker Compose (API + PostgreSQL) :**
```bash
docker compose up -d --build
curl http://localhost:8000/produits
```

**Sur Kubernetes (Minikube) :**
```bash
minikube start
minikube image build -t tp-api:1.0 .
kubectl apply -f k8s/deployment.yaml
kubectl get pods
```

## Tests

```bash
pytest tests/ -v --cov=app --cov-report=term-missing
```

## Arborescence

```
app/                 code de l'API (calculs, base de données, routes FastAPI)
tests/               tests unitaires et d'intégration (pytest)
k8s/deployment.yaml  Deployment + Service Kubernetes
docker-compose.yml   API + PostgreSQL pour le TP 2
Dockerfile           image de l'API
.github/workflows/   pipeline CI/CD (ci.yml)
RENDU.md             compte rendu des TP 1, 2 et 3
```
