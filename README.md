# UHarness Release

公开分发 UHarness 桌面安装包与 core wheel 的发布仓。

> **运维边界说明**：本仓 `releases/v1.0.0` 仅通过变更 `088` 修正已发布清单元数据（精确 `kind`/`arch`、补 `publishedAt`、规范化 `pendingArtifacts`），**不改动原 `v1.0.0` 标签及两件已发布制品的二进制字节与 `SHA256SUMS`**；未来新增新版本制品须走独立新版本发布与授权推送流程，二者严格分离。未获明确授权前不执行远端推送。

## 当前版本

- **v1.0.0**（2026-12-25，源仓标签解引用提交 `9265822`）
- 更新清单：[`releases/app-latest.json`](releases/app-latest.json)
- 版本固化清单：[`releases/v1.0.0/app-latest.json`](releases/v1.0.0/app-latest.json)

## 已发布原始制品与摘要（只读基线）

| 平台 | 文件 | 大小（字节） | SHA-256 | 状态 |
| --- | --- | --- | --- | --- |
| macOS Apple Silicon (`darwin/arm64`) | `UHarness_1.0.0_aarch64.dmg` | `163021010` | `b59dec7969265597a3d437bf1ec4e40dc62e7eb76e0bd979bb58089678b8112b` | 已发布（仅 ad-hoc 签名，未公证） |
| Python wheel (`any/any`) | `uharness-1.0.0-py3-none-any.whl` | `2213257` | `f3751b23e48b709b6233bf030633b1a8987960c73c1ef384980c704e1b1e7877` | 已发布（见下方 Linux 限制） |
| Windows `x86_64` (`.msi` / NSIS `.exe`) | — | — | — | 待 GitHub Actions 账单恢复后补齐 |
| Linux `x86_64` (`.deb` / `.AppImage`) | — | — | — | 待 GitHub Actions 账单恢复后补齐 |
| macOS Intel (`darwin/x86_64`) | — | — | — | 待受支持 Intel runner 或 L3 实机补齐 |

## 已知限制（v1.0.0 必读）

1. **原版 v1.0.0 应用内默认检查更新不可用**：原版 `v1.0.0` 客户端默认清单地址错误指向 `bwtrobot/uharness-plugins`，请使用下方**手动下载入口**或显式指定本仓清单地址；应用内默认地址检查须待后续客户端版本（变更 `086`）发布后方可使用。
2. **暂停推荐原版 `v1.0.0` wheel 用于 Linux 沙箱任务**：已发布的 `uharness-1.0.0-py3-none-any.whl` 尚未包含源仓后续 `ac6cdc6` 与 `085` Linux `bwrap`/Landlock/`seccomp` 修复，仅修正清单元数据无法修复该 wheel 内代码；Linux 沙箱场景请等待包含完整修复的更高版本。
3. **macOS `UHarness_1.0.0_aarch64.dmg` 未经 Apple 公证**：包内 `UHarness.app` 当前为 ad-hoc 签名（`spctl` 默认拒绝），常规可信首装需待后续正式 Apple Developer ID 签名、公证与装订。
4. **v1 OTA 安全信任模型**：当前仅依赖 HTTPS 传输、制品 SHA-256 流式校验与发布仓 ACL，尚未提供发布者 Ed25519 非对称清单签名与自动覆写更新器（规划至后续变更 `089`）。
5. **原版缺包界面回退说明**：原版 v1.0.0 工作台在目标平台无原生包时存在前端首项回退偏差，请严格按宿主平台与运行形态核对文件名后再下载，勿在容器或非匹配平台运行不兼容安装器（该偏差由后续变更 `086` 修复）。

## 校验

```bash
cd releases/v1.0.0
shasum -a 256 -c SHA256SUMS
```

## 原版 v1.0.0 手动升级与失败恢复

1. **手动检查 / 获取入口**：
   - 浏览器手动访问 Releases 页：`https://github.com/bwtrobot/uharness-release/releases`
   - 或使用原版工作台「设置 → 关于与诊断」/ CLI 显式填写受控 HTTPS 清单地址（本仓公开清单经授权推送后生效）：
     ```bash
     uharness update check --manifest-url https://raw.githubusercontent.com/bwtrobot/uharness-release/main/releases/app-latest.json
     ```
2. **升级前备份**：
   - 先完全退出正在运行的 UHarness 桌面应用或后端服务，确认 `.writer.lock` 已释放；
   - 完整备份用户主目录 `UHARNESS_HOME`（默认 `~/.uharness`，包含数据库、配置文件、授权与插件目录）以及当前可执行版本/安装器，避免同版本号覆盖安装。
3. **手动安装与核验**：
   - 下载与当前运行形态和平台架构一致、版本号严格更高的新版制品，先对照对应版本的 `SHA256SUMS` 校验摘要；
   - 安装并启动新版本，核对已有会话记录、配置、已安装插件与权限边界均完整无损。
4. **失败恢复**：
   - 若新版本无法打开已迁移主目录或运行异常，请立即完全退出新版本；
   - 卸载/切回原版本客户端，并将升级前备份的 `UHARNESS_HOME` 与原版本**成对离线恢复**；切勿为绕过启动失败而放宽沙箱或授权策略。

## 源码与问题反馈

- 源码：私有仓 `bwtrobot/uharness` tag `v1.0.0`
- Issue：请在源码仓或本仓 Releases 讨论区反馈
