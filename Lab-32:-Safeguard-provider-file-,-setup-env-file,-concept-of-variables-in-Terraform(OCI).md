# Purpose of Safeguarding OCI Provider File

The main purpose of safeguarding the OCI provider file is to protect sensitive credentials, avoid security risks, and make Terraform code safe, reusable, and production-ready.

**1. Protect Sensitive Information**

> The OCI provider file contains critical details such as:

> Tenancy OCID

> User OCID

> API key fingerprint

> Private key path or private key content

If these are hard-coded in the provider file, anyone with access to the code can misuse the OCI account. Safeguarding prevents credential leakage.

**2. Prevent Accidental Exposure (GitHub / Sharing)**

Terraform code is usually stored in:

GitHub repositories

Shared folders

Safeguarding ensures:

Credentials are never committed to Git

Provider files can be safely shared without security risk

## Purpose of .env File

The main purpose of an .env file is to securely store environment-specific and sensitive values outside the Terraform code.

**1. Protect Sensitive Information**

The .env file is used to store values like:

> Cloud credentials

> API keys

> Project IDs

> Region names

This prevents hard-coding secrets inside Terraform files, reducing security risk.

## Why Variables Are Important in OCI

**1. Avoid Hard-Coding OCI Details**

OCI resources require many values such as:

Tenancy OCID

Compartment OCID

Region

VCN CIDR

Using variables avoids hard-coding these values in .tf files.

**2. Improve Reusability**

The same Terraform code can be reused for:

Different compartments

Different regions

Different environments (dev / test / prod)

Only variable values change, not the code.

**3. Improve Security**

Sensitive data such as:

OCIDs

Fingerprints

Private key paths

can be passed via variables or environment variables instead of being exposed in code.

**4. Easy Maintenance**

If a value changes (for example, compartment OCID):

Update the variable value

No need to edit multiple resource files

## Screenshots

<img width="1803" height="947" alt="image" src="https://github.com/user-attachments/assets/d2d4d6d3-aecd-48dd-b2a2-e3f4f9d1205b" />

<img width="1797" height="415" alt="image" src="https://github.com/user-attachments/assets/2f3e906a-2e2e-4f51-a524-51e6367de354" />

<img width="1810" height="677" alt="image" src="https://github.com/user-attachments/assets/341f2f59-c8d4-43e0-a3e4-0150ccfbe5d3" />

<img width="1807" height="923" alt="image" src="https://github.com/user-attachments/assets/65c2d25b-3034-427f-8d4c-34d9e3b1e0ed" />

<img width="1506" height="567" alt="image" src="https://github.com/user-attachments/assets/0a0325d6-7e91-43d1-bdaf-496689db9100" />

<img width="1137" height="725" alt="image" src="https://github.com/user-attachments/assets/ba080ca7-4a0e-48df-93e7-a43ca2b283c4" />

