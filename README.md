# aes-kcmvp

A pure-Rust AES implementation. Passed KCAVP, the algorithm-validation toolkit of Korea's KCMVP scheme.

## Features

- **AES-128 / 192 / 256** — FIPS-197
- **Modes** — ECB, CBC (PKCS#7 and no-pad), CTR, OFB, CFB1 / CFB8 / CFB128, GCM (SP 800-38A / 38D)
- **Hardware acceleration** — runtime detection of x86_64 AES-NI and ARMv8 AES, with a software fallback
- **Constant-time** — branchless `xtime`; the HW path has no data-dependent memory access
- **Auto key wipe** — `ZeroizeOnDrop` zeroes round keys when they leave scope
- **One external dependency** — `zeroize`; everything else is `std`
- **122 tests** — FIPS-197 appendix KATs, SP 800-38A worked examples, HW/SW parity, and GCM tamper / tag-truncation checks

## KCAVP validation

This module clears the AES portion of the KCAVP test suite distributed by Korea's National Security Research Institute (NSR) — 72 AESVS categories and 6 GCMVS categories.

> **The certificate image will be added at `docs/kcavp-certificate.png`.**
> Drop the file at that path and it will render in the section below.

<!-- ![KCAVP certificate](docs/kcavp-certificate.png) -->

## Usage

```toml
# Cargo.toml
[dependencies]
aes-kcmvp = { git = "https://github.com/jimbo111/aes-kcmvp" }
```

```rust
use aes_kcmvp::AesKey256;

let key = [0u8; 32];
let iv  = [0u8; 16];
let pt  = b"hello world";

let aes = AesKey256::new(&key);

// CBC + PKCS#7
let ct = aes.cbc_encrypt(pt, &iv);
let recovered = aes.cbc_decrypt(&ct, &iv).unwrap();
assert_eq!(recovered, pt);

// GCM (128-bit tag, empty AAD)
let (ct, tag) = aes.gcm_encrypt(pt, b"", &iv[..12]).unwrap();
let recovered = aes.gcm_decrypt(&ct, b"", &iv[..12], &tag).unwrap();
assert_eq!(recovered, pt);
```

## Build and test

```bash
cargo build --release
cargo test           # 122/122 passing
```

## License

MIT.
