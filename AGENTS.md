# All In Neo 维护说明

- 本项目是 All In 的**独立 UI 改版分支**：网关、账号、路由、用量与隐私实现来自上游 All In；请保留上游 `LICENSE` 与第三方声明。
- 应用身份：名称 `All In Neo`，包名 `com.gaeul.allin.neo`，与 `com.gaeul.allin` 的 All In 可同时安装。不要把 applicationId 改回旧值。
- 界面代码全部在 `app/src/main/assets/dashboard.html`。Neo 主题是文件末尾的 `<style id="neo-ui-style">` 与 `<script id="neo-ui-script">` 两段；如需调整视觉，只改这两段或同文件内的品牌字串，**不要改动既有元素 id、onclick、`window.AllInNative` 桥方法**，否则会破坏原有逻辑。
- 动效必须同时尊重 `@media (prefers-reduced-motion: reduce)` 与 `html[data-motion="reduced"]`（应用内「弱动效模式」）。
- 构建需要：JDK 17、Android SDK `platforms;android-37.0`、`build-tools;37.0.0`、仓库自带 Gradle 9.3.1 / AGP 9.1.1。`settings.gradle` 已把阿里云 Maven 镜像放在官方源之前，官方源保留为回退。
- 在 arm64 Linux 主机上，如果 x86_64 AAPT2 无法直接执行，用 `-Pandroid.aapt2FromMavenOverride=/path/to/aapt2` 指向 qemu 包装器；x86_64 CI 不受影响。
- 发布签名读取 `ALLIN_KEYSTORE`、`ALLIN_KEYSTORE_PASS`、`ALLIN_KEY_ALIAS`、`ALLIN_KEY_PASS` 环境变量。私密密钥不进入仓库、Issue 或日志；签名说明见 `docs/RELEASE_SIGNING.md`。
