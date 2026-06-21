[200~# Kubernetes Kubeadm Cluster Task

## Project Overview

This project demonstrates how to build a Kubernetes cluster from scratch using `kubeadm` on RHEL 8 virtual machines.

The cluster consists of:

* One master/control-plane node
* One worker node
* Container runtime using containerd
* Flannel CNI for pod networking
* A test Nginx deployment running on the worker node

---

## Cluster Architecture

| Node        | Role          |  IP Address | Kubernetes Version |
| ----------- | ------------- | ----------: | ------------------ |
| master-node | Control Plane | 192.168.1.9 | v1.33.13           |
| worker-node | Worker        | 192.168.1.3 | v1.33.13           |

---

## Tools Used

* VMware Workstation
* Red Hat Enterprise Linux 8
* kubeadm
* kubelet
* kubectl
* containerd
* Flannel CNI
* Nginx test deployment
* GitHub for documentation

---

## Master Node Setup Summary

The master node was prepared with the required Kubernetes kernel settings.

Swap was disabled because Kubernetes requires swap to be turned off.

Required kernel modules were enabled:

* overlay
* br_netfilter

Required sysctl settings were configured:

```bash
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
```

The Kubernetes control plane was initialized using kubeadm:

```bash
sudo kubeadm init \
  --kubernetes-version=v1.33.13 \
  --apiserver-advertise-address=192.168.1.9 \
  --pod-network-cidr=10.244.0.0/16 \
  --cri-socket unix:///run/containerd/containerd.sock \
  --ignore-preflight-errors=SystemVerification
```

The `SystemVerification` preflight warning was ignored because the lab environment uses RHEL 8 with kernel 4.18.

---

## Worker Node Setup Summary

The worker node was configured on the same bridged network as the master node.

Connectivity between the worker and master was verified:

```bash
ping -c 3 192.168.1.9
curl -k https://192.168.1.9:6443/livez
```

The API server returned:

```text
ok
```

The worker node was then joined to the cluster using:

```bash
sudo kubeadm join 192.168.1.9:6443 \
  --token vodpo5.ca2h5fclouygqcol \
  --discovery-token-ca-cert-hash sha256:a23fcbb24a25521289955d4b975b5bb406f7544d2fc7bfb609713ca2e4654028 \
  --cri-socket unix:///run/containerd/containerd.sock \
  --ignore-preflight-errors=SystemVerification
```

---

## Cluster Verification

The cluster nodes were verified using:

```bash
kubectl get nodes
```

Expected result:

```text
master-node   Ready   control-plane   v1.33.13
worker-node   Ready   <none>          v1.33.13
```

System pods were verified using:

```bash
kubectl get pods -A
```

The output confirmed that the following components were running:

* kube-apiserver
* etcd
* kube-controller-manager
* kube-scheduler
* CoreDNS
* kube-proxy
* kube-flannel on both nodes

---

## Test Deployment

A test Nginx deployment was created:

```bash
kubectl create deployment nginx-test --image=nginx
```

The pod was verified using:

```bash
kubectl get pods -o wide
```

The pod was scheduled on the worker node, confirming that the worker node is able to run workloads.

A NodePort service was created:

```bash
kubectl expose deployment nginx-test --port=80 --type=NodePort
```

The service was tested using:

```bash
curl http://192.168.1.3:<NODE_PORT>
```

The Nginx HTML response confirmed that the application was reachable.

---

## Important Screenshots

Screenshots are stored in the `screenshots/` folder.

Recommended screenshots:

1. `kubectl get nodes -o wide`
2. `kubectl get pods -A -o wide`
3. `kubectl get pods -o wide`
4. `kubectl get svc nginx-test -o wide`
5. `curl http://192.168.1.3:<NODE_PORT>`
6. `sudo ss -lntp | grep 6443`

---

## Final Result

The task was completed successfully.

A Kubernetes cluster was created with:

* A working control-plane node
* A joined worker node
* Flannel CNI running on both nodes
* CoreDNS running successfully
* kube-proxy running successfully
* Nginx test deployment running on the worker node
* NodePort service used to access the test application

