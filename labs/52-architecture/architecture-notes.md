# Lab 52 — Architecture notes

## Current architecture

Legend:
- **Boxes inside boxes** = "runs inside" boundaries (hardware → hypervisor → VM → k3s → Pods → containers).
- **Solid arrows** = traffic path used from my laptop.
- **Dashed arrows** = in-cluster traffic paths.

```mermaid
flowchart TB
  subgraph HW["Host hardware — my laptop (Windows)"]
    browser["Browser / PowerShell<br/>(Windows host OS)"]

    subgraph HV["Hypervisor — VirtualBox (NAT, port 2222 → 22)"]
      subgraph VM["Ubuntu 26.04 VM <code>devops-vm</code> — guest kernel 7.0 — single k3s node"]
        pf["kubectl port-forward<br/>127.0.0.1:8080 (VM loopback, temporary)"]

        subgraph K3S["k3s / containerd — namespace quote-lab"]
          svcApp["Service quote-app<br/>ClusterIP :80 → 3000"]
          svcDb["Service quote-db<br/>ClusterIP :5432"]

          subgraph DEPAPP["Deployment quote-app → ReplicaSet (3 replicas)"]
            p1["Pod quote-app-…<br/>container quote-app (Node.js :3000)"]
            p2["Pod quote-app-…<br/>container quote-app"]
            p3["Pod quote-app-…<br/>container quote-app"]
          end

          subgraph DEPDB["Deployment quote-db (1 replica, Recreate)"]
            db["Pod quote-db-…<br/>container postgres:18 :5432"]
          end

          pvc[("PVC quote-db-data 1Gi<br/>StorageClass local-path<br/>= a directory on the VM disk")]
          check["Pod service-check<br/>(busybox test client)"]
          secret["Secret quote-db-secret<br/>ConfigMap quote-db-init"]
        end
      end
    end
  end

  browser -- "SSH tunnel / VS Code Ports<br/>localhost:8080 → VM 127.0.0.1:8080" --> pf
  pf -- "port-forward to the Service<br/>selects ONE Pod (no load balancing)" --> p1
  check -. "wget http://quote-app/health<br/>(cluster DNS + Service)" .-> svcApp
  svcApp -.-> p1 & p2 & p3
  p1 & p2 & p3 -. "DATABASE_URL<br/>quote-db:5432" .-> svcDb
  svcDb -.-> db
  db --- pvc
  secret -. "env / init.sql" .-> db
```

> PostgreSQL status: **deployed** (manifests applied on 2026-10-19). Persistence check: **verified** on 2026-11-26 (quote retrieved after database Pod replacement, same PVC).

## Evidence

- Lab 42 results (health requests, 3 replicas, Pod replacement, readiness failure/recovery): [../42-kubernetes/verification.md](../42-kubernetes/verification.md)

**PVC and database Pod**

```
$ kubectl get pvc quote-db-data
NAME            STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
quote-db-data   Bound    pvc-77af6d5e-cd8c-4a9e-ade4-8d6c69fcd625   1Gi        RWO            local-path     37d

$ kubectl get pods -l app=quote-db
NAME                        READY   STATUS    RESTARTS       AGE
quote-db-5b8cdcd9b5-c7bck   1/1     Running   1 (8m9s ago)   37d
```

**Quote inserted through the app** (port-forward `svc/quote-app 8080:80`)

```
$ quote_marker="res509-$(date +%s)"; echo "$quote_marker"
res509-1795677414
$ curl --fail --data-urlencode "author=RES509" --data-urlencode "text=$quote_marker" http://127.0.0.1:8080/quotes
$ curl --fail http://127.0.0.1:8080/ -o /tmp/res509-quotes.html && grep -F "$quote_marker" /tmp/res509-quotes.html
    <div>res509-1795677414</div>
```

**After database Pod replacement (same PVC)**

```
$ kubectl rollout restart deployment/quote-db && kubectl rollout status deployment/quote-db --timeout=180s
$ kubectl get pods -l app=quote-db
NAME                        READY   STATUS    RESTARTS   AGE
quote-db-5555dcb588-xnl46   1/1     Running   0          8s
$ curl --fail http://127.0.0.1:8080/ -o /tmp/res509-quotes-after.html && grep -F "$quote_marker" /tmp/res509-quotes-after.html
    <div>res509-1795677414</div>
```

Result: old Pod `quote-db-5b8cdcd9b5-c7bck` → new Pod `quote-db-5555dcb588-xnl46`; the marker `res509-1795677414` is found before **and** after → the data lives in the PVC, not in the container.

Observation: the first read right after the replacement failed (`curl: (52) Empty reply from server`), then the port-forward stopped (`Failed to connect`). The app kept connections to the old database Pod and had to recover; after restarting the port-forward, the page answered again. The data survived, but the app is not resilient to a database restart.

## Boundaries

**Shared kernel.** All containers on this node (app and PostgreSQL) are Linux processes isolated by namespaces and cgroups, but they share the Ubuntu VM's guest kernel; the hypervisor (VirtualBox) provides the stronger VM boundary, and Kubernetes only manages workloads inside that VM.

**Persistence and failure boundary.** App Pods are stateless, so the ReplicaSet can replace one with a new name without losing anything; the quote survives a database Pod replacement because the data lives in the PVC, not in the container, and the new Pod mounts the same volume. However, the three replicas and the `local-path` volume all live on one VM and one disk: losing the VM or its disk loses every replica and the data, so recovery from that would need backups and a multi-node / replicated storage design, which this teaching cluster does not provide (future work).

## Next action / main limitation

- **Main limitation:** the whole system runs on one VM with `local-path` storage, so the node and its disk are single points of failure: three app replicas protect against a Pod crash, not against losing the VM.
- **Observed limitation:** replacing the database Pod briefly broke the app (empty reply, then the port-forward had to be restarted): the app does not reconnect cleanly to PostgreSQL, and its `/health` readiness probe does not check the database.
- **Next action:** add database backups (e.g. a scheduled `pg_dump` stored outside the VM) before considering a multi-node cluster with replicated storage (Lab 62).