# DeYao 桌面端发布中心

DeYao 跨平台桌面工作台（多 Agent 世界语言引擎 · 剧本转分镜 · 爆款小剧场 · 全集资产提取与画布交付）。

## 一、v1.0.0 三端安装包下载

前往 [Releases 页面](https://github.com/sbww2019-cmd/Der/releases/tag/v1.0.0) 或点击下方对应平台直链下载：

| 系统与芯片 | 安装包 | 体积 | SHA256（前16位） |
|---|---|---:|---|
| macOS (Apple Silicon / M系列) | [DeYao-1.0.0-mac-arm64.dmg](https://github.com/sbww2019-cmd/Der/releases/download/v1.0.0/DeYao-1.0.0-mac-arm64.dmg) | 98.4 MB | `32c9f75f32189cad...` |
| macOS (Intel 处理器) | [DeYao-1.0.0-mac-x64.dmg](https://github.com/sbww2019-cmd/Der/releases/download/v1.0.0/DeYao-1.0.0-mac-x64.dmg) | 105.9 MB | `6c3d256c759e59c5...` |
| Windows 64位（安装版） | [DeYao-1.0.0-win-x64.exe](https://github.com/sbww2019-cmd/Der/releases/download/v1.0.0/DeYao-1.0.0-win-x64.exe) | 80.8 MB | `6b8814f96d3a27b2...` |
| Windows 64位（绿色免装版） | [DeYao-1.0.0-win-x64.zip](https://github.com/sbww2019-cmd/Der/releases/download/v1.0.0/DeYao-1.0.0-win-x64.zip) | 109.6 MB | `c9fd2a0057417a57...` |

## 二、开箱即用 · 无需预先安装 Go 或 Node

- **免装 Go**：DeYao 服务端已通过 `CGO_ENABLED=0` 静态编译内置在安装包中，目标电脑无需安装 Go 即可直接启动。
- **免装 Node**：桌面端默认复用内置 Node 引擎，开箱即可运行全部加密 `.pcs` 商业套件与插件脚本。
- **一键自动下载独立运行时**：打开软件 **设置中心 → 环境与更新**，支持国内镜像优先一键自动下载安装独立新版 **Node.js** 与 **Go** 工具链（免管理员权限，实时进度显示）。

## 三、双层热更新

- **商业 Skill 零重启热更新**：在 **设置中心 → 环境与更新** 点击「一键热更新 Skill」，自动从 `sbww2019-cmd/skills` 拉取最新 `.pcs` 套件，经 SHA256 + AES-256-GCM 验签写入用户目录即时生效，无需重启软件。
- **客户端主程序更新检测**：在 **设置中心 → 环境与更新** 点击「检查线上更新」，自动比对本仓库最新 Release 并匹配当前平台架构安装包。

## 四、首次安装提示

- **macOS**：首次打开如系统提示「无法验证开发者」，请右键点击 `DeYao.app` 选择 **打开**；或终端执行 `xattr -cr /Applications/DeYao.app` 后双击启动。
- **Windows**：如 SmartScreen 提示「Windows 已保护你的电脑」，点击「更多信息」→「仍要运行」即可。
