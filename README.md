WordPress ArgoCD Provider
=========================

This repo is the provider-facing GitOps input for a KubePlus + ArgoCD demo.

It is intentionally small so Argo CD repo-server does not need to fetch the
full `kubeplus` repository just to render the provider-side manifests.

What this repo manages
----------------------

- The provider-side `ResourceComposition` for `GitopsWPService`
- The Argo CD `Application` that syncs that provider manifest

What this repo does not manage
------------------------------

- KubePlus installation
- Argo CD installation
- Tenant instances of `GitopsWPService`

Prerequisites
-------------

- KubePlus is installed in the cluster.
- The KubePlus provider and consumer service accounts already exist.
- Argo CD sync impersonation is enabled:

  `kubectl patch cm argocd-cm -n argocd --type merge -p '{"data":{"application.sync.impersonation.enabled":"true"}}'`

- An Argo CD `AppProject` exists that syncs to `default` as
  `kubeplus-saas-provider`.

Quick start
-----------

1. Apply the Argo CD app:

   `kubectl apply -f argocd-provider-app.yaml -n argocd`

2. Wait for the CRD:

   `until kubectl get crds | grep gitopswpservices.platformapi.kubeplus; do echo "Waiting for CRD..."; sleep 2; done`

3. Verify:

   `kubectl get application kubeplus-wordpress-provider -n argocd`
   `kubectl get resourcecomposition -A`
   `kubectl get crds | grep gitopswpservices.platformapi.kubeplus`
