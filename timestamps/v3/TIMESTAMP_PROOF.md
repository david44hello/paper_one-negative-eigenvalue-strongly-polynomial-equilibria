# Cryptographic Timestamp Proof — paper_one-negative-eigenvalue-strongly-polynomial-equilibria (v3)

This document certifies the exact cryptographic SHA-256 fingerprint(s) of the artifact(s) listed below
at the stated UTC time(s), using zero-trust, independently verifiable third-party timestamping protocols.
Only 32-byte SHA-256 hashes left the author's workstation to obtain these proofs.

## Timestamp Status at a Glance
- **Certified Artifact / Version:** `paper_one-negative-eigenvalue-strongly-polynomial-equilibria (v3)`
- **Proof Package Generated:** `2026-12-20 05:25:56 UTC`
- **Manifest (`SHA256SUMS.txt`) SHA-256:** `751a8952dd517b66d1ac2da343dfef4818be964105bc07130ff2a707f8a57161`
- **RFC 3161 Trusted Timestamp (Instant UTC):** **VERIFIED — 2026-12-20 05:25:49 UTC** (signed by DigiCert, serial `0x6BF97DD5A10102B06747D60EFB81B0BB`; verified locally with OpenSSL against system CA root bundle)
- **OpenTimestamps (Bitcoin Blockchain):** **Pending Bitcoin confirmation — submitted 2026-12-20 05:25 UTC** (4 public Bitcoin calendar(s) committed; Bitcoin block inclusion typically completes in 1–2 hours; not yet Bitcoin-confirmed)

## Certified Files & Exact SHA-256 Fingerprints
| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `SHA256SUMS` | 423 | `e3dbd4571e057c9a577762182beeeffbaf0f58bb9c5fc44ee4710032cd4e9c2c` |
| `one_negative_eigenvalue_strongly_polynomial_equilibria_v3.pdf` | 1,009,991 | `0aa3b5369a8f8a40f9e8f4672acdd0b2753a3daf8dcfbe08ad7dd19c3f0554cc` |

## Cryptographic Proof Files in This Folder
- **RFC 3161 (`.tsr`):** `SHA256SUMS.txt.tsr` certifies `SHA256SUMS.txt` (SHA-256 `751a8952dd517b66d1ac2da343dfef4818be964105bc07130ff2a707f8a57161`) at **`2026-12-20 05:25:49 UTC`** via DigiCert (`http://timestamp.digicert.com`), status: **VERIFIED**.
- **RFC 3161 (`.tsr`):** `one_negative_eigenvalue_strongly_polynomial_equilibria_v3.pdf.tsr` certifies `one_negative_eigenvalue_strongly_polynomial_equilibria_v3.pdf` (SHA-256 `0aa3b5369a8f8a40f9e8f4672acdd0b2753a3daf8dcfbe08ad7dd19c3f0554cc`) at **`2026-12-20 05:25:49 UTC`** via DigiCert (`http://timestamp.digicert.com`), status: **VERIFIED**.
- **OpenTimestamps (`.ots`):** `SHA256SUMS.txt.ots` certifies `SHA256SUMS.txt` (SHA-256 `751a8952dd517b66d1ac2da343dfef4818be964105bc07130ff2a707f8a57161`) — **Pending Bitcoin confirmation — submitted 2026-12-20 05:25 UTC** (calendars: `https://alice.btc.calendar.opentimestamps.org`, `https://bob.btc.calendar.opentimestamps.org`, `https://btc.calendar.catallaxy.com`, `https://finney.calendar.eternitywall.com`).
- **OpenTimestamps (`.ots`):** `one_negative_eigenvalue_strongly_polynomial_equilibria_v3.pdf.ots` certifies `one_negative_eigenvalue_strongly_polynomial_equilibria_v3.pdf` (SHA-256 `0aa3b5369a8f8a40f9e8f4672acdd0b2753a3daf8dcfbe08ad7dd19c3f0554cc`) — **Pending Bitcoin confirmation — submitted 2026-12-20 05:25 UTC** (calendars: `https://alice.btc.calendar.opentimestamps.org`, `https://bob.btc.calendar.opentimestamps.org`, `https://btc.calendar.catallaxy.com`, `https://finney.calendar.eternitywall.com`).

## Public Links & Third-Party Web Archives
- **Zenodo:** https://doi.org/10.5281/zenodo.25439516
- **GitHub:** https://github.com/david44hello/paper_one-negative-eigenvalue-strongly-polynomial-equilibria/tree/v3
- **Wayback Machine** (`https://doi.org/10.5281/zenodo.25439516`): `unavailable` (Best-effort ping did not complete within 6s (TimeoutError: The read operation timed out))
- **Wayback Machine** (`https://github.com/david44hello/paper_one-negative-eigenvalue-strongly-polynomial-equilibria/tree/v3`): `unavailable` (Best-effort ping did not complete within 6s (TimeoutError: The read operation timed out))
- **Software Heritage** (`https://github.com/david44hello/paper_one-negative-eigenvalue-strongly-polynomial-equilibria`): `accepted` -> https://archive.softwareheritage.org/browse/origin/directory/?origin_url=https%3A%2F%2Fgithub.com%2Fdavid44hello%2Fpaper_one-negative-eigenvalue-strongly-polynomial-equilibria (Save request status: accepted)

## How Anyone Can Independently Verify This Proof

1. **Check that the artifact files match the signed manifest:**
   ```bash
   sha256sum -c SHA256SUMS.txt
   ```
2. **Verify the OpenTimestamps Bitcoin proof (no installation required):**
   - Drag and drop `SHA256SUMS.txt` and `SHA256SUMS.txt.ots` onto **https://opentimestamps.org**
   - Or drag and drop `one_negative_eigenvalue_strongly_polynomial_equilibria_v3.pdf` and `one_negative_eigenvalue_strongly_polynomial_equilibria_v3.pdf.ots` directly onto **https://opentimestamps.org**
   - Or from the command line (`opentimestamps-client`):
     ```bash
     ots verify SHA256SUMS.txt.ots
     ```
3. **Verify the instant RFC 3161 UTC timestamp with standard OpenSSL:**
   ```bash
   openssl ts -verify -in SHA256SUMS.txt.tsr -data SHA256SUMS.txt -CAfile /etc/ssl/certs/ca-certificates.crt
   openssl ts -reply -in SHA256SUMS.txt.tsr -text
   ```
