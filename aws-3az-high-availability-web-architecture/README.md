# AWS High Availability – 3 AZ Web Hosting Project

**Author:** Manish 
**Cloud Platform:** Amazon Web Services (AWS)  
**Project Level:** Intermediate  
**Architecture:** Multi-AZ High Availability  
**Deployment Type:** Public Subnet Based Web Hosting

---

## 1. Project Overview

This project demonstrates how to build a High Availability Web Hosting Architecture using Amazon Web Services (AWS).

The infrastructure is designed across three Availability Zones (AZs) using three Public Subnets.

An Application Load Balancer distributes incoming traffic across multiple EC2 instances, while an Auto Scaling Group maintains the desired number of instances.

The main objective is to improve application availability, scalability, and fault tolerance.

## 2. Project Objectives

- Build a Multi-AZ AWS infrastructure.
- Create a VPC with three Public Subnets.
- Configure Internet Gateway and Route Tables.
- Deploy EC2 instances across three Availability Zones.
- Configure Application Load Balancer.
- Implement Auto Scaling Group.
- Configure Target Group Health Checks.
- Test automatic EC2 instance replacement.

## 3. AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Network infrastructure |
| Internet Gateway | Internet connectivity |
| Public Subnets | Host EC2 instances and ALB |
| Amazon EC2 | Web server hosting |
| Application Load Balancer | Traffic distribution |
| Auto Scaling Group | Automatic instance management |
| Target Group | Health monitoring |
| Security Groups | Network access control |

## 4. Architecture Design

The project uses three Availability Zones.

### Network Configuration

|    Component    |  Configuration  |
|-----------------|-----------------|
| VPC Name        |   MY_VPC_PRO    |
| VPC CIDR        |  192.168.0.0/16 |
| Public Subnet 1 |  192.168.1.0/24 |
| Public Subnet 2 |  192.168.2.0/24 |
| Public Subnet 3 |  192.168.3.0/24 |
| Internet Gateway|     MY_IGW      |

**Important:** All EC2 instances are deployed in Public Subnets. This project does not use Private Subnets or NAT Gateway.

### Architecture Diagram

![AWS High Availability Architecture](/architecture/High-Abibility-Zone.png)

## 5. Traffic Flow

The application traffic follows this sequence:

1. User accesses the application through the ALB DNS.
2. Internet traffic enters the VPC through the Internet Gateway.
3. Application Load Balancer receives incoming requests.
4. ALB checks the health of registered EC2 instances.
5. Traffic is forwarded to healthy EC2 instances.
6. EC2 instances serve the website.

**Traffic Flow:**

User → Internet Gateway → Application Load Balancer → EC2 Instances

## 6. EC2 Web Server Configuration

Each EC2 instance runs an Apache HTTP Server.

The User Data script automatically:

- Updates the operating system.
- Installs Apache HTTP Server.
- Enables Apache at startup.
- Starts the Apache service.
- Retrieves EC2 Instance ID.
- Retrieves Availability Zone.
- Creates a custom HTML website.

The website displays the Instance ID and Availability Zone.

## 7. Auto Scaling Configuration

|      Setting       |    Value   |
|--------------------|------------|
| Auto Scaling Group | MY_ASG_PRO |
| Minimum Capacity   |     1      |
| Desired Capacity   |     1      |
| Maximum Capacity   |     4      |
| Availability Zones |     3      |
| Subnet Type        |   Public   |

Auto Scaling maintains the desired EC2 capacity and can launch replacement instances when instances are terminated or become unhealthy, subject to its health-check configuration.

## 8. Security Configuration

### ALB Security Group

- HTTP Port 80: 0.0.0.0/0

### EC2 Security Group

- HTTP Port 80: ALB Security Group only.
- SSH Port 22: My IP only, if SSH access is required.

EC2 web traffic is restricted to the Application Load Balancer.

## 9. Project Folder Structure

```text
aws-high-availability-3az-web-hosting/
│
├── architecture/
│   ├── architecture.png
│   └── architecture-description.md
│
├── scripts/
│   ├── user-data.sh
├── screenshots/
│
├── README.md
└── .gitignore
```

## 10. Deployment Steps

1. Create VPC.
2. Create three Public Subnets in three Availability Zones.
3. Create and attach Internet Gateway.
4. Configure Route Tables.
5. Create Security Groups.
6. Create EC2 Launch Template.
7. Add User Data script.
8. Create Target Group.
9. Create Internet-facing Application Load Balancer.
10. Create Auto Scaling Group.
11. Attach Target Group to Auto Scaling Group.
12. Verify EC2 instances and Target Group health.
13. Access the website using ALB DNS.

## 11. Testing and Validation

The following tests are planned for this project:

| Test Case | Expected Result |
|---|---|
| Open ALB DNS | Website loads |
| Target Group Health | Healthy |
| Refresh Website | Different EC2 response may appear |
| Terminate One EC2 | Replacement instance launches |
| EC2 Service Check | Apache Running |

## 12. Screenshots

AWS console screenshots will be added here after successful deployment.

- VPC Configuration
- Three Public Subnets
- Internet Gateway
- Application Load Balancer
- Auto Scaling Group
- EC2 Instances
- Target Group Health
- Website Running

## 13. Learning Outcomes

Through this project, I am learning:

- AWS Networking and VPC.
- Availability Zones and Subnets.
- EC2 Instance Management.
- Application Load Balancer.
- Auto Scaling.
- Security Groups.
- Health Checks.
- CloudWatch Monitoring.
- High Availability Architecture.

## 14. Cost and Cleanup

AWS resources may incur charges depending on region, instance type, usage, and configuration.

After completing the project, unused resources should be deleted.

Important resources to check during cleanup:

- Auto Scaling Group
- Load Balancer
- Target Group
- EC2 Instances
- Launch Template
- Security Groups
- Internet Gateway
- VPC and Subnets

## 15. Conclusion

This project demonstrates the implementation of an AWS Multi-AZ High Availability Web Hosting Architecture.

It provides practical experience with AWS networking, compute, load balancing, automatic scaling, health checks, and infrastructure monitoring.

The architecture is designed to improve availability and support recovery from individual instance or Availability Zone failures, subject to sufficient remaining capacity.

---

**Project Name:** AWS High Availability – 3 AZ Web Hosting  
**Author:** Manish
**Technology:** AWS, Linux, Apache, HTML, Bash, GitHub