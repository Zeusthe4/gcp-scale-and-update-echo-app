# Scale Out and Update a Containerized Application on a Kubernetes Cluster

The lab involves taking over a test environment, updating a running containerized web application (`echo-app`) from v1 to v2, scaling it out, and confirming it works.

## Scenario

An `echo-app` application runs in a deployment called `echo-web` on a GKE cluster called `echo-cluster` in the `us-west1-a` zone. The v2 source code is provided as an archive (`echo-web-v2.tar.gz`) in a Cloud Storage bucket. V2 adds a version number to the app's output.

## Skills Demonstrated

- Pulling application source from Cloud Storage
- Building and tagging container images with Cloud Build
- Storing images in Container Registry / Artifact Registry
- Updating a Kubernetes deployment with a rolling update
- Exposing a deployment externally through a LoadBalancer service
- Scaling a deployment horizontally
- Verifying application health with `kubectl` and `curl`

## Prerequisites

- A Google Cloud project with the GKE, Cloud Build, and Container Registry APIs enabled
- Cloud Shell or a local environment with `gcloud` and `kubectl` installed
- The existing `echo-cluster` cluster and `echo-web` deployment running v1

## Setup

```
export PROJECT_ID=<YOUR_PROJECT_ID>
gcloud config set project $PROJECT_ID
gcloud config set compute/zone us-west1-a
gcloud container clusters get-credentials echo-cluster --zone us-west1-a
```

## Steps

### 1. Verify the source archive

Confirm `echo-web-v2.tar.gz` is in the lab's Cloud Storage bucket:

```
gsutil ls gs://<YOUR_BUCKET_NAME>
```

### 2. Build and tag the v2 image

```
mkdir echo-web-v2 && cd echo-web-v2
gsutil cp gs://<YOUR_BUCKET_NAME>/echo-web-v2.tar.gz .
tar -xzf echo-web-v2.tar.gz
gcloud builds submit --tag gcr.io/$PROJECT_ID/echo-app:v2 .
```

Verify the tag exists:

```
gcloud container images list-tags gcr.io/$PROJECT_ID/echo-app
```

### 3. Deploy v2 to the cluster

Update the running deployment to the new image:

```
kubectl set image deployment/echo-web echo-app=gcr.io/$PROJECT_ID/echo-app:v2
kubectl rollout status deployment/echo-web
```

Make sure the deployment is exposed externally on port 80:

```
kubectl expose deployment echo-web \
  --type=LoadBalancer \
  --port 80 \
  --target-port 8000
```


### 4. Scale out to 2 replicas

```
kubectl scale deployment echo-web --replicas=2
kubectl get pods
```

### 5. Confirm the application is running

```
kubectl get service echo-web
curl http://<EXTERNAL-IP>
```

Expected results:

- The deployment shows `READY 2/2`
- Two `echo-web` pods are in `Running` status
- The deployment uses the `echo-app:v2` image
- The app's response includes the v2 version number

## Screenshots

[Screenshot 1](https://github.com/user-attachments/assets/1912a1fd-eb27-46ee-b070-3ab9257dd272)

[Screenshot 2](https://github.com/user-attachments/assets/5d852098-89ca-469c-b038-e0ccc05c06df)

[Screenshot 3](https://github.com/user-attachments/assets/a2ab54a0-729d-4acc-a0d0-ab3b2fd67de0)


## Troubleshooting

| Problem | Likely cause and fix |
| --- | --- |
| `ImagePullBackOff` | Wrong image path or tag, or the image wasn't pushed. Check with `gcloud container images list-tags`. |
| `unable to find container named echo-app` | Check the real container name with `kubectl get deployment echo-web -o jsonpath='{.spec.template.spec.containers[*].name}'`. |
| `EXTERNAL-IP` stuck on `<pending>` | The load balancer is still provisioning. Wait a minute or two and retry. |
| Response shows no version number | Pods are still running v1. Check `kubectl rollout status deployment/echo-web`. |
| Pods stuck in `Pending` | Insufficient cluster capacity. Resize with `gcloud container clusters resize`. |

## Key Commands Reference

| Purpose | Command |
| --- | --- |
| Build and push image | `gcloud builds submit --tag <image> .` |
| Update image | `kubectl set image deployment/<name> <container>=<image>` |
| Watch rollout | `kubectl rollout status deployment/<name>` |
| Scale | `kubectl scale deployment <name> --replicas=<n>` |
| Inspect service | `kubectl get service <name>` |



## Resources

- [Google Cloud Skills Boost](https://www.cloudskillsboost.google/)
- [GKE documentation](https://cloud.google.com/kubernetes-engine/docs)
- [Cloud Build documentation](https://cloud.google.com/build/docs)
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
