# Nash Language & Compiler Design Specification

**Nash** is a statically typed, chain-agnostic functional-constraint programming language that compiles directly to **Untyped Plutus Core (UPLC) 1.2+**.

It is designed around a single thesis: **keep the surface language small, declarative, and auditable, while pushing representation inference, multi-query fusion, and cost-model-guided optimization into the compiler.**

Nash is written in **Blood** and embeds [`packages/uplc`](packages/uplc/src/lib.blood) — our data-oriented, mainnet-exact UPLC virtual machine and dynamic `CostModel` — directly inside the compiler for compile-time evaluation, cost-weighted optimization, and high-speed in-process testing/fuzzing.

---

## 1. Core Principles

1. **UPLC 1.2+ Only**: Targets modern UPLC natively — SOP `constr`/`case`, native `case` on `Bool`/`Integer`/`List`/`Pair`/`Data`, native `Value` and `Array` builtins, `dropList`, bitwise ops, `expModInteger`, and full BLS12-381/crypto. Zero Plutus V1/V2 Scott-encoding baggage.
2. **Chain-Agnostic**: The compiler knows UPLC 1.2 and CBOR `Data` layouts, **not** any blockchain's ledger schema. Cardano Plutus V3/V4 (`@cardano/v4`) or any custom UPLC chain/rollup is an ordinary Nash package that automatically receives full sparse `Data` projection and query fusion.
3. **Closed, Minimal Surface**: No higher-kinded types, no user-defined type classes, no manual Big (`Data`) vs little (`Native`) representation annotations. Whole-program monomorphization removes abstraction overhead invisibly.
4. **Deterministic Fail-Fast Semantics**: Inspired by *The Verse Calculus* (ICFP 2023), stripped of general backtracking. Failure is tracked by a single effect bit (`total` vs `fail`) and compiles straight to UPLC `(error)` at the top level — zero `Bool`/`Option` wrapper tax.
5. **ExBudget-First Compilation**: Combines demand-driven `Data` projection, vertical + horizontal query fusion (*Stream Fusion* ICFP 2007 / *The Long Way to Deforestation* ICFP 2024), and a **Slotted E-Graph** optimizer (*Slotted E-Graphs* PLDI 2025) extracting against the actual Plutus `CostModel`.
6. **Content-Addressed Internals**: Alpha-normalized (De Bruijn) semantic hashing drives incremental build/test caching, lockfile package pinning, cross-module e-graph deduplication, and compile-time cross-script hashing (`script_bytes`).

---

## 2. Project Layout, `nash.json`, & Module System

### 2.1 Project Configuration (`nash.json`)
A project has a root `nash.json` and a single `"src"` directory. There is **no** Aiken-style `lib/` vs `validators/` split.

```json
{
  "name": "@rvcas/dex",
  "version": "0.1.0",
  "src": "src",
  "optimize": "balanced",
  "dependencies": {
    "@cardano/v4": "0.1.0"
  }
}
```

- `"src"` (default `"src"`) is the root of `~/`.
- `"optimize"` is `"balanced"` (default), `"budget"` (minimize CPU/Mem), or `"size"` (minimize Flat bytes).
- `nash.lock` pins external `@author/package` dependencies by canonical content hash.
- Every `script` declaration anywhere under `"src"` is implicitly public and compiled by `nash build`.

### 2.2 Files, Modules, & Visibility
- **A file is a module** (`*.nash`). There is no module header.
- Items are **private by default** unless marked `pub`. (`script` declarations are always public.)
- Package root is `<src>/mod.nash`. A directory's index is `dir/mod.nash` or a sibling `dir.nash` (Rust-style). There are no `./` relative paths and no `@/` alias.
- Every module in a package is importable by path; its `pub` items are its public API.

### 2.3 Imports Grammar
```ebnf
import        = [ 'pub' ] 'import' ( import_entry | '(' import_entry { ',' import_entry } [ ',' ] ')' ) ;
import_entry  = module_path [ 'as' lower_ident | '.' import_names ] ;
import_names  = '{' import_name { ',' import_name } [ ',' ] '}' | '*' ;
import_name   = ( lower_ident | upper_ident ) [ 'as' ( lower_ident | upper_ident ) ] ;
module_path   = raw_lower { '/' raw_lower }                        (* bundled standard library *)
              | '@' raw_lower '/' raw_lower { '/' raw_lower }      (* external package *)
              | '~' { '/' raw_lower } ;                            (* current package *)
```

