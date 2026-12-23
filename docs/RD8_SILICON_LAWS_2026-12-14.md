# Blackwell Silicon Laws — Part 3 (2026-12-14): Native `FHFMA`, Scoreboard/Barrier Soundness, Credit-Return MIO Queues, Predicated RFC & V3 Energy (`sm_120` & `sm_103a`)

**Date:** 2026-12-14 (encoded in `blackwell-isa` `isa12`, 2026-12-22)

**Silicon Targets:**
- **SM120 (`GB202`)**: NVIDIA RTX PRO 6000 Blackwell Workstation/Server & RTX 50-series (`sm_120`)
- **SM103a (`Blackwell Ultra`)**: NVIDIA HGX B300 SXM6 AC (`148` SMs, dual-die NV-HBI `76 + 72`, `sm_103a`, CUDA `13.3.73`)
- **Encoding Table Closure:** Adds native FP16 (`hi[19:16] = 0x2`) + BF16 (`hi[19:16] = 0x6`) `FHFMA_R_R_R_R` (`0x223`) across all four targets (`sm103a`/`sm100a` `+8` FP16 variants each; `sm120`/`sm121a` `+1` form / `+16` FP16+BF16 variants each; `_src: "rd8-fhfma-fp16-bf16-2026-12-14"`). All other laws below record silicon metadata and cost-model entries without mutating existing encoding templates.

---

## 1. Native `FHFMA_R_R_R_R` (`0x223`) FP16 + BF16 Silicon Closure

- **Complete 16-variant encoding:** `FHFMA_R_R_R_R` (`opcode 0x223`, `variable_mask = 0x1c00000000180fffc00000fffffff000`) encodes all 8 FP16 (`hi[19:16] = 0x2`) and all 8 BF16 (`hi[19:16] = 0x6`) rounding/saturation variants (`""`, `SAT`, `RM`, `RM,SAT`, `RP`, `RP,SAT`, `RZ`, `RZ,SAT`), with independent half-register selectors `Ra.H1@83` and `Rb.H1@84`, sign/abs modifiers on `Ra`/`Rb`/`Rc`, and `.reuse` bits `@122/@123/@124`.
- **Bit-exact IEEE-754 proof:** Exhaustive live silicon verification on both `sm_120` and `sm_103a` yields **`0 / 108,512` bit differences** against IEEE-754 `.RN` across all 2,046 FP16 and 254 BF16 subnormals, signed zeros, `±Inf`, NaNs, midpoint ties, and FP32 subnormal outputs.
- **Exact fixed latency:** `FHFMA` executes on `FP_ARITH` with **`L = 4` cycles** RAW floor (`S01..S03` stale, `S04` fresh at both `W = 1` and `W = 32`) on both `sm_120` and `sm_103a`.
- **Real epilogue speedup vs `nvcc 13.3 -O3`:** On L2-resident epilogues, native `FHFMA` delivers **`1.254×` (`-17.7%` J)** at `p = 25%` and **`1.113×` (`-12.3%` J)** at `p = 100%` on `sm_103a` (`-13.3 W / -1.9%` J DRAM-bound), and **`1.031–1.064×` (`+76–103 MHz`, `-4.3%..-5.4%` J)** on `sm_120`.

---

## 2. P0 Hardware Scoreboard, Barrier & Async-Copy Soundness Laws

### 2.1 Universal `[Wx:Y:S01] → [Bx]` Scoreboard Hazard
- Across **every** Blackwell variable-latency barrier producer (`S2UR`, `LDCU`, `S2R`, `LDS`, `LDG`, `MUFU`, `SHFL`) on both `sm_120` and `sm_103a`, setting a write or read barrier with **`yield = 1` and `stall = 1` (`[Wx:Y:S01]`)** immediately before a waiter consuming **`[Bx]`** fails **`0.0%` pass** (waiter fires before the scoreboard increment commits).
- Clearing yield (`[Wx:-:S01]`, which enforces the `2.000c` per-warp re-issue floor) or raising stall (`[Wx:Y:S02]`) passes `100%` across all producers.

### 2.2 Dynamic `LDGDEPBAR[Wx]`, `6 × 54 (0x36)` Scoreboard Depth & Unconditional `DEPBAR.LE S >= 4`
- **Dynamic `LDGDEPBAR` binding (supersedes stale Aug-2026 bare-cubin note):** Certified at `W = 32` (`block = 1024`) on both `sm_120` and `sm_103a`, `LDGDEPBAR` commits to whichever hardware scoreboard is encoded in its **own `Wx` field (`W0..W5`)** — NOT unconditionally `SB0`: `LDGDEPBAR[W1] + DEPBAR.LE SB1, 0` passes `5,120 / 5,120`, while `LDGDEPBAR[W1] + DEPBAR.LE SB0, 0` or `LDGDEPBAR[W-]` corrupts `5,120 / 5,120`.
- **Unconditional `DEPBAR.LE` stall floor (`S >= 4` for BOTH `Y = 0` and `Y = 1`):** `DEPBAR.LE SBx, imm` requires **`stall >= 4`** regardless of the yield bit on both `sm_120` and `sm_103a`. `S03:Y` passes at `W = 1` only as a single-warp mirage and silently corrupts **`12.5%–48.8%` (`sm_120`)** and **`38.1%–55.0%` (`sm_103a`)** at `W = 32`.
- **Hardware scoreboard counter depth (`6 × 54`):** Each of the `6` hardware scoreboards (`SB0..SB5`) saturates at exactly **`54` (`0x36`)** outstanding operations across `LDG.32`, `LDG.128`, and `LDGSTS + LDGDEPBAR`.

