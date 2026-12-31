# Changelog

All notable changes to `strsim` (`Blood-Libs/strsim`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Core Types & Primitives (`types.blood`):** `StrSimError`
  (`DifferentLengthArgs`, `.message()`), `Metric` (`Jaro`, `JaroWinkler`,
  `NormalizedLevenshtein`, `NormalizedDamerauLevenshtein`, `SorensenDice`,
  `.score()`), `RankedMatch`, zero-alloc UTF-8 scalar decoding, exact
  25-code-point Unicode `White_Space` classification, and 64-bit accelerated
  common prefix/suffix stripping.
- **Hamming (`hamming.blood`):** `hamming` with SIMD `u8x32`/`u8x16` ASCII fast
  path and zero-allocation UTF-8 fallback, plus `generic_hamming`,
  `generic_hamming_u8`, `generic_hamming_u32`, and `generic_hamming_u64`.
- **Levenshtein (`levenshtein.blood`):** `levenshtein` and
  `normalized_levenshtein` powered by Myers' 64-bit single-word (`<= 64`, ASCII
  & Unicode) and multi-word block (`65..=256`, ASCII) bit-parallel algorithms
  with single-row DP fallback, plus `generic_levenshtein`,
  `generic_levenshtein_u8`, `generic_levenshtein_u32`, and
  `generic_levenshtein_u64`.
- **OSA & Unrestricted Damerau-Levenshtein (`damerau.blood`):** `osa_distance`
  powered by Hyyrö's 64-bit bit-parallel OSA (`<= 64`) and zero-copy rotating
  3-row stack DP; `damerau_levenshtein` and `normalized_damerau_levenshtein`
  powered by Zhao & Sahni's linear-space algorithm with zero-copy ping-pong
  stack rows (`<= 64`/`<= 256` ASCII, `<= 128` Unicode); plus all
  `generic_osa_distance*` and `generic_damerau_levenshtein*` slice variants.
- **Jaro & Jaro-Winkler (`jaro.blood`):** `jaro` and `jaro_winkler` with
  bit-parallel `peq[128]` matching, `TZCNT` transposition counting, stack flag
  buffers, and exact `strsim 0.11.1` IEEE-754 parity, plus all
  `generic_jaro*` and `generic_jaro_winkler*` slice variants.
- **Sørensen-Dice (`sorensen.blood`):** `sorensen_dice` with exact Unicode
  `White_Space` stripping, zero-alloc stack open-addressed bigram multiset
  tables (`64`/`256`/`512` slots), deterministic `O(N log N)` sorted fallback,
  and exact `strsim 0.11.1` UTF-8 denominator parity.
- **Zero-Copy UTF-8 Slice APIs:** `hamming_utf8`, `levenshtein_utf8`,
  `normalized_levenshtein_utf8`, `osa_distance_utf8`, `damerau_levenshtein_utf8`,
  `normalized_damerau_levenshtein_utf8`, `jaro_utf8`, `jaro_winkler_utf8`, and
  `sorensen_dice_utf8` for borrowing validated `[u8]` UTF-8 slices directly.
- **Candidate Ranking (`search.blood`):** `best_match_index`, `best_match`, and
  `top_k`.
- **Verification Suite (`strsim_tests.blood`, `budget_property_tests.blood`):**
  70 tests porting 100% of `strsim 0.11.1`'s unit and integration tests, 6
  `@budget(max_heap_allocs: 0)` proofs covering all 9 metrics and
  `best_match_index`, 7 `std.Tape` property tests validating oracle equivalence
  and metric axioms, and zero-trap fuzzing over arbitrary byte slices.
