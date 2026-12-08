# Hosting a Website in an AWS Private Subnet Using an Application Load Balancer

## 1. Problem Statement & Architecture Overview
The objective of this Proof of Concept (POC) is to host a web application inside an **AWS Private Subnet** with no direct internet exposure, while serving user traffic securely through an **Application Load Balancer (ALB)** deployed in **Public Subnets**. Administrative SSH access to the private web server is restricted via a **Bastion Host**.

![Problem Statement](./Problem-statement.jpeg)

---

## 2. Step-by-Step Implementation

### Step 1: VPC and Core Networking Components
Created a custom Amazon VPC along with its supporting network components, including the Internet Gateway (IGW), Subnets, and Route Tables.

![VPC and More](./1.%20VPC-and-More(igw,%20Subnets,RT).png)

Verified the newly created VPC configuration and CIDR block allocation.

![VPC Overview](./2%20VPC.png)

---

### Step 2: Public and Private Subnets Configuration
Configured both **Public Subnets** (for internet-facing resources like the ALB, NAT Gateway, and Bastion Host) and **Private Subnets** (for isolated backend application servers).

![Public and Private Subnets](./3%20Public_Private_Subnets.png)

---

### Step 3: Launching Bastion Host and Private App Servers
Launched the **Bastion Host** in a Public Subnet and the **App Server EC2 instance** inside the Private Subnet without a public IP address.

![Launched Instances](./4%20Launched-instances-bastion-and-app-servers.png)

---

### Step 4: Configuring Application Load Balancer & Target Group
Created an internet-facing **Application Load Balancer (ALB)** in the Public Subnets and registered the private app server inside a **Target Group**.

![ALB and Target Group](./5%20launched-ALB-in_pub-subnet-and-TargetGroup-app_servers.png)

---

### Step 5: Security Group Configuration
Configured the Load Balancer Security Group (`LB-sg`) to allow inbound HTTP traffic on **Port 80** for Nginx, while keeping the private instance isolated from direct internet access.

![Load Balancer Security Group](./6%20in_LB-sg_allowed_port-80_Nginx.png)

---

### Step 6: NAT Gateway & Private Route Table Setup
Provisioned a **NAT Gateway** in a Public Subnet so private subnet instances can initiate outbound internet requests (such as downloading packages and updates) securely.

![NAT Gateway](./7%20Nat_Gateway_for_Private_resources_route-to-inet.png)

Updated the **Private Subnet Route Table** to route outbound internet traffic (`0.0.0.0/0`) through the NAT Gateway.

![Private Subnet Route Table](./8%20Added-route-in-private-subnets-through-nat.png)

---

### Step 7: Installing Nginx & Deploying the Website
Connected to the private EC2 instance via the Bastion Host, installed **Nginx**, and deployed the website files into the web root directory.

```bash
sudo apt update && sudo apt install -y nginx
sudo systemctl enable --now nginx
```

![Installed Nginx and Deployed Website](./9%20installed-nginx-and-shipped-website-in-private-instance.png)

---

## 3. Final Verification
Accessed the deployed website from a browser using the **Application Load Balancer's DNS name**, confirming that traffic routes properly from the public ALB to the private Nginx server.

![Accessed Web Using LB DNS](./10%20accessed-web-using-LB-dns.png)

---

## 4. Key Takeaways
* **Defense in Depth:** Keeping web servers in a private subnet ensures they have no direct inbound route from the public internet.
* **Controlled Outbound Access:** Using a NAT Gateway allows private servers to fetch OS updates and software packages without exposing inbound ports.
* **Scalable Entry Point:** Placing an Application Load Balancer across public subnets provides a single, secure entry point for incoming HTTP traffic.
