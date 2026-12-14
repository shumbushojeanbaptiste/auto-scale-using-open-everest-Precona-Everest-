# OpenEverest on Ubuntu VPS — Deployment, Operations, and Networking Guide

**Platform:** OpenEverest 1.x  
**Operating system:** Ubuntu Server 24.04 LTS  
**Kubernetes distribution:** K3s  
**Installation method:** Helm  
**Container runtime:** containerd (managed by K3s)  
**Database providers:** MySQL / Percona XtraDB Cluster, PostgreSQL, MongoDB  
**Backup destination:** S3-compatible object storage

> This guide covers both single-VPS evaluation and multi-server deployment.
> A single VPS is not highly available. Treat production readiness as a
> combination of resilient compute, storage, network access, tested backups,
> monitoring, and recovery procedures—not simply a successful installation.

---

## 1. Architecture and deployment decisions

### 1.1 Why use Kubernetes instead of Docker Compose?

OpenEverest is designed to operate on Kubernetes. It uses Kubernetes operators to manage database clusters, storage, lifecycle operations, backups and networking.

Docker Compose is useful for running individual applications, but it is not a replacement for Kubernetes in this architecture.

Recommended stack:

| Component | Technology |
|---|---|
| Operating system | Ubuntu 24.04 |
| Kubernetes | K3s |
| Container runtime | containerd |
| Database platform | OpenEverest |
| Package management | Helm |
| External access | Ingress + HTTPS |
| Secure administration | SSH |
| Database backup | S3-compatible storage |
| Monitoring | Prometheus / Grafana or supported integrations |

### 1.2 Architecture A: Single VPS

This is suitable for learning, development and small deployments where downtime is acceptable.

```text
                 Internet
                    |
              Firewall / UFW
                    |
              HTTPS :443
                    |
              Ingress Controller
                    |
              OpenEverest UI
                    |
                K3s Node
                    |
          -----------------------
          |          |          |
        MySQL     PostgreSQL   MongoDB
          |          |          |
          -----------------------
                    |
              Persistent Storage
                    |
               S3 Backups
```

Everything runs on one physical VPS.

Important: Three MySQL pods on one VPS do not provide physical server HA. They share CPU, memory, disk, power and network.

### 1.3 Architecture B: Production HA

For meaningful infrastructure-level HA, use three independent servers.

```text
                   Internet
                      |
                Load Balancer
                      |
                HTTPS / Ingress
                      |
          Kubernetes HA Cluster
          ______________________
          |          |         |
       Server 1   Server 2   Server 3
          |          |         |
       MySQL 0    MySQL 1   MySQL 2
          |          |         |
          ------ Replication ----
                      |
                S3 Backups
```

Example building blocks (not a turnkey HA guarantee):

- Three independent VPS or physical servers.
- K3s with embedded etcd HA.
- Three database members distributed across the servers.
- Persistent storage appropriate for each server.
- Private networking between servers.
- External S3-compatible backup storage.
- HTTPS for administration.

A three-server architecture can protect the Kubernetes control plane from
some individual server failures, but it does not automatically make the
database, storage, ingress, or API endpoint highly available. Design and test
each failure domain independently.

---

## 2. VPS hardware recommendations

These are planning estimates, not OpenEverest minimum requirements.

| Resource | Single VPS starter | Three-server HA example |
|---|---:|---:|
| CPU | 8 vCPU | 4–8 vCPU per server |
| RAM | 32 GB | 16–32 GB per server |
| SSD | 200–500 GB | 200–500 GB per server |
| Network | Public + private if available | Private network between nodes |
| OS | Ubuntu 24.04 | Ubuntu 24.04 |

For a single VPS, avoid deploying database members beyond the failure and
capacity model you actually need. Additional members consume CPU, memory, and
storage but do not protect against loss of the VPS itself.

For three-server HA, use SSD or NVMe storage with suitable IOPS.

---

## 3. Prepare Ubuntu VPS

Connect from Windows PowerShell:

```powershell
ssh root@YOUR_VPS_IP
```

Update Ubuntu and reboot if the upgrade requires it:

