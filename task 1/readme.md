# TASK 1: Web Application Deployment with Amazon RDS

## AWS Cloud Deployment Project

![AWS]
![EC2]
![RDS]
![MySQL]
![AmazonLinux]
![Nginx]

## 1. Project Overview

This project demonstrates the deployment of a web application using Amazon EC2 and Amazon RDS.

The web application is hosted on an amazon linux EC2 instance in a public subnet, while the MySQL database is hosted on Amazon RDS in private subnets.

The database is not publicly accessible and allows connections only from the EC2 instance through its security group.

### Business Scenario

A company wants to host its web application on an Amazon EC2 instance and store customer information in Amazon RDS.

The application must be publicly accessible, while the database must remain private and accept connections only from the application server.

## 2. AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Create isolated network |
| Public Subnet | Host the web server |
| Private Subnets | Host RDS database networking |
| Internet Gateway | Provide internet connectivity |
| Route Table | Manage network traffic |
| Amazon EC2 | Host the web application |
| Amazon RDS | Host MySQL database |
| Security Groups | Control inbound and outbound traffic |
| Amazon linux | EC2 operating system |
| Nginx | Web server |
| MySQL | Database management |

## 3. Architecture Diagram

```mermaid
flowchart TB
    U[Internet User]
    IGW[Internet Gateway]

    subgraph VPC["AWS VPC - 10.0.0.0/16"]
        subgraph PUBLIC["Public Subnet - 10.0.1.0/24"]
            EC2["Amazon linux EC2 Instance"]
            Nginx["Apache Web Server"]
        end

        subgraph PRIVATE1["Private Subnet - 10.0.2.0/24"]
            RDS["Amazon RDS MySQL"]
        end

        subgraph PRIVATE2["Private Subnet - 10.0.3.0/24"]
            AZ["Second Availability Zone"]
        end
    end

    U --> IGW
    IGW --> EC2
    EC2 --> NGINX
    EC2 -->|MySQL TCP 3306| RDS
```

## 4. Network Configuration

### VPC Configuration

| Configuration | Value |
|---|---|
| VPC Name | Task1-VPC |
| IPv4 CIDR | 10.0.0.0/16 |

### Subnet Configuration

| Subnet Name | CIDR Block | Type |
|---|---|---|
| Public-Subnet | 10.0.1.0/24 | Public |
| Private-Subnet-1 | 10.0.2.0/24 | Private |
| Private-Subnet-2 | 10.0.3.0/24 | Private |

The two private subnets must be located in different Availability Zones and are used by the RDS DB subnet group.

### Internet Gateway

- Create an Internet Gateway.
- Attach it to Task1-VPC.
- Configure the public route table.

Public route table:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | Internet Gateway |

Associate the public subnet with this route table.

## 5. EC2 Configuration

### Instance Details

| Configuration | Value |
|---|---|
| Service | Amazon EC2 |
| Operating System | Amazon Linux |
| Subnet | Public-Subnet |
| Instance Type | t2.micro / selected instance type |
| Public IP | Enabled |
| Web Server | Nginx |

### Install Apache

Connect to the EC2 instance using SSH.

Update packages:

```bash
sudo yum update
```

Install Nginx:

```bash
sudo yum install apache2 -y
```

Start Nginx:

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

Check Nginx status:

```bash
sudo systemctl status nginx
```

### Configure Security Group

Allow the following inbound traffic:

| Type | Port | Source |
|---|---|---|
| SSH | 22 | Your IP address |
| HTTP | 80 | 0.0.0.0/0 |

### Create Customized Web Page

Open the Nginx default web directory:

```bash
cd /usr/share/nginx/html/
```

Create the HTML page:

```bash
sudo nano register.html
```

Add the following HTML:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Participant Registration</title>
</head>
<body>

<h2>Competition Registration</h2>

<form action="register.php" method="POST">

    <label>Participant Name:</label>
    <input type="text" name="participant_name" required>
    <br><br>

    <label>Email:</label>
    <input type="email" name="email" required>
    <br><br>

    <label>Password:</label>
    <input type="password" name="password" required>
    <br><br>

    <label>Competition ID:</label>
    <input type="text" name="competition_id" required>
    <br><br>

    <button type="submit">Register</button>

</form>

<p>Already registered? <a href="login.html">Login</a></p>

</body>
</html>

Replace YOUR_NAME and YOUR_COMPETITION_ID with your actual details.

Access the website:

```text
http://YOUR_EC2_PUBLIC_IP
```

## 6. Amazon RDS Configuration

### Database Configuration

| Configuration | Value |
|---|---|
| Service | Amazon RDS |
| Engine | MySQL |
| Database Name | company_db |
| Public Access | No |
| DB Subnet Group | Private DB Subnet Group |
| Port | 3306 |

