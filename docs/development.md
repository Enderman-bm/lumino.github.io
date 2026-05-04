# 开发指南

## 开发环境搭建

### 前置要求

- Rust 1.94.0+（建议使用 rustup 安装）
- Git
- 平台构建工具（见 [快速开始](getting-started.md)）

### 安装 Rust

```bash
# 安装 rustup
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# 安装指定版本
rustup install 1.94.0
rustup default 1.94.0
```

### 克隆仓库

```bash
git clone https://github.com/BuickMeow/lumino-rs.git
cd lumino-rs
```

## 项目构建

### 开发构建

```bash
# 完整构建
cargo build

# 仅构建特定 crate
cargo build -p lumino-core
cargo build -p lumino-ui

# 并行构建（更快）
cargo build -j$(nproc)
```

### 发布构建

```bash
cargo build --release
```

发布构建优化选项（见 `Cargo.toml`）：
- `codegen-units = 1` — 单代码生成单元，优化更好
- `lto = true` — 链接时优化
- `opt-level = "s"` — 优化二进制大小
- `panic = "abort"` —  panic 时直接退出，减小体积
- `strip = true` — 去除符号表

### 运行测试

```bash
# 运行所有测试
cargo test

# 运行特定 crate 的测试
cargo test -p lumino-core

# 运行特定测试
cargo test test_name

# 运行集成测试
cargo test --test collaboration_full_test
```

### 代码质量

```bash
# 格式检查
cargo fmt -- --check

# 格式修复
cargo fmt

# Clippy 检查
cargo clippy --all-targets --all-features

# 修复 Clippy 警告
cargo clippy --fix
```

## 项目结构详解

### 目录组织

```
lumino-rs/
├── crates/              # 工作区成员
│   ├── core/            # 核心库
│   ├── midi/            # MIDI I/O
│   ├── ui/              # 用户界面
│   ├── gfx/             # 图形渲染
│   ├── dms/             # DMS 格式
│   ├── export/          # 导入导出
│   └── collaboration/   # 协作功能
├── src/                 # 主程序
│   ├── main.rs          # 入口
│   ├── runner/          # 运行器
│   ├── services/        # 服务
│   ├── storage/         # 存储
│   └── platform/        # 平台适配
├── tests/               # 集成测试
├── resources/           # 资源文件
├── docs/                # 文档
└── Cargo.toml           # 工作区配置
```

### Crate 依赖关系

```
lumino-rs (binary)
├── lumino-ui
│   ├── lumino-core
│   ├── lumino-gfx
│   ├── lumino-midi
│   └── lumino-collaboration
├── lumino-core
│   └── lumino-midi
│       └── lumino-dms
├── lumino-export
│   ├── lumino-core
│   └── lumino-dms
└── lumino-collaboration
    └── lumino-core
```

## 添加新功能

### 添加新的 MIDI 后端

在 `crates/midi/src/api/` 中：

1. 创建新的后端模块（如 `my_backend.rs`）
2. 实现 `Api` trait
3. 实现 `OutputConnection` trait
4. 在 `lib.rs` 中注册

```rust
// crates/midi/src/api/my_backend.rs
pub struct MyBackend;

impl Api for MyBackend {
    fn version(&self) -> Option<String> {
        Some("1.0".to_string())
    }
    
    fn inputs(&self) -> Result<Vec<InputInfo>, Error> {
        // ...
    }
    
    fn outputs(&self) -> Result<Vec<OutputInfo>, Error> {
        // ...
    }
    
    fn open_output(&self, id: u32) -> Result<Box<dyn OutputConnection>, Error> {
        // ...
    }
}
```

### 添加新的文件格式支持

在 `crates/export/src/` 中：

1. 创建格式模块（如 `my_format.rs`）
2. 实现读取/写入函数
3. 在 `lib.rs` 中导出

### 添加新的 UI 组件

在 `crates/ui/src/` 中：

1. 创建组件模块
2. 实现 iced `Component` 或 `Widget`
3. 在父组件中集成

```rust
use iced::widget::{column, text, button};

pub struct MyComponent {
    state: MyState,
}

impl MyComponent {
    pub fn view(&self) -> Element<Message> {
        column![
            text("My Component"),
            button("Click").on_press(Message::MyAction),
        ]
        .into()
    }
}
```

## 调试技巧

### 日志调试