### 2.3 Single-Buffered `LDGSTS.E.BYPASS` `wait_group >= 1` SMEM-WAW Corruption
- Issuing `LDGSTS.E.BYPASS` into a loop-invariant shared-memory destination `[Rbase + off]` paired with `DEPBAR.LE SBx, imm` (`imm >= 1`) silently corrupts **`4,096 / 4,096` (`100%`)** overlapping SMEM words on both `sm_120` and `sm_103a`.
- Double-buffering across `>= imm + 1` disjoint SMEM slots (or draining completely with `DEPBAR.LE SBx, 0`) restores `0 / 4,096` errors and yields `+6.37% / -6.46% J` (`sm_120`) and `+7.80% / -6.98% J` (`sm_103a`) over fair `nvcc -O3` `LDG + STS` GEMM baselines.

### 2.4 `S2UR` Non-Uniform Special-Register Silent Zero
- Reading per-thread/non-uniform special registers (`SR_TID.X`, `SR_TID.Y`, `SR_TID.Z`, `SR_LANEID`, `SR_VIRTID`) with **`S2UR`** silently writes **`0`** into `URd` on both `sm_120` and `sm_103a`.
- Only CTA-uniform special registers (`SR_CTAID.*`, `SR_CLOCKLO`, `SR_SMID`, `SR_WARPID`, `SR_NTID.*`) return valid values in `S2UR`, and `S2UR` requires a valid `Wx → Bx` completion barrier before reading `URd`.

### 2.5 Universal Post-FIFO `LDS_ADDR` WAR Hazard (Both `sm_120` & `sm_103a`)
- Both `sm_120` and `sm_103a` read `LDS` address GPRs **strictly post-MIO-FIFO**: behind `q = 3` slow `STG.128` stores, overwriting an `LDS` address GPR without a read barrier corrupts **`320 / 320` (`100%`)** elements through `S12` on **both** architectures, cured to `0 / 320` by attaching a read barrier `Rx` and waiting `Bx` before overwriting the address GPR.

---

## 3. Credit-Return MIO Queue Law, `[Y = 0, S01]` Floor, Predicated RFC & Uniform-Bridge Latencies

### 3.1 Exact Credit-Return MIO FIFO Law (`Q_hw = 5` vs `10`)
- Unifying drain-independent burst measurements across load and store operations yields a single physical vector MIO FIFO per SMSP with exact depth **`Q_hw = 5` (`sm_120`)** vs **`Q_hw = 10` (`sm_103a`, exact `2.00×`)**:
  \[\Delta t(N, S, D) = 7 + \max\!\big((N - 1) S,\; L_{\mathrm{ret}} + (N - Q_{\mathrm{hw}}) D\big)\]
  with credit-return latency `L_ret = [7, 9]c` (`sm_120`) / `[6, 8]c` (`sm_103a`).
- Separate unit queues: `LDCU` `Q = 4` (both), `SFU` `Q = 2` (`sm_120`) / `3` (`sm_103a`), `HMMA` `Q = 1` (both), and `UTCHMMA` `Q = 7` (`32.00c/op` on `sm_103a`; clean unhoisted `UTCHMMA || LDS.128` overlap is `30.0%` same-SMSP / `34.7%` disjoint-SMSP).
- `0/32` predicated-off (`@!P`) memory operations bypass the MIO FIFO completely at a flat `2.00c/op`.

### 3.2 Universal `[Y = 0, S01] == 2.000c` Per-Warp Re-Issue Floor
- Clearing the yield bit (`hi[45] = 0`, `Y = 0`) at `stall = 1` (`S01`) enforces a universal **`2.000`-cycle** per-warp re-issue floor across all execution pipes on both `sm_120` and `sm_103a` (`-50.0%` throughput on solo `FFMA`/`FADD`, `-15%..-35%` on interleaved `FFMA || UDP` even at `W = 8, 16`).

### 3.3 Predicated RFC Semantics (`sm_120 == sm_103a`)
- The 6-entry `(3 × 2)` Register File Cache (RFC) is **shared per SMSP and hardware-flushed on every warp switch** (`BAR`, `WARPSYNC`, `Y = 0`), while `:Y:S01` GTO back-to-back issue does **not** flush even at `W = 32`.
- `@!PT` never executes its body yet `hi[45] = 0` still flushes all 6 RFC entries.
- Conditionally predicated (`@P` / `@!P`) instructions exhibit two asymmetric effects:
  1. `0/32` active lanes (`@!P`) skip RF reads (`3c → 1c`) and **clear their own `(port, bank)` RFC slot even when carrying `.reuse`** (`d8` clear).
  2. `>= 1/32` active lanes allocate all 32 lanes and poison `32/32` warps via GTO `:Y:S01` stickiness (never suppress zero-write-snoop RFC errors based on high occupancy).

