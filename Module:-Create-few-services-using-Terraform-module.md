# Steps to create services using terraform module

## step 1: Create a separate module folder and sub folder inside module folder in VS codde

<img width="1532" height="993" alt="image" src="https://github.com/user-attachments/assets/136a251b-148b-49a6-a1f3-ad62012441f1" />
**create vcn.tf and variable.tf files inside the vcn sub folder**

## step 2: Create the seperate application folder inside which you want to create services using module

**create provider, terraform files and variable files inside the application folder then create the resource file i.e. vcn.tf file and run terraform init**

<img width="1512" height="995" alt="image" src="https://github.com/user-attachments/assets/bef4dde3-1cc1-48c8-8cab-d26bdba2c06b" />
 
## step3: create the vcn resource block in vcn.tf in module folder and and declare the variables in variable.tf file

<img width="817" height="357" alt="image" src="https://github.com/user-attachments/assets/48d380a9-5f6b-4b7f-8bb9-55b966a701b4" />

<img width="917" height="606" alt="image" src="https://github.com/user-attachments/assets/5d876b71-0ea0-403c-80d1-9d5cd584333d" />

## step 4: create module resource block in vcn.tf file of skillup-app or application folder

<img width="1512" height="753" alt="image" src="https://github.com/user-attachments/assets/04a98812-cbc7-4a38-8d57-104522c1804d" />

## step 5: Run terraform init again to install the module and then run terraform plan

<img width="925" height="475" alt="image" src="https://github.com/user-attachments/assets/a99c1a98-476f-4aa1-a574-3eaab26e1bdc" />
**check module resource block after terraform plan ** 

<img width="1032" height="582" alt="image" src="https://github.com/user-attachments/assets/a964562e-5db7-416e-aa4e-db30e91ebaa7" />

<img width="954" height="323" alt="image" src="https://github.com/user-attachments/assets/b6a7a1d7-04d1-4614-a3de-2a33132a75d7" />

<img width="1591" height="577" alt="image" src="https://github.com/user-attachments/assets/a15dc53e-5904-4a04-8ca4-1948324a6013" />

