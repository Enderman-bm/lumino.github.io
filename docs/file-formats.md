# 文件格式

## MIDI (.mid / .midi)

标准 MIDI 文件格式，最通用的音乐交换格式。

### 支持规范

- **格式 0**: 单轨 MIDI
- **格式 1**: 多轨 MIDI（推荐）
- **格式 2**: 独立序列（仅读取）

### 支持的事件类型

| 事件 | 支持 |
|------|:----:|
| Note On/Off | ✅ |
| Control Change (CC) | ✅ |
| Program Change | ✅ |
| Pitch Bend | ✅ |
| Channel Pressure | ✅ |
| Polyphonic Pressure | ✅ |
| SysEx | ✅ 读取 |
| Meta Events | ✅ |
| Tempo | ✅ |
| Time Signature | ✅ |
| Key Signature | ✅ |

### 编码

MIDI 文件使用以下编码读取：
1. 优先尝试 UTF-8
2. 失败时回退到系统默认编码
3. 最后尝试 Shift-JIS（兼容日本软件）

## Domino (.dms)

Domino Music Sequencer 的原生项目格式。

### 格式特点

- 二进制树形节点结构
- 支持压缩存储
- 包含项目元数据

### 节点类型

```rust
enum DmsNodeType {
    Integer,    // 整数值
    Float,      // 浮点值
    AnsiString, // ANSI 字符串
    Data,       // 二进制数据
    Composite,  // 复合节点（包含子节点）
}
```

### 解析流程

```
DMS File
├── Header (Magic + Version)
├── Root Node (Composite)
│   ├── Track Nodes
│   │   ├── Note Data
│   │   ├── Controller Data
│   │   └── Meta Data
│   ├── Tempo Track
│   └── Time Signature Track
└── Checksum
```

## Lumino 项目 (.lmpj)

Lumino 的原生项目格式，针对性能和功能优化。

### 格式规范

| 字段 | 说明 |
|------|------|
| Magic | `LMPJ` (4 bytes) |
| Version | u32，当前为 1 |
| Metadata | JSON 格式的项目信息 |
| Data | bincode 序列化的项目数据 |
| Compression | zstd 压缩 |

### 优势

- **快速加载**: bincode 二进制序列化比 MIDI 解析快 10 倍以上
- **紧凑存储**: zstd 压缩率通常达到 50-70%
- **元数据支持**: 存储作者、创建时间、版本等信息
- **完整性校验**: 内置 CRC32 校验

### 文件结构

```
LMPJ File
├── Header
│   ├── Magic: "LMPJ"
│   ├── Version: 1
│   └── Flags: u32
├── Metadata (JSON)
│   ├── name: 项目名称
│   ├── author: 作者
│   ├── created_at: 创建时间
│   └── version: 编辑器版本
├── Data (bincode + zstd)
│   ├── Tracks[]
│   │   ├── Notes[]
│   │   ├── Controllers[]
│   │   └── Meta[]
│   ├── TempoMap
│   └── TimeSignatures[]
└── CRC32 Checksum
```

### 使用场景

| 场景 | 推荐格式 |
|------|----------|
| 与其他软件交换 | MIDI |
| 从 Domino 导入 | DMS |
| Lumino 日常工作 | LMPJ |
| 版本控制 | MIDI (文本 diff 友好) |
| 最终发布 | MIDI |

## 格式转换

### MIDI → DMS

```bash
# 通过 Lumino GUI 导出
文件 → 导出 → Domino 项目 (*.dms)

# 或使用 API
use lumino_export::export_dms_from_midi_sync;
```

### DMS → MIDI

```bash
# 通过 Lumino GUI 导出
文件 → 导出 → MIDI 文件 (*.mid)

# 或使用 API
use lumino_export::export_midi_from_dms_sync;
```

### 批量转换

```rust
use lumino_export::converter;

// 批量转换目录中的所有 DMS 文件
converter::batch_convert_dms_to_midi("/input/dir", "/output/dir")?;
```

## 兼容性说明

### MIDI 兼容性

- 所有标准 MIDI 事件完全兼容
- 非标准 MIDI 事件（如某些 DAW 的专有事件）作为 SysEx 保留
- 最大支持 65535 个轨道（格式 1）
- 音符数量无硬性限制（受内存限制）

### DMS 兼容性

- 支持 Domino 1.x 和 2.x 版本创建的 DMS 文件
- 某些高级 Domino 特性可能在转换时简化
- 动画数据不保留

### 版本兼容性

| Lumino 版本 | LMPJ 版本 | 兼容性 |
|-------------|-----------|--------|
| 0.1.x | 1 | 完全兼容 |

> 未来版本升级时会提供自动迁移工具。
