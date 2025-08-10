# AmazonPOCs

## Overview

AmazonPOCs is an integration project for showcasing how some of AWS resources integrate with .NET and C#. Leveraging AWS SDK for .NET, we can interoperate with AWS resources using C# programming.  This project serves as an integration sandbox for my C# developers interested in:
1) learning about AWS resources and their integrations using .NET
2) provisioning the AWS infrastructure for those resources using Terraform

## Documentation

[AWS infrastructure using Terraform](https://developer.hashicorp.com/terraform/tutorials/aws-get-started)

[AWS SDK for .NET](https://docs.aws.amazon.com/sdk-for-net/v3/developer-guide/net-dg-config.html)

[Terraform Version Manager](https://github.com/tfutils/tfenv)

## Prerequisites   
1. Create AWS account
2. Create AWS IAM User
3. Install AWS CLI - `brew install awscli`
4. Create AWS User Profile - `aws configure --profile dev-admin`



## Resources

### AWS AppConfig
#### Use Case: *Create and manage feature flags that configure the runtime functionality of your application, Enable/Disable features safely.*


#### Functionality:

---

### AWS S3
#### Use Case: *Storing blobs and unstructured documents*
#### API Methods:
`create_bucket()`	*Create a new S3 bucket*

`list_buckets()`	*List all your buckets*

`delete_bucket()`	*Delete a bucket*

put_bucket_policy()	Add or update a bucket policy

get_bucket_policy()	Retrieve a bucket policy

delete_bucket_policy()	Delete the bucket policy

put_bucket_acl()	Set permissions (ACLs) for a bucket

put_bucket_versioning()	Enable/disable versioning

---

### AWS EC2
#### Use Case:
#### Functionality:
Launch new instances (virtual machines)
Start/Stop/Reboot/Terminate instances
Create and manage security groups
Attach/Detach EBS volumes
Manage key pairs

---

### Amazon DynamoDB
#### Use Case:
#### Functionality:

---

### AWS Lambda
#### Use Case:
#### Functionality:

---

### Amazon RDS
#### Use Case:
#### Functionality:

---

### Amazon SNS
#### Use Case:
#### Functionality:

---

### Amazon EventBridge
#### Use Case:
#### Functionality:

---

### Amazon ElastiCache
#### Use Case:
#### Functionality:

---

### AWS AppConfig
#### Use Case:
#### Functionality:

---

### Amazon Cognito
#### Use Case:
#### Functionality:

---

### AWS CloudWatch Logs
#### Use Case:
#### Functionality:

---

### AWS Secrets Manager
#### Use Case:
#### Functionality:

---

### AWS IAM
#### Use Case:
#### Functionality:

---

## Useful Integration Tips

Put tfenv bin to path
export PATH="/usr/local/Cellar/tfenv/3.0.0/bin:$PATH"
source ~/.bash_profile

---

## Terraform Usage

1. terraform init
2. terraform plan -var-file=staging.tfvars -out=tfPlan
3. terraform validate
4. terraform apply -var-file=staging.tfvars -auto-approve
5. terraform destroy -var-file=staging.tfvars -auto-approve


---

### POC Tasks List
[x] Created Git Repo    
[x] Created .NET Projects (Common, Infrastructure, ConsoleApp)    
[x] Created Infrastructure scripts via terraform    

- [ ] Configured AWS Profile (aws configure --profile dev-admin)
- [ ] Provision AppConfig via terraform
- [ ] SDK integration 
- [ ] SDK integration 
- [ ] SDK integration 
- [ ] SDK integration 

### TODO
##############################################
# AWS CloudWatch
# Use case: Enable logs and metrics monitoring for infrastructure and apps
##############################################
resource "aws_cloudwatch_log_group" "app_logs" {
  name              = "/app/logs"
  retention_in_days = 14
}

##############################################
# AWS Cognito
# Use case: User authentication and identity pools
##############################################
resource "aws_cognito_user_pool" "user_pool" {
  name = "my-user-pool"
}

resource "aws_cognito_user_pool_client" "user_pool_client" {
  name         = "my-user-pool-client"
  user_pool_id = aws_cognito_user_pool.user_pool.id
}

##############################################
# AWS DynamoDB
# Use case: Serverless NoSQL database for user sessions or metadata
##############################################
resource "aws_dynamodb_table" "app_table" {
  name           = "AppTable"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "id"

  attribute {
    name = "id"
    type = "S"
  }

  tags = {
    Environment = var.environment
  }
}

##############################################
# AWS EC2
# Use case: Compute instances for general-purpose workloads
##############################################
resource "aws_instance" "web_server" {
  ami           = var.ami_id
  instance_type = "t2.micro"
  tags = {
    Name = "WebServer"
  }
}

##############################################
# AWS ElastiCache
# Use case: In-memory caching layer (Redis)
##############################################
resource "aws_elasticache_subnet_group" "cache_subnet_group" {
  name       = "cache-subnet-group"
  subnet_ids = var.subnet_ids
}

resource "aws_elasticache_cluster" "redis" {
  cluster_id           = "my-redis"
  engine               = "redis"
  node_type            = "cache.t2.micro"
  num_cache_nodes      = 1
  subnet_group_name    = aws_elasticache_subnet_group.cache_subnet_group.name
  parameter_group_name = "default.redis7"
}

##############################################
# AWS EventBridge
# Use case: Event-driven architecture to decouple services
##############################################
resource "aws_cloudwatch_event_bus" "custom_bus" {
  name = "custom-event-bus"
}

##############################################
# AWS IAM
# Use case: Define roles and policies for least privilege access
##############################################
resource "aws_iam_role" "lambda_role" {
  name = "lambda-execution-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action    = "sts:AssumeRole"
      Principal = {
        Service = "lambda.amazonaws.com"
      }
      Effect = "Allow"
    }]
  })
}

