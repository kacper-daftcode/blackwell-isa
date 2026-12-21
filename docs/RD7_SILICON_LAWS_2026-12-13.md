# Blackwell Silicon Laws — Part 2 (2026-12-13): Scalar/Uniform Register Files, Zero-Write-Snoop RFC, Proxy Fences, GigaThread Scheduling & Calibrated SASS Energy (`sm_120` & `sm_103a`)

**Date:** 2026-12-13 (encoded in `blackwell-isa` `isa11`, 2026-12-14)

**Silicon Targets:**
- **SM120 (`GB202`)**: NVIDIA RTX PRO 6000 Blackwell Workstation/Server & RTX 50-series (`sm_120`)
- **SM103a (`Blackwell Ultra`)**: NVIDIA HGX B300 SXM6 AC (`148` SMs, dual-die NV-HBI `76 + 72`, `sm_103a`, CUDA `13.3.73`)
- **Zero-Encoding-Mutation Scope:** All findings below add silicon metadata (`_note`, `_meta.provenance.errata`, `sm103a.json["cost_model"]`) without mutating any encoding row (`and_base`, `variable_mask`, `fields`, `claim_forbid`) across all four targets (`sm120`, `sm103a`, `sm100a`, `sm121a`).

---

## 1. Register File, Universal Zero-Write-Snoop RFC, 128-Bit Quad URF Port & Wide Ops (Note `#024`)

