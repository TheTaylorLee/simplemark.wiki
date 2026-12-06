# Backups and Security

## Persistent data and backups

Simplemark offers bookmark-only and full-application backups:

- **Bookmark HTML:** use **Settings → General → Import / Export bookmarks**. This contains bookmarks and folders only.
- **Full ZIP:** use **Settings → General → Export full backup**. This includes application data, uploaded assets, login settings, and encrypted widget credentials. The ZIP itself is not password-encrypted; keep it private and use a strong login password.

Restore a full ZIP from the same settings page. A current-format backup replaces the instance's login with the username and password used when that backup was made, and signs out existing sessions. Sign in with that backup's credentials after restore. Older backups keep the destination login. Restore replaces application data, so export a fresh backup first.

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

- Login is required. Create credentials on first visit; use a strong, unique password. Login gates access to the app and API.
- The login password is stored as a bcrypt hash. Sensitive widget fields, including service URLs and credentials, are encrypted in the database using a key derived from the login username and password. Changing login credentials requires the current password and a new password; saved fields are re-encrypted and existing sessions are signed out.
- Use HTTPS through a reverse proxy and restrict access with your firewall or private network.
- Protect the `/data` directory and backup files. Widget fields stay encrypted in full backups, but the ZIP archive itself is not encrypted.
- State-changing requests reject cross-origin requests. Configure your reverse proxy to preserve the public `Host` header so legitimate requests pass the origin check.
- Only configure trusted widget endpoints; widget requests are made from the server.

## Authentication Recovery

To recover a forgotten login, run

`docker kill --signal=USR1 simplemark`

then visit the application to set new credentials. **Recovery removes saved protected
widget fields, including service credentials, URLs, headers, and request
bodies**. Only use this as a last resort.

Full backups include the login settings and encrypted widget credentials.
Restoring a new backup replaces the current login with the backup login;
restoring an older backup keeps the current login.