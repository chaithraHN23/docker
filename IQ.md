

#  1) How will you design a highly available and fault-tolerant architecture?

"I would design the architecture across multiple Availability Zones to avoid a single point of failure.

First, at the network layer, I would create a VPC with public and private subnets across two or three Availability Zones.

- I would deploy the Application Load Balancer in public subnets to receive incoming traffic from users.
- I would deploy the application servers in private subnets to avoid direct internet exposure.
- The ALB distributes incoming traffic across healthy application instances using health checks.

At the compute layer, I would use an Auto Scaling Group with instances distributed across multiple Availability Zones. If one EC2 instance fails, the Auto Scaling Group detects the unhealthy instance and automatically launches a replacement instance.

At the database layer, I would use Amazon RDS with Multi-AZ deployment. If the primary database instance or its Availability Zone fails, RDS automatically performs failover to the standby database in another Availability Zone.

For containerized and stateless applications, I would use Amazon EKS. Kubernetes provides self-healing capabilities. If a worker node goes down, Kubernetes can reschedule the affected pods onto healthy nodes, provided sufficient cluster capacity is available.

At the storage layer, I would use Amazon S3 because it provides high durability and automatically stores data redundantly across multiple Availability Zones.

Additionally, I would implement CloudWatch monitoring and alarms to identify failures, monitor resource utilization and trigger alerts.

I would also implement regular backups, disaster recovery strategies and infrastructure redundancy to minimize downtime.

So, by combining these services, we can achieve high availability, fault tolerance and minimal service disruption."

## **2. Architecture diagram**

