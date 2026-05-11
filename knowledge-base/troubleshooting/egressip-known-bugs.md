---
source: compiled from GitHub PRs, Red Hat errata, Jira, web research
fetch_date: 2026-05-12
category: troubleshooting
description: "Comprehensive EgressIP bug matrix across OCP versions — conntrack, stale SNAT, failover, dual-assignment, database issues"
---

# Known EgressIP Bugs — Comprehensive Version Matrix

## Bugs NOT fixed in 4.20.5 (require upgrade to 4.20.8+)

| Bug ID | Summary | Root Cause | Fixed In | Impact |
|--------|---------|------------|----------|--------|
| **OCPBUGS-62273** | Stale GARP after node reboot/pod restart | ovn-controller reads stale SB DB before ovnkube-controller syncs, sends incorrect GARPs for EgressIPs that may have moved | **4.20.8** | Upstream ARP points to wrong node after reboot |
| **OCPBUGS-65618** | EgressIP failover sends GARP with 0.0.0.0 | `net.ParseIP()` returns 16-byte IPv6-mapped format; code extracts wrong bytes | **4.20.8+** | Failover causes extended downtime, no reassignment |
| **OCPBUGS-63234** | IPv6 EgressIP failover fails permanently | DAD incorrectly disables EgressIPv6 when briefly on both nodes during failover | **4.20.9+** | IPv6 EgressIP fails over once and never recovers |
| **OCPBUGS-64855/63686** | Stale SNAT+LRP during failover + controller restart | Simultaneous node reboot + controller restart → stale informer cache → old SNAT/LRP persist | **4.20.8+** | Traffic routes to wrong node after failover |
| **OCPBUGS-61864** | Duplicate EgressIP from route add/delete | Route change causes link to temporarily disappear; `isEgressIPOnLink` fails; sync drops from queue without cleanup | **4.20.13+** | EgressIP assigned to multiple nodes |
| **OCPBUGS-49368** | Duplicate EgressIP on multiple workers | Same EIP attached to multiple worker nodes simultaneously | **4.20.14+** | Intermittent drops, wrong source IP |
| **OCPBUGS-65688/66235** | CPIC assignment fails on node removal | CloudPrivateIPConfig created but cloud assignment fails when node removed; later reconciliation fails with "already exists" | **4.20.11+** | EgressIP stuck unassigned on AWS |
| **OCPBUGS-66049** | Stale conntrack UDP for deleted DNS pods | Conntrack cleanup uses endpoint port instead of service port | **4.20.11** | DNS failures after DNS pod restart |
| **OCPBUGS-77357** | Stale conntrack UDP for NodePorts | EndpointSlice update doesn't flush entries for removed endpoints on different nodes | **4.20.15+** | Stale connections to old backends |
| **OCPBUGS-82115** | EgressIP secondary network bridge config | Skip bridge configuration for secondary network IPs (critical severity) | **Late 4.20.z** | EgressIP on UDN broken |

## Bugs FIXED in 4.20.5 or earlier (in 4.20.0 GA or early z-streams)

| Bug ID | Summary | Fixed In |
|--------|---------|----------|
| OCPBUGS-62336 | EgressIP controller deadlock — concurrent pod/EgressIP events lock nodes in different orders | 4.20.0 GA |
| OCPBUGS-63631 | Pending pods included in EgressIP status updates | 4.20.3 |
| OCPBUGS-59531 | Startup syncer regression — removes valid OVN constructs at startup (UDN refactor bug) | 4.18.22 (inherited by 4.20) |
| OCPBUGS-53028/56506 | Multi-NIC: rules using priority 100 conflict with legacy IPT | 4.20.0 GA |
| OCPBUGS-15140 | Stale SNAT entries for completed pods | 4.13 |
| OCPBUGS-7317 | Stale EgressIP SNAT entries by node | 4.12 |
| OCPBUGS-1520 | Incorrect SNAT logic for EgressIPs | 4.11 |
| OCPBUGS-48828 | Dual-stack: wrong IP family SNAT deleted | 4.17 |
| OCPBUGS-38705 | Stale LRP nexthops when node deleted | 4.16 |
| OCPBUGS-17123 | Stale EgressIP status after master restart | 4.13 |
| BZ#2105265 | Stale conntrack entries with ECMP routes | 4.11 |
| BZ#1976215 | Dual-node EgressIP attachment (original) | 4.9 |

---

## Conntrack / OVN Database Diagnostics

