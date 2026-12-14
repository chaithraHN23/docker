# 1) Can you write a Shell script to monitor memory utilization? Can you explain the logic first?

The logic is to monitor the system's memory utilization using the free command.

First, I will retrieve the total memory and available memory from the system.

Then I will calculate the used memory by subtracting the available memory from the total memory.

After that, I will calculate the memory utilization percentage.

Finally, I will compare the utilization percentage against a predefined threshold. If the memory utilization exceeds the threshold, I will generate an alert; otherwise, I will print that memory utilization is normal.

Linux memory and monitoring commands

Command	Purpose

free -h	--- Displays RAM in human-readable format (MB/GB)

free -g	--- Displays RAM in GB

free -m	--- Displays RAM in MB

top	     --- Real-time CPU, RAM and process monitoring

htop	--- Interactive process and resource monitoring

cat /proc/meminfo	--- Displays detailed memory information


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

I will carefully review the execution plan before running terraform apply, to ensure Terraform does not unnecessarily recreate or destroy existing resources.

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

If the S3 bucket uses SSE-KMS encryption, I will check whether the EC2 IAM role has the required KMS permissions, especially kms:GenerateDataKey. I will also verify the KMS key policy to ensure that the role is allowed to use the encryption key. If these permissions are missing, the upload can fail with Access Denied.

**SSE-KMS Encryption**

Encryption means converting readable data into a protected format so unauthorized people cannot read it.

For example, suppose your application uploads a file to S3 containing sensitive customer information.

Your organization wants that file to be encrypted.

S3 supports different encryption options.
- SSE-S3 – S3 manages the encryption keys.
- SSE-KMS – AWS KMS manages the encryption keys.
- DSSE-KMS – Dual-layer server-side encryption using KMS.

**The JSON structure of an IAM policy and an S3 bucket policy is almost the same. Both use the same policy language and elements.**

However, the main difference is where the policy is attached and how the Principal is specified.

1. IAM Policy (Attached to IAM Role)

Example: You attach this policy to the IAM role used by your EC2 instance.
{
  "Version": "2012-10-17",

  "Statement": [

    {

      "Effect": "Allow",

      "Action": "s3:PutObject",

      "Resource": "arn:aws:s3:::my-devops-bucket/*"
    }
  ]
}


Here:
- Effect: Allow
- Action: s3:PutObject
- Resource: Objects inside the S3 bucket.
- Principal: Not required because the policy is attached directly to the IAM role.

2. S3 Bucket Policy (Attached to S3 Bucket)

Example: You attach this policy directly to the S3 bucket.

{
  "Version": "2012-10-17",

  "Statement": [

    {

      "Effect": "Allow",

      "Principal": {

        "AWS": "arn:aws:iam::123456789012:role/EC2-S3-Role"

      },

      "Action": "s3:PutObject",

      "Resource": "arn:aws:s3:::my-devops-bucket/*"
    }
  ]
}


Here:
- Effect: Allow
- Principal: Specifies which IAM role can access the bucket.
- Action: s3:PutObject
- Resource: Objects inside the S3 bucket.


Interview tip
Remember this:
- IAM policy: Defines what an IAM identity is allowed to do.
- Bucket policy: Defines who can access an S3 bucket and what actions they can perform.

**If an EC2 IAM role has s3:PutObject permission, but the S3 bucket policy does not contain any Allow statement for that role, can the EC2 instance upload an object?**

It depends on the account boundary.

Scenario 1: Same AWS account

Suppose:

- EC2 IAM role has s3:PutObject Allow.
- S3 bucket has no explicit Allow statement for that role.
- Both belong to the same AWS account.

Result: Upload succeeds, provided there are no explicit Deny statements or other restrictions.

Why? Because an identity-based IAM policy can authorize access to an S3 bucket in the same account. A separate bucket policy Allow is not mandatory.

Scenario 2: Different AWS accounts

