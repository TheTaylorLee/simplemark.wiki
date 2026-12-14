# Getting Started

## Requirements

- Docker Engine with the Compose plugin.
- A host or server where you can keep Simplemark's persistent `data` directory.

## Deploy

Create a `docker-compose.yml`:

```yaml
services:
  simplemark:
    image: ghcr.io/thetaylorlee/simplemark:latest
    container_name: simplemark
    ports:
      - "8090:8090"
    volumes:
      - ./data:/data
    restart: unless-stopped
```

Start the service and open `http://<server-ip>:8090`:

```sh
docker compose pull
docker compose up -d
```

The app listens on port `8090`. Keep the `./data` mount when upgrading or recreating the container; it stores the database and uploaded or cached assets.

## First steps

1. Visit the app and create a username and password when prompted.
2. Open **Settings** and review **General**, **Appearance**, **Search**, and **Widgets**.
3. Add bookmarks and folders with the **+** button or a context menu.
4. Put the service behind an HTTPS reverse proxy and restrict network access.

Sensitive widget fields, including service credentials and URLs, are encrypted in the database using a key derived from the login credentials. Use a strong, unique password and protect the host's `./data` directory and backups. This encryption does not replace HTTPS: place this service behind an HTTPS reverse proxy, and do not expose port `8090` directly to the public internet.

For bookmark and dashboard usage, see [Bookmarks and Folders](Bookmarks-and-Folders) and [Dashboard and Widgets](Dashboard-and-Widgets).

## Optional Docker management

See [Docker Dashboard](Docker-Dashboard) to enable local container management in v2.0.0. The basic installation above works without access to the Docker socket.
