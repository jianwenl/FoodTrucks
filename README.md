SF Food Trucks
===

> San Francisco's finger-licking street food now at your fingertips.

![img](shot.png)

This is a fun application built to accompany the [docker curriculum](http://prakhar.me/docker-curriculum) which is a comprehensive tutorial on getting started with Docker targeted especially at beginners. The app is built with [Flask](http://flask.pocoo.org/) on the backend and [Elasticsearch](http://elastic.co/) is the search engine powering the searches. The front-end is built with [React](http://facebook.github.io/react/) and the beautiful maps are courtesy of [Mapbox](https://www.mapbox.com/).

If you find the design of the website a bit ostentatious, blame [Genius](http://genius.com) for giving me the idea of using this color scheme.  Lastly, the data for the food trucks is made available in the public domain by [SF Data](https://data.sfgov.org/Economy-and-Community/Mobile-Food-Facility-Permit/rqzj-sfat).

## Getting Started

### Prerequisites
- Docker and Docker Compose installed
- (For AWS deployment) AWS CLI installed and configured
- (For AWS deployment) Docker Hub account

### Local Development

There are two different ways of getting the app up and running with Docker locally. To learn more about how these two differ, check out the [docker curriculum](http://prakhar.me/docker-curriculum).

#### Option 1: Docker Network
```bash
$ ./setup-docker.sh
```

#### Option 2: Docker Compose (Recommended)
```bash
$ docker-compose up
```

The application will be available at `http://localhost:5001`

**Note:** Port 5001 is used instead of 5000 to avoid conflicts with macOS AirPlay Receiver.

---

## AWS Deployment

This application can be deployed to AWS Elastic Container Service (ECS). The deployment uses modern AWS CLI with CloudFormation instead of the deprecated ecs-cli tool.

### Prerequisites

1. **AWS CLI** - Install if you don't have it:
   ```bash
   brew install awscli
   ```

2. **AWS Credentials** - Configure your AWS credentials:
   ```bash
   aws configure
   ```
   You'll need:
   - AWS Access Key ID
   - AWS Secret Access Key
   - Default region (e.g., `us-east-2`)
   - Default output format (e.g., `json`)

   To create access keys, go to AWS Console → IAM → Users → Your User → Security credentials → Create access key

3. **Docker Hub Account** - You need to push your Docker image to a registry

### Deployment Steps

#### Step 1: Build and Push Docker Image

Build the Docker image for AMD64 architecture (required for ECS):

```bash
docker buildx build --platform linux/amd64 -t YOUR_DOCKERHUB_USERNAME/foodtrucks-web:latest --push .
```

Replace `YOUR_DOCKERHUB_USERNAME` with your Docker Hub username.

#### Step 2: Create ECS Infrastructure

Create the CloudFormation stack (VPC, subnets, security groups, ECS cluster, EC2 instance):

```bash
aws cloudformation create-stack \
  --stack-name foodtrucks-ecs-stack \
  --template-body file://cloudformation/ecs-cluster.yaml \
  --parameters ParameterKey=KeyPairName,ParameterValue=YOUR_EC2_KEYPAIR \
               ParameterKey=InstanceType,ParameterValue=t3.micro \
               ParameterKey=ClusterSize,ParameterValue=1 \
  --capabilities CAPABILITY_IAM \
  --region us-east-2
```

Wait for stack creation (3-5 minutes):

```bash
aws cloudformation wait stack-create-complete \
  --stack-name foodtrucks-ecs-stack \
  --region us-east-2
```

#### Step 3: Create CloudWatch Log Group

```bash
aws logs create-log-group --log-group-name foodtrucks --region us-east-2
```

#### Step 4: Register ECS Task Definition

Update the task definition file with your Docker Hub username, then register it:

```bash
aws ecs register-task-definition \
  --cli-input-json file://ecs/foodtrucks-task-definition.json \
  --region us-east-2
```

#### Step 5: Run the ECS Task

```bash
aws ecs run-task \
  --cluster foodtrucks-cluster \
  --task-definition foodtrucks \
  --count 1 \
  --region us-east-2
```

#### Step 6: Get Public IP Address

Find your EC2 instance public IP:

```bash
aws cloudformation describe-stacks \
  --stack-name foodtrucks-ecs-stack \
  --region us-east-2 \
  --query 'Stacks[0].Outputs[?OutputKey==`PublicIP`].OutputValue' \
  --output text
```

Your application will be available at `http://YOUR_PUBLIC_IP`

### Architecture

The deployment creates:
- **VPC** with public subnets across 2 availability zones
- **Internet Gateway** for public internet access
- **Security Group** allowing HTTP (80), Elasticsearch (9200), and SSH (22)
- **ECS Cluster** running on EC2 (not Fargate)
- **EC2 Instance** (t3.micro - Free Tier eligible)
- **IAM Roles** for ECS task execution and EC2 instance profile
- **2 Containers**:
  - **Elasticsearch** (512MB RAM, port 9200)
  - **Flask Web App** (256MB RAM, port 5000 → host port 80)

### Resource Management

To avoid AWS charges, delete the stack when done:

```bash
# Stop all running tasks first
aws ecs list-tasks --cluster foodtrucks-cluster --region us-east-2
aws ecs stop-task --cluster foodtrucks-cluster --task TASK_ARN --region us-east-2

# Delete CloudWatch logs
aws logs delete-log-group --log-group-name foodtrucks --region us-east-2

# Delete the CloudFormation stack
aws cloudformation delete-stack --stack-name foodtrucks-ecs-stack --region us-east-2
```

### Troubleshooting

**Port Conflicts (Local Development)**
- If port 5001 is also in use, modify the port mapping in `docker-compose.yml` (line 20)

**ECS Task Not Starting**
- Check CloudWatch logs: AWS Console → CloudWatch → Log groups → foodtrucks
- Verify task definition memory allocation doesn't exceed instance capacity
- Ensure Docker image is built for `linux/amd64` platform

**Cannot Access Application**
- Verify security group allows inbound traffic on port 80
- Check that EC2 instance has a public IP address
- Confirm ECS task is in RUNNING state

---

Learn more at [docker-curriculum](http://prakhar.me/docker-curriculum).
