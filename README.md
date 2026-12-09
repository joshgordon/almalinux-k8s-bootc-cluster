# almalinux-k8s-bootc-cluster

An immutable [bootc](https://containers.github.io/bootc/) image for running
Kubernetes nodes on AlmaLinux 10, plus an Ansible playbook that bootstraps a
highly available cluster from those nodes.

The same image runs on x86_64 VMs and Raspberry Pi 5 boards (arm64). Nodes
boot the OS as a container image, so the OS is updated by pulling a new image,
not by running package updates on each host.

```
ghcr.io/joshgordon/almalinux-k8s-bootc-cluster:latest
```

## Repository layout

| Path | Purpose |
|---|---|
| `image/Containerfile` | The node image |
| `image/*.conf`, `image/*.service`, `image/kubernetes.repo` | Files copied into the image |
| `ansible/bootstrap_bootc_cluster.yml` | Switches hosts to the image and builds the cluster |
| `image/k8s-node-upgrade`, `image/k8s-control-plane-patch.service` | Kubernetes upgrades (see [Upgrading Kubernetes](#upgrading-kubernetes)) |
| `ansible/upgrade_cluster.yml` | Rolling upgrades from Ansible, without SUC |
| `ansible/inventories/prod.yml` | Hosts, groups and the control plane VIP |
| `.github/workflows/build.yml` | Builds, publishes and signs the image |
| `.github/workflows/disk-images.yml` | Builds a qcow2 VM disk and an installer ISO from the image |
| `.github/workflows/base-image-diff.yml` | Comments RPM changes on base image update PRs |
| `disk/` | bootc-image-builder config for the disk images |
| `renovate.json` | Keeps base images, Kubernetes and cilium-cli up to date |

## The image

The `Containerfile` picks a base per architecture:

- **amd64:** `quay.io/almalinuxorg/almalinux-bootc:10`
- **arm64:** `quay.io/almalinuxorg/almalinux-bootc-rpi:10`, with the stock
  Raspberry Pi kernel replaced by a BCM2712 (Pi 5) kernel from
  [almalinux-rpi5-kernel](https://github.com/joshgordon/almalinux-rpi5-kernel).
  The kernel and initramfs are copied into `/usr/lib/modules/<kver>/` where
  bootc expects them. `cgroup_disable=memory` is removed from the Pi device
  tree boot args so the memory cgroup works for the kubelet.

On top of the base, both architectures get:

- **Kubernetes:** `kubelet`, `kubeadm`, `kubectl` and `cri-tools` from
  `pkgs.k8s.io`, pinned to the minor version in the `k8s_version` build arg.
  The kubelet is enabled.
- **containerd** configured for the systemd cgroup driver, with
  `/var/lib/cni/bin` added to the CNI search path (because `/opt` is read-only
  on a bootc system).
- **Kernel settings:** `overlay` and `br_netfilter` modules, with bridge
  netfilter and IP forwarding turned on.
- **Longhorn prerequisites:** iSCSI initiator, NFS client and `cryptsetup`,
  along with the `iscsi_tcp` and `dm_crypt` modules. The image ships without
  `/etc/iscsi/initiatorname.iscsi`; `iscsi-initiatorname-regen.service`
  creates a unique one on first boot so cloned nodes don't share an iSCSI
  identity.
- **cilium-cli**, installed in `/usr/local/bin`, version pinned by the
  `CILIUM_CLI_VERSION` build arg.
- **cloud-init** and `growpart`, so VMs take their users, SSH keys and
  hostname from user-data and grow the root filesystem to fill the disk.
  On machines with no cloud-init data source, cloud-init does nothing.
- **EPEL and CRB** repositories enabled.
- **Automatic updates without automatic reboots.** A drop-in for
  `bootc-fetch-apply-updates.service` runs `bootc upgrade` without
  `--apply`, so new images are staged and take effect at the next reboot,
  which you control.

The build finishes with `bootc container lint`.

### Building locally

```bash
podman build --platform linux/amd64 -f image/Containerfile -t almalinux-k8s:dev .
```

## CI

`build.yml` uses AlmaLinux's
[atomic-ci](https://github.com/AlmaLinux/atomic-ci) workflows. It runs on
pushes to `main` that touch `image/` or the workflow, on pull requests, every
day at 06:00 UTC, and on demand.

1. Builds the image natively on an amd64 runner and on an arm64 runner.
2. Rechunks it, so nodes only download the layers that changed in an update.
3. Generates a changelog of package changes since the previous `:latest`
   (in the run's logs).
4. Pushes a multi-arch image tagged with the branch name (`:main`, or the
   pull request's ref for PRs), and signs it with cosign if the
   `SIGNING_SECRET` repository secret is set. See [Signing](#signing).
5. On `main` only, tags it `:latest`, `:10`, the AlmaLinux minor version
   (e.g. `:10.2`), the image version, and the Kubernetes minor version
   (e.g. `:k8s-1.36`), which is the tag nodes follow.

The daily run picks up package updates in the base images even when nothing in
this repo has changed.

### Signing

Images are signed with a cosign key once the `SIGNING_SECRET` repository
secret exists; until then they're pushed unsigned. To set it up, create a key
pair with an empty password, store the private key as the secret, and commit
the public key:

```bash
COSIGN_PASSWORD= cosign generate-key-pair
gh secret set SIGNING_SECRET < cosign.key
rm cosign.key
git add cosign.pub
```

Verify an image with `cosign verify --key cosign.pub ghcr.io/joshgordon/almalinux-k8s-bootc-cluster:latest`.

### Dependency updates

Renovate keeps these up to date:

- The base image digests (pinned with `@sha256:`), grouped together and
  scheduled for weekday early mornings (America/Chicago). Digest-only updates
  merge automatically.
- The Pi 5 kernel image.
- The Kubernetes minor version and the cilium-cli version, from the
  `# renovate:` comments in the `Containerfile`.

When Renovate changes a base image digest, `base-image-diff.yml` starts both
the old and new images, compares their installed RPMs, and posts the
updated, added and removed packages as a comment on the PR. To run it on an
existing PR, use **Actions → Base image package diff → Run workflow** and enter
the PR number.

### Disk images

`disk-images.yml` builds two amd64 files. It runs on the 1st of each month
(08:00 UTC, after that day's image build) and publishes them as a
[GitHub release](https://github.com/joshgordon/almalinux-k8s-bootc-cluster/releases)
tagged with the date (e.g. `2026.11.01`), with a `SHA256SUMS` file and the
image digest and package versions they were built from. Changes to `disk/`
also run it, but those runs only attach the files to the run as artifacts,
without a release:

- **`almalinux-k8s-qcow2`:** a VM disk (`disk.qcow2`, 40 GiB virtual,
  sparse), made from the image with
  [bootc-image-builder](https://github.com/osbuild/bootc-image-builder). It
  has no users baked in; give the VM cloud-init user-data with your user, SSH
  key and passwordless sudo, as with the
  [old cloud-init bootstrap](#provisioning-hosts).
- **`almalinux-k8s-iso`:** a network installer (`install.iso`) for bare
  metal or VMs without cloud-init. It boots a minimal live system made from
  AlmaLinux's bootc image (`disk/live/`), with no graphical installer. A
  console program on the first screen asks for:
  - the hostname and timezone
  - the network interface, and a static address (IP, prefix length,
    gateway, DNS) or DHCP
  - a username, and SSH keys: a GitHub username to import that account's
    public keys, or a pasted key
  - the disk to install to, with a typed `yes` before it's erased

  It then downloads the current node image from the registry and installs it
  with `bootc install to-disk`. The network is brought up as soon as you
  answer, so a static address works without any DHCP server. The settings
  are written into the new system's `/etc/cloud/cloud.cfg.d/` as cloud-init
  config, which the node applies on first boot. Pressing Ctrl+C in the
  installer drops to a shell, for debugging. The user gets passwordless sudo and no password, so it can
  only log in with those keys. The live system keeps the downloaded image in
  RAM while installing, so the machine needs a few GiB of memory to spare.

Both boot straight into a node that's ready for the bootstrap playbook, with
updates coming from `ghcr.io/joshgordon/almalinux-k8s-bootc-cluster:latest`.
On their first boot, `bootc-first-boot-upgrade.service` upgrades to the
latest image and reboots if a newer one exists, so an older qcow2 or ISO
still ends up current. It only does this on a fresh install (no rollback
deployment yet), so existing nodes never reboot from it.

arm64 disk images aren't built, because the arm64 image only carries the
Raspberry Pi 5 kernel.

To cut a release by hand: **Actions → Build disk images → Run workflow**.

## Bootstrapping a cluster

### Provisioning hosts

There are two ways to get hosts ready for the playbook:

- **From the disk images above.** Hosts are already running this image.
- **From the cloud-init bootstrap image.** Boot a VM from
  [`base-cloud-init`](https://github.com/joshgordon/immutable-os/tree/main/images/base-cloud-init)
  in the old [immutable-os](https://github.com/joshgordon/immutable-os) repo
  (`ghcr.io/joshgordon/immutable-os/base-cloud-init`). That's a minimal
  AlmaLinux bootc image with cloud-init and growpart. The playbook's first
  step then runs `bootc switch` to move it onto this image.

### Prerequisites

- Hosts running an AlmaLinux bootc image (see above), reachable over SSH by
  Ansible with sudo.
- A free IP on the node network to use as the control plane VIP.
- If the ghcr.io package is private, credentials on each host to pull it.

### Inventory

`ansible/inventories/prod.yml` defines:

- `control_plane_vip`: the address clients use for the Kubernetes API.
- `k8s_minor`: the Kubernetes minor version, which picks the node image tag
  (`k8s-<k8s_minor>`). Keep it quoted.
- `k8s_control_plane`: the control plane nodes. The first one listed
  initializes the cluster.
- `k8s_workers`: the worker nodes.

### Running it

```bash
cd ansible
ansible-playbook -i inventories/prod.yml bootstrap_bootc_cluster.yml
```

The playbook runs these steps in order, and skips any step that's already
done:

1. **Switch every new host to the image** with `bootc switch` and reboot the
   hosts that changed. Hosts already in a cluster are left alone, since
   rebooting them all at once would take the cluster down; use
   `upgrade_cluster.yml` for those.
2. **Initialize the first control plane node** with `kubeadm init`, without
   kube-proxy (Cilium replaces it). The VIP is added to that node's interface
   temporarily so `kubeadm` can reach the API through it before anything
   else announces it.
3. **Join the other control plane nodes** one at a time, then **join the
   workers**.
4. **Install Cilium** with kube-proxy replacement, L2 announcements and
   external IPs turned on.
5. **Hand the VIP over to Cilium.** The playbook creates a LoadBalancer
   Service for the API servers, an IP pool containing only the VIP, and an L2
   announcement policy limited to control plane nodes. Then it removes the
   temporary VIP from the first node.
6. **Wait for every node to be Ready**, then print the node list and the
   Cilium status.

#### How Cilium reaches the API server

Cilium announces the VIP, so it can't depend on the VIP to talk to the API
server. Otherwise, if the VIP were down, Cilium couldn't come up to bring it
back. The playbook passes Cilium the direct address of every control plane
node through `k8s.apiServerURLs`. It builds that list from each node's
`ansible_default_ipv4.address` fact, so it updates whenever the inventory
changes.

The facts are collected in the first play, which runs against `all`. If you
run with `--limit`, include every control plane host or this lookup will fail.

## Day-2 operations

### Image tags and updates

CI tags every build of `main` with the Kubernetes minor version it carries
(`k8s-1.36`, `k8s-1.37`, ...), and nodes follow that tag, not `:latest`. The
system-upgrade-controller Plans' version picks the tag (or, with the
playbook, the inventory's `k8s_minor`). Within a tag, nodes keep staging new
builds on their own (OS updates and Kubernetes patch releases of the
kubelet), and Kured or a manual drain and reboot applies them; the control
plane catches up at boot (see [Patch upgrades](#patch-upgrades)). When Renovate
bumps the Kubernetes minor on `main`, nothing reaches the nodes until you
upgrade them: the old tag just stops getting new builds.

- **Check what's staged:** `sudo bootc status`.
- **Roll back:** `sudo bootc rollback`, then reboot.
- **Apply staged updates by hand:**
  ```bash
  kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
  ssh <node> sudo systemctl reboot
  kubectl uncordon <node>
  ```

### Upgrading Kubernetes

Upgrades are run by
[system-upgrade-controller](https://github.com/rancher/system-upgrade-controller)
(SUC), with Plans kept in the Flux repo. The image carries everything the
upgrade needs in `/usr/libexec/k8s-node-upgrade`.

#### Minor upgrades

Set the Plans' version to the next tag (`k8s-1.36` → `k8s-1.37`) and let it
roll. There are two Plans:

- **Control plane**, one node at a time.
- **Workers**, one at a time. Their prepare step
  (`k8s-node-upgrade wait-for-plan`) holds them until the control plane Plan
  has finished the same version.

SUC runs each node's job in a privileged pod whose image *is* the node image
at the new tag, with the host's root at `/host`. The job
(`k8s-node-upgrade job`):

1. Takes Kured's lock, so Kured doesn't reboot anything else meanwhile.
2. Drains the node.
3. Runs the new image's `kubeadm` on the host: `kubeadm upgrade apply` on the
   first control plane node (after an etcd snapshot to
   `/var/lib/etcd/pre-upgrade-<version>.db`), `kubeadm upgrade node` on the
   other control plane nodes and the workers. On control plane nodes it then
   waits for the API server to be back in the `kube-apiserver-lb` Service.
4. Runs `bootc switch --apply` to the new tag, which reboots the node.

After the reboot SUC runs the job again. It sees the node is on the new image
and minor, waits for the API server (control plane) and Cilium, releases
Kured's lock and exits, and SUC uncordons the node and moves on.

kubeadm runs before the reboot because it has to upgrade a node's control
plane before that node's kubelet is upgraded, and the image carries both.
Commands run on the host through `nsenter` and `systemd-run`, so they run as
ordinary host services and finish even if the pod is killed.

The job refuses to skip a minor or downgrade, refuses to upgrade a worker
before the control plane, and stops if `kubeadm-config` doesn't have
`proxy.disabled: true` (without it, kubeadm would install kube-proxy next to
Cilium). Upgrade Cilium first if the running version doesn't support the new
minor.

#### Patch upgrades

Nothing to do. Nodes stage new builds of their tag on their own, and Kured
reboots them. That updates the kubelet but not the API server, etcd and the
rest of the control plane, so on control plane nodes
`k8s-control-plane-patch.service` (`k8s-node-upgrade boot`) runs at every
boot:

- If the booted image's `kubeadm` is a newer patch release than the cluster
  (`kubernetesVersion` in `kubeadm-config`), it runs
  `kubeadm upgrade apply` (after an etcd snapshot).
- If only this node's control plane is behind the cluster, it runs
  `kubeadm upgrade node`.
- If they're different minors, it does nothing: that's SUC's job.

It holds Kured's lock while kubeadm runs. Kured usually still holds the lock
for the node's own reboot when the unit starts, and the unit takes it over
from there, so no other node gets a turn in between. Running Kured with
`--lock-release-delay` (a few minutes) makes sure of that.

#### Settings

Optional, in `/etc/k8s-node-upgrade.conf` on a node (shell variables):

| Variable | Default |
|---|---|
| `DRAIN_TIMEOUT` | `15m` |
| `ETCD_SNAPSHOT` | `true` |
| `KURED_NAMESPACE`, `KURED_DAEMONSET` | the DaemonSet named `kured` |
| `KURED_WAIT` | `7200` (seconds to wait for Kured's lock) |
| `NODE_IMAGE_REPO` | `ghcr.io/joshgordon/almalinux-k8s-bootc-cluster` |

If a job fails before its reboot, it releases Kured's lock; if it fails
after, the lock stays until the job succeeds. To release it by hand:
`kubectl -n kube-system annotate ds kured weave.works/kured-node-lock-`.

#### Without SUC: the playbook

`ansible/upgrade_cluster.yml` does the same steps from Ansible, for a cluster
without SUC or when something needs to be done by hand. Set `k8s_minor` in
the inventory and run:

```bash
cd ansible
ansible-playbook -i inventories/prod.yml upgrade_cluster.yml
```

It checks the target is the cluster's minor or the next, pauses Kured, stages
the image on every node, upgrades the control plane nodes one at a time
(`kubeadm` copied out of the staged image with podman and run before the
reboot), then the workers, and resumes Kured. Nodes already on the target are
skipped, so it can be re-run after a failure. Settings are in
`ansible/group_vars/all.yml`.
