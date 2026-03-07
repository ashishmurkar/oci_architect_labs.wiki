# What is OSN in OCI?

OSN (Oracle Services Network) is Oracle’s private network that hosts services like:

> Oracle Cloud Infrastructure Object Storage

> Autonomous Database

> OCI Registry

> Other Oracle-managed services

When you create a Service Gateway, your VCN can access Object Storage privately via OSN.

## Step to Create Object Storage Bucket

> Go to Storage → Object Storage & Archive Storage

> Click Create Bucket

> Enter:

> Bucket Name

> Storage Tier (Standard is fine)

> Create

<img width="1916" height="707" alt="image" src="https://github.com/user-attachments/assets/45c83015-6823-4d80-9e65-74efd7605f1b" />

<img width="1918" height="773" alt="image" src="https://github.com/user-attachments/assets/402489d0-f1db-43a8-a50c-149900aad346" />

<img width="1918" height="627" alt="image" src="https://github.com/user-attachments/assets/90c3c0c2-b3e6-4536-bdf4-d12cf6883e9c" />

## Steps to Upload Object from OCI Console

> Go to Storage → Object Storage & Archive Storage

> Click your Bucket Name

> Click Upload

> Select file from your system

> Click Upload

> Done 

<img width="1891" height="648" alt="image" src="https://github.com/user-attachments/assets/63862fed-26fc-41b0-832f-da33644c373b" />

<img width="1918" height="796" alt="image" src="https://github.com/user-attachments/assets/79e6110e-18f0-473d-be99-608f14057f3d" />

<img width="1918" height="692" alt="image" src="https://github.com/user-attachments/assets/5143632a-6da9-4254-9a65-6f0809595829" />


## What is PAR?

> A Pre-Authenticated Request (PAR):

> Generates a temporary URL

> Can allow Read / Write / Read-Write

> Expires at a defined time

> Does NOT require OCI login

## Steps to Create PAR (Using Console)

**Step 1: Go to Bucket**

> Login to OCI Console

> Go to Storage → Object Storage & Archive Storage

> Click your Bucket Name

**Step 2: Open Pre-Authenticated Requests**

> Inside bucket ---> management

> Click Pre-Authenticated Requests

> Click Create Pre-Authenticated Request

**Step 3: Configure PAR**

> Fill details:

> Name → example: download-par

> Scope:

> Object (single file)

> Bucket (all objects)

> Access Type:

> Read (preferred)

> Write

> Read/Write

> Object Name (if single object)

> Expiration Date & Time

> ⚠ Always set limited expiration (security best practice)

> Click Create

<img width="1918" height="813" alt="image" src="https://github.com/user-attachments/assets/09fa3545-e9f6-4e13-9cb2-21bc542129bb" />

<img width="1955" height="787" alt="image" src="https://github.com/user-attachments/assets/0bd92de2-6c81-4f8c-b4fa-f848bd67ad49" />

**copy this url and share to authorized person only**
https://objectstorage.us-ashburn-1.oraclecloud.com/p/UviZ-9nhz1KCShkbagZChzgXo9zzTxsy0ydn-A0tkos-lDzgfZNFnxurcxHTLwhP/n/idspgvuir5hz/b/flip-bucket/o/aaaim.jpg
<img width="1532" height="716" alt="image" src="https://github.com/user-attachments/assets/100d4b71-ec9a-4cdc-81cd-67c217cd3cef" />

<img width="1917" height="991" alt="image" src="https://github.com/user-attachments/assets/3473d3e7-9535-402d-81bb-7e3d9e859d4d" />

## Lifecycle Rule

A lifecycle rule automatically performs actions such as:

> Move objects from Standard → Archive

> Delete objects after X days

> Apply rule based on object prefix

## Steps to Add Lifecycle Rule (Using Console)

Step 1: Go to Bucket

> Login to OCI Console

> Go to Storage → Object Storage & Archive Storage

> Click your Bucket Name

Step 2: Open Lifecycle Policy Section

> Inside the bucket---->policies

> Click Lifecycle Policy

> Click Add Rule

Step 3: Configure Rule

Fill in:

🔹 Rule Name

Example: archive-after-30-days

🔹 Target Objects

🔹 Action Type

Choose one:

> Archive → Move to Archive tier

> Delete → Permanently delete

🔹 Number of Days

Example:

30 days (move to archive after 30 days)

Click Add Rule

<img width="1918" height="842" alt="image" src="https://github.com/user-attachments/assets/7ecc6337-568b-4d93-8dba-d4ad3d56e79e" />

<img width="1951" height="802" alt="image" src="https://github.com/user-attachments/assets/c01167fb-3cd8-4735-be47-1a8cd22bb640" />

<img width="1944" height="887" alt="image" src="https://github.com/user-attachments/assets/8a447883-7803-4777-be75-68f00795f6e2" />

**create a policy on spoke compartment level by navigating to policies**
<img width="1915" height="603" alt="image" src="https://github.com/user-attachments/assets/751990ef-2f59-4a94-85c6-9cc3c4e7b64d" />

<img width="1929" height="785" alt="image" src="https://github.com/user-attachments/assets/61c3a002-c36b-480d-9553-ec9642ab98e0" />

<img width="1918" height="571" alt="image" src="https://github.com/user-attachments/assets/dfdfbe8f-85b1-43ec-83b2-19fd9b6cb480" />

<img width="1918" height="851" alt="image" src="https://github.com/user-attachments/assets/f73e7080-c35d-44cd-b503-36a53ee96b90" />

## Retention Rule

A Retention Rule:

> Prevents deletion of objects

> Prevents lifecycle deletion

> Cannot be shortened once locked

> Applies at bucket level

> ⚠ Once locked → cannot be removed before expiry.

## Steps to Create Retention Rule (Using Console)

Step 1: Go to Bucket

> Login to OCI Console

> Go to Storage → Object Storage & Archive Storage

> Click your Bucket Name

Step 2: Enable Retention Rule

> Inside bucket---> policies

> Click Retention Rules

> Click Create Retention Rule

Step 3: Configure Rule

Fill in:

> Name → 

> Retention Period

> Duration: e.g., 90 days

> Time Unit: Days / Years

> Click Create

Step 4 (Optional but Critical): Lock the Rule

> After creation:

> Click Lock

> ⚠ Once locked:

> Retention cannot be reduced

> Rule cannot be deleted

> Objects are strictly protected

> This is irreversible.

<img width="1910" height="876" alt="image" src="https://github.com/user-attachments/assets/4c90a69e-3dbd-4efd-a220-56d7e98f7512" />

<img width="1962" height="867" alt="image" src="https://github.com/user-attachments/assets/38eea9fb-78be-4957-be36-546d28a8969f" />

<img width="1890" height="757" alt="image" src="https://github.com/user-attachments/assets/c31b3339-b2e8-4fb5-a808-dc108c314eaf" />