### 1.1 Scalar RF Banking & Prior-Art Attribution
- **Baseline credit:** **Huerta et al. (MICRO 2025, `arXiv:2503.20481`)** established the 2-bank (`R % 2`), `1 × 1024b` read-port/bank, 6-entry `(3 operand ports × 2 banks)` Register File Cache (RFC), no-operand-collector architecture on Ampere–Hopper. Clean-room Blackwell microbenchmarks confirm this exact 2-bank, 6-entry `(3 × 2)` RFC, no-OC geometry on both `sm_120` and `sm_103a` (refuting `zartbot`'s 3-way conflict contradiction).
- **Novel Blackwell cross-bank overlap laws (1-instruction lookahead):**
  - Alternating opposite-bank 3-source `FFMA` (`EEE` / `OOO` chunks of length `k`) overlaps by 1 instruction:
    \[\mathrm{cy/op}_{\text{FFMA}} = \max\!\left(1.50,\; \frac{6k - 4}{2k}\right)\]
  - Alternating opposite-bank 2-source `FADD` (`EE` / `OO` chunks of length `k`) follows:
    \[\mathrm{cy/op}_{\text{FADD}} = \frac{4k - 2}{2k}\]
  - **`P2_C0(S=2)` single-warp divergence:** At `W = 1`, `sm_120` measures `2.495c` net vs `2.000c` net on `sm_103a`; the delta vanishes at `W = 4` (`2.0165c == 2.0160c`).

### 1.2 Universal Zero-Write-Snoop RFC Hazard (All Pipes)
- **Universal zero write-snoop across EVERY execution pipe:** Hardware performs **ZERO** RFC write-snooping on destination writeback across ALL pipes (`MOV`, `FADD`, `FFMA`, `IADD3`, `IMAD`, `LDS`, `SHFL`, `MUFU`), including **self-overwriting** `.reuse` instructions (`FFMA R16, R16.reuse, R21, R23`).
- **Stale threshold & forwarding mask:** Any `.reuse`-cached GPR `R` (latched with `hi[45] == 1`) overwritten by ANY pipe and later read on the same operand port `p ∈ {0, 1, 2}` returns **silent stale data** once accumulated stall distance reaches **`S >= 6`** (or immediately after variable-latency writers `LDS`/`LDG`/`SHFL`/`MUFU`). At `S <= 5`, fixed-latency RAW forwarding masks the stale RFC slot — creating a brittle hazard whenever a scheduler raises stall counts.
- **Exact `(p, R % 2)` read-eviction law (commutative proof):** A non-`.reuse` source read on operand port `p` of bank `b = R % 2` evicts `RFC[p][b]` regardless of register index. Commutative `FADD` proves this directly: when `R16` (Bank 0) is cached on port `p0`, `FADD R16, R18(E), R21(O)` evicts `(p0, Bank0)` and yields **`FRESH`**, whereas `FADD R16, R21(O), R18(E)` reads `R18` on `p1` (leaving `(p0, Bank0)` armed) and yields **`STALE`**.
- **Unconditional `hi[45] = 0` flush at `W = 1`:** Clearing `hi[45]` (`!yield_flag`, `:-:`) unconditionally flushes all 6 RFC entries across all 10 tested pipes even at single-warp occupancy (`W = 1`).

### 1.3 `MOV` Pipe-Placement Flip & SM120 Multi-Occupancy Soundness Guard
- **Standalone `W = 1` RAW latency (`ru = 0`) pipe flip:**
  - **`MOV → FFMA`:** `4c` on `sm_120` vs **`5c` on `sm_103a`** (`S04` stale, `S05` fresh).
  - **`MOV → IADD3`:** **`5c` on `sm_120`** (`S04` stale, `S05` fresh) vs **`4c` on `sm_103a`** (`S04` fresh); `IADD3 → FFMA = 5c` on both.
  - Proves `MOV` executes on the **FP32/FMA pipe on `sm_120`** vs the **INT32/ALU pipe on `sm_103a`**.
- **Mandatory SM120 multi-occupancy floor (`L = 5`):** 3-column SM120 occupancy sweeps (`b33` / `v6`) show `MOV → {FFMA, FADD, FMUL}` rises from `4c` at `w1/w8/w12` to **`5c` at `w32/c2w9s/g32`**. SM120 fixed-latency dependency tables MUST retain **`L = 5`** (never lower below `5`).

### 1.4 Precision Errata for Note `#020` / `isa9`: Single 128-Bit Aligned Quad URF Read Port (`UR >> 2`)
- **Erratum superseding the 64-bit-pair URF model:** Earlier Note `#020` / `isa9` documentation modeled Blackwell's URF read port at 64-bit pair granularity (`UR[2k]:UR[2k+1]`, `UR >> 1`). Seventy-four clean-room sweeps across `UIADD3`/`UIMAD`/`ULOP3` at `W = 1, 4` on both `sm_120` and `sm_103a` prove the true hardware granularity is a **single unbanked 128-bit aligned QUAD (`Q_k = UR[4k : 4k+3]`, indexed strictly by `UR >> 2`)** read port (`1` quad/cycle, NO banking, NO `.reuse`, NO cross-instruction overlap):
  \[\mathrm{II}_{\text{UDP}}(i) = \max\!\Big(\mathrm{II}_{\text{ALU}}(i),\;\big|\{\mathrm{UR}_j \gg 2 \mid \mathrm{src}_j \neq \mathrm{URZ}\}\big|\Big)\]
  where `II_ALU = 1.0` on `sm_120`, `II_ALU = 2.0` on `sm_103a` UDP ALU (`UIADD3`/`UIMAD`/`ULOP3`/`ULEA`/`USHF`/`UISETP`/`USEL`/`UPRMT`/etc.), and `II_ALU = 1.0` for `UMOV` on both chips.
- **Disambiguating measurements:** `(UR4, UR6, UR4)` and `(UR4, UR6, UR7)` span two distinct 64-bit pairs yet execute at **`1.000 cyc/op`** on `sm_120` (all in `Q1 = UR[4..7]`), while `(UR10, UR12, UR10)` (`Q2, Q3`) runs at **`2.000 cyc/op`** and `(UR4, UR9, UR14)` (`Q1, Q2, Q3`) runs at **`3.000 cyc/op`** on both chips.

### 1.5 Wide-Op RF Port Walls (`FFMA2` & `IMAD.WIDE.U32`) and Mainloop `.reuse` Audit
- **`sm_103a` `FFMA2` 6-read port wall:** `FFMA2_R_R_R_R` reads 6×32b GPR halves and stalls at **`3.07c` (`W1`) / `3.02c` (`W4`)** with zero mod-4 pair banking (`p000 == p111 == p010 = 3.07c`). Any `1` `.reuse` (`r001`/`r010`/`r100`/`r111`) with `hi[45] = 1`, any uniform source (`UR` on `src1`/`src2`), or any duplicate GPR source (`dup`) restores **`2.07c` (`W1`) / `2.03c` (`W4`)**. Clearing `hi[45] = 0` kills `.reuse` back to `3.07c`.
- **`IMAD.WIDE.U32` same-parity `4 → 5c` wall (both `sm_120` & `sm_103a`):** `EO + 64b pair` runs at **`4.07c`** (`W4: 4.009c`), whereas distinct same-parity `(src0, src1)` **`EE` or `OO + 64b pair`** hits **`5.07c`** (`W4: 5.013–5.015c`, `+25%`). Hardware deduplicates `src0 == src1` (`4.07c`), but performs **ZERO deduplication against 64-bit `src2`** (`ovl_lo(24,20,24) = 5.07c`, `ovl_hi(25,21,24) = 5.07c`). Restoring `4.07c`: pair `EO`, add any `1` `.reuse`, alternate `EE`/`OO` at `k = 1` (`alt_k2 = 4.57c`), or place `src2` in `UR`.
- **Mainloop `.reuse` & TDP audit (register-only vs `LDS.128` reality):** Stripping `.reuse` gains `+6.40%` TDP / `-5.99%` pJ/op ONLY on synthetic register-only loops on `sm_120`. On real `LDS.128`-streamed SGEMM and `FFMA2` loops, `.reuse` remains worth **`+33.7–37.8%`** (`SGEMM`) and **`+15.1%`** (`FFMA2`), `ptxas 13.2/13.3` already covers `54/64`, and blindly patching `hi[45]: 0 → 1` on `FFMA2 + LDS.128` **regresses `-3.7%` to `-7.6%`**. Place `hi[45] = 0` strictly at `.reuse`-chain boundaries.

---

## 2. Async Proxy Fences, 7-Class Live Litmus, DSMEM Chasm & Dual-Die Atomics (Note `#025`)

### 2.1 Verified PTX → SASS Fence Lowering & Refutation of `crucible-notes`
- **Opcode `0x73c6` (`and_base 0x3c6`):** Lowers `fence.proxy.async.shared::cta` to **`FENCE.VIEW.ASYNC.S`** (`HI bit 9 = 0x000`, `9.66c` `sm_103a` / `7.81c` `sm_120` paired with `MEMBAR.ALL.CTA`) and `tcgen05.wait::st.sync.aligned` to **`FENCE.VIEW.ASYNC.T`** (`HI bit 9 = 0x200`, `11.00c` idle `sm_103a`, illegal on `sm_120`). This directly refutes `crucible-notes` (`FENCE_S`/`FENCE_G`/`FENCE_T` mnemonics do not exist). Prior art: `yang-yifan` (`FENCE.VIEW.ASYNC.{S,T}`), `zartbot` (idle SM120 `MEMBAR` latencies), `Dao-AILab/flash-attention#3299` (`tcgen05.fence::{before,after}_thread_sync → NOP`).
- **Scope & `.cluster → .GPU` escalation:** `fence.{sc,acq_rel}.{cta,cluster,gpu,sys}` lower to `MEMBAR.{SC,ALL}.{CTA,GPU,SYS}`. `.cluster` escalates to **`.GPU`** (`151.2c` `sm_103a` / `170.4c` `sm_120`). `.sc.{cluster,gpu,sys}` appends `ERRBAR + CGAERRBAR + CCTL.IVALL` (idle `fence.sc.cta = 8c/6c`, `.gpu = 267.5c/285.7c`, `.sys = 1,719.5c/874.7c` on `sm_103a`/`sm_120`).
- **`fence.proxy.alias` landmine:** Lowers to `LDCU c[0x0][0x2d8]` (`& 1` runtime branch) → **`MEMBAR.SC.SYS + CCTL.IVALL`** (`1,642.9c` `sm_103a` / `799.7c` `sm_120`, `-76.7/-74.9c` below `fence.sc.sys` from omitting `ERRBAR + CGAERRBAR`) plus a **full `64 KB` L1D wipe** (`838 → 3,190c` `3.81×` `sm_103a`; `1,148 → 4,301c` `3.75×` `sm_120`).
- **`CCTL.IVALL` (`0x98f`) vs `LDG.E.CG`:** `CCTL.IVALL` has `O(1)` issue latency (`~1–21c` op delta) but triggers a `+2,330c` (`3.78×`, `sm_103a`) / `+3,211c` (`3.80×`, `sm_120`) `64 KB` L1D refill. ELF-patching `CCTL.IVALL → NOP` causes `100.0%` (`sm_103a`) / `99.998%` (`sm_120`) stale reads, whereas `ld.relaxed.gpu + LDG.E.CG` achieves `0 / 1.60M` stale reads with `0` L1D wipe (`1.40×` isolated Split-K speedup).
- **Loaded cross-die NV-HBI & in-flight `UTMACMDFLUSH` stalls:**
  - On `sm_103a`, a `2 KB STG` across NV-HBI adds **`+395.0c`** to `proxy.async` (`389.8 → 784.8c`) and **`+396.0c`** to `acq_rel.gpu` (`506.2 → 902.2c`).
  - Issuing `fence.proxy.tensormap.acquire` (`UTMACCTL.IV + UTMACMDFLUSH`, `62c` `sm_103a` / `64c` `sm_120` idle across all 4 scopes) behind in-flight `16 KB` `UTMALDG`/`UTMASTG` stalls **`+405–425c / +814c` (`sm_103a`)** and **`+453–456c / +847c` (`sm_120`)** (`fence.proxy.async.shared::cta` adds `0.0c` to full TMA wait).

### 2.2 7-Class Live-Silicon Litmus Results (`memcheck = 0`)
- **L2-TMA & L2-TC live corruption (resolves `NVIDIA Forum #381229`):** Under a saturated MIO queue, BOTH `MEMBAR.ALL.CTA` and `MEMBAR.SC.CTA` corrupt `STS.128 → UTMASTG` (`3.85% / 3.80%` `sm_103a`; `16.92% / 26.11%` `sm_120`) and `STS.128 → UTCHMMA` (`7.27% / 8.59%` `sm_103a`). **ONLY `FENCE.VIEW.ASYNC.S`** cures all three (`0 / 33.55M` & `0 / 8.39M`).
- **L7A / S4 2-CTA DSMEM drain:** `.cta` proxy fence fails Generic `LDS` (`9.85%`), `UTMASTG` (`0.29%`), and `UTCHMMA.2CTA` (`59.87%`); **`MEMBAR.ALL.GPU` alone** (`0 FENCE.VIEW.ASYNC.S`) cures L7A/S4 to `0 / 8.39M` & `0 / 4.19M` (generic DSMEM NoC drain; continue emitting `.cluster` proxy fence for PTX legality).
- **L4 cross-warp `STTM` & `ptxas 13.3` `SYNCS.ARRIVE` hoisting hazard:** Cross-warp `W0–3 STTM → mbar → W4 UTCHMMA / W4–7 LDTM` produces `0 / 67.1M` & `0 / 134.2M` hardware errors without `FENCE.VIEW.ASYNC.T` (hardware TMEM tracks RAW hazards). **HOWEVER**, dropping `tcgen05.fence::before_thread_sync` (`NOP 0x7918`) under `mbarrier.arrive.relaxed` allows `ptxas 13.3` to physically hoist **`SYNCS.ARRIVE` ABOVE trailing `STTM.x4` (`+0x38`, `+0x3c`)**! Never elide `tcgen05.fence::before_thread_sync`.
- **L5 & L6:** Omitting `UTMACCTL.IV` (`acquire`) on mutated tensormap flips yields deterministic **`50.000%`** (`8.39M / 16.78M`) stale reads on both chips (`0` with `acquire`). Patching `CCTL.IVALL → NOP` yields **`100.0%` / `99.998%`** stale reads.

### 2.3 DSMEM Chasm, Dual-Die Atomics & Fair Workload Sweeps
- **DSMEM bandwidth chasm:** `0.87 TB/s` (`sm_120`) vs **`5.81 TB/s` (`sm_103a`, `6.60×`)**. Across 56 `sm_103a` TPC pairs, DSMEM latency mean is flat (`226.27c` vs `226.67c`).
- **Dual-die `REDG` & `CAS` phase-locking resonance:** `sm_103a` `REDG` sustains `49.61 Gops/s`. Under contended `CAS`, inter-GPC / cross-die phase-locking resonance skews fairness (`Gini 0.053 → 0.297`, `nanosleep(64) → ∞×`), cured by a **FIFO Ticket Lock** (`Gini 0.0134`, `1.09×` tail, `+8%` throughput).
- **Zero-tail `12 × SM` Workload A & fair 7-step Workload B:**
  - Workload A (`12 × SM` zero wave-tail): `sm_103a` `PreAlloc-TMA-2s` reaches **`17.27 TB/s`** L2-hot (vs `10.23 TB/s` `Ring2`); `sm_120` `CP.ASYNC-2s` (`8.64 TB/s`) beats TMA (`8.16 TB/s`).
  - Workload B (Split-K reduction): `Flat-REDG (0 IVALL) == DieTree+REDG == 0.183 ms` (`0.0%` tree benefit; **`3.57× = 2.54× REDG × 1.40× 0-IVALL`**).

---

## 3. GigaThread Scheduling, TMEM CILP Preemption & Multi-Tenant Isolation (Note `#026` — System Architecture Summary)

- **Prior art:** `Understudy`, `GPreempt`, `PowerWeave`, and NVIDIA GreenCtx Blog.
- **Cluster wave-cliff & greedy-drain pile-up:** `sm_103a` `cl = 4` hits a **`132`-CTA cliff** (`2.00×` step at `136..148` CTAs). Multi-CTA/SM launches suffer greedy-drain pile-up (`4.84–4.88×` `sm_103a`, `4.69–4.72×` `sm_120`), collapsing to `1.00–1.05×` at `1 CTA/SM`. Use `CUDA_DEVICE_MAX_CONNECTIONS=32` to avoid stream head-of-line serialization.
- **`sm_103a` TMEM CILP preemption cost:** Full-chip TMEM Compute Instruction-Level Preemption restore scales linearly at **`+0.436 µs/col`** (**`524.7 µs`** at `512` columns, `-11.5%` quantum theft).
- **GreenCtx vs MPS Pareto frontier:** Unconfounded `40`-CTA `sm_103a` GreenCtx shows a `+6.3–6.7%` compute fracture tax offset by a `+1.9–6.7%` memory 5-GPC fan-out gain. On `sm_120`, MPS (`26% + 75%`) and GreenCtx (`48 + 140`) define the latency/throughput isolation frontier.

---

## 4. Calibrated SASS Energy Atlas, Dual `sm_103a` NV-HBI Law, Shadow Theft & Certified TDP Inversions (Note `#027`)

- **Prior art:** `Joule is FLOP` (`arXiv:2611.32440v1`), `Power Roofline` (MICRO 2026), SC'25 GPU energy modeling, `Wattchmen`, and `zartbot` §8.
- **Strict separation of iso-clock `pJ_dyn` vs TDP `pJ_total`:** Subtracting boost-clock `P_nop` on TDP-throttled pipes understates dynamic energy by `1.60×` (`sm_103a` `TC_BF16`) and `1.89–2.13×` (`sm_120` `FFMA`). Measured uncapped at iso-clock, `sm_120` 12-SM `FFMA` (**`11.68 pJ/op`**) matches `sm_103a` `FFMA` (**`11.78–11.80 pJ/op`**) within **`1.0%`**. `LDS.128` 32-way bank conflicts exhibit the 96%-stall paradox (`2.02×` above idle / `5.53×` total `pJ/B`).
- **Dual `sm_103a` NV-HBI Energy Law (`76 + 72` ATOMG-certified):**
  - Clean warm `LDG` hits the `<= 32 MiB/die` peer-L2 shadow cache at `21.96 TB/s` and **`+0.48 pJ/B`** (`35.26` vs `34.78 pJ/B` dyn; `47.56` vs `47.12 pJ/B` tot).
  - Cross-die home-die **`STG.E.CG.128`** pays **`+39.78 pJ/B` dyn (`2.54×`: `65.57` vs `25.79`)** and **`+63.98 pJ/B` tot (`2.08×`: `123.25` vs `59.27`, `+99.01 W`)**; `RW50` pays **`+19.54 pJ/B`** dyn (`58.78` vs `39.24`).
- **`0%`-cycle shadow power theft:** Co-issuing vector `FFMA` shadow compute under `sm_103a` `tcgen05` steals **`-9.03%` / `-162.4 TF`** at `0%` cycle change; co-issuing `MUFU.TANH` under `sm_120` `HMMA` steals **`-21.67%` / `-95.7 TF`**.
- **Certified TDP inversions & SASS Joule idioms:**
  1. **`sm_120` `C3A_UDP_UIMAD`:** `+4.82%` wall win vs `USTRIDE` despite `+21.27%` cycles (`sm_103a` `UDP_UIMAD`: `+3.96%` @ `0%` Δcyc; `12–15×` lower warp dyn energy `24.40` vs `378.27 pJ/warp`).
  2. **`sm_120` `C2_RECOMP_R2`:** `+23.97%` win vs L2 reload at `R = 2` despite `+4.08%` cycles (SMEM dominates at `R = 4, 8` on both chips).
  3. **`sm_120` `C1_POLY_FFMA`:** `+8.00%` win at `+11.55%` cycles (packed `C1_POLY_FFMA2_OPT` beats `C1_EX2_RCP` by `+2.50%` on `sm_103a`).
  4. **Joule-optimal SASS idioms:** `MUFU.TANH` (`9.91 pJ/op` dyn `sm_103a`, SiLU champion on both chips), `CREDUX.MAX.F32` (`155.16 pJ/warp` vs `SHFL.BFLY + FMNMX`, `2.47×`, `-54.1%` Joules), `HFMA2.BF16` (`+15.2%` `sm_103a` / `+26.5%` `sm_120` over `F2FP.UNPACK + FFMA`), and `2×STS.64` on `sm_103a` (`+7.9%` wall, `-9.8%` Joules) vs `STS.128` on `sm_120` (`+6.1%`).
