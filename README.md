# NovaForge HA Relay

让 **NAT / Docker / WSL2 / VM** 等隔离网络下的 Home Assistant 实例，通过云中转 Relay 体系，**手机 HA 安卓版直达任何 HA**——不需要端口转发，不需要公网地址。

> 本仓库是独立的 Relay 小工具，与 NovaForge Studio 官网系统无关联。

---

## 架构

```
手机 HA 安卓版 ──HTTPS──▶ 云 Relay (server/index.js :8801)
                               │
                               ├─ SSE 长连（注册 / 心跳 / 下发请求）
                               │
                               ▼
                         Relay Agent (scripts/agent.js)
                               │
                               ├─ fetch http://127.0.0.1:8123  (本地直连 HA)
                               │
                               ▼
                         Home Assistant (Docker :8123)

数据流：
- 静态资源（大 JS/CSS）  : 手机 → Relay → HA_DIRECT_URL 直连 HA（秒出）
- API 请求 /api/*       : 手机 → Relay → SSE 下发 → Agent fetch HA → Agent 回传 → Relay → 手机
- WebSocket /api/ws     : 手机 → Relay 101 upgrade → Agent WS proxy (:18701) → HA WS
- OAuth /auth/*         : 混合（部分直连，部分 SSE 下发）
```

## 快速开始

### 1. 环境准备

- Node.js >= 18
- 一台能同时访问 **Relay** 和 **HA** 的机器（Agent 跑的地方）

### 2. 安装 & 配置

```bash
# 克隆
git clone https://github.com/231ljk/ha-relay.git
cd ha-relay

# 配置 Relay 密钥
cp server/.env.example server/.env
# 编辑 server/.env：
#   TOKEN_SECRET=your-secret-key-change-me
#   HA_DIRECT_URL=http://127.0.0.1:8123
#   HA_ACCESS_TOKEN=eyJhbGciOi...（HA 里 Long-Lived Access Token）
```

### 3. 启动守护（前台测试）

```bash
node scripts/run-daemon.js
```

看到以下输出就成功了：

```
╔══════════════════════════════════════════╗
║  NovaForge HA Relay DAEMON               ║
║  PID: xxxxx                               ║
╚══════════════════════════════════════════╝
[守护] 启动 Relay ...
[守护] 启动 Agent ...
NovaForge 服务已启动：http://127.0.0.1:8801
  HA 中转：已启用（开放注册）
  状态面板：http://127.0.0.1:8801/status
[Relay] Agent 上线: 52cec69d4d4e45378f57b77132131c9d NovaForge-Agent
[Relay] ✓ 已连接
```

### 4. 后台常驻（Windows）

```cmd
:: 方式 A：直接后台启动
node scripts/run-daemon.js

:: 方式 B：计划任务开机自启（需管理员）
scripts\install-daemon.cmd
```

### 5. 手机 HA 安卓版连接

| 字段 | 值 |
|---|---|
| 服务器地址 | `http://<Relay机器IP>:8801` |
| Long-Lived Token | HA 里生成的 JWT（Payload iss = nodeId） |

## 文件结构

```
ha-relay/
├── server/
│   ├── index.js        # Relay 服务器（HTTP + SSE + WS proxy + /status 面板）
│   ├── package.json
│   └── .env.example    # 配置模板
├── scripts/
│   ├── agent.js        # 轻量 Node CLI Agent，SSE 连 Relay 代理请求到 HA
│   ├── run-daemon.js   # 守护启动器，崩溃 3s 自动重启
│   ├── agent.env.example
│   ├── launch-daemon.cmd
│   └── install-daemon.cmd
└── .gitignore
```

## Agent CLI 参数

```bash
node scripts/agent.js \
  --relay-url https://relay.example.com:8801 \
  --ha-url http://127.0.0.1:8123 \
  --ha-token "eyJ..." \
  --node-id 52cec69d4d4e45378f57b77132131c9d   # 可选，没给就从 ha-token JWT 自动解析
```

也支持环境变量：`RELAY_URL` / `HA_URL` / `HA_TOKEN` / `NODE_ID`。

