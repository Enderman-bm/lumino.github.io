# 故障排除

## 启动问题

### 程序无法启动

**症状**: 双击程序无反应或闪退

**排查步骤**:

1. **检查系统要求**
   - Windows 10+ / macOS 11+ / Linux (Wayland/X11)
   - 支持 Vulkan/Metal/DX12/OpenGL 的显卡

2. **检查日志**
   ```bash
   # Windows
   set RUST_LOG=lumino=debug
   lumino-rs.exe
   
   # macOS/Linux
   RUST_LOG=lumino=debug ./lumino-rs
   ```

3. **常见原因**
   | 原因 | 解决方案 |
   |------|----------|
   | 缺少 VC++ 运行库 | 安装 [VC++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe) |
   | 显卡驱动过旧 | 更新显卡驱动 |
   | Wayland 不可用 | 设置 `DISPLAY` 环境变量使用 X11 |
   | 权限不足 | 以管理员/root 运行 |

### Linux Wayland 问题

**症状**: 启动报错或黑屏

**解决方案**:

```bash
# 强制使用 X11 后端
export WINIT_BACKEND=x11
./lumino-rs

# 或检查 Wayland socket
ls $XDG_RUNTIME_DIR/$WAYLAND_DISPLAY
```

## 音频问题

### 没有声音

**排查步骤**:

1. **检查 MIDI 后端设置**
   - 菜单 → 设置 → 音频 → MIDI 后端
   - 尝试切换不同后端（XSynth / KDMAPI / System）

2. **检查音量**
   - 系统音量是否静音
   - Lumino 内部音量设置

3. **检查 MIDI 设备**
   - 菜单 → 设置 → 音频 → MIDI 输出
   - 确认设备已连接并启用

### 声音卡顿/延迟

| 后端 | 可能原因 | 解决方案 |
|------|----------|----------|
| XSynth | 缓冲区过小 | 增大音频缓冲区 |
| KDMAPI | 驱动问题 | 更新 KDMAPI 驱动 |
| System | 系统负载高 | 关闭其他应用 |

### XSynth 音源加载失败

**症状**: 使用 XSynth 时提示音源错误

**解决方案**:
1. 确认 SoundFont 文件路径正确
2. 支持的格式：SF2, DLS
3. 尝试使用其他 SoundFont 文件
4. 检查文件权限

## 渲染问题

### 界面显示异常

**症状**: 文字模糊、界面错位

**解决方案**:
1. **高分屏适配**
   - 设置 → 显示 → 界面缩放
   - 或设置环境变量：`WINIT_X11_SCALE_FACTOR=1.5`

2. **字体问题**
   - 确保系统安装了常用字体
   - 尝试更换 UI 字体

### 编辑器卡顿

**症状**: 编辑时帧率下降

**优化建议**:

1. **减少显示音符**
   - 缩小时间轴视图范围
   - 隐藏不必要的轨道

2. **关闭特效**
   - 设置 → 性能 → 关闭抗锯齿
   - 设置 → 性能 → 降低网格密度

3. **硬件加速**
   - 确保使用独立显卡而非集成显卡
   - 更新显卡驱动

### GPU 相关错误

**症状**: 报错包含 "wgpu", "adapter", "surface"

**解决方案**:

```bash
# 强制使用特定后端
# Vulkan (Linux/Windows)
export WGPU_BACKEND=vulkan

# Metal (macOS)
export WGPU_BACKEND=metal

# DirectX 12 (Windows)
export WGPU_BACKEND=dx12

# OpenGL (后备)
export WGPU_BACKEND=gl
```

## 文件问题

### MIDI 文件无法打开

**排查步骤**:

1. **检查文件完整性**
   - 用其他 MIDI 播放器尝试打开
   - 检查文件大小是否合理（非 0 字节）

2. **检查编码**
   - Lumino 支持标准 MIDI 格式
   - 某些 DAW 的专有扩展可能不兼容

3. **文件损坏**
   - 尝试使用 MIDI 修复工具
   - 从备份恢复

### DMS 文件解析错误

**症状**: 打开 Domino 文件报错

**可能原因**:
- DMS 版本过新/过旧
- 文件损坏
- 使用了 Lumino 不支持的 Domino 特性

**解决方案**:
1. 在 Domino 中重新保存为兼容格式
2. 先导出为 MIDI，再导入 Lumino

### 保存失败

**症状**: 保存时提示权限错误

**解决方案**:
1. 检查目标目录写入权限
2. 尝试保存到其他目录
3. 检查磁盘空间
4. 关闭可能占用文件的杀毒软件

## 性能问题

### 内存占用过高

**症状**: 程序占用内存持续增长

**排查步骤**:

1. **检查文件大小**
   - 超大 MIDI 文件（>100MB）会占用大量内存
   - 考虑分割文件或使用流式加载

2. **启用内存日志**
   ```bash
   lumino-rs --log memory-usage
   ```

3. **内存限制**
   - 程序会自动监控内存使用
   - 超过 95% 会触发清理
   - 超过 100% 会强制退出保护系统

### CPU 占用过高

**排查步骤**:

1. **检查后台任务**
   - 是否在进行大量计算（如导出）
   - 是否开启了性能分析（Puffin）

2. **降低渲染质量**
   - 设置 → 性能 → 限制帧率
   - 设置 → 性能 → 降低更新频率

3. **检查插件**
   - 某些 MIDI 设备驱动可能导致高 CPU
   - 尝试切换 MIDI 后端

## 协作问题

### 无法连接到协作服务器

**排查步骤**:

1. **检查网络连接**
   ```bash
   ping <server_ip>
   telnet <server_ip> 3000
   ```

2. **检查防火墙**
   - 确保端口 3000 开放
   - 检查 Windows Defender / 系统防火墙

3. **检查服务器状态**
   - 确认服务器正在运行
   - 检查服务器日志

### 同步不同步

**症状**: 编辑后其他用户看不到变化

**解决方案**:
1. 检查网络延迟（应 <100ms）
2. 重新连接服务器
3. 确认在同一房间
4. 检查是否有报错日志

## 崩溃报告

如果程序崩溃，请收集以下信息提交 Issue：

1. **操作系统版本**
2. **Lumino 版本**
3. **崩溃时的操作**
4. **终端输出/日志**
5. **复现步骤**

### 生成崩溃日志

```bash
# Linux/macOS
RUST_BACKTRACE=1 ./lumino-rs 2> crash.log

# Windows
set RUST_BACKTRACE=1
lumino-rs.exe 2> crash.log
```

## 获取帮助

如果以上方案无法解决问题：

1. [提交 Issue](https://github.com/BuickMeow/lumino-rs/issues)
2. 附上完整的日志输出
3. 提供系统环境信息
4. 描述详细的复现步骤
