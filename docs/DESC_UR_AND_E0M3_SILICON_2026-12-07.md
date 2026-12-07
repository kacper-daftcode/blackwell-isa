# Blackwell Silicon Notes (2026-12-07): `E0M3` (`NVINT4`), `E3M4` Double Errata, `desc[UR]` L2 Policy Bitfield & B300 Cost Model

**Date:** 2026-12-07  
**Silicon Targets:**
- **SM120 (`GB202`)**: NVIDIA RTX PRO 6000 Blackwell Workstation Edition (`188` SMs), verified alongside `nvdisasm 13.1.80` (`-b SM120a`)
- **SM103a (`Blackwell Ultra`)**: NVIDIA HGX B300 SXM6 AC (`148` SMs, CUDA `13.3.73`), verified alongside `nvdisasm 13.1.80` (`-b SM103a`)

---

## 1. Decoded 64-Bit `desc[UR]` L2 Cache Policy Bitfield (`bits[63:52]`)

Global memory instructions with `desc[URm][Rn.64]` pass a 64-bit cache-eviction policy descriptor in an even uniform register pair (`URm:URm+1`, with `URm+1` holding `bits[63:32]`). Probing PTX `createpolicy.fractional.L2.*`, `createpolicy.range.L2.*`, and `createpolicy.cvt.L2.b64` directly on SM120 silicon yields the following exact 64-bit encodings:

| PTX Policy | 64-bit `desc[UR]` Word | `bits[63:52]` | Decoded Semantics |
|---|---|---|---|
| `fractional.L2::evict_unchanged`, `1.0` | `0x10f0_0000_0000_0000` | `0x10f` | tag=`1`, mode=`0` (frac), prio=`00` (`unchanged`), frac=`0xf` (`1.0`) |
| `fractional.L2::evict_first`, `1.0` | `0x12f0_0000_0000_0000` | `0x12f` | tag=`1`, mode=`0` (frac), prio=`01` (`evict_first`), frac=`0xf` (`1.0`) |
| `fractional.L2::evict_last`, `1.0` | `0x14f0_0000_0000_0000` | `0x14f` | tag=`1`, mode=`0` (frac), prio=`10` (`evict_last`), frac=`0xf` (`1.0`) |
| `fractional.L2::evict_normal`, `1.0` | `0x16f0_0000_0000_0000` | `0x16f` | tag=`1`, mode=`0` (frac), prio=`11` (`evict_normal`), frac=`0xf` (`1.0`) |
| `fractional.L2::evict_first.L2::evict_unchanged`, `0.50` | `0x1270_0000_0000_0000` | `0x127` | prio=`evict_first`, frac=`0x7` |
| `fractional.L2::evict_last.L2::evict_unchanged`, `0.25` | `0x1430_0000_0000_0000` | `0x143` | prio=`evict_last`, frac=`0x3` |
| `fractional.L2::evict_last.L2::evict_unchanged`, `0.75` | `0x14b0_0000_0000_0000` | `0x14b` | prio=`evict_last`, frac=`0xb` |
| `fractional.L2::evict_first.L2::evict_unchanged`, `0.125` | `0x1210_0000_0000_0000` | `0x121` | prio=`evict_first`, frac=`0x1` |
| `range.L2::evict_last.L2::evict_unchanged` (`1 MiB / 4 MiB`) | `0x1c30_0400_0000_0000` | `0x1c3` | tag=`1`, mode=`1` (`bit 59=1`: range), prio=`10` (`evict_last`) |
| `range.L2::evict_first.L2::evict_unchanged` (`2 MiB / 8 MiB`) | `0x1a44_0400_0000_0000` | `0x1a4` | tag=`1`, mode=`1` (`bit 59=1`: range), prio=`01` (`evict_first`) |
| `cvt.L2.b64` (from range policy) | `0x1c30_0400_0000_0000` | `0x1c3` | Identity pass-through on Blackwell |

**Bitfield layout (`bits[63:52]`):**
- `bits[63:60]` = `0x1`: L2 cache policy descriptor tag.
- `bit 59`: policy mode (`0` = fractional, `1` = address-range).
- `bits[58:57]`: primary L2 eviction priority (`00` = `evict_unchanged` [`0x10`], `01` = `evict_first` [`0x12`/`0x1a`], `10` = `evict_last` [`0x14`/`0x1c`], `11` = `evict_normal` [`0x16`]).
- `bit 56`: `0` in fractional mode (`0x10`/`0x12`/`0x14`/`0x16`).
- `bits[55:52]`: 4-bit fractional ratio (`0x1` = `0.125`, `0x3` = `0.25`, `0x7` = `0.50`, `0xb` = `0.75`, `0xf` = `1.0`; `floor(16*f) - 1` clamped to `[0, 15]` across all probed fractions). In range mode (`bit 59 = 1`), `bits[55:32]` carry the encoded range-window parameters.
- Practical SASS shortcut: loading the upper 32-bit word with `UMOV UR(m+1), 0x12f00000` (`evict_first 1.0`) or `0x14f00000` (`evict_last 1.0`) and `UMOV URm, 0x0` constructs a valid `desc[URm]` cache policy directly without calling `createpolicy`.

---

## 2. `QMMA.SF` (`0x47a`) `E3M4` Double Errata Fix (`sm120.json`)

Exhaustive 256/256-byte silicon sweeps on SM120 (`QMMA.SF`, `0x47a`) and B300 (`UTCQMMA`, type code `2`) identified and corrected two defects in the prior `E3M4` rows:

