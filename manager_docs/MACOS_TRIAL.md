# 在 Mac 上安装 PPT Toolbox 1.31.30

适用于 Apple Silicon（M 系列）和 macOS 14 及以上。Intel 暂无安装包。应用自带 Python 和 Electron；使用原生编辑与预览还需安装 Microsoft PowerPoint。

1. 在[独立测试版发行页](https://github.com/sj18259360196-source/PPTToolbox/releases/tag/macos-trial-v1.31.30-20261212)下载 [DMG](https://github.com/sj18259360196-source/PPTToolbox/releases/download/macos-trial-v1.31.30-20261212/PPTToolbox-1.31.30-arm64-trial.dmg) 和 SHA256SUMS.txt。运行下面的命令，比对 DMG 对应的完整摘要。若不同，请勿安装。
2. 退出旧版工具箱，备份旧应用和重要项目。打开 DMG，将 PPT Toolbox 拖入“应用程序”，推出磁盘映像，从“应用程序”启动。
3. 此包使用临时签名，未经过 Apple 公证。若 macOS 阻止打开，仅在来源与摘要均已确认后，按系统提示在“系统设置 → 隐私与安全性”中单独允许该应用。不要关闭系统安全保护。受管理设备可能需要管理员批准。
4. 核对版本、项目位置与原有设置。数据目录为 `~/Library/Application Support/PPTToolbox`，不要删除它。升级采用手动安装，不走 Windows 更新渠道。

```sh
shasum -a 256 "$HOME/Downloads/PPTToolbox-1.31.30-arm64-trial.dmg"
```

## 第一次试做

先在制作准备页设置一个空的项目目录。需要制作 Agent 时，到 Agent 接入页复制接入提示词，交给支持本机命令或 MCP 的客户端。Mac 新配置默认关闭受管执行；确认客户端可信后，在设置中按需开启，并单独确认项目授权。已保存的设置优先。测试版使用包内 Python 直连，外置监督进程需要 Developer ID。

用一张不含敏感信息的参考图试做。极速版适合先出首版，标准版适合日常制作，精修版适合需要逐项检查的复杂页面。分别新建项目，检查提示词中的档位、交付文件、重开后的可编辑性和页图。精简与完整只改变提示词的展开程度。

预览需要在 PowerPoint 的缓存中创建临时导出目录。若出现访问其他应用数据的提示，请核对应用来源。无法访问时会停止导出；编辑副本可能已经保存，请先核对副本。不要为了预览关闭系统安全保护。

仅在测试副本上试用 PowerPoint 编辑。首次控制 PowerPoint 时，按系统提示确认自动化权限。页图由 PowerPoint 导出 PDF 后用 PDFium 转为 PNG；不支持直接原生 PNG 导出、精确文本边界测量及部分 Windows COM 编辑。若结果未知，先检查已生成的副本和诊断，不要重复提交写入。

遇到问题请记录 Mac 芯片、系统和 PowerPoint 版本、操作及错误原文。分享前删除项目内容、账户信息和密钥。