Three **disjoint** roots with zero fallback between them:
1. **Bare paths** (`bytes`, `crypto/hash`, `crypto/bls12_381/g1`) — compiler-shipped stdlib (no dependency declaration).
2. **`~/`** (`~/models/user`, `~/pool.*`) — current package rooted at `"src"`.
3. **`@author/package[/...]`** (`@cardano/v4`, `@cardano/v4/tx`) — external package (`@author/package` resolves to its root `mod.nash` and binds as `package`).

### 2.4 Namespaces, Paths, & Re-Exports
- All module namespaces are lowercase `snake_case`. Modules are **not** first-class record values.
- **Value members** use `.`: `bytes.length`, `array.map`, `users.find`.
- **Types and constructors** use `::`: `v4::ScriptContext`, `v4::ScriptInfo::Spend`, `Option::Some(x)`.
- **Re-exports** use `pub import`:
  ```nash
  pub import ~/leaf.{ helper }
  pub import ~/leaf.*
  pub import bytes as codec
  pub import @cardano/v4
  ```
- **Resolution & Conflict Rules**:
  - Ordinary and implicit imports never become exports automatically.
  - Re-exports preserve the original declaration/module identity and expose `pub` items only.
  - Conflicting explicit bindings are compile errors, independent of import order.
  - Repeated imports of the same identity are idempotent.
  - An explicit binding can shadow an implicit namespace; a lexical local can shadow a namespace inside its scope.
  - Two explicit imports, or an explicit import and a module-level declaration, cannot silently collide.
- **Formatting**:
  - Consecutive imports of the same visibility format as a sorted `import ( ... )` group with three sections: stdlib → local (`~`) → external (`@`), sorted by path (aliases do not affect sorting).
  - A single entry stays ungrouped. `pub import` and `import` stay separate and never cross declarations.
  - Attached comments move with entries; standalone notes become a stable preamble.
- **Initialization Order**: Dependencies evaluate compile-time `const` definitions before their importers in canonical module-identity order, independent of import declaration order.

```nash
import (
    bytes,
    crypto/hash,

    ~/models/pool,

    @cardano/v4.{Address, InlineDatum, PolicyId, ScriptContext, Spend},
)
```

---

## 3. Surface Language & Examples

Nash uses clean, indentation-based syntax (offside rule) with explicit `assert` and `let?` so every point that can abort a validator is visually unmistakable.

### 3.1 Example: Escrow (`O(1)` Indexed Witness + Zero-Copy `Data`)
```nash
import (
    bytes,

    @cardano/v4.{Key, PubKeyHash, ScriptContext, Spend},
)

type Escrow:
  seller:      PubKeyHash
  beneficiary: PubKeyHash
  price:       Int
  deadline:    Int

type Action:
  Claim(out_idx: Int)
  Cancel

script escrow(ctx: ScriptContext):
  let? Spend(_, Option::Some(raw_datum)) = ctx.info
  let? datum: Escrow = raw_datum
  let? action: Action = ctx.redeemer
  let tx = ctx.tx

  match action:
    Action::Claim(idx) ->
      assert datum.beneficiary in tx.signatories
      assert some out in tx.outputs by idx where
        out.address.payment == Key(datum.seller) and
        out.value[#"", #""] >= datum.price

    Action::Cancel ->
      assert datum.seller in tx.signatories
      assert tx.valid_range.after(datum.deadline)
```

