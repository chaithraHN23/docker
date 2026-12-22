# 1)Why do we use the stateful set and what is the difference between stateful set versus deployment?

**Why do we use StatefulSet in Kubernetes?**

StatefulSet is a Kubernetes workload controller used to manage applications that need a stable identity, stable network identity, and persistent storage.

In simple words, StatefulSet is used when applications need to maintain their identity and data even if a Pod is deleted or restarted.

Examples:

- MySQL
- PostgreSQL
- MongoDB
- Kafka
- Elasticsearch

**Why do we need StatefulSet?**

Suppose we are running a database application with three replicas.

Each replica may maintain its own data. If a Pod gets deleted or restarted, we don't want it to lose its identity or get disconnected from its associated storage.

StatefulSet helps us by providing:

1. Stable Pod Identity: Each Pod gets a fixed name, such as mysql-0, mysql-1, and mysql-2.
2. Stable Network Identity: Each Pod gets a stable DNS identity through a Headless Service.
3. Persistent Storage: Each Pod can have its own PersistentVolumeClaim (PVC).
4. Ordered Deployment: Pods are created in a specific order by default.
5. Ordered Scaling: Pods are scaled up or down in an ordered manner by default.

**2. What is Deployment in Kubernetes?**

Deployment is a Kubernetes workload controller used to manage stateless applications.

In simple words, Deployment is used when application Pods don't need to maintain a fixed identity or their own persistent identity-based storage.

Examples:

- Frontend applications
- Backend applications
- REST APIs
- Web applications
- Microservices

**Why do we use Deployment?**
Suppose we are running a web application with three replicas.

If one Pod crashes, Kubernetes creates another Pod to maintain the desired number of replicas.

We don't need to worry about which particular Pod handles the request because all replicas are interchangeable.

Deployment provides:

- Rolling updates.
- Rollbacks.
- Scaling.
- Self-healing through ReplicaSets.
- Load distribution through Services.

# 2) depolyment stratgeies, how did you bule-green deploy?
This diagram explains **Blue-Green Deployment using Kubernetes Service or AWS Application Load Balancer (ALB).**

Let's understand the arrows and the Live/Standby environments.

## **1. How Blue-Green Deployment works**

We maintain two separate application environments:

- **Blue (V1):** Existing application version. It handles live user traffic.
- **Green (V2):** New application version. It is deployed separately and kept ready for testing.

## **2. Step-by-step process**

**Step 1: Blue environment is live**

Initially, users send requests through the Kubernetes Service or ALB. All traffic goes to the Blue environment, which runs application version V1.

**Step 2: Deploy Green environment**

When a new application version is available, we deploy version V2 in the Green environment.

Now both environments are running, but Blue handles live traffic and Green is on standby.

**Step 3: Test Green environment**

We test the Green environment to verify that the new application version is working correctly.

**Step 4: Switch traffic**

Once testing is successful, we change the Kubernetes Service selector or ALB listener rule to send traffic to Green.

Now Green becomes live, and Blue becomes standby.

**Step 5: Rollback**

If we find any issues with Green, we switch traffic back to Blue.

This makes rollback faster.

## **3. Understand the diagram**

| Component     | Purpose                                    |
| ------------- | ------------------------------------------ |
| Users         | Send application requests                  |
| Service / ALB | Routes traffic to the selected environment |
| Blue (V1)     | Existing live application                  |
| Green (V2)    | New application version, initially standby |

## **4. Commands for Kubernetes implementation**

Initially, route traffic to Blue:

```
kubectl patch service myapp-service \
-p '{"spec":{"selector":{"app":"myapp","version":"blue"}}}'
```

After testing Green, switch traffic:

```
kubectl patch service myapp-service \
-p '{"spec":{"selector":{"app":"myapp","version":"green"}}}'
```

If Green has an issue, rollback to Blue:

```
kubectl patch service myapp-service \
-p '{"spec":{"selector":{"app":"myapp","version":"blue"}}}'
```

## **5. Interview-ready answer**

"In my project, I implemented Blue-Green deployment using two separate Kubernetes Deployments.

Blue represents the existing application version, which handles live user traffic. Green represents the new application version, which we deploy separately.

First, we deploy the new version in Green and test it. Once everything works correctly, we switch the traffic from Blue to Green by updating the Kubernetes Service selector.

If any issue occurs after deployment, we can switch the traffic back to Blue.

The main advantage is that we can deploy a new version with minimal downtime and perform a quick rollback."

**Important:** Blue-Green deployment requires additional infrastructure because both versions run simultaneously. That's why it can increase deployment costs.

# 3) how did you do rolling update?
In my project, I implemented the Rolling Update strategy using Kubernetes Deployment.

First, I deployed my application with multiple replicas. In the Deployment YAML file, I configured the Rolling Update strategy using two parameters: MaxSurge and MaxUnavailable.

