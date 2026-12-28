# This fork

`roby` is an upstream release tag plus the commits below. It is rebased onto each upstream
release, and a commit upstream has taken drops out then.

Base: `v6.4.0`.

| Commit subject                                        | Kind      | Upstream        | Status  |
| ----------------------------------------------------- | --------- | --------------- | ------- |
| fix: write one InfluxDB point per field               | bug fix   | proposed (#518) | carried |
| refactor: move the InfluxDB field write into a helper | bug fix   | proposed (#518) | carried |
| Fork: image, CI on `roby` and this ledger             | fork-only | never           | kept    |

## Image

A push to `roby` runs upstream's `build` workflow and publishes
`ghcr.io/robertobasile84/peanut:sha-<commit>` (and the moving `:roby`), amd64 only. The two run
side by side: deploy a `sha-` tag only when `build` is green for that commit.

The final stage uses `node:26-slim` as user `node`, because upstream's `dhi.io/node:26` needs a
Docker login.
