# 100 Days of AWS Cloud Security

A hands-on learning project documenting real-world AWS security configurations, experiments, and findings — built from the ground up as a beginner navigating cloud security in practice.

---

## Project Goals

- Apply core cloud security principles in a live AWS environment
- Build practical experience with IAM, S3, EC2, CloudTrail, CloudWatch, and SNS
- Document findings honestly, including mistakes and realizations along the way
- Simulate real-world CloudSec scenarios to develop security intuition

---

## What I've Covered So Far

### AWS Account & S3 Setup
- Created an AWS Free Tier account and configured root account security
- Created an S3 bucket with versioning enabled and public access blocked
- Learned how bucket policies apply only to objects owned by the same account — cross-account access requires ACLs or ownership controls
- Enabled S3 Server Access Logging to audit bucket activity (requester, action, timestamp, response)

See: [Getting Started Guide](docs/getting-started.md)

---

### IAM Users & Policies
- Created an IAM user (`junior-analyst`) with MFA enabled
- Explored all three IAM policy types:

| Type | Description |
|------|-------------|
| Managed Policies | Pre-built by AWS or user-defined (e.g., `AmazonS3FullAccess`) |
| Inline Policies | Embedded directly into a user, group, or role |
| Permission Boundaries | Caps the maximum permissions a role can have |

- Used the **IAM Policy Simulator** to test `AmazonS3FullAccess`:
  - S3 actions (`ListBucket`, `GetObject`, `PutObject`, etc.) — **Allowed**
  - AWS Config actions — **Denied** (implicit denial, no matching policy)
- Key takeaway: policies are action-specific; no cross-service access is inherited

See: [Getting Started Guide — IAM Deep Dive](docs/getting-started.md#-deep-dive-iam-policies-in-aws)

---

### EC2 Instance Launch
- Launched a Free Tier EC2 instance (Amazon Linux 2023, `t2.micro`)
- Configured a security group with SSH access (port 22)

---

### Security Monitoring with CloudTrail & SNS
- Enabled CloudTrail to log all management events (read + write)
- Created a CloudWatch metric filter to detect root account activity:
  ```json
  { $.userIdentity.type = "Root" && $.userIdentity.invokedBy NOT EXISTS }
  ```
- Connected the filter to an SNS topic with email alerts — tested and confirmed alert delivery on root login

See: [Security Monitoring Guide](docs/security-monitoring.md)

---

### S3 Lifecycle Rules for Log Management
Configured lifecycle rules across all log buckets to automate storage hygiene:

| Log Type | Glacier Transition | Deletion |
|----------|--------------------|----------|
| CloudTrail Logs | After 30 days | After 180 days |
| S3 Server Access Logs | — | After 60 days |
| SNS Root Alerts | After 7 days | After 90 days |

---

## Progress Tracker

| Week | Topic | Status |
|------|-------|--------|
| 1 | AWS account setup, EC2 launch, IAM basics | Completed |
| 2 | S3 bucket configuration, public access, versioning | Completed |
| 3 | IAM policies, policy simulator, cross-account S3 behavior | Completed |
| 4 | S3 Server Access Logging, CloudTrail, SNS alerting, lifecycle rules | Completed |
| 5+ | VPC, Security Groups, advanced monitoring | Upcoming |

---

## Technologies Used

- AWS Console & CLI
- IAM, S3, EC2, CloudTrail, CloudWatch, SNS
- Basic networking and security groups
- Git & GitHub for version control

---

## Project Background

This project grew out of the **Cohort 2 Cloud Computing Training** with [@3MTTNigeria](https://twitter.com/3MTTNigeria), organized by [@NITDANigeria](https://twitter.com/NITDANigeria). The goal is to turn theory into practice through honest, documented experimentation.

This is a beginner-level project — expect learning-by-doing, not perfection. Suggestions and constructive feedback are welcome.

---

## Docs

- [Getting Started Guide](docs/getting-started.md)
- [Security Monitoring Guide](docs/security-monitoring.md)
