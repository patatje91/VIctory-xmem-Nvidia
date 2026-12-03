# 8 GB cards / Resizable BAR off: state and how to test

Target: i7-11700KF, RTX 4060 8 GB, 32 GB DDR4, CachyOS, Hyprland, ReBAR off.
Branch `nvidia-rtx4060-8gb`. Nothing here was run on that machine: the work was
done by reading the code in a sandbox with no GPU and no game files. The shell
changes were run against a stubbed `nvidia-smi`; the Rust code was not built.

## Findings (from the code)
- The 12 GB and Resizable BAR "requirements" were only `FAIL` lines in
  `tools/doctor.sh`; nothing refuses to start. `um.rs` already falls back to
  title memory in RAM when BAR is small (message: "resizable BAR off; title
  memory stays in RAM"). With BAR off ~3.7 GB of the 12 GB card's 8.6 GB in the
  world (title memory in card pools) is not in VRAM at all: that is the
  reason 8 GB may fit. It is an estimate.
- Costs of BAR off: the card reads title memory over PCIe (2.2 GB/s seen on
  the 4070 with BAR on, for the part in RAM pools). The RTX 4060 is PCIe 4.0 x8.

## Changed
- `tools/doctor.sh`: VRAM < 11 GB and BAR off are WARN (were FAIL); Wayland /
  Hyprland note.
- `run.sh`: 8 GB profile (< 11000 MiB): `VICTORY_BVH_BUILDER=0`,
  `VICTORY_VRAM_BUDGET_MB=6656`. run.conf and `NAME=value` args override;
  `VICTORY_PROFILE=off` skips. AMD-only host tweaks (GPU power control, TTM
  page pool, RADV_PERFTEST) now run only when `VICTORY_GPU=amd`.
- 6656 is a starting value, not a measured one. BVH off is measured on the
  4070 (16.1-18.5 vs 13.6-15.1 fps, per nvidia/README.md).

## To verify on the machine (nothing below is done)
1. `./run.sh doctor`, then `./run.sh play VICTORY_UM_LOG=1 VICTORY_UM_RESIDENCY_LOG=10000`.
2. Watch the layer's memory line: card heap use vs budget, and whether RAM
   heap use grows while the card heap shrinks (the driver evicting to RAM, the
   documented cause of the fall to 5-7 fps).
3. If it reaches the world: try `VICTORY_TEXTURE_POOL_MB=1024` (lower) or
   `CONSOLE=series-s`; raise `VICTORY_VRAM_BUDGET_MB` if headroom is large.
4. If out of memory (0x8007000E) at the start, send the play log; that is the
   genuine limit and needs a code change in the texture/pool sizing.
