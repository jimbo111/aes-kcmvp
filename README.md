# aes-kcmvp

A pure-Rust AES implementation. Passed KCAVP, the algorithm-validation toolkit of Korea's KCMVP scheme.

## Features

- **AES-128 / 192 / 256** — FIPS-197
- **Modes** — ECB, CBC (PKCS#7 and no-pad), CTR, OFB, CFB1 / CFB8 / CFB64 / CFB128, GCM (SP 800-38A / 38D)
- **GCM** — IVs of any non-zero length (use 96 bits), tag lengths of 32 / 64 / 96 / 104 / 112 / 120 / 128 bits, and the SP 800-38D length limits (plaintext ≤ 2^36 − 32 bytes, AAD < 2^61 bytes) are enforced
- **Hardware acceleration** — runtime detection of x86_64 AES-NI and ARMv8 AES; other CPUs use a table-based software fallback
- **Side channels** — see [Security status](#security-status). Key expansion and the software fallback use S-box table lookups
- **Auto key wipe** — `ZeroizeOnDrop` zeroizes round keys when the key is dropped
- **One external dependency** — `zeroize`; everything else is `std`
- **127 tests** — FIPS-197 appendix KATs, SP 800-38A worked examples, HW/SW parity, and GCM tamper / tag-truncation checks

## KCAVP validation

This module clears the AES portion of the KCAVP test suite distributed by Korea's National Security Research Institute (NSR) — 72 AESVS categories and 6 GCMVS categories.

> **The certificate image will be added at `docs/kcavp-certificate.png`.**

<!-- ![KCAVP certificate](docs/kcavp-certificate.png) -->

## Usage

```toml
# Cargo.toml
[dependencies]
aes-kcmvp = { git = "https://github.com/jimbo111/aes-kcmvp" }
```

For reproducible builds, pin the dependency to a commit with `rev = "<commit hash>"`.

The key, IV and nonce below are all-zero **placeholders** so that the snippet is self-contained. Never use fixed values: take the key from a CSPRNG or a KDF, use a fresh unpredictable IV for every CBC message, and never repeat a GCM nonce under one key.

```rust
use aes_kcmvp::AesKey256;

let key   = [0u8; 32];   // placeholder: use a random key
let iv    = [0u8; 16];   // placeholder: fresh random IV per CBC message
let nonce = [0u8; 12];   // placeholder: unique 96-bit nonce per GCM message
let pt    = b"hello world";

let aes = AesKey256::new(&key);

// CBC + PKCS#7 (no integrity: authenticate the ciphertext separately)
let ct = aes.cbc_encrypt(pt, &iv);
let recovered = aes.cbc_decrypt(&ct, &iv).unwrap();
assert_eq!(recovered, pt);

// GCM (128-bit tag, empty AAD)
let (ct, tag) = aes.gcm_encrypt(pt, b"", &nonce).unwrap();
let recovered = aes.gcm_decrypt(&ct, b"", &nonce, &tag).unwrap();
assert_eq!(recovered, pt);
```

## Build and test

```bash
cargo build --release
cargo test           # 127 tests
```

## Security status

- **Not independently audited.** No third-party security review has been done. Report vulnerabilities as described in [SECURITY.md](SECURITY.md).
- **Table lookups on secret data.** AES key expansion (on every backend, including AES-NI / ARMv8) and the whole software fallback use an S-box table indexed by secret bytes. These paths are not safe against cache-timing attackers who share the CPU. Only the AES-NI / ARMv8 round function avoids secret-indexed tables. No timing measurements have been made.
- **`new_software_only`** forces the table-based path. It exists for HW/SW parity tests; do not use it in applications.
- **No nonce management.** The caller supplies every IV, nonce and counter block. Reusing a GCM nonce or a CTR counter block under one key breaks confidentiality (and, for GCM, authenticity).
- **Unauthenticated modes.** ECB, CBC, CTR, OFB and CFB provide no integrity. Prefer GCM, or authenticate the ciphertext (encrypt-then-MAC). Do not expose the result of `cbc_decrypt` (padding accepted / rejected) to an attacker: that is a padding oracle.
- **Zeroization is best effort.** Key structs and the working buffers of the mode functions are wiped, but copies made by the compiler (moves, spills) are not covered.
- Error values are `&'static str`; most error strings and source comments are in Korean.

## License

MIT.
