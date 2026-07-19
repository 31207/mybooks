<!--
  1_1_2_在macOS上安装Rust.md — 在 macOS 上安装 Rust（三级章节）
  macOS 和 Linux 的安装流程非常相似，也使用 rustup。
-->

# 1.1.2 在 macOS 上安装 Rust

## 安装步骤

在 macOS 上的安装同样使用 `rustup` 安装脚本：

```bash
# 在终端中执行（macOS 自带 curl）
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

## macOS 特有注意事项

<!--
  macOS 可能需要安装 Xcode Command Line Tools 以提供编译所需的工具链。
-->

1. **确保已安装 Xcode Command Line Tools**：

   ```bash
   xcode-select --install
   ```

2. **Apple Silicon (M1/M2/M3) 兼容性**：Rust 原生支持 `aarch64-apple-darwin` 目标，无需额外配置。
3. **使用 Homebrew 替代安装**（可选）：

   ```bash
   brew install rustup
   ```

## 验证安装

```bash
# 检查 Rust 是否正确安装
rustc --version  &&  cargo --version
```

---

*注：Rust 在 macOS 上的体验与 Linux 几乎一致，所有命令通用。*
