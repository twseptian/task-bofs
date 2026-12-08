# Release notes - BOF extension suite v1.0 (release-validated)

**Tag:** `bof-extensions-v1.0` · **Date:** Dec 1, 2026 · **Repo:** private (see sc-release RELEASE.md for the shared process)

## Contents

| Extension | Version | Commands | Purpose |
|---|---|---|---|
| `taskenum` | 1.0.0 | `taskenum` (`-full 1` for all) | list scheduled tasks, flag user-owned (SID-suffixed) ones |
| `privkit` | 1.0.0 | `priv-alwaysinstall`, `priv-autologon`, `priv-credman`, `priv-hijackable`, `priv-autorun`, `priv-svcmod`, `priv-pshist`, `priv-tokenprivs`, `priv-uacstatus`, `priv-unquotedsvc` | privesc opportunity checks (BOF, read-oriented) |
| `getsystem-bof` | 1.0.0 | `bof-getsystem` | winlogon token duplication - CONTROL TEST: designed to fail for standard users (proves host hardening, not an elevation tool) |

## Validation status (see ../VALIDATION.md)

- Live across **three hosts**: MALDEV01 (Win10), Server 2022 elevated/filtered beacons,
  and the fresh supply-chain target (dev01, WIN-14755F165NF, Dec 1 2026 - full 12-command
  battery, all checks returned; `bof-getsystem` failed as designed from Medium integrity).
- Builds: x64 BOFs (mingw), manifests JSON-validated, `.o` prebuilt from audited sources.

## Install

```
sliver console:  extensions load <unzipped-folder>
```
Extensions register per client session - load and run in the same session.

## Assets

- `taskenum-1.0.0.zip`, `privkit-1.0.0.zip`, `getsystem-bof-1.0.0.zip`
  (each: `extension.json` + prebuilt `.x64.o`)

## LAB USE ONLY - private repo release

## arsenal - Rust BOF suite (ported from memN0ps/armory-rs)

| Command | Reports |
|---|---|
| `aadjoininfo` | Entra ID join info (NetGetAadJoinInformation) |
| `get_session_info` | logon session: user, UPN, logon type, logon server |
| `get_dpapi_system` | DPAPI system keys from LSA secrets (SYSTEM required) |
| `credman` | Credential Manager entries for the current session |
| `credentialfiles` | presence/size of dev, cloud, CI/CD and SSH credential files |
| `autologon` | Winlogon AutoAdminLogon values (plaintext creds if present) |
| `driversigs` | kernel driver services matched against EDR/AV vendors |
| `asrstatus` | Attack Surface Reduction rules and exclusions |
| `defenderexclusions` | Defender path/process/extension/IP exclusions (registry state) |
| `applocker` | AppLocker service state and policy mode per collection |
| `enumlocalsessions` | active/disconnected local sessions (WTS) |
| `certenum` | personal certificate stores (user + machine) |

Live validation (Dec 8, 2026, Server 2022 standard-user beacon): all 12 executed cleanly.
Host profile: Defender real-time on (4 drivers), no AppLocker/ASR/autologon, empty
credential surface, workgroup host (not Entra-joined). SYSTEM-gated commands
(`get_dpapi_system`) correctly denied for the standard user (0xC0000022).

