# App Suite: installation

## Requirements

- A server with Docker and Docker Compose.
- A MongoDB database the server can reach (for example MongoDB Atlas, with the server's IP allowed). A Mongo on the same host is not reachable as `localhost` from inside the containers.
- A domain with an HTTPS reverse proxy (nginx example below).
- The registry token you were given.

## Install

1. Put `docker-compose.yml` and `.env.example` in one folder on the server and log in to the registry:
   ```sh
   docker login ghcr.io
   ```
2. Create the settings file and the uploads folder:
   ```sh
   cp .env.example .env
   mkdir -p /srv/suite/uploads && chown 1000:1000 /srv/suite/uploads
   ```
   `chown` may need `sudo`.
3. Edit `.env` and set:

   | Variable | Value |
   | --- | --- |
   | `MONGODB_URI` | Your MongoDB connection string |
   | `APP_URL` | The public https address of the app, no trailing slash (e.g. `https://suite.example.com`) |
   | `ENCRYPTION_SECRET_KEY` | Generate once with `openssl rand -base64 32`. Never change it later |
   | `UPLOADS_HOST_DIR` | The uploads folder from step 2, as an absolute path |

   `WEB_PORT` (default 4004) is the port the app listens on locally. Leave it unless it is taken.
4. Start:
   ```sh
   docker compose up -d
   ```
5. Check: `docker compose ps` shows `api` and `web` running. Then open `APP_URL`. Errors are in `docker compose logs api`. A missing `.env` value is reported when you run step 4.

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

The release version is set in `docker-compose.yml`. Download the latest file, add any new variable from `.env.example` to your `.env`, then:

```sh
curl -fsSL -o docker-compose.yml https://raw.githubusercontent.com/ditinexhosting/app-enterprise/main/docker-compose.yml
docker compose pull && docker compose up -d
```

To roll back, download the file of the previous release tag (for example `.../app-enterprise/v1.0.0/docker-compose.yml`) and run the same commands. Uploads and database are not changed.

## Back up

The uploads folder, your database and `ENCRYPTION_SECRET_KEY`. Without the key, stored credentials cannot be decrypted.
