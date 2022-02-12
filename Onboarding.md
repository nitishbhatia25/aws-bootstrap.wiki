Welcome to the aws-bootstrap wiki!

Onboarding Wiki:

Nitish AWS Login details:
Administrator login link:
https://805402123321.signin.aws.amazon.com/console
User: Administrator

# Run the code locally:
1. Clone this repo:
   https://github.com/nitishbhatia25/aws-bootstrap.git
2. Run postgres as docker container on your local machine.
  - Download docker on your machine.
  - On terminal run these commands:
       This below will download postgres image if not present locally.
    a. docker run -p 5432:5432 --name pg postgres
       This below will download postgres admin image which is like a web server.
    b. docker run -p 5555:80 --name pgadmin -e PGADMIN_DEFAULT_EMAIL="nitish" -e PGADMIN_DEFAULT_PASSWORD="password" dpage/pgadmin4
       Go to web browser: localhost:5555 and enter the email password in -e tag of above command to connect to postgres db from pgAdmin web browser. youtube link: https://www.youtube.com/watch?v=5QNL7_i-ay8&ab_channel=HusseinNasser

3. Local DB connection info:
{
  "user": "postgres",
  "password": "password",
  "host": "localhost",
  "port": 5432,
  "database": "postgres",
  "max": 20,
  "connectionTimeoutMillis": 0,
  "idleTimeoutMillis": 0
}

# Run the code in AWS
1. configure aws locally 
  aws configure --profile<profile_name>
  AWS Access Key ID [None]: <access_key_id> from aws
  AWS Secret Access Key [None]: <secret access key>
  Default region name [None]: us-east-1
  Default output format [None]: json

2. Now run 
./deploy-infra.sh
This will create AWS resources in AWS account via cloud formation templates in code

       



