## GitHub Action Ownable Runner

### Pre requirements

1. Create ownable ACCESS_TOKEN in your github account.
2. Clone the repo
3. Build the image ``docker build --tag local-runner ./docker/runner ``
4. Run the image ``docker run --detach --env ACCESS_TOKEN=xxx --env REPOSITORY=your_repository --env OWNER=your_account local-runner``

As alternative to last step, you can use a docker composer ``docker-compose up -d --scale runner=2 runner``


### AWS ECR with EC2

Make sure you have a aws-cli installed and configured profile.
In Addition, following policies should be attached to profile:

- AmazonEC2ContainerRegistryFullAccess ( in order to perform "ecr:GetAuthorizationToken" )
- AmazonEC2FullAccess 

The permissions above use admin rights, so you are free to change it based on your needs.

Follow this AWS [documentation](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html). 


Login to AWS ECR

``
ACCOUNT_ID=$ACCOUNT_ID
REGION_$REGION

ECR_USR=${ACCOUNT_ID}.dkr.ecr.${REGION}.amazonaws.com

aws ecr get-login-password docker login --username AWS --password-stdin $ECR_USR
# wait unitll login will be succeeded
``

Push the image to ECR

``

## build the image and put a tag to a temporary variable
TAG=$(docker build --tag runner ./docker/Dockerfile)

## run the docker tag
docker tag $TAG $ECR_USR

## push the image to ecr
ECR_REPOSITORY=main_repository
docker push $ECR_USR/${ECR_REPOSITORY}/$TAG
``

Run the AWS EC2 instance with an image above.

``
aws ec2 run-instances \
--image-id ami-xxxx \
--instance-type t2.micro \
--key-name SSH_KEY_PAIR_NAME \
--subnet-id subnet-xxx
--security-group-ids sg-xxxx \
--count 1
--user-data FILE_WITH_BASH_SCRIPT
``

The file with a script, should put all required environment variables.
For example:

``
#!/bin/bash
ACCESS_TOKEN=xxxx
OWNER=xxxx
REPOSITORY=xxxx

export $ACCESS_TOKEN
export $OWNER
export $REPOSITORY
``






