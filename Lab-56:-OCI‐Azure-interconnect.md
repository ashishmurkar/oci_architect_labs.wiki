# Purpose of the OCI–Azure Interconnect Lab

To design and understand a secure private multi-cloud connectivity architecture between Oracle Cloud Infrastructure (OCI) and Microsoft Azure using:

> OCI FastConnect

> Azure ExpressRoute

> DRG

> VCN / VNet routing

> BGP-based route exchange

so that workloads hosted in both clouds can communicate privately without using the public internet.

## Addition of security rules in oci and azure

add ingress rule in hub public subnet of OCI to allow traffic from azure hub public subnet and vice versa 
in OCI
<img width="1907" height="838" alt="image" src="https://github.com/user-attachments/assets/02ccd17f-0f0d-4f58-b6a2-dfe660a17f11" />

<img width="1722" height="652" alt="image" src="https://github.com/user-attachments/assets/024d4b72-f295-4140-99a0-9804c6ef8741" />

 In Azure

<img width="684" height="817" alt="image" src="https://github.com/user-attachments/assets/dedb8408-368a-4d31-aba8-92a6182e167c" />

<img width="1342" height="746" alt="image" src="https://github.com/user-attachments/assets/de7ac593-7c40-4377-92c5-e58d9aa92841" />

## Addition of rules

<img width="1935" height="832" alt="image" src="https://github.com/user-attachments/assets/6d5c8e2a-9cfb-40c9-b5f7-eb234ece1617" />

<img width="1706" height="687" alt="image" src="https://github.com/user-attachments/assets/d37dd9ec-f87c-4762-bd92-da307455b914" />

## Creation of Virtual network gateway (VNG or subnet gateway) in azure it act as DRG in OCI

In azure for creating You must create a subnet named exactly:

GatewaySubnet This is mandatory.

Azure deploys the gateway into this subnet, and Microsoft explicitly says it must be named GatewaySubnet.

<img width="922" height="862" alt="image" src="https://github.com/user-attachments/assets/dbc9c386-fa13-4d33-9c86-04dacb9ff0ed" />

<img width="1117" height="755" alt="image" src="https://github.com/user-attachments/assets/e86d8015-a0db-4381-81ca-dd0c7e92cbd2" />

in OCI we have hub to spoke DRG

<img width="1702" height="635" alt="image" src="https://github.com/user-attachments/assets/a5fcf055-a44c-455e-ac1d-9a11ec3d658c" />

## Creation of virtual network gateway in Azure

all services----> networking------> virtual network gateways

<img width="1953" height="832" alt="image" src="https://github.com/user-attachments/assets/6991ee21-46a4-4172-9784-9a05fbc0bf32" />

<img width="1918" height="756" alt="image" src="https://github.com/user-attachments/assets/d292788f-7111-4c87-9b84-3b7e5be432dc" />

<img width="1217" height="858" alt="image" src="https://github.com/user-attachments/assets/3d982b1e-531a-4aae-b561-a46780fe5384" />

<img width="1918" height="671" alt="image" src="https://github.com/user-attachments/assets/3f0dd5d9-5de5-412b-b2fb-fbe1161770b4" />

## Express route creation in azure

go to express route circuit and click on create

<img width="1096" height="637" alt="image" src="https://github.com/user-attachments/assets/47b4cbc7-d164-457d-82d5-8fa041614509" />

note: we selected standard resiliency for lab purpose, but in actual scenario always select maximum resilinecy for max redundancy

<img width="1098" height="828" alt="image" src="https://github.com/user-attachments/assets/85078b51-d185-4b78-91e8-ba8d66c99d8a" />

select the peering location based on the region we intend to connect 

<img width="1918" height="635" alt="image" src="https://github.com/user-attachments/assets/487e812e-13da-41cd-8406-0a452bcd676c" />

**copy service key which will be required to create fast connect in oci**

<img width="1347" height="767" alt="image" src="https://github.com/user-attachments/assets/830baa55-d801-41fb-865c-79bbe61bced9" />

## Fastconnect creation in OCI

go to networking----> select fastconnect ---> select compartment---> click on create

<img width="1918" height="570" alt="image" src="https://github.com/user-attachments/assets/62d60afd-322f-453e-91ea-1e6ba823c270" />

select fast connect partner as connection type and select single virtual circuit for lab purpose only but in actual scenario select redundant virtual circuit for maximum redundancy

<img width="1926" height="621" alt="image" src="https://github.com/user-attachments/assets/6a9c42e3-8611-42ae-b7e6-d2be43219aa5" />

<img width="1071" height="610" alt="image" src="https://github.com/user-attachments/assets/ceff8ed1-8cf9-444f-b376-96b24abe03f4" />

