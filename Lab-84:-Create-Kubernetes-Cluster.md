# Oracle Kubernetes Engine (OKE) - Using Quick Create option

****Objective****

Create an Oracle Kubernetes Engine (OKE) cluster using the Quick Create option.

Quick Create automatically provisions all required networking and compute resources, making it ideal for beginners and lab environments.

## Step 1: Login to OCI Console

Navigate to:

OCI Console
→ Navigation Menu
→ Developer Services
→ Kubernetes Clusters (OKE)

<img width="1938" height="592" alt="image" src="https://github.com/user-attachments/assets/30f4f66b-fdfd-44ac-84cd-d50b02693a0b" />

<img width="1915" height="532" alt="image" src="https://github.com/user-attachments/assets/eb62bee1-5580-436e-8bf6-1b6e487f1e81" />

**Click on create cluster option**

**choose quick create**

<img width="1915" height="857" alt="image" src="https://github.com/user-attachments/assets/72f321de-4c0b-4360-87fa-bfc388a28c1c" />

**Types of API Endpoints**

A. Public Endpoint

The API Server has a public IP address.

Laptop
    │
Internet
    │
OKE API Server

**Advantages**

Easy to access

Suitable for labs and development

No VPN required

**Disadvantages**

Accessible from the internet (though protected by authentication and optional network restrictions)

Larger attack surface than a private endpoint

**Node Type**

A node is a compute resource (VM or Bare Metal server) where Kubernetes schedules and runs Pods.

When creating a node pool, you choose the node type.

Available Node Types

A. Managed Nodes (Recommended)

Oracle creates and manages the worker nodes.

OCI automatically handles:

> Node provisioning

> Health monitoring

> Node replacement

> Kubernetes upgrades

> Integration with OCI services

**Advantages**

> Easy to manage

> Automatic lifecycle management

> Recommended for most workloads

> Suitable for production

**Virtual Nodes (Serverless Kubernetes)**

Virtual Nodes do not require you to manage worker VMs.

Oracle automatically provisions compute resources only when Pods are scheduled.

**Advantages**

No worker node management

Automatic scaling

Pay only for the resources used by Pods

Ideal for variable or bursty workloads

**Limitations**

Less control over the underlying infrastructure

Some Kubernetes features may have restrictions compared to managed nodes

<img width="1941" height="812" alt="image" src="https://github.com/user-attachments/assets/ac655292-1620-4a5e-881c-8740cb9cc2a2" />

<img width="1917" height="842" alt="image" src="https://github.com/user-attachments/assets/a99ae472-1c65-4579-872a-8b45e88e72f8" />

**node count to be selected at least 3**

<img width="1924" height="555" alt="image" src="https://github.com/user-attachments/assets/10a7af40-cdcc-4757-968e-048887162c1d" />

**In OKE Managed Nodes, VM replacement is an automatic infrastructure operation. The recommended practice is to define node labels at the node pool level so that any replacement node receives the same labels. Applications should use node selectors or node affinity based on those labels, and high availability should be achieved using multiple replicas, Pod Disruption Budgets, and multiple worker nodes rather than relying on a specific VM.**

<img width="1935" height="847" alt="image" src="https://github.com/user-attachments/assets/9530aeb3-6bfc-4b4c-b8ae-705df24c3699" />

** Review and create**

<img width="1895" height="771" alt="image" src="https://github.com/user-attachments/assets/8a84678e-596d-40a0-8116-da6dda5b9363" />

<img width="1917" height="777" alt="image" src="https://github.com/user-attachments/assets/b9af071b-3053-45ab-a7d9-1897569de289" />

<img width="1916" height="882" alt="image" src="https://github.com/user-attachments/assets/80a6500f-1c71-45a3-90e9-64968aa2efe6" />

**create basic cluster**
<img width="1902" height="816" alt="image" src="https://github.com/user-attachments/assets/3004bcb5-3280-45d4-b869-b99f2f504f73" />

<img width="1846" height="840" alt="image" src="https://github.com/user-attachments/assets/b19ed724-2120-49a8-9547-426577db4e93" />

Cluster created

A Kubernetes cluster consists of a control plane, node pools (worker nodes), a Kubernetes version, and network configurations such as the service CIDR

