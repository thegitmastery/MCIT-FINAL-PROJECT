# MCIT Final Project – AWS Cloud Architecture

## Executive Summary
This project delivers a **highly available, secure, and scalable web application architecture on AWS**. It was designed to re-platform an existing PHP/MySQL application into a production-ready environment that aligns with AWS best practices for networking, security, availability, and secrets management.

The solution leverages a three-tier VPC design (public, private, and database subnets) across multiple Availability Zones to ensure resilience and fault tolerance.

## Architecture Overview
- **Networking:**  
  - VPC with three subnet tiers (Public, Private, Database) across multiple AZs.  
  - Internet Gateway for inbound web traffic and NAT Gateway for secure outbound traffic from private subnets.  

- **Compute Layer (Application):**  
  - EC2 instances running Amazon Linux 2023 and PHP, deployed in private subnets.  
  - Managed by an **Auto Scaling Group (ASG)** with a Launch Template to ensure elasticity and consistency.  
  - Application Load Balancer (ALB) in public subnets to distribute HTTP traffic evenly across instances.  

- **Database Layer:**  
  - Amazon RDS MySQL hosted in database subnets with Multi-AZ deployment enabled for high availability.  
  - Database instances are not publicly accessible.  

- **Secrets Management:**  
  - AWS Secrets Manager stores database credentials.  
  - EC2 instances retrieve secrets securely at runtime using an IAM instance profile, eliminating the need to hard-code sensitive information.  

- **Security:**  
  - Security Groups enforce least-privilege rules:  
    - Internet → ALB (HTTP 80)  
    - ALB → EC2 (HTTP 80)  
    - EC2 → RDS (MySQL 3306)  
  - No public SSH access. Administration would rely on Systems Manager Session Manager in a real environment.  

## Key Benefits
- **Security:** All application and database servers are isolated in private subnets. Database credentials are secured in Secrets Manager and accessed only through IAM-authorized instances.  
- **High Availability:** Multi-AZ architecture ensures the application and database can withstand AZ-level failures. The ALB and ASG provide continuous availability.  
- **Scalability:** Auto Scaling Group dynamically adjusts the number of EC2 instances based on CPU utilization, ensuring cost-efficiency while meeting demand.  
- **Operational Efficiency:** Declarative provisioning via Terraform ensures consistent, repeatable deployments.  

## Future Enhancements
- Enable **HTTPS** on the ALB with AWS Certificate Manager.  
- Add **AWS WAF** for Layer 7 protection.  
- Implement **VPC Endpoints** for Secrets Manager and SSM to remove dependency on NAT Gateway.  
- Introduce **CI/CD pipelines** for automated application deployments.  

## Conclusion
This project demonstrates the design and deployment of a cloud-native architecture following AWS best practices. It provides a foundation for secure, reliable, and scalable workloads in the cloud and reflects real-world responsibilities of an AWS Cloud Specialist.
