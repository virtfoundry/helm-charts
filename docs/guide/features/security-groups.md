# Security groups

Security groups are tenant-scoped sets of firewall rules, stored as `SecurityGroup` CRs and rendered as Kubernetes **NetworkPolicy** objects.

!!! warning "Not enforced on VMs yet"
    A security group does not filter traffic on VM networks today. VMs attach to Multus bridges, and a NetworkPolicy only filters the pod network. Use a firewall inside the guest to limit ports. Isolation between tenants does not depend on security groups: each tenant has its own bridge.

    With operator reconcile (the default), versions after 0.13 answer 400 to a VM deploy that sends `security_group_ids`. Earlier versions accept the field and ignore it. Progress: [core#293](https://github.com/virtfoundry/core/issues/293).

## Defaults

On tenant bootstrap, VirtFoundry creates a `default` security group (TCP 80 ingress). Admins can add groups and rules.

## UI

**Network → Security groups** (`/security-groups`)

1. Create a group (name, description, optional VPC link)
2. Edit **rules** (direction, protocol, ports, CIDR)

## API

| Method | Path |
|--------|------|
| GET | `/api/v1/security-groups` |
| POST | `/api/v1/security-groups` |
| PATCH | `/api/v1/security-groups/{id}` |
| DELETE | `/api/v1/security-groups/{id}` |

Permission: `security_groups:read` / `security_groups:write`.

## Mental model

```text
SecurityGroup CR (tenant namespace)
        │
        ▼
NetworkPolicy in tenant namespace
        │
        ▼
Pod network only (not the VM's Multus NIC)
```

## Related platform NetworkPolicies

ISO HTTP imports use a separate egress policy on **CDI importer** pods (`virtfoundry-cdi-importer-egress` in each tenant namespace). That is not a security group — see [Images and templates → CDI importer egress](templates.md#cdi-importer-egress).

## Related

- [VPCs & networks](networking.md)
- [Auth & IAM](iam.md) — who can edit groups
