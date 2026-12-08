# VPC-Demo
# Hosting a Highly Available Web Application in an AWS Private Subnet

## 1. Project Overview
This project demonstrates how to deploy a secure web server inside an **AWS Private Subnet** while serving public internet traffic through an **Application Load Balancer (ALB)** placed in **Public Subnets**. Administrative SSH access to the private instance is restricted through a **Bastion Host (Jump Server)**.

### Architecture Highlights
* **Network Isolation:** The web server has no public IP address and cannot be reached directly from the internet.
* **Controlled Inbound Traffic:** Only the internet-facing ALB can forward HTTP traffic to the private EC2 instance.
* **Controlled Outbound Traffic:** A NAT Gateway allows the private instance to download updates and packages without exposing inbound ports.
* **Secure Administration:** SSH access to the private instance (`192.168.0.153`) is permitted strictly from the Bastion Host (`192.168.0.24`).

---

## 2. Network & Infrastructure Details

| Component | Configuration / Details |
| :--- | :--- |
| **VPC CIDR** | `192.168.0.0/16` *(update if different)* |
| **Public Subnets** | Deployed across 2 Availability Zones (hosts ALB, NAT Gateway, Bastion Host) |
| **Private Subnet** | Hosts the Web Server EC2 instance (`192.168.0.153`) |
| **Bastion Host** | Public Subnet EC2 (`192.168.0.24`) |
| **Web Server** | Private Subnet EC2 (`192.168.0.153`) running Nginx/Apache |
| **Load Balancer** | Internet-facing Application Load Balancer (HTTP Port `80`) |

![Architecture Diagram](./images/01-architecture-diagram.png)

---

## 3. Step-by-Step Implementation

### Step 1: VPC, Subnets, and Routing Configuration
1. Created a custom VPC with **Public Subnets** (across two Availability Zones) and a **Private Subnet**.
2. Attached an **Internet Gateway (IGW)** to the VPC and configured the **Public Route Table** (`0.0.0.0/0 -> igw-id`).
3. Provisioned a **NAT Gateway** in a Public Subnet and configured the **Private Route Table** (`0.0.0.0/0 -> nat-id`) so the private instance can install packages.

![VPC and Route Tables](./images/02-vpc-route-tables.png)

---

### Step 2: Security Groups Setup
Configured least-privilege Security Groups to isolate each tier:

* **`bastion-sg` (Bastion Host):**
  * Inbound: `SSH (22)` from My IP.
* **`alb-sg` (Application Load Balancer):**
  * Inbound: `HTTP (80)` from `0.0.0.0/0`.
* **`private-web-sg` (Private Web Server):**
  * Inbound: `HTTP (80)` from `alb-sg` (Security Group ID).
  * Inbound: `SSH (22)` from `bastion-sg` (Security Group ID).

![Security Group Rules](./images/03-security-groups.png)

---

### Step 3: Launching EC2 Instances & Bastion SSH Access
1. Launched the **Bastion Host** in a Public Subnet with a public IPv4 address.
2. Launched the **Web Server EC2** (`192.168.0.153`) in the Private Subnet with **Auto-assign Public IP disabled**.
3. Copied the `.pem` key pair to the Bastion Host, set restrictive permissions (`chmod 400`), and connected to the private instance:
   ```bash
   chmod 400 kk-key.pem
   ssh -i kk-key.pem ubuntu@192.168.0.153
   ```

![SSH via Bastion Host](./images/04-bastion-ssh-connection.png)

---

### Step 4: Installing and Configuring the Web Server
Inside the private EC2 instance (`192.168.0.153`), installed and started the web server:

```bash
sudo apt update && sudo apt install -y nginx
sudo systemctl enable --now nginx
```

Verified the web server locally on the private instance:
```bash
curl -I http://localhost
```

![Web Server Setup](./images/05-webserver-setup.png)

---

### Step 5: Configuring Target Group & Application Load Balancer
1. Created a **Target Group** (`web-tg`) listening on `HTTP : 80` and registered the private instance (`192.168.0.153`).
2. Created an **Internet-facing Application Load Balancer** (`web-alb`) mapped to two **Public Subnets** and attached `alb-sg`.
3. Configured the ALB listener (`HTTP : 80`) to forward requests to `web-tg` and verified the target health status became **Healthy**.

![ALB and Target Group Health](./images/06-alb-target-health.png)

---

## 4. Verification & Final Output
Accessed the Application Load Balancer's DNS name / IP in a web browser, confirming that public internet traffic successfully reaches the private web server.

![Website Live Output](./images/07-website-browser-output.png)

---

## 5. Key Takeaways & Troubleshooting Notes
* **Why Private Subnets Matter:** Even without a public IP, placing an instance in a private subnet prevents accidental internet exposure at the routing level because there is no route to an Internet Gateway.
* **Clean Terminal Commands:** Avoid copying commands directly from formatted documents when invisible UTF-8 characters (such as `\302\226`) may corrupt hostnames during SSH connections.


#### Simulated a Production Grade VPC, Subnet, igw, NAT and LB Setup and Deployed a Web in Private Instance.


