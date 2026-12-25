# UHarness Release

公开分发 UHarness 桌面安装包与 core wheel 的发布仓（源码仍在私有仓 `bwtrobot/uharness`）。

## 当前版本

- **v1.0.0**（2026-12-25）
- 更新清单：[`releases/app-latest.json`](releases/app-latest.json)

## 已发布制品

| 平台 | 文件 | 状态 |
| --- | --- | --- |
| macOS Apple Silicon | `UHarness_1.0.0_aarch64.dmg` | 已发布 |
| Python wheel | `uharness-1.0.0-py3-none-any.whl` | 已发布 |
| Windows x64 (`.msi` / NSIS `.exe`) | — | 待 GitHub Actions 账单恢复后由 `desktop-build` 补齐 |
| Linux x64 (`.deb` / `.AppImage`) | — | 待 GitHub Actions 账单恢复后由 `desktop-build` 补齐 |

## 校验

```bash
cd releases/v1.0.0
shasum -a 256 -c SHA256SUMS
```

## 客户端更新检查

工作台「关于与诊断」或 CLI：

```bash
uharness update check --manifest-url https://raw.githubusercontent.com/bwtrobot/uharness-release/main/releases/app-latest.json
```

## 源码与问题反馈

- 源码：私有仓 `bwtrobot/uharness` tag `v1.0.0`
- Issue：请在源码仓或本仓 Releases 讨论区反馈
