# Serving Python Apps in Production with Nginx & Gunicorn

The Django and FastAPI development servers are not built for production. The standard setup is **Nginx → Gunicorn → your app**.

## How the pieces fit

~~~text
Client ──HTTPS──► Nginx ──► Gunicorn (N workers) ──► Django / FastAPI
                   │
                   └── serves /static and /media directly
~~~

- **Nginx**: TLS termination, static files, buffering slow clients, load balancing
- **Gunicorn**: process manager that runs multiple app workers

## Gunicorn configuration

~~~python
# gunicorn.conf.py
import multiprocessing

bind = "127.0.0.1:8000"
workers = multiprocessing.cpu_count() * 2 + 1
timeout = 60
graceful_timeout = 30
accesslog = "-"
errorlog = "-"
~~~

For **Django** (WSGI):

~~~bash
gunicorn myproject.wsgi:application -c gunicorn.conf.py
~~~

For **FastAPI** (ASGI), use Uvicorn workers:

~~~bash
gunicorn app.main:app -k uvicorn.workers.UvicornWorker -c gunicorn.conf.py
~~~

## Nginx configuration

~~~nginx
upstream app_server {
    server 127.0.0.1:8000;
}

server {
    listen 80;
    server_name api.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name api.example.com;

    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    client_max_body_size 20M;

    location /static/ {
        alias /var/www/app/static/;
        expires 30d;
    }

    location / {
        proxy_pass http://app_server;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
    }
}
~~~

## Run Gunicorn as a systemd service

~~~ini
[Unit]
Description=Gunicorn for my app
After=network.target

[Service]
User=appuser
WorkingDirectory=/srv/app
ExecStart=/srv/app/.venv/bin/gunicorn myproject.wsgi:application -c gunicorn.conf.py
Restart=always

[Install]
WantedBy=multi-user.target
~~~

## Troubleshooting tips

| Symptom | Likely cause |
|---------|--------------|
| 502 Bad Gateway | Gunicorn not running or wrong upstream port |
| 504 Gateway Timeout | Slow request – move work to Celery or raise timeouts |
| 413 Request Entity Too Large | Increase client_max_body_size |
| Wrong client IPs in logs | Missing X-Forwarded-For headers |

---
*Part of my [Backend Engineering Notes](./README.md) series.*
