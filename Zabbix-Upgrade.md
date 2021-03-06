# Ubuntu Setup
Follow guide to join Ubuntu to AD.

# Install Docker and Docker Compose
Use official instructions

# Git
Pull zabbix-docker repository
```
git clone https://github.com/Dulkeith/zabbix-docker.git /srv/zabbix-docker
cd /srv/zabbix-docker/
```
Edit environment file
```
cp example.env .env
vi .env
```
Editor monitor config
```
vi /srv/zabbix-docker/zabbix-tools/config.json
```

# Dump old database

```
mysqldump -u root -p zabbix > ~/2import.sql
```