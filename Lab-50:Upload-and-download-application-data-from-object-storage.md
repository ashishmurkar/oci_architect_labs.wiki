# Objective

Upload and download application data from Object Storage through an Application Server (Compute Instance).

This means:

Application Server (VM) ↔ Object Storage
Not your local laptop directly.

## steps 

## **step 1: login to your Application VM**

<img width="845" height="533" alt="image" src="https://github.com/user-attachments/assets/e99ee92d-8cd0-4300-9e4f-3b459809c9f9" />
 
**step 2:create directory "scripts and convert it into zip file"**

<img width="839" height="536" alt="image" src="https://github.com/user-attachments/assets/ab6bd8d0-28e1-4f6d-93e8-0d0565d06d77" />

```
tar -cvf scripts04032026.tar scripts
```

<img width="830" height="520" alt="image" src="https://github.com/user-attachments/assets/7fc8afb7-9d9c-400f-ba96-c5543620b563" />

## **step 3: attach NAT gateway to flip pvt subnet for downloading the softwares from the internet**

<img width="1929" height="822" alt="image" src="https://github.com/user-attachments/assets/92f26de1-efd9-4e15-804d-3f83423ce270" />

**attach the nat gateway to route table**

<img width="1911" height="807" alt="image" src="https://github.com/user-attachments/assets/36b8ee8e-6b18-4200-8af8-35c1dee62fc0" />

<img width="1917" height="832" alt="image" src="https://github.com/user-attachments/assets/feaad2c6-930d-4ad2-b40c-3204a58f6a42" />

**step 4: run the below command to send the file **
```
oci os object put -bn flip-bucket --file scripts04032026.tar
```

<img width="810" height="517" alt="image" src="https://github.com/user-attachments/assets/bcc47000-0298-4cdf-961c-72c4d65232e6" />
However, we can observe an error indicating that the OCI command is not found. we need to add OCI CLI packge to execute the command"

**step 5: download OCI CLI Package**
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

**Again Run below command to send file in bucket**

```
oci os object put -bn flip-bucket --file scripts04032026.tar
```
<img width="1008" height="521" alt="image" src="https://github.com/user-attachments/assets/bf71fc3e-8320-4090-b587-647616a03f79" />

Say no to creating through browser.

We will create through CLI.

Always enter default location to save config file

Enter user's OCID

<img width="1905" height="832" alt="image" src="https://github.com/user-attachments/assets/93e61310-6643-44c5-9384-e0ae068ff3a6" />

<img width="831" height="523" alt="image" src="https://github.com/user-attachments/assets/8a3726c1-b4e1-4557-b6d3-0053a163fab9" />

**enter tenancy OCID**
<img width="1902" height="728" alt="image" src="https://github.com/user-attachments/assets/2f7a89d5-443f-4d36-848a-7fff8e22eb91" />

<img width="1917" height="857" alt="image" src="https://github.com/user-attachments/assets/f00a9eb1-6740-4f92-a31f-2e684b9e7ba7" />
**Enter region**
<img width="1681" height="1020" alt="image" src="https://github.com/user-attachments/assets/573f4f2e-ed73-41f9-9c05-5e8b05e3fee8" />

**enter yes to create key pair and enter default in below screen, keep the password N/A**

<img width="1572" height="1042" alt="image" src="https://github.com/user-attachments/assets/6f39ab6f-aa7f-4075-8364-1d1004af5f85" />

**Open .oci folder**

**view config file using cat command**

**Ensure that all the details are accurate and match what you initially entered while creating the configuration file.**

<img width="1382" height="406" alt="image" src="https://github.com/user-attachments/assets/e5b64fb5-ca75-4a0e-8a59-86b1aef0541c" />

**Step 6: Setting Up API Key for OCI User**

**Use the cat command to view the API public key and copy it into Notepad for later use.**

<img width="1903" height="1016" alt="image" src="https://github.com/user-attachments/assets/0337ccd4-d6b0-4096-8f8e-ea4ab255d1ee" />

**Navigate to the user section within the default domain under Identity & Security**

<img width="1916" height="825" alt="image" src="https://github.com/user-attachments/assets/8af7b95e-0ba2-4e42-9e82-1f0abf5bbf8e" />

<img width="1917" height="798" alt="image" src="https://github.com/user-attachments/assets/e04f5f99-6efc-4dc9-a6a2-fa8c62d49b5a" />

<img width="1539" height="775" alt="image" src="https://github.com/user-attachments/assets/fac04e3f-54ee-4a36-97e9-ee2337931f31" />

**validate the fingerprint with the conifig file fingerprint**
<img width="1918" height="856" alt="image" src="https://github.com/user-attachments/assets/ff86e90c-5d0d-437b-b8b5-e8089d0ac4e2" />

"The bucket is now successfully linked to the instance, allowing us to transfer the backup from the instance to the bucket.

Run below command to transfer file to bucket
```
oci os object put -bn flip-bucket --file scripts04032026.tar
```
<img width="1241" height="1012" alt="image" src="https://github.com/user-attachments/assets/4efb649a-08d8-4798-aa1b-cec74febff1d" />

<img width="1910" height="831" alt="image" src="https://github.com/user-attachments/assets/183a6698-253f-435c-9d4b-d17b7ab6fcac" />

**use the below command to get the file back to the linux server**
```
oci os object get -bn flip-bucket --name scripts04032026.tar --file scripts04032026.tar

```
<img width="1181" height="282" alt="image" src="https://github.com/user-attachments/assets/fd081b56-e353-4097-92d2-eb360e58e742" />
