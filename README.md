# Patroni Single Helm Chart

Kubernetes Helm chart for deploying a single Patroni cluster with PostgreSQL high availability and Consul integration.

[toc]

## 📦 Chart Details

- **App Version**: 0.1.0 (Based on patroni image)
- **Type**: StatefulSet-based deployment
- **Database**: PostgreSQL with Patroni HA
- **Service Discovery**: Consul integration

## ☣️ Important

- **Only one instance per release.**
- **Support only consul DCS.**

## 🚀 Prerequisites

- Kubernetes 1.19+
- Helm 3.2.0+
- PV provisioner support in cluster
- Consul cluster (for service discovery)
- Cilium CNI (for LoadBalancer IPAM)

## 📁 Chart Structure

```
charts/patroni-single/
├── Chart.yaml
├── values.yaml
├── templates/
│   ├── _helpers.tpl
│   ├── cm-consul.yaml
│   ├── cm-patroni.yaml
│   ├── job-migrations.yaml
│   ├── job-update-config.yaml
│   ├── secrets-consul.yaml
│   ├── secrets-patroni.yaml
│   ├── servicemonitor.yaml
│   ├── sts.yaml
│   └── svc.yaml
└── .helmignore
```

## ⚙️ Configuration

### Main Configuration

| Parameter         | Description                                                  | Default   | Required |
| ----------------- | ------------------------------------------------------------ | --------- | -------- |
| `debug.enabled` | Enable debug mode                                            | `false` | ❌       |
| `replicaCount`  | hardcoded, now only one instance, useless env, only for view | `1`     | ❌       |

### Patroni Configuration

| Parameter                       | Description              | Default                         | Required |
| ------------------------------- | ------------------------ | ------------------------------- | -------- |
| `patroni.image`               | Patroni image repository | `your_patroni_image./patroni` | ✅       |
| `patroni.imageTag`            | Patroni image tag        | `0.1.1`                       | ✅       |
| `patroni.imagePullPolicy`     | Image pull policy        | `"IfNotPresent"`              | ❌       |
| `patroni.clusterName`         | Patroni cluster name     | `"testcluster"`               | ✅       |
| `patroni.nodeName`            | Node name                | `"pg01"`                      | ✅       |
| `patroni.pgPort`              | PostgreSQL port          | `"5432"`                      | ❌       |
| `patroni.patroniPort`         | Patroni API port         | `"8008"`                      | ❌       |
| `patroni.podManagementPolicy` | Pod management policy    | `"Parallel"`                  | ❌       |
| `patroni.updateStrategy`      | Update strategy          | `"RollingUpdate"`             | ❌       |

### Consul Sidecar Configuration

| Parameter                         | Description           | Default                                            |
| --------------------------------- | --------------------- | -------------------------------------------------- |
| `patroni.consul.image`          | Consul image          | `hashicorp/consul`                               |
| `patroni.consul.imageTag`       | Consul image tag      | `1.21`                                           |
| `patroni.consul.consulPort`     | Consul API port       | `"8500"`                                         |
| `patroni.consul.consulSerfPort` | Consul Serf port      | `"8301"`                                         |
| `patroni.consul.secret.encrypt` | Consul encryption key | `"x/GJQL1JWwT+LXAVyds+2Z6G502/2SsdasadSIwykjg="` |

### Consul Config

| Parameter                            | Description           | Default                                  |
| ------------------------------------ | --------------------- | ---------------------------------------- |
| `patroni.consul.config.datacenter` | Consul datacenter     | `"dev"`                                |
| `patroni.consul.config.retry_join` | Consul join addresses | `["10.0.0.1", "10.0.0.2", "10.0.0.3"]` |
| `patroni.consul.config.domain`     | Consul domain         | `"domain.local"`                       |
| `patroni.consul.config.node_name`  | Consul node name      | `"pg1"`                                |
| `patroni.consul.config.log_level`  | Consul log level      | `"INFO"`                               |

### Resources

