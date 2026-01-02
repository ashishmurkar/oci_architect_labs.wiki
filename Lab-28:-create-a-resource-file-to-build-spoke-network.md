# Purpose of a Spoke Network

**A spoke network** is used to host application workloads in isolation, while relying on a central hub network for shared connectivity, security, and governance.

**🔹 Why Spoke Networks Are Used**

**Application Isolation**

> Each application (e.g., Flipkart app) runs in its own VCN

> Issues in one app do not affect others

**Centralized Security (via Hub)**

> Internet access, firewalls, WAF, and inspection are handled in the hub

> Spokes remain private and secure

**Scalability**

> New applications = new spoke

> No redesign of existing networks required

**Controlled Traffic Flow**

> Spoke traffic is routed through the hub using DRG

> Enables inspection, logging, and policy enforcement

**Least Privilege Networking**

> Spokes have only the routes and access they need

> Reduces attack surface

**🔹 Spoke Network in Flipkart Context**

> For a Flipkart-like application:

> Web, App, and DB tiers run in private subnets

> No direct internet exposure

> Outbound traffic goes through hub-managed NAT / firewall

> Inter-service communication is secured via DRG routing

## Screenshots

**Flip_network_comp**
<img width="1500" height="977" alt="image" src="https://github.com/user-attachments/assets/3622e098-8b15-4ddb-91dd-3591e28a18fd" />

**Flip_compute&storage_comp**
<img width="1490" height="971" alt="image" src="https://github.com/user-attachments/assets/575a6ad7-4362-4062-976e-0c05588eb7f5" />

<img width="1502" height="986" alt="image" src="https://github.com/user-attachments/assets/98a37c18-0329-44f7-9d59-b559bd8998e3" />

<img width="1506" height="972" alt="image" src="https://github.com/user-attachments/assets/c1b15185-17dc-4adb-af12-10d6f600e380" />

<img width="1918" height="866" alt="image" src="https://github.com/user-attachments/assets/e1039f31-04ae-41dc-84a3-5c96d40bbfab" />

<img width="1497" height="972" alt="image" src="https://github.com/user-attachments/assets/160b575a-bab7-430f-a044-15a4bdf5d6e9" />

<img width="1903" height="867" alt="image" src="https://github.com/user-attachments/assets/b75a693d-bb5b-454d-a813-c97aa438b359" />

**Flip_vcn**
<img width="1918" height="846" alt="image" src="https://github.com/user-attachments/assets/474f026a-6e35-4f3d-bb56-8c9cfad18e88" />

<img width="1516" height="972" alt="image" src="https://github.com/user-attachments/assets/e48801b5-1b97-46ef-be32-730374228c6a" />

<img width="1506" height="980" alt="image" src="https://github.com/user-attachments/assets/c4de629d-072b-4961-ac84-e0739435198a" />

<img width="1920" height="612" alt="image" src="https://github.com/user-attachments/assets/c4e28b7b-cef4-44ef-9fb7-73b46ab62880" />

<img width="1497" height="980" alt="image" src="https://github.com/user-attachments/assets/006ad8d4-2caa-4f2a-a8f0-d15ff9f9a1ca" />

<img width="1727" height="791" alt="image" src="https://github.com/user-attachments/assets/f85a7b1c-cdb0-4e45-8943-bbc250dfbaee" />

**internet gateway**
<img width="1497" height="976" alt="image" src="https://github.com/user-attachments/assets/60f7e853-ed9f-4739-b17e-892b00f35eef" />

<img width="1918" height="716" alt="image" src="https://github.com/user-attachments/assets/e897fe97-f864-4691-b131-e96a77c220bb" />

<img width="1481" height="971" alt="image" src="https://github.com/user-attachments/assets/b3a46f43-8954-4bd9-ab19-83aa953a25e8" />

<img width="1915" height="835" alt="image" src="https://github.com/user-attachments/assets/7621c340-40f5-4294-b154-99ae3727d295" />

<img width="1911" height="870" alt="image" src="https://github.com/user-attachments/assets/bb88862e-3c04-472d-83be-9eab79335b83" />

**nat_gateway creation**
<img width="1501" height="971" alt="image" src="https://github.com/user-attachments/assets/2b2d18a9-e54a-4b71-b70e-53aebe80ba9c" />

<img width="1692" height="392" alt="image" src="https://github.com/user-attachments/assets/932255cb-73a9-40e8-b88e-220e026d77bc" />

**public and private route table creation**
<img width="1491" height="970" alt="image" src="https://github.com/user-attachments/assets/0cc9848f-d20d-4533-8d69-a10fa4fa5281" />

<img width="1487" height="981" alt="image" src="https://github.com/user-attachments/assets/8c8f0c50-e040-49f7-a504-94cc9b3ffd9c" />

<img width="1490" height="973" alt="image" src="https://github.com/user-attachments/assets/1d81f9ed-4ce3-415f-a747-d7dc4d240c2a" />

<img width="1918" height="727" alt="image" src="https://github.com/user-attachments/assets/30cdcb7f-52fd-4463-9b4b-bd0dbec06861" />

<img width="1497" height="977" alt="image" src="https://github.com/user-attachments/assets/b7fa4427-9106-4ee9-a22b-ccdd950b7dda" />

<img width="1918" height="838" alt="image" src="https://github.com/user-attachments/assets/4f8a38dc-8382-457a-b1d7-c20fdf411901" />

**public and private security list**
<img width="1497" height="977" alt="image" src="https://github.com/user-attachments/assets/360ef24c-600b-45d8-a88c-dc8cba314660" />

<img width="1505" height="980" alt="image" src="https://github.com/user-attachments/assets/909c2082-ba4c-44d4-b6da-864d532c0bba" />

<img width="1500" height="982" alt="image" src="https://github.com/user-attachments/assets/5fa284f1-e0a4-44a6-8528-dd7cadaafea3" />

<img width="1500" height="966" alt="image" src="https://github.com/user-attachments/assets/fb28dc32-698f-42af-9890-bd3cc967cd7e" />

<img width="1917" height="930" alt="image" src="https://github.com/user-attachments/assets/e37b2ab5-6050-42c1-a283-b3041339f238" />


**public and private subnets**
<img width="1516" height="972" alt="image" src="https://github.com/user-attachments/assets/792ace42-54f7-4f77-b3e5-189f6ada1e60" />

<img width="1918" height="755" alt="image" src="https://github.com/user-attachments/assets/e975fde9-f65b-4479-9c6c-1af5ac75775a" />

<img width="1918" height="767" alt="image" src="https://github.com/user-attachments/assets/709719eb-d1bd-4231-b0e4-527ce29a7868" />

<img width="1483" height="983" alt="image" src="https://github.com/user-attachments/assets/01e198f7-4324-4687-9ded-0c3872ce9ce9" />

<img width="1924" height="896" alt="image" src="https://github.com/user-attachments/assets/b3a0a778-2950-420f-b507-17cd4dc4780f" />

