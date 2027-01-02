# SiafuDB Docs

> The Mintlify documentation site for SiafuDB — the embedded graph database
> for devices, browsers, and the edge.

[![Lint](https://github.com/siafuDB/docs/actions/workflows/lint.yml/badge.svg)](https://github.com/siafuDB/docs/actions/workflows/lint.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Mintlify](https://img.shields.io/badge/Mintlify-docs-BF5A36?style=flat-square)
![Pages](https://img.shields.io/badge/pages-30_MDX-BF5A36?style=flat-square)

**Live:** [siafudb.org](https://siafudb.org) | **Engine:** [`siafuDB/siafudb`](https://github.com/siafuDB/siafudb) | **Dev port:** 11300

---

This repo holds the docs site only. The database engine itself — the Rust
crates, the sync protocol implementation, the build — lives in
[`siafuDB/siafudb`](https://github.com/siafuDB/siafudb).

---

## The system

**AI is the brain. SiafuDB is the memory. NTL is the nervous system.**

| Component           | Role                                         | Repo                                                                                           |
| ------------------- | -------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| AI Agents           | The brain — reason, decide, learn            | Application layer                                                                              |
| SiafuDB             | The memory — hold context everywhere         | [`siafuDB/siafudb`](https://github.com/siafuDB/siafudb)                                        |
| Graph Sync Protocol | Memory coherence — keep fragments consistent | [`siafuDB/siafudb`](https://github.com/siafuDB/siafudb) (in `siafudb-sync`, coupled to the DB) |
| NTL                 | The nervous system — neural signal transfer  | [`siafuDB/ntl`](https://github.com/siafuDB/ntl)                                                |

This site documents SiafuDB and the Graph Sync Protocol. NTL has its own repo
and its own docs at [openntl.org](https://openntl.org) (`http://localhost:11200`
in dev).

---

## Structure

The Mintlify manifest is `docs.json`. Four tabs:

- **Documentation** — narrative: Introduction, Core Concepts, Guides, Sync, Governance.
- **Specification** — normative wire-format and transport contracts.
- **API Reference** — Rust crate surface.
- **Research** — the research documents that back the architecture.

Page-level content sits in `introduction.mdx`, `why-siafudb.mdx`,
`architecture.mdx`, `concepts/*.mdx`, `guides/*.mdx`, `sync/*.mdx`,
`spec/*.mdx`, `api-reference/*.mdx`, `governance/*.mdx`, and
`research/*.mdx`.

`research/` and `governance/` also carry a handful of `.md` working drafts
(manifesto, path-forward, decision log addenda) that haven't been curated
into `.mdx` pages yet — they aren't linked from `docs.json` navigation.

---

## Research documents

The core research documents that seeded the architecture live under
[`research/`](./research/):

1. [01 — Architecture](./research/01-architecture.mdx) — Read this first.
2. [02 — Graph Sync Protocol](./research/02-graph-sync-protocol.mdx)
3. [03 — Decision Log](./research/03-decision-log.mdx)
4. [04 — First Steps](./research/04-first-steps.mdx)

---

## Run locally

This site runs on [Mintlify](https://mintlify.com). The dev server is pinned
to port **11300** so it can coexist with the NTL docs site (pinned to port
**11200**).

```bash
npm install            # once — installs the pinned Mintlify CLI and Vite+
npm run dev            # http://localhost:11300
```

`npm run build` runs `mint validate` (strict: warnings fail it), and
`npm run broken-links` checks links. `npm run check` is `vp check`: the
org's Vite+ format, lint and type check, which CI runs as `vite-plus / check`.

## Publishing changes

Install the Mintlify GitHub app from your
[dashboard](https://dashboard.mintlify.com/settings/organization/github-app)
to propagate changes from this repo to the deployment. Changes deploy to
production automatically after pushing to the default branch.

## Contributing

See
[CONTRIBUTING.md](https://github.com/siafuDB/docs/blob/main/CONTRIBUTING.md)
for how to propose changes.

## Licence and governance

The [`LICENSE`](LICENSE) file in this repo is **MIT, © 2023 Mintlify** — it
arrived with the Mintlify starter and has not been replaced. That is what
the repository actually carries today, so that is what this README says.
The engine itself, in [`siafuDB/siafudb`](https://github.com/siafuDB/siafudb),
is Apache 2.0. Aligning the docs licence with the engine's is an open task,
not something this README should pre-announce.

SiafuDB is governed by the Bundu Foundation (Zimbabwean Company Limited by
Guarantee) and operated by [Nyuchi](https://nyuchi.com).

© Bundu Foundation, operated by Nyuchi Africa (Pvt) Ltd.