## 状态面板

浏览器打开 `http://127.0.0.1:8801/status` 可看到：

- Relay 运行状态（端口、Token Secret 脱敏显示）
- Agent 连接状态（在线时长、延迟）
- HA 完整公开信息（版本、位置、时区、组件数、设备分布）
- 所有数据 **100% 来自 HA API 实时抓取**，没有 mock 假数据
- 敏感信息严格脱敏：HA Token、密码、邮箱不会出现在面板

## 安全说明

- `.env` 文件（含真实 Token）**已被 .gitignore 排除**，不会被提交
- `/status` 是只读面板，没有任何写操作接口
- HA Access Token 仅在 Relay 进程内部使用，不会被转发给第三方
- Agent 与 Relay 通过 SSE 长连通信，不需要 Agent 有公网地址

## HTTP API

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/relay/peers` | 在线 Agent 节点列表 |
| GET | `/status/api` | 状态面板 JSON 数据 |
| GET | `/status` | 状态面板 HTML |
| POST | `/relay/response` | Agent 回传的代理请求响应 |
| POST | `/relay/pong` | Agent 心跳 |
| GET | `/relay/connect` | Agent SSE 注册入口 |

## Roadmap

> 有些功能可能暂时没人用、甚至不好用，但它们会让这款工具成为最好用的应用。

### Phase 1 · 当前（v0.1 — MVP）

- [x] HTTP API 全量反代（手机 HA 安卓版可连接）
- [x] SSE 长连 + Agent 心跳 + 守护进程
- [x] 状态面板 `/status`（100% 真实数据 + 隐私脱敏）
- [x] 崩溃自动重启（守护进程 3 秒拉起）
- [x] /relay/pong 心跳修复

### Phase 2 · 安全层（v0.2）

- [ ] **公网访问保护**：Relay 放公网时，入口弹"请输入密钥"或"切换为密码输入"两种选项
- [ ] **密钥生成器**：默认在局域网的控制面板里生成（不走公网），用户自己保管
- [ ] **会话令牌**：密钥校验通过后签发短期 JWT，每个请求自动校验
- [ ] **零信任加固**：Agent ↔ Relay 间每次请求都带签名，防止 replay
- [ ] **DDoS / 爆破防护**：速率限制 + IP 黑名单自动生成

### Phase 3 · 能力扩展（v0.3）

- [ ] **MCP Server**：Relay 本身作为 MCP server，把 HA 的 entities/services 暴露给 AI agent（支持 tool_call 直接开灯/查传感器）
- [ ] **多 HA 实例**：同一个 Relay 代理多个 HA，`/ha/{nodeId}/api/*` 路由
- [ ] **多用户隔离**：不同手机号/密钥对应不同 Agent，互相看不到
- [ ] **WebSocket 完整代理**：`/api/websocket` 101 upgrade → Agent WS proxy → HA WS
- [ ] **OAuth 完整代理**：`/auth/*` 全部走 SSE，不依赖直连

### Phase 4 · 公网即开即用（v0.4）

- [ ] **公网一键部署**：`npx ha-cloud-relay init` 生成 Dockerfile + docker-compose，用户 1 条命令上云
- [ ] **自动 TLS**：内置 ACME（Let's Encrypt）自动签发证书
- [ ] **自建 Relay 网络**：允许用户把 Relay 加入一个联邦节点池，Agent 就近连接
- [ ] **流量统计**：每个用户每天/每月用了多少请求、带宽，控制面板可视化

### Phase 5 · 长期（v1.0+）

- [ ] **Rust 重写**：Node.js 版跑通全链路后，核心代理/心跳/守护迁 Rust，性能 + 安全双重升级
- [ ] **WebAssembly Agent**：Agent 可以编译成 wasm，浏览器直接跑，不需要装 Node.js
- [ ] **跨协议桥接**：Matter / Z-Wave / Zigbee 设备通过 Relay 暴露成 HTTP/MCP，让非 HA 生态也能用
- [ ] **开源生态**：插件系统，第三方可以写自己的 Relay 中间件

## License

MIT
