# Question 5

| Weight | Domain | Recommended Time |
|--------|--------|------------------|
| 7%     | Workloads and Scheduling | 8 min |

> `kubectl config use-context k8s-c1-H`

An existing Deployment named **webapp** in the namespace **staging** is running **nginx:1.24** with 3 replicas. An existing ConfigMap named **app-config** is also present in the same namespace.

Perform the following tasks:

1. Update the Deployment to use the image **nginx:1.25** and record the change.

2. Inject the ConfigMap **app-config** into the **webapp** container as environment variables.

3. Scale the Deployment to **5** replicas.

4. Verify the rollout completes successfully. Then roll back the Deployment to the **previous** revision and confirm all pods are running the original image.

5. Write the image used by the current revision of the Deployment to **/opt/webapp-image.txt**.
