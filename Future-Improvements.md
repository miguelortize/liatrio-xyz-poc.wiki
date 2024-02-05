# Future improvements

- Adjust Build and Push to tag with SHA digest so we can update based on commit (currently done based on environment latest digest).
- Enhance security by adding HTTPS for all endpoints.
- [GKE Cost Estimator integration with GHA](https://cloud.google.com/kubernetes-engine/docs/tutorials/estimate-gke-costs-early-using-github#connecting-cloud-build-to-your-github-repository)
- Enable rollouts with ArgoCD for canary deployments.
- Terraform code security scanning.
- Setup ephemeral environments with ArgoCD applicationsets.