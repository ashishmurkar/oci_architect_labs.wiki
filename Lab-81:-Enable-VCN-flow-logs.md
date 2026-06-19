# Steps to enable VCN flow logs

Open Virtual cloud networks.

Open the VCN.

Open subnet. Go to monitoring Tab.

<img width="1917" height="816" alt="image" src="https://github.com/user-attachments/assets/f1c9001a-7a0d-4630-a5c5-a18f87cf299f" />

In logs. in more actions. we have enable option. click on that option

<img width="1917" height="861" alt="image" src="https://github.com/user-attachments/assets/0b74ad94-2295-4a71-b32c-89ece175dbc3" />


first we need to create log group

<img width="1522" height="780" alt="image" src="https://github.com/user-attachments/assets/3a7db9d5-0635-4ba3-94ff-1dab8d7188d0" />

<img width="1915" height="832" alt="image" src="https://github.com/user-attachments/assets/b9454e30-a4ed-487b-aacd-386e66ce183a" />

we  require capture filter to create flow log

Steps to create Capture Filter:

Click on Navigation menu. Click on networking-> Network Command Center. Click on Capture Filter.

<img width="1936" height="671" alt="image" src="https://github.com/user-attachments/assets/26dcf491-4d18-4d9c-b453-7704c37e086c" />

<img width="1912" height="562" alt="image" src="https://github.com/user-attachments/assets/1690acf7-a4f9-49be-8e8b-21299411495b" />

> Traffic Disposition: All

> Include/Exclude: Include

> Source CIDR: 0.0.0.0/0

> Destination CIDR: 0.0.0.0/0

> IP Protocol: TCP

> Source Port Range: (blank)

> Destination Port Range: 22-22

<img width="1958" height="852" alt="image" src="https://github.com/user-attachments/assets/058a9f96-24a9-454a-86a8-2cb16c464ab7" />

capture filter created

<img width="1917" height="512" alt="image" src="https://github.com/user-attachments/assets/6e8a875c-264f-487a-966b-acee2d1ffe82" />

Now, enable flow log

<img width="1915" height="625" alt="image" src="https://github.com/user-attachments/assets/dee7b48a-e9ce-47f9-97d6-6ef54dc5a7b0" />

<img width="1917" height="860" alt="image" src="https://github.com/user-attachments/assets/366808f7-d2f4-4bdd-9179-d8d9550b64c9" />

<img width="1522" height="786" alt="image" src="https://github.com/user-attachments/assets/0f4758d0-903c-4592-b834-1c0f6993ac1c" />

