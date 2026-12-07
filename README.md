# Cloud Migration of a Multi-Tier Java Application Using AWS EC2 and Route 53

## Project Overview

This project demonstrates the migration of a traditional on-premises multi-tier Java web application (**VProfile**) to Amazon Web Services (AWS) using Infrastructure as a Service (IaaS) principles.

The objective is to deploy a scalable and secure multi-tier architecture on AWS by leveraging Amazon VPC, EC2, Security Groups, and Route 53 for private DNS-based service discovery.

The application is deployed across multiple Linux instances, with each component running independently. Automated Bash provisioning scripts are used to configure the infrastructure and application services during instance initialization.

The migration maintains the existing application architecture without requiring changes to the application source code.

## Project Objectives

- Migrate a traditional multi-tier Java application to AWS.
- Design a custom and isolated AWS networking environment.
- Implement network segmentation using public and private subnets.
- Apply least-privilege security policies using AWS Security Groups.
- Provision and configure EC2 instances running RHEL and Ubuntu.
- Automate service installation and configuration using Bash scripts and EC2 User Data.
- Implement internal service discovery using Route 53 Private Hosted Zones.
- Configure Nginx as a reverse proxy for the Apache Tomcat application server.
- Establish secure communication between application and backend services.

## Architecture

The infrastructure consists of five EC2 instances distributed across three application tiers.

### Application Architecture

```text
                    Internet
                       |
                       |
                Internet Gateway
                       |
                 Public Subnet
                 10.0.1.0/24
                       |
                  [ web01 ]
                  Ubuntu Linux
                     Nginx
                  Port 80
                       |
                       | HTTP
                       |
                 Private Subnet
                 10.0.2.0/24
                       |
                  [ app01 ]
                  Ubuntu Linux
                  Apache Tomcat
                    Port 8080
                       |
          +------------+------------+
          |            |            |
          |            |            |
       [ db01 ]    [ mc01 ]     [ rmq01 ]
       RHEL         RHEL         RHEL
       MariaDB     Memcached     RabbitMQ
       3306        11211         5672
```

### Infrastructure Components

| Component | Hostname | Operating System | Service |
|---|---|---|---|
| Database | db01 | RHEL | MariaDB |
| Cache | mc01 | RHEL | Memcached |
| Message Broker | rmq01 | RHEL | RabbitMQ |
| Application | app01 | Ubuntu | Apache Tomcat |
| Web Server | web01 | Ubuntu | Nginx |

## Technologies & Tools

| Category | Technologies |
|---|---|
| Cloud Provider | Amazon Web Services (AWS) |
| Networking | Amazon VPC, Subnets, Internet Gateway, NAT Gateway |
| Compute | Amazon EC2 |
| Security | AWS Security Groups, SSH |
| DNS & Service Discovery | Amazon Route 53 |
| Operating Systems | Red Hat Enterprise Linux, Ubuntu |
| Application Server | Java, Apache Tomcat |
| Web Server | Nginx |
| Database | MariaDB |
| Caching | Memcached |
| Message Broker | RabbitMQ |
| Automation | Bash Shell Scripting, EC2 User Data |
| Version Control | Git, GitHub |

## AWS Infrastructure Design

### 1. Amazon VPC

A custom VPC is created to provide an isolated networking environment.

**VPC Configuration**

- VPC Name: `project-vpc`
- CIDR Block: `10.0.0.0/16`
- DNS Resolution: Enabled
- DNS Hostnames: Enabled

**Subnet Configuration**

| Subnet | CIDR | Purpose |
|---|---|---|
| Public Subnet | 10.0.1.0/24 | Nginx Web Server |
| Private Subnet | 10.0.2.0/24 | Application and Backend Services |

**Network Components**

- Internet Gateway attached to the VPC.
- Public route table configured with `0.0.0.0/0` pointing to the Internet Gateway.
- NAT Gateway deployed in the public subnet.
- Private route table configured with `0.0.0.0/0` pointing to the NAT Gateway.

The NAT Gateway allows private instances to access external resources for package installation and software updates without exposing them directly to the internet.

### 2. Security Groups

Security Groups are configured to enforce network isolation and least-privilege access.

