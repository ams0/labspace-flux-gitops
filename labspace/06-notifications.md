# Notifications & Wrap-up

You've automated everything end-to-end. The last piece: knowing when something happens — or fails. Flux's **notification-controller** turns reconciliation events into HTTP webhooks you can send to Slack, Discord, MS Teams, PagerDuty, or any generic endpoint.

## How it works

Two CRDs, one stream of events:

```mermaid
graph LR
    Events[Reconciliation events] --> Alert
    Alert -- "matches"--> Provider
    Provider -- "POST" --> Hook["Webhook endpoint<br/>(Slack, custom URL, …)"]
```

- **Provider** — describes the destination (URL, type, optional secret with credentials)
- **Alert** — selects which events are relevant (which sources, which severity)

You'll deploy a tiny webhook receiver inside the cluster, point a Provider at it, and watch real Flux events arrive.

## Deploy a webhook receiver

The starter files include a `webhook-receiver.yaml` that runs an `http-echo` pod. Apply it directly:

```bash
kubectl apply -f extras/webhook-receiver.yaml
```

Confirm it's up:

```bash
kubectl get pods -n webhook-receiver
```

The Service is reachable inside the cluster at `http://receiver.webhook-receiver.svc.cluster.local:8080`.

## Author the Provider and Alert

1. Create a `Provider` pointing at the receiver:

    ```yaml save-as=flux-config/clusters/dev/notification-provider.yaml
    apiVersion: notification.toolkit.fluxcd.io/v1beta3
    kind: Provider
    metadata:
      name: in-cluster-webhook
      namespace: flux-system
    spec:
      type: generic
      address: http://receiver.webhook-receiver.svc.cluster.local:8080/flux
    ```

    `type: generic` sends a plain JSON POST. Other types (`slack`, `teams`, `discord`, …) format the payload for that platform.

2. Create an `Alert` that forwards events from every Kustomization and HelmRelease at `info` severity or above:

    ```yaml save-as=flux-config/clusters/dev/notification-alert.yaml
    apiVersion: notification.toolkit.fluxcd.io/v1beta3
    kind: Alert
    metadata:
      name: all-flux-events
      namespace: flux-system
    spec:
      providerRef:
        name: in-cluster-webhook
      eventSeverity: info
      eventSources:
        - kind: Kustomization
          name: "*"
        - kind: HelmRelease
          name: "*"
        - kind: GitRepository
          name: "*"
    ```

3. Commit and push:

    ```bash
    cd flux-config && git add clusters/dev/notification-*.yaml && git commit -m "Add Flux notifications" && git push && cd ..
    ```

4. Reconcile:

    ```bash
    flux reconcile kustomization flux-system --with-source
    ```

5. Verify the resources are live:

    ```bash
    flux get alerts -A && flux get providers -A
    ```

    Both should show `Ready: True`.

## Trigger an event and watch it arrive

Force a reconciliation so Flux emits some events:

```bash
flux reconcile kustomization website --with-source
```

Now stream the receiver's logs:

```bash
kubectl logs -n webhook-receiver -l app=receiver --tail=200
```

You should see JSON payloads from Flux — each one captures an event like `info: ReconciliationSucceeded` or `info: HelmChart pulled`. Real fields you'll find in the payload:

- `involvedObject` — which Flux resource fired the event
- `severity` — `info`, `error`
- `reason` and `message` — what happened
- `metadata` — extra context (revision, cluster, …)

> [!TIP]
> Swap `type: generic` for `type: slack` and add a `secretRef` containing your Slack webhook URL — that's all it takes to send these to a real channel.

## Final state check

Look at everything Flux is managing:

```bash
flux get all -A
```

You should see, all `Ready: True`:

- 1 `GitRepository` (the bootstrap repo)
- 1 `HelmRepository` (podinfo)
- 1 `HelmChart` (downloaded podinfo chart)
- 3 `Kustomization`s — `flux-system`, `website`, `podinfo`
- 1 `HelmRelease` (podinfo)
- 1 `ImageRepository`, 1 `ImagePolicy`, 1 `ImageUpdateAutomation`
- 1 `Alert`, 1 `Provider`

Every single one of those was created by a `git push`. None of them by `kubectl apply`.

## 🎓 What you learned

- **GitOps fundamentals** — the cluster reconciles itself against Git, and drift is automatically corrected
- **Bootstrap** — `flux bootstrap` is self-managing: Flux owns its own manifests
- **Sources & Kustomizations** — `GitRepository` + `Kustomization` for plain manifests
- **HelmRelease** — declarative Helm with values in Git
- **Image automation** — `ImageRepository` + `ImagePolicy` + `ImageUpdateAutomation` write tag bumps back to Git
- **Notifications** — `Provider` + `Alert` forward events to webhooks

## 🚀 Where to go next

- **Multi-tenancy** — give each team its own `Kustomization` with restricted RBAC via `spec.serviceAccountName`
- **Multi-cluster** — point one Flux instance at many clusters with `kubeConfig` secrets, or run Flux in each
- **OCIRepository** — store manifests in an OCI registry instead of Git for fast pulls
- **Receivers** — let GitHub/Gitea push directly to Flux to reconcile on every commit (no polling)
- **Dependency ordering** — `dependsOn` between Kustomizations to enforce install order
- **Progressive delivery** — pair Flux with [Flagger](https://flagger.app) for canaries and blue/green deployments

Read more at <https://fluxcd.io/flux/concepts/>.

🎉 You've built a fully automated GitOps pipeline. Go ship something.
