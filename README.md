# DSG needle and sweep for VWK501MH VDO clusters

**This is for VWK501MH clusters (ROM 00A4).** The RPM needle on VW MK4-era VDO
clusters is heavily damped from the factory, so it lags the engine and drifts up
to the revs. This makes it snap to the revs and settle, the "DSG needle" look.
It's written into the cluster's EEPROM. The ROM is never touched, so nothing is
permanent, you can always put your backup back.

Made for cluster **1J0920826A**, software **VWK501MH**, ROM ID **00A4** (sticker
says **01.00**). Different clusters use different addresses, so this exact patch
only fits VWK501MH. The same idea works on others though (see below), and feche
has already published DSG-needle and sweep patches for several, including the
low-line **VWK501LL**. This is the MH version of that.

## How this was made

I don't know assembly or low-level programming. I couldn't read a single byte of
this ROM on my own. It was all done with Claude (Anthropic's AI). I gave it a
dump of the cluster and told it what I wanted the needle to do. Claude wrote the
tools to pull the firmware apart, worked out how the cluster stores the needle
damping, and built the patch. My part was flashing each version and telling it
what the needle actually did, back and forth, until it worked.

So if you're not a programmer, that's fine. Neither am I. Read your ROM out and
Claude can do the hard part.

## Which path is for you

- **You have the 00A4 cluster** and just want the fix: use the ready-made patch.
  Follow **[IMPLEMENTATION.md](IMPLEMENTATION.md)**, you paste a block of hex into
  your EEPROM with a hex editor. No programming. There are two versions to pick
  from: DSG needle only, or DSG needle plus a startup needle sweep.
- **You have a different cluster/ROM:** make your own. The addresses are
  different on every version, but the method is the same. Read your ROM out, then
  give it to Claude with **[CLAUDE.md](CLAUDE.md)** and ask it to find your needle
  damping and build a patch.

Not sure which you have? Check the sticker (`01.00` = 00A4), or look at bytes
`4F8`/`4F9` in your EEPROM dump (`00 A4` = 00A4).

## Step 1: read your cluster

Both paths start here. You dump the ROM and EEPROM over the diagnostic port with
a cheap VAG-KKL cable and a free tool. No opening the cluster, no soldering.

- Tool (kw1281test): https://github.com/gmenounos/kw1281test/releases
- Guide: https://blog.feche.ar/?p=115

It takes a couple of hours. You end up with `cluster_rom.bin` (the ROM) and
`eeprom.bin` (the thing you patch).

## Step 2: back up, then flash

Before writing anything, save a copy of your original `eeprom.bin`. If something
goes wrong, write that copy back and you're stock again.

Then either paste the ready-made patch ([IMPLEMENTATION.md](IMPLEMENTATION.md))
or flash the one Claude built for you. Power up and check the needle.

## Thanks

- kw1281test by gmenounos: https://github.com/gmenounos/kw1281test
- graeme86 (sweep patches): https://www.graeme86.com/
- feche (dump and patch guides): https://blog.feche.ar/
- Reverse engineered with Claude (Anthropic)
