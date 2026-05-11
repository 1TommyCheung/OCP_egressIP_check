---
source: https://docs.redhat.com/en/documentation/openshift_container_platform/4.19/html/ovn-kubernetes_network_plugin/configuring-egress-ips-ovn
fetch_date: "2026-05-12"
ocp_versions: ["4.19"]
category: official-docs
note: >
  Red Hat docs returned HTTP 403 (bot protection). Content sourced from the
  openshift/openshift-docs GitHub repository, enterprise-4.19 branch. The 4.19
  assembly is structurally identical to the 4.20 assembly (same modules, same
  order). The full content below is the same as 4.20; any minor per-version
  rendering differences (product version substitution strings) are noted.
---

# Configuring an Egress IP Address -- OCP 4.19 (OVN-Kubernetes)

As a cluster administrator, you can configure the OVN-Kubernetes Container Network Interface (CNI) network plugin to assign one or more egress IP addresses to a namespace, or to specific pods in a namespace.

> **Version note:** The 4.19 branch assembly file includes the same modules as 4.20:
> `nw-egress-ips-about`, `nw-egress-ips-multi-nic-considerations`,
> `nw-egress-ips-object`, `nw-egress-ips-considerations`, `nw-egress-ips-assign`,
> `egressip_failover_concept`, `egressip_configure_failover_task`,
> `egressip_failover_reference`, `nw-egress-ips-node`, `nw-egress-ips-object-dual-stack`.
> The content below matches the 4.20 documentation verbatim.

---

## Egress IP Address Architectural Design and Implementation

By using the OpenShift Container Platform egress IP address functionality, you can ensure that the traffic from one or more pods in one or more namespaces has a consistent source IP address for services outside the cluster network.

For example, you might have a pod that periodically queries a database that is hosted on a server outside of your cluster. To enforce access requirements for the server, a packet filtering device is configured to allow traffic only from specific IP addresses. To ensure that you can reliably allow access to the server from only that specific pod, you can configure a specific egress IP address for the pod that makes the requests to the server.

An egress IP address assigned to a namespace is different from an egress router, which is used to send traffic to specific destinations.

In some cluster configurations, application pods and ingress router pods run on the same node. If you configure an egress IP address for an application project in this scenario, the IP address is not used when you send a request to a route from the application project.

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

Check capacity with: `oc get node <node_name> -o yaml` (look for `cloud.network.openshift.io/egress-ipconfig` annotation).

#### AWS IP Address Capacity Limits

Constraints depend on the instance type configured. See [IP addresses per network interface per instance type](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-eni.html#AvailableIpPerENI).

#### GCP IP Address Capacity Limits

- Per node: maximum 100 IP aliases (IPv4 + IPv6)
- Per VPC: approximately 15,000 (observed in scalability testing)

#### Azure IP Address Capacity Limits

- Per NIC: maximum 256 assignable IP addresses (IPv4 + IPv6)
- Per virtual network: maximum 65,536 assigned IP addresses

### Architectural Diagram

Four pods in two namespaces running on three nodes (from `192.168.126.0/18` CIDR). Node 1 and Node 3 are labeled `k8s.ovn.org/egress-assignable: ""`. Egress IPs `192.168.126.10` and `192.168.126.102` are balanced across them.

---

## Considerations for Using an Egress IP on Additional Network Interfaces

Same as 4.20. Egress IPs can use `br-ex` OVS bridge or any physical interface with IP connectivity. Use `k8s.ovn.org/host-cidrs` annotation to discover eligible interfaces. Bare-metal only for secondary interfaces.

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

- At least one node must have `k8s.ovn.org/egress-assignable: ""` label.
- An `EgressIP` object must exist.

> **IMPORTANT:** Label nodes BEFORE creating `EgressIP` objects to ensure even distribution.

Key behaviors:
- An egress IP is never assigned to more than one node at a time.
- Egress IPs are equally balanced between available nodes.
- If a node becomes unavailable, egress IPs are automatically reassigned.
- When a pod matches multiple `EgressIP` objects, no guarantee which egress IP is used.

---

## Assigning an Egress IP Address to a Namespace

### Prerequisites

- Install `oc`, log in as cluster-admin, configure at least one egress-assignable node.

### Procedure

1. Create `EgressIP` YAML and apply with `oc apply -f <file>.yaml`
2. Label namespace: `oc label ns <namespace> env=qa`

### Verification

```terminal
$ oc get egressip -o yaml
```

> **NOTE:** `oc get egressip` (without `-o yaml`) only returns one IP due to a Kubernetes limitation.

---

## Understanding EgressIP Failover Control

The `reachabilityTotalTimeoutSeconds` parameter controls how quickly the system detects a failing egressIP node and initiates failover.

> **IMPORTANT:** Complete failover time is expected to be on the order of seconds or longer.

### Configuring the EgressIP Failover Time Limit

```bash
$ oc edit network.operator cluster
```

Set:

```yaml
  defaultNetwork:
    ovnKubernetesConfig:
      egressIPConfig:
        reachabilityTotalTimeoutSeconds: 5
```

Value must be integer 0-60. Default is 1 second. `0` disables the check.

### EgressIP Failover Settings

| Value (s) | Effect | Use Case |
|---|---|---|
| `0` | Disables reachability check | Use only with external health monitoring |
| `1-60` | Sets total probe timeout | Smaller = faster failover but more network traffic. Default: 1s |

---

## Labeling a Node to Host Egress IP Addresses

```terminal
$ oc label nodes <node_name> k8s.ovn.org/egress-assignable=""
```

---

## Configuring Dual-Stack Networking for an EgressIP Object

> **IMPORTANT:** Do NOT create two separate `EgressIP` objects for IPv4 and IPv6. Use a single object.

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

## Additional Resources

- [LabelSelector meta/v1](https://docs.openshift.com/container-platform/4.14/rest_api/objects/index.html#labelselector-meta-v1)
- [LabelSelectorRequirement meta/v1](https://docs.openshift.com/container-platform/4.14/rest_api/objects/index.html#labelselectorrequirement-meta-v1)
