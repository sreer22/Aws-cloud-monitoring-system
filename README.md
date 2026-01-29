# Aws-cloud-monitoring-system

# 🚀 Cloud-Based Distributed Infrastructure Monitoring & Log Management System on AWS

This project demonstrates the design and implementation of a high-availability cloud infrastructure monitoring and centralized logging system using Amazon Web Services (AWS). It simulates a real-world production architecture with load balancing, monitoring dashboards, and automated log storage.

# 📌 Project Overview

Modern cloud environments require continuous monitoring, intelligent traffic distribution, and automated logging. This project integrates multiple AWS services to build a scalable, observable, and fault-tolerant cloud system.

=> The system includes:

¤ Load-balanced web servers

¤ Infrastructure monitoring using Prometheus & Grafana

¤ Automated log collection using AWS Lambda

¤ Centralized log storage in Amazon S3

## 🏗️ Architecture Diagram

# 🧩 AWS Services Used
Service -> Purpose
1. VPC ->Isolated cloud network
2. Subnets	-> Network segmentation
3. Route Tables	-> Traffic routing
4. Security Groups	-> Firewall rules
5. EC2	-> Web & Monitoring servers
6. Apache	->Web server software
7. Application Load Balancer	->Traffic distribution
8. Prometheus	->Metrics collection
9. Grafana	-> Metrics visualization
10. AWS Lambda	-> Automated log processing
11. Amazon S3	-> Centralized log storage

# ⚙️ System Workflow

1.Users access the application via the Application Load Balancer

2.Traffic is distributed between two EC2 Apache web servers

3.Each server responds with its private IP (for load balancing proof)

4.Prometheus collects server metrics

4.Grafana displays performance dashboards

6.AWS Lambda collects logs every 5 minutes

7.Logs are stored in Amazon S3 with timestamps

# 🎯 Key Features

✔ High Availability using Load Balancer
✔ Real-Time Infrastructure Monitoring
✔ Centralized Log Storage
✔ Serverless Log Automation
✔ Fault-Tolerant Cloud Architecture

# 📊 Monitoring Dashboard

Grafana provides visual dashboards for:

¤ CPU Usage

¤ Memory Utilization

¤ Network Activity

¤ Server Health

# 🗂️ Log Management

AWS Lambda automatically collects logs and stores them in Amazon S3. Each log file includes:

¤ Timestamp

¤ Server details

¤ Activity information

This enables historical log tracking and troubleshooting.

# 🔒 Security Measures

1.VPC Network Isolation

2.Security Group Firewall Rules

3.Controlled SSH & HTTP Access

4.IAM Roles for Lambda Permissions

# 🚀 Future Enhancements

1. Auto Scaling Groups

2. CloudWatch Alerts

3. SNS Notification System

4. Advanced Log Analysis with ElasticSearch

5. Multi-Region Deployment

# 👨‍💻 Team Contribution
Team Member	-> Responsibility
Member 1	-> VPC, Subnets, EC2, Apache Setup
Member 2	-> Load Balancer & Network Testing
Member 3	-> Prometheus & Grafana Monitoring
Member 4	-> Lambda Automation & S3 Logging

# 📚 Learning Outcomes

Through this project, we gained hands-on experience in:

1. AWS Cloud Networking

2. High Availability Architecture

3. Monitoring & Observability

4. Serverless Computing

5. Log Management Systems
