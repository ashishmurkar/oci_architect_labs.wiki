# How to Resize Block Volume (Step-by-Step)

In OCI:

****You can increase size anytime****

****You cannot decrease size****

****You can also change performance (VPUs/GB)****

## Step 1: OCI Console (GUI)

> Go to Block Storage → Block Volumes

> Select your volume

> Click Edit

> Change:

> Size (GB)

> Performance (VPUs/GB)

> Click Save Changes

<img width="1915" height="862" alt="image" src="https://github.com/user-attachments/assets/c35aa7c4-457d-4825-8da5-31ee40010725" />

<img width="1545" height="845" alt="image" src="https://github.com/user-attachments/assets/4074ab9f-bca8-4e44-9ab5-19f68aa5f9fa" />

<img width="1857" height="808" alt="image" src="https://github.com/user-attachments/assets/a49f6ce3-6c72-4cd4-baad-94f8e17d2040" />

**copy the both commands**

## Step 2: Increase Disk Size from server level

**login to the server via putty check the size of block volume using lsblk command**

<img width="820" height="518" alt="image" src="https://github.com/user-attachments/assets/49b8f033-bd51-4f4f-b5c1-ddcb8ab8d0dd" />

and we also check the current size of the specific disk we want to increase
```
lsblk -ap /dev/sdb | head -2
```
<img width="827" height="522" alt="image" src="https://github.com/user-attachments/assets/2a47e421-970b-4f84-b28c-f751226e1f7f" />

Now, Edit the copied rescan command according to the current requirement (i.e., which disk we want to upgrade)
```
sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1
```
```
echo "1" | sudo tee /sys/class/block/sdb/device/rescan
```
and then run lsblk command to check disk size is increased or not
```
lsblk
```
```
lsblk -ap /dev/sdb | head -2
```
here we can see disk size is increased

<img width="857" height="527" alt="image" src="https://github.com/user-attachments/assets/61773c46-ce4a-4434-a91d-5b171d68d55e" />

<img width="817" height="527" alt="image" src="https://github.com/user-attachments/assets/7a1496ac-f6e8-4756-8bdc-5200246bd569" />

<img width="838" height="526" alt="image" src="https://github.com/user-attachments/assets/d1bb789f-f4ca-4971-b30f-ab758c5dde59" />

**But logical volume is still not increased**

## Step 3 : Verify whether the partition exists

to check partition exist or not use the below command
```
sudo parted /dev/sdb print
```
<img width="827" height="521" alt="image" src="https://github.com/user-attachments/assets/bb5e8d82-3832-4bc0-abac-2062914e183f" />
**In the screen above, we can see that the size of the partition remains the same as before**

## Step 4 : Increase the partition to new size

Now to increase the partition use below command
```
sudo growpart /dev/sdb 1
```
below we can see old and new size of partition

<img width="871" height="532" alt="image" src="https://github.com/user-attachments/assets/ea1b9b45-1e69-4a0c-98a4-ce23a5d3ead8" />

Again run the partition command and check the size of part
```
sudo parted /dev/sdb print
```
Now size of the partition is increased

<img width="833" height="525" alt="image" src="https://github.com/user-attachments/assets/25451041-6060-4543-bec8-9e98bd274346" />

Run lsblk command and check size of disk and partition

As we can see, the size has increased
<img width="838" height="523" alt="image" src="https://github.com/user-attachments/assets/3ae30d98-797f-40d5-97af-bed425aba570" />

Now, run the command to display detailed information about a specific logical volume (lv_hub) in a volume group (vg_hub)
```
lvdisplay -am /dev/mapper/vg_hub-lv_hub
```
The logical volume is still the same as before; it has not increased yet
<img width="836" height="622" alt="image" src="https://github.com/user-attachments/assets/1e04010f-d26d-4efe-aac0-96e0387f1f7b" />

next, we Resize the Physical Volume
```
pvresize /dev/sdb1
```
```
pvdisplay /dev/sdb1
```
Physical volume still display the old volume in allocated PE

<img width="820" height="616" alt="image" src="https://github.com/user-attachments/assets/19f9f660-1939-4414-a5da-01697719cd44" />

we can check volume group allocated PE also
```
vgdisplay vg_hub
```
in below screen, we can see total PE,allocated PE and free PE

<img width="827" height="620" alt="image" src="https://github.com/user-attachments/assets/61bbd25e-b501-4330-87cf-1349a4d9a32a" />

As we can see below, Logical volume is still not increased

<img width="818" height="612" alt="image" src="https://github.com/user-attachments/assets/d65ab621-6999-43fe-89aa-b26863ae10de" />

<img width="832" height="612" alt="image" src="https://github.com/user-attachments/assets/d1359f0c-b4d6-4ae9-99e1-3ba27abacf14" />


Step 5: Extend the logical volume

use below command to extend logical volume

```
lvextend -l +100%FREE /dev/mapper/vg_hub-lv_hub
```
<img width="825" height="622" alt="image" src="https://github.com/user-attachments/assets/af61db86-a26f-4fe8-8646-d653f31400b3" />

<img width="860" height="627" alt="image" src="https://github.com/user-attachments/assets/514d0c1f-1128-44dd-ad04-af578502b70d" />
**logical volume increased**

**But df –h still shows the old value**
<img width="813" height="617" alt="image" src="https://github.com/user-attachments/assets/91829b30-6230-4cb6-a425-78ba3b601623" />

**The last step is to resize the file system to extended 10 gb with right file format**
```
resize2fs /dev/mapper/vg_hub-lv_hub
```

<img width="880" height="636" alt="image" src="https://github.com/user-attachments/assets/b4d62c87-beb1-48cf-b838-f42be9465d39" />

Finally, as shown in the screen below, running df -h confirms that the logical volume has been extended to the required size

<img width="848" height="628" alt="image" src="https://github.com/user-attachments/assets/8fc864bd-7c71-4fc0-abf0-53a10aec9f70" />

