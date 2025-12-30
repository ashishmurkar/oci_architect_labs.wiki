# Purpose

Terraform separates “what tools are needed” from “how to connect to the cloud”.******
That is why these two files exist.

**terraform.tf** tells Terraform:

“Before doing anything, this is the Terraform version and the cloud providers I will use.”

**🔹 Key Responsibilities**

> Defines Terraform version compatibility

> Declares required providers

> Ensures consistent behavior across machines and teams

**provider.tf** tells Terraform:

“This is how and where to connect to the cloud.”

**🔹 Key Responsibilities**

> Authenticates Terraform to OCI

> Specifies tenancy, user, region

> Allows Terraform to call OCI APIs securely

# Step-by-Step: Create terraform.tf and provider.tf for OCI

**Step 1: Create terraform.tf File**

> Minimum Terraform version

> Required providers (OCI)

> Prevents compatibility issues

**Action in VS Code**

Right-click → New File

Name it: terraform.tf

Add the following content:

terraform {
  required_version = ">= 1.5.0"

  required_providers {
    oci = {
      source  = "oracle/oci"
      version = ">= 5.0.0"
    }
  }
}

**Step 2: Create provider.tf File**

Defines how Terraform authenticates and connects to OCI.

> Action in VS Code

> Right-click → New File

> Name it: provider.tf

> Add the following content:

provider "oci" {
  tenancy_ocid     = var.tenancy_ocid
  user_ocid        = var.user_ocid
  fingerprint      = var.fingerprint
  private_key_path = var.private_key_path
  region           = var.region
}

<html>
<body>
<!--StartFragment--><h2 data-start="1793" data-end="1840">Step 3: Understand Provider Configuration</h2>
<p data-start="1841" data-end="1915"><strong data-start="1841" data-end="1853">Purpose:</strong><br data-start="1853" data-end="1856">
These parameters allow Terraform to securely call OCI APIs.</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Parameter | Purpose

tenancy_ocid | Identifies your OCI tenancy

user_ocid | Identifies the OCI user

fingerprint | Identifies API signing key

private_key_path | Signs API requests securely

region | Specifies target OCI region

</div></div>
<p data-start="2197" data-end="2290">✔ Uses <strong data-start="2204" data-end="2230">API key authentication</strong> (recommended by OCI)<br data-start="2251" data-end="2254">
✔ Avoids hardcoding sensitive values</p><!--EndFragment-->
</body>
</html>

## Screenshots

<img width="1512" height="952" alt="image" src="https://github.com/user-attachments/assets/e3a4084f-ed2a-42c6-9b66-9394cb65e1e5" />

<img width="1468" height="975" alt="image" src="https://github.com/user-attachments/assets/e8468c65-f2bb-4522-ab26-17e49d4d9da6" />

<img width="1917" height="800" alt="image" src="https://github.com/user-attachments/assets/0bdf11b3-d7da-4ba3-90ee-6919237e0a37" />

<img width="1507" height="983" alt="image" src="https://github.com/user-attachments/assets/76e57939-7e8a-4e1d-9085-ed864c961ac3" />

<img width="1885" height="828" alt="image" src="https://github.com/user-attachments/assets/8ed24334-425f-442e-916f-59fec51e2012" />

<img width="1496" height="581" alt="image" src="https://github.com/user-attachments/assets/5584e9ca-dd1f-41b5-b328-4db2ff2757a2" />

<img width="614" height="407" alt="image" src="https://github.com/user-attachments/assets/55aab9db-1adb-445c-9a97-09c8e91983ec" />

<img width="1333" height="818" alt="image" src="https://github.com/user-attachments/assets/d9bdd91a-9c98-4ccb-a720-b020e8aba071" />

<img width="1048" height="493" alt="image" src="https://github.com/user-attachments/assets/5c53c4dc-4d8a-46eb-82a4-5f425678dd20" />

## API Authentication method

<img width="1913" height="882" alt="image" src="https://github.com/user-attachments/assets/ec7d7e30-fffb-4aa3-a38e-6f169e4fabfc" />

<img width="1520" height="791" alt="image" src="https://github.com/user-attachments/assets/655be3f1-4f32-4397-a838-f34412491f7a" />

<img width="1517" height="777" alt="image" src="https://github.com/user-attachments/assets/ba0f6bf2-c987-4817-90b3-b5c53bdd85da" />

<img width="938" height="581" alt="image" src="https://github.com/user-attachments/assets/89ba661a-25df-400e-9ecf-635853c77d92" />

<img width="1508" height="797" alt="image" src="https://github.com/user-attachments/assets/ce9e3586-dc47-41ca-b913-40cc95b490a8" />

<img width="1515" height="797" alt="image" src="https://github.com/user-attachments/assets/fe59a372-ab1f-49e7-97aa-e9ff3105ef86" />

<img width="1508" height="978" alt="image" src="https://github.com/user-attachments/assets/6c867180-a868-475e-ae53-deb5941c7b2d" />

<img width="951" height="250" alt="image" src="https://github.com/user-attachments/assets/e027467b-ef71-47f0-a0c1-21fd5c97272a" />

<img width="1912" height="492" alt="image" src="https://github.com/user-attachments/assets/335e9af8-fece-4779-b642-2869427ae462" />

<img width="1500" height="977" alt="image" src="https://github.com/user-attachments/assets/0aed24ec-43ac-4e49-b527-e3602c779271" />

<img width="1492" height="965" alt="image" src="https://github.com/user-attachments/assets/e759e1bf-4841-47cb-9fd7-c78e23a2430d" />

<img width="1505" height="970" alt="image" src="https://github.com/user-attachments/assets/9a962de9-8180-4c73-9e6b-7658e90aeda8" />

<img width="1477" height="633" alt="image" src="https://github.com/user-attachments/assets/a845c827-fe1c-41c2-89f8-77ab0871923e" />

<img width="1906" height="665" alt="image" src="https://github.com/user-attachments/assets/7a687fb1-bef3-4ae4-8bd3-6b8abe336c43" />

