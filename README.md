# horilla-railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/horilla-hr-or-just-updated-open-source-h?referralCode=Z1xivh&utm_medium=integration&utm_source=template&utm_campaign=generic)

**Deploy on Railway:** [Horilla HR template](https://railway.com/deploy/horilla-hr-or-just-updated-open-source-h?referralCode=Z1xivh&utm_medium=integration&utm_source=template&utm_campaign=generic)

Railway wrapper image for [Horilla](https://github.com/horilla-opensource/horilla),
the open-source HR management system (HRMS).

Built from the newest upstream `2.x.y` release tag. A scheduled build (Mondays
03:00 UTC, and on every push to `main`) resolves that tag, passes it to the
Dockerfile as `HORILLA_VERSION`, and publishes the result as the rolling
`ghcr.io/bon5co/horilla-railway:2` (also `:latest`). Pin `:2`, not an exact
release: the image follows the 2.x line and never crosses to 3.x on its own.

## What this image changes

- **The first-run setup routes are blocked.** `POST /initialize-database-user/`
  creates a superuser and logs the caller in, and upstream gates the wizard's
  entry view on `DEBUG` but not that step, so any anonymous caller sending an
  `HX-Request` header can claim a public instance. `railway_guard.py` refuses
  `initialize-database*` and `load-demo-database*` before they reach a view.
- **The administrator is seeded from the environment before the port opens**,
  from `HORILLA_ADMIN_USERNAME` / `HORILLA_ADMIN_PASSWORD` /
  `HORILLA_ADMIN_EMAIL`. The container refuses to boot without them, or with a
  well-known default password, and re-applies the password on every boot — so a
  redeploy is a working password reset, which Horilla otherwise has no
  non-interactive path for. Any other superuser row is deactivated.
- **`MEDIA_ROOT` is `/app/media`**, the volume mount path, so uploaded documents
  and avatars survive a redeploy.
- **Gunicorn with exactly one worker** and threads. Horilla starts APScheduler
  jobs in-process; a second worker runs every scheduled job twice.
- **`$PORT` is honoured**, which is also what makes Railway's healthcheck pass.

## Environment

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | Postgres connection string |
| `SECRET_KEY` | Django secret key (must not be a `django-insecure-` default) |
| `DB_INIT_PASSWORD` | required by Horilla's production gate |
| `DEBUG` | `False` (default baked into the image) |
| `HORILLA_ENV` | `production` (default baked into the image) |
| `ALLOWED_HOSTS` | derived from `RAILWAY_PUBLIC_DOMAIN` when unset; never `*` |
| `CSRF_TRUSTED_ORIGINS` | derived from `RAILWAY_PUBLIC_DOMAIN` when unset |
| `HORILLA_ADMIN_USERNAME` / `HORILLA_ADMIN_PASSWORD` / `HORILLA_ADMIN_EMAIL` | seeded administrator; the username defaults to `admin` in the image |
| `TIME_ZONE` | defaults to `UTC` in the image |
| `GUNICORN_THREADS` | worker threads, default 8 |
