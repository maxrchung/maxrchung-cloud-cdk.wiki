Some notes about the database setup:
* Decided to use the cheapest EC2 instance (t4g.nano) to house all my databases. I weighed some options, but AWS RDS and MongoDB options are too expensive. For future projects, I'm planning to use DynamoDB as that's probably the most cost effective AWS option.
* Some helpful links:
  * https://bobbyhadz.com/blog/aws-cdk-ec2-instance-example
  * https://www.pedroalonso.net/blog/hosting-postgresql-on-a-t4g-graviton2-arm-instance-on-aws-ec2
  * https://blog.logrocket.com/setting-up-a-remote-postgres-database-server-on-ubuntu-18-04
  * https://ljn.io/posts/rotating-database-backups
* Amazon Linux comes with a utility `amazon-linux-extras` that helps install commonly used applications like Postgres
* Need to modify `/var/lib/pgsql/data/postgresql.conf` and `/var/lib/pgsql/data/pg_hba.conf` configuration files
* Going to set up a cron job to create daily database compressed dumps that go to an S3 bucket. The S3 bucket will have a lifecycle policy to remove files after 35 days.