1. **Numerical Semantics Errata:** `E3M4` (`[S:1][E:3][M:4]`, exponent bias `= 3`) encodes **`0x7F` and `0xFF` as `NaN`** (no Inf, matching OCP FP8 `E4M3`), with maximum finite magnitude **`0x7E = +30.0` / `0xFE = -30.0`** — correcting the earlier claim of `±31.0 / no NaN` (verified 256/256 bytes, 0 mismatches, on both operand A and operand B).
2. **Asymmetric Bit-Swap & Guard Errata:** All 20 asymmetric `E3M4` InsKeys in `sm120.json` (10 dense `QMMA.SF.16832` + 10 sparse `QMMA.SF.SP.16864`) previously swapped operand A (`hi[18] = 0x040000`, `{hi[19], hi[18], hi[14]}`) and operand B (`hi[20] = 0x100000`, `{hi[21], hi[20], hi[15]}`), baked `PT` guard `0x7000` into `lo64` (plus `0x600000000000747a` on sparse rows), and omitted `neg`, `reuse`, `ureg_shr3`, and sparse `imm` fields. All 22 `E3M4` InsKeys now carry exact `and_base`, canonical `E4M3` `fields`/`variable_mask`, and full decode/encode round-trip support (`encode_only` removed).

---

## 3. `E0M3` (`NVINT4`) Complete Suite (`sm120.json` & `sm103a.json`)

`E0M3` is Blackwell's undocumented 4-bit sign-magnitude integer format (`[S:1][MMM:3]`, values `[-7..+7]`):

- **`OMMA.SF` (`0x47f`, 24 new InsKeys in `sm120.json`):** `hi[14]=1` selects `A=E0M3`, `hi[15]=1` selects `B=E0M3`, `hi[16]=1` selects 2:4 pair-sparse `SP.168128`. Covers `{E0M3.E2M1, E2M1.E0M3, E0M3.E0M3} × {E8.4X, UE4M3.4X} × {dense 16864, sparse SP.168128} × {plain, _UP}`.
  - **Hardware legality law:** `E0M3` is strictly **`4X`-only (block=16)**. Both `.E8` (2X, block=32) and `.UE4M3` (2X) with `E0M3` trap `CUDA_ERROR_ILLEGAL_INSTRUCTION (715)` on SM120 silicon despite `nvdisasm 13.1` decoding `.E8` 2X, and are intentionally excluded.
  - Measured peak on RTX PRO 6000 Blackwell (188 SMs): `2.19 PFLOPS` dense, `4.34 PFLOPS` 2:4 sparse (`48/48` sparse metadata tests exact; `0/8,192` bad bits on real `Qwen3.5-0.8B` tiles).
- **`F2FP` `E0M3` (`0x63e` & `0x23e`, 12 `mod_groups` in `sm120.json`, 20 in `sm103a.json`):**
  - `0x63e` scaled BF16 unpack (`F2FP_R_R_R`, 4 groups on both): `BF16,E0M3[,RELU][,SATFINITE],UNPACK_B` (supports `.B0..B3` shared scale and `.H0`/`.H1` dual independent nibble scale; `0 / 327,680` pair mismatches on SM120; scaled F16 traps `715`).
  - `0x23e` unscaled F16 unpack (`F2FP_R_R`, 2 groups on both): `E0M3,F16[,RELU],UNPACK_B` with `.B0..B3` source byte selectors (`0 / 512` pair mismatches; unscaled BF16 traps `715`).
  - `0x23e` FP32 → E0M3 pack (`F2FP_R_R_R_R`, 2 RN groups on both + **8 `.RS` stochastic-rounding groups on `sm103a.json` ONLY**): exact IEEE RNE (`0 / 302` ULP/Inf/NaN mismatches on SM120; `.RS` verified live on B300 and traps `CUDA 715` on SM120).
  - `0x23e` BF16/F16 → E0M3 pack (`F2FP_R_R_R`, 4 groups on both): `{E0M3,F16 | BF16,E0M3}[,RELU],SATFINITE,UNPACK_B_MERGE_C` (`0 / 262,144` exhaustive half-input mismatches on SM120).

---

## 4. B300 (`sm_103a`) `cost_model` Microarchitecture Addendum (`sm103a.json`)

Recorded directly in `sm103a.json["cost_model"]` (mirrored in `cubit/tables/cost_sm103a.json`) from live 148-SM B300 port probes (`exp4b`/`exp4c`), 36-kernel shipping SASS audit, and 15-rep cold-L2 AB/BA FlashAttention-4 PoC:
- **Anti-pairing (`0%` overlap):** `FFMA2/FMUL2/FADD2 × {IMAD, HFMA2, HADD2, HMUL2}` at `d=1` serializes completely (`penalty_cy = 2.0`).
- **SMSP dual-issue overlap ratios:** `IMAD | LOP3 = 0.94`, `IMAD | SHF = 0.923`, `FFMA2 | MUFU.EX2 = 1.85×` vs scalar `FFMA | MUFU.EX2`.
- **Softmax pacing & `MUFU.EX2.BF16x2`:** target `1× FFMA2 : 2× MUFU.EX2` (`<= 5.5 hw cy/EX2`); avoid `MUFU.EX2.BF16x2` (`-9.86%` FA4 regression, `10,870×` higher numerical divergence).
- **TMEM `LDTM`/`STTM` shape differentiation:** `LDTM.32x32b.{x16,x32,x64}` (`435.6 B/cy/SM`, `credit = 1.0`) vs `LDTM.16dp256bit` / `16x256b` (`181.8–193.6 B/cy/SM`, `2.25×` cliff, `credit = 2.25`) and split `16dp32bit_t0_t15/t16_t31` (`credit = 2.0`).
