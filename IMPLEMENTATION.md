# Installing the patch (00A4 cluster)

This is the easy way. You paste a block of hex into your EEPROM dump and write it
back. Same as installing a feche or graeme sweep.

**These blocks are only for the VWK501MH / 00A4 cluster.** Check the sticker says
`01.00`, or that bytes at offset `4F8`/`4F9` in your EEPROM read `00 A4`. If not,
don't use this, it won't fit your ROM. See the README for the make-your-own route.

## You need

- Your cluster's EEPROM dump (`eeprom.bin`), 2048 bytes. See the README for how
  to read it out.
- A hex editor. HxD on Windows is free and works fine.
- A way to write the EEPROM back to the cluster.

## Steps

1. Make a backup copy of `eeprom.bin` and keep it somewhere safe.
2. Open `eeprom.bin` in the hex editor.
3. Jump to offset `4F4`. In HxD that's Ctrl+G, and set it to **hex**.
4. Starting at `4F4`, type over the bytes with one of the blocks below.
   **Overwrite, don't insert.** The file has to stay exactly 2048 bytes.
5. Save.
6. Write the file back to the cluster.
7. Power it up.

## Pick one

### Version 1 — DSG needle only

Just the faster tach. Paste at offset `4F4` (400 bytes):

```
87 0A 80 01 00 A4 00 00 00 00 00 00 00 00 00 00
00 0A A4 02 85 02 0A 0A 65 02 84 02 4C 24 85 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 F0 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 AD 36 08 29 07 C9 05 90 02 A9 04 0A 4C 18
A5 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 5A AC B8 0C A5
8A C9 0E F0 06 9C F8 0F 4C F3 0F AD F7 0F F0 09
E0 0E D0 F4 9C F7 0F 80 EF AD F8 0F D0 19 C0 03
B0 E6 E0 06 F0 0A E0 08 F0 0D E0 1E F0 09 80 5F
A2 25 8E 2D 0B A2 1E A9 01 8D F8 0F C0 03 90 18
C0 0E B0 14 A9 CF 8D 6E 02 A9 F1 8D 70 02 A9 0F
8D 71 02 8D 6F 02 80 10 C0 1B B0 33 9C 6E 02 9C
6F 02 9C 70 02 9C 71 02 AD B0 16 8D 72 02 AD B1
16 9C 73 02 AD 20 17 8D 6C 02 AD 21 17 8D 6D 02
A9 02 14 81 A9 20 1C 2C 0B 7A 68 A9 5D 48 5A 7A
7C 5F 56 01 00 00 00 5F 1C 02 00 5F 47 04 00 07
```

### Version 2 — DSG needle + startup sweep

Same faster tach, plus a needle sweep. Paste at offset `4F4` (424 bytes):

```
A0 22 80 01 00 A4 00 00 00 00 00 00 00 00 00 00
00 0A A4 02 85 02 0A 0A 65 02 84 02 4C 24 85 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 F0 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 AD 36 08 29 07 C9 05 90 02 A9 04 0A 4C 18
A5 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 5A AC B8 0C A5
8A C9 0E F0 06 9C F8 0F 4C F3 0F AD F7 0F F0 09
E0 0E D0 F4 9C F7 0F 80 EF AD F8 0F D0 19 C0 03
B0 E6 E0 06 F0 0A E0 08 F0 0D E0 1E F0 09 80 5F
A2 25 8E 2D 0B A2 1E A9 01 8D F8 0F C0 03 90 18
C0 0E B0 14 A9 CF 8D 6E 02 A9 F1 8D 70 02 A9 0F
8D 71 02 8D 6F 02 80 10 C0 1B B0 33 9C 6E 02 9C
6F 02 9C 70 02 9C 71 02 AD B0 16 8D 72 02 AD B1
16 9C 73 02 AD 20 17 8D 6C 02 AD 21 17 8D 6D 02
A9 02 14 81 A9 20 1C 2C 0B 7A 68 A9 5D 48 5A 7A
7C 5F 56 01 00 00 01 85 1C 4C 01 85 1E 0E 00 A5
12 4C 00 A5 14 0F 00 57 49 4C 00 57 4B 0F 00 5F
1C 02 00 5F 47 04 01 FF
```

The sweep plays about 30 seconds **after you switch off and pull the key** (the
needles dip down and sweep across, then rest). It does not play at power-on, so
don't worry if you see nothing when you first turn the key.

## Want it softer or sharper (optional)

Two bytes set the needle feel, plus one checksum byte that has to match or the
cluster ignores the patch. The offsets depend on which version you pasted. After
pasting, change these three bytes:

**Version 1 (needle only):**

| feel | byte at `67D` | byte at `681` | byte at `4F4` |
|------|:---:|:---:|:---:|
| sharper | `01` | `04` | `86` |
| **default** | `02` | `04` | `87` |
| calmer | `03` | `05` | `89` |

**Version 2 (with sweep):**

| feel | byte at `695` | byte at `699` | byte at `4F4` |
|------|:---:|:---:|:---:|
| sharper | `01` | `04` | `9F` |
| **default** | `02` | `04` | `A0` |
| calmer | `03` | `05` | `A2` |

First byte is speed (lower is faster). Second is smoothing (higher is calmer).
The `4F4` byte is the checksum for that combo. Set all three, save, flash.

## If it doesn't work

- A wrong patch just gets ignored, so the worst case is nothing changes. Check
  you started at offset `4F4` and the file is still 2048 bytes.
- To go back to stock, write your backup EEPROM.
