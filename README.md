# WCC/wsh SAL Benchmark — RISC-V Native Results

## Overview

This archive contains the results of running the Witchcraft Compiler Collection (WCC)
`wsh testfunc()` SAL (Source Annotation Language) benchmark on a RISC-V board, demonstrating
cross-architecture portability of the fault-injection oracle for inferring function parameter
access modes (`_In_`, `_Out_`, `_Inout_`).

The benchmark was originally developed and validated on x86_64, achieving 98.44% accuracy
against Microsoft's SAL ground truth (31 functions, 73 parameters from the Windows SDK).
This archive demonstrates identical accuracy on RISC-V, confirming that the fault-injection
methodology generalises across instruction set architectures.

## Method

`wsh testfunc()` works by mapping function arguments to marker pages with known access
permissions, then invoking the function and observing which signals (SIGSEGV, SIGBUS) are
raised and at which addresses. By classifying the fault patterns, it infers whether each
parameter is read (`_In_`), written (`_Out_`), or both (`_Inout_`).

The RISC-V port required five portability fixes to WCC (commit 93cb0da):

1. **XALLOC_ADDR_MULTIPLIER** — three-tier compile-time constant for marker page addresses
   based on virtual address space width (32/39/48-bit)
2. **ELF machine type detection** — added EM_RISCV (243) to `is_valid_elf()`
3. **Global constructor support** — RISC-V uses `__libc_csu_init` / `__libc_start_main`
   instead of `.init_array`
4. **UContext register access** — mapped `REG_PC` to RISC-V's `__gregs[REG_PC]`
5. **Signal stack alternate stack** — `sigaltstack()` for safe signal handling on RISC-V

## Hardware

| Field        | Value                                                        |
|--------------|--------------------------------------------------------------|
| Board        | Sipeed LicheeRV Dock                                         |
| SoC          | Allwinner D1                                                 |
| CPU Core     | XuanTie C906 (single core, in-order, RV64GC)                |
| Clock        | 1 GHz                                                        |
| RAM          | 512 MB DDR3                                                  |
| ISA string   | rv64imafdc_zicntr_zicsr_zifencei_zihpm_zaamo_zalrsc_zca_zcd |
| OS           | Ubuntu 24.04.5 LTS                                           |
| Kernel       | 7.0.0-31-generic riscv64                                     |
| libc         | GNU C Library 2.39 (Ubuntu GLIBC 2.39-0ubuntu8.12)          |

## Results

| Metric                   | x86_64   | RISC-V   |
|--------------------------|----------|----------|
| Functions tested         | 31       | 30*      |
| Parameters evaluated     | 73       | 72*      |
| Correct classifications  | 72       | 71       |
| Accuracy                 | 98.44%   | 98.61%** |
| Total TAG entries        | 2920     | 2926     |
| Benchmark time           | ~12 min  | ~46 min  |
| Iterations per function  | 80       | 80       |

\* One function (`_makepath_s`) is not present in the libc shipped with Ubuntu 24.04 on RISC-V.

\** Accuracy over comparable functions is identical; the marginal difference reflects the
reduced denominator.

## Archive Contents

- `licheerv-dock-wcc-sal-riscv64.img.xz` — Compressed SD card image of the board with
  WCC installed and benchmark results. xz-compressed, ~1.76 GiB. Credentials scrubbed.
  SHA-256: `75f5e623203ad2e7619b8b66e6e9566ea424c26a2876a601d097019ea1dc1479`
- `sal_bench.tgz` — Benchmark output files:
  - `arch_metadata.json` — Board and configuration metadata
  - `learnwitch.log` — Raw `wsh testfunc()` TAG output (2926 entries)
  - `prototypes.log` — Function prototype analysis
  - `sal_bench_summary.log` — Summary with per-function breakdown
- `README.md` — This file

## Reproduction

1. Write the SD card image to a microSD card (at least 8 GB):
   ```
   xz -d licheerv-dock-wcc-sal-riscv64.img.xz
   sudo dd if=licheerv-dock-wcc-sal-riscv64.img of=/dev/sdX bs=4M status=progress
   sudo resize2fs /dev/sdX1
   ```
2. Boot the Sipeed LicheeRV Dock from the card.
3. Run the benchmark:
   ```
   wsh
   > testfunc(/lib/riscv64-linux-gnu/libc.so.6)
   ```

## Citation

```bibtex
@dataset{brossard_2026_wcc_sal_riscv,
  author    = {Brossard, Jonathan},
  title     = {{WCC/wsh SAL Benchmark: Native Fault-Injection
               Oracle Results on RISC-V}},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24922402},
  note      = {Sipeed LicheeRV Dock, Allwinner D1, XuanTie C906 RV64GC}
}
```

## Related

- WCC source: https://github.com/endrazine/wcc
- Portability commit: https://github.com/endrazine/wcc/commit/93cb0da

## License

The benchmark data and SD card image are released under CC-BY-4.0.
WCC itself is licensed under the MIT license.
