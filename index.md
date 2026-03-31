---
layout: default
title: "SAS Drive Failure & Issue Report — proxmox-singapore"
---

# SAS Drive Failure & Issue Report

**Date:** 2026-03-31
**Host:** proxmox-singapore
**Drives:** 4x Seagate Exos X16 10TB SAS (NetApp OEM, model X377_STATE10TA07, firmware NA00)
**Operation:** Sector reformat from 520-byte (NetApp) to 512-byte sectors using `sg_format`

---

## Drive Status Overview

| Device | Serial | SCSI Addr | Status | Notes |
|--------|--------|-----------|--------|-------|
| /dev/sda (sg0) | ZA2D304S | 0:0:0:0 | **STUCK** | Stuck at 0.35% — see below |
| /dev/sdb (sg1) | ZA2D33AB | 0:0:1:0 | **FAILED** | Cannot complete format — defective |
| /dev/sdc (sg2) | ZA2D8Y7D | 0:0:2:0 | Formatting | ~47% — progressing normally |
| /dev/sdd (sg3) | ZA2D8YYC | 0:0:3:0 | Formatting | ~47% — progressing normally |

All drives: 7200 RPM, 37,511 power-on hours (~4.3 years), manufactured week 17 2020.

---

## sg0 (sda) — STUCK at 0.35%

**Serial:** ZA2D304S
**LU ID:** 5000c500ca07cb47
**SCSI Address:** 0:0:0:0

### The Problem

sg0's format progress has stalled at **0.35%** while sg2 and sg3 (started at approximately the same time) have both reached ~47%. The drive is not making forward progress.

### Evidence

Format was started at approximately 00:20 on 2026-03-31:

```bash
sg_format -v --format --size=512 --six --early /dev/sg0
```

Progress comparison as of 2026-03-31 ~13:56 (+08), roughly **13.5 hours** after format started:

```
sg0: Progress indication: 0.35% done    <-- STUCK
sg2: Progress indication: 46.53% done   <-- Normal
sg3: Progress indication: 47.30% done   <-- Normal
```

At the ~3% rate reported in the earlier health report (~45 min in), sg0 appeared healthy. It has since stalled.

### Kernel Log at Boot

The kernel reports "Medium format corrupted" for sg0 at boot, which is expected while a format is in progress — but the lack of progress is not:

```
sd 0:0:0:0: [sda] Read Capacity(16) failed: Result: hostbyte=DID_OK driverbyte=DRIVER_OK
sd 0:0:0:0: [sda] Sense Key : Medium Error [current] [descriptor]
sd 0:0:0:0: [sda] Add. Sense: Medium format corrupted
sd 0:0:0:0: [sda] 0 512-byte logical blocks: (0 B/0 B)
```

### SMART Data

SMART queries return "device is NOT READY" with no temperature or error counter data — consistent with a drive that is mid-format but not responding normally.

### Pre-Format SMART (Before Issues)

| Metric | Value |
|--------|-------|
| SMART Health Status | OK |
| Grown Defects | 0 |
| Read: ECC-corrected | 496,044,026 |
| Read: Uncorrected errors | 0 |
| Write: Uncorrected errors | 0 |
| Verify: ECC-corrected | 2,210,001,169 |
| Non-medium errors | 104 |

### Assessment

sg0 is exhibiting the early signs of the same failure pattern as sg1 — the format operation has effectively hung. If progress remains at 0.35% after several more hours, the drive should be considered failed. Next steps:

1. **Wait and re-check** — monitor for any progress change over the next few hours
2. **If still stuck** — attempt to cancel and re-issue the format
3. **If re-format also stalls** — declare the drive defective (same as sg1)

---

## sg1 (sdb) — FAILED (Defective)

**Serial:** ZA2D33AB
**LU ID:** 5000c500ca0a5feb
**SCSI Address:** 0:0:1:0

### Summary

