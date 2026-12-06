# Local CD environment

Use Terraform **1.3.9**, selected by `.tfswitchrc`, from this directory. The
existing AWS provider remains locked to **5.100.0**. Neither application is
deployed by this configuration.

## Outputs and local Kubernetes access

`cd-environment.local.json` records the non-sensitive Terraform outputs, region,
repository variables, and verification results. It is ignored by Git along with
Terraform state, plans, and `.terraform/`. Keep the local state for future updates
and cleanup; it is the record of the resources managed by this project.

The project uses a separate kubeconfig so existing Kubernetes contexts are preserved:

```zsh
export KUBECONFIG="$HOME/.kube/movie-picture-pipeline"
export PATH="$HOME/.local/share/mp-kubectl/1.35.11:$PATH"
kubectl get nodes
kubectl get namespaces
```

The kubeconfig uses AWS CLI authentication and requires valid AWS provisioning
credentials. If temporary lab credentials expire, refresh them through Udacity.

The cluster uses `API_AND_CONFIG_MAP`. Terraform manages the GitHub Actions
user's EKS access entry and cluster-wide `AmazonEKSClusterAdminPolicy` association.
Do not run the legacy Linux-only `../init.sh` script or replace `aws-auth` mappings.

## GitHub Actions configuration (manual step)

Open your fork's **Settings → Secrets and variables → Actions**. These settings
are used by the CD workflows; the CI workflows do not need AWS
credentials.

Create repository secrets:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

Use an access key belonging to `github-action-user`. Check that user's existing
keys before generating one, and reuse existing credentials if you already have
them. Do not paste keys into chat, shell command arguments, or project files.
An IAM user access key does not require `AWS_SESSION_TOKEN`; temporary session
credentials require all three matching values instead.

Create repository variables using the `github_variables` values in the local
JSON record:

- `AWS_REGION`
- `EKS_CLUSTER_NAME`
- `FRONTEND_ECR_REPOSITORY`
- `BACKEND_ECR_REPOSITORY`

`REACT_APP_MOVIE_API_URL` will be needed later, after a browser-accessible backend
URL exists. No application URL is available before deployment.

Configured IAM policies and an EKS access entry establish the user's permissions.
An actual sign-in as that user requires its credentials. To enable a separate
local identity check without changing the provisioning profile, enter its keys
only at the prompts from `aws configure --profile movie-picture-ci`.

## Cleanup when the lab is finished

The EKS control plane and worker incur charges while running. Before cleanup,
confirm that your AWS account and region match this project's local output
record. Review a destruction plan before applying it:

```zsh
terraform plan -destroy -out=cleanup.tfplan
# Only after reviewing and explicitly approving destruction:
terraform apply cleanup.tfplan
```

This removes resources tracked by this project's state, not unrelated resources.
If access keys were later created manually for `github-action-user`, remove only
those project keys before deleting the user, and remove the corresponding GitHub
secrets. ECR is configured with `force_delete = true`, so cleanup also deletes any
images later stored in these repositories. Do not delete local state before
cleanup succeeds.
