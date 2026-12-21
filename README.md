# blackwell-isa

**Machine-readable 128-bit SASS instruction set databases and searchable HTML references for NVIDIA Blackwell GPUs.**

**[Browse the Online ISA References →](https://kacper-daftcode.github.io/blackwell-isa/)** · **[Assembler (`cubit`) →](https://github.com/kacper-daftcode/cubit)** · **[Tuner & Physics (`sasskit`) →](https://github.com/kacper-daftcode/sasskit)** · **[Writeups (`blackwellsmatter.com`) →](https://blackwellsmatter.com)**

---

## Overview

There is no official public ISA manual for NVIDIA Blackwell SASS. `blackwell-isa` publishes clean, structured, empirically measured encoding and scheduling databases covering **166,153 encoding variants** across all four Blackwell compute targets — designed for researchers and engineers building assemblers, disassemblers, compiler backends, binary analyzers, and bare-metal instruction schedulers.

| Target | Silicon | Database | HTML Reference | Instruction Forms | Encoding Variants | Measured Provenance (`_src`) |
|---|---|---|---|---:|---:|---:|
| **SM120** | RTX 5090 / RTX 50-series / RTX PRO 6000 (GB202) | [`sm120.json`](sm120.json) | [Browse SM120 →](https://kacper-daftcode.github.io/blackwell-isa/SM120_ISA_REFERENCE.html) | 1,017 | **38,970** | **38,970 / 38,970 (100.00%)** |
| **SM103a** | Blackwell Ultra (B300 SXM6) | [`sm103a.json`](sm103a.json) | [Browse SM103a →](https://kacper-daftcode.github.io/blackwell-isa/SM103A_ISA_REFERENCE.html) | 1,035 | **38,695** | **38,416 / 38,695 (99.28%)** |
| **SM100a** | Blackwell Datacenter (B200 / GB100) | [`sm100a.json`](sm100a.json) | [Browse SM100a →](https://kacper-daftcode.github.io/blackwell-isa/SM100A_ISA_REFERENCE.html) | 1,034 | **38,547** | **38,230 / 38,547 (99.18%)** |
| **SM121a** | Grace-Blackwell (DGX Spark / GB10) | [`sm121a.json`](sm121a.json) | [Browse SM121a →](https://kacper-daftcode.github.io/blackwell-isa/SM121A_ISA_REFERENCE.html) | 1,656 | **49,941** | **49,186 / 49,941 (98.49%)** |
| **Total** | **4 Blackwell targets** | — | — | **4,742** | **166,153** | **164,802 / 166,153 (99.19%)** |

> *Granularity note:* `sm121a.json` retains finer per-row key granularity for several families, so raw form counts are not directly comparable to `sm120.json` / `sm103a.json`.

### What This Repository Contains (and Excludes)

This is a **public data release**:
- 128-bit SASS encoding templates (`and_base`, `variable_mask`) and operand bit-field mappings (`fields`)
- Instruction form metadata (`base_op`, `operand_sig`, modifier groups, retired `_meta.key_aliases` and `_meta.group_aliases`)
- Scheduling metadata (`pipe_name`, latencies, throughputs, `ctrl_class`, `operand_roles`, measured `stallfix` silicon floors)
- Generated searchable HTML references for all four architectures

Private probe corpora, proprietary cubins, driver dumps, and firmware research artifacts are intentionally excluded.

---

## Validation & Coverage

All four tables are consumed directly and gated continuously by [`cubit`](https://github.com/kacper-daftcode/cubit):

- **SM120 strict bit-exact round-trip (`cubit roundtrip-strict`):** **1,811,600 / 1,811,600 instructions (100.000%)** across 169 production kernels (FlashInfer 0.7.2 sparse-MLA & MXFP8 GEMMs, DeepGEMM FP4/FP8, b12x MoE). Every 128-bit word decodes, prints, re-parses, and re-encodes identically.
- **SM120 whole-cubin reassembly (`--frozen → asm -T`):** **157 / 157** code-bearing production cubins reproduced byte-for-byte.
- **SM120 dynamic `nvdisasm` cross-check:** **0 defects** across 88,388 probe words; **0 / 38,901** unmeasured rows remaining.
- **SM103a / SM100a:** **85,721 / 85,792** strict semantic round-trip on the 328-cubin B300/B200 corpus (all 328 cubins byte-identical under `--frozen → asm -T`); **99.924%** exact-minus-schedule replay over a 20,024,512-instruction `sm_100` corpus (1,134 cubins).
- **SM121a (GB10):** **91,927 / 91,927** unique corpus words decoded (0 failures), **91,926 / 91,927** strict re-encode.

> *Scope of evidence:* Encoding round-trip proves agreement with `nvdisasm`'s disassembly grammar, not full functional execution semantics or cycle timing. Silicon execution measurements are explicitly tagged in `_meta.provenance.sources` and summarized in [`docs/DUAL_FP16_SILICON_2026-11-11.md`](docs/DUAL_FP16_SILICON_2026-11-11.md), [`docs/DESC_UR_AND_E0M3_SILICON_2026-12-07.md`](docs/DESC_UR_AND_E0M3_SILICON_2026-12-07.md), [`docs/RD5_RD6_SILICON_LAWS_2026-12-13.md`](docs/RD5_RD6_SILICON_LAWS_2026-12-13.md), and [`cubit/docs/KNOWN_ISSUES.md`](https://github.com/kacper-daftcode/cubit/blob/main/docs/KNOWN_ISSUES.md).

---

## Quickstart (Python)

```python
import json

with open("sm120.json") as f:
    db = json.load(f)

insn = db["instructions"]["IADD3_R_P_P_R_R_R"]
variant = insn["mod_groups"][""]

print("base_op:   ", insn["base_op"])                   # IADD3
print("and_base:  ", variant["and_base"])               # 128-bit constant template
print("first_fld: ", variant["fields"][0])              # bit shift, width, token_idx, extraction
print("pipeline:  ", insn["scheduling"]["pipe_name"])   # pipeline unit class
```

For assembling, disassembling, scheduling, or patching cubins from these tables, use [`cubit`](https://github.com/kacper-daftcode/cubit) (which vendors gzip-compressed, SHA-256-pinned copies of all four tables).

---

## Data Model & Provenance

```text
sm120.json (compact JSON, one encoding row per line for clean git diffs)
├── _meta
│   ├── architecture, codename, gpu, instruction_width
│   ├── stats, pipe_classes, hardware_config
│   ├── ctrl_classes, ctrl_epochs        # 128-bit control-word layout & safe scheduler bits
│   ├── provenance                       # sources (every _src tag), history, errata
│   ├── key_aliases                      # retired legacy key -> canonical key
│   └── group_aliases                    # retired legacy modifier group -> canonical group
├── instructions
│   └── <INSKEY>                         # e.g. IADD3_R_P_P_R_R_R
│       ├── base_op, operand_sig
│       ├── mod_groups                   # { "<mod_key>": { and_base, variable_mask, fields[], _src } }
│       ├── scheduling                   # pipeline class, latency, throughput, stalls
│       ├── ctrl_class                   # control-word class
│       └── mercury                      # recovered Mercury pattern metadata (when known)
├── sched_only                           # scheduling-only entries without encoding rows
├── pipeline_config                      # resource defaults & latency tables
├── operand_roles                        # operand read/write roles per base_op
└── stallfix                             # silicon-measured dependency stall floors (SM120 / SM103a)
```

### Provenance Rules
- Every measured row carries a `_src` tag (resolved in order: row `_src` → key `_src`) referencing `_meta.provenance.sources[<tag>]`, which records the probe method, date, and verification notes.
- Rows marked `_src: "modelled"` are pinned by dedicated unit tests in `cubit`.
- Undocumented hardware-legal instructions that `nvdisasm` refuses to print carry `nvdisasm_sm120: "no text"` in their source entry (e.g., `QMMA.SF` type code 2 = `E3M4` and `UTC*` forms tested on SM120 silicon).
- Canonical formatting and structural invariants are verified via `cubit`'s `tools/tablefmt.py --check` and `tools/sync_table.py --validate-only`.

---

## Blackwell Architecture Differences & Key Findings

Consumer/Workstation Blackwell (**SM120 / SM121a**) and Datacenter Blackwell (**SM100a / SM103a**) are distinct ISAs — treating SM120 as a scaled-down B200 leads to invalid codegen:

| Feature | SM120 (RTX 5090 / PRO 6000) | SM121a (DGX Spark / GB10) | SM100a (B200) | SM103a (B300) |
|---|---|---|---|---|
| ELF `e_flags` SM byte | `0x78` | `0x79` | `0x64` | `0x67` |
| Tensor Core MMA | `QMMA`, `HMMA`, `IMMA`, `DMMA`, `QMMA.SF`, `OMMA.SF` | Same as SM120 | `tcgen05` (`UTC*MMA`) | `tcgen05` (`UTC*MMA`, no `kind::i8`, adds `LDTM.STAT`) |
| Accumulator storage | General registers | General registers | TMEM (256 KB/SM) | TMEM (256 KB/SM) |
| Block-scaled FP4/FP6/FP8 | `QMMA.SF[.SP]`, `OMMA.SF` (+ undocumented `E3M4`) | Same as SM120 | `tcgen05.mma` `mxf4`/`mxf8f6f4` | `tcgen05.mma` `mxf4`/`mxf8f6f4` |
| L2 cache | 96 MB (5090) / 128 MB (PRO 6000) | Unified | 126 MB | 126 MB |

Selected empirically verified findings recorded in these tables:
- **Undocumented `E3M4` and `E0M3` (`NVINT4`) block-scaled MMA & `F2FP` conversions:** Type code `2` in `QMMA.SF[.SP]` encodes `E3M4` (`max_finite = 0x7E = ±30.0`, `0x7F/0xFF = NaN`; A at `hi[18]=0x040000`, B at `hi[20]=0x100000`); `OMMA.SF` (`0x47f`, `4X`-only) and `F2FP` (`0x63e`/`0x23e`) implement end-to-end 4-bit sign-magnitude `E0M3` (`[-7..+7]`), with hardware `.RS` stochastic rounding restricted to SM103a (`docs/DESC_UR_AND_E0M3_SILICON_2026-12-07.md`).
- **64-bit `desc[UR]` L2 cache policy bitfield (`bits[63:52]`):** Tag `0x1` at `[63:60]`, mode bit at `59` (`0` = fractional, `1` = range), eviction priority at `[58:57]` (`00/01/10/11` = `unchanged`/`evict_first`/`evict_last`/`evict_normal`), and 4-bit fractional ratio at `[55:52]`.
- **128-bit control-word classes (`bits[127:96]`):** Control bits are not uniform across instructions; `ctrl_classes` specifies which bits are opcode discriminators vs. scheduler-writable stall/yield/barrier fields.
- **`CS2R Rd, SRZ` clears a 64-bit register pair on SM103a:** Clears even-aligned `Rd:Rd+1`, not just 32-bit `Rd` — binary patchers must account for the `Rd^1` side effect.
- **`LDG.E` defaults to 64-bit:** Unsized `LDG.E` loads 8 bytes on SM120, not 4.
- **RTX 5090 L2 cache is 96 MB** (with a 60 MB persisting L2 limit; 128 MB applies to RTX PRO 6000 Workstation/Server).

---

## Repository Layout

```text
sm120.json                     Canonical SM120 ISA database (28.0 MiB)
sm103a.json                    Canonical SM103a (B300) ISA database (26.3 MiB)
sm100a.json                    Canonical SM100a (B200) ISA database (26.2 MiB)
sm121a.json                    Canonical SM121a (GB10) ISA database (33.3 MiB)
SM*_ISA_REFERENCE.html         Searchable HTML references served via GitHub Pages
index.html                     GitHub Pages landing page
docs/                          Supplementary silicon measurement notes
CHANGELOG.md                   Complete table revision history
LICENSE                        MIT License
```

---

## Related Projects & Blackwell Stack

`blackwell-isa` is the canonical ISA foundation of our open-source Blackwell bare-metal stack:

- **[cubit](https://github.com/kacper-daftcode/cubit)** — Open-source Rust SASS assembler, disassembler, symbolic register allocator, and silicon-law scheduler built directly on these tables.
- **[sasskit](https://github.com/kacper-daftcode/sasskit)** — Post-compilation Blackwell SASS auditor, deterministic rewriter (14 passes), consolidated TDP/DVFS physics engine (`sasskit.physics`), 4-gate certified tuner, and `.nvlop` tasklet factory.
- **[physopt](https://github.com/kacper-daftcode/physopt)** — Blackwell silicon physics research & model-calibration lab (synthetic R0–R5 probe suites and recalibration ledgers built on `sasskit.physics`).
- **[nvl-os](https://github.com/kacper-daftcode/nvl-os)** — Hybrid GPU OS (`nvl-trayd`, `nvl-verify` V1–V6, software vGPU in SASS, `< 2 ms` Micro-JIT, and `1,008`-GPU fleet control plane).
- **[vLLM-Moet](https://github.com/kacper-daftcode/vLLM-Moet)** — Production Blackwell LLM inference stacks combining hand-scheduled `cubit` SASS kernels and `sasskit`-certified binary rewrites on RTX 5090, RTX PRO 6000, and HGX B300.
- **[blackwellsmatter.com](https://blackwellsmatter.com)** — Deep-dive Blackwell bare-metal engineering field notes (#001–#032) and silicon measurements.

## Legal & License

Reverse engineering for interoperability is protected under EU Directive 2009/24/EC Article 6 and US DMCA §1201(f). All artifacts were produced independently for building interoperable open-source GPU tooling; no NDA material or proprietary NVIDIA source code is included.

Released under the **MIT License** — see [`LICENSE`](LICENSE).
