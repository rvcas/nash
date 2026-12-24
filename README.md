# Nash

A programming language targeting Untyped Plutus Core (UPLC), built in [Blood](https://blood-lang.org).

## Phase 1: Data-Oriented UPLC Virtual Machine (`packages/uplc`)

`packages/uplc` implements an aggressive Data-Oriented Design (DOD) Untyped Plutus Core virtual machine featuring:

- **Packed 64-bit `Val`**: 4-bit tag + 60-bit payload fitting in a single register — inline signed 60-bit `SmallInt`, zero-allocation `Lam` and `Delay` closures, direct `(offset, len)` slices into immutable byte/string slabs, zero-allocation unapplied/forced `Builtin0` state, `Array`, and `VAL_EXT` sub-tagged handles for `Value` and BLS12-381 elements.
- **Linearized 8-byte Bytecode IR (`ProgramIR`)**: compiles compact 12-byte `ProgramAst` nodes into a straight-line 8-byte instruction stream (8 instructions per 64-byte cache line) with left-spine fallthrough and 12 exact-CEK, ExBudget-identical superinstructions (`OP_FORCE_BUILTIN`, `OP_FORCE_VAR`, `OP_FORCE_DELAY`, `OP_APPLY_VAR`, `OP_APPLY_CONST`, `OP_APPLY_LAM`, `OP_APPLY_DELAY`, `OP_APPLY_LAMBDA`, `OP_LET_VAR`, `OP_LET_CONST`, `OP_LET_LAM`, `OP_LET_DELAY`).
- **Tight Uniform CEK Loop (`run_ir_uniform`)**: nested Compute/Return dispatch loops (zero mode flag), `slippage = 200` step-budget batching (exact Plutus ExBudget semantics), in-place frame overwrite (`FRAME_APPLY_ARG` -> `FRAME_APPLY_FUN`), and out-of-line cold builtin/`case`/deep-env helpers to keep the hot loop L1i-resident.
- **Contiguous SoA Arenas (`VmArena`)**: packed 16-byte hot stack/env `Vec`s (Myers random-access De Bruijn environment with inline `O(1)` index-1/2 lookup and `O(log d)` deep lookup, plus explicit CEK frame stack) and `@derive(Copy, std.SoA)` pools for Plutus `Data` (zero-alloc `unConstrData`/`unMapData`/`unListData`/`constrData`/`mapData`/`listData` + leaf fast paths), persistent `O(1)` lists, pairs, SOP constructors, arrays, canonical sorted `Value` tables (inline signed 128-bit `I128`), and partial builtin applications — with `O(1)` warm `reset_to(ArenaMark)` reuse (`@budget(max_heap_allocs: 0)` verified).
- **Appendix B & C Codecs + Textual UPLC**: 64-bit shift-register Flat binary decoder/encoder with inline De Bruijn scope checking, direct-to-slab byte/string/CBOR `Data` decoding (single-chunk zero-copy CBOR slices, reusable scratch buffers), canonical Cardano CBOR Plutus `Data` codec (64-byte chunked byte strings, tags 121–127 / 1280–1400 / 102, tags 2/3 bignums), and textual UPLC parser/formatter.
- **Full Nov 2026 Formal Spec Coverage (All 106 Builtins, Batches 1–7)**:
  - **Batches 1–2 (`0..=51`)**: integers, bytestrings, SHA-256, SHA3-256, BLAKE2b-256, Ed25519, strings, control, pairs, lists, `Data`, `serialiseData`.
  - **Batch 3 (`52..=53`)**: secp256k1 ECDSA (strict LOW-S) & BIP-340 Schnorr.
  - **Batch 4 (`54..=74`)**: BLS12-381 G1/G2/Pairing + RFC 9380 `hashToGroup`, Keccak-256, BLAKE2b-224, `integerToByteString`, `byteStringToInteger`.
  - **Batch 5 (`75..=86`)**: all 11 bitwise bytestring operations + RIPEMD-160.
  - **Batch 6 (`87..=100`)**: `expModInteger`, `dropList`, `array` builtins, BLS12-381 G1/G2 `multiScalarMul`, CIP-0153 `Value` builtins.
  - **Batch 7 (`101..=105`)**: `multiIndexArray`, CIP-0168 `policies`, `assetCount`, `keepPolicies`, `dropPolicies`.
  - **SOP & Casing on Built-in Constants (Table 4.8)**: `constr`/`case` plus casing on `unit`, `bool`, `integer`, `list`, `pair`, and UPLC `1.2.0+` `data` (`Constr`).
- **Pluggable Crypto Service (`uplc.Crypto`)**: 100% pure-Blood `PureCrypto` default layer (including pure-Blood RIPEMD-160, secp256k1, and Montgomery CIOS BLS12-381 — zero C FFI, native + WebAssembly portable), swappable with native FFI layers via Blood's `provide` effect system.

## Commands

```sh
blood check                     # Type & ownership verification
blood lint packages/uplc/src/   # Zero-warning lint gate
blood test                      # Conformance, differential raw-vs-opt IR, and zero-alloc tests
blood bench                     # Microbenchmarks (-O3)
```

## Benchmarks (Blood `0.0.21`, Linux x86-64-v3, `-O3`)

### Real-World 89 Plutus Mainnet Validator Suite (`plutigo/tests/bench/*.flat`, 20-iter medians, full ExBudget)

| Engine | Eval Sum | Eval Geomean | Decode+Compile | End-to-End Sum | E2E Geomean | Nash Script Wins (Eval / E2E) |
|---|---:|---:|---:|---:|---:|---:|
| **Nash (`packages/uplc`, Blood)** | **32.51 ms** | **293.1 µs** | **19.91 ms** | **52.41 ms** | **501.1 µs** | — |
| Plutigo (Go 1.26) | 52.63 ms | 483.2 µs | 23.24 ms | 75.88 ms | 731.3 µs | **89/89** (1.62×) / **89/89** (1.45×) |
| Amaru `uplc-turbo` (Rust Bytecode) | 55.69 ms | 516.1 µs | 23.08 ms | 78.77 ms | 763.9 µs | **89/89** (1.71×) / **89/89** (1.50×) |
| Amaru `uplc` (Rust AST CEK) | 80.43 ms | 736.5 µs | 17.91 ms | 98.34 ms | 931.9 µs | **89/89** (2.47×) / **89/89** (1.88×) |
| Plutuz (Zig 0.15.2 `ReleaseFast`) | 77.52 ms | 693.2 µs | 31.33 ms | 108.85 ms | 1026.5 µs | **89/89** (2.38×) / **89/89** (2.08×) |

- **89/89 scripts pass** with **0 `mem` diffs** against Plutigo and Haskell `uplc` `1.73.0.0`.
- Nash's **End-to-End** total (**52.41 ms**, including Flat decode + De Bruijn scope check + CBOR `Data` decode + IR compile + VM eval) is faster than both Plutigo's (**52.63 ms**) and Amaru `uplc-turbo`'s (**55.69 ms**) **Eval-only** totals.

### Microbenchmarks (`blood bench`)

| Benchmark | Median | Peak RSS |
|---|---:|---:|
| `uplc.bench_value_ops` | 883 ns | 1.5 MiB |
| `uplc.bench_data_serialise_blake2b` | 1.41 µs | 1.6 MiB |
| `uplc.bench_flat_decode_and_compile` | 3.03 µs | 1.6 MiB |
| `uplc.bench_sop_loop_100` | 65.2 µs | 1.6 MiB |
| `uplc.bench_secp256k1_schnorr` (pure Blood) | 166.2 µs | 1.5 MiB |
| `uplc.bench_fib15_opt_ir` | 1.00 ms | 1.9 MiB |
| `uplc.bench_fib15_raw_ir` | 1.21 ms | 2.0 MiB |
| `uplc.bench_bls12_381_pairing` (pure Blood) | 11.3 ms | 1.5 MiB |