<img width="1912" height="847" alt="image" src="https://github.com/user-attachments/assets/e58111ea-6bca-454b-a150-cda197b2586c" />

**Kubernetes API Server Metrics**

Measures the health of the Kubernetes control plane.

**Includes:**

> API requests

> Response latency

> Request errors

> Authentication failures

These metrics help determine whether the control plane is healthy.

<img width="1882" height="637" alt="image" src="https://github.com/user-attachments/assets/833efb81-1d20-48fb-9c3d-aa35cc8e7087" />

<img width="1732" height="791" alt="image" src="https://github.com/user-attachments/assets/f542c4a2-d6e3-4ce2-9104-d4a7be522253" />

**Whenever we have Kubernetes related issues always validate  logs and errors in work request**

<img width="1896" height="847" alt="image" src="https://github.com/user-attachments/assets/d3368d08-1bd8-4a73-86ae-5adf3dda53b9" />

<img width="1477" height="505" alt="image" src="https://github.com/user-attachments/assets/d2639562-90ad-4797-9fad-c2c3d00d95be" />

**Subnets created for  cluster resources**

<img width="1915" height="722" alt="image" src="https://github.com/user-attachments/assets/4b985306-d956-48e9-afe8-84cacd49603f" />

**1. Node Subnet (Private)**

Name

oke-nodesubnet

CIDR

10.0.10.0/24

**Purpose**

This subnet hosts all the Worker Nodes (Compute Instances).

Example:

Worker Node-1

Worker Node-2

Worker Node-3

**These worker nodes run:**

Pods

Containers

Applications

Since it is Private, users cannot SSH directly from the Internet (unless a Bastion, VPN, or FastConnect is used).

**2. Kubernetes API Endpoint Subnet**

Name

oke-k8sApiEndpoint-subnet

CIDR

10.0.0.0/28

Purpose

This subnet is reserved for the Kubernetes Control Plane API Endpoint.

It hosts the endpoint that kubectl communicates with.

Example:

kubectl get nodes

↓

Kubernetes API Server

↓

Worker Nodes

Notice that the subnet is /28, which provides only 16 IP addresses because the control plane requires very few IPs.

**3. Service Load Balancer Subnet (Public)**

Name

oke-svclbsubnet

CIDR

10.0.20.0/24

**Purpose**

Whenever you expose an application using:

kubectl expose deployment nginx --type=LoadBalancer

OKE automatically creates an OCI Load Balancer.

That Load Balancer is placed inside this subnet.

Example:

Internet

↓

OCI Load Balancer

↓

Kubernetes Service

↓

Pods

This subnet is Public because external users need to access the application.

## How to troubleshoot PODS issue?

If there is a pod issue (like pods not getting scheduled or stuck in Pending state), one of the first things to check is the subnet IP configuration and its CIDR utilization, because insufficient IP availability can prevent pods or nodes from functioning properly. Always design subnets with future scaling in mind

<img width="1907" height="850" alt="image" src="https://github.com/user-attachments/assets/fa684176-8d3b-4840-a5cb-0c6c2b84e618" 

### Worker nodes

**These are the OKE worker nodes created as part of the node pool. They run Kubernetes Pods and are distributed across multiple Availability Domains for high availability and fault tolerance.**

<img width="1901" height="647" alt="image" src="https://github.com/user-attachments/assets/de00f7c7-65dc-41e4-be8f-82dfce54654b" />


### Gateways

<img width="1907" height="826" alt="image" src="https://github.com/user-attachments/assets/417fe0fa-90a6-4b53-8bcf-d7fa11362458" />

### Routing

<img width="1892" height="787" alt="image" src="https://github.com/user-attachments/assets/b2b2f145-cb9c-4079-95fc-f1b7813e1066" />

### Security rules

<img width="1907" height="851" alt="image" src="https://github.com/user-attachments/assets/352c2292-dd8b-455a-bee1-e126442edeb7" />

<img width="1902" height="855" alt="image" src="https://github.com/user-attachments/assets/6e62d51d-fea5-45b2-86fd-d1277d1461b3" />

<img width="1912" height="702" alt="image" src="https://github.com/user-attachments/assets/6f6523bb-7cf4-48bb-8e2d-e7fafcc8d309" />

