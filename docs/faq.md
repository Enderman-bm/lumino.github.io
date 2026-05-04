# 常见问题 (FAQ)

## 一般问题

### Q: Lumino 是免费的吗？

**A:** 是的，Lumino 是完全免费的开源软件，基于 [Mulan PSL v2](https://license.coscl.org.cn/MulanPSL2/) 许可证。您可以自由使用、修改和分发。

### Q: Lumino 支持哪些操作系统？

**A:** Lumino 支持以下平台：
- Windows 10/11 (x64, ARM64)
- macOS 11+ (Intel, Apple Silicon)
- Linux (x64, ARM64, Wayland/X11)

### Q: Lumino 和其他 MIDI 编辑器有什么不同？

**A:** 
- **极致性能**: 基于 Rust + GPU 加速，可流畅处理百万级音符
- **现代 UI**: 使用 iced 框架，界面简洁现代
- **多后端**: 同时支持 KDMAPI、WinMM、XSynth 三种 MIDI 后端
- **协作编辑**: 支持多人实时协作
- **Black MIDI 优化**: 专为超高音符密度设计

### Q: 如何更新 Lumino？

**A:**
- **预编译版本**: 下载新版本覆盖旧版本即可
- **源码构建**: `git pull && cargo build --release`
- 配置文件会自动保留

## 使用问题

### Q: 如何导入我的 MIDI 文件？

**A:** 多种方式：
1. `Ctrl+O` 或菜单 → 文件 → 打开
2. 将 MIDI 文件拖入窗口
3. 命令行：`lumino-rs -m file.mid`

### Q: Lumino 支持 VST 插件吗？

**A:** 目前不支持。VST 插件支持正在开发中，预计在未来版本加入。

### Q: 如何导出音频（WAV/MP3）？

**A:** 目前 Lumino 仅支持导出 MIDI 文件。音频导出功能正在开发中。

临时方案：使用 XSynth 后端播放并录制系统音频。

### Q: 可以自定义主题吗？

**A:** 可以。编辑配置文件中的 `[theme]` 部分：

```toml
[theme]
primary = "#0ea5e9"
background = "#1a1a1c"
surface = "#2e2e32"
text = "#e0e0e2"
```

### Q: 如何恢复默认设置？

**A:** 删除配置文件即可：
- Windows: `%APPDATA%\com.buickmeow.lumino\config.toml`
- macOS: `~/Library/Application Support/com.buickmeow.lumino/config.toml`
- Linux: `~/.config/com.buickmeow.lumino/config.toml`

## 技术问题

### Q: 为什么使用 Rust 而不是 C++？

**A:** 
- **内存安全**: Rust 的所有权系统消除内存泄漏和越界访问
- **并发安全**: 编译期保证线程安全
- **现代工具**: Cargo 包管理、内置测试、文档生成
- **性能**: 零成本抽象，性能与 C++ 相当
- **可靠性**: 更强的类型系统减少运行时错误

### Q: 支持哪些 GPU？

**A:** Lumino 通过 wgpu 支持所有主流 GPU：
- NVIDIA (GTX 600+)
- AMD (GCN+)
- Intel (HD 4000+)
- Apple Silicon (M1/M2/M3)

需要支持 Vulkan、Metal、DirectX 12 或 OpenGL 的驱动。

### Q: 为什么 Linux 需要 Wayland 或 X11？

**A:** Lumino 使用 winit 管理窗口，需要显示服务器协议：
- **Wayland**: 现代协议，推荐
- **X11**: 传统协议，兼容性更好

程序会自动检测可用的显示服务器。

### Q: 最大支持多少音符？

**A:** 理论上无硬性限制，实际取决于：
- 系统内存（RAM）
- GPU 显存
- 文件大小

测试数据：
- 100 万音符: 流畅（需 ~2GB 内存）
- 1000 万音符: 可运行（需 ~8GB 内存）
- 1 亿音符: 可能卡顿（需 ~32GB 内存）

## 协作问题

### Q: 协作功能需要互联网吗？

**A:** 取决于服务器部署：
- **局域网**: 不需要互联网，同一网络即可
- **公网服务器**: 需要互联网连接
- **本地单机**: 可以本地测试（启动服务器 + 多个客户端）

### Q: 协作时数据安全吗？

**A:** 
- 数据传输使用 WebSocket（可选 WSS 加密）
- 不存储持久数据在服务器（仅内存中转）
- 建议敏感项目使用私有服务器

### Q: 最多支持多少人同时协作？

**A:** 默认配置：
- 最大房间数：100
- 每房间最大用户数：10

可通过服务器配置调整。

## 性能问题

### Q: 为什么我的 CPU 占用很高？

**A:** 可能原因：
1. 文件过大（>10MB MIDI）
2. 开启了性能分析（Puffin）
3. 使用了软件渲染
4. 后台有其他任务

优化方法：
- 限制帧率：设置 → 性能 → 限制 FPS
- 关闭 Puffin：不访问 `http://127.0.0.1:8585`
- 使用独立显卡

### Q: 如何减少内存使用？

**A:**
1. 关闭不必要的轨道
2. 缩小编辑器视图范围
3. 使用 MIDI 格式而非 LMPJ（无压缩开销）
4. 分割大文件为多个小文件

### Q: 支持多显示器吗？

**A:** 支持。Lumino 会自动检测显示器 DPI 并缩放界面。

## 贡献问题

### Q: 如何为 Lumino 做贡献？

**A:**
1. Fork [GitHub 仓库](https://github.com/BuickMeow/lumino-rs)
2. 阅读 [CONTRIBUTING.md](../CONTRIBUTING.md)
3. 创建功能分支
4. 提交 PR

### Q: 有开发路线图吗？

**A:** 见 [功能特性](features.md) 中的路线图部分。主要方向：
- 音频导出
- VST 插件支持
- 乐谱视图
- 自动化曲线
- 脚本支持

### Q: 如何报告 bug？

**A:** 
1. 确认 bug 可复现
2. 收集环境信息（OS、版本、GPU）
3. 收集日志（`RUST_LOG=lumino=debug`）
4. 在 GitHub Issues 提交详细报告

### Q: 可以商业使用吗？

**A:** 可以。Mulan PSL v2 许可证允许商业使用，无 GPL 传染性。

## 其他问题

### Q: 有中文文档吗？

**A:** 有。本文档即为中文文档。英文文档正在编写中。

### Q: 支持什么语言？

**A:** 目前界面仅支持中文。多语言支持（i18n）在计划列表中。

### Q: 如何联系开发团队？

**A:**
- GitHub Issues: [提交问题](https://github.com/BuickMeow/lumino-rs/issues)
- GitHub Discussions: [参与讨论](https://github.com/BuickMeow/lumino-rs/discussions)

### Q: Lumino 这个名字有什么含义？

**A:** "Lumino" 源自 "Luminous"（发光的），寓意为音乐创作带来光明。同时 "Lumi" 在芬兰语中是"雪"的意思，代表纯净和简洁。

### Q: 项目使用什么字体？

**A:** 界面使用系统默认字体，优先顺序：
1. Inter（如果安装）
2. 系统默认无衬线字体
3. 通用 sans-serif

等宽字体用于代码/数据展示：
1. JetBrains Mono
2. Fira Code
3. 通用 monospace
