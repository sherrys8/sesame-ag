# GitHub Actions 配置说明

本项目使用 GitHub Actions 自动构建、签名并通过 Telegram 推送 APK。
以下 Secrets / Variables 需要在仓库 `Settings → Secrets and variables → Actions` 中配置。

## Secrets（保密，写入后不可见）

| 名称 | 说明 | 来源 |
| --- | --- | --- |
| `ANDROID_SIGNING_KEY` | JKS 签名文件的 Base64 文本 | `D:\AI\签名文件\main\jks-base64.txt` 中的 Base64 主体（不含首行密码说明） |
| `ANDROID_KEY_ALIAS` | 密钥别名 | `sherrymain` |
| `ANDROID_KEYSTORE_PASSWORD` | 密钥库口令 | `sherrys724` |
| `ANDROID_KEY_PASSWORD` | 密钥口令 | `sherrys724` |
| `TELEGRAM_BOT_TOKEN` | Telegram Bot Token | `D:\AI\签名文件\telegram.txt` 中 `token=` 后的值 |
| `TELEGRAM_CHAT_ID` | 接收推送的 Chat ID | `D:\AI\签名文件\telegram.txt` 中 `chat_id=` 后的值 |

## Variables（公开可见）

| 名称 | 说明 | 值 |
| --- | --- | --- |
| `SIGNING_CERT_SHA256` | 签名证书 SHA-256 指纹（64 位无冒号大写） | `CFB96A886667819A79B891FF0096C1024FE682D3A8777832CFE65F0F12AC89AB` |

## 触发方式

- 向 `dev` 或 `main` 分支 push 代码时自动构建。
- 也可在 Actions 页面手动点击 **Run workflow** 触发。

## 构建产物

- 签名后的 5 个 ABI APK（arm64-v8a / armeabi-v7a / x86 / x86_64 / universal）+ SHA256SUMS，作为 Artifact 上传（保留 30 天）。
- 构建结果通知 + APK 文件会推送到配置的 Telegram 会话。

## 与上游保持同步

已配置 `upstream` 远端指向 `Sesame-AG/Sesame-AG`。同步最新 dev 分支：

```bash
git fetch upstream dev
git merge upstream/dev
```
