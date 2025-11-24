# Step by step method for adding rules in SL

> Open Navigation Menu → Networking → Virtual Cloud Networks.

> Click the VCN that contains the Security List.

<img width="1924" height="838" alt="image" src="https://github.com/user-attachments/assets/8242134d-f6fa-44c1-91e0-2d46921520f7" />

> In the VCN menu click Security Lists and then click the security list you want to edit.

<img width="1599" height="835" alt="image" src="https://github.com/user-attachments/assets/9e5ab998-d128-44e3-801a-256f5a18904b" />

<img width="1595" height="738" alt="image" src="https://github.com/user-attachments/assets/96a0d46e-ebce-4a4e-b224-59b76ad30d63" />

<img width="1616" height="648" alt="image" src="https://github.com/user-attachments/assets/93e9ffd7-4910-4c59-a70c-df48fc26a75b" />

> On the Security List page, scroll to Ingress Rules or Egress Rules.

> Click Add Ingress Rules or Add Egress Rules.

<img width="1620" height="792" alt="image" src="https://github.com/user-attachments/assets/fe3fb13a-3695-4bfe-b66a-5e4c169214ee" />

> Fill the fields for each rule:

Source Type / Destination Type: CIDR, Service, or Network Security Group.

Source CIDR / Destination CIDR: e.g. 203.0.113.4/32 or 0.0.0.0/0.

IP Protocol: TCP, UDP, ICMP, or All.

Source Port Range: (rarely used for ingress)

Destination Port Range: e.g. 22, 80, 443, or range 1024-65535.

(Optional) Description for clarity.

> Click Add (for each rule) then Save (or Create / Update) on the Security List page.

<img width="1913" height="792" alt="image" src="https://github.com/user-attachments/assets/c0cccca9-f770-4080-8f6b-2b379dfa00f0" />

<img width="1690" height="697" alt="image" src="https://github.com/user-attachments/assets/420f835e-a258-465f-aa8d-df871fb04e48" />