### 3.2 Example: DEX Pool (Horizontal Multi-Query Fusion + `only` + Native `Value`)
```nash
import (
    value,

    @cardano/v4.{Address, InlineDatum, PolicyId, ScriptContext, Spend},
)

type Pool:
  nft_policy: PolicyId
  fee_bps:    Int
  treasury:   Address

type PoolAction:
  Swap(in_idx: Int)
  Close

fn min_fee(in_val: Value, out_val: Value, bps: Int) -> Int:
  let delta = in_val[#"", #""] - out_val[#"", #""]
  (delta * bps) / 10_000

script pool(ctx: ScriptContext):
  let? Spend(own_ref, Option::Some(raw_datum)) = ctx.info
  let? datum: Pool = raw_datum
  let? action: PoolAction = ctx.redeemer
  let tx = ctx.tx

  match action:
    PoolAction::Swap(in_idx) ->
      let? own_in = tx.inputs[in_idx] where own_in.ref == own_ref

      let? own_out = only out in tx.outputs where
        out.address == own_in.output.address and
        out.value[datum.nft_policy, #""] == 1

      -- Horizontally fused with `only` above into ONE `case` traversal of `tx.outputs`
      let fee_paid = sum out.value[#"", #""]
        for out in tx.outputs
        where out.address == datum.treasury

      let? InlineDatum(next_raw) = own_out.datum
      let? next: Pool = next_raw
      assert next == datum
      assert fee_paid >= min_fee(own_in.output.value, own_out.value, datum.fee_bps)

    PoolAction::Close ->
      assert tx.mint[datum.nft_policy, #""] == -1
```

### 3.3 Parameterized Scripts & Compile-Time Cross-Script Hashing
Parameterized scripts curry their on-chain parameters before the runtime context argument:
```nash
script vault(owner: PubKeyHash, ctx: ScriptContext):
  assert owner in ctx.tx.signatories
```

Multi-validator protocols reference another script's compiled Flat bytes at compile time via `script_bytes(...)`, which folds on Nash's embedded UPLC VM into a literal constant (0 runtime ExBudget, static cycle detection):
```nash
import (
    ~/pool,

    @cardano/v4,
)

const POOL_HASH: Bytes = v4.script_hash(script_bytes(pool.pool))
```

### 3.4 Expressions, Operators, Pipe, & Partial Application
- **Bindings**:
  - `let pat = expr` — total, irrefutable binding (valid everywhere).
  - `let? pat = expr` — shallow / lazy checked failable binding: refutable pattern match, typed `Data` decode (`let? d: Pool = raw`), witness query (`some`/`only`), indexed lookup (`xs[i]`), or calling a `fn?`. Only valid inside `fn?`, `script`, or a local recovery (`holds`/`opt`/`else`).
  - `let! pat = expr` — trusted / unchecked failable binding (`let! d: Pool = raw`): skips upfront outer tag/layout/arity checks for zero-copy `RawData` when provenance is already established. Only valid inside `fn?`, `script`, or a local recovery.
  - `let* pat = expr` — strict / deep recursive failable binding (`let* d: Pool = raw`): validates every field recursively (including unread fields and cyclic types) in one pass. Only valid inside `fn?`, `script`, or a local recovery.
- **Assertions**:
  - `assert expr` — aborts to `(error)` if `expr` is `false` (or fails). Optional custom trace label: `assert expr ? "insufficient fee"`.
  - Discarded non-`Unit` expressions are **always** a compile error.
- **Failure fallback**: `expr1 else expr2` evaluates `expr1`; if it fails, evaluates `expr2` (strictly deterministic, left-to-right, no backtracking).
- **Boolean operators**: `and`, `or`, `not` (short-circuiting).
- **Arithmetic**: `+`, `-`, `*`, `/`, `%` on arbitrary-precision `Int`. `/` and `%` truncate toward zero (`quotientInteger` / `remainderInteger`); floored division is `int.div` / `int.mod`.
- **Comparison & Membership**: `==`, `!=`, `<`, `<=`, `>`, `>=`, `x in xs`.
- **Concatenation & Literals**: `a ++ b` (`Bytes`, `String`, `List<T>`); hex bytes `#dead_beef`, UTF-8 bytes `#"hello"`, empty bytes `#""`.
- **Native `Value` operators**: `v[policy, token]` (`lookupCoin`, total, returns `0` if absent), `v + w` (`unionValue`), `k * v` (`scaleValue`), `v >= w` (`valueContains`).
- **Pipe operator (`|>`, pipe-to-last with `_` override)**:
  - `x |> f` → `f(x)`
  - `x |> f(a, b)` → `f(a, b, x)`
  - `x |> f(a, _, b)` → `f(a, x, b)`
- **Lambdas & Partial Application**:
  - Arrow lambdas: `x -> x + 1`, `(a, b) -> a + b`.
  - **No implicit auto-currying** on regular `f(a, b)` calls (clean arity errors, no accidental closures).
  - **Explicit `_` hole partial application**: `value.scale(2, _)`, `bytes.slice(0, 28, _)` — works for any argument position and inlines away under monomorphization.
