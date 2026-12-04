# Kubernetes Assignment: Fix the Broken Deployment Strategies

This project is a live dashboard for Kubernetes deployment strategies. Every colored box on the page is **one real backend pod**. When the project works, you can watch Recreate, Rolling Update, Blue/Green and Canary happen live, and a traffic bar shows which version is really answering users.

**Right now it does not work.** We broke this repository on purpose in **19 places**. Your job as a DevOps engineer is to find every problem, fix it, get the whole system running live, and prove it with screenshots.

---

## The assignment

### What is broken
- There are **exactly 19 problems**.
- They can be anywhere in the repository: application code, Dockerfiles, Kubernetes manifests, cluster config or build tooling.
- Every problem is a real mistake you will meet at work: a wrong value, a wrong name, a missing permission, a wrong path, a wrong order, a mismatch between two files.
- The Go code compiles and the frontend type-checks. Nothing is caught at compile time. You have to build, deploy, observe and debug.
- One problem can hide another. Fixing one often shows you the next.

### Tools you should use
`docker build` / `docker run`, `kubectl get / describe / logs / events`, `kubectl get endpoints`, `kubectl auth can-i`, `kubectl port-forward`, `curl`, the browser DevTools (Console and Network tabs), and [docs/architecture.md](docs/architecture.md), which describes how the system is **supposed** to work.

### Rules
1. Fork this repository (or use the template), create a branch named `fix/<your-name>`, and fix the problems there.
2. Fix the root cause. Do not delete features, skip steps or hard-code around a problem.
3. Do not rename the Deployments, Services, namespace, images or make targets. The e2e test and the Makefile depend on them.
4. One fix = one commit is recommended (for example `fix #7: ...`). It makes your work easy to review.

### What you must submit
1. **Your repository link** (the branch with all fixes).
2. **The solution table** below, filled in, in your `README.md`.
3. **Screenshots** (put them in a `screenshots/` folder and link them in your README):

| # | Screenshot | What it must show |
|---|---|---|
| S1 | `make up` | finishes with `Dashboard ready → http://localhost:30080` |
| S2 | `kubectl get pods,svc -n color-demo` | the dashboard pod `Running` and `1/1` ready |
| S3 | Dashboard, Recreate | during `make upgrade TO=v2`: a gap with "unreachable" traffic, then v2 only |
| S4 | Dashboard, Rolling Update | during `make upgrade TO=v2`: royalblue **and** mediumseagreen boxes serving at the same time, no errors |
| S5 | Dashboard, Rolling Update with v4 | `make upgrade TO=v4`: the purple pod never becomes ready and v1 keeps serving (then `make undo`) |
| S6 | Dashboard, Blue/Green | after `make bg-deploy-green`: green pods ready but "no traffic"; then after `make bg-switch`: 100% green |
| S7 | Dashboard, Canary | `make canary-deploy TO=v2`: about 10% of traffic on v2; then `make canary-30`: about 30% |
| S8 | Dashboard, bad canary | `make canary-deploy TO=v3`: red ring on the orange pod, errors in the traffic bar; then `make canary-abort` |
| S9 | `make e2e` | the terminal ends with `ALL STRATEGIES PASSED` |

The connection badge at the top of the dashboard must say **live** in every dashboard screenshot.

### Solution table (copy this into your README and fill it in)
Number the problems in the order **you** found them.

| Problem # | File | Line(s) | What was wrong | How I fixed it | How I found it (command / symptom) |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |
| 4 | | | | | |
| 5 | | | | | |
| 6 | | | | | |
| 7 | | | | | |
| 8 | | | | | |
| 9 | | | | | |
| 10 | | | | | |
| 11 | | | | | |
| 12 | | | | | |
| 13 | | | | | |
| 14 | | | | | |
| 15 | | | | | |
| 16 | | | | | |
| 17 | | | | | |
| 18 | | | | | |
| 19 | | | | | |

### Grading
| What | Marks |
|---|---|
| Each correctly found **and** correctly fixed problem, explained in the table | 4 × 19 = 76 |
| Screenshots S1 to S9, all showing a working live system | 24 |
| **Total** | **100** |

All 19 problems fixed and every screenshot showing a working system = **100%**. A problem listed without a correct fix, or a fix without an explanation, does not count.

---

## User guide (how the project works when it is fixed)

