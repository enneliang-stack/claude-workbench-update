# Claude 工作台 · Windows 桌面版 Claude Code 客户端

把 Claude Code 装进图形界面的 AI 编程 / 办公工作台：多对话并行、运行中插话、过程折叠、截图与文档附件、费用统计，都在一个桌面窗口里完成。
可自由接入**官方 DeepSeek API**、**非官方中转站**（new-api / one-api 等）或任意兼容 Anthropic 协议的**自定义模型 API**。

## ⬇️ 下载完整安装包（Windows 10 / 11 x64）

**[ClaudeWorkbench-Setup-1.2.215.exe](https://github.com/enneliang-stack/claude-workbench-update/releases/download/v1.2.215/ClaudeWorkbench-Setup-1.2.215.exe)**（约 697 MB，v1.2.215，内置 Claude Code 2.1.356）

SHA-256：`24127c3ffcc22c7ed8d9cc3122d40feea02810e30a847ea5f264268a1193cc6e` · [Release 说明](https://github.com/enneliang-stack/claude-workbench-update/releases/tag/v1.2.215)

![Claude 工作台主界面](screenshots/main.png)

## 主要功能

- **多对话并行**：每个对话独立运行；任务运行中也能随时插话调整方向，切走再切回不断流。
- **模型与 API 自由接入**：官方 DeepSeek Key、非官方中转站、自定义 Anthropic 兼容接口。填接口地址即可获取模型列表、勾选多个模型并设定默认模型；支持保存多把 Key 一键切换、官方与中转站余额查询。
- **费用清晰**：每轮显示用时、tokens 与估算费用；官方 Key 按 DeepSeek 高峰 / 空闲价，中转站自动读取站点计费接口（或手动单价 / 官方价折扣），切换 Key 后历史费用不变。
- **完整的 Claude Code 能力**：读写代码、执行命令、联网搜索、MCP / 技能 / 插件管理；思考、命令、文件改动自动折叠成「过程」，结论下方列出编辑过的文件。
- **图片与文档**：粘贴或拖入截图，多张按序号查看大图；PDF / Word / PPT / Excel 可点「云解析」（官方 Key）。
- **长对话友好**：上下文自动压缩并提示占用、上滑自动加载更早消息、引用对话或选中文字。
- **手机远程与手机本机**：客户端内置「手机连接」（局域网 / Tailscale / 出门 IPv6 直连）；配套 [Android App](https://github.com/enneliang-stack/claude-workbench-remote) 还能在手机本地运行。
- **界面**：浅色 / 深色主题、Markdown 与代码高亮、Mermaid 图表、沙箱网页预览、可选桌宠、自动更新。
- **安装包内置**：Claude Code CLI 2.1.356、客户端运行环境、Git、Node.js；不含任何 API Key，首次启动填入自己的 Key 即可。

## 安装说明

- 系统要求 Windows 10 / 11 x64，安装到当前用户目录，无需管理员权限。
- 安装包未做数字签名，SmartScreen 提示时点「更多信息 → 仍要运行」。
- 安装时可填写自己的 API Key，也可点「稍后设置」，进入工作台后在界面里配置官方或非官方 Key。
- 保存 Key 会切换当前用户的 Claude Code 配置，安装器会先备份原配置。

## 更新到 1.2.216（已有用户）

先保存工作，等运行中的任务结束。更新会关闭并重新打开工作台。

- **能看到更新按钮**时，点「更新 v1.2.216」并确认。已装桌宠 0.4.7 的电脑会顺带升级桌宠到 0.4.8（约 72MB），已是最新或未安装桌宠则不会下载。
- **旧版没有更新按钮**时，先双击安装目录里的「检查更新.cmd」；仍失败可[下载 1.2.216 离线更新包](https://raw.githubusercontent.com/enneliang-stack/claude-workbench-update/main/Claude工作台一键更新_1.2.216.zip)（约 79MB，已含桌宠 0.4.8 包），完整解压到单独文件夹后双击「一键更新.cmd」。
- **只想恢复旧版的在线检查**时，可[下载更新地址修复工具](https://raw.githubusercontent.com/enneliang-stack/claude-workbench-update/main/workbench-update-repair.zip)，按提示选择安装目录。

### 本次更新（1.2.216）

- 顶部标题区版式微调：标题与下方文件夹/上下文占用行的行间距调整为 5px，占用行在标题字底部至顶栏底部之间居中；路径与占用圆环间距 18px。
- 修复高分屏（系统缩放 125% 及以上）下上下文占用百分比数字比圆环略偏下的问题，按缩放倍率做 1px 内垂直校正，数字与圆环视觉对齐，深色/浅色主题一致。
- 更新并重启工作台后生效。

## 自动更新文件

- `latest.json`：客户端版本、更新说明、补丁 / 桌宠包地址和校验值。
- `patch-x.y.z.zip`：从 1.0.0 起可用的累计补丁，由更新程序自动校验安装。
- `dsh-pet-x.y.z.zip`：独立桌宠更新包（素材较大，单独下载）。
- 完整安装包放在 [Releases](https://github.com/enneliang-stack/claude-workbench-update/releases) 中。

## 下载文件校验（SHA-256）

| 文件 | SHA-256 |
| --- | --- |
| ClaudeWorkbench-Setup-1.2.215.exe | `24127c3ffcc22c7ed8d9cc3122d40feea02810e30a847ea5f264268a1193cc6e` |
| Claude工作台一键更新_1.2.216.zip | `1100d12dc94fea6a69ee6b3cc46c82064360a7abcf4ef7c2ded4f73dcbc35bf7` |
| dsh-pet-0.4.8.zip | `8e18979c4d890e4a08ad28fbd7b0030a10156d7632b79cff783769e718e454af` |
| patch-1.2.216.zip | `8346fdf491607fc18838307ad30410a68eec779d4c6fc07eb51651fa05b445b4` |
| workbench-update-repair.zip | `5c6b8d728c13e338777508f0d98f093995479c97fc4d1d13a973473eb441b0ee` |

## 相关仓库

- 手机 App（Android 完整包 / 精简包）：[claude-workbench-remote](https://github.com/enneliang-stack/claude-workbench-remote)
- 本仓库只存放 Windows 客户端的安装包、更新包和更新清单，不含源码。
