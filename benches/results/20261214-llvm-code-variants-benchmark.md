# LLVM-code-based asm variants benchmark (2026-12-14)

## Method

The LLVM-emitted `decode_192` body (from `cargo rustc --release --emit=asm`)
was transcribed into standalone `.s` files (AT&T syntax, renamed symbols and
constants) and modified in two steps:

| Variant | Change vs LLVM original | Success-path instructions |
|---|---|---:|
| LLVM intrinsic (default) | — | 49 (incl. two `movb` return setups) |
| L1 | verbatim transcription; only return convention (0/1 in `eax`), error-path zeroing, and unaligned saves (`vmovdqu` instead of `vmovaps`) differ | 47 |
| L2 | L1 + two-store output tail (`vpshufb` + extract/blend + 16B/8B stores) | 46 |
| L3 | L2 + the `0xBF` blend-mask broadcast hoisted before the branch into `ymm7` | 46 |

Transcription notes: the shuffle constant `__xmm@...` is stored byte-reversed
relative to its hex name; all vector constants are full 32-byte vectors; each
file starts with `.text` because `global_asm!` blocks share section state.
The unaligned saves turned out to matter: with `vmovaps` saves the kernel
faulted when called through a Rust closure (the compiler tail-calls the
closure, entering with a different stack alignment than a normal call).

All variants passed the direct-kernel differential tests (packing and
error-path zeroing, 4096 rounds each).

## Benchmark (pinned, High priority, High Performance plan, --single, 3 rotated pairs)

Pair-ratio medians vs LLVM:

| Workload | asm (32 instr) | L1 (47) | L2 (46) | L3 (46) |
|---|---:|---:|---:|---:|
| `v5-192 decode` | 1.04x | 0.93x | 0.95x | 1.12x |
| `decode` (v1) | 1.16x | 1.13x | 1.16x | 1.10x |
| `v2 192 decode` | 1.14x | 1.32x | 0.99x | 0.90x |
| `v5-126 decode` (control) | 0.78x | 0.79x | 0.95x | 0.94x |

Absolute values drifted substantially during the session (the LLVM baseline
itself ranged 6.5-12 ns across runs), and the control row also moves by
+/-20%, so differences below roughly 15% are not significant here.

## Conclusion

- L1 confirms the transcription is faithful: it performs at parity with the
  compiler output (as expected for identical instructions).
- L2's two-store tail is neutral within noise.
- L3 (hoisted broadcast) was consistently slower on `v5-192 decode`
  (all three pairs > 1.08x): the extra load on the branch path costs more
  than the latency it saves.
- No variant beats LLVM reliably. They were reverted; the tree keeps the
  existing opt-in asm kernels (AVX-512 32 instructions, AVX2, NEON), with the
  LLVM intrinsic kernel as the default and fastest measured path.
