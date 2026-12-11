# Offsite backup (restic → pCloud)

Nightly, encrypted, versioned backup of everything needed to rebuild the node:

| Source | Contents |
|---|---|
| `/data/k8s` | Forgejo data, Synapse data + media, Traefik `acme.json`, Factorio saves, the local `pg_dumpall` dumps |
| `/etc/rancher/k3s` | k3s config (incl. the OIDC flags) and admin kubeconfig |
| `secrets.yaml` | export of every Kubernetes Secret, taken at backup time (held in memory only, never written to the node's disk) |

Excluded (see the `offsite-backup-excludes` ConfigMap): the live Postgres data
directories (inconsistent while Postgres runs — the dumps are the restore path)
and the runner's dind store / CI cache.

restic encrypts and deduplicates client-side; rclone is only the transport to
pCloud. Unlike a mirror (`rclone sync`), each run is a separate snapshot, so
a deletion or corruption on the node does not destroy the offsite history.

Transport: restic 0.20+ runs `rclone serve restic --stdio` (needs rclone
>= 1.62) instead of `rclone serve http`. The old HTTP hop had a client-side
timeout, which is what produced `Client.Timeout exceeded while awaiting
headers` fatals on slow pCloud reads; over stdio there is no such timeout.
If pCloud still throttles, lower `transfers`/`tpslimit` on the `pcloud`
remote in `rclone.conf` (see `global/03-secrets.template.yaml`).

Retention: 7 daily, 4 weekly, 6 monthly snapshots.

Alerting: if `HEALTHCHECK_URL` is set in the `offsite-backup-creds` Secret
(e.g. a https://healthchecks.io check URL), the job pings `/start`, the base
URL on success and `/fail` on error. Create the check with a ~26h period and
"grace period" of a few hours, since the first run can take much longer.

## Setup

1. Get a pCloud token and paste it into the `rclone.conf` block:

   ```bash
   docker run --rm -it rclone/rclone authorize "pcloud"
   ```

2. Generate the repository password:

   ```bash
   openssl rand -base64 32
   ```

   **Store a copy outside the cluster** (password manager). The Secret is part
   of the backup it encrypts — if the node dies and that was the only copy, the
   backup is unrecoverable.

3. Apply (the template is skipped on purpose):

   ```bash
   cp global/offsite-backup/01-secrets.template.yaml global/offsite-backup/01-secrets.yaml
   # edit 01-secrets.yaml, then:
   kubectl apply -f global/offsite-backup/00-namespace.yaml
   kubectl apply -f global/offsite-backup/01-secrets.yaml
   kubectl apply -f global/offsite-backup/02-rbac.yaml \
                 -f global/offsite-backup/03-storage.yaml \
                 -f global/offsite-backup/04-cronjob.yaml \
                 -f global/offsite-backup/05-networkpolicy.yaml
   ```

4. Run it once by hand and read the log. The first run uploads everything and
   can take hours; later runs only send changes.

   ```bash
   kubectl create job -n backups --from=cronjob/offsite-backup first-run
   kubectl logs -n backups -f job/first-run -c restic
   ```

   Check that the image tags in `04-cronjob.yaml` are pullable from your node
   and that `alpine/k8s` is within one minor version of your k3s.

If you already applied the previous rclone-sync version, remove it:

```bash
kubectl delete cronjob -n backups secrets-export offsite-sync
kubectl delete networkpolicy -n backups deny-all-ingress
kubectl delete secret -n backups pcloud-rclone-config
rm -rf /data/k8s/backups/k8s        # on the node: old plaintext secret exports
```

## Schedule (UTC unless the cluster sets a CronJob time zone)

| Time | Job | What |
|---|---|---|
| 03:15 | `matrix/pg-backup` | local `pg_dumpall` → `/data/k8s/backups/matrix/postgresql` |
| 03:45 | `git/forgejo-pg-backup` | local `pg_dumpall` → `/data/k8s/backups/forgejo/postgresql` |
| 04:30 | `backups/offsite-backup` | secrets export + restic snapshot → pCloud, then retention |

## Restore

On any machine with `restic` and `rclone` installed and the same `rclone.conf`:

```bash
export RCLONE_CONFIG=./rclone.conf
export RESTIC_REPOSITORY=rclone:pcloud:polarys-k8s-restic
export RESTIC_PASSWORD='...'

restic snapshots
restic restore latest --target /restore                       # everything
restic restore latest --target /restore --include /staging/secrets.yaml
restic restore <snapshot-id> --target /restore --include /data/k8s/forgejo/data
```

Then: reinstall k3s with the restored `/etc/rancher/k3s/config.yaml`, put the
data back under `/data/k8s`, `kubectl apply -f secrets.yaml`, apply the repo,
and load the databases from the `pg_dumpall` dumps (see `matrix/README.md`).

Do a restore drill on a scratch VM every few months — an untested backup is a
hope, not a backup.

## Notes / limits

- RPO = 24h.
- The k3s datastore itself is not backed up; the cluster is rebuilt from this
  repo + the Secret export + the data. If you want it anyway: a default
  single-node k3s uses SQLite (`/var/lib/rancher/k3s/server/db/state.db`), and
  `k3s etcd-snapshot` only works when k3s runs with embedded etcd
  (`--cluster-init`). Check which one you have before relying on either.
- Job success/failure is reported to the `HEALTHCHECK_URL` ping (see above);
  without it, check `kubectl get jobs -n backups` now and then.
- The backup pod can read every Secret and all data: keep the `backups`
  namespace free of anything else.
- The node holds the pCloud token, so an attacker with root on the node could
  still delete the repository. pCloud's trash/Rewind is the safety net for
  that; a second, append-only destination would be the proper fix.
