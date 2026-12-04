# Kubernetes Assignment: Fix the Broken Deployment Strategies

**Name:** Md. Rubaiyat Rahim<br/>
**Batch:** DevOps Batch 14<br/>
**Assignment Title:** Kubernetes Assignment<br/>


## Solution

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

## Screenshots
### S1-make-up
![S1](screenshots/S1-make-up.png)
### S2-pods-svc
![S2](screenshots/S2-pods-svc.png)
### S3a-dashboard-recreate
![S3a](screenshots/S3a-dashboard-recreate.png)
### S3b-dashboard-recreate
![S3b](screenshots/S3b-dashboard-recreate.png)
### S4-dashboard-rolling-update
![S4](screenshots/S4-dashboard-rolling-update.png)
### S5-dashboard-rolling-update-v4
![S5](screenshots/S5-dashboard-rolling-update-v4.png)
### S6a-bg-idle
![S6a](screenshots/S6a-bg-idle.png)
### S6b-bg-switch
![S6b](screenshots/S6b-bg-switch.png)
### S7a-canary-10
![S7a](screenshots/S7a-canary-10.png)
### S7b-canary-10
![S7b](screenshots/S7b-canary-10.png)
### S8-bad-canary
![S8](screenshots/S8-bad-canary.png)
### S9-e2e
![S9](screenshots/S9-e2e.png)
