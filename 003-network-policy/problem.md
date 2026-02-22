# Question 3

| Weight | Domain | Recommended Time |
|--------|--------|------------------|
| 7%     | Services and Networking | 8 min |

> `kubectl config use-context k8s-c1-H`

An existing Deployment named **api-server** is running in the namespace **production**. It has the label `app=api-server` and exposes port **8080**.

A second Deployment named **web-frontend** is running in the same namespace with the label `app=web-frontend`.

A third Deployment named **monitoring-agent** is running in the namespace **monitoring** with the label `app=monitoring-agent`.

Create a NetworkPolicy named **api-server-policy** in the namespace **production** that applies to pods with the label `app=api-server` and enforces the following rules:

- Allow **ingress** traffic on port **8080** only from:
  - Pods with the label `app=web-frontend` in the **production** namespace
  - All pods in the **monitoring** namespace
- Deny all other ingress traffic to the `api-server` pods
- Allow all egress traffic from the `api-server` pods
