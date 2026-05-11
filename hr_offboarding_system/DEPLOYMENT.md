# Deployment

This is a Django server-rendered app. The HTML templates, static images, and browser scripts already run through the Django server, so there is no separate client build step.

## Render

Use the included `render.yaml` blueprint, or configure a Python web service manually:

- Build command: `bash build.sh`
- Start command: `gunicorn hr_offboarding_system.wsgi:application --bind 0.0.0.0:$PORT`
- Health check path: `/healthz/`
- Python version: read from `.python-version`

Required environment variables:

- `SECRET_KEY`: generate a secure value in Render
- `DEBUG`: `False`
- `DATABASE_URL`: Render PostgreSQL internal connection string
- `ALLOWED_HOSTS`: `.onrender.com` plus any custom domain
- `CSRF_TRUSTED_ORIGINS`: `https://*.onrender.com` plus any custom domain origin

The blueprint also attaches a small persistent disk at `media/` so uploaded resignation letters survive deploys.

After the first deploy, create an admin user from the Render Shell:

```bash
python manage.py createsuperuser
```

## Vercel

Vercel supports Django projects directly when `manage.py` and the WSGI app are present. Add these project environment variables in Vercel:

- `SECRET_KEY`
- `DEBUG=False`
- `DATABASE_URL` pointing to an external PostgreSQL database
- `ALLOWED_HOSTS=.vercel.app`
- `CSRF_TRUSTED_ORIGINS=https://*.vercel.app`

For this HR system, Render is the better default because the app uses a database, sessions, admin pages, and uploaded files.