### Inspecting OVN NB Database for stale SNAT

Adapted from KB 6247851 for OCP 4.20 (no `ovnkube-master` pod):

```bash
OVN_POD=$(oc get pods -n openshift-ovn-kubernetes -l app=ovnkube-node -o jsonpath='{.items[0].metadata.name}')

# Method 1: ovn-nbctl (human-readable)
oc exec -n openshift-ovn-kubernetes $OVN_POD -c ovnkube-controller -- \
  ovn-nbctl --no-leader-only lr-nat-list GR_<NODE_NAME>

# Method 2: ovsdb-client dump (raw database, shows k8s.ovn.org labels)
oc exec -n openshift-ovn-kubernetes $OVN_POD -c nbdb -- \
  ovsdb-client dump unix:/var/run/ovn/ovnnb_db.sock OVN_Northbound NAT 2>&1 | \
  grep -i "egressip\|snat"
```

**Stale SNAT indicators:**
- SNAT entry on a GR for a node that is NOT the assigned egress node
- SNAT `external_ip` is a node IP instead of the EgressIP
- SNAT `logical_ip` is a pod IP that no longer exists
- Same EgressIP appears in NAT list of multiple GRs
- `k8s.ovn.org/owner-type` says EgressIP but the referenced pod/namespace doesn't match

### Inspecting conntrack entries

```bash
# Conntrack entries in zone 64000 (EgressIP SNAT zone)
oc exec -n openshift-ovn-kubernetes $OVN_POD -c ovn-controller -- \
  conntrack -L --zone 64000 2>&1 | head -20

# Filter for EgressIP-specific entries
oc exec -n openshift-ovn-kubernetes $OVN_POD -c ovn-controller -- \
  conntrack -L --zone 64000 -p tcp 2>&1 | grep "<EGRESS_IP>"

# Count total entries
oc exec -n openshift-ovn-kubernetes $OVN_POD -c ovn-controller -- \
  conntrack -C 2>&1
```

**Stale conntrack indicators:**
- Entries with `src=<OLD_EGRESS_IP>` after EgressIP was changed
- Entries in `TIME_WAIT` or `CLOSE` state that persist for abnormally long
- Entries referencing a destination that should be blocked by EgressFirewall
- Unusually high conntrack count (> 10000 on a node with few pods)

### Remediation: Flush conntrack + force OVN reconciliation

```bash
# Step 1: Flush stale conntrack in EgressIP zone (drops active connections briefly)
oc exec -n openshift-ovn-kubernetes $OVN_POD -c ovn-controller -- \
  conntrack -F --zone 64000

# Step 2: Restart ovnkube-node pod to force full OVN reconciliation
oc delete pod <OVNKUBE_NODE_POD> -n openshift-ovn-kubernetes

# Step 3 (nuclear): If individual pod restart doesn't help, restart all OVN pods
oc delete pods -n openshift-ovn-kubernetes -l app=ovnkube-node
oc delete pods -n openshift-ovn-kubernetes -l app=ovnkube-control-plane
```

### Red Hat KB Articles for EgressIP

- [KB 6247851 — EgressIP with OVN-K causes connectivity issues](https://access.redhat.com/solutions/6247851)
- [KB 6979823 — nodeIP instead of egressIP, incorrect NAT entries](https://access.redhat.com/solutions/6979823)
- [KB 7125049 — EgressIP traffic flow interrupted or failing intermittently](https://access.redhat.com/solutions/7125049)
- [KB 7124817 — EgressIP not working after migrating to 4.18](https://access.redhat.com/solutions/7124817)
- [KB 6664731 — Duplicate EgressIP node assignments](https://access.redhat.com/solutions/6664731)
- [KB 7005481 — How to validate EgressIP is working/assigned properly](https://access.redhat.com/solutions/7005481)

---

## Recommendation by Customer Version

| Version | Status | Action |
|---------|--------|--------|
| 4.20.0–4.20.7 | Missing critical EgressIP fixes | Upgrade to 4.20.8+ minimum |
| 4.20.8–4.20.10 | Has GARP/failover fixes, missing conntrack + CPIC fixes | Upgrade to 4.20.11+ |
| 4.20.11–4.20.14 | Has conntrack fixes, missing duplicate EIP fixes | Upgrade to 4.20.15+ |
| 4.20.15+ | Has all known EgressIP fixes | Current recommended minimum |
| 4.20.21 | Latest z-stream | Best option |
