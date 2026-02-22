# CKA Practice Question Format

This document defines how practice questions in this repository should be structured to mirror the real Certified Kubernetes Administrator (CKA) exam as closely as possible.

## Real Exam Overview

- **Duration**: 2 hours
- **Questions**: ~17 performance-based tasks
- **Passing score**: 66%
- **Environment**: Live Kubernetes cluster(s) accessed via terminal
- **Kubernetes version**: v1.34 (as of 2025)
- **Resources allowed**: Kubernetes official documentation (kubernetes.io/docs, kubernetes.io/blog, github.com/kubernetes)

## Question Structure

Every practice question lives in its own folder (e.g., `001-create-clusterrole/`) and contains a single `problem.md` file. The `problem.md` follows this structure:

### 1. Header

```
# Question [N]
```

### 2. Metadata Block

```
| Weight | Domain | Recommended Time |
|--------|--------|------------------|
| 7%     | Cluster Architecture, Installation and Configuration | 8 min |
```

- **Weight**: Percentage of total exam score (range: 4%-13%, must sum to 100% across all questions).
- **Domain**: One of the five domains from `domains.md`.
- **Recommended Time**: Suggested time to spend on this question. Calculated proportionally from the 2-hour exam (e.g., 7% weight = ~8 min).

### 3. Context Line

```
> `kubectl config use-context k8s-c1-H`
```

Every question begins with a context-switch command. This tells the candidate which cluster to work against. Use realistic context names like:

- `k8s-c1-H` (cluster 1)
- `k8s-c2-AC` (cluster 2)
- `k8s-c3-CCC` (cluster 3)

### 4. Task Description

The task is written as a direct instruction. It should:

- Start with an **action verb** (Create, Configure, Scale, Troubleshoot, Upgrade, etc.)
- Specify **exact resource names, namespaces, labels, and values**
- Be unambiguous -- there should be one correct outcome
- Not explain *how* to do it (no hints, no step-by-step guidance)
- Use bold for resource names and important values

Example:

```
Create a new ClusterRole named **deployment-clusterrole** that only allows the creation of the following resource types:

- Deployment
- StatefulSet
- DaemonSet

Create a new ServiceAccount named **cicd-token** in the existing namespace **app-team1**.

Bind the new ClusterRole to the new ServiceAccount, limited to the namespace **app-team1**.
```

### 5. Optional: File Output

Some tasks require writing output to a file. Use paths under `/opt/` or `/root/`:

```
Write the result to **/opt/answer/node-count.txt**.
```

## Weight Distribution Guidelines

Questions should respect the domain weight distribution from the exam:

| Domain | Weight |
|--------|--------|
| Troubleshooting | 30% |
| Cluster Architecture, Installation and Configuration | 25% |
| Services and Networking | 20% |
| Workloads and Scheduling | 15% |
| Storage | 10% |

## Time Calculation

The exam is 120 minutes. Recommended time per question is calculated as:

```
recommended_minutes = (weight / 100) * 120
```

Round to the nearest minute.

## Difficulty Calibration

- Questions should be **completable from the command line** using `kubectl`, `kubeadm`, editing YAML manifests, and standard Linux tools.
- No trick questions. The difficulty comes from time pressure and breadth of knowledge, not from misleading wording.
- Each question should test one or two related competencies, not five unrelated ones.

## Cluster Setup

Many questions assume resources already exist on the cluster (e.g., "an existing Deployment named **api-server**..."). To allow someone with a blank cluster to practice, each question folder must include a `setup.yaml` file containing all prerequisite resources.

- `setup.yaml` is a multi-document YAML file (separated by `---`) that the candidate applies **before** reading `problem.md`.
- It should contain only the resources referenced as pre-existing in the problem — not the resources the candidate is expected to create.
- If a question has no prerequisites (everything is created by the candidate), `setup.yaml` should still exist but can be empty with a comment: `# No setup required`.
- The candidate runs: `kubectl apply -f setup.yaml` to prepare the cluster.

## Folder Naming Convention

```
NNN-short-description/
    problem.md
    setup.yaml
```

- `NNN`: Zero-padded three-digit number (001, 002, ...).
- `short-description`: Lowercase, hyphen-separated summary of the task (e.g., `create-clusterrole`, `troubleshoot-node`, `network-policy`).

## Full Example

**File**: `001-create-clusterrole/problem.md`

```markdown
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
```
