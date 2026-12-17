# Claude 工作台 Windows 客户端

## 更新到 1.2.175

先保存工作，等待运行中的任务结束。更新会关闭并重新打开工作台。

- **能看到更新按钮**时，点击「更新 v1.2.175」并确认。
- **旧版没有更新按钮**时，先双击安装目录中的「检查更新.cmd」。如果仍然失败，请[下载 1.2.175 离线更新包](https://raw.githubusercontent.com/enneliang-stack/claude-workbench-update/main/Claude工作台一键更新_1.2.175.zip)，完整解压到单独的文件夹，再双击「一键更新.cmd」。如果装在自定义目录或装了多个工作台，请将包含 `claude-gui` 的安装文件夹拖到「一键更新.cmd」上。
- **只想恢复旧版的在线检查**时，可[下载更新地址修复工具](https://raw.githubusercontent.com/enneliang-stack/claude-workbench-update/main/workbench-update-repair.zip)。解压后运行「修复工作台更新.cmd」，选中安装目录，再刷新桌面窗口。工具会备份原配置，只替换已知的旧镜像地址。修复后仍需联网下载更新。

1.2.169 起，桌面主窗口启动和恢复联网时会自动检查更新。只有检测到新版时才显示更新入口。网络异常会在后台重试。

1.2.175 修复代理软件关闭后残留的 HTTP(S)_PROXY、ALL_PROXY 和 NODE_USE_ENV_PROXY 环境变量导致对话卡住、更新检测失败和本机功能异常：外部请求在代理不可用时自动回退直连，本机回环请求始终直连；代理可用时仍按原方式使用代理，NO_PROXY 继续生效。更新器读取清单、测速和下载补丁改用系统自带 curl，绕开单个不可达 IP，系统代理失效时自动回退直连。

已分别在 Windows PowerShell 5.1 和 PowerShell 7 中验证 1.2.175 的残留代理回退与更新器 curl 通道；旧版 1.2.174 更新器可在隔离目录将 1.2.174 升级到 1.2.175；完整安装包已同步更新到 1.2.175。

首次安装请到 [1.2.175 完整安装包发布页](https://github.com/enneliang-stack/claude-workbench-update/releases/tag/v1.2.175) 下载 `ClaudeWorkbench-Setup-1.2.175.exe`，运行前核对发布页中的 SHA-256。安装后按上面的步骤升级。

如果之前用过其他服务，又曾在旧安装器中跳过密钥设置，请在开始对话前打开「设置 DeepSeek API」，手动替换预填内容，保存自己的 DeepSeek 密钥。更新无法判断历史密钥的来源。

## 自动更新文件

- `latest.json` 包含客户端版本、更新说明、补丁地址和校验值。
- `patch-x.y.z.zip` 是从 1.0.0 起可用的累计补丁，由更新程序自动校验和安装。

## 下载文件校验

| 文件 | SHA-256 |
| --- | --- |
| ClaudeWorkbench-Setup-1.2.175.exe | `63a0be4737ae8f5d921df7f3a3fb1a2156538d40a34639e5132de20228ab1194` |
| Claude工作台一键更新_1.2.175.zip | `1d242b00992c0b5bbcb7ff176aced914dd26210f1897ded58b787481e7a56440` |
| workbench-update-repair.zip | `5c6b8d728c13e338777508f0d98f093995479c97fc4d1d13a973473eb441b0ee` |
