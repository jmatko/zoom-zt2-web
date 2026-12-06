# Protocol Verification — Upload/Download Saga (2026-12-06)

## Executive Summary

Successfully uploaded `XXTRVL.ZD2` (7347 B) to Zoom G3Xn pedal via Web MIDI protocol and verified byte-for-byte integrity. The upload sequence required fixing a read-back timing issue where open-read would reject immediately after close+terminate. Final solution: settle 300 ms → terminate → open-read with retry logic. Upload passed verification on attempt 2.

**Result:** `verify: PASS` — file uploaded, read back, and CRC32 checksum verified.

---

## The Complete Upload Sequence

### Verified working order:

1. **Terminate** — `60 09` (clean file subsystem)
2. **Create** — `60 24 <name\0>` (reply `60 03 7a 7f 7f 7f 0f` = normal for absent file)
3. **Open-write** — `60 20 01 00×8 <name\0>` (reply `60 04 20 00 00 04 00`)
4. **Ack** — `60 05 00`
5. **Per-512 B block** — `60 23 40 00 00 00 00 <len u14> 00 00 00 <pack7> <crc5>` (acked)
6. **Close** — `60 21 40 00 00 00 00`
7. **Terminate** — `60 09`

**Block count:** 15 blocks for 7347 B (512 B per block, last block partial).

---

## The Read-Back Failure + Fix

### Initial problem:
After upload completed, the verify step would open-read the file for byte-comparison. The open-read command `60 20 02 00×8 <name\0>` was rejected immediately after close+terminate with reply `60 03 7f 7f 7f 7f 0f`.

**Root cause:** The pedal's file subsystem needed a brief settling period after close+terminate before it would accept a new open-read request.

### Fix (commit `0f2b33a`):
```javascript
// Upload handler:
await delay(800);  // settle after close+terminate

// Read-back verify:
await delay(300);
await stSend([0x60, 0x09]);  // terminate again
const ok = await tryOpenRead(name, 1);  // one retry
if(ok){ /* read blocks */ }
```

**Attempt 1:** FAILED (open-read rejected)  
**Attempt 2:** PASSED (after settle + terminate + retry)

---

## SELFTST Boot Slowdown (cross-ref notes/15)

A stranded `SELFTST.ZD2` scratch file stalls pedal boot for ~5 minutes. The connect-time guard checks for this file and offers to delete it before enabling the UI buttons.

**Delete behavior:** `60 24 <name>` on an existing file **deletes it**, returns `60 03 00 00 00 00 00` (UI previously misreported this as "rejected"). List went 239→238 files after successful delete.

---

## Delete Semantics

**Command:** `60 24 <name\0>`

- **Absent file:** returns `60 03 7a 7f 7f 7f 0f` (normal, not an error)
- **Existing file:** **deletes it**, returns `60 03 00 00 00 00 00`

The UI's delete success test now correctly checks:
```javascript
good = r && r[0]===0x60 && ((r[1]===0x04) || (r[1]===0x03 && r[2]===0x00 && r[3]===0x00))
```

---

## Upload Source

- **File:** `traveler-zd2/files/g3xn/XXTRVL.ZD2`
- **Size:** 7347 B
- **Format:** `ZDLF` @0, len @4, checksum @8, name @0x64
- **Name:** "Traveler"
- **CRC32:** `0x57cb0da9`

---

## Working Commands Reference

| Command | Bytes | Purpose |
|---------|-------|---------|
| Terminate | `60 09` | Clean file subsystem |
| Create/Delete | `60 24 <name\0>` | Create new or delete existing |
| Open-write | `60 20 01 00×8 <name\0>` | Open file for writing |
| Write block | `60 23 40 00 00 00 00 <len u14> 00 00 00 <pack7> <crc5>` | Write 512 B block |
| Close | `60 21 40 00 00 00 00` | Close file |
| Open-read | `60 20 02 00×8 <name\0>` | Open file for reading |
| Read block | `60 05 00` / `60 22 14 2F 60 00 0C 00 04 00 00 00` | Request next block |
| Data reply | `60 04 22 01 00 00 04 00 <len u14 @ body[5..6]> <pack7> <crc5 last 5>` | Block data |
| End marker | `7f 7f 7f 7f 0f` | End of file |
| List start | `60 25 00 00 2A 00` | Start file list |
| List next | `60 26 00 00 2A 00` | Next entry |
| List end | `60 27` | End list |
| List entry | `60 04 25 00 00 17 00 00 00 00 00 <name cstr @ body[11..23]> <trailing 6-byte field>` | File entry |
| Status | `60 25 00 00 <name\0>` | Check file exists |
| Disk info | `60 29` | Query disk space |

---

## Protocol Facts (verified live)

- **Framing:** `F0 52 00 6E <body> F7`
- **List:** `60 25 00 00 2A 00` → next `60 26 00 00 2A 00` → end `60 27`
- **Entry:** `60 04 25 00 00 17 00 00 00 00 00 <name cstr @ body[11..23]> <trailing 6-byte field>`
- **End-of-list:** `60 03 7a 7f 7f 7f 0f`
- **Status:** `60 25 00 00 <name\0>`: exists `60 04 25`; missing `60 03 7a 7f 7f 7f 0f`
- **Disk:** `60 29` → `60 04 29 <max u35 LE> <avail u35 LE>`
- **Create/delete:** `60 24 <name\0>`: absent → `60 03 7a 7f 7f 7f 0f` (normal); existing → **deletes**, `60 03 00 00 00 00 00`
- **Open-write:** `60 20 01 00×8 <name\0>` → `60 04 20 00 00 04 00`
- **Write block:** `60 23 40 00 00 00 00 <len u14> 00 00 00 <pack7> <crc5>`; ack `60 05`
- **Close:** `60 21 40 00 00 00 00`; terminate `60 09`
- **Read:** open-read `60 20 02 00×8 <name\0>`; loop `60 05 00` / `60 22 14 2F 60 00 0C 00 04 00 00 00` / `60 05 00`; data `60 04 22 01 00 00 04 00 <len u14 @ body[5..6]> <pack7> <crc5 last 5>`; end marker `7f 7f 7f 7f 0f`
- **crc5:** inverted CRC-32 as five 7-bit groups low-first, last `& 0x0F`

---

## ZT2 Format

- **Markers:** `>>>` / `<<<`
- **Effect entries:** 26 bytes each
- **Live FLST_SEQ.ZT2:** 8502 B, 10 groups, 214 effects
- **ZD2:** `ZDLF` @0, len @4, checksum @8, name @0x64

---

## Files Changed

- **Commit `0f2b33a`:** Read-back fix (settle delay + retry)
- **Commit `2fdf2b5`:** GUI redesign (minimal upload/list/delete UI, debug mode behind `?debug=1`)

---

## Test Results

- **Protocol tests:** 53 passed, 0 failed
- **Upload verification:** PASS (byte-for-byte match, CRC32 verified)
- **Delete verification:** PASS (239→238 files after SELFTST.ZD2 delete)

---

## Lessons Learned

1. **Timing matters:** The pedal's file subsystem needs a settling period after close+terminate before accepting new open-read requests.
2. **Delete semantics are non-obvious:** `60 24` on an existing file deletes it (returns `60 03 00 00 00 00 00`), not an error.
3. **SELFTST scratch files stall boot:** Always check for and delete these before enabling UI.
4. **Read-back verification is essential:** Upload success ≠ file integrity. Always read back and compare bytes.
5. **Debug mode is critical:** Keeping diagnostics behind `?debug=1` keeps the UI minimal while preserving full protocol visibility for troubleshooting.
