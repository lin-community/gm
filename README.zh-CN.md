# gm

[English](README.md) | 简体中文

纯 Lin 零依赖国密算法套件（SM2、SM3、SM4），涵盖 HMAC/PBKDF2/HKDF-SM3、SM4 ECB/CBC/CTR/GCM 与 SM2 签名验签、加解密。

## 特性

- **零第三方依赖、零 FFI（`[pure]`）**：全部 `unsafe` 块仅用于有界指针批处理、`.rodata` `SM4_T0` 查找、`core.simd.U8x16` 异或与可选 `core.cpu.Clmul64` 硬件 GHASH，均附 `// SAFETY:` 注释并提供便携纯软回退。
- **模块化结构（非测试文件全部 `<= 600L`）**：`error.lin` / `sm3.lin` / `sm2_fe.lin` / `sm2_ec.lin` / `sm2_keys.lin` / `sm2.lin` / `sm4_block.lin` / `sm4_modes.lin` / `sm4_gcm.lin`。
- **统一结构化错误（0.3.0）**：全部可失败公开函数返回 `! GmError`（`GmErrorKind` 含 `InvalidKey` / `InvalidCiphertext` / `InvalidSignature` / `InvalidInput` / `AuthFailed` / `Internal`，均实现 `Eq, ToString`）；保留 `Sm4GcmSealChecked` / `Sm4GcmOpenChecked` / `Sm2SignChecked` 便捷入口。
- **SM4 批处理与硬件 GHASH 加速**：4 块交错轮函数 + `SM4_T0: Slice[U32]` `.rodata` 表 + `core.simd.U8x16` 块异或 + `core.cpu.Clmul64`（`PCLMULQDQ` / `PMULL`）反射 GHASH。

## 安装与验证

```bash
lin add lin-community/gm
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v . && lin test --no-cache --race -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
