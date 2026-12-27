# Aly画布

在一张画布上编排剧本、图片、视频和音频。把人物和场景拖到画布，连到镜头卡片作为参考，生成后就能在多轨里剪辑、配音。

**0.8.8 正式版** · [本版变化](https://github.com/HunterAyi/Aly-Canvas/releases/tag/v0.8.8) · [软件主页](https://www.aly18.com)

## 安装

[下载 Windows x64 安装器](https://github.com/HunterAyi/Aly-Canvas/releases/download/v0.8.8/AlyCanvas-0.8.8-Windows-x64-Setup.exe) · [附件校验表](https://github.com/HunterAyi/Aly-Canvas/releases/download/v0.8.8/SHA256SUMS.txt)

1. 先保存工程，等正在生成的任务结束，从系统托盘退出旧版。若桌面已有「Aly画布」快捷方式，先给旧快捷方式改名。
2. 运行 `AlyCanvas-0.8.8-Windows-x64-Setup.exe`，选择一个新的空目录，例如 `D:\AlyCanvas`。如已安装 0.8.5 或 0.8.8 测试版，请保留原目录和资料，另选位置全新安装。需要迁移的工程可先在旧版导出，之后在新版导入并核对素材。
3. 安装器会从 GitHub 分批下载约 **32.1 GiB**，建议目标盘预留 **52 GiB**。只需手动下载上面的 EXE。可以暂停下载，中断后重新打开同一个安装器并选择原安装位置继续。

安装器会校验组件清单和文件摘要。此版本没有 Windows 发布者代码签名，系统可能提示未知发布者。可用 PowerShell 的 `Get-FileHash` 核对下载文件的 SHA256。

## 从第一个工程开始

- 在首页新建工程，拖入图片或视频。双击画布空白处创建卡片，再把参考素材连到卡片上。
- 使用在线生成前，在 API 设置里添加自己的连接和 KEY，拉取并选择模型。在线服务会接收提交的提示词和所选素材，可能按使用量收费。费用和任务状态以服务商记录为准。
- 可以使用本地抠图、标注、音频分离和多轨剪辑。需要外部协作时，可在设置里管理 Codex 接入，开启前请核对工程授权范围。
- 关闭网页后，画布仍在系统托盘运行。点击托盘图标可重新打开，从托盘菜单退出可结束后台程序。

## 更新与反馈

0.8.8 是新安装起点。后续可从软件中的版本提醒查看变化和下载大小。遇到问题，请在 [Issues](https://github.com/HunterAyi/Aly-Canvas/issues) 附上版本、操作步骤和脱敏报错。请遮住 KEY、账号和私人素材。

本仓库提供安装文件、更新清单和第三方材料。Aly 自有源码暂未开放。见 [第三方组件与许可](THIRD_PARTY_NOTICES.md)。
