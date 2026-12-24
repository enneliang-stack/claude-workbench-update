# Claude 工作台 Windows 客户端

## 更新到 1.2.203

先保存工作，等待运行中的任务结束。更新会关闭并重新打开工作台。

- **能看到更新按钮**时，点击「更新 v1.2.203」并确认。已安装桌宠 0.4.7 的电脑会顺带下载桌宠更新包（约 72MB）升级到 0.4.8；桌宠已是最新或未安装桌宠时不会下载。下载时更新窗口会显示百分比进度条；网速过慢时会自动跳过桌宠更新，下次检查更新再试。
- **旧版没有更新按钮**时，先双击安装目录中的「检查更新.cmd」。如果仍然失败，请[下载 1.2.203 离线更新包](https://raw.githubusercontent.com/enneliang-stack/claude-workbench-update/main/Claude工作台一键更新_1.2.203.zip)（约 79MB，已包含桌宠 0.4.8 更新包），完整解压到单独的文件夹，再双击「一键更新.cmd」。如果装在自定义目录或装了多个工作台，请将包含 `claude-gui` 的安装文件夹拖到「一键更新.cmd」上。
- **只想恢复旧版的在线检查**时，可[下载更新地址修复工具](https://raw.githubusercontent.com/enneliang-stack/claude-workbench-update/main/workbench-update-repair.zip)。解压后运行「修复工作台更新.cmd」，选中安装目录，再刷新桌面窗口。工具会备份原配置，只替换已知的旧镜像地址。修复后仍需联网下载更新。

1.2.169 起，桌面主窗口启动和恢复联网时会自动检查更新。只有检测到新版时才显示更新入口。网络异常会在后台重试。

### 本次更新

- 修复更新窗口里下载 Claude Code CLI 时没有进度条和百分比的问题：CLI 升级步骤直接在同一更新窗口里显示下载进度，并自动探测 npm 镜像安装包的总大小，下载时显示进度条和百分比。
- 更新并重启工作台后生效。

本次提供累计补丁、独立桌宠更新包和离线更新包，完整安装包仍为 1.2.175。

首次安装请到 [1.2.175 完整安装包发布页](https://github.com/enneliang-stack/claude-workbench-update/releases/tag/v1.2.175) 下载 `ClaudeWorkbench-Setup-1.2.175.exe`，运行前核对发布页中的 SHA-256。安装后按上面的步骤升级到 1.2.203。

如果之前用过其他服务，又曾在旧安装器中跳过密钥设置，请在开始对话前打开「设置 DeepSeek API」，手动替换预填内容，保存自己的 DeepSeek 密钥。更新无法判断历史密钥的来源。

## 自动更新文件

- `latest.json` 包含客户端版本、更新说明、补丁地址、桌宠更新包地址和校验值。
- `patch-x.y.z.zip` 是从 1.0.0 起可用的累计补丁，由更新程序自动校验和安装。
- `dsh-pet-x.y.z.zip` 是独立桌宠更新包（只含桌宠版本号与动画素材），更新程序根据本机桌宠版本决定是否下载。

## 下载文件校验

| 文件 | SHA-256 |
| --- | --- |
| ClaudeWorkbench-Setup-1.2.175.exe | `63a0be4737ae8f5d921df7f3a3fb1a2156538d40a34639e5132de20228ab1194` |
| Claude工作台一键更新_1.2.203.zip | `2d9b2e166fa184aeddd46345ff211e90daea5eeab76e50ce6d1d0cd2050adaee` |
| dsh-pet-0.4.8.zip | `8e18979c4d890e4a08ad28fbd7b0030a10156d7632b79cff783769e718e454af` |
| patch-1.2.203.zip | `1f3d50d1cf1783771e5aab517a64088250d4fd7311d01be81a8a5d4db6d1e89d` |
| workbench-update-repair.zip | `5c6b8d728c13e338777508f0d98f093995479c97fc4d1d13a973473eb441b0ee` |
