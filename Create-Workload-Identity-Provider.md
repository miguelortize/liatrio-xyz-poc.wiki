# Setting up Workload Identity Federation for GitHub Actions

### Goal:

![](https://github.com/miguelortize/liatrio-xyz-poc/blob/main/img/GCP-GHA.jpg)

### Pre Steps:
- Create a [Service Account](https://console.cloud.google.com/iam-admin/serviceaccounts/create?authuser=0&project=test-project-miguel)

## Create Workload Identity Provider and Federation.

To use the new GitHub Actions auth action, you need to set up and configure Workload Identity Federation by creating a Workload Identity Pool and Workload Identity Provider:

```
PROJECT_ID=test-project-miguel
gcloud iam workload-identity-pools create "liatrio-xyz-poc" \
  --project="${PROJECT_ID}" \
  --location="global" \
  --display-name="Liatrio WIF pool"
```

```
PROJECT_ID=test-project-miguel
gcloud iam workload-identity-pools providers create-oidc "github" \
  --project="${PROJECT_ID}" \
  --location="global" \
  --workload-identity-pool="liatrio-xyz-poc" \
  --display-name="Github Provider" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository" \
  --issuer-uri="https://token.actions.githubusercontent.com"
```

The attribute mappings map [claims in the GitHub Actions JWT](https://token.actions.githubusercontent.com/.well-known/openid-configuration) to assertions you can make about the request (like the repository or GitHub username of the principal invoking the GitHub Action). These can be used to further restrict the authentication using --attribute-condition flags. For example, you can map the attribute repository value (which can be used later to restrict the authentication to specific repositories):

```
--attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository"
```


Finally, allow authentications from the Workload Identity Provider to impersonate the desired Service Account:

```
PROJECT_NAME=test-project-miguel
PROJECT_ID=105688756382
GCP_SERVICE_ACCOUNT=wip-service-account
gcloud iam service-accounts add-iam-policy-binding "${GCP_SERVICE_ACCOUNT}@${PROJECT_NAME}.iam.gserviceaccount.com" \
  --project="${PROJECT_NAME}" \
  --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/projects/${PROJECT_ID}/locations/global/workloadIdentityPools/liatrio-xyz-poc/attribute.repository/miguelortize/liatrio-xyz-poc"
```

## GKE and GCS permissions

Grant GCS bucket permissions at project level:

```
PROJECT_NAME=test-project-miguel
GCP_SERVICE_ACCOUNT=wip-service-account
EMAIL="${GCP_SERVICE_ACCOUNT}@${PROJECT_NAME}.iam.gserviceaccount.com"

gcloud projects add-iam-policy-binding ${PROJECT_NAME} \
--member="serviceAccount:${EMAIL}" \
--role='roles/storage.objectUser'
```

Grant GKE Cluster creation permissions at project level:

```
PROJECT_NAME=test-project-miguel
GCP_SERVICE_ACCOUNT=wip-service-account
EMAIL="${GCP_SERVICE_ACCOUNT}@${PROJECT_NAME}.iam.gserviceaccount.com"

gcloud projects add-iam-policy-binding ${PROJECT_NAME} \
--member="serviceAccount:${EMAIL}" \
--role='roles/container.clusterAdmin'
```

Role to create VMs for GKE clusters.

```
PROJECT_NAME=test-project-miguel
GCP_SERVICE_ACCOUNT=wip-service-account
EMAIL="${GCP_SERVICE_ACCOUNT}@${PROJECT_NAME}.iam.gserviceaccount.com"

gcloud projects add-iam-policy-binding ${PROJECT_NAME} \
--member="serviceAccount:${EMAIL}" \
--role='roles/compute.admin'
```

Grant role to edit GKE cluster resources.

```
PROJECT_NAME=test-project-miguel
GCP_SERVICE_ACCOUNT=wip-service-account
EMAIL="${GCP_SERVICE_ACCOUNT}@${PROJECT_NAME}.iam.gserviceaccount.com"

gcloud projects add-iam-policy-binding ${PROJECT_NAME} \
--member="serviceAccount:${EMAIL}" \
--role='roles/container.admin'
```

Role to grant access to manage network services.

```
PROJECT_NAME=test-project-miguel
GCP_SERVICE_ACCOUNT=wip-service-account
EMAIL="${GCP_SERVICE_ACCOUNT}@${PROJECT_NAME}.iam.gserviceaccount.com"

gcloud projects add-iam-policy-binding ${PROJECT_NAME} \
--member="serviceAccount:${EMAIL}" \
--role='roles/compute.networkAdmin'
```

Role to grant access to security policies.

```
PROJECT_NAME=test-project-miguel
GCP_SERVICE_ACCOUNT=wip-service-account
EMAIL="${GCP_SERVICE_ACCOUNT}@${PROJECT_NAME}.iam.gserviceaccount.com"

gcloud projects add-iam-policy-binding ${PROJECT_NAME} \
--member="serviceAccount:${EMAIL}" \
--role='roles/compute.securityAdmin'
```

Role to create instances that run as Service Account

```
PROJECT_NAME=test-project-miguel
GCP_SERVICE_ACCOUNT=wip-service-account
EMAIL="${GCP_SERVICE_ACCOUNT}@${PROJECT_NAME}.iam.gserviceaccount.com"

gcloud projects add-iam-policy-binding ${PROJECT_NAME} \
--member="serviceAccount:${EMAIL}" \
--role='roles/iam.serviceAccountUser'
```
