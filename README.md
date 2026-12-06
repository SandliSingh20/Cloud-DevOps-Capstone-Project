# TaskFlow: Cloud & DevOps Capstone

A containerized task manager with login, deployed to the cloud through an automated CI/CD pipeline and monitored with Prometheus and Grafana.

**Live site:** `https://YOUR-LIVE-URL`
**Grafana:** `http://YOUR-LIVE-URL:3001`

## Features
- Sign up / log in (Supabase Auth)
- Add, complete and delete tasks (REST API, per-user data)
- `/health` endpoint and `/metrics` endpoint for monitoring
- Automated test → build → push → deploy on every push to `main`

## Tech stack
| Area | Tool |
|---|---|
| App | Node.js, Express, vanilla HTML/JS |
| Managed DB + Auth | Supabase (Postgres) |
| Containers | Docker, Docker Compose |
| CI/CD | GitHub Actions, Docker Hub |
| Cloud | AWS EC2 (Ubuntu) |
| Monitoring | Prometheus, Grafana, UptimeRobot |

## Architecture
See [docs/architecture.md](docs/architecture.md). Add your exported image here: `![Architecture](docs/architecture.png)`

## Run locally
```bash
git clone https://github.com/YOUR-USER/taskflow-devops-capstone.git
cd taskflow-devops-capstone
cp .env.example .env        # fill in Supabase values
docker compose up --build
```
- App: http://localhost:3000
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3001 (admin / admin)

Run tests without Docker: `npm ci && npm test`

## Database setup
Run `db/schema.sql` in the Supabase SQL editor.

## API
| Method | Route | Auth | Description |
|---|---|---|---|
| GET | `/health` | no | Health check |
| GET | `/metrics` | no | Prometheus metrics |
| GET | `/api/tasks` | yes | List my tasks |
| POST | `/api/tasks` | yes | Create `{ "title": "..." }` |
| PUT | `/api/tasks/:id` | yes | Update `{ "done": true }` |
| DELETE | `/api/tasks/:id` | yes | Delete |

## CI/CD pipeline
`.github/workflows/ci-cd.yml`:
1. **test**: install deps, run Jest tests (on every push and PR)
2. **build-push**: build the Docker image and push to Docker Hub (main only)
3. **deploy**: SSH into EC2, pull the new image, `docker compose up -d`

Required GitHub secrets: `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `SERVER_IP`, `SSH_KEY`.

![CI/CD](docs/pipeline.png)

## Deploy to AWS EC2
1. Launch a `t2.micro`/`t3.micro` Ubuntu instance. Open ports 22, 3000, 3001, 9090 (and 80/443 if using a domain).
2. SSH in and run `bash deploy/ec2-setup.sh https://github.com/YOUR-USER/taskflow-devops-capstone.git`
3. Edit `~/taskflow/.env`, set `DOCKER_IMAGE=yourdockerhubname/taskflow:latest`.
4. `cd ~/taskflow && docker compose up -d`

## Monitoring
- Prometheus scrapes `api:3000/metrics` every 15 s
- Grafana has Prometheus pre-configured; panel queries are in `monitoring/grafana-queries.md`
- UptimeRobot pings `/health` and emails on downtime

![Grafana](docs/grafana.png)

## Environment variables
See `.env.example`. Real secrets are never committed.
