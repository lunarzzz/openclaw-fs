# openclaw-fs

腾讯音乐人场景下的 OpenClaw 实例仓库。

这个仓库不是 OpenClaw 源码仓，而是一套可部署的实例配置与扩展集合，目标是把通用 OpenClaw 底座收敛成一只可在飞书中运行的“小龙虾”助手。

## 仓库定位

- 提供一套面向腾讯音乐人场景的 OpenClaw 配置模板
- 内置飞书插件、本地欢迎消息插件、保活插件
- 保留 workspace 级人格、权限边界和运行规则
- 适合作为云端实例模板，而不是二次开发 OpenClaw 内核

## 主要内容

- `openclaw.example.json`
  安全版配置样例。用于云端部署或新环境初始化。
- `extensions/feishu-openclaw-plugin/`
  飞书接入插件，负责 channel、工具注册、OAuth、诊断命令。
- `extensions/feishu-greeting/`
  启动后向指定用户发送欢迎消息。
- `extensions/miaoda-keepalive/`
  事件采集/保活插件。
- `workspace/`
  助手人格、权限策略、行为边界和本地操作约束。
- `scripts/`
  本地启动、停止、重启脚本。

## 仓库不包含什么

- 不包含可直接使用的生产密钥
- 不包含可直接复用的设备身份和运行态状态
- 不建议把本地 `openclaw.json`、`identity/`、`devices/`、`agents/`、`.spark/` 提交到公共仓库

## 快速开始

### 1. 准备环境

- Node.js `22.16+`
- OpenClaw `2026.3.12+`
- Chromium/Chrome

示例：

```bash
npm install -g openclaw@2026.3.12
```

### 2. 准备配置

复制样例配置：

```bash
cp openclaw.example.json openclaw.json
```

然后根据你的环境修改：

- `secrets.providers.*.path`
- `agents.defaults.workspace`
- `browser.executablePath`
- `channels.feishu.allowFrom`
- `channels.feishu.appId`

### 3. 安装插件依赖

```bash
cd extensions/feishu-openclaw-plugin
npm install
cd ../..
```

### 4. 启动实例

使用项目内配置启动，不要误读 `~/.openclaw`：

```bash
export OPENCLAW_CONFIG_PATH=$PWD/openclaw.json
export OPENCLAW_STATE_DIR=$PWD
openclaw gateway run --port 18789
```

### 5. 验证

```bash
curl -I http://127.0.0.1:18789/
```

如果要做系统化部署，见 [docs/deployment.md](/Users/Apple/Documents/doc_macbook14/lunarzzz/openclaw-fs/docs/deployment.md)。

## 配置样例说明

`openclaw.example.json` 的目标是：

- 保留这只“小龙虾”的核心结构
- 去掉本地运行态文件和敏感值
- 给云主机部署留出明确替换位

需要你自行补齐的内容：

- 妙搭 provider key 文件
- 妙搭 secrets json 文件
- 飞书 `appId`
- owner `open_id`

## 推荐部署方式

推荐顺序：

1. 先用腾讯云 OpenClaw 一键部署拉起底座
2. 再把本仓库作为配置层覆盖进去
3. 修正路径、secrets 和浏览器
4. 最后恢复飞书欢迎消息、保活和其他高级能力

## 安全说明

这个仓库已经默认忽略以下高风险内容：

- `openclaw.json`
- `identity/`
- `devices/`
- `cron/jobs.json`
- `agents/`
- `.spark/`

如果你在本地生成了新的运行态文件，不要手工强制提交。
