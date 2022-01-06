Postgres
* Links:
  * https://bobbyhadz.com/blog/aws-cdk-ec2-instance-example
  * https://www.pedroalonso.net/blog/hosting-postgresql-on-a-t4g-graviton2-arm-instance-on-aws-ec2
  * https://blog.logrocket.com/setting-up-a-remote-postgres-database-server-on-ubuntu-18-04
  * https://ljn.io/posts/rotating-database-backups
* Decided to use the cheapest EC2 instance `t4g.nano` to house all my databases. AWS RDS and MongoDB options are too expensive for me. For future projects, I'm planning to use DynamoDB as that's probably the most cost effective.
* I'm not too familiar with VPCs, but I believe using a NAT gateway for private subnets costs money, so I configured everything to just be public.
* Amazon Linux comes with a utility `amazon-linux-extras` that helps install commonly used applications like Postgres.
* Needed to modify `/var/lib/pgsql/data/postgresql.conf` and `/var/lib/pgsql/data/pg_hba.conf` configuration files.
* Going to set up a daily cron job to upload compressed database dumps into an S3 bucket. The S3 bucket will have a lifecycle policy to remove files after 35 days.

Mongo
* Links
  * https://docs.mongodb.com/v4.2/tutorial/install-mongodb-on-amazon/
  * https://www.digitalocean.com/community/tutorials/how-to-secure-mongodb-on-ubuntu-18-04
* There's something messed up with Mongo 4.4 aarch64 and onward. There's a dependency for mongodb-database-tools, but I don't know how to set to add this package with yum. My solution for now is just to use Mongo 4.2.
* Need to do this step to set mongod as owner of sock file: https://askubuntu.com/a/1103513