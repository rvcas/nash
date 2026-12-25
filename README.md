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
- **Dynamic Cardano Ledger Cost Models & Protocol Gating (`CostModel`)**: flat inline `[BuiltinCostModel; 106]` table (zero pointers, zero heap allocs, `CF_CONST` O(1) bypass, saturating `SatInt` arithmetic), supporting `CostModel.from_ledger_params` for V1 (351), V2 (351), and V3/V4 (369) positional ledger arrays with Plutus `maxBound` short-list fill, `SemanticsVariant` A–E overrides, and O(1) `PlutusVersion × ProtocolVersion` (Alonzo PV5 through Dijkstra PV12) builtin and `Data`-case gating.
- **Pluggable Crypto Service (`uplc.Crypto`)**: 100% pure-Blood `PureCrypto` default layer (including pure-Blood RIPEMD-160, secp256k1, and Montgomery CIOS BLS12-381 — zero C FFI, native + WebAssembly portable), swappable with native FFI layers via Blood's `provide` effect system.

## Phase 2: Nash Language & Compiler (`packages/nash`)

`packages/nash` implements the **Nash** smart-contract language and compiler targeting **UPLC 1.2+** directly (full spec in [`DESIGN.md`](DESIGN.md)):

- **Minimal, Declarative Surface Language**: Indentation-based syntax, HM type inference with generic user types and bidirectional lambda inference, 1-bit failure effect (`fn` total vs `fn?` failable vs `script`), two-continuation CPS (`holds`, `opt`, `else`), pipe-to-last (`|>`) with `_` partial application, and `@list` / `@map` / `@transparent` CBOR `Data` codecs.
- **Provenance-Driven Decoding**: `let` (total), `let!` (trusted zero-copy `RawData`), `let?` (shallow/lazy outer-tag & arity checked), `let*` (deep recursive single-pass validation including cyclic types), and pure total `data.is_valid(d) -> Bool`.
- **First-Class Queries, Fusion, & Lints**: `some`, `only`, `all`, `none`, `sum`, `count`, `fold`, `by idx`, and `xs[i] where P` with vertical + horizontal multi-query fusion (e.g. `only` + `sum` over `tx.outputs` compiled into a single UPLC 1.2 `case` traversal), cost-driven `listToArray` + `indexArray` hoisting guided by Plutus V4's `CostModel`, demand-driven `RawData` / `Projected` / `Native` representation inference with boundary specialization, and smart-contract query lints (`nash::lint::some_continuing_output`, `nash::lint::linear_scan_indexable`).
- **Slotted E-Graph Optimizer & Content Addressing**: Alpha-equivalent Slotted E-Graph rewriting with `CostModel`-weighted extraction (`balanced | budget | size`), alpha-normalized semantic BLAKE2b-256 hashing, pure-Blood `bsqlite` `.nash/store.db` artifact & test-delta caching, and compile-time `script_bytes(...)` DAG folding on `packages/uplc`.
- **Module System & Bundled Stdlib**: Three disjoint import roots (bundled stdlib, package-local `~/`, external `@author/package` with `nash.json` + `nash.lock` BLAKE2b-256 pinning), canonical 3-section sorted `nash fmt`, full UPLC 1.2 stdlib (`int`, `bytes`, `bytes/bits`, `string`, `list`, `array`, `pair`, `map`, `value`, `data`, `crypto/*`, `option`, `debug`), plus 9 ordinary Nash-source bundled Plutus V3/V4 modules (`cardano`, `cardano/address`, `cardano/assets`, `cardano/certificate`, `cardano/context`, `cardano/governance`, `cardano/interval`, `cardano/mock`, `cardano/transaction`).
- **In-Process Testing, `@budget`, Profiling, & Fuzzing**: Executes `test` and type-driven `fuzz` properties (with deterministic `--seed` and automatic shrinking) directly on `packages/uplc`, enforcing `@budget(cpu, mem, size)` ceilings and offering per-constraint ExBudget attribution via `nash test --profile`.
- **Runnable Examples (`examples/`)**: [`examples/escrow`](examples/escrow), [`examples/multisig`](examples/multisig), [`examples/vesting`](examples/vesting), [`examples/dex`](examples/dex) (fused `only`+`sum` AMM pool + compile-time `script_bytes` LP minting policy), and [`examples/governance`](examples/governance) (Conway voting/certifying/rewarding/proposing guardrail).

## Commands

```sh
blood check                                          # Type & ownership verification (uplc + nash)
blood lint packages/uplc/src/ packages/nash/src/     # Zero-warning lint gate
blood test                                           # UPLC conformance/differential + Nash compiler tests
blood bench                                          # UPLC VM microbenchmarks (-O3)
```

Nash CLI (`packages/nash/src/main.blood`):

```sh
nash check <path> [--release] [--semantic-hash] [-O balanced|budget|size] [--no-opt]
nash build <path> [--release] [-O balanced|budget|size] [--no-opt] [--no-cache]
nash test  <path> [--release] [-O balanced|budget|size] [--no-opt] [--no-cache] [--fuzz-runs N] [--seed S] [--profile]
nash fmt   <path> [--check]
```

## Conformance & Benchmarks (`packages/uplc`, Blood `0.0.22`, Linux x86-64-v3, `-O3`)

- **Upstream `IntersectMBO/plutus` Conformance (`1.73.0.0`)**: **1,097 / 1,097** released V1–V4 tests pass (**791/791** exact `cpu` AND `mem` budget matches with **0 diffs**, **240/240** eval failures, **66/66** parse failures; the remaining 5 unreleased `dropList` counting-mode cases properly hit `.OutOfBudget` in restricting mode).

### Real-World 89 Plutus Mainnet Validator Suite (`plutigo/tests/bench/*.flat`, 20-iter medians, full dynamic `CostModel` ExBudget)

| Engine | Eval Sum | Eval Geomean | Decode+Compile | End-to-End Sum | E2E Geomean | Nash Script Wins (Eval / E2E) |
|---|---:|---:|---:|---:|---:|---:|
| **Nash (`packages/uplc`, Blood)** | **33.35 ms** | **298.3 µs** | **20.12 ms** | **53.48 ms** | **507.9 µs** | — |
| Plutigo (Go 1.26) | 52.63 ms | 483.2 µs | 23.24 ms | 75.88 ms | 731.3 µs | **89/89** (1.58×) / **89/89** (1.42×) |
| Amaru `uplc-turbo` (Rust Bytecode) | 55.69 ms | 516.1 µs | 23.08 ms | 78.77 ms | 763.9 µs | **89/89** (1.67×) / **89/89** (1.47×) |
| Amaru `uplc` (Rust AST CEK) | 80.43 ms | 736.5 µs | 17.91 ms | 98.34 ms | 931.9 µs | **89/89** (2.41×) / **89/89** (1.84×) |
| Plutuz (Zig 0.15.2 `ReleaseFast`) | 77.52 ms | 693.2 µs | 31.33 ms | 108.85 ms | 1026.5 µs | **89/89** (2.32×) / **89/89** (2.04×) |

- **89/89 mainnet validators pass** with **0 `cpu` diffs AND 0 `mem` diffs** against Plutigo and Haskell `uplc` `1.73.0.0`.
- Nash's **End-to-End** total (**53.48 ms**, including Flat decode + De Bruijn scope check + CBOR `Data` decode + IR compile + dynamic-cost-model VM eval) is faster than Amaru `uplc-turbo`'s (**55.69 ms**) **Eval-only** total and essentially ties Plutigo's (**52.63 ms**) **Eval-only** total.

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