| Parameter                                    | Description           | Default   |
| -------------------------------------------- | --------------------- | --------- |
| `patroni.resources.requests.cpu`           | CPU request           | `1`     |
| `patroni.resources.requests.memory`        | Memory request        | `1Gi`   |
| `patroni.resources.limits.cpu`             | CPU limit             | `2`     |
| `patroni.resources.limits.memory`          | Memory limit          | `4Gi`   |
| `patroni.consul.resources.requests.cpu`    | Consul CPU request    | `100m`  |
| `patroni.consul.resources.requests.memory` | Consul memory request | `64Mi`  |
| `patroni.consul.resources.limits.cpu`      | Consul CPU limit      | `500m`  |
| `patroni.consul.resources.limits.memory`   | Consul memory limit   | `256Mi` |

### REST API Configuration

| Parameter                                   | Description  | Default                | Required |
| ------------------------------------------- | ------------ | ---------------------- | -------- |
| `patroni.restapi.authentication.user`     | API username | `"patroni-api-user"` | ✅       |
| `patroni.restapi.authentication.password` | API password | `"secret-pass"`      | ✅       |

### Secrets Configuration

| Parameter                                | Description          | Default            | Required |
| ---------------------------------------- | -------------------- | ------------------ | -------- |
| `patroni.secrets.superuser.password`   | Superuser password   | `"passs-su"`     | ✅       |
| `patroni.secrets.replication.password` | Replication password | `"passs-repl"`   | ✅       |
| `patroni.secrets.rewind.password`      | Rewind password      | `"passs-rewind"` | ✅       |

### Storage Configuration

| Parameter                                          | Description   | Default               |
| -------------------------------------------------- | ------------- | --------------------- |
| `patroni.persistentVolumeClaim.enabled`          | Enable PVC    | `true`              |
| `patroni.persistentVolumeClaim.accessModes`      | Access modes  | `["ReadWriteOnce"]` |
| `patroni.persistentVolumeClaim.storage`          | Storage size  | `"25Gi"`            |
| `patroni.persistentVolumeClaim.storageClassName` | Storage class | `""`                |

### LoadBalancer Configuration for cilium

| Parameter                            | Description              | Default                                                                                        |
| ------------------------------------ | ------------------------ | ---------------------------------------------------------------------------------------------- |
| `patroni.LoadBalancer.externalip`  | External IP address      | `"172.16.60.81"`                                                                             |
| `patroni.LoadBalancer.annotations` | LoadBalancer annotations | `{io.cilium/lb-ipam-sharing-cross-namespace: '*', io.cilium/lb-ipam-sharing-key: "patroni"}` |

### Probes Configuration

| Parameter                  | Description                   | Default         |
| -------------------------- | ----------------------------- | --------------- |
| `patroni.livenessProbe`  | Liveness probe configuration  | See values.yaml |
| `patroni.readinessProbe` | Readiness probe configuration | See values.yaml |
| `patroni.startupProbe`   | Startup probe configuration   | See values.yaml |

### Patroni Config

| Parameter                             | Description         | Default        |
| ------------------------------------- | ------------------- | -------------- |
| `patroni.config.namespace`          | Consul namespace    | `"/service"` |
| `patroni.config.watchdog.mode`      | Watchdog mode       | `false`      |
| `patroni.config.tags.nofailover`    | No failover tag     | `false`      |
| `patroni.config.tags.clonefrom`     | Clone from tag      | `false`      |
| `patroni.config.tags.noloadbalance` | No load balance tag | `false`      |
| `patroni.config.tags.nosync`        | No sync tag         | `false`      |
| `patroni.config.log.level`          | Log level           | `"CRITICAL"` |

### PostgreSQL Bootstrap Configuration

| Parameter                                                | Description          | Default        |
| -------------------------------------------------------- | -------------------- | -------------- |
| `patroni.config.bootstrap.dcs.ttl`                     | TTL                  | `20`         |
| `patroni.config.bootstrap.dcs.loop_wait`               | Loop wait            | `4`          |
| `patroni.config.bootstrap.dcs.retry_timeout`           | Retry timeout        | `5`          |
| `patroni.config.bootstrap.dcs.synchronous_mode`        | Sync mode            | `on`         |
| `patroni.config.bootstrap.dcs.synchronous_mode_strict` | Strict sync mode     | `false`      |
| `patroni.config.bootstrap.dcs.synchronous_node_count`  | Sync node count      | `1`          |
| `patroni.config.bootstrap.dcs.member_slots_ttl`        | Member slots TTL     | `5min`       |
| `patroni.config.bootstrap.dcs.maximum_lag_on_syncnode` | Max lag on sync node | `"10485760"` |
| `patroni.config.bootstrap.dcs.maximum_lag_on_failover` | Max lag on failover  | `"10485760"` |