```bash
apt update && apt upgrade -y
reboot
```

Reconnect over SSH after the VPS comes back online before continuing.

Install useful utilities:

```bash
apt install -y \
  curl \
  wget \
  git \
  vim \
  jq \
  unzip \
  ca-certificates \
  gnupg \
  lsb-release \
  ufw
```

Set timezone:

```bash
timedatectl set-timezone Africa/Kigali
```

Check server resources:

```bash
lscpu
free -h
df -h
lsblk
```

Check network addresses:

```bash
ip addr
```

---

## 4. Configure the firewall

Before enabling UFW, allow SSH only from your administrator's fixed public IP
or VPN address. Replace the placeholder; add one rule per trusted address:

```bash
ufw allow from YOUR_ADMIN_PUBLIC_IP to any port 22 proto tcp
```

If SSH uses a non-standard port, add an allow rule for that port from trusted
administrator addresses **before** enabling UFW. Prefer configuring the
provider firewall as well as the host firewall. If your administrator has a
dynamic IP, use a VPN rather than allowing SSH from everywhere.

Only when you are ready to publish an HTTPS ingress, add:

```bash
ufw allow 80/tcp
ufw allow 443/tcp
```

Port 80 may be needed for certificate issuance or HTTP-to-HTTPS redirects.
If you use SSH tunnels only, do not open public HTTP/HTTPS ports.

Enable the firewall:

```bash
ufw enable
```

Check:

```bash
ufw status verbose
```

Do not expose these ports publicly:

- 3306 — MySQL
- 5432 — PostgreSQL
- 27017 — MongoDB
- 6443 — Kubernetes API
- 2379–2380 — etcd
- 8472/UDP — K3s Flannel VXLAN

For a multi-server cluster, allow required Kubernetes traffic only between
trusted private server IPs. The table below describes common K3s traffic;
confirm the requirements for the chosen CNI and cluster configuration.

Typical K3s networking requirements include:

| Port | Protocol | Purpose |
|---|---|---|
| 6443 | TCP | Kubernetes API between nodes |
| 2379–2380 | TCP | Embedded etcd between server nodes |
| 8472 | UDP | Flannel VXLAN between nodes |
| 10250 | TCP | Kubelet communication |

Do not open the etcd or VXLAN ports to the public internet.

---

## 5. Install K3s on a single Ubuntu VPS

K3s provides Kubernetes with a lightweight installation.

For a repeatable deployment, choose and pin a K3s release compatible with
the OpenEverest-supported Kubernetes versions. Review the official K3s
installation instructions before installing. The following command installs
the current channel and is convenient for evaluation, but is not version
pinned:

```bash
curl -sfL https://get.k3s.io | sh -
```

Check service:

```bash
systemctl status k3s
```

Check nodes:

```bash
k3s kubectl get nodes
```

Expected:

```text
NAME        STATUS   ROLES
your-vps    Ready    control-plane,master
```

Configure kubectl for the root user:

```bash
mkdir -p ~/.kube

cp /etc/rancher/k3s/k3s.yaml ~/.kube/config

chmod 600 ~/.kube/config
```

Create an alias:

```bash
echo 'alias kubectl="k3s kubectl"' >> ~/.bashrc

source ~/.bashrc
```

Verify:

```bash
kubectl get nodes
kubectl get pods -A
```

K3s uses containerd by default. You do not need to install Docker Engine just to run OpenEverest.

---

## 6. Install Helm

Install Helm 3 using the official installation script:

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

Verify:

```bash
helm version
```

---

## 7. Install yq

OpenEverest installation prerequisites include yq.

One option on Ubuntu is:

```bash
snap install yq
```

Verify:

```bash
yq --version
```

---

## 8. Install OpenEverest

Add the Helm repository:

```bash
helm repo add openeverest \
  https://openeverest.github.io/helm-charts/
```

Update:

```bash
helm repo update
```

Check available chart versions:

```bash
helm search repo openeverest/openeverest --versions
```

For a reproducible deployment, select and pin a tested OpenEverest chart
version that supports your Kubernetes version.

For example, if using the same chart version as the local installation:

