# clfs-lpe v1.0 - CVE-2023-28252 CLFS LPE PoC (mingw port)

> **LAB USE ONLY** - for systems you are authorized to test. The build is unpatched-target
> research tooling: the vulnerability was fixed by Microsoft on **2023-04-11**.

A static mingw-w64 port of the public [fortra/CVE-2023-28252](https://github.com/fortra/CVE-2023-28252)
PoC. The CLFS driver exploit performs pool grooming (CLFS objects + named pipes), triggers
the malformed BLF bug in `clfs.sys`, and swaps the calling process token (EPROCESS offset
1208 = 0x4B8 on Server 2022 build 20348). Proof model: on success the process spawns
**notepad.exe running as SYSTEM** (visible in Task Manager).

## Why a standard user works

The exploit needs no elevation to run - elevation is its OUTPUT. It was validated twice on
Windows Server 2022 (build 10.0.20348.587, zero hotfixes) from a standard-user context.

## Files

| File | Purpose |
|---|---|
| `clfs_eop.exe` | static PE32+ x64 exploit (proof payload: spawns notepad.exe as SYSTEM) |
| `run_clfs_notepad.bat` | wrapper with the proven invocation (`1208 1`) |

## Usage

Copy both files to a writable folder on the target (e.g. `C:\Users\Public\`), then:

```cmd
run_clfs_notepad.bat
```

or directly:

```cmd
clfs_eop.exe 1208 1
```

Arguments: `offset` (EPROCESS Token offset; 1208 for Server 2022 20348), `flag` (trigger
flag; 1 = the proven invocation).

## Verification

1. Task Manager → Details → `notepad.exe` → **User name = SYSTEM**.
2. Or: `Get-Process notepad` from an elevated shell for confirmation.

The exploit prints a long progress stream (pool spray, BLF crafting, trigger, token
addresses). A clean run ends after the swap; failures print `[!]` lines - the process
exits instead of crashing the OS in the tested environment.

## Safety model

- Standalone process: a failed or crashing trigger kills the exploit process only - any
  beacon or tooling on the host is untouched.
- The behavioral-detection surface is the kernel-exploit preparation pattern (CLFS load,
  BLF crafting in Public, pipe/handle storm). On hosts with an active behavioral engine
  and prior reputation, the verdict may land before the swap - see the field notes in
  the research workspace.

## Requirements

- Windows Server 2022 build 20348 **without** the 2023-04-11 (or later) cumulative update.
- Standard user context is sufficient; writable folder for the `.blf` working files
  (defaults to `C:\Users\Public\`).
