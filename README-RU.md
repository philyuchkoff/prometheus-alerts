> **1,398+ production-ready правил алертинга Prometheus для 120+ сервисов — просто copy-paste YAML**

- [English version](README.md)

Готовые наборы правил Prometheus для разных компонентов. Все файлы `.yml` — валидные правила для подключения через `rule_files`.

### Prometheus
[Prometheus self-monitoring](observability/prometheus.yml)

### Observability
- [Grafana](observability/grafana.yml)
- [Alertmanager](observability/alertmanager.yml)
- [Blackbox Exporter](observability/blackbox.yml)
- [OpenTelemetry Collector](observability/opentelemetry.yml)
- [Tempo](observability/tempo.yml)
- [Mimir](observability/mimir.yml)
- [VictoriaMetrics](observability/victoriametrics.yml)
- [Thanos](observability/thanos.yml)
- [Cortex](observability/cortex.yml)
- [Jaeger](observability/jaeger.yml)
- [Grafana Alloy](observability/grafana-alloy.yml)

### Logging
- [Loki](logging/loki.yml)
- [Promtail](logging/promtail.yml)

### Docker Containers
[cAdvisor](container-runtimes/docker-containers.yml)

### Container runtimes
- [Podman](container-runtimes/podman.yml)
- [containerd](container-runtimes/containerd.yml)

### Databases

- [MySQL](databases/mysql.yml)
- [PostgreSQL](databases/postgresql.yml)
- [Patroni](databases/patroni.yml)
- [PGBouncer](databases/pgbouncer.yml)
- [Redis](databases/redis.yml)
- [Valkey](databases/valkey.yml)
- [DragonflyDB](databases/dragonfly.yml)
- [MongoDB](databases/mongodb.yml)
- [Cassandra](databases/cassandra.yml)
- [ClickHouse](databases/clickhouse.yml)
- [MSSQL](databases/mssql.yml)
- [Memcached](databases/memcached.yml)
- [InfluxDB](databases/influxdb.yml)
- [OpenSearch](databases/opensearch.yml)
- [Solr](databases/solr.yml)
- [Meilisearch](databases/meilisearch.yml)
- [CouchDB](databases/couchdb.yml)
- [Oracle](databases/oracle.yml)
- [CloudNativePG](databases/cloudnativepg.yml)

### Brokers

- [RabbitMQ](brokers/rabbitmq.yml)
- [Zookeeper](brokers/zookeeper.yml)
- [Kafka](brokers/kafka.yml)
- [Elasticsearch](brokers/elasticsearch.yml)
- [NATS](brokers/nats.yml)
- [Pulsar](brokers/pulsar.yml)

### Proxies and load balancers

- [Nginx](proxy/nginx.yml)
- [HAProxy v.2](proxy/haproxy.yml)
- [Traefik](proxy/traefik.yml)
- [Apache](proxy/apache.yml)
- [Caddy](proxy/caddy.yml)
- [Envoy](proxy/envoy.yml)

### Runtimes
- [PHP-FPM](runtimes/php-fpm.yml)
- [JVM](runtimes/jvm.yml)
- [Golang](runtimes/golang.yml)
- [Python](runtimes/python.yml)
- [Ruby](runtimes/ruby.yml)
- [Sidekiq](runtimes/sidekiq.yml)

### Data engineering
- [Apache Flink](runtimes/flink.yml)
- [Apache Spark](runtimes/spark.yml)
- [Apache Hadoop](runtimes/hadoop.yml)

