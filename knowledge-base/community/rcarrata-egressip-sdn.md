---
source: https://rcarrata.com/openshift/egress_ip/
fetch_date: 2026-05-12
category: community
description: "Deep Dive of Egress IP with OpenShift SDN CNI — useful for SDN-vs-OVN comparison"
---

# Deep Dive of Egress IP in OpenShift 4 with OpenShift SDN CNI

## Overview

When workloads in an OpenShift cluster reach external resources, cluster egress traffic is NAT'ed to the node IP by default. This prevents external hosts and firewalls from distinguishing traffic by pod or workload, since the source IP depends on which OpenShift node runs the workload.

## Egress IP in OpenShift 4

"Egress IPs is an OpenShift feature that allows for the assignment of an IP to a namespace" so all outbound traffic appears to originate from that static IP address, regardless of which node the workload runs on. This enables firewall whitelisting and traffic control based on predictable source IPs.

Egress IP addresses are implemented as additional IP addresses on the node's primary network interface and must be in the same subnet as the node's primary IP address.

## Set up Prerequisites

### Deploy httpd Web Server

```bash
bastion # sudo yum install -y httpd

# grep ^[^#] /etc/httpd/conf/httpd.conf | grep Listen
Listen 8080

bastion # cat > /var/www/html/index.html << EOF
<html>
<head/>
<body>OK</body>
</html>
EOF

bastion # sudo systemctl start httpd
```

### Open Firewall Ports

```bash
bastion # sudo firewall-cmd --zone=public --permanent --add-port=8080/tcp
bastion # systemctl restart firewalld
bastion # hostname -I | awk '{print $1}'
10.1.8.72
```

### Test External Access

```bash
[root@helper ~]# curl 10.1.8.72:8080
<html>
<head/>
<body>OK</body>
</html>

bastion # tail -n1 /var/log/httpd/access_log
192.168.7.77 - - [22/Jul/2021:08:06:26 -0400] "GET / HTTP/1.1" 200 39 "-" "curl/7.29.0"
```

## Default Egress Traffic Tests - Non Egress IP

### Create Test Workload

```bash
oc new-project no-egress-ip
oc create deployment test-nginx --image quay.io/redhattraining/hello-world-nginx
```

### Check Pod and Host Information

```bash
oc get pod -n no-egress-ip -o custom-columns=NAME:.spec.containers[0].name,NODE:.spec.nodeName,POD_IP:.status.podIP,HOST_IP:.status.hostIP
NAME                NODE                     POD_IP        HOST_IP
hello-world-nginx   worker0.ocp4.rober.lab   10.254.4.22   192.168.7.11
```

The POD_IP is 10.254.4.22 (internal SDN IP) and the HOST_IP is 192.168.7.11 (worker0 node IP).

### Verify Node Information

```bash
oc get nodes -o wide | grep worker0
worker0.ocp4.rober.lab   Ready    worker   7d     v1.20.0+c8905da   192.168.7.11   <none>        Red Hat Enterprise Linux CoreOS 47.83.202104090345-0 (Ootpa)   4.18.0-240.22.1.el8_3.x86_64   cri-o://1.20.2-6.rhaos4.7.gitf1d5201.el8
```

### Test Curl from Workload

```bash
oc exec -ti -n no-egress-ip deploy/test-nginx -- curl http://10.1.8.72:8080
<html>
<head/>
<body>OK</body>
</html>
```

```bash
tail -n5 /var/log/httpd/access_log
192.168.7.11 - - [22/Jul/2021:08:31:48 -0400] "GET / HTTP/1.1" 200 39 "-" "curl/7.61.1"
192.168.7.11 - - [22/Jul/2021:08:31:48 -0400] "GET / HTTP/1.1" 200 39 "-" "curl/7.61.1"
192.168.7.11 - - [22/Jul/2021:08:31:49 -0400] "GET / HTTP/1.1" 200 39 "-" "curl/7.61.1"
192.168.7.11 - - [22/Jul/2021:08:31:50 -0400] "GET / HTTP/1.1" 200 39 "-" "curl/7.61.1"
192.168.7.11 - - [22/Jul/2021:08:31:50 -0400] "GET / HTTP/1.1" 200 39 "-" "curl/7.61.1"
```

Without Egress IP, the source IP is the HOST_IP (192.168.7.11), not the POD_IP. This makes firewall rules problematic since traffic from different namespaces is indistinguishable.

## Egress IP with OpenShift SDN

### Create New Namespace

```bash
oc new-project egress-test
```

You can assign egress IP addresses to namespaces in two ways:

