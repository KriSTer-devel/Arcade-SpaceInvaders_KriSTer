# Space Invaders for KriSTer (AMD Kria KV260)

KV260 port of **Space Invaders** (`spaceinvaders`) built on the [`KriSTer-devel`](https://github.com/KriSTer-devel) FPGA framework.

## Verification Status

- **Category:** Arcade
- **Status:** **VERIFIED LIVE HDMI PASS**
- **Live HDMI Output:** 256x224 @ 59.54 Hz, AXI_ERR=0
- **Test Media:** Space Invaders arcade ROM set (MRA-packed) *(no ROMs or BIOS files are included in this repository)*
- **PLL:** VCO `1200.000 MHz` (err `0.0000%`)

## Upstream Attribution

- **Upstream MiSTer Core:** [https://github.com/MiSTer-devel/Arcade-SpaceInvaders_MiSTer](https://github.com/MiSTer-devel/Arcade-SpaceInvaders_MiSTer)
- **Upstream Commit:** `db34f40586a5`

## Repository Layout

- `rtl/` — KV260-ported HDL sources (`pll.sv`, `emu_patched.sv`, `kv260_core_emu_adapter.sv`, and Vivado-patched upstream RTL)
- `kv260/` — Portable Vivado 2024.1 build Tcl (`build_spaceinvaders_kv260.tcl`), clock-domain constraints (`core_async_clks.xdc`), drop-in core manifest (`spaceinvaders.kvcore`), and `manifest.json`

## Building & Deploying

1. Clone the shared KriSTer base repositories alongside this core:
   ```bash
   git clone https://github.com/KriSTer-devel/Template_KriSTer.git
   git clone https://github.com/KriSTer-devel/Main_KriSTer.git
   git clone https://github.com/KriSTer-devel/Arcade-SpaceInvaders_KriSTer.git
   ```
2. Clone the upstream MiSTer core at commit `db34f40586a5`:
   ```bash
   git clone https://github.com/MiSTer-devel/Arcade-SpaceInvaders_MiSTer.git Arcade-SpaceInvaders_KriSTer/upstream
   git -C Arcade-SpaceInvaders_KriSTer/upstream checkout db34f40586a5
   ```
3. Run Vivado 2024.1 in batch mode:
   ```bash
   export KRISTER_TEMPLATE_DIR="$(pwd)/Template_KriSTer"
   export UPSTREAM_CORE_DIR="$(pwd)/Arcade-SpaceInvaders_KriSTer/upstream"
   vivado -mode batch -source Arcade-SpaceInvaders_KriSTer/kv260/build_spaceinvaders_kv260.tcl
   ```
4. Deploy the generated `.bit.bin` and `kv260/spaceinvaders.kvcore` using `Main_KriSTer` (`kv260-hps-daemon` / `kv260-menu`), providing your own legally obtained ROMs on `/media/fat/games`.

## License & Media Policy

This repository contains **source code only**. No copyrighted ROMs, BIOSes, bitstreams, or screenshots are distributed here. Upstream RTL retains its original open-source license from `https://github.com/MiSTer-devel/Arcade-SpaceInvaders_MiSTer`.
