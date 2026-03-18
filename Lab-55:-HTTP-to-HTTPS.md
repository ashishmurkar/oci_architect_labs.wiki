# Objective

To securely redirect all incoming HTTP (port 80) traffic to HTTPS (port 443) using a Load Balancer.

## steps to secure http to https

### step 1: Install java

****login into app server and install java in it by using below command****

```
yum install java
```

<img width="832" height="532" alt="image" src="https://github.com/user-attachments/assets/44c37988-ec6d-40e6-ba71-f278c64188e4" />

****type y****

<img width="857" height="533" alt="image" src="https://github.com/user-attachments/assets/60b4fcf0-e136-44a5-8b3b-2a880aa9e00c" />


### step 2: private key generation

**Create a directory keytool.**

**Inside this keytool directory, we have to run this command**
```
keytool -genkey -alias test -keyalg RSA -keysize 2048 -keystore keystore.jks

```
**give the password and website name**

<img width="878" height="542" alt="image" src="https://github.com/user-attachments/assets/799ac657-e13f-4b4f-a02c-66841790116b" />

**enter the details of the organisation and type yes to confirm the details**

<img width="827" height="536" alt="image" src="https://github.com/user-attachments/assets/cfcd02bd-78c4-4d73-b691-7a1b084015ec" />

we can see one file is created named keystore.jks

<img width="850" height="526" alt="image" src="https://github.com/user-attachments/assets/c8d2edd2-c4b5-4ff5-bef2-bb192996ab95" />

**Now we have to check the generated key so we have to run this command,**
```
keytool -list -keystore keystore.jks
```
<img width="859" height="542" alt="image" src="https://github.com/user-attachments/assets/0e53120a-66ad-4877-8bef-e1a56530869b" />

**To see more details of the file, execute below command**
```
keytool -list -keystore keystore.jks -v
```
<img width="857" height="522" alt="image" src="https://github.com/user-attachments/assets/27563ae4-f753-4008-b131-fd8cecbb28e1" />

### step 3: Generate a CSR file

With the private key now generated, we'll use it to create a CSR (Certificate Signing Request) file. This final file must be provided to the certificate authority to obtain the certificate. Execute the following command to generate the CSR file
```
keytool -certreq -keyalg RSA -alias test -file certreq.csr -keystore keystore.jks
```
As we can see, one file is created named certreq.csr, to check use command ls -lrth
<img width="847" height="515" alt="image" src="https://github.com/user-attachments/assets/11848809-bd75-4a0f-9d87-32ba272bffc6" />

**Read the file by using cat command**

```
cat certreq.csr
```
<img width="846" height="527" alt="image" src="https://github.com/user-attachments/assets/03244c70-6c68-44ac-932a-9615cc3c187c" />

### Certificate generation

Next, navigate to the certificate provider's zerossl website and log into your account.

