# PandaTest Agent 部署指南

## 前置要求

- **Docker** >= 20.10（[安装 Docker](https://docs.docker.com/get-docker/)）
- **Docker Compose** >= 2.0（Docker Desktop 已自带）
- **Tailscale 账号**（免费，[注册](https://login.tailscale.com/start)）
- 宿主机需要有 Android / iOS 设备连接（如需使用设备测试功能）

## 快速开始

### 一、获取 Tailscale Auth Key

1. 登录 [Tailscale Admin Console](https://login.tailscale.com/admin/settings/keys)
2. 点击 **Generate auth key**
3. 勾选 **Reusable**（可重复使用），建议同时勾选 **Ephemeral**
4. 在 [DNS 设置](https://login.tailscale.com/admin/dns) 中启用 **HTTPS Certificates**

### 二、配置 .env

```bash
cp .env.example .env
```

编辑 `.env`，填入必要信息：

```bash
AGENT_NAME=my-agent
AGENT_KEY=sk_xxxx                          # 从 PandaTest 后台获取
AGENT_HOST=my-agent.your-tailnet.ts.net    # 首次可随意填，部署后更新
TS_AUTHKEY=tskey-auth-xxxxx                # 上一步获取的 Auth Key
```

### 三、一键部署

```bash
docker compose up -d
```

完成！Tailscale 会自动：
- 分配 `*.ts.net` 域名
- 申请 Let's Encrypt 可信证书
- 提供 HTTPS/WSS 反向代理
- 到期前自动续签证书

### 四、查看 Tailscale 域名

首次部署后，查看分配的域名：

```bash
docker exec pandatest-ts tailscale status
```

输出中会显示类似 `my-agent.tail12345.ts.net` 的域名。将此域名更新到 `.env` 的 `AGENT_HOST`，然后重启：

```bash
docker compose restart panda-agent
```

### 五、在 PandaTest 中使用

在 PandaTest 后台填入 Agent 连接地址：

```
wss://my-agent.tail12345.ts.net
```

端口 443（标准 HTTPS），无需指定端口号，浏览器零警告。

---

## 环境变量说明

### 必填项

| 变量 | 说明 | 示例 |
|------|------|------|
| `AGENT_KEY` | Agent 认证密钥，从 [PandaTest 后台](https://www.pandatest.net/console/agents) 获取 | `sk_xxxx...` |
| `AGENT_HOST` | Tailscale 域名 | `my-agent.tail12345.ts.net` |
| `TS_AUTHKEY` | Tailscale Auth Key，从 [Admin Console](https://login.tailscale.com/admin/settings/keys) 获取 | `tskey-auth-xxxxx` |

### 可选项

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `AGENT_NAME` | Agent 名称（同时作为 Tailscale 主机名） | `my-agent` |
| `LOG_LEVEL` | 日志级别 | `INFO` |
| `MASTER_URL` | PandaTest 后端地址 | `https://www.pandatest.net` |
| `ZHIPUAI_API_KEY` | 智谱 AI API Key（AI 测试功能） | 空 |
| `OPENROUTER_API_KEY` | OpenRouter API Key（AI 测试功能） | 空 |
| `NVIDIA_API_KEY` | NVIDIA API Key（AI 测试功能） | 空 |

---

## 架构说明

```
浏览器 (wss://)
    │
    ▼ port 443, HTTPS (Let's Encrypt 证书)
┌───────────────┐
│   ts-proxy    │  Tailscale Serve (自动 TLS 终止 + 反向代理)
│  (Tailscale)  │
└───────┬───────┘
        │ http://127.0.0.1:3011 (共享网络命名空间)
        ▼
┌───────────────┐
│  panda-agent  │  Agent 服务 (HTTP)
│               │
└───────────────┘
```

- **ts-proxy**：运行 Tailscale，通过 `tailscale serve` 提供 HTTPS 反向代理
- **panda-agent**：通过 `network_mode: service:ts-proxy` 与 ts-proxy 共享网络
- 证书由 Tailscale 自动管理（Let's Encrypt 签发，自动续签），无需手动操作

---

## 设备连接

### Android 设备

1. 宿主机安装 ADB 并启动 ADB Server：

```bash
adb start-server
```

2. USB 连接 Android 设备，确认设备已识别：

```bash
adb devices
```

3. Agent 会自动通过 TCP 连接宿主机的 ADB Server（端口 5037）

### iOS 设备

**方式一：Docker Desktop + Mobile Docker Extension（推荐）**

1. 在 Docker Desktop 中安装 [Mobile Docker Extension](https://hub.docker.com/extensions/aluedeke/mobile-docker-extension)
2. USB 连接 iOS 设备
3. Agent 会自动通过 usbmuxd socket 连接设备

**方式二：TCP 连接**

1. 宿主机安装并运行 usbmuxd 代理
2. 在 `.env` 中配置 `USBMUXD_SOCKET_ADDRESS`

---

## 常用操作

```bash
# 停止所有服务
docker compose down

# 重启 Agent
docker compose restart panda-agent

# 更新到最新版本
docker compose pull
docker compose up -d

# 查看实时日志
docker compose logs -f panda-agent

# 查看 Tailscale 状态
docker exec pandatest-ts tailscale status

# 进入容器排查问题
docker exec -it pandatest-agent bash
```

---

## 端口说明

| 端口 | 用途 |
|------|------|
| `443` | HTTPS/WSS（Tailscale Serve 自动管理） |
| `15000-15999` | ADB USB-to-TCP 代理端口（远程调试用） |

---

## 常见问题

### Tailscale 容器无法连接

```bash
# 查看 Tailscale 日志
docker compose logs ts-proxy

# 检查 Auth Key 是否有效
# 确认在 https://login.tailscale.com/admin/settings/keys 中 Key 未过期
```

### AGENT_HOST 不知道填什么

首次部署时 `AGENT_HOST` 可以随意填写，启动后运行：

```bash
docker exec pandatest-ts tailscale status
```

找到域名后更新 `.env` 并重启 `docker compose restart panda-agent`。

### Agent 无法连接后端

- 检查 `MASTER_URL` 是否正确
- 检查 `AGENT_KEY` 是否有效
- 检查网络是否能访问后端地址

### 设备无法被识别

- **Android**: 确认宿主机 `adb devices` 能看到设备
- **iOS**: 确认设备已信任此电脑，并检查 usbmuxd 是否正常

### 健康检查失败

```bash
# 手动检查
docker exec pandatest-agent curl -f http://localhost:3011/health

# 查看容器日志
docker compose logs panda-agent
```

### Docker socket 权限问题（Linux）

```bash
sudo usermod -aG docker $USER
sudo chmod 666 /var/run/docker.sock
```

### 浏览器需要安装 Tailscale 吗？

**是的**，访问 `*.ts.net` 域名需要浏览器所在的机器也加入了同一个 Tailscale 网络。安装 Tailscale 客户端并登录同一账号即可。

如果需要让未安装 Tailscale 的设备也能访问，可以在 Tailscale Admin Console 中为该节点开启 [Funnel](https://tailscale.com/kb/1223/funnel)（将服务暴露到公网）。
