# crossplane-gcp-cloud-scheduler

This Crossplane project provisions a Google Cloud Scheduler job that triggers an HTTP endpoint on a cron schedule. It uses the Upbound GCP Cloud Scheduler provider (`provider-gcp-cloudscheduler`).

## Architecture

### Flowchart
```mermaid
graph TD
    A[User] -->|kubectl apply claim| B(Crossplane)
    B -->|Reconcile Composite| C[GCP Cloud Scheduler Provider]
    C -->|Auth via ProviderConfig| D{GCP API}
    D -->|Create| E[Cloud Scheduler Job]
    E -->|Trigger on schedule| F[HTTP Endpoint]
    E -->|Readiness| C
    C -->|status| B
    B -->|job name, schedule, target URI| A
```

### Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User
    participant X as Crossplane
    participant P as GCP Cloud Scheduler Provider
    participant G as gcloud CLI
    participant API as GCP Cloud API

    U->>G: gcloud auth application-default login
    G-->>U: Authentication Success
    U->>X: kubectl apply -f claim.yaml
    X->>P: Create Composite (XRD + Composition)
    P->>API: Authenticate using ProviderConfig secret
    P->>API: Create Cloud Scheduler Job (HTTP target)
    API-->>P: Job Provisioned
    P-->>X: Job Ready (status.atProvider)
    X-->>U: Outputs (Job Name, Schedule, Target URI)
```

## Job Specifications
- **Trigger**: An HTTP target is invoked on a unix-cron schedule (default `0 */3 * * *`).
- **Authentication**: OpenID Connect (OIDC) with a configurable service account (`oidcSaEmail`) and audience (`oidcAudience`).
- **Method / Body**: `httpMethod` (default `POST`) with an optional base64-encoded `body` and custom `headers`.
- **Deadline**: `attemptDeadline` (default `180s`) bounds each execution attempt.
- **Naming**: The job name is derived deterministically from the claim as `<claim-namespace>-<job-name>` (e.g., claim with `jobName: my-scheduler-job` in namespace `default` becomes job `default-my-scheduler-job`). This guarantees a unique name per namespace without a random suffix.
- **Provisioning Only**: This project creates the job resource only; the target endpoint must be reachable.

## GCP Free Tier Limits (Always Free)
To stay within the free tier, ensure your usage does not exceed:
- **Cloud Scheduler**: The first 3 jobs per month are free; beyond that, usage-based charges apply.
- **Target Endpoint**: Calls are charged only if the target is a paid service; a free, reachable HTTP endpoint is recommended.

## Prerequisites
1.  **A Kubernetes cluster** with **Crossplane** installed.
    ```bash
    # Add the Crossplane Helm repository
    helm repo add crossplane-stable https://charts.crossplane.io/stable
    helm repo update

    # Install Crossplane
    helm install crossplane crossplane-stable/crossplane --namespace crossplane-system --create-namespace
    ```
2.  **kubectl** [configured](https://kubernetes.io/docs/tasks/tools/) to talk to your cluster.
3.  **Google Cloud SDK**: [Installed and initialized](https://cloud.google.com/sdk/docs/install).
4.  **A GCP service account** with the `roles/cloudscheduler.admin` role and a JSON key.
5.  **A target service account** (optional) used for OIDC authentication to the target endpoint.

## Setup & Deployment

1.  **Authenticate Locally** (only needed to generate a service account key):
    ```bash
    gcloud auth application-default login
    gcloud config set project your-project-id
    ```

2.  **Create the GCP credentials secret** in the cluster:
    ```bash
    # Base64-encode your service account JSON key
    CREDS=$(base64 -w0 /path/to/service-account-key.json)

    # Create the secret consumed by the ProviderConfig
    kubectl create secret generic gcp-creds \
      --namespace crossplane-system \
      --from-literal=creds="$CREDS"
    ```
    > Alternatively, edit `provider/credentials-secret.yaml` with the base64-encoded key and run `kubectl apply -f provider/credentials-secret.yaml`.

3.  **Install the GCP Cloud Scheduler Provider**:
    ```bash
    kubectl apply -f provider/provider.yaml

    # Wait until the provider is healthy
    kubectl wait --for=condition=Healthy provider/upbound-provider-gcp-cloudscheduler --timeout=300s
    ```

4.  **Configure the ProviderConfig**:
    Edit `provider/provider-config.yaml` and set your `projectID`, then apply:
    ```bash
    kubectl apply -f provider/provider-config.yaml
    ```

5.  **Deploy the Composition** (XRD + Composition):
    ```bash
    kubectl apply -f composition/xrd.yaml
    kubectl apply -f composition/composition.yaml
    ```

6.  **Create a claim** (this creates the job):
    ```yaml
    apiVersion: cloudscheduler.gcp.example.org/v1alpha1
    kind: CloudSchedulerJobClaim
    metadata:
      name: my-app
      namespace: default
    spec:
      projectId: your-project-id
      region: us-central1
      jobName: my-scheduler-job
      description: Triggers the target HTTP endpoint every three hours
      schedule: "0 */3 * * *"
      timeZone: UTC
      attemptDeadline: "180s"
      httpMethod: POST
      targetUri: https://example.com/webhook
      body: e30=
      headers:
        Content-Type: application/json
      oidcSaEmail: scheduler-sa@your-project-id.iam.gserviceaccount.com
      oidcAudience: https://example.com
    ```
    > Edit `composition/claim.yaml` first and replace the `PROJECT_ID`, `LOCATION`,
    > `CLAIM_NAME`, and `CLAIM_NAMESPACE` placeholders (or use the example above),
    > then apply it:
    ```bash
    kubectl apply -f composition/claim.yaml
    ```

7.  **Outputs**:
    Wait for the claim to become `Ready` and read the outputs from the claim status:
    ```bash
    kubectl wait --for=condition=Ready \
      cloudschedulerjobclaims.cloudscheduler.gcp.example.org/my-app \
      --namespace default --timeout=300s

    kubectl get cloudschedulerjobclaims.cloudscheduler.gcp.example.org/my-app \
      --namespace default \
      -o jsonpath='Job: {.status.jobName}{"\n"}Schedule: {.status.schedule}{"\n"}Target: {.status.targetUri}{"\n"}'
    ```

### Alternative: Direct Managed Resource

Prefer not to use Compositions? Apply the managed resource directly (no XRD/Composition needed):

```bash
kubectl apply -f examples/job.yaml   # edit it first (project + unique job name)
```

## Usage as a Composition

Reference this project as a Crossplane Composition in your own cluster. Since this repo ships the XRD and Composition, any cluster where the GCP Cloud Scheduler provider is installed can consume the claim directly:

```yaml
apiVersion: cloudscheduler.gcp.example.org/v1alpha1
kind: CloudSchedulerJobClaim
metadata:
  name: my-app-cron
  namespace: my-app
