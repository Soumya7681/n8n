# n8n-stack

Opinionated starter for running n8n behind a reverse proxy (nginx) with Docker Compose.

This repository contains a small stack to run n8n (workflow automation) with a reverse proxy. It intentionally keeps an example `.env.example` (so you can check which environment variables are required) while ignoring real `.env` files via `.gitignore`.

## Repository layout

- `docker-compose.yml` — Docker Compose file that defines the services (n8n, database, nginx, etc.).
- `nginx/default.conf` — Example nginx site config used as the reverse-proxy config.
- `.env.example` — Example environment variable template (currently empty in this repo; copy and populate before use).
- `.gitignore` — Project ignores (added to keep secrets and build artifacts out of git).

## Prerequisites

- Docker (20.10+) and either `docker-compose` or the Docker Compose v2 plugin (`docker compose`).
- Basic familiarity with editing files and environment variables.

Optional but recommended:
- A domain name and DNS configured to point to the host running this stack (for production).
- Certbot / Let's Encrypt if you want automated SSL termination via nginx.

## Quick start (development)

1. Copy the example env file and edit it:

```bash
cp .env.example .env
# Edit .env with your editor, e.g.:
# nano .env
```

Note: `.env.example` in this repository is currently empty. You must inspect `docker-compose.yml` to see which environment variables your stack expects and then add them into `.env`.

2. Start the stack:

```bash
docker-compose up -d
```

or (Compose v2 plugin):

```bash
docker compose up -d
```

3. Check status and logs:

```bash
docker-compose ps
docker-compose logs -f
# Or a service-specific tail, e.g.:
# docker-compose logs -f n8n
```

4. Visit the UI

Open the host/port configured for n8n in `docker-compose.yml`. If the compose file maps a port, you'll see something like:

- If nginx is acting as a reverse proxy, visit the domain/IP configured in `nginx/default.conf`.
- If not, check the `ports:` mapping for the `n8n` service inside `docker-compose.yml` to find which port is exposed.

## Environment variables

Because `.env.example` is empty, there isn't a canonical list in this repo. Typical environment variables you may want to configure for an n8n Docker deployment include (example values only — adapt to your compose file):

```env
# n8n web server
N8N_HOST=example.com
N8N_PORT=5678
N8N_PROTOCOL=https

# Basic auth (optional)
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=changeme

# Database — either a single DATABASE_URL or Postgres envs depending on your compose
# Example for Postgres service in docker-compose:
POSTGRES_USER=n8n
POSTGRES_PASSWORD=verysecure
POSTGRES_DB=n8n
POSTGRES_HOST=postgres
POSTGRES_PORT=5432

# Persistent path for n8n (depends on how the compose file mounts volumes)
N8N_DATA_FOLDER=/home/node/.n8n
```

Important: Always keep real credentials out of git. Use the root `.gitignore` (already added) to prevent committing `.env`.

## Nginx / Reverse proxy

The `nginx/default.conf` file contains the reverse-proxy configuration. Before using it in production:

- Replace any example domain names with your real domain.
- If you want SSL, either add your certificates to the nginx container (via volumes) or configure Certbot to obtain and renew Let's Encrypt certificates and update the nginx config to point to those cert files.

Reload nginx after changes (if using the containerized nginx from compose, you can restart that service):

```bash
docker-compose restart nginx
```

If you're running nginx on the host, reload system nginx:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

## Persistent data and backups

The compose file should mount volumes for the database and n8n data directory. To back up a Postgres volume quickly (example):

```bash
# Create a temporary container to export the DB data (replace <volume> and <target-file> accordingly)
docker run --rm -v <volume>:/var/lib/postgresql/data -v $(pwd):/backup alpine \
  tar czf /backup/postgres-backup.tgz -C /var/lib/postgresql/data .
```

For n8n's internal data (files, credentials stored on disk), ensure that volume is included in backups.

## Common commands

- Start in background: `docker-compose up -d`
- Stop and remove containers: `docker-compose down`
- Recreate a single service: `docker-compose up -d --no-deps --build <service>`
- Follow logs: `docker-compose logs -f <service>`
- Inspect ports: `grep -n "ports:" -n docker-compose.yml -n` (or simply open the file)

## Troubleshooting

- Container won't start: `docker-compose logs <service>` — read errors.
- Port in use: check `ss -tulpn` or `sudo lsof -i :<port>` on host.
- n8n connection to DB fails: double-check DB host, user, password in `.env` and that Postgres container is healthy (`docker-compose ps`).

If you hit an error message, paste the service logs when asking for help. That'll speed up diagnosis.

## Contributing

1. Open an issue describing the change or bug.
2. Make a branch with a descriptive name.
3. Run the stack locally and verify your change.
4. Submit a pull request with a clear description and any relevant logs or screenshots.

## License

This repository doesn't include a license file. If you want to share it publicly, add a `LICENSE` file (for example, MIT) and reference it here.

## Next steps / suggestions

- Populate `.env.example` with the environment variables your Compose file expects and their default/example values.
- Add a short `docker-compose.override.yml` for development convenience.
- Add a small Makefile with shortcuts for common operations (up, down, logs, rebuild).

---

If you want, I can now:

- Inspect `docker-compose.yml` and generate a concrete `.env.example` that matches the actual services and env vars used.
- Add a `Makefile` with shortcuts (`make up`, `make down`, `make logs`).

Tell me which you'd like next and I'll implement it.
