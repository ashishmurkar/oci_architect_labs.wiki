</h1><h2>Objective of this Lab</h2><p>This lab explains <strong>why and how</strong> we safeguard Terraform provider configuration, use environment files, and implement variables while working with <strong>Oracle Cloud Infrastructure (OCI)</strong>. These practices are essential for <strong>security, reusability, and scalability</strong> in real-world cloud environments.</p><hr><h2>1️⃣ Safeguarding the Provider File (OCI Provider)</h2><h3>🔹 What is a Provider File?</h3><p>The provider file (<code inline="">provider.tf</code>) tells Terraform <strong>which cloud platform to talk to and how to authenticate</strong>.</p><p>Example (OCI Provider):</p><pre><code class="language-hcl">provider "oci" {
  tenancy_ocid     = var.tenancy_ocid
  user_ocid        = var.user_ocid
  fingerprint      = var.fingerprint
  private_key_path = var.private_key_path
  region           = var.region
}
</code></pre><hr><h3>🔹 Why Safeguard the Provider File?</h3><p>The provider file contains <strong>highly sensitive information</strong>, such as:</p><ul><li><p>Tenancy OCID</p></li><li><p>User OCID</p></li><li><p>API signing key path</p></li><li><p>Fingerprint</p></li></ul><p>If exposed:</p><ul><li><p>Anyone can access your OCI tenancy</p></li><li><p>Risk of resource deletion or billing misuse</p></li></ul><hr><h3>🔹 Best Practices to Safeguard Provider Configuration</h3><h4>✅ Use Variables Instead of Hardcoding</h4><p>Never hardcode OCIDs or key paths directly in the provider.</p><h4>✅ Do NOT Commit Sensitive Files</h4><p>Add the following to <code inline="">.gitignore</code>:</p><pre><code class="language-gitignore">*.pem
.env
terraform.tfvars
</code></pre><h4>✅ Separate Provider from Environment Data</h4><p>Keep provider logic generic and reusable across environments.</p><hr><h3>📌 Purpose (Interview / Wiki Ready)</h3><blockquote><p><em>Safeguarding the provider file ensures OCI credentials are not exposed in source control and enables secure, reusable Terraform deployments across environments.</em></p></blockquote><hr><h2>2️⃣ Environment File Setup (<code inline="">terraform.tfvars</code> / <code inline="">.env</code>)</h2><h3>🔹 What is an Environment File?</h3><p>An environment file stores <strong>environment-specific values</strong> such as OCIDs and regions.</p><p>Example: <code inline="">terraform.tfvars</code></p><pre><code class="language-hcl">tenancy_ocid     = "ocid1.tenancy.oc1..."
user_ocid        = "ocid1.user.oc1..."
fingerprint      = "aa:bb:cc:dd"
private_key_path = "~/.oci/oci_api_key.pem"
region           = "ap-mumbai-1"
</code></pre><hr><h3>🔹 Why Use Environment Files?</h3><ul><li><p>Keeps code <strong>clean and readable</strong></p></li><li><p>Same Terraform code works for <strong>Dev / QA / Prod</strong></p></li><li><p>Easy rotation of credentials</p></li></ul><hr><h3>🔹 Alternative: OS Environment Variables</h3><p>Terraform also supports environment variables:</p><pre><code class="language-bash">export TF_VAR_tenancy_ocid="ocid1.tenancy.oc1..."
export TF_VAR_region="ap-mumbai-1"
</code></pre><hr><h3>📌 Purpose</h3><blockquote><p><em>Environment files allow separation of configuration data from infrastructure code, improving security and operational flexibility.</em></p></blockquote><hr><h2>3️⃣ Concept of Variables in Terraform</h2><h3>🔹 What Are Variables?</h3><p>Variables allow Terraform code to be <strong>dynamic, reusable, and environment-independent</strong>.</p><hr><h3>🔹 Variable Declaration (<code inline="">variables.tf</code>)</h3><pre><code class="language-hcl">variable "tenancy_ocid" {
  description = "OCI tenancy OCID"
  type        = string
}

