# Plutus VM Benchmark Results

**Date:** 2026-12-08

## Environment
```
date: 2026-12-08T17:13:42+00:00
kernel: Linux 6.18.57
cpu: AMD EPYC-Milan Processor
cores: 16
memory: 61Gi
cpu flags (selected): hypervisor sse4_2 avx avx2 bmi2 fma sha_ni
topology: Model name AMD EPYC-Milan Processor; Thread(s) per core 2; Core(s) per socket 8; Socket(s) 1; Hypervisor vendor KVM; Virtualization type full; NUMA node(s) 1
lscpu mhz: n/a
cpufreq: none (no cpufreq driver, for example a KVM guest)
thp: enabled madvise, defrag madvise
kernel cmdline: BOOT_IMAGE=(hd0,gpt2)//kernels/ipabfanvi3crlh1zf18ss5fzh6lk1glg-linux-6.18.57-bzImage init=/nix/store/1nhkfsbcc9qy7g29vp49w4kxybwmiap0-nixos-system-bench-runner-26.05.20261020.cd4ea8d/init transparent_hugepage=madvise root=fstab loglevel=4 lsm=landlock,yama,bpf
timers: bench-selfdestruct.timer systemd-tmpfiles-clean.timer
load avg at start: 0.79 0.30 0.11
docker: 29.9.1 (linux/amd64)
docker cpus: 16
docker memory: 62786 MiB
docker run flags: --rm --cap-add SYS_NICE --network none
lanes: 3 (lane0 2,3,4,5; lane1 6,7,8,9; lane2 10,11,12,13; idle cores 14,15)
parallel: yes (up to 3 VMs at once; haskell and the drift probe run alone on lane0)
harness: bb5fae69e36c80a8f0038b40586a7ff17bd4df00
vm order: haskell chrysalis scalus-cek julc-java scalus-jit scalus-js blaze-v8 chrysalis-aot llvm-uplc-jit aiken aiken-wasm uplc-turbo uplc-turbo-bc plutigo plutuz
bench_quick: 0
bench_scripts: <all> (89 of 89 scripts)
bench_loops: d3,eval,check
bench_timing: normal
bench_trace: 0
host cpus: 0,1,14,15
server qualification: pass, ratio 1.071, attempt 1 of 3, nbg1; rejected: none; haskell geo ratio 1.071 <= 1.15 vs ccx43 reference (harness b0d8a22, 2026-10-22): auction_1-1 1.02, coop-6 1.11, uniswap-1 1.08
image haskell: ghcr.io/lantr-io/pvb-haskell:c4e84b7bfd9a ghcr.io/lantr-io/pvb-haskell@sha256:f0ee37ea3f84063f50b3b0c07e4b184d9c4c72e8feb3fd112fc3bdc79220821e
noise haskell: load avg before 0.90 0.43 0.16, steal during run 0.00 % (0 of 1477756 ticks) lane0
image chrysalis: ghcr.io/lantr-io/pvb-chrysalis:e2b8b3ae047a ghcr.io/lantr-io/pvb-chrysalis@sha256:765e67d6392301a2b977cbc3ed5d3d1481132dfab5c7346294900c8127eb278d
image scalus-cek: ghcr.io/lantr-io/pvb-scalus-cek:89ca3ef36bf4 ghcr.io/lantr-io/pvb-scalus-cek@sha256:1827017841f7523e87f6ec9c60d8a83ca36eb6d352a178c781c517a13672693a
image julc-java: ghcr.io/lantr-io/pvb-julc-java:5d99bb6a10a8 ghcr.io/lantr-io/pvb-julc-java@sha256:681c5af463f8c54960935ae618b789ff4e54fcfe57db025775cbd5c75edadeaa
noise julc-java: load avg before 1.01 1.00 0.73, steal during run 0.00 % (0 of 13205344 ticks) lane2
image scalus-jit: ghcr.io/lantr-io/pvb-scalus-jit:b439bc95eeef ghcr.io/lantr-io/pvb-scalus-jit@sha256:eb816125bc33cec3e6cb8823ee9ddf2698ab02f4192cd1aa5846bb607676ba10
noise scalus-cek: load avg before 1.01 1.00 0.73, steal during run 0.00 % (0 of 13296626 ticks) lane1
image scalus-js: ghcr.io/lantr-io/pvb-scalus-js:8f55659bbe39 ghcr.io/lantr-io/pvb-scalus-js@sha256:59ba04d0cf9804d8804b1379fb14208d7070bbbf7316e210b40af797c18a2aa5
noise scalus-js: load avg before 3.44 3.29 3.24, steal during run 0.00 % (0 of 6461342 ticks) lane1
image blaze-v8: ghcr.io/lantr-io/pvb-blaze-v8:c743ca940f93 ghcr.io/lantr-io/pvb-blaze-v8@sha256:3ba639f3d830d8e94d4d89eb945f38fdd382a7503352ed5882e2eec7c2925b84
noise chrysalis: load avg before 1.01 1.00 0.73, steal during run 0.00 % (0 of 21654655 ticks) lane0
image chrysalis-aot: ghcr.io/lantr-io/pvb-chrysalis-aot:0b6b2579dcee ghcr.io/lantr-io/pvb-chrysalis-aot@sha256:5ddb9793c4e53f6b32bf6c3a8b9e6d4ade92efc0cc9bfedfd38634c76d5cbe4d
noise scalus-jit: load avg before 3.35 3.22 3.21, steal during run 0.00 % (0 of 8838675 ticks) lane2
image llvm-uplc-jit: ghcr.io/lantr-io/pvb-llvm-uplc-jit:4f3d33826b1d ghcr.io/lantr-io/pvb-llvm-uplc-jit@sha256:af55d767e44000db5ce5848545fe8f4833b0aac7b65dde84cdbbaa23cfc4b3ba
noise llvm-uplc-jit: load avg before 3.09 3.23 3.36, steal during run 0.00 % (0 of 3702570 ticks) lane2
image aiken: ghcr.io/lantr-io/pvb-aiken:553af555815c ghcr.io/lantr-io/pvb-aiken@sha256:b1328c3825f56f452b1f7de6b156b45729d56979ab8afb122e9223fad02a5660
noise blaze-v8: load avg before 3.62 3.50 3.53, steal during run 0.00 % (0 of 6188631 ticks) lane1
image aiken-wasm: ghcr.io/lantr-io/pvb-aiken-wasm:0770cbcc5dd3 ghcr.io/lantr-io/pvb-aiken-wasm@sha256:8251a1aae91e85e8add5850bff0be3ad6bab70c681f38e22b721b019a4ea86df
noise chrysalis-aot: load avg before 3.43 3.35 3.43, steal during run 0.00 % (0 of 5277299 ticks) lane0
image uplc-turbo: ghcr.io/lantr-io/pvb-uplc-turbo:c621f09f097e ghcr.io/lantr-io/pvb-uplc-turbo@sha256:83c2af47530f4dccd69d10ed4cbc16aaf05b0385b26b3e8126061f3e89befea4
noise aiken: load avg before 3.10 3.07 3.02, steal during run 0.00 % (0 of 2998113 ticks) lane2
image uplc-turbo-bc: ghcr.io/lantr-io/pvb-uplc-turbo-bc:04b6cc170f17 ghcr.io/lantr-io/pvb-uplc-turbo-bc@sha256:97678a9fa315fd3b9c935237f85ac0dbf551d6a1b3b8f4f7cfaad876448e6133
noise aiken-wasm: load avg before 3.01 3.04 3.01, steal during run 0.00 % (0 of 3038122 ticks) lane1
image plutigo: ghcr.io/lantr-io/pvb-plutigo:ced91052d4e1 ghcr.io/lantr-io/pvb-plutigo@sha256:3a0de587b083366688830ae25cfa1c2c6b0c2336f5505953c552f79a04c2d0e3
noise uplc-turbo: load avg before 3.00 3.02 3.00, steal during run 0.00 % (0 of 3029996 ticks) lane0
image plutuz: ghcr.io/lantr-io/pvb-plutuz:78e70bdbc120 ghcr.io/lantr-io/pvb-plutuz@sha256:3f145d66b434529cc15320f0081ee9c12b177c5bd9eceb1a141f44ce6da8d1af
noise plutigo: load avg before 3.16 3.19 3.10, steal during run 0.00 % (0 of 1703037 ticks) lane1
noise plutuz: load avg before 3.51 3.22 3.12, steal during run 0.00 % (0 of 1428563 ticks) lane0
noise uplc-turbo-bc: load avg before 3.25 3.17 3.09, steal during run 0.00 % (0 of 2912814 ticks) lane2
steal during the whole run: 0.00 % (0 of 33266600 ticks)
load avg at end: 1.38 1.75 2.39
drift (haskell, end vs start): -2.0 % over 5 scripts
```

*The 89 scripts are PlutusV1-era programs. Every VM evaluates them as PlutusV3 programs at protocol version 11 with the mainnet cost model, like Plutus's own `validation` CEK benchmark; the node would run them as PlutusV1.*

*Drift (Haskell, end vs start): -2.0 % over 5 scripts. The run timed Haskell again at its end; this is the change of its time.*

## Summary (geometric mean across all scripts)

