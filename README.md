# PandaTest Agent 部署指南

## 前置要求

- **Docker** >= 20.10（[安装 Docker](https://docs.docker.com/get-docker/)）
- **Docker Compose** >= 2.0（Docker Desktop 已自带）
- 宿主机需要有 Android / iOS 设备连接（如需使用设备测试功能）

## 快速开始

### 方式一：Docker Compose（推荐）

**1. 创建 `docker-compose.yml`**

```yaml
services:
  panda-agent:
    image: hanxuedong/pandatest-agent:latest
    container_name: pandatest-agent
    restart: unless-stopped
    ports:
      - "${PORT:-3011}:3011"
      - "15000-15999:15000-15999"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./logs:/app/logs
      - ./media:/app/media
    environment:
      - AGENT_NAME=${AGENT_NAME:-my-agent}
      - AGENT_KEY=${AGENT_KEY}
      - AGENT_HOST=${AGENT_HOST}
      - PORT=3011
      - LOG_LEVEL=${LOG_LEVEL:-INFO}
      - MASTER_URL=${MASTER_URL:-https://www.pandatest.net}
      - ANDROID_ADB_SERVER_HOST=host.docker.internal
      - ANDROID_ADB_SERVER_PORT=5037
      - ADB_HOST=host.docker.internal
      - USBMUXD_SOCKET_ADDRESS=${USBMUXD_SOCKET_ADDRESS:-host.docker.internal:27015}
      - GO_IOS_AGENT_HOST=host.docker.internal
      - GO_IOS_AGENT_PORT=60105
      - ZHIPUAI_API_KEY=${ZHIPUAI_API_KEY:-}
      - OPENROUTER_API_KEY=${OPENROUTER_API_KEY:-}
      - NVIDIA_API_KEY=${NVIDIA_API_KEY:-}
    extra_hosts:
      - "host.docker.internal:host-gateway"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3011/health"]
      interval: 30s
      timeout: 10s
      start_period: 40s
      retries: 3
```

**2. 创建 `.env` 文件**

```bash
# Agent 名称（在后台显示）
AGENT_NAME=my-agent

# Agent 认证密钥（从 PandaTest 后台获取）
AGENT_KEY=your_agent_key_here

# 本机局域网 IP（用于设备连接，不能用 localhost）
AGENT_HOST=192.168.1.100

# 日志级别: DEBUG, INFO, WARNING, ERROR
LOG_LEVEL=INFO

# PandaTest 后端地址（SaaS 用户无需修改）
MASTER_URL=https://www.pandatest.net

# ---- LLM API Keys（可选，用于 AI 测试功能）----
ZHIPUAI_API_KEY=
OPENROUTER_API_KEY=
NVIDIA_API_KEY=
```

**3. 启动**

```bash
docker compose up -d
```

**4. 查看状态**

```bash
# 查看运行状态
docker compose ps

# 查看日志
docker compose logs -f panda-agent

# 健康检查
curl http://localhost:3011/health
```

---

### 方式二：Docker Run

```bash
docker run -d \
  --name pandatest-agent \
  -p 3011:3011 \
  -p 15000-15999:15000-15999 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v $(pwd)/logs:/app/logs \
  -v $(pwd)/media:/app/media \
  -e AGENT_NAME=my-agent \
  -e AGENT_KEY=your_agent_key_here \
  -e AGENT_HOST=192.168.1.100 \
  -e PORT=3011 \
  -e LOG_LEVEL=INFO \
  -e MASTER_URL=https://www.pandatest.net \
  -e ANDROID_ADB_SERVER_HOST=host.docker.internal \
  -e ANDROID_ADB_SERVER_PORT=5037 \
  -e ADB_HOST=host.docker.internal \
  -e USBMUXD_SOCKET_ADDRESS=host.docker.internal:27015 \
  -e GO_IOS_AGENT_HOST=host.docker.internal \
  -e GO_IOS_AGENT_PORT=60105 \
  --add-host=host.docker.internal:host-gateway \
  --restart unless-stopped \
  hanxuedong/pandatest-agent:latest
```

---

## 环境变量说明

### 必填项

| 变量 | 说明 | 示例 |
|------|------|------|
| `AGENT_KEY` | Agent 认证密钥，从 [PandaTest 后台](https://www.pandatest.net/console/agents) 获取 | `sk_xxxx...` |
| `AGENT_HOST` | 本机局域网 IP，设备需要能访问此地址 | `192.168.1.100` |

### 可选项

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `AGENT_NAME` | Agent 在后台显示的名称 | `my-agent` |
| `PORT` | Agent 服务端口 | `3011` |
| `LOG_LEVEL` | 日志级别 | `INFO` |
| `MASTER_URL` | PandaTest 后端地址 | `https://www.pandatest.net` |
| `ZHIPUAI_API_KEY` | 智谱 AI API Key（AI 测试功能） | 空 |
| `OPENROUTER_API_KEY` | OpenRouter API Key（AI 测试功能） | 空 |
| `NVIDIA_API_KEY` | NVIDIA API Key（AI 测试功能） | 空 |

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
# 停止 Agent
docker compose down

# 重启 Agent
docker compose restart panda-agent

# 更新到最新版本
docker compose pull
docker compose up -d

# 查看实时日志
docker compose logs -f panda-agent

# 进入容器排查问题
docker exec -it pandatest-agent bash
```

---

## 端口说明

| 端口 | 用途 |
|------|------|
| `3011` | Agent HTTP 服务 + WebSocket |
| `15000-15999` | ADB USB-to-TCP 代理端口（远程调试用） |

---

## 常见问题

### Agent 无法连接后端

- 检查 `MASTER_URL` 是否正确
- 检查 `AGENT_KEY` 是否有效
- 检查网络是否能访问后端地址

### 设备无法被识别

- **Android**: 确认宿主机 `adb devices` 能看到设备
- **iOS**: 确认设备已信任此电脑，并检查 usbmuxd 是否正常
- 检查 `AGENT_HOST` 是否填写了正确的局域网 IP

### 健康检查失败

```bash
# 手动检查
curl http://localhost:3011/health

# 查看容器日志
docker compose logs panda-agent
```

### Docker socket 权限问题（Linux）

```bash
# 将当前用户加入 docker 组
sudo usermod -aG docker $USER

# 或调整 socket 权限
sudo chmod 666 /var/run/docker.sock
```

### WebSocket 连接失败（wss:// 不可用）

PandaTest 网页是 HTTPS，浏览器会强制使用 `wss://` 连接 Agent。若 Agent 只支持 HTTP，会报错：

```
WebSocket connection to 'wss://10.160.73.65:3011/ws/...' failed
```

**解决方案**：本项目已配置 Nginx 反向代理，在 Agent 前提供 HTTPS/WSS：

- `ssl/` 目录：自签名 SSL 证书（首次访问需在浏览器中信任）
- `nginx/` 目录：Nginx 配置
- 宿主机 3011 端口由 Nginx 监听（HTTPS），转发到 Agent

**首次使用**：必须让系统信任自签名证书，否则 PandaTest 网页（HTTPS）无法建立到 Agent 的 wss 连接。

**macOS 信任证书**（推荐）：

```bash
sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain ssl/cert.pem
```

执行后**重启浏览器**，再在 PandaTest 中尝试投屏。

**或手动添加**：双击 `ssl/cert.pem` → 在「钥匙串访问」中选中该证书 → 双击 → 展开「信任」→「使用此证书时」改为「始终信任」。

**更换 IP**：若 `AGENT_HOST` 变更，需重新生成证书：

```bash
cd ssl && openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout key.pem -out cert.pem \
  -subj "/CN=你的新IP" \
  -addext "subjectAltName=IP:你的新IP,IP:127.0.0.1,DNS:localhost"
```
