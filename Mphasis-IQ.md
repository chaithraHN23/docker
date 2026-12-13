# 1) Can you write a Shell script to monitor memory utilization? Can you explain the logic first?

The logic is to monitor the system's memory utilization using the free command.

First, I will retrieve the total memory and available memory from the system.

Then I will calculate the used memory by subtracting the available memory from the total memory.

After that, I will calculate the memory utilization percentage.

Finally, I will compare the utilization percentage against a predefined threshold. If the memory utilization exceeds the threshold, I will generate an alert; otherwise, I will print that memory utilization is normal.


#!/bin/bash

*Set memory threshold*

THRESHOLD=80

*Get total memory*

TOTAL_MEM=$(free -m | awk '/Mem:/ {print $2}')

*Get available memory*

AVAILABLE_MEM=$(free -m | awk '/Mem:/ {print $7}')

*Calculate used memory*

USED_MEM=$((TOTAL_MEM - AVAILABLE_MEM))

*Calculate memory utilization percentage*

MEM_USAGE=$((USED_MEM * 100 / TOTAL_MEM))

echo "Total Memory: ${TOTAL_MEM} MB"

echo "Used Memory: ${USED_MEM} MB"

echo "Memory Utilization: ${MEM_USAGE}%"

*Check memory threshold*

if [ "$MEM_USAGE" -ge "$THRESHOLD" ]; then
    echo "WARNING: Memory utilization is above ${THRESHOLD}%"
else
    echo "Memory utilization is normal."
fi

**Example output:**

Total Memory: 16000 MB

Used Memory: 13500 MB

Memory Utilization: 84%

WARNING: Memory utilization is above 80%

# 2) Can you give some example of Terraform meta arguments Meta arguments

1. Terraform Meta-Arguments

There are 8 important meta-arguments to understand:

Meta-Argument	Purpose

count	Creates multiple instances of a resource.

for_each	- Creates multiple resources using a map or set of strings.

depends_on	- Defines explicit dependencies between resources.

provider	- Specifies which provider configuration to use.

lifecycle	- Controls the lifecycle behavior of resources.

provisioner	- Executes scripts or commands during resource creation or destruction.

# 3) Suppose in Terraform you have planned process was running. But you want to ensure VPC and subnet are never destroyed. How do you achieve this?

We can achieve this by using the prevent_destroy lifecycle meta-argument in Terraform.

For example, if I want to ensure that my VPC and subnet are never accidentally destroyed, I will configure prevent_destroy = true inside the lifecycle block of both resources.

If someone tries to destroy these resources using terraform destroy or modifies the configuration in a way that requires their replacement, Terraform will generate an error and prevent the destruction.

This helps protect critical infrastructure such as VPCs and subnets from accidental deletion.

# 4) Suppose Terraform state stored in S3 is accidentally deleted. Now Terraform wants to create, recreate existing AWS resources. How would you recover it? 

If my Terraform state file stored in an S3 remote backend is accidentally deleted, Terraform may consider the existing AWS resources as unmanaged because it cannot find their state information.

First, I will check whether S3 bucket versioning is enabled.
- If versioning is enabled, I can recover the previous version of the Terraform state file from the S3 bucket by restoring the appropriate version.
- If versioning is not enabled, I will check whether I have a local backup of the Terraform state file, such as terraform.tfstate.backup.
- If a valid backup is available, I will restore it and configure the remote backend properly.
After restoring the state file, I will run terraform init and terraform plan to verify that Terraform recognizes the existing infrastructure.

I will carefully review the execution plan before running terraform apply, to ensure Terraform does not unnecessarily recreate or destroy existing resources."
2. Practical commands
Step 1: Check S3 bucket versioning
aws s3api get-bucket-versioning \
  --bucket my-terraform-state


Step 2: List available versions
aws s3api list-object-versions \
  --bucket my-terraform-state \
  --prefix terraform.tfstate


Step 3: Restore the previous state file version
aws s3api get-object \
  --bucket my-terraform-state \
  --key terraform.tfstate \
  --version-id VERSION_ID \
  terraform.tfstate


Step 4: Initialize Terraform
terraform init


Step 5: Verify the state and plan
terraform state list
terraform plan


3. Important interview follow-up
Interviewer: What if both the S3 state file and local backup are deleted?


"In that case, I would recover the state by importing the existing AWS resources into Terraform using terraform import or Terraform import blocks. This allows Terraform to start tracking the existing infrastructure again without recreating it."

Example:

terraform import aws_vpc.main vpc-123456789

Then I would verify the configuration and state using:
terraform state list
terraform plan


# 5) An EC2 instance suddenly receives Access Denied when uploading an object to S3, despite having an IAM role. How would you troubleshoot it?

I would troubleshoot this issue by checking the IAM permissions and S3 bucket-level permissions.

First, I would verify whether the correct IAM role is attached to the EC2 instance.

Second, I would check the IAM policy attached to that role and verify whether it has the required s3:PutObject permission for the particular S3 bucket.

Third, I would check the S3 bucket policy to ensure that there are no explicit Deny statements blocking the upload.

Fourth, I would check whether there are any permission boundaries, AWS Organizations SCPs, or session policies restricting access.

Fifth, I would check whether the bucket uses SSE-KMS encryption. If it does, the IAM role also needs the required KMS permissions, such as kms:GenerateDataKey, and potentially kms:Encrypt, depending on the operation.