## Prerequisites
| Tool | Version | Check |
|---|---|---|
| Docker | running daemon | `docker ps` |
| Go | 1.26 | `go version` |
| Node.js | 24 | `node --version` |
| kubectl | any recent | `kubectl version --client` |
| make | any | `make --version` |
| jq | any (used by `make e2e`) | `jq --version` |
| kind | v0.33.0 | `kind version` |

If `kind` is missing, install it with Go:

```bash
make kind-install      # runs: go install sigs.k8s.io/kind@v0.33.0
```

Make sure `$(go env GOPATH)/bin` is in your `PATH`.

## Quick start
```bash
make up                # kind cluster + all images + dashboard (first run: a few minutes)
make open              # prints http://localhost:30080 (and tries to open a browser)
make rolling-start     # deploy v1 x6 with a rolling-update Deployment
make upgrade TO=v2     # roll out v2 and watch the boxes change
```

Open http://localhost:30080 before you run the last two commands. When everything works you will see six royalblue boxes turn into six mediumseagreen boxes, one by one, with no errors.

## The four images
All four images are built from one Dockerfile with different build arguments.

| Image | Color | Behaviour | Lesson |
|---|---|---|---|
| `color-backend:v1` | royalblue | healthy | baseline |
| `color-backend:v2` | mediumseagreen | healthy | normal upgrade |
| `color-backend:v3` | darkorange | 30% HTTP 500, but passes readiness | readiness is not correctness; a bad canary |
| `color-backend:v4` | mediumpurple | never ready | stuck rollout; `maxUnavailable: 0` protects users |

## Command cheat-sheet
Run `make help` to list every target. In the tables, `$KUBECTL` means:

```bash
export KUBECTL="kubectl --context kind-deploy-demo -n color-demo"
```

### Cluster, images and dashboard
| make target | What it does | Raw command |
|---|---|---|
| `make up` | cluster + images + dashboard | `make cluster-up load dashboard` |
| `make cluster-up` | create the kind cluster (skipped if it exists) | `kind create cluster --config kind/cluster.yaml` |
| `make cluster-down` | delete the cluster | `kind delete cluster --name deploy-demo` |
| `make images` | build all images | `docker build -t color-backend:v1 ...` (see `make image-backend`, `make image-dashboard`) |
| `make load` | copy images into the kind nodes | `kind load docker-image --name deploy-demo color-backend:v1 color-backend:v2 color-backend:v3 color-backend:v4 color-dashboard:dev` |
| `make dashboard` | deploy or redeploy the dashboard | `$KUBECTL apply -f k8s/base/`<br>`$KUBECTL rollout restart deploy/color-dashboard`<br>`$KUBECTL rollout status deploy/color-dashboard --timeout=120s` |
| `make status` | show deployments, replicasets, pods, services | `$KUBECTL get deploy,rs,pods,svc -o wide` |
| `make reset` | remove the demo app, keep the dashboard | `$KUBECTL delete deploy,svc -l app=color-backend --ignore-not-found` |

### Recreate
| make target | Raw command |
|---|---|
| `make recreate-start` | `make reset`, then `$KUBECTL apply -f k8s/strategies/recreate/` and `$KUBECTL rollout status deploy/color-backend --timeout=180s` |
| `make upgrade TO=v2` | `$KUBECTL set image deploy/color-backend app=color-backend:v2`<br>`$KUBECTL annotate deploy/color-backend kubernetes.io/change-cause="upgrade to v2" --overwrite`<br>`$KUBECTL rollout status deploy/color-backend --timeout=180s` |
| `make history` | `$KUBECTL rollout history deploy/color-backend` |
| `make undo` | `$KUBECTL rollout undo deploy/color-backend`<br>`$KUBECTL rollout status deploy/color-backend --timeout=180s` |

### Rolling Update
`upgrade`, `history` and `undo` are the same targets as for Recreate.

| make target | Raw command |
|---|---|
| `make rolling-start` | `make reset`, then `$KUBECTL apply -f k8s/strategies/rolling/` and `$KUBECTL rollout status deploy/color-backend --timeout=180s` |
| `make upgrade TO=v2` (or `v3`, `v4`) | `$KUBECTL set image deploy/color-backend app=color-backend:v2` + `annotate` + `rollout status` (see above) |
| `make history` | `$KUBECTL rollout history deploy/color-backend` |
| `make undo` | `$KUBECTL rollout undo deploy/color-backend` + `rollout status` |

