# Helm Releases the GitOps Way

Plain manifests are great, but most real apps ship as **Helm charts**. Flux's `helm-controller` lets you declare a chart + values in Git and treats the resulting release as just another reconciled resource.

You'll deploy [podinfo](https://github.com/stefanprodan/podinfo) — a popular reference microservice — via Helm.

## Three resources, one outcome

```mermaid
graph LR
    HR["HelmRepository<br/>(where the chart lives)"] --> HRel["HelmRelease<br/>(which chart + which values)"]
    HRel --> Pod["podinfo Deployment<br/>+ Service"]
```

- **HelmRepository** — points at a chart repo (a URL serving an `index.yaml`)
- **HelmRelease** — declares "install chart X version Y with these values"
- The **helm-controller** does the actual `helm install`/`helm upgrade`

## Author the resources

1. Create a Flux `Kustomization` that watches a new folder for podinfo:

    ```yaml save-as=flux-config/clusters/dev/podinfo.yaml
    apiVersion: kustomize.toolkit.fluxcd.io/v1
    kind: Kustomization
    metadata:
      name: podinfo
      namespace: flux-system
    spec:
      interval: 1m
      path: ./apps/podinfo
      prune: true
      sourceRef:
        kind: GitRepository
        name: flux-system
      timeout: 5m
      wait: true
    ```

2. Add a namespace for podinfo:

    ```yaml save-as=flux-config/apps/podinfo/namespace.yaml
    apiVersion: v1
    kind: Namespace
    metadata:
      name: podinfo
    ```

3. Add a `HelmRepository` pointing at the public podinfo chart repo:

    ```yaml save-as=flux-config/apps/podinfo/helmrepository.yaml
    apiVersion: source.toolkit.fluxcd.io/v1
    kind: HelmRepository
    metadata:
      name: podinfo
      namespace: podinfo
    spec:
      interval: 5m
      url: https://stefanprodan.github.io/podinfo
    ```

4. Add a `HelmRelease` that installs the chart with custom values:

    ```yaml save-as=flux-config/apps/podinfo/helmrelease.yaml
    apiVersion: helm.toolkit.fluxcd.io/v2
    kind: HelmRelease
    metadata:
      name: podinfo
      namespace: podinfo
    spec:
      interval: 5m
      chart:
        spec:
          chart: podinfo
          version: ">=6.5.0"
          sourceRef:
            kind: HelmRepository
            name: podinfo
            namespace: podinfo
      values:
        replicaCount: 2
        ui:
          message: "Hello from Flux 🚀"
        ingress:
          enabled: true
          className: traefik
          hosts:
            - host: podinfo.dockerlabs.xyz
              paths:
                - path: /
                  pathType: ImplementationSpecific
    ```

5. Add a `kustomization.yaml` that ties the three files together:

    ```yaml save-as=flux-config/apps/podinfo/kustomization.yaml
    apiVersion: kustomize.config.k8s.io/v1beta1
    kind: Kustomization
    resources:
      - namespace.yaml
      - helmrepository.yaml
      - helmrelease.yaml
    ```

6. Commit and push:

    ```bash
    cd flux-config && git add clusters/dev/podinfo.yaml apps/podinfo && git commit -m "Add podinfo HelmRelease" && git push && cd ..
    ```

7. Force an immediate reconcile:

    ```bash
    flux reconcile kustomization flux-system --with-source
    ```

## Watch Flux install the chart

Wait for the chart to be downloaded and applied (roughly 30–60 seconds):

```bash
flux get helmreleases -A
```

Once `Ready: True`, look at the pods:

```bash
kubectl get pods -n podinfo
```

Two `podinfo-…` pods, matching the `replicaCount: 2` you set.

Open :tabLink[podinfo.dockerlabs.xyz]{href="http://podinfo.dockerlabs.xyz" id="podinfo"}. You should see the podinfo UI with **"Hello from Flux 🚀"** as the greeting — that came from the `values` you committed.

## Upgrade by editing values

Change the message and the replica count, then push.

1. Update the HelmRelease values:

    ```yaml save-as=flux-config/apps/podinfo/helmrelease.yaml
    apiVersion: helm.toolkit.fluxcd.io/v2
    kind: HelmRelease
    metadata:
      name: podinfo
      namespace: podinfo
    spec:
      interval: 5m
      chart:
        spec:
          chart: podinfo
          version: ">=6.5.0"
          sourceRef:
            kind: HelmRepository
            name: podinfo
            namespace: podinfo
      values:
        replicaCount: 4
        ui:
          message: "GitOps wins again ✨"
        ingress:
          enabled: true
          className: traefik
          hosts:
            - host: podinfo.dockerlabs.xyz
              paths:
                - path: /
                  pathType: ImplementationSpecific
    ```

2. Commit and push:

    ```bash
    cd flux-config && git add apps/podinfo/helmrelease.yaml && git commit -m "Bump podinfo replicas and message" && git push && cd ..
    ```

3. Reconcile and watch the helm upgrade happen:

    ```bash
    flux reconcile helmrelease podinfo -n podinfo --with-source
    ```

4. Confirm the rollout:

    ```bash
    kubectl get pods -n podinfo
    ```

Refresh :tabLink[podinfo.dockerlabs.xyz]{href="http://podinfo.dockerlabs.xyz" id="podinfo"} and watch the message update.

> [!NOTE]
> Behind the scenes Flux ran `helm upgrade`. You can verify with `helm list -n podinfo` (the workspace ships with `helm`).

✅ Helm charts now flow through Git just like plain manifests. Next: getting Flux to update image tags for you automatically.
