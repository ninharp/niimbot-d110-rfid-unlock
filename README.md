# NIIMBOT D110 — Permanent RFID / Consumable-Lock Removal (firmware 13.15)

> Right-to-repair notes for **my own** D110 label printer. One-byte firmware patch
> that lets the printer use third-party / refilled labels that carry no RFID tag,
> instead of refusing with **Error 20**.
>
> No vendor firmware binary is redistributed here — only the offsets and bytes you
> need to patch your own dump. Do this only on hardware you own.

---

## TL;DR

| | |
|---|---|
| **Device** | NIIMBOT D110 (thermal label printer) |
| **MCU** | YiCHiP **YC3121** (ARM Cortex-M, Thumb) |
| **Firmware** | `D110_13.15.bin`, 96792 bytes, load base `0x0101_0000` |
| **Symptom** | "Error 20" after the first print on a tag-less / refilled label |
| **Root cause** | Error 20 = `printError` code `0x14` = **WriteRfidFail** |
| **Fix** | 1 byte at **file offset `0x73E`**: `0x14` → `0x00` |
| **Result** | Prints repeatedly with no RFID tag present. Verified on-device. |

Patched image: same 96792 bytes, exactly one byte changed.
`crc32 0x17081242 → 0xBC8F8E71`.

---

## Background

NIIMBOT printers read an RFID/NFC tag embedded in each genuine label roll. The tag
stores the remaining-label count; the printer **writes** the decremented count back
after each job. Third-party and refilled rolls have no tag, so after a print or two
the printer tries to write the counter, fails, and latches **Error 20**. From then on
it refuses to print until a genuine tagged roll is inserted.

The goal was simply: make my own printer stop refusing tag-less media, so I can use
it with cheap compatible labels and my own offline app (ninLabel).

Two things had to be found:

1. **What exactly is "Error 20"** — which protocol byte signals it.
2. **Where in the firmware** that byte is produced, so it can be neutralised.

---

## Step 1 — Identify Error 20 over BLE (live measurement)

The printer speaks a simple framed protocol over BLE (and UART):

```
55 55 <cmd> <len> <data...> <xor> AA AA
```

Relevant request/response pairs:

| Request | Meaning | Reply |
|---|---|---|
| `0xA3` | print status | `0xB3` (OK) **or** `0xDB` (printError) |
| `0xDB` | print error | 1-byte error code payload |

A before/after capture (tag-less roll, trigger a print until it latched) showed the
printer answering the `0xA3` status poll with:

```
0xDB  payload = 0x14
```

So **Error 20 (decimal) = printError code 0x14 = WriteRfidFail**. The earlier guess
that the code lived in the `0xB3` reply was wrong — `0xB3` is only `00 00 00 00`. The
error is carried by `0xDB`.

> A UART debug console exists on header **J3** (57600 baud, `D`=GND, `T`=printer TX,
> `R`=printer RX) but its command mode is gated behind a frame state machine and did
> not reliably expose the error path, so BLE was used for the live diff.

## Step 2 — Find where 0x14 is produced (static RE)

The firmware is an unencrypted ~96 KB image. Loaded at base `0x0101_0000`, so
`file_offset = virtual_address − 0x0101_0000`.

A priority decoder at **`FUN_010106B4` (`0x0101_06B4`)** reads a 32-bit error word and
maps each set bit to a code. Bit 19 (`0x8_0000`) maps to return value `0x14`:

```asm
; around 0x0101_073A  (file offset 0x73A..)
...
0f 20        movs r0, #0x0f
70 47        bx   lr
09 03        lsls r1, r1, #0xc      ; test bit 19 of the error word
fc d5        bpl  <skip>            ; if not set, skip
14 20        movs r0, #0x14         ; <-- Error 20 = WriteRfidFail
70 47        bx   lr
```

This reader feeds the `0xA3` status handler (~`0x0101_C67A`): if the decoded code is
`0`, it answers `0xB3` (OK); otherwise it answers `0xDB` + code.

**This reader is the choke point.** Earlier attempts patched the *setters* (the code
that raised bit 19) at offsets `0x1686` / `0x1A2E`; those flashes made no difference —
other paths still set the bit. Neutralising the *reader* is what works.

### The patch

At **file offset `0x73E`** change the operand of `movs r0, #0x14`:

```
offset 0x736:  0f 20 70 47 09 03 fc d5 [14] 20 70 47
                                          ^^
                                     change 14 -> 00
```

Result: `movs r0, #0x00`. The WriteRfidFail bit now decodes to "no error", so the
`0xA3` handler always answers `0xB3` OK and never latches Error 20.

Reproduce (on your own dump):

```bash
# verify the context first
xxd -s 0x736 -l 12 D110_13.15.bin
# expect: 0f20 7047 0903 fcd5 1420 7047

# patch the single byte
printf '\x00' | dd of=D110_13.15_patchA.bin bs=1 seek=$((0x73e)) conv=notrunc
```

Only one byte differs between original and patched image.

---

## Step 3 — Flash over BLE (OTA)

NIIMBOT's OTA is headerless and version-gated. Sketch of the sequence:

1. `0xF5 [major,minor]` — announce a version **higher** than installed (e.g. 13.16 to
   beat 13.15) → reply `0xF6 == 01`.
2. `0x90` — ready.
3. `0x91 crc32(image)` — declare image CRC.
4. `0x9B` — send the image in 200-byte chunks.
5. `0x9C` → `0x9D == 01` — validate.
6. `0x92` → `0x9E == 01` — apply.

`0x9E == 01` = success. The printer reboots into the patched firmware.

> On this Mac, BLE must run from a terminal that already holds the Bluetooth
> permission (a detached tmux session launched from iTerm); the sandboxed tool shell
> aborts with exit 134.

---

## Verification

- Before: tag-less roll → exactly one print, then **Error 20** every boot.
- After flashing `D110_13.15_patchA.bin` (`0x9E == 01`): prints **repeatedly** with no
  RFID tag present. Confirmed on the physical printer.

---

## Adapting to other firmware versions

The byte value and mechanism are stable; the offset will differ. On your own dump:

1. Find the priority decoder that returns small integer error codes (`movs r0, #N` /
   `bx lr` sequences guarded by bit tests on a shared error word).
2. Locate the arm that returns `0x14` (`movs r0, #0x14`).
3. Change its immediate to `0x00`.
4. Re-flash via the OTA sequence above, announcing a higher version number.

---

## Related

- `ninlabel` — my offline Flutter app for the D110 (Android + Web), protocol modelled
  after niimbluelib.
- Flipper tooling exists for resetting the NTAG213 roll counter (page 5/6) on genuine
  rolls; the firmware patch above removes the need for any tag entirely.

---

*Legal: performed on hardware I own, for interoperability / right-to-repair. No vendor
firmware is redistributed in this document.*
