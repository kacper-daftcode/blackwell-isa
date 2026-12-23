# Blackwell Silicon Laws — Part 4 (2026-12-15): `sm_103a` `tcgen05` 5-Tier `UR/UP` Latency, `[Y = 1, S12..S15]` Collapse, Numerical Accumulators & `A`-Stationary/`B`-Streaming Power (`sm_120` & `sm_103a`)

**Date:** 2026-12-15 (encoded in `blackwell-isa` `isa12`, 2026-12-22)

**Silicon Targets:**
- **SM120 (`GB202`)**: NVIDIA RTX PRO 6000 Blackwell Workstation/Server & RTX 50-series (`sm_120`)
- **SM103a (`Blackwell Ultra`)**: NVIDIA HGX B300 SXM6 AC (`148` SMs, dual-die NV-HBI `76 + 72`, `sm_103a`, CUDA `13.3.73`)
- **Prior-Art Attribution:** Documented B200 NVFP4 baseline accumulator properties follow `sf-tensor/MODEL.md`. All cross-SKU extensions (`MXINT8`, `E0M3`, `MX-E3M4`, `UTCOMMA K=96`, `UE4M3` subnormals/bit-7/pairwise zero-detect, `QFMA4`, `MUFU.EX2`, `B/A` spatial asymmetry, and `sm_103a` `tcgen05`/`[Y=1, S12..S15]` control-word physics) are independently certified across `2,116 / 2,116` bit-exact cross-SKU tests and `364 / 364` independent `>= 7.2 s` NVML windows (`δ_XOR = 0.50`, exact Student's `t`).

---

## 1. P0 `sm_103a` `tcgen05` 5-Tier `UR/UP` Latency & `[Y = 1, S12..S15]` Control-Word Collapse

### 1.1 Universal `sm_103a` `[Y = 1, S12..S15]` Control-Word Collapse
- Isolated single-producer bisection (`1,240` byte-patched variants across `UTCQMMA`, `UTCHMMA`, and `UTCOMMA.4X` at `W = 1` and `W = 32` `grid = 148`) proves that setting **`yield = 1` with `stall >= 12`** collapses hardware wait timing on live `sm_103a` silicon:
  - **`[Y = 1, S12]` and `[Y = 1, S13]`** execute as **`<= 1 cycle`**, causing `100%` silent corruption (`2/2` at `W = 1`, `444/444` CTAs at `W = 32`) even on a `2c` `UMOV → gdesc` dependency.
  - **`[Y = 1, S14]` and `[Y = 1, S15]`** collapse to `2..7c` under occupancy contention (`444/444` CTAs fail on `UIADD3`/`ULOP3`/`ULEA`/`UISETP` at `W = 32`).
  - **`[Y = 0, S10..S15]`** (`-`) pass `444/444` across all opcodes and occupancies.
- **Mandatory Law:** Strictly enforce **`Y = 0` (`-`) whenever `stall >= 12`** on `sm_103a` (and reject `[Y = 1, S12..S15]` in binary/SASS verifiers).

### 1.2 Exact 5-Tier `tcgen05` `UR/UP` Latency Matrix (`UTCQMMA == UTCHMMA == UTCOMMA.4X`)

| Tier | Producer → `tcgen05` Consumer (`UTC*MMA` / `UTCBAR`) | Role | Silicon Floor (`W = 1` & `W = 32`, `Y = 0`) | Recommended Table Floor |
|---|---|---|---|---:|
| **1** | `UMOV → tmem[UR]` | `u2` | **`1c`** (`Y = 0` & `Y = 1` both pass `444/444`) | **`1c`** |
| **2** | `UMOV → gdesc[UR_{2k}]` / `UR_{2k+1}` (`lo` & `hi`) | `u0`, `u1` | **`2c`** (`S01:Y` fails `444/444`; `S02..S11` pass) | **`2c`** |
| **3** | `UIADD3` / `ULOP3` / `ULEA → gdesc[UR]` (`lo` & `hi`) | `u0`, `u1` | **`8c`** (`1..7c` fail; `8..15c` pass) | **`9c`** (`+1c` margin) |
| **4** | `UISETP → UTC*MMA ..., UPx` (`acc_op`) | `p` | **`9c`** (`1..8c` fail; `9..15c` pass) | **`10c`** (`+1c` margin) |
| **5** | `UISETP → @UPx UTC*MMA` / `@UPx UTCBAR` (guard) | `g` | **`10c`** (`1..9c` fail; `10..15c` pass) | **`10c`** |

- Note on `UISETP → UTC*MMA acc_op`: Never price `UPx` accumulator operands with generic `defaults.pred_operand = 5` (lowering below `9c` silently corrupts `606,206 / 606,208` output elements), and always evaluate `@UPx` guards (`role = g/gc`) ahead of `mma_input` (`7c`).

---

## 2. Certified Block-Scaled Tensor-Core & `QFMA4` Numerical Accumulator Laws

### 2.1 `QMMA.SF.MXINT8` (`0x47e`, `sm_120`) — 40-Bit RTZ Fixed-Point Window
- Operand encoding is signed 8-bit fixed-point `s8 / 64.0` (`0x01 = 2^-6`, `0x40 = +1.0`, `0x7F = 127/64`, `0x80 = -2.0`).
- Internal accumulator implements an exact **`40`-bit RTZ fixed-point window (`max_d = 39`: `d = 39` live, `d = 40` zero)** with invariant scale-anchored floor **`2^(e_sf - 39)`** across the entire 14-bit product range `2^-12` (`0x01 × 0x01`, `max_d = 27`) through `2^+2` (`0x80 × 0x80 = +4.0`, `max_d = 41`), with exact RTZ on both signs (`±2^24`).
- `UE8M0` scale extremes: `0x00 × 0xFE × 1 = 1.0`, `0xFE × 0xFE × 0 = 0`, `0xFE × 0xFE × 1 = +Inf`, `0xFF × 0x7F × 0 = 0x7fffffff`.

### 2.2 `OMMA.SF` (`0x47f`) & `UTCOMMA` — `E0M3` `34b` vs `E2M1` `36b`, `UE4M3` Subnormals & Pairwise Zero-Detect
- **Exact 2-bit accumulator shift (`E0M3` vs `E2M1`):** Sign-magnitude `E0M3` (`0x8 = -0`, `0x9..0xF = -1..-7`) has exact **`max_d = 33` (`34`-bit window, floor `2^-33`)** vs `E2M1`'s **`max_d = 35` (`36`-bit window, floor `2^-35`)** across both `UE4M3.4X` and `E8(.4X)` on both `sm_120` and `sm_103a`.
- **`UE4M3` bit-7 silent mask & subnormal `raw_exp = -6` clamp:** Bit 7 of `UE4M3` scale bytes is silently masked (`0x80..0xFF == 0x00..0x7F` bit-exact: `0xB8 = +1.0`, `0xFE = +448.0`, `0xFF = 0x7fffffff` NaN). Subnormal scales `0x01..0x08` (`0x81..0x88`) clamp their exponent anchor at **`raw_exp = -6`** (single subnormal → `2^-41` NVFP4 / `2^-39` E0M3; **dual subnormal clamps BOTH → `2^-47` NVFP4 / `2^-45` E0M3, `-6b` precision loss**).
- **Pairwise-product zero-data gating:** Block zero-gating is a **pairwise-product zero-detector (`∀k: A[k]·B[k] == 0` or `sf == 0`)** placed AFTER `A·B` multiplication and BEFORE the `K = 16` adder tree (`all0`, `-0`, `half0`, and `disjointNZ` all survive; `cancelSub` wipes).

### 2.3 `UTCOMMA MXFP4 K = 96` (`sm_103a`) — Unified `36b` Window & Efficiency
- `UTCOMMA` `K = 96` (`idesc` bit 31 = 1) executes `96 / 96` 1-hot exact in a **single unified `36`-bit RTZ window (`max_S = 35`)** spanning all three blocks `[B0, B1, B2]` with zero `K = 64 + 32` split (verified against all 6 cross-block split-killers), obeying identical `UE8M0` extremes and pairwise-product zero-detect.
- Efficiency vs `NVFP4 K = 64`: **`-14.6%` fJ/FLOP (`101.6` vs `118.9`)** iso-clock and **`+5.30%` TDP TFLOPS (`8,679.5` vs `8,242.9`)** under `1,100 W` TDP.

### 2.4 `UTCQMMA` `MX-E3M4` (`af = 2`) & `QFMA4` (`0x27b`)
- **`MX-E3M4` (`af = 2`):** Normal `max_d = 25` (`26b`), subnormal `max_d = 21` (`+4b` shift), `0x7E = +30.0`, `0xFE = -30.0`, `0x7F/0xFF = 0x7fffffff` NaN (`0x01 = 2^-6`).
- **`QFMA4` (`0x27b`, `sm_103a`):** 4-lane fused single-rounding IEEE-754 RNE (no double rounding, both `+` and `-` ties, subnormal RNE ties); exact `-0.0` across all 8 `(±0)*(±0)+(±0)` combinations; `E3M4` `0x7F/0xFF = NaN` (canonical `0x7F` on negative overflow); `.SATFINITE` clamps overflow to `±448` (`E4M3`), `±57344` (`E5M2`), `±30.0` (`E3M4`) **and clamps input `±Inf` in `E5M2` to `±57344`**; `E4M3.E4M3.E8` decodes `SrcB = UE8M0` and `SrcC = E4M3`.

---

## 3. Universal `A`-Stationary/`B`-Streaming Law, Special-Value RTL & `MUFU.EX2` Early-Out

### 3.1 Universal Blackwell `A`-Stationary / `B`-Streaming Power Asymmetry
- **`B/A` spatial energy ratio:**
  - **`sm_103a` `tcgen05`:** `24.3×–32.1×` (SMEM K-major `29.1×`, MN-major `32.1×`, 32B/64B swizzle `25.0–25.3×`), **`93.4×`** (TMEM-A), **`208.5×`** (A-Collector).
  - **`sm_120` warp-level MMA:** **`2.55×`** (`HMMA.BF16`), **`2.95×`** (`OMMA.SF.NVFP4`), **`4.43×`** (`QMMA.SF.E4M3`, `11.2×` spatial/temporal, `+295..+391 MHz` TDP).
- **Bit-exact `C^T = B^T A^T` transpose policy (`0 / 16,384` diffs, `sm_103a` `1,100 W` TDP):**
  - **Structured row-wise sparsity** (MoE / padded tokens / dead rows): always wins (**`+5.93%` @ 25%**, **`+11.49%..+12.44%` @ 50%**, **`+14.60%` uncapped @ 75%**, **`-387 W / +11.01%` @ 100%**).
  - **Unstructured elementwise sparsity (`<= 50%`):** transposing **hurts** (`-3.88%` @ 25%, `-2.60%` @ 50% E4M3, `-5.42%` @ 50% BF16); crossover is **`~60%`** (`+5.10%` @ 75%).

### 3.2 `0.00`-Cycle Special-Value Penalty & Cross-SKU `qNaN` RTL Divergence
- **Latency/throughput:** Exact **`0.00`-cycle** penalty (`<= 0.0158c`) across all vector and TC datapaths for `sNaN`, subnormals, `±Inf`, `MUFU.RCP(0/-0/sub/sNaN)`, `MUFU.SQRT(-1)`, and live `C = subnormal`.
- **Cross-SKU `qNaN` RTL divergence:** `sm_120` `QMMA.SF.E4M3` genuinely clock-gates `qNaN` **`-365.8 pJ` (`-33.0 W` @ `188` SMs)** below `zero_sf7f` (true `δ_XOR = 0.50` `norm50 = 3,884 pJ_dyn`), whereas `sm_103a` `UTCQMMA.E4M3` has **zero NaN gating** (`qNaN` is `+22.7 W` above zero from `0x7fffffff` 31-bit TMEM write/read bit-weight power; `UTCQMMA.SP` `act_const1` drops `-30.7 W` below `act_nan`).
- **NVFP4 scale gating parity (`δ_XOR = 0.50`):** `sm_120` (`sf_00 = -27.0%`, `sf_7F = -17.5%`, `subnorm_pm = -31.6%`) matches `sm_103a` (`sf_00 = -29.7%`, `sf_7F = -15.5%`, `subnorm_pm = -31.9%`).

### 3.3 Exact `MUFU.EX2` LUT Early-Out Comparator (`|x| >= 128.0f`)
- Hardware `MUFU.EX2` LUT bypass triggers strictly at **`biased_exp >= 0x86` (`|x| >= 128.0f`)** on both `sm_120` (`-24.0 W`) and `sm_103a` (`-27.5 W` neg / `-40.7 W` pos), saving `~225–252 pJ/warp-op` (`-70%..-82%`) — **NOT `-126.0f`** (inputs in `(-128.0, -126.0]` flush to `0` via FTZ while still executing the full LUT).
- Non-FTZ `ex2.approx.f32`/`exp2f` emits a **4-instruction wrapper** (`__expf` emits 5), opening the `(-256.0, -126.0)` trap interval and costing `-4.72%..-5.33%` TFLOPS / `+4.96%..+5.80%` J on `sm_103a` (`-1.38%` / `+1.7–2.1%` J on `sm_120`) on causal `seq = 1024/2048` FlashAttention.

---

## 4. System-Level Dispatch, PDL Carveout & Multi-Engine Laws (Summary)

- **PDL carveout CTA-piling:** Mismatched L1/SMEM carveouts across dependent kernels trigger CTA-piling (`-41.0%` `sm_103a` / `-13.8%` `sm_120`), resolved with `0 B` SMEM via `cudaFuncAttributePreferredSharedMemoryCarveout` (`16%` `sm_103a` / `33–50%` `sm_120`); omit redundant `__threadfence()` before `PREEXIT; EXIT`.
- **One-PCIe-Aperture-Egress & 2-OS-process `NVDEC` preemption:** Concurrent outbound PCIe writes across distinct `{PEER_i, PEER_j, SYSMEM}` apertures collapse `12×–18×` (including `CE + SM`); separate-process `NVDEC map = 1` triggers hidden context-switch preemption (`-16.89%` `sm_103a` BF16 `tcgen05`, `-13.66%` `sm_120` TC; `map = 0` = `0.00 pp`).
- **`sm_103a` `15/16` per-GPC TC clock-stretcher:** Locked at `0.9363–0.9375` (`15/16`) above `1,800 MHz` across all special values and disengages monotonically under `1,100 W` TDP (`1,768 → 0.958`, `1,620 → 0.985`, `1,490 MHz → 0.994`), producing pre-warmed exact Student's `t` burst→steady TDP ranking inversions (`+0.875% → -1.187%`, `p_t = 0.00393` on dual-pipe `4 UIMAD + 4 IMAD + 2 LDCU + .reuse`).