##############################################
# AWS Lambda
# Use case: Serverless compute for lightweight backend logic
##############################################
resource "aws_lambda_function" "hello_lambda" {
  function_name = "helloLambda"
  role          = aws_iam_role.lambda_role.arn
  handler       = "index.handler"
  runtime       = "nodejs18.x"
  filename      = "lambda_function_payload.zip" # Assumes you've zipped code

  source_code_hash = filebase64sha256("lambda_function_payload.zip")
}

##############################################
# AWS RDS (PostgreSQL)
# Use case: Managed relational database for structured data
# PostgreSQL is used for transactional applications, APIs,
# or analytics with ACID compliance and SQL support.
##############################################
resource "aws_db_instance" "default" {
  allocated_storage           = 20
  engine                      = "postgres"
  engine_version              = "15.5"
  instance_class              = "db.t3.micro"

  db_name                     = "mydb"               # ✅ Initial database name
  username                    = "admin"              # ⚠️ Use IAM or Secrets Manager for production
  password                    = var.db_password      # 🔐 Sensitive input variable
  skip_final_snapshot         = true
  publicly_accessible         = false
  auto_minor_version_upgrade  = true

  tags = {
    Name        = "PostgresInstance"
    Environment = var.environment
  }
}


##############################################
# AWS S3
# Use case: Object storage for documents, images, backups
##############################################
resource "aws_s3_bucket" "app_bucket" {
  bucket = var.bucket_name

  tags = {
    Name        = "AppBucket"
    Environment = var.environment
  }
}

##############################################
# AWS Secrets Manager
# Use case: Secure storage of credentials and API keys
##############################################
resource "aws_secretsmanager_secret" "api_secret" {
  name        = "api-secret"
  description = "Secret for external API credentials"
}

##############################################
# AWS SNS
# Use case: Pub/sub messaging for alerts and notifications
##############################################
resource "aws_sns_topic" "alerts" {
  name = "app-alerts"
}














