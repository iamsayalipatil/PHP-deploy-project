# Hosting a PHP App on AWS EC2 with a LAMP Stack



## Overview

In this project, you'll deploy a PHP web application on an Amazon EC2 instance using a LAMP stack setup, which includes Linux, Apache, MariaDB, and PHP. The EC2 instance runs Amazon Linux, Apache is used to serve web pages, MariaDB manages the database, and PHP handles backend logic and data processing. And hosting a simple signup form application.

## Components Used

1. Amazon EC2 Instance with Amazon Linux OS

2. Apache (httpd) as the web server

3. MariaDB for database management

4. PHP for server-side scripting



## Prerequisites

1. An AWS account that lets you create and manage EC2 instances

2. A .pem file (key pair) to connect securely to your EC2 instance


3. Basic knowledge of Linux commands and how to use SSH

4. A security group that allows these ports:

   * Port 22 – to connect to the server using SSH

   * Port 80 – to view your website in a browser

   * Port 3306 – only needed if you want to access the database from another machine

   * An SSH tool installed on your computer, like Git Bash or Terminal






## Step-by-Step Setup

### Step 1: Launch an EC2 Instance and Connect Securely via SSH

1. Launch Instance 


<p><img src="Images/launch instance.png" alt="Instance"></p>


2. Copy ssh command

 
<p><img src="Images/ssh copy.png" alt="Instance"></p>


3. Paste command in Git bash terminal



<p><img src="Images/bird.png" alt="Instance"></p>






### Step 2: Automating the Installation of the LAMP Stack on an AWS EC2 Instance


1. Create lamp.sh file



   #sudo vim lamp.sh

   #sudo bash lamp.sh

<p><img src="Images/vim bash lamp.png" alt="Instance"></p>

2. Insert the code in it for installing apache, mysql & php

<p><img src="Images/edit vim.png" alt="Instance"></p>

3. Check the status of apache, mysql & php

   #sudo systemctl status httpd mariadb php-fpm


<p><img src="Images/status check.png" alt="Instance"></p>




### Step 3: Change the current directory to the default directory 

    #cd /var/www/html/


<p><img src="Images/cd var www html.png" alt="Instance"></p>





### Step 4: Developing the signup page

1. Create a Signup.html file

   #sudo vim signup.html


<p><img src="Images/vim signup.png" alt="Instance"></p>

2. Insert this Code for Signup.html in it

<p><img src="Images/signup code.png" alt="Instance"></p>





### Step 5: Configure the database (Mariadb)

1. Generate Username and Password

   #sudo mysql

   #alter user root@localhost identified by 'root';

   #exit

 2. Login to mysql(mariadb105-server)  

    #sudo mysql -u root -p

 <p><img src="Images/login to mysql.png" alt="Instance"></p>  

3. Create Database

   * Create database 

     #create database FCT;

   * To see all databases

     #show databases;

   * To use that database

     #use FCT;

<p><img src="Images/create database.png" alt="Instance"></p>  


4. Design a database table based on the signup form

<p><img src="Images/CREATE TABLE user.png" alt="Instance"></p>  


5. Describe the table
   
   #desc users;


<p><img src="Images/desc users.png" alt="Instance"></p>  





### Step 6: Connect the form to the database using submit.php

1. Create a file submit.php
 
   #sudo vim submit.php

<p><img src="Images/vim submit.php.png" alt="Instance"></p>  

2. Insert the Code of Submit.php

<p><img src="Images/code submit.php.png" alt="Instance"></p>  





### Step 7: Install PHP-MySQL Connector

    # sudo yum install php8.4-mysqlnd.x86_64 

<p><img src="Images/install php 8.4 new.png" alt="Instance"></p> 






###  Step 8: Restart the services

     #sudo systemctl restart httpd mariadb php-fpm 


<p><img src="Images/restart.png" alt="Instance"></p> 






### Step 9: Deploy and Test the Signup Form



1. Copy the public IP and Paste the public IP in any browser 


<p><img src="Images/copy pubilc ip.png" alt="Instance"></p> 



2. Signup.html 

<p><img src="Images/signup form.png" alt="Instance"></p> 



3. Submit.php 

<p><img src="Images/submit.php last.png" alt="Instance"></p> 




---
---
---
---






## Summary 

In this project, we implemented a PHP-based signup form on an AWS EC2 instance by setting up a full LAMP stack (Linux, Apache, MariaDB, PHP). The process began with launching and configuring an EC2 instance using Amazon Linux. We then automated the LAMP stack installation through a custom lamp.sh script.

Next, we developed a signup form (signup.html) and linked it to a MariaDB database using a submit.php script, which captured user input and inserted it into the database. To enable PHP to interact with MariaDB, we installed the necessary PHP-MySQL connector. Finally, we deployed the signup form, tested it in a web browser, and confirmed that user data was being successfully saved in the database.

