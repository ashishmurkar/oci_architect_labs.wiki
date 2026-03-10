# Architecture Overview

The architecture contains three layers:

> Web Tier – Public subnet (handles user requests)

> Application Tier – Private subnet (business logic)

> Database Tier – Private subnet (data storage)

## Traffic flow

Internet
   │
Load Balancer
   │
Web Server (Public Subnet)
   │
App Server (Private Subnet)
   │
Database Server (Private Subnet)

## Steps to create 3 tier setup in OCI

**Step 1 : Create 3 Subnets for web, app and db in app VCN i.e flip-vcn**

<img width="1913" height="850" alt="image" src="https://github.com/user-attachments/assets/38b53e36-123b-4b26-9588-fb0c40dc2caf" />

**Step 2: create security list for each of the subnets and attach to the subnets**

<img width="1903" height="815" alt="image" src="https://github.com/user-attachments/assets/ca036b60-5fef-4640-8983-0c813262f01d" />

**step 3: update the security rules **

**traffic will flow from app-subnet to db subnet, check the egress of app-subnet and add ingress in db-subnet**

<img width="1552" height="512" alt="image" src="https://github.com/user-attachments/assets/92519bee-085c-49a1-8621-1214c3eda4dc" />
**in app sl all protocol egress is allowed**

<img width="1921" height="833" alt="image" src="https://github.com/user-attachments/assets/ce0dffd0-5edc-4619-8a21-8344cd28cb13" />

<img width="1586" height="722" alt="image" src="https://github.com/user-attachments/assets/d067d14e-5631-4399-ad79-418512662988" />

**in web sl add ingress rule to allow traffic from internet on port 80 also add egress to allow traffic to go from web to app**

<img width="1581" height="671" alt="image" src="https://github.com/user-attachments/assets/c7317756-256a-48db-85bf-3639c6a32c2e" />


**step: 4 Route tables**

create custom route tables for all the three subnets only create route in web subnet to allow traffic from internet to web subnet, no need to create route for the app and db subnets as they are within the same vcn, we need to create route for nat and service gateway in the app subnet only

<img width="1570" height="597" alt="image" src="https://github.com/user-attachments/assets/bdb6589e-a49e-40a5-b9db-14c7186f579a" />

## step 5: Load balanacer creation:

Go to Networking → Load Balancers

**click on create**
<img width="1918" height="660" alt="image" src="https://github.com/user-attachments/assets/7ae94595-fd20-4c0a-9042-e288904e7a7e" />

<img width="1945" height="753" alt="image" src="https://github.com/user-attachments/assets/617baa54-6625-4803-987d-59335b81693b" />

**choose the network and suitable bandwidth as per requirement**
<img width="1482" height="830" alt="image" src="https://github.com/user-attachments/assets/69392dae-7ddb-4575-823b-a54151642f48" />

<img width="1927" height="876" alt="image" src="https://github.com/user-attachments/assets/40a4e16b-2ed9-4f2d-8ee8-7dd211334c45" />
**choose policy weighted round robin**
Weighted Round Robin is a load balancing algorithm where backend servers are assigned weights based on their capacity, and traffic is distributed proportionally so that servers with higher weights receive more requests than servers with lower weights.

**add instances**
<img width="1918" height="842" alt="image" src="https://github.com/user-attachments/assets/4c18f172-5716-487e-8d09-7e289c0a1c1d" />

select protocol tcp in health check policy
<img width="1951" height="873" alt="image" src="https://github.com/user-attachments/assets/09f639fd-8b8d-4f02-9bc6-8b722294583f" />
**A Health Check continuously monitors backend servers to ensure they are healthy and able to handle requests.
If a server fails the health check, the load balancer stops sending traffic to that server.**

**always select manual option for security list**
<img width="1938" height="840" alt="image" src="https://github.com/user-attachments/assets/0b52f6aa-4b3e-4d94-8373-b04f4f044828" />

## Listener configuration
A listener in a load balancer is a configuration that accepts incoming traffic on a specific protocol and port and forwards the request to a backend set of servers for processing.

**select protocol http on port 80**
<img width="1939" height="841" alt="image" src="https://github.com/user-attachments/assets/6858c505-4751-416f-b948-6c165e408607" />

**enable error and access logs, this is require whenever the load balancer not working, to check the error and to rectify it accordingly**

<img width="1918" height="838" alt="image" src="https://github.com/user-attachments/assets/7088f26b-3847-441d-b0d2-48f4372aa5f6" />

<img width="1918" height="820" alt="image" src="https://github.com/user-attachments/assets/b4b5708a-6ccc-4e8a-b22d-b6b2d2075944" />

<img width="1918" height="646" alt="image" src="https://github.com/user-attachments/assets/db70bc1d-3c17-4007-b3df-5a0741ee0ada" />
**lb health was critical**

<img width="1915" height="633" alt="image" src="https://github.com/user-attachments/assets/7953b5f0-6941-466e-ae73-4a55dedfb20f" />
**rectified firewall is blocking traffic on port 80, so allowed traffic on port 80 and lb health changed to ok**

**copy the lb public ip and try to open it on browser**
<img width="1918" height="730" alt="image" src="https://github.com/user-attachments/assets/d0898761-ae9f-4a93-98ae-b2bc4effc46f" />

<img width="1918" height="938" alt="image" src="https://github.com/user-attachments/assets/16523d0c-33b7-46fd-930c-51564726038d" />

