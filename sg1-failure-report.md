# sg1 (sdb) Failure Report — Serial ZA2D33AB

**Date:** 2026-03-31
**Host:** proxmox-singapore
**Drive:** Seagate Exos X16 10TB SAS (NetApp OEM, model X377_STATE10TA07, firmware NA00)
**Serial:** ZA2D33AB
**LU ID:** 5000c500ca0a5feb
**SCSI Address:** 0:0:1:0
**Power-On Hours:** 3
7,511 (~4.3 years)
**Manufactured:** Week 17, 2020

## Summary

**This drive is defective and should not be used.** It cannot complete a SCSI FORMAT UNIT operation and the drive firmware has flagged it with "Failure prediction threshold exceeded."

## Pre-Format SMART Data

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

Note: While SMART reported OK with zero uncorrected errors, the high ECC-corrected read count (3.5 billion) compared to the other drives (~496 million for sda) suggests heavier error correction activity over the drive's lifetime.

## Kernel Log Evidence

```
[  304.861421] sd 0:0:1:0: [sdb] tag#3201 Sense Key : Recovered Error [current] [descriptor]
[  304.861424] sd 0:0:1:0: [sdb] tag#3201 Add. Sense: Failure prediction threshold exceeded
[ 1806.474210] sd 0:0:1:0: [sdb] tag#3224 Sense Key : Recovered Error [current] [descriptor]
[ 1806.474213] sd 0:0:1:0: [sdb] tag#3224 Add. Sense: Failure prediction threshold exceeded
```

"Failure prediction threshold exceeded" is the SAS equivalent of a SMART pre-fail warning — the drive's own firmware has determined it has crossed an internal reliability threshold.

## Format Attempts

The drive was being reformatted from 520-byte sectors (NetApp OEM) to 512-byte sectors. All other drives completed this process without issue.

### Attempt 1 — Standard format
```bash
sg_format -v --format --size=512 --six --early /dev/sg1
```
- Sector size change to 512 bytes was accepted
- Certification phase failed — drive stopped responding to progress queries
- Result: "Medium format corrupted"

### Attempt 2 — Standard format (retry)
```bash
sg_format -v --format --size=512 --six --early /dev/sg1
```
- Same failure — no progress reported, "Medium format corrupted" persists

### Attempt 3 — Certification disabled
```bash
sg_format -v --format --size=512 --six --dcrt --early /dev/sg1
```
- `--dcrt` disables surface verification during format
- Same failure — drive could not complete even without certification

### Attempt 4 — After improved cooling
```bash
sg_format -v --format --size=512 --six --early /dev/sg1
```
- Initially showed progress (reached 0.21%)
- Then stopped responding and returned to "Medium format corrupted"

## Post-Failure State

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

## Diagnosis

The drive accepted the sector size change from 520 to 512 bytes but cannot complete the subsequent surface certification under any configuration. Combined with the kernel-reported "Failure prediction threshold exceeded" warnings, this drive has internal defects that prevent reliable operation.

The SMART "OK" status is misleading — the drive reports healthy at the attribute level but cannot perform the fundamental operation of formatting its own media.

## Recommendation

- **Do not use this drive for any purpose**
- Remove from the system
- Contact seller for replacement if purchased recently
