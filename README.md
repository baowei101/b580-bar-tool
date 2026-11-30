# b580-bar-tool

**English** | [简体中文](README.zh-CN.md)

Grow an Intel Arc B580's PCIe BAR2 window from 512 MB to 16 GB — without touching the BIOS.

**Why not the firmware**: the BIOS does expose a BAR size option (256 MB from the factory), but the
largest value this board boots with is 512 MB; anything bigger hangs at POST — headless, no IPMI,
so recovering means walking to the rack and clearing CMOS. This tool writes the ReBAR Control
register at runtime instead, then makes the kernel re-allocate the upstream bridge window.

**Why that works**: the `xe` driver's own `pci_resize_resource()` only looks for space *inside the
existing bridge window*, and failed twice on this machine (`no space` / `-ENOSPC`). Writing Control
first and then doing a full re-enumeration goes through `pbus_reassign_bridge_resources`, which
re-sizes the bridge window itself. Measured in three steps:

| Stage | Root port window | BAR2 |
|---|---|---|
| Initial (BIOS already at its bootable maximum, 512 MB) | 520 MB | 512 MB |
| `apply --size 10` probe (1 GB — impossible without growing the window) | 1032 MB | 1024 MB |
| `apply --size 14` (16 GB) | 16392 MB | **16384 MB** |

## Usage

```bash
sudo ./b580-bar-tool.sh status     # read-only: registers and window as they are now
sudo ./b580-bar-tool.sh gpu        # read-only: every display device's identity (run this with 2 GPUs)
sudo ./b580-bar-tool.sh check      # read-only: verify each precondition for apply
sudo ./b580-bar-tool.sh plan       # dry run: print the full plan
sudo ./b580-bar-tool.sh rehearse   # rehearsal: remove + rescan only, Control untouched
sudo ./b580-bar-tool.sh apply      # for real (asks for YES)
sudo ./b580-bar-tool.sh rollback   # restore the Control value recorded before apply
```

`--size <N>` picks the exponent (default: the card's maximum, 14 = 16 GB); `--yes` skips the
confirmation; `--gpu <BDF>` names the device explicitly. With more than one GPU, run
`tools/gpu-topology.sh --plan` first — it prints the exact command per card.

BAR2 is a **runtime** state: after a reboot the BIOS reprograms config space, so re-run `apply`.
The script writes no persistent configuration.

## ⚠️ Risk

- Growing a BAR requires `remove`-ing the root port and rescanning. Some chipsets do not tolerate
  re-enumeration and **may hang the kernel**. This machine's C610 passed the rehearsal in 4 s —
  that is no promise for your board.
- Run `rehearse` first, and enable the hardware watchdog with `sudo ./tools/wd-enable.sh` (a
  60-second stall resets the box), so a hang does not mean a trip to the rack.
- `rollback` depends on `/var/lib/b580-bar-tool.state` and is **not a no-op**; use `status` to see
  where you actually are.

## What is in here

```
b580-bar-tool.sh   Main script (single file, no external dependencies)
tools/             Topology probe, anchor-grouped resizing, GPU service stop/restore, watchdog
bench/             Benchmark harness and measured reports
```

## Documentation

The long-form material — measured environment, the ReBAR pitfalls log, independent review
archive, candidate implementations, disclaimer and credits — now lives in the **private repository**
`b580-bar-tool-docs`. None of it is required to use the tool. Open an issue or contact the author
if you need it.

## License

MIT, see [LICENSE](LICENSE).
