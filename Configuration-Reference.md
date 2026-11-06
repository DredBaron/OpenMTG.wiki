## Environment Variables

These are set before launch and will require a container restart to set changes.

Database backend (PostgreSQL vs SQLite) is chosen by which compose file you run -
`docker-compose.yml` (PostgreSQL, default) or `docker-compose.sqlite.yml` - not by
an environment variable. See the Installation guide. This is a permanent, per-instance
choice: locked in when the first admin account is created, and the app refuses to
start if `DATABASE_URL` later points at a different backend than what was used at setup.

| Variable | Required | Default | Description |
| -------- | -------- | ------- | ----------- |
| POSTGRES_DB | No | `openmtg` | Name of the PostgreSQL database. Only used with `docker-compose.yml`. |
| POSTGRES_USER | No | `openmtg` | PostgreSQL login username. Only used with `docker-compose.yml`. |
| DB_PASSWORD | Yes | `changeme` | Password for the database user. Change before use! Only used with `docker-compose.yml`. |
| JWT_SECRET | Yes | `changeme` | Secret key used to sign authentication tokens. Best to generate with `openssl rand -hex 32`. Changing this invalidates ALL active sessions. |
| DATA_PATH |  No | `./data` | Host path where PostgreSQL stores its data volume. Use an absolute path if you want data outside the project directory. Only used with `docker-compose.yml`. |
| SQLITE_PATH | No | `./sqlite-data` | Host path where the main SQLite database (`openmtg.db`) is stored. Only used with `docker-compose.sqlite.yml`. |
| CONFIG_PATH | No | `./config` | Host path where app config is persisted, including the `db_backend.lock` marker written at first-time setup. |
| UPLOADS_PATH | No | `./uploads` | Host path where card photos are stored. Map this to a volume so photos persist across container restarts. |
| TRADES_PATH | No | `./trades` | Host path where the trades SQLite database (`trades.db`) is stored. Deleting this file removes trade history without affecting card data. |
| TRUSTED_PROXIES | No | *(empty)* | Addresses or networks of your own reverse proxy, comma-separated. Only requests from these may report the client's address in `X-Forwarded-For`. Leave empty if OpenMTG is not behind a reverse proxy. See [Running behind a reverse proxy](#running-behind-a-reverse-proxy). |

>NOTE: `DATA_PATH`/`SQLITE_PATH` (whichever applies), `CONFIG_PATH`, `UPLOADS_PATH`, and `TRADES_PATH` should all be backed up. `DATA_PATH`/`SQLITE_PATH` is the entire card database. `CONFIG_PATH` holds the database backend lock. `UPLOADS_PATH` holds card photos. `TRADES_PATH` holds trade history.

## Running behind a reverse proxy

If OpenMTG sits behind your own reverse proxy (Caddy, Traefik, Nginx Proxy Manager, a Cloudflare Tunnel, ...), every request reaches OpenMTG from the proxy's address. Login lockouts and rate limits are counted per address, so without this setting all of your users share one address: one person's failed logins or imports count against everyone.

Set `TRUSTED_PROXIES` to the address (or network) your proxy connects to OpenMTG from. OpenMTG then uses the client address that proxy reports in the `X-Forwarded-For` header, but only for requests that really come from a listed address. Any client can send that header, so it is ignored from everyone else.

```env
TRUSTED_PROXIES=172.30.0.2
```

- Separate several entries with commas: `TRUSTED_PROXIES=172.30.0.2, 10.8.0.0/24`.
- Single addresses and CIDR networks, IPv4 or IPv6, are accepted. Host names are not.
- OpenMTG refuses to start, and says why, if the value is not valid or would trust every address (`*`, `0.0.0.0/0`, `::/0`).
- Empty (the default): the header is always ignored and the connecting address is used.
- Restart the container after changing it.

Your proxy must send `X-Forwarded-For`. Caddy, Traefik and Nginx Proxy Manager do by default, and Cloudflare adds it for tunnelled requests.

### Finding the proxy's address

What matters is the address OpenMTG sees, which depends on how the proxy reaches it:

| Setup | Address to list |
| ----- | --------------- |
| Proxy in a container on the same Docker network as OpenMTG | That container's address on the network. Give it a fixed address so it doesn't change on restart (see the example in [Installation](Installation#behind-a-reverse-proxy-optional)) |
| Proxy installed on the host, connecting to OpenMTG's published port | The Docker network's gateway, e.g. `docker network inspect openmtg_default --format '{{(index .IPAM.Config 0).Gateway}}'` |
| Cloudflare Tunnel | The address of the `cloudflared` container on OpenMTG's network (or the gateway, if `cloudflared` runs on the host) |
| Proxy on another machine | That machine's LAN address |

If you're not sure, ask OpenMTG what it sees:

```bash
docker exec openmtg tail -n 5 /var/log/nginx/access.log
```

The first field of each line is the address a request came from. Before `TRUSTED_PROXIES` is set, requests made through your proxy show the proxy's address, which is the value to use. After restarting with it set, the same requests show your own address instead, and the container log at startup says `Trusting X-Forwarded-For from: ...`.

> **Caution:** Listing a network trusts every machine or container on it: anything there can claim to be any client. Prefer the proxy's single address. If you list a network, use one that only the proxy and OpenMTG share.

## Docker / Port configuration

The default port for OpenMTG is `8080`, but this is easily changed. The default port looks like this:

```yaml
ports:
  - "8080:80"
```

Here, the '8080' can be changed to any desired port, as long as it is not in use on that machine by another process.

## Admin UI Settings

Only Admins have access to the Settings page within the application. This page allows for changing the Auto-refresh interval of the internal card database and the rate of API calls to [Scryfall](https://scryfall.com/).

Price Refresh will automatically check the 'freshness' of the oldest cards and update them if they exceed the update interval. This interval can be set anywhere by-hour between 1 hour and 7 days. This update check occurs every 30 minutes.

Scryfall recommends no more than 2 request per second. The setting cannot adjusted as to avoid violating Scryfall's [API terms](https://scryfall.com/docs/api).
