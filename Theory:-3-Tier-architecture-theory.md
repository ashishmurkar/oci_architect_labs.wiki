# Purpose of 3 Tier architecture

A 3-tier architecture separates an application into three logical layers—Web (Presentation), Application (Business Logic), and Database (Data)—to improve security, scalability, and maintainability. In Oracle Cloud Infrastructure, these layers are deployed within a Virtual Cloud Network (VCN) using separate subnets and security rules.

## Architecture Layers

**1. Web Tier (Presentation Layer)**

The web tier is the entry point for users accessing the application.

**Components**

> Public Subnet

> OCI Load Balancer

> Web Servers (Compute Instances)

> Function

> Receives traffic from the internet

> Handles HTTP/HTTPS requests

> Forwards user requests to the application tier

> Network Configuration

> Connected to the internet through an Internet Gateway

> Security rules allow port 80 and 443

> Load balancer distributes traffic across multiple web servers

**Purpose**

Ensures high availability and efficient request distribution.

**2. Application Tier (Business Logic Layer)**

The application tier processes the business logic of the application.

**Components**

> Private Subnet

> Application Servers (Compute Instances)

> Function

> Processes incoming requests from the web tier

> Executes application logic

> Communicates with the database tier

> Network Configuration

> Deployed in a private subnet

> Not directly accessible from the internet

> Allows traffic only from the web tier

**Purpose**

Maintains security and separation of application logic from public access.

**3. Database Tier (Data Layer)**

The database tier stores and manages application data.

**Components**

> Private Subnet

> OCI Database System or Autonomous Database

> Function

> Stores application data

> Executes database queries

> Maintains data integrity and consistency

> Network Configuration

> Accessible only from the application tier

> No internet connectivity

**Purpose**

Ensures maximum data protection and restricted access.

## Networking Components in OCI

**Virtual Cloud Network (VCN)**

A VCN acts as the isolated cloud network that hosts all tiers of the application.

**Subnets**

Three subnet layers are typically created:

> Public Subnet → Web servers and load balancer

> Private Subnet (Application) → Application servers

> Private Subnet (Database) → Database resources

This separation increases security and traffic control.

**Gateways**

**Internet Gateway**

Allows internet traffic to reach public resources like the load balancer.

**NAT Gateway**

Allows private instances to access the internet for updates without exposing them publicly.

**Route Tables**

Route tables define how traffic flows between:

> Internet Gateway

> NAT Gateway

> Subnets inside the VCN

## Request Flow in OCI 3-Tier Architecture

> User sends request through the internet

> Traffic reaches the OCI Load Balancer in the public subnet

> Load balancer forwards request to web servers

> Web servers send request to application servers

> Application servers query the database tier

> Database returns data to the application layer

> Response is returned back to the user through the web layer

**Advantages of OCI 3-Tier Architecture**

✔ Strong network isolation

✔ Independent scaling of each tier

✔ Improved security and compliance

✔ High availability and fault tolerance

✔ Better application performance