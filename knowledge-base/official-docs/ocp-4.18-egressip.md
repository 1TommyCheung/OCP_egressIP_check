---
source: https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html/ovn-kubernetes_network_plugin/configuring-egress-ips-ovn
fetch_date: "2026-05-12"
ocp_versions: ["4.18"]
category: official-docs
note: >
  Red Hat docs returned HTTP 403 (bot protection). Content sourced from the
  openshift/openshift-docs GitHub repository, enterprise-4.18 branch.
  Compared to 4.19/4.20: the 4.18 assembly places the failover and dual-stack
  sections AFTER node labeling (different ordering), and the failover sections
  are not separated from ROSA with the openshift-rosa-hcp conditional.
---

# Configuring an Egress IP Address -- OCP 4.18 (OVN-Kubernetes)

As a cluster administrator, you can configure the OVN-Kubernetes Container Network Interface (CNI) network plugin to assign one or more egress IP addresses to a namespace, or to specific pods in a namespace.

> **Key differences from 4.19/4.20:**
> - Section ordering: Node labeling comes before dual-stack and failover sections
> - The `openshift-rosa-hcp` conditional was not yet applied to failover sections
> - Multi-NIC considerations module is included (same as 4.19/4.20)
> - Failover concept/configuration/reference modules are present (same content)

---

## Egress IP Address Architectural Design and Implementation

By using the OpenShift Container Platform egress IP address functionality, you can ensure that the traffic from one or more pods in one or more namespaces has a consistent source IP address for services outside the cluster network.

> **IMPORTANT:** Egress IP addresses must not be configured in any Linux network configuration files, such as `ifcfg-eth0`.

### Platform Support

| Platform | Supported |
|---|---|
| Bare metal | Yes |
| VMware vSphere | Yes |
| Red Hat OpenStack Platform (RHOSP) | Yes |
| Amazon Web Services (AWS) | Yes |
| Google Cloud Platform (GCP) | Yes |
| Microsoft Azure | Yes |
| IBM Z and IBM LinuxONE | Yes |
| IBM Z and IBM LinuxONE for RHEL KVM | Yes |
| IBM Power | Yes |
| Nutanix | Yes |

> **IMPORTANT:** Support for egress IP addresses in Microsoft Azure is restricted to the infra subnet.

Secondary host network support:

| Platform | Supported |
|---|---|
| Bare metal | Yes |