### PostgreSQL Authentication

| Parameter                                                         | Description          | Default                   |
| ----------------------------------------------------------------- | -------------------- | ------------------------- |
| `patroni.config.postgresql.authentication.superuser.username`   | Superuser username   | `"patroni_admin"`       |
| `patroni.config.postgresql.authentication.replication.username` | Replication username | `"patroni_replication"` |
| `patroni.config.postgresql.authentication.rewind.username`      | Rewind username      | `"patroni_rewind"`      |

## 📝 Example Values Files

```yaml
# production-values.yaml

patroni:
  image: your_patroni_registry.local.corp:4567/common/docker/patroni
  imageTag: 0.1.1
  clusterName: "production-db"
  nodeName: "pg-prod-01"
  
  secrets:
    superuser:
      password: "strong-production-password-123"
    replication:
      password: "replication-secure-password"
    rewind:
      password: "rewind-secure-password"
  
  restapi:
    authentication:
      user: "patroni-admin"
      password: "api-secure-password"
  
  resources:
    requests:
      cpu: "2000m"
      memory: "4Gi"
    limits:
      cpu: "4000m"
      memory: "8Gi"
  
  persistentVolumeClaim:
    storage: "100Gi"
    storageClassName: "ssd-fast"

  consul:
    config:
      datacenter: "production"
      retry_join: ["consul-server-1", "consul-server-2", "consul-server-3"]
      domain: "production.local"
```

### Access PostgreSQL

```bash
# Port forward to access PostgreSQL
kubectl port-forward svc/my-patroni-external 5432:5432 -n database

# Connect using psql
psql -h localhost -U patroni_admin -d postgres
```

## 🔧 Management

### Check Cluster Status

```bash
# Exec into pod and check status
kubectl exec -it my-patroni-0 -n database -- patronictl list

# Output example:
+----------+-------------+------------------+--------+---------+----+-----------+
| Cluster  |    Member   |       Host       |  Role  |  State  | TL | Lag in MB |
+----------+-------------+------------------+--------+---------+----+-----------+
| testcluster | my-patroni-0 | 172.16.60.81 | Leader | running |  1 |           |
+----------+-------------+------------------+--------+---------+----+-----------+
```

### Failover Testing

```bash
# Manual failover
kubectl exec -it my-patroni-0 -n database -- patronictl failover

# Switchover
kubectl exec -it my-patroni-0 -n database -- patronictl switchover
```

## 📈 TODO: Monitoring

### Prometheus Metrics

When metrics are enabled, Patroni exposes metrics on port 8008:

```bash
# Check metrics
kubectl port-forward my-patroni-0 8008:8008 -n database
curl http://localhost:8008/metrics
```

### ServiceMonitor Example

```yaml
# Enable ServiceMonitor in values.yaml
patroni:
  metrics:
    enabled: true
    serviceMonitor:
      enabled: true
      interval: 30s
      additionalLabels:
        release: prometheus
```

### PostgreSQL Parameters

```yaml
# Optimized parameters for production
patroni:
  config:
    bootstrap:
      dcs:
        postgresql:
          parameters:
            max_connections: '500'
            shared_buffers: '4GB'
            work_mem: '32MB'
            maintenance_work_mem: '2GB'
            effective_cache_size: '12GB'
            random_page_cost: '1.1'
            effective_io_concurrency: '200'
```

For support and questions:

- Check troubleshooting section
- Review Patroni documentation: https://patroni.readthedocs.io/
- Check Kubernetes logs and events

## 🔗 References

- [Patroni Documentation](https://patroni.readthedocs.io/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Consul Documentation](https://www.consul.io/docs/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