- **General Recursion**: Supported on `fn` and `fn?` (direct and mutual). Direct self-recursion compiles to bare UPLC self-application `(λf. f f) (λf x. ...)` with zero `delay`/`force` Z-combinator overhead.

---

## 4. Type System & 1-Bit Failure Effect

### 4.1 Types
- **Built-in primitives**: `Int`, `Bytes`, `Bool`, `String`, `Data`, `Unit`.
- **UPLC 1.2 native types**: `Value`, `Array<T>`, `List<T>`, `Pair<A, B>`, `Option<T>` (`Option::Some(v)`, `Option::None`), plus BLS types in `crypto/bls12_381` (`G1`, `G2`, `MlResult`).
- **User-defined types**:
  - Records (`type Escrow: ...`)
  - Sum enums (`type Action: ...`)
  - Zero-cost distinct newtypes (`type PolicyId = distinct Bytes`)
  - Lightweight parametric generics (`type Box<T>: value: T`) — monomorphized whole-program.
- **No HKTs, no user-defined type classes**: Structural `==`, ordering, and `Data` encoding/decoding are compiler-provided.

### 4.2 1-Bit Failure Effect (`total` vs `fail`)
Every function and expression has a 1-bit effect:
- `fn name(...) -> T` — **total** (cannot invoke `assert`, `let?`, `let!`, `let*`, `fail`, or failable builtins without handling failure).
- `fn? name(...) -> T` — **failable** (may yield `T` or abort).
- `script name(...)` — top-level failable entry point returning `Unit` (success = `()`, failure = UPLC `(error)`).
- **Effect subtyping**: `total <: fail` (a `fn(A) -> B` can always be passed where a `fn?(A) -> B` is expected).
- **Bridging `fail` → `total`**:
  - `holds(expr)` → `Bool` (whether `expr` succeeded)
  - `opt(expr)` → `Option<T>` (`Some(v)` on success, `None` on failure)
  - `expr else fallback` → `T` (total if `fallback` is total)

**Compilation (Two-Continuation CPS)**:
- At the top level of a `script`, the failure continuation is statically `k_fail = (error)` — so straight-line `assert` and `let?` incur **zero** CPS or wrapper overhead.
- Inside `else`, `holds`, or `opt`, a local `k_fail` continuation handles recovery without ever allocating `Option` or `Bool` intermediates.

---

## 5. CBOR `Data` Encoding & Provenance-Driven Decoding

### 5.1 Canonical Default Encoding
| Nash Type | CBOR `Data` Representation |
| :--- | :--- |
| `Int` | `I(n)` |
| `Bytes` | `B(bs)` |
| `Bool` | `Constr(0, [])` (`false`), `Constr(1, [])` (`true`) |
| `List<T>` | `List([d0, d1, ...])` |
| `Pair<A, B>` | `Constr(0, [da, db])` (or raw `Pair<Data, Data>` inside `Map`) |
| `Value` | `valueData(v)` (`Map [PolicyId -> Map [TokenName -> Int]]`) |
| Record `type R:` | `Constr(0, [f0, f1, ...])` in field order |
| Enum `type E:` | `Constr(tag, [f0, ...])` with `tag = 0, 1, 2, ...` |
| `distinct` newtype | Identical to underlying type |

Optional layout attributes for custom on-chain protocols:
- `@list` — record encodes as bare `List [f0, f1, ...]`.
- `@map` — record encodes as `Map [(B("field"), val), ...]`.
- `@transparent` — single-field record/wrapper encodes directly as its inner field.

### 5.2 Provenance-Driven Decoding (`let`, `let!`, `let?`, `let*`)
Trust is a property of **provenance at the decode site**, not the type's schema. The same type `PoolDatum` can be deeply validated once at creation or in a withdraw-zero coordinator, and trusted zero-copy in downstream spending scripts once the NFT or withdrawal presence is verified:

