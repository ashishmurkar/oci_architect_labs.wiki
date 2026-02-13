# Step-by-Step: Creating GitHub Issue
 

Step 1 — Open GitHub

Go to:

👉 https://github.com/

Login to your account.

Step 2 — Open Your Repository

Navigate to the repo where you keep your OCI /.

Step 3 — Click "Issues" Tab

At the top of the repo, click:

Issues

Step 4 — Click "New Issue"

Click the green button:

New Issue

Step 5 — Add Issue Title (IMPORTANT)

**Unable to login flip-server via bastion server**

Step 6 — Add Description (Use This Template)

**Problem**

Unable to SSH into flip-server from bastion server.

**Environment**

Cloud Provider: OCI

Source Host: Bastion Server

Target Host: flip-server

Target Private IP: 10.0.2.6

Authentication: SSH Key

Observed Behavior

SSH connection attempt fails with:

Permission denied

**Troubleshooting Performed**

Verified network connectivity

Checked SSH key path

Confirmed username

Verified security lists / NSG rules

**Possible Causes**

Incorrect SSH key

Wrong username

Missing ingress rules

Key not injected into instance

**Next Actions**

Verify authorized_keys on flip-server

Recheck instance creation keypair

Validate subnet security rules

Step 7 — Optional 

On right sidebar:

✔ Assign yourself


If no labels exist → skip.

Step 8 — Click "Submit new issue"

Done 

## screenshots

<img width="1918" height="727" alt="image" src="https://github.com/user-attachments/assets/93466917-c4fd-4bf5-b86e-1bb1186d8c6f" />

<img width="1887" height="850" alt="image" src="https://github.com/user-attachments/assets/6e6460ce-eaf0-4e67-aed3-f720f6d66c02" />

<img width="1768" height="750" alt="image" src="https://github.com/user-attachments/assets/e5ca221c-a857-49fa-bdef-c950be5a6c96" />

<img width="1775" height="437" alt="image" src="https://github.com/user-attachments/assets/77a3c7b5-38a1-4de3-85ab-0ffba18c03ca" />

<img width="1862" height="437" alt="image" src="https://github.com/user-attachments/assets/f388901f-eef8-4997-9876-61e3b53be555" />

<img width="1472" height="580" alt="image" src="https://github.com/user-attachments/assets/dc217fbc-3184-460a-8f79-7cb69ec03c0b" />