Finally, I would check CloudTrail logs to identify the exact reason for the Access Denied error.

Based on the findings, I would correct the required permissions and retry the upload.

5. Interview follow-up questions

**Your EC2 instance has an IAM role with s3:PutObject permission. The bucket policy also allows the upload. But still, you are getting Access Denied. The S3 bucket is encrypted using a customer-managed KMS key.**

What could be the issue?

 Let's understand it from the basics.
Why can S3 still give Access Denied?
Suppose:
- EC2 has an IAM role.
- IAM role has s3:PutObject permission.
- S3 bucket policy allows uploading.
- But the S3 bucket uses KMS encryption.
Here, S3 needs permission to use the KMS key to encrypt the uploaded object.

Even though S3 allows the upload, the KMS key might deny the encryption operation.

What should we check?
We need to check two things:

1. IAM role permissions: Does the EC2 IAM role have the required KMS permissions?
   - kms:GenerateDataKey
   - kms:Encrypt (where required)
2. KMS key policy: Does the KMS key policy allow the EC2 IAM role to use that key?

Example IAM policy


{

  "Effect": "Allow",

  "Action": [

    "kms:GenerateDataKey",

    "kms:Encrypt"

  ],

  "Resource": "arn:aws:kms:region:account-id:key/key-id"
  
}

Easy way to remember
Think of it like this:
- IAM policy gives permission to upload the object to S3.
- KMS permission gives permission to encrypt the object.
Both permissions must be satisfied.

Interview-ready answer

"If the S3 bucket uses SSE-KMS encryption, I will check whether the EC2 IAM role has the required KMS permissions, especially kms:GenerateDataKey. I will also verify the KMS key policy to ensure that the role is allowed to use the encryption key. If these permissions are missing, the upload can fail with Access Denied.


# 6) A private subnet cannot access the internet, even though a NAT Gateway is available. How would you troubleshoot it?


I would troubleshoot this issue step by step.

1. First, I would check the private subnet's route table and verify whether the default route 0.0.0.0/0 points to the NAT Gateway.

2. Second, I would check whether the NAT Gateway is deployed in a public subnet and whether that public subnet has a route to the Internet Gateway.

3. Third, I would verify whether the NAT Gateway is in the Available state and has an Elastic IP address assigned.

4. Fourth, I would check the Network ACLs associated with both public and private subnets to ensure that inbound and outbound traffic is allowed.

5. Fifth, I would check the security groups attached to the EC2 instances to ensure outbound internet traffic is allowed.

6. Finally, I would verify DNS resolution and check whether the instance can reach an external IP address.

Based on these checks, I would identify the issue and fix the required network configuration."

# 7) Suppose you have to deploy a new application version in Kubernetes without downtime. Which deployment strategy would you use?

I would use the Rolling Update deployment strategy because it allows us to gradually replace the old application pods with new application pods without stopping the entire application.

Kubernetes will gradually terminate old pods and create new pods based on the configured maxSurge and maxUnavailable values.

During the deployment, some old and new pods will be running simultaneously, so users can continue accessing the application.

I would also configure readiness probes to ensure that traffic is sent only to healthy application pods.

**B. Blue-Green Deployment**

- Blue represents the old application version.
- Green represents the new application version.
- Both environments run simultaneously.
- Once testing is successful, traffic switches from Blue to Green.
- Requires more infrastructure resources.
- Rollback is easier because we can switch traffic back to Blue, provided the old version remains compatible with shared data and dependencies.

**C. Canary Deployment**

- Initially deploy the new version to a small percentage of users.
- Monitor application metrics, errors, latency and performance.
- If everything is healthy, gradually increase traffic to the new version.
- If problems occur, stop the rollout or roll back.
Useful for applications where we want to validate a new version with real user traffic before a complete release.

Canary deployments generally require traffic-splitting support through an ingress controller, service mesh, or progressive delivery tool.

**Important Kubernetes interview point
Remember that Rolling Update does not automatically guarantee zero downtime.

For reliable zero-downtime deployment, we should also configure:
1. Readiness probes.
2. Appropriate replica count (at least two for basic redundancy).
3. maxUnavailable: 0 where appropriate.
4. Proper graceful shutdown.
5. Load balancer or Service health checks.
6. Backward-compatible application changes.**

**Next mock interview question

Suppose you are deploying a new version using the Rolling Update strategy. Suddenly, the new pods start failing because of an application error.

What will happen to the existing old pods? Will Kubernetes automatically roll back to the previous version?**

If the new pods start failing during a Rolling Update because of an application error, the existing old pods may continue running and serving traffic.

Kubernetes will check the readiness and health of the new pods. If the new pods are not ready, they will not receive traffic through the Service.

The deployment rollout may get stuck because the new pods are failing.

In this situation, I will check the pod status, describe the pods, and check the application logs to identify the issue.

If the issue cannot be fixed immediately, I will manually roll back to the previous stable version using the kubectl rollout undo command.

This helps restore the previous application version and maintain application availability, provided the old replicas are still healthy.

Important commands

1. Check deployment status

kubectl get deployments

2. Check rollout status

kubectl rollout status deployment/myapp

3. Check rollout history

kubectl rollout history deployment/myapp

4. Roll back to previous version

kubectl rollout undo deployment/myapp

5. Verify rollback

kubectl rollout status deployment/myapp