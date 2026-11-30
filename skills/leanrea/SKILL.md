---
name: leanrea
description: Reverse engineer shipped software with plain local CLI tools, no MCP. ELF/PE/Mach-O, Electron/JS bundles, Go/Rust/.NET/WASM binaries, APKs, SQLite, pcaps, firmware, websites. Use to explain how a feature works, extract versions/deps, compare builds, or rebuild a feature.
---

# leanrea: fast path (Linux)

Adapted from github.com/aicodeking/leanrea@09ba4aa (MIT, (c) AICodeKing) for this Void box.

## Rules
- Work on a copy (`cp --reflink=auto`) in `D=${TMPDIR:-/tmp}/re/<name>`, or the session scratchpad. Reuse an extraction if one exists. Delete it when done.
- Targets are untrusted: never run them or a tool from inside the extraction; pass paths as arguments.
- Route by `file -b T` first. Cheapest inventory next. Only then decompile or read code.
- `rg -uu` on extracted trees (bundlers hide code in `.webpack/`, `.vite/`). No `rg`: `grep -rnaE`.
- Never `cat` a big or minified file. Slice: `rg -o '.{0,200}NEEDLE.{0,200}' F | head`. Dump disassembly once to a file, then grep it.
- Batch independent probes into one shell call with `;` and `echo '--- name'`. Cap every output.
- Mark each claim **seen** (file:offset, symbol, string) or **inferred**. Not found is **unknown**, not "absent". Static reading is not observed execution.
- Aim for 2–4 tool calls: batched recon, one or two slices, answer. Do not re-verify what you saw.

## First move: paste and run
Native (ELF):
```sh
T=./bin; D=${TMPDIR:-/tmp}/re/$(basename $T); mkdir -p $D; file -b $T; echo '--- DYN'; readelf -dW $T | grep -E 'NEEDED|RPATH|RUNPATH|SONAME'; echo '--- EXPORTS'; nm -DC --defined-only $T | head -100; echo '--- IMPORTS'; nm -DC -u $T | awk '{print $NF}' | head -150 | tr '\n' ' '; echo; echo '--- STRINGS'; strings -a -n 8 $T | grep -v '^[_.$]' | head -250; objdump -d -C -M intel --no-show-raw-insn $T > $D/dis.txt; echo '--- FUNCS'; grep -E '^[0-9a-f]+ <' $D/dis.txt | grep -v '@plt' | head -100
```
One function: `awk '/^[0-9a-f]+ <NAME.*>:$/{p=1} p&&/^$/{exit} p' $D/dis.txt | grep -E 'call|cmp|test|j[a-z]+ |#'`.

Stripped (no FUNCS): go from a string to its user. `readelf -p .rodata $T | grep NEEDLE` gives the offset; add the `.rodata` address (`readelf -SW`); `grep -n '# <hex> ' $D/dis.txt`; read upward to the `endbr64`/`push rbp`. Still stuck: `gdb -batch -ex 'info files' -ex 'x/40i 0xADDR' $T`.

Electron:
```sh
A=./app.asar; X=${TMPDIR:-/tmp}/re/asar; rm -rf $X; pnpm dlx @electron/asar extract $A $X && jq '{name,version,main}' $X/package.json; find $X -path '*/node_modules' -prune -o -type f \( -name '*.js' -o -name '*.node' \) -print | head -60; ls $A.unpacked/node_modules 2>/dev/null; rg -uu -l --glob '!node_modules' 'exposeInMainWorld' $X
```
AppImage first: `unsquashfs -o <offset> -d X a.AppImage` (do not run it to extract).

Go: `go version -m T` alone usually answers.

## Router
| Target (detect) | Fastest path |
|---|---|
| Electron (`resources/app.asar`) | Extract as above. IPC surface: `rg -uu -n -o '.{0,120}(ipcMain\.(handle|on|once)|ipcRenderer\.(invoke|send|on)|contextBridge\.exposeIn|webPreferences|preload:|nodeIntegration|contextIsolation|sandbox|\.node\b).{0,160}' X --glob '!node_modules'`. Wrappers hide channels, so also `rg -uu -o '"[a-z]+:[a-z0-9:-]+"' X/<main> \| sort -u`. |
| Web bundle / minified JS | Find `sourceMappingURL`; if the map has `sourcesContent`, dump it with `jq`. Webpack: grep module ids, slice around hits. Pretty: `pnpm dlx prettier --parser babel F > F.pretty.js`. |
| ELF / PE | `readelf -hlSW`, `readelf -dW`, `nm -D`, `objdump -d -M intel`. PE: `objdump -x`. Pseudocode only if needed: `r2 -qc 'aaa; pdc @ sym.X' T` or Ghidra headless. |
| Go (`.go.buildinfo`) | `go version -m T`: toolchain, mod, deps, build flags. Symbols survive stripping: `go tool nm T \| grep main\.`. |
| Rust | Deps: `cargo audit bin T`, or zlib-inflate section `.dep-v0`. Compiler: `strings -a T \| grep -oE '/rustc/[0-9a-f]{40}' \| sort -u`. Crates: `strings -a T \| grep -oE '[a-z0-9_-]+-[0-9]+\.[0-9]+\.[0-9]+/src' \| sort -u`. |
| Python (PyInstaller, `.pyc`) | `pyinstxtractor`, then `pycdc`. Zipapps: `unzip -l`. |
| .NET (`file`: Mono/.Net) | `ilspycmd -p -o X T.dll`, then `rg`; P/Invoke: `rg DllImport X`. NativeAOT/IL2CPP: native rows. |
| Android APK | `jadx -d X --show-bad-code a.apk`, then `rg`. Manifest only: `apktool d --no-src -o X a.apk`. Quick: `unzip -l`. `libflutter.so`: Flutter (`blutter`); `libhermes.so`: React Native. |
| Hermes / bytenode | Hermes magic `c6 1f bc 03`: `hbc-decompiler`. `.jsc` bytenode cannot be decompiled: strings and runtime hooks. |
| Mach-O / IPA | `llvm-objdump --macho -d`, `llvm-nm`, `llvm-otool -L`, `strings -a`. |
| WASM | `wasm-objdump -x`, `wasm2wat`, `wasm-decompile` (wabt). |
| SQLite | Copy db plus `-wal`. `sqlite3 'file:C?mode=ro' '.schema'`, then `SELECT * ... LIMIT 20`. |
| pcap / HAR | `tshark -r C -q -z conv,tcp`. HAR: `jq -r '.log.entries[].request \| .method+" "+.url'`. |
| Firmware | `binwalk -e F` or `unblob -e X F`, then route each binary through this table. |
| Website | `curl -sL URL`, fetch the script srcs, slice. Runtime: `agent-browser` network log. |
| Running process | `/proc/PID/{maps,fd,cmdline}`, `ss -tnp`, `strace -f -p PID`, `gdb -p PID`. Android: `adb logcat`, `frida -U -f pkg -l hook.js`. Ask before attaching to anything that matters. |

## Speed patterns
- Imports, exports and strings often answer "what does it do" with no disassembly.
- JS: go from the native boundary inward: native call, caller class, IPC registration, renderer/preload.
- Comparing versions: diff inventories (`nm`, module list, `go version -m`) before code.
- Rebuilding: minimal reimplementation, then same inputs and outputs against the original.

## Missing tools
Use the fallback first. Install only if the user allows it: `sudo xbps-install ripgrep jadx Apktool radare2`; others (binwalk, wabt, tshark, strace, ghidra, llvm) check `xbps-query -Rs <name>`.
