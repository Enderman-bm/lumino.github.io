# 快速开始

## 安装

### 方式一：下载预编译版本（推荐）

1. 前往 [Release 页面](../release/) 下载对应平台的压缩包
2. 解压到任意目录
3. 运行可执行文件 `lumino-rs`

### 方式二：从源码构建

#### 前置要求

- Rust 1.94.0 或更新版本
- 平台构建工具：
  - **Windows**: Visual Studio Build Tools 或 MSVC
  - **macOS**: Xcode Command Line Tools
  - **Linux**: GCC/Clang + pkg-config

#### 构建步骤

```bash
# 1. 克隆仓库
git clone https://github.com/BuickMeow/lumino-rs.git
cd lumino-rs

# 2. 开发构建（快速编译，用于测试）
cargo build

# 3. 发布构建（优化，用于日常使用）
cargo build --release
```

发布构建的可执行文件位于：
- **Windows**: `target/release/lumino-rs.exe`
- **macOS/Linux**: `target/release/lumino-rs`

## 首次运行

```bash
# 开发模式
cargo run

# 发布模式
cargo run --release
```

首次启动时，Lumino 会自动创建配置文件：

| 平台 | 配置路径 |
|------|----------|
| Windows | `%APPDATA%\com.buickmeow.lumino\config.toml` |
| macOS | `~/Library/Application Support/com.buickmeow.lumino/config.toml` |
| Linux | `~/.config/com.buickmeow.lumino/config.toml` |

## 界面概览

Lumino 的界面采用现代化设计，主要区域包括：

1. **标题栏 (Title Bar)** — 菜单、项目信息、窗口控制
2. **工具栏 (Toolbar)** — 常用工具快捷按钮
3. **侧边栏 (Sidebar)** — 轨道列表、音源设置
4. **编辑器 (Editor)** — 主编辑区域，音符钢琴卷帘
5. **状态栏 (Status Bar)** — 播放信息、缩放控制、状态提示

### 基本操作流程

1. **新建项目**: `Ctrl+N` 或 菜单 → 文件 → 新建
2. **打开文件**: `Ctrl+O` 或 将 MIDI 文件拖入窗口
3. **编辑音符**: 在钢琴卷帘区域点击添加/删除音符
4. **播放**: 空格键 或 点击播放按钮
5. **导出**: `Ctrl+E` 或 菜单 → 文件 → 导出

## 命令行参数

Lumino 支持命令行模式进行测试和调试：

```bash
# 测试模式（加载指定 MIDI 文件）
lumino-rs -t -m /path/to/file.mid

# 音符渲染 FPS 测试
lumino-rs note-render-fps-test -m /path/to/file.mid --test-time 60

# 启用内存使用日志
lumino-rs --log memory-usage

# 查看帮助
lumino-rs --help
```

### 参数说明

| 参数 | 简写 | 说明 |
|------|------|------|
| `--test` | `-t` | 启用测试模式 |
| `--midi` | `-m` | 指定 MIDI 文件路径 |
| `--test-time` | — | 测试持续时间（秒） |
| `--log` | — | 启用日志功能 (`memory-usage`) |

## 日志控制

通过环境变量控制日志级别：

```bash
# 查看所有 DEBUG 级别日志
RUST_LOG=lumino=debug cargo run

# 仅显示 WARN 及以上级别
RUST_LOG=warn cargo run

# 查看特定模块日志
RUST_LOG=lumino_midi=debug,lumino_ui=info cargo run
```

## 下一步

- 了解 [功能特性](features.md)
- 查看 [快捷键参考](shortcuts.md)
- 学习 [文件格式](file-formats.md)
