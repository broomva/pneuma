# Pneuma: agent primer

A Rust workspace for the intent stream of the Multimodal Intent Language: the directive contract, the
parser, the binder, the router and the bridges to executors. `README.md` has the table of crates.

This file stands alone. Codex and Antigravity load no primer from the folders above this
repository, so nothing here relies on one. `CLAUDE.md` holds `@AGENTS.md`: edit this file only.

## Before a change

- The checks are the `cargo` steps of `.github/workflows/ci.yml`: run each of them before a commit. That file is the list, and this primer does not repeat it. On Linux the build needs `libasound2-dev`.
- The workspace depends by path on `sensorium-context` in a checkout of `broomva/sensorium` beside this one (`../sensorium`). Without that sibling folder nothing builds.
- Branch off `main` before the first edit. A change lands through a pull request on `broomva/pneuma`; do not push to `main`.

## What the files here do not say

- `README.md` links to `MIL-PROJECT.md` two folders up. That file is not part of this repository, so the link resolves only inside the owner's workspace.
- Before this primer was added, the last commit was from 2026-05-12 (`ebbacb0`). Confirm that the ticket wants work here before starting.

## Boundaries

- This repository is public. Keep credentials, client or personal data, and text from a private repository out of its files, commit messages and pull requests.
- Owner: Broomva. Work is tracked as a ticket in the Broomva team in Linear; name the ticket in the branch and in the pull request.