Suppose:
- EC2 IAM role belongs to Account A.
- S3 bucket belongs to Account B.
- IAM role has s3:PutObject Allow.
- Bucket policy does not allow that external role.
Result: Upload fails.

Cross-account access generally requires authorization from both the identity-based policy and the resource-based policy.

Remember this rule
Scenario	Bucket policy Allow required?
Same account	Not necessarily
Cross-account	Yes, generally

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

**Important Kubernetes interview point Remember that Rolling Update does not automatically guarantee zero downtime.**

For reliable zero-downtime deployment, we should also configure:
1. Readiness probes.
2. Appropriate replica count (at least two for basic redundancy).
3. maxUnavailable: 0 where appropriate.
4. Proper graceful shutdown.
5. Load balancer or Service health checks.
6. Backward-compatible application changes.

**Next mock interview question, Suppose you are deploying a new version using the Rolling Update strategy. Suddenly, the new pods start failing because of an application error. What will happen to the existing old pods? Will Kubernetes automatically roll back to the previous version?**

If the new pods start failing during a Rolling Update because of an application error, the existing old pods may continue running and serving traffic.

Kubernetes will check the readiness and health of the new pods. If the new pods are not ready, they will not receive traffic through the Service.

The deployment rollout may get stuck because the new pods are failing.

In this situation, I will check the pod status, describe the pods, and check the application logs to identify the issue.

If the issue cannot be fixed immediately, I will manually roll back to the previous stable version using the kubectl rollout undo command.

This helps restore the previous application version and maintain application availability, provided the old replicas are still healthy.

**Important commands** 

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

# 8) An application pod is ready, but another pod cannot access it through its Kubernetes service. How will you troubleshoot it? 

If an application pod is running and Ready, but another pod cannot access it through the Kubernetes Service, I would troubleshoot the issue step by step.

First, I would check whether the Kubernetes Service is configured correctly using kubectl describe svc. I would verify whether the Service selector matches the labels of the application pods.

Second, I would check the Service endpoints using kubectl get endpoints or kubectl get endpointslices to verify whether the Service is correctly identifying the backend pods.

Third, I would verify the Service port and targetPort configuration to ensure that traffic is forwarded to the correct application container port.

Fourth, I would check Network Policies to verify whether ingress and egress traffic is allowed between the source pod and destination pod.

Fifth, I would check whether the application is actually listening on the expected port and verify connectivity from the source pod.

Based on these checks, I would identify whether the issue is related to Service configuration, port mapping, Network Policy, or application connectivity and fix it.

**2. Practical troubleshooting commands**

Step	Command	What to check

1	kubectl get pods --show-labels	
Pod labels

2	kubectl describe svc my-service	
Service selector and ports

3	kubectl get endpoints my-service	
Backend pod IPs

4	kubectl get endpointslices	
Service backend endpoints

5	kubectl get networkpolicy	
Network restrictions

6	kubectl logs pod-name	
Application errors


**3. Understand the traffic flow**
lemonkai.github.io


For example:
- Pod A wants to communicate with Pod B.
- Pod A sends a request to the Kubernetes Service.
- The Service checks its selector.
- The Service identifies matching backend pods through endpoints.
- Traffic is forwarded to the destination pod's targetPort.
If the Service selector doesn't match the destination pod labels, the Service may have no endpoints.

**4. Important interview follow-up, Suppose:- Your application pod is Running and Ready. - Your Kubernetes Service is also created successfully. - But when you execute kubectl get endpoints my-service, it shows <none>. What is the actual problem, and how will you fix it?**

**1. What does an Endpoint mean in Kubernetes?**

An Endpoint represents the IP address and port of a backend pod selected by a Kubernetes Service.

In simple words:

Service → Endpoint → Application Pod

The Service uses its selector to identify which pods should receive traffic.

**2. Why does kubectl get endpoints show NONE?**

Suppose you have an application pod with these labels:

labels:

  app: nginx


But your Service has this selector:

selector:

  app: apache


Here, the labels are not matching.

- Pod label: 
app: nginx

- Service selector: 
app: apache

