# Kubernetes Practices

A practice repository for learning Kubernetes by writing and applying YAML manifests — not a production application.

## What this repo is

This is where I practised Kubernetes fundamentals hands-on: creating manifests, applying them to a local cluster, and checking that the resources behaved as expected. There is no application code here — just Kubernetes manifests to learn from.

## What is practised

- Pods
- Deployments
- Services
- Namespaces
- ReplicaSets
- DaemonSets
- Secrets
- ReplicationControllers and resource requests/limits (see the manifest files below)

One example from this repo: an NGINX Deployment with two replicas, exposed through a NodePort Service.

## Files in this repo

The manifests in the repository root, as they appear on GitHub:

- `pod-defination1.yml`, `pod-defination2.yml`, `pod-defination3.yml`, `pod-defination4.yml` — Pod manifests
- `pod-defination-secret1.yml`, `secret1.yml` — Pod and Secret manifests
- `deployment1.yml`, `deployment2.yml`, `deployment3.yml` — Deployment manifests
- `replica-set1.yml`, `replica-set2.yml` — ReplicaSet manifests
- `replication-controller.yml` — ReplicationController manifest
- `DaemonSet.yml` — DaemonSet manifest
- `namespace1.yml` — Namespace manifest
- `service1.yml`, `service2.yml` — Service manifests
- `Requestsandlimits1.yml` — Resource requests and limits

A `.pod-defination-secret.yml.swp` editor file is also present in the repository root. It is not a manifest — it is a leftover editor swap file.

The contents of individual files are not described here. Open a file to see exactly what it defines before applying it.

## Prerequisites

- `kubectl` installed and configured.
- A local Kubernetes cluster — for example KIND or minikube.

## How to use

Apply a manifest to your cluster with `kubectl apply`, pointing at the file you want to try — for example:

```
kubectl apply -f deployment1.yml
```

Then check the resource it creates — for example, list the pods or deployments in the namespace — and delete it when you are done practising with it.

## Author

**Mandalapu Mohan Sai** — Associate Cloud / DevOps Engineer, Hyderabad, India

- LinkedIn: https://linkedin.com/in/mohan-sai-mandalapu-4768b1354
- GitHub: https://github.com/mohansailearn
- Portfolio: https://mohansailearn.github.io
- Email: mohansai9ra8@gmail.com

I am looking for an entry-level DevOps / Cloud Engineer role in India. Feedback is welcome.
