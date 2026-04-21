# Kubernetes Deployment Strategies

This directory contains manifests implementing every deployment strategy
required by the assignment. All manifests target the `aceest-fitness`
namespace (`namespace.yaml`). Images are tagged `DOCKERHUB_USER/aceest-fitness:...`
— the Jenkins pipeline substitutes the real Docker Hub username and build
tag with `sed` before `kubectl apply`.

| Strategy       | Folder           | Promote                                                             | Rollback                                              |
| -------------- | ---------------- | ------------------------------------------------------------------- | ----------------------------------------------------- |
| Rolling Update | `rolling-update` | `kubectl apply -f rolling-update/`                                  | `kubectl rollout undo deploy/aceest-fitness`          |
| Blue-Green     | `blue-green`     | `kubectl patch svc aceest-fitness-bg -p '{"spec":{"selector":{"app":"aceest-fitness","color":"green"}}}'` | same patch with `"blue"`              |
| Canary         | `canary`         | `kubectl scale deploy aceest-fitness-canary --replicas=N`           | `kubectl scale deploy aceest-fitness-canary --replicas=0` |
| Shadow         | `shadow`         | Apply `istio-mirror.yaml` on Istio-enabled cluster                  | Delete the VirtualService                             |
| A/B Testing    | `ab-testing`     | Ship variant B; route with `x-variant: B` header (Istio)            | Drop the header / delete VirtualService               |

## Quick start (Minikube)

```bash
minikube start
kubectl apply -f namespace.yaml
kubectl apply -f rolling-update/
kubectl -n aceest-fitness get pods,svc
minikube service -n aceest-fitness aceest-fitness --url
```

## Rollback safety net

All `Deployment` objects set `revisionHistoryLimit: 10`, so `kubectl rollout
undo` can instantly revert to any of the last ten ReplicaSets, fulfilling the
"revert to the last stable version" requirement in the assignment.
