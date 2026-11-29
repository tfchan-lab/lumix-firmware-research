# ZS70 / TZ90 LUT port research

**Status:** official firmware acquired, container parsed, crypto key unresolved
**Target:** DC-ZS70 (US) / DC-TZ90, TZ91, TZ92, TZ93 (regional variants)
**Goal:** assess whether the GM1/GM5 real-time LUT patch can be ported

---

## 1. Why ZS70 is a better target than GF7

Unlike the GF7, the ZS70/TZ90 family has a **public official firmware
update**:

| Item | Value |
|---|---|
| Model family | DC-TZ90 / TZ91 / TZ92 / TZ93 / ZS70 |
| Official version | 1.3 (2021-06-23) |
| Update package | `ZS70_V13.zip` (80,390,719 bytes) |
| Extracted binary | `ZS70_V13.bin` (80,645,120 bytes) |
| Binary SHA-256 | `a5fd60bdea7f56742dde71ffb8b2791c142e84a1b720aa3908f5ddc2b7bfb9de` |
| Internal model string | `DC2702` |

The zip is a license-gated Panasonic download. The local copy is kept under
`work/zs70-firmware/` and is not committed.

This is already far ahead of the GF7: we have an image to decode and compare.

---

## 2. Container: same UPD family as GM1/GM5

The ZS70 binary uses the same outer layout observed on the GM1/GM5:

- `UPD\0` magic;
- duplicated 64-byte header at `0x000` and `0x2A0`;
- inner `panasonic` vendor marker at `0x200`;
- body-length field at `0x3C` and outer CRC32 at `0x40` both match;
- component directory at `0x2EC`, 23 entries of `0x5C` bytes;
- component payloads start at `0x600` and are contiguous.

This means the existing container inspection logic can be extended to the
ZS70 with a model-name exception. It does **not** mean the CPU, encryption
key or image pipeline are the same.

### Observed components

| # | Name | Size | Destination |
|---:|---|---:|---:|
| 0 | `loader1` | 0x1000 | 0x0 |
| 1 | `loader2` | 0x8000 | 0x1000 |
| 2 | `loader3` | 0xa000 | 0x9000 |
| 3 | `program` | 0x8e0000 | 0x80000 |
| 4 | `storage` | 0x0 | 0xa80000 |
| 5 | `postboot1` | 0x400000 | 0xa80000 |
| 6 | `postboot2` | 0x600000 | 0xe80000 |
| 7 | `postboot3` | 0x20000 | 0x1480000 |
| 8 | `postboot4` | 0x20000 | 0x14a0000 |
| 9 | `postboot5` | 0x1c0000 | 0x14c0000 |
| 10 | `eep_ow_a` | 0x4800 | 0x1680000 |
| 11 | `eep_ow_b` | 0x4800 | 0x16a0000 |
| 12 | `eep_adjfix` | 0xc000 | 0x16c0000 |
| 13 | `music` | 0x360000 | 0x1720000 |
| 14 | `osdover` | 0x800000 | 0x1a80000 |
| 15 | `osddata` | 0x900000 | 0x2280000 |
| 16 | `koutei_kao` | 0x1c000 | 0x2d00000 |
| 17 | `avchd_info` | 0x4000 | 0x2d20000 |
| 18 | `eep_net_a` | 0x20000 | 0x2d40000 |
| 19 | `eep_net_b` | 0x20000 | 0x2d60000 |
| 20 | `beauty` | 0x300000 | 0x2dc0000 |
| 21 | `usbcharge` | 0x20000 | 0x30c0000 |
| 22 | `focus_selec` | 0x2000000 | 0x30e0000 |

Flags `0x3` components are high-entropy encrypted payloads. `avchd_info` and
`eep_net_a/b` (flags `0x2`) are zero/0xff placeholders; `storage` is empty.

The ZS70 image is much larger and more complex than the GM1 (23 components,
80.6 MB vs 31.9 MB), with a large `program`, five `postboot` images, separate
`osdover`/`osddata` UI resources, `beauty`, and a 32 MB `focus_selec` block.
This is not a simple GM1 address port.

---

## 3. Crypto blocker

The components use the same five-round AES-128-CBC family observed on the
GM1/GM5, but the **ZS70 key is not the GM1, GM5 or GH2 key**. Decrypting
`loader1`, `program` and the other components with those keys does not match
the directory SHA-256 fields.

The key is therefore model-specific or generation-specific. It is not
present as plaintext in the official update.

Relevant precedent: the GX9 work recovered a raw 16-byte key at image offset
`0x8d0284` and decoded all nonempty GX9 components with the same five-round
AES codec. The ZS70 may have a similar plaintext bootloader/key location, but
none has been found yet.

**There is no patch or architecture analysis until the key is recovered.**

### Key-recovery options

1. **Service USB / PTP read** on the ZS70, if the service mode exposes the
   bootloader or key page.
2. **Hardware flash read** of the main NOR, if a safe non-destructive clip
   can be used.
3. **GX9-style key scan** over any plaintext boot/loader region in the update
   or a service dump.
4. Public/pinned key research for the DC-TZ90 family, if one exists and can
   be independently verified against all component hashes.

Do not guess keys or modify the update until every component hash verifies.

---

## 4. Porting implications

Even after decryption, the ZS70 is a separate platform:

- `program` is 9.3 MB, similar in scale to the GM1 main program, but the
  CPU/architecture is not established.
- `postboot1-5` suggest a second-stage OS or DSP firmware; `osdover` and
  `osddata` are large UI resource images.
- The 1/2.3" compact pipeline may not expose a 3D LUT/table stage at all.
- The UI is a later compact UI, not the GM1/GM5 Photo Style list; the LUT
  Library/list/touch design may not transplant directly.
- The update is a signed/verified consumer package; a modified image and a
  recovery path are both unproven.

The first real feasibility gate is still the same: **find a 3D LUT/table
stage in the color pipeline**. Without it, a software pixel filter is not a
viable port.

---

## 5. Next steps

1. Recover the ZS70 key (service read, hardware read, or verified key source).
2. Decrypt all 23 components; require every directory SHA-256 to match.
3. Identify CPU architecture(s) and map `program`, `postboot1-5`, `osdover`
   and `osddata`.
4. Search the decrypted image for Photo Style, color tables, LUT/VLT/CUB
   strings, SD import, and image-memory managers.
5. Confirm whether a 3D LUT/table stage exists. If not, stop.
6. Only then plan the minimal fixed-LUT patch, import/storage, UI and updater
   profile.

No camera write or firmware modification is part of this stage.

---

## 6. References

- Panasonic firmware page:
  <https://av.jpn.support.panasonic.com/support/global/cs/dsc/download/TZ90_TZ91_TZ92_TZ93_ZS70/index.html>
- GM1 port: [../../docs/gm1-luts.md](../../docs/gm1-luts.md)
- GM5 port: [../../docs/gm5-luts.md](../../docs/gm5-luts.md)
- GX9 key recovery precedent: [../../docs/gx9-firmware-decryption.md](../../docs/gx9-firmware-decryption.md)
- GF7 blocked track: [../gf7-luts/README.md](../gf7-luts/README.md)