```bash
helm install everest \
  openeverest/openeverest \
  --version 1.17.1 \
  --namespace everest-system \
  --create-namespace
```

Check installation:

```bash
kubectl get pods -n everest-system
kubectl get svc -n everest-system
```

Wait for the server and operator pods to become ready.

Important: Check the official support and release documentation before
choosing a major version. Do not rely on an old preview-status statement;
deploy only a version currently supported for your intended use.

---

## 9. Configure persistent storage

Check the default storage class:

```bash
kubectl get storageclass
```

On a basic K3s installation, you will commonly see:

```text
local-path
```

This provides local persistent volumes on the VPS; it is not shared or
replicated storage.

Important storage considerations:

- Local-path volumes are tied to the underlying server.
- They are not automatically replicated across physical servers.
- A VPS disk failure can make local database storage unavailable.
- S3 backups are not equivalent to live database storage.
- For multi-server production, evaluate a supported CSI storage solution and its failure/recovery behavior.

Before creating database instances, determine how much storage each database needs.

---

## 10. Provision database instances

Open the OpenEverest dashboard and configure the database providers.

Provision the database technologies you need:

- MySQL / Percona XtraDB Cluster
- PostgreSQL
- MongoDB

For each instance, review:

1. Database engine and version.
2. Number of database members.
3. CPU and memory requests/limits.
4. Persistent volume size.
5. Storage class.
6. Database credentials.
7. Networking and access policy.
8. Backup configuration.

For a single VPS, do not mistake three database members for three independent physical failure domains.

For a three-server HA cluster, configure scheduling so database members are distributed across separate Kubernetes nodes.

---

## 11. Configure S3 backups

Use an S3-compatible object storage provider.

Examples include:

- Amazon S3
- Cloudflare R2
- MinIO hosted separately
- Other compatible object storage providers

In OpenEverest, configure the appropriate backup storage destination for the database provider.

The exact fields depend on the installed provider and OpenEverest version.

Typically you need:

```text
S3 endpoint
Bucket name
Region
Access key
Secret key
Backup path/prefix
```

Configure:

- Full backups.
- Differential or incremental backups where supported.
- Transaction log / WAL archiving where supported.
- Retention policies.
- Encryption where supported.
- Backup monitoring.
- Periodic restore testing.

Do not store S3 credentials in Git repositories or expose them in application logs.

A backup is only useful when you can restore it successfully.

---

## 12. Configure external access to OpenEverest

There are two approaches.

### Option A: SSH tunnel — recommended for administration

This avoids exposing the OpenEverest dashboard publicly. The port-forward
process is temporary when run manually; Section 20 shows how to manage it
with systemd after K3s starts.

On Ubuntu, execute:

```bash
kubectl port-forward \
  -n everest-system \
  svc/everest \
  127.0.0.1:8080:8080
```

Keep this terminal running.

From Windows PowerShell, open another terminal:

```powershell
ssh -L 8080:127.0.0.1:8080 root@YOUR_VPS_IP
```

Open your browser:

```text
http://localhost:8080
```

The connection travels through SSH to the VPS and then through Kubernetes port-forwarding to the OpenEverest service.

For security, use SSH keys and a restricted administrative account instead
of allowing password-based root login. Restrict SSH access at the provider
firewall and host firewall.

### Option B: Public HTTPS through Ingress

For a production administration URL, use a domain such as:

```text
everest.example.com
```

Point its DNS A record to the VPS public IP.

Install and configure an Ingress controller if one is not already available.

K3s commonly installs Traefik by default. You can also use NGINX Ingress if you deliberately choose that architecture.

Create an Ingress resource targeting the OpenEverest service on port 8080.
This example only routes HTTP; it does not configure TLS or authentication
and should not be exposed publicly until those controls are in place.

Conceptual example:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: everest
  namespace: everest-system
spec:
  ingressClassName: traefik
  rules:
    - host: everest.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: everest
                port:
                  number: 8080
