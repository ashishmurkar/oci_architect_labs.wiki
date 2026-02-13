# Connect to Spoke compute from Bastion Server


## Basic Architecture (What must exist)

You typically have:

Bastion Server (Public Subnet) → Has Public IP

Spoke Server (Private Subnet) → No Public IP

Flow:

Your Laptop → Bastion → Spoke VM

<img width="1902" height="701" alt="image" src="https://github.com/user-attachments/assets/53752c6c-2201-460a-88cb-891fcac1ac39" />

<img width="1918" height="645" alt="image" src="https://github.com/user-attachments/assets/a1af3514-96fa-4aa3-851c-75feef048bd3" />


## Check Security List / NSG Rules (MOST COMMON FAILURE)

**On Spoke Subnet (Inbound Rule)**

Allow SSH from Bastion subnet CIDR (10.0.0.0/24), NOT 0.0.0.0/0.

**On Bastion Subnet (Outbound Rule)**

Usually default allows all egress, but verify:

| Destination | 0.0.0.0/0 or Spoke CIDR |
| Protocol | All |

<img width="1640" height="668" alt="image" src="https://github.com/user-attachments/assets/de4e379a-d982-4fd6-a57d-7a19c65011ce" />

## Verify Bastion Can Reach Spoke

**login to bastion server**

<img width="822" height="532" alt="image" src="https://github.com/user-attachments/assets/0187ce0e-2f50-48ef-855b-b758f42cd9f2" />

**create folder keys**

<img width="832" height="521" alt="image" src="https://github.com/user-attachments/assets/a4fcdbf8-e261-4c5e-84bc-98b2857a2e30" />

**create file privkey.pem inside keys diectory and paste the pem key format inside that file**

<img width="812" height="510" alt="image" src="https://github.com/user-attachments/assets/5a5545e8-4f01-40bc-870e-cbd0642ae576" />

**login to flip server by using below commands**
ssh -i /root/keys/privkey.pem opc@10.0.2.6

<img width="828" height="517" alt="image" src="https://github.com/user-attachments/assets/3fa806bf-2ac1-4bcf-b2f4-498f6ce83da2" />

