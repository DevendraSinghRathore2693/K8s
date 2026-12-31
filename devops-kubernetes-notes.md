# DevOps Mentorship: Kubernetes Notes (Part 1)

Revision notes from hands-on labs on a local **kind** cluster (`devops-lab`), Ubuntu laptop.
Each topic: **concept, key commands, what I saw in the lab, interview Q&A.**

**Covered so far:** 1. Architecture, 2. Pods / ReplicaSets / Deployments (including rolling updates & rollback), 3. Services (concept introduced, lab pending)

**Still to come:** ConfigMaps & Secrets, Storage (PV/PVC), Ingress, Scheduling & probes, HPA, RBAC & NetworkPolicy, Helm, Troubleshooting.

> Related: `devops-phase1-linux-notes.md` (Linux fundamentals). Pending Linux topic: pipes, redirection & text processing.

---

## 0. Lab setup: kind (Kubernetes in Docker)

- `kind` is a CLI. `kind create cluster` starts **one Docker container that acts as a whole Kubernetes node**. Pods run *inside* that node container (under its own containerd), so they do **not** appear in the host's `docker ps`.
- Needs Docker, `kubectl` and `kind` installed. The user must be in the `docker` group (root-equivalent, see Phase 1 notes).

```bash
kind create cluster --name devops-lab
kubectl get nodes
docker ps                                          # one container: devops-lab-control-plane
docker exec devops-lab-control-plane crictl ps     # containers INSIDE the node
kind delete cluster --name devops-lab              # tear down
```

---

## 1. Architecture

**Why K8s:** Docker runs containers on one machine. Kubernetes runs them across many and keeps them in the **desired state** you declare. Dead container? Replaced. Dead node? Workloads rescheduled.

### Control plane (the brain)
| Component | Job |
|---|---|
| **kube-apiserver** | The front door. Every `kubectl` call and every internal component goes through it. **The only component that talks to etcd.** |
| **etcd** | Key-value database holding all cluster state. Back it up. |
| **kube-scheduler** | Chooses which node a new Pod runs on. |
| **controller-manager** | Runs the reconcile loops (compare desired vs actual state, fix the difference). |

### Worker node (the muscle)
| Component | Job |
|---|---|
| **kubelet** | Agent that makes sure the Pods assigned to its node are running. Runs as a **systemd service**, not a Pod. |
| **container runtime** (containerd) | Actually runs the containers. Also a plain process. |
| **kube-proxy** | Programs the networking rules (iptables/IPVS) that make Services work. Runs as a DaemonSet. |

### Flow of `kubectl apply -f deploy.yaml`
1. kubectl sends it to the API server, which stores it in etcd.
2. The Deployment/ReplicaSet controller sees "3 wanted, 0 exist" and creates Pod objects (state: `Pending`, no node yet).
3. The scheduler assigns each Pod to a node.
4. The kubelet on that node tells containerd to start the containers.