```

Apply:

```bash
kubectl apply -f everest-ingress.yaml
```

Configure TLS with a valid certificate and an appropriate Kubernetes TLS
Secret or certificate-management solution before exposing the dashboard
publicly. Restrict administrative access (for example with VPN or source-IP
allowlisting), and configure an organization-managed identity provider where
available.

Do not assume that the example Ingress is immediately production-ready: verify the actual service name, port, Ingress class and authentication configuration in your cluster.

---

## 13. Connect DBeaver from Windows to MySQL

Do not expose MySQL port 3306 publicly.

Use two tunnels. Both should bind to loopback addresses so the database is
not exposed on the public network.

### Step 1: Create a database tunnel on Ubuntu

For example:

```bash
kubectl port-forward \
  -n everest \
  svc/mysql-xaj-haproxy \
  127.0.0.1:13306:3306
```

This binds the Kubernetes MySQL endpoint to localhost on the VPS.

Use the actual database service name in your deployment.

### Step 2: Create an SSH tunnel from Windows

```powershell
ssh -L 13306:127.0.0.1:13306 root@YOUR_VPS_IP
```

Keep both terminals open.

### Step 3: Configure DBeaver

| Setting | Value |
|---|---|
| Database driver | MySQL |
| Host | 127.0.0.1 |
| Port | 13306 |
| Username | Your database user |
| Password | Your database password |

Test the connection.

### PostgreSQL example

On Ubuntu:

```bash
kubectl port-forward \
  -n everest \
  svc/postgresql-rk2-pgbouncer \
  127.0.0.1:15432:5432
```

On Windows:

```powershell
ssh -L 15432:127.0.0.1:15432 root@YOUR_VPS_IP
```

DBeaver:

```text
Host: 127.0.0.1
Port: 15432
Driver: PostgreSQL
```

### MongoDB example

On Ubuntu:

```bash
kubectl port-forward \
  -n everest \
  svc/mongodb-tdn-rs0 \
  127.0.0.1:17017:27017
```

On Windows:

```powershell
ssh -L 17017:127.0.0.1:17017 root@YOUR_VPS_IP
```

DBeaver:

```text
Host: 127.0.0.1
Port: 17017
Driver: MongoDB
```

Check the actual service names and authentication requirements before using these examples.

---

## 14. Access Kubernetes from your Windows PC

You can manage the remote Kubernetes cluster directly from Windows using kubectl.

### Option A: SSH tunnel to the Kubernetes API

On Ubuntu, verify that K3s API is listening locally:

```bash
ss -lntp | grep 6443
```

On Windows, open an SSH tunnel:

```powershell
ssh -L 16443:127.0.0.1:6443 root@YOUR_VPS_IP
```

Copy the K3s kubeconfig securely to Windows.

The default Ubuntu path is:

```text
/etc/rancher/k3s/k3s.yaml
```

Make a protected copy for your user and update the server address in the copied file to:

```text
https://127.0.0.1:16443
```

Important: Preserve the original CA and client certificates. Also verify that the Kubernetes API certificate has `127.0.0.1` as a valid IP Subject Alternative Name; otherwise, certificate verification will fail. If it does not, configure an appropriate TLS SAN and regenerate or update the kubeconfig safely.

Set the Windows environment variable:

```powershell
$env:KUBECONFIG = "C:\Kubernetes\config\production-k3s.yaml"
```

Test:

```powershell
kubectl get nodes
kubectl get pods -A
```

Keep the SSH tunnel open while using kubectl.

Use a dedicated, restricted Kubernetes identity rather than sharing the
cluster-admin credentials. Treat the K3s kubeconfig as a privileged
credential: keep it readable only by the intended user and rotate/revoke
access when needed.

### Option B: VPN

For regular administration, a private VPN such as WireGuard or Tailscale is often more convenient than maintaining multiple SSH tunnels.

The Kubernetes API can then be restricted to the private VPN network.

---

## 15. How to configure a real three-server K3s HA cluster

This is a separate topology from Sections 5–14, which install a single-node
cluster. Do not run these commands on the single-server cluster as a
substitute for a planned migration.

For a genuine multi-server Kubernetes control plane, use three independent Ubuntu servers.

Example:

| Server | Private IP | Role |
|---|---|---|
| VPS 1 | 10.20.0.11 | K3s server 1 |
| VPS 2 | 10.20.0.12 | K3s server 2 |
| VPS 3 | 10.20.0.13 | K3s server 3 |

These are example private addresses; use the actual private network provided by your hosting company.

### Step 1: Select and pin the K3s version

Select one K3s release compatible with the supported Kubernetes versions and
use it consistently on all three servers. Use the official installer and
release verification process. Protect the cluster token; do not commit it or
paste it into shared logs or documentation.

### Step 2: Install the first K3s server

On VPS 1:

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION="<PINNED_K3S_VERSION>" \
  K3S_TOKEN="<SECRET_CLUSTER_TOKEN>" sh -s - server \
  --cluster-init \
  --tls-san "<PRIVATE_KUBERNETES_API_DNS>"
```