### Orchestrators
- [Kubernetes](orchestrators/k8s.yml)
- [K3s](orchestrators/k3s.yml)
- [Nomad](orchestrators/nomad.yml)
- [Consul](orchestrators/consul.yml)
- [Etcd](orchestrators/etcd.yml)
- [Linkerd](orchestrators/linkerd.yml)
- [Istio](orchestrators/istio.yml)
- [ArgoCD](orchestrators/argocd.yml)
- [Harbor](orchestrators/harbor.yml)
- [Temporal](orchestrators/temporal.yml)
- [Temporal Cloud](observability/temporal-cloud.yml)
- [FluxCD](orchestrators/fluxcd.yml)
- [OpenStack](orchestrators/openstack.yml)
- [OpenEBS](orchestrators/openebs.yml)
- [Cluster Autoscaler](orchestrators/cluster-autoscaler.yml)
- [KEDA](orchestrators/keda.yml)
- [Karpenter](orchestrators/karpenter.yml)

### CI/CD
- [Jenkins](ci-cd/jenkins.yml)
- [GitLab CI](ci-cd/gitlab-ci.yml)
- [GitLab Runner](ci-cd/gitlab-runner.yml)
- [GitHub Runner](ci-cd/github-runner.yml)
- [Spinnaker](ci-cd/spinnaker.yml)

### Host monitoring
- [Node Exporter](host/node-exporter.yml)
- [Windows Exporter](host/windows-exporter.yml)
- [IPMI](host/ipmi.yml)
- [Systemd](host/systemd.yml)
- [Process Exporter](host/process-exporter.yml)
- [S.M.A.R.T](host/smartctl.yml)
- [NVIDIA GPU](host/nvidia-gpu.yml)
- [Netdata](host/netdata.yml)
- [eBPF](host/ebpf.yml)

### Virtualization
- [VMware](virtualization/vmware.yml)
- [Proxmox](virtualization/proxmox.yml)
- [KVM/libvirt](virtualization/kvm.yml)

### Network and security
- [CoreDNS](network/coredns.yml)
- [cert-manager](network/cert-manager.yml)
- [Cilium](network/cilium.yml)
- [WireGuard](network/wireguard.yml)
- [Hashicorp Vault](network/hashicorp-vault.yml)
- [Cloudflare](network/cloudflare.yml)
- [SNMP](network/snmp.yml)
- [Juniper](network/juniper.yml)
- [SpeedTest](network/speedtest.yml)
- [SSL/TLS](network/ssltls.yml)
- [Freeswitch](network/freeswitch.yml)
- [SIP Exporter](network/sip-exporter.yml)

### Storage
- [Ceph](storage/ceph.yml)
- [MinIO](storage/minio.yml)
- [Longhorn](storage/longhorn.yml)
- [Rook](storage/rook.yml)
- [ZFS](storage/zfs.yml)
- [Velero](storage/velero.yml)

### Security
- [Keycloak](security/keycloak.yml)
- [External Secrets Operator](security/external-secrets.yml)
- [Kyverno](security/kyverno.yml)

### Cloud providers
- [AWS CloudWatch](cloud/aws-cloudwatch.yml)
- [Google Cloud Stackdriver](cloud/gcp-stackdriver.yml)
- [Azure](cloud/azure.yml)
- [DigitalOcean](cloud/digitalocean.yml)

### Other
- [APC UPS](other/apc-ups.yml)
- [Graph Node](other/graph-node.yml)
- [LiteLLM](other/litellm.yml)
- [vLLM](other/vllm.yml)

## Как подключить

В конфиге Prometheus добавьте нужные файлы в `rule_files`:

```yaml
rule_files:
  - databases/mysql.yml
  - proxy/haproxy.yml
```

## Релизы

Правила «заморожены» в релизах по версиям. Каждый релиз сопровождается тегом `vX.Y.Z` и описанием в [CHANGELOG.md](CHANGELOG.md). Подключайте пакет правил по тегу для воспроизводимости:

```
https://raw.githubusercontent.com/philyuchkoff/prometheus-alerts/<tag>/databases/mysql.yml
```

Новый релиз создаётся вручную через GitHub Releases или через `git tag vX.Y.Z && git push --tags`.

## CI

Для каждого PR и пуша в `master` запускается проверка всех правил через `promtool check rules` и unit-тесты выражений через `promtool test rules` (см. `.github/workflows/validate.yml`).

## Тесты

