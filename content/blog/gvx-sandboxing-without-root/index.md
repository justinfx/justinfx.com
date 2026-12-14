+++
title = "Sandboxing Jobs Without Root, Daemons or Setuid"
date = "2026-12-14T00:00:00+13:00"
type = "post"
slug = "gvx-sandboxing-without-root"
aliases = ["/2026/12/14/gvx-one-sandbox/"]
draft = false
categories = ["Code"]
tags = ["go", "golang", "gvisor", "sandbox", "containers", "nfs", "benchmark"]
excerpt = "We use Docker, k8s and bwrap for different kinds of sandboxing. I tested whether gvx, a new gVisor-based runner, could stand in for all three on our NFS workstations and render nodes."
summary = "We use Docker, k8s and bwrap for different kinds of sandboxing. I tested whether gvx, a new gVisor-based runner, could stand in for all three on our NFS workstations and render nodes."
featureAlt = "Three empty boxes in a row, cardboard, brushed metal and frosted acrylic, next to a clear glass cube holding a small black server with a green light."
+++

At Wētā FX we already have a few ways to put a job in a box. [Docker](https://www.docker.com/) and [k8s](https://kubernetes.io/) handle our containers, and [bwrap](https://github.com/containers/bubblewrap) (bubblewrap) gives us ephemeral filesystems for testing. These are all valuable tools that work well. But each one comes with its own catch on our hosts, and none of them covers all of it.

Not every host has rootless Docker set up. Not every user has k8s access provisioned yet. And bwrap makes you work a bit backwards: to get the filesystem isolation, you have to restore access the job still needs, one piece at a time.

So when I saw [gvx](https://github.com/gfire-sigs/gvx) posted, a pretty new sandbox runner built on [gVisor](https://gvisor.dev/), it got me thinking about those gaps, and the question I wanted to answer was simple. Out of all the situations we use those three tools for, how many could this one approach cover?

The short version, as I read my own results: quite a few. It looks promising for running images on hosts without Docker, for throwaway test environments over our real project trees, for running a Docker Compose stack, and for GPU jobs. The catch is raw performance. Builds, big Python imports and scans of huge trees cost you seconds, and which backend you pick matters for those.

This post isn't a security review of gVisor, or a plan to replace Docker, k8s or bwrap here. It's what I found when I tried to make one tool cover all three, on our hosts.

{{< toc >}}

## What We Use Today

- **Docker:** our containers. [Rootless Docker](https://docs.docker.com/engine/security/rootless/) needs to be provisioned per machine, with a daemon running for each user and usually a subuid range. Not every host has it.
- **k8s:** also containers, but not every user has access provisioned.
- **bwrap:** ephemeral filesystems for testing, through a setuid launcher. In my tests it took about 50 to 60 s to set up a job, and the job saw some of the user's groups only as unmapped ids (65534).

So a lot depends on the host and on who you are. A job that works on one workstation may not have the same options on another.

{{< svg "uploads/2026/12/who-can-run.svg" "What each option needs from the host or the user. The k8s column is general expectations, not something I measured." >}}

## Our Filesystems Are a Bit Unusual

Our trees look a bit different from a typical single-user setup on a local disk:

- Top-level directories are autofs mounts over NFSv3.
- We have many historical projects, each a top-level project directory holding tons of links out to many storage allocations. One directory I tested had 37 entries, and 22 of them were absolute symlinks.
- Access comes from supplementary groups (a user can belong to a few hundred) and setgid group directories.
- The same trees are used from the render farm and from user workstations, so a sandbox has to work on both.
- Deployed software lives on separate mounts, and jobs set up their environment by sourcing a shell bootstrap from there. Under stock gvx, that bootstrap failed too.

That shape tends to fight with containers. An absolute link points outside any bind mount, so inside the container it just goes nowhere. And a user namespace only maps the ids you set up, so anything outside the map shows up as `nogroup` (65534). Rootless Docker still reached group files through my supplementary groups, but only as root inside the container. A non-root container user without a subuid range just failed.

## What gvx Is

Docker and bwrap isolate a job with kernel namespaces, so the job still talks to the host kernel directly. gvx instead runs its own small kernel, written in Go (gVisor calls it the Sentry), inside one ordinary process. The job's system calls are handled there, not by the host kernel.

That's why it needs no root, no daemon, no setuid helper and no subuid range. It's one binary, run as you. It can run OCI images and bind host directories into the sandbox.

On Linux it has two backends for catching the job's system calls:

- **systrap**, the default. Works anywhere, including VMs and CI pods.
- **KVM**, opt-in with `--backend=kvm`. Uses hardware virtualization, so it needs bare metal and access to `/dev/kvm`. gVisor itself has a KVM platform, but gvx only used systrap on Linux, so exposing it was my first PR ([#373](https://github.com/gfire-sigs/gvx/pull/373)).

The default, systrap, is pretty good in general. But it's worth knowing when KVM makes more sense, which I get into below.

### How the isolation differs

The three tools isolate different things, and for a lot of what we wanted, full isolation wasn't actually the goal:

| | What's isolated | What you have to give back |
|---|---|---|
| Docker | Pretty much everything: filesystem, users, network, processes | Bind mounts for the trees you need, and a uid mapping for file access |
| bwrap | Only the namespaces you ask for | Your groups. A user namespace only maps the ids you set up, so we had been working backwards with gid mapping tricks just to get filesystem isolation without losing access |
| gvx | The job never talks to the host kernel directly, only to gVisor's | Opt in per mount and per run: host identity (`--user=host`), host permissions and host links |

Often all we really wanted was filesystem isolation, like a throwaway layer over a real project tree, while the job still runs as me, with my groups. With bwrap that meant restoring access after the fact. With gvx you start isolated and choose what to pass through.

There's a trade-off, though. Once you pass through your real identity and real mounts, the job can do anything you could do on those paths. gVisor still stands between the job and the host kernel, but it isn't protecting your files from a job you've handed your own access to.

What it still keeps out is everything you didn't pass through. In a sandbox with one read-only mount and `-net=none`:

- it saw only its own handful of processes, none of the host's
- my home directory wasn't there at all
- the read-only mount really was read only
- there was no network

The GPU sandbox is the same. The GPUs are passed through, but your home directory isn't mounted, so a job using the GPU can't see `~/.ssh`.

## How I Tested

I worked on this on and off for about a week, on workstations and on multi-GPU render nodes. The loop was pretty simple: run real workloads, hit a bug or a facility requirement, patch it, send the patch upstream, and measure again.

The test environment:

    Bare-metal Ubuntu 22.04, kernel 6.8
    32 threads, 128 GiB RAM, /dev/kvm usable by my user
    NFSv3, autofs top-level directories
    Rootless Docker 29.8 for comparison
    gvx v0.36 plus my two open PRs

Most numbers are medians of 3 runs. The CI, Compose and GPU numbers are single runs. I only compared runs from the same session, since NFS latency moved by more than 2x between days. Some of the Docker numbers come from an earlier round of testing. It's one site and one NFS server, so treat the results as how it went here, not a general benchmark.

## Getting It to Work Here

Out of the box, gvx didn't work on our trees. The absolute links were hidden, and looking one up returned "permission denied". Files were created 0600, and jobs only got their primary group. Each of those is a hard stop for us.

So I patched what I hit and sent it upstream. gvx is a new project, but the maintainers have been active in accepting the patches. Nine are merged, including a driver version registration in gVisor. One is in review: the Pascal GPU fix, also in gVisor.

{{< svg "uploads/2026/12/patches.svg" "What I hit, and the upstream PR that fixed each." >}}

The PRs, if you want to dig into any of them:

- [#373](https://github.com/gfire-sigs/gvx/pull/373): KVM backend (merged)
- [#374](https://github.com/gfire-sigs/gvx/pull/374): host symlinks (merged)
- [#375](https://github.com/gfire-sigs/gvx/pull/375): run as the host user, with every group (merged)
- [#376](https://github.com/gfire-sigs/gvx/pull/376): fewer NFS round trips (merged)
- [#377](https://github.com/gfire-sigs/gvx/pull/377): host permissions, links and scratch writes on overlays (merged)
- [#452](https://github.com/gfire-sigs/gvx/pull/452): GPU support (merged)
- [#517](https://github.com/gfire-sigs/gvx/pull/517): map host files directly (merged)
- [#518](https://github.com/gfire-sigs/gvx/pull/518): huge pages (merged)
- [gVisor #18329](https://github.com/gvisor/gvisor/pull/18329): register NVIDIA driver 570.211.01 in gVisor's GPU layer (merged)
- [gVisor #18630](https://github.com/gvisor/gvisor/pull/18630): Pascal GPU support in gVisor's GPU layer (in review)

The link one was the real blocker. Without it, our project trees weren't usable at all.

With those in, a typical run on our trees looks something like this:

```bash
P=/projects/demo
rungvx run --user=host --umask host \
  --mount type=bind,src=$P,dst=$P,perms=host,symlinks=host \
  my-image ./run-job.sh
```

Breaking this down:

- `--user=host` gives the sandbox my real uid, gid and every supplementary group.
- `--umask host` creates files with my normal umask, so they come out 664 and 2775, not 0600.
- `perms=host` makes the mount use host permissions as they are, so a file I can only read through a group just works.
- `symlinks=host` shows the absolute links as they are and follows them inside the sandbox.

The result was that listings, the shell bootstrap (723 ms vs 541 ms on the host) and every path probe I ran matched the host. New files landed with the right mode and group, and even `git status` stopped complaining about "dubious ownership". A job writing into a shared team directory, one I can only write to through a group, left files that were mine, in the team's group, with my umask, so colleagues could use them right away.

## Situation by Situation

Here's the whole picture first. Each row is something we use Docker, k8s or bwrap for today, and whether gvx could stand in.

{{< svg "uploads/2026/12/scorecard.svg" "Whether gvx could stand in for each situation, as I read the results below." >}}

### Running jobs and services from an image

We use Docker and k8s to run both services and jobs. gvx covers a subset of that: the jobs and services you'd start with Docker on one host, or as a k8s job. It does that on any host, without rootless Docker or k8s access.

gvx starts a sandbox in 31 ms on systrap, against 455 ms for rootless Docker, and nothing stays running between jobs. There's nothing to provision per machine or per user.

It also stays out of the way when it's idle. An idle sandbox measured about 40 MiB of memory in earlier testing, and only while it runs. The rootless Docker daemons held about 133 to 143 MiB all the time, even with no container running.

`--cpus` and `--memory` are enforced by the sandbox itself, so they work even where users don't get cgroup control (ours don't get the cpu controller). A guest given `--cpus=2 --memory=512m` saw 2 CPUs and 512 MiB, and was stopped when it tried to use 1 GiB.

And for anyone used to Docker, the everyday `docker run` flags work the same: `-e` for environment, `-v` for a host directory, `--tmpfs` for scratch space, and `-p` to publish a port to the host.

### Throwaway test environments over real project trees

This is the one we use bwrap for today. The idea is to spin up throwaway replicas of our services that can write to real-looking production locations, with nothing persisting past the sandbox.

gvx does this with an overlay over a host directory, plus a `scratch` option. The job sees the real project tree, every write lands in a throwaway layer, and the real tree is untouched afterward.

{{< svg "uploads/2026/12/overlay.svg" "An overlay with scratch writes over a real project tree." >}}

In my tests, creating files and removing links all worked inside the sandbox, and the host was unchanged after every run. Reads still go through host permissions, so a group-only file still needs the group. Compared with our setuid bwrap launcher, the same job set up in 185 ms instead of about 50 s, and the job saw all of my groups with their real ids, where under the launcher 15 of them showed up as 65534.

### A Docker Compose stack without Docker on the host

gvx can run the unmodified `docker:dind` image unprivileged, so Docker itself runs inside the sandbox. I ran a project's real [Docker Compose](https://docs.docker.com/compose/) stack that way, with its compose file unchanged: six services, including elasticsearch, postgres and three JVM services, about 5.5 GB of images and about 4.2 GiB of memory, with no Docker on the host. With Docker's data on local disk, the images pulled in 57 s and the stack was up about 40 s after the first service started.

The tests also need to reach those services. With a smaller demo stack, a second sandbox set up like the test job reached it through `host.docker.internal`, the same way the tests do under Docker.

Here's a later run, trimmed down to the compose commands, with the service names made generic. On the host there's only `rungvx`. It starts one sandbox from the `docker:dind` image, with the project's directory mounted read only and Docker's data on a volume, and everything after the first command runs inside that sandbox:

```console
$ rungvx run -it --auto-publish -v $PWD:/stack:ro -v docker:/var/lib/docker docker:dind sh
# dockerd-entrypoint.sh dockerd >/var/lib/docker/dockerd.log 2>&1 &
# cd /stack
# docker compose pull
# docker compose up -d --wait elasticsearch
 ✔ Container stack-elasticsearch-1  Healthy                          14.0s
# docker compose up -d --wait postgres
 ✔ Container stack-postgres-1       Healthy                           7.0s
# docker compose up -d --wait
 ✔ Container stack-memcached-1      Healthy
 ✔ Container stack-api-1            Healthy
 ✔ Container stack-commands-1       Healthy
 ✔ Container stack-indexing-1       Healthy                           5.0s

# docker compose ps -a
SERVICE         STATE     HEALTH
api             running   healthy
commands        running   healthy
elasticsearch   running   healthy
indexing        running   healthy
memcached       running   healthy
postgres        running   healthy

# docker stats --no-stream
NAME                    MEM USAGE
stack-api-1             934MiB
stack-commands-1        810.1MiB
stack-elasticsearch-1   1.551GiB
stack-indexing-1        834.9MiB
stack-memcached-1       4.25MiB
stack-postgres-1        70.23MiB
```

All six services were healthy, and the three JVM services answered HTTP about 20 s after the last `up`.

`docker build` and nested `docker run` worked too, including in a CI job on one of our Kubernetes runners. The runner pod has no privileges, no `/dev/kvm` and an enforcing AppArmor profile, and the job still started dockerd inside gvx, built an image and ran it. The first sandbox took about 6 s with an empty image cache, and the build about 7 s.

### GPU jobs

`--gpus=all` passes the host's NVIDIA GPUs through, with the host driver installed as usual. An 8192 fp16 matrix multiply ran at host speed, about 82 TFLOPS on an RTX A5000. That makes it a strong candidate for future agentic workloads.

gVisor only accepts driver versions it knows the interface for, and our 570.211.01 driver wasn't one of them. It matched 570.195.03, so it ran with `--gpu-driver-version=570.195.03` until [gVisor #18329](https://github.com/gvisor/gvisor/pull/18329) added it.

{{< svg "uploads/2026/12/gpu.svg" "GPU work in gvx as a share of host speed, on an RTX A5000." >}}

It didn't cover every GPU at first. On a CI runner with an older Pascal card (a Quadro P6000), `nvidia-smi` worked inside the sandbox but CUDA failed to start. The debug log named the driver calls and GPU object types that gVisor's GPU layer didn't handle yet, and after two small patches a compute kernel ran at about 99% of host speed. Copies between host memory and the card were still slower than on the host, and starting CUDA took about 120 ms longer. The fix is in [gVisor #18630](https://github.com/gvisor/gvisor/pull/18630), in review.

Here's that CI job on the P6000 after the patches. `$DRIVER_MOUNTS` stands for the read-only `-v` mounts of the host's driver libraries, and `cudacheck` is a small CUDA driver API program that starts CUDA, copies 256 MB each way, and runs a checked kernel and a timed one:

```console
$ rungvx run --gpus=all $DRIVER_MOUNTS ubuntu:22.04 \
    nvidia-smi --format=csv,noheader \
    --query-gpu=name,driver_version,memory.total
Quadro P6000, 580.159.03, 23040 MiB
```

On the host:

```console
$ ./cudacheck 256
OK init cuda=13000 devices=1 name=Quadro P6000 init_ms=123
OK copy mb=256 htod_gbs=4.45 dtoh_gbs=1.44
OK kernel jit_ms=16 saxpy=ok burn_ms=13.5 gflops=10202
```

Inside gvx:

```console
$ rungvx run --gpus=all $DRIVER_MOUNTS ubuntu:22.04 \
    /opt/cudacheck 256
OK init cuda=13000 devices=1 name=Quadro P6000 init_ms=241
OK copy mb=256 htod_gbs=3.36 dtoh_gbs=0.48
OK kernel jit_ms=130 saxpy=ok burn_ms=13.7 gflops=10056
```

For agentic workloads, I don't have a lot of specifics yet. I know we'd want control over filesystem isolation and network access. One example would be testing new models on GPUs. Others might be live agentic deployments.

## What It Costs

So what's the catch? Raw performance, mostly. A sandbox that runs its own kernel pays for every system call and page fault, and some jobs make a lot of those.

But "2.3x slower" on its own doesn't tell you much. Is an import going from 2 s to 4 s something anyone would notice? The heavier jobs below are a cold Go build and `import torch`, which loads [PyTorch](https://pytorch.org/) in Python from an NFS install. I put the timings in the same bands I used in my [GUI post](/2026/11/10/go-gui-five-ways/): instant up to about 100 ms, responsive up to about 1 s, and a noticeable wait beyond that.

{{< svg "uploads/2026/12/bands.svg" "Times on a log scale, shaded by how they feel." >}}

As you can see, most of these stay in the same band as the host. Starting a sandbox is instant, where Docker is merely responsive. Builds and the PyTorch import are a noticeable wait on the host too, just a longer one.

Here's the same thing as plain extra time:

{{< svg "uploads/2026/12/cost-bars.svg" "Host time plus what the sandbox adds." >}}

An import going from 1.9 s to 3 to 5 s is a short wait either way. Where it adds up is when it repeats, like an import in every test of a suite with hundreds of tests.

The other one to watch is scanning very large trees. Each entry costs roughly 21 µs more on systrap and 41 µs on KVM, so walking a million entries would add something like 20 to 40 s. That's scaled up from a 15k-entry test, so it's an estimate.

### Which backend?

The two backends trade places depending on the job:

| Job | Faster backend | systrap | KVM |
|---|---|---|---|
| Builds and other work that starts many processes | KVM | 2.30x | 1.67x |
| Big Python imports | KVM | 2.88x | 1.62x |
| Tree walks and other metadata scans | systrap | 5.6x | 9.5x |
| Loading large memory-mapped files | systrap | 1.2x | 10.5x |
| Short jobs, many sandboxes | systrap | 31 ms | 106 ms |

On these numbers: systrap for most jobs, and KVM for build-heavy or import-heavy jobs on bare metal. KVM didn't keep extra cores busy, either. It used the same number of cores at a time as the host, just for longer.

## The Takeaway

So how many situations could one sandbox stand in for? On my scorecard, six of the seven fully, and one partly.

Here's where I think it fits best, going by the numbers above:

- Short tool and test jobs: a 31 ms start and nothing left running between jobs.
- Ephemeral tests on real project trees: the real identity and links, throwaway writes, and 185 ms to set up instead of about 50 s.
- File I/O on NFS: reads and writes at host speed, creating and deleting within about 20% of the host.
- GPU compute: host speed.
- `docker build` in CI jobs: worked in an unprivileged Kubernetes runner pod.
- CPU-bound work: about host speed on systrap (a Python loop at 1.04x). KVM was 1.3 to 1.4x on the same loop.
- Hosts or users without Docker or k8s access: nothing to provision.

And where it costs you: builds (1.7x to 2.3x), big Python imports when they repeat, and scans of very large trees.

These are my results, on my hosts and my workloads. Whether a cost like that is acceptable depends on the job, so if you're considering gvx, test it against your own workloads before deciding.

Overall, it looks promising, with a choice of backend for certain cases and a trade-off in raw performance.

The upstream project is at [github.com/gfire-sigs/gvx](https://github.com/gfire-sigs/gvx), and my fork with the PR branches is at [github.com/justinfx/gvx](https://github.com/justinfx/gvx).
