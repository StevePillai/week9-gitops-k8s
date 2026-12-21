# Advanced Kubernetes & GitOps Project

A hands-on project demonstrating Kubernetes deployments using Helm, GitOps automation using Argo CD, and Kubernetes security policies using Kyverno.

## Architecture

- AWS EC2 - Ubuntu environment
- Minikube - Kubernetes cluster
- Helm - Application packaging and deployment
- Argo CD - GitOps continuous delivery
- Kyverno - Kubernetes policy management
- GitHub - Version control and GitOps source repository

## Environments

| Environment | Replicas | Values File |
|---|---:|---|
| Dev | 1 | values-dev.yaml |
| Prod | 2 | values-prod.yaml |

Both environments use the Nginx unprivileged container image.

## Project Structure

    gitops-k8s-project/
    ├── argocd/
    │   ├── app-dev.yaml
    │   └── app-prod.yaml
    ├── myapp/
    │   ├── Chart.yaml
    │   ├── values.yaml
    │   ├── values-dev.yaml
    │   ├── values-prod.yaml
    │   └── templates/
    ├── require-nonroot.yaml
    ├── require-resources.yaml
    ├── disallow-privileged.yaml
    ├── require-no-privilege-escalation.yaml
    └── README.md

## Argo CD GitOps

Two Argo CD Applications manage the environments:

- myapp-dev
- myapp-prod

Features configured:
- Automated synchronization
- Automatic pruning
- Self-healing

## Kyverno Security Policies

Four ValidatingPolicies are configured:

1. Require containers to run as non-root.
2. Require CPU and memory requests and limits.
3. Disallow privileged containers.
4. Require privilege escalation to be disabled.

All four policies currently use Audit mode. Violations are reported but not blocked.

## Verification Commands

Check Kubernetes nodes:

    kubectl get nodes

Check all pods:

    kubectl get pods -A

Check Argo CD applications:

    kubectl get applications -n argocd

Check Kyverno policies:

    kubectl get validatingpolicies

Check policy reports:

    kubectl get policyreports -A

## Key Learnings

- Kubernetes cluster setup using Minikube.
- Application deployment using Helm.
- Managing Dev and Prod environments.
- GitOps implementation using Argo CD.
- Automated sync and self-healing.
- Kubernetes security policies using Kyverno.
- Policy violation testing and reporting.
- Troubleshooting Kubernetes CRDs and controllers.

## GitHub Repository

https://github.com/StevePillai/week9-gitops-k8s