1. **Automatically assigned:** an egress IP address range is assigned to a node
2. **Manually assigned:** a list of egress IPs is assigned to a node

### Assign Egress IP to Namespace

```bash
oc patch netnamespace egress-test --type=merge -p '{"egressIPs": ["192.168.7.200"]}'
netnamespace.network.openshift.io/egress-test patched
```

### Verify NetNamespace Configuration

```bash
oc get netnamespace egress-test -o yaml | grep -A2 egressIPs
egressIPs:
- 192.168.7.200
kind: NetNamespace
--
          f:egressIPs: {}
        manager: kubectl-patch
        operation: Update
```

When a namespace has multiple egress IPs, if the node hosting the first IP becomes unreachable, OpenShift automatically switches to the next available egress IP.

### Check HostSubnet Information

```bash
oc get hostsubnet | grep worker2
worker2.ocp4.rober.lab   worker2.ocp4.rober.lab   192.168.7.13   10.254.5.0/24
```

### Assign Egress IP to HostSubnet

```bash
oc patch hostsubnet worker2.ocp4.rober.lab --type=merge -p '{"egressIPs": ["192.168.7.200/24"]}'
hostsubnet.network.openshift.io/worker2.ocp4.rober.lab patched
```

### Verify HostSubnet Update

```bash
oc get hostsubnet | grep worker2
worker2.ocp4.rober.lab   worker2.ocp4.rober.lab   192.168.7.13   10.254.5.0/24                  ["192.168.7.200"]
```

### Verify IP Added to Node Interface

```bash
oc debug node/worker2.ocp4.rober.lab
Starting pod/worker2ocp4roberlab-debug ...
To use host binaries, run `chroot /host`
Pod IP: 192.168.7.13
If you don't see a command prompt, try pressing enter.
sh-4.4# chroot /host bash
[root@worker2 /]#

[root@worker2 /]# ip a | grep -A5 ens3
2: ens3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 52:54:00:e7:02:71 brd ff:ff:ff:ff:ff:ff
    inet 192.168.7.13/24 brd 192.168.7.255 scope global dynamic noprefixroute ens3
       valid_lft 12388sec preferred_lft 12388sec
    inet 192.168.7.200/24 brd 192.168.7.255 scope global secondary ens3:eip
       valid_lft forever preferred_lft forever
    inet6 fe80::5054:ff:fee7:271/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
```

The Egress IP (192.168.7.200) is automatically added as a secondary IP on the node's primary interface. All egress traffic for the namespace will be routed to this node and NAT'ed to the Egress IP address.

## Tests with OpenShift SDN

### Deploy Test Application

```bash
oc -n egress-test create deployment test-nginx --image quay.io/redhattraining/hello-world-nginx
```

### Check Pod Information

```bash
oc get pod -n egress-test -o custom-columns=NAME:.spec.containers[0].name,NODE:.spec.nodeName,POD_IP:.status.podIP,HOST_IP:.status.hostIP
NAME                NODE                     POD_IP        HOST_IP
hello-world-nginx   worker0.ocp4.rober.lab   10.254.4.27   192.168.7.11
```

The application runs on worker0 with HOST_IP 192.168.7.11.

### Execute Curl Request

```bash
oc exec -n egress-test -ti deploy/test-nginx -- curl http://10.1.8.72:8080
<html>
<head/>
<body>OK</body>
</html>
```

### Verify Egress IP in Logs

```bash
tail -n5 /var/log/httpd/access_log
192.168.7.200 - - [22/Jul/2021:08:47:44 -0400] "GET / HTTP/1.1" 200 39 "-" "curl/7.61.1"
192.168.7.200 - - [22/Jul/2021:08:47:44 -0400] "GET / HTTP/1.1" 200 39 "-" "curl/7.61.1"
192.168.7.200 - - [22/Jul/2021:08:47:45 -0400] "GET / HTTP/1.1" 200 39 "-" "curl/7.61.1"
192.168.7.200 - - [22/Jul/2021:08:47:46 -0400] "GET / HTTP/1.1" 200 39 "-" "curl/7.61.1"
192.168.7.200 - - [22/Jul/2021:08:47:47 -0400] "GET / HTTP/1.1" 200 39 "-" "curl/7.61.1"
```

The source IP in the external web server logs is now the Egress IP (192.168.7.200), not the HOST_IP. If the workload scales to multiple replicas or runs on different nodes, the source IP remains consistent, enabling reliable firewall rules.

---

*NOTE: Opinions expressed in this blog are the author's own and do not necessarily reflect that of the company they work for.*

*Tags: DevSecOps, Kubernetes, Networking, OpenShift, security*

*Updated: August 2, 2021*
