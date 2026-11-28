# Deployment and Backup Guide

## Local assessment deployment

1. Create a virtual environment and install `requirements.txt`.
2. Set strong `SECRET_KEY` and `ENCRYPTION_KEY` values, plus `DATABASE_URL`, `AUDIT_DATABASE_URL`, and `FLASK_ENV=production`. The app refuses to start without both keys. Existing databases must keep the encryption key they were created with unless a tested key migration is performed. Keep the operational and audit database URLs on separate, access-controlled files.
3. Initialise a database through `scripts/seed.py`.
4. Run using a WSGI server rather than Flask's development server.
5. Place the application behind HTTPS and a reverse proxy.
6. Restrict access to both database files, their containing directories, and migration backups.
7. Configure `RATELIMIT_STORAGE_URI` to a shared store such as Redis when using multiple WSGI workers. The default `memory://` backend is intended for local or single-process assessment use only.

## Key management

Generate `ENCRYPTION_KEY` independently. Do not use the example value or reuse a login password. Keep the key in the host secret manager or protected environment. Back it up in a separate secure location.

## Backup and restore

- Stop the application before copying either SQLite file to maintain consistency.
- Back up the operational and audit databases, and retain encrypted database copies and encryption-key backups in separate locations.
- Test restoration on a non-production host.
- Retain the audit database according to a university-defined policy. Legacy audit migration creates a private backup before removing the old audit table.

## Pre-release checks

- Replace demonstration accounts and credentials.
- Confirm secure cookies and HTTPS.
- Remove debug mode.
- Run all tests.
- Review server logs for exposed secrets.
- Apply operating-system and Python dependency updates.
