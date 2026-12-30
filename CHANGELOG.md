# Changelog

All notable changes to `crdt` are documented in this file.

## [0.2.0] - 2026-12-30

### Performance
- **`VClock` small-buffer inline storage (`[Dot; 4]`):** Stores up to 4 active actors inline with automatic canonical spill/unspill to `Vec<Dot>`, eliminating heap allocations on small-cluster clocks and per-element `Orswot` clocks.
- **In-place `VClock` operations:** Added zero-allocation in-place fast paths for `VClock.merge`, `VClock.reset_remove`, `VClock.glb`, single-lookup `VClock.inc_mut` / `GCounter.inc`, dedicated early-exit `VClock.descends` / `VClock.dominates`, and single-pass `VClock.clone_without` / `VClock.intersection` with `@overflow(wrap)` on verified index loops.
- **`Orswot<T>` flat sorted parallel storage & single-pass `O(N + M)` merge:** Replaced nested `BTreeMap<T, VClock>` with cache-friendly sorted parallel `keys: Vec<T>` + `clocks: Vec<VClock>` and compact `deferred` vector, fused per-element clock merge (`intersection(c1, c2) ⊔ (c2 \ s_clk) ⊔ (c1 \ o_clk)`) in place with zero temporary `VClock` allocations, and streamlined `Orswot.insert` / `Orswot.remove` / `Orswot.read` (`keys.clone()`).
- **`MVReg<T>` fast paths:** Eliminated redundant `ReadCtx`/`AddCtx` clock clones and `sort_by` calls in `MVReg.put`, `MVReg.apply`, and `MVReg.merge` via direct in-place compaction, single-entry fast paths, and sorted insertion.
- **Additional zero-alloc & pre-allocation wins:** Eliminated unnecessary allocations in `PNCounter.delta_from`, `PNCounter.encode`, `ORMap.len`, `LWWMap.is_empty`, `TwoPSet.is_empty`, `RgaText.insert_str`, and `Orswot<str>` binary decoding.
- **Verified VM BIR benchmark (`fixture.bin`, 2,220 ops, 4 replicas):** Reduced VM steps from **23,770,872** (`663 ms`) to **3,873,578** (`171 ms`, **6.14× fewer VM steps**) with bit-exact FNV-1a parity (`11224948205946124733`).

### Added
- Unit tests covering `VClock` inline-to-spilled and spilled-to-inline canonical transitions across `inc_mut`, `merge`, `reset_remove`, `glb`, `clone_without`, `intersection`, `Eq`/`Hash`, and binary codec roundtrips.

### Compatibility
- 100% backwards-compatible public API (`v0.1.0` -> `v0.2.0`), `caps: []`, `0 unsafe`, `0` external dependencies.

## [0.1.0] - 2026-12-30

- Initial release of pure Blood CRDT suite (`VClock`, `DotContext`, `GCounter`, `PNCounter`, `LWWReg`, `MVReg`, `GSet`, `TwoPSet`, `Orswot`, `LWWMap`, `ORMap`, `RgaText`, and deterministic binary codec).
