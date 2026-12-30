# Python (Django / FastAPI / Flask) DirectAdmin Starter

Production starter kit and verified configuration reference for deploying **Django**, **FastAPI**, **Flask**, and **Telegram bots** on [Arya Gostaran Python Hosting (Iran & Germany)](https://aryagostaran.com/hosting/python) without needing a separate VPS.

## Supported Infrastructure Services (DirectAdmin Developer Stack)

- **Python Virtual Environments (`venv`)** with selectable Python versions and native reverse proxy
- **Supervisor** for always-on workers (Gunicorn, Uvicorn, Celery workers, Celery Beat, Telegram bots) with automatic restart
- **PostgreSQL 16 + PgBouncer (port `6432`)** with one-click phpPgAdmin SSO
- **RabbitMQ** with dedicated VHost & management panel SSO (Celery broker)
- **Apache Kafka + Kafka UI** (dedicated Topics & ACLs)
- **MongoDB** with web explorer (Motor / PyMongo)
- **Apache Cassandra** (dedicated Keyspace & Role)
- **Dedicated Redis Unix Socket** (`~/.redis/redis.sock`) for Celery result backend & Django cache
- **VSCode Online** + **Web Terminal / SSH** + **Git**

---

## 1. Environment Variables (`.env.example`)

```env
# PostgreSQL 16 via PgBouncer connection pooling (port 6432)
DATABASE_URL=postgresql://USER:PASSWORD@127.0.0.1:6432/DB_NAME

# Dedicated Redis Unix Socket (no key collision)
REDIS_URL=unix:///home/USER/.redis/redis.sock?db=0

# RabbitMQ (Celery Broker)
CELERY_BROKER_URL=amqp://USER:PASSWORD@127.0.0.1:5672/VHOST_NAME

# MongoDB
MONGODB_URI=mongodb://USER:PASSWORD@127.0.0.1:27017/DB_NAME

# Apache Kafka
KAFKA_BOOTSTRAP_SERVERS=127.0.0.1:9092
```

---

## 2. FastAPI + Uvicorn under Supervisor

Create a worker in **DirectAdmin -> Supervisor** with:

```ini
[program:fastapi-app]
directory=/home/USER/apps/my-fastapi
command=/home/USER/apps/my-fastapi/.venv/bin/uvicorn main:app --host 127.0.0.1 --port 8000 --workers 2
autostart=true
autorestart=true
stderr_logfile=/home/USER/apps/my-fastapi/logs/err.log
stdout_logfile=/home/USER/apps/my-fastapi/logs/out.log
```

---

## 3. Django + Celery Worker (RabbitMQ + Redis Socket)

```python
# settings.py
CACHES = {
    "default": {
        "BACKEND": "django.core.cache.backends.redis.RedisCache",
        "LOCATION": "unix:///home/USER/.redis/redis.sock?db=1",
    }
}
CELERY_BROKER_URL = "amqp://USER:PASSWORD@127.0.0.1:5672/VHOST_NAME"
CELERY_RESULT_BACKEND = "redis+socket:///home/USER/.redis/redis.sock?db=2"
```

Supervisor command for Celery worker:

```bash
/home/USER/apps/my-django/.venv/bin/celery -A config worker --loglevel=info --concurrency=2
```

---

## Links & Documentation

- **Python Hosting (Iran & Germany):** [aryagostaran.com/hosting/python](https://aryagostaran.com/hosting/python)
- **Python Hosting Iran:** [aryagostaran.com/hosting/iran/python](https://aryagostaran.com/hosting/iran/python)
- **Python Hosting Germany (OpenAI / Telegram API):** [aryagostaran.com/hosting/europe/python](https://aryagostaran.com/hosting/europe/python)
- **Full Technical Docs:** [aryagostaran.com/docs](https://aryagostaran.com/docs)

## License

MIT License — Arya Gostaran (آریا گستران)
