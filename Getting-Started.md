# Introduction
This guide gives the required information to successfully install “Red Cherries Accounting” on a local or a cloud server.

# Software Requirements
## Operating System Requirement

It is possible to use one of the following operating systems. We would recommend the first option since thorough level testing is done on Ubuntu 18.04 LTS.

Ubuntu 18.04 LTS
Red Hat Enterprise Linux (RHEL)  6.6, 6.8
Cent OS 6.5, 6.6, 6.7

## AMP Stack

Following applications are required to be installed on the server which will deploy Red Cherries Accounting. Please follow the following guidelines in order to successfully prepare the server.

Apache 2.2 Version
PHP 5.6 Version
MYSQL 5.5 Version

### Install Apache, PHP and MYSQL individually
To install Apache, PHP and MYSQL, you can also refer online tutorials. Following are few examples.

https://www.howtoforge.com/apache_php_mysql_on_centos_6.5_lamp<br>
https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu

### Install Apache 2.2

Please use the following commands  in order to install Apache, according to the operating system you have selected.

On RHEL/Cent OS

yum install httpd.x86_64  
 
On Ubuntu

apt-get install httpd

Enable mod_rewrite for Apache 2.2
    sudo a2enmod rewrite

In apache2.conf change<br><br>

<Directory /var/www/> <br>
     Options Indexes FollowSymLinks <br>
     AllowOverride None <br>
     Require all granted <br>
</Directory>

to <br>

<Directory /var/www/> <br>
        Options Indexes FollowSymLinks <br>
        AllowOverride All <br>
        Require all granted <br>
</Directory> 

Finally Run:

    sudo service apache2 restart

### Install PHP 5.6

Please use the following commands  in order to install Apache, according to the operating system you have selected.

On RHEL/Cent OS

yum install php

On Ubuntu

    apt-get install php5.6

Additional PHP Extensions Required

PHP ZIP Extension<br>
PHP XML Extension<br>
PHP GD Extension<br>
PHP mbstring Extension<br>
PHP mysqlnd Extension<br>
PHP Imagick Extension<br>
PHP mcrypt Extension<br>

### Install MYSQL 5.5

Please use the following commands  in order to install MYSQL, according to the operating system you have selected.

RHEL/Cent OS 6.x

yum install mysql55­server.x86_64   
 
Ubuntu

apt­-get install mysql­-server 

If the default repositories are not supported to install required version
 
Webtatic EL6 for CentOS/RHEL 6.x
 
rpm ­Uvh  <br>
https://dl.fedoraproject.org/pub/epel/epel­release­latest­6.noarch <br>
.rpm <br>
rpm ­Uvh https://mirror.webtatic.com/yum/el6/latest.rpm  
 
If you already have MySql client or server installed (rpm ­q mysql mysql­server), then you
can upgrade using the following method:
 
yum install mysql.`uname ­i` yum­plugin­replace  <br>
yum replace mysql ­­replace­with mysql55w  
 
“yum install mysql” is only there to make sure yum­plugin­replace can resolve dependencies
correctly if only mysql­server was installed. Otherwise, to install MySql client and server,
then run
 
yum install mysql55w mysql55w­server

Recommended Apache HTTP Server Configurations
Modify Apache configuration for Web server to allow support for ​ .htaccess ​ files. Add
following lines to the Apache configurations, after ​ DocumentRoot ​ declaration line: <br>

<VirtualHost _IP_:80> <br>  
  ServerAdmin webmaster@eerplanner.com <br>  
  DocumentRoot /var/www/html/eerplanner <br>  
  ServerName www.example.com <br>  
 
  <Directory /var/www/html//eerplanner > <br>
    Options FollowSymLinks <br>  
    AllowOverride All <br>  
    Order allow, deny <br>  
    allow from all <br>  
  </Directory> <br>  
</VirtualHost>
 
RedHat/Fedora/CentOS :  ​ /etc/httpd/conf/httpd.conf  
Ubuntu : ​ /etc/apache2/sites­available/000­default.conf ​ .
 
Note : The Above is an example. You may need to alter as per your environment details.

# Install/Upgrade Red Cherries Accounting Software
To fresh install Red Cherries Accounting, please follow below steps.

Download the Red Cherries Accounting ZIP file from the [website](https://redcherriessoft.com/Os_home).
Extract the ZIP file and place it inside htpdoc folder of your web root and rename it (Ex : “rc_accounting”).
Set the required folder permissions (664 is suitable).
Now access your web browser as follows. You will see the install setup screen as shown in Figure 1.

    localhost/rc_accounting

Figure 1
![Install Step 1](https://github.com/gitsampath/rc_accounting.wiki.docs/blob/master/rc_accounting_install_step_1.png)


Accept the license agreement as shown in Figure 2.

Figure 2
![Install Step 2](https://github.com/gitsampath/rc_accounting.wiki.docs/blob/master/rc_accounting_install_step_2.png)


Specify database connection details as shown in Figure 3.

Figure 3
![Install Step 3](https://github.com/gitsampath/rc_accounting.wiki.docs/blob/master/rc_accounting_install_step_3.png)


Start install/upgrade the system as shown in Figure 4.

Figure 4
![Install Step 4](https://github.com/gitsampath/rc_accounting.wiki.docs/blob/master/rc_accounting_install_step_4.png)
