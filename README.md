# Nash

A programming language targeting Untyped Plutus Core (UPLC), built in [Blood](https://blood-lang.org).

## Phase 1: Data-Oriented UPLC Virtual Machine (`packages/uplc`)

`packages/uplc` implements an aggressive Data-Oriented Design (DOD) Untyped Plutus Core virtual machine featuring:

- **Packed 64-bit `Val`**: 4-bit tag + 60-bit payload fitting in a single register — inline signed 60-bit `SmallInt`, zero-allocation `Lam` and `Delay` closures, direct `(offset, len)` slices into immutable byte/string slabs, zero-allocation unapplied/forced `Builtin0` state, `Array`, and `VAL_EXT` sub-tagged handles for `Value` and BLS12-381 elements.
- **Linearized 8-byte Bytecode IR (`ProgramIR`)**: compiles flat SoA `ProgramAst` into a straight-line 8-byte instruction stream (8 instructions per 64-byte cache line) with left-spine fallthrough and exact-CEK, ExBudget-identical superinstructions (`OP_FORCE_BUILTIN`, `OP_FORCE_VAR`, `OP_APPLY_VAR`, `OP_APPLY_CONST`, `OP_APPLY_LAM`, `OP_APPLY_DELAY`).
- **Contiguous SoA Arenas (`VmArena`)**: packed 16-byte hot stack/env `Vec`s (Myers random-access De Bruijn environment with `O(1)` extend/index-1 lookup and `O(log d)` deep lookup, plus explicit CEK frame stack) and `@derive(Copy, std.SoA)` pools for Plutus `Data`, persistent `O(1)` lists, pairs, SOP constructors, arrays, canonical sorted `Value` tables (inline signed 128-bit `I128`), and partial builtin applications — with `O(1)` warm `reset_to(ArenaMark)` reuse (`@budget(max_heap_allocs: 0)` verified).
- **Appendix B & C Codecs + Textual UPLC**: bit-level Flat binary encoder/decoder with De Bruijn scope checking (including `array`, `value`, and Appendix C.3.4 BLS12-381 constant rejection), canonical Cardano CBOR Plutus `Data` encoder/decoder (64-byte chunked byte strings, tags 121–127 / 1280–1400 / 102, tags 2/3 bignums), and textual UPLC parser/formatter.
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

| Benchmark | Median | Peak RSS |
|---|---:|---:|
| `uplc.bench_value_ops` | 958 ns | 1.6 MiB |
| `uplc.bench_data_serialise_blake2b` | 1.51 µs | 1.5 MiB |
| `uplc.bench_flat_decode_and_compile` | 4.61 µs | 1.6 MiB |
| `uplc.bench_sop_loop_100` | 84.0 µs | 1.6 MiB |
| `uplc.bench_secp256k1_schnorr` (pure Blood) | 169.6 µs | 1.5 MiB |
| `uplc.bench_fib15_opt_ir` | 1.24 ms | 2.0 MiB |
| `uplc.bench_fib15_raw_ir` | 1.46 ms | 2.0 MiB |
| `uplc.bench_bls12_381_pairing` (pure Blood) | 10.9 ms | 1.5 MiB |

