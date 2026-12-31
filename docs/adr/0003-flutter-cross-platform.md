# 四端共用 Flutter 与 Dart

项目从个人 iPhone 扩展到 Android、Linux 和 Windows，主要开发环境仍是 Linux。为避免分别维护移动端和桌面端两套界面及业务逻辑，采用 Flutter 自适应布局，Dart 共享会议处理、存储和导出，通过 sherpa-onnx 的 Dart 绑定调用原生推理。首期不引入额外的 Rust 共享层。

## 影响

- 替换原先仅面向 iOS 的 SwiftUI、GRDB 和 XcodeGen 方案。数据库仍使用 SQLite，四端改用 Drift 访问。
- 各端分别处理音频设备、权限、后台运行和打包。共享界面不能替代原生录音的生命周期管理。
- [录音优先](0001-recording-first.md)和[文字独立保留](0002-independent-transcript.md)继续适用于所有平台，包括双路录音。
