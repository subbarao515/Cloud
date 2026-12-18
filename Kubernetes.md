### Kubernetes   
Kubernetes also known as K8s, is an open-source system for automating **deployment, scaling, and management of containerized applications**

# Kubernetes Architecture Summary

Kubernetes uses a **master-worker architecture** to manage containerized applications across a cluster.

## Master Node (Control Plane)
Orchestrates the cluster:
- **API Server** – Frontend for the cluster's shared state
- **etcd** – Key-value store for cluster data
- **Scheduler** – Assigns pods to nodes
- **Controller Manager** – Maintains the desired state

## Worker Nodes
Run the applications:
- **Kubelet** – Ensures containers are running in a Pod
- **Kube-proxy** – Manages network communication between Pods
- **Container Runtime** – Runs containers (e.g., containerd, CRI-O)

## Pods
The smallest deployable unit in Kubernetes, hosting one or more containers.

# Helm Summary

Helm is the **package manager for Kubernetes**. It simplifies managing Kubernetes environments by packaging configurations into reusable **Helm charts** that define, install, and upgrade applications.

## What is a Helm Chart?
A Helm chart contains the files needed to deploy a Kubernetes application. Charts:
- Manage dependencies
- Provide version control
- Make deployments consistent across environments

### Issues and Fixes
**unable to resolve the current Docker CLI context "default": context "default": context not found**

docker context use the default 

[Ref](https://stackoverflow.com/questions/77208814/cant-log-into-minicube-message-launching-minikube-has-me-concerned-unable-to)

**error validating data: failed to download open API: Get "https://xxxx/openapi/v2?timeout=32s": dial tcp XXXX: connectex: No connection could be made because the target machine actively refused it**
minikube start

minikube service --all 

**Containers** are an application-centric method to deliver high-performing, scalable applications on any infrastructure of your choice.

**Pod** is the smallest scheduling work unit in Kubernetes

**kubelet** is an agent running on each node, control plane and workers

 **kube-proxy** is the network agent which runs on each node, control plane and workers

**Container orchestrators** are tools that group systems together to form clusters where containers' deployment and management are automated 
1. Performance.
2. Cost efficiency.
3. Workload distribution.
4. Reduced latency.

**Kubernetes Features**

  * Automatic bin packing
  * Designed for extensibility
  * Self-healing
  * Horizontal scaling
  * Service discovery and load balancing
  * Automated rollouts and rollbacks
  * Secret and configuration management
  * Storage orchestration
  * Batch execution
  * IPv4/IPv6 dual-stack

**Control Plane Node Components**
  * API Server
  * Scheduler
  * Controller Managers
  * Key-Value Data Store
    
**Worker Node Components**
  * DNS
  * Dashboard
  * Monitoring
  * Logging
  * Device plugins

**Kubernetes can be installed using different cluster configurations**
 * All-in-One Single-Node Installation
 * Single-Control Plane and Multi-Worker Installation
 * Single-Control Plane with Single-Node etcd, and Multi-Worker Installation
 * Multi-Control Plane and Multi-Worker Installation
 * Multi-Control Plane with Multi-Node etcd, and Multi-Worker Installation

**Tools**

Helm → Package manager to deploy k8s applications.

Kyverno → Policy engine to enforce security and compliance.

Kustomize → Tco customize Kubernetes configurations easily.

Kubectl → CLI to manage Kubernetes resources efficiently.

Crossplane →  k8s native tool to provision and manage cloud resources.

Karpenter → Autoscaler to optimize Kubernetes node provisioning.

Cilium → eBPF powered networking and security for Kubernetes clusters.

Velero → Backup and restore tool for Kubernetes clusters.

Falco → Security tool to detect runtime threats.


# Key Differences Between Docker and Kubernetes

| Aspect     | Docker                                                                                                                                              | Kubernetes                                                                                                                                                  |
|------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Scope      | Primarily focused on creating, deploying, and running individual containers.                                                                        | Designed for orchestrating and managing large numbers of containers across multiple nodes in a cluster.                                                     |
| Components | Consists of Docker Engine and Docker CLI.                                                                                                           | Made up of various components such as the API server, scheduler, controller manager, etc., which work together to manage containerized applications.        |
| Scaling    | Can manage containers on a single host.                                                                                                             | Can scale applications across multiple nodes, providing high availability and fault tolerance.                                                              |
| Networking | Provides several networking modes, including bridge, host, and overlay networks (the latter enabling multi-host communication, especially with Docker Swarm). | Enforces a flat networking model in which every Pod has a unique IP and can communicate directly with any other Pod across all nodes, with no NAT required. |

# Key Components of Kubernetes

- **Pods:** The smallest and simplest Kubernetes object. A Pod represents a single instance of a running process in your cluster.
- **Nodes:** Worker machines in Kubernetes, which can be either virtual or physical.
- **Clusters:** A set of nodes grouped together that Kubernetes manages as a single entity.
- **Services:** An abstraction that defines a logical set of Pods and a policy for accessing them.
- **Deployments:** A higher-level abstraction that manages pods and replica sets, ensuring that the specified number of pods are running at all times.
