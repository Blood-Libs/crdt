# crdt

Pure Blood (`v0.0.26`) suite of state-based (CvRDT), op-based (CmRDT), and delta-state Conflict-free Replicated Data Types with deterministic binary serialization — zero dependencies, `caps: []`, `0 unsafe`, and ready for native, BIR VM, and `wasm32-unknown-unknown` edge/local-first workloads.

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/crdt/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/crdt/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/crdt@v0.2.0`
> **Docs & Benchmarks:** [blood-libs.github.io/crdt/](https://blood-libs.github.io/crdt/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Core, Math & Systems

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.195 ms | 1.604 ms | **Blood 8.21× faster** |
| WASM32 `Oz` gz | 19.9 KiB | 25.9 KiB | -23% |
| Native ELF / RSS | 221.2 KiB / 1900 KiB | 380.2 KiB / 1904 KiB | -42% ELF |
| LLVM Tests | 42/42 passed (1.85s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

## Quick Start

### Causal Clocks & Counters (`VClock`, `GCounter`, `PNCounter`)

```blood
// Vector clocks with O(log n) lookup and single-pass O(n + m) merge / partial_cmp
let a = crdt.VClock.new()
let b = crdt.VClock.new()
let _ = a.inc_mut(1u64)
let _ = b.inc_mut(2u64)
assert a.is_concurrent(b)
a.merge(b)
assert a.dominates(b)

// Positive-Negative counter with delta sync and 128-bit exact intermediate precision
let c1 = crdt.PNCounter.new()
let c2 = crdt.PNCounter.new()
let _ = c1.inc(1u64, 10u64)
let _ = c2.dec(2u64, 3u64)
c1.merge(c2.delta_from(c1))
assert c1.read() == 7i64
```

### Registers, Add-Wins Sets & Recursive Causal Maps (`MVReg`, `Orswot`, `ORMap`)

```blood
// Multi-Value Register preserving concurrent siblings in canonical deterministic order
let r1 = crdt.MVReg.new<str>()
let r2 = crdt.MVReg.new<str>()
r1.put("bob", 20u64)
r2.put("alice", 10u64)
r1.merge(r2)
assert r1.read() == ["alice", "bob"]

// Observed-Remove Set Without Tombstones (add-wins + deferred out-of-order removals)
let s1 = crdt.Orswot.new<str>()
let s2 = crdt.Orswot.new<str>()
s1.insert("milk", 1u64)
s2.merge(s1)
s1.remove("milk")
s2.insert("milk", 2u64) // concurrent add wins!
s1.merge(s2)
assert s1.contains("milk")

// Recursive ORMap with reset-remove semantics
let m1 = crdt.ORMap.new()
let ctx = m1.get_ctx("profile").derive_add_ctx(1u64)
m1.update_map("profile", ctx, { (mut sub: crdt.ORMap, sctx: crdt.AddCtx) -> () =>
    sub.set_reg("name", "Ada", sctx)
})
```

### Collaborative Text (`RgaText`) & Deterministic Binary Codec

```blood
let doc1 = crdt.RgaText.new()
let doc2 = crdt.RgaText.new()
let _ = doc1.insert_str(0u64, "hello", 1u64)
let _ = doc2.insert_str(0u64, "world", 2u64)
doc1.merge(doc2)
assert doc1.to_str() == "worldhello" // non-interleaving concurrent runs

