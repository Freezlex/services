```
Internet
  └── Traefik (proxy ns)
        ├── matrix.polarys.im  ─── /_matrix/client/v3/login|logout|refresh ──► MAS
        │                    └── everything else ──────────────────────────► Synapse
        ├── auth.polarys.im    ──────────────────────────────────────────────► MAS
        ├── polarys.im/.well-known/ ────────────────────────────────────────► nginx (wk ns)
        ├── dashboard.polarys.im ──────────────────────────────────────────► Traefik dashboard
        └── k8s.polarys.im ────────────────────────────────────────────────► Headlamp (headlamp ns)
```

Redeploy all app namespaces at once (never touches kube-system, and ignores
StatefulSets/CronJobs — restart those explicitly):

```bash
for ns in matrix git proxy wk games headlamp backups; do
  kubectl rollout restart deployment -n "$ns"
done
```

## Router port-forwards (82.64.100.148)

- 80/tcp, 443/tcp, 22/tcp → 192.168.1.200 (Traefik)
- **7881/tcp, 7882/udp → 192.168.1.201 (lk-media, LiveKit WebRTC)** — NOT .200:
  LiveKit media bypasses Traefik and has had its own MetalLB IP since
  2026-11-25. Missing forwards = ICE fails (signal/WebSocket still works,
  so calls look like they "can't reach" the SFU).

## Backups

- Local: nightly `pg_dumpall` per Postgres into `/data/k8s/backups/...` (14d retention).
- Offsite: `global/offsite-backup/` backs up `/data/k8s` + `/etc/rancher/k3s` + all
  Secrets to pCloud as encrypted, versioned restic snapshots. Setup: `global/offsite-backup/README.md`.

## Config changes

ConfigMaps/Secrets mounted with `subPath` do NOT hot-reload. Pods that render
config carry a `checksum/config` annotation — after editing a ConfigMap,
regenerate it and roll:

```bash
sha256sum git/forgejo/01-config.yaml | cut -d' ' -f1   # paste into the annotation
kubectl rollout restart deployment -n <ns> <name>
```
