# Claude 工作台 Windows 客户端

已有工作台可以在客户端内检查更新，也可以[下载 1.2.164 离线更新包](https://raw.githubusercontent.com/enneliang-stack/claude-workbench-update/main/Claude工作台一键更新_1.2.164.zip)，解压后双击「一键更新.cmd」。

首次安装请到 [1.2.148 完整安装包发布页](https://github.com/enneliang-stack/claude-workbench-update/releases/tag/v1.2.148) 下载 `ClaudeWorkbench-Setup-1.2.148.exe`，运行前核对发布页中的 SHA-256。安装完成后，在客户端内检查更新即可升级到 1.2.164。

如果之前用过其他服务，又曾在旧安装器中跳过密钥设置，请在开始对话前打开「设置 DeepSeek API」，手动替换预填内容，保存自己的 DeepSeek 密钥。更新无法判断历史密钥的来源。

## 自动更新文件

- `latest.json` 包含客户端版本、更新说明、补丁地址和校验值。
- `patch-x.y.z.zip` 是从 1.0.0 起可用的累计补丁，由更新程序自动校验和安装。
