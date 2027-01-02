# gm

[English](README.md) | 简体中文

纯 Lin 零依赖国密算法套件（SM2、SM3、SM4），涵盖 HMAC/PBKDF2/HKDF-SM3、SM4 ECB/CBC/CTR/GCM 与 SM2 签名验签、加解密。

## 特性

- **零第三方依赖、零 FFI（`[pure]`）**：全部 `unsafe` 块仅用于有界指针批处理、`.rodata` `SM4_T0` 查找、`core.simd.U8x16` 异或与可选 `core.cpu.Clmul64` 硬件 GHASH，均附 `// SAFETY:` 注释并提供便携纯软回退。
- **模块化结构（非测试文件全部 `<= 600L`）**：`error.lin` / `sm3.lin` / `sm2_fe.lin` / `sm2_ec.lin` / `sm2_keys.lin` / `sm2.lin` / `sm4_block.lin` / `sm4_modes.lin` / `sm4_gcm.lin`。
- **统一结构化错误（0.3.0）**：全部可失败公开函数返回 `! GmError`（`GmErrorKind` 含 `InvalidKey` / `InvalidCiphertext` / `InvalidSignature` / `InvalidInput` / `AuthFailed` / `Internal`，均实现 `Eq, ToString`）；保留 `Sm4GcmSealChecked` / `Sm4GcmOpenChecked` / `Sm2SignChecked` 便捷入口。
- **SM4 批处理与硬件 GHASH 加速**：4 块交错轮函数 + `SM4_T0: Slice[U32]` `.rodata` 表 + `core.simd.U8x16` 块异或 + `core.cpu.Clmul64`（`PCLMULQDQ` / `PMULL`）反射 GHASH。

## 安装与验证（v0.3.7 / Lin 0.22.0）

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/gm" = "0.3.7"
```

本地全套质量门禁：

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race -v .
lin test --no-cache --ubsan -v .
```

## 基准性能（Lin 0.22.0，`aarch64-macos`，`--opt speed`）

基于 `lin bench --opt speed --time 100ms --samples 3 .` 实测：

| 基准项 | 中位数 | 吞吐量 | Allocs/op |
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

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