### 3.4 Certified Uniform-Bridge & Branch Latencies
- **`UMOV → {LDG, LDCU, LDS} desc[UR]` (`u1`):** `S01:-` (`1c`, `Y = 0`) / `S02:Y` (`2c`, `Y = 1`) → safe table floor **`L = 2`** on both `sm_120` and `sm_103a`.
- **`R2UR → LDG desc[UR]` (`u1`):** `S11:-` fails (`942c` `sm_120`, `705c` `sm_103a`), `S12:-` passes, and `Y = 1` fails at all stalls → **`L = 12` (`sm_120`) / `L = 13` (`sm_103a`, `+1c` margin)** with mandatory `Y = 0`.
- **`UIADD3 → LDCU` (`u1`):** **`L = 8`** (`4c` UDP / `6c` Vector / `8c` Stage-0).
- **`UISETP → BRA.U UP0, label` (`role = p`) vs `UISETP → @UP0 BRA label` (`role = gc`):** Operand-0 condition `BRA.U` requires **`L = 8`** (`W = 1` & `W = 32`), whereas `@UP` guard `@UP0 BRA` strictly requires **`L = 10`** (never lower `@UP` guards to `8`).
- **Guard-origin branch crossover (`R`-origin vs `UR`-origin):** For `R`-origin predicates, `@P` beats both `@!P BRA` and `R2UR + BRA.U` at `L <= 2`, and vector `@!P BRA` beats `R2UR + UISETP + BRA.U` by `6–8c` across `L = 1..32`.

---

## 4. RedTeam-S V3 (`δ_XOR = 0.50`) Energy & Sub-Instruction Physics

- **Realistic switching standardization (`δ_XOR = 0.50`):** Calibrated at realistic bit-toggle density `δ_XOR = 0.50` with matched-temperature `NOP(T)` baselines (`|ΔT| <= 1.5°C`), `grid >= 48` on `sm_120` (above VRM step), strictly disjoint DRAM slices (`>= 1.5 GiB` `sm_120` / `>= 2.3 GiB` `sm_103a`), and NVML `MemUtil == 0.0%` for local-L2 (`<= 32 MiB/die` on `sm_103a`), yielding **`6.00%` (`sm_120`)** and **`5.44%` (`sm_103a`)** held-out 14-kernel OOS MAPE.
- **Selected certified V3 dynamic warp energies (`pJ/warp-op`, 2-src ALU; add `extra_3rd_read_pj = 28 / 25 pJ` for 3-src):**
  - `FFMA`: `348` (`sm_120`) / `319` (`sm_103a`); `FHFMA.FP16`: `268` / `280`; `IMAD.WIDE`: `794` / `754` (`2.07–2.08×`); `SHFL`: `868` / `780`; `MUFU`: `392` / `366`; `NOP`: `16.5` (`16.7–19.9` full range) / `11.6`.
  - `LDS.128`: `2,086` (`sm_120`) / `2,138` (`sm_103a`); `STS.128`: `2,683` / `2,604`; local-L2 `STG.128`: `30,012` / `29,827` (`58.3 pJ/B`); disjoint HBM3e `LDG.128`: `56,676–60,008` (`110.7 pJ/B` dyn / `149.3 pJ/B` tot); GDDR7 `LDG.128`: `89,392` (`179.4 pJ/B` dyn).
- **Sub-instruction physics:** 4nm RF energy share is **`25.4–31.0%`**; `.reuse` saves **`-24.0 pJ/hit`** (`sm_120`) / **`-23.0 pJ/hit`** (`sm_103a`); RF write costs `29.0` / `27.3 pJ`; HW bank-conflict cycle costs `43.0` / `35.0 pJ`; access width multipliers `{32: 0.28, 64: 0.52, 128: 1.00, 256: 1.93}`; predicated `0/32` gates to `< 1%` across ALU and `MUFU.{EX2,TANH}` (matched temperature), `1/32` hits the RF pedestal (`35%` ALU, `25%` MUFU, `25.7%` DRAM).
- **DVFS & governor dynamics:** Zero-DRAM `V²(f)` reaches `v2_min ≈ 0.605` (`V/V_b = 0.771`, `sm_120`) and `0.675` (`sm_103a`); `sm_120` discrete AVFS steps sit at `44–45 / 54–55 / 63°C` (`-4.0..-5.8 MHz/°C` TDP derate, no universal `60°C` cliff); `sm_103a` saturated HBM3e (`5.96 TB/s`) prefill→decode governor externality is `+6.15%–6.62%` (Softmax `+24.5%–26.9%`) with a `10 ms` recovery dead-zone.
