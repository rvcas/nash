# Nash

A programming language targeting Untyped Plutus Core (UPLC), starting with an aggressive Data-Oriented Design (DOD) UPLC virtual machine written in [Blood](https://blood-lang.org).

## Workspace Layout

- `workspace.blood` — Blood workspace root (`members: ["packages/uplc"]`).
- `packages/uplc/` — Data-oriented linearized-bytecode UPLC virtual machine (`namespace uplc`):
  - `src/types.blood` — Hash-consed SoA `TypePool` (`TypeNode.SoA`), `Version`, `PlutusVersion`, and Batch 1–2 builtin metadata (tags `0..=51`).
  - `src/val.blood` — Packed 64-bit `Val` (4-bit tag + 60-bit inline `SmallInt`, zero-alloc `Lam`/`Delay` closures, direct `(offset, len)` byte/str slab slices, zero-alloc `Builtin0`, dense `u32` SoA handles).
  - `src/arena.blood` — Unified `VmArena` with `@derive(Copy, std.SoA)` pools (`EnvNode.SoA` Myers random-access De Bruijn stack, `Frame.SoA`, `DataNode.SoA`, `ListVal.SoA`/`ListCell.SoA`, `PairVal.SoA`, `ConstrVal.SoA`, `BuiltinPartial.SoA`) and O(1) warm `reset_to(ArenaMark)` reuse.
  - `src/ast.blood` — Flat SoA `ProgramAst` (`TermNode.SoA`) with iterative De Bruijn closed-term scope checking.
  - `src/cbor_data.blood` — Appendix B Plutus `Data` CBOR encoder and decoder (64-byte chunked byte strings, tags 121–127 / 1280–1400 / 102, tags 2/3 bignums, canonical `serialiseData`).
  - `src/flat.blood` — Appendix C bit-level Flat binary encoder and decoder directly over `ProgramAst` and `VmArena`.
  - `src/text.blood` — Textual UPLC parser (named lexical scoping -> De Bruijn, comments, constants, nested `Data`, `constr`/`case`) and runtime `Val` formatter.
  - `src/ir.blood` — 8-byte fixed-width linearized bytecode IR (`Instr`, `ProgramIR`), AST-to-IR compiler with exact-CEK superinstructions (`OP_FORCE_BUILTIN`, `OP_FORCE_VAR`, `OP_APPLY_VAR/CONST/LAM/DELAY`), and disassembler.
  - `src/budget.blood` — `ExBudget`, Plutus V1/V2/V3 step cost models, and Batch 1–2 builtin costing functions.
  - `src/crypto.blood` — `uplc.Crypto` Blood service and pure-Blood `PureCrypto` default layer (zero C FFI, native + WASM portable).
  - `src/builtins.blood` — All 52 Batch 1–2 built-in functions (tags `0..=51`) with 60-bit `SmallInt` fast paths, `BigInt` slow paths, and zero-copy `ByteString`/`Data` operations.
  - `src/vm.blood` — Linearized bytecode CEK dispatch loop (`run_ir`, `eval_text`, `eval_flat`).
  - `src/vm_tests.blood` — Conformance tests, differential raw-IR vs optimized-IR parity tests (exact output + exact `ExBudget`), Flat roundtrips, and `@budget(max_heap_allocs: 0)` warm zero-allocation checks.
  - `src/bench.blood` — `blood bench` benchmark suite.

## Workflow

```sh
blood test                      # inner loop (incremental verdict cache)
blood check                     # full type & ownership gate
blood lint packages/uplc/src/   # zero-warning lint gate
blood bench                     # microbenchmarks (raw IR vs opt IR, SOP, Data+CBOR, Flat)
```

## Conventions

- Keep all hot-path runtime values in 64-bit `Val` and contiguous `@derive(Copy, std.SoA)` arenas; avoid `Box<T>` and recursive heap enums.
- Every IR optimization MUST preserve 100% exact CEK semantics, evaluation order, error behavior, and `ExBudget` parity against `compile_ir(ast, false)`.
- Keep crypto behind the `uplc.Crypto` service with pure-Blood `PureCrypto` as the default layer so native FFI layers remain optional and WASM builds stay zero-FFI.
- Write `pub` on exported items/fields and `priv` on internal helpers; keep `blood check` and `blood lint packages/uplc/src/` clean with zero warnings.