<img width="1084" height="487" alt="image" src="https://github.com/user-attachments/assets/858a29a5-4a50-4add-a12d-bf38838784ab" />

The purpose of a BGP IP address is:

To create a communication link between two routers so they can exchange routes dynamically

In OCI FastConnect + Azure ExpressRoute lab, BGP IP addresses are used so that:

OCI router side

and Azure router side

can become BGP neighbors and tell each other:

“These are the networks behind me.”

<img width="1918" height="858" alt="image" src="https://github.com/user-attachments/assets/caf77a37-ad48-4e91-b05a-26dc2717c8ab" />

<img width="1348" height="792" alt="image" src="https://github.com/user-attachments/assets/62643edf-0f84-4c36-9194-f040e27bb74e" />

peer asn no is router no in oci

<img width="1917" height="728" alt="image" src="https://github.com/user-attachments/assets/b0fee77f-5c3a-4db1-b7a2-411de52eb0f1" />

click on the view route table to check the routing between the ips of OCI and azure in azure side

<img width="1348" height="792" alt="image" src="https://github.com/user-attachments/assets/4937544b-d737-4594-b79a-cf1a5370cee3" />

<img width="1917" height="602" alt="image" src="https://github.com/user-attachments/assets/c604b4a1-89c8-45d9-aba0-ee4fb3480a04" />

<img width="1918" height="595" alt="image" src="https://github.com/user-attachments/assets/9e230bc1-394d-4a6c-8083-214ca6de2441" />

<img width="1696" height="511" alt="image" src="https://github.com/user-attachments/assets/fc9a476a-9b2b-4ecf-95b3-2af3abe2553a" />

customer side router no
<img width="1918" height="792" alt="image" src="https://github.com/user-attachments/assets/1b0c6002-0c73-4e52-b2cd-c14fddcc53f7" />

check the drg attachment for azure virtual circuit attachment
<img width="1907" height="807" alt="image" src="https://github.com/user-attachments/assets/a63d1675-0c5d-4cdd-bed2-94bbd9b1679a" />

## Connectivity validation through via ping command

login to both the instances and ping from azure instance 

<img width="1721" height="578" alt="image" src="https://github.com/user-attachments/assets/ae2ceb38-5081-4c8d-85cd-8ab701cc361c" />

ping command failed to connect

<img width="1695" height="549" alt="image" src="https://github.com/user-attachments/assets/c8c6d928-9da0-4f7c-8a5e-43afba2a725e" />

## troubleshooting 

check the OCI side drg attachemnt and fast connect configuration

<img width="1918" height="861" alt="image" src="https://github.com/user-attachments/assets/fc7347f1-5c87-4fc7-96bf-5767704edf83" />

BGP state is up, there is no issue from OCI side, now check from azure side

## Express route connection

to solve the issue we need to create express route connection first then try ping

go to the express route connection and click on create

<img width="1918" height="763" alt="image" src="https://github.com/user-attachments/assets/6bd17e9a-11df-45bc-b75a-b8ffb89fdc26" />

<img width="1022" height="882" alt="image" src="https://github.com/user-attachments/assets/945ea1b4-f657-4124-92da-e3e97a35ab9c" />

<img width="1162" height="775" alt="image" src="https://github.com/user-attachments/assets/f1f2cac0-5d5a-4c66-a753-839f36888dc1" />

<img width="1076" height="438" alt="image" src="https://github.com/user-attachments/assets/dd5e35ac-cbee-4ab2-a64d-77cebaac5a87" />

<img width="1050" height="877" alt="image" src="https://github.com/user-attachments/assets/1c6bafcd-0025-4dd2-aec2-40e19babd724" />

<img width="1913" height="613" alt="image" src="https://github.com/user-attachments/assets/4d09a9b8-0201-490f-82de-a407168514a5" />

now our express route circuit is showing healthy
<img width="1357" height="847" alt="image" src="https://github.com/user-attachments/assets/5961840b-c7d9-4bf1-b5a4-8ee13f046d9b" />

<img width="1062" height="726" alt="image" src="https://github.com/user-attachments/assets/93f514c2-4a6a-4d49-926e-4b2b2515e841" />

to check the traffic receiving from azure in OCI we need to check the auto generated routes in drg attachment to vcn 

<img width="1525" height="793" alt="image" src="https://github.com/user-attachments/assets/fa4f86ef-0a38-4703-9eaf-19ace63d133c" />

<img width="1701" height="594" alt="image" src="https://github.com/user-attachments/assets/5873fb2c-52f7-442b-bbd2-a65b16609fc7" />

<img width="1683" height="577" alt="image" src="https://github.com/user-attachments/assets/64c9ad8b-150f-48a1-bfaf-a92f854aca94" />