*Note: VMs that fail or skip a script are assigned the slowest competitor's time for that script.*
*A compiling VM's timed loop runs the compiled script ("decode and compile excluded": the decode and the compile run once per script, before timing). So it has only an eval-only time: its Geo Mean (decode + eval) is "–" and it is not ranked. The Compile column is the geometric mean of the compile time over the scripts.*
*Geo Mean: flat decode + evaluation (the ranking). Eval only: evaluation of a program decoded before the timed loop, geometric mean over its scripts.*
*Aiken WASM caches decoded programs inside the library, so its time is shown as eval only. It is not in the decode + eval ranking; it is ranked on eval only (Geo Mean "–").*
*Aiken uplc WASM (Rust → WASM / Node V8), "decode cached (by the library)": The library caches the decoded program by a hash of the flat bytes. After the first call (in the warm-up), the timed loop runs hash + evaluation, without the decode. Its eval-only time is the same loop.*

| VM | Language | Geo Mean | vs Fastest | Eval only | Compile | Check |
|---|---|---|---|---|---|---|
| **Scalus CEK (Scala / JVM)** | Scala / JVM | 257.25 us | 1.00x | 169.44 us | - | pass |
| **Plutigo (Go)** | Go | 294.68 us | 1.15x | 197.86 us | - | pass |
| **amaru-uplc (Rust)** | Rust | 430.41 us | 1.67x | 327.11 us | - | pass |
| **plutus-core (Haskell / GHC)** | Haskell / GHC | 704.79 us | 2.74x | 276.81 us | - | pass |
| **Scalus.js CEK (Scala.js / Node V8)** | Scala.js / Node V8 | 1.36 ms | 5.30x | 987.68 us | - | pass |
| **Aiken uplc (Rust)** | Rust | 8.17 ms | 31.75x | 6.16 ms | - | pass |
| **Aiken uplc WASM (Rust → WASM / Node V8)** (decode cached (by the library)) | Rust → WASM / Node V8 | – | eval only | 881.46 us | - | pass |

### Experimental

Run, gated and shown, but not ranked: not in the table above, not a competitor in the penalty rule. Geo Mean uses the penalty rule against the ranked VMs. Geo Mean "–" (compiled once before timing, see the compile column): the VM has only an eval-only time.

