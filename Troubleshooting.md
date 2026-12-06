# Troubleshooting

## The page does not load

- Check that the container is running with `docker compose ps`.
- Review container output with `docker compose logs simplemark`.
- Confirm the host port mapping and reverse-proxy target use port `8090`.
- If saves fail with a cross-origin error behind a proxy, check that it preserves the public `Host` header.

## A widget shows an error

Widget data is fetched by the Simplemark server, not directly by your browser. Confirm that the container can reach the configured service URL and that its API key, username, password, and required permissions are correct.

## Extension sync fails

- Confirm the URL points to the Simplemark site, including the correct scheme and port.
- Use the final canonical URL; the extension aborts if the site or API redirects to another origin.
- Grant the requested site permission in the extension.
- If login is enabled, sign in using the tab opened by the extension and retry.
- Update the server if the extension reports that a sync mode is unsupported.

## Data is missing after an upgrade

Make sure the container still mounts the original host directory at `/data`. Recreating a container without its persistent mount can make the app appear empty.

For login recovery, see [Backups and Security](Backups-and-Security).

## After updating the container

- Clear the browser cache to ensure new settings and features are visible.