# Percona Everest (OpenEverest) Installation and PostgreSQL Configuration Guide

**Environment:** Windows 11 + PowerShell + Docker Desktop + k3d + Kubernetes + Helm  
**OpenEverest version:** 1.17.1  
**Purpose:** Local database development, testing, monitoring and administration  
**Working directory:** `C:\Kubernetes\databases\precona_everest`

> Percona Everest is now named OpenEverest. This guide uses “OpenEverest” for
> current product commands and UI names. Sections 1–14 cover a local
> development installation. Section 15 is a separate production-oriented VPS
> runbook; do not treat the local k3d setup as production.

---

## 1. Architecture overview

The local environment uses the following architecture:

```text
Windows 11
│
├── PowerShell
│   ├── kubectl
│   ├── Helm
│   └── k3d
│
└── Docker Desktop (Linux containers)
    │
    └── Kubernetes cluster (k3d-openeverest)
        │
        ├── server node
        ├── agent-0
        └── agent-1
            │
            ├── everest-system
            │   ├── OpenEverest Server
            │   └── OpenEverest Operator
            │
            ├── everest
            │   └── Database workloads and operators
            │
            └── PostgreSQL
                ├── PostgreSQL database
                └── PgBouncer connection pool
```

OpenEverest manages database provisioning and operations. Kubernetes runs the database workloads, while Docker Desktop supplies the local container runtime.

## 2. Install prerequisites

Install the following tools:

| Tool | Purpose |
|---|---|
| Docker Desktop | Container runtime |
| kubectl | Kubernetes administration |
| Helm 3 | Kubernetes application installation |
| k3d | Local Kubernetes cluster |

Install and configure these tools before continuing. Use the same Windows
account and PowerShell session for the commands below.

Verify installations:

```powershell
docker version
kubectl version --client
helm version
k3d version
```

Make sure Docker Desktop is running before creating a Kubernetes cluster.

## 3. Create the local Kubernetes cluster

Create a cluster with one server and two agent nodes:

```powershell
k3d cluster create openeverest `
    --agents 2
```

If the cluster already exists, do not create it again.

Check available clusters:

```powershell
k3d cluster list
```

Check the active Kubernetes context:

```powershell
kubectl config current-context
```

Expected context:

```text
k3d-openeverest
```

Check nodes:

```powershell
kubectl get nodes
```

Expected result:

```text
NAME                       STATUS
k3d-openeverest-agent-0    Ready
k3d-openeverest-agent-1    Ready
k3d-openeverest-server-0   Ready
```

All nodes should be Ready.

## 4. Verify persistent storage

OpenEverest requires persistent storage for database workloads.

Run:

```powershell
kubectl get storageclass
```

Look for:

```text
local-path
```

Check the default StorageClass:

```powershell
kubectl get storageclass -o wide
```

If no default StorageClass exists, configure one before provisioning databases.

Do not use temporary container storage for databases that must retain data.

## 5. Add the OpenEverest Helm repository

Add the official repository:

```powershell
helm repo add openeverest https://openeverest.github.io/helm-charts/
```

Update repository metadata:

```powershell
helm repo update
```

List available chart versions:

```powershell
helm search repo openeverest/openeverest --versions
```

The version used in this installation:

```text
1.17.1
```

For repeatable installs, keep the chart version pinned as shown in Step 6.
Before changing the version, review the OpenEverest release notes and
supported Kubernetes versions.

## 6. Install OpenEverest

Install OpenEverest:

```powershell
helm install everest openeverest/openeverest `
    --version 1.17.1 `
    --namespace everest-system `
    --create-namespace
```

Important: `everest-system` is the required namespace for the core installation.
The chart also creates the default `everest` database namespace and installs
the database operators there unless configured otherwise.

Verify the Helm release:

```powershell
helm list -A
```

Check the namespace:

```powershell
kubectl get namespaces
```

Check application pods:

```powershell
kubectl get pods -n everest-system
```

Expected components include:

```text
everest-operator
everest-server
```

Both should reach Running and Ready status.

## 7. Retrieve administrator credentials

The default username is:

```text
admin
```

Retrieve the initial password from Kubernetes:

```powershell
kubectl get secret everest-accounts `
    -n everest-system `
    -o jsonpath="{.data.users\.yaml}" |
    ForEach-Object {
        $yaml = [Text.Encoding]::UTF8.GetString(
            [Convert]::FromBase64String($_)
        )

        ($yaml | Select-String 'passwordHash:').ToString().Trim()
    }
```

The output contains:

