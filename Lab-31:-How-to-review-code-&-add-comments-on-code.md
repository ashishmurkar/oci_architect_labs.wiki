# How to Comment on Code on github

**Useful for learning or quick feedback.**

> Steps

> Open the repository

> Navigate to the file

> Click the line number

> Click “…” → Reference in new issue or add a comment (if enabled)

⚠️ This does not block merging like PR reviews.

## What to Look for During Code Review (IMPORTANT)
For Terraform / Cloud Code

Check for:

❌ Hard-coded IDs / OCIDs

❌ Secrets committed to repo

❌ Missing variables (variables.tf)

❌ No .gitignore

❌ Provider version not pinned

❌ No modules / poor structure

**Example review comment:**

Please move tenancy_ocid and user_ocid to variables and avoid committing credentials.

**How to Write Good Review Comments (FORMAT)**

**Professional structure:**

Issue:
Hard-coded route table OCID

Suggestion:
Reference the Terraform resource dynamically

Reason:
Improves portability and avoids destroy-order conflicts in OCI

## Screenshots

**open the code file you want to review**
<img width="1865" height="876" alt="image" src="https://github.com/user-attachments/assets/a3ade0c2-ee8a-4c85-a5f4-ce55eb507712" />

**click on the history button on the right side**
<img width="1912" height="722" alt="image" src="https://github.com/user-attachments/assets/0751cd34-08df-4676-ad6c-bf33d43d7e44" />

**click on the commit you wish to review**
<img width="1911" height="690" alt="image" src="https://github.com/user-attachments/assets/62efc8be-af7b-40f8-8d68-bee3dd9d33da" />

**reply or comment on any of the code you want to comment**
<img width="1901" height="902" alt="image" src="https://github.com/user-attachments/assets/7d2887c6-0052-4039-b329-102776e0ed0c" />

**added the reply to the comment**
<img width="1087" height="547" alt="image" src="https://github.com/user-attachments/assets/fe41259b-2d4a-4099-bb45-ce3a4dca7e0e" />

**check the mail alerts for any update on comments **
<img width="1432" height="592" alt="image" src="https://github.com/user-attachments/assets/09df5da4-2c34-424a-87a2-fc56ab85f5c6" />
