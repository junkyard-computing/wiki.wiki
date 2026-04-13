# Scaling Design: 20,000 Phones

Design proposal for scaling the junkyard cluster from tens of phones to 20,000. The core philosophy: **treat devices as cheap, expendable compute**.

---

## Kubernetes Limitations

Standard Kubernetes has hard limits that constrain a single-cluster design:

| Limit | Value |
|-------|-------|
| Pods per node | 110 |
| Nodes per cluster | 5,000 |
| Total pods | 150,000 |
| Total containers | 300,000 |

Control plane nodes also scale **vertically, not horizontally** — a single large cluster becomes a bottleneck.

## Logistical Limitations

Beyond Kubernetes, scaling to this size requires solving:

- Manually flashing phones
- Cluster onboarding and offboarding
- Software configuration
- Tagging and monitoring

---

## Cluster Design

**Cluster of clusters**, with each sub-cluster holding approximately 2,000 nodes:

- One cluster acts as a **"super control plane"** (control plane of control planes) — implemented with [Karmada](https://karmada.io/)
- Each sub-cluster has **three dedicated x86_64 control plane nodes**
- Phones are pure worker nodes, treated as fully expendable

```
Super Control Plane (Karmada)
├── Cluster A (~2,000 phone nodes)
├── Cluster B (~2,000 phone nodes)
├── Cluster C (~2,000 phone nodes)
└── ...
```

### Karmada (Super Control Plane)

[Karmada](https://karmada.io/) federates multiple Kubernetes clusters behind a single API surface:

- Run native Kubernetes jobs split across clusters
- Supports up to 100 member clusters
- Adopted at scale by Alibaba Cloud, Huawei, Shopee

Karmada's control plane sits above the member clusters. It has its own API server, scheduler, ETCD, and controllers (Cluster, Policy, Binding, Execution). Member clusters connect either directly via their API server or through a Karmada Agent running inside the cluster.

---

## Data Center Organization

Phones are physically organized as **clusters → racks → trays**. Node naming encodes location:

```
<cluster>-<rack>-<tray>-<node>
```

This allows any node to be located physically from its hostname.

---

## Immutable Operating System

Each phone runs a **Ubuntu/Debian-based immutable OS**:

- Filesystem immutability via OverlayFS, OSTree, or Btrfs snapshots
- **A/B partition scheme** for in-place OS updates without reflashing
- On every boot, the OS resets to a clean state and runs cloud-init
- Phones are fully replaceable — swap one out and it self-configures

---

## Configuration Service

A homegrown web service backed by PostgreSQL handles per-node configuration:

1. Phone boots, cloud-init fires
2. Cloud-init calls the configuration service with the phone's **MAC address** (or IP)
3. Service looks up the MAC, returns a cloud-init or Ansible script
4. Script configures the node and joins it to the correct Kubernetes cluster

This eliminates manual per-phone setup entirely. Any phone that boots on the network self-registers to the right cluster automatically.

---

## Summary

| Layer | Technology |
|-------|-----------|
| Node OS | Immutable Ubuntu/Debian (OverlayFS/OSTree/Btrfs, A/B partitions) |
| Node provisioning | cloud-init → configuration service (PostgreSQL-backed) |
| Per-cluster orchestration | Kubernetes (~2,000 nodes/cluster) |
| Cross-cluster orchestration | Karmada (up to 100 clusters) |
| Control plane hardware | 3× dedicated x86_64 nodes per cluster |
