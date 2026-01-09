# 🔴 What “hard-coding” means in OCI

Hard-coding in OCI usually means:

Writing OCIDs directly in Terraform code

Example:

subnet_id = "ocid1.subnet.oc1.ap-mumbai-1.aaaaaaa..."


Instead of:

subnet_id = oci_core_subnet.app_subnet.id

## ❓ Why we MUST update / remove hard-coding in OCI

**1️⃣ OCIDs change when resources are recreated (BIG ISSUE)**

In OCI:

If a resource is destroyed and recreated

It gets a new OCID

If you hard-code:

route_table_id = "ocid1.routetable..."


Terraform will:

Point to a non-existing or wrong resource

Fail with 409 / IncorrectState / NotAuthorized

✅ Dynamic reference always points to the current OCID

2️⃣ Hard-coding breaks Terraform dependency graph

Terraform builds an internal graph like:

Subnet → Route Table → NAT Gateway


But when you hard-code:

route_table_id = "ocid1.routetable..."


Terraform does NOT know:

Which route table depends on which subnet

Which resource must be destroyed first

**👉 Result:**

Wrong destroy order

409 errors (exactly what you faced)

**3️⃣ OCI enforces STRICT live dependency rules**

OCI does real-time validation:

Route table attached? ❌ cannot delete

NAT referenced? ❌ cannot delete

Terraform can only manage this if:

Dependencies are explicit in code

Hard-coding hides dependencies from Terraform.

**4️⃣ Hard-coding causes “ghost dependencies”**

You see errors like:

NAT gateway still in use by route table


But Terraform shows destroy plan.

Why?

Terraform thinks dependency is gone

OCI sees hard-coded OCID still in use

This mismatch causes stuck destroys.

**5️⃣ Not portable across environments (dev / test / prod)**

OCI generates different OCIDs per environment.

Hard-coded code:

Works only once

Breaks in:

Another tenancy

Another region

Another environment

**6️⃣ Fails CI/CD and team usage**

Your teammate:

Does not have your OCIDs

Runs terraform apply

Gets failures

Dynamic references:

Work for everyone

Work in pipelines

**🔁 Correct OCI Pattern (MANDATORY)**
❌ Wrong
route_table_id = "ocid1.routetable.oc1..."

✅ Correct
route_table_id = oci_core_route_table.public_rt.id

## Screenshots

<img width="1816" height="997" alt="image" src="https://github.com/user-attachments/assets/71f8dbf1-4bf5-4877-9e87-ca3840cb97af" />

<img width="1792" height="997" alt="image" src="https://github.com/user-attachments/assets/bf472fa0-e58e-4a43-abe9-b9d1629bff92" />

<img width="1523" height="742" alt="image" src="https://github.com/user-attachments/assets/552c15ea-655b-45d7-bae9-b84da6bb6420" />
