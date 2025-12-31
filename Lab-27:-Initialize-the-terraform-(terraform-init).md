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

