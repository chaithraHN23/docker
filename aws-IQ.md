# 1) Which AWS services are you comfortable working with?
Mainly EC2, S3, IAM, VPC, Load Balancers, EKS, ECR, CloudWatch, and Terraform. I have also worked on integrating AWS services with Kubernetes workloads

# 2)  How to explain VPC architecture and its compontes?
I created a VPC with a CIDR range of 10.0.0.0/16. Inside the VPC, I created public and private subnets across multiple Availability Zones to achieve high availability.

I attached an Internet Gateway to the VPC and configured the public route table to allow internet connectivity.

For private subnets, I configured NAT Gateway so that private resources could access the internet for outbound communication without being directly exposed to the internet.

I also configured Security Groups and Network ACLs to control network traffic. Route Tables determine how traffic moves between different networks.

I used these components to build a secure and highly available AWS infrastructure.

# 3) How do components communicate inside an AWS VPC?
In AWS, components inside a VPC communicate with each other using private IP addresses.

For communication between different subnets, AWS uses the local route available in the VPC route table.

For example, if an application server is running in one subnet and the database is running in another subnet, the application server can communicate with the database through its private IP address.

Security Groups and Network ACLs control which traffic is allowed or denied.

If a private instance needs internet access, we use a NAT Gateway. If a resource needs to access AWS services like S3 privately, we can use VPC Endpoints.

So, route tables decide where traffic goes, and security rules decide whether traffic is allowed.

vpc perring to communicate with 2 vpc 

# 4) What is the difference between the public and the private subnet?
This diagram explains an important AWS VPC interview question:

# 5) Q5. How does a public subnet component communicate with a private subnet component?

The most important point in this diagram is:

**Routing is already handled by the Local Route. What we need to configure is Security Groups and Network ACLs to allow the communication.**

Let's understand it step by step.

## **1. Architecture in the diagram**

We have two components inside the same VPC:

- **Public Subnet:** Application Load Balancer (ALB).
- **Private Subnet:** Application Servers.

For example:

| Component                 | Private IP / Port |
| ------------------------- | ----------------- |
| Application Load Balancer | 10.0.1.10         |
| Application Server        | 10.0.2.10         |
| Application Port          | 8080              |

The ALB forwards requests to the application server using its private IP address on port 8080.

Traffic flow:

`ALB (Public Subnet) → Private IP → Application Server (Private Subnet)`

The VPC local route handles the internal routing.

## **2. Security Group configuration (SG-to-SG reference)**

This is the most important part of the diagram.

We configure two Security Groups:

**Security Group 1: ALB Security Group**

- Allow inbound HTTP/HTTPS traffic from users.
- Allow outbound traffic to the application server on port 8080.

**Security Group 2: Application Security Group**

- Allow inbound traffic on port 8080.
- Set the source as the ALB Security Group ID.

For example:

| Setting | Configuration         |
| ------- | --------------------- |
| Type    | Custom TCP            |
| Port    | 8080                  |
| Source  | ALB Security Group ID |

**Why do we use the ALB Security Group ID instead of 0.0.0.0/0?**

Because we want application servers to accept traffic only from the Load Balancer, not from everyone on the internet.

This is called a **Security Group-to-Security Group reference**.

Also, Security Groups are stateful, so return traffic is automatically allowed.

## **3. Network ACL configuration (NACL)**

This is another important point in the diagram.

NACL is different from a Security Group because it is stateless.

It means we must configure both inbound and outbound rules.

For example:

Suppose the ALB sends a request to the application server on port 8080.

- The private subnet NACL must allow inbound traffic on port 8080.
- The private subnet NACL must allow outbound return traffic on ephemeral ports.

**What are ephemeral ports?**

Ephemeral ports are temporary ports used by a client to receive response traffic for a network connection.

For example:

- Application request uses destination port 8080.
- The response returns to the client's temporary port.
- We commonly allow the ephemeral port range 1024–65535 in NACL rules for this traffic.

Remember that the corresponding NACL rules on the ALB subnet must also permit the request and response traffic.

## **4. Difference between Security Group and NACL**

| Security Group                            | NACL                                    |
| ----------------------------------------- | --------------------------------------- |
| Works at resource/network interface level | Works at subnet level                   |
| Stateful                                  | Stateless                               |
| Supports Allow rules                      | Supports Allow and Deny rules           |
| Return traffic automatically allowed      | Return traffic rules must be configured |
| Can reference another Security Group      | Uses IP CIDR ranges                     |

## **5. Complete traffic flow**

**Public Subnet**

Application Load Balancer

Private IP + TCP port 8080

**Private Subnet**

Application Servers

Response returns through the established connection

