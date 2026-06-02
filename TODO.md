# TODO

This document captures the current working priorities for this repository. It is intentionally lightweight: keep it updated as work lands, and move completed items into release notes or the README when they become permanent behaviour.

## Immediate priorities

- [ ] Remove the hard-coded Elasticsearch password from `docker-compose.yml` and rotate any password that has ever been committed.
- [ ] Replace the private public-base URL with an environment variable and document the expected `.env` file.
- [ ] Pin Elasticsearch and Kibana image versions instead of using `latest`.
- [ ] Add a README with setup, certificate generation, startup, backup, and teardown steps.
- [ ] Add `.gitignore` rules for local certs, data exports, and environment files.

## Quality checks

- [ ] Run `docker compose config` as a validation step.
- [ ] Document a local health check for Elasticsearch and Kibana over HTTPS.
