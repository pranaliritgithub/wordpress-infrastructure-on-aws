#  Wordpress Website Deployment on AWS EC2 (Amazon Linux with Lamp Stack)

## Introduction

This project demonstrate the deployment of a dynamic wordpress website on an AWS EC2 instance using Amazon Linux OS. The setup uses Amazon Linux as the operating system, with Apache as the web server, MySQL as the database, and PHP for server-side scripting to host and run the WordPress application. This architecture enables efficient handling of dynamic content, secure data management, and scalable web hosting. This project provides practical experience in cloud deployment, server configuration, and managing a full-stack web application in a real-world environment.

## Architecture Diagram

![alt text](image.png)

## Step by Step Deployment

Steps:

- Launch EC2 Instance
- Go to AWS Management Console
- Launch a new EC2 instance
- Choose Amazon Linux AMI
- Select instance type (t2.micro - free tier)
- Configure security group:
- Allow HTTP (Port 80)
- Allow SSH (Port 22)
- Launch instance and download key pair


### 1. Launch EC2 Instance

![alt text](<Screenshot (335).png>)

### 2. Connect to EC2 Instance

![alt text](<Screenshot (336).png>)

### 3. Installation of LAMP

- sudo vim lamp.sh

![alt text](<Screenshot (337).png>)

- sudo bash lamp.sh

![alt text](<Screenshot (338).png>)

### 4. Taking URL from Git

- sudo wget <url>

![alt text](<Screenshot (340).png>)

### 5. Decompress the file from git using tar

- sudo tar -xvzf latest.tar.gz

![alt text](image-2.png)

### 6. Installation of php connector

- sudo yum install php8.5-mysqlnd.x86_64 -y

![alt text](<Screenshot (339)-1.png>)

### 7. Creating Database

![alt text](<Screenshot (343).png>)

### 8. Hit on public IP

![alt text](<Screenshot (344).png>)

![alt text](<Screenshot (345).png>)

### 9. Giving permission to apache user as owner

![alt text](image-4.png)

![alt text](<Screenshot (348).png>)

### 10. Login to wordpress

![alt text](<Screenshot (349).png>)

### 11. Acess the wordpress

![alt text](<Screenshot (350).png>)

### 12. Data is stored in database

![alt text](<Screenshot (351).png>)

![alt text](<Screenshot (352).png>)

- And I have successfully deployed a wordpress website !!

## Advantages

- Scalable – Easily increase resources using Amazon EC2
- Cost-Effective – Pay only for what you use on Amazon Web Services
- High Performance – Optimized with Amazon Linux
- Flexible – Full control with LAMP stack
- Secure & Reliable – Built-in AWS security and storage support

## Future Scope

- Auto Scaling – Automatically handle high traffic using AWS scaling features
- Load Balancing – Distribute traffic for better performance
- CI/CD Integration – Automate deployment using Git pipelines
- Advanced Security – Use SSL, IAM roles, and monitoring tools
- Database Upgrade – Move to managed services like Amazon RDS for better performance
- High Availability – Deploy across multiple regions for reliability

## Summary

WordPress deployment on Amazon Web Services Amazon EC2 using the LAMP stack on Amazon Linux provides a scalable, secure, and efficient way to host dynamic websites, while offering hands-on experience in cloud and server management.