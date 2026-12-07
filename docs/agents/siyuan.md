---
title: "SiYuan Integration (samples-20260717)"
description: "Integration contract for the samples-20260717 Siyuan notebook and API access."
tableOfContents:
    minHeadingLevel: 2
    maxHeadingLevel: 3
type: guide
tags: [guide, agents, siyuan, integration]
created: 2026-07-19
updated: 2026-12-07
---

# SiYuan Integration (samples-20260717)

## 1. Notebook

`samples-20260717` (ID `20260719071714-xyhlut0`) is one of five notebooks in
the SiYuan.app desktop workspace. Since 2026-12-07 SiYuan.app is the only
SiYuan runtime; the `siyuan-workspaces` container is stopped and kept as a
rollback source.

## 2. Endpoint

- Loopback (preferred for agents): `http://127.0.0.1:6806`
- Named HTTPS (Caddy-fronted): `https://siyuan-workspaces.stands-macbook-pro.local`
- Health: `GET /api/system/version` → `{"code":0,"data":"3.x.x"}`
- Auth header: `Authorization: Token ${SIYUAN_API_TOKEN}`

Port 6806 is the SiYuan.app kernel's fixed-port proxy. It exists only while
the app is open. With the app closed nothing listens there and the named
route answers `503 siyuan desktop inactive`.

## 3. Access path

Direct HTTP JSON. SiYuan exposes a kernel API at `/api/...` (e.g.
`/api/notebook/lsNotebooks`, `/api/filetree/createDocWithMd`, and
`/api/query/sql` for SQL-style block queries: the body takes a `stmt` field,
and the kernel returns at most 64 rows unless the statement carries a
`LIMIT`). No SiYuan MCP server is wired here.

direnv (`.envrc`) inherits `SIYUAN_API_TOKEN` from the home workspace through
`source_up` and exports `SIYUAN_API_URL`, `SIYUAN_NAMED_URL`,
`SIYUAN_HEALTH_URL`, `SIYUAN_WORKSPACE_ID`, `SIYUAN_NOTEBOOK_ID` (this
notebook's id) and `SIYUAN_NOTEBOOK_NAME`.

## 4. One workspace, one admin token — read this before any write

SiYuan.app hosts five notebooks in one workspace: `home`,
`samples-20260717`, `pgaak`, `chinook-laravel` and `control-plane`. The
single API token is admin over all five (upstream SiYuan has no per-notebook
token scoping).

Discipline-based isolation within this workspace:

1. **Touch ONLY the `samples-20260717` notebook.** Never read or write
   `home`, `pgaak`, `chinook-laravel`, `control-plane` or any other notebook
   here. The token alone does not authorize it.
2. `home` belongs to the home workspace. Besides its own notes it holds
   generated documents of the home-vault projection; neither is yours to
   change.
3. `control-plane` has one writer, the Hub & Spoke Control Plane. No agent
   writes to it by hand.
4. AGENTS.md repeats this guardrail at the project header.

If a write lands in the wrong notebook, undo it via the SiYuan UI before
continuing.

## 5. When to use

- Samples application design notes (Chinook / Northwind / Pagila sample
  products, cross-product shared capabilities), research dumps,
  reference material that belongs in a PKM rather than git.
- Long-form context that is too large or unstructured for a SAGE memory.

## 6. When not to use

- Tasks / issues → bd (beads). See [`issue-tracker.md`](issue-tracker.md).
- Governed agent memory / citable substrate refs → SAGE. See
  [`sage.md`](sage.md).
- Domain glossary → [`../../CONTEXT.md`](../../CONTEXT.md).
- Secrets, credentials, bearer tokens → Infisical (never SiYuan).

## 7. Fail closed

If `SIYUAN_API_TOKEN` is unset, do not attempt writes. A 401 from the API
means the token is wrong or unset — reload direnv. A connection refused on
port 6806 means SiYuan.app is closed: report that and stop. Do not start a
container to work around it.

## 8. Verification

```bash
curl -s -X POST -H "Authorization: Token ${SIYUAN_API_TOKEN}" \
  "${SIYUAN_API_URL}/api/notebook/lsNotebooks" \
  | grep -q '"name":"samples-20260717"' && echo OK || echo FAIL
```

## 9. References

- Infra deployment guide: `~/docs/20-operations/2015-infra/201516-siyuan-guide.html`
- Infra repo: `~/infra/siyuan`; the cutover record is `~/infra/siyuan/desktop/README.md`
- Plan: `~/docs/superpowers/plans/2026-07-20-siyuan-workspaces-container.md`
  (history: how the container stack was built; both containers are stopped
  since 2026-12-07)
