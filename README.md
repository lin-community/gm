# gm

English | [简体中文](README.zh-CN.md)

Pure-Lin Chinese National Cryptography (国密) library implementing **SM3**, **SM4**, and **SM2** with **zero third-party dependencies** and zero FFI (`[pure]`). It uses only the Lin `>= 0.22.0` standard library and core primitives (`std.crypto` for `ConstantTimeEq`/`Zeroize`, `std.rand` for OS CSPRNG, `core.simd.U8x16` for block XOR, and `core.cpu.Clmul64` for optional hardware GHASH acceleration with constant-time software fallback).

## Features & Standards

- **SM3 (GM/T 0004-2012 / GB/T 32905-2016)** — `src/sm3.lin`
  - One-shot `Sm3Sum`, `Sm3SumString`, `Sm3Hex`, `Sm3HexString`
  - Streaming `Sm3Hasher` (`New`, `Write`, `WriteString`, `Reset`, non-mutating `Finalize` / `FinalizeHex`)
  - `HmacSm3` / `HmacSm3Hex` / `VerifyHmacSm3` (RFC 2104)
  - `Pbkdf2Sm3` (RFC 8018)
  - `HkdfExtractSm3` / `HkdfExpandSm3` / `HkdfSm3` (RFC 5869)
  - `ConstantTimeEqual`, `StringToBytes`, `BytesToString`, `BytesToHex`, `HexToBytes`