### Step 3: Join VPS 2 and VPS 3

On each joining server, use the same pinned version and token:

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION="<PINNED_K3S_VERSION>" \
  K3S_TOKEN="<SECRET_CLUSTER_TOKEN>" sh -s - server \
  --server "https://<PRIVATE_KUBERNETES_API_DNS>:6443" \
  --tls-san "<PRIVATE_KUBERNETES_API_DNS>"
```

Replace placeholders with values from the protected operations record.
Configure a stable private API endpoint that forwards TCP 6443 to the server
nodes, and include that endpoint in each server's TLS SAN configuration.
Keep cluster tokens out of shell history where possible; use a protected
configuration or secret-injection workflow.

### Step 4: Verify cluster health

From an authorized administration host:

```bash
kubectl get nodes -o wide
```

Confirm all three control-plane nodes are `Ready` and that the API endpoint
is healthy.

### Step 5: Configure private firewall rules

Allow only the necessary node-to-node traffic:

- TCP 6443 for Kubernetes API communication.
- TCP 2379–2380 for embedded etcd.
- UDP 8472 for Flannel VXLAN, if using the default VXLAN backend.
- TCP 10250 for kubelet communication.

Do not expose these ports publicly.

### Step 6: Configure storage and database scheduling

Install an appropriate persistent storage solution for your environment.

Verify that database members are distributed across independent Kubernetes nodes.

For example, a three-member PXC cluster may be scheduled one member per
server, subject to the operator's supported topology and storage design.

Do not assume Kubernetes automatically gives you independent physical storage just because the pods are scheduled on different nodes.

---

## 16. Useful production commands

### Kubernetes

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl get svc -A
kubectl get pvc -A
kubectl get storageclass
```

### OpenEverest

```bash
kubectl get pods -n everest-system
kubectl get svc -n everest-system
helm list -A
```

### Database namespace

```bash
kubectl get pods -n everest -o wide
kubectl get svc -n everest
kubectl get pvc -n everest
```

### Resource consumption

```bash
kubectl top nodes
kubectl top pods -A
```

### K3s service

```bash
systemctl status k3s
journalctl -u k3s -f
```

### Disk

```bash
df -h
lsblk
```

---

## 17. Production security checklist

- [ ] Ubuntu security updates enabled.
- [ ] SSH key authentication configured.
- [ ] Root SSH login restricted.
- [ ] Firewall enabled.
- [ ] Kubernetes API not publicly exposed.
- [ ] Database ports not publicly exposed.
- [ ] OpenEverest dashboard protected with HTTPS.
- [ ] Administrative accounts secured.
- [ ] Database credentials stored securely.
- [ ] S3 credentials protected.
- [ ] Backup retention configured.
- [ ] Database restore tested.
- [ ] Storage capacity monitored.
- [ ] CPU and RAM monitored.
- [ ] Disk I/O monitored.
- [ ] Logs and alerts configured.
- [ ] Kubernetes configuration backed up.
- [ ] Recovery procedure documented.

---

## 18. Important production considerations

1. A single VPS is not infrastructure HA, regardless of the number of Kubernetes nodes or database replicas.
2. A three-server K3s HA control plane does not automatically make local-path database storage highly available.
3. Database replication does not protect against accidental deletion, corruption or ransomware. Keep independent backups.
4. S3 backup storage should be outside the failure domain of the database VPS.
5. Test full recovery, including credentials, configuration, database data and application connectivity.
6. Do not expose the Kubernetes API, etcd, or database ports directly to the public internet.
7. Do not upgrade OpenEverest, Kubernetes operators or database engines without reviewing compatibility and planning a rollback or recovery procedure.