// Canonical binary wire encoding with anti-DoS validation
let bytes = doc1.encode()
let decoded = crdt.RgaText.decode(bytes.view_of())?
assert decoded == doc1
```

## CRDT Suite & Verified Properties

Every CRDT in `crdt` `v0.1.0` is property-tested with `std.Tape` (100+ seeds verified) for the three join-semilattice axioms (**Commutativity** `a ⊔ b = b ⊔ a`, **Associativity** `(a ⊔ b) ⊔ c = a ⊔ (b ⊔ c)`, **Idempotency** `a ⊔ a = a`), multi-replica partition convergence, and canonical binary roundtrips where applicable.

| Module | Types | Core Complexity | Semilattice Laws | Multi-Replica Convergence | Binary Codec | `rust-crdt` `v7.3.2` Parity |
|---|---|---|---|---|---|---|
| `vclock.blood` | `Dot`, `VClock`, `DotRange`, `ReadCtx`/`AddCtx`/`RmCtx`, `DotContext` | Sorted `Vec<Dot>`: `O(log n)` get, `O(n + m)` merge/cmp/glb/reset_remove; auto-compacting `DotContext` | Proved (Tape) | Proved | Yes (`VClock`, `DotContext`) | Full parity + `DotContext` |
| `counter.blood` | `GCounter`, `PNCounter`, `PnOp` | `O(n + m)` merge, minimal `delta(since)`, 128-bit exact `pos - neg` | Proved (Tape) | Proved (4-node gossip + delta) | Yes | Full parity + `delta` (`u64`/`i64` instead of `BigInt`) |
| `register.blood` | `LWWReg<T>`, `LwwStamp`, `MVReg<T>`, `MvRegOp<T>` | Canonical sorted `MVReg` entries (`O(n)` eq, deterministic `read()`); `(ts, actor)` tie-break | Proved (Tape) | Proved | Yes (`LWWReg<str>`, `MVReg<str>`) | Full parity + canonical `MVReg` order |
| `set.blood` | `GSet<T>`, `TwoPSet<T>`, `Orswot<T>`, `OrswotOp<T>` | `std.BTreeSet`/`std.BTreeMap` (HashDoS-free); `O((N+M) log(N+M))` `Orswot` merge & `validate_merge` | Proved (Tape) | Proved (4-node gossip + op-shuffling) | Yes (`Orswot<str>`) | Full parity + `TwoPSet` + `O(N log N)` validation |
| `map.blood` | `LWWMap<V>`, `ORMap`, `CrdtVal` | Riak-style typed `(key, kind)` product lattice, recursive nested `ORMap`, exact reset-remove & deferred removals | Proved (Tape) | Proved (4-node gossip, mixed types) | Yes (`ORMap`) | Recursive reset-remove parity + `LWWMap` + typed field isolation |
| `rga.blood` | `RgaText`, `OpId`, `RgaNode`, `RgaOp` | Flat `Vec<RgaNode>` arena, `O((N+M) log(N+M))` non-recursive iterative DFS merge, out-of-order inserts/deletes | Proved (Tape) | Proved (4-node gossip + reversed/dup ops) | Yes | Replaces LSEQ `List` with tombstone RGA (true CvRDT + CmRDT, non-interleaving) |
| `codec.blood` | `CodecError`, `encode`/`decode` | Canonical LEB128 varints, strict UTF-8 & scalar checks, anti-DoS count/length/depth bounds | Bijective & deterministic | Byte-identical across merge orders | All 9 wire types | Extension beyond `rust-crdt` (`serde`-free pure Blood) |

## Architecture & Guarantees

- **Zero dependencies & pure (`caps: []`, `0 unsafe`):** No OS syscalls, no system wall clock, no FFI, no hash-seed randomness required — deterministic on native, BIR VM, and `wasm32-unknown-unknown`.
- **HashDoS-free by design:** Ordered sets and maps use `std.BTreeSet` / `std.BTreeMap` (arena B-tree) and sorted `Vec<Dot>` instead of unseeded hash tables, giving worst-case `O(log N)` bounds and deterministic serialization order.
- **Anti-DoS binary decoding:** Every decoder enforces `CODEC_MAX_COLLECTION_LEN` (1,048,576), `CODEC_MAX_STR_BYTES` (16 MiB), `CODEC_MAX_DEPTH` (32), canonical non-overlong LEB128 varints, remaining-byte checks prior to `Vec.with_capacity`, strict UTF-8/Unicode-scalar checks, and zero trailing bytes. Fuzzed with arbitrary and tagged random byte streams via `std.Tape`.

## Known Limitations (`v0.1.0`)

1. **Counter width:** `GCounter.read()` and `PNCounter.read()` return saturating `u64` / `i64` (with `checked_read()` failing `std.Overflow` and 128-bit intermediate precision for `pos - neg`), rather than arbitrary-precision `BigUint`/`BigInt`.
2. **RGA tombstone compaction:** `RgaText` retains deleted nodes as tombstones (standard RGA trade-off to guarantee out-of-order convergence); cross-replica tombstone garbage collection (causal stability barrier) is deferred to a future version.
3. **Closed `ORMap` value enum:** Because Blood has no `dyn Trait` or associated types, `ORMap` stores the closed recursive enum `CrdtVal` (`MVReg<str>`, `PNCounter`, `GCounter`, `Orswot<str>`, nested `ORMap`) rather than open trait-bounded CRDT values.
4. **Caller-supplied timestamps for LWW:** `LWWReg` and `LWWMap` intentionally require caller-supplied `(timestamp, actor)` stamps (e.g., HLC or Lamport clock) to stay `caps: []` and deterministic.
5. **Upstream `rust-crdt` types deferred:** `MaxReg`, `MinReg`, `MerkleReg` (requires SHA-3/Keccak), `GList`, and rational-identifier LSEQ `List` are not included in `v0.1.0` (`RgaText` serves as the sequence/text CRDT).
6. **Codec type specialization:** Generic containers (`LWWReg`, `MVReg`, `Orswot`) expose wire codecs specialized for `str` payloads (`encode_*_str`/`decode_*_str`) alongside `VClock`, `DotContext`, `GCounter`, `PNCounter`, `RgaText`, and recursive `ORMap`.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `rust-crdt/rust-crdt` (`crdts` 7.3.2) using identical fixtures, identical FNV-1a 64-bit output checksums (`11224948205946124733`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Simulate 2,220 distributed CRDT operations across 4 replicas under partitions and gossip merges (`VClock`, `PNCounter`, `MVReg<u64>`, `Orswot<u64>`), verifying exact multi-replica convergence.

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.195 ms/call | 1.604 ms/call | **Blood 8.21× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1900 KiB | 1904 KiB | 0% |
| **Native ELF binary** (stripped release) | 221.2 KiB | 380.2 KiB | -42% |
| **Release build time** (cold) | 1.9s | 9.5s | 5.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.409 ms/call | 2.376 ms/call | **Blood 5.81× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 80.6 KiB / **28.2 KiB** | 94.9 KiB / 32.0 KiB | -12% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 48.9 KiB / **19.9 KiB** | 58.3 KiB / 25.9 KiB | -23% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=42 executed=42 passed=42 failed=0 skipped=0 refused=0` (1.85s) | — | 0 failed, 0 refused |

> **Honest note:** Sorted-vector `VClock`s, 128-bit integer counters (no heap `BigInt`), and arena `BTreeMap` `Orswot`s make Blood **8.21× faster natively** (`0.195 ms` vs `1.604 ms`) and **5.81× faster in WASM32**, with -42% ELF and 0% RSS. Also includes `ORMap`, `LWWMap`, collaborative `RgaText`, and a deterministic binary codec.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE.md](NOTICE.md) for upstream `rust-crdt`, `riak_dt`, Delta-CRDT, and RGA attributions.