- **SM4 (GM/T 0002-2012 / GB/T 32907-2016 & RFC 8998)** — `src/sm4_block.lin`, `src/sm4_modes.lin`, `src/sm4_gcm.lin`
  - 128-bit block cipher `Sm4Cipher` (`New`, `EncryptBlock`, `DecryptBlock`, `EncryptBlockInto`, `DecryptBlockInto`, `EncryptBlockRepeated`) with compact `.rodata` `Slice[U32]` `SM4_T0` table and algebraically generated GF(2^8) S-box
  - `Sm4EcbEncrypt` / `Sm4EcbDecrypt` (PKCS#7, 4-block interleaved batching)
  - `Sm4CbcEncrypt` / `Sm4CbcDecrypt` (PKCS#7, `core.simd.U8x16` XOR)
  - `Sm4CtrCrypt` (4-block interleaved batching + `core.simd.U8x16` XOR)
  - **SM4-GCM AEAD (RFC 8998 / NIST SP 800-38D)**: `Sm4GcmSeal` / `Sm4GcmOpen` require a 12-byte nonce and emit/verify the full 16-byte tag; additive `Sm4GcmSealWithTagLen` / `Sm4GcmOpenWithTagLen` support truncated 12..16-byte tags, with hardware-accelerated reflected GHASH (`core.cpu.Clmul64` on `PCLMULQDQ`/`PMULL`) and branchless constant-time GF(2^128) Shoup 4-bit table fallback, plus zero-copy tag verification and 4-block interleaved GCTR
- **SM2 (GM/T 0003-2012 / GB/T 32918-2016)** — `src/sm2_fe.lin`, `src/sm2_ec.lin`, `src/sm2_keys.lin`, `src/sm2.lin`
  - Fixed-width 256-bit unsigned modular arithmetic (`U256`) using Lin 0.21.0 native `U128` 64×64→128-bit field multiplication (`FpMul`) with fast Solinas prime reduction modulo `sm2p256v1` prime `p`
  - Jacobian projective point arithmetic (`sm2p256v1`), on-curve validation (`Sm2IsOnCurve`), uncompressed (`04||x||y`) & compressed (`02/03||x`) SEC1 point codecs
  - `Sm2PrivateKey` (`GenerateKey` via `std.rand` OS CSPRNG, `FromBytes`, `ToBytes`, `PublicKey`, `Zeroize`) & `Sm2PublicKey`
  - Constant-time fixed-window scalar multiplication (branchless masked table selection and point double/add) and secret zeroization for private scalars, temporary nonces, and RNG/shared-secret buffers
  - `ComputeZA` and `Sm2DefaultUserId()` (`"1234567812345678"`)
  - Digital signatures (GM/T 0003.2): `Sm2Sign`, `Sm2SignWithK`, `Sm2Verify`, raw 64-byte (`r||s`) & strict ASN.1 DER (`Sm2Signature.ToDerBytes` / `FromDerBytes`)
  - Public-key encryption (GM/T 0003.4): `Sm2Encrypt`, `Sm2EncryptWithK`, `Sm2Decrypt` supporting both standard `C1C3C2` and legacy `C1C2C3` layouts
- **Structured Errors (`src/error.lin`)**: All fallible public APIs return `! GmError` (`GmError{ kind: GmErrorKind; message: String }`, with `Eq` and `ToString` on both `GmErrorKind` and `GmError`). Variants: `InvalidKey`, `InvalidCiphertext`, `InvalidSignature`, `InvalidInput`, `AuthFailed`, `Internal`.

## Installation

Add `gm` to your `lin.toml`:

```toml
[dependencies]
"lin-community/gm" = "0.3.7"
```

## Quick Start

```lin
import gm

// 1. SM3 hashing & HMAC-SM3
let digestHex = gm.Sm3HexString("abc")
let tag = gm.HmacSm3(gm.StringToBytes("secret-key"), gm.StringToBytes("hello"))

// 2. SM4-GCM authenticated encryption (RFC 8998)
let key = try gm.HexToBytes("0123456789abcdeffedcba9876543210")
let nonce = try gm.HexToBytes("00001234567800000000abcd")
let aad = gm.StringToBytes("header")
let sealed = try gm.Sm4GcmSeal(key, nonce, gm.StringToBytes("classified"), aad)
let plain = try gm.Sm4GcmOpen(key, nonce, sealed, aad)

// 3. SM2 key generation, signing & encryption
let priv = try gm.Sm2PrivateKey.GenerateKey()
let pubKey = priv.PublicKey()
let uid = gm.Sm2DefaultUserId()
let msg = gm.StringToBytes("hello SM2")

let sig = try priv.Sign(uid, msg)
let der = sig.ToDerBytes()
let ok = pubKey.Verify(uid, msg, try gm.Sm2Signature.FromDerBytes(der))

let ct = try pubKey.Encrypt(msg, .C1C3C2)
let recovered = try priv.Decrypt(ct, .C1C3C2)
```

## Security Notes

- **OSCCA compliance disclaimer**: This is an independent, pure-Lin open-source implementation of the published GM/T and GB/T algorithms. It has **not** been formally certified, audited, or approved by the Office of State Commercial Cryptography Administration (OSCCA / 国家密码管理局) under commercial cryptography compliance testing (商用密码产品认证). Do not use it where OSCCA-certified cryptographic modules are legally or regulatorily required.
- **SM4-GCM nonce & tag length**: `Sm4GcmSeal` / `Sm4GcmOpen` enforce the canonical 12-byte SP 800-38D nonce and 16-byte tag (rejecting empty/other nonce lengths and truncated tags). Use `Sm4GcmSealWithTagLen` / `Sm4GcmOpenWithTagLen` only when a truncated 12..16-byte tag is required by a peer protocol.
- **Byte/hex helpers (SH-2/SH-10)**: The local byte/hex helpers in `src/sm3.lin` duplicate the workspace `bytes` package; migration is blocked because `lin-community/bytes` is not yet published in the offline registry and path dependencies are not allowed.
- **AEAD recommended**: Prefer `Sm4GcmSeal` / `Sm4GcmOpen` over unauthenticated modes (`Sm4Ecb*`, `Sm4Cbc*`, `Sm4CtrCrypt`). Never reuse a `(key, nonce)` pair under SM4-GCM or SM4-CTR.
- **Deterministic helpers (`*WithK`)**: `Sm2SignWithK` and `Sm2EncryptWithK` are intended strictly for Known-Answer Testing (KAT). Reusing an ephemeral scalar `k` across two SM2 signatures exposes the private key. In production, always use `Sm2Sign` and `Sm2Encrypt`, which draw ephemeral randomness from `std.rand`.
- **Constant-time considerations**: Tag/MAC checks (`ConstantTimeEqual`, `VerifyHmacSm3`, `Sm4GcmOpen`, `Sm2Decrypt`) and GHASH multiplication avoid secret-dependent branches. However, pure-Lin big-integer and table-based S-box operations are not formally audited against hardware microarchitectural side channels (cache-timing / power analysis).
- **SM2 constant-time scalar multiplication**: `ScalarMultJac` uses a fixed 4-bit window with a fixed 64-window loop: nibbles are extracted with shifts/masks (no `GetBit` branch), each window unconditionally scans all 16 precomputed table entries with masked selection, and each window performs a branchless Jacobian double/add (masks blend point-at-infinity, doubling, and negation special cases). Field/order add/sub/mul/reduction avoid secret-dependent branches (`Add64C`/`Sub64B` use comparison casts, `FpMul` uses fixed-iteration Solinas carry propagation, `FnMontMul` uses branchless conditional subtraction), and `FpInv`/`FnInv` use fixed 256-round Fermat exponentiation instead of variable-time extended Euclid.
- **SM2 secret zeroization**: `Sm2PrivateKey.Zeroize()` clears `d` and stored public-key coordinates in place. `Sm2SignCore`/`Sm2EncryptCore` zeroize temporary scalar `k` and derived secret intermediates (`d + 1` inverse, `r*d`, shared-secret `x2`/`y2`/`Z`/KDF mask) via deferred zeroization on all return paths; `Sm2RandomScalar` clears the raw OS CSPRNG buffer via `std.crypto.Zeroize` (volatile byte stores); `Sm2Decrypt` clears its private-key copy and shared-secret intermediates. Byte zeroization is wrapped in `@Inline(false)` `ZeroizeSensitiveBytes`, and U256 zeroization clears all four limbs explicitly.
- **Side-channel model and known limitations**: This package is pure Lin with no inline assembly, OS secure-memory/`mlock`, or guaranteed elimination-proof stack/register wiping. Compiler optimizations may still introduce branches, spill secrets to stack/registers, or copy values; GC/allocator moves and heap copies of `List[U8]`/`List[JacPoint]` tables are not controllable. Hardware microarchitectural channels (cache-timing on limb/table accesses, power/EM, fault injection) and the Lin runtime's memory management are out of scope and not formally audited. Public-input validation branches (`Sm2Verify`, DER/point/key range checks, and error paths for degenerate signatures/ciphertexts) remain and are not secret-dependent; callers should still treat signing/decryption error-return timing as observable. For high-assurance production use, prefer a vetted native cryptographic module or HSM.

## Benchmarks (Lin 0.22.0, `aarch64-macos`, `--opt speed`)

Measured with `lin bench --opt speed --time 100ms --samples 3 .`:

| Benchmark | Median | Throughput | Allocs/op |
| --- | ---: | ---: | ---: |
| `BenchSm3_1KB` | 35.4 us | 27.6 MB/s | 0 |
| `BenchSm3_64KB` | 1.6 ms | 39.2 MB/s | 0 |
| `BenchHmacSm3_1KB` | 55.2 us | 17.7 MB/s | 0 |
| `BenchSm4EcbEncrypt_1KB` | 33.9 us | 28.8 MB/s | 2 |
| `BenchSm4EcbEncrypt_64KB` | 1.7 ms | 37.1 MB/s | 2 |
| `BenchSm4CtrCrypt_1KB` | 42.7 us | 22.9 MB/s | 2 |
| `BenchSm4GcmSeal_1KB` | 41.9 us | 23.3 MB/s | 2 |
| `BenchSm4GcmSeal_64KB` | 1.4 ms | 44.9 MB/s | 2 |
| `BenchSm4GcmOpen_1KB` | 38.1 us | 25.6 MB/s | 2 |
| `BenchSm2ScalarBaseMult` | 833.4 us | — | 0 |
| `BenchSm2SignWithK` | 595.3 us | — | 0 |
| `BenchSm2Verify` | 950.6 us | — | 0 |

## Verification & Testing

Run all quality gates locally (Lin `0.22.0`):

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race -v .
lin test --no-cache --ubsan -v .
lin bench --opt speed .
```

Tests verify official vectors from GM/T 0004-2012 (SM3), GM/T 0002-2012 (SM4 1-round & 1,000,000-round), RFC 8998 Appendix A.1 (SM4-GCM), and GB/T 32918.5-2017 / GM/T 0003.5 (SM2 `ZA`, signing, and encryption), plus SM4-GCM length/AAD/truncated-tag parity against the internal GF(2^128)/GHASH helpers.

## License

Apache-2.0 — see `LICENSE`.
