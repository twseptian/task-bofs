# BUILD - compile the BOF extensions from source

> **LAB USE ONLY** · Compiler: `x86_64-w64-mingw32-gcc` (mingw-w64, tested with GCC 16-win32).
> The shipped `.x64.o` files are prebuilt and verified; rebuilding is only needed when the
> source changes.

## 1. Prerequisites

```bash
sudo apt install gcc-mingw-w64-x86-64 binutils    # gcc + nm
x86_64-w64-mingw32-gcc --version                  # confirm
```

## 2. Source map

| Extension folder | Source | Build method |
|---|---|---|
| `taskenum/` | `source/taskenum.c` | `source/build.sh` (this repo) |
| `tasksuite/` | `source/taskhijack.c`, `source/taskrestore.c` | `source/build.sh` (this repo) |
| `getsystem/` | upstream `nukeratframework/armory`, `src/bof/CS-BOFs/get-system` | one gcc line (below) |
| `privkit/` | upstream `nukeratframework/armory`, `src/bof/PrivKit` | upstream `make_all.sh` (below) |

Headers used by the own-suite sources: `source/beacon.h` (CS BOF API) and
`source/bofutil.h` (helper set, includes `my_memzero` - see the `-fno-builtin` note).

## 3. Build the own suite (taskenum + tasksuite)

```bash
cd source
bash build.sh
```

Expected output ends with the self-audit:

```text
[*] audit: unresolved symbols must ONLY be Beacon* / __imp_*
[+] audit clean
```

The audit enforces two invariants per object file:

1. Unresolved symbols are only `Beacon*` / `__imp_*` (a CRT leak means the BOF fails to load).
2. The `go` entry point exists (Sliver's BOF entry).

Outputs land in the sibling `taskenum/` and `tasksuite/` folders, replacing the shipped
binaries.

## 4. Rebuild the upstream extensions (getsystem + privkit)

```bash
git clone https://github.com/nukeratframework/armory /tmp/armory
```

getsystem (single file; the flag silences an upstream STARTUPINFOA/STARTUPINFOW mismatch,
struct layout is identical):

```bash
cd /tmp/armory/src/bof/CS-BOFs/get-system
x86_64-w64-mingw32-gcc -c getsystem.c -o getsystem.x64.o -Os -Wno-error=incompatible-pointer-types
cp getsystem.x64.o <this-repo>/getsystem/
```

privkit (all ten checks):

```bash
cd /tmp/armory/src/bof/PrivKit
bash make_all.sh                  # outputs to PrivKit/<Name>/<Name>.x64.o
cp PrivKit/*/*.x64.o <this-repo>/privkit/
```

After copying, run the audit from section 3 on every replaced object:

```bash
for o in getsystem/*.x64.o privkit/*.x64.o; do
  nm "$o" | grep ' U ' | grep -vE 'Beacon|__imp_' && echo "CRT LEAK: $o" && exit 1
  nm "$o" | grep -q ' T go' || { echo "missing entry: $o"; exit 1; }
done && echo "audit clean"
```

## 5. Load test (sliver console)

`extensions load` is rejected while a beacon is selected - run it from the root prompt:

```text
sliver > exit                      # leave the beacon context if needed
sliver > extensions load /path/to/release-gh/taskenum
sliver > extensions load /path/to/release-gh/privkit
sliver > extensions load /path/to/release-gh/getsystem
sliver > use <beacon>
sliver > taskenum
sliver > priv-uacstatus
sliver > bof-getsystem             # fails on standard users - expected (control test)
```

Note: `bof-getsystem` is intentionally named so it does not collide with Sliver's built-in
`getsystem`.

## 6. Flag notes (live lessons)

- `-fno-builtin` is mandatory: with GCC `-O2` alone, strlen-style loops are rewritten into
  CRT calls. This happened live once - `U strlen` leaked into `taskhijack.o` and the BOF
  refused to load until the flag was added. `bofutil.h` ships `my_memzero` for the same
  reason (`ZeroMemory` expands to `memset` under some headers).
- `-DBOF` selects the BOF code paths in `beacon.h` / `bofutil.h`.
- Keep `-O2`; the sources assume it (result tables and buffer sizes were tuned under it).

## 7. Shipped binaries

Every `.x64.o` in this folder was built with this exact toolchain and verified before
release: the object files are byte-identical to the repository copies and to the
`nukesuite/` builds recorded in the research folder (`thirdparty/nukesuite/`). If your
rebuild differs byte-wise from a shipped object, that is normal (compiler version
differences); what matters is that the audit in section 3 passes and the load test
succeeds.

## 8. Build the arsenal suite (Rust, from memN0ps/armory-rs)

Prerequisites: rustup, plus the pinned toolchain (the armory-rs tree carries
`rust-toolchain.toml` = nightly-2025-01-25 with rust-src), and `boflink`
installed with a toolchain of 1.91+ (run the install from outside the armory
tree so the pin does not apply):

```bash
rustup toolchain install nightly-2025-01-25 --profile minimal --component rust-src
rustup target add x86_64-pc-windows-gnu --toolchain nightly-2025-01-25
cd /tmp && cargo +stable install --git https://github.com/MEhrn00/boflink boflink --locked
```

The workspace also expects the `rustbof/` crate beside it (not committed upstream):

```bash
git clone https://github.com/joaoviictorti/rustbof <armory-root>/rustbof
cd <armory-root>
cargo fetch                                            # prime the registry cache
# offline build-std also needs the sysroot library deps cached, with the
# pinned toolchain (missing this step fails the build at panic_abort):
cd ~/.rustup/toolchains/nightly-2025-01-25-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library
rustup run nightly-2025-01-25 cargo fetch
cd <armory-root>
cargo run --manifest-path xtask/Cargo.toml --release -- build-all
```

Each BOF lands at `bofs/<cat>/<name>/out/<name>.x64.o`. Copy the twelve release
objects into `arsenal/`, run the `nm` audit (section 4), and keep
`extension.json` pointing at the flat `/name.x64.o` paths.

