# Docker Containerization & Orchestration Labs (`gsd`)

![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-Multi--Container-0F172A?style=for-the-badge&logo=docker&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-Flask_%2B_Redis-3776AB?style=for-the-badge&logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-Apache_2.0-22C55E?style=for-the-badge)

A progressive three-stage hands-on Docker engineering lab covering **single-container packaging**, **multi-container Compose networking with Redis**, and **Docker Swarm stack deployment** (originally adapted from the *Getting Started with Docker* training series by [@nigelpoulton](https://github.com/nigelpoulton)).

---

## Lab Progression

```mermaid
flowchart LR
    L1["Lab 1: first-container\nNode.js Express App\nSingle Dockerfile"] --> L2["Lab 2: multi-container\nPython Flask + Redis\nDocker Compose"]
    L2 --> L3["Lab 3: swarm-stack\nReplicated Flask + Redis\nDocker Swarm Stack"]
```

| Stage | Directory | Stack | Concepts Practiced |
| :--- | :--- | :--- | :--- |
| **1. Single Container** | [`first-container/`](first-container/) | Node.js, Express, Handlebars | Writing a `Dockerfile`, building images, port mapping, container lifecycle |
| **2. Multi-Container** | [`multi-container/`](multi-container/) | Python Flask, Redis, Docker Compose | Service discovery over bridge networks, stateful backing services, `docker compose up` |
| **3. Swarm Stack** | [`swarm-stack/`](swarm-stack/) | Python Flask, Redis, Docker Swarm | Declarative stack deployment, container hostname load-balancing verification, service scaling |

---

## Quick Start

### Prerequisites
* [Docker Engine / Docker Desktop](https://docs.docker.com/get-docker/) with Compose v2 enabled.

### Lab 1 — Single Container (Node.js Express)
```bash
cd first-container
docker build -t gsd-first-container .
docker run --rm -p 8080:8080 gsd-first-container
```
Open **http://localhost:8080** in your browser.

### Lab 2 — Multi-Container App (Flask + Redis via Compose)
```bash
cd multi-container
docker compose up --build
```
Refresh the app endpoint to observe live visit counter persistence backed by Redis. Stop with `docker compose down`.

### Lab 3 — Orchestrated Stack (Docker Swarm)
```bash
cd swarm-stack
docker swarm init                          # skip if Swarm is already active
docker stack deploy -c docker-compose.yml gsd-stack
docker service ls
```
Refresh the endpoint to inspect the container hostname serving each request across replicas. Tear down with:
```bash
docker stack rm gsd-stack
```

---

## Attribution & License

* Lab exercises originally derived from the *Getting Started with Docker* course by [@nigelpoulton](https://github.com/nigelpoulton).
* Licensed under the [Apache License 2.0](LICENSE).
