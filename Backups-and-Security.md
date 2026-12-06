# Backups and Security

## Persistent data and backups

Simplemark offers two kinds of bookmark backup:

- **Bookmark HTML:** use **Settings → General → Import / Export bookmarks**. This contains bookmarks and folders only.
- **Full ZIP:** use **Settings → General → Export full backup**. This includes application data and uploaded assets. Store it securely: configured service credentials are included in plaintext.

Restore a full ZIP from the same settings page. Restore replaces the instance's application data but keeps its current website login settings. This cannot be undone; export a fresh backup before restoring.

The Compose bind mount keeps application state in `./data` on the host:

```text
data/
├── badger/       # bookmarks and settings database
├── backgrounds/  # uploaded page backgrounds
├── favicons/     # bookmark favicons, organized by folder path
├── icons/        # uploaded bookmark and tab icons
├── search-icons/ # cached search-site favicons
└── widget-icons/ # cached themed service icons and shortcut favicons
```

Back up or preserve this directory when migrating hosts or recreating containers.

## Secure the instance

- Enable login under **Settings → General → Authentication** and use a strong password. It blocks unauthenticated access to the app and its API.
- Use HTTPS through a reverse proxy and restrict access with your firewall or private network.
- Service credentials are not encrypted in the database or full backups. Protect the `/data` directory and backup files; website login does not encrypt them.
- Only configure trusted widget endpoints; widget requests are made from the server.

Login is disabled by default. If you are locked out, this command disables authentication and clears its configured username and password hash without deleting bookmarks, widgets, or other settings:

```sh
docker kill --signal=USR1 simplemark
```

After recovery, sign in is no longer required until you configure authentication again.
