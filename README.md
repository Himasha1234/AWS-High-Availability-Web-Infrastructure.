
# AWS High-Availability Web Infrastructure

This project demonstrates the deployment of a fault-tolerant, load-balanced web architecture on Amazon Web Services (AWS). It features a custom VPC across multiple Availability Zones to ensure high availability and reliability.

## 📜 Project Overview
* **Cloud Provider:** AWS
* **Network:** Custom VPC with Public/Private Subnets
* **Compute:** EC2 Instances (Amazon Linux 2023 & Ubuntu)
* **Traffic Management:** Application Load Balancer (ALB)
* **Storage:** S3 Bucket for static assets

## 🏗️ Architecture Highlights
The infrastructure is designed to eliminate single points of failure. By using an Application Load Balancer, incoming traffic is distributed across different instances in separate Availability Zones.

### Key Features:
- **Custom VPC:** Named `My-VPC-[CIT-24-01-0426]` for isolated networking.
- **Fault Tolerance:** Multi-AZ deployment ensures the application remains online even if one zone fails.
- **Health Checks:** Automated monitoring to route traffic only to "Healthy" instances.

## 📸 Visual Documentation

### Network Architecture
The VPC Resource Map below displays the relationship between the VPC, subnets, and routing tables.
![VPC Resource Map](images/vpc-map.png)

### Load Balancer in Action
This screenshot confirms the Application Load Balancer is successfully routing traffic to the web servers, displaying the student ID and server information.
![ALB DNS Output](images/lb-output.png)

### Target Group Status
Verification that both the Amazon Linux and Ubuntu instances are passing health checks and are ready to serve traffic.
![Target Group Healthy](images/target-group.png)

## 🛠️ Troubleshooting
During deployment, a common "Unhealthy" status was resolved by:
1. Updating the **Health Check Path** from `/index.html` to `/`.
2. Ensuring Security Groups allowed inbound traffic on Port 80 from the ALB.

---
*Developed as part of the Cloud Computing Fundamentals (CCS2302) module.*
