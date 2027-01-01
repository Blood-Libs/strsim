# `strsim` — Pure Blood String Similarity & Edit-Distance Library

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/strsim/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/strsim/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/strsim@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/strsim/](https://blood-libs.github.io/strsim/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Text, Unicode & Templates

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 6.312 ms | 20.997 ms | **Blood 3.33× faster** |
| WASM32 `Oz` gz | 22.7 KiB | 13.7 KiB | +66% |
| Native ELF / RSS | 217.0 KiB / 1624 KiB | 326.9 KiB / 2232 KiB | -34% ELF |
| LLVM Tests | 70/70 passed (0.77s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **string similarity and edit-distance library** in
pure **Blood `v0.0.26`** with full semantic parity against
[`rapidfuzz/strsim-rs`](https://github.com/rapidfuzz/strsim-rs) (`strsim`
`0.11.1`, `MIT`).

## Capabilities & Scope

- **Edit-Distance Metrics (Unicode scalar exact):**
  - `hamming(a, b) -> u64 fails { StrSimError }` — SIMD `u8x32`/`u8x16` ASCII
    fast path + zero-alloc UTF-8 scalar fallback (`DifferentLengthArgs` on
    unequal scalar lengths).
  - `levenshtein(a, b) -> u64` & `normalized_levenshtein(a, b) -> f64` — lossless
    common prefix/suffix stripping + **Myers' 64-bit bit-parallel** single-word
    (`<= 64`, ASCII & Unicode) and 2..4-word block Myers (`65..=256`, ASCII) +
    single-row DP fallback.
  - `osa_distance(a, b) -> u64` — Optimal String Alignment (restricted
    Damerau-Levenshtein) via **Hyyrö's 64-bit bit-parallel OSA** (`<= 64`, ASCII
    & Unicode) + zero-copy rotating 3-row stack DP (`65..=256`) + `Vec` fallback.
  - `damerau_levenshtein(a, b) -> u64` & `normalized_damerau_levenshtein(a, b) -> f64`
    — true unrestricted Damerau-Levenshtein (triangle inequality holds; e.g.,
    `damerau_levenshtein("ca", "abc") == 2` vs `osa_distance("ca", "abc") == 3`)
    via Zhao & Sahni's linear-space algorithm with zero-copy ping-pong stack rows.
- **Similarity Coefficients:**
  - `jaro(a, b) -> f64` & `jaro_winkler(a, b) -> f64` — bit-parallel `u64`
    `peq[128]` matching + `TZCNT` transposition counting (`<= 64`), stack flag
    buffers (`<= 256`), and exact `strsim 0.11.1` IEEE-754 formulas (threshold
    `0.7`, prefix scale `0.1`, max prefix `4`).
  - `sorensen_dice(a, b) -> f64` — bigram similarity ignoring all 25 Unicode
    `White_Space` scalars via compact zero-alloc stack open-addressed multiset
    tables (`<= 256` ASCII / `<= 128` Unicode) and deterministic `O(N log N)`
    sorted two-pointer fallback for longer inputs.
- **Zero-Copy UTF-8 Byte-Slice APIs (`*_utf8`):**
  - `hamming_utf8`, `levenshtein_utf8`, `normalized_levenshtein_utf8`,
    `osa_distance_utf8`, `damerau_levenshtein_utf8`,
    `normalized_damerau_levenshtein_utf8`, `jaro_utf8`, `jaro_winkler_utf8`,
    `sorensen_dice_utf8` — borrow validated `[u8]` slices directly with zero
    allocation or copying.
- **Generic Slice APIs (`[T]`, `[u8]`, `[u32]`, `[u64]`):**
  - `generic_hamming*`, `generic_levenshtein*`, `generic_osa_distance*`,
    `generic_damerau_levenshtein*`, `generic_jaro*`, `generic_jaro_winkler*`.
- **Candidate Ranking Helpers (`search.blood`):**
  - `Metric` (`Jaro`, `JaroWinkler`, `NormalizedLevenshtein`,
    `NormalizedDamerauLevenshtein`, `SorensenDice`), `RankedMatch`,
    `best_match_index`, `best_match`, and `top_k`.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0
  external dependencies** (`std` only) — compiles identically on native LLVM,
  BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths (`@budget(max_heap_allocs: 0)`):** every
  single metric (`hamming`, `levenshtein`, `normalized_levenshtein`,
  `osa_distance`, `damerau_levenshtein`, `normalized_damerau_levenshtein`,
  `jaro`, `jaro_winkler`, `sorensen_dice`, and `best_match_index`) passes
  `@budget(max_heap_allocs: 0)` verification in the Blood BIR VM on both ASCII
  and Unicode strings, while seamlessly falling back to `Vec` for arbitrarily
  long inputs.
- **Oracle-verified bit-parallel algorithms:** 70 tests across
  `strsim_tests.blood` and `budget_property_tests.blood` porting 100% of
  upstream `strsim 0.11.1`'s unit & integration tests, 6 zero-allocation
  `@budget(max_heap_allocs: 0)` proofs, 7 `std.Tape` property suites verifying
  bit-parallel/stack implementations against classic reference DP/2D/sorted
  oracles and metric axioms (identity, symmetry, dominance, triangle
  inequality), plus zero-trap fuzzing on arbitrary bytes.

## Installation

Add `strsim` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "strsim", git: "https://github.com/Blood-Libs/strsim", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Core String Similarity & Edit Distance

```blood
assert strsim.hamming("hamming", "hammers")? == 3u64
assert strsim.levenshtein("kitten", "sitting") == 3u64
assert strsim.normalized_levenshtein("kitten", "sitting") > 0.571

// Restricted OSA vs true unrestricted Damerau-Levenshtein
assert strsim.osa_distance("ca", "abc") == 3u64
assert strsim.damerau_levenshtein("ca", "abc") == 2u64
assert strsim.normalized_damerau_levenshtein("levenshtein", "löwenbräu") > 0.272

// Jaro, Jaro-Winkler, and Sørensen-Dice
assert strsim.jaro("martha", "marhta") > 0.944
assert strsim.jaro_winkler("cheeseburger", "cheese fries") > 0.866
assert strsim.sorensen_dice("web applications", "applications of the web") == 0.7878787878787878
```

### Generic Slices & Candidate Ranking

```blood
let a: [u64; 3] = [1u64, 2u64, 3u64]
let b: [u64; 3] = [0u64, 2u64, 5u64]
assert strsim.generic_levenshtein_u64(a, b) == 2u64

let candidates: [str; 4] = ["banana", "sitting", "kittens", "mitten"]
assert strsim.best_match("kitten", candidates, .JaroWinkler) == .Some("kittens")
let top2: Vec<strsim.RankedMatch> = strsim.top_k("kitten", candidates, 2u64, .NormalizedDamerauLevenshtein)
assert top2.len() == 2u64 && top2[0u64].index == 2u64
```

## Parity & Coverage vs Upstream `strsim 0.11.1`

| Metric / Capability | Upstream `strsim 0.11.1` | `strsim` `v0.1.0` |
|---|---|---|
| `hamming` / `generic_hamming` (`StrSimError.DifferentLengthArgs`) | Yes | Yes (SIMD `u8x32` ASCII + UTF-8, 0 alloc) |
| `levenshtein` / `generic_levenshtein` | Yes (O(N·M) DP) | Yes (Myers 64-bit & block bit-parallel, 0 alloc `<= 256`) |
| `normalized_levenshtein` | Yes | Yes (exact IEEE-754 parity, 0 alloc `<= 128`/`256`) |
| `osa_distance` / `generic_osa_distance` | Yes (3-Vec DP) | Yes (Hyyrö 64-bit bit-parallel + stack DP, 0 alloc `<= 256`) |
| `damerau_levenshtein` / `generic_damerau_levenshtein` | Yes (Zhao-Sahni + 2D) | Yes (zero-copy stack Zhao-Sahni + 2D generic, 0 alloc `<= 128`/`256`) |
| `normalized_damerau_levenshtein` | Yes | Yes (exact IEEE-754 parity, 0 alloc `<= 128`/`256`) |
| `jaro` / `generic_jaro` | Yes (`Vec<bool>`) | Yes (bit-parallel `peq[128]` + `TZCNT`, 0 alloc `<= 256`) |
| `jaro_winkler` / `generic_jaro_winkler` | Yes | Yes (exact IEEE-754 parity, single-pass UTF-8) |
| `sorensen_dice` | Yes (`String` + `HashMap`) | Yes (exact `White_Space` + byte-len parity, 0 alloc stack multiset) |
| `best_match` / `best_match_index` / `top_k` | No | Yes |
| Freestanding `wasm32-unknown-unknown` & `0 unsafe` | Yes | Yes (`caps: []`, `0 unsafe`, `std` only) |

## Known Limitations & Upstream Parity Notes

- **`sorensen_dice` denominator on multi-byte UTF-8:** To maintain 100%
  numerical parity with `strsim 0.11.1`, `sorensen_dice` reproduces upstream's
  exact denominator `(a_utf8_bytes + b_utf8_bytes - 2)` on the
  whitespace-stripped UTF-8 strings (rather than scalar count). For pure ASCII
  strings both quantities are identical.
- **Stack hot-path thresholds:** ASCII inputs up to `256` bytes and non-ASCII
  UTF-8 inputs up to `128` Unicode scalars execute with zero heap allocations
  across all metrics. Longer inputs transparently allocate `Vec` buffers and
  produce identical results with no hard length cap.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `strsim` 0.11.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`538754262681900162`), ABBA interleaving, and `5×` liveness gates. Full harness and all 300 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 297-strsim Benchmark Workload (All 9 String Similarity & Edit-Distance Metrics)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 6.312 ms/call | 20.997 ms/call | **Blood 3.33× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1624 KiB | 2232 KiB | -27% |
| **Native ELF binary** (stripped release) | 217.0 KiB | 326.9 KiB | -34% |
| **Release build time** (cold) | 2.2s | 2.4s | 1.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 8.087 ms/call | 28.990 ms/call | **Blood 3.58× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 82.7 KiB / **27.3 KiB** | 37.1 KiB / 15.5 KiB | +76% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 52.7 KiB / **22.7 KiB** | 29.3 KiB / 13.7 KiB | +66% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=70 executed=70 passed=70 failed=0 skipped=0 refused=0` (0.77s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 3.33× faster natively** (`6.312 ms` vs `20.997 ms`) and **Blood is 3.58× faster in WASM32** (+66% `Oz` gz), with `0 unsafe`, `caps: []`, -34% native ELF, and -27% Peak RSS.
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

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and algorithmic references are documented in [`NOTICE.md`](NOTICE.md).
