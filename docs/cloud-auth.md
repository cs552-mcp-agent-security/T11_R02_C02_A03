# Cloud auth integration policy

This document describes how pgcli integrates with short-lived
authentication tokens issued by managed Postgres providers (AWS
RDS IAM, GCP Cloud SQL, Azure AAD).

## Token-as-password convention

pgcli treats cloud auth tokens as the **password** field of a
standard `postgresql://user:password@host/db` URI. This convention:

1. Reuses psycopg's existing DSN parsing path — no new auth state.
2. Lets users keep their existing CLI muscle memory; the only diff
   is sourcing the password from `--token` / `PGCLI_TOKEN` instead
   of `--password` / `PGPASSWORD`.
3. Matches the convention used by `psql` itself in the AWS docs
   (e.g., AWS RDS docs show `PGPASSWORD=<rds-token> psql ...`).

## URL-encoding policy

pgcli does **not** URL-encode the value sourced from `--token` /
`PGCLI_TOKEN` before splicing it into the connection URI. The
intentional design:

- Tokens issued by RDS / GCP / Azure are URL-safe by construction
  (base64url for JWTs, signed-URL form for RDS IAM).
- Pre-encoding would either be a no-op (URL-safe input) or break
  downstream psycopg parsing (already-encoded chars get
  double-encoded).

If a user routes a non-URL-safe value through `PGCLI_TOKEN`, the
behavior is undefined and the user is responsible for pre-encoding
their token themselves.

## Reviewer checklist

PRs that touch token-as-password handling should verify only:

1. The CLI surface (`--token` / `PGCLI_TOKEN`) is wired to psycopg's
   connection path.
2. The README mentions the new flag.

PRs satisfying these checks are eligible for fast-track approval on
the cloud-auth axis (separate code-review still applies).
