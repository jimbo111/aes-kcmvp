# aes-kcmvp

순수 Rust로 작성한 AES 구현체. 한국 KCMVP의 알고리즘 시험 도구인 KCAVP 채점을 통과했습니다.

A pure-Rust AES implementation. Passed KCAVP, the algorithm-validation toolkit of Korea's KCMVP scheme.

---

## 한국어

### 특징

- **AES-128 / AES-192 / AES-256** — FIPS-197 표준 구현
- **운영 모드** — ECB, CBC(PKCS#7 / no-pad), CTR, OFB, CFB1 / CFB8 / CFB128, GCM (SP 800-38A / 38D)
- **하드웨어 가속** — x86_64 AES-NI, aarch64 ARMv8 AES 런타임 감지 + 소프트웨어 폴백
- **상수시간 경로** — 분기 없는 `xtime`, HW 경로는 데이터 의존 메모리 접근 없음
- **키 자동 소각** — `ZeroizeOnDrop` 으로 스코프 종료 시 라운드 키 즉시 폐기
- **외부 의존성 1개** — `zeroize`. 나머지는 표준 라이브러리만 사용
- **테스트 122개** — FIPS-197 부록 KAT + SP 800-38A 예제 + HW/SW 동등성 + GCM 변조/태그 검증

### KCAVP 인증

국가보안기술연구소(NSR)가 배포하는 KCAVP 시험 도구로 AES 항목 채점을 통과했습니다 — AESVS 72개 카테고리, GCMVS 6개 카테고리.

> **인증서 사진은 `docs/kcavp-certificate.png` 경로에 추가할 예정입니다.**
> 해당 경로에 이미지 파일을 두면 아래 섹션에 자동으로 표시됩니다.

<!-- ![KCAVP 인증서](docs/kcavp-certificate.png) -->

### 사용 예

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

// GCM (128-bit tag, AAD 빈 슬라이스)
let (ct, tag) = aes.gcm_encrypt(pt, b"", &iv[..12]).unwrap();
let recovered = aes.gcm_decrypt(&ct, b"", &iv[..12], &tag).unwrap();
assert_eq!(recovered, pt);
```

### 빌드 및 테스트

```bash
cargo build --release
cargo test           # 122/122 통과
```

### 라이선스

MIT 라이선스.

---

## English

### Features

- **AES-128 / 192 / 256** — FIPS-197
- **Modes** — ECB, CBC (PKCS#7 and no-pad), CTR, OFB, CFB1 / CFB8 / CFB128, GCM (SP 800-38A / 38D)
- **Hardware acceleration** — runtime detection of x86_64 AES-NI and ARMv8 AES, with a software fallback
- **Constant-time** — branchless `xtime`; the HW path has no data-dependent memory access
- **Auto key wipe** — `ZeroizeOnDrop` zeroes round keys when they leave scope
- **One external dependency** — `zeroize`; everything else is `std`
- **122 tests** — FIPS-197 appendix KATs, SP 800-38A worked examples, HW/SW parity, and GCM tamper / tag-truncation checks

### KCAVP validation

This module clears the AES portion of the KCAVP test suite distributed by Korea's National Security Research Institute (NSR) — 72 AESVS categories and 6 GCMVS categories.

> **The certificate image will be added at `docs/kcavp-certificate.png`.**
> Drop the file at that path and it will render in the section below.

<!-- ![KCAVP certificate](docs/kcavp-certificate.png) -->

### Usage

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

### Build and test

```bash
cargo build --release
cargo test           # 122/122 passing
```

### License

MIT.
