---
layout: default
title: "SAS Drive Health Report — proxmox-singapore"
---

# SAS Drive Health Report

**Date:** 2026-03-31 to 2026-04-01
**Host:** proxmox-singapore (192.168.8.200)
**HBA:** Broadcom LSI SAS2308 (mpt2sas)
**Drives:** 4x Seagate Exos X16 10TB SAS (NetApp OEM, model X377_STATE10TA07, firmware NA00)
**Operation:** Sector reformat from 520-byte (NetApp) to 512-byte sectors using `sg_format`

---

## Final Results

| Serial | Power-On Hours | ECC-Corrected Reads | Result |
|--------|---------------|---------------------|--------|
| ZA2D304S | 37,511 | 496M | **PASSED** |
| ZA2D8YYC | 37,511 | N/A | **PASSED** |
| ZA2D8Y7D | 37,515 | 173M | **FAILED** |
| ZA2D33AB | 37,515 | 3.5B | **FAILED** |

**2 of 4 drives passed. 2 of 4 drives failed.**

All drives: 7200 RPM, 3.5" form factor, SAS SPL-4, manufactured week 17-20 of 2020.

---

## Passed Drives

**ZA2D304S** and **ZA2D8YYC** completed the 520-to-512 byte sector reformat successfully in round 1 (2026-03-31). Both formatted normally with steady progress over ~24 hours using:

```bash
sg_format -v --format --size=512 --six --early /dev/sgX
```

---

## Failed Drive: ZA2D33AB

**Serial:** ZA2D33AB
**LU ID:** 5000c500ca0a5feb
**Total format attempts:** 6

### Summary

This drive cannot complete a SCSI FORMAT UNIT operation. The drive firmware has flagged it with **"Failure prediction threshold exceeded"** — the SAS equivalent of a SMART pre-fail warning.

### Pre-Format SMART Data

| Metric | Value |
|--------|-------|
| SMART Health Status | OK |
| Grown Defects | 0 |
| Read: ECC-corrected | 3,525,889,559 |
| Read: Uncorrected errors | 0 |
| Write: Uncorrected errors | 0 |
| Verify: ECC-corrected | 2,555,562,434 |
| Non-medium errors | 85 |

The high ECC-corrected read count (3.5 billion vs ~496 million for ZA2D304S) suggests heavier error correction activity over the drive's lifetime.

### Kernel Log Evidence

```
sd 0:0:1:0: [sdb] Sense Key : Recovered Error [current] [descriptor]
sd 0:0:1:0: [sdb] Add. Sense: Failure prediction threshold exceeded
```

### Format Attempts

| # | Method | Result |
|---|--------|--------|
| 1 | `sg_format --size=512 --six --early` | Certification failed, "Medium format corrupted" |
| 2 | Same as #1 (retry) | Same failure |
| 3 | `--dcrt` (certification disabled) | Same failure |
| 4 | After improved cooling | Reached 0.21%, then failed |
| 5 | `--six --cmplst=0 --early` | No progress response |
| 6 | Without `--six`, without `--early` (sync) | Process exited, no progress |

**Recovery attempts:**
- `sg_sanitize --block` — rejected: "Medium or hardware error"
- `sg_sanitize --overwrite --zero` — rejected: same error

### Diagnosis

The drive accepted the sector size change from 520 to 512 bytes but cannot complete surface certification under any configuration. Combined with "Failure prediction threshold exceeded" kernel warnings, this drive has internal defects preventing reliable operation.

---

## Failed Drive: ZA2D8Y7D

**Serial:** ZA2D8Y7D
**LU ID:** 5000c500ca3feaf3
**Total format attempts:** 3 (round 1 interrupted, 2 attempts in round 2)

### Summary

This drive initially appeared healthy during round 1 formatting (reached ~47% progress before being disconnected). When reconnected for round 2, it could not complete a format — stalling at <1% every time.

### Pre-Format SMART Data

| Metric | Value |
|--------|-------|
| SMART Health Status | OK |
| Grown Defects | 0 |
| Read: ECC-corrected | 173,316,951 |
| Read: Uncorrected errors | 0 |
| Write: Uncorrected errors | 0 |
| Verify: ECC-corrected | 987,074,466 |
| Non-medium errors | 116 |

### Format Attempts (Round 2)

| # | Method | Result |
|---|--------|--------|
| 1 | `--six --cmplst=0 --early` | Reached 0.27%, then stopped responding |
| 2 | Without `--six`, without `--early` (sync) | Reached 0.35%, stalled 10+ min, killed |

**Recovery attempts:**
- `sg_sanitize --block` — rejected: "Medium or hardware error"
- `sg_sanitize --overwrite --zero` — rejected: same error

### Diagnosis

The drive's round 1 format at ~47% was interrupted by disconnection, leaving it in "Medium format corrupted" state. On reconnection it could not resume or restart formatting — it begins the process but stalls within minutes. The medium corruption from the interrupted format may have caused permanent damage.

---

## Methods Tried

All approaches attempted to recover the failed drives:

| Method | Result |
|--------|--------|
| `sg_format --six --early` | Standard approach, works on healthy drives |
| `sg_format --six --cmplst=0 --early` | Use existing defect list — no improvement |
| `sg_format` (10-byte mode, synchronous) | No improvement |
| `sg_format --dcrt` | Skip certification — still fails |
| `sg_sanitize --block` | Rejected while medium is corrupted |
| `sg_sanitize --overwrite --zero` | Rejected while medium is corrupted |

---

## Recommendations

- **ZA2D304S, ZA2D8YYC:** Ready for use — run post-format checks (SMART, short self-test, verify 512-byte sectors, confirm 9.1TB capacity)
- **ZA2D33AB, ZA2D8Y7D:** Remove from service — contact seller for replacement

---

*Report finalized: 2026-04-01*