### Blue/Green
| make target | Raw command |
|---|---|
| `make bg-start` | `make reset`, then `$KUBECTL apply -f k8s/strategies/blue-green/deployment-blue.yaml -f k8s/strategies/blue-green/service.yaml` and `$KUBECTL rollout status deploy/color-backend-blue --timeout=180s` |
| `make bg-deploy-green` | `$KUBECTL apply -f k8s/strategies/blue-green/deployment-green.yaml -f k8s/strategies/blue-green/service-preview.yaml` and `$KUBECTL rollout status deploy/color-backend-green --timeout=180s` |
| `make bg-switch` | `$KUBECTL patch service color-backend -p '{"spec":{"selector":{"app":"color-backend","slot":"green"}}}'` |
| `make bg-rollback` | `$KUBECTL patch service color-backend -p '{"spec":{"selector":{"app":"color-backend","slot":"blue"}}}'` |
| `make bg-retire-blue` | `$KUBECTL scale deploy/color-backend-blue --replicas=0` |

### Canary
| make target | Raw command |
|---|---|
| `make canary-start` | `make reset`, then `$KUBECTL apply -f k8s/strategies/canary/deployment-stable.yaml -f k8s/strategies/canary/service.yaml` and `$KUBECTL rollout status deploy/color-backend-stable --timeout=180s` |
| `make canary-deploy TO=v2` (or `TO=v3`) | `$KUBECTL apply -f k8s/strategies/canary/deployment-canary.yaml`<br>`$KUBECTL set image deploy/color-backend-canary app=color-backend:v2`<br>`$KUBECTL scale deploy/color-backend-stable --replicas=9`<br>`$KUBECTL scale deploy/color-backend-canary --replicas=1`<br>`$KUBECTL rollout status deploy/color-backend-canary --timeout=180s` |
| `make canary-30` | `$KUBECTL scale deploy/color-backend-canary --replicas=3`<br>`$KUBECTL rollout status deploy/color-backend-canary --timeout=180s`<br>`$KUBECTL scale deploy/color-backend-stable --replicas=7` |
| `make canary-50` | `$KUBECTL scale deploy/color-backend-canary --replicas=5`<br>`$KUBECTL rollout status deploy/color-backend-canary --timeout=180s`<br>`$KUBECTL scale deploy/color-backend-stable --replicas=5` |
| `make canary-promote TO=v2` | `$KUBECTL set image deploy/color-backend-stable app=color-backend:v2`<br>`$KUBECTL scale deploy/color-backend-stable --replicas=9`<br>`$KUBECTL rollout status deploy/color-backend-stable --timeout=300s`<br>`$KUBECTL scale deploy/color-backend-canary --replicas=0` |
| `make canary-abort` | `$KUBECTL scale deploy/color-backend-stable --replicas=9`<br>`$KUBECTL rollout status deploy/color-backend-stable --timeout=180s`<br>`$KUBECTL scale deploy/color-backend-canary --replicas=0` |

Abort order matters: restore stable capacity **first**, then remove the canary.

## Reading the dashboard
**Pod boxes.** Each box is one backend pod. The color is the version.

| What you see | Meaning |
|---|---|
| Dashed outline | **Pending**: the pod exists but is not running yet |
| Animated stripes | **Starting**: running but not ready (receives no traffic) |
| Solid color | **Ready** and serving traffic |
| Dimmed, with a "no traffic" badge | Ready, but receives no traffic (for example the idle green slot) |
| Faded and a bit smaller | **Terminating** |
| Red ring | The pod is returning errors (HTTP 500) |

**Panel header.** `v2 · 3/4 ready · 40% of traffic` means 3 of 4 pods of version v2 are Ready, and v2 answered 40% of recent requests.

**Traffic bar.** It shows who answered the **last 100 requests**. The dashboard sends 20 requests per second through the Service named `color-backend`, so the bar covers about 5 seconds and always lags a little. A segment called **unreachable** means no pod answered.

**Event log.** A list of changes, built in the browser by comparing snapshots: `+ pod created`, `Starting → Ready`, `- pod removed`, `traffic: v2 now serves 60%`.

Details: [docs/architecture.md](docs/architecture.md).

