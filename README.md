# task-bofs - Sliver BOF Extension Suite (release-validated)

The subset of the task-bofs suite that has been **executed and verified on live beacons** (Windows 10 workstation + Windows Server 2022), packaged for distribution. Full test results: [RELEASE-NOTES-v1.0.md](RELEASE-NOTES-v1.0.md). Related package: [tasksuite/](tasksuite/) (taskhijack/taskrestore - built, full live matrix pending).

**Version:** 1.0.0 · **Author:** twseptian · **Target:** Windows x64, Sliver 1.7.x+

> For use only on systems you are authorized to test.

## Packages

| Folder | Extension | Commands | Live status |
|---|---|---|---|
| `taskenum/` | taskenum | `taskenum`, `taskenum -full 1` | ✅ live on 2 hosts, both modes |
| `privkit/` | 10 × `priv-*` + `priv-enable` | privesc checks (AlwaysInstallElevated, autologon, credman, PATH-hijack, autorun, modifiable services, PS history, token privileges, UAC status, unquoted service paths) + enumerate/enable all token privileges | ✅ checks live on 2 hosts; priv-enable live on the SYSTEM session (Dec 8) |
| `getsystem/` | `bof-getsystem` | Control test: winlogon token duplication | designed to FAIL for standard users (requires SeDebug) - proves host hardening |
| `tasksuite/` | `taskhijack` + `taskrestore` | hijack a scheduled task (XML backup, action swap) and restore it | built, full live matrix pending |
| `arsenal/` | 12 Rust BOFs ported from [armory-rs](https://github.com/memN0ps/armory-rs) | host situational awareness: Entra join info, logon sessions (UPN), DPAPI system keys, Credential Manager, credential files, autologon, EDR/AV driver signatures, ASR status, Defender exclusions, AppLocker, local sessions, certificate stores | ✅ live 12/12 on Dec 8 (see arsenal/README.md) |
| `source/` | C sources + build script | taskenum/tasksuite sources, `beacon.h`, `bofutil.h`, `build.sh` | sources for the table above |

## Install

```
sliver > extensions load /path/to/release-validated/taskenum
sliver > extensions load /path/to/release-validated/privkit
sliver > extensions load /path/to/release-validated/getsystem
sliver > extensions load /path/to/release-gh/arsenal
```

`extensions load` is rejected while a beacon is selected - load first, then `use <beacon>`.

## Usage

```
taskenum                 # detail blocks for user-owned tasks (elevation targets)
taskenum -full 1         # compact table of all tasks, candidates flagged '>>>'

priv-uacstatus           # UAC config + current integrity level
priv-tokenprivs          # token privileges (SeDebug/SeImpersonate presence = what you can do next)
priv-alwaysinstall       # AlwaysInstallElevated check
priv-svcmod / priv-unquotedsvc / priv-hijackable / priv-autorun / priv-credman / priv-autologon / priv-pshist

bof-getsystem            # control test: fails on standard users (expected), succeeds on elevated admin beacons
```

## Reading the results

- `priv-tokenprivs` is the decision point: **SeDebug enabled** → LSASS dump tools work; **SeImpersonate enabled** → potato-family SYSTEM escalation works; **SeLoadDriver present** → BYOVD becomes possible (on-demand enable).
- `taskenum` candidates (user SID suffix in task name) are tasks owned by the current account - modifiable and runnable by that same principal. On hosts where candidates exist, the related taskhijack/taskrestore package applies.
- `bof-getsystem` failing on a standard-user beacon is the expected, correct result - it demonstrates that host hardening holds.

## Build

All `.o` files are prebuilt (mingw-w64 for the C suite, Rust nightly 2025-01-25 + boflink for `arsenal/`; CS beacon convention: `MODULE$Function` imports, `go` entry). Rebuild instructions: see [BUILD.md](BUILD.md).

## Notes

- `bof-getsystem` command name intentionally differs from Sliver's built-in `getsystem` to avoid a load conflict.
- Standard-user beacons: every privesc check is expected to report closed paths on a hardened host - that result is the finding, not a failure.
