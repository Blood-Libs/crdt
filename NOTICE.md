# NOTICE

`Blood-Libs/crdt` (`crdt` `v0.1.0`) is an independent, clean-room pure Blood (`v0.0.26`) implementation of Conflict-free Replicated Data Types (CRDTs) whose semantics, causal context model, and regression test vectors are derived from and inspired by:

## Upstream Reference

- **Project:** `rust-crdt/rust-crdt` (`crdts` crate)
- **Repository:** https://github.com/rust-crdt/rust-crdt
- **Version Studied:** `v7.3.2`
- **Commit SHA:** `c92f8d12d775113618da1f50e8d32f2e91e4398b`
- **License:** Apache-2.0
- **Original Copyright & Authors:** Copyright 2020 Tyler Neely, David Rusu (and contributors)

## Additional Algorithmic Attributions

- **ORSWOT & Typed Causal Map (`riak_dt`):** Russell Brown, Sam Elliott, and Basho Technologies (`riak_dt` — Observed-Remove Set Without Tombstones and `riak_dt_map` typed fields with reset-remove semantics).
- **Delta-State Causal Context (`DotContext`):** Paulo Sérgio Almeida, Ali Shoker, and Carlos Baquero, *"Delta State Replicated Data Types"*, Journal of Parallel and Distributed Computing (2018).
- **RGA (Replicated Growable Array):** Hyun-Gul Roh, Myeongjae Jeon, Jin-Soo Kim, and Joonwon Lee, *"Replicated abstract data types: Building blocks for collaborative applications"*, Journal of Parallel and Distributed Computing (2011).

All Blood source code in this repository is licensed under the Apache License, Version 2.0 (see [LICENSE](LICENSE)).