- **`let x = e`** — **total**: never fails; allowed everywhere including pure `fn`.
- **`let! d: PoolDatum = raw`** — **trusted / unchecked** (failable context only): elides upfront tag/layout/arity checks (0 extra instructions, zero-copy `RawData`).
- **`let? d: PoolDatum = raw`** — **shallow / lazy checked** (failable context only, default): validates the outer constructor tag / layout and exact field arity, skipping unread fields; CPS-safe inside `holds` / `opt` / `else`.
- **`let* d: PoolDatum = raw`** — **deep / recursive checked** (failable context only): single-pass recursive validation of every field (including unread fields and cyclic types via UPLC fixpoints); CPS-safe inside `holds` / `opt` / `else`.
- **`data.is_valid(d) -> Bool`** — pure total predicate for composable checks (`assert data.is_valid(d)`, `if data.is_valid(d): ...`, queries, and tests).

Ledger-constructed `script` parameters (e.g. `ctx: ScriptContext`) enter directly as zero-copy `RawData` without going through `let?`, while untrusted payloads inside `ctx` (`ctx.redeemer`, `InlineDatum(raw)`, `tx.datums`) remain typed as `Data` until explicitly decoded.

---

## 6. First-Class Queries & Fusion (`Scan` IR)

### 6.1 Query Forms
Failable witness & quantifier queries:
- `some x in xs [by idx] where P` — returns first matching `x` (fails if none; `by idx` is $O(1)$).
- `only x in xs where P` — returns the **unique** matching `x` (fails if `0` or `>= 2` match — prevents double-satisfaction / output splitting).
- `all x in xs: P` — asserts `P` for every element, short-circuiting straight to `(error)` on first failure.
- `none x in xs where P` — asserts `not P` for every element, short-circuiting on first match.
- `xs[idx] [where P]` — $O(1)$ indexed element access with optional inline guard.

Total aggregate queries:
- `sum expr for x in xs [where P]` → `Int`
- `count x in xs [where P]` → `Int`
- `fold init with acc, x in xs [where P]: step` → `Acc`

### 6.2 Fusion & Cost-Driven Lowering
1. **Vertical fusion**: Chained `list.filter |> list.map |> sum` and nested queries fuse into a single UPLC 1.2 `case xs [cons, nil]` traversal with zero intermediate lists.
2. **Horizontal fusion (Multi-Query Tupling)**: Independent scans over the same immutable collection (e.g. `only` + `sum` + `all` over `tx.outputs`) fuse into **one single `case` pass** with tupled unboxed state, decoding shared fields (like `out.address` and `out.value`) at most once per element.
3. **Indexed access optimization**: Single `by idx` lookups emit `dropList idx xs |> case`. When multiple `by idx` lookups target the same list, the optimizer checks `CostModel` to decide whether hoisting `listToArray(xs)` + `indexArray` beats repeated `dropList`.
4. **Smart-Contract Lints**: Because queries are first-class syntax, the compiler can warn on patterns like `some` on own-address continuing outputs (suggesting `only`) and report `O(N)` scans that could become `O(1)` with `by idx`.

---

## 7. Bundled Standard Library

All bundled modules use a uniform **data-last** argument order (matching `|>` pipe-to-last) and inline directly to UPLC 1.2 builtins with zero wrapper overhead.

**Implicit Prelude**: `Int`, `Bytes`, `Bool`, `String`, `Data`, `Unit`, `Value`, `List<T>`, `Array<T>`, `Pair<A, B>`, `Option<T>`, `holds`, `opt`, `fail`, `script_bytes`.

