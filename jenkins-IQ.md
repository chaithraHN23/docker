# 1) Explain your CI/CD flow from code to deployment
In my project, I implemented a CI/CD pipeline using Jenkins, Docker, Kubernetes, and AWS EKS.

First, developers push their application code to GitHub. Jenkins automatically triggers the pipeline using a webhook.

In the build pipeline, Jenkins checks out the latest source code from GitHub. Then it performs code quality analysis using SonarQube and runs unit tests to check whether the application is working correctly.

After successful testing, Jenkins builds the application and creates a Docker image.

Then Jenkins pushes the Docker image to Amazon ECR, which is our container image registry.

Once the image is available in ECR, the deployment pipeline takes over. It updates the Kubernetes deployment manifest with the new image tag and deploys the application to the AWS EKS cluster using kubectl.

Kubernetes pulls the image from ECR and creates or updates the application Pods.

Finally, we verify the deployment by checking the Pod status and application availability. We also monitor the application using CloudWatch.

If any stage fails, the pipeline stops, and we investigate the issue before proceeding.

In this way, we automate the complete process from code commit to application deployment.

# 2) How does Jenkins connect to GitHub and know which repository to pull?
There are two important things we need to configure:

1. Authentication – How Jenkins gets permission to access GitHub.
2. Repository configuration and trigger – How Jenkins knows which repository to pull and when to start the pipeline.

**1. How does Jenkins authenticate with GitHub?**

First, we need to establish a connection between Jenkins and GitHub.

For authentication, we can use:

- GitHub Personal Access Token (PAT).
- SSH Key.
- GitHub App credentials.
We store these credentials securely in the Jenkins Credentials Store.

When Jenkins needs to pull the source code, it uses the stored credentials to authenticate with GitHub.

We reference the credentials using their ID in the Jenkins job or pipeline configuration. We should never hardcode credentials inside the Jenkinsfile.

**2. How does Jenkins know which repository to pull?**
We configure the GitHub repository URL in the Jenkins job.

For example:

https://github.com/company/my-application.git

When creating a Jenkins Pipeline job, we select Pipeline script from SCM.

Then we provide the following details:

- SCM: Git
- Repository URL: GitHub repository URL.
- Credentials: Jenkins credentials ID.
- Branch: main or develop.
- Script Path: Jenkinsfile.
Now Jenkins knows exactly which repository, branch, and Jenkinsfile it needs to use.

**3. How does Jenkins automatically trigger when code is pushed?**

We configure a GitHub Webhook.

The process is:

1. A developer pushes code to GitHub.
2. GitHub sends a webhook notification to Jenkins.
3. Jenkins receives the notification through its GitHub webhook endpoint.
4. Jenkins triggers the configured pipeline.
5. Jenkins checks out the source code using the stored credentials.
6. The pipeline starts executing the Jenkinsfile.

Example webhook URL:

http://<jenkins-url>/github-webhook/

# **Q20. How do you handle secrets in CI/CD pipelines?**

## **1. What are secrets in CI/CD?**

Secrets are sensitive information required by applications and pipelines to communicate with different services.

For example:

- AWS Access Keys and Secret Keys.
- Database usernames and passwords.
- GitHub Personal Access Tokens.
- Docker Registry credentials.
- SSH private keys.
- API tokens.

We need to store these securely because exposing them can lead to unauthorized access.

## **2. How do you handle secrets in Jenkins?**

In my CI/CD pipeline, I handle secrets using the Jenkins Credentials Store and AWS Secrets Manager.

**Step 1: Never hardcode secrets**

I never store passwords, access keys, or tokens directly in the Jenkinsfile or application code.

**Step 2: Use Jenkins Credentials**

I store sensitive credentials in the Jenkins Credentials Store.

For example, GitHub credentials, Docker registry credentials, and other required credentials.

**Step 3: Use credentials in the pipeline**

I use the `withCredentials` block to securely access credentials during pipeline execution.

Example:

```
pipeline {
    agent any

    stages {
        stage('Login to Docker') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'docker-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                    echo "$DOCKER_PASS" | docker login \
                    -u "$DOCKER_USER" --password-stdin
                    '''
                }
            }
        }
    }
}
```

Here, Jenkins retrieves the credentials securely using the credentials ID instead of storing the actual username and password in the Jenkinsfile.

**Step 4: Use AWS Secrets Manager**

For application secrets such as database passwords and API credentials, I can use AWS Secrets Manager.

The application retrieves the required secrets at runtime using an IAM Role with appropriate permissions.

**Step 5: Use IAM Roles instead of Access Keys**

For Jenkins running on AWS, I prefer IAM Roles and temporary credentials instead of storing permanent AWS Access Keys and Secret Keys.

For EKS workloads, I can use OIDC-based IAM access.

## **3. How to explain in an interview**

In my CI/CD pipeline, I handle secrets securely using Jenkins Credentials Store and AWS Secrets Manager.

First, I never hardcode sensitive information such as passwords, AWS Access Keys, Secret Keys, or GitHub tokens inside the Jenkinsfile or application code.

I store the required credentials in the Jenkins Credentials Store and access them inside the pipeline using the withCredentials block.

For example, when Jenkins needs to connect to Docker Hub or GitHub, it retrieves the credentials securely using the credentials ID.

For application-level secrets, such as database passwords and API credentials, I use AWS Secrets Manager. The application retrieves these secrets at runtime using an IAM Role with the required permissions.

I also prefer IAM Roles and temporary credentials instead of storing permanent AWS Access Keys and Secret Keys.

Finally, I make sure secrets are not exposed in pipeline logs, Docker images, or Git repositories.

This helps us protect sensitive information throughout the CI/CD process.

## **4. Important interview points**

| Practice            | Purpose                                         |
| ------------------- | ----------------------------------------------- |
| Jenkins Credentials | Securely store pipeline credentials             |
| `withCredentials`   | Access credentials inside Jenkins pipeline      |
| AWS Secrets Manager | Store and retrieve application secrets          |
| IAM Roles           | Avoid permanent AWS credentials                 |
| OIDC                | Obtain temporary credentials through federation |
| Secret Rotation     | Regularly update sensitive credentials          |
| Masking             | Prevent secrets from appearing in logs          |

## **5. What should we never do?**

- Never hardcode passwords in Jenkinsfiles.
- Never commit `.env` files containing secrets to GitHub.
- Never store secrets inside Docker images.
- Never print passwords or tokens in Jenkins console logs.
- Never share AWS Access Keys between applications unnecessarily.

Remember for interviews

**Jenkins Credentials → Pipeline secrets**

**AWS Secrets Manager → Application secrets**

**IAM Roles + OIDC → Temporary AWS credentials**

**Main principle: Secrets should never be hardcoded, committed to Git, or exposed in logs.**