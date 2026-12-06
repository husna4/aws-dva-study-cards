# AWS DVA-C02 Prep — Service Study Cards

[Español](README.md) · English

A collection of **study cards for the AWS Certified Developer – Associate (DVA-C02)** exam. Each file is a self-contained HTML page that summarizes one AWS service (or a group of related services) with the key concepts that tend to show up on the exam, and ends with **5 practice questions** to check what you've learned.

> ⚠️ The content of the cards is written in **Spanish**.

## How to use

**Online:** click any card in the table below and it opens directly in your browser.

**Locally:**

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
| **Compute** | [Lambda](https://husna4.github.io/aws-dva-study-cards/lambda.html) · [EC2 + ALB](https://husna4.github.io/aws-dva-study-cards/ec2-alb.html) · [ECS, ECR & Copilot](https://husna4.github.io/aws-dva-study-cards/ecs-ecr.html) · [Elastic Beanstalk](https://husna4.github.io/aws-dva-study-cards/elastic-beanstalk.html) |
| **Storage & databases** | [S3](https://husna4.github.io/aws-dva-study-cards/s3.html) · [DynamoDB](https://husna4.github.io/aws-dva-study-cards/dynamodb.html) · [RDS & Aurora](https://husna4.github.io/aws-dva-study-cards/rds-aurora.html) · [ElastiCache](https://husna4.github.io/aws-dva-study-cards/elasticache.html) |
| **Integration & messaging** | [SQS & SNS](https://husna4.github.io/aws-dva-study-cards/sqs-sns.html) · [Kinesis](https://husna4.github.io/aws-dva-study-cards/kinesis.html) · [EventBridge](https://husna4.github.io/aws-dva-study-cards/eventbridge.html) · [Step Functions](https://husna4.github.io/aws-dva-study-cards/step-functions.html) |
| **APIs & content delivery** | [API Gateway](https://husna4.github.io/aws-dva-study-cards/api-gateway.html) · [CloudFront](https://husna4.github.io/aws-dva-study-cards/cloudfront.html) |
| **Security** | [IAM](https://husna4.github.io/aws-dva-study-cards/iam.html) · [Cognito](https://husna4.github.io/aws-dva-study-cards/cognito.html) · [KMS & Encryption](https://husna4.github.io/aws-dva-study-cards/kms-encryption.html) |
| **Deployment & IaC** | [CloudFormation](https://husna4.github.io/aws-dva-study-cards/cloudformation.html) · [SAM](https://husna4.github.io/aws-dva-study-cards/sam.html) · [CDK](https://husna4.github.io/aws-dva-study-cards/cdk.html) · [CI/CD](https://husna4.github.io/aws-dva-study-cards/cicd.html) |
| **Monitoring** | [CloudWatch](https://husna4.github.io/aws-dva-study-cards/cloudwatch.html) |

## Card structure

- **Summary** of the service: what it is, how it works and the details that matter for the exam (limits, configuration, integrations, typical pitfalls).
- **5 questions** in exam style at the end of each card.

## Contributing

Spotted a mistake, an outdated detail or want to add a service? Issues and pull requests are welcome.

## Source and disclaimer

These summaries are based on the PDF from **Stephane Maarek's** Udemy course **Ultimate AWS Certified Developer Associate**, which explains every service in detail. They are my own condensed notes for review and are not a replacement for the course: if you find them useful, I recommend taking the full course. All credit for the original material goes to its author.

These notes are personal study material. They are not affiliated with or endorsed by Amazon Web Services, and they are not official exam questions. Always check the [official AWS documentation](https://docs.aws.amazon.com/) and the [DVA-C02 exam guide](https://aws.amazon.com/certification/certified-developer-associate/), since services change over time.

Good luck on the exam! 🚀
