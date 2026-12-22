### Live Deployment Preview
![AWS Production VPC Live Demo]

<img width="1486" height="1025" alt="image" src="https://github.com/user-attachments/assets/3406dba4-82d9-49f6-9f3c-5dd9f4aba041" />


# Production-Grade Multi-AZ AWS VPC Architecture

**Architected & Deployed by:** Ashish  
**Region:** `us-east-1` (N. Virginia)  
**Repository:** `ashishj987-ctrl11/AWS_PROJECT99`

---

## 1. Executive Summary

This project implements a fault-tolerant, zero-trust, production-grade **Amazon Virtual Private Cloud (VPC)** architecture across multiple Availability Zones (`us-east-1a` and `us-east-1b`). Application servers are completely isolated inside **Private Subnets** with zero direct public internet exposure, receiving external user traffic exclusively through an internet-facing **Application Load Balancer (ALB)** and administrative SSH access strictly via a hardened **Bastion Host (Jump Box)**.

---

## 2. High-Level Architecture

```mermaid
flowchart TB
    User([External Users / Browser]) -->|HTTP :80| IGW[Internet Gateway]
    Admin([Admin Terminal - Windows/macOS]) -->|SSH :22| IGW

    subgraph VPC ["Custom VPC: aws_prod_example-vpc (10.0.0.0/16)"]
        IGW --> ALB[Application Load Balancer<br/>aws-prod-example]
        IGW --> Bastion[Bastion Host EC2<br/>Public Subnet - us-east-1b<br/>10.0.24.196]

        subgraph AZ1 ["Availability Zone 1 (us-east-1a)"]
            Pub1[Public Subnet 1]
            Priv1[Private Subnet 1<br/>App EC2 Instance<br/>10.0.146.196 :8000]
            NAT1[NAT Gateway 1]
            Pub1 --- NAT1
        end

        subgraph AZ2 ["Availability Zone 2 (us-east-1b)"]
            Pub2[Public Subnet 2]
            Priv2[Private Subnet 2<br/>App EC2 Instance<br/>Auto Scaling Group]
            NAT2[NAT Gateway 2]
            Pub2 --- NAT2
        end

        ALB -->|Target Group HTTP :8000| Priv1
        ALB -->|Target Group HTTP :8000| Priv2
        Bastion -.->|Internal SSH :22| Priv1
        Bastion -.->|Internal SSH :22| Priv2
        Priv1 -->|Outbound OS Updates| NAT1
        Priv2 -->|Outbound OS Updates| NAT2
        NAT1 --> IGW
        NAT2 --> IGW
    end
    ```
---

## 3. Core AWS Concepts & Networking Theory

### A. VPC & CIDR Subnetting (`10.0.0.0/16`)
* **Theory:** A Virtual Private Cloud (VPC) is an isolated software-defined network inside AWS. Using RFC-1918 private IP space (`10.0.0.0/16` provides $2^{16} = 65,536$ IP addresses), we divide the network into smaller CIDR blocks across multiple Availability Zones (`us-east-1a` and `us-east-1b`).
* **Public vs. Private Subnets:** A subnet is **public** only when its associated Route Table contains a route (`0.0.0.0/0`) pointing to an **Internet Gateway (IGW)** and instances receive public IPv4 addresses. A subnet is **private** when it has no direct route to an IGW, isolating backend compute from direct internet ingress.

### B. Internet Gateway (IGW) vs. NAT Gateway
* **Internet Gateway (IGW):** A horizontally scaled, redundant VPC component that enables bidirectional communication between public subnets and the internet (performing 1:1 NAT for instances with public IPv4 addresses).
* **NAT Gateway:** Deployed inside a public subnet with an Elastic IP, it performs **Source Network Address Translation (SNAT)**. Private instances route outbound traffic (`0.0.0.0/0`) to the NAT Gateway for OS updates (`apt`) and external API calls, while unsolicited inbound internet connections are strictly dropped.

### C. Bastion Host (Jump Box) & Cross-Platform SSH Security
* **Theory:** Because private EC2 instances (`10.0.146.196`) lack public IPs, administrators cannot SSH into them directly from the internet. A hardened **Bastion Host** (`10.0.24.196`) in a public subnet acts as a single audited entry point.
* **Engineering Nuance (Windows vs. macOS `scp`):** macOS preserves POSIX `0400` permissions when copying `.pem` keys via `scp`. Windows PowerShell transfers files without Linux permission metadata, resulting in `0664` permissions on Ubuntu—requiring `chmod 400 commandprmt.pem` before OpenSSH permits private-key authentication.

