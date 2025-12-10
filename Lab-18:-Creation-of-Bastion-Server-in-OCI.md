# Step by step procedure to create bastion server in OCI

> Click on the burger menu

> Click on the compute

> Click on instances

> Click on create instance

> Give name of the instance (Bastion_server)

> Select compartment

> Select availability domain

> In advanced option select on demand capacity

> No need to select fault domain

> Select image (Oracle linux)

> Select shape (AMD) flex E5

> Click next to security (keep as it is)

> go to networking

> Select existing VCN as primary network

> select network compartment (hub_network_comp)

> Select hub_VCN

> Select public subnet

> Click automatically assign IPv4 address

> In add SSG keys select option generate a key pair

> Download both private and public keys

> Block volume will be remain as it is

> Click on view estimated cost, you can view the cost there

> Click on create

## Refer Screenshots

<img width="1934" height="827" alt="image" src="https://github.com/user-attachments/assets/e3581ca5-f421-41e6-b803-c3240b91f345" />

<img width="1918" height="716" alt="image" src="https://github.com/user-attachments/assets/29c63d45-b76f-4765-83f4-37d9df19c031" />

<img width="1931" height="755" alt="image" src="https://github.com/user-attachments/assets/35850055-ed87-44de-9e25-84bb5bf87588" />

<img width="1918" height="848" alt="image" src="https://github.com/user-attachments/assets/2cf0e8b4-d05e-4fde-8459-9f4d07c9b4a1" />

<img width="1269" height="627" alt="image" src="https://github.com/user-attachments/assets/7b261192-7da1-4fa3-8c1c-cf5daa6c5b6b" />

<img width="1012" height="780" alt="image" src="https://github.com/user-attachments/assets/63f2244b-12ac-46fc-9877-51ec735c26e0" />

<img width="1918" height="857" alt="image" src="https://github.com/user-attachments/assets/61398030-e1ff-44eb-97dc-8ae0f0c05a99" />

<img width="1527" height="812" alt="image" src="https://github.com/user-attachments/assets/cbe800d5-3c3d-46fd-b3f2-0ed1324baed8" />

<img width="1918" height="807" alt="image" src="https://github.com/user-attachments/assets/00a3a701-f118-4f58-894e-2f93c31f9eea" />

## Conversion prem format key to ppk format key

> Open puttygen

> Load private key

> Save the ppk format key 

<img width="763" height="568" alt="image" src="https://github.com/user-attachments/assets/5e7932d2-0963-46cc-b4ca-08ac1788e1b4" />

<img width="935" height="638" alt="image" src="https://github.com/user-attachments/assets/ed058179-7a5e-423b-a1a2-6b963078feec" />

<img width="801" height="585" alt="image" src="https://github.com/user-attachments/assets/8ffacf56-a07c-4c94-9dac-17ed7d07bd3f" />

<img width="1095" height="178" alt="image" src="https://github.com/user-attachments/assets/8f6df7be-fb29-463a-8a28-3936c595ad1a" />

## Steps to login in putty using ppk key

> Copy public key from instance and paste in putty

> Go to ssh in putty and click on auth

> Select the converted ppk key

> Then click on open

> Login with username opc and enter

> this is how we connected to the instance

## Refer Screenshots

<img width="598" height="538" alt="image" src="https://github.com/user-attachments/assets/490247e7-1c39-49ef-bfa7-5e9b42313cf5" />

<img width="602" height="550" alt="image" src="https://github.com/user-attachments/assets/4fb0c31b-2e49-4f04-ab91-71d7982bc65e" />

<img width="832" height="521" alt="image" src="https://github.com/user-attachments/assets/b2f51ad9-7787-4d4d-b172-00e06705f7c3" />

