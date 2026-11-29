# Lavalink for Zyn Music (Railway)

Files: `Dockerfile`, `application.yml` (keep both at the top level of the repo).

## Railway
1. New Project -> Deploy from GitHub repo -> choose this repo (Railway builds the Dockerfile).
2. Variables:
   - `LAVALINK_SERVER_PASSWORD` = a long random password
   - `_JAVA_OPTIONS` = `-Xmx1G`   (lower/raise to fit your plan)
3. Do NOT add a public domain. Keep it private.
4. Logs should show: `Lavalink is ready to accept connections.`

## Zyn Bot service (same Railway project)
- `LAVALINK_URI` = `http://<this-service-name>.railway.internal:2333`
- `LAVALINK_PASSWORD` = same password as above
Redeploy the Zyn bot. Dashboard -> Music bots should say "Audio server: Healthy".

## YouTube
Edit `application.yml` and follow the numbered comments (needs the current plugin version).
YouTube often blocks datacenter IPs; SoundCloud and direct links work without it.
