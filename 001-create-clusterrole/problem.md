# Question 1

| Weight | Domain | Recommended Time |
|--------|--------|------------------|
| 4%     | Cluster Architecture, Installation and Configuration | 5 min |

> `kubectl config use-context k8s-c1-H`

Create a new ClusterRole named **deployment-clusterrole** that only allows the creation of the following resource types:

- Deployment
- StatefulSet
- DaemonSet

Create a new ServiceAccount named **cicd-token** in the existing namespace **app-team1**.

Bind the new ClusterRole to the new ServiceAccount, limited to the namespace **app-team1**.
