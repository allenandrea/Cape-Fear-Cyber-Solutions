# 🛡️ Cape Fear Cyber Solutions

### Secure and Scalable AWS Cloud Infrastructure Design

![AWS](https://img.shields.io/badge/Amazon_AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-21759B?style=for-the-badge&logo=wordpress&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-D22128?style=for-the-badge&logo=apache&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)

---

## 📋 Project Overview

Cape Fear Cyber Solutions is an academic cloud architecture
design project developed at East Carolina University.

The project focuses on designing a secure, scalable,
reliable, and cost-conscious AWS cloud environment for a
cybersecurity and managed IT services company based in
Wilmington, North Carolina.

The proposed solution uses Amazon Web Services to host a
WordPress content management system while incorporating
cloud security best practices, network segmentation,
access management, and automated resource scaling.

| Project Information | Details |
|---|---|
| Project Author | Andrea Allen |
| University | East Carolina University |
| Course | ICTN 2702 - Cloud Fundamentals |
| Cloud Provider | Amazon Web Services (AWS) |
| Cloud Deployment Model | Public Cloud |
| Primary Service Model | Infrastructure as a Service (IaaS) |
| Content Management System | WordPress |
| Project Type | Cloud Architecture and Deployment Proposal |
| Year | 2026 |

---

## 🏢 Business Scenario

Cape Fear Cyber Solutions represents a cybersecurity and
managed IT services company with approximately 75 employees.

The company provides:

- Cybersecurity services
- Network monitoring
- Vulnerability assessments
- Security awareness training
- Managed IT support

As the organization grows, it requires a more reliable
and scalable website that authorized employees can manage
without extensive involvement from the IT department.

---

## 🎯 Project Objectives

- Design a secure AWS cloud infrastructure.
- Improve website reliability and scalability.
- Separate public-facing resources from sensitive data.
- Implement role-based access and least privilege.
- Reduce administrative overhead.
- Support automated infrastructure scaling.
- Develop a cost-conscious cloud hosting solution.
- Apply AWS Shared Responsibility Model principles.

---

## ☁️ AWS Services and Technologies

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Host WordPress web servers |
| Amazon RDS | Managed MySQL database |
| Amazon S3 | Backup and file storage |
| Amazon VPC | Network isolation and segmentation |
| AWS IAM | Identity and access management |
| EC2 Auto Scaling | Adjust compute capacity based on demand |
| Application Load Balancer | Distribute incoming website traffic |
| Security Groups | Restrict and control network traffic |

### Application Technology Stack

- Linux Operating System
- Apache Web Server
- MySQL Database
- PHP
- WordPress CMS

---

## 🏗️ Cloud Architecture

The proposed architecture separates website traffic,
application resources, and database services to improve
security, availability, and scalability.

### Architecture Workflow

1. Website visitors connect through an Application Load Balancer.
2. The load balancer distributes traffic across EC2 instances.
3. EC2 instances host the WordPress application.
4. Auto Scaling adjusts compute capacity based on traffic demand.
5. Amazon RDS provides the MySQL database in private subnets.
6. Amazon S3 provides backup and file storage.
7. IAM and security groups manage access to cloud resources.

### Network Architecture

- Amazon VPC: 10.0.0.0/16
- Public and private subnet segmentation
- Application Load Balancer
- EC2 Auto Scaling Group
- Private Amazon RDS database
- Restricted communication between resources

---

## 🔐 Cybersecurity Design

Security was a primary consideration throughout the
architecture planning process.

### Identity and Access Management

- Principle of least privilege
- Role-based access permissions
- Controlled access to AWS resources
- Authorized administrative access

### Network Security

- Public and private subnet separation
- Security group traffic restrictions
- Database isolation from the public internet
- Restricted database access from authorized EC2 instances
- Website traffic routed through the load balancer

### System and Data Protection

- Regular operating system updates
- WordPress and plugin security updates
- Backup and recovery planning
- Monitoring access to critical resources
- Secure administrative practices

---

## 🤝 AWS Shared Responsibility Model

| AWS Responsibilities | Customer Responsibilities |
|---|---|
| Physical data center security | Identity and access management |
| Physical hardware | Operating system updates |
| Underlying cloud infrastructure | Application security |
| Physical networking | Security group configuration |
| Infrastructure protection | Data protection and backups |

The proposed design recognizes that cloud security requires
both provider-level protection and responsible customer
configuration.

---

## 📈 Performance and Scalability

The architecture is designed to accommodate changes in
website traffic while minimizing unnecessary resource usage.

- Application Load Balancer distributes incoming traffic.
- EC2 Auto Scaling adjusts computing capacity.
- Amazon RDS separates database workloads from web servers.
- Amazon S3 provides scalable storage.
- Resource monitoring supports future capacity planning.

---

## 💰 Cost Optimization

The original academic proposal estimated initial operating
costs at approximately $50-$75 per month.

Cost optimization strategies include:

- Starting with appropriately sized EC2 instances
- Scaling resources according to demand
- Using S3 for backups and file storage
- Monitoring AWS resource consumption
- Removing unused resources
- Reviewing AWS billing and cost management tools

Actual costs would require validation using the AWS Pricing
Calculator and final deployment configuration.

---

## 📊 Expected Project Outcomes

The proposed architecture is intended to provide:

- Improved website reliability
- Increased scalability
- Enhanced network security
- Reduced administrative overhead
- Controlled access to sensitive resources
- Flexible cloud infrastructure
- Improved resource and cost management

---

## 🧠 Skills Demonstrated

- AWS Cloud Architecture Design
- Cloud Security Planning
- Network Architecture and Segmentation
- Identity and Access Management
- Infrastructure as a Service (IaaS)
- Database Security Planning
- Cloud Cost Optimization
- Business Requirements Analysis
- Technical Documentation
- Security Best Practices
- Infrastructure Scalability
- Technical Problem Solving

---

## 💡 Lessons Learned

Through this project, I developed a stronger understanding
of how AWS services work together to support business
requirements.

I explored how security, performance, scalability,
availability, and cost must be considered together when
designing cloud infrastructure.

This project strengthened my understanding of cloud
architecture and the importance of integrating cybersecurity
principles throughout the infrastructure design process.

---

## 🚀 Future Enhancements

Potential future improvements include:

- AWS CloudWatch monitoring and alerting
- AWS CloudTrail auditing
- AWS Web Application Firewall (WAF)
- AWS GuardDuty threat detection
- HTTPS and certificate management
- Infrastructure as Code using Terraform
- Automated backup and disaster recovery testing
- Deployment and security validation in a lab environment

---

## 👩‍💻 Project Author

**Andrea Allen**

Bachelor of Science in Cybersecurity and Information Technology

East Carolina University

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/andreaeallen)

---

*Academic project demonstrating AWS cloud architecture,
cybersecurity planning, and infrastructure design.*
