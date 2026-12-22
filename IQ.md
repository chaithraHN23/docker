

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