**This drive is defective and should not be used.** It cannot complete a SCSI FORMAT UNIT operation and the drive firmware has flagged it with "Failure prediction threshold exceeded."

### Pre-Format SMART Data

| Metric | Value |
|--------|-------|
| SMART Health Status | OK |
| Grown Defects | 0 |
| Read: ECC-corrected | 3,525,889,559 |
| Read: Uncorrected errors | 0 |
| Write: Uncorrected errors | 0 |
| Verify: ECC-corrected | 2,555,562,434 |
| Verify: Uncorrected errors | 0 |
| Non-medium errors | 85 |
| Start-stop cycles | 122 / 10,000 |
| Load-unload cycles | 1,703 / 300,000 |

Note: The high ECC-corrected read count (3.5 billion) compared to sg0 (~496 million) suggests heavier error correction activity over the drive's lifetime.

### Kernel Log Evidence

```
[  304.861421] sd 0:0:1:0: [sdb] tag#3201 Sense Key : Recovered Error [current] [descriptor]
[  304.861424] sd 0:0:1:0: [sdb] tag#3201 Add. Sense: Failure prediction threshold exceeded
[ 1806.474210] sd 0:0:1:0: [sdb] tag#3224 Sense Key : Recovered Error [current] [descriptor]
[ 1806.474213] sd 0:0:1:0: [sdb] tag#3224 Add. Sense: Failure prediction threshold exceeded
```

"Failure prediction threshold exceeded" is the SAS equivalent of a SMART pre-fail warning — the drive's own firmware has determined it has crossed an internal reliability threshold.

### Format Attempts

The drive was being reformatted from 520-byte sectors (NetApp OEM) to 512-byte sectors. All other drives completed this process without issue.

#### Attempt 1 — Standard format
```bash
sg_format -v --format --size=512 --six --early /dev/sg1
```
- Sector size change to 512 bytes was accepted
- Certification phase failed — drive stopped responding to progress queries
- Result: "Medium format corrupted"

#### Attempt 2 — Standard format (retry)
```bash
sg_format -v --format --size=512 --six --early /dev/sg1
```
- Same failure — no progress reported, "Medium format corrupted" persists

#### Attempt 3 — Certification disabled
```bash
sg_format -v --format --size=512 --six --dcrt --early /dev/sg1
```
- `--dcrt` disables surface verification during format
- Same failure — drive could not complete even without certification

#### Attempt 4 — After improved cooling
```bash
sg_format -v --format --size=512 --six --early /dev/sg1
```
- Initially showed progress (reached 0.21%)
- Then stopped responding and returned to "Medium format corrupted"

### Post-Failure State

```
sg_readcap -l /dev/sg1:
  Sense key: Medium Error
  Additional sense: Medium format corrupted

sg_format /dev/sg1:
  Block size = 512 (sector size change succeeded)
  Medium is corrupted (certification never completed)

smartctl -a -T permissive /dev/sdb:
  SMART Health Status: OK
  Grown defects during certification = 0
  scsiPrintBackgroundResults Failed [medium or hardware error (serious)]
```

### Diagnosis

The drive accepted the sector size change from 520 to 512 bytes but cannot complete the subsequent surface certification under any configuration. Combined with the kernel-reported "Failure prediction threshold exceeded" warnings, this drive has internal defects that prevent reliable operation.

The SMART "OK" status is misleading — the drive reports healthy at the attribute level but cannot perform the fundamental operation of formatting its own media.

### Recommendation

- **Do not use this drive for any purpose**
- Remove from the system
- Contact seller for replacement if purchased recently

---

## Healthy Drives

sg2 (sdc, serial ZA2D8Y7D) and sg3 (sdd, serial ZA2D8YYC) are formatting normally at ~47% after ~13.5 hours. Estimated completion: ~15 more hours (~28–30 hours total).

---

*Report last updated: 2026-03-31 13:56 +08*