> **Key idea:** Kubernetes is a set of **control loops** reconciling desired state (in etcd) with actual state. Controllers *watch* the API server (they don't read etcd directly).

### What `crictl ps` showed inside the kind node
| Seen | What it is |
|---|---|
| `etcd-…`, `kube-apiserver-…`, `kube-scheduler-…`, `kube-controller-manager-…` | **Static Pods**: the kubelet starts them from YAML in `/etc/kubernetes/manifests/` (no API server needed, so the control plane can bootstrap itself). Node name is appended to the Pod name. |
| `kube-proxy-xxxxx`, `kindnet-xxxxx` | **DaemonSets** (one Pod per node). One random suffix, no hash. |
| `coredns-<hash>-<rand>` x2 | A **Deployment** with 2 replicas (cluster DNS). |
| `local-path-provisioner-…` | kind's default storage provisioner. |
| `ATTEMPT` column | Restart count. A rising number = crash loop. |

**Not listed:** kubelet and containerd (they aren't Pods).

In kind one node does both control-plane and worker roles. In production they're separate (or managed for you, e.g. EKS).

**Interview Q&A**
- *What happens when you delete a Pod managed by a Deployment?* The ReplicaSet controller notices fewer Pods than desired and creates a **new** Pod (new name, new IP) via the API server. The scheduler places it and the kubelet starts it.
- *Which component writes to etcd?* Only the API server.

---

## 2. Pods, ReplicaSets & Deployments

| Object | Role |
|---|---|
| **Pod** | Smallest deployable unit: 1+ containers sharing **one IP/network namespace** (they reach each other on `localhost`) and optional volumes. Extra containers = **sidecars** (log shipper, mesh proxy). Pods are **ephemeral**, replaced never revived. |
| **ReplicaSet** | Keeps N identical Pods running, matching a label selector. |
| **Deployment** | Manages ReplicaSets and adds **rolling updates and rollback**. Each template change creates a new ReplicaSet. |

**Naming:** `nginx-app-648d799fbb-bfhsg` = `<deployment>-<ReplicaSet template hash>-<random Pod suffix>`. Any change under `spec.template` (image, env, ports, even the container name) changes the hash, so it creates a **new ReplicaSet**. K8s also adds a `pod-template-hash` label so ReplicaSets of the same Deployment don't claim each other's Pods.

### Deployment YAML (working version)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-app          # REQUIRED on the Deployment object
  labels:
    app: nginx-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-app       # which Pods this Deployment owns
  template:                # the Pod blueprint
    metadata:
      labels:
        app: nginx-app     # MUST match the selector above
    spec:
      containers:
        - name: nginx-app
          image: nginx:1.28
          ports:
            - containerPort: 80
```

### Why top-level `metadata` needs `name` but `template.metadata` doesn't
- Top-level `metadata` describes the **Deployment object**, which is stored in etcd and addressed by kind + namespace + **name**. No name = error `resource name may not be empty`.
- `template.metadata` describes the **Pods created later**. One template makes many Pods, and names must be unique, so the controller **generates** them (prefix + random suffix). The template only really needs `labels` (to match the selector) and optionally `annotations`.

### YAML mistakes I made and fixed (checklist)
| Mistake | Fix |
|---|---|
| `label:` | `labels:` |
| `selector`/`template` at column 0 | Indent as children of `spec` |
| `spec:` of the Pod at the wrong indent | Must be a child of `template`, **same level as its `metadata`** |
| `containerPort:80` | Space needed after the colon |
| `ports:` with a bare key | `ports` is a **list**, each item starts with `-` |
| `containerPorts` | Field is singular: `containerPort` |
| Missing `metadata.name` | Every object needs a name |
| Tabs | YAML allows **spaces only**. In vim: `:set expandtab shiftwidth=2` |

Pasting into vim staircases the indentation: use `:set paste` first, or generate the file:
```bash
kubectl create deployment web --image=nginx:1.28 --replicas=3 --dry-run=client -o yaml > web.yaml
```

Avoid `image: nginx:latest` in real deployments (not reproducible, rollbacks can't tell versions apart). Pin a tag.

### Validate before applying
```bash
kubectl apply -f web.yaml --dry-run=client    # local syntax check
kubectl apply -f web.yaml --dry-run=server    # API server validates (catches unknown fields)
kubectl explain deployment.spec.template.spec.containers.ports   # look up any field
```

### Everyday commands
```bash
kubectl apply -f web.yaml
kubectl get deploy,rs,pods -o wide
kubectl get pods -l app=nginx-app            # filter by label
kubectl describe pod <name>                  # Events section = first place to look
kubectl logs <pod> [-f] [--previous]
kubectl delete pod <name>
kubectl rollout status deployment/nginx-app
```

### Self-healing lab
Deleted one of 3 Pods: the ReplicaSet created a replacement **immediately** (3 Pods again, new one was 3s old). It had a **new name and new IP**, so never depend on a Pod's name or IP (that's what Services are for).

### Rolling updates & rollback

```bash
kubectl set image deployment/nginx-app nginx-app=nginx:1.28   # container-name=image
kubectl rollout status  deployment/nginx-app
kubectl rollout history deployment/nginx-app
kubectl rollout undo    deployment/nginx-app                  # back one revision
kubectl rollout undo    deployment/nginx-app --to-revision=N
kubectl rollout restart deployment/nginx-app                  # rolling restart, no spec change
kubectl annotate deployment/nginx-app kubernetes.io/change-cause="why"   # fill CHANGE-CAUSE
```

**What I observed**
- Good update: a **new ReplicaSet** scaled up while the old one scaled to **0 but was kept** (that's what makes rollback instant). One revision per ReplicaSet.
- Bad update (`nginx:does-not-exist`): the new Pod went to `ImagePullBackOff`, but **all 3 old Pods kept running**. Default strategy `maxSurge: 25%` / `maxUnavailable: 25%` with 3 replicas = surge rounds **up** to 1 extra Pod, unavailable rounds **down** to 0. No old Pod is removed until a new one is **Ready**. A bad deploy gives a **stuck rollout, not an outage**. `kubectl rollout status` timing out = CI/CD failure signal, roll back.
- `rollout undo` **reused** the existing ReplicaSet (no new one). **Revision numbers never go backwards**: history went `1, 2, 3` then after undo `1, 3, 4` (reused RS got a new number). The 3 healthy Pods were never restarted.

### `ImagePullBackOff` triage
`kubectl describe pod <name>` then read **Events**.
| Message contains | Likely cause |
|---|---|
| `manifest unknown` / `not found` | Tag or image name doesn't exist (typo) |
| `unauthorized` / `pull access denied` | Private registry, credentials missing (`imagePullSecrets`) |
| `no such host` / `i/o timeout` | Node can't reach the registry (DNS/network) |

(`ErrImagePull` = the failed pull, `ImagePullBackOff` = kubelet waiting with growing delays between retries.)

### Declarative vs imperative: drift warning
`kubectl apply` stores the applied file in the annotation `kubectl.kubernetes.io/last-applied-configuration`. `set image` and `rollout undo` change the live object **without** updating that annotation or your file, so file, annotation and cluster can diverge. Here: file said 1.27, cluster ran 1.28 after the undo. A later `apply` of the old file would silently downgrade.
**Rule:** the file in **Git is the source of truth**. Imperative commands are for labs and emergencies. Afterwards update the file to match and `apply` it (expect `unchanged`).

**Interview Q&A**
- *Pod vs Deployment?* A bare Pod is not replaced if it dies or its node fails. A Deployment keeps N replicas and gives rolling updates and rollback.
- *A rollout is stuck, are users down?* Not by default: old Pods stay until new ones are Ready. Check `describe pod`, then `rollout undo`.
- *Why is the old ReplicaSet kept at 0?* It's the rollback target (`revisionHistoryLimit`, default 10).

---

## 3. Services (concept introduced, lab pending)

**Problem:** Pods are ephemeral and their IPs change. **Service** = stable virtual IP + DNS name in front of a changing set of Pods, chosen by **label selector**. The list of backends (**endpoints**) updates automatically as Pods come and go.

| Type | Reachable from | Use |
|---|---|---|
| **ClusterIP** (default) | Inside the cluster | Service-to-service traffic |
| **NodePort** | Any node IP on 30000-32767 | Quick external access, demos |
| **LoadBalancer** | Cloud load balancer in front | Production exposure on AWS/GCP/Azure |
| **ExternalName** | Maps to an external DNS name | Pointing at outside services |

- **DNS (CoreDNS):** `web-svc` in the same namespace, `web-svc.default.svc.cluster.local` from anywhere.
- **kube-proxy** turns the Service's virtual IP into a real Pod IP using iptables/IPVS rules. The Service IP isn't a process, it's just rules.

```bash
kubectl expose deployment nginx-app --port=80 --name=web-svc
kubectl get svc web-svc
kubectl get endpoints web-svc
kubectl run tmp --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://web-svc
```

**To verify in the lab:** endpoint IPs should equal the Pod IPs and change when Pods are replaced, while the Service's CLUSTER-IP stays constant.

---

## Cheat-sheet: Pod/Deployment problems

| Symptom | First command | Usual causes |
|---|---|---|
| `ImagePullBackOff` / `ErrImagePull` | `kubectl describe pod` | Bad tag, private registry creds, network |
| `Pending` | `kubectl describe pod` (Events) | No node with enough CPU/memory, unbound PVC, taints |
| `CrashLoopBackOff` | `kubectl logs <pod> --previous` | App crashes at start, bad config/env |
| Rollout stuck | `kubectl rollout status`, `describe pod` | New Pods never Ready |
| `error: resource name may not be empty` | check `metadata.name` | Missing name |
| `unknown field` | `apply --dry-run=server` | Typo in a field name |

## Interview one-liners
- Kubernetes = control loops reconciling desired state (etcd) with actual state; the API server is the only gateway.
- Only the API server talks to etcd. Controllers watch the API server.
- kubelet and containerd run as host processes, not Pods. Control-plane components are usually static Pods.
- A Pod is replaced, not restarted: new name, new IP.
- Template change = new ReplicaSet = rolling update. Old ReplicaSet kept at 0 for rollback.
- Rolling update never removes old Pods until new ones are Ready (maxUnavailable rounds down).
- `top-level metadata.name` names the object, `template.metadata` only needs labels.
- Git file = source of truth. `set image` / `rollout undo` cause drift.

## Next up
Finish **Services** lab, then **ConfigMaps & Secrets**, **Storage**, **Ingress**, **probes and resource limits**, **HPA**, **RBAC**, **Helm**.
