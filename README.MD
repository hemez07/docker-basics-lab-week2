# Week 2 – Docker Basics Lab: Containers, Volumes & Networking

## Objectives

- Minimal FastAPI API containerized with a slim, non-root Dockerfile.
- Two-service stack (API + Postgres) via Docker Compose on a private network.
- Named volume persistence across restarts.
- Observability: `/health` endpoint + structured JSON logs.
- Horizontal scaling demo with multiple API replicas.
- Reflection on GitHub Copilot.

---

## 🔧 Tools & Versions

- Python 3.11
- FastAPI 0.115.0
- Uvicorn 0.30.6
- Postgres 16
- Docker Desktop 28.x
- Docker Compose v2

---

## 🚀 Build & Run

```bash
# build & start containers
docker compose up -d

# check health endpoint
curl -s http://localhost:8000/health

# follow logs
docker compose logs -f api

💾 Persistence Demo
# create table + insert data
docker exec -it $(docker ps -qf "name=_db_") \
  psql -U app -d appdb -c "CREATE TABLE notes(id SERIAL PRIMARY KEY, msg TEXT);"

docker exec -it $(docker ps -qf "name=_db_") \
  psql -U app -d appdb -c "INSERT INTO notes(msg) VALUES ('hello volume');"

# restart db
docker compose restart db

# confirm data persisted
docker exec -it $(docker ps -qf "name=_db_") \
  psql -U app -d appdb -c "SELECT * FROM notes;"

📈 Scale
docker compose up -d --scale api=3
docker compose ps


Notes:

API is stateless, so scaling works fine.

Postgres is single-instance; connection pooling becomes a bottleneck in real-world scaling.

👀 Observability

/health returns { "status": "ok" }

Logs are JSON-like structured messages:

{"event":"health","ok":true}
