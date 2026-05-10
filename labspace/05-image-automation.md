# Image Update Automation

So far Git has been driving every change. But what about the deployment-pipeline scenario where a CI build produces a new image tag — and you want that tag to land in Git automatically?

Flux's **image automation** makes the controller commit new image tags back to your repo. The flow:

```mermaid
graph LR
    Build[CI builds<br/>image:1.1.0] --> Reg[(Registry)]
    IR[ImageRepository<br/>scans tags] --> Reg
    IP[ImagePolicy<br/>picks latest semver] --> IR
    IUA[ImageUpdateAutomation<br/>commits change] --> IP
    IUA -- "git push" --> Repo[(Git repo)]
    Flux[Kustomization] --> Repo
    Flux --> Cluster[(Cluster rolls<br/>out new image)]
```

You'll switch the website over to a custom image you build yourself, then watch Flux promote a new version.

## Build and push v1.0.0

The `website-src/` directory has a `Dockerfile` and `index.html`. Build the image and push it to the in-cluster registry:

```bash
docker build -t registry.dockerlabs.xyz/website:1.0.0 ./website-src
```

```bash
docker push registry.dockerlabs.xyz/website:1.0.0
```

> [!NOTE]
> The local registry at `registry.dockerlabs.xyz` is unauthenticated and is reachable both from the workspace (where `docker push` happens) and from inside k3s (where the kubelet pulls).

Confirm the tag landed:

```bash
curl -sS http://registry.dockerlabs.xyz/v2/website/tags/list
```

You should see `{"name":"website","tags":["1.0.0"]}`.

## Switch the deployment to your custom image

Update `apps/website/deployment.yaml` to use your image and add the **image policy marker** that tells Flux which line to rewrite:

1. Update the deployment manifest. Note the `# {"$imagepolicy": "flux-system:website"}` comment — that's the marker Flux looks for:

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
              image: registry.dockerlabs.xyz/website:1.0.0 # {"$imagepolicy": "flux-system:website"}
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

## Author the automation resources

You need three Flux resources to scan the registry, pick a tag, and commit the change.

1. Create an `ImageRepository` to scan the registry for tags:

    ```yaml save-as=flux-config/clusters/dev/website-image-repository.yaml
    apiVersion: image.toolkit.fluxcd.io/v1beta2
    kind: ImageRepository
    metadata:
      name: website
      namespace: flux-system
    spec:
      image: registry.dockerlabs.xyz/website
      interval: 30s
      insecure: true
    ```

2. Create an `ImagePolicy` to pick the best tag (semver `>=1.0.0`):

    ```yaml save-as=flux-config/clusters/dev/website-image-policy.yaml
    apiVersion: image.toolkit.fluxcd.io/v1beta2
    kind: ImagePolicy
    metadata:
      name: website
      namespace: flux-system
    spec:
      imageRepositoryRef:
        name: website
      policy:
        semver:
          range: ">=1.0.0"
    ```

3. Create an `ImageUpdateAutomation` that rewrites the marked image in Git and commits the change:

    ```yaml save-as=flux-config/clusters/dev/website-image-update.yaml
    apiVersion: image.toolkit.fluxcd.io/v1beta2
    kind: ImageUpdateAutomation
    metadata:
      name: website
      namespace: flux-system
    spec:
      interval: 1m
      sourceRef:
        kind: GitRepository
        name: flux-system
      git:
        checkout:
          ref:
            branch: main
        commit:
          author:
            name: fluxbot
            email: fluxbot@example.com
          messageTemplate: |
            Automated image update

            Files changed:
            {{ range $filename, $_ := .Updated.Files -}}
            - {{ $filename }}
            {{ end -}}
        push:
          branch: main
      update:
        path: ./apps/website
        strategy: Setters
    ```

4. Commit all four files and push:

    ```bash
    cd flux-config && git add apps/website/deployment.yaml clusters/dev/website-image-*.yaml && git commit -m "Wire up image automation for website" && git push && cd ..
    ```

5. Reconcile so Flux picks up the new resources right away:

    ```bash
    flux reconcile kustomization flux-system --with-source
    ```

6. Confirm Flux can see the registry:

    ```bash
    flux get image all
    ```

    You should see one `ImageRepository` (`Successful scan, found 1 tags`), one `ImagePolicy` (`Latest image tag for ... resolved to 1.0.0`), and one `ImageUpdateAutomation`.

## Push v1.1.0 and watch the magic

Now bump the website and ship a new version.

1. Update the page content to make the change visible:

    ```html save-as=website-src/index.html
    <!doctype html>
    <html lang="en">
      <head>
        <meta charset="utf-8" />
        <title>Flux GitOps Demo</title>
        <style>
          body {
            font-family: system-ui, sans-serif;
            background: #142029;
            color: #b9f6ca;
            display: grid;
            place-items: center;
            height: 100vh;
            margin: 0;
          }
          .card {
            text-align: center;
            padding: 2rem 3rem;
            border: 1px solid #2e5d4e;
            border-radius: 12px;
            background: #1d2f3a;
          }
          .v {
            font-size: 0.9rem;
            opacity: 0.7;
            margin-top: 1rem;
          }
          h1 {
            margin: 0;
          }
        </style>
      </head>
      <body>
        <div class="card">
          <h1>🤖 Auto-promoted by Flux</h1>
          <p>This page was deployed by an image-update commit.</p>
          <p class="v">version 1.1.0</p>
        </div>
      </body>
    </html>
    ```

2. Build and push as v1.1.0:

    ```bash
    docker build -t registry.dockerlabs.xyz/website:1.1.0 ./website-src
    ```

    ```bash
    docker push registry.dockerlabs.xyz/website:1.1.0
    ```

3. Tell Flux to scan again (or wait 30s):

    ```bash
    flux reconcile image repository website
    ```

4. Watch the policy resolve to the new tag:

    ```bash
    flux get image policy website
    ```

    `LatestImage` should now be `registry.dockerlabs.xyz/website:1.1.0`.

5. Wait up to a minute, then check the Git log on the working clone:

    ```bash
    cd flux-config && git pull && git log --oneline -3 && cd ..
    ```

    You'll see a new commit by `fluxbot` titled "Automated image update". Flux wrote it for you.

6. Confirm the rollout in the cluster:

    ```bash
    kubectl rollout status deployment/website -n demo
    ```

7. Refresh :tabLink[website.dockerlabs.xyz]{href="http://website.dockerlabs.xyz" id="website"}. The page now shows "🤖 Auto-promoted by Flux" — Git, registry, and cluster all agree.

> [!TIP]
> Want stricter promotion? Use a semver range like `~1.0.0` (only patch updates) or `>=1.0.0 <2.0.0` (minor + patch, no breaking majors).

✅ A new image now flows from `docker push` → Flux scan → Git commit → cluster rollout, hands-off. Next: getting notified when Flux does things.
