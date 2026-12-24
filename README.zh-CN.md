# gm

纯 Lin 零依赖国密算法套件（SM2、SM3、SM4），涵盖 HMAC/PBKDF2/HKDF-SM3、SM4 ECB/CBC/CTR/GCM 与 SM2 签名验签、加解密。

## 特性

- **零依赖、零 `unsafe`、零 FFI**。
- **模块化结构（全文件 `<= 565L`）**：已拆分 `sm2_fe.lin` / `sm2_ec.lin` / `sm2_keys.lin` / `sm2.lin` 与 `sm4_block.lin` / `sm4_gcm.lin`。
- **结构化错误（增量兼容）**：新增 `GmErrorKind` / `GmError` 与 `Sm4GcmSealChecked` / `Sm4GcmOpenChecked` / `Sm2SignChecked`，保留全部既有 `! String` 接口向后兼容。

## 安装与验证

```bash
lin add lin-community/gm
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
