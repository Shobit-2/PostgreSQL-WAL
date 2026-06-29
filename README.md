# PostgreSQL High Availability Architecture on Kubernetes
## Phase 1 — Complete Project Documentation
### WAL Streaming Replication + PgBouncer + PgPool-II on k3s

---

> **Environment:** Ubuntu 26.04 LTS · EC2 t3.small · k3s · PostgreSQL 16
> **Status:** Phase 1 Complete ✅

---

## Architecture

```
[Flask App :30500]
       │
       ▼
[PgPool-II :9999]
  (routes queries)
       │
  ┌────┴────┐
  │         │
  ▼         ▼
[PgBouncer] [PgBouncer]
 Primary     Replica
 :6432       :6432
  │              │
  ▼              ▼
[PostgreSQL] [PostgreSQL]
 Primary      Replica
 :5432   WAL   :5432
   └──────────▶┘
```
---

## Technology Stack

| Technology | Version | Role |
|---|---|---|
| k3s | v1.29 | Lightweight Kubernetes |
| PostgreSQL | 16-alpine | Database engine |
| PgBouncer | 1.25.2 | Connection pooler |
| PgPool-II | 4.4.3 | Query router |
| Flask | 3.x | Web application |

---

## Project Structure

```
pg-ha-project/
└── kubernetes/
    ├── base/
    │   ├── 00-namespace.yaml
    │   ├── 01-secrets.yaml
    │   └── 02-pgbouncer-secret.yaml
    ├── postgres/
    │   ├── 01-postgres-primary-configmap.yaml
    │   ├── 02-postgres-primary-pvc.yaml
    │   ├── 03-postgres-primary-statefulset.yaml
    │   ├── 04-postgres-primary-service.yaml
    │   ├── 05-postgres-replica-pvc.yaml
    │   ├── 06-postgres-replica-configmap.yaml
    │   ├── 07-postgres-replica-statefulset.yaml
    │   └── 08-postgres-replica-service.yaml
    ├── pgbouncer/
    │   ├── 01-pgbouncer-primary-configmap.yaml
    │   ├── 02-pgbouncer-replica-configmap.yaml
    │   ├── 03-pgbouncer-primary-deployment.yaml
    │   ├── 04-pgbouncer-primary-service.yaml
    │   ├── 05-pgbouncer-replica-deployment.yaml
    │   └── 06-pgbouncer-replica-service.yaml
    ├── pgpool/
    │   ├── 01-pgpool-configmap.yaml
    │   ├── 02-pgpool-deployment.yaml
    │   └── 03-pgpool-service.yaml
    └── flask/
        ├── 01-flask-configmap.yaml
        ├── 02-flask-deployment.yaml
        └── 03-flask-service.yaml
```
---

## Components

### 1. PostgreSQL Primary
- Accepts all WRITE operations (INSERT, UPDATE, DELETE)
- WAL streaming enabled (wal_level = replica)
- Streams WAL to Replica in real time
- StatefulSet with PVC (data survives pod restarts)

### 2. PostgreSQL Replica
- Receives WAL stream from Primary continuously
- Serves all READ operations (SELECT)
- Hot standby mode (hot_standby = on)
- Seeded via pg_basebackup on first start
- Read-only (rejects all writes)

### 3. PgBouncer (Primary + Replica)
- Connection pooler in front of each PostgreSQL node
- Transaction pooling mode
- 1000 client connections → 25 real DB connections
- Prevents connection exhaustion under load

### 4. PgPool-II
- Intelligent query router
- SELECT → PgBouncer Replica (2x weight)
- INSERT/UPDATE/DELETE → PgBouncer Primary
- Health checks every 10 seconds
- Triggers failover on primary failure
- Monitors replication lag

### 5. Flask Application
- Connects ONLY to pgpool-svc:9999
- Zero knowledge of primary/replica topology
- DB-routing-agnostic by design
- Exposed via NodePort :30500

---

## Traffic Flow

### Write Flow
curl POST /users

→ Flask

→ PgPool (detects INSERT → routes to node 0)

→ PgBouncer Primary :6432

→ PostgreSQL Primary :5432

→ WAL streamed to Replica automatically

### Read Flow
curl GET /users

→ Flask

→ PgPool (detects SELECT → routes to node 1)

→ PgBouncer Replica :6432

→ PostgreSQL Replica :5432

→ Primary NOT touched
---

## Kubernetes Objects

