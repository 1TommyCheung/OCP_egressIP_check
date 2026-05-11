---
source: https://docs.redhat.com/en/documentation/openshift_container_platform/4.16/html/networking/ovn-kubernetes-network-plugin
fetch_date: "2026-05-12"
ocp_versions: ["4.16"]
category: official-docs
note: >
  Red Hat docs returned HTTP 403 (bot protection). Content sourced from the
  openshift/openshift-docs GitHub repository, enterprise-4.16 branch.
  This file combines the OVN-Kubernetes architecture overview and the
  EgressIP-specific content. Key difference from 4.18+: no multi-NIC
  considerations module, no failover concept/task/reference modules; instead
  uses the older nw-egress-ips-config-object module for reachabilityTotalTimeoutSeconds.
  HCP (Hosted Control Planes) egress IP was explicitly marked unsupported.
---

# OVN-Kubernetes Network Plugin -- OCP 4.16

## About the OVN-Kubernetes Network Plugin

The OpenShift Container Platform cluster uses a virtualized network for pod and service networks.

Part of OpenShift Networking, the OVN-Kubernetes network plugin is the default network provider for OpenShift Container Platform. OVN-Kubernetes is based on Open Virtual Network (OVN) and provides an overlay-based networking implementation. A cluster that uses the OVN-Kubernetes plugin also runs Open vSwitch (OVS) on each node. OVN configures OVS on each node to implement the declared network configuration.

> **NOTE:** OVN-Kubernetes is the default networking solution for OpenShift Container Platform and Single Node OpenShift deployments.

