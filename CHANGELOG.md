# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Releases are tagged `vX.Y.Z` on master; unreleased work accumulates under `[Unreleased]` and is converted to a dated version block at release. History from before the ekoDB fork is preserved verbatim at the bottom, imported from the upstream project's `Changes.md` (upstream did not record dates).

## [Unreleased]

## [0.5.2] - 2026-12-09

### Fixed

- **`parallel_insert` no longer deadlocks on clustered points.** The reverse update held the new point's neighbour read lock while write-locking each neighbour, so two concurrent inserts that selected each other closed an ABBA cycle. The neighbour list is now copied out before any write lock is taken (upstream `95f9023`). Regression test: `test_reverse_update_releases_new_point_lock_before_neighbour_write`.
- **Points are linked on layer 0 when the graph holds only upper-level points.** A point is linked on every layer up to its level, but the layer search treated a layer as empty unless a point had that layer as its top level. A graph of only upper-level points then left a new point without a neighbour on layer 0. A layer is now empty only when no point has a level at least that high. Regression test: `test_upper_level_points_are_linked_on_layer_zero`.
- **Racing first inserts all link into the graph.** Inserts that read an empty index at once returned without linking, so a point could be left unreachable (upstream `3d58a66` and `3669dc6` removed the early returns). The entry point is now decided under its write lock: one insert becomes the entry point, and every other insert links into whichever point holds it. Regression test: `test_concurrent_first_inserts_link_every_point`.
- **Layer capacity reservation follows the level probability.** The layer-0 term of `PointIndexation::new` was missing `.exp()`, so layer 0 reserved about `(1 + ln M)` times `max_elements` slots (upstream `933dcc5`). Regression test: `test_layer_capacity_matches_level_probability`.
- **A data file record with the wrong length is refused.** `DataMap` now returns an error when a record's vector length is not `dimension * size_of::<T>()`; before, a corrupt length could read past the record or shift every later one out of alignment. The copy and unsafe slice it built for each vector fed only a trace line, so they are gone. Regression test: `test_from_hnswdump_rejects_record_with_wrong_serialized_length`.
- **The ANN example programs read their datasets from `ANN_DATA_DIR`.** They hard-coded a developer's home-directory path, which the public-tree check refuses. The default is now `./data`. Closes #15.

### Changed

- **The node-count progress message uses `log::info!` instead of `println!`** (upstream `e6ab546`).

## [0.5.1] - 2026-10-25

### Added

