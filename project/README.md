# Flux GitOps Lab

This workspace contains starter files for the **GitOps with Flux** labspace.

```
.
├── apps/
│   └── website/        Plain Kubernetes manifests for the demo website
├── website-src/        Source for a custom container image (used in Section 5)
└── extras/
    └── webhook-receiver.yaml   Helper pod for Section 6 (notifications)
```

When the labspace starts, the contents of this directory are committed to
`moby/demo-app` on the in-cluster Gitea instance. You will bootstrap Flux
into that same repository, then add Flux resources that reference these
files.

Follow the instructions in the left panel to begin.
