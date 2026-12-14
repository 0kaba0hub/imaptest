# yarilo-patches branch

This file lives **only on the `yarilo-patches` branch** of the
[0kaba0hub/imaptest](https://github.com/0kaba0hub/imaptest) fork. The `main`
branch mirrors [dovecot/imaptest](https://github.com/dovecot/imaptest)
verbatim and must never carry downstream changes.

## Why this fork exists

yarilo's stand loads its IMAP servers with imaptest. With `compress=N` the
upstream client drops planned commands while COMPRESS is pending, so a
compressed session never opens a folder and part of the sessions stop for
good (docs-internal#435). The stand needs a client that runs the whole
profile over a compressed session.

The patches here are carried for yarilo only; none is proposed upstream.

| Patch | What it changes | Upstream PR |
|:---|:---|:---|
| COMPRESS keeps the plan | `imap_client_plan_send_next_cmd()` checks `compress_enabling` before it takes the first state off the plan, so the state waits for the compressed stream instead of being dropped | none |
| A refused COMPRESS goes on | after a NO or BAD to COMPRESS, `imap_client_input_tagged()` sends the commands held back while it was pending, as the OK path does once compression is on; before, nothing sent them and the session stopped (docs-internal#439) | none |

## What else is on this branch

- `.github/workflows/sync-upstream.yml`: fast-forwards `main` to upstream
  daily, rebases this branch onto it, and opens an `upstream-conflict` issue on
  a conflict. No upstream PR is watched: none exists.
- `.github/workflows/image.yml` and `docker/Dockerfile`: imaptest from this
  branch on `alpine:3.25`, linked against the Dovecot libraries at a pinned
  commit, pushed to `ghcr.io/0kaba0hub/imaptest` as `pr-<sha>` for a pull
  request, `yarilo-<sha>` for a push to this branch and `manual-<sha>` for a
  manual run. The stand takes it by digest.
- Upstream's two workflows are removed; the root `Dockerfile`, which fetches
  upstream's nightly binary, is left as upstream has it.
