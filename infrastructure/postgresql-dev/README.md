# Development PostgreSQL

This is a separate PostgreSQL 17 instance for development. It has its own
Docker Compose project, container and persistent volume. The production TLE
database remains in TLE's own Compose project.

Docker publishes the database only on the host's loopback address, port
`55432`. Tailscale Serve forwards the tailnet host's TCP port `5432` to that
loopback port. The current tailnet policy already grants members access to the
host, so this setup needs no policy change. The database still requires its
own password.

## First start

From the repository root:

```bash
install -d -m 0700 .local
openssl rand -base64 48 > .local/postgresql-dev-password
chmod 0600 .local/postgresql-dev-password
docker compose -f infrastructure/postgresql-dev/compose.yml up -d
docker compose -f infrastructure/postgresql-dev/compose.yml ps
sudo tailscale serve --bg --tcp=5432 tcp://127.0.0.1:55432
tailscale serve status
```

Keep `.local/postgresql-dev-password` on the host. It is ignored by Git. The
password initializes the `dev` role on the first start only; replacing the
file later does **not** rotate an existing database password.

Tailscale Serve stores its background configuration in tailscaled, so it
survives a reboot. The Compose service has `restart: unless-stopped`.

## Connect

On a tailnet member device, use the host's MagicDNS name (shown by
`tailscale status`) and port `5432`:

```text
host=<host-tailnet-name> port=5432 dbname=dev user=dev
```

Use the password from `.local/postgresql-dev-password` in the client. For a
local check on the host:

```bash
PGPASSWORD="$(cat .local/postgresql-dev-password)" psql -h 127.0.0.1 -p 55432 -U dev -d dev -c 'SELECT 1'
```

Do not put the password in a connection URL committed to a repository.

## Operate

```bash
docker compose -f infrastructure/postgresql-dev/compose.yml ps
docker compose -f infrastructure/postgresql-dev/compose.yml logs --tail=100 postgres
```

To stop access through the tailnet without stopping the database:

```bash
sudo tailscale serve --tcp=5432 off
```

The named `pgdata` volume persists across Compose restarts and container
recreation. This development data is not covered by a backup in this
repository; export anything that must be retained before removing the volume.
