# AWS Complete Guide

![Bidur Sapkota](https://www.bidursapkota.com.np/_next/image?url=%2Fimages%2Fprofile3.png&w=48&q=75 "Bidur Sapkota - Developer")&nbsp;[Bidur Sapkota](https://www.bidursapkota.com.np/)

![AWS Complete Guide by Bidur Sapkota](/aws.jpg "AWS Complete Guide – Blog by Bidur Sapkota")

## Table of Contents

1. [What’s AWS?](#whats-aws)
2. [AWS IAM](#aws-identity--access-management-aws-iam)

## What’s AWS?

- AWS (Amazon Web Services) is a Cloud Provider
- They provide you with servers and services that you can use on
  demand and scale easily
- AWS powers some of the biggest websites in the world
  - Amazon.com
  - Netflix

**Create AWS account with root user email address (your main email address)**

**Requires Credit or Debit Card**

**AWS Cloud Use Cases**

- AWS enables you to build sophisticated, scalable applications
- Applicable to a diverse set of industries
- Use cases include
  - Enterprise IT, Backup & Storage, Big Data analytics
  - Website hosting, Mobile & Social Apps
  - Gaming

**AWS Global Infrastructure**

The AWS Cloud spans 120+ Availability Zones within 38+ Geographic Regions.

- AWS Regions
- AWS Availability Zones
- AWS Data Centers
- AWS Edge Locations / Points of Presence

- View AWS Global Infrastructure map [here](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/)

**AWS Regions**

- AWS has Regions all around the world
- Names can be us-east-1, eu-west-3…
- A region is a cluster of data centers
- Most AWS services are region-scoped

**How to choose an AWS Region?**

If you need to launch a new application,
where should you do it?

- Compliance with data governance and legal
  requirements: data never leaves a region without
  your explicit permission
- Proximity to customers: reduced latency
- Available services within a Region: new services
  and new features aren’t available in every Region
- Pricing: pricing varies region to region and is
  transparent in the service pricing page

**AWS Availability Zones**

- Each region has many availability zones
  (usually 3, min is 3, max is 6). Example:
  - ap-southeast-2a
  - ap-southeast-2b
  - ap-southeast-2c
- Each availability zone (AZ) is one or more
  discrete data centers with redundant power,
  networking, and connectivity
- They’re separate from each other, so that
  they’re isolated from disasters
- They’re connected with high bandwidth,
  ultra-low latency networking

![AWS Region and Zones](/images/region-zone.png)

**AWS Points of Presence (Edge Locations)**

- Amazon has 400+ Points of Presence (400+ Edge Locations & 10+
  Regional Caches) in 90+ cities across 40+ countries
- Content is delivered to end users with lower latency

**Tour of the AWS Console**

- AWS has Global Services:
- Identity and Access Management (IAM)
- Route 53 (DNS service)
- CloudFront (Content Delivery Network)
- WAF (Web Application Firewall)
- Most AWS services are Region-scoped:
- Amazon EC2 (Infrastructure as a Service)
- Elastic Beanstalk (Platform as a Service)
- Lambda (Function as a Service)
- Rekognition (Software as a Service)
- Check if a service is available in your region [here](https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/)

## AWS Identity & Access Management (AWS IAM)

**IAM: Users & Groups**

- IAM = Identity and Access Management, Global service
- Root account created by default, shouldn’t be used or shared
- Users are people within your organization, and can be grouped
- Groups only contain users, not other groups
- User can belong to no group (not good practice)
- Users don’t have to belong to a group, and user can belong to multiple groups

**IAM: Permissions**

- Users or Groups can be assigned JSON documents called policies
- These policies define the permissions of the users
- In AWS you apply the least privilege principle: don’t give more permissions than a user needs

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2:Describe*",
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": "elasticloadbalancing:Describe*",
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "cloudwatch:ListMetrics",
        "cloudwatch:GetMetricStatistics",
        "cloudwatch:Describe*"
      ],
      "Resource": "*"
    }
  ]
}
```
