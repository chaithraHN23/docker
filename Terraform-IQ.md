# 1) What resources have you created using Terraform?
I have used Terraform to create and manage AWS infrastructure.

I have created different modules for networking, compute, security, and storage.

First, I created a **VPC module**, where I configured the VPC, public and private subnets, Internet Gateway, NAT Gateway, route tables, and Security Groups.

Second, I created an **EKS module**, where I provisioned the EKS cluster and managed node groups.

Third, I worked on an **IAM module**, where I created IAM roles, policies, and OIDC integration to provide secure access to AWS services from Kubernetes Pods.

I also worked with **S3 buckets** for application storage and configured the required access permissions.

I organized the Terraform code into reusable modules so that I could reuse the same code across different environments, such as Development, Staging, and Production.

I also used remote state management to maintain Terraform state centrally.

Overall, I used Terraform to automate AWS infrastructure provisioning and make infrastructure management consistent and repeatable.

# 2) Where do you store and secure the Terraform state file?
I store my Terraform state file in an AWS S3 bucket instead of keeping it locally or committing it to Git.

To secure the state file, I follow four important practices.

First, I enable **S3 Versioning** so that if the state file is accidentally deleted or corrupted, I can recover an earlier version.

Second, I enable **SSE-KMS encryption** to encrypt the state file at rest.

Third, I configure **access control** by blocking public access and allowing only authorized IAM roles, such as the CI/CD role, to access the state file.

Fourth, I configure **state locking** to prevent multiple users or CI/CD pipelines from modifying the state file at the same time.

This helps us protect sensitive information and maintain the consistency of Terraform state.

I never commit the Terraform state file to Git because it may contain sensitive information such as passwords, tokens, and other credentials.