### DB Subnet Group

Create an RDS DB subnet group.

Add the following private subnets:

- Private-Subnet-1: 10.0.2.0/24
- Private-Subnet-2: 10.0.3.0/24

Ensure the subnets belong to different Availability Zones.

### RDS Security Group

Create a security group for RDS.

Inbound rule:

| Type | Protocol | Port | Source |
|---|---|---|---|
| MySQL/Aurora | TCP | 3306 | EC2 Security Group |

Important: Do not allow MySQL port 3306 from 0.0.0.0/0.

## 7. Connect EC2 to Amazon RDS

Install the MySQL client on Amazon Linux:

```bash
sudo yum update
sudo yum install mariadb105-server -y
```

Connect to RDS:

```bash
sudo mysql -u < databaseUserName > -p -h < endpoint of RDS > 
```

Enter the database password when prompted.

## 8. Database and Table Creation

Create the database:

```sql
CREATE DATABASE company_db;
```

Select the database:

```sql
USE company_db;
```

Create the customers table:

```sql
CREATE TABLE customers (
    customer_id INT AUTO_INCREMENT PRIMARY KEY,
    customer_name VARCHAR(100),
    email VARCHAR(100),
    city VARCHAR(50)
);
```

### Insert Customer Records

```sql
INSERT INTO customers (customer_name, email, city)
VALUES
('Rahul Patil', 'rahul@gmail.com', 'Kolhapur'),
('Amit Sharma', 'amit@gmail.com', 'Pune');
```

### Retrieve Customer Records

```sql
SELECT * FROM customers;
```

Expected output:

| customer_id | customer_name | email | city |
|---|---|---|---|
| 1 | Rahul Patil | rahul@gmail.com | Kolhapur |
| 2 | Amit Sharma | amit@gmail.com | Pune |

## 9. Security Implementation

The following security measures were implemented:

1. Created a custom VPC.
2. Hosted EC2 in a public subnet.
3. Hosted RDS using private subnets.
4. Disabled public accessibility for RDS.
5. Allowed HTTP traffic to the web server.
6. Restricted SSH access to the administrator's IP.
7. Allowed RDS MySQL traffic only from the EC2 security group.
8. Kept database credentials out of publicly accessible files.

## 10. Screenshots and Proof of Implementation

### 1. VPC Configuration

![VPC Configuration](images/01-vpc-resource-map.png)

### 2. Subnet groups

![Subnet group](images/07-db-subnet-group.png)

### 3. Internet Gateway/Public Route Table

![Internet Gateway](images/02-route-table.png)

### 4. EC2 Instance

![EC2 Instance](images/03-ec2-instance.png)

### 5. Hosted Web Application

![Website](images/04-register-page.png)

### 6. Amazon RDS Database

![RDS Database](images/08-rds-details.png)

### 7. RDS DB Subnet Group

![DB Subnet Group](images/07-db-subnet-group.png)

### 8. RDS Security Group

![RDS Security Group](images/10-rds-sg-sources.png)

### 9. EC2 to RDS Connection

![Database Connection](images/11-mariadb-session.png)

### 10. SQL Output

![SQL Output](images/06-dashboard-page.png)

## 11. Final Validation Checklist

- [ ] Custom VPC created successfully.
- [ ] Public subnet created.
- [ ] Two private subnets created in different Availability Zones.
- [ ] Internet Gateway attached.
- [ ] Public route table configured.
- [ ] Amazon Linux EC2 instance launched.
- [ ] Nginx web server installed.
- [ ] Customized HTML page accessible through public IP.
- [ ] Amazon RDS MySQL database created.
- [ ] RDS DB subnet group configured.
- [ ] RDS public accessibility disabled.
- [ ] RDS security group restricted to EC2 security group.
- [ ] EC2 successfully connected to RDS.
- [ ] company_db database created.
- [ ] customers table created.
- [ ] Two customer records inserted.
- [ ] Customer records retrieved successfully.

## 12. Expected Outcome

The project demonstrates successful deployment of a web application using Amazon EC2 and Amazon RDS.

The web application is accessible over the internet through the EC2 public endpoint, while the database remains private and accepts MySQL connections only from the authorized EC2 security group.

This architecture demonstrates basic AWS networking, compute, database deployment, and cloud security concepts.

## 13. Skills Learned

- AWS VPC and subnet configuration
- Public and private networking
- Internet Gateway and route tables
- Amazon EC2 deployment
- Amazon Linux administration
- Nginx web server configuration
- Amazon RDS MySQL
- DB subnet group configuration
- Security group configuration
- MySQL database operations
- EC2-to-RDS connectivity
- GitHub documentation

---

**Project:** Web Application Deployment with Amazon RDS

Name:- Mallikarjun Patil
