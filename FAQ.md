# FAQ

## Is this another Docker?

No. There is no daemon, no image format, no layers and no registry. A capsule is a directory with a signature, and `capsule run` is the parent process of the program it starts. If nothing is running, nothing of capsule is running.

## What stops a host from running something it should not?

Three checks, every time, before anything starts: the seal must match the files, the signer must be a key this host trusts, and the policy sealed into the manifest must hold. A refusal is written to the host's signed log.

## Does the kernel itself enforce the seal?

Where the filesystem can, yes. Since 0.18.0 every file of the copy a host runs is put under fs-verity, part of Linux since 5.4. The kernel then refuses any write to those files, whoever asks, and checks every block it reads from the disk. `capsule guard` shows the state; `sudo capsule guard on` turns it on for ext4, and on XFS has each capsule kept in an ext4 filesystem of its own. fs-verity holds a file's contents, not the folder it is in, so root can still replace a whole file; the next start notices. See [the design reference](https://github.com/efops/capsule#the-kernel-guards-what-was-sealed).

## Do I need root?

No. Capsules run without root in a user namespace. Membership of the `capsule` group adds, through the helper, the few things only root can do: fast tunnels, sized and encrypted volumes, ports below 1024 and the latency profile. Without root needs systemd; see [[Supported Systems]].

## How do I run a real application, not a hello world?

Put the application and its runtime in the root filesystem and name the command in the manifest. A large Java service is a root filesystem holding a JRE and the service's jar, with `java -jar` as the command. The [examples](https://github.com/efops/capsule/tree/main/examples) build a Python and a Java application this way, and a CUE build file can assemble the root filesystem for you ([Guide, section 10](https://github.com/efops/capsule/blob/main/docs/GUIDE.md)).

## How do several hosts work together without a control plane?

Through a ledger: a shared folder, an S3-compatible bucket, Vault or Artifactory. Releases, signed orders and the tissue live there, and each host reads it on a timer. Hosts never take instructions from each other, only from signed documents they can check themselves.

## What is the tissue?

Orchestration without a scheduler. See [[Concepts]].

## How fast is failover?

About one lease (seconds) by default. With a hot standby and `detect` set, a standby on another machine took over roughly 100 ms after its holder fell silent in our tests on three real servers.

## Which Linux distributions are supported?

Ubuntu, Debian, Rocky Linux (the RHEL family), Fedora, openSUSE, Arch and Alpine, as root and without root. See [[Supported Systems]].

## Does it run on macOS or Windows?

Capsules run only on Linux. On macOS you can build, seal and sign capsules and run them on Linux hosts.

## Is it fast enough for trading systems?

The latency profile gives a program dedicated cores, locked memory, huge pages and its own network card, and in our measurements a capsule with it matched the bare host. See [[Latency Profile]] for the numbers and their limits.

## What does capsule not protect against?

Root on the host, above all: root can read a running capsule's memory and alter the host's own state. Also a wrong clock for `expires`, and a local log rewritten by whoever holds the host secret unless it is published or forwarded. The [README](https://github.com/efops/capsule#what-it-does-not-protect-against) lists every limit plainly.

## How do I report a security problem?

Privately, as the [security policy](https://github.com/efops/capsule/blob/main/SECURITY.md) describes. Please do not open a public issue.

## What licence is it under?

The Functional Source License 1.1 (FSL-1.1-ALv2), from version 0.14.0: free to use, change and pass on, except as a commercial product or service that substitutes for capsule. Each version becomes Apache 2.0 two years after its release. Versions up to 0.13.0 were released under Apache 2.0 and stay so.
