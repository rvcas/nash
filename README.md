# Nash

A programming language targeting Untyped Plutus Core (UPLC), built in [Blood](https://blood-lang.org).

## Phase 1: Data-Oriented UPLC Virtual Machine (`packages/uplc`)

`packages/uplc` implements an aggressive Data-Oriented Design (DOD) Untyped Plutus Core virtual machine featuring:

- **Packed 64-bit `Val`**: 4-bit tag + 60-bit payload fitting in a single register — inline signed 60-bit `SmallInt`, zero-allocation `Lam` and `Delay` closures, direct `(offset, len)` slices into immutable byte/string slabs, zero-allocation unapplied/forced `Builtin0` state, and dense `u32` handles into SoA arenas.
- **Linearized 8-byte Bytecode IR (`ProgramIR`)**: compiles flat SoA `ProgramAst` into a straight-line 8-byte instruction stream (8 instructions per 64-byte cache line) with left-spine fallthrough and exact-CEK, ExBudget-identical superinstructions (`OP_FORCE_BUILTIN`, `OP_FORCE_VAR`, `OP_APPLY_VAR`, `OP_APPLY_CONST`, `OP_APPLY_LAM`, `OP_APPLY_DELAY`).
- **Contiguous SoA Arenas (`VmArena`)**: `@derive(Copy, std.SoA)` pools for Myers random-access De Bruijn environments (`O(1)` extend, `O(1)` index-1 lookup, `O(log d)` deep lookup), explicit CEK frame stack, Plutus `Data`, persistent `O(1)` lists, pairs, SOP constructors, and partial builtin applications — with `O(1)` warm `reset_to(ArenaMark)` reuse (`@budget(max_heap_allocs: 0)` verified).
- **Appendix B & C Codecs + Textual UPLC**: bit-level Flat binary encoder/decoder with De Bruijn scope checking, canonical Cardano CBOR Plutus `Data` encoder/decoder (64-byte chunked byte strings, tags 121–127 / 1280–1400 / 102, tags 2/3 bignums), and textual UPLC parser/formatter.
- **Batch 1–2 Builtins & ExBudget Accounting**: all 52 Batch 1–2 built-in functions (tags `0..=51`), Plutus V1/V2/V3 cost models, and `constr`/`case` SOP support.
- **Pluggable Crypto Service (`uplc.Crypto`)**: pure-Blood `PureCrypto` default layer (zero C FFI, native + WebAssembly portable), swappable with native FFI layers via Blood's `provide` effect system.

## Commands

```sh
blood check                     # Type & ownership verification
blood lint packages/uplc/src/   # Zero-warning lint gate
blood test                      # Conformance, differential raw-vs-opt IR, and zero-alloc tests
blood bench                     # Microbenchmarks (-O3)
```

## Baseline Benchmarks (Blood `0.0.21`, Linux x86-64-v3, `-O3`)

| Benchmark | Median | Peak RSS |
|---|---:|---:|
| `uplc.bench_data_serialise_blake2b` | 1.32 µs | 1.3 MiB |
| `uplc.bench_flat_decode_and_compile` | 4.03 µs | 1.3 MiB |
| `uplc.bench_sop_loop_100` | 71.7 µs | 1.3 MiB |
| `uplc.bench_fib15_opt_ir` | 1.17 ms | 1.8 MiB |
| `uplc.bench_fib15_raw_ir` | 1.29 ms | 1.8 MiB |

