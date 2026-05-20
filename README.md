# 🚀 Portfolio Website - AWS Terraform Infrastructure

A fully automated, secure, and scalable portfolio website deployed on AWS using Infrastructure as Code (Terraform). This project demonstrates cloud engineering best practices with S3, CloudFront, and remote state management.

![AWS](https://img.shields.io/badge/AWS-Cloud-orange?style=flat-square&logo=amazon-aws)
![Terraform](https://img.shields.io/badge/Terraform-IaC-623CE4?style=flat-square&logo=terraform)
![S3](https://img.shields.io/badge/S3-Storage-569A31?style=flat-square&logo=amazon-s3)
![CloudFront](https://img.shields.io/badge/CloudFront-CDN-FF9900?style=flat-square)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Setup Instructions](#setup-instructions)
- [Deployment](#deployment)
- [Configuration](#configuration)
- [Cost Estimation](#cost-estimation)
- [Security](#security)
- [Cleanup](#cleanup)
- [Additional Resources](#additional-resources)

---

## 🎯 Overview

This project deploys a static portfolio website to AWS using Terraform for infrastructure automation. The website is hosted on S3, distributed globally via CloudFront CDN, and secured with Origin Access Control (OAC). The infrastructure state is managed remotely in S3 with encryption and locking enabled.

**Live Demo:** [Your CloudFront URL here]

---

## 🏗️ Architecture

```
┌─────────────┐
│   User      │
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────┐
│   CloudFront Distribution       │
│   - Global CDN                  │
│   - HTTPS (redirect)            │
│   - Origin Access Control       │
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│   S3 Bucket (Private)           │
│   - Static Website Files        │
│   - Block Public Access         │
│   - Bucket Policy (CloudFront)  │
└─────────────────────────────────┘

┌─────────────────────────────────┐
│   S3 Backend (State)            │
│   - terraform.tfstate           │
│   - Encryption enabled          │
│   - Versioning enabled          │
└─────────────────────────────────┘
```

---

## ✨ Features

### Infrastructure
- ✅ **S3 Static Hosting** - Secure, private S3 bucket for website files
- ✅ **CloudFront CDN** - Global content delivery with edge caching
- ✅ **Origin Access Control (OAC)** - Secure S3 access (modern replacement for OAI)
- ✅ **HTTPS Enforcement** - Automatic redirect from HTTP to HTTPS
- ✅ **Remote State Management** - S3 backend with encryption and locking
- ✅ **Security Best Practices** - Blocked public S3 access, IAM policies
- ✅ **Automatic Content Type Detection** - Proper MIME types for all files
- ✅ **File Change Detection** - ETags for efficient updates

### Website
- 🎨 Modern, responsive portfolio design
- 🌙 Dark theme with custom cursor effects
- 📱 Mobile-friendly navigation
- ⚡ Optimized performance with CloudFront caching
- 🔒 Secure HTTPS delivery

---

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **Terraform** >= 1.0
  ```bash
  # Check version
  terraform --version
  ```

- **AWS CLI** configured with credentials
  ```bash
  # Configure AWS CLI
  aws configure
  ```

- **AWS Account** with appropriate permissions:
  - S3 (create buckets, manage objects)
  - CloudFront (create distributions)
  - IAM (create policies)

---

## 📁 Project Structure

```
tf_project/
├── main.tf                 # Main infrastructure resources
├── provider.tf             # AWS provider configuration
├── backend.tf              # Remote state configuration
├── variables.tf            # Input variables
├── locals.tf               # Local values
├── output.tf               # Output values
├── terraform.tfvars        # Variable values (customize this)
├── .terraform.lock.hcl     # Dependency lock file
├── portfolio/              # Website files
│   ├── index.html          # Main HTML file
│   ├── style.css           # Stylesheet
│   └── script.js           # JavaScript
└── README.md               # This file
```

---

## 🚀 Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/portfolio-terraform.git
cd portfolio-terraform
```

### 2. Configure AWS Credentials

```bash
# Option 1: AWS CLI
aws configure

# Option 2: Environment Variables
export AWS_ACCESS_KEY_ID="your-access-key"
export AWS_SECRET_ACCESS_KEY="your-secret-key"
export AWS_DEFAULT_REGION="us-east-1"
```

### 3. Update Configuration

Edit `terraform.tfvars` with your values:

```hcl
allowed_region = ["us-east-1"]  # Your preferred region
bucket_name    = "your-unique-bucket-name"  # Must be globally unique
```

### 4. Update Backend Configuration

Edit `backend.tf` with your S3 backend bucket:

```hcl
terraform {
  backend "s3" {
    bucket       = "your-terraform-state-bucket"  # Change this
    key          = "dev/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
  }
}
```

**Note:** Create the backend S3 bucket manually before running Terraform:

```bash
aws s3 mb s3://your-terraform-state-bucket --region us-east-1
aws s3api put-bucket-versioning \
  --bucket your-terraform-state-bucket \
  --versioning-configuration Status=Enabled
```

### 5. Customize Your Portfolio

Update the files in the `portfolio/` directory:
- `index.html` - Your personal information
- `style.css` - Styling customization
- `script.js` - Interactive features

---

## 🎯 Deployment

### Initialize Terraform

```bash
terraform init
```

### Preview Changes

```bash
terraform plan
```

### Deploy Infrastructure

```bash
terraform apply
```

Type `yes` when prompted to confirm.

### Get CloudFront URL

After deployment, get your website URL:

```bash
terraform output cloudfront_url
```

Or check the outputs:

```bash
terraform output
```

---

## ⚙️ Configuration

### Variables

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `allowed_region` | AWS regions allowed for deployment | `["us-east-1"]` | Yes |
| `bucket_name` | S3 bucket name (must be globally unique) | `bucketsumzbiz-101` | Yes |

### Outputs

After deployment, Terraform provides:

- `cloudfront_url` - Your website URL
- `cloudfront_domain_name` - CloudFront distribution domain
- `s3_bucket_name` - S3 bucket name
- `cloudfront_distribution_id` - CloudFront distribution ID

---

## 💰 Cost Estimation

### Monthly Costs (Approximate)

| Service | Usage | Cost |
|---------|-------|------|
| **S3 Storage** | < 1 GB | ~$0.02 |
| **S3 Requests** | 10,000 requests | ~$0.01 |
| **CloudFront** | 10 GB transfer | ~$0.85 |
| **CloudFront Requests** | 10,000 requests | ~$0.01 |
| **Total** | Low traffic | **~$1-2/month** |

**Free Tier Benefits:**
- S3: 5 GB storage, 20,000 GET requests (12 months)
- CloudFront: 1 TB data transfer out, 10M requests (12 months)

---

## 🔒 Security

### Implemented Security Measures

1. **Private S3 Bucket**
   - Public access completely blocked
   - No direct internet access to S3

2. **Origin Access Control (OAC)**
   - CloudFront uses AWS SigV4 to access S3
   - Modern replacement for Origin Access Identity (OAI)

3. **HTTPS Enforcement**
   - All HTTP requests redirected to HTTPS
   - Secure content delivery

4. **Bucket Policy**
   - Only CloudFront can access S3 objects
   - Conditional access based on CloudFront ARN

5. **Remote State Encryption**
   - Terraform state encrypted in S3
   - Sensitive data protected

### Security Best Practices

- ✅ Never commit `terraform.tfvars` with sensitive data
- ✅ Use IAM roles with least privilege
- ✅ Enable S3 versioning for state files
- ✅ Regularly rotate AWS credentials
- ✅ Monitor CloudWatch logs for suspicious activity

---

## 🧹 Cleanup

To destroy all resources and avoid charges:

```bash
# Preview what will be destroyed
terraform plan -destroy

# Destroy all resources
terraform destroy
```

Type `yes` when prompted.

**Note:** This will delete:
- S3 bucket and all files
- CloudFront distribution
- IAM policies

The remote state file in S3 will remain (delete manually if needed).

---

## 🚀 Future Enhancements

Planned improvements for this project:

- [ ] **Custom Domain** - Route 53 + ACM certificate
- [ ] **CI/CD Pipeline** - GitHub Actions for automated deployments
- [ ] **Monitoring** - CloudWatch alarms and dashboards
- [ ] **WAF** - Web Application Firewall for security
- [ ] **Contact Form** - API Gateway + Lambda + DynamoDB
- [ ] **Analytics** - Lambda@Edge for visitor tracking
- [ ] **Multi-Environment** - Dev/Staging/Prod with Terraform workspaces
- [ ] **Logging** - CloudFront access logs to S3

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Suman N**
- Portfolio: [Your CloudFront URL]
- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)

---

## 🙏 Acknowledgments

- AWS Documentation
- Terraform Registry
- HashiCorp Learn

---

## 📞 Support

If you have any questions or issues, please:
1. Check the [Issues](https://github.com/yourusername/portfolio-terraform/issues) page
2. Open a new issue with detailed information
3. Contact me via [email/LinkedIn]

---

**⭐ If you found this project helpful, please give it a star!**

---

## 📚 Additional Resources

- [Terraform AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [AWS S3 Static Website Hosting](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
- [CloudFront Documentation](https://docs.aws.amazon.com/cloudfront/)
- [Terraform Best Practices](https://www.terraform-best-practices.com/)

---

*Last Updated: May 2026*
