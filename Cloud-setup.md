How I set up my general cloud architecture for my personal projects. Probably subject to a lot of change as new things develop and evolve.

## Frontend

All of my static sites are using Amplify. It's been pretty much free, and I like that I don't have to muck around with S3 or CloudFront.

## Storage

My main site has a lot of static assets. These are stored in S3.

For databases, I have projects using Postgres, Mongo, and DynamoDB. Managed Postgres and Mongo instances are too expensive to maintain from AWS. I have a stateful EC2 I manually maintain and put Postgres/Mongo on, more info here: https://github.com/maxrchung/maxrchung-cloud-cdk/wiki/Server-setup

## Backend

I'm currently using ECS with Fargate to run containers for all my server related tasks. I wanted to put all my containers into one task definition and run that on a cheap instance. Fargate allows me to that. I haven't explored too much options, but LightSail may be a better option at something like $7 a month if I'm just planning to deploy to one instance. However, I think the CDK support was lacking last time I checked, and I'm not sure if I have the luxury to scale up instances in the future. Oh yeah, that's another one of my wants, making sure to put as much as possible into CDK as I can.

Why not Lambda? Good question. If I have the option now, I would move everything to Lambda and serverless. However, because of historical support, I have older projects like my Rails site and socket servers that need to run in a serverful environment. Going forward, I want to try and use Lambda and DynamoDB 

In theory, I should be able to get better performance and cost savings by using EC2 Auto Scaling Groups. However, I was unable to get this working. I think it's because these EC2 instances cannot be be provisioned in public network and thus cannot pull my docker images from DockerHub. See this StackOverflow question for more context: https://stackoverflow.com/questions/60878958/how-to-assign-a-public-ip-to-container-running-in-aws-ecs-cluster-in-ec2-mode

I am not using an ALB, though I may if I start to get a lot more traffic. ALB costs something like $18 per month, so if I can get rid of that, that's a win for my bank account. Instead, I'm using service discovery, which will map the public IPs of the Fargate containers to a hosted zone in Route53. I then have a NGINX server that I set up to route requests using the DNS entries. More info in my NGINX setup: https://github.com/maxrchung/maxrchung-cloud-cdk/wiki/Server-setup#nginx

Because I'm not using ALB, I don't get as valuable metrics out of the box. Currently I just monitor Amplify requests, Fargate CPU utilization, and Fargate memory utilization.

To reduce costs, I am using ARM CPU instead of x86. You have to specify ARM in the `runtimePlatform` property of the task definition and also build your images with the right platform.
```typescript
new ecs.FargateTaskDefinition(this, 'containers-task-definition', {
  runtimePlatform: {
    cpuArchitecture: ecs.CpuArchitecture.ARM64, // Cheaper than x86
    operatingSystemFamily: ecs.OperatingSystemFamily.LINUX
  }
})
```

```bash
docker build --platform=linux/arm64 -t maxrchung/functional-vote .
```