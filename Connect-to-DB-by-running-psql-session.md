# Connect to postgres db via psql session

Connect to ec2 instance from inside AWS
inside check if psql is installed or not using this command:
psql --version

If psql is not intalled then install psql using this yum command:
sudo yum install -y postgresql-libs postgresql

To connect to db use this command to start pqsl session:

## DB running on AWS
psql -h database-instance-1.c1cdckzqi1yl.us-east-2.rds.amazonaws.com -p 5432 -U postgres -W awsbootstrapstagedb

<password> to be entered for database which is not maintained here in wiki as this data is on cloud

## DB running on local machine
If psql not installed on mac
then do
brew install postgresql

psql -h localhost -p 5432 -U postgres -W postgres
password is password for local db

Now run all the sql commands you want to run.

To exit out of psql session use this: \q