## Project layout
```
.
├── README.md
├── Makefile                           # every command used in this assignment
├── kind/cluster.yaml                  # kind cluster: 1 control plane + 2 workers
├── backend/                           # color API (Go, standard library only)
│   ├── config.go  app.go  main.go
│   └── Dockerfile
├── dashboard/                         # in-cluster watcher + WebSocket server (Go)
│   ├── main.go  config.go
│   ├── internal/traffic/   window.go prober.go
│   ├── internal/pods/      status.go identity.go
│   ├── internal/state/     snapshot.go
│   ├── internal/hub/       hub.go
│   ├── internal/server/    server.go
│   └── Dockerfile                     # builds frontend + dashboard into one image
├── frontend/                          # Vite + TypeScript page
│   └── src/ types.ts format.ts group.ts events.ts render.ts socket.ts main.ts style.css
├── k8s/
│   ├── base/ 00-namespace.yaml 10-dashboard-rbac.yaml 20-dashboard.yaml
│   └── strategies/
│       ├── recreate/   deployment.yaml service.yaml
│       ├── rolling/    deployment.yaml service.yaml
│       ├── blue-green/ deployment-blue.yaml deployment-green.yaml service.yaml service-preview.yaml
│       └── canary/     deployment-stable.yaml deployment-canary.yaml service.yaml
├── scripts/e2e.sh                     # end-to-end test of every strategy
└── docs/architecture.md               # how the system is supposed to work
```

## End-to-end test
```bash
make e2e      # drives every strategy on the live cluster and checks /api/state
```

`make e2e` needs `make up` first, plus `curl` and `jq`. When everything is fixed it ends with `ALL STRATEGIES PASSED`.

## Clean up
```bash
make reset          # remove the demo app, keep the dashboard (between strategies)
make cluster-down   # delete the whole kind cluster
```

### Solution

