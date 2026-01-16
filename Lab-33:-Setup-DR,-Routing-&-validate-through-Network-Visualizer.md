# Setup Dynamic Routing Gateway, Routing & Validation using Network Visualizer (OCI)

## Objective

This document explains how to set up a **Dynamic Routing Gateway (DRG)** in Oracle Cloud Infrastructure (OCI), configure routing between Virtual Cloud Networks (VCNs), and validate traffic flow using the **OCI Network Visualizer**.

---

## What is a Dynamic Routing Gateway (DRG)?

A **DRG** is a virtual router that provides a path for private network traffic between:

* Multiple VCNs (hub-and-spoke architecture)
* OCI and on-premises networks (FastConnect / IPSec VPN)
* OCI regions (Remote Peering)

---

## Use Case

* Centralized routing using a **hub VCN**
* Spoke VCNs connect to the hub via DRG
* Simplified network management and controlled traffic inspection

---

## Architecture Overview

* One DRG
* One Hub VCN
* One or more Spoke VCNs
* Route tables configured to send inter-VCN traffic via DRG

---

## Step 1: Create Dynamic Routing Gateway

1. Navigate to **Networking → Dynamic Routing Gateways**
2. Click **Create DRG**
3. Provide:

   * Name (e.g., `hub-spoke-drg`)
   * Compartment
4. Create the DRG

---

## Step 2: Attach DRG to Hub VCN

1. Open the DRG
2. Click **Create VCN Attachment**
3. Select:

   * Hub VCN
   * Appropriate compartment
4. Complete the attachment

---

## Step 3: Attach DRG to Spoke VCN

1. From the same DRG, create another VCN attachment
2. Select:

   * Spoke VCN
3. Confirm attachment

---

## Step 4: Configure Route Tables (Hub VCN)

1. Go to **Networking → Virtual Cloud Networks → Hub VCN**
2. Open the route table used by hub subnets
3. Add route rule:

   * Destination CIDR: Spoke VCN CIDR (e.g., `10.1.0.0/16`)
   * Target Type: DRG
   * Target: Hub-Spoke DRG

---

## Step 5: Configure Route Tables (Spoke VCN)

1. Open Spoke VCN route table
2. Add route rule:

   * Destination CIDR: Hub VCN CIDR (e.g., `10.0.0.0/16`)
   * Target Type: DRG

## Step 6: Validate Using Network Visualizer

1. Navigate to **Networking → Network Visualizer**
2. Select the Hub VCN or DRG
3. Enable visibility for:

   * DRG attachments
   * Route tables
   * CIDR paths
4. Confirm:

   * Traffic flows from Hub → DRG → Spoke
   * No missing or asymmetric routes

---

## Step 7: Connectivity Validation

* Launch test compute instances in Hub and Spoke VCNs
* Verify private IP connectivity
* Confirm traffic does not traverse the internet

---

## Common Issues and Troubleshooting

* Missing route table entries pointing to DRG
* Subnet not associated with correct route table
* Security lists blocking traffic
* DRG attachment in wrong compartment

---

## Benefits of Using DRG

* Centralized routing
* Simplified hub-and-spoke design
* Scalable for multi-VCN and hybrid connectivity
* Supports DR, VPN, and FastConnect

---

## Key Takeaway

> A correctly configured DRG with symmetric routing and validation through Network Visualizer ensures predictable, secure, and scalable network connectivity in OCI.

## screenshots

<img width="1908" height="803" alt="image" src="https://github.com/user-attachments/assets/8b7e0fd9-b078-4498-b06a-17736bc02d1a" />

<img width="1797" height="966" alt="image" src="https://github.com/user-attachments/assets/72b0ad82-ec35-460e-8a97-f260a1e14464" />

<img width="1918" height="632" alt="image" src="https://github.com/user-attachments/assets/3f1e3add-7e67-4303-96fb-2bc63d56dd33" />

<img width="1568" height="762" alt="image" src="https://github.com/user-attachments/assets/babb8d71-17a8-45bd-a108-0f0f39c0edb4" />

<img width="1813" height="1002" alt="image" src="https://github.com/user-attachments/assets/2b6267e6-07db-48da-9bcc-ac173e7b8bee" />

<img width="1785" height="966" alt="image" src="https://github.com/user-attachments/assets/36b6506e-c761-4869-bd03-738603886e00" />

<img width="1913" height="687" alt="image" src="https://github.com/user-attachments/assets/a5a7b861-bfa0-4a21-a57f-df8b0915d78a" />

<img width="1913" height="683" alt="image" src="https://github.com/user-attachments/assets/f3a46671-7190-4b6c-9421-02ba961f6d0f" />

<img width="1456" height="842" alt="image" src="https://github.com/user-attachments/assets/25de750d-53fb-4c0a-aaf1-c09956572699" />

<img width="1566" height="767" alt="image" src="https://github.com/user-attachments/assets/6979f911-5f1b-4312-b5f0-0066e8c91afd" />

<img width="1807" height="1015" alt="image" src="https://github.com/user-attachments/assets/3b83cb65-0e78-4325-a64a-812976c25203" />

<img width="1688" height="517" alt="image" src="https://github.com/user-attachments/assets/692de0da-4926-4f20-90ec-32e5413bee5d" />

<img width="1587" height="856" alt="image" src="https://github.com/user-attachments/assets/9e77cfca-ae58-4d5e-b57e-b91e4d855207" />

<img width="1803" height="961" alt="image" src="https://github.com/user-attachments/assets/1e743d10-c080-4175-93bf-35438a3118eb" />

<img width="1716" height="618" alt="image" src="https://github.com/user-attachments/assets/dbc52a84-4867-4496-865d-e1c1434bef90" />

