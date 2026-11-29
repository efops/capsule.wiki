# capsule

A runtime that runs nothing unless it is sealed, trusted and allowed.

A capsule is a plain directory: a manifest, a root filesystem and a signature over both. `capsule run` checks the signature against keys the host trusts, checks the conditions sealed into the manifest, and only then starts the program in a kernel sandbox. There is no daemon, no image format and no registry: `capsule run` is the capsule's parent process, and everything else is files.

## Start here

| Page | What it covers |
|---|---|
| [[Installation]] | Getting capsule onto a Linux host in two commands |
| [[Quick Start]] | Your first capsule: make a key, seal, run |
| [[Supported Systems]] | Distributions it is tested on, and what each needs |
| [[Concepts]] | The words capsule uses: seal, trust, ledger, mesh, cell, order, tissue |
| [[Latency Profile]] | Dedicated cores, huge pages and kernel bypass, with measurements |
| [[FAQ]] | Common questions |

## The full documentation

The wiki is the short way in. The complete, versioned documentation lives in the repository:

| Document | For |
|---|---|
| [Guide](https://github.com/efops/capsule/blob/main/docs/GUIDE.md) | Learning capsule step by step, from the first run to a fleet |
| [Install](https://github.com/efops/capsule/blob/main/docs/INSTALL.md) | Requirements, installing, upgrading, removing |
| [Command reference](https://github.com/efops/capsule/blob/main/docs/CLI.md) | Every command and option |
| [README](https://github.com/efops/capsule#readme) | The design reference |
| [Changelog](https://github.com/efops/capsule/blob/main/CHANGELOG.md) | What each release added, fixed, and still cannot do |
| [Examples](https://github.com/efops/capsule/tree/main/examples) | Python and Java applications to build and run |

## Getting help

- Questions and ideas: [Discussions](https://github.com/efops/capsule/discussions)
- Bugs and feature requests: [Issues](https://github.com/efops/capsule/issues)
- Security problems: see the [security policy](https://github.com/efops/capsule/blob/main/SECURITY.md); please do not open a public issue