OVN-Kubernetes, which arose from the OVS project, uses many of the same constructs, such as open flow rules, to decide how packets travel through the network. For more information, see the [Open Virtual Network website](https://www.ovn.org/en/).

OVN-Kubernetes is a series of daemons for OVS that transform virtual network configurations into `OpenFlow` rules. `OpenFlow` is a protocol for communicating with network switches and routers, providing a means for remotely controlling the flow of network traffic on a network device.

OVN-Kubernetes provides more of the advanced functionality not available with `OpenFlow`. OVN supports distributed virtual routing, distributed logical switches, access control, Dynamic Host Configuration Protocol (DHCP), and DNS. OVN implements distributed virtual routing within logic flows that equate to open flows.

OVN-Kubernetes runs a daemon on each node. There are daemon sets for the databases and for the OVN controller that run on every node. The OVN controller programs the Open vSwitch daemon on the nodes to support the following network provider features:

- Egress IPs
- Firewalls
- Hardware offloading
- Hybrid networking
- Internet Protocol Security (IPsec) encryption
- IPv6
- Multicast
- Network policy and network policy logs
- Routers

---

## Configuring an Egress IP Address -- OCP 4.16

As a cluster administrator, you can configure the OVN-Kubernetes Container Network Interface (CNI) network plugin to assign one or more egress IP addresses to a namespace, or to specific pods in a namespace.

> **IMPORTANT:** Configuring egress IPs is not supported for Hosted Control Planes (HCP) clusters at this time. (This restriction was later removed in 4.18+.)

### Key Differences from 4.18/4.19/4.20

1. **No multi-NIC considerations** -- The module `nw-egress-ips-multi-nic-considerations` does not exist in 4.16.
2. **No separate failover concept/task/reference modules** -- Uses the older `nw-egress-ips-config-object` module instead.
3. **No `nw-egress-ips-considerations` module** -- Assignment behavior is documented inline within `nw-egress-ips-about`.
4. **No `nw-egress-ips-assign` module** -- Assigning procedure was in a separate page (`assigning-egress-ips-ovn`).
5. **HCP not supported** -- Explicit note about Hosted Control Planes.
6. **Section ordering**: About > Object > Dual-stack > Config object > Node labeling > Next steps.

---

### Egress IP Address Architectural Design and Implementation

Same architectural overview as later versions. Uses `k8s.ovn.org/egress-assignable: ""` node label.

#### Platform Support (4.16)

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

Secondary host network support:

| Platform | Supported |
|---|---|
| Bare metal | Yes |

> **IMPORTANT:** The assignment of egress IP addresses to control plane nodes is not supported on AWS. ([BZ#2039656](https://bugzilla.redhat.com/show_bug.cgi?id=2039656)).

#### Public Cloud Considerations

Same as later versions:
- **AWS**: Instance-type dependent. See [AWS docs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-eni.html#AvailableIpPerENI).
- **GCP**: Max 100 IP aliases per node; ~15,000 per VPC.
- **Azure**: Max 256 IPs per NIC; 65,536 per virtual network.

#### Assignment of Egress IPs to Pods and Nodes

(In 4.16, this content was in the `nw-egress-ips-about` module itself.)

- At least one node must have `k8s.ovn.org/egress-assignable: ""` label.
- An egress IP is never assigned to more than one node at a time.
- Egress IPs are equally balanced between available nodes.
- No node hosts more than one IP from the same `EgressIP` object.
- Automatic reassignment on node failure.
- No guarantee which egress IP is used when a pod matches multiple `EgressIP` objects.

> **IMPORTANT:** Label nodes BEFORE creating `EgressIP` objects to ensure even distribution.

---

### EgressIP Object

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

#### Example with podSelector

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

#### Example with matchExpressions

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

### Configuring Dual-Stack Networking for an EgressIP Object

Present in 4.16. Same procedure: single `EgressIP` object with both IPv4 and IPv6 addresses.

> **IMPORTANT:** Do not create two separate `EgressIP` objects for IPv4 and IPv6.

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

### The egressIPConfig Object (4.16 version)

In 4.16, the `reachabilityTotalTimeoutSeconds` configuration was documented via the `nw-egress-ips-config-object` module (replaced in 4.18+ by the failover concept/task/reference modules).

The `reachabilityTotalTimeoutSeconds` parameter configures the EgressIP node reachability check total timeout in seconds. If the EgressIP node cannot be reached within this timeout, the node is declared down.

Setting a large value might cause the EgressIP implementation to react slowly to node changes.

If you omit the `reachabilityTotalTimeoutSeconds` parameter, the platform chooses a reasonable default value (currently `1` second). A value of `0` disables the reachability check for the EgressIP node.

```yaml
apiVersion: operator.openshift.io/v1
kind: Network
metadata:
  name: cluster
spec:
  clusterNetwork:
  - cidr: 10.128.0.0/14
    hostPrefix: 23
  defaultNetwork:
    ovnKubernetesConfig:
      egressIPConfig:         # <1>
        reachabilityTotalTimeoutSeconds: 5   # <2>
      gatewayConfig:
        routingViaHost: false
      genevePort: 6081
```

1. The `egressIPConfig` holds the configurations for the options of the `EgressIP` object.
2. The value for `reachabilityTotalTimeoutSeconds` accepts integer values from `0` to `60`. A value of `0` disables the reachability check. Values `1` to `60` set the timeout in seconds.

---

### Labeling a Node to Host Egress IP Addresses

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

### Next Steps (in 4.16)

In 4.16, the assigning procedure was on a separate page: [Assigning egress IPs](https://docs.openshift.com/container-platform/4.16/networking/ovn_kubernetes_network_provider/assigning-egress-ips-ovn.html).

The procedure is the same as documented for 4.18+:

1. Create `EgressIP` object YAML
2. `oc apply -f <file>.yaml`
3. Label namespace: `oc label ns <namespace> env=qa`
4. Verify: `oc get egressip -o yaml`

---

## OVN-Kubernetes Architecture Overview

### Daemon Architecture

OVN-Kubernetes runs a daemon on each node with:
- DaemonSets for the OVN databases
- DaemonSets for the OVN controller on every node

The OVN controller programs OVS on each node.

### Key Network Features

- Egress IPs
- Egress Firewall
- Hardware offloading
- Hybrid networking
- IPsec encryption
- IPv6 and dual-stack
- Multicast
- Network policy and logging
- Distributed virtual routing
- Distributed logical switches
- Access control
- DHCP and DNS

### Related Documentation Sections (in 4.16)

- OVN-Kubernetes architecture assembly
- Traffic tracing with ovntrace
- Troubleshooting OVN-Kubernetes
- Configuring egress services
- Configuring egress firewalls
- Hybrid networking
- IPv4/IPv6 dual-stack conversion
- Gateway configuration
- Internal subnet configuration
- Multicast configuration
- Network flow tracking
- Migration from OpenShift SDN

---

## Additional Resources

- [LabelSelector meta/v1](https://docs.openshift.com/container-platform/4.14/rest_api/objects/index.html#labelselector-meta-v1)
- [LabelSelectorRequirement meta/v1](https://docs.openshift.com/container-platform/4.14/rest_api/objects/index.html#labelselectorrequirement-meta-v1)