[Accelerate Microsoft Workload Modernization on AWS with Softchoice | AWS Partner Network (APN) Blog](https://images.openai.com/static-rsc-4/c24AiUML1UxZpFp9WcLw-qmKpZcV-XILYjtwivD_3FGJdRLUYbC-Jhz05zg0nYuCE_BBoU6qoTvGJzaJHVuXC_Zj3WY5QVy8-7lXJDCDKmdTwymzBVtF9ulw6lgR2cm9WMRf4ibU_pYuGHT8ofRVQZRDdHAIRkxi3xO7QFNsnIw?purpose=inline)

[aws.amazon.com](https://aws.amazon.com/blogs/apn/accelerate-microsoft-workload-modernization-on-aws-with-softchoice/?utm_source=chatgpt.com)


## **3. Important interview points you should know**

Your answer becomes stronger if you understand these failure scenarios.

| Component          | What happens when failure occurs?               |
| ------------------ | ----------------------------------------------- |
| ALB                | Routes traffic to healthy targets.              |
| Auto Scaling Group | Replaces unhealthy EC2 instances.               |
| RDS Multi-AZ       | Performs automatic database failover.           |
| EKS                | Recreates/reschedules pods when possible.       |
| S3                 | Provides redundant storage and high durability. |
| CloudWatch         | Monitors and alerts on failures.                |

## **4. Additional concepts to mention in advanced interviews**

These are important when the interviewer asks how you make the architecture more fault tolerant.

- **Circuit Breaker:** Stops repeated requests to a failing downstream service and allows recovery.
- **Bulkhead Pattern:** Isolates application components so failure in one component doesn't bring down the entire application.
- **Retry Mechanism:** Retries failed requests with exponential backoff.
- **Health Checks:** Detects unhealthy instances and removes them from traffic.
- **Route 53:** Can route traffic across multiple regions for disaster recovery.
- **Backup and Restore:** Helps recover data in case of accidental deletion or corruption.

## **5. Let's check your interview understanding**

I will ask you a follow-up question as an interviewer.

Interview follow-up

**Suppose you have deployed your application across two Availability Zones. Suddenly, Availability Zone 1 goes completely down.**

1. What happens to the incoming traffic?
2. What happens to the EC2 instances running in AZ1?
3. What happens to the database?
4. Will your application continue running without downtime?

Suppose Availability Zone 1 goes completely down.

First, the Application Load Balancer performs health checks on the registered targets. If the instances in Availability Zone 1 become unhealthy, the load balancer stops routing incoming traffic to those unhealthy instances.

The instances running in Availability Zone 1 may become unreachable.

However, we have already deployed our application across Availability Zone 2. So the ALB continues routing incoming traffic to the healthy application instances in Availability Zone 2.

For the database layer, if we are using Amazon RDS Multi-AZ, AWS automatically performs a failover from the primary database to the standby database in another Availability Zone.

Therefore, the application can continue serving requests even if one Availability Zone goes down, provided the remaining zone has sufficient capacity and all dependencies are available."


 # 2) What is state locking and how do you prevent it?

State locking is Terraform's way of preventing two people (or two pipeline runs) from modifying infrastructure at the same time. When you run terraform apply, Terraform puts a lock on the state file. If someone else tries to run apply simultaneously, they get a lock error and their run is blocked until the first one finishes.
Without locking, two concurrent applies could read the same state, make conflicting changes, and corrupt your infra or state file. Very bad in team environments.

**How it works with S3 + DynamoDB backend (what we use):**

State file lives in S3
Lock is managed by a DynamoDB table — Terraform writes a lock entry with the operation ID when it starts, deletes it when done

Setup:

terraform {
    
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "ap-south-1"
    dynamodb_table = "terraform-state-lock"  # This enables locking
    encrypt        = true
  }

}

DynamoDB table needs a primary key named LockID (string type). That's it.
What to do if you're stuck in a lock? Sometimes a pipeline crashes mid-apply and the lock isn't released. 

You'll see:

Error: Error locking state: Error acquiring the state lock
Lock ID: xxxxx-xxxx-xxxx

You can manually release it:
terraform force-unlock LOCK_ID

But be careful — only do this if you're 100% sure no other apply is actually running. I've seen people force-unlock while another apply was in progress and it caused a partial state corruption. Always verify first.

Understood. I'll give you answers in the way you would actually speak to an interviewer, not like textbook definitions.

For example, for **Different Types of Docker Volumes**, your interview answer should be:

# 3) What are the different types of Docker volumes?

Docker provides three types of storage mechanisms: **Named Volumes, Bind Mounts, and tmpfs Mounts.**

The main purpose of these storage mechanisms is to persist data outside the container so that data is not lost when a container is deleted.

### **1. Named Volumes**

Named volumes are managed by Docker. We use them when we want to store application data permanently, especially database data.

- Data is stored outside the container.
- Even if the container is deleted, the data remains in the volume.
- Multiple containers can share the same volume.

**Real-time project example:**

In our microservices project, we used a named volume for the MySQL database container. Whenever the database container was deleted or recreated, the existing database data remained safe because it was stored in a Docker volume.

Command:

```
docker volume create mysql-data

docker run -d \
  --name mysql-db \
  -v mysql-data:/var/lib/mysql \
  mysql:8
```

docker run -v myvolume:/app/data nginx

Managed by Docker, stored in /var/lib/docker/volumes/. Best for production use. Easy to back up, easy to share between containers.

### **2. Bind Mounts**

Bind mounts allow us to connect a specific directory from the host machine to a directory inside the container.

- Data is stored in the host machine.
- Changes made on the host are reflected inside the container.
- Mainly used in development environments.

**Real-time project example:**

In our project, developers modify application code on their local machines. Instead of rebuilding the Docker image every time, we can use bind mounts to share the source code directly with the application container.

Command:

```
docker run -d \
  -v /home/user/app:/app \
  nginx
```
docker run -v /home/ayush/app:/app nginx

Maps a specific host path to container path. Used heavily in local development — you edit code on host, container sees changes immediately.

Here, `/home/user/app` is the host directory, and `/app` is the container directory.

### **3. tmpfs Mounts**

tmpfs mounts store temporary data in the host machine's memory (RAM), instead of storing it on disk.

- Data is temporary.
- Data does not persist after the container stops.
- Useful for temporary files and sensitive data that should not be written to disk.

**Real-time project example:**

If our application generates temporary files, cache data, or session-related temporary information, we can use tmpfs so that this data is stored in memory rather than persistent disk storage.

Command:

```
docker run -d \
  --tmpfs /app/temp \
  nginx
```
docker run --tmpfs /tmp nginx

Stored in memory only. Disappears when container stops. Good for sensitive data you don't want written to disk — like secrets or session data.

### **Difference between them**

| Feature                                | Named Volume     | Bind Mount              | tmpfs          |
| -------------------------------------- | ---------------- | ----------------------- | -------------- |
| Storage                                | Docker-managed   | Host directory          | RAM            |
| Data persists after container deletion | Yes              | Yes                     | No             |
| Main purpose                           | Database storage | Application development | Temporary data |


### **Anonymous Volumes**

docker run -v /app/data nginx

Docker generates a random name. You don't reference it by name. Honestly, avoid these — they're hard to track and accumulate over time.
In real projects, named volumes for DB data, bind mounts for dev, tmpfs for temporary sensitive stuff.

# 4) Difference between CMD and ENTRYPOINT?

Both define what runs when a container starts. The difference is in how they behave when you pass arguments.

**CMD** is the default command. It can be completely overridden at runtime.

CMD ["python", "app.py"]

docker run myimage bash   # CMD is replaced, bash runs instead

**ENTRYPOINT** is the fixed executable. Arguments you pass at runtime get appended to it, not replace it.

ENTRYPOINT ["python"]
CMD ["app.py"]

docker run myimage other_script.py   # runs: python other_script.py

Real-world usage — if your container is a tool (like a CLI utility), use ENTRYPOINT. If it's a service where you might sometimes want to exec into it and run something else, CMD gives more flexibility. Using both together is the cleanest pattern — ENTRYPOINT for the executable, CMD for default args.


# 5) What is a dangling image?
A dangling image is an image that has no tag and no repository name associated with it. Shows up as <none>:<none> in docker images.

**How it happens** — you build an image with the same tag twice:

docker build -t myapp:latest .   # first build

# ... you make changes ...

docker build -t myapp:latest .   # second build

The second build creates a new image and assigns the latest tag to it. The old image loses its tag and becomes dangling.

Also happens during multi-stage builds when intermediate layers are created.

**Why care?** They consume disk space and accumulate fast on a build server.

Clean them up:
docker image prune          # removes dangling images
docker image prune -a       # removes ALL unused images (careful with this)
docker images -f dangling=true   # lists them first

In Jenkins agents, we run docker image prune -f at the end of every pipeline to keep things clean.

# 6) What is the Difference Between DaemonSet and Deployment in Kubernetes?

**Deployment** is used to manage multiple replicas of an application. Kubernetes ensures the desired number of pods are running across the cluster. These pods can run on any suitable worker node.

If one pod fails, Kubernetes automatically creates a replacement pod.

**Examples:**

- Frontend applications
- Backend microservices
- API servers
- Payment services

### **DaemonSet**

**DaemonSet** ensures that a pod runs on every eligible worker node in the Kubernetes cluster.

Whenever a new worker node is added to the cluster, Kubernetes automatically creates a DaemonSet pod on that node.

If a worker node is removed, its DaemonSet pod is also removed.

- Normally, one pod runs on each eligible node.
- We don't manually specify the number of replicas.
- Kubernetes automatically manages pod placement.
- We use it mainly for node-level monitoring, logging, and networking.

**Examples:**

- Fluentd or Fluent Bit – Collects container logs.
- Prometheus Node Exporter – Collects node-level metrics.
- Datadog Agent – Monitors worker nodes.
- CNI networking agents – Support Kubernetes networking.

### **Difference Between DaemonSet and Deployment**

| Feature        | Deployment                                     | DaemonSet                      |
| -------------- | ---------------------------------------------- | ------------------------------ |
| Purpose        | Runs application replicas                      | Runs pods on eligible nodes    |
| Pod placement  | Any suitable worker node                       | Every eligible node            |
| Replica count  | User defines replicas                          | Automatically managed per node |
| Scaling        | Increase or decrease replicas                  | Changes with eligible nodes    |
| New node added | No automatic pod unless scheduling requires it | Automatically creates a pod    |
| Main usage     | Application workloads                          | Node-level services            |

### **Real-time project example**

In our microservices project, we use **Deployment** to run frontend and backend application pods.

For example, if our payment service needs 5 replicas, we configure 5 replicas in the Deployment. Kubernetes maintains those 5 pods across available worker nodes.

For **DaemonSet**, we use a logging agent such as Fluent Bit.

Suppose our Kubernetes cluster has 3 worker nodes. Fluent Bit runs one pod on each eligible worker node and collects container logs from those nodes.

If we add another worker node, Kubernetes automatically schedules another Fluent Bit pod on that node.

### **One-line summary**

- **Deployment:** Runs the required number of application replicas across the cluster.
- **DaemonSet:** Ensures one pod runs on every eligible node in the cluster.

**Interview tip:** Deployment is mainly used for application workloads, whereas DaemonSet is mainly used for node-level services such as logging, monitoring, and networking.


# 7) How access s3 bucket from pod?

In my project, I used EKS Pod Identity to access an S3 bucket from a Kubernetes pod.

First, I created an IAM policy with the required S3 permissions, such as uploading, downloading and listing objects.

Then, I created an IAM role named EKS-S3-Pod-Role and attached the S3 policy to it. I also configured the trust relationship to allow EKS Pod Identity to assume this role.

Next, I installed the EKS Pod Identity Agent in my EKS cluster.

After that, I created a Kubernetes service account named s3-access-sa and associated it with the IAM role using EKS Pod Identity.

Then, I deployed a pod and specified the service account using the serviceAccountName field in the pod YAML file.

Once the pod was running, EKS Pod Identity provided temporary AWS credentials to the pod.

Finally, I entered the pod using kubectl exec and executed AWS CLI commands to verify the IAM identity and access the S3 bucket.

I tested both uploading and downloading files to make sure the integration was working successfully.

The main advantage is that we don't need to store AWS access keys or secret keys inside the Kubernetes pod. We use temporary credentials, which makes the implementation more secure.

**step to create**

we create an IAM policy that defines what operations the pod can perform on the S3 bucket.
```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::my-demo-bucket"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::my-demo-bucket/*"
    }
  ]
}

```
After creating the IAM policy, I created an IAM role and attached that policy to it. I configured the trust relationship so that the EKS Pod Identity service can provide this role to the appropriate Kubernetes service account.

```

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "pods.eks.amazonaws.com" (Allows the EKS Pod Identity service to assume this role.)
      },
      "Action": [
        "sts:AssumeRole",   (allows the service to obtain temporary AWS credentials.)
        "sts:TagSession"  (Allows session tags to be passed when assuming the role.)
      ]
    }
  ]
}

```



I installed the EKS Pod Identity Agent in my EKS cluster. This agent helps the pods obtain temporary AWS credentials without storing access keys inside the pod.

What EKS Pod Identity Agent have we achieved ?

We have associated the IAM role with the Kubernetes ServiceAccount. Any Pod using this ServiceAccount can obtain temporary AWS credentials through EKS Pod Identity.
we create a Kubernetes service account.

File: s3-serviceaccount.yaml

```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: s3-access-sa
  namespace: default

```  

A service account provides an identity to a pod inside Kubernetes.

We use this identity to associate the pod with the IAM role through EKS Pod Identity.

```
Create an EKS Pod Identity association
What are we doing?

We are telling EKS:

"When a Pod uses the Kubernetes ServiceAccount s3-access-sa in the default namespace, give it temporary AWS credentials associated with the IAM role EKS-S3-Pod-Role."

Our configuration will be:
Setting	Value
Cluster	devops-eks-cluster
Namespace	default
ServiceAccount	s3-access-sa
IAM role	EKS-S3-Pod-Role
1. Open the Pod Identity page
1. Open your EKS cluster: devops-eks-cluster.
2. In the left navigation pane, click Access.
3. Select the Pod Identity tab.
4. Find Pod Identity associations.
5. Click Create.

Amazon EKS
blogs.kratik.dev


2. Configure the association
Enter the following values:
- IAM role: EKS-S3-Pod-Role
- Kubernetes namespace: default
- Kubernetes service account: s3-access-sa
If the role appears in the dropdown, select it.
3. Create the association
Click Create and wait for the association to appear in the list.


```

How to explain in an interview:

After installing the agent, I created a Kubernetes service account named s3-access-sa. This service account acts as the identity for the pod that needs to access the S3 bucket.

Next, I created an EKS Pod Identity association between the Kubernetes service account and the IAM role. This establishes which IAM role should be provided to pods using that service account.

After creating the association, I deployed a pod and specified the service account using the serviceAccountName field. Because the pod uses this service account, EKS Pod Identity can provide the associated IAM role credentials to the pod.

Access the S3 bucket from the pod
Now comes the actual requirement: accessing S3 from inside the pod.

First, enter the pod:
```
kubectl exec -it s3-access-pod -- /bin/sh
```

Inside the pod, execute:
```
aws sts get-caller-identity

```
This command verifies which IAM identity the pod is using.

You should see an assumed-role identity corresponding to EKS-S3-Pod-Role.

Now list the S3 bucket:
```
aws s3 ls s3://my-demo-bucket
```

Upload a file:
```
echo "Hello from EKS Pod" > test.txt

aws s3 cp test.txt s3://my-demo-bucket/
```

Download a file:
```
aws s3 cp s3://my-demo-bucket/test.txt downloaded.txt
```

Verify:
```
cat downloaded.txt
```

If these commands work successfully, our pod can access the S3 bucket.

How to explain it:

Finally, I accessed the running pod using kubectl exec. From inside the pod, I used AWS CLI commands to verify the IAM identity and list the S3 bucket. I also tested uploading and downloading files to confirm that the pod had the required S3 permissions.

# 7) How will you architect your Jenkins pipeline for a microservices project?
In our setup, each microservice has its own Jenkinsfile in its repo. We don't have one giant pipeline for everything — that becomes a mess.

The architecture looks like this:

Jenkins Master on a dedicated EC2, just for orchestration — no builds happen here

Jenkins Agents — either EC2 agents (persistent) or Kubernetes-based ephemeral agents (preferred). With K8s agents, each build spins up a pod, runs the job, and dies. No state pollution between builds

Each microservice repo has its own multibranch pipeline in Jenkins — it auto-discovers branches and PRs

We use a shared library for common stuff — Slack notifications, Docker build/push functions, Helm deploy functions. Every team's Jenkinsfile calls these instead of copy-pasting logic

For the flow: PR raised → Jenkins triggers → build + test → Docker build → push to ECR → deploy to dev/staging → approval gate for prod → deploy to prod.

We also have a separate deployment pipeline from the build pipeline. Build pipeline produces an artifact (image tag). Deployment pipeline takes that tag and deploys. This separation is clean and follows GitOps thinking.

# 8) What are the different stages in your Jenkins pipeline?

Here's roughly what our Jenkinsfile stages look like:
```
stages {
    stage('Checkout')        // Pull code
    stage('Code Quality')    // SonarQube scan
    stage('Unit Tests')      // Run tests, publish results
    stage('Build Docker Image')   // docker build -t
    stage('Image Scan')      // Trivy vulnerability scan
    stage('Push to ECR')     // docker push
    stage('Update Helm Values')  // Update image tag in Helm chart
    stage('Deploy to Dev')   // helm upgrade on dev cluster
    stage('Integration Tests')   // Run smoke/integration tests
    stage('Deploy to Staging')   // helm upgrade on staging
    stage('Manual Approval') // input() step — human approves for prod
    stage('Deploy to Prod')  // helm upgrade on prod cluster
    stage('Post Deployment Checks') // health check endpoint hit
}
```
Post section handles Slack notifications — success/failure/always.

# 9) How do you manage secrets in Jenkins?

Multiple levels:

Jenkins Credentials Store — for basic stuff like Git tokens, Docker registry creds. You add them in Jenkins → Manage → Credentials and reference them in pipeline as withCredentials([...]). These are encrypted at rest.

AWS Secrets Manager — for anything sensitive like DB passwords, API keys. Our Jenkins agents run with an IAM role that has permission to call Secrets Manager. In the pipeline, we do an aws secretsmanager get-secret-value call and inject it as an env variable. Never hardcoded, never in the Jenkinsfile.

HashiCorp Vault — some teams use this. Jenkins has a Vault plugin. You authenticate using AppRole or AWS auth method, pull secrets dynamically. The nice thing is secrets expire automatically.

What we don't do — no secrets in environment variables at the system level, no secrets in SCM, no plaintext in Jenkinsfile. That's how breaches happen.

# 10) Difference between Deployment and StatefulSet?

Deployment is for stateless apps. Pods are interchangeable — if Pod-1 dies and gets replaced, the new pod has a random name and could go to any node. It doesn't matter because all pods are identical and don't store anything locally.

Examples: API servers, web frontends, workers.

StatefulSet is for stateful apps. Each pod has:

A stable, predictable name — mysql-0, mysql-1, mysql-2

A stable network identity — the DNS name is tied to the pod, not just the service

Persistent storage that's tied to that specific pod — if mysql-0 is rescheduled, it reconnects to its own PVC, not mysql-1's

Pods in StatefulSet start and stop in order — mysql-0 comes up before mysql-1. This matters for primary-replica setups.

Examples: Databases (MySQL, Postgres, MongoDB), Kafka, Elasticsearch, Zookeeper.
One line summary: Deployment = cattle (pods are replaceable), StatefulSet = pets (each pod has identity).