1. User sends a request to the ALB.
2. ALB forwards the request to the application server's private IP on port 8080.
3. Local routing handles communication between the subnets.
4. Security Groups allow the required traffic using the ALB Security Group reference.
5. NACLs allow inbound and outbound traffic, including ephemeral ports for return traffic.
6. Application server processes the request and sends the response back to the ALB.

## **6. How to explain this in an interview**

You can use this answer directly in your interview:

"In my AWS project, I deployed an Application Load Balancer in a public subnet and application servers in private subnets.

Both subnets belong to the same VPC, so communication is handled through the local route using private IP addresses.

For security, I configured Security Groups. In the application server's Security Group, I allowed inbound traffic on port 8080, and as the source, I specified the ALB's Security Group ID instead of allowing traffic from anywhere.

I also configured Network ACLs. Since NACLs are stateless, I allowed both inbound application traffic and outbound ephemeral ports for return traffic.

This way, only traffic coming through the Load Balancer can reach my application servers, and direct public access to the application servers is restricted."

Important interview point

Remember these three things:

1. **Local Route:** Handles communication between subnets.
2. **Security Group:** Allows application traffic from the ALB Security Group.
3. **NACL:** Allows both request and response traffic because it is stateless.

**The interviewer may specifically ask: Why do we configure ephemeral ports in NACL?**

Answer: Because NACLs are stateless, they don't automatically allow return traffic. Therefore, we must explicitly allow the temporary destination ports used by the client to receive responses.

# What is IAM in AWS?
IAM (Identity and Access Management) is an AWS service used to manage users, groups, roles, and permissions to securely access AWS resources.
Important IAM components
1. IAM Users: Identities created for individual people or applications.
2. IAM Groups: Collections of IAM users with common permissions.
3. IAM Roles: Identities that provide temporary permissions to trusted users, applications, or AWS services.
4. IAM Policies: JSON documents that define which actions are allowed or denied on AWS resources.
2. What is the difference between IAM User and IAM Role?
IAM User
An IAM User represents an individual person or application that needs access to AWS resources.
- It can have long-term credentials.
- It can have a console password and access keys.
- Permissions can be assigned directly or through IAM Groups.
- It is commonly used for individual identities.
Example:

Suppose five developers are working in a company. We can create five IAM users and assign different permissions to each developer.
IAM Role
An IAM Role is an identity that provides temporary permissions to trusted users, AWS services, or applications.
- It provides temporary security credentials when assumed.
- It does not have permanent access keys.
- It can be assigned to AWS services such as EC2 and Lambda.
- It is commonly used for secure access between AWS services.


# **Q11. What security implementations have you done in AWS?**

In AWS, I have implemented security at different layers, including Identity, Network, Access Management, Encryption, Secrets Management, and Monitoring.

## **1. Identity and Access Management (IAM)**

- I followed the Principle of Least Privilege by providing only the required permissions to users and applications.
- I used IAM Roles instead of hardcoding Access Keys and Secret Keys.
- I enabled MFA for IAM users.
- I used IAM Roles with OIDC to provide secure access to AWS services from EKS Pods.

## **2. Network Security**

- I created public and private subnets inside the VPC.
- I deployed application servers in private subnets.
- I configured Security Groups to allow only required ports and traffic.
- I used Network ACLs to control inbound and outbound traffic.
- I used VPC endpoints where required to access AWS services privately.

## **3. Access Management**

- I used AWS Systems Manager Session Manager to access EC2 instances securely without opening SSH port 22.
- I restricted unnecessary inbound access to EC2 instances.
- I controlled access through IAM permissions.

## **4. Encryption**

- I used AWS KMS for encryption at rest.
- I enabled encryption for S3 buckets and other supported storage resources.
- I used HTTPS/TLS to secure communication between applications and services.

## **5. Secrets Management**

- I used AWS Secrets Manager or Systems Manager Parameter Store to store sensitive information such as database passwords and application credentials.
- Instead of hardcoding secrets in application code, we retrieve them securely when required.

## **6. Monitoring and Threat Detection**

- I used CloudTrail to monitor AWS API activities and maintain an audit trail.
- I used CloudWatch to monitor application logs, metrics, and alarms.
- AWS GuardDuty can be used to detect suspicious activities and potential security threats.
- AWS Config can be used to monitor resource configurations and compliance.

## **7. Interview-ready answer**

In my AWS projects, I have implemented security at different layers.

First, at the identity level, I used IAM Roles and Policies and followed the principle of least privilege. I also used OIDC integration to provide secure access to AWS services from Kubernetes Pods without storing permanent credentials.

Second, at the network level, I created public and private subnets inside the VPC. I deployed application servers in private subnets and configured Security Groups to allow only the required traffic.

Third, for secure access to EC2 instances, I used AWS Systems Manager Session Manager instead of exposing SSH port 22 publicly.