spec:
  projectId: my-project-id
  region: us-central1
  targetUri: https://my-app.example.com/webhook
  schedule: "0 */3 * * *"
```

Then reference the created job from other workloads, for example by reading the claim status:

```bash
kubectl get cloudschedulerjobclaims.cloudscheduler.gcp.example.org/my-app-cron \
  --namespace my-app \
  -o jsonpath='{.status.jobName}'
```

Or pass the job name to an application as an environment variable (e.g. using a tool like [external-secrets](https://external-secrets.io) or a Kubernetes controller that syncs claim statuses into ConfigMaps/Secrets).

## Parameters

| Parameter | Description | Type | Default |
|-----------|-------------|------|---------|
| `projectId` | GCP project ID | `string` | (required) |
| `region` | GCP region (free tier: us-west1, us-central1, us-east1) | `string` | `"us-central1"` |
| `jobName` | Identifier used as a basis for the job name | `string` | `"my-scheduler-job"` |
| `description` | Human-readable description of the job | `string` | `"Triggers the target HTTP endpoint on a cron schedule"` |
| `schedule` | Cron schedule (unix-cron format) | `string` | `"0 */3 * * *"` |
| `timeZone` | Time zone of the schedule | `string` | `"UTC"` |
| `attemptDeadline` | Deadline for each job attempt | `string` | `"180s"` |
| `httpMethod` | HTTP method used to call the target | `string` | `"POST"` |
| `targetUri` | Full URI of the HTTP endpoint the job calls | `string` | (required) |
| `body` | Base64-encoded request body | `string` | `"e30="` |
| `headers` | HTTP headers sent with the request | `object` | `{}` |
| `oidcSaEmail` | Service account for OIDC authentication | `string` | (optional) |
| `oidcAudience` | Audience for the OIDC token | `string` | (optional) |

## Outputs

| Output | Description |
|--------|-------------|
| `jobName` | Name of the created job |
| `schedule` | Cron schedule of the created job |
| `targetUri` | HTTP endpoint the job triggers |

## Resources Created

- `Provider` – `upbound/provider-gcp-cloudscheduler` Crossplane provider package
- `ProviderConfig` – `gcp-provider-config` (GCP credentials + project)
- `CompositeResourceDefinition` – `cloudschedulerjobs.cloudscheduler.gcp.example.org`
- `Composition` – `cloudschedulerjobs.cloudscheduler.gcp.example.org`
- `Job` – `cloudscheduler.gcp.upbound.io/v1beta2` managed resource (Cloud Scheduler job)

## CI/CD Setup (GitHub Actions)

### Prerequisites
1.  **Install Crossplane** on a cluster reachable from GitHub Actions.
2.  **Create a GCP service account** with `roles/cloudscheduler.admin` and generate a JSON key:
    - GCP Console → IAM & Admin → Service Accounts → Create Service Account
    - Grant `Cloud Scheduler Admin` (or `roles/cloudscheduler.admin`)
    - Keys → Add Key → Create New Key → JSON
    - Copy the entire JSON file contents

3.  **Add GitHub secrets**:

    | Secret Name | Value |
    |---|---|
    | `GCP_SA_KEY` | Full JSON key from step 2 |
    | `KUBECONFIG` | Base64-encoded kubeconfig of the Crossplane cluster (`kubectl config view --minify --raw \| base64 -w0`) |

4.  **Run the workflow**:
    - **Apply**: Go to Actions → **CD - GCP Cloud Scheduler (Apply)** → fill in all inputs
    - **Destroy**: Go to Actions → **CD - GCP Cloud Scheduler (Destroy)** → fill in the claim name/namespace

## Destroy

To delete the job and all associated resources:

```bash
# Delete the claim -> deletes the composite and the Cloud Scheduler job
kubectl delete cloudschedulerjobclaims.cloudscheduler.gcp.example.org/my-app \
  --namespace default

# Optional: uninstall the provider and its credentials
kubectl delete -f provider/provider.yaml
kubectl delete -f provider/provider-config.yaml
kubectl delete secret gcp-creds --namespace crossplane-system
```