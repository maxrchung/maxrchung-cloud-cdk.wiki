## General
* Decided to use the cheapest EC2 instance `t4g.nano` to house all my databases. AWS RDS and MongoDB options are too expensive for me. For future projects, I'm planning to use DynamoDB as that's probably the most cost effective.
* I'm not too familiar with VPCs, but I believe using a NAT gateway for private subnets costs money, so I configured everything to just be public.

## Links
  * https://bobbyhadz.com/blog/aws-cdk-ec2-instance-example
  * https://www.pedroalonso.net/blog/hosting-postgresql-on-a-t4g-graviton2-arm-instance-on-aws-ec2
  * https://blog.logrocket.com/setting-up-a-remote-postgres-database-server-on-ubuntu-18-04
  * https://ljn.io/posts/rotating-database-backups
  * https://docs.mongodb.com/v4.2/tutorial/install-mongodb-on-amazon/
  * https://www.digitalocean.com/community/tutorials/how-to-secure-mongodb-on-ubuntu-18-04

## Postgres
* Amazon Linux comes with a utility `amazon-linux-extras` that helps install commonly used applications like Postgres.
* Needed to modify `/var/lib/pgsql/data/postgresql.conf` and `/var/lib/pgsql/data/pg_hba.conf` configuration files.

```bash
# Install Postgres
sudo yum update
sudo amazon-linux-extras enable postgresql12
sudo yum install postgresql-server postgresql-devel
sudo /usr/bin/postgresql-setup --initdb
sudo systemctl enable postgresql
sudo systemctl start postgresql
sudo systemctl status postgresql

# Create Postgres user
sudo su - postgres
createuser --interactive --pwprompt
user: maxrchung
password: xxx
enter again: xxx
superuser: y

# Create Postgres databases
createdb -O maxrchung maxrchung-rails
createdb -O maxrchung functional-vote
Ctrl+D

# Edit Postgres configurations
sudo nano /var/lib/pgsql/data/pg_hba.conf

# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     md5
# IPv4 local connections:
host    all             all             0.0.0.0/0               md5
# IPv6 local connections:
host    all             all             ::1/128                 md5  
# Allow replication connections from localhost, by a user with the
# replication privilege.
local   replication     all                                     md5 
host    replication     all             127.0.0.1/32            md5  
host    replication     all             ::1/128                 md5

sudo nano /var/lib/pgsql/data/postgresql.conf

# - Connection Settings -

listen_addresses = '*'                  # what IP address(es) to listen on;
                                        # comma-separated list of addresses;
                                        # defaults to 'localhost'; use '*' for all
                                        # (change requires restart)
#port = 5432                            # (change requires restart)

sudo systemctl restart postgresql
```

## Mongo
* There's something messed up with Mongo 4.4 aarch64 and onward. There's a dependency for mongodb-database-tools, but I don't know how to set to add this package with yum. My solution for now is just to use Mongo 4.2.
* Need to do this step to set mongod as owner of sock file: https://askubuntu.com/a/1103513

```bash
# Update yum with mongo repo, note aarch64
sudo nano /etc/yum.repos.d/mongodb-org-4.2.repo

[mongodb-org-4.2]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/amazon/2/mongodb-org/4.2/aarch64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc

sudo yum install -y mongodb-org-4.2

# Create Mongo user https://askubuntu.com/a/1103513
sudo chown -R mongod:mongod /var/lib/mongo
sudo chown mongod:mongod /tmp/mongodb-27017.sock
sudo systemctl start mongod

# Edit Mongo configuration
sudo nano /etc/mongod.conf

# network interfaces
net:
  port: 27017
  bindIp: 0.0.0.0

security:
  authorization: "enabled"

sudo systemctl restart mongod
sudo systemctl status mongod

# Sample Mongo commands
mongo
show dbs
use admin
db.createUser({
  user: "maxrchung",
  pwd: "password",
  roles: [ { role: "userAdminAnyDatabase", db: "admin" }, "readWriteAnyDatabase" ]
})
Ctrl+C
```

## Backup
* See scripts in https://github.com/maxrchung/database-scripts
* Saves backup to S3 location
* S3 location has a 35 day retention policy

```bash
# Backup databases
sudo mkdir /var/git
sudo chown -R ec2-user:ec2-user /var/git
sudo git clone https://github.com/maxrchung/database-scripts.git /var/git/database-scripts

sudo yum install git

sudo chmod +x /var/git/database-scripts/*
sudo nano /etc/cron.daily/backup-maxrchung-rails.sh

#!/bin/bash
cd /var/git/database-scripts
./backup-postgres.sh -u xxx -p xxx -d xxx

sudo nano /etc/cron.daily/backup-thrustin.sh

#!/bin/bash
cd /var/git/database-scripts
./backup-mongo.sh -u xxx -password xxx -d xxx

sudo nano /etc/cron.daily/backup-functional-vote.sh

#!/bin/bash
cd /var/git/database-scripts
./backup-postgres.sh -u xxx -p xxx -d xxx

sudo chmod +x /etc/cron.daily/backup*

# Restore databases
aws configure

aws s3 cp s3://maxrchung-database-backup/functional-vote/xxx.dump.bz2 /var/git/functional-vote.dump.bz2
bzip2 -d functional-vote.dump.bz2
psql -U maxrchung -d functional-vote < functional-vote.dump

aws s3 cp s3://maxrchung-database-backup/maxrchung-rails/xxx.dump.bz2 /var/git/maxrchung-rails.dump.bz2
bzip2 -d maxrchung-rails.dump.bz2
psql -U maxrchung-d maxrchung-rails < maxrchung-rails.dump

aws s3 cp s3://maxrchung-database-backup/thrustin/xxx.dump.bz2 /var/git/thrustin.dump.bz2
bzip2 -d thrustin.dump.bz2
mongorestore -d thrustin -u maxrchung -p xxx --authenticationDatabase=admin --archive=thrustin.dump
```

## NGINX

- All of my server-side applications are running as Docker containers. Originally, I used Fargate with Application Load Balancer to run these applications, but this was too costly, running me almost $30 a month. Application Load Balancer by itself was something like $18 per month. I was able to drop this cost significantly by running my own NGINX reverse proxy and directing traffic to Fargate tasks using service discovery.

```bash
sudo amazon-linux-extras install nginx1
sudo systemctl status nginx
sudo systemctl start nginx
# Start NGINX on boot
sudo systemctl enable nginx

# Hard link nginx.conf so we can check this into source code
ln /etc/nginx/nginx.conf /var/git/database-scripts/nginx.conf

# https://aws.amazon.com/premiumsupport/knowledge-center/ec2-memory-swap-file/
sudo amazon-linux-extras install epel
# Add swap file, seems like I run out of memory when trying to install certbot
# This guide uses 4GB, but I limited myself to just 1GB
# https://aws.amazon.com/premiumsupport/knowledge-center/ec2-memory-swap-file/
sudo dd if=/dev/zero of=/swapfile bs=128M count=4
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
sudo swapon -s

sudo yum install certbot-nginx
sudo certbot --nginx

# Note that certbot nginx plugin doesn't support verification for wildcard certificates
# Wildcard certificates can only be verified with DNS verification
sudo yum install certbot-dns-route53
sudo certbot certonly --dns-route53

# Then certs have to be loaded and configured with nginx.conf
# NGINX configuration is source controlled in database-scripts (probably should change this name at some point) repository
sudo ln -fs /var/git/database-scripts/nginx.conf /etc/nginx/nginx.conf
# Note you may have to restart NGINX manually to pick up new service discovery DNS record changes,
# there's likely some caching going on that can cause some problems
```