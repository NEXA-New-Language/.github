# NEXA-New-Language/.github

This repository is the home of the NEXA organization on GitHub.

- `profile/README.md` — the organization profile README, shown on https://github.com/NEXA-New-Language. It is the front door to the ecosystem: what NEXA is, every project, and where to download everything.
- `.github/workflows/ecosystem-release.yml` — the centralized build. Run it manually from the Actions tab with a version (e.g. `2.0.0`) and it publishes one `ecosystem-v<version>` release here containing the ilico compiler for all five targets (taken from the nexa repo's own release, not rebuilt) plus Linux builds of NEXA Studio and Ncode.

Releases live at https://github.com/NEXA-New-Language/.github/releases.

## v1 limits (deliberate)

- Linux builds only for NEXA Studio and Ncode. Windows/macOS bundles for the two Tauri apps are a future step, not this one.
- The ilico (nexa repo) release for the same version must already exist before this workflow runs; the workflow fails clearly if it does not.
