# Handy Releases

此仓库仅用于分发 Handy 的正式打包产物（`DMG`、`SHA256SUMS`）以及 Sparkle 应用内更新所需的签名更新源（`appcast.xml`）。

- 应用内更新源：`https://github.com/chasonyu/handy-releases/releases/latest/download/appcast.xml`
- 发行版列表：<https://github.com/chasonyu/handy-releases/releases>

## 首次打开说明

Handy 使用固定的免费自签名证书签名，未经过 Apple 公证。首次从 DMG 安装并打开时，若 macOS Gatekeeper 拦截：

1. 在提示窗口点击「完成」或「好」。
2. 打开 **系统设置 → 隐私与安全性**，在下方找到 Handy 被阻止的提示，点击 **仍要打开** 即可。

请先使用 `shasum -a 256 -c SHA256SUMS` 校验下载文件的完整性；不要通过关闭系统全局 Gatekeeper 的方式绕过安全检查。
