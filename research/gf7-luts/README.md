# GF7 LUT port research

**Status:** paused 2026-11-29 — no public GF7 firmware; owner confirms a
flash dump is out of scope.
**Target:** DMC-GF7 (Japanese domestic GF7/GF8 family)
**Goal:** port the GM1/GM5 real-time LUT patch to the GF7

---

## 1. Why GF7 first

The GF7 is a 2015, 16 MP Micro Four Thirds body with a Venus Engine and a
Photo Style UI from the same generation as the GM1/GM5/GX7. The user also owns
a GX7MK2 (GX80/GX85) and a ZS70, but the GF7 is the first target because its
UI and image pipeline are closest to the already-ported GM1/GM5 family.

The long-term family plan:

| Body | Relationship | Priority |
|---|---|---|
| DMC-GF7 | 2015 MFT, similar UI generation | **first** |
| DMC-GX7MK2 | Japanese GX80/GX85; different/newer platform | later |
| DMC-ZS70 | 1/2.3" compact, 30x zoom; different platform | later |

Do not assume one patch fits all three. Each body needs its own component
hashes, memory map, UI resources and update path.

---

## 2. Immediate blocker: no public GF7 firmware

Panasonic's official Micro Four Thirds firmware download list includes the
GM1, GM5, GF6, GX7, GX8, GX80/GX85 and others, but **not the GF7 or GF8**.
Owner reports say the GF7 stayed on firmware 1.0; there is no public 1.0
image either.

That means the normal GM1/GM5 starting point — download the official update,
decode it, compare, patch — does not exist for the GF7.

The first milestone is therefore **image acquisition**, not patching.

**Update 2026-11-29:** the owner confirms there is no GF7 update and that a
flash dump is beyond the available scope. This track is paused until a
service-readable image or a complete dump becomes available.

### Acquisition options

1. **Service USB read (preferred).**
   The GM1/GM5 work already uses the camera's service USB/PTP path to read
   memory and recover keys. Determine whether the GF7 exposes the same
   service mode and read commands. This is the safest route because it does
   not require opening the body.
2. **Hardware flash read.**
   Open the camera, identify the main NOR/SPI flash, and read it with a
   clip/programmer. This gives a complete image but requires disassembly and
   a verified backup before any write.
3. **Factory/service package.**
   A Panasonic service manual or factory firmware package for the GF7/GF8
   may contain the image. Treat any third-party package as untrusted until
   its hashes and format are verified.
4. **Do not use another model's firmware.**
   GM1/GM5/GF6 images are not GF7 images. Cross-flashing is not a porting
   shortcut and can brick the body.

### Acquisition checklist

- record the camera's `Version Disp` value (expected 1.0);
- record the main board part number and flash chip marking if the body is
  opened;
- capture the full flash image at least twice and compare hashes;
- keep the untouched image private and hash-pinned;
- identify the update container, component table, encryption/compression and
  signature/policy path before any patch attempt.

---

## 3. Porting stages

### Stage 0 — Acquire and identify

**Gate:** a complete, hash-verified GF7 image and a known component layout.

- Determine CPU architecture(s): main program, UI resources, secondary
  program, ARM/Wi-Fi components.
- Identify the update container and whether it matches the GM1/GM5
  `UPD`/five-round-AES family or a newer format.
- Locate the version string, model string and update-policy bytes.

### Stage 1 — Map the stock image pipeline

**Gate:** a confirmed 3D LUT/table stage in the GF7 image processor.

- Find the Photo Style pipeline and the native color/contrast tables.
- Determine whether the GF7 uses a 9x9x9 6-bit table like the GM1/GM5, a
  different table, or no table at all.
- If there is no table stage, a software pixel filter is not a viable port;
  stop and document that result.

### Stage 2 — Minimal fixed LUT

**Gate:** a fixed test LUT changes the JPEG/video output.

- Add one fixed table and select it through a stock Photo Style or a hidden
  test path.
- Verify native preview/capture, not just a stored file.
- This is the core feasibility proof; UI and import come later.

### Stage 3 — SD import and storage

**Gate:** a `.CUB`/`.VLT` file from the card root imports and survives a
power cycle.

- Reuse the GM1/GM5 parser/converter where the table format matches.
- Find the GF7 image-memory manager and a safe 128 KiB/2 MiB allocation.
- Find or create two saved-bank regions; keep them outside the update prefix.
- Verify no collision with recording buffers.

### Stage 4 — UI and native integration

**Gate:** LUT Library menu, list, touch, Back and Standard confirmation work.

- Reuse the GM1/GM5 list/touch patterns only after locating the GF7
  equivalents.
- Adapt the UI resource/texture IDs; do not assume GM1/GM5 addresses.
- Add Photo Style/Quick Menu entry points if the GF7 UI supports them.

### Stage 5 — Updater and packaging

**Gate:** a reproducible GF7 package with stock restore.

- Add a GF7 model profile to `apps/lumix_updater/models.py`: official hashes,
  component destinations/sizes, policy/key locations, profile revisions.
- Add a guarded recipe under `recipes/`.
- Add package builder, preservation checks, round-trip decode and hash tests.
- Keep the GF7 image and body-specific data out of Git.

### Stage 6 — Camera test and recovery

**Gate:** stock restore and a repeatable install on the owner's body.

- Establish a recovery path before the first modified flash.
- Test stock first, then fixed LUT, then import, then video, then power-cycle.
- Record exact package hashes and camera results in `update-log.md`.

---

## 4. What can be reused from GM1/GM5

Potentially reusable:

- the LUT file parser and 9x9x9/6-bit conversion, if the GF7 table matches;
- the SD root import and bank storage design;
- the LUT Library list/touch/Back interaction pattern;
- the opacity/strength record and cached-table blend, if the GF7 pipeline
  supports it;
- the updater's component/recipe/signing workflow, once the GF7 geometry is
  known.

Not reusable as-is:

- absolute addresses, trampolines and memory pools;
- UI resource IDs and text/glyph tables;
- update keys, policy bytes and component hashes;
- recording-buffer assumptions;
- any GM1/GM5 package or recipe.

---

## 5. Open questions

1. Does the GF7 expose the same service USB/PTP read path as the GM1/GM5?
2. What is the GF7 main CPU/architecture, and how many update components does
   it have?
3. Does the GF7 image processor have a 3D LUT/table stage?
4. Is the GF7 update container the GM1/GM5 format or a newer signed format?
5. Can the GF7 run an unsigned/service update, or is a hardware write
   required?
6. What is the GF7 flash size and saved-bank layout?
7. Are GF7 and GF8 firmware images identical or model-specific?
8. Does the GF7 UI share the GM1/GM5 Photo Style/list code closely enough to
   transplant the LUT Library?

---

## 6. Next actions

1. Read the GF7 `Version Disp` and record the body/board details.
2. Research the GF7 service manual and service USB entry.
3. Attempt a read-only service USB dump; if unavailable, plan a hardware
   flash read.
4. Once an image exists, decode the container and compare its strings and
   component layout with GM1/GM5.
5. Only then decide whether the LUT patch is feasible.

No camera write or firmware modification is part of this stage.
