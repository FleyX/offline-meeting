# 技术方案

本文记录已选的处理流程和候选实现。模型、分段参数及资源预算要经过[验证](validation.md)后再确定。

## 四端共享与平台边界

采用 [Flutter](https://docs.flutter.dev/platform-integration) 与 Dart，移动端在会议列表和详情页之间切换，桌面宽窗口并排显示列表和详情。共用录音控制、文字编辑、回放、模型管理和导出组件。Riverpod 管理状态，go_router 管理导航。见 [ADR 0003](adr/0003-flutter-cross-platform.md)。

| 层次 | 职责 |
| --- | --- |
| 平台采集 | 选择音源、请求权限、维持录音、写入本地分片，报告采集进度、格式变化和中断 |
| 共享处理 | Dart 管理语音分段、识别队列、分人、时间对齐和任务恢复。通过 [sherpa_onnx](https://pub.dev/packages/sherpa_onnx) 调用原生推理 |
| 数据与导出 | 使用 [Drift 与 SQLite](https://drift.simonbinder.eu/platforms/) 保存会议、分片索引、任务进度、识别结果、发言区间和人工编辑，生成 Markdown 与 TXT |

用平台通道传递控制命令和状态，按需通过插件或原生接口处理音频。先用 [record](https://pub.dev/packages/record) 验证麦克风采集，单独验证[后台录音](https://github.com/llfbandit/record/blob/main/doc/bg_recording.md)和桌面系统音频。若插件无法达到录音可靠性目标，再在对应平台补充原生实现。

## 录音与逐句转写

```text
麦克风 ─────┐
            ├─ 各路采集缓冲 ─┬─ 分段写盘 → 原音、音源与时间索引
桌面系统音频 ┘                └─ 有界识别队列 → VAD → 逐段识别 → 转写草稿
```

- 录音模块独立于界面和推理运行。音频回调只做必要的缓冲交接，文件写入、数据库操作和模型调用均在回调外完成。耗时识别在工作 Isolate 中执行，界面只消费结果和进度。
- 每路按实际设备格式采集，统一为 16 kHz 单声道供模型使用。首轮验证每路以 PCM Int16 分段落盘，推理时按需转换为 Float32。
- 记录每路相对会议开始的时间偏移、采样位置、静音和中断。双路模式分别保存两路音频，用同一时钟对齐并检查长时间漂移。一路中断时保留另一条可用音轨，标记缺口。
- 语音活动检测（VAD）用于寻找停顿。长发言在适当位置切分，保留边界上下文并消除重复文字。一次停顿不一定对应换人。
- 识别队列积压时记录未处理区间，稍后从磁盘补齐。发热或内存压力升高时先暂停推理，保留采集和写盘。

## 各平台采集与生命周期

| 平台 | 录音方案 | 验证重点 |
| --- | --- | --- |
| iOS | AVFoundation 管理音频会话、采集和格式转换，配置麦克风用途说明和 [audio 后台模式](https://developer.apple.com/documentation/avfaudio/avaudiosession/category-swift.struct/record) | 锁屏写盘、来电、路由变化、媒体服务重置。停录后可评估 [BGContinuedProcessingTask](https://developer.apple.com/documentation/BackgroundTasks/performing-long-running-tasks-on-ios-and-ipados) |
| Android | 前台请求麦克风权限并启动 [microphone 类型的前台服务](https://developer.android.com/develop/background-work/services/fgs/service-types)，显示录音通知，按需通过 AudioRecord 采集 | 系统版本与厂商省电策略、切后台、锁屏、服务中断与恢复 |
| Linux | 麦克风输入及 [PipeWire 输出监听](https://docs.pipewire.org/group__pw__keys.html) | 输出设备选择、采样率变化、音源消失与重连 |
| Windows | 麦克风输入及 [WASAPI 回环采集](https://learn.microsoft.com/en-us/windows/win32/coreaudio/loopback-recording) | 默认输出切换、设备断开及双路时钟偏差 |

移动端首期只采集麦克风。桌面端可选择麦克风、系统音频或双路录音。开始采集系统音频前提示可能包含其他应用声音。音源与发言人分开记录，避免将多个远端参会人归为同一人。外放时检查麦克风串音和重复文本。桌面锁屏和主机睡眠分别处理，睡眠后检查并标记缺口。

## 会后整理

1. 补齐尚未识别的音频，已完成的片段沿用已有结果。
2. 根据语音活动区间提取声纹并聚类。默认自动估计发言人数，用户也可指定实际发言人数。身份只在本次会议内有效。
3. 将片段内的 token 时间戳换算成会议时间，按发言区间分配文字。处理跨边界英文子词和标点。多人重叠或证据不足时保留不确定标记。
4. 合并同一人的连续发言，生成可回听、编辑、全场改名和导出的记录。会后任务按阶段保存进度，允许中断后恢复。

每路两小时 16 kHz 单声道音频约占 230.4 MB（Int16）。若一次性转为 Float32 数组，仅采样值就约占 460.8 MB。[Dart 分人接口](https://github.com/k2-fsa/sherpa-onnx/blob/v2.0.4/flutter/sherpa_onnx/lib/src/offline_speaker_diarization.dart)还会复制到原生缓冲区。避免两路长音频同时全量载入，实测分块处理的内存峰值。采用重叠分块时，根据可靠发言片段的声纹跨块匹配，对重叠区去重。不同块中的相同编号可能指向不同的人。

## 模型候选

使用 [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) 封装推理。先测试下列组合，保持实时采集、模型推理和导出之间的接口独立。

| 任务 | 首轮候选 | 对比与注意事项 |
| --- | --- | --- |
| 语音活动检测 | [Silero VAD](https://k2-fsa.github.io/sherpa/onnx/vad/silero-vad.html) | 备选 FireRedVAD |
| 逐句转写 | [SenseVoice-Small INT8](https://k2-fsa.github.io/sherpa/onnx/sense-voice/pretrained.html)，2024-07-17 原版，自动语言、开启 ITN | 对比 [FireRedASR2-CTC INT8](https://k2-fsa.github.io/sherpa/onnx/FireRedAsr/v2-ctc.html)。核对英文术语、数字和 token 时间戳 |
| 说话人分割与声纹 | [Pyannote Segmentation 3.0 与 3D-Speaker ERes2Net Base](https://k2-fsa.github.io/sherpa/onnx/speaker-diarization/models.html) | 声纹对比 CAM++ 中英模型，聚类先用内置实现 |
| 可选高精度重新转写 | [FireRedASR2-AED INT8](https://k2-fsa.github.io/sherpa/onnx/FireRedAsr/pretrained.html) | 对比 [Qwen3-ASR 与 Fun-ASR-Nano](https://k2-fsa.github.io/sherpa/onnx/c-api/html/offline_asr.html)，须验证对应版本的时间戳能力 |

高精度重新转写由用户主动发起，需要原音和已在本机准备好的模型。按阶段卸载暂时不用的模型。若高精度模型缺少细粒度时间戳，可尝试按已知发言区间重新识别，并验证切分处的漏字和归属。替换结果前应保留人工校对内容。是否值得增加模型体积和等待时间，取决于实际会议样本的改善程度。

## 离线模型与数据保留

- 基础模型随应用提供，安装完成后无需联网即可录音、转写、分人和导出。可选模型由用户主动下载或从本地导入。更新前检查模型版本、兼容性和文件摘要，失败时保留可用版本。公开分发前逐项核对许可。
- 各设备独立保存数据，不提供跨设备自动同步。检查系统备份范围、诊断日志和导出临时文件。会议数据不随模型请求发送。
- 删除录音时若有未完成任务，先提示可能无法补齐内容。确认后停止依赖音频的任务，清除所有音轨、分片、声纹和相关临时文件，禁用回放、重新分人及重新转写。保留可编辑、可导出的文字、时间戳和发言人标签。
- 删除会议会一并清除应用内的文字和关联数据。用户已导出到其他位置的副本独立管理。

## 开发与构建

在 Linux 上开发共享代码、运行桌面端并调试 Android 真机。计划使用 GitHub Actions 分平台构建，固定 Flutter、Dart 依赖与模型版本，提交应用的依赖锁文件和必要的平台工程文件。构建只使用可公开的样本与获准分发的资源。

| 目标 | 构建环境 | 预期产物 |
| --- | --- | --- |
| Linux | Ubuntu | 桌面应用包 |
| Android | Ubuntu，Android SDK | APK |
| Windows | Windows，Visual Studio 工具链 | 包含运行依赖的桌面应用包 |
| iOS | macOS，Xcode | 未签名的真机 Release IPA |

iOS 仍使用 [SideStore](https://docs.sidestore.io/docs/installation/prerequisites.html) 在设备端重签名和安装，定期检查[续签状态](https://docs.sidestore.io/docs/faq)。个人配对文件、真实会议内容和签名凭据不进入仓库。各端构建、安装和更新流程均待验证。
