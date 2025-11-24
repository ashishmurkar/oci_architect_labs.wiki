# Step by step procedure to create security list and attaching it to the subnet

> Sign in to OCI Console.

> Open the Navigation Menu → Networking → Virtual Cloud Networks.

<img width="1931" height="837" alt="image" src="https://github.com/user-attachments/assets/7c44d9a8-e1b3-4d37-b729-c106dce9c1db" />

> Click the VCN that contains the subnet you want to modify.

<img width="1616" height="723" alt="image" src="https://github.com/user-attachments/assets/0a671d25-9892-4813-88a0-18ed60b6a62d" />

> In the VCN page left menu, click Security Lists.

<img width="1431" height="762" alt="image" src="https://github.com/user-attachments/assets/95bcf871-9edc-43eb-957c-56ca900b94a8" />

> Click Create Security List.

<img width="1577" height="802" alt="image" src="https://github.com/user-attachments/assets/9510e9a0-6706-473c-a695-85d0f7ac1e2f" />

> Display Name: app-security-list (Hub_SL)

> Compartment: (should already be selected)

> Optionally add a Description.

> Under Ingress Rules click Add Ingress Rules and enter one or more rules:

> Source Type: CIDR / Service / Network Security Group

> Source CIDR: e.g. 0.0.0.0/0 (or a specific CIDR for better security)

> IP Protocol: TCP / UDP / ICMP / All

> Destination Port Range: e.g. 22 or 80-443

<img width="1384" height="753" alt="image" src="https://github.com/user-attachments/assets/a2bb35c7-fd0f-4758-9058-2868e9a47dd3" />

> Under Egress Rules click Add Egress Rules and enter rules:

> Destination Type: CIDR

> Destination CIDR: e.g. 0.0.0.0/0 (or narrower)

> IP Protocol: All (or restrict to TCP/UDP)

> Click Add.

> Click Create Security List.

<img width="1927" height="828" alt="image" src="https://github.com/user-attachments/assets/1383e68a-ae7d-42cc-b8f2-06647bf0deed" />

<img width="1662" height="566" alt="image" src="https://github.com/user-attachments/assets/8d223c73-019a-447f-810e-7c3b6c284e0f" />


# Attach the Security List to a Subnet

> In the VCN page left menu, click Subnets.

<img width="1661" height="566" alt="image" src="https://github.com/user-attachments/assets/9329d2f4-1920-44a8-86c3-2f962713c201" />

> Click the target Subnet.

<img width="1691" height="597" alt="image" src="https://github.com/user-attachments/assets/5b9e3b69-d5cc-454a-a523-e98412d2c327" />

> Click Edit (top right of Subnet details).

> Under Security Lists you’ll see the Default security list and a list of other available security lists.

<img width="1697" height="577" alt="image" src="https://github.com/user-attachments/assets/273ebbe9-fe98-45cd-9dcc-62dc0fdbaec0" />

> Check the new app-security-list (you can attach multiple security lists).

<img width="1930" height="829" alt="image" src="https://github.com/user-attachments/assets/d5a0c981-5eb1-4b59-a5df-533898168c4d" />

> Click Save Changes.

> Delete the default security list

<img width="1702" height="646" alt="image" src="https://github.com/user-attachments/assets/301fd8f4-2c86-4047-b6a3-e7f22dd23099" />

<img width="1714" height="590" alt="image" src="https://github.com/user-attachments/assets/88cf9524-2ed8-4ad6-a785-7b6e54b63ca2" />
