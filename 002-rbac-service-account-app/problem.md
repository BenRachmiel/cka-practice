# Question 2

| Weight | Domain | Recommended Time |
|--------|--------|------------------|
| 7%     | Cluster Architecture, Installation and Configuration | 8 min |

> `kubectl config use-context k8s-c1-H`

A team needs a CI/CD pipeline component that can manage Deployments in the namespace **pipeline**.

1. Create the namespace **pipeline** if it does not already exist.

2. Create a ServiceAccount named **deploy-bot** in the namespace **pipeline**.

3. Create a Role named **deploy-manager** in the namespace **pipeline** that allows full management of Deployments (all verbs) in the **apps** API group.

4. Bind the Role to the ServiceAccount using a RoleBinding named **deploy-manager-binding**.

5. Create a Pod named **deploy-agent** in the namespace **pipeline** with the following specifications:
   - Image: **bitnami/kubectl:latest**
   - ServiceAccount: **deploy-bot**
   - Command: the pod should run `kubectl auth can-i create deployments.apps` and then sleep for 3600 seconds
   - The pod must not mount a default token automatically — rely only on the projected ServiceAccount token

6. Verify that the pod is running and that its output confirms the ServiceAccount has the correct permissions. Write the output of `kubectl auth can-i create deployments.apps --as=system:serviceaccount:pipeline:deploy-bot -n pipeline` to **/opt/deploy-bot-permissions.txt**.
