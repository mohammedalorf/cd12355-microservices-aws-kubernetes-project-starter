# Coworking Space Service — Analytics API

## Project Overview

The Analytics API provides daily usage and per-user visit reports from coworking space user and access-token records.
The service uses Python 3.11 and Flask, packaged with Docker and deployed to Amazon EKS alongside PostgreSQL.
Kubernetes provides a LoadBalancer Service for external access, a ConfigMap and Secret for API configuration, and a PersistentVolumeClaim for database storage.

## Architecture

```mermaid
flowchart LR
    GitHub[GitHub source] -->|Source checkout| Build[AWS CodeBuild]
    Build -->|Build and push numbered image| ECR[Amazon ECR]
    ECR -->|Image pull| API
    Developer[Developer] -->|Update image tag and apply manifests| API
    Client[API client] --> LB[LoadBalancer service :5153]
    subgraph EKS[Amazon EKS]
        LB --> API[Flask Analytics API]
        Config[ConfigMap and Secret] --> API
        API --> Service[PostgreSQL service :5432]
        Service --> DB[PostgreSQL pod]
        DB --> PVC[PersistentVolumeClaim]
        PVC --> PV[PersistentVolume: hostPath]
    end
    API -.->|Logs via Container Insights collection| CW[Amazon CloudWatch]
```

## Build Pipeline

Pushing commits to the `main` branch automatically triggers AWS CodeBuild through the verified GitHub webhook.
CodeBuild retrieves source from GitHub and uses `buildspec.yaml` to authenticate to Amazon ECR and build the image from `analytics/Dockerfile` with `analytics/` as the build context.
It tags the image with `CODEBUILD_BUILD_NUMBER` and pushes it to the ECR repository configured by `AWS_ACCOUNT_ID`, `AWS_DEFAULT_REGION`, and `IMAGE_REPO_NAME`.
The pipeline successfully built and pushed an image to ECR; deployment to EKS remains a separate manual operation.

## Deployment and Release Process

Releases require `kubectl` configured for the target EKS cluster and namespace, ECR pull permissions, and an initialized PostgreSQL database with matching API configuration.
Copy `deployment/secret.example.yaml` to the Git-ignored `deployment/secret.yaml`, replace the password placeholder locally, and create the `coworking-secret` Secret before deploying; both workloads share its password and the database settings in `coworking-config`.
Changing the Secret does not rotate the password in an existing PostgreSQL data directory, so keep it aligned with the database password.
Commit and push application changes to the `main` branch on GitHub to trigger a build for that revision.
After confirming the build and ECR push succeeded, update the container image in `deployment/coworking.yaml` to the full ECR image URI with the new build-number tag, then commit and push the manifest change.
Use a new tag for each release because the Deployment uses `imagePullPolicy: IfNotPresent`.
Apply the updated manifest and verify the rollout with these commands.

```bash
kubectl apply -f deployment/coworking.yaml
kubectl rollout status deployment/coworking
kubectl get pods -l service=coworking
kubectl get service coworking
```

Verify `/api/reports/daily_usage` and `/api/reports/user_visits` at `http://<load-balancer-hostname>:5153`; Kubernetes uses `/health_check` and the database-backed `/readiness_check` for its probes.
To roll back, restore the previous image tag in the manifest and apply it again.

## Monitoring and Logging

CloudWatch Container Insights was successfully configured using the EKS CloudWatch Observability add-on, and application log ingestion was verified through the AWS Console.
In the CloudWatch console for the cluster's region, open **Logs → Log groups → `/aws/containerinsights/<cluster-name>/application`** and select the log stream for the `coworking` container.
The application logs daily usage totals every 30 seconds and readiness-query errors; use the following command for direct Kubernetes log access.

```bash
kubectl logs deployment/coworking --tail=100 -f
```

## Known Limitations

The database PersistentVolume uses `hostPath: /mnt/data`, which ties data to a worker node and does not preserve it when that node is replaced, even with the `Retain` policy.