| Security Group | Port | Source | Purpose |
|---|---|---|---|
| Web-SG | 80 | 0.0.0.0/0 | HTTP traffic |
| App-SG | 8080 | Web-SG | Tomcat access |
| Backend-SG | 3306 | App-SG | MariaDB |
| Backend-SG | 11211 | App-SG | Memcached |
| Backend-SG | 5672 | App-SG | RabbitMQ |
| SSH Access | 22 | Administrator IP | Administrative access |

Security Group references are used instead of hardcoded instance IP addresses wherever possible.

SSH access is restricted to authorized administrative sources.

### 3. Amazon EC2

Five EC2 instances are provisioned to host the different application components.

| Instance | Tier | OS | Service |
|---|---|---|---|
| db01 | Backend | RHEL | MariaDB |
| mc01 | Backend | RHEL | Memcached |
| rmq01 | Backend | RHEL | RabbitMQ |
| app01 | Application | Ubuntu | Tomcat |
| web01 | Web | Ubuntu | Nginx |

An Elastic IP is associated with the public web server to provide a consistent public endpoint.

Consistent resource tagging is applied:

- Name
- Project
- Tier
- Environment

## Automated Provisioning

Bash provisioning scripts are used to automate the installation and configuration of all infrastructure components.

Each script is passed to its corresponding EC2 instance through EC2 User Data.

### Provisioning Scripts

| Script | Purpose |
|---|---|
| `mariadb.sh` | Install and configure MariaDB |
| `memcached.sh` | Install and configure Memcached |
| `rabbitmq.sh` | Install and configure RabbitMQ |
| `tomcat.sh` | Install Java and configure Apache Tomcat |
| `nginx.sh` | Install Nginx and configure reverse proxy |

The scripts are adapted to the target operating systems:

- RHEL: `dnf` package manager.
- Ubuntu: `apt` package manager.

### Deployment Order

The infrastructure is deployed in dependency order:

**Phase 1 – Backend Services**

1. Launch db01 and configure MariaDB.
2. Launch mc01 and configure Memcached.
3. Launch rmq01 and configure RabbitMQ.

**Phase 2 – Application Tier**

4. Launch app01.
5. Install Java and Apache Tomcat.
6. Configure application backend connections.

**Phase 3 – Web Tier**

7. Launch web01.
8. Install and configure Nginx.
9. Configure Nginx reverse proxy.

### Provisioning Verification

EC2 User Data execution is verified using:

```bash
sudo cat /var/log/cloud-init-output.log
```

Check service status:

```bash
sudo systemctl status mariadb
sudo systemctl status memcached
sudo systemctl status rabbitmq-server
sudo systemctl status tomcat
sudo systemctl status nginx
```

## Route 53 – Private DNS & Service Discovery

Amazon Route 53 is used to establish internal DNS resolution between application components.

A Private Hosted Zone is created:

```text
vprofile.in
```

The hosted zone is associated with the custom VPC.

### DNS Records

| DNS Record | Target |
|---|---|
| db01.vprofile.in | MariaDB Private IP |
| mc01.vprofile.in | Memcached Private IP |
| rmq01.vprofile.in | RabbitMQ Private IP |
| app01.vprofile.in | Tomcat Private IP |

The application uses private DNS names instead of hardcoded IP addresses for backend communication.

### DNS Validation

From app01, execute:

```bash
nslookup db01.vprofile.in
nslookup mc01.vprofile.in
nslookup rmq01.vprofile.in
```

Alternatively:

```bash
dig db01.vprofile.in
```

Successful DNS resolution confirms internal service discovery.

Validate the Nginx configuration:

```bash
sudo nginx -t
```

Restart Nginx:

```bash
sudo systemctl restart nginx
sudo systemctl enable nginx
```

## Application Deployment & Validation

After configuring all infrastructure components, the application is validated through the public endpoint.

### Infrastructure Validation

- Verify all five EC2 instances are running.
- Verify EC2 status checks.
- Confirm public and private subnet configurations.
- Validate Security Group rules.
- Verify NAT Gateway connectivity from private instances.

### Service Validation

Check backend service availability:

```bash
nc -zv db01.vprofile.in 3306
nc -zv mc01.vprofile.in 11211
nc -zv rmq01.vprofile.in 5672
```

Check Tomcat:

```bash
curl http://app01.vprofile.in:8080
```

Check Nginx:

```bash
curl http://localhost
```


