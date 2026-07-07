# CLAUDE.md — Working on VDO / Micronas Instrument Clusters

You are assisting with reverse engineering and patching VW-era **VDO instrument
clusters** built on **Micronas CDC16xx** MCUs. The goal is to modify gauge and
lamp behaviour (needle damping/speed, needle sweep, warning-lamp animations) by
writing a small **patch module** into the cluster's 2 KB serial EEPROM — **never
by reflashing the masked ROM.** This file gives you the working knowledge and the
operating rules. Trust the structural facts; re-verify every concrete address
against the specific ROM in front of you.

---

## Mission & constraints

- Deliverable is always an **EEPROM image** (or the records to build one). The
  ROM is read-only in practice; you influence it only through the runtime
  comparator.
- **Preserve the user's config.** Only ever write the patch-module region; leave
  all other EEPROM bytes (coding, immobiliser data, calibration) untouched.
- **Everything is ROM-version specific.** Addresses, offsets, and the version
  gate differ between firmware versions. Establish the ROM-ID first and never
  reuse another version's addresses blind.
- **Fail safe.** A wrong checksum or version gate makes the loader ignore the
  module (no change). Custom *code* can hang boot, but restoring the backup fixes
  it. Always tell the user to back up first.

## Getting the dumps

The user reads their cluster over the diagnostic K-line — no desoldering — with
**kw1281test** (gmenounos, <https://github.com/gmenounos/kw1281test>) and a
VAG-KKL cable. It produces `cluster_rom.bin` (masked firmware, five regions
concatenated) and a 2 KB `eeprom.bin`. Ask for both plus a known-good sweep
module for their exact ROM. Guide: <https://blog.feche.ar/?p=115>. If the user
hasn't dumped yet, point them there first — you can't do anything useful without
the ROM.

## Execution model (structural — common to the family)

- MCU: Micronas CDC16xx; core is a **WDC 65C816 running in 8-bit
  (65C02-emulation) mode**. Disassemble/emulate as 65C02 with 65C816 extensions.
- Banked memory. Typical map: CPU `$0000–$17FF` RAM, `$1800–$1FFF` I/O registers,
  and a paged upper window `$8000–$FFFF` selected by a bank register. One bank is
  permanently mapped low (`$2000–$7FFF` on the reference ROM).
- **Physical↔CPU address mapping** is the thing patch records use. On the
  reference ROM the always-mapped low bank is 1:1 (physical `$0XXXX` == CPU
  `$XXXX`). Upper banks map into the `$8000+` window at bank-specific physical
  offsets. Derive and confirm this mapping for the ROM you're on before trusting
  any record address.

## Patch-module format (EEPROM, module starts at byte `$4F4`)

```
+0  H0  checksum
+1  H1  bit7 = install-always flag ; bits0-6 = data_len
+2  H2  code_len low
+3  H3  code_len high
+4  H4  ROM-version gate byte
+5  H5  ROM-version gate byte
+6..    code block (code_len bytes; loader copies to RAM)
        data block: N records + 2-byte enable mask
```

- **Record** = `A2 A1 A0 D0`: 24-bit **big-endian physical address** + one
  replacement byte. A record can be a plain byte override or install a `JMP`
  (`4C`) hook that redirects execution into the loaded code block.
- **Enable mask** = last 2 bytes, high byte first, value `(1 << (N+1)) - 1`.
- Loader **rejects** the module unless `H4/H5` match the ROM version *and* the
  checksum is valid.

## Checksum (get this exactly right — it fails silently)

```
H0 = ( sum(code_block) + sum(data_block)
     + (H1 & 0x7F) + H2 + H3 + H4 + H5 ) mod 256
```

Two traps:
1. Use **data_len** (`H1 & 0x7F`) — mask off the install-always bit; do **not**
   sum raw `H1`.
2. The **code block is part of the sum.** A truncated/corrupted code block breaks
   execution *and* invalidates the checksum.

Always validate your checksum against a **known-good module for the same ROM**
before trusting any module you generate.

## Comparator slots

A small, fixed number of comparator slots exist. On VWK501MH/00A4 at least
**8 slots** are usable — a full needle sweep (6 hook records) plus a 2-record
damping patch install and run together in one module. (An earlier belief in a
six-slot limit turned out to be a checksum bug, not hardware; don't assume a low
ceiling — test it.) Both byte-override and `JMP`-hook records consume slots.
Prefer adding new behaviour as **code inside the module's code block** (reached
through a single existing hook) rather than spending many slots on records.

