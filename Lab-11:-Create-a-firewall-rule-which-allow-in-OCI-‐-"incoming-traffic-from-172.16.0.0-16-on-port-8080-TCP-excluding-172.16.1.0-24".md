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

 