| VM | Language | Geo Mean | Eval only | Compile | Check | Reason |
|---|---|---|---|---|---|---|
| **Scalus JIT (Scala / JVM)** | Scala / JVM | – | 92.35 us | 1.67 s (decode and compile excluded) | pass | **no downstream user**. not ranked: the JIT module is published (Maven, since Scalus 1.4.1) but has no downstream users yet (spec D17) |
| **blaze-plutus (TypeScript / Node V8)** | TypeScript / Node V8 | 1.33 ms | 1.07 ms | - | pass | **no downstream user**. not ranked: no released project outside the Blaze repo depends on @blaze-cardano/plutus yet; Blaze itself evaluates scripts with @blaze-cardano/vm (Aiken uplc as WASM) (spec D17) |
| **Chrysalis (C# / .NET JIT)** | C# / .NET JIT | 536.50 us | 401.64 us | - | pass | **pre-release only**. not ranked: only pre-releases on NuGet (Chrysalis.Plutus -alpha); the one stable version, 1.7.1, is unlisted (spec D22) |
| **Chrysalis AOT (C# / .NET AOT)** | C# / .NET AOT | 580.34 us | 443.45 us | - | pass | **pre-release only**. not ranked: only pre-releases on NuGet (Chrysalis.Plutus -alpha); the one stable version, 1.7.1, is unlisted (spec D22) |
| **Julc Java CEK (Java / JVM)** | Java / JVM | 487.82 us | 394.14 us | - | pass | **pre-release only**. not ranked: only pre-releases (0.1.0-preNN), and no downstream users yet (spec D22) |
| **Plutuz (Zig)** | Zig | 519.15 us | 336.52 us | - | pass | **no release**. not ranked: no release (no tags or releases on GitHub), pinned to a main commit (spec D22) |
| **llvm-uplc JIT (C++ / LLVM)** | C++ / LLVM | – | 110.66 us | 8.23 s (decode and compile excluded) | outdated cost model | **outdated**. not ranked: outdated. Its built-in cost model is variant C (before protocol version 11; divideInteger c11 549, mainnet 960), no API takes a cost model, and its last commit is from 2026-04-16. No release (spec D22) |
| **amaru-uplc BC (fork) (Rust)** | Rust | 339.56 us | 220.34 us | - | pass | **no release**. not ranked: no release has the bytecode mode; it is in the fork jonathanlim222/uplc (closed PR pragma-org/uplc#47), pinned to a commit (spec D22) |

### Notes

- **Aiken uplc (Rust)**: Aiken v1.1.24 copies the CEK environment on every lambda application (quadratic in recursion depth). aiken main fixes it (PRs [#1451](https://github.com/aiken-lang/aiken/pull/1451), [#1452](https://github.com/aiken-lang/aiken/pull/1452): coop-6 92 ms -> 1.2 ms), but no release contains the fix yet.
- **Aiken uplc WASM (Rust → WASM / Node V8)**: Built from [colll78/aiken](https://github.com/colll78/aiken) (aiken main plus fixes), which includes the CEK fixes that v1.1.24 lacks.

### History (speed relative to Haskell plutus-core, same run; higher is faster)

| VM | 2026-10-23 | 2026-10-26 | 2026-10-27 | 2026-11-01 | 2026-12-08 | Change vs previous run |
|---|---|---|---|---|---|---|
| plutus-core (Haskell / GHC) | 1x (Haskell) | 1x (Haskell) | 1x (Haskell) | 1x (Haskell) | 1x (Haskell) | reference |
| Scalus JIT (Scala / JVM) (experimental, eval only) | 2.2x faster | 2.6x faster | 2.9x faster | 3.0x faster | 3.0x faster | no change (within ±5 % noise) |
| Scalus CEK (Scala / JVM) | 1.8x faster | 3.0x faster | 2.6x faster | 2.7x faster | 2.7x faster | no change (within ±5 % noise) |
| Scalus.js CEK (Scala.js / Node V8) | 5.0x slower | 2.1x slower | 2.1x slower | 2.0x slower | 1.9x slower | no change (within ±5 % noise) |
| Aiken uplc (Rust) | 11.6x slower | 10.2x slower | 11.6x slower | 11.4x slower | 11.6x slower | no change (within ±5 % noise) |
| Aiken uplc WASM (Rust → WASM / Node V8) (eval only) | 3.3x slower | 3.2x slower | 3.2x slower | 3.2x slower | 3.2x slower | no change (within ±5 % noise) |
| amaru-uplc (Rust) | 1.5x faster | 1.5x faster | 1.5x faster | 1.7x faster | 1.6x faster | no change (within ±5 % noise) |
| Plutigo (Go) | 2.5x faster | 2.6x faster | 2.3x faster | 1.9x faster | 2.4x faster | +28 % |
| blaze-plutus (TypeScript / Node V8) (experimental) | 2.5x slower | 2.1x slower | 1.8x slower | 1.8x slower | 1.9x slower | -7 % |
| Chrysalis (C# / .NET JIT) (experimental) | - | - | 1.3x faster | 1.3x faster | 1.3x faster | no change (within ±5 % noise) |
| Chrysalis AOT (C# / .NET AOT) (experimental) | - | - | 1.2x faster | 1.2x faster | 1.2x faster | no change (within ±5 % noise) |
| Julc Java CEK (Java / JVM) (experimental) | - | - | 1.5x faster | 1.5x faster | 1.4x faster | no change (within ±5 % noise) |
| Plutuz (Zig) (experimental) | - | - | 1.4x faster | 1.4x faster | 1.4x faster | no change (within ±5 % noise) |
| llvm-uplc JIT (C++ / LLVM) (experimental, eval only) | - | - | 2.5x faster | 2.5x faster | 2.5x faster | no change (within ±5 % noise) |
| amaru-uplc BC (fork) (Rust) (experimental) | - | - | 2.1x faster | 2.1x faster | 2.1x faster | no change (within ±5 % noise) |

A VM marked "eval only" has no decode + eval time (it compiles each script before timing, or its library caches the decode): its ratio is its eval-only time divided by Haskell's eval-only time.

Servers of the same type differ: ratios to Haskell move up to about 5 % between two runs on different servers, so a change under 5 % is shown as no change.

### Script Coverage

| VM | Passed | Failed | Missing | Total |
|---|---|---|---|---|
| Scalus CEK (Scala / JVM) | 89 | 0 | 0 | 89 |
| Plutigo (Go) | 89 | 0 | 0 | 89 |
| amaru-uplc (Rust) | 89 | 0 | 0 | 89 |
| plutus-core (Haskell / GHC) | 89 | 0 | 0 | 89 |
| Scalus.js CEK (Scala.js / Node V8) | 89 | 0 | 0 | 89 |
| Aiken uplc (Rust) | 89 | 0 | 0 | 89 |
| Aiken uplc WASM (Rust → WASM / Node V8) | 89 | 0 | 0 | 89 |
| Scalus JIT (Scala / JVM) (experimental) | 89 | 0 | 0 | 89 |
| blaze-plutus (TypeScript / Node V8) (experimental) | 89 | 0 | 0 | 89 |
| Chrysalis (C# / .NET JIT) (experimental) | 89 | 0 | 0 | 89 |
| Chrysalis AOT (C# / .NET AOT) (experimental) | 89 | 0 | 0 | 89 |
| Julc Java CEK (Java / JVM) (experimental) | 89 | 0 | 0 | 89 |
| Plutuz (Zig) (experimental) | 89 | 0 | 0 | 89 |
| llvm-uplc JIT (C++ / LLVM) (experimental) | 89 | 0 | 0 | 89 |
| amaru-uplc BC (fork) (Rust) (experimental) | 89 | 0 | 0 | 89 |

## Per-Script Results

| Script | plutus-core (Haskell / GHC) | plutus-core (Haskell / GHC) (eval only) | Scalus CEK (Scala / JVM) | Scalus CEK (Scala / JVM) (eval only) | Scalus.js CEK (Scala.js / Node V8) | Scalus.js CEK (Scala.js / Node V8) (eval only) | Aiken uplc (Rust) | Aiken uplc (Rust) (eval only) | Aiken uplc WASM (Rust → WASM / Node V8) (eval only) | amaru-uplc (Rust) | amaru-uplc (Rust) (eval only) | Plutigo (Go) | Plutigo (Go) (eval only) | Scalus JIT (Scala / JVM) (experimental) (eval only) | blaze-plutus (TypeScript / Node V8) (experimental) | blaze-plutus (TypeScript / Node V8) (experimental) (eval only) | Chrysalis (C# / .NET JIT) (experimental) | Chrysalis (C# / .NET JIT) (experimental) (eval only) | Chrysalis AOT (C# / .NET AOT) (experimental) | Chrysalis AOT (C# / .NET AOT) (experimental) (eval only) | Julc Java CEK (Java / JVM) (experimental) | Julc Java CEK (Java / JVM) (experimental) (eval only) | Plutuz (Zig) (experimental) | Plutuz (Zig) (experimental) (eval only) | llvm-uplc JIT (C++ / LLVM) (experimental) (eval only) | amaru-uplc BC (fork) (Rust) (experimental) | amaru-uplc BC (fork) (Rust) (experimental) (eval only) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| auction_1-1 | 382.07 us | 129.65 us | **118.52 us** | 72.99 us | 647.95 us | 434.47 us | 3.00 ms | 1.95 ms | 358.88 us | 214.85 us | 152.52 us | 142.26 us | 92.37 us | 28.60 us | 622.92 us | 484.73 us | 245.89 us | 171.64 us | 258.82 us | 187.88 us | 232.94 us | 180.84 us | 265.28 us | 157.23 us | 45.79 us | 168.82 us | 102.81 us |
| auction_1-2 | 1.08 ms | 419.70 us | **418.07 us** | 269.75 us | 1.96 ms | 1.39 ms | 12.51 ms | 9.83 ms | 1.56 ms | 712.14 us | 575.08 us | 463.02 us | 325.79 us | 181.95 us | 1.95 ms | 1.60 ms | 932.03 us | 721.59 us | 1.00 ms | 793.04 us | 776.22 us | 645.32 us | 831.56 us | 559.54 us | 196.21 us | 539.28 us | 365.97 us |
| auction_1-3 | 1.10 ms | 442.52 us | **406.78 us** | 277.42 us | 1.97 ms | 1.43 ms | 12.18 ms | 9.51 ms | 1.58 ms | 723.40 us | 573.71 us | 456.58 us | 319.23 us | 166.44 us | 2.07 ms | 1.61 ms | 951.97 us | 710.76 us | 982.16 us | 786.66 us | 769.96 us | 641.06 us | 818.52 us | 543.01 us | 193.74 us | 526.53 us | 354.16 us |
| auction_1-4 | 428.59 us | 170.29 us | **145.74 us** | 96.09 us | 763.41 us | 542.80 us | 3.52 ms | 2.44 ms | 450.06 us | 248.90 us | 185.19 us | 166.01 us | 112.58 us | 33.61 us | 756.68 us | 615.76 us | 292.55 us | 225.07 us | 317.48 us | 241.93 us | 309.01 us | 234.42 us | 306.81 us | 201.54 us | 57.50 us | 202.52 us | 133.03 us |
| auction_2-1 | 377.18 us | 130.35 us | **119.36 us** | 74.13 us | 627.85 us | 421.51 us | 3.03 ms | 1.96 ms | 359.03 us | 207.11 us | 147.95 us | 142.16 us | 91.02 us | 28.24 us | 609.24 us | 477.39 us | 250.98 us | 174.64 us | 263.72 us | 191.96 us | 232.14 us | 182.46 us | 264.35 us | 157.26 us | 44.02 us | 168.48 us | 102.56 us |
| auction_2-2 | 1.10 ms | 421.88 us | **411.09 us** | 272.45 us | 1.94 ms | 1.45 ms | 12.35 ms | 9.89 ms | 1.58 ms | 718.77 us | 571.52 us | 471.72 us | 329.00 us | 180.30 us | 1.96 ms | 1.56 ms | 922.74 us | 717.49 us | 1.00 ms | 792.42 us | 774.61 us | 647.00 us | 831.07 us | 560.29 us | 194.13 us | 527.30 us | 352.65 us |
| auction_2-3 | 1.25 ms | 544.27 us | **522.23 us** | 374.71 us | 2.42 ms | 1.86 ms | 15.41 ms | 12.83 ms | 2.07 ms | 893.10 us | 744.77 us | 554.47 us | 423.33 us | 223.44 us | 2.62 ms | 2.10 ms | 1.15 ms | 946.11 us | 1.29 ms | 1.05 ms | 947.22 us | 825.29 us | 989.59 us | 720.97 us | 253.99 us | 642.08 us | 468.11 us |
| auction_2-4 | 1.12 ms | 437.33 us | **423.88 us** | 270.28 us | 1.96 ms | 1.44 ms | 12.22 ms | 9.59 ms | 1.58 ms | 717.64 us | 567.08 us | 455.64 us | 325.15 us | 172.76 us | 1.94 ms | 1.59 ms | 910.07 us | 749.94 us | 992.70 us | 805.73 us | 787.17 us | 643.99 us | 814.21 us | 535.43 us | 194.13 us | 521.85 us | 356.61 us |
| auction_2-5 | 425.78 us | 171.77 us | **141.76 us** | 94.93 us | 762.49 us | 539.40 us | 3.56 ms | 2.50 ms | 450.15 us | 251.24 us | 186.63 us | 165.96 us | 111.71 us | 33.29 us | 779.74 us | 634.24 us | 306.91 us | 232.08 us | 314.92 us | 243.48 us | 297.57 us | 236.85 us | 310.19 us | 201.28 us | 57.71 us | 202.94 us | 133.33 us |
| coop-1 | 337.31 us | 180.78 us | **140.83 us** | 111.04 us | 859.15 us | 739.72 us | 5.28 ms | 4.57 ms | 411.56 us | 205.75 us | 166.68 us | 159.69 us | 116.47 us | 34.75 us | 812.75 us | 685.84 us | 261.97 us | 201.31 us | 261.88 us | 206.09 us | 288.41 us | 230.96 us | 249.08 us | 185.66 us | 63.61 us | 175.15 us | 128.79 us |
| coop-2 | 957.88 us | 567.91 us | **438.88 us** | 351.99 us | 2.65 ms | 2.30 ms | 112.74 ms | 115.00 ms | 1.49 ms | 616.40 us | 515.14 us | 528.08 us | 403.10 us | 137.54 us | 2.71 ms | 2.36 ms | 798.86 us | 651.37 us | 832.96 us | 676.85 us | 867.63 us | 718.54 us | 732.15 us | 573.41 us | 212.09 us | 529.79 us | 401.07 us |
| coop-3 | 2.10 ms | 1.55 ms | 1.26 ms | 1.17 ms | 8.11 ms | 7.81 ms | 146.08 ms | 148.40 ms | 5.63 ms | 1.70 ms | 1.61 ms | **1.22 ms** | 1.11 ms | 534.60 us | 6.55 ms | 6.09 ms | 2.62 ms | 2.43 ms | 2.73 ms | 2.52 ms | 2.24 ms | 2.15 ms | 1.79 ms | 1.63 ms | 751.44 us | 1.44 ms | 1.31 ms |
| coop-4 | 1.17 ms | 693.53 us | **537.72 us** | 439.86 us | 3.32 ms | 2.94 ms | 116.94 ms | 117.13 ms | 2.00 ms | 763.57 us | 651.23 us | 597.56 us | 453.26 us | 204.90 us | 3.22 ms | 2.75 ms | 1.00 ms | 883.22 us | 1.07 ms | 945.00 us | 1.06 ms | 891.54 us | 867.31 us | 696.43 us | 281.07 us | 647.57 us | 512.16 us |
| coop-5 | 686.01 us | 309.13 us | **266.23 us** | 187.36 us | 1.54 ms | 1.23 ms | 25.50 ms | 24.68 ms | 838.40 us | 378.59 us | 282.96 us | 303.04 us | 200.27 us | 74.73 us | 1.42 ms | 1.18 ms | 487.25 us | 353.86 us | 540.69 us | 387.55 us | 553.95 us | 401.62 us | 466.73 us | 309.58 us | 116.29 us | 342.57 us | 223.71 us |
| coop-6 | 787.03 us | 536.39 us | **384.48 us** | 328.52 us | 2.46 ms | 2.18 ms | 156.95 ms | 162.27 ms | 1.26 ms | 540.59 us | 476.05 us | 465.98 us | 356.89 us | 124.73 us | 2.49 ms | 2.23 ms | 655.90 us | 565.77 us | 737.74 us | 636.57 us | 773.72 us | 671.56 us | 628.00 us | 546.40 us | 192.16 us | 458.19 us | 374.69 us |
| coop-7 | 443.35 us | 256.80 us | **201.23 us** | 158.16 us | 1.18 ms | 994.38 us | 6.46 ms | 5.59 ms | 631.53 us | 281.60 us | 233.79 us | 224.62 us | 161.45 us | 47.09 us | 1.15 ms | 990.38 us | 349.99 us | 282.30 us | 360.32 us | 295.61 us | 406.36 us | 347.10 us | 338.23 us | 261.87 us | 89.43 us | 235.43 us | 179.18 us |
| crowdfunding-success-1 | 464.24 us | 158.88 us | **139.47 us** | 85.40 us | 752.16 us | 481.42 us | 3.49 ms | 2.21 ms | 482.70 us | 235.84 us | 162.92 us | 170.01 us | 106.97 us | 31.88 us | 673.52 us | 553.23 us | 281.51 us | 192.57 us | 306.21 us | 218.51 us | 274.20 us | 205.55 us | 302.04 us | 175.03 us | 56.91 us | 198.24 us | 119.40 us |
| crowdfunding-success-2 | 466.92 us | 159.50 us | **140.39 us** | 87.03 us | 741.16 us | 478.46 us | 3.53 ms | 2.26 ms | 473.59 us | 232.50 us | 161.71 us | 170.85 us | 107.39 us | 31.75 us | 690.41 us | 535.73 us | 288.35 us | 199.20 us | 307.61 us | 218.30 us | 268.55 us | 207.68 us | 301.48 us | 173.12 us | 55.07 us | 200.31 us | 118.64 us |
| crowdfunding-success-3 | 456.98 us | 159.27 us | **137.73 us** | 86.57 us | 738.63 us | 474.60 us | 3.49 ms | 2.25 ms | 474.43 us | 231.73 us | 162.04 us | 168.80 us | 106.39 us | 32.25 us | 702.20 us | 538.44 us | 286.31 us | 188.98 us | 298.63 us | 211.65 us | 271.58 us | 206.22 us | 302.84 us | 173.17 us | 54.06 us | 200.02 us | 118.59 us |
| currency-1 | 468.25 us | 176.35 us | **164.37 us** | 109.97 us | 824.65 us | 580.16 us | 4.46 ms | 3.25 ms | 618.70 us | 284.42 us | 213.34 us | 188.71 us | 127.77 us | 54.96 us | 762.48 us | 610.84 us | 360.12 us | 269.82 us | 395.24 us | 310.80 us | 301.63 us | 246.87 us | 338.67 us | 211.25 us | 67.91 us | 223.98 us | 141.11 us |
| escrow-redeem_1-1 | 647.26 us | 250.62 us | **228.97 us** | 152.35 us | 1.12 ms | 788.74 us | 5.92 ms | 4.31 ms | 796.85 us | 381.12 us | 287.31 us | 255.07 us | 170.42 us | 67.91 us | 1.02 ms | 860.76 us | 478.06 us | 358.44 us | 529.37 us | 395.66 us | 402.33 us | 332.35 us | 454.88 us | 284.59 us | 92.92 us | 308.05 us | 194.16 us |
| escrow-redeem_1-2 | 645.30 us | 250.33 us | **220.89 us** | 146.70 us | 1.13 ms | 779.59 us | 6.00 ms | 4.38 ms | 804.07 us | 381.14 us | 289.80 us | 254.49 us | 170.53 us | 67.38 us | 1.13 ms | 906.24 us | 478.13 us | 358.17 us | 510.58 us | 409.09 us | 407.09 us | 340.00 us | 457.42 us | 285.77 us | 96.59 us | 305.78 us | 195.94 us |
| escrow-redeem_2-1 | 692.74 us | 288.55 us | **245.58 us** | 174.33 us | 1.27 ms | 920.05 us | 6.83 ms | 5.15 ms | 964.61 us | 429.50 us | 340.66 us | 282.24 us | 200.05 us | 80.84 us | 1.21 ms | 1.03 ms | 551.67 us | 426.77 us | 608.13 us | 468.37 us | 460.97 us | 383.75 us | 500.95 us | 331.19 us | 117.23 us | 341.23 us | 226.63 us |
| escrow-redeem_2-2 | 689.16 us | 288.12 us | **246.16 us** | 183.99 us | 1.26 ms | 938.08 us | 6.79 ms | 5.30 ms | 975.66 us | 781.98 us | 678.73 us | 284.66 us | 197.87 us | 82.60 us | 1.16 ms | 982.37 us | 551.00 us | 424.51 us | 587.98 us | 469.47 us | 461.34 us | 383.03 us | 503.36 us | 331.66 us | 115.68 us | 340.40 us | 228.56 us |
| escrow-redeem_2-3 | 696.20 us | 288.02 us | **258.54 us** | 179.17 us | 1.26 ms | 947.53 us | 6.86 ms | 5.22 ms | 991.74 us | 427.58 us | 334.38 us | 282.88 us | 194.74 us | 81.98 us | 1.22 ms | 1.02 ms | 567.83 us | 425.22 us | 585.99 us | 463.68 us | 464.88 us | 383.08 us | 502.26 us | 333.36 us | 116.05 us | 341.20 us | 225.63 us |
| escrow-refund-1 | 506.55 us | 118.26 us | **128.88 us** | 63.77 us | 670.82 us | 355.26 us | 3.45 ms | 1.78 ms | 368.60 us | 212.74 us | 122.82 us | 169.73 us | 91.58 us | 25.45 us | 564.18 us | 399.67 us | 258.92 us | 147.54 us | 268.09 us | 157.93 us | 236.13 us | 166.34 us | 295.34 us | 129.44 us | 37.91 us | 191.38 us | 88.88 us |
| future-increase-margin-1 | 469.51 us | 174.40 us | **163.49 us** | 113.66 us | 822.12 us | 603.28 us | 4.50 ms | 3.24 ms | 643.86 us | 287.75 us | 218.32 us | 186.33 us | 125.82 us | 53.81 us | 780.53 us | 637.22 us | 365.10 us | 274.67 us | 398.53 us | 308.94 us | 304.26 us | 247.92 us | 338.14 us | 208.41 us | 68.13 us | 220.44 us | 138.26 us |
| future-increase-margin-2 | 800.90 us | 378.24 us | **316.14 us** | 227.21 us | 1.54 ms | 1.21 ms | 8.67 ms | 7.04 ms | 1.26 ms | 541.05 us | 445.76 us | 343.61 us | 254.74 us | 111.74 us | 1.57 ms | 1.31 ms | 706.12 us | 569.53 us | 794.41 us | 652.85 us | 590.45 us | 507.25 us | 607.59 us | 435.00 us | 157.70 us | 419.34 us | 301.54 us |
| future-increase-margin-3 | 794.21 us | 376.32 us | **306.02 us** | 240.18 us | 1.58 ms | 1.21 ms | 8.81 ms | 7.33 ms | 1.31 ms | 542.96 us | 442.09 us | 354.50 us | 256.36 us | 113.41 us | 1.51 ms | 1.33 ms | 706.43 us | 572.65 us | 757.54 us | 632.83 us | 588.25 us | 506.16 us | 606.26 us | 435.78 us | 155.79 us | 417.51 us | 299.71 us |
| future-increase-margin-4 | 1.15 ms | 338.10 us | **391.04 us** | 201.88 us | 1.73 ms | 1.09 ms | 10.81 ms | 7.42 ms | 1.22 ms | 628.07 us | 455.00 us | 444.62 us | 281.89 us | 157.16 us | 1.68 ms | 1.29 ms | 790.90 us | 555.22 us | 884.70 us | 621.89 us | 680.84 us | 534.60 us | 785.28 us | 459.41 us | 151.96 us | 482.63 us | 275.13 us |
| future-increase-margin-5 | 1.37 ms | 560.04 us | 578.60 us | 409.07 us | 3.85 ms | 3.06 ms | 16.11 ms | 12.46 ms | 2.21 ms | 950.09 us | 777.99 us | **564.95 us** | 395.32 us | 305.35 us | 4.03 ms | 3.47 ms | 1.27 ms | 992.79 us | 1.38 ms | 1.07 ms | 1.06 ms | 893.75 us | 1.24 ms | 913.04 us | 290.10 us | 694.36 us | 477.59 us |
| future-pay-out-1 | 473.12 us | 174.89 us | **164.24 us** | 110.99 us | 819.73 us | 575.59 us | 4.39 ms | 3.17 ms | 592.89 us | 286.70 us | 216.02 us | 186.35 us | 124.78 us | 54.02 us | 770.65 us | 613.74 us | 357.11 us | 270.17 us | 385.71 us | 300.13 us | 302.72 us | 244.17 us | 340.02 us | 210.19 us | 66.15 us | 223.03 us | 142.62 us |
| future-pay-out-2 | 794.41 us | 378.43 us | **318.02 us** | 246.35 us | 1.57 ms | 1.24 ms | 8.76 ms | 7.53 ms | 1.27 ms | 540.89 us | 444.37 us | 343.39 us | 256.12 us | 112.73 us | 1.49 ms | 1.29 ms | 720.09 us | 566.56 us | 752.12 us | 629.60 us | 593.51 us | 504.94 us | 607.95 us | 435.86 us | 156.21 us | 417.06 us | 299.75 us |
| future-pay-out-3 | 794.83 us | 377.27 us | **325.43 us** | 239.38 us | 1.57 ms | 1.22 ms | 8.73 ms | 7.10 ms | 1.28 ms | 541.58 us | 445.49 us | 346.24 us | 253.13 us | 113.08 us | 1.49 ms | 1.29 ms | 727.17 us | 585.52 us | 761.54 us | 630.16 us | 586.39 us | 496.63 us | 612.28 us | 439.51 us | 157.04 us | 418.82 us | 300.96 us |
| future-pay-out-4 | 1.40 ms | 560.63 us | 616.90 us | 404.38 us | 3.82 ms | 3.11 ms | 16.06 ms | 12.83 ms | 2.11 ms | 945.42 us | 763.78 us | **575.29 us** | 400.57 us | 303.00 us | 3.86 ms | 3.37 ms | 1.28 ms | 987.69 us | 1.35 ms | 1.10 ms | 1.05 ms | 892.59 us | 1.26 ms | 911.21 us | 291.87 us | 692.58 us | 476.45 us |
| future-settle-early-1 | 474.92 us | 174.61 us | **165.97 us** | 109.28 us | 836.27 us | 580.84 us | 4.46 ms | 3.23 ms | 614.87 us | 285.63 us | 214.25 us | 185.53 us | 124.25 us | 54.46 us | 754.74 us | 609.89 us | 359.61 us | 277.87 us | 403.20 us | 306.63 us | 305.34 us | 253.23 us | 339.67 us | 208.67 us | 67.12 us | 219.38 us | 140.60 us |
| future-settle-early-2 | 799.09 us | 378.72 us | **306.59 us** | 229.99 us | 1.58 ms | 1.21 ms | 8.76 ms | 7.10 ms | 1.29 ms | 543.46 us | 446.39 us | 343.68 us | 254.15 us | 111.87 us | 1.51 ms | 1.27 ms | 713.84 us | 578.59 us | 775.08 us | 652.23 us | 581.73 us | 501.28 us | 606.80 us | 432.83 us | 156.03 us | 418.19 us | 298.80 us |
| future-settle-early-3 | 799.01 us | 378.62 us | **310.11 us** | 230.19 us | 1.55 ms | 1.22 ms | 8.73 ms | 7.25 ms | 1.29 ms | 542.28 us | 440.99 us | 346.06 us | 253.14 us | 112.04 us | 1.55 ms | 1.31 ms | 696.26 us | 573.97 us | 783.18 us | 651.51 us | 590.57 us | 501.28 us | 612.85 us | 434.21 us | 157.01 us | 418.18 us | 298.85 us |
| future-settle-early-4 | 1.25 ms | 432.94 us | 501.63 us | 294.75 us | 3.36 ms | 2.66 ms | 11.90 ms | 8.93 ms | 1.64 ms | 745.67 us | 564.04 us | **466.16 us** | 304.83 us | 256.70 us | 3.35 ms | 2.95 ms | 987.47 us | 744.28 us | 1.09 ms | 799.98 us | 854.97 us | 679.84 us | 1.01 ms | 659.45 us | 216.40 us | 575.07 us | 365.27 us |
| game-sm-success_1-1 | 876.96 us | 275.80 us | **305.32 us** | 164.86 us | 1.35 ms | 870.31 us | 7.73 ms | 5.23 ms | 937.29 us | 477.90 us | 335.62 us | 338.65 us | 208.03 us | 98.95 us | 1.31 ms | 988.44 us | 598.19 us | 408.58 us | 641.67 us | 457.32 us | 526.86 us | 403.56 us | 609.90 us | 348.73 us | 112.61 us | 394.42 us | 219.72 us |
| game-sm-success_1-2 | 366.26 us | 145.71 us | **121.81 us** | 82.48 us | 652.83 us | 460.09 us | 3.26 ms | 2.36 ms | 388.86 us | 210.59 us | 159.70 us | 142.93 us | 97.73 us | 29.64 us | 644.82 us | 533.03 us | 263.38 us | 194.19 us | 273.23 us | 207.47 us | 242.51 us | 201.12 us | 264.99 us | 172.37 us | 49.63 us | 172.49 us | 115.90 us |
| game-sm-success_1-3 | 1.11 ms | 438.06 us | **411.55 us** | 273.57 us | 1.92 ms | 1.46 ms | 11.49 ms | 8.96 ms | 1.56 ms | 709.61 us | 562.34 us | 460.34 us | 320.64 us | 169.35 us | 2.12 ms | 1.63 ms | 892.76 us | 702.52 us | 991.44 us | 794.47 us | 758.15 us | 638.66 us | 816.09 us | 550.84 us | 191.92 us | 526.83 us | 356.80 us |
| game-sm-success_1-4 | 393.36 us | 171.93 us | **141.50 us** | 96.25 us | 722.36 us | 547.95 us | 3.56 ms | 2.65 ms | 440.78 us | 238.57 us | 186.53 us | 159.99 us | 110.31 us | 34.92 us | 714.14 us | 613.39 us | 290.04 us | 214.41 us | 319.03 us | 251.45 us | 277.22 us | 226.44 us | 292.71 us | 199.08 us | 58.23 us | 192.82 us | 135.32 us |
| game-sm-success_2-1 | 889.41 us | 275.82 us | **287.32 us** | 159.20 us | 1.37 ms | 853.14 us | 7.84 ms | 5.20 ms | 939.19 us | 473.79 us | 336.89 us | 339.51 us | 208.32 us | 102.67 us | 1.36 ms | 990.58 us | 599.60 us | 395.52 us | 669.30 us | 463.17 us | 523.21 us | 411.16 us | 613.51 us | 349.31 us | 111.35 us | 389.07 us | 217.11 us |
| game-sm-success_2-2 | 364.69 us | 144.30 us | **123.82 us** | 83.18 us | 656.02 us | 470.67 us | 3.18 ms | 2.24 ms | 389.04 us | 212.28 us | 159.54 us | 144.48 us | 96.80 us | 29.94 us | 639.52 us | 526.54 us | 256.94 us | 198.19 us | 280.54 us | 216.23 us | 236.65 us | 200.80 us | 266.94 us | 173.28 us | 51.08 us | 172.45 us | 114.34 us |
| game-sm-success_2-3 | 1.10 ms | 439.35 us | **426.89 us** | 278.61 us | 1.94 ms | 1.42 ms | 11.65 ms | 9.11 ms | 1.54 ms | 704.45 us | 558.41 us | 464.05 us | 322.56 us | 169.01 us | 2.09 ms | 1.64 ms | 884.95 us | 710.04 us | 1.03 ms | 811.38 us | 768.78 us | 644.48 us | 818.96 us | 558.66 us | 192.41 us | 525.70 us | 354.33 us |
| game-sm-success_2-4 | 390.27 us | 172.04 us | **136.25 us** | 95.18 us | 738.56 us | 562.58 us | 3.62 ms | 2.65 ms | 441.71 us | 238.59 us | 183.76 us | 158.92 us | 110.28 us | 34.79 us | 725.12 us | 605.80 us | 284.12 us | 224.16 us | 318.32 us | 245.91 us | 280.69 us | 224.78 us | 293.55 us | 201.17 us | 57.96 us | 191.72 us | 133.57 us |
| game-sm-success_2-5 | 1.11 ms | 439.71 us | **413.63 us** | 267.17 us | 1.94 ms | 1.46 ms | 11.24 ms | 8.74 ms | 1.56 ms | 702.03 us | 577.00 us | 462.14 us | 315.76 us | 169.44 us | 2.00 ms | 1.62 ms | 918.44 us | 714.66 us | 985.99 us | 784.33 us | 757.63 us | 641.77 us | 816.84 us | 553.96 us | 191.65 us | 531.55 us | 355.97 us |
| game-sm-success_2-6 | 397.95 us | 172.53 us | **139.16 us** | 94.48 us | 731.40 us | 538.47 us | 3.50 ms | 2.64 ms | 462.25 us | 238.47 us | 184.76 us | 158.66 us | 111.96 us | 34.67 us | 722.58 us | 604.08 us | 283.74 us | 220.51 us | 311.23 us | 244.93 us | 278.13 us | 229.94 us | 294.90 us | 199.89 us | 58.10 us | 194.64 us | 134.42 us |
| guardrail-sorted-large | 570.65 us | 321.48 us | **276.78 us** | 224.71 us | 1.87 ms | 1.49 ms | 15.88 ms | 15.13 ms | 924.47 us | 395.20 us | 314.10 us | 697.45 us | 289.91 us | 186.42 us | 1.59 ms | 1.25 ms | 507.77 us | 425.07 us | 615.08 us | 513.45 us | 736.12 us | 431.42 us | 428.68 us | 322.44 us | 238.41 us | 399.52 us | 272.90 us |
| guardrail-sorted-small | 179.74 us | 51.06 us | **73.97 us** | 43.47 us | 452.24 us | 353.02 us | 2.90 ms | 2.45 ms | 160.41 us | 90.68 us | 51.88 us | 78.70 us | 47.12 us | 71.76 us | 288.65 us | 216.22 us | 119.04 us | 65.20 us | 128.63 us | 74.34 us | 113.68 us | 85.83 us | 120.75 us | 55.33 us | 17.79 us | 93.84 us | 45.42 us |
| guardrail-unsorted-large | 697.56 us | 446.09 us | **382.16 us** | 321.42 us | 2.40 ms | 2.09 ms | 191.12 ms | 205.84 ms | 1.34 ms | 513.67 us | 432.93 us | 796.45 us | 389.87 us | 239.65 us | 2.11 ms | 1.77 ms | 714.03 us | 630.83 us | 791.38 us | 702.62 us | 868.74 us | 592.47 us | 555.08 us | 448.31 us | 300.85 us | 503.55 us | 371.06 us |
| guardrail-unsorted-small | 173.66 us | 49.50 us | **73.70 us** | 43.55 us | 430.40 us | 337.57 us | 3.92 ms | 3.46 ms | 150.49 us | 87.74 us | 50.56 us | 76.97 us | 45.65 us | 70.91 us | 281.86 us | 209.51 us | 114.62 us | 64.19 us | 123.01 us | 72.65 us | 111.35 us | 83.84 us | 117.70 us | 53.74 us | 16.78 us | 93.92 us | 45.29 us |
| multisig-sm-01 | 994.38 us | 279.31 us | **294.68 us** | 169.07 us | 1.48 ms | 865.77 us | 8.60 ms | 5.78 ms | 992.97 us | 515.78 us | 361.10 us | 369.97 us | 228.53 us | 110.01 us | 1.36 ms | 1.03 ms | 650.02 us | 435.56 us | 702.21 us | 492.98 us | 546.83 us | 427.13 us | 658.64 us | 365.80 us | 119.43 us | 406.05 us | 224.55 us |
| multisig-sm-02 | 972.85 us | 274.08 us | **300.71 us** | 161.07 us | 1.43 ms | 841.23 us | 8.72 ms | 5.63 ms | 981.32 us | 566.26 us | 363.00 us | 369.47 us | 224.04 us | 114.13 us | 1.37 ms | 1.01 ms | 637.86 us | 414.64 us | 674.48 us | 459.68 us | 554.72 us | 424.42 us | 649.52 us | 361.61 us | 114.88 us | 399.69 us | 220.09 us |
| multisig-sm-03 | 963.87 us | 276.01 us | **286.40 us** | 165.10 us | 1.43 ms | 842.50 us | 8.51 ms | 5.67 ms | 948.32 us | 508.67 us | 357.53 us | 372.36 us | 231.50 us | 113.03 us | 1.38 ms | 1.02 ms | 626.10 us | 419.69 us | 709.53 us | 484.82 us | 548.64 us | 432.27 us | 650.79 us | 362.70 us | 116.35 us | 401.63 us | 218.19 us |
| multisig-sm-04 | 978.95 us | 280.44 us | **275.90 us** | 169.46 us | 1.45 ms | 875.64 us | 8.57 ms | 5.68 ms | 968.73 us | 520.69 us | 355.34 us | 369.41 us | 223.00 us | 115.85 us | 1.41 ms | 1.04 ms | 641.61 us | 422.36 us | 678.08 us | 465.51 us | 566.27 us | 431.48 us | 667.24 us | 368.62 us | 119.68 us | 409.37 us | 225.61 us |
| multisig-sm-05 | 1.10 ms | 378.13 us | **392.66 us** | 225.88 us | 1.75 ms | 1.22 ms | 11.21 ms | 8.72 ms | 1.39 ms | 674.50 us | 518.04 us | 431.26 us | 292.80 us | 162.75 us | 1.92 ms | 1.46 ms | 864.55 us | 643.09 us | 948.71 us | 724.04 us | 731.44 us | 602.47 us | 798.46 us | 510.56 us | 171.14 us | 496.71 us | 311.01 us |
| multisig-sm-06 | 975.04 us | 278.72 us | **298.49 us** | 164.63 us | 1.46 ms | 875.38 us | 8.66 ms | 5.73 ms | 1.00 ms | 516.52 us | 361.44 us | 370.61 us | 227.29 us | 110.74 us | 1.33 ms | 1.02 ms | 637.73 us | 431.38 us | 694.10 us | 491.51 us | 550.85 us | 429.51 us | 661.93 us | 365.88 us | 116.80 us | 401.68 us | 224.43 us |
| multisig-sm-07 | 966.44 us | 273.47 us | **286.64 us** | 163.20 us | 1.40 ms | 850.95 us | 8.39 ms | 5.55 ms | 989.65 us | 506.16 us | 353.97 us | 367.02 us | 222.84 us | 116.37 us | 1.38 ms | 1.02 ms | 616.74 us | 421.94 us | 687.74 us | 474.94 us | 554.41 us | 422.79 us | 650.05 us | 357.42 us | 115.17 us | 398.35 us | 217.12 us |
| multisig-sm-08 | 972.62 us | 279.31 us | **304.79 us** | 163.00 us | 1.43 ms | 869.09 us | 8.43 ms | 5.64 ms | 957.62 us | 509.55 us | 353.55 us | 370.94 us | 226.19 us | 112.80 us | 1.43 ms | 1.01 ms | 636.38 us | 431.90 us | 681.56 us | 476.17 us | 556.16 us | 432.38 us | 650.17 us | 359.57 us | 118.17 us | 400.92 us | 220.49 us |
| multisig-sm-09 | 973.94 us | 280.07 us | **295.65 us** | 162.37 us | 1.43 ms | 863.15 us | 8.48 ms | 5.69 ms | 970.21 us | 512.22 us | 357.45 us | 368.96 us | 226.04 us | 120.06 us | 1.36 ms | 1.04 ms | 641.58 us | 439.33 us | 698.88 us | 481.39 us | 567.15 us | 431.32 us | 660.46 us | 364.48 us | 114.09 us | 402.84 us | 222.10 us |
| multisig-sm-10 | 1.10 ms | 380.34 us | **381.11 us** | 236.38 us | 1.78 ms | 1.26 ms | 11.49 ms | 8.86 ms | 1.38 ms | 680.64 us | 518.18 us | 434.26 us | 295.06 us | 165.24 us | 1.95 ms | 1.47 ms | 838.87 us | 625.13 us | 918.62 us | 702.84 us | 731.36 us | 594.31 us | 806.63 us | 510.86 us | 171.29 us | 497.21 us | 314.06 us |
| ping-pong-1 | 828.78 us | 232.57 us | **244.55 us** | 143.56 us | 1.22 ms | 719.16 us | 7.23 ms | 4.76 ms | 775.84 us | 426.49 us | 288.21 us | 302.38 us | 178.88 us | 84.54 us | 1.15 ms | 845.55 us | 519.72 us | 341.92 us | 575.00 us | 394.67 us | 458.76 us | 350.53 us | 547.63 us | 300.99 us | 95.73 us | 337.03 us | 183.79 us |
| ping-pong-2 | 842.84 us | 233.68 us | 302.52 us | 138.84 us | 1.20 ms | 729.91 us | 7.34 ms | 4.84 ms | 778.43 us | 421.14 us | 289.37 us | **301.73 us** | 183.68 us | 81.12 us | 1.18 ms | 841.43 us | 521.56 us | 346.11 us | 563.86 us | 383.86 us | 449.71 us | 344.71 us | 547.49 us | 300.62 us | 93.72 us | 338.62 us | 181.67 us |
| ping-pong_2-1 | 715.49 us | 150.46 us | **179.68 us** | 82.37 us | 913.01 us | 476.23 us | 5.27 ms | 2.78 ms | 491.23 us | 304.76 us | 174.70 us | 242.02 us | 124.67 us | 45.16 us | 838.13 us | 511.87 us | 375.99 us | 208.36 us | 385.74 us | 226.50 us | 322.72 us | 222.09 us | 423.14 us | 176.54 us | 55.73 us | 266.34 us | 113.46 us |
| prism-1 | 327.45 us | 120.71 us | **104.59 us** | 68.64 us | 576.18 us | 400.92 us | 2.53 ms | 1.83 ms | 339.91 us | 180.67 us | 132.61 us | 124.86 us | 83.54 us | 24.43 us | 547.12 us | 442.60 us | 219.18 us | 157.65 us | 244.61 us | 181.16 us | 202.59 us | 162.96 us | 233.25 us | 144.55 us | 40.73 us | 148.02 us | 94.31 us |
| prism-2 | 921.21 us | 295.13 us | **287.15 us** | 167.46 us | 1.44 ms | 895.86 us | 8.58 ms | 5.90 ms | 988.22 us | 501.25 us | 361.04 us | 353.36 us | 216.83 us | 101.78 us | 1.44 ms | 1.07 ms | 618.18 us | 426.99 us | 687.45 us | 493.63 us | 564.17 us | 432.14 us | 634.80 us | 373.67 us | 120.89 us | 401.89 us | 230.48 us |
| prism-3 | 578.86 us | 265.81 us | **222.35 us** | 161.19 us | 1.13 ms | 865.67 us | 6.24 ms | 4.98 ms | 901.93 us | 401.02 us | 322.68 us | 239.54 us | 177.06 us | 74.14 us | 1.16 ms | 981.01 us | 489.40 us | 401.16 us | 533.29 us | 437.94 us | 435.62 us | 363.97 us | 455.21 us | 329.33 us | 102.35 us | 300.78 us | 212.65 us |
| pubkey-1 | 315.63 us | 104.31 us | **94.55 us** | 56.87 us | 512.68 us | 350.17 us | 2.37 ms | 1.48 ms | 284.84 us | 159.32 us | 112.71 us | 117.54 us | 74.49 us | 21.12 us | 467.12 us | 376.31 us | 194.30 us | 129.49 us | 207.37 us | 148.30 us | 173.02 us | 137.17 us | 210.93 us | 117.33 us | 34.80 us | 135.71 us | 80.44 us |
| stablecoin_1-1 | 1.56 ms | 668.33 us | 759.06 us | 469.91 us | 5.59 ms | 4.62 ms | 18.20 ms | 14.38 ms | 2.33 ms | 1.15 ms | 928.66 us | **668.65 us** | 455.94 us | 742.23 us | 6.11 ms | 5.46 ms | 1.47 ms | 1.17 ms | 1.62 ms | 1.26 ms | 1.39 ms | 1.17 ms | 1.49 ms | 1.08 ms | 331.72 us | 837.46 us | 577.88 us |
| stablecoin_1-2 | 361.11 us | 143.24 us | **122.93 us** | 80.62 us | 637.03 us | 460.85 us | 3.20 ms | 2.34 ms | 384.76 us | 210.70 us | 157.22 us | 141.15 us | 95.80 us | 29.68 us | 623.95 us | 511.00 us | 241.16 us | 187.07 us | 278.42 us | 210.82 us | 239.05 us | 189.02 us | 263.33 us | 168.81 us | 49.08 us | 171.37 us | 114.02 us |
| stablecoin_1-3 | 1.83 ms | 757.73 us | 824.80 us | 519.57 us | 5.92 ms | 5.09 ms | 20.28 ms | 16.53 ms | 2.62 ms | 1.37 ms | 1.10 ms | **721.28 us** | 517.28 us | 912.80 us | 6.83 ms | 6.12 ms | 1.67 ms | 1.37 ms | 1.79 ms | 1.45 ms | 1.54 ms | 1.34 ms | 1.66 ms | 1.27 ms | 352.35 us | 922.36 us | 659.57 us |
| stablecoin_1-4 | 369.70 us | 154.79 us | **124.83 us** | 85.74 us | 666.42 us | 483.82 us | 3.32 ms | 2.45 ms | 400.02 us | 229.71 us | 175.43 us | 146.39 us | 99.73 us | 31.22 us | 671.74 us | 553.80 us | 254.54 us | 193.10 us | 274.62 us | 210.65 us | 248.03 us | 206.64 us | 274.03 us | 181.20 us | 52.40 us | 178.75 us | 124.80 us |
| stablecoin_1-5 | 2.09 ms | 974.10 us | 964.73 us | 673.41 us | 6.60 ms | 5.69 ms | 25.07 ms | 21.30 ms | 3.15 ms | 1.65 ms | 1.43 ms | **854.68 us** | 665.01 us | 1.01 ms | 7.84 ms | 7.32 ms | 2.07 ms | 1.78 ms | 2.20 ms | 1.86 ms | 1.96 ms | 1.77 ms | 2.07 ms | 1.62 ms | 424.79 us | 1.10 ms | 825.27 us |
| stablecoin_1-6 | 416.24 us | 192.16 us | **146.57 us** | 104.23 us | 796.80 us | 594.11 us | 3.80 ms | 2.84 ms | 502.43 us | 259.15 us | 202.29 us | 170.02 us | 120.30 us | 37.55 us | 805.07 us | 679.53 us | 303.62 us | 240.57 us | 332.71 us | 264.21 us | 321.85 us | 254.54 us | 316.06 us | 217.98 us | 67.37 us | 210.96 us | 148.82 us |
| stablecoin_2-1 | 1.57 ms | 671.17 us | 755.81 us | 455.12 us | 5.53 ms | 5.16 ms | 17.79 ms | 14.26 ms | 2.32 ms | 1.15 ms | 953.46 us | **664.19 us** | 443.73 us | 823.44 us | 6.03 ms | 5.57 ms | 1.49 ms | 1.18 ms | 1.55 ms | 1.23 ms | 1.35 ms | 1.17 ms | 1.51 ms | 1.09 ms | 334.69 us | 834.27 us | 576.91 us |
| stablecoin_2-2 | 363.37 us | 144.27 us | **122.14 us** | 80.31 us | 648.78 us | 459.69 us | 3.14 ms | 2.24 ms | 379.64 us | 212.32 us | 158.25 us | 140.04 us | 96.48 us | 29.91 us | 642.29 us | 525.23 us | 247.18 us | 187.71 us | 264.25 us | 200.09 us | 242.21 us | 191.07 us | 263.88 us | 168.17 us | 51.63 us | 172.10 us | 115.37 us |
| stablecoin_2-3 | 1.85 ms | 760.58 us | 812.13 us | 530.66 us | 5.99 ms | 5.09 ms | 20.61 ms | 16.69 ms | 2.61 ms | 1.39 ms | 1.09 ms | **725.34 us** | 515.54 us | 747.06 us | 6.64 ms | 6.05 ms | 1.70 ms | 1.38 ms | 1.79 ms | 1.44 ms | 1.56 ms | 1.36 ms | 1.66 ms | 1.26 ms | 353.81 us | 919.33 us | 661.47 us |
| stablecoin_2-4 | 372.38 us | 158.10 us | **125.20 us** | 84.20 us | 682.57 us | 490.86 us | 3.26 ms | 2.39 ms | 403.20 us | 219.47 us | 166.88 us | 152.00 us | 101.65 us | 31.36 us | 646.99 us | 542.78 us | 258.55 us | 193.25 us | 279.99 us | 215.66 us | 253.00 us | 205.91 us | 272.61 us | 179.11 us | 57.20 us | 181.82 us | 119.68 us |
| token-account-1 | 433.36 us | 145.71 us | **131.32 us** | 79.83 us | 702.89 us | 436.12 us | 3.83 ms | 2.55 ms | 462.90 us | 234.00 us | 164.33 us | 158.62 us | 98.99 us | 39.23 us | 642.57 us | 478.54 us | 285.35 us | 207.54 us | 306.26 us | 219.52 us | 252.34 us | 190.97 us | 291.87 us | 165.05 us | 48.45 us | 188.05 us | 107.64 us |
| token-account-2 | 524.13 us | 240.50 us | **202.54 us** | 147.50 us | 1.03 ms | 779.88 us | 4.52 ms | 3.43 ms | 788.94 us | 347.40 us | 278.70 us | 222.53 us | 161.92 us | 67.76 us | 1.01 ms | 840.15 us | 448.46 us | 356.84 us | 478.19 us | 394.96 us | 364.36 us | 303.34 us | 391.62 us | 271.84 us | 95.23 us | 266.46 us | 189.23 us |
| uniswap-1 | 582.25 us | 281.18 us | **239.32 us** | 187.21 us | 1.22 ms | 958.62 us | 6.18 ms | 5.04 ms | 1.05 ms | 425.38 us | 348.33 us | 259.81 us | 197.93 us | 97.97 us | 1.14 ms | 969.29 us | 549.39 us | 471.43 us | 601.61 us | 514.41 us | 434.58 us | 382.52 us | 459.41 us | 332.50 us | 118.62 us | 314.51 us | 228.93 us |
| uniswap-2 | 456.00 us | 163.32 us | **147.87 us** | 94.73 us | 774.59 us | 516.30 us | 4.25 ms | 3.01 ms | 605.13 us | 265.06 us | 195.57 us | 174.50 us | 113.17 us | 44.20 us | 756.74 us | 580.60 us | 322.53 us | 243.99 us | 344.97 us | 260.61 us | 291.23 us | 229.49 us | 323.48 us | 197.71 us | 58.40 us | 207.00 us | 128.76 us |
| uniswap-3 | 2.15 ms | 1.19 ms | **1.03 ms** | 739.00 us | 5.01 ms | 4.26 ms | 24.26 ms | 21.05 ms | 3.92 ms | 1.68 ms | 1.48 ms | 1.08 ms | 883.49 us | 437.92 us | 5.33 ms | 4.50 ms | 2.20 ms | 1.84 ms | 2.37 ms | 2.06 ms | 1.78 ms | 1.61 ms | 1.91 ms | 1.56 ms | 447.20 us | 1.20 ms | 958.99 us |
| uniswap-4 | 502.02 us | 246.83 us | **182.05 us** | 137.03 us | 1.03 ms | 771.78 us | 4.64 ms | 3.62 ms | 660.85 us | 330.53 us | 266.38 us | 213.23 us | 155.88 us | 48.21 us | 1.07 ms | 923.17 us | 393.32 us | 326.10 us | 429.12 us | 350.72 us | 400.92 us | 323.95 us | 391.88 us | 289.08 us | 84.70 us | 266.22 us | 199.14 us |
| uniswap-5 | 1.72 ms | 812.16 us | **698.63 us** | 500.80 us | 3.49 ms | 2.86 ms | 16.11 ms | 12.65 ms | 2.50 ms | 1.15 ms | 945.90 us | 757.79 us | 571.69 us | 279.57 us | 3.68 ms | 3.15 ms | 1.51 ms | 1.18 ms | 1.58 ms | 1.31 ms | 1.26 ms | 1.09 ms | 1.30 ms | 941.64 us | 302.21 us | 862.72 us | 634.09 us |
| uniswap-6 | 491.83 us | 240.27 us | **182.05 us** | 135.88 us | 971.65 us | 756.32 us | 4.44 ms | 3.53 ms | 610.26 us | 314.01 us | 256.37 us | 204.28 us | 148.25 us | 48.57 us | 1.01 ms | 852.15 us | 387.92 us | 305.94 us | 415.34 us | 337.43 us | 378.97 us | 317.70 us | 382.86 us | 277.22 us | 84.99 us | 250.69 us | 186.62 us |
| vesting-1 | 649.91 us | 250.15 us | **218.08 us** | 149.34 us | 1.13 ms | 778.33 us | 5.87 ms | 4.20 ms | 875.09 us | 390.85 us | 295.52 us | 257.86 us | 173.67 us | 79.60 us | 1.13 ms | 874.81 us | 486.95 us | 360.85 us | 526.75 us | 405.39 us | 414.23 us | 340.59 us | 459.02 us | 284.49 us | 98.62 us | 303.93 us | 194.50 us |

## VMs in this benchmark

| VM | Language | Runtime | Execution model | Version | Source | Home | Used by | Badges | Note |
|---|---|---|---|---|---|---|---|---|---|
| Scalus CEK (Scala / JVM) | Scala | GraalVM | Interpreter (CEK) | [v1.5.0](https://github.com/scalus3/scalus/releases/tag/v1.5.0) | [scalus3/scalus](https://github.com/scalus3/scalus) | [scalus.org](https://scalus.org) | [Hydrozoa](https://github.com/cardano-hydrozoa/hydrozoa) (L2), [Bifrost](https://github.com/FluidTokens/ft-bifrost-bridge) (bridge), [Cardano Client Lib](https://github.com/bloxbean/cardano-client-lib) (SDK), [Yaci Store](https://github.com/bloxbean/yaci-store) (indexer), [Yaci DevKit](https://github.com/bloxbean/yaci-devkit) (dev tool) | - | - |
| Plutigo (Go) | Go | native | Interpreter (CEK) | [v0.13.1](https://github.com/blinklabs-io/plutigo/releases/tag/v0.13.1) | [blinklabs-io/plutigo](https://github.com/blinklabs-io/plutigo) | - | [Dingo](https://github.com/blinklabs-io/dingo) (node) | - | - |
| amaru-uplc (Rust) | Rust | native | Interpreter (AST walker) | [amaru-uplc 0.4.0](https://github.com/pragma-org/amaru/tree/ddd3fdfc1c01b29d09a4dd59f4ecd2872062153b/crates/amaru-uplc) | [pragma-org/amaru](https://github.com/pragma-org/amaru) | - | [Amaru](https://github.com/pragma-org/amaru) (node) | - | - |
| plutus-core (Haskell / GHC) | Haskell | GHC | Interpreter (CEK) | [1.71.0.0](https://github.com/IntersectMBO/plutus/releases/tag/1.71.0.0) | [IntersectMBO/plutus](https://github.com/IntersectMBO/plutus) | [plutus.cardano.intersectmbo.org](https://plutus.cardano.intersectmbo.org) | [cardano-node](https://github.com/IntersectMBO/cardano-node) (node) | - | - |
| Scalus.js CEK (Scala.js / Node V8) | Scala.js | Node (V8) | Interpreter (CEK) | [scalus 1.5.0 (npm)](https://github.com/scalus3/scalus/releases/tag/v1.5.0) | [scalus3/scalus](https://github.com/scalus3/scalus) | [scalus.org](https://scalus.org) | [Lucid Evolution](https://github.com/Anastasia-Labs/lucid-evolution) (SDK), [MeshJS](https://github.com/MeshJS/mesh) (SDK), [Evolution SDK](https://github.com/IntersectMBO/evolution-sdk) (SDK) | - | - |
| Aiken uplc (Rust) | Rust | native | Interpreter (CEK) | [v1.1.24](https://github.com/aiken-lang/aiken/releases/tag/v1.1.24) | [aiken-lang/aiken](https://github.com/aiken-lang/aiken) | [aiken-lang.org](https://aiken-lang.org) | [Aiken](https://aiken-lang.org) (compiler), [Blaze SDK](https://github.com/butaneprotocol/blaze-cardano) (SDK) | - | Aiken v1.1.24 copies the CEK environment on every lambda application (quadratic in recursion depth). aiken main fixes it (PRs [#1451](https://github.com/aiken-lang/aiken/pull/1451), [#1452](https://github.com/aiken-lang/aiken/pull/1452): coop-6 92 ms -> 1.2 ms), but no release contains the fix yet. |
| Aiken uplc WASM (Rust → WASM / Node V8) | Rust → WASM | Node (V8) | Interpreter (CEK) | [@lucid-evolution/uplc 0.4.0](https://github.com/Anastasia-Labs/lucid-evolution/releases/tag/@lucid-evolution/uplc@0.4.0) | [Anastasia-Labs/lucid-evolution](https://github.com/Anastasia-Labs/lucid-evolution) | [anastasia-labs.github.io/lucid-evolution](https://anastasia-labs.github.io/lucid-evolution/) | [Lucid Evolution](https://github.com/Anastasia-Labs/lucid-evolution) (SDK) | decode cached (by the library) | Built from [colll78/aiken](https://github.com/colll78/aiken) (aiken main plus fixes), which includes the CEK fixes that v1.1.24 lacks. |
| Scalus JIT (Scala / JVM) | Scala | GraalVM | JIT compiler (UPLC → JVM bytecode) | [v1.5.0](https://github.com/scalus3/scalus/releases/tag/v1.5.0) | [scalus3/scalus](https://github.com/scalus3/scalus) | [scalus.org](https://scalus.org) | - | experimental: no downstream user, decode and compile excluded | - |
| blaze-plutus (TypeScript / Node V8) | TypeScript | Node (V8) | Interpreter (CEK) | [@blaze-cardano/plutus 0.1.1](https://github.com/butaneprotocol/blaze-cardano/releases/tag/@blaze-cardano/plutus@0.1.1) | [butaneprotocol/blaze-cardano](https://github.com/butaneprotocol/blaze-cardano) | [blaze.butane.dev](https://blaze.butane.dev) | - | experimental: no downstream user | - |
| Chrysalis (C# / .NET JIT) | C# | .NET 10 (JIT) | Interpreter (CEK) | [Chrysalis.Plutus 1.7.14-alpha (NuGet)](https://www.nuget.org/packages/Chrysalis.Plutus/1.7.14-alpha) | [SAIB-Inc/Chrysalis](https://github.com/SAIB-Inc/Chrysalis) | - | - | experimental: pre-release only | - |
| Chrysalis AOT (C# / .NET AOT) | C# | .NET 10 (NativeAOT) | Interpreter (CEK) | [Chrysalis.Plutus 1.7.14-alpha (NuGet)](https://www.nuget.org/packages/Chrysalis.Plutus/1.7.14-alpha) | [SAIB-Inc/Chrysalis](https://github.com/SAIB-Inc/Chrysalis) | - | - | experimental: pre-release only | - |
| Julc Java CEK (Java / JVM) | Java | GraalVM | Interpreter (CEK) | [v0.1.0-pre19](https://github.com/bloxbean/julc/releases/tag/v0.1.0-pre19) | [bloxbean/julc](https://github.com/bloxbean/julc) | - | - | experimental: pre-release only | - |
| Plutuz (Zig) | Zig | native | Interpreter (CEK) | [main 33b812d](https://github.com/utxo-company/plutuz/commit/33b812d) | [utxo-company/plutuz](https://github.com/utxo-company/plutuz) | - | - | experimental: no release | - |
| llvm-uplc JIT (C++ / LLVM) | C / C++ | native (LLVM 22 LLJIT) | JIT compiler (UPLC → native code) | [main 6bcef67](https://github.com/SeungheonOh/llvm-uplc/commit/6bcef67) | [SeungheonOh/llvm-uplc](https://github.com/SeungheonOh/llvm-uplc) | - | - | outdated cost model, experimental: outdated, decode and compile excluded | - |
| amaru-uplc BC (fork) (Rust) | Rust | native | Bytecode VM (UPLC → bytecode) | [fork 069cef5](https://github.com/jonathanlim222/uplc/commit/069cef5) | [jonathanlim222/uplc](https://github.com/jonathanlim222/uplc) | - | - | experimental: no release | - |

---
Harness commit: [`bb5fae69e`](https://github.com/lantr-io/plutus-vm-benchmark/commit/bb5fae69e36c80a8f0038b40586a7ff17bd4df00)

*Plutus VM Benchmark – maintained by [Lantr](https://lantr.io) – Alexander Nemish. Forked from [SAIB-Inc/cardano-plutus-vm-benchmark](https://github.com/SAIB-Inc/cardano-plutus-vm-benchmark) by SAIB Inc. and contributors. MIT License, original work © 2025 SAIB Inc., © 2026 Lantr. Source: [lantr-io/plutus-vm-benchmark](https://github.com/lantr-io/plutus-vm-benchmark)*