# Roadmap

This roadmap describes a practical path from the current repository state toward a more maintainable, reproducible project. Dates are deliberately omitted; sequence matters more than calendar promises.

## Phase 1 - Secret-safe baseline

- Purge hard-coded credentials from active config and rotate exposed values.
- Pin images and add `.env.example` plus README instructions.
- Validate the compose file and startup health checks.

## Phase 2 - Operable single-node stack

- Add cert bootstrap, backup/restore, and upgrade runbooks.
- Introduce non-root application credentials and Kibana service account guidance.
- Document resource sizing and data retention.

## Phase 3 - Optional hardening

- Evaluate whether this remains a single-node lab stack or needs multi-node support.
- Add monitoring/exporter integration if it becomes a durable service.
- Automate periodic backup verification.
