# PAOS 朋友版 · 公开下载仓库

本仓库仅用于发布 **PAOS 朋友版（Windows 10/11 x64 便携包）** 的可执行压缩包、SHA256 校验文件与使用说明。

## 最新版本
- **v9.0.0**：前往 [Releases / v9.0.0](https://github.com/Zc2875/PAOS-Releases/releases/tag/v9.0.0) 下载 `PAOS-P9-Friend-Windows-x64.zip` 与 `PAOS-P9-Friend-Windows-x64.zip.sha256`。

## 快速开始
1. 在 PowerShell 中核对压缩包校验值：
   ```powershell
   Get-FileHash .\PAOS-P9-Friend-Windows-x64.zip -Algorithm SHA256
   ```
   确认与 `PAOS-P9-Friend-Windows-x64.zip.sha256` 一致。
2. 将压缩包**完整解压**到本机可写的个人目录（勿在压缩包内或同步盘/公共目录直接运行）。
3. 双击 `PAOS.exe` 启动；如遇环境或 WebView2 兼容问题，可使用同目录的 `兼容启动.cmd` 或 `浏览器启动.cmd`。

## 重要说明
- **运行平台**：仅支持 Windows 10/11 x64，程序未签名。
- **账号与额度**：本程序不提供任何账号、模型或额度。可离线使用项目管理；如需对话或协作，请自行安装并登录 Codex、DeepSeek Harness（DSH，仅支持 DeepSeek Account）或 Antigravity（Agy）CLI，调用会消耗各自额度。
- **本地数据**：数据、缓存与日志保存在程序旁的 `LocalData` 目录（本机明文存储），请勿转发使用后的整个文件夹。
