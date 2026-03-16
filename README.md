# Zabbix Monitoring System Deployment

## Overview
This project demonstrates the deployment and configuration of the Zabbix monitoring system on Arch Linux.

The system was installed using PostgreSQL as a backend database and Apache with PHP for the web interface.

## Technologies Used
- Arch Linux  
- Zabbix Server  
- Zabbix Agent  
- PostgreSQL  
- Apache  
- PHP  

## Architecture
Zabbix Agent → Zabbix Server → PostgreSQL  
User → Apache → Zabbix Web Interface  

## Installation Steps

### 1. Install PostgreSQL
sudo pacman -S postgresql

### 2. Initialize Database
sudo -iu postgres initdb -D /var/lib/postgres/data  
sudo systemctl enable --now postgresql  

### 3. Create Database
sudo -iu postgres  
psql  

CREATE DATABASE zabbix;  
CREATE USER zabbix WITH ENCRYPTED PASSWORD 'StrongPassHere';  
GRANT ALL PRIVILEGES ON DATABASE zabbix TO zabbix;  

### 4. Install Zabbix
sudo pacman -S zabbix-server-pgsql zabbix-agent zabbix-frontend-php  

### 5. Import Database Schema
zcat /usr/share/zabbix-server/database/postgresql/schema.sql.gz | psql -U zabbix -d zabbix  

### 6. Configure Zabbix Server
Edit:

/etc/zabbix/zabbix_server.conf  

DBHost=localhost  
DBName=zabbix  
DBUser=zabbix  
DBPassword=StrongPassHere  

### 7. Configure PHP
Edit:

/etc/php/php.ini  

date.timezone = Asia/Almaty  

### 8. Start Services
sudo systemctl enable --now zabbix-server  
sudo systemctl enable --now zabbix-agent  
sudo systemctl enable --now httpd  

## Result
Zabbix server successfully deployed and monitoring host metrics via Zabbix Agent.
