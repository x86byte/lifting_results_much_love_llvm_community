# Translucid — x86-64 to LLVM IR Results

Measured output from [Translucid](https://github.com/x86byte/Translucid) (pure C++23, Capstone only, zero LLVM link/build dependency, `3.9 MB` standalone Linux binary).

```text
binary -> translucid --emit-ll out.ll -> LLVM IR
```

## Real-World Stripped Linux Libraries

All 11 libraries pass `opt -passes=verify` on LLVM 21 as emitted.

| Library | Lift Time | Functions / Blocks / Instructions | Complete | Unhandled | IR Size | Verify |
|---|---:|---|---:|---:|---:|---|
| `libz.so.1.3.1` | 193 ms | 143 / 3,652 / 23,072 | yes | 0 | 5.16 MB | PASS |
| `liblz4.so.1.10.0` | 373 ms | 155 / 6,450 / 38,183 | yes | 0 | 7.38 MB | PASS |
| `liblzma.so.5.8.3` | 341 ms | 324 / 5,606 / 40,925 | yes | 0 | 8.95 MB | PASS |
| `libzstd.so.1.5.7` | 1.84 s | 604 / 29,865 / 214,768 | yes | 0 | 47.90 MB | PASS |
| `libsqlite3.so.0.8.6` | 3.32 s | 2,784 / 51,724 / 327,062 | yes | 0 | 70.72 MB | PASS |
| `libcurl.so.4.8.0` | 1.67 s | 1,648 / 33,791 / 178,507 | yes | 0 | 36.51 MB | PASS |
| `libssl.so.3` | 1.97 s | 2,944 / 31,483 / 203,912 | yes | 0 | 44.18 MB | PASS |
| `libpcre2-8.so.0.14.0` | 1.40 s | 319 / 20,888 / 131,022 | yes | 1 | 25.88 MB | PASS |
| `libxml2.so.16.1.2` | 2.14 s | 2,246 / 59,280 / 303,709 | yes | 2 | 62.01 MB | PASS |
| `libm.so.6` | 1.74 s | 916 / 21,489 / 174,678 | yes | 49 | 71.71 MB | PASS |
| `libcrypto.so.3` (6.39 MB) | 30.35 s | 11,521 / 158,183 / 2,941,554 | 7 incomplete | 85 | 766.24 MB | PASS |

## AOT Native Speed (`libz.so.1.3.1`, 101 × 1 MiB)

Compiled with `clang -O2` from lifted IR. Both runs produce checksum `0x433639d`.

| Function | Translucid AOT | Native `libz.so.1.3.1` |
|---|---:|---:|
| `crc32` | 20.08 ms | 20.04 ms |
| `adler32` | 28.46 ms | 26.97 ms |

## Execution Accuracy (21,119 / 21,119)

| Corpus | Opt Levels | Passed | Lift Time |
|---|---|---:|---:|
| `bench_corpus` (int, flags, recursion, switch) | `-O1` | 3,566 / 3,566 | 7.5 ms |
| `bench_float` (f32/f64, sqrt, FMA) | `-O1` / `-O2` / `-O3` | 2,521 / 2,521 × 3 | 21.4–27.4 ms |
| `bench_simd` (SSE4.1, AVX2) | `-O1` / `-O2` / `-O3` | 446 / 446 × 3 | 17.1–29.4 ms |
| `bench_cpp` (overloads, templates, vtables) | `-O1` / `-O2` / `-O3` | 1,325 / 1,325 × 3 | 8.0–10.3 ms |
| `bench_str` (atoi, hex, memchr, hash) | `-O1` / `-O2` / `-O3` | 648 / 648 × 3 | 9.2–26.7 ms |
| `bench_re` (popcnt, clz/ctz, fn-ptr, goto) | `-O1` / `-O2` / `-O3` | 911 / 911 × 3 | 10.2–17.2 ms |

*`re` corpora substitute pure LLVM IR `i128` div/rem helpers when JIT-linked on Windows because CRT omits libgcc `__*ti3`.*

## Artifacts in This Repo

See [tests/MANIFEST.md](tests/MANIFEST.md) for committed `.c`, `.so`/`.exe`, `.cfg`, `.dis.asm.txt`, and `.ll` files (`test_add`, `test_flags`, `test_switch`, `test_fact`, `example1.exe`, `example2.out`).

```bash
translucid <binary> --emit-ll out.ll
opt -passes=verify -disable-output out.ll
```
