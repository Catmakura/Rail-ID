# More-instructions asm variants benchmark (2026-12-14)

## Variants tried

All behind the opt-in `asm` feature family, selected by additional features.
Two new kernels were implemented on top of the existing AVX-512 kernel, both
allowed to use more instructions in exchange for shorter dependency chains:

| Variant | Idea | Success-path instructions |
|---|---|---:|
| LLVM intrinsic (default) | compiler-generated | 49 |
| AVX-512 asm (current) | k-mask compares, masked delta adds, 2 stores | 32 |
| V2 (parallel candidates) | candidates computed before the branch, pairwise blend tree | 39 |
| ZMM | same algorithm on 512-bit registers | 42 |

Both new kernels passed the full differential test suite (including direct
kernel tests with 0xEE-prefilled buffers and error-path zeroing). The ZMM
kernel needed the masked 32-byte load (`vmovdqu8 ... {k}{z}`) and 64-byte
constants; plain `vmovdqu zmm` loads are rejected by the assembler in favor of
`vmovdqu64`.

## Benchmarks

Pinned to one logical CPU, High priority, High Performance power plan,
`cargo bench --bench native -- --single`.

### Four-mode round (3 pairs each)

Pair-ratio medians vs LLVM:

| Workload | asm (32) | V2 (39) | ZMM (42) |
|---|---:|---:|---:|
| `v5-192 decode` | 1.09x | 0.73x | 1.25x |
| `decode` (v1) | 1.08x | 1.03x | 1.38x |
| `v2 192 decode` | 1.20x | 1.04x | 1.15x |
| `v5-126 decode` (control) | 0.91x | 0.61x | 1.00x |

The control row (126-bit decode does not use the 192-bit kernel) also showed
a 0.61x "win" for V2, which exposes an order/warm-up artifact: modes ran in a
fixed order per pair, so the third slot benefited. ZMM was slowest by every
measure (minimum values 12.4 ns vs LLVM 6.9 ns on `v5-192 decode`), consistent
with double-pumped 512-bit datapaths on Zen 4.

### Focused alternating re-measurement (V2 vs LLVM, 4 pairs, order swapped)

| Workload | Pair ratios V2/LLVM | Median |
|---|---|---:|
| `v5-192 decode` | 1.15, 1.46, 1.34, 1.92 | **1.40x slower** |
| `decode` (v1) | 1.25, 1.57, 1.19, 1.38 | **1.31x slower** |
| `v2 192 decode` | 2.03, 1.53, 1.66, 0.78 | **1.60x slower** |
| `v5-126 decode` (control) | 1.58, 0.76, 1.34, 1.26 | 1.30x |

With the order alternated, V2 lost every pair on the 192-bit rows. The earlier
apparent win was measurement order, not the kernel.

## Conclusion

Adding instructions to shorten dependency chains did not help on this host:
the extra blends, candidate moves and compares cost more than the latency
they save, and the 512-bit form pays double-pumping. Both variants were
reverted. The tree keeps the current 32-instruction AVX-512 kernel and the
39-instruction AVX2 kernel behind the opt-in `asm` feature; the default LLVM
intrinsic kernel remains the fastest measured option. No release was made.