Note: For testing purposes, we are using a free certificate provider. In a real-world scenario, we will utilize other certificate providers (digicert,Let's Encrypt (free), GoDaddy, GeoTrust,).

<img width="1908" height="817" alt="image" src="https://github.com/user-attachments/assets/52643b0d-bb85-42d4-8cde-cacde3b5eafe" />

**create your account**
<img width="1917" height="877" alt="image" src="https://github.com/user-attachments/assets/5204b0e1-9e48-4c4c-aa74-7fedecebfecc" />

**continue with free**

**click on new certificate**

<img width="1770" height="873" alt="image" src="https://github.com/user-attachments/assets/06fd6708-f003-4568-ad5d-db0b1a12a910" />

**enter domain name**

<img width="1186" height="852" alt="image" src="https://github.com/user-attachments/assets/1f05a095-b0ca-4885-a09b-499a73146d07" />

**select validity 90 days**

<img width="1222" height="778" alt="image" src="https://github.com/user-attachments/assets/ca7a490d-81b1-4957-888f-898ffb5fe506" />

**dont select any add on**

<img width="1196" height="822" alt="image" src="https://github.com/user-attachments/assets/f9d7c11a-2f92-4456-86a8-39a836db6113" />

**select paste existing CSR**

<img width="1282" height="662" alt="image" src="https://github.com/user-attachments/assets/eb939b03-8ea4-4d71-8704-26c0cdb17c48" />

<img width="1244" height="785" alt="image" src="https://github.com/user-attachments/assets/b74e9388-1940-4ed4-a00f-a8fac21df94d" />

<img width="1282" height="745" alt="image" src="https://github.com/user-attachments/assets/acca6be7-f404-437e-bb6a-db8e156fa6ad" />

<img width="1360" height="847" alt="image" src="https://github.com/user-attachments/assets/1114da94-91c9-46bb-820f-4c724126fefb" />

**Select DNS (CNAME) option**

use name: _A74AC6EEBCF0FDDC634484AEFD33B46A.ticket.ashishmurkar.online 
and point to name: 06D48AA254F2844BBB0CDF279E702E6D.7FA33A03A5299ECB39CF0B0453D411CB.cf83674e462bc59.comodoca.com

### verify domain name

Go to Go Daddy.com and visit your profile.

Click on Domain.Click in DNS

click on add new record

<img width="1872" height="870" alt="image" src="https://github.com/user-attachments/assets/285ebe63-9d4e-4cfc-84ef-61b96a105753" />

Click on CNAME. enter the Name(Name) and Value(point To) obtained in ZeroSSL. Select TTL custom and 3600.

<img width="1552" height="542" alt="image" src="https://github.com/user-attachments/assets/362c4159-4b45-48a1-8a3a-52797efb5ce5" />

<img width="1745" height="660" alt="image" src="https://github.com/user-attachments/assets/9d585481-7c09-4d2f-9659-260da7ead43d" />

Again go to ZeroSSL.

<img width="1347" height="760" alt="image" src="https://github.com/user-attachments/assets/ade423ba-19f9-47e3-bb71-294c507a06d6" />

Click on Next step.

<img width="1652" height="802" alt="image" src="https://github.com/user-attachments/assets/dd24c9ed-0945-4ed5-89a8-c44686cdd5bc" />

Click on Verify Domain.
<img width="1355" height="818" alt="image" src="https://github.com/user-attachments/assets/1a235b9c-c973-49b9-b9d2-28e26ba552f3" />

Click on Download certificate and download it in default format.

<img width="1830" height="608" alt="image" src="https://github.com/user-attachments/assets/63ec0bac-92ef-415f-ac72-20d4699c7f5f" />

Open Putty.
Execute below command
```
keytool -importkeystore -srckeystore keystore.jks -destkeystore keystore.p12 -srcstoretype jks -deststoretype pkcs12

```

<img width="835" height="530" alt="image" src="https://github.com/user-attachments/assets/2fd785b0-7b8f-4cc0-b267-afe47823b303" />

A new file is created keystore.p12

<img width="822" height="527" alt="image" src="https://github.com/user-attachments/assets/efe2d779-9d3a-41ed-a311-53fb70cc2c58" />

Execute below command.
```
openssl pkcs12 -nodes -in keystore.p12 -out keystore.pem
```
<img width="837" height="537" alt="image" src="https://github.com/user-attachments/assets/aa1fc455-ea10-467a-afa6-14be33a9b63a" />

<img width="772" height="852" alt="image" src="https://github.com/user-attachments/assets/4865384c-1ee3-4a52-a0c8-a6c4d9f6666f" />

View the contents in keystore.pem. It gives public and private key.
cat keystore.pem

### Add certificate in load balancer

open load balancer and click on certificate and ciphers

<img width="1682" height="873" alt="image" src="https://github.com/user-attachments/assets/12040cdd-8acf-4cdb-8f1c-1e5de9453dc4" /

Click on Add Certificate in Load Balancer Manager Certificates

Give name and upload SSL certificate file.

<img width="1881" height="728" alt="image" src="https://github.com/user-attachments/assets/b869deda-83b7-4e54-95cf-17b337b6a352" />

Now enable Specify CA Certificate and Specify Private key. Upload CA bundle file and paste the private key from Putty.

<img width="1916" height="837" alt="image" src="https://github.com/user-attachments/assets/b722e38b-7f66-4782-8905-da29d6ef3f2f" />

<img width="1538" height="827" alt="image" src="https://github.com/user-attachments/assets/775f4360-a8b8-4f16-bcbc-21e72218eefc" />

<img width="1722" height="342" alt="image" src="https://github.com/user-attachments/assets/69fe2b56-5209-412d-96f6-9c7cc414d824" />

### Change the Listner and load balancer ports to 443.

Click on Listener. Click on Edit.

<img width="1507" height="816" alt="image" src="https://github.com/user-attachments/assets/8b30db3b-e2f2-450d-a538-b9c14fccb454" />

<img width="1718" height="631" alt="image" src="https://github.com/user-attachments/assets/5f1bd366-df8b-4b84-8518-097e73b7ac1b" />

<img width="1718" height="631" alt="image" src="https://github.com/user-attachments/assets/1d7b8a46-8585-4065-8115-85f0c1c572ee" />

<img width="1707" height="770" alt="image" src="https://github.com/user-attachments/assets/4325b731-fdfb-4d2a-a198-76625a2a4323" />

<img width="1752" height="586" alt="image" src="https://github.com/user-attachments/assets/8cba4042-10ef-49cb-b7ca-10860d40fece" />

Now open the Application

<img width="1918" height="842" alt="image" src="https://github.com/user-attachments/assets/04bb2144-3b8a-44ff-b78f-a4db5c07f1ce" />

<img width="1918" height="910" alt="image" src="https://github.com/user-attachments/assets/8b0ff6a4-ebae-4405-b2ac-a3c49efeccae" />

<img width="1917" height="872" alt="image" src="https://github.com/user-attachments/assets/08fa4fec-0836-4e20-984a-253854b5d1e3" />

