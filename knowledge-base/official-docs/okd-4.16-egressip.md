---
source: https://docs.okd.io/4.16/networking/ovn_kubernetes_network_provider/configuring-egress-ips-ovn.html
fetch_date: "2026-05-12"
ocp_versions: ["4.16"]
category: official-docs
note: >
  Content fetched from OKD 4.16 docs (docs.okd.io). OKD documentation is the
  community (upstream) equivalent of Red Hat OpenShift Container Platform docs.
  The content is generated from the same openshift/openshift-docs repository
  but rendered without Red Hat product-specific conditionals. OKD 4.16 structure
  matches OCP 4.16: uses the older nw-egress-ips-config-object module, no
  multi-NIC considerations, and has the HCP unsupported note.
---

# Configuring an Egress IP Address -- OKD 4.16 (OVN-Kubernetes)

As a cluster administrator, you can configure the OVN-Kubernetes Container Network Interface (CNI) network plugin to assign one or more egress IP addresses to a namespace, or to specific pods in a namespace.

> **IMPORTANT:** Configuring egress IPs is not supported for Hosted Control Planes clusters at this time.

---

## Egress IP Address Architectural Design and Implementation

By using the OKD egress IP address functionality, you can ensure that the traffic from one or more pods in one or more namespaces has a consistent source IP address for services outside the cluster network.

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

Secondary host network support:

| Platform | Supported |
|---|---|
| Bare metal | Yes |

> **IMPORTANT:** The assignment of egress IP addresses to control plane nodes with the EgressIP feature is not supported on a cluster provisioned on Amazon Web Services (AWS). ([BZ#2039656](https://bugzilla.redhat.com/show_bug.cgi?id=2039656)).

### Public Cloud Platform Considerations

```
IP capacity = public cloud default capacity - sum(current IP assignments)
```

Check capacity: `oc get node <node_name> -o yaml` -- inspect `cloud.network.openshift.io/egress-ipconfig` annotation.

Annotation fields:
- `interface`: Interface ID on AWS and Azure, interface name on GCP.
- `ifaddr`: Subnet mask for one or both IP address families.
- `capacity`: IP address capacity for the node.

#### Example annotation on AWS

```yaml
cloud.network.openshift.io/egress-ipconfig: [
  {
    "interface":"eni-078d267045138e436",
    "ifaddr":{"ipv4":"10.0.128.0/18"},
    "capacity":{"ipv4":14,"ipv6":15}
  }
]
```

#### Example annotation on GCP

```yaml
cloud.network.openshift.io/egress-ipconfig: [
  {
    "interface":"nic0",
    "ifaddr":{"ipv4":"10.0.128.0/18"},
    "capacity":{"ip":14}
  }
]
```

#### AWS IP Address Capacity Limits

Depends on instance type. See [IP addresses per network interface per instance type](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-eni.html#AvailableIpPerENI).

#### GCP IP Address Capacity Limits

- Per node: maximum 100 IP aliases (IPv4 + IPv6)
- Per VPC: approximately 15,000

#### Azure IP Address Capacity Limits

- Per NIC: maximum 256 assignable IP addresses
- Per virtual network: maximum 65,536

### Assignment of Egress IPs to Pods

- At least one node must have `k8s.ovn.org/egress-assignable: ""` label.
- An `EgressIP` object must exist.

> **IMPORTANT:** Label nodes BEFORE creating `EgressIP` objects to ensure even distribution.

### Assignment of Egress IPs to Nodes

- An egress IP is never assigned to more than one node at a time.
- Egress IPs are equally balanced between available nodes.
- No node hosts more than one IP from the same `EgressIP` object.
- Automatic reassignment on node failure.
- No guarantee which egress IP is used when a pod matches multiple `EgressIP` objects.

### Architectural Diagram

Four pods in two namespaces (`env: prod`) on three nodes from `192.168.126.0/18`. Node 1 and Node 3 labeled `k8s.ovn.org/egress-assignable: ""`.

#### Namespace objects

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: namespace1
  labels:
    env: prod
---
apiVersion: v1
kind: Namespace
metadata:
  name: namespace2
  labels:
    env: prod
```

#### EgressIP object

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

## The egressIPConfig Object

The `reachabilityTotalTimeoutSeconds` parameter configures the EgressIP node reachability check total timeout in seconds. If the EgressIP node cannot be reached within this timeout, the node is declared down.

Default: `1` second. A value of `0` disables the reachability check.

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
      egressIPConfig:
        reachabilityTotalTimeoutSeconds: 5
      gatewayConfig:
        routingViaHost: false
      genevePort: 6081
```

Value: integer `0` to `60`.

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

## Next Steps

- [Assigning egress IPs](https://docs.okd.io/4.16/networking/ovn_kubernetes_network_provider/assigning-egress-ips-ovn.html)

---

## Additional Resources

- [LabelSelector meta/v1](https://docs.openshift.com/container-platform/4.14/rest_api/objects/index.html#labelselector-meta-v1)
- [LabelSelectorRequirement meta/v1](https://docs.openshift.com/container-platform/4.14/rest_api/objects/index.html#labelselectorrequirement-meta-v1)
