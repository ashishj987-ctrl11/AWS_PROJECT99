### Live Deployment Preview
![AWS Production VPC Live Demo](./live-demo.png)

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
