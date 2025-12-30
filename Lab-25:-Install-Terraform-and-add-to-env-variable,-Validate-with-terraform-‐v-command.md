# Purpose of Terraoform software

Terraform is an Infrastructure as Code (IaC) tool used to provision, manage, and version cloud infrastructure using declarative configuration files.
It enables automated, consistent, and repeatable deployment of resources across multiple cloud platforms such as OCI, Azure, and GCP.

# Terraform Installation & Validation in Windows (Recommended for VS Code users)

**Step 1: Download Terraform**

Go to HashiCorp Terraform official website

Download Terraform for Windows (amd64)

You will get a ZIP file (e.g., terraform_1.x.x_windows_amd64.zip)

**Purpose:**
Get the Terraform binary (terraform.exe)

**Step 2: Extract Terraform Binary**

Extract the ZIP file

You will see:

terraform.exe

**Step 3: Create a Terraform Directory**

Create a folder:

path:\terraform software


Move terraform.exe into:

path:\terraform


**Purpose:**
Keep Terraform in a permanent, clean location

Step 4: Add Terraform to Environment Variable (PATH)
📍 Method (GUI – Recommended)

Press Win + R → type sysdm.cpl

Go to Advanced tab

Click Environment Variables

Under System variables → select Path

Click Edit

Click New

Add:

path:\terraform


Click OK → OK → OK

**Purpose:**
Allows Terraform to run from any directory in terminal or VS Code

**Step 5: Restart VS Code / Terminal**

**⚠️ Important**
Environment variable changes require restart.

**Step 6: Validate Terraform Installation**

Open VS Code Terminal or Command Prompt and run:

terraform -v

✅ Expected Output (example):

Terraform v1.6.x

on windows_amd64


**Purpose:**
Confirms Terraform is:

Installed correctly

Added to PATH

Ready for use

## screenshots

<img width="1427" height="801" alt="image" src="https://github.com/user-attachments/assets/c6403e5b-1362-4535-b988-eb69d4ec6818" />

<img width="1918" height="825" alt="image" src="https://github.com/user-attachments/assets/d05a9b45-7a41-40e1-b96f-79a855770652" />

<img width="1897" height="255" alt="image" src="https://github.com/user-attachments/assets/95d35e41-8f04-4c4e-ab5b-d1ce3df4a74d" />

