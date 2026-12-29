<div align="center">

# Wee Harness

面向机器人研发的 AI 桌面工作台

在同一个窗口里与模型对话、编辑项目文件、查看子任务和设备状态。

**[下载 macOS 版](https://github.com/gugugaga1010/Wee-Harness-Releases/releases/download/v1.0.1/Wee-Harness-1.0.1-macOS-arm64.zip)**　 · 　**[下载 Windows 版](https://github.com/gugugaga1010/Wee-Harness-Releases/releases/download/v1.0.1/Wee-Harness-1.0.1-Windows-x64-Setup.exe)**

[版本说明](https://github.com/gugugaga1010/Wee-Harness-Releases/releases/tag/v1.0.1)　 · 　[所有版本](https://github.com/gugugaga1010/Wee-Harness-Releases/releases)　 · 　[问题反馈](https://github.com/gugugaga1010/Wee-Harness-Releases/issues)

</div>

## 下载 1.0.1 正式版

| 系统 | 安装包 | 安装方式 |
| --- | --- | --- |
| macOS 26 及以上 · Apple Silicon | [ZIP · 约 68 MiB](https://github.com/gugugaga1010/Wee-Harness-Releases/releases/download/v1.0.1/Wee-Harness-1.0.1-macOS-arm64.zip) | 解压后将 Wee Harness 拖入「应用程序」 |
| Windows 11 · x64 | [Setup.exe · 约 45 MiB](https://github.com/gugugaga1010/Wee-Harness-Releases/releases/download/v1.0.1/Wee-Harness-1.0.1-Windows-x64-Setup.exe) | 运行安装程序，完成后从开始菜单打开。需要 Microsoft Edge WebView2 Runtime |

> macOS 使用本地签名，未经 Apple 公证。Windows 安装程序未使用发布者证书签名，尚未在 Windows 实机验证。系统可能提示无法验证开发者。
>
> 本仓库仅提供桌面版下载和更新说明。Releases 中的 **Source code** 是此发布仓库的快照，不含桌面应用。

<details>
<summary>如何校验下载的文件？</summary>

将 [SHA256SUMS.txt](https://github.com/gugugaga1010/Wee-Harness-Releases/releases/download/v1.0.1/SHA256SUMS.txt) 与安装包放到同一目录，在该目录打开终端。

**macOS**

```sh
grep -F '  Wee-Harness-1.0.1-macOS-arm64.zip' SHA256SUMS.txt | shasum -a 256 -c -
```

**Windows PowerShell**

```powershell
$file = 'Wee-Harness-1.0.1-Windows-x64-Setup.exe'
$hash = (Get-FileHash $file -Algorithm SHA256 -ErrorAction Stop).Hash.ToLowerInvariant()
(Get-Content .\SHA256SUMS.txt) -contains "$hash  $file"
```

macOS 应显示 `OK`，Windows 应显示 `True`。如果结果不符，请勿运行该文件。

</details>

## 1.0.1 更新

- **模型选择**　点击输入框右下角的模型名，按服务商筛选、搜索或收藏模型。面板会显示当前模型支持的推理强度、速度和上下文设置。
- **会话权限**　修复切回会话后「仅可查看」变成「工作区内修改」的问题。若旧会话仍显示「工作区内修改」，请重新选择一次「仅可查看」。
- **macOS 附件**　修复用 `⌘⇧G` 跳转到文件后，「打开」按钮偶尔仍为灰色的问题。

## 第一次使用

1. 打开 **设置 → 模型与账户**，添加自己的模型服务，测试连接并选择默认模型。模型调用可能产生费用。
2. 在左侧选择工作区并新建会话。点击输入框右下角的模型名，在面板底部检查当前会话的权限。
3. 试着输入「请概括这个项目的目录结构，先不要改文件」。在右侧 **工作区** 打开文件，核对回答中提到的内容。

## 工作台里有什么

| 入口 | 可以做什么 |
| --- | --- |
| 对话与轨迹 | 回看压缩前的消息，检查工具调用，复制完整会话 ID |
| 文件与变更 | 在多个文件之间切换，编辑代码、查看改动、预览图片和 Markdown |
| Agents · 子智能体 | 查看已加载会话记录里的任务分派、执行状态和结果。当前为只读视图 |
| 设置 → MCP | 添加本地或远程工具服务，查看授权状态和工具列表 |
| 设备 Hub | 选择本会话使用的设备，查看实时电量、激光扫描和离线设备的最后一帧 |
| 学习中心 | 按工作区查看复盘建议，确认并启用可复用的技能 |

## 反馈问题

请在 [Issues](https://github.com/gugugaga1010/Wee-Harness-Releases/issues/new) 附上应用版本、操作系统、复现步骤，以及期望和实际结果。这里是公开仓库，请勿发布 API Key、授权链接、内网地址或未脱敏的日志和截图。
