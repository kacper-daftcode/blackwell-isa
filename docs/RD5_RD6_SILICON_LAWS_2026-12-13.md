# Blackwell Silicon Laws (2026-12-13): Front-End, Uniform Datapath, Scheduling, Arithmetic, TMA & SMEM Execution (`sm_120` & `sm_103a`)

**Date:** 2026-12-13  
**Silicon Targets:**
- **SM120 (`GB202`)**: NVIDIA RTX PRO 6000 Blackwell / RTX 50-series (`sm_120`)
- **SM103a (`Blackwell Ultra`)**: NVIDIA HGX B300 SXM6 AC (`148` SMs, dual-die NV-HBI, `sm_103a`, CUDA `13.3.73`)
- **Encoding Parity Targets:** `sm_100a` (B200) and `sm_121a` (GB10) cross-checked with `nvdisasm 13.3.73` (`-b SM100`, `-b SM121`); undocumented rows not executed on B200/GB10 are explicitly marked unexecuted in `_meta.provenance.sources`.

---

## 1. Front-End & Uniform Datapath

### 1.1 Instruction Cache Hierarchy (Halved L1 I$ on `sm_103a`)
- **`sm_103a` (Blackwell Ultra):** `5 KB/SMSP` L0 I$, **`32 KB/TPC` L1 I$** (halved vs SM120's `64 KB/TPC`), `128 KB/GPC` shared L1.5 I$ (`6.0 B/cy` stream bandwidth).
- **`sm_120` (GB202):** `4 KB/SMSP` L0 I$, `64 KB/TPC` L1 I$, `128 KB/GPC` shared L1.5 I$.
- **Practical impact:** Exceeding `32 KB/TPC` on `sm_103a` costs `<= 1.4%` on compute-dense FlashAttention kernels, but induces **`+7%` to `+46%`** regressions on low-occupancy (`W = 4..8`) 4-role warp-specialized kernels and **`+14%` to `+64%`** regressions on branchy 512 B state machines. Keep low-occupancy warp-specialized roles and branchy state machines `<= 32,768` bytes on `sm_103a`.

### 1.2 Uniform Datapath (UDP) Issue Rate & Single 64-Bit-Pair URF Read Port
- **`sm_103a` UDP ALU vs `UMOV`:** `sm_103a` halves UDP ALU instructions (`UIADD3`, `ULOP3`, `UIMAD`, `ULEA`, `USHF`, `UISETP`, `USEL`, `UPRMT`) to **`II = 2` (`0.50 op/cy/SMSP`, `2.052 cy/op`)** while keeping **`UMOV` at `II = 1` (`1.00 op/cy/SMSP`, `1.032 cy/op`)**. A `1:1` mix of UDP ALU + 2-cycle `FFMA2` runs at `2.073 cy/pair` (100% free shadow under `FFMA2`).
- **Blackwell Single 64-Bit-Pair URF Read Port (`sm_120` & `sm_103a`):** Both architectures share a single 64-bit-pair URF read port reading aligned even/odd register pairs `UR[2k]:UR[2k+1]`. For an instruction reading `r_64 in {0, 1, 2, 3}` distinct non-`URZ` aligned 64-bit pairs:
  - \[T_{\text{UDP}}(i) = \max(\mathrm{II}_{\text{ALU}}(i),\; r_{64}(i))\]
  - **`sm_120` (`II_ALU = 1.0`):** `r_64 = 1` (e.g. `UR4 + UR5` same pair or `UR4 + UR4`) = **`1.03 cy/op`**; `r_64 = 2` (e.g. `UR4 + UR9`) = **`2.03 cy/op`** (`0.50 op/cy`); `r_64 = 3` (e.g. `UR4 + UR9 + UR14`) = **`3.04 cy/op`** (`0.33 op/cy`).
  - **`sm_103a` (`II_ALU = 2.0` for UDP ALU, `1.0` for `UMOV`):** `r_64 = 1/2/3` = **`2.05 / 2.05 / 3.07 cy/op`** for UDP ALU; `UMOV` (`r_64 <= 1`) = **`1.03 cy/op`** on both chips.
  - Co-allocating paired uniform source operands into the same aligned `UR[2k]:UR[2k+1]` pair recovers full `1.0` IPC on `sm_120` and avoids 3-cycle throttling on both chips.

### 1.3 Fixed-Latency `R2UR` Ignores Hardware Scoreboards `W0..W5 / B0..B5`
- On **both `sm_120` and `sm_103a`**, `R2UR` is strictly fixed-latency (**`8` cycles → UDP ALU**, **`10` cycles → Vector ALU**, **`12–13` cycles → Stage-0 / `ARRIVES`**) and **completely ignores hardware scoreboards `W0..W5` / `B0..B5`**.
- Attaching `[W0:S06] R2UR UR10, R23 ; [B0] UIADD3 ... UR10` returns stale register values at `S01..S07` (UDP) and `S01..S09` (Vector) on live silicon. Schedulers and verifiers MUST always enforce fixed stall spacing on `R2UR` readers regardless of `write_bar`.
- Cross-file `UR → Vector` (`UIADD3 → FFMA`): exact **`6`-cycle** floor on both chips (`+2c` vs `4c` `UR → UR`). Vector → `R2UR`: **`4c`** (`IADD3 → R2UR`) and **`5c`** (`FFMA/IMAD → R2UR`).

### 1.4 Constant Caches (`LDCU` vs `LDC`), 16 Physical `BSSY` Barriers, `BRXU`, and `hi[45]` Yield Polarity
- **`LDCU` vs `LDC`:** `LDCU` hits a **`4 KB/SM` shared L0UC** in **`10.0` cycles** (`9.96–10.56c`; miss `43.9c` L1.5C). `LDC` hits a **`2 KB/SM` shared L1C** in **`28–29` cycles** (`28.27–29.3c`; miss `124.2c`) and serializes divergent lanes linearly at **`+11.0c` per unique address** even within a single 64 B cache line.
- **All 16 Hardware Convergence Barriers (`B0..B15`):** `BSSY` 4-bit barrier field `[19:16]` addresses all `16` physical hardware barriers linearly (`+111/+112 cyc/level`, `0 BMOV`s, `memcheck = 0` on both `sm_103a` and `sm_120`). The `12`-barrier `BMOV.32` spill cliff (`B0..B11`, `6x BMOV.32` / `+212..333 cyc` at `D_live = 13`) is strictly a `ptxas` ABI reservation cap, not a hardware limit.
- **Indirect Branch (`BRXU`):** `78.8` cycles latency, zero hardware BTB.
- **Control Word `hi[45]` (`bit 109`) Yield Polarity:** Direct warm-L0 GTO preemption probes prove **`hi[45] = 1` (`:Y:` in cubit SASS) = NO-YIELD** (greedy GTO warp lock-in), and **`hi[45] = 0` (`:-:` in cubit SASS) = YIELD** (preempts every step).

---

## 2. Scheduling, Sleep & Deferred Barriers

### 2.1 `UGETNEXTWORKID` Bit-72 Polarity & `sm_103a` Die-A CLC Arbiter
- **Bit 72 polarity (silicon-verified on `sm_120` & `sm_103a`):** **`bit 72 = 0 → SELFCAST`** (1-CTA `try_cancel`), **`bit 72 = 1 → BROADCAST`** (2-CTA `.multicast::cluster::all`) — explicitly correcting inverted third-party ISA notes.
- **`sm_103a` dual-die CLC arbiter:** Centralized on Die A (`76` Die-A SMs vs `72` Die-B SMs). Die-B SMs pay **`+184–191` cycles NV-HBI RTT** on both `SELFCAST` and `BROADCAST` (throughput skew `1.075x` at `1 us` work units, flattening to `1.002x` at `>= 20 us`). 2-CTA clusters are strictly intra-die.

### 2.2 Counterless `NANOSLEEP` & `NANOSLEEP.SYNCS` Architecture Divergence
- **`NANOSLEEP` (`0x95d`):** Counterless on both architectures — latches on the carry-out / falling edge of bit `b = floor(log2(t))` of the 31.25 MHz `%globaltimer` (`g1 mod 2^(b+1) == 0`, capped at `2^20 = 1,048,576 ns`).
- **Unsignaled `NANOSLEEP.SYNCS` (`bit 84 = 1`) diverges by chip:**
  - **`sm_120`:** Honors `suspendTimeHint` via `%globaltimer` (up to `1.049 ms`).
  - **`sm_103a`:** Ignores every `suspendTimeHint` (`0..10M ns`) and fires a hardwired SM-clocked **`7,837`-cycle watchdog** (`~7,680 = 0x1E00` + `~157c` overhead; `0.00%` cycle drift across `2,030 / 1,904 / 1,788 MHz`).
- **Signaled wake-up:** Zero-jitter `176c` (`sm_103a`) / `177c` (`sm_120`).

### 2.3 `BAR.SYNC.DEFER_BLOCKING` Exact `coupled` vs `mio_pipe` / `cbu_pipe` Law
- `BAR.SYNC.DEFER_BLOCKING` (`0x31d` / `0x51d` / `0x91d`, `bit 80 = 1`) only stalls when the warp reaches an **`mio_pipe`** op (`LDS`/`STS`/`LDSM`/`STSM`/`LDG`/`STG`/`MEMBAR`/`FENCE`/`SHFL`/`ATOM*`/`UTMA*`/`SYNCS`/`ARRIVES`/`LDTM`/`STTM`) or a **`cbu_pipe`** op (`BRA`/`BRX`/`BRXU`/`WARPSYNC`/`NANOSLEEP`/`BAR`/`BSYNC`/`CALL`/`RET`/`EXIT`/`YIELD`).
- **Coupled-pipe slip-past hazard:** Coupled ops (`CS2R`, `CS2UR`, `MOV`, `IADD3`, `IMAD`, `UIADD3`, and even `64x` chained vector `FFMA`s) slip straight past an open `BAR.SYNC.DEFER_BLOCKING` by the full barrier wait (`-50,048 ns` measured on both `sm_120` and `sm_103a`). Always insert `MEMBAR.SC.CTA` or `WARPSYNC.ALL` between `BAR.SYNC.DEFER_BLOCKING` and `CS2R`/`CS2UR` timing reads.
- **PDL `const __restrict__` hoisting trap:** `ptxas` may hoist `LDG.E.CONSTANT` loads above `ACQBULK` on `const __restrict__` pointers in Programmatic Dependent Launch kernels.

---

## 3. Arithmetic, Stripped Engines & Half-Bus TMU

### 3.1 `FHADD` / `FHADD.BF16` (`4c`, FP32 Pipe, Full IEEE-754 RNE NO-FTZ)
- Exact **`4`-cycle** latency (`st1..3 = FAIL`, `st4 = PASS`) on both `sm_103a` and `sm_120`, running on the FP32 pipe at `1.00x` FP32 rate with `0%` overlap against `FFMA`/`HFMA2`.
- Exhaustive `2,097,152`-output sweep (`0` mismatches, cross-chip FNV64 identical) confirms IEEE-754 RNE with full F16/BF16/FP32 subnormals (**NO FTZ**). Yields `1.20–1.25x` SMEM BF16/F16→FP32 reduction speedup on `sm_103a`.
- **Binary patcher warning:** Transforming `FADD → FHADD` requires `Ra == packed_half_reg` (avoid commutative `Ra <-> Rb` swap).

### 3.2 `sm_103a` Stripped Tensor Engines, `UTCSHIFT.DOWN`, MUFU, `VABSDIFF4`, `MATCH.ANY`, and Half-Bus TMU
- **`UTCIMMA` fused off on `sm_103a`:** Single-bit flip `hi[8] = 1` on `UTCHMMA` (`tcgen05.mma.kind::i8`) traps `CUDA_ERROR_ILLEGAL_INSTRUCTION (715)` for both `S8` and `U8`. `DMMA` runs at `177.1c` RAW / `146.05c` SM floor; legacy `IMMA` throttles to `65.14c/SMSP`.
- **`UTCSHIFT.DOWN` (`sm_103a`):** **`12.05 cyc/op`** (`340 B/cy/SM`, `102 TB/s`) under `elect.sync`, independently clamping `4x32`-row TMEM lane groups, with a **`~31`-cycle `MMA <-> SHIFT` hardware mode-switch bubble** (batch shifts e.g. `8x8` for `2.69x` lower overhead). Avoid `if (tid == 0)` which triggers a `44.74 cyc` `ELECT` peel-loop trap.
- **MUFU (`18/18` bit-exact `sm_103a == sm_120`):** All 18 MUFU ops produce bit-identical results across `sm_103a` and `sm_120`. `MUFU.TANH` beats `EX2+RCP` by `1.33–1.73x`; packed `TANH.*x2` does not exist on Blackwell.
- **`VABSDIFF4` removed on `sm_120` / `sm_121a`:** `ptxas` emulates via `VIMNMX`/`VIADD` (`2.81x` slower than `sm_103a` hardware `VABSDIFF4`).
- **`MATCH.ANY`:** Scales linearly at `8x U` unique keys.
- **`sm_103a` Half-Bus TMU (`64 B/cy/SM`):** `sm_103a` halves the L1→TMU read port to `64 B/cy/SM` (vs `128 B/cy/SM` on `sm_120`): `TLD`, `TEX.Point`, and `TLD4` run at `0.50x` (`TEX/TLD` credit `2.0`, `122c`; `TLD4` credit `4.0`, `176c`), `TEX.Linear` stays `1.00x`, `t1dfetch<f16x4|u8x4>` doubles `f32x4`, and concurrent `tcgen05 || TEX` cuts `-107 MHz` at `1100 W` TDP.

---

## 4. TMA, Cache Policies & SMEM / Collective Execution

### 4.1 `LDG.E.NA`, `L2::64B`, `UTMAPF`, Mirror Swizzle Traps & `UTMAREDG`
- **`LDG.E.NA` silent 1-way `.EF` demotion:** Plain `LDG.E.NA` silently demotes to 1-way `.EF` unless rescued via explicit `desc[0x16f]` or `.v8`.
- **`sm_103a` `L2::64B` sparse gather power law:** Switching sparse gathers to `L2::64B` saves `-113 W` to `-154 W` at constant throughput.
- **`UTMAPF` (`0x5b8`):** On `sm_103a`, `UTMAPF` fills **strictly home-die L2 only** (`sm_B -> sm_A = 303c`, `sm_A -> sm_B = 295c`, never fills peer die across NV-HBI). Queue is byte-sized (`192 KiB` on `sm_103a`, `128 KiB` on `sm_120`, `128 B/cy` drain). `UTMAPF L2::evict_last` activates the `1/16`-way persisting floor even at `P == 0`.
- **Asymmetric mirror swizzle `rc=715` traps:** `cuTensorMapEncodeTiled` returns `CUDA_SUCCESS` on both, yet silicon enforces asymmetric legality:
  - **`SWZ_128B_ATOM_64B`** (`w1 XOR 0x186000`): legal for `UTMASTG`/`UTMAREDG`/`UTMAPF` ONLY (**traps `rc=715` on `UTMALDG`**).
  - **`SWZ_128B_ATOM_32B_FLIP_8B`** (`w1 XOR 0x106000`): legal for `UTMALDG`/`UTMAPF` ONLY (**traps `rc=715` on `UTMASTG`/`UTMAREDG`**).
- **`UTMAREDG`:** `UTMAREDG(FLOAT32)` is **`NOFTZ`** (`5/5` subnormal diffs vs `REDG.FTZ`). `UTMAREDG.MIN.F32` traps `rc=715` on both chips. `sm_120` `UTMAREDG`/`UBLKRED`/`REDG.AND 0` creates `3.40x -> 3.76x` Tier-0 L2 compression, whereas `sm_103a` L2-atomics wipe comptags to `1.00x`.
- **L2-hot 1D TMA BDP (`sm_103a`):** Keep L2-hot 1D TMA pipelines `>= 192 KB/SM` (`12 x 16 KB`) to sustain `31.66 TB/s` and outperform all `LDGSTS.cg.128` configurations.

### 4.2 `sm_103a` `7/8` `STS.128` / `STSM.x4` Throttle, `sm_120` Half-LSU, `CREDUX`, and `FFMA || SHFL` `yield=0` Cure
- **`sm_103a` hardwired `7/8` `STS.128` / `STSM.x4` throttle:** `STS.128`, `STSM.16.M88.4`, and `STSM.16.MT88.4` are hardwired to **`7/8` (`112.0 B/cy`, `32/7 = 4.571 cy/op`, credit `1.143`)** even after ELF `[Y:S01] rbar=7` patching. `STS.64` and `STSM.16.{M88,MT88}.2` sustain full **`8/8` (`128.0 B/cy`, `2.0 cy/op`, credit `1.0`)**, yielding **`+13.93%` to `+15.67%`** full-chip epilogue speedup (`0%` `sm_120` delta).
- **`sm_120` halved LSU / `SHFL` issue (`0.50 op/cy/SM`, `0.125/SMSP`, `+5c` depth):** Consequence: 2-way 32-bit `LDS.32`/`STS.32` bank conflicts are **100% free** (`63.9 == 63.9 B/cy`). The 4-lane-quad (`{4k..4k+3}`, `<= 2` unique addresses/quad) broadcast coalescer applies to `LDS.128` (`LDSM.x4` exempt).
- **`sm_103a` `CREDUX` vs `REDUX`:** `CREDUX.MAX.{F32,S32}` (`0x2cc`) runs at **`18c`, `1.55 ops/cy/SM`** (`1.574 F32` / `1.522 S32`, `4.04x` faster than `SHFL.BFLY + FMNMX`), while `redux.sync.add.s32` stays on legacy `REDUX.SUM.S32` (`0x3c4`: **`44.10c`, `0.499 ops/cy/SM`**).
- **`sm_120` 1-bit `hi[45]: 1 → 0` `FFMA || SHFL` cure:** On `sm_120`, flipping `hi[45]` (`bit 109`) from `1` (`NO-YIELD`, `:Y:`) to `0` (`YIELD`, `:-:`) on vector `FFMA` loops co-resident with `SHFL` warps eliminates 16-warp GTO lock-in, lifting dual-issue efficiency from **`eta = 1.00` → `1.86` at `S01` (`-45.9%` wall) and `1.92` at `S02` (`-47.8%` wall)** at only `+0.40%` solo cost. Strictly `sm_120`-only (never apply to `sm_103a` where `FFMA2` auto-yields at `eta = 1.85` and `Y = 0` breaks `.reuse` at `+41.2%` RF-port cost).
