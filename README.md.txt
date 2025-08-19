*AWS EC2 + RDS Web App (PHP + MariaDB)

This project demonstrates hosting a simple PHP web application on an "AWS EC2 instance" with a backend "RDS MariaDB database"  
It allows users to "add employees" (Name & Address) and view them dynamically from the database.

---

📌 Architecture
-   Amazon EC2 → Hosts the PHP application (Apache + PHP + MYSQL)
-   Amazon RDS (MariaDB) → Stores employee data
-  Security Groups → Allow HTTP (port 80) and MySQL (port 3306)
-  PHP + MYSQL → Connects EC2 and RDS

---
Technologies Used

- AWS EC2(Linux 23 AMI)
- AWS RDS (MariaDB)
- Apache HTTP Server
- PHP
- MYSQL (PHP Extension)


📂 Project Structure

aws-ec2-rds-php-app/
├── src/sample.php # Main PHP application
├── db/schema.sql # Database schema
├── images/output.png # Screenshot of the app
└── README.md # Project documentation

▶️ How to Run

Deploy on AWS

1.Launch an EC2 instance (Amazon Linux 2, t2.micro).

2.Install Apache & PHP:

sudo dnf update -y
sudo dnf install -y httpd php php-mysqlnd mariadb105

3.Start Apache:

sudo systemctl start httpd
sudo systemctl enable httpd

4. Configure Permissions for Apache Web Root

sudo groupadd www
sudo usermod -a -G www ec2-user
sudo chown -R root:www /var/www
sudo chmod 2775 /var/www
find /var/www -type d -exec sudo chmod 2775 {} +
find /var/www -type f -exec sudo chmod 0664 {} +

5.Clone this repo into /var/www/html/

sudo nano /var/www/html/sample.php

6.Create an RDS (MariaDB) instance and update the DB credentials in sample.php.

7.Open the EC2 Public URL in a browser → http://204.236.240.239/sample.php-> The app is live 🎉.

##Demo Output

Here is a screenshot of the application running on EC2 with RDS:

[App Screenshot](images/output.png)


