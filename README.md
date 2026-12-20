# Impor（I++）

官网与安装包发布处。作者 **Everett131113**。

Impor（I++）是一门从零写起的编程语言：词法、语法、AST、字节码 VM、GC、FFI 全部自己实现，带自举编译器，编译毫秒级，产出自包含的 Windows exe、C ABI 动态库与 WebAssembly。

- **官网**：https://everett131113.github.io/Impor/
- **作者身份与可核验证据**：https://everett131113.github.io/Impor/authorship/

## 下载

Windows x64。语言版本 **5.17**，最新打包 **5.17.3**。

| 形式 | 文件 | 体积 | 说明 |
|---|---|---|---|
| 安装程序 | `Impor-5.17.1-Setup-x64.exe` | 5.9 MB | 只装原生 CLI、自举编译器、tcc 与标准库，不需要 CPython |
| 压缩包 | `Impor-5.17.3-Windows-x64.zip` | 2.8 MB | 解压即用、无需安装；编译器带作者署名 |
| macOS / Linux | 从源码构建 | — | 见下方「源码在哪」 |

两个文件都通过 [Releases](https://github.com/Everett131113/Impor/releases) 分发，同目录附 `.sha256`，下载后可自行校验。

安装完成后在终端运行：

```text
impor version
```

应输出 `Impor 5.17 · 原生 CLI（Impor 自写，不需要 CPython）`。

## 源码在哪

**本仓库只放官网与安装包，不放源码。** 源码分两处：

- **[impor-lang](https://github.com/Everett131113/impor-lang)** —— Python 版完整实现，主分支代码版本 5.36.0
- **[impor-core](https://github.com/Everett131113/impor-core)** —— 原生 C 核心：手写词法、语法、字节码 VM、GC、FFI

社区与可复制的示例：[impor-site](https://github.com/Everett131113/impor-site)

> 版本说明：本仓库 Releases 发布的是**打包版本**（当前 5.17.x）。`impor-lang` 主分支代码已推进到 5.36.0，尚未打包成新的安装包。要追最新代码请直接用源码构建；要即装即用请用本仓库的包。

## 许可证

代码 [Apache-2.0](LICENSE)，第三方组件见 [NOTICE](NOTICE)。

「Impor」「I++」名称与图标是保留商标，fork 后须改名、换图标并注明来源，详见 [TRADEMARK.md](TRADEMARK.md)。

## 作者

Everett131113，唯一作者。

身份可核验：签名提交、Software Heritage 永久归档、PyPI 上传时间等证据集中在[作者页](https://everett131113.github.io/Impor/authorship/)，每一条都给了可自行执行的核验命令。
