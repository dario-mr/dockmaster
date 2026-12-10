# Operations

## Verification

```bash
# Full post-bootstrap verification
sudo bash scripts/verify.sh
```

## Flux Status

```bash
flux get kustomizations
flux get image repository -A
flux get image policy -A
flux get image update -A
```

## Reconciliation

```bash
# Force reconcile a layer
flux reconcile kustomization infrastructure
flux reconcile kustomization observability
flux reconcile kustomization apps
```

## Workload Maintenance

```bash
# Restart a workload after ConfigMap changes
kubectl rollout restart daemonset/alloy -n observability

# Check Helm release versions
flux get helmreleases -n observability
```

## Logs

```bash
kubectl logs -n observability -l app.kubernetes.io/name=alloy -c alloy --tail=20
kubectl logs -n observability -l app.kubernetes.io/name=grafana -c grafana --tail=20
```

## Version Checks

```bash
bash scripts/check-outdated-apps.sh
```

## K3s Upgrade

K3s is pinned to the latest stable release in `scripts/lib/common.sh`. Commit
and push a new pin, then update the server's checkout and run the upgrade:

```bash
cd /root/dockmaster && git pull --ff-only
sudo bash scripts/upgrade-k3s.sh
```

The server runs `v1.37.3+k3s1` (upgraded 2026-12-10). Follow the
[K3s manual upgrade guidance](https://docs.k3s.io/upgrades/manual) and upgrade
one Kubernetes minor version at a time; the script refuses to skip a minor. For
an intermediate hop, override the pin and its installer checksum for one run:

```bash
sudo env DOCKMASTER_K3S_VERSION='v1.X.Y+k3s1' DOCKMASTER_K3S_INSTALL_SCRIPT_SHA256='<sha256 of that tag'"'"'s install.sh>' bash scripts/upgrade-k3s.sh
```

The script checks the running version and node readiness, saves an
embedded-etcd snapshot (`dockmaster-pre-upgrade-<timestamp>`), and verifies the
service runs `k3s server` or `k3s server --cluster-init` (as `bootstrap.sh`
creates it) with no custom environment or drop-ins. It reinstalls with the same
flags using the verified installer and waits for the node to become Ready.

The install restarts K3s, so the Kubernetes API will be briefly unavailable and
the bundled CoreDNS, metrics-server and Traefik roll over within about two
minutes; running workloads generally continue, but ingress and Flux's GitHub
access can fail briefly during that window. Verify afterward with
`k3s --version`, `kubectl get nodes`, `kubectl get pods -A`, and
`flux get kustomizations`.

Do not add nodes during an upgrade. If an upgrade fails, use the snapshot with
the [K3s rollback procedure](https://docs.k3s.io/upgrades/roll-back).

### Temporary workaround: gateway-api-crd loop

k3s `v1.37.3` ships a `gateway-api-crd` chart that helm refuses to upgrade
(`forceConflicts enabled when serverSideApply disabled`), so k3s re-runs the
`helm-install-gateway-api-crd` job in a loop
([k3s-io/k3s#15097](https://github.com/k3s-io/k3s/issues/15097)).
`infrastructure/k3s/gateway-api-crd-helmchartconfig.yaml` overrides
`forceConflicts: false` and sets `failurePolicy: retry` (the default,
`reinstall`, would delete the Gateway API CRDs).

On every k3s upgrade, check whether the new release fixes the issue. Once it
does, delete that file and its entry in `infrastructure/kustomization.yaml`,
push, and confirm the job completes once instead of looping:

```bash
kubectl get jobs -n kube-system helm-install-gateway-api-crd
kubectl get secrets -n kube-system -l owner=helm,name=gateway-api-crd
```

## Free Space Maintenance

Run this on a k3s node. The default is a dry run: it reports disk usage and
prints the cleanup commands without changing anything.

```bash
bash scripts/disk-space-cleanup.sh --dry-run
```

After reviewing the plan, run the real cleanup explicitly as root:

```bash
sudo bash scripts/disk-space-cleanup.sh --cleanup
```

The cleanup vacuums journald to `500M`, prunes unused k3s images, and cleans
the apt cache when those tools are installed. Override the journal limit when
needed:

```bash
sudo env JOURNAL_MAX_SIZE=1G bash scripts/disk-space-cleanup.sh --cleanup
```