- **`make bump-version` Makefile target.** Caps a release in one step: collapses `CHANGELOG.md`'s `[Unreleased]` section into a new dated `## [X.Y.Z] - YYYY-MM-DD` heading (refusing when there is nothing to release), bumps `Cargo.toml` by reusing `set-version`, and prints the exact suggested commit subject. Accepts `VERSION=X.Y.Z` or defaults to the next patch version; rejects anything that isn't a plain `X.Y.Z` above the current version (this crate has no pre-release ladder — it's a vendored dependency consumed via a pinned git revision, not published to a registry). Never commits, tags, or pushes.

### Changed

- **`rust-toolchain.toml` comment no longer names internal repositories.** The comment explaining the pin referred to two internal ekoDB repositories by name in a file that is readable by anyone; it now refers to the other ekoDB Rust repos generically. Comment text only: the pinned toolchain (1.95.0), the `rustfmt` and `clippy` components, and the `minimal` profile are all unchanged.

### Fixed

- **Reverse edges are added at the layer being linked, not at the new point's level.** On insert, each neighbour `q` of the new point in layer `l` gets an edge back to the new point; that edge went into `q`'s list for the new point's own level instead of layer `l`. A level-0 neighbour of a point inserted above level 0 therefore never received the edge in its layer-0 list, so a layer-0 search that pivoted to that neighbour could not reach the new point until a later insert happened to link it. This lowered recall for points above level 0, and in small indexes could make such a point unreachable: in about 5% of two-point indexes, searching for two results returned one. The shrink threshold that follows now keys on the layer being linked as well. An index dumped by an earlier version and reloaded keeps the edges it was built with, so it keeps the lower recall until it is rebuilt. Regression test: `tests/reverse_edge_test.rs`.

## [0.5.0] - 2026-07-02

### Added

- **Soft-deletion with neighbor repair** - `mark_deleted()` scans all layers so deleted points cannot reappear from any level; search-layer optimizations; deletion test suite.
- **Smart bulk insert methods** - `bulk_insert_slice` and friends for efficient data insertion (sequential below a parallelism threshold, parallel above it).
- **GitHub Actions CI** - rustfmt check, clippy `-D warnings`, and `cargo test --locked` on push/PR to master, pinned to Rust 1.95.0 on x86_64, with `libhdf5-dev` installed for the hdf5 dev-dependency the examples compile against (#2).
- **Pull request template** with a reviewer checklist.
- **Makefile** with the standard targets used across ekoDB Rust repos (`setup`, `build`, `test`, `fmt`, `lint`, `deps-check`, `deps-update`, `audit`, `set-version`); `make lint` and `make test` run exactly what CI runs, and `make test-x86` runs lib + integration tests under Rosetta on Apple Silicon.
- **Fork documentation in README**: what the crate is used for, why the fork exists, the relationship to upstream, and the development workflow, plus a CI badge.
- **Pre-commit git hook** (`scripts/pre-commit`, installed via `make install-hooks`) running the CI-matching lint and tests before every commit.

### Changed

- **SIMD (`simdeez_f`) enabled by default**; anndists is now consumed from the ekoDB fork.
- **`Cargo.lock` is now tracked** (required for reproducible `--locked` CI; consumers are unaffected since this crate is consumed as a pinned git dependency) and refreshed to the latest compatible versions.
- **Dependency bumps**: hashbrown 0.15 to 0.17, hdf5-metno 0.12 to 0.13. skiplist stays at 0.6 because 1.x requires `Ord` on element types while `PointIdWithOrder` orders by an f32 distance (`PartialOrd` only).
- **anndists pinned to the fork's v0.2.0**, picking up the out-of-bounds fix in the SIMD L1/L2 residual loops that panicked seven of this crate's tests on x86_64.
- **Lint cleanups** (behavior-preserving): if-let instead of `is_some()`/`unwrap()` pairs, unit-struct construction without `default()`, `is_multiple_of` for the counter check, ignore the `env_logger::try_init` result in the ann-glove example, rustfmt on `hnsw.rs` and `deletion_test.rs`.

### Removed

- **bincode dependency** (RUSTSEC-2025-0141).

---

## Pre-fork upstream history

Imported verbatim from the upstream `Changes.md`.

- version 0.3.4
  small fix in reloading with DataMap in case dump directory given by a relative path (thanks to dsgallups)
  update deps.

- version 0.3.3
  small fix on filter (thanks to VillSnow). include ndarray 0.17 as possible dep. fixed compiler warning on elided lifetimes

- version 0.3.2
  update dependencies to ndarray 0.16 , rand 0.9 indexmap 2.9, hdf5. edition=2024

- version 0.3.1

  Possibility to reduce the number of levels used Hnsw structure with the function hnsw::modify*level_scale.
  This often increases significantly recall while incurring a moderate cpu cost. It is also possible
  to have same recall with smaller \_max_nb_conn* parameters so reducing memory usage.
  See README.md at [bigann](https://github.com/jean-pierreBoth/bigann).
  Modification inspired by the article by [Munyampirwa](https://arxiv.org/abs/2412.01940)

  Clippy cleaning and minor arguments change (PathBuf to Path String to &str) in dump/reload
  with the help of bwsw [github](https://github.com/bwsw)

- **version 0.3.0**:

  The distances implementation is now in a separate crate [anndsits](https://crates.io/crates/anndists). Using hnsw_rs::prelude:::\* should make the change transparent.

  The mmap implementation makes it possible to use the [coreset](https://github.com/jean-pierreBoth/coreset) crate to compute coreset and clusters of data stored in hnsw dumps.

- version 0.2.1:

  when using mmap, the points less frequently used (points in lower layers) are preferentially mmap-ed while upper layers are preferentially
  explcitly read from file.

  Hnswio is now Sync.

  feature stdsimd, based on std::simd, runs with nightly on Hamming with u32,u64 and DisL1,DistL2, DistDot with f32

- The **version 0.2** introduces:
  1. possibility to use mmap on the data file storing the vectors represented in the hnsw structure. This is mostly usefule for
     large vectors, where data needs more space than the graph part.
     As a consequence the format of this file changed. Old format can be read but new dumps will be in the new format.
     In case of mmap usage, a dump after inserting new elements must ensure that the old file is not overwritten, so a unique file name is
     generated if necessary. See documentation of module Hnswio

  1. the filtering trait

- Upgrade of many dependencies. Change from simple*logger to env_logger. The logger is initialized one for all in file src/lib.rs and cannot be intialized twice. The level of log can be modulated by the RUST_LOG env variable on a module basis or switched off. See the \_env_logger* crate doc.

- A rust crate _edlib_rs_ provides an interface to the _excellent_ edlib C++ library [(Cf edlib)](https://github.com/Martinsos/edlib) can be found at [edlib_rs](https://github.com/jean-pierreBoth/edlib-rs) or on crate.io. It can be used to define a user adhoc distance on &[u8] with normal, prefix or infix mode (which is useful in genomics alignment).

- The library do not depend anymore on hdf5 and ndarray. They are dev-dependancies needed for examples, this simplify compatibility issues.
- Added insertion methods for slices for easier use with the ndarray crate.

- simd/avx2 requires now the feature "simdeez_f". So by default the crate can compile on M1 chip and transitions to std::simd.

- Added DistPtr and possiblity to dump/reload with this distance type. (See _load_hnsw_with_dist_ function)

- Implementation of Hamming for f64 exclusively in the context SuperMinHash in crate [probminhash](https://crates.io/crates/probminhash)
