# Create a rule in OCI SL allowing incoming traffic from 172.16.0.0/16 on port 8080/TCP excluding 172.16.1.0/24

In OCI Security Lists and NSGs you CANNOT create DENY rules. OCI only supports ALLOW rules, and everything else is implicitly denied.

Our Requirement

Allow traffic from: 172.16.0.0/16
BUT exclude: 172.16.1.0/24
Port: 8080/TCP

✔ Since we cannot “Deny,” we must:

Allow only the parts of 172.16.0.0/16 except the /24 you want to block.

OCI supports using multiple CIDR rules to cover the allowed ranges. The allowed ranges are given below

1️⃣ Allow 172.16.0.0/24
2️⃣ Allow 172.16.2.0/23
3️⃣ Allow 172.16.4.0/22
4️⃣ Allow 172.16.8.0/21
5️⃣ Allow 172.16.16.0/20
6️⃣ Allow 172.16.32.0/19
7️⃣ Allow 172.16.64.0/18
8️⃣ Allow 172.16.128.0/17

These ranges together = full 172.16.0.0/16 minus the excluded 172.16.1.0/24.

## Use below Navigation to allow the above CIDR ranges 

1. Login

OCI Console → Menu (≡)

2. Go to Networking

Networking → Virtual Cloud Networks

3. Select Your VCN

Click your VCN name (the one where Hub_SL is attached)

4. Open Security Lists

VCN Dashboard → Security Lists

5. Choose Your Security List

Click on:
🔹 Hub_SL

6. Add Ingress Rules

Inside Hub_SL page:
➡ Ingress Rules → Add Ingress Rule

You now add the allowed ranges one by one:

🟩 Add Rule 1

Source CIDR: 172.16.0.0/24
Protocol: TCP
Destination Port: 8080
➡ Add Ingress Rule

🟩 Add Rule 2

Source CIDR: 172.16.2.0/23
Protocol: TCP
Destination Port: 8080
➡ Add

🟩 Add Rule 3

Source CIDR: 172.16.4.0/22
Protocol: TCP
Destination Port: 8080
➡ Add

🟩 Add Rule 4

Source CIDR: 172.16.8.0/21
Protocol: TCP
Destination Port: 8080
➡ Add

🟩 Add Rule 5

Source CIDR: 172.16.16.0/20
Protocol: TCP
Destination Port: 8080
➡ Add

🟩 Add Rule 6

Source CIDR: 172.16.32.0/19
Protocol: TCP
Destination Port: 8080
➡ Add

🟩 Add Rule 7

Source CIDR: 172.16.64.0/18
Protocol: TCP
Destination Port: 8080
➡ Add

🟩 Add Rule 8

Source CIDR: 172.16.128.0/17
Protocol: TCP
Destination Port: 8080
➡ Add

🟢 Done!

You have now successfully allowed everything in 172.16.0.0/16
EXCEPT 172.16.1.0/24, using only allow rules — the OCI-correct way.

## Refer the screenshots for better understanding

<img width="1918" height="782" alt="image" src="https://github.com/user-attachments/assets/982ea363-f8ec-40c0-8022-2a56d320bfee" />

<img width="1912" height="805" alt="image" src="https://github.com/user-attachments/assets/62e2b45c-8272-41be-9a53-a47e8f24f766" />

<img width="1907" height="852" alt="image" src="https://github.com/user-attachments/assets/eb0178f0-e296-4f25-958a-312e2b14a7df" />

<img width="1917" height="838" alt="image" src="https://github.com/user-attachments/assets/09575039-a3da-42f5-b988-6e1e47105bed" />

<img width="1906" height="853" alt="image" src="https://github.com/user-attachments/assets/a50dbda0-fd06-4147-9f80-eb94a122540c" />

<img width="1082" height="847" alt="image" src="https://github.com/user-attachments/assets/de21df28-56c3-4037-9f68-6e9f0e2c7274" />

In similar way all the eight rules should be added 

<img width="1912" height="858" alt="image" src="https://github.com/user-attachments/assets/54b75ff3-847d-48a0-82f5-08fadff0df6a" />

<img width="1686" height="772" alt="image" src="https://github.com/user-attachments/assets/11d81c4e-a10e-4867-a03f-e63f1e0435d6" />



 