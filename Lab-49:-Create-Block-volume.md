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

## iSCSI volume provisioning with LVM(Logical Volume Management)

**login to flip server using jump server login method**

<img width="835" height="526" alt="image" src="https://github.com/user-attachments/assets/9c11a4e3-8ce9-4900-a41a-50e85448ef9f" />

**Execute lsblk to see the list of block devices { Note: lsblk stands for list block devices.
It reads kernel information about all block devices (disks, partitions, LVM volumes, loop devices, etc.).

It does not access the data on the disks; it only queries the block device metadata.}**

<img width="803" height="193" alt="image" src="https://github.com/user-attachments/assets/7630a577-458b-4eca-9f0d-f96490916406" />

**the above image shows only boot volume not block volume**

**Copy the ISCSI commands from the attached instances. Go to Block volumes -> click on Block volume you have created -> click on attached instances -> click on more actions ->click on iSCSI IPv4 commands & information.**

<img width="1913" height="887" alt="image" src="https://github.com/user-attachments/assets/bbf07ce4-b9bd-4976-86ff-0cb873dac60e" />

<img width="1570" height="830" alt="image" src="https://github.com/user-attachments/assets/3c39a187-d472-430e-867e-45cfef0aa316" />

<img width="832" height="522" alt="image" src="https://github.com/user-attachments/assets/a4f8f772-83ee-4b36-8ea3-75eb2764a023" />

**We can see a block volume of 100GB which we have created is now showing in the flip-server**
<img width="839" height="523" alt="image" src="https://github.com/user-attachments/assets/0545a597-6d81-4d63-8ce4-54b45843b07b" />

**execute df -h to check the block volume mounted on instance**

<img width="887" height="552" alt="image" src="https://github.com/user-attachments/assets/100812d3-6021-49a8-aa91-ba63d72f25e4" />
**The attached block volume (sdb) is currently a raw disk without partition, filesystem, or mount point. Since it is not mounted, it does not appear in the df -h output.**


## Formatting and mounting the block volume sdb disk

**Execute fdisk /dev/sdb**

<img width="840" height="525" alt="image" src="https://github.com/user-attachments/assets/fe8e31c2-7d2c-4bd0-b16a-29658b8216e8" />

**enter m for help**
<img width="934" height="1016" alt="image" src="https://github.com/user-attachments/assets/b9e3c659-4c82-4abe-90fe-7ef3c779b5b5" />

**enter n for new partition**

<img width="953" height="1017" alt="image" src="https://github.com/user-attachments/assets/05ba8eb9-e154-4c2c-9c63-e44097228152" />

**Enter p since we are partitioning for first time and then enter 1 for one partion. **

<img width="667" height="167" alt="image" src="https://github.com/user-attachments/assets/aea7b26a-6e06-4cd4-8a98-a7d5fdc0c64c" />

<img width="1043" height="1023" alt="image" src="https://github.com/user-attachments/assets/eec8418b-8870-467e-9280-6db17a140fc6" />
**new partioin created**

**type w to write table and exit**
<img width="949" height="1016" alt="image" src="https://github.com/user-attachments/assets/f4af643f-a653-47e0-b150-5ae2c18c5599" />

<img width="1117" height="393" alt="image" src="https://github.com/user-attachments/assets/228d1b00-a8d3-4ffd-a033-e13a41a13514" />

## Steps to Create Physical Volume

execute command pvcreate /dev/sdb1 to create physical volume in disk sdb

<img width="707" height="112" alt="image" src="https://github.com/user-attachments/assets/e6851fbd-adc3-4837-9977-3320c4a21980" />

to display the physical volume created

pvdisplay /dev/sdb1

<img width="1239" height="1031" alt="image" src="https://github.com/user-attachments/assets/253f8dca-3fa6-43c0-8807-0c1d1234a1a2" />
