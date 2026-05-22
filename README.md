# Zeppelin Repo

This repository runs Apache Zeppelin 0.12.0 with Docker Compose.

## Start Zeppelin

```bash
docker compose up -d
```

Then open http://localhost:8080.

## Stop Zeppelin

```bash
docker compose down
```

## Persisted paths

- `logs/` stores Zeppelin server logs.
- `notebook/` stores notes and notebook metadata. Committed `.zpln` files are mounted into Zeppelin when someone runs Docker Compose.

## Manual equivalent

The Compose service is equivalent to:

```bash
docker run -p 8080:8080 --rm --name zeppelin \
  -e ZEPPELIN_IN_DOCKER=true \
  -e ZEPPELIN_LOG_DIR=/logs \
  -e ZEPPELIN_NOTEBOOK_DIR=/notebook \
  -v $PWD/logs:/logs \
  -v $PWD/notebook:/notebook \
  apache/zeppelin:0.12.0
```
