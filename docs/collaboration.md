# 协作功能

## 概述

Lumino 支持多人通过局域网或互联网实时协作编辑同一 MIDI 项目。所有编辑操作实时同步，无需手动合并。

## 工作原理

```
客户端 A ←──── WebSocket ────→ 协作服务器 ←──── WebSocket ────→ 客户端 B
   │                                    │
   └──── 编辑操作 ───────────────────────┘
              ↓ 广播给所有客户端
```

## 快速开始

### 1. 启动协作服务器

```bash
# 从 lumino-collaboration 源码构建
cargo run --bin collaboration-server

# 或使用 Docker
docker run -p 3000:3000 lumino/collaboration-server
```

默认监听端口：`3000`

### 2. 连接协作

在 Lumino 编辑器中：

1. 菜单 → 协作 → 连接到服务器
2. 输入服务器地址（如 `ws://localhost:3000`）
3. 输入房间 ID 和用户名
4. 点击连接

### 3. 开始协作

连接成功后：
- 其他用户的编辑会实时显示
- 不同用户以不同颜色标识
- 聊天窗口可发送文字消息

## 配置

### 客户端配置

```toml
# config.toml
[collaboration]
# 服务器地址
server_url = "ws://localhost:3000"

# 默认用户名
username = "Anonymous"

# 默认房间
room_id = "default"

# 心跳间隔（毫秒）
heartbeat_interval = 25000

# 自动重连
auto_reconnect = true

# 重连间隔（毫秒）
reconnect_interval = 5000
```

### 环境变量

```bash
# 覆盖配置文件中的服务器地址
LUMINO_COLLAB_SERVER=ws://192.168.1.100:3000

# 覆盖用户名
LUMINO_COLLAB_USER=MyName
```

## 协作功能

### 实时同步

| 操作 | 同步方式 |
|------|----------|
| 添加音符 | 实时 |
| 删除音符 | 实时 |
| 移动音符 | 实时（防抖 100ms） |
| 修改力度 | 实时（防抖 200ms） |
| 播放控制 | 实时 |
| 视图滚动 | 不同步 |

### 用户标识

每个用户分配唯一的颜色标识：
- 音符边框颜色显示所属用户
- 光标位置显示用户名
- 用户列表显示在线状态

### 冲突解决

当多个用户同时编辑同一音符时：
1. **时间戳优先**: 后提交的操作覆盖先提交的
2. **自动合并**: 非冲突的修改自动合并
3. **冲突提示**: 无法自动解决的冲突显示提示

### 权限控制

```toml
[collaboration.permissions]
# 房间创建者自动成为管理员
# 可设置以下权限：

# 是否允许访客编辑
allow_guest_edit = true

# 是否允许访客播放
allow_guest_play = true

# 是否允许访客导出
allow_guest_export = false
```

## 消息协议

### 客户端 → 服务器

```json
{
  "type": "note_create",
  "data": {
    "track_id": 0,
    "note": {
      "key": 60,
      "velocity": 100,
      "start": 0,
      "duration": 480
    }
  },
  "timestamp": 1234567890,
  "user_id": "user-uuid"
}
```

### 服务器 → 客户端

```json
{
  "type": "broadcast",
  "data": {
    "type": "note_create",
    "data": { ... },
    "timestamp": 1234567890,
    "user_id": "user-uuid"
  }
}
```

### 消息类型

| 类型 | 方向 | 说明 |
|------|------|------|
| `join` | C→S | 加入房间 |
| `leave` | C→S | 离开房间 |
| `heartbeat` | 双向 | 保持连接 |
| `note_create` | C→S→All | 创建音符 |
| `note_update` | C→S→All | 更新音符 |
| `note_delete` | C→S→All | 删除音符 |
| `cursor_move` | C→S→All | 光标移动 |
| `chat` | C→S→All | 聊天消息 |
| `play` | C→S→All | 播放控制 |
| `user_list` | S→C | 用户列表更新 |

## 故障排除

### 连接失败

| 症状 | 可能原因 | 解决方案 |
|------|----------|----------|
| 连接超时 | 服务器未启动 | 检查服务器状态 |
| 连接被拒绝 | 防火墙阻止 | 开放端口 3000 |
| 认证失败 | 房间满员 | 等待或创建新房间 |
| 频繁断开 | 网络不稳定 | 调整心跳间隔 |

### 同步延迟

如果感觉同步有延迟：

1. 检查网络延迟：`ping <server_ip>`
2. 确保使用有线网络而非 WiFi
3. 关闭不必要的网络应用
4. 考虑部署本地服务器

## 高级配置

### 部署生产服务器

```bash
# 使用 systemd 服务
sudo systemctl enable lumino-collaboration
sudo systemctl start lumino-collaboration

# 使用 Nginx 反向代理（支持 SSL）
location /ws {
    proxy_pass http://localhost:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

### Docker Compose 部署

```yaml
version: '3'
services:
  collaboration:
    image: lumino/collaboration-server
    ports:
      - "3000:3000"
    environment:
      - MAX_ROOMS=100
      - MAX_USERS_PER_ROOM=10
    restart: unless-stopped
```

## 安全建议

1. **使用 SSL**: 生产环境务必使用 wss:// 而非 ws://
2. **房间密码**: 为敏感项目设置房间密码
3. **IP 白名单**: 限制可连接的 IP 地址
4. **速率限制**: 防止恶意客户端发送大量消息
5. **日志审计**: 记录所有编辑操作以便追溯

## 已知限制

- 最大房间数：100（可配置）
- 每房间最大用户数：10（可配置）
- 消息大小限制：1MB
- 不支持离线编辑后合并
- 不支持文件传输（通过其他方式共享文件）