| Object | Count | Purpose |
|---|---|---|
| Namespace | 1 | Isolation |
| Secrets | 2 | Passwords |
| ConfigMaps | 6 | Configuration files |
| PVCs | 2 | Persistent storage |
| StatefulSets | 2 | PostgreSQL pods |
| Deployments | 4 | PgBouncer, PgPool, Flask |
| Services | 8 | Network endpoints |

---

## Deployment Order

```bash
# 1. Base
kubectl apply -f kubernetes/base/

# 2. PostgreSQL Primary
kubectl apply -f kubernetes/postgres/01-postgres-primary-configmap.yaml
kubectl apply -f kubernetes/postgres/02-postgres-primary-pvc.yaml
kubectl apply -f kubernetes/postgres/04-postgres-primary-service.yaml
kubectl apply -f kubernetes/postgres/03-postgres-primary-statefulset.yaml

# Wait for primary: kubectl get pods -n pg-ha -w
# Then create users manually inside primary pod

# 3. PostgreSQL Replica
kubectl apply -f kubernetes/postgres/05-postgres-replica-pvc.yaml
kubectl apply -f kubernetes/postgres/06-postgres-replica-configmap.yaml
kubectl apply -f kubernetes/postgres/08-postgres-replica-service.yaml
kubectl apply -f kubernetes/postgres/07-postgres-replica-statefulset.yaml

# Wait for replica (pg_basebackup takes 60-90s)

# 4. PgBouncer
kubectl apply -f kubernetes/pgbouncer/

# 5. PgPool
kubectl apply -f kubernetes/pgpool/

# 6. Flask
kubectl apply -f kubernetes/flask/
```

---

## Validation Commands

```bash
# Check all pods
kubectl get pods -n pg-ha

# Check WAL replication
kubectl exec postgres-primary-0 -n pg-ha -- \
  psql -U postgres -c "SELECT client_addr, state, replay_lag FROM pg_stat_replication;"

# Check PgPool nodes
kubectl exec <pgpool-pod> -n pg-ha -- \
  psql -h localhost -p 9999 -U appuser -d appdb -c "SHOW pool_nodes;"

# Test Flask API
curl http://localhost:30500/health
curl http://localhost:30500/users
curl -X POST http://localhost:30500/users \
  -H "Content-Type: application/json" \
  -d '{"name": "John", "email": "john@example.com"}'
```

---

## Verified Results
WAL Replication:

client_addr | state     | replay_lag

10.42.0.14  | streaming | (null = zero lag) ✅
PgPool Nodes:

node 0 | pgbouncer-primary-svc | up | primary ✅

node 1 | pgbouncer-replica-svc | up | standby ✅
Flask API:

GET  /health → {"status":"healthy","db":"connected"} ✅

POST /users  → {"id":1,"name":"John Doe",...}        ✅

GET  /users  → {"count":3,"users":[...]}             ✅
Data Replication:

Written on Primary → instantly readable on Replica   ✅

Replica rejects writes (read-only enforced)          ✅
---

## Issues Fixed During Implementation

| Issue | Cause | Fix |
|---|---|---|
| ImagePullBackOff PgBouncer | Wrong image tag 1.22.0 | Used edoburu/pgbouncer:v1.25.2-p0 |
| ImagePullBackOff PgPool | Wrong image tag 4.5.5 | Used pgpool/pgpool:4.4.3 |
| PgPool crash on start | Image needs env vars not config file | Switched to PGPOOL_PARAMS_* env vars |
| Replica FATAL on start | max_wal_senders=5 < primary(10) | Set replica max_wal_senders=10 |
| Replication connection refused | pg_hba.conf blocked pod IPs | Added host replication 0.0.0.0/0 md5 |

---

## Phase 2 — AWS EKS (Coming Next)

Changes needed to move from k3s to EKS:

| Setting | k3s | EKS |
|---|---|---|
| storageClassName | local-path | gp3 |
| Service type | NodePort | LoadBalancer |
| kubectl config | k3s.yaml | aws eks update-kubeconfig |
| Images | Docker Hub | ECR private registry |

All 20 YAML manifests remain unchanged except the above.

---

## Repository

- **GitHub:** https://github.com/Shobit-2/PostgreSQL-WAL
- **Environment:** EC2 t3.small · k3s · Ubuntu 26.04
- **Phase 1:** Complete ✅
- **Phase 2:** AWS EKS (planned)