### D. Application Load Balancer (ALB) & Target Groups (OSI Layer 7)
* **Theory:** An ALB operates at **Layer 7 (Application Layer)**, inspecting HTTP/HTTPS headers and routing incoming traffic (`HTTP :80`) to registered backend targets (`TCP :8000`) across multiple Availability Zones.
* **Health Checks & Decoupling:** Target Groups continuously send HTTP health checks (`/`) to private instances (`i-03f305950c583364c`, `i-09b4ab8c97e55afae`). If an instance fails or scales dynamically via the **Auto Scaling Group**, the ALB stops routing to unhealthy nodes automatically.

### E. Defense-in-Depth: Security Groups vs. Network ACLs (NACLs)
* **Security Groups (Stateful, Instance-Level):** Act as virtual firewalls attached to Elastic Network Interfaces (ENIs). Being **stateful**, return traffic for an allowed inbound request is automatically permitted regardless of outbound rules.
* **Network ACLs (Stateless, Subnet-Level):** Evaluate numbered rules in ascending order (`100`, `200`, etc.) at the subnet boundary. Being **stateless**, both inbound and outbound rules must explicitly allow traffic and ephemeral return ports (`1024–65535`).

---

## 4. Resolving Real-World Enterprise Challenges (2026–2027 Standards)

1. **Zero-Trust Perimeter Defense:** Removing public IPv4 addresses from backend workloads eliminates direct exposure to automated botnets, ransomware scanners, and volumetric Layer-3/4 DDoS attacks.
2. **Multi-AZ High Availability & Disaster Resilience:** Spreading subnets, NAT Gateways, and Auto Scaling instances across `us-east-1a` and `us-east-1b` guarantees continuous uptime even during an entire AWS data-center outage.
3. **Egress Security & Cost Control:** Routing outbound traffic through controlled NAT Gateways (and pairing with VPC Endpoints for AWS services like S3) prevents unauthorized data exfiltration and keeps internal traffic off the public internet.
4. **Immutable & Self-Healing Compute:** Combining **Launch Templates** with **Auto Scaling Groups** replaces manual server patching with automated instance replacement, meeting modern 2027 cloud compliance and SLA standards.

---

## 5. Cloud & DevOps Interview Questions & Answers (Based on This Project)

**Q1: Why place application servers in private subnets instead of simply restricting Security Group rules in public subnets?**  
**A:** Relying solely on Security Groups creates a single layer of defense—one accidental `0.0.0.0/0` rule edit immediately exposes the server to the internet. Placing servers in private subnets removes public IP addresses and Internet Gateway routes altogether, enforcing true network-level isolation (Defense-in-Depth).

**Q2: What happens if an Availability Zone hosting a NAT Gateway goes down?**  
**A:** If you only deploy a single NAT Gateway in `us-east-1a`, private instances in `us-east-1b` lose outbound internet access during an AZ outage and incur cross-AZ data transfer charges. In production, deploying one NAT Gateway per Availability Zone with AZ-specific route tables eliminates single points of failure.

**Q3: How does an Application Load Balancer reach EC2 instances inside a private subnet?**  
**A:** The ALB nodes sit inside **Public Subnets** (receiving traffic from the Internet Gateway) and use their private Elastic Network Interfaces (ENIs) to forward requests over the VPC's internal local route (`10.0.0.0/16`) directly to the private IP addresses of the EC2 targets.

**Q4: Why did you configure the ALB Listener on Port 80 while the backend Python application runs on Port 8000?**  
**A:** Separating the public listener port (`80`) from the backend application port (`8000`) gives end users a clean standard URL without port numbers, allows non-root processes on Linux to bind to unprivileged ports (`>1024`), and lets the ALB terminate SSL/TLS (`443`) centrally in production.

**Q5: What is the difference between a Stateful Security Group and a Stateless NACL when troubleshooting connectivity?**  
**A:** If an HTTP request reaches your server via a Security Group, the response automatically flows back out. With a NACL, if you allow inbound port `8000` (`Rule 100`) but forget to allow outbound ephemeral ports (`1024–65535`), the response packet is dropped at the subnet boundary and the connection times out.

**Q6: How would you upgrade SSH access to these private instances in a strict zero-trust enterprise environment?**  
**A:** Instead of copying `.pem` files onto a Bastion Host, you can use **AWS Systems Manager (SSM) Session Manager** with an IAM Instance Profile—eliminating Bastion Hosts, open Port 22 rules, and SSH key management entirely while logging every session to CloudTrail/S3.
