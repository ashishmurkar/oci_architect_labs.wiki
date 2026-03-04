# Steps to download softwares to private instance via NAT Gateway

## step 1: attach NAT gateway to flip pvt subnet for downloading the softwares from the internet

<img width="1929" height="822" alt="image" src="https://github.com/user-attachments/assets/92f26de1-efd9-4e15-804d-3f83423ce270" />

**attach the nat gateway to route table**

<img width="1911" height="807" alt="image" src="https://github.com/user-attachments/assets/36b8ee8e-6b18-4200-8af8-35c1dee62fc0" />

<img width="1917" height="832" alt="image" src="https://github.com/user-attachments/assets/feaad2c6-930d-4ad2-b40c-3204a58f6a42" />

## step 2: run the below command to send the file 
```
oci os object put -bn flip-bucket --file scripts04032026.tar
```

<img width="810" height="517" alt="image" src="https://github.com/user-attachments/assets/bcc47000-0298-4cdf-961c-72c4d65232e6" />
However, we can observe an error indicating that the OCI command is not found. we need to add OCI CLI packge to execute the command"

## step 3: download OCI CLI Package
Run below command to download OCI cli package

a)install Python 3 if not already installed:
```
dnf install python3
```
write y to begin the installation

<img width="820" height="528" alt="image" src="https://github.com/user-attachments/assets/e0c95540-920d-4617-94da-7fca53193054" />

<img width="907" height="998" alt="image" src="https://github.com/user-attachments/assets/8aab4b7a-951c-4016-ab4c-4ec7575a8f34" />

b)Install pip (Python package installer):
```
dnf install python3-pip
```
write y to begin the installation

<img width="1100" height="742" alt="image" src="https://github.com/user-attachments/assets/1194ff62-3cd1-4c2c-947c-ef84eb9ce526" />

c)Install OCI CLI using pip:
```
python3 -m pip install oci-cli --upgrade

```
<img width="1073" height="926" alt="image" src="https://github.com/user-attachments/assets/f7fcad05-bf9b-476a-90a9-5032587212e7" />

<img width="1875" height="392" alt="image" src="https://github.com/user-attachments/assets/51878a28-5718-4b6a-89ea-c1e24ef0ed81" />

d)Verify the installation:
```
oci --version
```
<img width="873" height="86" alt="image" src="https://github.com/user-attachments/assets/fb3401c1-b643-400c-b32b-f0fdc1624dd7" />