MaxSurge defines how many additional Pods Kubernetes can create during the update.

MaxUnavailable defines how many Pods can be unavailable during the update.

When a new application version was available, I updated the Docker image version in the Deployment YAML file and applied the changes using the kubectl apply command.

Kubernetes gradually created new Pods and terminated old Pods based on the MaxSurge and MaxUnavailable settings.

This way, the application remained available during deployment without stopping all the existing Pods.

After deployment, I verified the Pods using kubectl get pods and checked the rollout status.

If any issue occurred, I could roll back to the previous version using kubectl rollout undo deployment.

This helped us deploy new application versions with minimal downtime.

# 4) Kubernetes Deployment Strategies – Important Commands

Below are the commands for the four deployment strategies: Rolling Update, Recreate, Canary, and Blue-Green.

## **1. Rolling Update Strategy**

**Step 1: Create Deployment**

```
kubectl apply -f deployment.yaml
```

**Step 2: Check Pods**

```
kubectl get pods
```

**Step 3: Update the application image**

```
kubectl set image deployment/myapp myapp=myapp:v2
```

**Step 4: Check rollout status**

```
kubectl rollout status deployment/myapp
```

**Step 5: Check rollout history**

```
kubectl rollout history deployment/myapp
```

**Step 6: Rollback if deployment fails**

```
kubectl rollout undo deployment/myapp
```

**Step 7: Check Deployment**

```
kubectl get deployments
```

## **2. Recreate Strategy**

In Recreate, all old Pods are terminated before new Pods are created.

**Deployment YAML configuration:**

```
spec:
  strategy:
    type: Recreate
```

**Commands:**

```
kubectl apply -f deployment.yaml

kubectl get pods

kubectl set image deployment/myapp myapp=myapp:v2

kubectl rollout status deployment/myapp
```

## **3. Canary Deployment**

In Canary, we release the new version to a small number of users first.

**Step 1: Deploy the stable version**

```
kubectl apply -f stable-deployment.yaml
```

**Step 2: Deploy the Canary version**

```
kubectl apply -f canary-deployment.yaml
```

**Step 3: Check Pods**

```
kubectl get pods
```

**Step 4: Check Services**

```
kubectl get svc
```

**Step 5: Check application logs**

```
kubectl logs <pod-name>
```

**Step 6: Scale Canary deployment**

```
kubectl scale deployment canary --replicas=3
```

*Note:* Basic Kubernetes Services distribute traffic across matching Pods; they do not guarantee an exact traffic percentage. For controlled traffic splitting, use an ingress controller or a progressive delivery tool such as Argo Rollouts.

## **4. Blue-Green Deployment**

In Blue-Green, we maintain two separate application versions.

**Step 1: Deploy Blue version**

```
kubectl apply -f blue-deployment.yaml
```

**Step 2: Deploy Green version**

```
kubectl apply -f green-deployment.yaml
```

**Step 3: Check Pods**

```
kubectl get pods
```

**Step 4: Initially point Service to Blue**

```
kubectl patch service myapp-service -p '{"spec":{"selector":{"app":"myapp","version":"blue"}}}'
```

**Step 5: Switch traffic to Green**

```
kubectl patch service myapp-service -p '{"spec":{"selector":{"app":"myapp","version":"green"}}}'
```

**Step 6: Rollback to Blue if needed**

```
kubectl patch service myapp-service -p '{"spec":{"selector":{"app":"myapp","version":"blue"}}}'
```

## **Quick interview revision**

| Strategy       | Main command / configuration              |
| -------------- | ----------------------------------------- |
| Rolling Update | `kubectl set image`                       |
| Recreate       | `strategy: type: Recreate`                |
| Canary         | `kubectl apply -f canary-deployment.yaml` |
| Blue-Green     | `kubectl patch service`                   |

**Common commands used in all strategies:**

```
kubectl get pods
kubectl get deployments
kubectl get svc
kubectl describe deployment myapp
kubectl rollout status deployment/myapp
kubectl rollout history deployment/myapp
```
# 5) what is RBAC IN K8S?

RBAC stands for Role-Based Access Control. It is used in Kubernetes to manage permissions and control who can access the cluster and what actions they can perform.

For example, in my project, developers may need permission to view Pods, but they should not have permission to delete or modify them.

Kubernetes RBAC has four main components.

First, Role defines permissions within a particular namespace.

Second, ClusterRole defines permissions at the cluster level.

Third, RoleBinding connects a Role to a user, group, or ServiceAccount within a namespace.

Fourth, ClusterRoleBinding connects a ClusterRole to a user, group, or ServiceAccount across the cluster.

We use RBAC to follow the principle of least privilege, which means providing only the permissions required by each user or application.

This improves the security of our Kubernetes cluster and prevents unauthorized access.

