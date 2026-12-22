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
