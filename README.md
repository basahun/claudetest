# Plane on Docker Swarm

Self-hosted [Plane](https://plane.so) (Kanban boards, issues, docs — Markdown
throughout, multi-user with roles, REST API), deployed as a Docker Swarm
stack behind an existing Traefik instance, served at
**https://projects.dc.basanet.net**.

Manifest is adapted from the official self-host release:
https://github.com/makeplane/plane/releases/download/v1.3.1/docker-compose.yml
— converted to Swarm `deploy:` semantics, with the bundled reverse-proxy
container wired to Traefik via Docker labels instead of publishing its own
ports / doing its own ACME.

## Files

- `plane-stack.yml` — the Swarm stack (services, volumes, Traefik labels)
- `plane.env.example` — template for the variables the stack needs
- `plane.env` — **not committed** (gitignored); holds real secrets

## Before deploying

`plane-stack.yml` assumes:

- An external overlay network (default name `traefik-public`) that your
  Traefik service is already attached to.
- Traefik's HTTPS entrypoint is named `websecure` and its cert resolver is
  named `letsencrypt`.

If any of those three don't match your actual Traefik config, edit
`TRAEFIK_NETWORK` / `TRAEFIK_ENTRYPOINT` / `TRAEFIK_CERTRESOLVER` in
`plane.env` accordingly — check your Traefik static config
(`--entrypoints.*`, `--certificatesresolvers.*`) and
`docker network ls` for the real names before the first deploy.

DNS: point `projects.dc.basanet.net` at your swarm's ingress before
deploying, or Let's Encrypt's HTTP-01 challenge (via Traefik) will fail.

## Deploy

Either:

**Via Arcane (GitOps):** point an Arcane stack at this repo/branch, file
`plane-stack.yml`, and supply the variables from `plane.env` as the stack's
environment in Arcane's UI.

**Via CLI on a swarm manager:**

```bash
scp plane-stack.yml plane.env manager:/opt/plane/
ssh manager
cd /opt/plane
set -a && source plane.env && set +a
docker stack deploy -c plane-stack.yml plane
```

First deploy takes a minute or two — `migrator` runs the DB schema
migration once and exits (`restart_policy: on-failure`), and the other
services start behind it.

Check status:

```bash
docker stack services plane
docker service logs plane_migrator
```

## First run

Visit `https://projects.dc.basanet.net`. Plane's first-run flow lets you
create the initial admin/workspace account directly in the browser — there
is no separate default password to change.

## Notes

- File storage is a bundled MinIO container (`plane-minio`), persisted in
  the `uploads` volume. It is not exposed outside the stack's internal
  network — only reachable by the `api`/`worker`/`proxy` services.
- All stateful data (Postgres, Redis/Valkey, RabbitMQ, MinIO, proxy
  TLS/config) lives in named Docker volumes local to whichever node each
  container lands on. Since every stateful service is pinned to 1 replica
  with no placement constraint, Swarm could reschedule one onto a
  different node after a failure and start it with an empty volume. Pin
  these services to a specific node (`deploy.placement.constraints`) or
  move to a shared/networked volume driver before relying on this in
  production.
- API access for Claude/automation: Plane exposes a REST API
  (`https://projects.dc.basanet.net/api/`) — generate a personal API token
  from workspace settings. No official MCP server ships with Plane yet; the
  REST API is straightforward to wrap in one if needed.
- To upgrade, bump `APP_RELEASE` in `plane.env` to a newer tag from
  https://github.com/makeplane/plane/releases and re-run `docker stack
  deploy`.