```rust
use tracing::{info, debug, warn, error};

info!("Application started");
debug!("Loading file: {}", path);
warn!("Deprecated API used");
error!("Failed to load: {}", e);
```

### 性能分析

内置 Puffin 性能分析器：

```bash
# 1. 启动程序（自动启动 Puffin 服务器）
cargo run

# 2. 安装 Puffin 查看器
cargo install puffin_viewer

# 3. 查看性能火焰图
puffin_viewer
```

访问 `http://127.0.0.1:8585` 查看实时性能数据。

### GPU 调试

```bash
# 启用 wgpu 调试日志
RUST_LOG=wgpu=debug cargo run

# 启用 Vulkan 验证层（Linux/Windows）
VK_INSTANCE_LAYERS=VK_LAYER_KHRONOS_validation cargo run

# 捕获 GPU 帧（RenderDoc）
ENABLE_RENDERDOC=1 cargo run
```

### 内存调试

```bash
# 启用内存使用日志
lumino-rs --log memory-usage

# 使用 valgrind 检查内存泄漏（Linux）
valgrind --leak-check=full ./target/release/lumino-rs

# 使用 heaptrack 分析内存分配（Linux）
heaptrack ./target/release/lumino-rs
```

## 发布流程

### 版本号更新

1. 更新所有 `Cargo.toml` 中的版本号
2. 更新 `CHANGELOG.md`
3. 创建 Git tag

```bash
# 更新版本
cargo workspaces version patch  # 或 minor / major

# 创建标签
git tag -a v0.1.1 -m "Release v0.1.1"
git push origin v0.1.1
```

### 构建发布版本

```bash
# Windows
cargo build --release --target x86_64-pc-windows-msvc

# macOS
cargo build --release --target x86_64-apple-darwin
cargo build --release --target aarch64-apple-darwin

# Linux
cargo build --release --target x86_64-unknown-linux-gnu
```

### 打包

```bash
# 使用 publish 脚本
./publish.sh

# 或手动打包
cp target/release/lumino-rs package/
cp -r resources package/
tar czf lumino-rs-linux-amd64.tar.gz package/
```

## 贡献指南

### 提交规范

使用 [Conventional Commits](https://www.conventionalcommits.org/)：

```
feat: 添加新功能
fix: 修复 bug
docs: 更新文档
style: 代码格式（不影响功能）
refactor: 重构
test: 添加测试
chore: 构建/工具变动
```

### PR 流程

1. Fork 仓库
2. 创建功能分支：`git checkout -b feat/my-feature`
3. 提交更改：`git commit -m "feat: add new feature"`
4. 推送分支：`git push origin feat/my-feature`
5. 创建 Pull Request

### 代码审查清单

- [ ] 代码格式正确 (`cargo fmt`)
- [ ] Clippy 无警告 (`cargo clippy`)
- [ ] 测试通过 (`cargo test`)
- [ ] 文档已更新
- [ ] 无 `unwrap()` 滥用（使用 `?` 或 `expect()` 并说明原因）

## 常见问题

### 编译错误

**错误**: `linker 'cc' not found`

**解决方案**:
```bash
# Ubuntu/Debian
sudo apt-get install build-essential

# Fedora
sudo dnf install gcc gcc-c++

# macOS
xcode-select --install
```

**错误**: `failed to run custom build command for 'alsa-sys'`

**解决方案**:
```bash
# Ubuntu/Debian
sudo apt-get install libasound2-dev

# Fedora
sudo dnf install alsa-lib-devel
```

**错误**: `vulkan-loader not found`

**解决方案**:
```bash
# Ubuntu/Debian
sudo apt-get install vulkan-loader

# 或使用 OpenGL 后端
export WGPU_BACKEND=gl
```

### 测试失败

**问题**: 图形测试在无头服务器上失败

**解决方案**:
```bash
# 使用软件渲染
export WGPU_BACKEND=gl
export LIBGL_ALWAYS_SOFTWARE=1

# 或使用 xvfb（Linux）
xvfb-run cargo test
```

## 资源

- [Rust 文档](https://doc.rust-lang.org/)
- [wgpu 文档](https://wgpu.rs/)
- [iced 文档](https://iced.rs/)
- [MIDI 规范](https://www.midi.org/specifications)
- [项目 Issue](https://github.com/BuickMeow/lumino-rs/issues)