| Problem # | File | Line(s) | What was wrong | How I fixed it | How I found it (command / symptom) |
|---|---|---|---|---|---|
| 1 | `frontend/package.json` | 8 | Build script used `--outDir build`, but `dashboard/Dockerfile` copies `/web/dist`. | Removed `--outDir build` so Vite outputs to `dist/`. | `make up` failed at `COPY --from=web /web/dist /static` with `not found`. |
| 2 | `Makefile` | 9 | `NS` was set to `color-demos` (plural) instead of `color-demo`. | Changed `NS ?= color-demos` to `NS ?= color-demo`. | `make up` failed on `rollout restart` with `deployments.apps "color-dashboard" not found` in `color-demos`. |
| 3 | `k8s/base/20-dashboard.yaml` | 29 | `containerPort` was `8080`, but the dashboard server listens on `:8081`. | Changed `containerPort` to `8081`. | `kubectl describe pod -l app=color-dashboard -n color-demo` showed readiness probe `connection refused` on port 8080. |
| 4 | `kind/cluster.yaml` | 12 | `extraPortMappings` mapped `hostPort: 30080` to `containerPort: 30008` instead of `30080`. | Changed `containerPort` to `30080` and recreated the cluster. | `curl http://localhost:30080` returned connection reset/refused while dashboard pod was Ready. |
| 5 | `dashboard/Dockerfile` | 27 | `STATIC_DIR` was set to `/web`, but frontend files are copied to `/static`. | Changed `STATIC_DIR=/web` to `STATIC_DIR=/static`. | `curl -i http://localhost:30080` returned `404 page not found`. |
| 6 | `frontend/src/socket.ts` | 4–5 | `wsUrl` used `loc.hostname` instead of `loc.host`, dropping port `:30080`. | Changed `hostname` to `host` on lines 4 and 5. | Dashboard badge stayed `reconnecting…`; DevTools showed failed connection to `ws://localhost/ws`. |
| 7 | `k8s/base/10-dashboard-rbac.yaml` | 33 | `RoleBinding` referenced `pods-reader` (plural), but the `Role` is named `pod-reader`. | Changed `roleRef.name` to `pod-reader`. | `kubectl auth can-i list pods --as=system:serviceaccount:color-demo:color-dashboard -n color-demo` returned `no`. |
| 8 | `k8s/base/10-dashboard-rbac.yaml` | 19 | `pod-reader` Role only had `get` and `list`, missing `watch` needed by the informer. | Added `"watch"` to `verbs`. | `kubectl auth can-i watch pods` returned `no`. |
| 9 | `backend/Dockerfile` | 15 | `COPY --from=build` copied the binary to the wrong path, so `ENTRYPOINT ["/color-backend"]` could not find it. | Updated to `COPY --from=build /out/color-backend /color-backend`. | `color-backend` pods failed to start with `exec /color-backend: no such file or directory`. |
| 10 | `backend/config.go` | 24 | Default `PORT` was `"8000"`, while manifests and probes expect `8080`. | Changed fallback port to `"8080"`. | `kubectl logs` showed `listening on :8000` while probes failed on `:8080`. |
| 11 | `dashboard/main.go` | 52–54 | `Pods().Lister()` was called after `factory.Start()`, so the lazy pod informer never started. | Moved `podLister := factory.Core().V1().Pods().Lister()` above `factory.Start(ctx.Done())`. | `/api/state` returned `"pods": []` even though 6 backend pods were Running. |
| 12 | `frontend/src/group.ts` | 17, 21 | `groupByVersion` keyed the map by `p.name` instead of `p.version`. | Replaced `p.name` with `p.version` in `groups.get` and `groups.set`. | Dashboard rendered 6 separate `v1` panels (1 pod each) instead of 1 combined panel. |
| 13 | `k8s/base/20-dashboard.yaml` | 38 | `TARGET_URL` pointed to port `8080`, but Service `color-backend` listens on port `80`. | Changed `TARGET_URL` to `http://color-backend/api/color`. | Traffic bar stayed 100% `unreachable` while backend pods were Ready. |
| 14 | `backend/app.go` | 49 | Error condition was `a.random() > a.cfg.ErrorRate`, causing healthy pods (`0`) to return 500s. | Changed `>` to `<`. | Healthy `v1` pods showed red error rings and 100% HTTP 500 in the traffic bar. |
| 15 | `backend/Dockerfile` | 23 | Env var was misspelled `COLOUR=${COLOR}`, so `backend/config.go` fell back to `royalblue`. | Changed `COLOUR=${COLOR}` to `COLOR=${COLOR}`. | After `make upgrade TO=v2`, `v2` pods rendered `royalblue` instead of `mediumseagreen`. |
| 16 | `k8s/strategies/rolling/deployment.yaml` | 46 | `readinessProbe` path was `/ready` instead of `/readyz`. | Changed `path: /ready` to `path: /readyz`. | `make rolling-start` timed out; `kubectl describe pod` showed HTTP 404 on `/ready`. |
| 17 | `k8s/strategies/blue-green/service.yaml` | 18 | Live Service selector started with `slot: green` instead of `slot: blue`. | Changed `slot: green` to `slot: blue`. | After `make bg-start`, `kubectl get endpoints color-backend -n color-demo` was empty and traffic was `unreachable`. |
| 18 | `k8s/strategies/canary/deployment-canary.yaml` | 28 | Container was named `canary`, breaking `kubectl set image ... app=...`. | Renamed container from `canary` to `app`. | `make canary-deploy TO=v2` failed with `unable to find container named "app"`. |
| 19 | `k8s/strategies/canary/service.yaml` | 16 | Service selector included `track: stable`, excluding `track: canary` pods from endpoints. | Removed `track: stable` from `spec.selector`. | After `make canary-deploy TO=v2`, canary pod showed `no traffic` and was missing from `kubectl get endpoints`. |

### Screenshots
#### S1-make-up
![S1](screenshots/S1-make-up.png)
#### S2-pods-svc
![S2](screenshots/S2-pods-svc.png)
#### S3a-dashboard-recreate
![S3a](screenshots/S3a-dashboard-recreate.png)
#### S3b-dashboard-recreate
![S3b](screenshots/S3b-dashboard-recreate.png)
#### S4-dashboard-rolling-update
![S4](screenshots/S4-dashboard-rolling-update.png)
#### S5-dashboard-rolling-update-v4
![S5](screenshots/S5-dashboard-rolling-update-v4.png)
#### S6a-bg-idle
![S6a](screenshots/S6a-bg-idle.png)
#### S6b-bg-switch
![S6b](screenshots/S6b-bg-switch.png)
#### S7a-canary-10
![S7a](screenshots/S7a-canary-10.png)
#### S7b-canary-10
![S7b](screenshots/S7b-canary-10.png)
#### S8-bad-canary
![S8](screenshots/S8-bad-canary.png)
#### S9-e2e
![S9](screenshots/S9-e2e.png)
