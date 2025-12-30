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

