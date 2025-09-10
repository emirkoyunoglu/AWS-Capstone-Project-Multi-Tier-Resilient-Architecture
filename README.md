# AWS Capstone Project: Multi-Tier Resilient Architecture

## Project Description

This project implements a multi-tier resilient architecture on AWS. It provides a highly available and scalable solution for hosting web applications. The architecture includes a Virtual Private Cloud (VPC), public and private subnets, an Application Load Balancer (ALB), an Auto Scaling Group (ASG), Amazon Elastic File System (EFS), and Amazon Aurora.

## Project Schema

![Project Schema](Capstone_architecture.png)

## Installation Instructions

Follow these steps to deploy the project on AWS:

1.  **Create a VPC:**
    *   Use the provided CloudFormation template (`Task1.yaml`) to create the VPC and network infrastructure.
    *   Upload the template to CloudFormation and create a stack named `VPCStack`.
    *   Accept the default values for all parameters.

2.  **Create an Amazon Aurora Database:**
    *   Create a new DB subnet group in the Amazon RDS console.
    *   Select the `CapstoneProjectVPC` and Availability Zones A and B.
    *   Create a new Aurora database (MySQL compatible) with the following settings:
        *   Master username: `<your_username>`
        *   Master password: `<your_password>`
        *   DB instance class: `db.t3.medium`
        *   Multi-AZ deployment: Yes
        *   VPC: `CapstoneProjectVPC`
        *   DB subnet group: The subnet group created in the previous step
        *   Security group: `RDS Security Group`
        *   Initial database name: `WPDatabase`
        *   DB cluster identifier: `MyDBCluster`
        *   Disable encryption and enhanced monitoring.
        *   Disable auto minor version upgrade and deletion protection.
    *   Note the master username, password, initial database name, and writer endpoint.

3.  **Create an Amazon EFS File System:**
    *   Create a new EFS file system in the Amazon EFS console.
    *   Use the following settings:
        *   Regional availability and durability
        *   General Purpose performance
        *   Bursting throughput
        *   Disable automatic backups and data at rest encryption.
        *   VPC: `CapstoneProjectVPC`
        *   Availability Zones: a and b
        *   Subnet IDs: `AppSubnet1` and `AppSubnet2`
        *   Security group: `EFSMountTargetSecurityGroup`
    *   Note the File System ID.

4.  **Create an Application Load Balancer:**
    *   Create a new target group in the Amazon EC2 console.
    *   Use the following settings:
        *   Target type: Instances
        *   Target group name: `myWPTargetGroup`
        *   VPC: `CapstoneProjectVPC`
        *   Health check path: `/wp-login.php`
        *   Healthy threshold: 2
        *   Unhealthy threshold: 10
        *   Timeout: 50
        *   Interval: 60
    *   Create a new Application Load Balancer in the Amazon EC2 console.
    *   Use the following settings:
        *   Load balancer name: `myWPAppALB`
        *   VPC: `CapstoneProjectVPC`
        *   Subnets: All public subnets
        *   Security group: `AppInstanceSecurityGroup`
        *   Listener: Forward traffic to the target group created in the previous step.
    *   Note the Application Load Balancer DNS name.

5.  **Create a Launch Template:**
    *   Use the provided CloudFormation template (`Task5.yaml`) to create a launch template.
    *   Upload the template to CloudFormation and create a stack named `WPLaunchConfigStack`.
    *   Enter the following parameters:
        *   DB Name: The initial database name from step 2.
        *   Database endpoint: The writer endpoint from step 2.
        *   Database User Name: The master username from step 2.
        *   Database Password: The master password from step 2.
        *   WordPress admin username: `<your_wp_admin_username>`
        *   WordPress admin password: `<your_wp_admin_password>`
        *   WordPress admin email address: A valid email address.
        *   Instance Type: `t2.micro`
        *   ALBDnsName: The Application Load Balancer DNS name from step 4.
        *   LatestAL2023AmiId: Default value.
        *   WPElasticFileSystemID: The EFS File System ID from step 3.

6.  **Create an Auto Scaling Group:**
    *   Create a new Auto Scaling Group in the Amazon EC2 console.
    *   Use the launch template created in the previous step.
    *   Use the following settings:
        *   VPC: `CapstoneProjectVPC`
        *   Subnets: All application subnets
        *   Attach to an existing load balancer: Yes
        *   Target group: The target group created in step 4.
        *   Health check type: ELB
        *   Health check grace period: 300 seconds
        *   Desired capacity: 2
        *   Minimum capacity: 2
        *   Maximum capacity: 4
        *   Scaling policies: Target tracking scaling policy

7.  **Access the WordPress Application:**
    *   Once the Auto Scaling Group has launched the EC2 instances, access the WordPress application using the Application Load Balancer DNS name followed by `/wp-login.php`.
    *   Log in with the username `<your_wp_admin_username>` and password `<your_wp_admin_password>`.