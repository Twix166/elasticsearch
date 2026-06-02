# Backlog

Backlog items are grouped by horizon rather than commitment. Promote items into `TODO.md` when they are ready to be actively worked.

## Security and configuration

- Move all credentials and host-specific URLs into `.env` or Docker secrets.
- Add a certificate bootstrap script and renewal notes.
- Add least-privilege users for Kibana and application access instead of using the superuser for everything.

## Operations

- Document backup and restore of data volumes.
- Add memory/heap sizing guidance for small homelab hosts.
- Add upgrade notes and compatibility checks before major version bumps.
