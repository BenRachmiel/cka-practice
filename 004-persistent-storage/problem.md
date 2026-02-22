# Question 4

| Weight | Domain | Recommended Time |
|--------|--------|------------------|
| 7%     | Storage | 8 min |

> `kubectl config use-context k8s-c1-H`

1. Create a PersistentVolume named **data-pv** with the following specifications:
   - Capacity: **2Gi**
   - Access mode: **ReadWriteOnce**
   - Reclaim policy: **Retain**
   - Storage class: **local-storage**
   - Host path: **/mnt/data**

2. Create a PersistentVolumeClaim named **data-pvc** in the namespace **webdata** that requests **1Gi** of storage from the storage class **local-storage** with access mode **ReadWriteOnce**.

3. Create a Pod named **data-consumer** in the namespace **webdata** with the following specifications:
   - Image: **nginx:1.25**
   - Mount the PersistentVolumeClaim **data-pvc** at the path **/usr/share/nginx/html**
   - The pod should be running and the PVC should be in **Bound** status.
