# 技术方案

本文记录已选的处理流程和候选实现。模型、分段参数及资源预算要经过[验证](validation.md)后再确定。

## 录音与逐句转写

采用 SwiftUI、Swift 和 AVFoundation。通过 AVAudioSession 管理音频会话，AVAudioEngine 采集，AVAudioConverter 将实际输入格式转换为模型所需的 16 kHz 单声道音频。首轮验证采用 PCM Int16 分段保存，转写时按需转成 Float32。

```text
麦克风 → 采集缓冲 → 格式转换与统一时间轴
                         ├─ 分段写盘 → 原音与分片索引
                         └─ 有界识别队列 → VAD → 逐段识别 → 转写草稿
```

- 音频回调只做必要的缓冲交接。文件写入、推理和数据库操作均在回调外完成。
- 以音频采样位置维护会议时间轴。分片、识别片段与发言区间共享同一时间基准，保留静音的时长和实际中断的起止位置。
- 语音活动检测（VAD）用于寻找停顿。长发言在适当位置切分，保留边界上下文并消除重复文字。一次停顿不一定对应换人。
- 识别队列积压时，记录未处理区间，稍后从磁盘读取。发热或内存压力升高时先暂停推理。用户回到前台或停录后可继续处理。
- 通过 GRDB 使用 SQLite，分别保存分片索引、任务进度、识别结果及其时间戳、发言区间和可编辑的会议记录。可编辑文字不依赖音频文件。

## 会后整理

1. 补齐尚未识别的音频，已完成的片段沿用已有结果。
2. 根据语音活动区间提取声纹并聚类。默认自动估计发言人数，用户也可指定实际发言人数。身份只在本次会议内有效。
3. 将片段内的 token 时间戳换算成会议时间，按发言区间分配文字。处理跨边界英文子词和标点。多人重叠或证据不足时保留不确定标记。
4. 合并同一人的连续发言，生成可回听、编辑、全场改名和导出的记录。会后任务按阶段保存进度，允许中断后恢复。

两小时 16 kHz 单声道音频约占 230.4 MB（Int16）。若一次性转为 Float32 数组，仅采样值就约占 460.8 MB，尚未计入模型和中间数据。长会议需要验证内存峰值。采用重叠分块时，根据可靠发言片段的声纹跨块匹配，对重叠区去重。不同块中的相同编号可能指向不同的人。

## 模型候选

使用 [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) 封装推理。先测试下列组合，保持实时采集、模型推理和导出之间的接口独立。

| 任务 | 首轮候选 | 对比与注意事项 |
| --- | --- | --- |
| 语音活动检测 | [Silero VAD](https://k2-fsa.github.io/sherpa/onnx/vad/silero-vad.html) | 备选 FireRedVAD |
| 逐句转写 | [SenseVoice-Small INT8](https://k2-fsa.github.io/sherpa/onnx/sense-voice/pretrained.html)，2024-07-17 原版，自动语言、开启 ITN | 对比 [FireRedASR2-CTC INT8](https://k2-fsa.github.io/sherpa/onnx/FireRedAsr/v2-ctc.html)。核对英文术语、数字和 token 时间戳 |
| 说话人分割与声纹 | [Pyannote Segmentation 3.0 与 3D-Speaker ERes2Net Base](https://k2-fsa.github.io/sherpa/onnx/speaker-diarization/models.html) | 声纹对比 CAM++ 中英模型，聚类先用内置实现 |
| 可选高精度重新转写 | [FireRedASR2-AED INT8](https://k2-fsa.github.io/sherpa/onnx/FireRedAsr/pretrained.html) | 对比 [Qwen3-ASR 与 Fun-ASR-Nano](https://k2-fsa.github.io/sherpa/onnx/c-api/html/offline_asr.html)，须验证对应版本的时间戳能力 |

高精度重新转写由用户主动发起，需要原音和已在本机准备好的模型。按阶段卸载暂时不用的模型。若高精度模型缺少细粒度时间戳，可尝试按已知发言区间重新识别，并验证切分处的漏字和归属。替换结果前应保留人工校对内容。是否值得增加模型体积和等待时间，取决于实际会议样本的改善程度。

## iOS 生命周期与删除

- 前台申请麦克风权限并开始录音，配置 `NSMicrophoneUsageDescription` 和 `UIBackgroundModes` 的 `audio` 模式。监听来电、音频路由变化及媒体服务重置。恢复失败时明确标记中断。
- [后台录音](https://developer.apple.com/documentation/avfaudio/avaudiosession/category-swift.struct/record)与停录后的计算分别处理。可评估 [BGContinuedProcessingTask](https://developer.apple.com/documentation/BackgroundTasks/performing-long-running-tasks-on-ios-and-ipados)，会后任务须能应对系统取消或资源回收。
- 验证锁屏期间能创建新分片、写数据库和恢复任务。核对系统备份范围、诊断日志及导出临时文件，避免会议数据意外离开设备。
- 删除录音前若有未完成任务，提示可能无法补齐内容。确认后停止依赖音频的任务，清除原音、分片、声纹和相关临时文件，禁用回放、重新分人及重新转写。保留文字和时间戳。删除会议另行清除应用内的全部关联数据。用户已导出到其他位置的副本独立管理。

## Linux 开发与 iPhone 安装

Linux 维护源文件和 [XcodeGen](https://github.com/yonaskolb/XcodeGen) 工程描述。计划通过 Swift Package Manager 集成 [sherpa-onnx 静态产品](https://github.com/k2-fsa/sherpa-onnx/blob/master/ios-swiftui/README.md)，固定依赖版本，保留可复现的依赖解析记录，避免重复链接 ONNX Runtime。

GitHub Actions 计划使用 [Xcode 27 运行环境](https://blog.github.com/changelog/2026-10-15-xcode-27-runner-image-generally-available/)，生成工程、校验模型版本与摘要、执行测试、构建未签名的 iphoneos Release，并将 `Payload/*.app` 打包成 IPA。基础模型随包提供。公开分发前逐项核对模型许可，私有样本和签名凭据不进入 CI。

通过 [SideStore](https://docs.sidestore.io/docs/installation/prerequisites.html) 在设备端重签名和安装，定期检查[续签状态](https://docs.sidestore.io/docs/faq)。发布流程和真实设备兼容性尚未验证。
