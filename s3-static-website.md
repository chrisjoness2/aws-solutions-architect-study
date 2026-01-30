# S3 Static Website Hosting

## Overview
Amazon S3 can be used to host static websites in a highly durable,
scalable, and cost-effective way.

## High-Level Steps
1. Create an S3 bucket with a globally unique name
2. Upload static files such as index.html
3. Enable static website hosting in bucket properties
4. Configure permissions using a bucket policy
5. Access the site using the S3 website endpoint

## Why Use S3 Instead of EC2
- No server management
- Lower cost
- High durability (11 nines)
- Scales automatically

## Security Considerations
- Public access must be carefully configured
- In production, CloudFront should be used
- Least privilege access via IAM

## Cost Notes
- Eligible for AWS Free Tier
- Pay only for storage and data transfer
