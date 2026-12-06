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

1. Open **Settings** and review **General**, **Appearance**, **Search**, and **Widgets**.
2. Add bookmarks and folders with the **+** button or a context menu.
3. Configure optional authentication in **Settings → General**.
4. Put the service behind an HTTPS reverse proxy and restrict network access, especially if you configure service credentials.

Login is disabled by default. When enabled, it requires sign-in to access the app's pages and API, protecting service credentials from unauthenticated visitors using the website. It does not encrypt credentials stored in the database or full backups, so protect the host's `./data` directory and backup files separately. Use HTTPS and restrict network access rather than exposing port `8090` directly to the public internet.

For bookmark and dashboard usage, see [Bookmarks and Folders](Bookmarks-and-Folders) and [Dashboard and Widgets](Dashboard-and-Widgets).
