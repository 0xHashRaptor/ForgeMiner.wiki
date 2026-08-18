# CMP hardware unlock — CMP 40HX, 50HX, 70HX and 90HX

> **TL;DR** — put `--cmp-install` at the end of your flight-sheet line, launch forge once as root, let the rig reboot. The card runs at full speed after boot. Works on any kernel — no reflashing needed.

CMP 40HX, 50HX, 70HX and 90HX ship with a hardware throttle that keeps their hashrate at a small fraction of what the chip can actually do. ForgeMiner can install a hardware-unlock helper directly on the rig — one command, one reboot, the card then runs at full speed.

---

## Contents

- [Requirements](#requirements)
- [Command overview](#command-overview)
- [Recommended: put it in the flight sheet](#recommended-put-it-in-the-flight-sheet)
- [Ad-hoc use from a terminal](#ad-hoc-use-from-a-terminal)
- [What each subcommand does](#what-each-subcommand-does)
- [Exit codes](#exit-codes)
- [What actually happens on disk](#what-actually-happens-on-disk)
- [Verifying it worked](#verifying-it-worked)
- [Rollback](#rollback)
- [FAQ / troubleshooting](#faq--troubleshooting)

---

## Requirements

| Item | Value |
|---|---|
| **OS** | Linux (any distro with matching kernel headers — HiveOS works out of the box) |
| **Kernel** | Any — the helper builds from source for whatever kernel is actually running. No exact version pin. |
| **NVIDIA driver** | `610.43.03` |
| **Root** | Yes. Every `--cmp-*` subcommand needs root. |
| **Cards affected** | CMP 40HX (PCI ID `10de:1f0b`), CMP 50HX (`10de:1e09`), CMP 70HX (`10de:248a`), CMP 90HX (`10de:220d`) |
| **Cards never touched** | CMP 30HX (`10de:2189`) — permanent hardware limitation, no unlock exists for it anywhere. Every other GPU on a mixed rig also runs untouched. |
| **Build toolchain** | gcc, g++, make and matching kernel headers — installed automatically via `apt-get` if missing |
| **Internet at install time** | Needed the first time, only if build tools aren't already on the rig |

If your driver doesn't match, `--cmp-install` refuses to proceed and prints exactly what it saw.

---

## Command overview

| Command | What it does | Reboots? |
|---|---|---|
| `sudo forge --cmp-install` | build + install unlock helper for the running kernel, then reboot the rig | ✓ (10-second cancel window) |
| `sudo forge --cmp-install --no-reboot` | install only; you reboot the rig | ✗ (exit 42 = reboot required) |
| `sudo forge --cmp-verify` | print live unlock status per detected CMP card | ✗ |
| `sudo forge --cmp-rollback` | restore the previous NVIDIA driver from backup, then reboot | ✓ (10-second cancel window) |
| `sudo forge --cmp-rollback --no-reboot` | rollback only; you reboot | ✗ (exit 42) |

Any of these can be combined with the normal mining flags — `--cmp-install` is safe to leave on the flight-sheet command line permanently.

---

## Recommended: put it in the flight sheet

The intended workflow is to leave `--cmp-install` at the end of the flight-sheet command line and forget about it. Forge decides per-boot whether anything needs doing:

1. **First run on a fresh rig.** Forge sees the card is throttled → builds and installs the helper for the running kernel → reboots (10-second cancel window) → HiveOS restarts forge after boot → the card is now unlocked → mining begins.
2. **Every subsequent restart.** Forge sees the helper is already installed → prints one line ("`CMP hardware unlock already in place ... Proceeding to mining.`") → drops straight into mining. No reinstall, no reboot loop.

In HiveOS *Extra config*:
```
--cmp-install
```

Ready-made flight sheets on **[forgeminer.org/#flightsheets](https://forgeminer.org/#flightsheets)** already include it.

---

## Ad-hoc use from a terminal

If you prefer to do it manually (say, to test rollback / re-install once) — stop the currently-running miner first so two forge processes don't fight over the cards, then run:

```bash
# 1. Stop the flight-sheet miner
miner stop

# 2. Verify what the cards look like right now
sudo forge --cmp-verify

# 3. Install the unlock (10-second cancel window, then automatic reboot)
sudo forge --cmp-install

# After the rig comes back up:
sudo forge --cmp-verify         # confirm status
miner start                     # restart the flight-sheet miner
```

Substitute your own forge path if the binary is not in `$PATH`, e.g. `sudo /home/user/forge`.

---

## What each subcommand does

### `--cmp-install`

1. Checks the environment (NVIDIA driver = `610.43.03`, kernel headers present for the running kernel). Refuses to proceed otherwise.
2. Detects CMP 40HX / 50HX / 70HX / 90HX on the PCI bus. Refuses if none are found. If CMP 30HX is also present, it is left alone — 30HX is never a target of this tool.
3. **Fast-path** — if the unlock is already active, prints one line and returns to normal mining. No reinstall.
4. Otherwise: extracts the embedded driver source + patch into a private temp directory (mode `0700`), verifies checksums, backs up the currently-loaded NVIDIA driver, builds the unlock module for the running kernel, installs it, regenerates initramfs, cleans up the temp directory.
5. Prints a 10-second countdown, then reboots the rig via `systemctl reboot`. Ctrl+C during the countdown cancels the reboot.

After boot, the helper loads automatically via a `depmod.d` override. The next forge run sees the card unlocked.

### `--cmp-install --no-reboot`

Same as above but skips the countdown and reboot. Forge exits with code **42** ("reboot required" per dpkg / needrestart convention). Reboot the rig yourself when convenient.

### `--cmp-verify`

Reads the unlock status register of every detected CMP card and prints one line per card.

Possible per-card lines:
```
[OK] CMP 90HX @ 02:00.0  unlocked
[i ] CMP 50HX @ 05:00.0  status not observable on this SKU — check the miner TUI hashrate for live unlock state
[!!] CMP 90HX @ 02:00.0  throttled (stock default)
[??] CMP 50HX @ 05:00.0  status indeterminate — retry with the miner running
[!!] CMP 90HX @ 02:00.0  device status unreadable (needs root)
[i ] CMP 30HX detected — hardware unlock is not supported on this chip (known architectural limitation). Do not retry unlock tools against it; it can hang the rig.
```

**Important:** CMP 40HX and 50HX always print the `[i ] status not observable` line even when unlocked and mining at full speed — the NVIDIA driver walls off the relevant register on those PCI IDs, so there is no way to read the flag from userspace on those two SKUs. **The only live source of truth for CMP 40HX/50HX is the miner's per-card hashrate.** CMP 70HX and 90HX read correctly.

### `--cmp-rollback`

Undoes the install: removes the helper modules and the `depmod.d` override, restores the previously-installed NVIDIA driver from `/root/forge-cmp-backup/`, regenerates initramfs, then reboots (10-second cancel window). After boot, the card returns to the throttled stock state.

Add `--no-reboot` to skip the reboot and exit with code 42.

---

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success — includes the fast-path case ("already unlocked, dropped into mining") |
| 1 | `--cmp-verify` found at least one card definitively throttled |
| 2 | Not running as root |
| 3 | Environment check failed (driver mismatch, or no kernel headers for the running kernel) |
| 4 | No CMP 40HX/50HX/70HX/90HX detected on the bus |
| 5 | Failed to extract the embedded source bundle |
| 6 | Build / install / rollback step returned an error |
| 42 | Operation succeeded, reboot required (either `--no-reboot` was passed or auto-reboot failed) |

---

## What actually happens on disk

- Helper modules installed to `/lib/modules/$(uname -r)/updates/forge-cmp/`
- `depmod.d` override written to `/etc/depmod.d/forge-cmp.conf`
- Previously-installed NVIDIA driver backed up under `/root/forge-cmp-backup/<timestamp>/`
- `/root/forge-cmp-backup/latest.txt` points at the newest backup — this is what rollback restores from
- initramfs regenerated for the running kernel
- Temp build/extract directory (`/tmp/forge-cmp-<pid>-<rand>/`, mode `0700`) removed as soon as the operation ends

Nothing else on the system is touched.

---

## Verifying it worked

**Fastest check** — look at the per-card hashrate in the forge TUI (or the HiveOS worker page) against a mining calculator for that pool. If a CMP card looks stuck at a throttled-looking figure after a reboot, the helper did not load.

**Register check (CMP 70HX / 90HX only)** — `sudo forge --cmp-verify` should show `[OK] CMP 70HX @ ... unlocked` or `[OK] CMP 90HX @ ... unlocked`. On CMP 40HX/50HX this register is not readable from userspace, so the tool prints an informational line instead — see the note in the `--cmp-verify` section above.

**Persistence check** — after any subsequent reboot, `sudo modinfo -n nvidia` should still resolve to `/lib/modules/$(uname -r)/updates/forge-cmp/nvidia.ko`. The `depmod.d` override makes this survive reboots automatically.

---

## Rollback

To return the rig to stock:

```bash
sudo forge --cmp-rollback        # auto-reboot after 10-second countdown
# or
sudo forge --cmp-rollback --no-reboot
sudo reboot                      # when you're ready
```

After boot, the card is back at the throttled stock hashrate. The backup at `/root/forge-cmp-backup/` stays on disk so you can re-install later without needing the original assets.

To re-install after a rollback, just run `sudo forge --cmp-install` again.

---

## FAQ / troubleshooting

**My CMP 30HX won't unlock / isn't listed as supported**
CMP 30HX (TU116) is a permanent hardware limitation — the mechanism this tool relies on does not exist on that chip, and no public unlock exists for it anywhere. This isn't a "not yet" or a bug — don't run third-party unlock tools against it either; it can hang the rig.

**`no CMP 40HX/50HX/70HX/90HX detected on this rig`**
`lspci -nn | grep -iE '10de:(1f0b|1e09|248a|220d)'` should list at least one card. If it doesn't, the rig has none of the four supported SKUs.

**`must run as root`**
Prefix the command with `sudo`. On HiveOS the `user` account has passwordless sudo by default.

**`--cmp-verify` prints `[i ] status not observable` for my 40HX/50HX but the card is definitely mining slow**
The status register on those two SKUs is always walled off by the driver, whether the card is unlocked or throttled — you can't tell from `--cmp-verify` alone. Compare the card's live hashrate against a mining calculator for that pool; if it's stuck at the throttled figure, run `sudo forge --cmp-install` and reboot.

**One card shows unlocked but another CMP card on the same rig still runs at the throttled hashrate**
The helper is one module that handles every detected CMP card on the rig; when it loads, all of them get the treatment. If one card is unlocked and another isn't, check `sudo modinfo -n nvidia` (should point at `updates/forge-cmp/`) and reboot again.

**After the reboot the flight-sheet miner starts but hashrate is still at the throttled figure**
The composite module didn't load — usually because a stale `nvidia.ko` from a manual DKMS build is winning the `depmod` race. Check `sudo modinfo -n nvidia` — it should end in `updates/forge-cmp/nvidia.ko`. If it points somewhere else, run `sudo forge --cmp-install` again (the installer will fail loudly if depmod still resolves to the wrong path).

**Can I set persistence mode / OC / power limit as usual?**
Yes. The helper only affects the throttle flag. All normal controls (`--cclk` / `--coff` / `--mclk` / `--moff` / `--plimit`, HiveOS `nvidia-oc`) work the same on the unlocked cards.

**Will this brick my card?**
No. The helper doesn't touch VBIOS or flash any firmware — it's a runtime kernel-side module that gates the throttle differently. Every operation is reversible via `--cmp-rollback` + reboot back to the stock DKMS driver.

**Can I run it on a card I bought new / at retail?**
Yes. There's no "was this card modded before" state — the helper works on any supported CMP SKU regardless of history.

**Is anything written to the card's ROM / VBIOS?**
No. Nothing is flashed. `--cmp-rollback` + reboot returns the driver stack to the pre-install state.
