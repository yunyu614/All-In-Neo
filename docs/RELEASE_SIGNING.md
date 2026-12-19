# All In Neo 签名与发布

All In Neo 使用独立包名 `com.gaeul.allin.neo` 和独立签名密钥，**不能**覆盖安装原版 All In（`com.gaeul.allin`），也不会继承原版的账号与本机配置。

## 构建

```bash
export ALLIN_KEYSTORE=/path/to/allin-neo.jks
export ALLIN_KEYSTORE_PASS='***'
export ALLIN_KEY_ALIAS=allinneo
export ALLIN_KEY_PASS='***'
./gradlew :app:assembleRelease
```

产物：`app/build/outputs/apk/release/AllInNeo-release.apk`。

- 密钥库不进入仓库；`*.jks` / `*.keystore` 已在 `.gitignore` 中忽略。
- Release 构建启用 v2 + v3 签名（AGP 9 默认 + `enableV3Signing true`）。
- 2.0.0 发布证书 SHA-256：`c81fba346136341a683456cffdd500f757ece1632e2679236158b2bb110f3251`（4096-bit RSA / CN=All In Neo）。
- 发布包校验：`apksigner verify --verbose --print-certs app/build/outputs/apk/release/AllInNeo-release.apk`，并用 `aapt`/androguard 确认 package 为 `com.gaeul.allin.neo`、versionName 为 `2.0.0`。
- 在 arm64 Linux 主机上，Gradle 拉取的 x86_64 AAPT2 需要 qemu 包装；本地用 `-Pandroid.aapt2FromMavenOverride=/path/to/aapt2-shim/aapt2`。x86_64 GitHub Actions runner 不需要该参数。
