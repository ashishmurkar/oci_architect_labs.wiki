# Purpose of terraform init

**terraform init** is the first and mandatory command in any Terraform project.
Its purpose is to prepare the working directory so Terraform can manage infrastructure.

**🔹 What terraform init Does**

> Downloads Required Providers

> Fetches cloud providers (e.g., oracle/oci) defined in provider.tf

> Initializes the Backend

> Sets up where Terraform state (terraform.tfstate) will be stored

> Default: local machine

> Production: remote backend (OCI Object Storage, S3, etc.)

> Prepares the Working Directory

> Creates the .terraform/ directory

> Stores provider plugins and dependency metadata

> Validates Module Sources

> Downloads Terraform modules if used (local or remote)

**🔹 Why terraform init Is Important**

> Without it, Terraform cannot:

> Talk to OCI

> Create or modify resources

> Run terraform plan or terraform apply

> Ensures consistent provider versions

> Prevents configuration drift across environments

## Compartment creation using terraform script in VS code (screenshots)

<img width="1492" height="977" alt="image" src="https://github.com/user-attachments/assets/6d84175b-cb83-4c25-a36b-e1a7649a577d" />

<img width="1490" height="968" alt="image" src="https://github.com/user-attachments/assets/c8033abd-714e-4336-bee4-51437c8e5de8" />

## Initializing the terraform init (screenshots)

<img width="1500" height="977" alt="image" src="https://github.com/user-attachments/assets/a45b90ae-430c-44ce-9bd7-58b9554f45a1" />

<img width="1506" height="968" alt="image" src="https://github.com/user-attachments/assets/1e9a203e-24f5-46bb-9067-288642f3c41f" />

## Creation of compartment using terraform (screenshots)

always validate from bottom 

<img width="1495" height="967" alt="image" src="https://github.com/user-attachments/assets/41e66bc5-944e-4eee-b57a-2749467075c3" />

validate and enter value yes
<img width="1510" height="980" alt="image" src="https://github.com/user-attachments/assets/c4576654-68f3-45e8-923b-434885bf3fcc" />

<img width="1477" height="980" alt="image" src="https://github.com/user-attachments/assets/2aed069a-c95d-403e-9669-dd0c0db68dbe" />

<img width="1912" height="758" alt="image" src="https://github.com/user-attachments/assets/7510edb4-a50f-4ab9-84fb-08edeee6c2d0" />

## Addition of files to git ignore and then commit (screenshots)

<img width="1491" height="978" alt="image" src="https://github.com/user-attachments/assets/683dfc23-77ae-4df0-8a79-b7e9eee75d67" />

<img width="1493" height="965" alt="image" src="https://github.com/user-attachments/assets/4e5986b3-79a9-426a-a558-e85a905c561a" />

<img width="1491" height="962" alt="image" src="https://github.com/user-attachments/assets/40a0d59c-f453-4c6d-b1fd-738c3a6d70cd" />

<img width="1238" height="637" alt="image" src="https://github.com/user-attachments/assets/fd3453a7-5080-4b9c-8e51-f0980faad334" />
