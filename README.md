# MireCloud Home Lab

<div align="center">

![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.36.x-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04_LTS-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-GitOps-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Vault](https://img.shields.io/badge/HashiCorp_Vault-1.20-FFEC6E?style=flat-square&logo=vault&logoColor=black)
![Cilium](https://img.shields.io/badge/Cilium-eBPF-F8C517?style=flat-square&logo=cilium&logoColor=black)
![Keycloak](https://img.shields.io/badge/Keycloak-26.6-4D4D4D?style=flat-square&logo=keycloak&logoColor=white)

**Kubernetes homelab: GitOps with ArgoCD, secrets managed with Vault, SSO with Keycloak, local AI on a GPU node.**

[Articles](#-article-series) · [Architecture](#️-architecture) · [Stack](#-stack) · [Nodes](#-node-topology) · [Deployment](#-deployment-order)

</div>

---

## Overview
![MireCloud architecture: edge, GitOps, applications, observability, nodes and data](Articles/MireCloud-architecture-2026.svg)

MireCloud is a multi-node Kubernetes homelab running across bare-metal and Proxmox-hosted nodes, built with production-oriented practices. Services are deployed declaratively via ArgoCD. Credentials are stored in HashiCorp Vault and synced into the cluster by External Secrets Operator. TLS certificates are issued and renewed automatically. DNS entries for Gateway routes are managed by ExternalDNS.

The lab serves as a hands-on environment for SRE/DevOps workflows, identity federation, observability, GitOps automation, and CKA/CKS preparation.

**Core principles:**
- **Secrets managed with Vault** — manifests reference Vault paths through External Secrets
- **GitOps-native** — services are declared in code, ArgoCD enforces convergence
- **Automation first** — DNS, TLS and secret synchronization

---

## 📖 Article Series

This infrastructure is documented in a technical blog series published on Medium and Google Blogger:

| Part | Title | Status |
|------|-------|--------|
| **1** | [I Was kubectl apply-ing Everything. Here's How I Stopped.](Articles/part-1.md) | ✅ Published |
| **2** | [SSO the Hard Way: Deploying Keycloak on Bare-Metal Kubernetes](Articles/mirecloud-part2-keycloak.md) | ✅ Published |
| **3** | [Integrating Grafana with Keycloak via OIDC](Articles/mirecloud-part3-grafana-oidc.md) | ✅ Published |
| **4** | ExternalDNS — Sync automatique avec BIND via RFC2136 | ✅ Published |
| **5** | GitLab SSO with Keycloak — `discovery: false` and Internal CAs | 🚧 Coming soon |

> *Emmanuel Catin — Senior Platform Engineer · CKA (90%) · CKS in preparation · Montréal, QC*

---

##  Architecture

![MireCloud identity and private AI flow](Articles/MireCloud-oidc-ai-flow-2026.svg)


> This identity diagram predates the December 2026 changes: Open WebUI and the RAG API are no longer deployed, Keycloak runs a single replica, and vLLM serves Qwen3-14B.

The editable diagrams live in [`Articles/MireCloud-architecture-2026.svg`](Articles/MireCloud-architecture-2026.svg) and [`Articles/MireCloud-oidc-ai-flow-2026.svg`](Articles/MireCloud-oidc-ai-flow-2026.svg).

---

##  Node Topology

### Virtualization and GPU layer

| Host | Platform | Hardware role | Key capabilities |
|------|----------|---------------|------------------|
| **Proxmox host** | Proxmox VE 9 | Ryzen 5 7600X + NVIDIA RTX 5060 Ti 16 GB | VM lifecycle, IOMMU and GPU passthrough |
| **node-gpu** | Kubernetes worker VM | Dedicated NVIDIA GPU passthrough | vLLM inference, CUDA workloads and local LLM serving |

### Kubernetes nodes

| Node | IP | Role |
|------|----|------|
| **control** | `192.168.2.75` | Control plane, NFS server for dynamic volumes |
| **node-1** | `192.168.2.215` | Worker |
| **node-2** | `192.168.2.46` | Worker |
| **node-3** | `192.168.2.216` | Worker |
| **node-gpu** | `192.168.2.163` | GPU worker — vLLM and NVIDIA workloads |

### Services outside the cluster

| Host | IP | Role |
|------|----|------|
| **pg** | `192.168.2.164` | PostgreSQL 18 (`postgres.mirecloud.com`) |
| **minio** | `192.168.2.156` | MinIO S3 object storage |
| **dns-one** | `192.168.2.166` | BIND, authoritative for `mirecloud.com` |

**Kubernetes:** v1.34 to v1.36 · **OS:** Ubuntu 24.04 and 26.04 LTS · **LAN:** `192.168.2.0/24`

**LoadBalancer IP pool:** `192.168.2.200–240` (Cilium L2 announcements)

| Service | IP |
|---------|----|
| ArgoCD | `192.168.2.201` |
| Vault UI | `192.168.2.202` |
| Grafana | `192.168.2.203` |
| Keycloak | `192.168.2.205` |
| PgAdmin | `192.168.2.206` |
| MLflow | `192.168.2.207` |
| vLLM | `192.168.2.211` |

---

##  Stack

### Platform & GitOps

| Component | Version | Role |
|-----------|---------|------|
| **Kubernetes** | v1.36.x | Container orchestration |
| **ArgoCD** | Externally managed | GitOps controller — `selfHeal: true`, `prune: true` |
| **Cilium** | Externally managed | CNI, eBPF networking, Gateway API, L2 announcements |

### Secrets & PKI

| Component | Version | Role |
|-----------|---------|------|
| **HashiCorp Vault** | chart 0.31.0 | Secret store — KV v2, single-node Raft storage, Kubernetes auth |
| **External Secrets Operator** | chart 1.2.0 | Vault → K8s Secret sync, `ClusterSecretStore: vault-backend`, refresh 1m |
| **cert-manager** | v1.16.2 | TLS lifecycle — `ClusterIssuer: mirecloud-ca-issuer`, internal CA from Vault |

### Networking & DNS

| Component | Version | Role |
|-----------|---------|------|
| **Cilium Gateway API** | — | L4/L7 ingress, TLS termination, `gatewayClassName: cilium` |
| **ExternalDNS** | chart 1.20.0 | Auto-sync DNS from Gateway HTTPRoutes → BIND via RFC2136/TSIG |
| **BIND** | — | Authoritative DNS server, zone `mirecloud.com` (`dns-one` VM) |

### Identity & SSO

| Component | Version | Role |
|-----------|---------|------|
| **Keycloak** | keycloakx chart 7.2.0 | IdP — realm `mirecloud`, 1 replica, PostgreSQL on the `pg` VM |

### Observability

| Component | Version | Role |
|-----------|---------|------|
| **kube-prometheus-stack** | chart 96.8.1 | Prometheus, Alertmanager and Grafana |
| **OpenTelemetry stack** | chart 0.29.1 | DaemonSet collector — metrics to Prometheus, logs to Loki, traces to Tempo |
| **Loki** | chart 6.49.0 | Log storage, SingleBinary, S3 backend on MinIO |
| **Tempo** | chart 3.2.2 | Trace storage |

### Applications

| Component | Version | Role |
|-----------|---------|------|
| **PostgreSQL** | 18 | Runs on a dedicated VM — databases for Keycloak and MLflow |
| **PgAdmin 4** | chart 1.32.0 | PostgreSQL web UI, admin credentials from Vault |
| **MLflow** | chart 1.8.1 | ML experiment tracking, basic auth, artifacts on MinIO |
| **GitLab Runner** | chart 0.95.0 | CI jobs executed in the cluster |
| **vLLM Production Stack** | chart 0.1.11 / engine 0.11.0 | OpenAI-compatible local inference on `node-gpu` |
| **Huihui-Qwen3-14B-abliterated-v2-AWQ** | AWQ 4-bit | Model served by vLLM, 16384-token context |

### In the repository, not currently deployed

GitLab, n8n, Open WebUI, LibreChat, Ollama, Redis, Reloader, crime-bulletin, and the Tetragon and Loki network policies under `tetragon/` and `cilium/`.

---

##  Repository Structure

```
home_lab/
├── clusters/
│   └── home-lab/               # ArgoCD Application manifests (one per service)
│
├── infrastructure/             # Platform Helm wrapper charts
│   ├── vault/
│   ├── external-secrets/
│   ├── external-secrets-config/    # ClusterSecretStore
│   ├── cert-manager/
│   ├── external-dns/
│   ├── gitlab-runner/
│   ├── reloader/
│   └── monitoring/
│       ├── prometheus-stack/
│       ├── opentelemetry/
│       ├── loki-stack/
│       └── tempo/
│
├── apps/                       # Application charts and manifests
│   ├── keycloak/
│   ├── pgadmin/
│   ├── mlflow/
│   ├── vllm/                   # vLLM Production Stack + Qwen model
│   └── ...                     # GitLab, n8n, Open WebUI, LibreChat, etc.
│
├── cilium/                     # IP pool, L2 policy, network policies
├── tetragon/                   # Runtime security policy example
└── Articles/                   # Published blog content + diagrams
```

Most services follow the same pattern: a thin Helm wrapper chart (`Chart.yaml` + `values.yaml`) declared as an ArgoCD Application, deployed with `git push`.

### Version policy

All Helm dependencies managed by this repository use explicit versions in their wrapper `Chart.yaml` files. ArgoCD and Cilium are currently managed outside this repository, so the README identifies them as externally managed instead of falsely claiming a floating `latest` version. ArgoCD Applications follow the repository branch through `HEAD` or `main`; those Git revisions are separate from application package versions.

---

##  Secrets Pipeline

```
Vault KV v2
    │  (Kubernetes JWT auth, ServiceAccount: external-secrets)
    ▼
External Secrets Operator
    │  ClusterSecretStore: vault-backend
    │  refreshInterval: 1m · creationPolicy: Owner
    ▼
Kubernetes Secrets  ←──  consumed by  ──►  Pods / cert-manager
```

**Vault secret paths:**

| Path | Contents |
|------|----------|
| `secret/keycloak/admin` | Keycloak admin password |
| `secret/keycloak/db` | Keycloak DB password |
| `secret/grafana/sso` | Grafana OIDC client secret |
| `secret/dns/rfc2136` | ExternalDNS TSIG key |
| `secret/gitlab/oidc` | GitLab OmniAuth OIDC config |
| `secret/gitlab/db` | GitLab DB password |
| `secret/mlflow/db` | MLflow DB user and password |
| `secret/mlflow/creds` | MLflow admin user and password |
| `secret/minio/admin` | MinIO credentials used by Loki and MLflow |
| `secret/pgadmin/admin` | PgAdmin admin password |
| `secret/n8n/db` | n8n DB password |
| `mirecloud/ca` | Internal CA keypair (`tls.crt`, `tls.key`) |

---

##  Deployment Order

```
1. vault-app              → Initialize, unseal, configure K8s auth (manual once)
        ↓  (Vault: Healthy)
2. external-secrets-app   → ESO operator + CRDs
        ↓  (ESO: Healthy)
3. external-secrets-config-app  → ClusterSecretStore (STATUS: Valid)
        ↓  (Store: Valid)
4. cert-manager-app       → cert-manager + CA ExternalSecret + ClusterIssuer
        ↓  (Issuer: Ready)
5. keycloak-app           → The pg VM and its DNS record must be up first
6. prometheus-stack-app   → Grafana OIDC connects to Keycloak
7. loki-app / tempo-app / opentelemetry-app → Loki connects to MinIO
8. external-dns-app       → TSIG key from Vault via ESO
9. pgadmin-app / mlflow-app / gitlab-runner-app / vllm-app
```

---

##  Security Posture

| Area | Implementation |
|------|----------------|
| **Secrets** | HashiCorp Vault KV v2, referenced from manifests by path |
| **Secret injection** | ESO `ClusterSecretStore`, refresh every 60s |
| **TLS** | cert-manager + internal CA, auto-renew |
| **DNS updates** | TSIG HMAC-SHA256 authenticated RFC2136 updates only |
| **GitOps drift** | ArgoCD `selfHeal: true` — cluster continuously converges to Git state |
| **OIDC** | Keycloak as central IdP, integrated with Grafana |

---

## 📡 OIDC Integration Map

```
Keycloak (realm: mirecloud)
    │
    └── Grafana     Authorization Code flow + PKCE
                    client secret ← Vault (secret/grafana/sso)
                    role_attribute_path: realm_access.roles → Admin|Viewer
```

---

##  Infrastructure Notes

**Why two ESO Applications?**
The `ClusterSecretStore` CRD is installed by the operator. Bundling both in one Application causes ArgoCD to try creating the store object before the CRD exists. Splitting them ensures the operator is healthy before the configuration is applied.

**`fullnameOverride: "external-secrets"` in ESO values**
Controls the ServiceAccount name. Must exactly match the `bound_service_account_names` in the Vault Kubernetes auth role. A mismatch causes silent 403 failures on every secret sync.

**cert-manager webhook with `hostNetwork: true`**
Required in this bare-metal environment to avoid CNI timing issues during webhook initialization.

**Vault `ignoreDifferences` for MutatingWebhookConfiguration**
The Vault injector regenerates its webhook certificate on every pod restart. Without this block, ArgoCD perpetually shows Vault as `OutOfSync`.

**Keycloak `--proxy-headers=xforwarded` + `KC_PROXY=edge`**
Both flags are required when TLS is terminated at the Cilium Gateway. Without `xforwarded`, Keycloak builds redirect URIs using `http://` instead of `https://`, breaking the OIDC callback flow.

**Local AI serving on the GPU worker**
vLLM runs on `node-gpu` with NVIDIA GPU passthrough from Proxmox. It serves `warshanks/Huihui-Qwen3-14B-abliterated-v2-AWQ` through an OpenAI-compatible API. CUDA JIT caches and model weights persist on PVC storage to avoid recompilation and repeated downloads.

**PostgreSQL outside the cluster**
PostgreSQL runs on its own VM so that databases do not depend on cluster storage or on an ArgoCD prune. Applications reach it through `postgres.mirecloud.com`.

---

##  DNS Zone (`mirecloud.com`)

Records for Gateway HTTPRoutes are managed by ExternalDNS, which sends RFC2136 dynamic updates authenticated with TSIG/HMAC-SHA256 to BIND on `dns-one`. Hosts outside the cluster, such as `postgres`, are added to the zone by hand.

```dns
argocd          A   192.168.2.201
grafana         A   192.168.2.203
keycloak        A   192.168.2.205
pgadmin         A   192.168.2.206
mlflow          A   192.168.2.207
postgres        A   192.168.2.164
```

---

##  Observability

**Metrics:** kube-prometheus-stack scrapes the cluster through ServiceMonitors. Prometheus also accepts OTLP metrics from the collector.

**Logs:** the OpenTelemetry DaemonSet collector ships logs to Loki, which stores them on MinIO.

**Traces:** applications send OTLP traces to the collector, which forwards them to Tempo.

---

## Storage

The NFS server on `control` (`/opt/dynamic-storage`) backs the default `nfs-client` StorageClass. Volumes are archived, not erased, when a claim is deleted. MinIO (`192.168.2.156:9000`) provides S3-compatible object storage for Loki (`chunks`, `ruler`, `admin`) and MLflow (`mlflow`).

---

*MireCloud — My own personal cloud.*  
*[github.com/mirecloud/home_lab](https://github.com/mirecloud/home_lab)*