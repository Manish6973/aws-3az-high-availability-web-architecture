# AWS High Availability – 3 AZ Web Hosting Architecture

## 1. Project Overview

This project demonstrates an AWS High Availability Web Hosting Architecture using three Availability Zones (AZs).

The main objective is to host a highly available website that continues to operate even if one EC2 instance or one Availability Zone becomes unavailable.

This architecture uses an Internet-facing Application Load Balancer (ALB), Auto Scaling Group (ASG), and three EC2 instances distributed across three Public Subnets.

## 2. Architecture Components

| AWS Service               |      Configuration   |     Purpose           |
|---------------------------|----------------------|-----------------------|
| Amazon VPC                |        MY_VPC_PRO    | Isolated network      |
| Internet Gateway          |        MY_IGW        | Internet connectivity |
| Availability Zones        |       3 AZs          | High Availability     |
| Public Subnets            |          3           | Host EC2 and ALB      |
| Application Load Balancer |        MY_ALB_PRO    | Distribute traffic    |
| Auto Scaling Group        |       MY_ASG_PRO     | Manage EC2 instances  |
| EC2 Instances             |      3 minimum       |      Host website     |
| Target Group              |       MY-TG-PRO      |  Health monitoringnnn |
| Security Groups           |       ALB-SG, EC2-SG |    Network security   |


## 3. Network Configuration

### VPC Details

- VPC Name: MY_VPC_PRO
- IPv4 CIDR: 192.168.0.0/16

### Public Subnets

| Subnet Name     | Availability Zone | CIDR Block     |
|-----------------|-------------------|----------------|
| Public-Subnet-1 |        AZ-1       | 192.168.1.0/24 |
| Public-Subnet-2 |        AZ-2       | 192.168.2.0/24 |
| Public-Subnet-3 |        AZ-3       | 192.168.3.0/24 |

**Important:** All three subnets are Public Subnets. This project does not use any Private Subnet or NAT Gateway.

## 4. Internet Connectivity

An Internet Gateway (IGW) is attached to the VPC.

The Route Table contains the following route:

- Destination: 0.0.0.0/0
- Target: Internet Gateway (MY_IGW)

All three Public Subnets use this internet route.

EC2 instances need public IPv4 addresses for direct internet connectivity when downloading software packages.

## 5. Application Load Balancer

An Internet-facing Application Load Balancer is deployed across all three Public Subnets.

Configuration:

- Name: MY_ALB_PRO
- Scheme: Internet-facing
- Listener: HTTP (Port 80)
- Target Group: MY-TG-PRO

The ALB distributes incoming user requests across healthy EC2 instances.

## 6. Auto Scaling Group

The Auto Scaling Group manages EC2 instances across three Availability Zones.

Configuration:

- Name: MY_ASG_PRO
- Minimum Capacity:1
- Desired Capacity: 1
- Maximum Capacity: 4
- Subnets: All three Public Subnets

If an EC2 instance becomes unhealthy or is terminated, Auto Scaling can launch a replacement instance to maintain the desired capacity.

## 7. EC2 Web Servers

Three Amazon Linux EC2 instances are deployed across three Availability Zones.

Each EC2 instance runs:

- Apache HTTP Server
- HTML Website
- Automatic installation using User Data

The website displays:

- EC2 Instance ID
- Availability Zone
- Server Status

## 8. Security Configuration

### ALB-SG

- HTTP (80): 0.0.0.0/0
### EC2-SG

- HTTP (80): Source = ALB-SG
- SSH (22): My IP only, if SSH access is required.

EC2 web traffic is accepted only from the Application Load Balancer Security Group.

## 9. Traffic Flow

The application traffic follows this sequence:

1. User opens the website using the ALB DNS name.
2. Internet traffic enters through the Internet Gateway.
3. Application Load Balancer receives the request.
4. ALB checks the health of registered EC2 instances.
5. ALB forwards the request to a healthy EC2 instance.
6. EC2 serves the website to the user.

Traffic Flow:

User → Internet Gateway → Application Load Balancer → EC2 Instances

## 10. High Availability and Failover

This architecture improves application availability through:

- Three Availability Zones.
- Multiple EC2 instances.
- Application Load Balancer health checks.
- Auto Scaling Group instance replacement.
- Distribution of traffic across healthy instances.

If one EC2 instance fails, the ALB can stop sending traffic to that unhealthy instance, while Auto Scaling can replace it.

If an entire Availability Zone becomes unavailable, the remaining healthy instances in other Availability Zones can continue serving traffic, provided sufficient capacity remains.

## 11. Project Testing

The following tests will be performed:

1. Open the website using ALB DNS.
2. Verify all EC2 instances in the Target Group.
3. Check Target Group health status.
4. Terminate one EC2 instance.
5. Verify automatic replacement by ASG.
6. Verify website availability during instance replacement.
7. Monitor EC2 metrics using CloudWatch.

## 12. Expected Result

A working AWS High Availability Web Hosting Architecture with three Availability Zones, three Public Subnets, an Application Load Balancer, and an Auto Scaling Group.

The project demonstrates load balancing, health checks, automatic instance replacement, and multi-AZ deployment.

## 13. Conclusion

This project provides practical experience in AWS networking, EC2, Application Load Balancing, Auto Scaling, Security Groups, and CloudWatch monitoring.

It demonstrates how to build a scalable and resilient web hosting infrastructure on AWS.

---

**Project Name:** AWS High Availability – 3 AZ Web Hosting

**Author:** Manish

**Platform:** Amazon Web Services (AWS)