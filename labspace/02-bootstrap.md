# Bootstrap Flux into Gitea

The Flux **bootstrap** command does three things in a single shot:

1. Installs Flux's controllers into the cluster (`flux-system` namespace).
2. Commits Flux's own manifests into a Git repository.
3. Creates a `GitRepository` + `Kustomization` so Flux watches that repo for new resources.

After bootstrap, **Flux manages itself via Git**: upgrade Flux by editing files in the repo, never `kubectl apply -f`.

## Pick a target repository

You will bootstrap Flux into the existing `moby/demo-app` repo on Gitea. Inside that repo, Flux will manage everything under `clusters/dev/`.

> [!TIP]
> In a real org you'd often use a dedicated `flux-config` repo. Reusing the app repo here keeps the lab focused on Flux mechanics.

## Run the bootstrap

The cluster will need to talk to Gitea and Flux will need to push back. Set credentials as environment variables, then run `flux bootstrap`:

```bash
export GITEA_USER=moby
export GITEA_PASSWORD=moby1234
export GITEA_URL=http://git.dockerlabs.xyz/moby/demo-app.git

flux bootstrap git \
  --url=$GITEA_URL \
  --branch=main \
  --username=$GITEA_USER \
  --password=$GITEA_PASSWORD \
  --token-auth=true \
  --path=clusters/dev \
  --allow-insecure-http=true \
  --components-extra=image-reflector-controller,image-automation-controller
```

This takes about a minute. Flux will:

- Clone the repo
- Generate manifests under `clusters/dev/flux-system/`
- Commit and push them
- Apply them to the cluster

The `--components-extra` flag installs the **image-reflector** and **image-automation** controllers — you'll need them in Section 5.

> [!NOTE]
> `--allow-insecure-http=true` is required because Gitea is served over plain HTTP in this lab. In production you'd use HTTPS and SSH keys, not basic auth over HTTP.

## What just happened?

Look at the new pods:

```bash
kubectl get pods -n flux-system
```

You should see five Flux controllers running: `source-controller`, `kustomize-controller`, `helm-controller`, `notification-controller`, plus `image-reflector-controller` and `image-automation-controller`.

Inspect the resources Flux created:

```bash
flux get all -A
```

Note the entry under `Kustomization`: `flux-system/flux-system`. Flux is reconciling **itself** from Git.

Now look at what was pushed to Gitea. Click the :tabLink[Gitea tab]{href="http://git.dockerlabs.xyz/moby/demo-app" id="gitea"} and navigate to `clusters/dev/flux-system/`. You'll find:

- `gotk-components.yaml` — the Flux controllers
- `gotk-sync.yaml` — the `GitRepository` + `Kustomization` pointing at this folder
- `kustomization.yaml` — ties them together

## Make a working clone

You'll need a local clone of the repo for everything that follows.

```bash
git clone http://moby:moby1234@git.dockerlabs.xyz/moby/demo-app.git flux-config
```

The clone goes into `flux-config/`. Take a quick look:

```bash
ls flux-config
```

You should see `apps/`, `website-src/`, `extras/`, `README.md`, and the new `clusters/` directory created by the bootstrap.

Configure Git so commits from the workspace are attributable:

```bash
cd flux-config && git config user.email "you@example.com" && git config user.name "GitOps Learner" && cd ..
```

✅ Flux is installed, watching Git, and you have a clone to push changes through. Time to deploy something.
