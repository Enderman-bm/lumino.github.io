# Lumino 使用文档

> 新一代 Rust 驱动的 MIDI 编辑器 —— 高性能、跨平台、专业级

---

## 目录

1. [快速开始](getting-started.md)
2. [功能特性](features.md)
3. [架构设计](architecture.md)
4. [快捷键参考](shortcuts.md)
5. [文件格式](file-formats.md)
6. [协作功能](collaboration.md)
7. [故障排除](troubleshooting.md)
8. [开发指南](development.md)
9. [FAQ](faq.md)

---

## 项目简介

**Lumino** 是一款使用 Rust 语言开发的新一代 MIDI 编辑器，专为追求极致性能的音乐制作人和开发者打造。

### 核心优势

- ⚡ **极致性能**：基于 wgpu 的 GPU 加速渲染，轻松处理百万级音符
- 🎹 **专业编辑**：多轨编辑、音符绘制、力度编辑、弯音控制
- 🔌 **多后端支持**：KDMAPI、WinMM、XSynth 三大 MIDI 后端
- 🖥️ **原生跨平台**：Windows / macOS / Linux 原生体验
- 🤝 **实时协作**：基于 WebSocket 的多人在线协作编辑
- 📦 **现代技术栈**：Rust + wgpu + iced + tokio

### 技术规格

| 项目 | 规格 |
|------|------|
| 编程语言 | Rust 1.92+ |
| 渲染后端 | wgpu (Vulkan/Metal/DX12/OpenGL) |
| UI 框架 | iced 0.14 |
| 窗口管理 | winit 0.30 |
| 异步运行时 | tokio 1.42 |
| 音频合成 | XSynth 0.3 |
| 许可证 | Mulan PSL v2 |

---

## 下载与安装

### 预编译版本

前往 [Release 页面](../release/) 下载对应平台的预编译版本：

| 平台 | 架构 | 下载 |
|------|------|------|
| Windows | x64 | `windows-amd64/` |
| Windows | ARM64 | `windows-arm64/` |
| Linux | x64 | `linux-amd64/` |
| Linux | ARM64 | `linux-arm64/` |

### 从源码构建

```bash
# 克隆仓库
git clone https://github.com/BuickMeow/lumino-rs.git
cd lumino-rs

# 构建发布版本
cargo build --release

# 运行
cargo run --release
```

### 系统要求

- **Windows**: Windows 10+ / Visual Studio Build Tools
- **macOS**: macOS 11+ / Xcode Command Line Tools
- **Linux**: GCC/Clang / pkg-config / Wayland 或 X11

---

## 首次启动

运行程序后，Lumino 会自动创建配置文件：

- **Windows**: `%APPDATA%\com.buickmeow.lumino\config.toml`
- **macOS**: `~/Library/Application Support/com.buickmeow.lumino/config.toml`
- **Linux**: `~/.config/com.buickmeow.lumino/config.toml`

---

## 支持的文件格式

| 格式 | 扩展名 | 说明 |
|------|--------|------|
| MIDI | `.mid`, `.midi` | 标准 MIDI 文件 |
| Domino | `.dms` | Domino Music Sequencer 项目 |
| Lumino 项目 | `.lmpj` | Lumino 原生项目格式（压缩 + 元数据） |

---

## 快速链接

- [GitHub 仓库](https://github.com/BuickMeow/lumino-rs)
- [问题反馈](https://github.com/BuickMeow/lumino-rs/issues)
- [贡献指南](../CONTRIBUTING.md)
