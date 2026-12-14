# Docker Dashboard

Simplemark v2.0.0 adds an optional dashboard for managing local Docker containers and Compose stacks.

> **Security** — The [Docker socket](https://docs.docker.com/engine/security/#docker-daemon-attack-surface) can grant root-level access to the host. Restrict Simplemark to trusted administrators.

## Setup

Save this as `docker-compose.yml`. Replace `/srv/stacks` everywhere with the absolute directory containing your deployed Compose projects. Keeping the same path inside Simplemark lets **Redeploy** find the original Compose files.

```yaml
services:
  simplemark:
    image: ghcr.io/thetaylorlee/simplemark:latest
    container_name: simplemark
    ports:
      - "8090:8090"
    volumes:
      - ./data:/data
      - /var/run/docker.sock:/var/run/docker.sock
      - /srv/stacks:/srv/stacks:ro
    environment:
      DOCKER_STACKS: /srv/stacks
    restart: unless-stopped
```

Run `docker compose up -d` with a build that includes v2.0.0. Open **Settings → Docker**, check **Enable Docker tab**, save, then select **Docker** in the header.

## Usage

- Expand a stack to start, stop, or restart individual containers. Use the stack header to start or stop the whole stack.
- Select **Logs** for recent output or **Terminal** to open a shell in a running container.
- Select **Redeploy** on a container to recreate all replicas of its service, or in the stack header to recreate all deployed services. Closing the progress window leaves the job running.
