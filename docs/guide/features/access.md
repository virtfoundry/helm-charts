# Console and SSH

Two ways to reach a guest: **noVNC console** (browser) and **SSH** (keys + optional NodePort expose).

## noVNC console

**UI:** Compute → open a VM → **Console**, or `/console` with the VM selected.

The browser opens a WebSocket to `/ws/console`, which proxies KubeVirt’s VNC subresource.

| Requirement | Notes |
|-------------|--------|
| Permission | `vms:console` (included for admin/operator) |
| VM state | Prefer **Running** |

!!! tip
    Console is best for installers (ISO/Windows) and recovery when networking is broken. Prefer SSH for day-2 Linux access.

## SSH keys

**UI:** Compute → **SSH keys** (`/ssh-keys`)

| Action | Description |
|--------|-------------|
| **Generate** | Creates a key pair; private key download once |
| **Register** | Paste an existing public key |
| **Delete** | Remove from the catalog |

Keys can be selected at VM deploy so cloud-init injects them (container-disk Linux images).

| Method | Path |
|--------|------|
| GET | `/api/v1/ssh-keys` |
| POST | `/api/v1/ssh-keys` (generate) |
| POST | `/api/v1/ssh-keys/register` |
| DELETE | `/api/v1/ssh-keys/{id}` |

## Expose SSH (NodePort)

The API can publish the guest's SSH port on the cluster nodes:

```bash
# Status
curl -H "Authorization: Bearer $TOKEN" \
  https://iaas.example/api/v1/vms/web-1/ssh

# Expose
curl -X POST -H "Authorization: Bearer $TOKEN" \
  https://iaas.example/api/v1/vms/web-1/ssh
```

Expose returns `node_port`. The port stays the same when the VM stops, starts and gets another IP. Use with a registered key or the password set via cloud-init.

Connect to that port on **any** node of the cluster:

```bash
ssh -p <node_port> <guest-user>@<node>
```

For a VM on a tenant network, the operator runs a small relay pod on the node of the VM and sends the port to it:

- The guest sees the address of the relay in its logs, not the address of the client. Tools that block by client address, such as fail2ban, do not work through this port.
- Each exposed VM uses 1 pod, 10m CPU and 32Mi of the tenant quota, and 1 address of its network. The relay is removed while the VM is stopped.
- Nodes need the `tuning` CNI plugin. It is part of the standard CNI plugins that Multus setups install.

If the port does not answer, the `Instance` says why:

```bash
kubectl -n virtfoundry-tenant-<slug> get instances.virtfoundry.io web-1 \
  -o jsonpath='{.status.conditions[?(@.type=="SSHReachable")]}'
```

!!! note "Up to 0.14"
    Releases up to 0.14 have no relay: for a VM on a tenant network, the port only answers from the node that runs the VM ([core#299](https://github.com/virtfoundry/core/issues/299)).

!!! warning "Security"
    NodePort exposes SSH on the cluster node network. Prefer private Multus networks or a bastion in production — see [Topologies](../topologies.md).

## Related

- [Virtual machines](vms.md)
- [Images & templates](templates.md) — cloud-init capable images