For encryption, I used KMS to encrypt data at rest and HTTPS/TLS to secure data in transit.

For secrets management, I used AWS Secrets Manager or Parameter Store instead of storing passwords and credentials in application code.

Finally, I used CloudTrail to track AWS API activities and CloudWatch to monitor application logs and metrics.

Overall, my main focus was to secure AWS infrastructure, restrict unauthorized access, protect sensitive information, and monitor activities.

## **8. Important interview follow-up questions**

| Question                           | Key point                                        |
| ---------------------------------- | ------------------------------------------------ |
| How do you secure an S3 bucket?    | Block public access, bucket policies, encryption |
| How do you secure EC2?             | Private subnet, Security Groups, Session Manager |
| How do you secure EKS Pods?        | IAM Roles, OIDC, IRSA                            |
| How do you store passwords?        | Secrets Manager or Parameter Store               |
| How do you monitor AWS activities? | CloudTrail                                       |
| How do you detect threats?         | GuardDuty                                        |
| How do you encrypt data?           | KMS and TLS                                      |

**My suggestion:** In your interview, give detailed examples of three implementations you have actually performed: IAM Roles with OIDC for EKS Pods, VPC Security Groups and private subnets, and S3 bucket security. These connect directly to your hands-on AWS project.

# **Q13. How do you provide S3 access from one AWS account to another?**

**Answer:**

We can provide cross-account access to an S3 bucket using two approaches:

1. S3 Bucket Policy.
2. IAM Role with AssumeRole.

Let's understand both approaches.

## **1. Method 1: Using S3 Bucket Policy**

Suppose we have two AWS accounts:

- **Account A:** Owns the S3 bucket.
- **Account B:** Needs access to the S3 bucket.

We can provide access by configuring a bucket policy in Account A.

**Steps:**

1. In Account A, open the S3 bucket.
2. Configure the bucket policy to allow the IAM Role ARN from Account B.
3. Specify only the required permissions, such as `s3:GetObject`.
4. In Account B, attach an IAM Policy to the IAM Role allowing access to the S3 bucket.
5. Now the IAM Role in Account B can access the S3 bucket in Account A.

**Important:** Both accounts must allow the required access. The bucket policy alone is not sufficient for this cross-account IAM role access pattern.

## **2. Method 2: Using IAM Role and AssumeRole (Preferred)**

In this approach, we create an IAM Role in Account A and allow Account B to assume that role.

**Steps:**

1. In Account A, create an IAM Role.
2. Configure its Trust Policy to allow the required IAM User or IAM Role from Account B to assume it.
3. Attach an IAM Policy to the role with the required S3 permissions.
4. In Account B, configure permission for its IAM identity to perform `sts:AssumeRole` on the role in Account A.
5. Account B assumes the role using AWS STS.
6. AWS STS provides temporary security credentials.
7. Using these temporary credentials, Account B can access the S3 bucket in Account A.

The advantage is that we don't need to store permanent AWS Access Keys and Secret Keys.

## **3. Important: What if the S3 bucket uses KMS encryption?**

If the S3 bucket is encrypted using a customer-managed KMS key, we must also update the KMS key policy to allow the cross-account role to use the required KMS permissions.

Otherwise, even if S3 permissions are correct, access to the objects can fail.

## **4. Interview-ready answer**

We can provide S3 access from one AWS account to another using cross-account access.

There are two approaches: using an S3 bucket policy and using an IAM Role with AssumeRole.

For example, suppose Account A owns an S3 bucket, and Account B needs to access it.

In the first approach, we configure the S3 bucket policy in Account A to allow the IAM Role from Account B. We also attach the required S3 permissions to that IAM Role in Account B.

In the second approach, which is commonly preferred for temporary cross-account access, we create an IAM Role in Account A and configure its trust policy to allow Account B to assume that role.

Then Account B assumes the role using AWS STS and receives temporary security credentials. Using those credentials, it can access the S3 bucket based on the permissions attached to the role.

One important point is that if the S3 bucket is encrypted using a customer-managed KMS key, we must also configure the KMS key policy to allow the required cross-account access.

This way, we can provide secure cross-account S3 access without sharing permanent credentials.

## **5. Important interview points**

| Component      | Purpose                                |
| -------------- | -------------------------------------- |
| Bucket Policy  | Allows access to the S3 bucket         |
| Trust Policy   | Defines who can assume the IAM Role    |
| IAM Policy     | Defines what S3 actions are allowed    |
| AWS STS        | Provides temporary credentials         |
| KMS Key Policy | Allows access to KMS-encrypted objects |

**Remember this simple concept:**

- Account A = S3 bucket owner.
- Account B = Account requesting access.
- IAM Role = Provides access.
- Trust Policy = Who can assume the role.
- Permission Policy = What they can access.
- STS = Provides temporary credentials.