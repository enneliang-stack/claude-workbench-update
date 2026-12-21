# Claude 工作台 Windows 客户端

## 更新到 1.2.187

先保存工作，等待运行中的任务结束。更新会关闭并重新打开工作台。

- **能看到更新按钮**时，点击「更新 v1.2.187」并确认。
- **旧版没有更新按钮**时，先双击安装目录中的「检查更新.cmd」。如果仍然失败，请[下载 1.2.187 离线更新包](https://raw.githubusercontent.com/enneliang-stack/claude-workbench-update/main/Claude工作台一键更新_1.2.187.zip)，完整解压到单独的文件夹，再双击「一键更新.cmd」。如果装在自定义目录或装了多个工作台，请将包含 `claude-gui` 的安装文件夹拖到「一键更新.cmd」上。
- **只想恢复旧版的在线检查**时，可[下载更新地址修复工具](https://raw.githubusercontent.com/enneliang-stack/claude-workbench-update/main/workbench-update-repair.zip)。解压后运行「修复工作台更新.cmd」，选中安装目录，再刷新桌面窗口。工具会备份原配置，只替换已知的旧镜像地址。修复后仍需联网下载更新。

1.2.169 起，桌面主窗口启动和恢复联网时会自动检查更新。只有检测到新版时才显示更新入口。网络异常会在后台重试。

### 本次更新

- 手机连接弹窗新增「出门 5G 加速：IPv6 直连」：自动检测电脑网卡 IPv6、公网 IPv6 以及手机当前是直连还是中继；网卡 IPv6 被关闭时可点「开启 IPv6 直连」一键开启（会弹一次管理员确认，点「是」即可）。
- 修复只更新客户端后，终端直接运行 claude 时自动压缩点仍停在旧的约 86.7 万 token 的问题：工作台启动时会把 ~/.claude/settings.json 里 DeepSeek 配置的 modelSettings.deepseek-flash.autoCompactWindow 对齐为 545,000（原文件会先备份）。
- 桌宠观感更新（本机已有桌宠 0.4.7 会自动重打补丁，无需重装）：切换动画不再闪烁、重影；待机不再整段循环左右张望，改为正面站姿定格 + 轻微呼吸 + 随机眨眼；待机站姿与常见动作首尾帧对齐，切换时不再显得头大；待机休息 2~6 秒；连续工具调用时工作状态动画不再频繁闪烁。
- 更新并重启工作台后生效。

本次提供累计补丁和离线更新包，完整安装包仍为 1.2.175。

首次安装请到 [1.2.175 完整安装包发布页](https://github.com/enneliang-stack/claude-workbench-update/releases/tag/v1.2.175) 下载 `ClaudeWorkbench-Setup-1.2.175.exe`，运行前核对发布页中的 SHA-256。安装后按上面的步骤升级到 1.2.187。

如果之前用过其他服务，又曾在旧安装器中跳过密钥设置，请在开始对话前打开「设置 DeepSeek API」，手动替换预填内容，保存自己的 DeepSeek 密钥。更新无法判断历史密钥的来源。

## 自动更新文件

- `latest.json` 包含客户端版本、更新说明、补丁地址和校验值。
- `patch-x.y.z.zip` 是从 1.0.0 起可用的累计补丁，由更新程序自动校验和安装。

## 下载文件校验

| 文件 | SHA-256 |
| --- | --- |
| ClaudeWorkbench-Setup-1.2.175.exe | `63a0be4737ae8f5d921df7f3a3fb1a2156538d40a34639e5132de20228ab1194` |
| Claude工作台一键更新_1.2.187.zip | `36b85d0b02f51e6b8f3555b39ef2baf8fe04a21cfc2865c3c9b3956d4c909339` |
| workbench-update-repair.zip | `5c6b8d728c13e338777508f0d98f093995479c97fc4d1d13a973473eb441b0ee` |