Выражения покрыты unit-тестами (формат `promtool test rules`) в каталоге `tests/`:

```
promtool test rules tests/prometheus-test.yml
promtool test rules tests/mysql-test.yml
promtool test rules tests/podman-test.yml
```

Чтобы добиться зелёного CI для нового файла правил, добавьте соответствующий `tests/<name>-test.yml`.

## Авторство

Часть правил адаптирована из [samber/awesome-prometheus-alerts](https://github.com/samber/awesome-prometheus-alerts) (CC BY 4.0):

- [cert-manager](network/cert-manager.yml)
- [Cilium](network/cilium.yml)
- [WireGuard](network/wireguard.yml)
- [Hashicorp Vault](network/hashicorp-vault.yml)
- [Cloudflare](network/cloudflare.yml)
- [SNMP](network/snmp.yml)
- [Juniper](network/juniper.yml)
- [SpeedTest](network/speedtest.yml)
- [NATS](brokers/nats.yml)
- [OpenSearch](databases/opensearch.yml)
- [Solr](databases/solr.yml)
- [Meilisearch](databases/meilisearch.yml)
- [CouchDB](databases/couchdb.yml)
- [Oracle](databases/oracle.yml)
- [Apache](proxy/apache.yml)
- [Caddy](proxy/caddy.yml)
- [Envoy](proxy/envoy.yml)
- [Apache Flink](runtimes/flink.yml)
- [Apache Spark](runtimes/spark.yml)
- [Apache Hadoop](runtimes/hadoop.yml)
- [Cortex](observability/cortex.yml)
- [Jaeger](observability/jaeger.yml)
- [Grafana Alloy](observability/grafana-alloy.yml)
- [FluxCD](orchestrators/fluxcd.yml)
- [OpenStack](orchestrators/openstack.yml)
- [OpenEBS](orchestrators/openebs.yml)
- [Nomad exporter](orchestrators/nomad.yml)
- [GitLab CI](ci-cd/gitlab-ci.yml)
- [Mimir](observability/mimir.yml)
- [Thanos](observability/thanos.yml)
- [HAProxy](proxy/haproxy.yml)
- [Cassandra](databases/cassandra.yml)
- [ClickHouse](databases/clickhouse.yml)
- [IPMI](host/ipmi.yml)
- [Systemd](host/systemd.yml)
- [Process Exporter](host/process-exporter.yml)
- [S.M.A.R.T](host/smartctl.yml)
- [NVIDIA GPU](host/nvidia-gpu.yml)
- [Netdata](host/netdata.yml)
- [eBPF](host/ebpf.yml)
- [CloudNativePG](databases/cloudnativepg.yml)
- [Pulsar](brokers/pulsar.yml)
- [Golang](runtimes/golang.yml)
- [Python](runtimes/python.yml)
- [Ruby](runtimes/ruby.yml)
- [Cluster Autoscaler](orchestrators/cluster-autoscaler.yml)
- [KEDA](orchestrators/keda.yml)
- [Karpenter](orchestrators/karpenter.yml)
- [Spinnaker](ci-cd/spinnaker.yml)
- [Freeswitch](network/freeswitch.yml)
- [SIP Exporter](network/sip-exporter.yml)
- [External Secrets Operator](security/external-secrets.yml)
- [Kyverno](security/kyverno.yml)
- [ZFS](storage/zfs.yml)
- [Velero](storage/velero.yml)
- [AWS CloudWatch](cloud/aws-cloudwatch.yml)
- [Google Cloud Stackdriver](cloud/gcp-stackdriver.yml)
- [Azure](cloud/azure.yml)
- [DigitalOcean](cloud/digitalocean.yml)
- [APC UPS](other/apc-ups.yml)
- [Graph Node](other/graph-node.yml)
- [LiteLLM](other/litellm.yml)
- [vLLM](other/vllm.yml)

В каждом из этих файлов также есть заголовок с указанием исходного источника.

## Лицензия

Распространяется под [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0). 