variable "region" {
  description = "OCI region"
  type        = string
  default     = "ap-mumbai-1"
}
</code></pre><hr><h3>🔹 Variable Usage</h3><pre><code class="language-hcl">region = var.region
</code></pre><hr><h3>🔹 How Terraform Loads Variables (Order)</h3><ol><li><p>Environment variables (<code inline="">TF_VAR_*</code>)</p></li><li><p><code inline="">terraform.tfvars</code></p></li><li><p><code inline="">*.auto.tfvars</code></p></li><li><p>CLI <code inline="">-var</code> option</p></li></ol><hr><h3>🔹 Benefits of Using Variables</h3><ul><li><p>Avoids duplication</p></li><li><p>Enables modular design</p></li><li><p>Supports automation pipelines (CI/CD)</p></li></ul><hr><h3>📌 Purpose</h3><blockquote><p><em>Terraform variables make infrastructure code reusable, scalable, and suitable for automation across multiple OCI environments.</em></p></blockquote><hr><h2>🧠 Real-World OCI Lab Structure</h2><pre><code class="language-text">terraform-oci-lab/
│── provider.tf
│── variables.tf
│── main.tf
│── .env   (ignored)
│── .gitignore
</code></pre><hr><h2>✅ Summary Table</h2>
Component | Purpose
-- | --
provider.tf | Connects Terraform to OCI securely
variables.tf | Makes code reusable & dynamic
.env | Stores environment-specific values
.gitignore | Prevents secret leakage

<hr><h2>🎯 Final Takeaway</h2><blockquote><p><em>In OCI Terraform labs, safeguarding provider files, using environment files, and implementing variables are mandatory best practices to ensure security, scalability, and professional-grade infrastructure automation


## Step-by-Step: Safeguarding OCI Provider Using `.env` File

### Step 1: Generate and Store OCI API Key

Generate an OCI API signing key and store the private key securely on your local system.

Example path:

```
~/.oci/oci_api_key.pem
```

---

### Step 2: Configure Provider File Without Hardcoding Secrets

Create `provider.tf` and reference variables only.

```hcl
provider "oci" {
  tenancy_ocid     = var.tenancy_ocid
  user_ocid        = var.user_ocid
  fingerprint      = var.fingerprint
  private_key_path = var.private_key_path
  region           = var.region
}
```

---

### Step 3: Declare Variables

Create `variables.tf` to define required input variables.

```hcl
variable "tenancy_ocid" { type = string }
variable "user_ocid" { type = string }
variable "fingerprint" { type = string }
variable "private_key_path" { type = string }
variable "region" { type = string }
```

---

### Step 4: Create Environment File (`.env`)

Store sensitive values using Terraform-supported environment variables.

```env
TF_VAR_tenancy_ocid=ocid1.tenancy.oc1...
TF_VAR_user_ocid=ocid1.user.oc1...
TF_VAR_fingerprint=aa:bb:cc:dd
TF_VAR_private_key_path=~/.oci/oci_api_key.pem
TF_VAR_region=ap-mumbai-1
```

---

### Step 5: Load Environment Variables

Load the `.env` file into the current shell session.

```bash
export $(grep -v '^#' .env | xargs)
```

---

### Step 6: Protect Sensitive Files from Git

Add the following entries to `.gitignore`.

```gitignore
.env
*.pem
```

---

###

## Screenshots

<img width="1803" height="947" alt="image" src="https://github.com/user-attachments/assets/d2d4d6d3-aecd-48dd-b2a2-e3f4f9d1205b" />

<img width="1797" height="415" alt="image" src="https://github.com/user-attachments/assets/2f3e906a-2e2e-4f51-a524-51e6367de354" />

<img width="1810" height="677" alt="image" src="https://github.com/user-attachments/assets/341f2f59-c8d4-43e0-a3e4-0150ccfbe5d3" />

<img width="1807" height="923" alt="image" src="https://github.com/user-attachments/assets/65c2d25b-3034-427f-8d4c-34d9e3b1e0ed" />

<img width="1506" height="567" alt="image" src="https://github.com/user-attachments/assets/0a0325d6-7e91-43d1-bdaf-496689db9100" />

<img width="1137" height="725" alt="image" src="https://github.com/user-attachments/assets/ba080ca7-4a0e-48df-93e7-a43ca2b283c4" />

