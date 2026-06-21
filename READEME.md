# Kubernetes Kubeadm Master Worker Cluster

## Project Overview

This project demonstrates how to build a Kubernetes cluster from scratch using `kubeadm` on two Red Hat Enterprise Linux 8 virtual machines.

The cluster contains:

* One master/control-plane node
* One worker node
* containerd as the container runtime
* Flannel as the CNI plugin
* A test Nginx deployment running on the worker node
* A NodePort service used to access the Nginx application

---

## Cluster Architecture

| Node        | Role          | IP Address  | Kubernetes Version |
| ----------- | ------------- | ----------- | ------------------ |
| master-node | Control Plane | 192.168.1.9 | v1.33.13           |
| worker-node | Worker        | 192.168.1.3 | v1.33.13           |

---

## Tools Used

* VMware Workstation 17 Player
* VMware Workstation
* Red Hat Enterprise Linux 8.10
* kubeadm
* kubelet
* kubectl
* containerd
* Flannel CNI
* Nginx
* GitHub

---

## What Was Implemented

A Kubernetes cluster was created manually using kubeadm.

The master node was initialized as the Kubernetes control plane.
The worker node was prepared separately and joined to the cluster using `kubeadm join`.

After the cluster became ready, Flannel CNI was installed to enable pod-to-pod networking.

Finally, an Nginx deployment was created and exposed using a NodePort service to verify that the worker node can run workloads and that the application is reachable.

---

## Master Node Preparation

The master node hostname was configured as:

```bash
master-node
```

Swap was disabled because Kubernetes requires swap to be turned off:

```bash
sudo swapoff -a
```

Required kernel modules were enabled:

```bash
overlay
br_netfilter
```

Required sysctl settings were configured:

```bash
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
```

These settings allow Kubernetes networking and bridge traffic to work correctly.

---

## Kubernetes Control Plane Initialization

The Kubernetes control plane was initialized using:

```bash
sudo kubeadm init \
  --kubernetes-version=v1.33.13 \
  --apiserver-advertise-address=192.168.1.9 \
  --pod-network-cidr=10.244.0.0/16 \
  --cri-socket unix:///run/containerd/containerd.sock \
  --ignore-preflight-errors=SystemVerification
```

The `--apiserver-advertise-address` option was used to make the API server listen on the master node IP address.

The `--pod-network-cidr=10.244.0.0/16` option was used because Flannel uses this pod network range by default.

The `--cri-socket` option was used to tell kubeadm to use containerd as the container runtime.

The `SystemVerification` check was ignored because this lab was running on RHEL 8 with kernel 4.18.

---

## Kubectl Configuration

After the control plane was initialized, kubectl was configured for the regular user:

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

---

## Pod Network Setup

Flannel CNI was installed using:

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

After installing Flannel, the master node became Ready.

---

## Worker Node Preparation

The worker node was configured with the hostname:

```bash
worker-node
```

The worker node was placed on the same bridged network as the master node.

The worker IP address was:

```bash
192.168.1.3
```

Connectivity from the worker to the master was verified:

```bash
ping -c 3 192.168.1.9
```

The Kubernetes API server was tested from the worker:

```bash
curl -k https://192.168.1.9:6443/livez
```

The expected output was:

```text
ok
```

This confirmed that the worker could reach the master API server.

---

## Joining the Worker Node

A join command was generated from the master node:

```bash
sudo kubeadm token create --print-join-command
```

The worker node was joined using:

```bash
sudo kubeadm join 192.168.1.9:6443 \
  --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH> \
  --cri-socket unix:///run/containerd/containerd.sock \
  --ignore-preflight-errors=SystemVerification
```

---

## Cluster Verification

The nodes were verified using:

```bash
kubectl get nodes -o wide
```

Final result:

```text
master-node   Ready   control-plane   192.168.1.9   v1.33.13
worker-node   Ready   <none>          192.168.1.3   v1.33.13
```

The system pods were verified using:

```bash
kubectl get pods -A -o wide
```

The following components were running successfully:

* kube-apiserver
* etcd
* kube-controller-manager
* kube-scheduler
* CoreDNS
* kube-proxy
* kube-flannel on both nodes

---

## Test Nginx Deployment

A test Nginx deployment was created:

```bash
kubectl create deployment nginx-test --image=nginx
```

The pod was checked using:

```bash
kubectl get pods -o wide
```

The Nginx pod was scheduled on the worker node:

```text
nginx-test   Running   worker-node
```

This proves that the worker node can run application workloads.

---

## NodePort Service Test

The Nginx deployment was exposed using a NodePort service:

```bash
kubectl expose deployment nginx-test --port=80 --type=NodePort
```

The service was checked using:

```bash
kubectl get svc nginx-test -o wide
```

The NodePort value was stored in a variable:

```bash
PORT=$(kubectl get svc nginx-test -o jsonpath='{.spec.ports[0].nodePort}')
```

The Nginx application was tested from the master node:

```bash
curl http://192.168.1.3:$PORT
```

The Nginx HTML response confirmed that the application was reachable through the worker node.

---

## Evidence

The repository contains:

* `README.md`: Project documentation
* `docs/commands-used.md`: Important commands used in the task
* `evidence/`: Command outputs proving the cluster state
* `manifests/`: Exported Kubernetes YAML files
* `screenshots/`: Screenshots of important verification steps

---

## Final Result

The task was completed successfully.

A Kubernetes cluster was built with:

* One Ready master/control-plane node
* One Ready worker node
* containerd runtime
* Flannel CNI
* Running CoreDNS
* Running kube-proxy on both nodes
* Nginx deployment running on the worker node
* NodePort service used to access the Nginx application

