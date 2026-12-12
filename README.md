<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
  <img alt="aes-kcmvp: AES with the SP 800-38A modes and GCM" src=".github/assets/banner-light.svg" width="100%">
</picture>

aes-kcmvp is a pure-Rust implementation of AES-128, AES-192 and AES-256 (FIPS 197) with the
SP 800-38A modes (ECB, CBC, CTR, OFB, CFB) and GCM (SP 800-38D). At runtime it selects AES-NI on
x86_64 or the ARMv8 AES instructions on aarch64, and falls back to a table-based software
implementation on CPUs without them. It is for Rust projects that work with Korea's KCMVP scheme and need
these modes behind a small API with one dependency (`zeroize`).

> [!WARNING]
> This code has not been independently audited. The software fallback and the key expansion on
> every backend use secret-indexed table lookups and are not constant time (see [Security](#security)).
>
> Passed KCAVP, the algorithm-validation toolkit of Korea's KCMVP scheme. This module clears the
> AES portion of the KCAVP test suite distributed by Korea's National Security Research Institute
> (NSR) — 72 AESVS categories and 6 GCMVS categories. The certificate image will be added at
> `docs/kcavp-certificate.png`.
>
> KCAVP checks algorithm outputs against test vectors. It is not a validation of a cryptographic
> module, and it does not test side-channel resistance.

## Algorithms

All modes are methods on `AesKey128`, `AesKey192` and `AesKey256` (keys of 16, 24 and 32 bytes).

| Algorithm | Standard | Methods | Notes |
|---|---|---|---|
| AES block cipher | FIPS 197 | `encrypt_block`, `decrypt_block` | 128-, 192- and 256-bit keys |
| GCM | SP 800-38D | `gcm_encrypt`, `gcm_decrypt`, `gcm_encrypt_with_tag_len`, `gcm_decrypt_with_tag_len` | Authenticated. IVs of any non-zero length (use 96 bits). Tags of 32, 64, 96, 104, 112, 120 or 128 bits (128 for the plain methods). Enforces plaintext ≤ 2^36 − 32 bytes and AAD < 2^61 bytes. |
| CBC | SP 800-38A | `cbc_encrypt`, `cbc_decrypt`, `cbc_encrypt_nopad`, `cbc_decrypt_nopad` | PKCS#7 padding, or no padding with input a multiple of 16 bytes |
| CTR | SP 800-38A | `ctr_crypt` | Caller supplies the full 16-byte counter block; it is incremented as a 128-bit big-endian integer |
| OFB | SP 800-38A | `ofb_crypt` | Any input length |
| CFB-8, CFB-64, CFB-128 | SP 800-38A | `cfb_encrypt`, `cfb_decrypt` | `segment_bits` of 8, 64 or 128; input a multiple of the segment size |
| CFB-1 | SP 800-38A | `cfb1_encrypt`, `cfb1_decrypt` | Bits packed MSB-first, length given by `bit_count` |
| ECB | SP 800-38A | `encrypt_ecb`, `decrypt_ecb` | Input a multiple of 16 bytes |

`is_hardware_accelerated()` reports which backend a key uses.

## Install

The crate is not on crates.io. Add it as a git dependency pinned to a commit:

```toml
[dependencies]
aes-kcmvp = { git = "https://github.com/jimbo111/aes-kcmvp", rev = "<commit>" }
```

No `rust-version` is set in `Cargo.toml`. The crate uses edition 2021 and was built and tested
with Rust 1.97.1. Older toolchains are untested.

## Usage

The key, nonce and IV below are all-zero placeholders so that the example is self-contained. Never
use fixed values: take the key from a CSPRNG or a KDF, never repeat a GCM nonce under one key, and
use a fresh unpredictable IV for every CBC message.

```rust
use aes_kcmvp::AesKey256;

fn main() {
    let key = [0u8; 32]; // placeholder: use a random key
    let nonce = [0u8; 12]; // placeholder: unique 96-bit nonce per GCM message
    let iv = [0u8; 16]; // placeholder: fresh random IV per CBC message

    let aes = AesKey256::new(&key);
    let aad = b"header";
    let msg = b"hello world";

    // GCM: authenticated encryption with a 128-bit tag.
    let (ct, tag) = aes.gcm_encrypt(msg, aad, &nonce).expect("GCM encrypt");
    let pt = aes.gcm_decrypt(&ct, aad, &nonce, &tag).expect("tag check failed");
    assert_eq!(pt, msg);

    // A modified ciphertext is rejected and no plaintext is returned.
    let mut bad = ct.clone();
    bad[0] ^= 1;
    assert!(aes.gcm_decrypt(&bad, aad, &nonce, &tag).is_err());

    // CBC with PKCS#7 padding: no integrity. Authenticate the ciphertext
    // separately (encrypt-then-MAC).
    let ct = aes.cbc_encrypt(msg, &iv);
    let pt = aes.cbc_decrypt(&ct, &iv).expect("CBC decrypt");
    assert_eq!(pt, msg);
}
```

## Security

| Property | Status |
|---|---|
| Constant time | Partly. The AES-NI and ARMv8 AES round functions have no secret-indexed memory access. Key expansion (on every backend) and the whole software fallback use an S-box table indexed by secret bytes, so they are open to cache-timing attacks from an attacker who shares the CPU. The software fallback is selected automatically on CPUs without AES instructions. GHASH uses a branch-free bitwise multiply, and the GCM tag compare and PKCS#7 padding check are branch-free with an optimisation barrier. No timing measurements have been made. |
| Zeroization | Best effort. `AesKey128/192/256` derive `ZeroizeOnDrop`, so the round keys are wiped on drop, and the constructors wipe their key-schedule temporaries. The mode functions wipe their working buffers (keystream, counters, padded plaintext, GHASH input and state, the tag mask, the hash subkey H, plaintext of a rejected CBC message). Copies made by the compiler (moves, spills) are not covered. The caller's key array and the returned outputs are the caller's to wipe. |
| Randomness | Caller-supplied. The crate has no RNG. The caller provides every key, IV, nonce and counter block. Reusing a GCM nonce or a CTR counter block under one key breaks confidentiality (and, for GCM, authenticity). |
| Authentication | GCM only. `gcm_decrypt` checks the tag before decrypting and returns no plaintext on failure. ECB, CBC, CTR, OFB and CFB provide no integrity: prefer GCM, or authenticate the ciphertext (encrypt-then-MAC). Do not expose whether `cbc_decrypt` accepted the padding to an attacker: that is a padding oracle. |
| Unsafe code | Not forbidden. `unsafe` is used only to call the AES-NI and ARMv8 AES intrinsics (`#[target_feature]` functions in `src/aes.rs`), and only after runtime CPU detection has selected that backend. |
| no_std | No. The crate uses `std` (`Vec`, `std::is_x86_feature_detected!`, `std::arch::is_aarch64_feature_detected!`). |
| Audit | Not independently audited. |

Known limitations:

- `new_software_only` forces the table-based path. It exists for hardware/software parity tests;
  do not use it in applications.
- ECB maps equal plaintext blocks to equal ciphertext blocks. Do not use it for structured data.
- Error values are `&'static str`. Most error strings and source comments are in Korean.

Report vulnerabilities as described in [SECURITY.md](SECURITY.md).

## Testing

```bash
cargo test
```

The suite ran today with 127 passing tests (aarch64, Rust 1.97.1). The test vectors are embedded
in `src/aes.rs`:

- FIPS 197 Appendix C.1 to C.3 (AES-128, AES-192, AES-256 single blocks)
- SP 800-38A Appendix F: ECB (F.1), CBC (F.2), CFB-8 and CFB-128 (F.3), OFB (F.4) and CTR (F.5),
  for all three key sizes. CFB-1 is checked against the first output bit of F.3 and by round trips;
  CFB-64 by round trips only.
- GCM test cases 1 to 7, 13, 14, 16 and 17 from the McGrew and Viega GCM specification

Other tests cover hardware/software backend parity, GCM tampering (tag, ciphertext, AAD, IV), tag
truncation, the SP 800-38D length limits, PKCS#7 padding rejection and CTR counter carry and
wrap-around. The KCAVP vector files are not in the repository.

## Related crates

| Crate | What it is | Builds on |
|---|---|---|
| [sha2-kcmvp](https://github.com/jimbo111/sha2-kcmvp) | SHA-224, SHA-256, SHA-384 and SHA-512 | Standalone |
| [hight-kcmvp](https://github.com/jimbo111/hight-kcmvp) | HIGHT-128 lightweight block cipher | Standalone |
| **aes-kcmvp** (this repository) | AES with the SP 800-38A modes and GCM | Standalone |
| [kor-block-ciphers](https://github.com/jimbo111/kor-block-ciphers) | AES, ARIA, LEA, SEED and HIGHT block ciphers | Standalone |
| [ctr-drbg-kcmvp](https://github.com/jimbo111/ctr-drbg-kcmvp) | SP 800-90A CTR_DRBG over five block ciphers | kor-block-ciphers |
| [crypto-module-kcmvp](https://github.com/jimbo111/crypto-module-kcmvp) | Cryptographic module targeting KCMVP | Standalone (uses RustCrypto ml-kem, p224, crypto-bigint) |
| [pqc-he-rust](https://github.com/jimbo111/pqc-he-rust) | SLH-DSA signatures and BFV homomorphic encryption | Standalone |

## License

MIT. See [LICENSE](LICENSE).
