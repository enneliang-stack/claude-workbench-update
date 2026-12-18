# Claude 工作台 Windows 客户端

## 更新到 1.2.178

先保存工作，等待运行中的任务结束。更新会关闭并重新打开工作台。

- **能看到更新按钮**时，点击「更新 v1.2.178」并确认。
- **旧版没有更新按钮**时，先双击安装目录中的「检查更新.cmd」。如果仍然失败，请[下载 1.2.178 离线更新包](https://raw.githubusercontent.com/enneliang-stack/claude-workbench-update/main/Claude工作台一键更新_1.2.178.zip)，完整解压到单独的文件夹，再双击「一键更新.cmd」。如果装在自定义目录或装了多个工作台，请将包含 `claude-gui` 的安装文件夹拖到「一键更新.cmd」上。
- **只想恢复旧版的在线检查**时，可[下载更新地址修复工具](https://raw.githubusercontent.com/enneliang-stack/claude-workbench-update/main/workbench-update-repair.zip)。解压后运行「修复工作台更新.cmd」，选中安装目录，再刷新桌面窗口。工具会备份原配置，只替换已知的旧镜像地址。修复后仍需联网下载更新。

1.2.169 起，桌面主窗口启动和恢复联网时会自动检查更新。只有检测到新版时才显示更新入口。网络异常会在后台重试。

1.2.176–1.2.178 更新：

- 结论和手机页补齐 Markdown 渲染：支持 http(s) 远程图、data 内嵌图和 SVG/BMP 本地图；支持白名单内联 HTML、details 折叠块、任务复选框、下划线强调、4 空格缩进代码块、mailto 与标题锚点/相对文件链接、裸 URL 自动链接；新增本地 Mermaid 图表与代码高亮。
- 新增网页/HTML 内嵌预览：仅限当前对话目录内的 HTML，使用随机临时会话和沙箱 iframe 隔离，不暴露工作台令牌；SVG 本地图经文件头校验并在响应中加 CSP 沙箱；图片自动预览优先级调整为 GIF → SVG → PNG → JPG → JPEG → WebP → BMP。
- Claude Code CLI 检测与升级改为多线路并行/测速并自动兜底（官方下载、官方 GCS、npm 官方源和 npmmirror / 腾讯云 / 华为云镜像），按最快可用线路下载并校验官方 SHA-256，失败自动切换；插件市场加载更快并保留上次成功列表，插件安装等 GitHub 操作按镜像线路兜底；手机安装包下载也支持 GitHub 代理线路、并行测速排序与失败切换。
- 手机页修复回合结束后阶段总结/大纲偶尔不收进「过程」栏的问题：任务结束或后台恢复确认完成后，即使正在看历史也会收进过程栏并保持当前阅读位置；电脑页会把当前可用的局域网地址同步回 App，配合新版 APK 在局域网内优先直连。
- 1.2.175 的残留代理环境变量回退、更新器 curl 通道与坏 IP 回退保持包含在累计补丁中。

已分别在 Windows PowerShell 5.1 和 PowerShell 7 中验证 1.2.178 的 CLI 升级线路与更新器测试；旧版 1.2.175 更新器可在隔离目录将 1.2.175 升级到 1.2.178。本次仅发布增量补丁和离线更新包，完整安装包仍为 1.2.175。

首次安装请到 [1.2.175 完整安装包发布页](https://github.com/enneliang-stack/claude-workbench-update/releases/tag/v1.2.175) 下载 `ClaudeWorkbench-Setup-1.2.175.exe`，运行前核对发布页中的 SHA-256。安装后按上面的步骤升级到 1.2.178。

如果之前用过其他服务，又曾在旧安装器中跳过密钥设置，请在开始对话前打开「设置 DeepSeek API」，手动替换预填内容，保存自己的 DeepSeek 密钥。更新无法判断历史密钥的来源。

## 自动更新文件

- `latest.json` 包含客户端版本、更新说明、补丁地址和校验值。
- `patch-x.y.z.zip` 是从 1.0.0 起可用的累计补丁，由更新程序自动校验和安装。

## 下载文件校验

| 文件 | SHA-256 |
| --- | --- |
| ClaudeWorkbench-Setup-1.2.175.exe | `63a0be4737ae8f5d921df7f3a3fb1a2156538d40a34639e5132de20228ab1194` |
| Claude工作台一键更新_1.2.178.zip | `e5727fad108aab445834efeb289eed1b59bbd473aaf9d3d69804dcf2d83f23c1` |
| workbench-update-repair.zip | `5c6b8d728c13e338777508f0d98f093995479c97fc4d1d13a973473eb441b0ee` |
