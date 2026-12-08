# Release notes — BOF extension suite v1.0 (release-validated)

**Tag:** `bof-extensions-v1.0` · **Date:** Dec 1, 2026 · **Repo:** private (see sc-release RELEASE.md for the shared process)

## Contents

| Extension | Version | Commands | Purpose |
|---|---|---|---|
| `taskenum` | 1.0.0 | `taskenum` (`-full 1` for all) | list scheduled tasks, flag user-owned (SID-suffixed) ones |
| `privkit` | 1.0.0 | `priv-alwaysinstall`, `priv-autologon`, `priv-credman`, `priv-hijackable`, `priv-autorun`, `priv-svcmod`, `priv-pshist`, `priv-tokenprivs`, `priv-uacstatus`, `priv-unquotedsvc` | privesc opportunity checks (BOF, read-oriented) |
| `getsystem-bof` | 1.0.0 | `bof-getsystem` | winlogon token duplication — CONTROL TEST: designed to fail for standard users (proves host hardening, not an elevation tool) |

## Validation status (see ../VALIDATION.md)

- Live across **three hosts**: MALDEV01 (Win10), Server 2022 elevated/filtered beacons,
  and the fresh supply-chain target (dev01, WIN-14755F165NF, Dec 1 2026 — full 12-command
  battery, all checks returned; `bof-getsystem` failed as designed from Medium integrity).
- Builds: x64 BOFs (mingw), manifests JSON-validated, `.o` prebuilt from audited sources.

## Install

```
sliver console:  extensions load <unzipped-folder>
```
Extensions register per client session — load and run in the same session.

## Assets

- `taskenum-1.0.0.zip`, `privkit-1.0.0.zip`, `getsystem-bof-1.0.0.zip`
  (each: `extension.json` + prebuilt `.x64.o`)

## LAB USE ONLY — private repo release
