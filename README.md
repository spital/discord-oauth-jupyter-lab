# QGSS26 Discord-gated redirect

A deliberately small proof of concept that shows acceptable-use terms, authenticates with Discord, requires membership in the QGSS26 guild and the exact `Verified` role, then redirects a verified participant to a server-side JupyterLab URL.

This is an authenticated link-delivery service, not a reverse-proxy authorization layer. Once redirected, a participant can see and copy their Jupyter token. Give every participant an isolated instance and token.

## Authorization and privacy

The service requests only Discord OAuth scopes `identify guilds.members.read`. It checks guild ID and requires role ID; role names are never trusted. The first verified account claims an invitation, and the same role check runs again on every later use.

Discord access tokens exist only in memory for the API checks. Authorization codes, OAuth states, complete targets, callback query strings, Jupyter tokens, session cookies, IP addresses, and guild lists are not logged or stored. SQLite stores invitation targets, the claiming Discord ID, the username/display name supplied by Discord, agreement records, and access outcomes. Treat the database and backups as secrets.

## Local development

Python 3.12 or newer is required.

```bash
uv venv
uv pip install -e '.[test]'
uv run pytest
```

Copy `.env.example` to `.env`, fill the Discord values, and generate the session key:

```bash
cp .env.example .env
openssl rand -hex 32
chmod 0600 .env
```

Startup intentionally fails if the Discord client ID, client secret, session secret, HTTPS public origin, or exact callback URI is invalid. Initialize and operate the database with:

```bash
uv run python -m qgss_redirect.admin init-db
uv run python -m qgss_redirect.admin create-invite \
  --target-url 'https://student01.example.net/lab?token=TOKEN'
uv run python -m qgss_redirect.admin list-invites
uv run python -m qgss_redirect.admin disable-invite INVITATION_ID
uv run python -m qgss_redirect.admin enable-invite INVITATION_ID
uv run python -m qgss_redirect.admin reset-claim INVITATION_ID
uv run python -m qgss_redirect.admin delete-invite INVITATION_ID
```

`create-invite` prints only the invitation URL. `list-invites` redacts token-like query parameters and removes URL fragments.

To run without Docker for development, ensure `ALLOWED_HOST` matches the hostname used by the browser and use HTTPS if secure session cookies are enabled:

```bash
uv run uvicorn qgss_redirect.main:app \
  --host 127.0.0.1 --port 8000 --no-access-log
```

Never enable ordinary access logs on the OAuth callback: many servers log query strings containing Discord's code and state.

## Discord Developer Portal

1. Create an application such as `QGSS26 Lab Access` in the Discord Developer Portal.
2. In OAuth2 settings, add exactly `https://qgss26lab.spital.cz/oauth/callback`.
3. Copy the Client ID and Client Secret into the VM's mode-`0600` `.env`.
4. Do not create or install a bot.
5. The application itself constructs authorization requests with only `identify guilds.members.read`.

The user must already be a member of “QGSS26: A Decade on the Cloud” and have completed server verification.

## ARM64 Docker deployment

The image is architecture-neutral and uses the official Python image, which supports ARM64. On the Ubuntu ARM64 VM:

```bash
cp .env.example .env
# Edit .env and chmod 0600 .env
mkdir -p data
sudo chown 10001:10001 data
sudo chmod 0700 data
docker compose build
docker compose run --rm redirect python -m qgss_redirect.admin init-db
docker compose up -d
```
