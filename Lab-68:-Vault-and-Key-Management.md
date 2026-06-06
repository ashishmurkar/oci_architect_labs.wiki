# Vault and Key Management

In Oracle Cloud Infrastructure (OCI), Vault and Key Management is the service used to securely store encryption keys, secrets, and certificates. It helps protect sensitive data such as passwords, API keys, database credentials, and encrypted storage.

## Uses of Vault

> Store encryption keys

> Store database passwords

> Store API tokens

> Store SSL/TLS certificates

> Manage key rotation

## Steps to create Vault

> Login to the OCI.

> Click on Navigation Menu -> Identity and Security -> Key Management -> Vault.

<img width="1946" height="682" alt="image" src="https://github.com/user-attachments/assets/e2fd37b0-faa4-46a7-bc1d-7376a55a8573" />

> Click on "Create Vault". 

> Select compartment  

> Give name. 

> Add tags and 

> Click on Create Vault.

<img width="1896" height="792" alt="image" src="https://github.com/user-attachments/assets/418dd94e-f8b5-4a3b-bfc0-50f01acb1eb9" />

<img width="1951" height="847" alt="image" src="https://github.com/user-attachments/assets/93549273-b1b7-4a67-865b-0bebc97ec936" />

<img width="1902" height="697" alt="image" src="https://github.com/user-attachments/assets/ed7dad41-4c66-472e-971b-667dc5b416e2" />

## Key Creation in vault

> Click on Master Encryption Keys. Click on Create Key. Give name and select protection type. click on create.

<img width="1912" height="720" alt="image" src="https://github.com/user-attachments/assets/e2f17f46-8f9b-4441-9622-9ddb681adf3f" />

<img width="1950" height="865" alt="image" src="https://github.com/user-attachments/assets/5603d543-8283-48c4-b142-25cfc608984e" />

<img width="1917" height="766" alt="image" src="https://github.com/user-attachments/assets/bfae7ead-0d45-4b3a-b72f-dfd50662559c" />

> Click on Versions. For every 6 months or 1 yr rotate keys.

<img width="1902" height="690" alt="image" src="https://github.com/user-attachments/assets/ec904ee8-d069-4041-aac2-139b2bbe5721" />

<img width="1912" height="847" alt="image" src="https://github.com/user-attachments/assets/0970d744-d775-48da-92ae-da3b66f40dd2" />

<img width="1852" height="766" alt="image" src="https://github.com/user-attachments/assets/99e4cf21-0b93-4a35-9490-f61ed4bfff09" />

## Create policy for Vaults:

<img width="1917" height="707" alt="image" src="https://github.com/user-attachments/assets/e804372d-affd-47cd-8de0-3a66ddbebb09" />

> Assign this key to Block Storage:

> Open Block storage.

> In Encryption Key click on Assign.

<img width="1537" height="851" alt="image" src="https://github.com/user-attachments/assets/36bd69b6-23b1-4e70-bfd2-2def45396290" />

<img width="1917" height="807" alt="image" src="https://github.com/user-attachments/assets/f45ab9ee-38e7-4a77-b166-3e7fa32a5b52" />
