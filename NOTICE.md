# NOTICE

`strsim` (`Blood-Libs/strsim`) is an independent, clean-room pure Blood
implementation of the string similarity and edit-distance algorithms popularized
by `strsim-rs`.

## Upstream Reference Studied

- **Project:** `rapidfuzz/strsim-rs` (crate `strsim` `0.11.1`, 1.48B+ downloads on crates.io)
  - **Repository:** <https://github.com/rapidfuzz/strsim-rs>
  - **Documentation:** <https://docs.rs/strsim/0.11.1/strsim/>
  - **Crates.io `strsim 0.11.1` VCS SHA (`.cargo_vcs_info.json`):** `76c5a900e6e12cfc605eee5ab6e36300384c8682`
  - **Original Authors / Copyright:**
    - Copyright (c) 2015 Danny Guo
    - Copyright (c) 2016 Titus Wormer
    - Copyright (c) 2018 Akash Kurdekar
    - Maintained by Max Bachmann (`rapidfuzz/strsim-rs`)
  - **Original License:** MIT License (`MIT`)

## Algorithmic References & Semantics Implemented

- **Hamming (`hamming.blood`):** Unicode scalar position comparison returning
  `StrSimError.DifferentLengthArgs` (`"Differing length arguments provided"`) on
  unequal scalar counts, accelerated by SIMD `u8x32`/`u8x16` on ASCII inputs.
- **Levenshtein & Normalized Levenshtein (`levenshtein.blood`):** Myers' (1999)
  64-bit single-word and multi-word block bit-parallel edit distance with
  lossless common prefix/suffix stripping, single-row stack DP, and `Vec<u64>`
  fallback. Exact `1.0 - dist / max(len_a, len_b)` IEEE-754 normalization.
- **Optimal String Alignment (`damerau.blood`):** Hyyrö's (2003) 64-bit
  bit-parallel restricted Damerau-Levenshtein algorithm (`m <= 64`) with
  zero-copy rotating 3-row stack DP (`65..=256`) and `Vec<u64>` fallback.
- **Unrestricted Damerau-Levenshtein & Normalized Damerau-Levenshtein
  (`damerau.blood`):** Zhao & Sahni's linear-space Damerau-Levenshtein algorithm
  with zero-copy ping-pong stack rows and Lowrance-Wagner 2D grid support for
  arbitrary generic `[T]` slices.
- **Jaro & Jaro-Winkler (`jaro.blood`):** Bit-parallel `u64` matching with
  `peq[128]` and `TZCNT` transposition counting (`<= 64`), stack flag buffers
  (`<= 256`), and exact `strsim 0.11.1` IEEE-754 arithmetic (prefix scale `0.1`,
  capped at 4 scalars, boost threshold `> 0.7`).
- **Sørensen-Dice (`sorensen.blood`):** Exact `strsim 0.11.1` parity including
  all 25 Unicode `White_Space` scalars (matching Rust `char::is_whitespace`),
  `(char, char)` bigram multiset intersection, and `strsim 0.11.1`'s UTF-8 byte
  length denominator `(a_utf8_bytes + b_utf8_bytes - 2)` on the whitespace-stripped
  strings.

This repository contains no Rust source code copied verbatim from upstream; all
Blood source files are original implementations written in Blood `v0.0.26` and
licensed under the MIT License (see `LICENSE`).