---

## 19. Official documentation

- OpenEverest quick installation: https://openeverest.io/documentation/current/quick-install.html
- OpenEverest prerequisites: https://openeverest.io/docs/current/install/prerequisites/
- OpenEverest Helm installation: https://openeverest.io/docs/current/install/install_everest_helm_charts/
- OpenEverest Ingress configuration: https://openeverest.io/docs/current/install/install_everest_and_expose_via_ingress/
- K3s installation: https://docs.k3s.io/installation
- K3s HA embedded etcd: https://docs.k3s.io/datastore/ha-embedded
- K3s requirements and firewall: https://docs.k3s.io/installation/requirements

---

## 20. Run a Kubernetes port-forward with systemd

Use this on a **single VPS** when you want the OpenEverest dashboard's
localhost-only port-forward to start after K3s and the network are ready and
to restart if the process exits. It does not publish the dashboard to the
internet. Access it using the SSH tunnel in Section 12.

This example uses the standard K3s binary path `/usr/local/bin/k3s`, runs as
root to read K3s's default kubeconfig, and forwards the `everest` service in
`everest-system` to `127.0.0.1:8080` on the VPS.

Check the binary and service names first:

```bash
command -v k3s
sudo k3s kubectl get svc -n everest-system
```

Create the unit:

```bash
sudo nano /etc/systemd/system/everest-port-forward.service
```

Add:

```ini
[Unit]
Description=OpenEverest dashboard Kubernetes port-forward
Wants=network-online.target
After=network-online.target k3s.service
Requires=k3s.service

[Service]
Type=simple
User=root
ExecStart=/usr/local/bin/k3s kubectl --kubeconfig=/etc/rancher/k3s/k3s.yaml -n everest-system port-forward --address 127.0.0.1 svc/everest 8080:8080
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

If `command -v k3s` returns a different path, use that absolute path in
`ExecStart`. If your installation uses a different service name or port,
confirm it with `kubectl get svc -n everest-system` and update the unit.
Keep `--address 127.0.0.1`; do not change it to `0.0.0.0` or a public
interface.

Load and enable the unit:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now everest-port-forward.service
```

Check that it is active and listening only on loopback:

```bash
sudo systemctl status everest-port-forward.service
sudo journalctl -u everest-port-forward.service -n 50 --no-pager
ss -lntp | grep ':8080'
```

From Windows, create the SSH tunnel in another PowerShell terminal:

```powershell
ssh -N -L 8080:127.0.0.1:8080 YOUR_ADMIN_USER@YOUR_VPS_IP
```

Then open `http://localhost:8080`. Keep the SSH tunnel running while using
the dashboard. For a database connection, create a separate port-forward
unit only if needed; bind it to `127.0.0.1` on the VPS and tunnel that local
port over SSH as in Section 13. Do not expose database ports publicly.

Manage the dashboard unit:

```bash
sudo systemctl restart everest-port-forward.service
sudo systemctl stop everest-port-forward.service
sudo systemctl disable everest-port-forward.service
```

If the unit fails, inspect its journal and confirm K3s is healthy, the
service exists, and the local port is unused:

```bash
sudo journalctl -u everest-port-forward.service -b --no-pager
sudo systemctl status k3s
sudo ss -lntp | grep ':8080'
```

The `kubectl port-forward` process exits if its selected service or pod
becomes unavailable; systemd retries on failure. This is a convenience for
administration, not a production ingress or high-availability mechanism.

## 21. Deployment recommendation

For evaluation, start with one Ubuntu VPS, install K3s, deploy a supported
OpenEverest release using Helm, configure independent backups, and use SSH
tunnels for administration and database access. A single VPS remains
non-HA. For production resilience, design a multi-server K3s control plane,
supported storage, database topology, private networking, monitoring, and
tested recovery together before migrating workloads.