# App Suite: installation

## Requirements

- A server with Docker and Docker Compose.
- A MongoDB database the server can reach (for example MongoDB Atlas, with the server's IP allowed). A Mongo on the same host is not reachable as `localhost` from inside the containers.
- A domain with an HTTPS reverse proxy (nginx example below).
- The registry token you were given (a GitHub personal access token with the `read:packages` scope) and the GitHub username it belongs to.

## Install

1. Install Docker and Docker Compose if the server does not have them (Ubuntu/Debian; see https://docs.docker.com/engine/install/ for other systems):
   ```sh
   curl -fsSL https://get.docker.com | sudo sh
   sudo usermod -aG docker $USER
   ```
   Log out and back in so the group change applies, then check with `docker compose version`.
2. Clone the kit and log in to the registry. The username is your GitHub username and the password is the registry token:
   ```sh
   git clone https://github.com/ditinexhosting/app-enterprise.git
   cd app-enterprise
   echo "<registry-token>" | docker login ghcr.io -u <github-username> --password-stdin
   ```
   If a later pull fails with `unauthorized`, this login is missing or the token's account has no read access to the `suite-api` and `suite-web` packages.
3. Create the settings file and let the app write to the `uploads` folder that came with the clone:
   ```sh
   cp .env.example .env
   sudo chown 1000:1000 uploads
   ```
4. Edit `.env` and set:

   | Variable | Value |
   | --- | --- |
   | `MONGODB_URI` | Your MongoDB connection string |
   | `APP_URL` | The public https address of the app, no trailing slash (e.g. `https://suite.example.com`) |
   | `ENCRYPTION_SECRET_KEY` | Generate once with `openssl rand -base64 32`. Never change it later |
   | `UPLOADS_HOST_DIR` | `./uploads` (the folder in the clone, already set in `.env.example`). Or an absolute path of your own that is writable by uid 1000 |

   `WEB_PORT` (default 4004) is the port the app listens on locally. Leave it unless it is taken.
5. Start:
   ```sh
   docker compose up -d
   ```
6. Check: `docker compose ps` shows `api` and `web` running. Then open `APP_URL`. Errors are in `docker compose logs api`. A missing `.env` value is reported when you run step 5.

## HTTPS (nginx)

Point your domain at the server and proxy it to `WEB_PORT`:

```nginx
server {
    server_name suite.example.com;
    # listen 443 ssl; certificates...

    location / {
        proxy_pass http://127.0.0.1:4004;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        client_max_body_size 10m;
    }
}
```

## Slack (optional)

1. Create a Slack app and add this redirect URL: `<APP_URL>/api/v1/credential-vault/slack/callback`
2. Set `SLACK_CLIENT_ID` and `SLACK_CLIENT_SECRET` in `.env`.
3. For the Slack bot, also set `SLACK_APP_TOKEN` (the `xapp-` token) and start with:
   ```sh
   docker compose --profile bot up -d
   ```
4. After changing `.env`, run `docker compose up -d` again.

## Update

The release version is set in `docker-compose.yml`. Pull the latest kit, add any new variable from `.env.example` to your `.env`, then:

```sh
git pull
docker compose pull && docker compose up -d
```

To roll back, check out the previous release tag (`git checkout v1.0.0`) and run the same `docker compose` commands. Run `git checkout main` before the next update. Uploads and database are not changed.

## Back up

The uploads folder, your database and `ENCRYPTION_SECRET_KEY`. Without the key, stored credentials cannot be decrypted.
