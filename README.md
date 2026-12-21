# 口袋代码 · PocketCode

口袋代码是一款 Android 多语言代码编辑器，适合在手机上写代码、做单文件练习和管理小型工作区。五个版本都可以编辑代码，区别主要在于能运行哪些语言，以及运行时是否需要联网。

## 五个版本怎么选 / Choose an edition

| 版本 / Edition | Android | 本机可运行 / Local | 联网功能或要求 / Network | HTML / CSS |
| --- | --- | --- | --- | --- |
| [标准版 Full v1.0.4](https://github.com/Dione123X/PocketCode1/releases/download/v1.0.4/PocketCode-Full-v1.0.4.apk) | 7.0+ | JavaScript；Python 初次下载运行环境后可本机运行 / Python after initial runtime download | 可切换到云端 Python；C/C++ 配置、Java、Go、Rust、Kotlin 依赖所选云端服务 / Cloud compilation | 本地预览 / Local preview |
| [轻量版 Lite v1.0.4](https://github.com/Dione123X/PocketCode1/releases/download/v1.0.4/PocketCode-Lite-v1.0.4.apk) | 7.0+ | 只编辑，不运行 / Edit only | 无需联网 / None | 仅编辑 / Edit only |
| [学习版 Study v0.1.1](https://github.com/Dione123X/PocketCode1/releases/tag/study-v0.1.1) | 7.0+ | C、C++、Python、Java、JavaScript | 无需联网 / None | 仅编辑 / Edit only |
| [现代语言版 Modern v0.1.4](https://github.com/Dione123X/PocketCode1/releases/tag/modern-v0.1.4) | 8.0+ | Go、Rust、Kotlin K2¹ | 无需联网 / None | 仅编辑 / Edit only |
| [全离线版 Offline v0.1.0](https://github.com/Dione123X/PocketCode1/releases/tag/offline-v0.1.0) | 8.0+ | C、C++、Python、Java、Go、Rust、Kotlin K2¹、JavaScript | 无需联网 / None | 仅编辑 / Edit only |

¹ Kotlin 使用 K2 在设备上编译，由受限的字节码解释器执行。适合基本控制台练习，不是完整 JVM 或 Gradle 环境。部分标准库可用，不支持自定义类、浮点运算或协程。

### 核心功能

- **多语言编辑**：支持 Python、JavaScript、Java、C/C++、Kotlin、Go、Rust 和 HTML/CSS 的语法高亮及新建文件模板。
- **手机端编辑**：自动缩进、括号和引号配对、查找替换、行号跳转、撤销和重做。快捷栏可插入常用符号、切换注释、复制或删除行。
- **代码阅读**：函数大纲、代码折叠、只读模式、深浅主题、字号、行号和自动换行。
- **工作区**：支持多标签页和目录；代码可在本机保存，支持文件导入、导出及工作区 ZIP 导出。

### 运行与安装

- 标准版使用云端模式时，会把当前源码和标准输入发给所选服务。请勿提交密钥等敏感信息。
- 学习、现代语言、全离线版内置表列运行环境，不申请互联网权限；面向单文件练习，不提供第三方依赖管理。Java 运行需 WebView 支持 WasmGC，Rust 运行需支持 Wasm JSPI。各版本可共存，工作区互不共享，换版本前请先导出代码。
- 三个离线版均已发布。APK、校验文件、第三方声明及对应源码材料都在各自发布页的 **Assets**。

## English

PocketCode is a multi-language Android editor with syntax highlighting, auto-pairing, find and replace, folding, a function outline, and workspace import/export. See the table above for Android requirements and runtime support. Unlisted languages can still be edited, but not run in that edition.

Full runs JavaScript and previews HTML locally. Its Python runtime requires an initial download; cloud execution sends the current source and standard input to the selected service. Lite is for editing only. Study, Modern and Offline ship their listed runtimes and request no Internet permission. They target single-file console exercises rather than external packages or Gradle projects.

Kotlin K2 compiles on-device, but the included interpreter supports only a limited set of bytecode and library features. Java needs WebView WasmGC; Rust needs Wasm JSPI. Editions keep separate workspaces, so export files before switching or uninstalling.

## 下载 / Downloads

[标准版和轻量版 v1.0.4 / Full and Lite](https://github.com/Dione123X/PocketCode1/releases/tag/v1.0.4) · [所有 Releases](https://github.com/Dione123X/PocketCode1/releases)