| Module | Contents (UPLC 1.2 Builtins Wrapped) |
| :--- | :--- |
| `int` | `div`, `mod` (floored), `quot`, `rem` (truncated), `exp_mod`, `abs`, `min`, `max`, `to_bytes_be` / `le` |
| `bytes` | `length`, `cons`, `slice(start, len, bs)`, `index(i, bs)`, `append`, `to_int_be` / `le`, `from_int_be` / `le`, `to_utf8`, `from_utf8` |
| `bytes/bits` | `and`, `or`, `xor`, `complement`, `read_bit`, `write_bits`, `replicate`, `shift`, `rotate`, `count_set_bits`, `find_first_set_bit` |
| `string` | `append`, `to_bytes`, `from_bytes` |
| `list` | `head`, `tail`, `cons`, `is_empty`, `drop(n, xs)`, `take`, `length`, `map`, `filter`, `foldl`, `foldr`, `reverse`, `concat`, `zip` |
| `array` | `from_list`, `length`, `index(i, arr)`, `multi_index(idxs, arr)`, `map`, `foldl` |
| `pair` | `fst`, `snd`, `swap`, `map_fst`, `map_snd` (all 1-step UPLC 1.2 `case`) |
| `value` | `empty`, `coin(p, t, n)`, `lookup(p, t, v)`, `insert(p, t, n, v)`, `union`, `contains`, `scale(k, v)`, `sub`, `to_data`, `from_data` |
| `data` | `to_data`, `is_valid`, `serialise`, `equals`, `constr`, `map`, `list`, `int`, `bytes`, `un_constr`, `un_map`, `un_list`, `un_int`, `un_bytes` |
| `crypto` | Re-exports `crypto/hash.*` and `crypto/sig.*` |
| `crypto/hash` | `blake2b_256`, `blake2b_224`, `sha2_256`, `sha3_256`, `keccak_256`, `ripemd_160` |
| `crypto/sig` | `verify_ed25519`, `verify_ecdsa_secp256k1`, `verify_schnorr_secp256k1` |
| `crypto/bls12_381` | `MlResult`, `miller_loop`, `mul_ml_result`, `final_verify` (plus `pub import` of `g1`, `g2`) |
| `crypto/bls12_381/g1` | `G1`, `add`, `neg`, `scale`, `msm`, `compress`, `uncompress`, `hash_to_group`, `equal` |
| `crypto/bls12_381/g2` | `G2`, `add`, `neg`, `scale`, `msm`, `compress`, `uncompress`, `hash_to_group`, `equal` |
| `option` | `is_some`, `is_none`, `unwrap`, `unwrap_or`, `map`, `and_then`, `filter`, `or_else`, `to_list` |
| `debug` | `trace(msg, val)` (stripped in `--release`), `trace_always(msg, val)` |

---

## 8. Compiler Architecture (in Blood)

```mermaid
flowchart TD
    A["Surface .nash Sources + nash.json"] --> B["Stage 1: Frontend (Lexer, Parser, HM Type + 1-Bit Effect Check, Monomorphizer)"]
    B --> C["Alpha-Normalized Core IR + Semantic Content Hash"]
    C -->|"Cache Hit (core_hash, profile)"| G["Stage 5: UPLC 1.2 Flat + Blueprint"]
    C -->|"Cache Miss"| D["Stage 2: Query & Failure Lowering (Scan IR, Vertical/Horizontal Fusion, 2-Cont CPS)"]
    D --> E["Stage 3: Demand-Driven Representation Inference (RawData / Native / Projected)"]
    E --> F["Stage 4: Slotted E-Graph Optimizer + CostModel Extraction (balanced / budget / size)"]
    F --> H["Compile-Time Eval on packages/uplc VM (const + script_bytes DAG)"]
    H --> G
```

### 8.1 Stage 3: Demand-Driven Representation Inference
Whole-program dataflow over monomorphic Core IR classifies every `Data`-originating binding on a representation lattice:
- **`RawData`**: Never unpacked (used only for `==` → `equalsData`, hashing → `serialiseData`, or forwarding as `Data`).
- **`Projected(fields)`**: Struct cursor over a raw `Data` field list; lowers to sorted minimal `dropList` + UPLC 1.2 `case` steps, skipping unused fields at 0 cost.
- **`Native`**: Unboxed UPLC 1.2 `integer`, `bytestring`, `bool`, `value`, `array`, `list`, `pair`, or SOP `constr`/`case`.
- **Automatic boundary specialization**: Functions called with both `RawData` and `Native` arguments are specialized (at most 2 clones) or converted at the cheaper side according to `CostModel`.

### 8.2 Stage 4: Slotted E-Graph Optimizer ([PLDI 2025])
- Native bound-variable slots handle alpha-equivalence and capture-avoiding substitution cleanly for lambda terms.
- Unified rewrite set: beta/eta reduction, `case`-of-`constr`/`case`/`const`, `Data`↔`Native` cancellations (`unIData(iData(x)) == x`, `equalsData(iData(x), iData(y)) == equalsInteger(x, y)`), CSE/`let`-hoisting, dead-binding elimination, and **cross-module alpha-equivalent subterm deduplication**.
- **Cost-Model-Guided Extraction**: Queries [`packages/uplc/src/budget.blood`](packages/uplc/src/budget.blood) directly with three profiles:
  - `balanced`: weighted `(cpu, mem, flat_bytes)`
  - `budget`: minimize ExUnits (aggressive inlining, fusion, specialization)
  - `size`: minimize Flat script bytes (aggressive `let`-sharing and deduplication)

