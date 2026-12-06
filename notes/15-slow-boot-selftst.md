# 15 — Slow boot root cause: stray SELFTST.ZD2

Date: 2026-12-06

## Symptom

After a firmware reflash, boot took ~5 minutes: ZOOM logo → "G3Xn 2.2.0-" →
stall → then GUI appears and everything functions normally. Reproduced with USB
disconnected, so it was purely pedal-side.

## Root cause

`SELFTST.ZD2` — the 1000-byte scratch file the web self-test writes — was left
on the pedal. It contains a test pattern, **not a valid effect**. The G3Xn's
boot-time effect-file scan stalls for minutes on a malformed/foreign `.ZD2`,
then gives up and continues.

Deleting `SELFTST.ZD2` from the List UI → **immediate boot**.

## Why it happened

1. The self-test probes open-write on `SELFTST.ZD2` first. If open-write
   succeeds, a file exists on the pedal until the cleanup step deletes it.
2. If the browser tab is closed, the page is reloaded, or the pedal is
   power-cycled *between* the write and the cleanup, the scratch file is
   stranded.
3. The cleanup step's `fileExists` check depends on the `60 25` status reply;
   a missed reply makes cleanup silently skip.
4. Because the file is a `.ZD2`, the pedal's boot scanner tries to load it as
   an effect — and stalls.

## Why the reflash didn't help

Firmware and user-data are on separate partitions. A firmware update never
touches user files, so `SELFTST.ZD2` survived and kept stalling every boot.

## Lessons / rules

- **Never leave a non-effect file with a `.ZD2` extension on the pedal.**
  A malformed `.ZD2` stalls boot for minutes.
- After any self-test: verify cleanup actually removed `SELFTST.*`, then
  power-cycle the pedal to confirm fast boot. If boot is slow, delete
  `SELFTST.*` via the List UI.
- Slow boot is not always hardware or firmware — check for stray/corrupt
  effect files first.

## Delete path (verified live)

Deleting a **not-installed** `.ZD2` via the List UI works:
`60 24 <name cstr>` (mungewell `file_delete`) removes it. Delete is only
rejected (`60 03 00 00 00 00 0`) for effects still installed in `FLST_SEQ`
(those must be uninstalled from the sequence first). The UI's `isProtected()`
guards `.ZT2` / `FLST_SEQ` / `.ZIR` / `.ZIC` / `.ZDL`; `.ZD2` is deletable.