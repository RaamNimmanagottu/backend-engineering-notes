# AWS Essentials for Backend Developers: EC2, S3, RDS, IAM, SNS & CloudWatch

Most backend applications I've shipped run on a small set of AWS services. Understanding these six covers the majority of real-world needs.

## Architecture at a glance

~~~text
          Users
            │
     ┌──────▼──────┐
     │  EC2 (API)  │──► CloudWatch (logs, metrics, alarms)
     └──┬───────┬──┘                │
        │       │                   ▼
   ┌────▼──┐ ┌──▼───┐            SNS ──► Email / SMS alerts
   │  RDS  │ │  S3  │
   └───────┘ └──────┘
   (database) (files)
~~~

## EC2 – compute

Virtual servers that run your API.

- Use **security groups** to allow only needed ports (e.g., 443 from the load balancer)
- Attach an **IAM role** instead of storing access keys on the server
- Use Auto Scaling groups for resilience

## S3 – object storage

Perfect for invoices, documents, reports, and static assets.

~~~python
import boto3

s3 = boto3.client("s3")
s3.upload_file("report.pdf", "my-app-documents", "reports/2026/report.pdf")

url = s3.generate_presigned_url(
    "get_object",
    Params={"Bucket": "my-app-documents", "Key": "reports/2026/report.pdf"},
    ExpiresIn=3600,
)
~~~

> 🔒 Keep buckets private and share files with **pre-signed URLs**.

## RDS – managed databases

PostgreSQL or SQL Server without managing patches and backups.

- Enable automated backups and Multi-AZ for production
- Put RDS in **private subnets** — never expose it publicly
- Store credentials in **Secrets Manager**

## IAM – access control

Follow **least privilege**: grant only what each service needs.

~~~json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:PutObject"],
    "Resource": "arn:aws:s3:::my-app-documents/*"
  }]
}
~~~

## SNS – notifications

Publish once, deliver to many subscribers (email, SMS, Lambda, SQS).

~~~python
sns = boto3.client("sns")
sns.publish(TopicArn=TOPIC_ARN, Subject="Device offline", Message="Device D-102 has been offline for 15 minutes")
~~~

## CloudWatch – observability

- **Logs** – ship application logs for searching and retention
- **Metrics** – CPU, memory, request counts, custom business metrics
- **Alarms** – trigger SNS when thresholds are crossed

~~~python
cloudwatch = boto3.client("cloudwatch")
cloudwatch.put_metric_data(
    Namespace="MonitoringApp",
    MetricData=[{"MetricName": "OfflineDevices", "Value": 3, "Unit": "Count"}],
)
~~~

## Checklist

- [ ] No hard-coded AWS keys — use IAM roles
- [ ] Private S3 buckets and private RDS subnets
- [ ] Alarms on errors, latency, and CPU
- [ ] Tag resources for cost tracking

---
*Part of my [Backend Engineering Notes](./README.md) series.*
