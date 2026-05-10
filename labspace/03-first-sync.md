# Sync Your First App

Flux is now watching `clusters/dev/` in the Gitea repo. Anything you commit to that path gets reconciled into the cluster.

In this section you will tell Flux to deploy the `apps/website` manifests that are already in the repo.

## Two ways to add apps

Flux uses a **layered Kustomization** pattern:

```mermaid
graph TD
    Root["Kustomization: flux-system<br/>(watches clusters/dev/)"] --> Website["Kustomization: website<br/>(watches apps/website/)"]
    Website --> Resources["Deployment + Service + Ingress<br/>+ Namespace"]
```

The bootstrap created the **root** Kustomization. You'll add a **child** Kustomization that points at `./apps/website` in the same Git repo.

## Author the website Kustomization

1. Create a Flux `Kustomization` resource that points at `./apps/website`:

    ```yaml save-as=flux-config/clusters/dev/website.yaml
    apiVersion: kustomize.toolkit.fluxcd.io/v1
    kind: Kustomization
    metadata:
      name: website
      namespace: flux-system
    spec:
      interval: 1m
      path: ./apps/website
      prune: true
      sourceRef:
        kind: GitRepository
        name: flux-system
      timeout: 2m
      wait: true
    ```

    Key fields:

    - `path` — the folder in Git that holds the `kustomization.yaml`
    - `prune: true` — if you delete a manifest from Git, Flux deletes it from the cluster
    - `sourceRef` — reuses the same `GitRepository` the bootstrap created
    - `wait: true` — the Kustomization is only `Ready` once every resource is healthy

2. Commit and push the new file:

    ```bash
    cd flux-config && git add clusters/dev/website.yaml && git commit -m "Add website Kustomization" && git push && cd ..
    ```

3. Tell Flux to reconcile *now* instead of waiting up to a minute:

    ```bash
    flux reconcile kustomization flux-system --with-source
    ```

4. Watch the new resources appear:

    ```bash
    flux get kustomizations
    ```

    You should see two rows: `flux-system` and the new `website`, both `Ready: True`.

5. Confirm the workload is running:

    ```bash
    kubectl get all -n demo
    ```

6. Open the deployed site at :tabLink[website.dockerlabs.xyz]{href="http://website.dockerlabs.xyz" id="website"}. You should see the **Flux GitOps Demo** card.

> [!TIP]
> Traefik is routing `website.dockerlabs.xyz` → the Service in the `demo` namespace via the Ingress you committed.

## Make a change through Git

Right now the deployment runs **1 replica**. Scale it to 3 — but the GitOps way.

1. Edit the deployment's `replicas` field. Use this updated manifest:

    ```yaml save-as=flux-config/apps/website/deployment.yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: website
      namespace: demo
      labels:
        app: website
    spec:
      replicas: 3
      selector:
        matchLabels:
          app: website
      template:
        metadata:
          labels:
            app: website
        spec:
          containers:
            - name: website
              image: nginx:1.25.0
              ports:
                - containerPort: 80
              resources:
                requests:
                  cpu: 10m
                  memory: 16Mi
                limits:
                  cpu: 100m
                  memory: 64Mi
              readinessProbe:
                httpGet:
                  path: /
                  port: 80
                initialDelaySeconds: 1
                periodSeconds: 5
    ```

2. Commit and push:

    ```bash
    cd flux-config && git add apps/website/deployment.yaml && git commit -m "Scale website to 3 replicas" && git push && cd ..
    ```

3. Reconcile and watch the rollout:

    ```bash
    flux reconcile kustomization website --with-source && kubectl get pods -n demo
    ```

    You should now see three `website-…` pods.

> [!IMPORTANT]
> What you did **not** do: `kubectl scale`. Try running `kubectl scale deployment/website -n demo --replicas=1` and watch what happens — within a minute, Flux notices drift and scales it back to 3. Git wins.

## Try it: detect drift

Manually scale to 1 and watch Flux undo it:

```bash
kubectl scale deployment/website -n demo --replicas=1 && sleep 5 && kubectl get pods -n demo
```

Wait up to a minute, then:

```bash
kubectl get pods -n demo
```

Replicas are back to 3. **Git is the source of truth.**

✅ You've deployed an app and proved that Flux corrects drift. Next: Helm releases.
