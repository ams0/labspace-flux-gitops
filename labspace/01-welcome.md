# Welcome to GitOps with Flux

👋 Welcome! In this lab you will use **Flux** to operate a real Kubernetes cluster the GitOps way: every change to the cluster goes through Git first, and Flux pulls and applies it for you.

By the end you will be able to:

- 🌱 Bootstrap Flux into a Git repository
- 🔄 Sync Kubernetes manifests with `GitRepository` + `Kustomization`
- 📦 Deploy Helm charts with `HelmRelease`
- 🤖 Automatically promote new container images via Git
- 🔔 Forward Flux events to a webhook with `Provider` + `Alert`

## What is GitOps?

GitOps treats Git as the single source of truth for your infrastructure.

- Every desired state — Deployments, Services, configs, even the GitOps tooling itself — lives in Git.
- An agent inside the cluster (Flux) continuously reconciles the live cluster against what is in Git.
- You **never** `kubectl apply` by hand. Want a change? Commit it. Flux applies it. Want to roll back? Revert the commit.

```mermaid
graph LR
    Dev[👩‍💻 You] -- "git push" --> Git[(Git repo)]
    Flux[Flux controllers] -- "pull every minute" --> Git
    Flux -- "kubectl apply" --> K8s[(Kubernetes)]
```

## Your environment

This labspace already has a full GitOps lab bench running:

| Service | What it is |
|---|---|
| **k3s** | A lightweight Kubernetes cluster |
| **Gitea** at `git.dockerlabs.xyz` | Self-hosted Git server (your "GitHub" for the lab) |
| **Container registry** at `registry.dockerlabs.xyz` | Where you'll push images later |
| **Traefik** | Routes `*.dockerlabs.xyz` to apps in the cluster |

Gitea credentials are `moby` / `moby1234`. The lab's `apps/` and `website-src/` folders have already been pushed to a repo called `moby/demo-app` on Gitea — open the :tabLink[Gitea tab]{href="http://git.dockerlabs.xyz/moby/demo-app" id="gitea"} to see them.

## Verify the cluster

Check that the cluster is healthy:

```bash
kubectl get nodes
```

You should see one `Ready` node. Now look at the system pods:

```bash
kubectl get pods -A
```

Everything in `kube-system` and `traefik` should be `Running`. Confirm Gitea is reachable:

```bash
curl -sS -o /dev/null -w "Gitea returned HTTP %{http_code}\n" http://git.dockerlabs.xyz
```

## Install the Flux CLI

The cluster has no Flux yet — you'll add it in the next section. First, install the CLI you'll use to drive Flux:

```bash
curl -sL https://fluxcd.io/install.sh | sudo bash
```

Confirm it's on your `PATH`:

```bash
flux --version
```

Now have Flux check whether your cluster is ready to host the controllers:

```bash
flux check --pre
```

You should see green checks for the Kubernetes version and required APIs, ending with `► all prerequisites checks passed`.

> [!NOTE]
> `flux check --pre` only inspects the cluster. It does not install anything yet — that's next.

✅ Environment is healthy and the Flux CLI is installed. On to the bootstrap.
