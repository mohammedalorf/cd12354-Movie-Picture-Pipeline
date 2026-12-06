# Submission evidence

The [verification record](verification.json) contains live HTTP checks, four successful main-branch workflow runs, automatic/manual CI evidence, ECR digests, deployed image tags, and Kubernetes readiness. The frontend movie catalog was visually confirmed by the user; automated browser screenshot capture was unavailable.

## Backup screenshots

Capture the following screens and save the PNG files in this directory. These filenames are instructions, not screenshots already collected. On macOS, use Shift-Command-4 (then Space for a window capture).

| Filename | Page | What to include |
| --- | --- | --- |
| `01-frontend-ci.png` | [Open page](https://github.com/mohammedalorf/cd12354-Movie-Picture-Pipeline/actions/runs/47693343336) | Show lint, test, and build all successful. |
| `02-backend-ci.png` | [Open page](https://github.com/mohammedalorf/cd12354-Movie-Picture-Pipeline/actions/runs/47693347697) | Show lint, test, and build all successful. |
| `03-frontend-cd.png` | [Open page](https://github.com/mohammedalorf/cd12354-Movie-Picture-Pipeline/actions/runs/47693315716) | Show lint, test, build, and deploy all successful. |
| `04-backend-cd.png` | [Open page](https://github.com/mohammedalorf/cd12354-Movie-Picture-Pipeline/actions/runs/47692870070) | Show lint, test, build, and deploy all successful; include the backend URL summary. |
| `05-frontend-catalog.png` | [Open page](http://a79e9cc59ba6d4fdcbdd97da987e6caa-814775628.us-east-1.elb.amazonaws.com) | Show the browser URL and all three movie titles. |
| `06-backend-movies.png` | [Open page](http://a8408005b574c470d9f88709d063f674-1861518337.us-east-1.elb.amazonaws.com/movies) | Show the browser URL and JSON containing the three expected movies. |
| `07-frontend-ecr.png` | AWS Console → ECR → Private repositories → frontend → Images | The frontend SHA tag recorded below and its image digest. |
| `08-backend-ecr.png` | AWS Console → ECR → Private repositories → backend → Images | The backend SHA tag recorded below and its image digest. |
| `09-kubernetes-pods-services.png` | Terminal | Both pods Running/Ready and both LoadBalancer service endpoints. |

Use AWS region `us-east-1` for the ECR screenshots. Do not capture access keys, tokens, secret settings, or credential files.

## Deployed image tags

- frontend: `760527230816.dkr.ecr.us-east-1.amazonaws.com/frontend:da517d76d80fa3523942bce974372d6d2ea8b6fb`
- backend: `760527230816.dkr.ecr.us-east-1.amazonaws.com/backend:6ae8a9a506bf175d6b170fa84b8c43dacf91e983`

## Kubernetes capture command

```zsh
export KUBECONFIG="$HOME/.kube/movie-picture-pipeline"
export PATH="$HOME/.local/share/mp-kubectl/1.35.11:$PATH"
kubectl get pods,services --namespace default -o wide
kubectl get nodes
```

Leave the applications and AWS resources running for the reviewer. Cleanup requires explicit approval after the project review.