```yaml
passwordHash: YOUR_INITIAL_PASSWORD
```

**Important security recommendations:**

- Do not commit the password to Git.
- Do not put it in public documentation.
- Do not share complete database connection strings.
- The initial password is stored in plain text despite the `passwordHash` key.
- Change the initial password immediately after logging in. Follow the
  [official user-management instructions](https://openeverest.io/docs/current/administer/manage_users/);
  use the documented `everestctl` workflow to set a hashed password.
- Store credentials in a secure password manager.

## 8. Access the OpenEverest dashboard

The default service is ClusterIP, meaning it is accessible inside Kubernetes rather than directly from your Windows machine.

Check the service:

```powershell
kubectl get svc -n everest-system
```

Start port forwarding:

```powershell
kubectl port-forward svc/everest 8080:8080 -n everest-system
```

Keep this terminal open.

Open your browser:

```text
http://localhost:8080
```

Log in:

```text
Username: admin
Password: YOUR_INITIAL_PASSWORD
```

## 9. Provision a PostgreSQL database

Once logged into OpenEverest:

1. Open the database provisioning section.
2. Select PostgreSQL.
3. Select the available PostgreSQL version.
4. Configure the database instance name.
5. Select the Kubernetes namespace (`everest`).
6. Configure CPU and memory resources.
7. Configure persistent storage and disk size.
8. Configure database users and credentials.
9. Review the configuration.
10. Deploy the database instance.

Wait for the database instance and its pods to become healthy.

**Note:** The PostgreSQL operator and database instance are different components. The operator manages database lifecycle operations; the instance is the actual database workload.

## 10. Retrieve PostgreSQL connection information

Open the PostgreSQL instance details in the OpenEverest dashboard.

Find its connection information.

The example connection string from this environment is:

```text
postgres://postgres:YOUR_PASSWORD@postgresql-rk2-pgbouncer.everest.svc:5432
```

Understand the hostname:

| Component | Description |
|---|---|
| postgres | Database username |
| YOUR_PASSWORD | Database password |
| postgresql-rk2-pgbouncer | PgBouncer service |
| everest | Kubernetes namespace |
| svc | Kubernetes service DNS |
| 5432 | PostgreSQL port |

The hostname is an internal Kubernetes DNS address.

PgBouncer provides database connection pooling.

Obtain the actual database name from the OpenEverest connection details. Add it after the port in the URI:

```text
postgres://USERNAME:PASSWORD@HOST:5432/DATABASE_NAME
```

Remember to URL-encode special characters in the password when constructing a URI.

## 11. Connect PostgreSQL from Windows

Windows applications cannot normally resolve Kubernetes internal service names such as:

```text
postgresql-rk2-pgbouncer.everest.svc
```

For local development, use Kubernetes port forwarding.

First, verify the PostgreSQL service:

```powershell
kubectl get svc -n everest
```

Find:

```text
postgresql-rk2-pgbouncer
```

Forward its port:

```powershell
kubectl port-forward `
    -n everest `
    svc/postgresql-rk2-pgbouncer `
    5432:5432
```

If local port 5432 is already occupied, use:

```powershell
kubectl port-forward `
    -n everest `
    svc/postgresql-rk2-pgbouncer `
    15432:5432
```

Keep this terminal open while using the connection.

Your Windows connection settings are now:

```text
Host: localhost
Port: 5432
Username: postgres
Password: YOUR_DATABASE_PASSWORD
Database: YOUR_DATABASE_NAME
```

For the alternative port:

```text
Host: localhost
Port: 15432
```

## 12. Connect using DBeaver

Open DBeaver.

1. Select New Database Connection.
2. Select PostgreSQL.
3. Enter the connection settings from Step 11.
4. Enter the database username.
5. Enter the database password.
6. Select Test Connection.
7. Click Finish.

Verify the connection with:

```sql
SELECT
    version(),
    current_database(),
    current_user,
    NOW();
```

You should receive PostgreSQL server information.

## 13. Connect using Node.js / NestJS

Install the PostgreSQL driver:

```powershell
npm install pg
npm install --save-dev @types/pg
```

Example connection:

```typescript
import { Pool } from 'pg';

const pool = new Pool({
  host: 'localhost',
  port: 5432,
  user: 'postgres',
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  max: 10,
  idleTimeoutMillis: 30000,
});

export default pool;
```

Example `.env`:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=YOUR_DATABASE_PASSWORD
DB_NAME=YOUR_DATABASE_NAME
```

Never commit `.env` files containing real credentials.

## 14. Development versus production

| Feature | Local development | Production |
|---|---|---|
| Kubernetes | k3d | Production Kubernetes |
| Runtime | Docker Desktop | Server infrastructure |
| Database | Local PostgreSQL | Production PostgreSQL |
| Connection | Port forwarding | Private networking |
| Exposure | Localhost | Restricted private endpoint |
| Storage | Local persistent volumes | Reliable persistent storage |
| Backup | Test backups | Automated off-site backups |
| Monitoring | Local monitoring | Production monitoring and alerts |
| Availability | Development only | Designed for required availability |

**Important:** Your current k3d environment is for development and testing.
Do not use it as a production database platform. A single VPS is also a
single point of failure and is not a highly available production deployment.

Use the next section as a planning and implementation runbook for a
multi-server VPS cluster. Complete provider-specific networking, storage,
backup, and recovery decisions before running it.

## 15. Production-oriented VPS runbook

This runbook assumes **Ubuntu 24.04 LTS** and **at least three VPS instances**
for a self-managed Kubernetes control plane. It uses K3s with embedded etcd
as an example; verify the Kubernetes version against the
[OpenEverest supported Kubernetes versions](https://openeverest.io/docs/current/install/supported_operators_k8s/)
before installation. OpenEverest manages database operators, not the
Kubernetes cluster or VPS infrastructure.

> **Production boundary:** Three control-plane nodes improve control-plane
> availability, but do not by themselves make database storage, backups,
> application access, or the database highly available. Do not advertise a
> production SLA until those components have been designed and tested.

### 15.1 Decide the topology and collect values

Before provisioning, record these values in a secure operations document
(not in this README):

| Value | Example / requirement |
|---|---|
| VPS provider and region | Select a region with suitable availability and support |
| Kubernetes servers | 3 VPS nodes, each with reliable SSD-backed system storage |
| Optional worker nodes | Add separate workers if database and control-plane workloads need isolation |
| Private network | Nodes must communicate over a private network where available |
| Kubernetes API endpoint | Stable private DNS name or private load-balancer/VIP for TCP 6443 |
| OpenEverest UI DNS | A DNS name such as `everest.example.com` |
| Admin access | VPN or restricted trusted source IPs; avoid public admin access |
| Database storage | A supported CSI-backed storage class with an explicit durability and failure model |
| Backup destination | Separate failure domain, credentials, retention, encryption, and restore owner |
| Resource sizing | Size CPU, memory, and storage for the database workload and growth; do not size only for the UI |

Use an odd number of K3s server nodes. For embedded etcd, three servers form
the minimum HA control plane; two servers do not provide the same failure
tolerance. See the [K3s embedded-etcd HA guide](https://docs.k3s.io/datastore/ha-embedded).
The K3s servers may also run workloads depending on cluster scheduling
configuration; add worker nodes if you need to isolate database workloads
from the control plane.

### 15.2 Prepare each VPS and restrict networking

1. Create the VPS instances with Ubuntu 24.04 LTS and reliable SSD storage.
   Apply provider security updates, configure time synchronization, and use
   SSH keys rather than password login.
2. Create a private network between the nodes. Use a stable API endpoint
   (private load balancer or equivalent) that forwards TCP 6443 to the
   Kubernetes server nodes.
3. Configure host and provider firewalls before installing Kubernetes:
   - Allow SSH only from administrator/VPN addresses.
   - Allow TCP 6443 only from trusted administrators and cluster nodes.
   - Allow K3s embedded-etcd TCP 2379–2380 only between the three server nodes.
   - If using K3s's default Flannel VXLAN networking, allow UDP 8472 only
     between cluster nodes.
   - Allow TCP 10250 only for required node-to-node/control-plane traffic.
   - Allow public TCP 80/443 only to the chosen HTTPS ingress or reverse proxy.
   - Do **not** expose database ports, etcd, kubelet, or NodePorts to the public internet.
4. Confirm the VPS provider does not block the required private node-to-node
   traffic. Restrict any additional ports to the exact source nodes and
   protocol required by the chosen Kubernetes configuration.

Firewall requirements vary with the CNI, ingress, and provider. Verify them
against the versions and components actually selected; do not open broad
port ranges as a workaround.

### 15.3 Install a three-server K3s cluster

Pin a K3s release compatible with the OpenEverest-supported Kubernetes
versions. Use the official [K3s installation documentation](https://docs.k3s.io/installation)
and verify the installer and release source. Generate a strong cluster token
and transfer it through a secret manager or another protected channel. Do not
save it in this README, shell history, or source control.

On the first server, set the pinned release and token in a protected
administrator shell, then initialize the cluster. Replace the placeholders:

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION="<PINNED_K3S_VERSION>" K3S_TOKEN="<SECRET_CLUSTER_TOKEN>" sh -s - server \
  --cluster-init \
  --tls-san "<PRIVATE_KUBERNETES_API_DNS>"
```

On each of the other two servers, use the same release and token and join
through the stable API endpoint:

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION="<PINNED_K3S_VERSION>" K3S_TOKEN="<SECRET_CLUSTER_TOKEN>" sh -s - server \
  --server "https://<PRIVATE_KUBERNETES_API_DNS>:6443" \
  --tls-san "<PRIVATE_KUBERNETES_API_DNS>"
```

The commands above are examples of the K3s installation flow. Avoid
substituting real secrets directly into a command recorded by a terminal.
Apply identical network and security-related K3s settings to every server.
Configure the API endpoint's health checks and TLS forwarding according to
the chosen load balancer.

From a secured administration workstation, configure `kubectl` with the
cluster's kubeconfig using the K3s instructions, protect that file, and
replace any node-local API address with the stable private endpoint. Verify:

```bash
kubectl get nodes -o wide
kubectl get pods -A
```

Do not proceed until all three servers are `Ready` and system pods are
healthy. Keep Kubernetes and K3s versions pinned and document the upgrade
and rollback procedure.

### 15.4 Configure persistent storage before databases

1. Select and install a CSI storage solution supported by the VPS provider
   and the database operators. For production database PVCs, do not rely on
   K3s `local-path` or a container's writable layer.
2. Define what happens when a node or disk fails, where replicas are stored,
   how volumes are encrypted, and how capacity is expanded.
3. Set a default `StorageClass` only after confirming its reclaim policy,
   topology, performance, and backup behavior.
4. Create a test PVC and verify it can be mounted, survives a pod restart,
   and behaves as expected after a node-level failure test in a non-production
   environment.

Kubernetes volume replication is not a replacement for database backups.
Document the tested storage provider and its failure behavior.

### 15.5 Install OpenEverest with production access controls

Install Helm and the tools required by the OpenEverest installation
prerequisites on the administration workstation. Confirm the current chart
version and the cluster's compatibility before installation.

For the version used by this guide:

```bash
helm repo add openeverest https://openeverest.github.io/helm-charts/
helm repo update
helm install everest openeverest/openeverest \
  --version 1.17.1 \
  --namespace everest-system \
  --create-namespace \
  --set server.tls.enabled=true
```

Wait for the server and operator pods to become healthy:

```bash
kubectl get pods -n everest-system -w
kubectl get svc -n everest-system
```

Do not expose the dashboard by changing it to a public `NodePort` or by
opening port 8080 on every VPS. Publish it only through a secured HTTPS
ingress/reverse proxy, with administrator access limited through a VPN,
trusted source addresses, and preferably organization-managed OIDC. Configure
TLS and DNS using the
[OpenEverest TLS documentation](https://openeverest.io/docs/current/security/tls_setup/).
Keep the Kubernetes API private as well.

Retrieve the initial admin credential as described in Step 7, rotate it
immediately using the official user-management workflow, and store the
replacement in an approved secrets manager. Do not put passwords in Helm
command-line arguments or commit Helm values files containing secrets.

### 15.6 Provision production database instances

In the OpenEverest UI, provision the database only after storage, access,
backup, and monitoring are ready:

1. Select the database engine and a currently supported version.
2. Choose a production namespace and a supported storage class.
3. Set CPU, memory, storage size, and growth headroom from a workload estimate.
4. Configure database replication/availability to meet the recovery objectives.
5. Create a dedicated least-privilege application user; do not use the
   database superuser in application configuration.
6. Require TLS for application connections and keep database endpoints
   private. Do not publish PostgreSQL or PgBouncer ports to the internet.
7. Configure automated backups to a separate failure domain with encryption,
   retention, alerting, and restricted credentials.
8. Perform and record a restore test before accepting production traffic.
9. Configure monitoring and alerts for database health, storage capacity,
   CPU/memory, replication, backup failures, and certificate expiry.

Use the OpenEverest connection details for the database service name and
port. The Kubernetes service DNS names and the port-forwarding instructions
in Steps 10–13 are for in-cluster/local development; do not use them as a
public production connection method.

### 15.7 Production readiness gate

Do not send production traffic until all applicable items are verified:

- [ ] Three K3s server nodes are healthy and the API endpoint survives a server failure.
- [ ] Kubernetes and OpenEverest versions are supported and pinned.
- [ ] Public access is limited to HTTPS; UI and API administration are restricted.
- [ ] Database and control-plane services are not exposed through public NodePorts.
- [ ] Persistent storage has a documented failure model and capacity alerts.
- [ ] Backups are automated, stored separately, and a restore has been tested.
- [ ] Database credentials are unique, least-privilege, rotated, and stored securely.
- [ ] Monitoring, alert routing, patching, upgrade, rollback, and incident ownership are documented.
- [ ] Recovery objectives and a disaster-recovery exercise are approved.

For a single-VPS evaluation, label it **non-production**, keep it private, and
maintain an independent backup. Do not describe that setup as highly available.

## 16. Useful administration commands

### Kubernetes

```powershell
kubectl get nodes
kubectl get namespaces
kubectl get pods -A
kubectl get services -A
kubectl get pvc -A
kubectl get storageclass
```

### OpenEverest

```powershell
helm list -A

kubectl get pods -n everest-system

kubectl get svc -n everest-system

kubectl describe pod -n everest-system <POD_NAME>
```

### PostgreSQL

```powershell
kubectl get pods -n everest

kubectl get svc -n everest

kubectl get pvc -n everest

kubectl get events -n everest --sort-by=.lastTimestamp
```

### Inspect logs

```powershell
kubectl logs -n everest-system deployment/everest-server

kubectl logs -n everest-system deployment/everest-operator
```

## 17. Troubleshooting

| Problem | Diagnostic command |
|---|---|
| kubectl cannot connect | `kubectl config current-context` |
| Nodes not Ready | `kubectl get nodes` |
| OpenEverest pods not running | `kubectl get pods -n everest-system` |
| Dashboard inaccessible | `kubectl get svc -n everest-system` |
| Port-forward fails | `kubectl get svc -n everest` |
| Database not ready | `kubectl get pods -n everest` |
| PVC pending | `kubectl get pvc -A` |
| Service not found | `kubectl get svc -A` |
| Storage unavailable | `kubectl get storageclass` |

## 18. Important security and operational notes

1. Use different database credentials for different applications.
2. Avoid using the PostgreSQL superuser for normal application connections.
3. Keep Kubernetes Secrets protected.
4. Never expose PostgreSQL directly to the public internet.
5. Use TLS and private networking for production connections.
6. Configure and test database backups.
7. Verify that database storage survives pod restarts.
8. Test actual database restoration, not just backup creation.
9. Monitor PostgreSQL connections, CPU, memory and disk utilization.
10. Rotate credentials that have been exposed.

## 19. Useful official documentation

- OpenEverest: https://openeverest.io/docs/current/
- Installation prerequisites: https://openeverest.io/docs/current/install/prerequisites/
- Helm installation: https://openeverest.io/docs/current/install/install_everest_helm_charts/
- Supported Kubernetes versions: https://openeverest.io/docs/current/install/supported_operators_k8s/
- OpenEverest TLS: https://openeverest.io/docs/current/security/tls_setup/
- K3s embedded-etcd HA: https://docs.k3s.io/datastore/ha-embedded
- K3s installation: https://docs.k3s.io/installation
- Provision a database: https://openeverest.io/docs/current/use/db_provision/
- Kubernetes: https://kubernetes.io/docs/
- Helm: https://helm.sh/docs/
- k3d: https://k3d.io/
- PostgreSQL: https://www.postgresql.org/docs/

---

## 20. Installation checklist

Use this checklist when repeating the installation.

- [ ] Docker Desktop installed and running.
- [ ] kubectl installed.
- [ ] Helm installed.
- [ ] k3d installed.
- [ ] Kubernetes cluster created.
- [ ] All Kubernetes nodes Ready.
- [ ] Default StorageClass available.
- [ ] OpenEverest Helm repository added.
- [ ] OpenEverest installed in `everest-system`.
- [ ] OpenEverest server and operator Running.
- [ ] Administrator password retrieved securely.
- [ ] Dashboard accessible.
- [ ] PostgreSQL provisioned.
- [ ] PostgreSQL PgBouncer service available.
- [ ] Windows port forwarding working.
- [ ] DBeaver connection tested.
- [ ] Node.js application connection tested.
- [ ] Database backup and restoration tested.


## 21. Key reusable commands

### Stop the Everest control plane

```powershell
kubectl scale deployment everest-server everest-operator --replicas=0 -n everest-system
```

### Restart the Everest control plane

```powershell
kubectl scale deployment everest-server everest-operator --replicas=1 -n everest-system
```


**End of guide.**