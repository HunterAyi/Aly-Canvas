# Aly 画布

Aly 画布是一款在 Windows 电脑上运行的免费 AI 创作软件。你可以从一句故事梗概开始，和小 A 一起写剧本、拆分镜，把人物、场景和声音连到对应的镜头上，再把生成的片段放进多轨时间线剪辑。

**0.8.9** · [查看本版更新](https://github.com/HunterAyi/Aly-Canvas/releases/tag/v0.8.9) · [软件主页](https://www.aly18.com) · [反馈问题](https://github.com/HunterAyi/Aly-Canvas/issues)

## 下载与更新

**已安装 GitHub 正式版 0.8.8？** 在画布里按版本提醒更新，只需下载约 **72.6 MiB**。请先保存工程，等生成任务结束，再按画布提示退出并完成更新。

首次安装任选一种方式。两种方式安装的是同一正式版，以后都可以在画布里更新。

| 安装方式 | 下载量 | 怎么安装 |
| --- | ---: | --- |
| [下载 Windows x64 在线安装器](https://github.com/HunterAyi/Aly-Canvas/releases/download/v0.8.9/AlyCanvas-Windows-x64-Setup.exe) | 约 32.1 GiB | 建议预留 64 GiB。运行安装器，选择新建的空文件夹。下载中断后，重新打开安装器，选择原位置继续。 |
| 网盘完整包 | 约 30.0 GiB | 完整解压 `ALY-Canvas-0.8.9-Release.zip`，运行 `ALY-089\ALY安装.exe`，选择同一磁盘上的另一个空文件夹。压缩包也放在该盘时，下载前建议预留 75 GiB。 |

安装进度到 100% 后，点「打开软件」。如果电脑上还有早期版本，请先导出工程、从托盘退出旧版，并给同名桌面快捷方式改名。新版安装完成后再导入工程。

## 用一张画布做一段短片

1. **写剧本，拆分镜。** 在剧本模式里和小 A 一起打磨故事，再用「全能创作」规划镜头。已有素材也可以直接拖进画布。
2. **给镜头配参考。** 把人物照和场景图连到镜头卡片上，先生成站位图，确认人物位置，再生成视频。还可以用上一镜的尾帧作为下一镜的起点。
3. **配音和剪辑。** 用本地模型抠图、配音，也可以从视频里分离音频，修剪或变速，再到多轨时间线上对齐画面和声音。

## 费用与资料

Aly 画布是公益项目，软件免费使用，工程保存在本机。使用在线模型时，在「API 设置」里添加自己的服务商地址和 API Key，拉取并选择模型。提交时，服务商会收到相应的提示词和参考素材，费用按所选服务商的规则结算。

Codex 接入默认关闭。如需开启，请先在「通用设置」中核对授权范围，初始选项为「全部工程」。

## 校验与反馈

安装器会验证版本清单签名和文件完整性。当前安装器没有 Windows 发布者签名，系统可能显示「未知发布者」。可用 PowerShell 的 `Get-FileHash` 核对下载文件的 SHA256。

- [GitHub 附件校验表](https://github.com/HunterAyi/Aly-Canvas/releases/download/v0.8.9/SHA256SUMS.txt)
- 网盘完整包 SHA256 为 `aa99c759ad1565b5b3e3576b50f2847de6e62b9d799dd5cb9e06fc1849a8ef01`。

遇到问题，欢迎在 [GitHub Issues](https://github.com/HunterAyi/Aly-Canvas/issues) 留下版本号、操作步骤和报错截图。请遮住 API Key、账号和私人素材。

Aly 画布自有源码暂未开放。

[作者 HunterAyi](https://github.com/HunterAyi) · [第三方组件与许可](THIRD_PARTY_NOTICES.md)
