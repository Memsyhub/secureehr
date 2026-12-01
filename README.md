# SecureEHR starter (reference implementation)

Django 5.2 + PostgreSQL + HashiCorp Vault Transit. One fictional clinic, ~200 Synthea patients.
**Teaching prototype. Not a certified HIPAA system. Fictional data only.**

## What is here
| Path | Purpose |
|---|---|
| `accounts/` | custom user with role, pure policy (`policy.py`), idle timeout, 2FA wiring (django-two-factor-auth) |
| `crypto/` | Vault HTTP client (AppRole, Transit batch, KV v2) and per-row/per-column context-bound field encryption |
| `patients/` | encrypted patient model, service layer (authorise -> decrypt -> audit), views, Synthea CSV import |
| `audit/` | hash-linked append-only log, Postgres trigger, verification, Vault HMAC checkpoint |
| `alerts/` | six rule functions, de-duplicating engine, admin review page |
| `tests/` | 55 tests: policy matrix, RBAC/IDOR, crypto, audit tamper matrix, alerts, auth/2FA/timeout, Postgres trigger + concurrency |
| `scripts/` | Vault bootstrap/unseal, Locust, backup, restore test, pg_dump ciphertext check |
| `vault/`, `nginx/` | Vault config + two least-privilege policies; optional TLS front end |

## Quick start (Docker)
```
cp .env.example .env            # edit DB_PASSWORD and DJANGO_SECRET_KEY
mkdir -p secrets && touch secrets/app.env secrets/audit.env
docker compose up -d db vault
python scripts/vault_bootstrap.py http://localhost:8200     # writes secrets/*.env
docker compose up -d --build
docker compose exec web python manage.py seed_demo --password 'a-long-lab-passphrase' --out secrets/demo_totp.json
docker compose exec web python manage.py import_synthea /data/csv --limit 200 --assign
```
After a Vault restart it is sealed: `python scripts/vault_unseal.py`.
Add each demo user's TOTP secret (in `secrets/demo_totp.json`) to an authenticator app, or enrol real devices through `/account/two_factor/setup/`.

## Tests
```
pip install -r requirements.txt
pytest                                   # SQLite, fake Vault (fast)
DB_HOST=127.0.0.1 DB_USER=... DB_PASSWORD=... pytest   # also runs Postgres trigger/concurrency tests
```
Unit tests use an in-process fake Vault (AES-GCM with context as AAD, like Transit). `tests/fake_vault_server.py`
exercises the real HTTP client. **Real Vault, Docker Compose, TLS and backup scripts must be tested by you.**

## Known limitations (state these in your report)
- Audit checkpoint protects only up to the last checkpoint; events after it can be rewritten by a DB-level attacker until the next one.
- The app DB role in this lab owns the tables, so it could drop the trigger; production should use a separate owner role.
- First-factor `auth.login` is logged before the TOTP step; failed TOTP attempts are not separately alerted.
- Vault runs without TLS on the private Compose network; the unseal keys sit on the same host in `secrets/`.
- `mrn` is stored in clear (pseudonymous synthetic ID); no search on encrypted fields.
