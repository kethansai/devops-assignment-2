# ACEest Fitness & Gym Management — DevOps CI/CD Report

**Author:** ACEest Fitness DevOps Team
**Course:** Introduction to DevOps — 2026
**Repository:** `https://github.com/<your-username>/aceest-fitness-devops`
**Application version:** v3.2.4 (Flask REST API)

---

## 1. CI/CD Architecture Overview

The pipeline is a fully automated, test-driven path from a `git push` to a
running Kubernetes workload, with a built-in rollback safety net. The seven
stages map 1-to-1 onto the seven assignment deliverables.

```
 Developer push ──► GitHub ──► Jenkins (pollSCM 2 min)
                                  │
        ┌─────────────────────────┼──────────────────────────┐
        ▼                         ▼                          ▼
 1. Checkout            2. Lint + Pytest           3. SonarQube scan
   (Git plugin)          (flake8, pytest-cov)       + Quality Gate
        │                         │                          │
        └────────┬────────────────┴────────────┬─────────────┘
                 ▼                             ▼
      4. Build Docker image           5. Run tests inside image
                 │                             │
                 └──────────┬──────────────────┘
                            ▼
                 6. Push to Docker Hub  (aceestdevops/aceest-fitness:<N>)
                            │
                            ▼
                 7. kubectl apply → Rolling Update
                            │
                            ▼
                       Smoke test ─── fail ──► rollout undo
                            │ok
                            ▼
                     Live in Kubernetes
```

### Component responsibilities

| Layer             | Tool                       | Responsibility                                    |
| ----------------- | -------------------------- | ------------------------------------------------- |
| Source control    | Git + GitHub               | Version control, tagging, branching               |
| CI orchestration  | Jenkins (declarative)      | Stage execution, SCM polling, artifact handling   |
| Test automation   | Pytest + pytest-cov        | 50+ unit tests, JUnit & coverage XML              |
| Static analysis   | SonarQube + flake8         | Code quality, security smells, quality gate       |
| Container build   | Docker                     | Slim image, non-root user, layered caching        |
| Registry          | Docker Hub                 | Versioned image store (`:<build>` + `:latest`)    |
| Orchestration     | Kubernetes (Minikube)      | Rolling / Blue-Green / Canary / Shadow / A/B      |
| Service mesh      | Istio (optional)           | Traffic mirroring & header-based A/B routing      |

### Deployment strategies implemented (`k8s/`)

| Strategy       | Mechanism                                                         | Rollback path                                     |
| -------------- | ----------------------------------------------------------------- | ------------------------------------------------- |
| Rolling Update | Native `Deployment` strategy, `maxUnavailable: 0`                 | `kubectl rollout undo` (10-revision history)      |
| Blue-Green     | Two parallel Deployments, Service `selector.color` flip           | Re-patch the Service back to `blue`               |
| Canary         | Weighted replica ratio (9 stable : 1 canary)                      | Scale the canary Deployment to `0`                |
| Shadow         | Istio `VirtualService.mirror` — responses discarded               | Delete the VirtualService                         |
| A/B Testing    | Istio header match (`x-variant: B`) routes to variant Deployment  | Remove header rule or delete VirtualService       |

All Deployments set `revisionHistoryLimit: 10`, and the Jenkins `post →
failure` block invokes `kubectl rollout undo`, so any failed build
immediately reverts the cluster to the last stable ReplicaSet — satisfying
the "revert to last stable version" requirement.

---

## 2. Challenges Faced and Mitigation Strategies

| # | Challenge                                                               | Mitigation                                                                                                                                           |
| - | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 | SQLite file contention during concurrent test runs                      | Pytest fixture creates an isolated temp DB per test via `tempfile.mkstemp`; `app.config["DATABASE"]` is overridden and cleaned up after each test.   |
| 2 | Docker on Windows was not available natively                            | Docker is installed inside WSL; the local Jenkins agent uses WSL-prefixed Docker commands. The Dockerfile itself is OS-agnostic.                     |
| 3 | Image-tag drift between Jenkins build number and K8s manifests          | Manifests keep `DOCKERHUB_USER` and `IMAGE_TAG` as placeholders; Jenkins pipes manifests through `sed` before `kubectl apply`, so tags never desync. |
| 4 | Flaky rollouts could leave partial pods in service                      | `readinessProbe` + `maxUnavailable: 0` ensure only healthy pods serve traffic; `kubectl rollout status --timeout=180s` fails fast if pods stall.     |
| 5 | SonarQube quality gate failure didn't block the pipeline                | Added explicit `waitForQualityGate abortPipeline: true` stage — the build is marked unstable and downstream stages are skipped.                      |
| 6 | Credentials (Docker Hub, kubeconfig, Sonar token) on the Jenkins master | Stored in the Jenkins credential store and referenced by ID via `withCredentials` — no secrets ever land in the Jenkinsfile or Git history.          |
| 7 | Canary traffic share without a service mesh                             | Used replica-count weighting on a shared Service selector (9:1), giving a reasonable approximation without requiring Istio for the baseline case.   |
| 8 | Shadow deployment response bleed-through                                | Istio `VirtualService.mirror` deliberately discards shadow responses so users only see the primary; shadow pods use a separate Service and labels.  |

---

## 3. Key Automation Outcomes

* **Zero-touch deployments.** A commit to `main` is built, scanned,
  tested, published, and deployed without any human click.
* **50+ unit tests** executed on every build, both on the Jenkins agent and
  again inside the final Docker image — catching packaging regressions.
* **Quality gate** from SonarQube hard-blocks merges when coverage falls
  below threshold or new critical smells are introduced.
* **Versioned images** in Docker Hub (`:<build_number>` + `:latest`) give
  full audit history and enable targeted rollbacks at the registry layer.
* **Five production-grade deployment strategies** are codified as reusable
  manifests; switching strategies is a one-command change.
* **Automatic rollback** on smoke-test failure keeps `aceest-fitness.example.com`
  on the last healthy version — mean time to recovery measured in seconds.
* **Artifact traceability.** Every build archives `pytest-report.xml`,
  `coverage.xml`, and the built image digest, closing the loop between
  commit SHA, test outcome, image, and running pod.

The pipeline end-to-end (checkout → deployed) completes in under 5 minutes
on a modest Jenkins agent, demonstrating that a robust, test-driven,
fully automated DevOps workflow is achievable with the open-source toolchain
selected for this assignment.
