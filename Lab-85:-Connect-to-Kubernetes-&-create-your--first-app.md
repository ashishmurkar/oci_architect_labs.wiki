# Connect to Kubernetes 

**step 1: Create OKE cluster in the specified compartment**

<img width="1915" height="842" alt="image" src="https://github.com/user-attachments/assets/e4d6bcb9-4ec3-4e32-9b54-8dcec388aa86" />

**Step 2: Access the command for cluster configuration **

On the cluster details page, click Access Cluster (usually near the top-right, under the Actions menu or as a button) 

<img width="1661" height="855" alt="image" src="https://github.com/user-attachments/assets/acd5b1a6-060f-42c6-ba2d-65dc95111a7d" />

there are two options for accessing the cluster

**1. Local Access**

This option is for working from your own laptop or desktop using a local terminal (PowerShell, Command Prompt, Terminal, etc.).

Before you can use it, you typically need to:

Install the OCI CLI.
Install kubectl.
Configure OCI CLI authentication (API signing keys).
Generate the kubeconfig file locally.

This option is intended for developers who want to manage the cluster from their own machine.

<img width="1907" height="837" alt="image" src="https://github.com/user-attachments/assets/64808c1e-a2e2-45cd-a917-d0ba3a55a7df" />


2. Cloud shell access

Cloud Shell Access  Uses Oracle's built-in Cloud Shell terminal in your browser. No need to install the OCI CLI or kubectl on your own computer.
OCI CLI is already authenticated to your account. The Access Cluster dialog provides the exact oci ce cluster create-kubeconfig command you need to run in Cloud Shell. After that, you can verify the connection with kubectl get nodes

<img width="1912" height="832" alt="image" src="https://github.com/user-attachments/assets/87a0ff08-320b-4e16-b7b5-c09499d0acaf" />

**Copy the access command and execute it to the cloud shell **

<img width="1934" height="762" alt="image" src="https://github.com/user-attachments/assets/cc3dc6bc-fa0d-4d38-8d84-bd26b9c1fafe" />

**to see the cluster configuration use the cat command**

<img width="1931" height="543" alt="image" src="https://github.com/user-attachments/assets/d387d8cb-cae2-45c2-ac45-447223cadd16" />

## Kubernetes commands

**1. kubectl version**

The kubectl version command displays the version information for both the kubectl client (installed on your machine or Cloud Shell) and the Kubernetes server (your OKE cluster).

Client Version: Shows the version of the kubectl tool you are using.
Server Version: Shows the version of the Kubernetes API server running in your OKE cluster.

<img width="485" height="112" alt="image" src="https://github.com/user-attachments/assets/2416e8c5-da26-41a0-9003-14e6ccb60389" />


**2. kubectl cluster-info**

The kubectl cluster-info command displays information about the Kubernetes cluster that kubectl is currently connected to.

<img width="707" height="92" alt="image" src="https://github.com/user-attachments/assets/24727127-2c5c-4217-b2d6-75cdb48cba17" />


**Kubernetes control plane**

The control plane is the "brain" of the Kubernetes cluster.

It manages:

> Scheduling pods

> Monitoring cluster health

> Deploying applications

> Managing nodes

Port 6443 is the default secure port for the Kubernetes API Server.

**CoreDNS**

CoreDNS is the DNS service inside Kubernetes.

It allows applications to communicate using service names instead of IP addresses.

**3. kubectl api-resources**

The kubectl api-resources command lists all Kubernetes resource types that are available in the cluster.

Kubernetes manages everything as an API resource. This command asks the API server:

"What types of resources can I create and manage in this cluster?"

It then displays a table of all supported resource types.

<img width="932" height="637" alt="image" src="https://github.com/user-attachments/assets/e384855b-c2f1-49ab-923b-c39cd993f563" />

**4. kubctl get pods**

Displays all pods running in the current namespace along with their status.

<img width="397" height="55" alt="image" src="https://github.com/user-attachments/assets/fd1cd49d-7f91-474b-94d8-b87fb63ec4f7" />

there are no pods running in our namespace default pod

**5. kubectl create namespace **

this command is use to create namespace

<img width="480" height="77" alt="image" src="https://github.com/user-attachments/assets/57eafa63-fa47-4acd-9fce-d249b05ac521" />

Now to check the pods running in the namespace we created use the command kubctl get pods -n app

<img width="490" height="57" alt="image" src="https://github.com/user-attachments/assets/61c34676-6262-4630-8011-74b1275ecb2c" />

## Creation of deployment in the namespace we created

the below command is for creation of deployment

```
kubectl create deployment app-deploy --image=nginx:latest --replicas=2 -n app

```
<img width="882" height="85" alt="image" src="https://github.com/user-attachments/assets/47857222-652a-4983-922d-daa1363aa4d5" />

now check the pods running or not using the below command

```
kubectl get pods -n app

```
<img width="697" height="86" alt="image" src="https://github.com/user-attachments/assets/693f39b0-2880-4ae1-b022-57b6581373ff" />


