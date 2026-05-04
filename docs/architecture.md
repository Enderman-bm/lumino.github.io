# 架构设计

## 项目结构

Lumino 采用模块化设计，分为 7 个核心 Crate：

```
lumino-rs/
├── crates/
│   ├── core/          # 核心类型、事件系统、内存监控
│   ├── midi/          # MIDI I/O 抽象层（多后端支持）
│   ├── ui/            # 用户界面（iced 组件）
│   ├── gfx/           # GPU 渲染管线（wgpu）
│   ├── dms/           # Domino 文件格式解析器
│   ├── export/        # 导入/导出转换器
│   └── collaboration/ # 协作客户端（WebSocket）
├── src/               # 主程序入口
│   ├── main.rs        # 程序入口 + 事件循环
│   ├── runner.rs      # 应用运行器
│   ├── cli.rs         # 命令行参数
│   ├── platform.rs    # 平台适配
│   └── services.rs    # 服务层
└── resources/         # 资源文件
    └── icons/         # 图标资源
```

## Crate 详解

### lumino-core

核心基础 crate，被所有其他 crate 依赖。

**职责**:
- 定义共享错误类型 (`CoreError`)
- 事件系统（winit 事件分发）
- 内存监控（主监控 + 看门狗）
- 字体扫描
- MIDI 数据结构定义
- 配置存储抽象

**关键模块**:
- `event` — 跨 crate 事件通信
- `memory_monitor` — 内存使用监控和 OOM 防护
- `storage` — 配置持久化
- `midi` — MIDI 事件和数据结构

### lumino-midi

MIDI I/O 抽象层，提供统一的 MIDI 后端接口。

**职责**:
- 抽象不同 MIDI 后端（KDMAPI / WinMM / XSynth）
- 设备枚举和连接管理
- 标准 MIDI 事件发送（Note On/Off, CC, PC, 弯音等）

**架构**:
```rust
// 统一 API 接口
trait Api: Send + Sync {
    fn inputs(&self) -> Result<Vec<InputInfo>, Error>;
    fn outputs(&self) -> Result<Vec<OutputInfo>, Error>;
    fn open_output(&self, id: u32) -> Result<Box<dyn OutputConnection>, Error>;
}

// 输出连接
trait OutputConnection: Send {
    fn note_on(&mut self, ch: u8, key: u8, vel: u8) -> Result<(), Error>;
    fn note_off(&mut self, ch: u8, key: u8, vel: u8) -> Result<(), Error>;
    fn control_change(&mut self, ch: u8, cc: u8, value: u8) -> Result<(), Error>;
    // ... 其他 MIDI 事件
}
```

**后端实现**:
- `api::Kdmapi` — KDMAPI 动态加载
- `api::System` — 系统 MIDI（通过 midir）
- `api::XSynth` — 软件合成器（通过 xsynth）

### lumino-ui

基于 iced 的用户界面实现。

**职责**:
- 主窗口和面板管理
- 编辑器界面（钢琴卷帘）
- 工具栏、侧边栏、状态栏
- 设置对话框
- 消息/通知系统

**组件结构**:
```
ui/src/
├── editor/         # 钢琴卷帘编辑器
│   ├── grid.rs     # 网格渲染逻辑
│   ├── notes.rs    # 音符交互
│   └── selection.rs # 选择工具
├── host/           # 宿主集成
├── playback/       # 播放控制 UI
├── root.rs         # 根组件/布局
├── sidebar/        # 侧边栏面板
├── titlebar/       # 标题栏
├── toolbar/        # 工具栏
├── view/           # 视图管理
└── window.rs       # 窗口管理
```

### lumino-gfx

GPU 渲染管线，基于 wgpu。

**职责**:
- wgpu 上下文管理
- GPU 音符缓冲区
- 网格/标尺/键盘/音符渲染器
- 视口和相机控制

**渲染器**:
- `GridRenderer` — 时间轴和音高网格
- `RulerRenderer` — 小节/拍子标尺
- `KeyboardRenderer` — 左侧钢琴键盘
- `NoteRenderer` — 音符矩形渲染

**优化特性**:
- GPU 实例化渲染（Instance Rendering）
- 视口裁剪（Viewport Culling）
- 双缓冲（Swappable Buffer，实验性功能）

### lumino-dms

Domino Music Sequencer 文件格式解析器。

