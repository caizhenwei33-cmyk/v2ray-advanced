# V2Ray Advanced Configuration Tutorial / V2Ray 高级配置教程

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **Language:** English | [中文](#chinese-section)

---

<a name="chinese-section"></a>

# V2Ray 高级配置教程

## 📋 目录 / Table of Contents

- [English](#english)
  - [1. Introduction](#1-introduction)
  - [2. Architecture & Principles](#2-architecture--principles)
  - [3. Installation](#3-installation)
  - [4. Advanced Configuration](#4-advanced-configuration)
  - [5. Common Commands](#5-common-commands)
  - [6. FAQ](#6-faq)
- [中文](#chinese-section)
  - [1. 简介](#1-简介)
  - [2. 架构与原理](#2-架构与原理)
  - [3. 安装方式](#3-安装方式)
  - [4. 高级配置](#4-高级配置)
  - [5. 常用命令](#5-常用命令)
  - [6. 常见问题](#6-常见问题)
- [Support / 支持](#-支持--support)

---

<a name="english"></a>

## 1. Introduction

**V2Ray** is the core project of Project V, a platform for building advanced network proxies. It provides multiple transport protocols, routing capabilities, and flexible traffic processing. This tutorial covers advanced V2Ray configurations including multi-protocol servers, routing rules, TLS/WebSocket, CDN proxying, and performance tuning.

**Key Features:**
- Multiple inbound/outbound protocols (VMess, VLESS, Trojan, Shadowsocks, Socks, HTTP)
- Flexible routing with conditional matching
- TLS termination and WebSocket transport
- mKCP and QUIC support for unstable networks
- Load balancing and failover
- Traffic statistics and API control

---

## 2. Architecture & Principles

### Core Concepts

| Concept / 概念 | Description / 说明 |
|---|---|
| **Inbound** | Entry point for incoming connections |
| **Outbound** | Exit point for outgoing traffic |
| **Routing** | Rules-based traffic dispatch engine |
| **Transport** | Wire protocol (TCP, mKCP, WebSocket, HTTP/2, QUIC, gRPC) |
| **Proxy** | Protocol handler (VMess, VLESS, Trojan, Shadowsocks) |
| **Policy** | Connection management (timeout, buffer) |
| **DNS** | DNS resolution and routing optimization |

### Traffic Flow / 流量流向

```
Client App → V2Ray Client (Inbound) → Routing → Outbound Proxy → Internet
                                                      ↓
                                            Fallback / Direct
```

### Protocol Comparison / 协议对比

| Protocol | Encryption | Obfuscation | Speed | Recommended Use |
|---|---|---|---|---|
| VMess | AES-128-GCM / ChaCha20-Poly1305 | Auto | ★★★★ | General proxy |
| VLESS | None (transport-level) | None | ★★★★★ | With TLS |
| Trojan | TLS + Password | TLS | ★★★★ | Anti-censorship |
| Shadowsocks | AEAD | Optional | ★★★★ | Lightweight |

---

## 3. Installation

### 3.1 Docker Installation (Recommended)

```bash
# Pull the official image
docker pull v2fly/v2fly-core

# Create config directory
mkdir -p /etc/v2ray

# Run with config file
docker run -d \
  --name v2ray \
  --restart unless-stopped \
  -v /etc/v2ray:/etc/v2ray \
  -p 10086:10086 \
  v2fly/v2fly-core \
  run -c /etc/v2ray/config.json

# Using docker-compose
cat > docker-compose.yml << 'EOF'
version: '3.8'
services:
  v2ray:
    image: v2fly/v2fly-core
    container_name: v2ray
    restart: unless-stopped
    volumes:
      - ./config:/etc/v2ray
    ports:
      - "10086:10086"
      - "443:443"
    command: run -c /etc/v2ray/config.json
EOF

docker-compose up -d
```

### 3.2 Native Installation (Linux)

```bash
# Install script (official)
bash <(curl -L https://raw.githubusercontent.com/v2fly/fhs-install-v2ray/master/install-release.sh)

# Or manually
VERSION=$(curl -s https://api.github.com/repos/v2fly/v2ray-core/releases/latest | grep tag_name | cut -d'"' -f4)
wget https://github.com/v2fly/v2ray-core/releases/download/${VERSION}/v2ray-linux-64.zip
unzip v2ray-linux-64.zip -d /usr/local/bin/v2ray
mkdir -p /etc/v2ray /var/log/v2ray
cp /usr/local/bin/v2ray/*.json /etc/v2ray/

# Create systemd service
cat > /etc/systemd/system/v2ray.service << 'EOF'
[Unit]
Description=V2Ray Service
Documentation=https://www.v2fly.org/
After=network.target nss-lookup.target

[Service]
User=nobody
CapabilityBoundingSet=CAP_NET_ADMIN CAP_NET_BIND_SERVICE
AmbientCapabilities=CAP_NET_ADMIN CAP_NET_BIND_SERVICE
NoNewPrivileges=true
ExecStart=/usr/local/bin/v2ray/v2ray run -config /etc/v2ray/config.json
Restart=on-failure
RestartPreventExitStatus=23
LimitNPROC=500
LimitNOFILE=1000000

[Install]
WantedBy=multi-user.target
EOF

systemctl enable v2ray
systemctl start v2ray
```

---

## 4. Advanced Configuration

### 4.1 Multi-Protocol Server with TLS + WebSocket

**config.json** — Server side:

```json
{
  "log": {
    "loglevel": "warning",
    "access": "/var/log/v2ray/access.log",
    "error": "/var/log/v2ray/error.log"
  },
  "inbounds": [
    {
      "port": 443,
      "protocol": "vless",
      "settings": {
        "clients": [
          {
            "id": "UUID-GENERATE-ME",
            "flow": "xtls-rprx-vision",
            "email": "user1@example.com"
          }
        ],
        "decryption": "none",
        "fallbacks": [
          {
            "dest": 8080,
            "xver": 1
          },
          {
            "path": "/vmess",
            "dest": 10010,
            "xver": 1
          },
          {
            "path": "/trojan",
            "dest": 10020,
            "xver": 1
          }
        ]
      },
      "streamSettings": {
        "network": "tcp",
        "security": "tls",
        "tlsSettings": {
          "certificates": [
            {
              "certificateFile": "/etc/v2ray/cert.pem",
              "keyFile": "/etc/v2ray/key.pem"
            }
          ],
          "alpn": ["h2", "http/1.1"]
        }
      },
      "sniffing": {
        "enabled": true,
        "destOverride": ["http", "tls"]
      }
    },
    {
      "port": 10010,
      "listen": "127.0.0.1",
      "protocol": "vmess",
      "settings": {
        "clients": [
          {
            "id": "UUID-GENERATE-ME",
            "alterId": 0,
            "security": "auto"
          }
        ]
      },
      "streamSettings": {
        "network": "ws",
        "wsSettings": {
          "path": "/vmess"
        }
      },
      "sniffing": {
        "enabled": true,
        "destOverride": ["http", "tls"]
      }
    },
    {
      "port": 10020,
      "listen": "127.0.0.1",
      "protocol": "trojan",
      "settings": {
        "clients": [
          {
            "password": "YOUR_TROJAN_PASSWORD",
            "level": 0,
            "email": "trojan@example.com"
          }
        ],
        "fallbacks": [
          {
            "dest": 8080
          }
        ]
      },
      "streamSettings": {
        "network": "ws",
        "wsSettings": {
          "path": "/trojan"
        }
      }
    },
    {
      "port": 10086,
      "protocol": "shadowsocks",
      "settings": {
        "method": "aes-256-gcm",
        "password": "YOUR_SS_PASSWORD",
        "network": "tcp,udp",
        "level": 0
      }
    }
  ],
  "outbounds": [
    {
      "protocol": "freedom",
      "settings": {}
    },
    {
      "protocol": "blackhole",
      "settings": {},
      "tag": "blocked"
    }
  ],
  "routing": {
    "rules": [
      {
        "type": "field",
        "ip": ["geoip:private"],
        "outboundTag": "blocked"
      }
    ],
    "domainStrategy": "AsIs"
  },
  "dns": {
    "servers": [
      "https://dns.google/dns-query",
      "localhost"
    ]
  },
  "policy": {
    "levels": {
      "0": {
        "handshake": 4,
        "connIdle": 300,
        "uplinkOnly": 1,
        "downlinkOnly": 1,
        "statsUserUplink": true,
        "statsUserDownlink": true,
        "bufferSize": 10240
      }
    },
    "system": {
      "statsInboundUplink": true,
      "statsInboundDownlink": true
    }
  },
  "stats": {},
  "api": {
    "tag": "api",
    "services": ["HandlerService", "LoggerService", "StatsService"]
  }
}
```

### 4.2 Routing Rules — Traffic Splitting

Route traffic based on destination:

```json
{
  "routing": {
    "domainStrategy": "IPIfNonMatch",
    "rules": [
      {
        "type": "field",
        "domain": [
          "geosite:google",
          "geosite:youtube",
          "geosite:twitter",
          "geosite:facebook",
          "geosite:github"
        ],
        "outboundTag": "proxy"
      },
      {
        "type": "field",
        "ip": [
          "geoip:us",
          "geoip:jp",
          "geoip:sg"
        ],
        "outboundTag": "proxy"
      },
      {
        "type": "field",
        "domain": [
          "geosite:cn",
          "geosite:china-mainland"
        ],
        "outboundTag": "direct"
      },
      {
        "type": "field",
        "ip": ["geoip:cn"],
        "outboundTag": "direct"
      },
      {
        "type": "field",
        "protocol": ["bittorrent"],
        "outboundTag": "blocked"
      }
    ]
  },
  "outbounds": [
    {
      "protocol": "vmess",
      "settings": {
        "vnext": [{
          "address": "YOUR_SERVER",
          "port": 443,
          "users": [{"id": "UUID"}]
        }]
      },
      "tag": "proxy"
    },
    {
      "protocol": "freedom",
      "settings": {},
      "tag": "direct"
    },
    {
      "protocol": "blackhole",
      "settings": {},
      "tag": "blocked"
    }
  ]
}
```

### 4.3 mKCP Configuration (Unstable Networks)

Optimized for packet loss / high latency:

```json
{
  "streamSettings": {
    "network": "kcp",
    "kcpSettings": {
      "mtu": 1350,
      "tti": 20,
      "uplinkCapacity": 12,
      "downlinkCapacity": 100,
      "congestion": true,
      "readBufferSize": 2,
      "writeBufferSize": 2,
      "header": {
        "type": "wechat-video"
      },
      "seed": "my-encryption-seed"
    }
  }
}
```

### 4.4 gRPC Transport Configuration

```json
{
  "streamSettings": {
    "network": "grpc",
    "grpcSettings": {
      "serviceName": "v2ray-grpc",
      "multiMode": true,
      "idle_timeout": 60,
      "health_check_timeout": 20,
      "permit_without_stream": false,
      "initial_windows_size": 0
    },
    "security": "tls",
    "tlsSettings": {
      "serverName": "YOUR_DOMAIN",
      "certificates": [...]
    }
  }
}
```

### 4.5 Reverse Proxy (CDN Integration)

Route V2Ray behind Cloudflare or other CDN:

```json
{
  "inbounds": [{
    "port": 443,
    "protocol": "vless",
    "settings": {
      "clients": [{
        "id": "UUID",
        "flow": "xtls-rprx-vision"
      }],
      "decryption": "none"
    },
    "streamSettings": {
      "network": "ws",
      "security": "tls",
      "tlsSettings": {
        "serverName": "YOUR_DOMAIN",
        "certificates": [...]
      },
      "wsSettings": {
        "path": "/websocket",
        "headers": {
          "Host": "YOUR_DOMAIN"
        }
      }
    }
  }]
}
```

### 4.6 Load Balancing & Failover

```json
{
  "outbounds": [
    {
      "protocol": "vmess",
      "settings": {
        "vnext": [{
          "address": "server1.example.com",
          "port": 443,
          "users": [{"id": "UUID1"}]
        }]
      },
      "tag": "server1"
    },
    {
      "protocol": "vmess",
      "settings": {
        "vnext": [{
          "address": "server2.example.com",
          "port": 443,
          "users": [{"id": "UUID2"}]
        }]
      },
      "tag": "server2"
    },
    {
      "protocol": "freedom",
      "tag": "direct"
    }
  ],
  "routing": {
    "domainStrategy": "AsIs",
    "balancers": [
      {
        "tag": "balancer",
        "selector": ["server1", "server2"],
        "strategy": {
          "type": "leastPing"
        },
        "fallbackTag": "direct"
      }
    ],
    "rules": [
      {
        "type": "field",
        "domain": ["geosite:global"],
        "balancerTag": "balancer"
      }
    ]
  }
}
```

### 4.7 Traffic Statistics & API

```bash
# Enable API in config (see section 4.1)
# Query traffic stats:
v2ray api statsquery --server=127.0.0.1:10085 \
  --pattern "user>>>user1@example.com>>>traffic>>>uplink"

# Reset traffic counter:
v2ray api statsquery --server=127.0.0.1:10085 \
  --pattern "user>>>user1@example.com>>>traffic>>>uplink" --reset
```

---

## 5. Common Commands

### Server Management

```bash
# Check status
systemctl status v2ray

# View logs
journalctl -u v2ray -f
tail -f /var/log/v2ray/access.log
tail -f /var/log/v2ray/error.log

# Restart
systemctl restart v2ray

# Validate config
/usr/local/bin/v2ray/v2ray test -c /etc/v2ray/config.json

# Docker management
docker logs -f v2ray
docker exec -it v2ray v2ray api statsquery --server=127.0.0.1:10085
```

### Generate UUID

```bash
# Install uuidgen
uuidgen

# Using v2ray
/usr/local/bin/v2ray/v2ray uuid

# Python
python3 -c "import uuid; print(uuid.uuid4())"
```

### TLS Certificate Management

```bash
# Using acme.sh
curl https://get.acme.sh | sh
acme.sh --issue -d yourdomain.com --standalone
acme.sh --installcert -d yourdomain.com \
  --key-file /etc/v2ray/key.pem \
  --fullchain-file /etc/v2ray/cert.pem

# Using certbot
certbot certonly --standalone -d yourdomain.com
ln -s /etc/letsencrypt/live/yourdomain.com/fullchain.pem /etc/v2ray/cert.pem
ln -s /etc/letsencrypt/live/yourdomain.com/privkey.pem /etc/v2ray/key.pem
```

### Performance Testing

```bash
# Bandwidth test with iperf3
iperf3 -c SERVER_IP -p 10086

# Latency test
ping -c 10 SERVER_IP

# Speed test via curl
curl -o /dev/null -s -w "Speed: %{speed_download}\\n" http://speedtest.tele2.net/100MB.zip

# Check active connections
ss -tunap | grep v2ray
```

---

## 6. FAQ

### Q1: How to fix "failed to listen on port" error?
**A:** The port is already in use. Check with `ss -tulpn | grep PORT` and either stop the conflicting service or change V2Ray's port.

### Q2: Why is my connection slow?
**A:** Possible reasons: 1) High latency to server — try mKCP transport. 2) TLS overhead — use lighter encryption. 3) Network congestion — reduce `connIdle` timeout. 4) Wrong routing — check domain strategies. 5) Server bandwidth limit — upgrade your VPS.

### Q3: How to set up automatic TLS renewal?
**A:** Use acme.sh with cron:
```bash
acme.sh --install-cronjob
systemctl reload v2ray  # after renewal
```

### Q4: VMess vs VLESS — which is better?
**A:** VLESS is lighter (no encryption overhead) but MUST be used with TLS. VMess has built-in encryption and can work without TLS. For production, VLESS + TLS is recommended.

### Q5: How to block BitTorrent traffic?
**A:** Add routing rule: `{"type":"field","protocol":["bittorrent"],"outboundTag":"blocked"}`

### Q6: "VLESS fallback path" not working?
**A:** Ensure your TLS certificate includes both the main domain and fallback domain. Check the `fallbacks` array structure — paths must match.

### Q7: How to enable multi-user?
**A:** Add multiple clients in the `clients` array under `inbounds[].settings.clients`. Each user gets their own UUID/password.

### Q8: Docker container exits immediately?
**A:** Check config syntax: `docker run --rm v2fly/v2fly-core run -c /etc/v2ray/config.json`. Mount the config correctly and verify JSON validity with `jq . config.json`.

### Q9: What ports should I open in firewall?
**A:** At minimum: 443 (TLS/WS), 10086 (Shadowsocks), and optionally 80 for redirect. Use `ufw allow 443/tcp` or `firewall-cmd --add-port=443/tcp`.

### Q10: How to enable BBR for better performance?
```bash
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
sysctl -p
lsmod | grep bbr  # Verify
```

---

## 中文部分

## 1. 简介

**V2Ray** 是 Project V 的核心项目，一个构建高级网络代理的平台。它支持多种传输协议、灵活的路由功能和强大的流量处理能力。本教程涵盖 V2Ray 的高级配置，包括多协议服务器、路由规则、TLS/WebSocket、CDN 代理和性能优化。

**核心特性：**
- 多种入站/出站协议（VMess、VLESS、Trojan、Shadowsocks、Socks、HTTP）
- 基于条件的灵活路由匹配
- TLS 终止和 WebSocket 传输
- 针对不稳定网络的 mKCP 和 QUIC 支持
- 负载均衡和故障转移
- 流量统计和 API 控制

## 2. 架构与原理

### 核心概念

| 概念 | 说明 |
|---|---|
| **Inbound (入站)** | 传入连接的入口 |
| **Outbound (出站)** | 传出流量的出口 |
| **Routing (路由)** | 基于规则的流量分发引擎 |
| **Transport (传输)** | 传输协议 (TCP、mKCP、WebSocket、HTTP/2、QUIC、gRPC) |
| **Proxy (代理)** | 协议处理器 (VMess、VLESS、Trojan、Shadowsocks) |
| **Policy (策略)** | 连接管理（超时、缓冲区） |
| **DNS** | DNS 解析与路由优化 |

### 流量流向

```
客户端应用 → V2Ray 客户端 (入站) → 路由 → 出站代理 → 互联网
                                              ↓
                                    Fallback / 直连
```

### 协议对比

| 协议 | 加密 | 混淆 | 速度 | 推荐用途 |
|---|---|---|---|---|
| VMess | AES-128-GCM / ChaCha20-Poly1305 | 自动 | ★★★★ | 通用代理 |
| VLESS | 无（传输层加密） | 无 | ★★★★★ | 配合 TLS |
| Trojan | TLS + 密码 | TLS | ★★★★ | 反审查 |
| Shadowsocks | AEAD | 可选 | ★★★★ | 轻量代理 |

## 3. 安装方式

### 3.1 Docker 安装（推荐）

```bash
# 拉取官方镜像
docker pull v2fly/v2fly-core

# 创建配置目录
mkdir -p /etc/v2ray

# 使用配置文件运行
docker run -d \
  --name v2ray \
  --restart unless-stopped \
  -v /etc/v2ray:/etc/v2ray \
  -p 10086:10086 \
  v2fly/v2fly-core \
  run -c /etc/v2ray/config.json

# 使用 docker-compose
cat > docker-compose.yml << 'EOF'
version: '3.8'
services:
  v2ray:
    image: v2fly/v2fly-core
    container_name: v2ray
    restart: unless-stopped
    volumes:
      - ./config:/etc/v2ray
    ports:
      - "10086:10086"
      - "443:443"
    command: run -c /etc/v2ray/config.json
EOF

docker-compose up -d
```

### 3.2 原生安装（Linux）

```bash
# 官方安装脚本
bash <(curl -L https://raw.githubusercontent.com/v2fly/fhs-install-v2ray/master/install-release.sh)

# 或手动安装
VERSION=$(curl -s https://api.github.com/repos/v2fly/v2ray-core/releases/latest | grep tag_name | cut -d'"' -f4)
wget https://github.com/v2fly/v2ray-core/releases/download/${VERSION}/v2ray-linux-64.zip
unzip v2ray-linux-64.zip -d /usr/local/bin/v2ray
mkdir -p /etc/v2ray /var/log/v2ray
cp /usr/local/bin/v2ray/*.json /etc/v2ray/

# 创建 systemd 服务
cat > /etc/systemd/system/v2ray.service << 'EOF'
[Unit]
Description=V2Ray Service
Documentation=https://www.v2fly.org/
After=network.target nss-lookup.target

[Service]
User=nobody
CapabilityBoundingSet=CAP_NET_ADMIN CAP_NET_BIND_SERVICE
AmbientCapabilities=CAP_NET_ADMIN CAP_NET_BIND_SERVICE
NoNewPrivileges=true
ExecStart=/usr/local/bin/v2ray/v2ray run -config /etc/v2ray/config.json
Restart=on-failure
RestartPreventExitStatus=23
LimitNPROC=500
LimitNOFILE=1000000

[Install]
WantedBy=multi-user.target
EOF

systemctl enable v2ray
systemctl start v2ray
```

## 4. 高级配置

### 4.1 多协议服务器（TLS + WebSocket）

完整的服务器端 `config.json` 配置已在英文部分详述，此处不再重复。关键要点：

- **端口443** 作为 VLESS 入口，配置 TLS 和 fallback 机制
- **Fallback 路径** `/vmess` 和 `/trojan` 分发到本地 WebSocket 端口
- **Shadowsocks** 监听 10086 端口，轻量直连
- **API** 和 **Stats** 开启，用于流量统计
- **Sniffing** 开启，智能识别 HTTP/TLS 目标

### 4.2 路由规则 — 智能分流

```json
{
  "routing": {
    "domainStrategy": "IPIfNonMatch",
    "rules": [
      {
        "type": "field",
        "domain": ["geosite:google", "geosite:youtube", "geosite:twitter"],
        "outboundTag": "proxy"
      },
      {
        "type": "field",
        "domain": ["geosite:cn"],
        "outboundTag": "direct"
      },
      {
        "type": "field",
        "ip": ["geoip:cn"],
        "outboundTag": "direct"
      },
      {
        "type": "field",
        "protocol": ["bittorrent"],
        "outboundTag": "blocked"
      }
    ]
  }
}
```

### 4.3 mKCP 配置（不稳定网络）

针对高丢包、高延迟网络优化：

- MTU: 1350（减少分片）
- TTI: 20ms（快速重传）
- Congestion: true（启用拥塞控制）
- Header: wechat-video（流量混淆）

### 4.4 gRPC 传输

gRPC 传输适用于需要多路复用的场景，支持 multiMode 进一步提升并发性能。

### 4.5 CDN 配合使用

将 V2Ray 部署在 CDN（如 Cloudflare）后面，需要：
1. 使用 WebSocket 传输
2. 配置 TLS（CDN 到源站）
3. 设置正确的 Host 头

### 4.6 负载均衡和故障转移

通过 `balancers` 配置多个出站代理，支持 `leastPing` 策略自动选择最优节点，并配置 `fallbackTag` 实现全部失败时的直连降级。

### 4.7 流量统计与 API

通过 API 端口查询每个用户的上下行流量，配合前端面板可实现可视化流量管理。

## 5. 常用命令

### 服务器管理

```bash
# 查看状态
systemctl status v2ray

# 查看日志
journalctl -u v2ray -f
tail -f /var/log/v2ray/access.log
tail -f /var/log/v2ray/error.log

# 重启
systemctl restart v2ray

# 验证配置
/usr/local/bin/v2ray/v2ray test -c /etc/v2ray/config.json

# Docker 管理
docker logs -f v2ray
docker exec -it v2ray v2ray api statsquery --server=127.0.0.1:10085
```

### 生成 UUID

```bash
uuidgen
# 或
/usr/local/bin/v2ray/v2ray uuid
# 或
python3 -c "import uuid; print(uuid.uuid4())"
```

### TLS 证书管理

```bash
# 使用 acme.sh
curl https://get.acme.sh | sh
acme.sh --issue -d yourdomain.com --standalone
acme.sh --installcert -d yourdomain.com \
  --key-file /etc/v2ray/key.pem \
  --fullchain-file /etc/v2ray/cert.pem

# 使用 certbot
certbot certonly --standalone -d yourdomain.com
ln -s /etc/letsencrypt/live/yourdomain.com/fullchain.pem /etc/v2ray/cert.pem
ln -s /etc/letsencrypt/live/yourdomain.com/privkey.pem /etc/v2ray/key.pem
```

### 性能测试

```bash
# iperf3 带宽测试
iperf3 -c 服务器IP -p 10086

# 延迟测试
ping -c 10 服务器IP

# 下载测速
curl -o /dev/null -s -w "Speed: %{speed_download}\\n" http://speedtest.tele2.net/100MB.zip

# 查看活跃连接
ss -tunap | grep v2ray
```

## 6. 常见问题

### Q1: "failed to listen on port" 错误如何解决？
**A:** 端口已被占用。使用 `ss -tulpn | grep 端口号` 检查，停止冲突服务或更改 V2Ray 端口。

### Q2: 连接速度慢怎么办？
**A:** 可能原因：1) 服务器延迟高 — 尝试 mKCP 传输。2) TLS 开销大 — 使用较轻的加密。3) 网络拥堵 — 减小 `connIdle` 超时。4) 路由错误 — 检查域名策略。5) 服务器带宽限制 — 升级 VPS。

### Q3: 如何设置自动更新 TLS 证书？
**A:** 使用 acme.sh 配合 cron：
```bash
acme.sh --install-cronjob
systemctl reload v2ray  # 续期后重载
```

### Q4: VMess 和 VLESS 哪个更好？
**A:** VLESS 更轻量（无加密开销），但必须配合 TLS 使用。VMess 内置加密，可单独使用。生产环境推荐 VLESS + TLS。

### Q5: 如何屏蔽 BT 下载流量？
**A:** 添加路由规则：`{"type":"field","protocol":["bittorrent"],"outboundTag":"blocked"}`

### Q6: VLESS fallback 路径不生效？
**A:** 确保 TLS 证书包含主域名和 fallback 域名。检查 `fallbacks` 数组结构，路径必须匹配。

### Q7: 如何配置多用户？
**A:** 在 `inbounds[].settings.clients` 数组中添加多个客户端配置，每个用户使用不同的 UUID/密码。

### Q8: Docker 容器启动即退出？
**A:** 检查配置文件语法：`docker run --rm v2fly/v2fly-core run -c /etc/v2ray/config.json`。确保配置文件挂载正确，用 `jq . config.json` 验证 JSON 格式。

### Q9: 防火墙需要开放哪些端口？
**A:** 至少开放：443（TLS/WS）、10086（Shadowsocks），可选 80 端口做重定向。使用 `ufw allow 443/tcp` 或 `firewall-cmd --add-port=443/tcp`。

### Q10: 如何开启 BBR 加速？
```bash
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
sysctl -p
lsmod | grep bbr  # 验证
```

---

## ☕ 支持 / Support

如果这个教程对你有帮助，欢迎请我喝杯咖啡：

**USDT (TRC20)**
```
TVbQerV1SF4MXB1JCcAzQxarewHwEPYTKm
```
