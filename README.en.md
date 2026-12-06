# AWS DVA-C02 Prep — Service Study Cards

[Español](README.md) · English

A collection of **study cards for the AWS Certified Developer – Associate (DVA-C02)** exam. Each file is a self-contained HTML page that summarizes one AWS service (or a group of related services) with the key concepts that tend to show up on the exam, and ends with **5 practice questions** to check what you've learned.

> ⚠️ The content of the cards is written in **Spanish**.

## How to use

1. Clone or download the repo:
   ```bash
   git clone https://github.com/husna4/aws-dva-study-cards.git
   ```
2. Open any `.html` file in your browser. No installation, server or internet connection needed.
3. Read the summary, then answer the 5 questions at the end.

Each card has a progress bar so you can track how far you've studied; it is saved locally in your browser (`localStorage`).

## Cards

| Area | Card |
|---|---|
| **Compute** | [Lambda](lambda.html) · [EC2 + ALB](ec2-alb.html) · [ECS, ECR & Copilot](ecs-ecr.html) · [Elastic Beanstalk](elastic-beanstalk.html) |
| **Storage & databases** | [S3](s3.html) · [DynamoDB](dynamodb.html) · [RDS & Aurora](rds-aurora.html) · [ElastiCache](elasticache.html) |
| **Integration & messaging** | [SQS & SNS](sqs-sns.html) · [Kinesis](kinesis.html) · [EventBridge](eventbridge.html) · [Step Functions](step-functions.html) |
| **APIs & content delivery** | [API Gateway](api-gateway.html) · [CloudFront](cloudfront.html) |
| **Security** | [IAM](iam.html) · [Cognito](cognito.html) · [KMS & Encryption](kms-encryption.html) |
| **Deployment & IaC** | [CloudFormation](cloudformation.html) · [SAM](sam.html) · [CDK](cdk.html) · [CI/CD](cicd.html) |
| **Monitoring** | [CloudWatch](cloudwatch.html) |

## Card structure

- **Summary** of the service: what it is, how it works and the details that matter for the exam (limits, configuration, integrations, typical pitfalls).
- **5 questions** in exam style at the end of each card.

## Contributing

Spotted a mistake, an outdated detail or want to add a service? Issues and pull requests are welcome.

## Source and disclaimer

These summaries are based on the PDF from **Stephane Maarek's** Udemy course **Ultimate AWS Certified Developer Associate**, which explains every service in detail. They are my own condensed notes for review and are not a replacement for the course: if you find them useful, I recommend taking the full course. All credit for the original material goes to its author.

These notes are personal study material. They are not affiliated with or endorsed by Amazon Web Services, and they are not official exam questions. Always check the [official AWS documentation](https://docs.aws.amazon.com/) and the [DVA-C02 exam guide](https://aws.amazon.com/certification/certified-developer-associate/), since services change over time.

Good luck on the exam! 🚀