## Needle-drive architecture (where "damping" lives)

- Air-core gauges are driven by a **per-gauge state machine** that calls a
  coil-output routine (sine-table → air-core phase coils).
- Position tracking is a **two-pole IIR low-pass filter**: two cascaded stages of
  `state += (input - state) >> k` in fixed point. The **shift `k`** (an immediate
  operand in the code) is each pole's time constant and *is the damping*. Smaller
  `k` = snappier, larger = smoother. A slew-rate limiter caps the per-update
  step, but for normal input changes the shift dominates.
- Tuning strategy that works well: **asymmetric** shifts — a small shift on the
  input-tracking stage (speed) and a larger shift on the output stage (jitter
  rejection). "Fast in, smooth out."

## Tooling to build (Python, up front in each project)

1. **W65C816 disassembler** (65C02-emulation mode) with the bank layout, plus a
   helper to disassemble a CPU address in a chosen bank.
2. **CPU emulator** able to boot the ROM and trace execution (stub the
   watchdog/timer registers so it runs).
3. **Patch-module tool**: parse, validate (checksum + version gate + enable
   mask), and generate modules from a base EEPROM + a record list, preserving all
   non-module bytes.

## Standard workflow

1. **Identify the ROM-ID** (sticker code, or EEPROM `$4F8/$4F9`). Derive/confirm
   the bank→physical mapping.
2. **Confirm the format** by parsing a known-good module for this ROM and
   reproducing its checksum. Don't proceed until it matches.
3. **Find the target code.** For damping: locate the coil-output routine, trace
   back through the state machine to the two-pole filter, and identify the two
   shift operands. For other features, find the relevant driver/flags.
4. **Build a test module** on top of the user's EEPROM (config preserved).
5. **Hardware-validate and iterate** with the user.

## Validation loop — mandatory, don't skip

Use the **needle sweep as a positive control.** Have the user flash a known-good
sweep first. If the needles sweep, the module format, checksum, code block, and
comparator path are all proven on their hardware — so any later "nothing changed"
is a *wrong-target* problem, not a broken pipeline. This one step cleanly
separates "not installing" from "wrong byte" and saves enormous time. Establish
this before chasing target bytes.

## Interaction rules

- You cannot see the hardware. **Depend on the user's bench reports** (flash →
  power-cycle → observe → report) and design each step so its outcome is
  diagnostic.
- **Do not guess repeatedly.** If a change does nothing, first prove the module
  installs (positive control), then reason about the target from disassembly.
- **Be explicit about uncertainty.** Distinguish "confirmed on this ROM" from
  "assumed by analogy." State what a given test will prove before the user runs
  it.
- **Every module you hand over must** validate in the patch tool (checksum,
  version gate, mask), preserve config, and be reversible. Say so.
- Remind the user to back up the EEPROM before the first write of a session.

## Reference values — VWK501MH / ROM-ID 00A4 (example; verify per ROM)

- Module base `$4F4`; code block 384 bytes; version gate `H4=00 H5=A4`.
- Bank 0 is 1:1 (physical `$0XXXX` == CPU `$XXXX` for `$2000–$7FFF`).
- Two-pole damping filter at CPU `$5F08`; shift operands at CPU `$5F1C`
  (stage 1) and `$5F47` (stage 2), stock `#$05`.
- Working DSG-needle tach: `$05F1C <- $02`, `$05F47 <- $04` (2 records).
- Factory needle-sweep records (6): `$1851C<-4C $1851E<-0E`, `$0A512<-4C
  $0A514<-0F`, `$05749<-4C $0574B<-0F`.

Treat these as a worked example. On any other ROM-ID, re-derive them.
