# AWS CloudFormation Lab – VPC & S3 Infrastructure

## 📌 Overview
This repository demonstrates how to provision AWS infrastructure using **AWS CloudFormation** and **YAML templates**.  
The lab focuses on building a custom **VPC networking environment** and an **S3 bucket** using Infrastructure as Code (IaC), then validating the deployment through the AWS Management Console.

This project highlights hands-on experience with AWS-native automation and declarative infrastructure design.

---

## 🛠️ Tools & Services Used
- AWS CloudFormation
- AWS EC2 (VPC, Subnets, Route Tables, Internet Gateway)
- AWS S3
- YAML
- AWS Management Console
- Visual Studio Code
- Git & GitHub

---

## 🧱 Infrastructure Components

### VPC Stack
The CloudFormation VPC template provisions:

- Custom VPC (`172.16.0.0/16`)
- Public Subnets (across multiple Availability Zones)
- Private App Subnets
- Private Data Subnets
- Internet Gateway
- Route Tables and Routes
- Subnet-to-Route Table Associations
- Resource tagging for clarity and management

### S3 Stack
- S3 bucket provisioned via CloudFormation
- Bucket defined entirely in YAML
- Demonstrates infrastructure consistency and repeatability


