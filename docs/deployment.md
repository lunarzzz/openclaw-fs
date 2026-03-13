# Deployment Guide

## 目标

把这个仓库作为一套 OpenClaw 实例模板部署到云主机，并让它使用仓库内的 `openclaw.json`，而不是默认的 `~/.openclaw/openclaw.json`。

## 适用场景

- 腾讯云 Lighthouse / CVM
- Ubuntu / Debian 系 Linux 主机
- 单实例部署
- 以飞书为主要入口

## 前置条件

- 已安装 Node.js `22.16+`
- 已安装 OpenClaw CLI
- 已安装 Chromium 或 Chrome
- 已准备妙搭模型密钥和飞书应用密钥

## 推荐目录结构

```text
/srv/openclaw-fs
├── openclaw.example.json
├── openclaw.json
├── secrets/
│   ├── miaoda-provider-key
│   └── miaoda-openclaw-secrets.json
├── workspace/
├── extensions/
└── scripts/
```

## 第一步：部署代码

```bash
git clone git@github.com:lunarzzz/openclaw-fs.git /srv/openclaw-fs
cd /srv/openclaw-fs
```

## 第二步：生成实际配置

```bash
cp openclaw.example.json openclaw.json
mkdir -p /srv/openclaw-fs/secrets
```

然后修改 `openclaw.json` 中这些字段：

- `secrets.providers.miaoda-provider.path`
- `secrets.providers.miaoda-secret-provider.path`
- `agents.defaults.workspace`
- `browser.executablePath`
- `channels.feishu.allowFrom`
- `channels.feishu.appId`

## 第三步：准备 secrets

示例：

```bash
mkdir -p /srv/openclaw-fs/secrets
chmod 700 /srv/openclaw-fs/secrets
```

需要准备：

- `/srv/openclaw-fs/secrets/miaoda-provider-key`
- `/srv/openclaw-fs/secrets/miaoda-openclaw-secrets.json`

其中 `miaoda-openclaw-secrets.json` 至少要包含：

- `/models_providers_miaoda_headers_x_api_key`
- `/channels_feishu_app_secret`
- `/gateway_auth_token`

## 第四步：安装插件依赖

```bash
cd /srv/openclaw-fs/extensions/feishu-openclaw-plugin
npm install
cd /srv/openclaw-fs
```

## 第五步：启动

显式指定配置和状态目录：

```bash
cd /srv/openclaw-fs
export OPENCLAW_CONFIG_PATH=$PWD/openclaw.json
export OPENCLAW_STATE_DIR=$PWD
openclaw gateway run --port 18789
```

## 第六步：验证

### 端口

```bash
curl -I http://127.0.0.1:18789/
```

### 日志

启动日志中不应出现：

- `required secrets are unavailable`
- `Cannot find module`
- `failed to load from extensions/...`

### 飞书

在飞书内验证：

- `/feishu start`
- owner DM 发起一条普通消息

## 推荐的首发收敛配置

第一次上线建议：

- `plugins.entries.feishu-greeting.enabled = false`
- `plugins.entries.miaoda-keepalive.enabled = false`
- `channels.feishu.groupPolicy = "allowlist"`
- `channels.feishu.dmPolicy = "allowlist"`

先证明主链路可用，再逐步恢复增强能力。

## systemd 示例

`/etc/systemd/system/openclaw-lobster.service`

```ini
[Unit]
Description=OpenClaw Lobster
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/srv/openclaw-fs
Environment=OPENCLAW_CONFIG_PATH=/srv/openclaw-fs/openclaw.json
Environment=OPENCLAW_STATE_DIR=/srv/openclaw-fs
ExecStart=/usr/bin/env openclaw gateway run --port 18789
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

启用：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now openclaw-lobster
sudo systemctl status openclaw-lobster
```

## 常见问题

### 1. 启动时读到了 `~/.openclaw`

原因：
- 没有设置 `OPENCLAW_CONFIG_PATH`
- 没有设置 `OPENCLAW_STATE_DIR`

### 2. 插件加载失败

优先检查：

- `extensions/feishu-openclaw-plugin/node_modules` 是否完整
- 是否已执行 `npm install`

### 3. secrets 不可用

优先检查：

- 文件是否存在
- 路径是否和 `openclaw.json` 一致
- 文件权限是否允许运行用户读取

### 4. 浏览器不可用

优先检查：

- `browser.executablePath` 是否为真实路径
- 主机是否已安装 Chromium/Chrome
