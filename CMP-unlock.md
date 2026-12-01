# CMP hardware unlock — CMP 40HX, 50HX, 70HX and 90HX

> **TL;DR** — since 2.1.3: run `sudo forge --cmp-unlock-v2` once from the rig's console and let it reboot. Every CMP 50HX, 70HX and 90HX on the rig comes up at full speed, on the NVIDIA driver the rig already has. The older driver-module route (`--cmp-install`) is still there for rigs that cannot use it — and for the CMP 40HX.

CMP 40HX, 50HX, 70HX and 90HX ship with a hardware throttle that keeps their hashrate at a small fraction of what the chip can actually do. ForgeMiner removes it itself — no reflashing, nothing written to the card.

---

## Contents

- [Which route to use](#which-route-to-use)
- [Route 1 — `--cmp-unlock-v2` (recommended)](#route-1----cmp-unlock-v2-recommended)
  - [Requirements](#requirements)
  - [Install](#install)
  - [Commands](#commands)
  - [Checking it worked](#checking-it-worked)
  - [Rollback](#rollback)
  - [Exit codes](#exit-codes)
  - [FAQ](#faq)
- [Route 2 — `--cmp-install` (driver module)](#route-2----cmp-install-driver-module)
  - [Requirements](#requirements-1)
  - [Getting the driver: `--cmp-driver`](#getting-the-driver---cmp-driver)
  - [Recommended: put it in the flight sheet](#recommended-put-it-in-the-flight-sheet)
  - [Ad-hoc use from a terminal](#ad-hoc-use-from-a-terminal)
  - [What each subcommand does](#what-each-subcommand-does)
  - [Exit codes](#exit-codes-1)
  - [What actually happens on disk](#what-actually-happens-on-disk)
  - [Verifying it worked](#verifying-it-worked)
  - [Rollback](#rollback-1)
  - [FAQ / troubleshooting](#faq--troubleshooting)
- [Both routes](#both-routes)

---

## Which route to use

| | **`--cmp-unlock-v2`** (2.1.3+, recommended) | **`--cmp-install`** (driver module) |
|---|---|---|
| **Cards** | CMP 50HX, 70HX, 90HX — all of them on the rig in one boot (CMP 40HX is not covered yet — use `--cmp-install`) | CMP 40HX, 50HX, 70HX, 90HX |
| **NVIDIA driver** | The one the rig already has — nothing to install | Exactly `610.43.03` (`--cmp-driver` gets it) |
| **GTX 10-series (Pascal) in the same rig** | Keeps working | Stops working — the 610.43.03 module build does not drive Pascal |
| **How you run it** | Once, from the rig's console | Once, or left in the flight sheet for good |
| **Needs** | UEFI boot with Secure Boot off; internet on the first run (about 80 MB of NVIDIA's own files) | Kernel headers and build tools for the running kernel |
| **Undo** | `--cmp-unlock-v2-rollback` | `--cmp-rollback` |

Use **`--cmp-unlock-v2`** unless the rig has a CMP 40HX, cannot boot in UEFI mode or Secure Boot cannot be turned off — then use `--cmp-install`. Use one route per rig, not both.

---

## Route 1 — `--cmp-unlock-v2` (recommended)

### Requirements

| Item | Value |
|---|---|
| **ForgeMiner** | 2.1.3 or newer, Linux / HiveOS |
| **OS** | Linux, booted in **UEFI** mode (CSM / legacy boot off) |
| **Secure Boot** | **Off** in the BIOS |
| **NVIDIA driver** | Any — the one already installed stays as it is |
| **Root** | Yes |
| **Cards unlocked** | CMP 50HX (`10de:1e09`), CMP 70HX (`10de:248a`), CMP 90HX (`10de:220d`) |
| **Not covered** | CMP 40HX (`10de:1f0b`) — not yet; use [Route 2](#route-2----cmp-install-driver-module) for it |
| **Cards never touched** | CMP 30HX (`10de:2189`), CMP 170HX, and every non-CMP card of the rig — they keep working on the installed driver |
| **Internet** | On the first run only: about 80 MB of NVIDIA's own driver files, from the ForgeMiner mirror on GitHub or straight from NVIDIA, checked by SHA-256 and kept for the next time |

### Install

Run it once from the rig's console (SSH or the HiveOS shell):

```bash
sudo forge --cmp-unlock-v2
```

Forge checks the rig, gets NVIDIA's files on the first run, installs the unlock and reboots after a 10-second countdown (Ctrl+C cancels the reboot). From that boot on, every CMP 50HX, 70HX and 90HX of the rig comes up unlocked — on every boot, until you roll it back.

Typical output:
```
[OK] unlock installed: the next boot unlocks every CMP card of the rig at once.
[..] the installed NVIDIA driver stays as it is; the other cards of the rig keep working.
[..] undo any time with: sudo forge --cmp-unlock-v2-rollback
[..] rebooting in 10 seconds (Ctrl+C to abort) ...
```

On HiveOS the miner restarts by itself after the boot. Substitute your own forge path if it is not in `$PATH`, e.g. `sudo /hive/miners/custom/ForgeMiner/2.1.3/forge --cmp-unlock-v2`.

> `--cmp-unlock-v2` is a console step. Left in a flight sheet it installs nothing — at most it prints one hint line — and the miner mines as usual.

### Commands

| Command | What it does | Reboots? |
|---|---|---|
| `sudo forge --cmp-unlock-v2` | Install the unlock, then reboot | ✓ (10-second cancel window) |
| `sudo forge --cmp-unlock-v2 --no-reboot` | Install only; you reboot the rig | ✗ (exit 42 = reboot required) |
| `sudo forge --cmp-unlock-v2-verify` | Show whether the unlock is installed | ✗ |
| `sudo forge --cmp-unlock-v2-rollback` | Remove the unlock, then reboot | ✓ (10-second cancel window) |
| `sudo forge --cmp-unlock-v2-rollback --no-reboot` | Remove only; you reboot | ✗ |

### Checking it worked

**Hashrate is the source of truth.** After the boot, look at the per-card hashrate in the forge TUI or on the HiveOS worker page: an unlocked CMP card mines several times faster than a throttled one on the same coin.

**Install state** — `sudo forge --cmp-unlock-v2-verify` prints one of:
```
[..] one-boot unlock: installed, active on the next boot
[..] one-boot unlock: partly installed - run sudo forge --cmp-unlock-v2 again
[..] one-boot unlock: not installed
```
This shows the install state only, not the live state of the cards.

**Register check (CMP 70HX / 90HX)** — `sudo forge --cmp-verify` reads the throttle flag of those two cards and prints `[OK] CMP 90HX @ ... unlocked`. On CMP 40HX / 50HX the flag is not readable, so it prints an informational line; there the hashrate is the only check.

### Rollback

```bash
sudo forge --cmp-unlock-v2-rollback              # removes the unlock, reboots after 10 seconds
# or
sudo forge --cmp-unlock-v2-rollback --no-reboot  # removes only; power the rig off and on when convenient
```

The rig then boots exactly as it did before the install. **An unlocked card stays unlocked until it loses power**: after a rollback, the cards return to the stock throttled state at the next **power-off / power-on**, not at a warm reboot. To re-install later, run `sudo forge --cmp-unlock-v2` again (the NVIDIA files are already cached, so it takes a second).

### Exit codes

| Code | Meaning |
|---|---|
| 0 | Success (the reboot was triggered) |
| 2 | Not running as root |
| 3 | The rig did not boot in UEFI mode, or Secure Boot is on |
| 5 | The rig's boot partition is not mounted at `/boot/efi` |
| 6 | Could not get NVIDIA's files (no internet and nothing cached), or the first install step failed |
| 7 | A later install step failed — nothing to do but run it again; the rig still boots as before |
| 42 | Installed, reboot required (`--no-reboot` was given, or the automatic reboot failed) |

### FAQ

**`this rig did not boot in UEFI mode`**
Turn CSM / legacy boot off in the BIOS so the rig boots in UEFI mode, then run the command again. If the rig cannot boot in UEFI mode at all, use [Route 2](#route-2----cmp-install-driver-module).

**`Secure Boot is on`**
Turn Secure Boot off in the BIOS and run the command again. If it must stay on, use Route 2.

**No internet on the rig**
Download `NVIDIA-Linux-x86_64-610.43.03.run` from nvidia.com on another machine and copy it to `/hive-drivers-pack/` (HiveOS) or `/var/cache/forge/` (other Linux) on the rig. Forge checks its SHA-256 and takes what it needs from it, with no download.

**`partly installed - run sudo forge --cmp-unlock-v2 again`**
An install was interrupted. Run `sudo forge --cmp-unlock-v2` again; it replaces whatever is there.

**The cards came up throttled again after a BIOS update or a BIOS settings reset**
A BIOS reset can drop the unlock from the startup. Run `sudo forge --cmp-unlock-v2` again.

**I rolled back (or re-installed) and nothing changed after a reboot**
The unlock state of a card survives a warm reboot and is only reset when the card loses power. Test with a full power-off, wait about 10 seconds, power on.

**I left `--cmp-unlock-v2` in the flight sheet**
Harmless: on a mining start it installs nothing, prints at most one line and mines as usual. Remove it when convenient; the install itself is done from the console.

**Does it work with a GTX 10-series / RTX card in the same rig?**
Yes. The installed NVIDIA driver is not changed, so every non-CMP card keeps working as before.

---

## Route 2 — `--cmp-install` (driver module)

> **TL;DR** — get NVIDIA 610.43.03 (`sudo forge --cmp-driver`), then put `--cmp-install` at the end of your flight-sheet line, launch forge once as root, let the rig reboot. Works on any kernel.

### Requirements

| Item | Value |
|---|---|
| **OS** | Linux (any distro with matching kernel headers — HiveOS works out of the box) |
| **Kernel** | Any — the helper builds from source for whatever kernel is actually running. No exact version pin. |
| **NVIDIA driver** | `610.43.03` — [`sudo forge --cmp-driver`](#getting-the-driver---cmp-driver) downloads, checks and installs it |
| **Root** | Yes. Every `--cmp-*` subcommand needs root. |
| **Cards affected** | CMP 40HX (PCI ID `10de:1f0b`), CMP 50HX (`10de:1e09`), CMP 70HX (`10de:248a`), CMP 90HX (`10de:220d`) |
| **Cards never touched** | CMP 30HX (`10de:2189`) — permanent hardware limitation, no unlock exists for it anywhere. Other cards run on the 610.43.03 driver the route installs — **except the GTX 10-series (Pascal), which that driver build does not drive**; for a rig with a GTX 10xx use [Route 1](#route-1----cmp-unlock-v2-recommended). |
| **Build toolchain** | gcc, g++, make and matching kernel headers — installed automatically via `apt-get` if missing |
| **Internet at install time** | The first `--cmp-install` downloads NVIDIA's 610.43.03 kernel-module source (about 25 MB, from the ForgeMiner mirror on GitHub or straight from NVIDIA, checked by SHA-256, then kept); build tools too, if they aren't on the rig yet |

If your driver doesn't match, `--cmp-install` refuses to proceed and prints exactly what it saw.

### Getting the driver: `--cmp-driver`

```bash
sudo forge --cmp-driver
```

Downloads NVIDIA 610.43.03 (from the ForgeMiner mirror on GitHub, else from NVIDIA), checks its SHA-256 and:
- **HiveOS:** installs it through HiveOS's own `nvidia-driver-update`. Reboot, then run `--cmp-install`.
- **Other Linux:** keeps it in `/var/cache/forge/` and prints the command to install it with the miner stopped.

If 610.43.03 is already installed, it says so and changes nothing. Left in a flight sheet, it only prints a hint and mines (installing a driver restarts the NVIDIA stack, so it is a console command).

### Recommended: put it in the flight sheet

The intended workflow is to leave `--cmp-install` at the end of the flight-sheet command line and forget about it. Forge decides per start whether anything needs doing:

1. **First run on a fresh rig.** Forge sees the card is throttled → builds and installs the helper for the running kernel → reboots (10-second cancel window) → HiveOS restarts forge after boot → the card is now unlocked → mining begins.
2. **Every subsequent restart.** Forge sees the helper is already installed → prints one line ("`CMP hardware unlock already in place ... Proceeding to mining.`") → drops straight into mining. No reinstall, no reboot loop.

On a mining start forge never stops mining because of the unlock:
- a rig **without CMP cards** (a flight sheet shared with other rigs) prints one line and mines;
- if the **driver is not 610.43.03** or the **kernel headers are missing**, it says what is missing and mines with the cards throttled;
- if the unlock was **already installed for this kernel and driver and a card still reads throttled**, it does not install again (no reboot loop) and mines; check with `sudo forge --cmp-verify`;
- if forge runs **without root**, it skips the unlock and mines.

In HiveOS *Extra config*:
```
--cmp-install
```

The configurator on **[forgeminer.org/#config](https://forgeminer.org/#config)** adds it with the "Unlock CMP" checkbox.

### Ad-hoc use from a terminal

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

### What each subcommand does

#### `--cmp-install`

1. Checks the environment (NVIDIA driver = `610.43.03`, kernel headers present for the running kernel). Refuses to proceed otherwise.
2. Detects CMP 40HX / 50HX / 70HX / 90HX on the PCI bus. Refuses if none are found. If CMP 30HX is also present, it is left alone — 30HX is never a target of this tool.
3. **Fast-path** — if the unlock is already active, prints one line and returns to normal mining. No reinstall.
4. Otherwise: extracts the embedded patch into a private temp directory (mode `0700`), takes NVIDIA's 610.43.03 kernel-module source from the cache (downloading and checking it the first time), backs up the currently-loaded NVIDIA driver, builds the unlock module for the running kernel, installs it, regenerates initramfs, cleans up the temp directory.
5. Prints a 10-second countdown, then reboots the rig via `systemctl reboot`. Ctrl+C during the countdown cancels the reboot.

After boot, the helper loads automatically via a `depmod.d` override. The next forge run sees the card unlocked.

#### `--cmp-install --no-reboot`

Same as above but skips the countdown and reboot. Forge exits with code **42** ("reboot required" per dpkg / needrestart convention). Reboot the rig yourself when convenient.

#### `--cmp-verify`

Reads the unlock status register of every detected CMP card and prints one line per card.

Possible per-card lines:
```
[OK] CMP 90HX @ 02:00.0  unlocked
[..] CMP 50HX @ 05:00.0  status not observable on TU102 - check the miner TUI hashrate for live unlock state
[!!] CMP 90HX @ 02:00.0  throttled (stock default)
[!!] CMP 50HX @ 05:00.0  status indeterminate - retry with the miner running
[!!] CMP 90HX @ 02:00.0  device status unreadable (needs root)
[i ] CMP 30HX detected - hardware unlock is not supported on this chip (known architectural limitation). Do not retry unlock tools against it; it can hang the rig.
```

**Important:** CMP 40HX and 50HX always print the `status not observable` line even when unlocked and mining at full speed — the NVIDIA driver walls off the relevant register on those PCI IDs, so there is no way to read the flag from userspace on those two SKUs. **The only live source of truth for CMP 40HX/50HX is the miner's per-card hashrate.** CMP 70HX and 90HX read correctly. `--cmp-verify` reads the cards, so it works the same whichever route unlocked them.

#### `--cmp-rollback`

Undoes the install: removes the helper modules and the `depmod.d` override, restores the previously-installed NVIDIA driver from `/root/forge-cmp-backup/`, regenerates initramfs, then reboots (10-second cancel window). After boot, the card returns to the throttled stock state.

Add `--no-reboot` to skip the reboot and exit with code 42.

### Exit codes

| Code | Meaning |
|---|---|
| 0 | Success — includes the fast-path case ("already unlocked, dropped into mining") |
| 1 | `--cmp-verify` found at least one card definitively throttled |
| 2 | Not running as root |
| 3 | Environment check failed (driver mismatch, or no kernel headers for the running kernel) |
| 4 | No CMP 40HX/50HX/70HX/90HX detected on the bus |
| 5 | Failed to extract the embedded patch, or to get NVIDIA's kernel-module source (no internet and nothing cached) |
| 6 | Build / install / rollback step returned an error; `--cmp-driver`: the driver could not be downloaded |
| 7 | `--cmp-driver`: HiveOS's driver update returned an error |
| 42 | Operation succeeded, reboot required (either `--no-reboot` was passed or auto-reboot failed) |

On a mining start (`--cmp-install` in the flight sheet) the failures above print their reason and forge mines anyway instead of exiting.

### What actually happens on disk

- Helper modules installed to `/lib/modules/$(uname -r)/updates/forge-cmp/`
- `depmod.d` override written to `/etc/depmod.d/forge-cmp.conf`
- Previously-installed NVIDIA driver backed up under `/root/forge-cmp-backup/<timestamp>/`
- `/root/forge-cmp-backup/latest.txt` points at the newest backup — this is what rollback restores from
- initramfs regenerated for the running kernel
- NVIDIA's kernel-module source kept in `/hive-drivers-pack/` (HiveOS) or `/var/cache/forge/` for the next install
- Temp build/extract directory (`/tmp/forge-cmp-<pid>-<rand>/`, mode `0700`) removed as soon as the operation ends

Nothing else on the system is touched.

### Verifying it worked

**Fastest check** — look at the per-card hashrate in the forge TUI (or the HiveOS worker page) against a mining calculator for that pool. If a CMP card looks stuck at a throttled-looking figure after a reboot, the helper did not load.

**Register check (CMP 70HX / 90HX only)** — `sudo forge --cmp-verify` should show `[OK] CMP 70HX @ ... unlocked` or `[OK] CMP 90HX @ ... unlocked`. On CMP 40HX/50HX this register is not readable from userspace, so the tool prints an informational line instead — see the note in the `--cmp-verify` section above.

**Persistence check** — after any subsequent reboot, `sudo modinfo -n nvidia` should still resolve to `/lib/modules/$(uname -r)/updates/forge-cmp/nvidia.ko`. The `depmod.d` override makes this survive reboots automatically.

### Rollback

To return the rig to stock:

```bash
sudo forge --cmp-rollback        # auto-reboot after 10-second countdown
# or
sudo forge --cmp-rollback --no-reboot
sudo reboot                      # when you're ready
```

After boot, the card is back at the throttled stock hashrate. The backup at `/root/forge-cmp-backup/` stays on disk so you can re-install later without needing the original assets.

To re-install after a rollback, just run `sudo forge --cmp-install` again.

### FAQ / troubleshooting

**`no CMP 40HX/50HX/70HX/90HX detected on this rig`**
`lspci -nn | grep -iE '10de:(1f0b|1e09|248a|220d)'` should list at least one card. If it doesn't, the rig has none of the four supported SKUs.

**`driver = ..., required 610.43.03`**
Run `sudo forge --cmp-driver`, reboot, then `sudo forge --cmp-install`.

**My GTX 10xx stopped mining after `--cmp-install`**
The 610.43.03 module build this route installs does not drive Pascal cards. Roll back with `sudo forge --cmp-rollback` and use [Route 1](#route-1----cmp-unlock-v2-recommended), which keeps the driver you have.

**`must run as root`**
Prefix the command with `sudo`. On HiveOS the `user` account has passwordless sudo by default.

**`--cmp-verify` prints `status not observable` for my 40HX/50HX but the card is definitely mining slow**
The status register on those two SKUs is always walled off by the driver, whether the card is unlocked or throttled — you can't tell from `--cmp-verify` alone. Compare the card's live hashrate against a mining calculator for that pool; if it's stuck at the throttled figure, run `sudo forge --cmp-install` and reboot.

**One card shows unlocked but another CMP card on the same rig still runs at the throttled hashrate**
The helper is one module that handles every detected CMP card on the rig; when it loads, all of them get the treatment. If one card is unlocked and another isn't, check `sudo modinfo -n nvidia` (should point at `updates/forge-cmp/`) and reboot again.

**After the reboot the flight-sheet miner starts but hashrate is still at the throttled figure**
The composite module didn't load — usually because a stale `nvidia.ko` from a manual DKMS build is winning the `depmod` race. Check `sudo modinfo -n nvidia` — it should end in `updates/forge-cmp/nvidia.ko`. If it points somewhere else, run `sudo forge --cmp-install` again (the installer will fail loudly if depmod still resolves to the wrong path).

**`CMP unlock was installed for this kernel and driver and a card still reads locked: not installing again.`**
Forge refuses to reinstall in a loop on a mining start. Check `sudo modinfo -n nvidia` as above, and run `sudo forge --cmp-install` from the console once you've fixed the cause.

---

## Both routes

**My CMP 30HX won't unlock / isn't listed as supported**
CMP 30HX (TU116) is a permanent hardware limitation — the mechanism this tool relies on does not exist on that chip, and no public unlock exists for it anywhere. This isn't a "not yet" or a bug — don't run third-party unlock tools against it either; it can hang the rig.

**CMP 170HX?**
Not covered by either route.

**Can I set persistence mode / OC / power limit as usual?**
Yes. All normal controls (`--cclk` / `--coff` / `--mclk` / `--moff` / `--plimit`, HiveOS `nvidia-oc`) work the same on the unlocked cards.

**Will this brick my card? Is anything written to the card's ROM / VBIOS?**
No. Nothing is flashed to the card. Both routes are fully reversible: `--cmp-unlock-v2-rollback` or `--cmp-rollback`, then a power cycle, returns the card to stock.

**Can I run it on a card I bought new / at retail?**
Yes. There's no "was this card modded before" state — the unlock works on any supported CMP SKU regardless of history.