> **IMPORTANT:** The assignment of egress IP addresses to control plane nodes with the EgressIP feature is not supported on AWS. ([BZ#2039656](https://bugzilla.redhat.com/show_bug.cgi?id=2039656)).

### Public Cloud Platform Considerations

```
IP capacity = public cloud default capacity - sum(current IP assignments)
```

Check capacity: `oc get node <node_name> -o yaml` -- inspect `cloud.network.openshift.io/egress-ipconfig` annotation.

- **AWS**: Capacity depends on instance type. See [AWS docs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-eni.html#AvailableIpPerENI).
- **GCP**: Max 100 IP aliases per node; ~15,000 per VPC.
- **Azure**: Max 256 IPs per NIC; 65,536 per virtual network.

> **NOTE:** The OpenStack egress IP feature creates a Neutron reservation port called `egressip-<IP address>`. When an egress IP moves between nodes (e.g., node failover), the reservation port is removed and recreated, breaking floating IP associations.

### Architectural Diagram

Four pods in two namespaces (`env: prod`) on three nodes from `192.168.126.0/18`. Node 1 and Node 3 labeled `k8s.ovn.org/egress-assignable: ""`. Egress IPs: `192.168.126.10` (Node 1) and `192.168.126.102` (Node 3).

```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressIP
metadata:
  name: egressips-prod
spec:
  egressIPs:
  - 192.168.126.10
  - 192.168.126.102
  namespaceSelector:
    matchLabels:
      env: prod
status:
  items:
  - node: node1
    egressIP: 192.168.126.10
  - node: node3
    egressIP: 192.168.126.102
```

---

## Considerations for Using an Egress IP on Additional Network Interfaces

Same content as 4.19/4.20. Egress IPs can use `br-ex` OVS bridge or physical interfaces with IP connectivity. Secondary NIC egress is bare-metal only.

Key annotations:
- `k8s.ovn.org/node-primary-ifaddr` -- primary interface subnet
- `k8s.ovn.org/host-cidrs` -- all interface addresses and subnets

Requirements for secondary NIC egress:
- Bare-metal cluster only
- Pods must not be host-networked
- Node Tuning Operator required for IP forwarding on secondary NIC
- Gateway must exist in main routing table

---

## EgressIP Object

```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressIP
metadata:
  name: <name>
spec:
  egressIPs:
  - <ip_address>
  namespaceSelector:
    ...
  podSelector:
    ...
```

> **IMPORTANT:** Do not create egress rules that force all namespaces to use the same outbound IP address. This can crash the hosting node during high traffic.

### Example with podSelector

```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressIP
metadata:
  name: egress-group1
spec:
  egressIPs:
  - 192.168.126.11
  - 192.168.126.102
  podSelector:
    matchLabels:
      app: web
  namespaceSelector:
    matchLabels:
      env: prod
```

### Example with matchExpressions

```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressIP
metadata:
  name: egress-group2
spec:
  egressIPs:
  - 192.168.127.30
  - 192.168.127.40
  namespaceSelector:
    matchExpressions:
    - key: environment
      operator: NotIn
      values:
      - development
```

---

## Assignment of Egress IPs to a Namespace, Nodes, and Pods

Identical to 4.19/4.20:
- At least one node must have `k8s.ovn.org/egress-assignable: ""` label
- Label nodes BEFORE creating EgressIP objects
- IPs are equally balanced, never assigned to more than one node
- Automatic reassignment on node failure

---

## Assigning an Egress IP Address to a Namespace

### Prerequisites

- Install `oc`, log in as cluster-admin, configure at least one egress-assignable node.

### Procedure

1. Create `EgressIP` YAML:

   ```yaml
   apiVersion: k8s.ovn.org/v1
   kind: EgressIP
   metadata:
     name: egress-project1
   spec:
     egressIPs:
     - 192.168.127.10
     - 192.168.127.11
     namespaceSelector:
       matchLabels:
         env: qa
   ```

2. Apply: `oc apply -f <file>.yaml`
3. Label namespace: `oc label ns <namespace> env=qa`

### Verification

```terminal
$ oc get egressip -o yaml
```

---

## Labeling a Node to Host Egress IP Addresses

```terminal
$ oc label nodes <node_name> k8s.ovn.org/egress-assignable=""
```

Or via YAML:

```yaml
apiVersion: v1
kind: Node
metadata:
  labels:
    k8s.ovn.org/egress-assignable: ""
  name: <node_name>
```

---

## Configuring Dual-Stack Networking for an EgressIP Object

> **IMPORTANT:** Red Hat does not support creating two `EgressIP` objects to represent dual-stack networking capabilities.

```yaml
kind: EgressIP
metadata:
  name: egressip-dual
spec:
  egressIPs:
    - 192.168.118.30
    - 2600:52:7:94::30
  namespaceSelector:
    matchLabels:
      env: qa
  podSelector:
    matchLabels:
      egressip: ds
```

---

## Understanding EgressIP Failover Control

The `reachabilityTotalTimeoutSeconds` parameter controls how quickly the system detects a failing egressIP node and initiates failover.

> **IMPORTANT:** Complete failover time from node failure to recovery on a new node is expected to be on the order of seconds or longer.

### Configuring the EgressIP Failover Time Limit

```bash
$ oc edit network.operator cluster
```

```yaml
  defaultNetwork:
    ovnKubernetesConfig:
      egressIPConfig:
        reachabilityTotalTimeoutSeconds: 5
```

Value: integer 0-60. Default: 1 second. `0` disables the check.

### EgressIP Failover Settings

| Value (s) | Effect | Use Case |
|---|---|---|
| `0` | Disables reachability check | Use only with external health monitoring |
| `1-60` | Sets total probe timeout | Smaller = faster failover, more network traffic. Default: 1s |

---

## Additional Resources

- [LabelSelector meta/v1](https://docs.openshift.com/container-platform/4.14/rest_api/objects/index.html#labelselector-meta-v1)
- [LabelSelectorRequirement meta/v1](https://docs.openshift.com/container-platform/4.14/rest_api/objects/index.html#labelselectorrequirement-meta-v1)
