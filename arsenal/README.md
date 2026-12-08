# arsenal - 12 Rust BOFs for host situational awareness (ported from armory-rs)

> Port of [memN0ps/armory-rs](https://github.com/memN0ps/armory-rs) (Rust BOFs, CS COFF
> convention) packaged for Sliver. Original author: memN0ps. Built with the pinned
> nightly toolchain + boflink; audited per object (entry `go`, no CRT symbols).
> **LAB USE ONLY** - read-oriented, no persistence or state changes.

## Commands

| Command | What it reports |
|---|---|
| `aadjoininfo` | Entra ID join info via NetGetAadJoinInformation (fails on non-joined hosts - the expected result there) |
| `get_session_info` | logon session: user, UPN, auth package, logon type, logon server, logon time |
| `get_dpapi_system` | DPAPI system keys from LSA secrets (`DPAPI_SYSTEM`, `G$BCKUPKEY_PREFERRED`) - **requires SYSTEM** |
| `credman` | Credential Manager entries for the current logon session (bounded blobs) |
| `credentialfiles` | presence + size of developer, cloud, CI/CD, package and SSH credential files (contents never read) |
| `autologon` | Winlogon AutoAdminLogon values (DefaultUserName/DefaultPassword if present) |
| `driversigs` | kernel driver services matched against EDR/AV vendor signatures |
| `asrstatus` | Attack Surface Reduction rules and exclusions (local + policy) |
| `defenderexclusions` | Defender path/process/extension/IP exclusions (registry state) |
| `applocker` | Application Identity service state + policy mode and rule count per collection |
| `enumlocalsessions` | active/disconnected local sessions via the WTS API |
| `certenum` | personal certificate stores (Current User + Local Machine): subject, issuer, EKU, private-key presence |

## Install

```text
sliver > exit                                   # load from the root prompt
sliver > extensions load /path/to/arsenal
sliver > use <beacon>
sliver > aadjoininfo
sliver > driversigs
```

All commands take no arguments.

## Live validation (Dec 8, 2026)

Server 2022 standard-user beacon, all 12 executed cleanly in one session. Host profile
produced by the batch: Defender real-time ON (4 driver signatures), no AppLocker, no ASR,
no autologon, empty cert stores and Credential Manager, workgroup host (not
Entra-joined). SYSTEM-gated commands (`get_dpapi_system`) report the expected access
denied from a standard-user beacon.

## Reading the results

- `driversigs` is the host-control map: which EDR/AV engines run and at what kernel
  layer (WdFilter = real-time file scanning).
- `get_dpapi_system` + `credman` + `credentialfiles` are the credential-surface triad.
- `aadjoininfo` pairs with the Entra PRT tooling: on an AAD-joined host it reports the
  tenant and join state; on a workgroup host it reports the absence.
