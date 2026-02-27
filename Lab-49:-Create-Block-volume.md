# What is a Block Volume?

A Block Volume in OCI is network-attached storage that you can attach to a compute instance (like an extra hard disk).

Used for:

> Application data

> Databases

> Persistent storage

> Backup volumes

## Steps to create block volume

> Step 1️⃣ Login

Login to OCI Console

> Step 2️⃣ Navigate to Block Volume

Go to:

☰ Menu → Storage → Block Storage → Block Volumes

> Step 3️⃣ Click “Create Block Volume”

Fill the details:

Name → 

Compartment → Select correct one

Availability Domain → Must match your compute instance AD

Size → Example: 100 GB

**select the compartment where you want to create block volume**
<img width="1902" height="786" alt="image" src="https://github.com/user-attachments/assets/99ac35f2-92b9-4e42-979e-36ac5ce125f0" />

**In Voulme Select Custom and Select the minimum Volume Size as 100GB for Block Volume( Also remember to Select Boot Volume as 100 GB) otherwise create with volume mentioned by App team if requirement is more than 100GB. If they asked for minimum select 100GB.**

<img width="1954" height="843" alt="image" src="https://github.com/user-attachments/assets/834b3ce0-2200-4787-865f-83ab628c7f00" />

**select back up policy and also select volume encryption as oracle managed keys**
<img width="1965" height="853" alt="image" src="https://github.com/user-attachments/assets/f3f1e947-cf48-4cd4-9896-d0a34e03441e" />

**block volume created**
<img width="1918" height="886" alt="image" src="https://github.com/user-attachments/assets/bfe6551d-ffa6-4555-b6c9-6ad567067ae7" />

## Steps to Attach Block Volume to Compute Instance

> click on attached instances

> click on attach to instance

<img width="1913" height="781" alt="image" src="https://github.com/user-attachments/assets/ea06ea2d-fc1f-4f90-af21-0578d0bfa9cd" />

> Click on ISCSI. It is a common standard it can be used for all Linux OS types (Red HAT Linux, Oracle Linux etc). Para virualized is only used for only Oracle Linux. Click on always Read/Write. Do not use shared access( we never shared Block volume)

<img width="1558" height="836" alt="image" src="https://github.com/user-attachments/assets/5950e652-65fe-4b2e-a0e1-9e82b363fd7b" />

<img width="1763" height="767" alt="image" src="https://github.com/user-attachments/assets/31566ecf-1e34-4c70-a62c-77f2d6476d04" />

<img width="1777" height="701" alt="image" src="https://github.com/user-attachments/assets/d86f435f-8102-4a74-8bd0-9483c95cb0d6" />




