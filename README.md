# LyEve on Render

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/lyeve-labs/lyeve-render)

[LyEve](https://lyeve.com) is a self-hosted headless CMS written in Go. This
repository holds a Render Blueprint that runs it: the engine, LyEve
Console and a Render Postgres database, with the console and both engine
APIs on one HTTPS address.

## What it creates

| Resource | Type | Plan |
|---|---|---|
| `lyeve` | web service, the public address | `0.5c-512mb` |
| `lyeve-engine` | private service, with a 1 GB disk | `0.5c-512mb` |
| `lyeve-console` | private service | `0.5c-512mb` |
| `lyeve-db` | Render Postgres 16, private connections only | `0.1c-256mb` |

All four are paid resources. [Render's pricing](https://render.com/pricing)
lists what each costs.

`lyeve` routes by path: `/api/admin` to the engine's Admin API, the rest of
`/api` and `/.well-known` to its Content API, and every other path to
LyEve Console. The engine keeps its signing key and uploaded media on the
disk. Refresh tokens live in the engine's memory, so after a redeploy each
person signs in again once their access token expires, 15 minutes by
default. The engine runs as root, so it can write to the disk whatever
owner the disk is mounted with.

## Deploy

1. Run `openssl rand -hex 32` and keep the 64 characters it prints.
2. Press **Deploy to Render** above. Render lists the four resources and
   asks for `LYEVE_AUDIT_HMAC_KEY`. Paste the value from step 1. Render
   generates the other secrets.
3. When the four resources are live, open the `lyeve` service's URL. It
   shows the setup page.
4. In the `lyeve-engine` service's logs, search for `setup_token`. Enter
   that token with your email and a password to create the first
   administrator.

`https://<your lyeve URL>/readyz` answers `{"status":"ok", ...}` once the
engine is ready.

## After deploying

- **Your own domain.** Add it to the `lyeve` service. Then set
  `LYEVE_CONSOLE_URL`, `LYEVE_BASE_URL` and `CORS_ORIGINS` on
  `lyeve-engine` to `https://` and the new name.
- **Your sites.** Add each origin that calls the API from a browser to
  `CORS_ORIGINS`, separated by commas.
- **A license key.** Set `LYEVE_LICENSE_KEY` on `lyeve-engine` to turn on
  paid features.
- **Upgrades.** `engine/Dockerfile` and `console/Dockerfile` pin an engine
  and a console release. When this repository moves to newer ones, choose
  **Manual Deploy > Deploy latest commit** on `lyeve-engine` and
  `lyeve-console`. Neither upgrades on its own.

## License

This repository is MIT licensed. The engine and LyEve Console code are MIT
licensed. The plugins in the engine image ship under the
[LyEve Plugin EULA](https://lyeve.com/legal/eula), and 34 of the 53 are free
of charge with no license key. Without a key the install serves one tenant.

The [documentation](https://lyeve.com/docs/) covers configuration, the
production checklist and everything the engine does.