Because the labels don't match, Kubernetes cannot identify the backend pod.

Therefore, when you execute:
kubectl get endpoints my-service


You will see:

NAME         ENDPOINTS

my-service   <none>


**3. How do you troubleshoot and fix it?**

Step 1: Check pod labels
kubectl get pods --show-labels


Step 2: Check Service selector
kubectl describe svc my-service


Step 3: Compare the labels and selectors.

Step 4: Correct the Service selector so that it matches the pod labels.

For example:

apiVersion: v1

kind: Service

metadata:

  name: my-service

spec:

  selector:

    app: nginx

  ports:

    - port: 80

      targetPort: 8080


Step 5: Verify endpoints again.
kubectl get endpoints my-service


Now the matching pod IP and port should appear, assuming the pod is Ready and other Service requirements are satisfied.

**4. Interview-ready answer**

"If the Service endpoints show NONE, first I will check the pod labels using kubectl get pods --show-labels. Then I will describe the Service and verify whether its selector matches the application pod labels.

If there is a mismatch, I will correct the Service selector. After that, I will verify the endpoints again. Once the pod IP appears in the endpoints, the Service can forward traffic to that backend, provided the application port and network connectivity are correct."

# 9) If an EKS application has 20 pods behind an Application Load Balancer and around 20% of requests are returning HTTP 502, even though all pods are running, I would troubleshoot it step by step.

First, I would check the ALB target group and verify whether all the backend targets are healthy.

Second, I would check the target group health checks, including the health check path, port, and success codes.

Third, I would verify the ALB listener rules and the target group port configuration.

Fourth, I would check the Kubernetes Service and Ingress configuration to ensure that the traffic is forwarded to the correct backend pods and ports.

Fifth, I would check the application logs of the affected pods to identify connection refused errors, application crashes, or slow responses.

I would also check the ALB CloudWatch metrics, particularly HTTPCode_ELB_5XX_Count and HTTPCode_Target_5XX_Count, to identify whether the 502 errors are generated by the load balancer or the backend application.

Finally, based on the findings, I would fix the unhealthy targets, incorrect port mappings, or application-level issues."
2. Understand the traffic flow








aws.amazon.com


The traffic flow is:
1. User sends an HTTP request.
2. Request reaches the Application Load Balancer.
3. ALB listener evaluates the listener rules.
4. ALB forwards the request to the target group.
5. Target group forwards traffic to the EKS application pods.
6. Application processes the request and returns the response.

Important production-level concept
There are two important CloudWatch metrics:
- HTTPCode_ELB_5XX_Count: 5XX errors generated by the ALB.
- HTTPCode_Target_5XX_Count: 5XX errors returned by backend targets.
A 502 can occur due to backend connection problems, unexpected or invalid responses, or target-side failures.

Also, remember that a pod being Running does not necessarily mean the application inside it is healthy.

# 10) What are your roles and responsibilities in your current project?

My role in the project was AWS DevOps Engineer.

My primary responsibilities included monitoring and maintaining Jenkins CI/CD pipelines, supporting application deployments, and troubleshooting build and deployment failures.

I was responsible for monitoring scheduled and triggered Jenkins builds, checking pipeline execution status, and identifying issues during different stages such as code checkout, build, testing, Docker image creation, and deployment.

I also worked with Docker for containerizing applications and Kubernetes, particularly EKS, for deploying and managing application workloads.

From the AWS side, I worked with services like EC2, S3, IAM, VPC, CloudWatch, and ECR.

I was also involved in monitoring application health, checking pod status, troubleshooting deployment issues, and coordinating with development teams whenever application-related issues occurred.

Overall, my responsibilities were focused on CI/CD pipeline monitoring, deployment support, infrastructure monitoring, and production troubleshooting.


# 11) How do you utilize Kubernetes in your current project?

This is where you should explain practical activities rather than giving a definition of Kubernetes.

In our project, we use Kubernetes, particularly Amazon EKS, to deploy and manage containerized applications.

