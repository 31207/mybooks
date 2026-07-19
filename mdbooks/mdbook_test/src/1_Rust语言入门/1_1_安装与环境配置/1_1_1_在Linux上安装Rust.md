<!--
  1_1_1_在Linux上安装Rust.md — 1.1.1 在 Linux 上安装 Rust（三级章节）
  在 SUMMARY.md 中用 4 空格缩进表示，属于 1.1 的子章节。

  三级（及更深）章节的标题在侧边栏中字体最小，
  且如果 [output.html.fold] 中 level 设置为较深的值，会自动折叠。
-->

# 1.1.1 在 Linux 上安装 Rust

<!--
  在 Linux 上安装 Rust 是最简单的，只需一行 curl 命令。
  安装脚本会自动检测系统类型并下载合适的二进制包。
-->

## 安装步骤

使用 `rustup` 在线安装脚本（需要 `curl`）：

```bash
# 下载并执行 rustup 安装脚本
# -sSf 参数含义：
#   -s  静默模式（不显示进度条）
#   -S  显示错误信息（与 -s 结合使用）
#   -f  遇到 HTTP 错误时静默失败
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

安装过程中会提示选择：

1. **默认安装**（按回车）── 推荐初学者使用
2. **自定义安装**（输入 2）── 适合需要指定工具链路径的高级用户
3. **取消安装**（输入 3）

## 安装后配置

```bash
# 将 Rust 环境变量加入当前 shell（或重新打开终端）
source "$HOME/.cargo/env"

# 验证安装
rustc --version
cargo --version
```

## 可能遇到的问题与解决

```
# 常见错误：缺少链接器
# error: linker `cc` not found
```

**解决方法**（Debian/Ubuntu）：

```bash
sudo apt update
sudo apt install build-essential   # 安装 gcc、make 等编译工具
```

## 卸载（可选）

```bash
# 如果以后需要卸载 Rust
rustup self uninstall
```

---

<!--
  提示：本章节展示了 bash 代码块、列表、引用等常用 md 语法。
  mdBook 会自动为代码块添加语法高亮（使用 highlight.js）。
-->
