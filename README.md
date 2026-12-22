# LXD Container Lab, system containers, profiles, resource limits, snapshots

Ubuntu 22.04 host, `lxd` installed via snap, default `lxdbr0` bridge. End of the file is the
LXD-vs-Docker decision table, which is the part that comes up in support conversations.

---

## Build

```bash
sudo snap install lxd && sudo lxd init --auto

lxc launch ubuntu:22.04 c1
lxc list
lxc exec c1 -- bash
lxc info c1

# Resource-limited profile
lxc profile create limited
lxc profile set limited limits.cpu 2
lxc profile set limited limits.memory 1GB
lxc profile device add limited root disk path=/ pool=default size=5GB
lxc profile add c1 limited
lxc restart c1

# Snapshots
lxc snapshot c1 pre-upgrade
lxc info c1 | grep -A5 Snapshots
lxc restore c1 pre-upgrade
```

---

<!-- HOLD — delete this section unless you have run the OOM demonstration with hard
     enforcement and pasted your real dmesg line and free -m output. -->

## INCIDENT 1: Container fails to start after a hard memory limit was applied

**Symptom.** After applying a profile with `limits.memory` set and the default hard
enforcement, `lxc start c1` returns and the container does not reach a running state.
`lxc list` shows it `STOPPED`. There is no error in the container's own log. On a snap
install the forkstart path in any error is `/snap/lxd/current/bin/lxd`; on an apt install it
is `/usr/sbin/lxd`.

**Precondition enforcement is hard.** `limits.memory.enforce` defaults to `hard`, where the
kernel OOM killer terminates processes in the container's cgroup once the limit is exceeded.
With `soft`, the container can exceed the limit when the host has spare memory, so an OOM
demonstration under `soft` will not reliably kill PID 1.

```bash
lxc config show c1 --expanded | grep limits.memory.enforce
# limits.memory.enforce: hard
```

**Evidence.**
- `lxc info c1 --show-log`, the container's boot log ends mid-startup with no message from
  inside the container.
- `dmesg -T | grep -i -E 'oom|killed process'` on the host
  `Memory cgroup out of memory: Killed process <pid> (systemd) total-vm:... anon-rss:...`.
  This is the decisive evidence: the kernel killed PID 1 (systemd) in the container's cgroup.
- `lxc config show c1 --expanded`, the `limits.memory` value you actually used.
- `lxc profile show <profile>`, confirms the limit was applied by you, not pre-existing.

**Root cause.** The memory limit was below what the container's init system needs to boot.
With hard enforcement, the cgroup OOM killer terminates PID 1 during startup and the
container cannot reach a running state.

**Fix.** Measure the container's real usage before setting a limit. Temporarily raise the
limit enough to boot, observe steady state, then set a limit with headroom:

```bash
lxc profile set <profile> limits.memory 512MB   # enough to boot for measurement
lxc restart c1
lxc exec c1 -- free -m                           # capture actual steady-state usage
```

Set the final limit with 2–3× headroom over that baseline. Keep `enforce hard` unless you
specifically want overcommit behavior; `soft` allows the container to exceed its limit when
the host has spare memory, but it is not a substitute for a correctly sized limit.

**Verification.** `lxc list` shows `RUNNING` and stays running; `lxc exec c1 -- free -m`
reports the expected total; `dmesg` shows no new cgroup OOM entries after a restart cycle; a
memory-burst test inside the container stays under the limit without killing PID 1.

**Customer-facing reply.**
> The container was being killed at startup because the hard memory limit I had set was below
> what the container's init system needs to boot, this was not an application fault, and
> there was no error in the container's own log because the kernel terminated the process
> from outside it. I measured the container's actual baseline, raised the limit with headroom,
> and confirmed it starts reliably and survives a restart cycle. If you need the limit kept
> lower, the container would need to run a single-process image rather than a full init
> system.

Note: the exact threshold at which boot fails depends on the image and which services are
enabled. The diagnostic is the same regardless, `dmesg` on the host shows the cgroup OOM
entry, and the container's own log does not.

<!-- END HOLD -->

---

## INCIDENT 2: Container has no network after attach

**Symptom.** `lxc exec c1 -- ping 8.8.8.8` failed; `ip a` inside showed only `lo`.

**Evidence.**
- `lxc config show c1 --expanded`, no `eth0` device present at all.
- `lxc network list`, `lxdbr0` present, `USED BY` count dropped to 0 when the container was
  recreated.
- `lxc network show lxdbr0`, `ipv4.nat: true`, `ipv4.address: 10.x.x.1/24`, config intact.
- `lxc info --show-log c1`, no device hotplug errors.

**Root cause.** The container had been recreated from a profile that lacked the NIC device;
`lxdbr0` itself was healthy. Nothing to debug in the network, the interface did not exist.

**Fix.**

```bash
lxc network attach lxdbr0 c1 eth0
lxc restart c1
lxc list                                  # confirm IPv4 and IPv6 columns populated
```

**Verification.** Container has an address on the bridge subnet, `lxc exec c1 -- ping` to the
gateway and to an external host succeed, `lxc exec c1 -- dig` resolves through the bridge
DNS, and the host `dnsmasq` lease entry appears.

**Customer-facing reply.**
> The container had no network interface attached the profile it was created from did not
> include one, so there was nothing to troubleshoot on the bridge itself. I attached `eth0`
> to `lxdbr0` and restarted the container. It now has an address and resolves DNS. If you
> rebuild this container, attach the device in the profile rather than after creation, or
> the same thing will happen again.

---

## Decision table: LXD system container or Docker application container

The question is not which is better; it is what the workload is.

| | LXD system container | Docker application container |
|---|---|---|
| Process model | Init system as PID 1, many processes | One foreground process per container |
| Image content | Full OS userland | Application plus dependencies, layered |
| State | Long-lived, treated like a VM | Disposable, replaced on change |
| Persistence | Data in the container filesystem | Volumes and bind mounts, by design |
| Networking | Bridge, macvlan, routes — VM-like | Bridge, host, overlay, service discovery |
| Isolation | Namespaces plus a stricter profile, but a shared kernel | Namespaces, cgroups, seccomp, capabilities |
| Snapshots | `lxc snapshot` / `lxc restore` | Image rebuild, not snapshot |
| Orchestration | Ansible, MaaS, manual | Kubernetes, Compose, Swarm |
| Right for | "Give me a small server", legacy apps, dev environments | Stateless services, CI, horizontal scale |

The support-relevant point: neither isolates as strongly as a VM. Both share the host kernel,
so a kernel privilege-escalation bug affects every container on the host. That is why the
memory and CPU limits here are enforced at the cgroup level rather than trusted to the
container, and why the recommendation for untrusted workloads stays "use a VM".