We build Docker images through Jenkins pipelines and push those images to Amazon ECR.

Once the image is available in ECR, we deploy the application into the EKS cluster using Kubernetes deployment manifests.

We use Deployments to manage application replicas, Services to expose applications internally, and Ingress with an AWS Application Load Balancer for external access.

During deployments, we use Rolling Update strategies to minimize downtime.

From the operational side, I monitor pod status using kubectl commands, check application logs, troubleshoot issues such as CrashLoopBackOff, ImagePullBackOff, and pod connectivity issues.

I also check CPU and memory utilization and verify whether the application is healthy after deployment.

So, mainly, we use Kubernetes for application deployment, scaling, service discovery, and maintaining application availability.


# 12) How would you add security scanning to your CI/CD pipelines? Suppose your CI/CD, like deploy Docker images without security checks, okay? How would you introduce DevSecOps scanning here So if for Docker

First, I would integrate security scanning tools into the existing Jenkins CI/CD pipeline so that security checks happen before deploying the application.

I would introduce different types of security scanning at different stages.

1. Gitleaks: I would use Gitleaks to scan the source code for exposed secrets, such as AWS access keys, passwords, API tokens, and credentials.

2. SonarQube: I would integrate SonarQube for static code analysis to identify code vulnerabilities, bugs, and code quality issues.

3. Trivy: After building the Docker image, I would use Trivy to scan the image for operating system and application dependency vulnerabilities.

4. Dependency scanning: I would also scan third-party libraries and dependencies for known vulnerabilities.

If critical vulnerabilities are identified, I would configure the Jenkins pipeline to fail the build and prevent the image from being deployed.

Only after the required security checks pass would I allow the pipeline to proceed with deployment to the EKS cluster.

**2. Where do we integrate these tools in Jenkins?**

1. Git Checkout

Fetch source code from GitHub

2. Gitleaks

Secret scanning

3. SonarQube

SAST and code quality analysis

4. Build Application

Maven / Gradle

5. Docker Build + Trivy

Container image vulnerability scanning

6. Push Image to ECR

7. Deploy to EKS

Only after security gates pass


# 13) What is SAST?

SAST stands for Static Application Security Testing.

It is a security testing method used to analyze application source code without executing the application.

It helps identify security vulnerabilities in the code before deployment.

Examples of tools:

- SonarQube
- Checkmarx
- Fortify
- Semgrep

For example, SAST can help identify:

- SQL injection vulnerabilities.
- Hardcoded passwords.
- Insecure coding practices.
- Potential security weaknesses.

Remember: SAST = Testing source code without executing the application.

**4. Understand the difference between these tools**

Tool	Purpose

SonarQube	-- Static code analysis and SAST
Trivy	-- Container, filesystem and dependency vulnerability scanning
Gitleaks	-- Detect exposed secrets
OWASP -- Dependency-Check	Identify vulnerable dependencies
OWASP ZAP	-- Dynamic application security testing (DAST)

One important distinction: Trivy scans the built Docker image, not just the Dockerfile. It can also scan Dockerfiles for configuration issues.

**5. Example Jenkinsfile**

Here is a simplified example of how you can integrate these tools:

pipeline {
    
    agent any

    stages {
        stage('Git Checkout') {
            steps {
                git 'https://github.com/example/app.git'
            }
        }

        stage('Secret Scanning') {
            steps {
                sh 'gitleaks detect --source . --exit-code 1'
            }
        }

        stage('SAST - SonarQube') {
            steps {
                sh 'mvn clean verify sonar:sonar'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t myapp:latest .'
            }
        }

        stage('Trivy Image Scan') {
            steps {
                sh 'trivy image --exit-code 1 --severity HIGH,CRITICAL myapp:latest'
            }
        }

        stage('Push to ECR') {
            steps {
                echo 'Push image to Amazon ECR'
            }
        }

        stage('Deploy to EKS') {
            steps {
                echo 'Deploy application to EKS'
            }
        }
    }
}
