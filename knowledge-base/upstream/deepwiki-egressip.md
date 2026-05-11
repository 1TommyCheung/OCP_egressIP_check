---
source: https://deepwiki.com/openshift/ovn-kubernetes/4.1-egressip
fetch_date: 2026-05-12
category: upstream
description: "DeepWiki auto-generated walkthrough of EgressIP source code and controller flow"
---

# EgressIP Feature in OVN-Kubernetes (DeepWiki)

> Auto-generated walkthrough from DeepWiki. For the authoritative upstream design doc, see `ovn-k-egressip-design.md`.

## Overview

The EgressIP feature in OVN-Kubernetes allows administrators to assign specific IP addresses as egress points for outbound traffic from selected pods in your cluster. This mechanism ensures external services receive traffic from predictable IP addresses rather than dynamic node IPs.

Key use cases include:
- IP whitelisting by external services
- Compliance and audit requirements
- Stable outbound identity for security
- Workload traffic identification by source IP

## Architecture

### Core Components

**EgressIPController** serves as the central orchestrator, reconciling EgressIP resources and managing pod assignments. The system employs three critical caching mechanisms:

1. `egressIPCache` - Synchronizes EgressIP resource processing
2. `podAssignment` - Tracks pod-to-EgressIP mappings
3. `nodeZoneState` - Maintains node availability information

**OVN Configuration Elements** include logical router policies (priorities 30 and 101), NAT rules for SNAT translation, and QoS rules for traffic marking.

### Address Set Management

Two primary address sets handle IP grouping:
- `EgressIPServedPodsAddrSetName` - Contains IPs of pods using EgressIP
- `NodeIPAddrSetName` - Contains IPs of egress-capable nodes

## Source Code Files and References

### Core Implementation Files
- `go-controller/pkg/ovn/egressip.go` -- primary EgressIPController implementation
- `go-controller/pkg/ovn/egressip_test.go` -- unit tests
- `go-controller/pkg/ovn/egressgw.go` -- egress gateway integration
- `go-controller/pkg/ovn/egressgw_test.go`
- `go-controller/pkg/ovn/gress_policy.go` -- network policy integration
- `go-controller/pkg/ovn/master.go` -- master/leader election and startup
- `go-controller/pkg/ovn/namespace.go` -- namespace watcher integration
- `go-controller/pkg/ovn/pods.go` -- pod watcher integration
- `go-controller/pkg/ovn/ovn.go` -- top-level OVN controller wiring

### Test and Utility Files
- `test/e2e/egressip.go` -- end-to-end tests
- `test/e2e/egress_firewall.go`
- `test/e2e/egress_services.go`
- `go-controller/pkg/util/net.go` -- networking utilities
- `test/scripts/e2e-cp.sh`

## EgressIPController Reconciliation Flow

The controller reconciles changes through these key processes:

1. **EgressIP Resource Processing** -- Responds to create/update/delete events on EgressIP custom resources. The cluster manager component populates the `status` field with node assignments, which the controller then processes to configure OVN.

2. **Namespace Monitoring** -- Tracks namespace selector changes. When a namespace's labels change, the controller re-evaluates which EgressIP objects match and updates OVN policies accordingly.

3. **Pod Assignment Tracking** -- Maintains pod-to-EgressIP mappings via the `podAssignment` cache. When pod configurations change, the controller updates corresponding OVN policies and NAT rules.

4. **Node Eligibility Evaluation** -- Validates nodes have the `k8s.ovn.org/egress-assignable` label. Assignment is based on:
   - Node eligibility (required label present)
   - Current load distribution across nodes
   - IP family compatibility (IPv4/IPv6)
   - Local zone presence (in interconnect mode)

5. **OVN Configuration Synchronization** -- Updates logical router policies and NAT rules in the OVN Northbound database.

6. **Zone State Management** -- Maintains `nodeZoneState` for interconnect scenarios, coordinating between zones for assignments.

## OVN Logical Router Policy Configuration

### Reroute Policies (Priority 30)
- **Function:** Redirect traffic from selected pods to nodes hosting EgressIPs
- **Match criteria:** Source IPs from `EgressIPServedPodsAddrSetName`
- **Action:** Reroute to the management port IP of the egress node (or join subnet IP for primary network)

### No-reroute Policies (Priority 101)
- **Function:** Prevent pod-to-pod or pod-to-node traffic from being redirected
- **Match criteria:** Traffic where both source and destination are within cluster subnets or node IPs
- **Action:** Allow (bypass reroute rules)

> **Note:** The upstream design doc (see `ovn-k-egressip-design.md`) uses priorities 100 and 102 for the cluster default network. The priorities 30 and 101 referenced by DeepWiki may reflect a different code path, version, or UDN context. Always verify against the running cluster with `ovn-nbctl lr-policy-list ovn_cluster_router`.

## NAT/SNAT Configuration

SNAT rules translate pod source IPs to assigned EgressIPs for external traffic:
- Rules are configured per pod on the gateway router of the egress node
- Specific EgressIP mapping is established during controller reconciliation
- For the cluster default network: standard `lr-nat` SNAT entries on `GR_<node>`
- For primary UDN: logical router policies on `GR_<network>_<node>` instead of NAT entries

## Special Cases and Handling

### Interconnect Mode
- Coordination across multiple zones for EgressIP assignments
- `nodeZoneState` cache tracks which zone each node belongs to
- Cross-zone traffic handling requires additional routing considerations

### IP Family Support
- Both IPv4 and IPv6 configurations are handled
- Address sets are maintained per IP family
- IP family consistency is mandatory within an EgressIP resource

### Conflict Resolution
- Manages multiple EgressIP assignments consistently
- Ensures deterministic behavior when multiple EgressIP objects match the same pod

### Node Failover
- Automatic reassignment when egress nodes fail
- Reachability is checked periodically (every 5 seconds by default)
- Uses gRPC health checks or TCP DISCARD port probing

## QoS Rules

Traffic marking is used for correct handling of EgressIP traffic:
- Packet mark `1008` (`0x3f0`) is used for pod-to-node-IP traffic to bypass EgressIP SNAT
- QoS rules coordinate with OVS flow rules on `breth0` for proper traffic classification

## Configuration

Nodes must be labeled for participation:
```shell
kubectl label nodes <node_name> k8s.ovn.org/egress-assignable=""
```

Once configured, the EgressIP resource `status` field displays assigned nodes and their corresponding EgressIPs.

## Limitations

- EgressIPs require network routing availability on the assigned subnet
- Node label requirements restrict assignment flexibility
- Traffic updates may disrupt existing connections during failover
- IP family consistency is mandatory within a single EgressIP resource
- NAT operations impose minor performance overhead
- Layer 2 and Localnet topologies are not supported
- Secondary host interface EgressIP is unsupported for user defined networks
