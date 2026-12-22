

**Question: How will you design a highly available and fault-tolerant architecture?**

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


 # What is state locking and how do you prevent it?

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

# **What are the different types of Docker volumes?**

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

# Difference between CMD and ENTRYPOINT?

Both define what runs when a container starts. The difference is in how they behave when you pass arguments.

**CMD** is the default command. It can be completely overridden at runtime.

CMD ["python", "app.py"]

docker run myimage bash   # CMD is replaced, bash runs instead

**ENTRYPOINT** is the fixed executable. Arguments you pass at runtime get appended to it, not replace it.

ENTRYPOINT ["python"]
CMD ["app.py"]

docker run myimage other_script.py   # runs: python other_script.py

Real-world usage — if your container is a tool (like a CLI utility), use ENTRYPOINT. If it's a service where you might sometimes want to exec into it and run something else, CMD gives more flexibility. Using both together is the cleanest pattern — ENTRYPOINT for the executable, CMD for default args.


# What is a dangling image?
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

# **What is the Difference Between DaemonSet and Deployment in Kubernetes?**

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