**职责**:
- DMS 文件读取和写入
- 节点树解析
- 编码处理（ANSI/UTF-8）

**格式特点**:
- 二进制树形结构
- 支持复合节点和数据节点
- 压缩存储

### lumino-export

导入/导出转换器。

**职责**:
- MIDI ↔ DMS 格式转换
- Lumino 项目文件 (.lmpj) 序列化
- 压缩（zstd）和编码

**支持格式**:
- MIDI (midly 库)
- DMS (自定义解析器)
- LMPJ (bincode + zstd)

### lumino-collaboration

协作客户端，实现多人在线编辑。

**职责**:
- WebSocket 连接管理
- 消息序列化/反序列化
- 心跳和重连机制
- 编辑事件同步

**协议**:
```
ClientMessage → Server → Broadcast to other clients
- Join/Leave room
- Note create/update/delete
- Cursor position
- Chat message
```

## 主程序流程

```
main()
├── logging::init()           # 初始化日志
├── PuffinServerHolder::new() # 启动性能分析服务器
├── memory_monitor::spawn()   # 启动内存监控
├── cli::Cli::parse_args()    # 解析命令行
├── create_event_loop()       # 创建 winit 事件循环
├── runner::Runner::new()     # 初始化应用运行器
└── event_loop.run_app()      # 进入事件循环
```

## 内存管理

### 内存监控架构

```
主监控线程 (95% 阈值)
    ├── 每 200ms 检查 RSS
    ├── 超过 95% → 触发 GC + 警告
    └── 超过 95% 持续 → abort

看门狗线程 (100% 阈值)
    ├── 完全独立进程
    ├── 监控 /proc/{pid}
    └── 系统内存 < 350MB 或进程 RSS 100% → SIGKILL
```

### 内存优化策略

- **GPU 缓冲区复用**: 避免频繁分配/释放 GPU 内存
- **流式加载**: 大文件分段加载，避免一次性读入内存
- **压缩存储**: LMPJ 格式使用 zstd 压缩
- **LRU 缓存**: 音源文件缓存管理

## 渲染管线

```
UI Layer (iced)
    ├── 控件渲染 (tiny-skia)
    └── Canvas / wgpu 集成
        
Editor Layer (wgpu)
    ├── GridRenderer      → 网格线实例
    ├── RulerRenderer     → 标尺刻度实例
    ├── KeyboardRenderer  → 琴键实例
    └── NoteRenderer      → 音符实例
            ├── Vertex Shader
            ├── Fragment Shader
            └── Instance Buffer
```

## 事件系统

```
winit Event Loop
    ├── WindowEvent
    │   ├── KeyboardInput → UI State Update
    │   ├── MouseInput    → Editor Hit Test
    │   └── Resize        → Renderer Resize
    ├── UserEvent
    │   ├── MidiEvent     → Audio Playback
    │   ├── Collaboration → Sync Broadcast
    │   └── Timer         → Auto-save / Heartbeat
    └── Redraw
        ├── UI Render (iced)
        └── Editor Render (wgpu)
```

## 性能优化

### 渲染优化

| 技术 | 效果 |
|------|------|
| GPU 实例化 | 将数万音符合并为单次 draw call |
| 视口裁剪 | 仅渲染可见区域，O(visible) 而非 O(all) |
| 双缓冲 | 减少 GPU-CPU 同步开销 |
| 自适应刷新 | 静止时降低帧率，节省电量 |

### 加载优化

| 技术 | 效果 |
|------|------|
| 并行解析 | rayon 并行处理 MIDI 轨道 |
| 流式读取 | 大文件分块读取 |
| 压缩缓存 | zstd 压缩项目文件 |
| 懒加载 | 音源文件按需加载 |

## 安全设计

- **内存安全**: Rust 所有权系统保证无内存泄漏/越界
- **OOM 防护**: 双重内存监控，防止系统卡死
- **输入验证**: 所有文件解析都有严格的边界检查
- **错误隔离**: 各 crate 独立错误类型，不 panic

## 扩展性

- **新文件格式**: 在 `export` crate 中实现 `Format` trait
- **新 MIDI 后端**: 在 `midi` crate 中实现 `Api` trait
- **新 UI 组件**: 在 `ui` crate 中添加 iced 组件
- **新渲染效果**: 在 `gfx` crate 中添加 Shader/Renderer
