# redis

Baynaro Redis runtime for cache, rate limits, short-lived tokens, locks, and idempotency keys.

Redis is not the CRM source of truth. Durable business data belongs in PostgreSQL, files in S3-compatible storage, and async workflows in NATS JetStream.

## Runtime

- Image: `redis:8.6.3-alpine`
- Mode: single-node cache
- Persistence: disabled by default
- Kubernetes namespace: `cache`
- Service DNS: `redis.cache.svc.cluster.local:6379`
- Auth: `redis-auth` Secret with `REDIS_PASSWORD`

## Local Run

```bash
cp .env.example .env
docker compose up -d
docker compose exec redis redis-cli -a "$REDIS_PASSWORD" ping
```

## Kubernetes

Create the real Secret outside this repo:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl -n cache create secret generic redis-auth \
  --from-literal=REDIS_PASSWORD="$(openssl rand -hex 32)" \
  --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -k k8s
kubectl -n cache rollout status deployment/redis --timeout=120s
```

`k8s/secret.example.yaml` is documentation only. Do not apply it directly.

## Policy

Use Redis only for data that can be regenerated or safely expired:

- rate-limit counters
- short-lived verification/session cache
- idempotency keys
- distributed locks with TTL
- small read-through caches

Do not use Redis as the only copy of customer, CRM, billing, or audit data.
