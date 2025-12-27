# Steps to create custom image in OCI

> Stop the Instance (Best Practice)

> OCI Console → Compute → Instances

> Select instance → Stop

⚠️ Recommended to stop instance for disk consistency

**Create Custom Image**

> From the instance details page

> Click More Actions (⋮) → Create Custom Image

> Enter:

> Image name (example: custom-olinux-v1)

> Compartment

> Click Create Custom Image

**Monitor Image Creation**

> Go to Compute → Custom Images

> Wait for status → Available

**Launch New Instance Using Custom Image**

> Compute → Instances → Create Instance

> In Image and shape:

> Select Custom Images

> Choose your image

> Complete instance creation

## Screenshots

<img width="1631" height="767" alt="image" src="https://github.com/user-attachments/assets/607210b0-4aa2-48fe-a62f-6ff1365f1a28" />

<img width="1643" height="876" alt="image" src="https://github.com/user-attachments/assets/6b53f528-1db1-4795-8eee-27b6babad1ea" />

<img width="1924" height="827" alt="image" src="https://github.com/user-attachments/assets/156ade5f-99d0-466b-8f17-f6790ea109e7" />

<img width="1926" height="797" alt="image" src="https://github.com/user-attachments/assets/f8d2170b-aaa7-4f30-b13a-9a58b9cfcbc5" />

