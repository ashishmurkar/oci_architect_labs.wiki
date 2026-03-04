# Objective

Create a simple web app on Bastion to:

Test connectivity

Practice application deployment basics

## Step 1: Install Web Server (Example: Apache)

**SSH into Bastion**

<img width="838" height="531" alt="image" src="https://github.com/user-attachments/assets/530c6c3b-c4b7-42cf-b5df-ba798c8adf8d" />

**check wheather Apache installed or not**
```
systemctl status httpd
```
<img width="837" height="528" alt="image" src="https://github.com/user-attachments/assets/ecaafa7e-b3e1-4018-92be-0a4288a3a77b" />

**add the httpd using the below command**
```
yum install httpd
```
<img width="1051" height="578" alt="image" src="https://github.com/user-attachments/assets/946e1084-d6c6-4f6a-83e5-0e712356b079" />

<img width="1918" height="978" alt="image" src="https://github.com/user-attachments/assets/16833ecf-ead9-4018-bd5c-9abf01a6580b" />

<img width="1918" height="1012" alt="image" src="https://github.com/user-attachments/assets/22d98162-4089-49f0-9d23-863183de5c65" />
**httpd installed but in inactive state, need to start using below command**
```
systemctl start httpd
```
<img width="1277" height="517" alt="image" src="https://github.com/user-attachments/assets/4f22b842-67fc-452b-bd6c-8ae7736705fb" />

**use below command to to make httpd install permanantly**
```
systemctl enable httpd
```
<img width="1472" height="235" alt="image" src="https://github.com/user-attachments/assets/a34a40ef-2544-4f0d-927f-f11053b16085" />


## Step 2: Create Simple Application Page

**go to html using the below command**
```
cd /var/www/html/
```
<img width="607" height="138" alt="image" src="https://github.com/user-attachments/assets/7de0a4f3-c85a-47bc-b3b1-a3bdf73017f7" />

**create index file**
```
touch index.html
```
<img width="537" height="152" alt="image" src="https://github.com/user-attachments/assets/eb78431c-9639-4e4f-bc1b-b1ea617bc10d" />

**copy the web content and paste inside the index file**
```
vi index.html
```
<img width="1897" height="987" alt="image" src="https://github.com/user-attachments/assets/59688250-fe77-4023-804c-861d5b351188" />

## Test in browser

**copy public IP of bastion and open in the browser**

<img width="1618" height="601" alt="image" src="https://github.com/user-attachments/assets/e68a2a99-b262-4d2d-a411-424554ab31fe" />

<img width="1918" height="872" alt="image" src="https://github.com/user-attachments/assets/55ae3e72-922c-45f8-a463-0b5d32d5c7db" />
**it is not opening, check Int gw, route rules and security list**

<img width="1578" height="790" alt="image" src="https://github.com/user-attachments/assets/d395b727-9417-44d1-9ac6-d8643f2d1718" />
**there is no ingress rule on port 22**

**add SL in hub pub subnet on port 80**
<img width="1615" height="730" alt="image" src="https://github.com/user-attachments/assets/ad08f7a0-f710-4a36-aa7a-433540f4c133" />

<img width="1615" height="730" alt="image" src="https://github.com/user-attachments/assets/ad08f7a0-f710-4a36-aa7a-433540f4c133" />

**check the srver level firewall by using below command**
```
systemctl status firewalld
```

<img width="1052" height="555" alt="image" src="https://github.com/user-attachments/assets/eb3b3c5e-dc21-4ac1-8b16-72142968db75" />
**server level firewall is active**

**to check the ports allowed by firewall**
```
firewall-cmd --list-ports
```
<img width="1188" height="160" alt="image" src="https://github.com/user-attachments/assets/82f8e9d3-d269-47e6-af64-75892ecfeaf8" />
**blank means no port is allowed**

**to allow on port 80 use below command**

```
firewall-cmd --permanent --zone=public --add-port=80/tcp
```
<img width="1197" height="257" alt="image" src="https://github.com/user-attachments/assets/67359248-84ec-43c9-80fc-0386276de52b" />

**restart firewall**

```
systemctl restart firewalld
```
<img width="1081" height="356" alt="image" src="https://github.com/user-attachments/assets/5dd67b9d-366e-4f15-b053-88a72a6369d3" />

**port 80 is added**

<img width="1918" height="982" alt="image" src="https://github.com/user-attachments/assets/173bc5ea-8bb8-4343-b721-c23ca43a8a2b" />

**our application can be accessed through web browser**