### 8.3 Content-Addressable Hashing & Local Store
1. **Incremental Build & Test Cache**: Alpha-normalized Core IR hashes make comments, formatting, and local renames zero-cost no-ops for both `nash build` and `nash test`, and enable audit checks proving zero semantic diff.
2. **E-Graph Deduplication**: Hash-consed e-classes automatically share alpha-equivalent subterms across modules.
3. **Compile-Time `script_bytes`**: Scripts form a compile-time DAG; dependencies compile first and fold directly into literal constants via `packages/uplc`.
4. **Storage Layout**:
   - `nash.lock` (committed JSON): pins `@author/pkg` dependency content hashes for clean Git diffs and reproducible builds.
   - `.nash/store.db` (gitignored local/CI store, built on Blood's pure-Blood `bsqlite` package): atomic, crash-safe storage for `(core_hash, profile, cost_model_hash)` artifacts, reverse-dependency invalidation, LRU eviction, and historical `nash test` CPU/Mem/size deltas — zero C dependencies and WASM-compatible.

### 8.4 Dev vs Release Traces
- **Dev / Test**: Every `assert`, `let?`, `let!`, and `let*` automatically emits `file:line: <expr> failed` (or custom `? "msg"` label) via UPLC `trace` before `(error)`.
- **Release**: All automatic traces and `debug.trace` calls strip cleanly to bare `(error)` with zero ExBudget or script-size tax.

---

## 9. Testing, `@budget`, Profiling, & Fuzzing

Powered directly by [`packages/uplc`](packages/uplc/src/lib.blood) (~300 µs/script geomean, 0 CPU/Mem diffs vs Haskell Plutus 1.73):

```nash
@budget(cpu: 80_000_000, mem: 250_000, size: 1200)
test "swap stays under budget":
  let ctx = mock_swap_ctx(fee: 500_000)
  assert holds(pool(ctx))

fuzz "escrow rejects unsigned spends" (datum: Escrow, action: Action, tx: Tx):
  assume not (datum.beneficiary in tx.signatories)
  assume not (datum.seller in tx.signatories)
  assert not holds(escrow(mk_ctx(datum, action, tx)))
```

- `nash test` enforces `@budget(cpu, mem, size)` assertions in CI.
- `nash test --profile` prints per-constraint CPU & Mem attribution.
- `fuzz` derives type-driven generators and automatic shrinking directly from Nash types, executing thousands of real UPLC evaluations per second in-process.

### CLI Surface
- `nash build [--optimize balanced|budget|size] [--release] [--blueprint]`
- `nash check [--semantic-hash]`
- `nash fmt`
- `nash test [--profile] [--fuzz-runs N]`

---

## 10. Phased Implementation Roadmap (When Ready)

1. **Milestone 1 — Frontend & Vertical Slice**: `nash.json`, module resolver, indent-aware lexer/parser, HM type + 1-bit effect checker, monomorphizer, direct UPLC 1.2 codegen (native `case`, `Value`, `Array`, self-app `fix`, bundled stdlib), `nash test` running on `packages/uplc`.
2. **Milestone 2 — Query & Representation Engine**: First-class queries (`some`, `only`, `all`, `none`, `sum`, `count`, `fold`, `by idx`), vertical + horizontal fusion, demand-driven `RawData` / `Projected` / `Native` inference, provenance-driven `let` / `let!` / `let?` / `let*` + `data.is_valid`, and `@list` / `@map` / `@transparent` codecs.
3. **Milestone 3 — Slotted E-Graph & Content Addressing**: Slotted E-Graph optimizer with `CostModel`-weighted extraction (`balanced | budget | size`), semantic IR hashing, build/test caching, `script_bytes` compile-time DAG, `nash fmt`.
4. **Milestone 4 — DX, Fuzzing, & Ecosystem**: `@budget` + `--profile` attribution, type-driven `fuzz` with shrinking, CIP-57 blueprint output, `@cardano/v4` reference package, and head-to-head ExBudget benchmarks against Aiken/Plinth on real mainnet contracts.
