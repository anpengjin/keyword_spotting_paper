# 05 GitHub 热门项目：开放命令词识别 / 唤醒词 / 小型 ASR 代码全景

> **数据说明**
> - 元数据来自 GitHub REST API，**快照日期 2026-12-17**（保存在 [`github_repos.json`](github_repos.json)，共 **242** 条；本文重点点评其中 **37 个**，并附“其他值得关注”清单）。star/fork 为当日数值，会随时间变化；最近更新取 `pushed_at`。
> - 检索关键词包括：keyword spotting、wake word、KWS、open-vocabulary KWS、few-shot KWS、user-defined keyword、spoken term detection、small-footprint KWS、ESP32 wake word、sherpa-onnx、icefall、WeKws、microWakeWord 等；已剔除同名无关仓库（如 “kWSL”“KWStyle”“KWStepper” 等）。
> - **许可提示**：仓库 `license` 字段为空（None）**不等于**可以自由使用——默认保留所有权利，商用前必须联系作者或取得书面授权；`NOASSERTION` 表示 GitHub 未能自动识别（需读仓库 LICENSE/NOTICE）；模型权重、预训练数据常有**独立于代码**的许可（例如 Oído、sherpa-onnx 的模型）。
> - 与本项目最直接相关的论文深读见 [07_小型ASR与解码专题.md](07_小型ASR与解码专题.md)；训练选型见 [04_开放命令词识别训练方案.md](04_开放命令词识别训练方案.md)。

---

## 0. 一页选型结论

| 目标 | 推荐组合（均需核对模型/数据许可） | 备选 |
|---|---|---|
| **端侧流式部署（中英 KWS/ASR）** | `k2-fsa/sherpa-onnx`（Apache-2.0）+ 其 zipformer KWS / 3M 中英 KWS 模型 | `FunASR`（云端/服务端）、`onnx-wakeword`（~102 KB INT8 超小模型） |
| **固定词表唤醒词训练（MCU/ESP32）** | `OHF-Voice/micro-wake-word` + `esphome/micro-wake-word-models`；或 `wenet-e2e/wekws`；中文可用 `modelscope/kws-training-suite`（MIT） | `openWakeWord`（PC/树莓派级，合成数据训练简单）、`livekit-wakeword`、`nanowakeword` |
| **小型 ASR + 关键词解码（论文复现）** | `k2-fsa/icefall`（训练 CTC/Transducer）+ `X-LANCE/KWStreamingSearch`（TDT/CDC/MFA 流式关键词搜索实现） | `NVIDIA/NeMo`（CTC/RNN-T/TDT + WCTC 偏置需自实现）、`wenet-e2e/wenet`（U2/热词） |
| **开放词表 / 零样本研究原型** | `lingjzhu/clap-ipa`（音素-语音对比）、`ncsoft/PhonMatchNet`、`harvard-edge/multilingual_kws`（MSWC 少样本）、`MM-KWS` | `DMA-KWS`（无 license，仅读代码）、`LibriPhrase`（评测） |
| **端侧 MCU 参考实现** | `ARM-software/ML-KWS-for-MCU`、`TC-ResNet`、`esp-sr`、`oido`（ESP32-S3 开放词表 ASR，GPLv3） | `onnx-wakeword`、`micro-wake-word` 系列 |
| **数据/评测/调研入口** | `awesome-keyword-spotting`、`Picovoice/wake-word-benchmark`、`LibriPhrase`、`sonos/keyword-spotting-research-datasets` | 06 文档的 LibriPhrase/WenetPhrase/MSWC 等 |

**三条最重要的避坑提醒**
1. **Porcupine** 仓库代码是 Apache-2.0，但运行需 AccessKey、自定义唤醒词走 Picovoice Console、**商用需付费授权**，不能把“开源仓库”当免费商用引擎。
2. **esp-sr** 为 `NOASSERTION`，其 ESP-SR 模型/算法授权历史上对商用有限制条款，量产前必须让法务读 LICENSE；**openWakeWord 用的是合成数据 + 预训练模型**，仍需核对模型卡与依赖（onnxruntime 等）许可。
3. **无 license 的新论文仓库**（`DMA-KWS`、`ImKWS`、`GigaPhrase-1000`、`KWStreamingSearch` 的 GitHub API 许可字段、`multilingual_kws`、`sonos` 数据集）只能作为**方法参考**，不要直接复制代码/数据进商用产品；`oido` 为 **GPL-3.0**，模型含 **CC-BY-SA-4.0**（streaming/int4），商用集成需评估传染性与 ShareAlike。

---

## 1. A 组：生产级语音工具箱与 ASR/解码底座（9 个）

| 仓库 | Star / Fork | License | 语言 / 最近更新 | 特点与用途 | 与本项目相关性 / 许可风险 |
|---|---|---|---|---|---|
| [`k2-fsa/sherpa-onnx`](https://github.com/k2-fsa/sherpa-onnx) | 16,687 / 2,027 | Apache-2.0 | C++；2026-12-17 | 离线/流式语音全家桶：ASR、TTS、声纹、VAD、**Keyword spotting**、说话人分离等；多语言绑定（Python/C++/Kotlin/Swift/C#/Go/JS 等），Android/Web/嵌入式示例；提供 zipformer 中英 KWS 模型（如 `sherpa-onnx-kws-zipformer-zh-en-3M-2025-12-20`）与关键词文件+boost 配置；社区极活跃 | **★★★ 部署首选**：一级/二级 KWS 与小型 ASR 可直接落地到 Linux/Android/嵌入式。风险：代码 Apache-2.0 宽松，但**各预训练模型有各自许可/来源**（部分衍生自非商业语料），需逐个核对模型卡 |
| [`modelscope/FunASR`](https://github.com/modelscope/FunASR) | 21,333 / 2,174 | MIT | Python；2026-12-16 | 工业级 ASR 工具链：Paraformer/SenseVoice、FSMN-VAD、标点、说话人、热词/上下文偏置（contextual Paraformer）、离线/流式/边缘部署与 OpenAI 兼容服务；中文生态强 | **★★★ 云端复核/热词 ASR 底座**：用于报警事件转写、热词偏置（地点/人名/设备名）。注意 README 未直接主打 KWS；模型权重许可需分项核对（ModelScope 上部分模型为单独许可） |
| [`PaddlePaddle/PaddleSpeech`](https://github.com/PaddlePaddle/PaddleSpeech) | 12,702 / 1,950 | Apache-2.0 | Python；2026-08-12 | 一体化语音工具包：流式/非流式 ASR（DeepSpeech2/Conformer/Whisper 等）、TTS、声纹、VAD、标点、关键词/命令词示例与移动端部署（Paddle-Lite） | **★★ 中文 ASR/声纹备选**：适合快速出中文基线；KWS 专门功能弱于 sherpa/WeKws。模型/数据许可另核 |
| [`speechbrain/speechbrain`](https://github.com/speechbrain/speechbrain) | 11,986 / 1,775 | Apache-2.0 | Python；2026-11-25 | PyTorch 语音工具包：ECAPA-TDNN 声纹、ASR（CTC/Transducer）、增强、分离；HuggingFace 集成好，recipes 规范 | **★★ 声纹门控/说话人编码器训练**（P59 ZP-KWS 类门控；ECAPA 小模型）；不专门做 KWS 但组件复用方便 |
| [`wenet-e2e/wenet`](https://github.com/wenet-e2e/wenet) | 5,260 / 1,193 | Apache-2.0 | Python/C++；2026-12-17 | 生产级端到端 ASR：U2 CTC/Attention、流式、attention rescoring、上下文热词/偏置、多平台运行时（x86/ARM/Android/iOS） | **★★ 小型 ASR 底座备选**：U2-KWS（P23）两遍思想与热词偏置的工程底座；中文 recipe 丰富 |
| [`k2-fsa/icefall`](https://github.com/k2-fsa/icefall) | 1,542 / 445 | Apache-2.0 | Python；2026-12-17 | 基于 k2 + lhotse 的 recipes 集合：CTC、Transducer、Zipformer、Whisper 等；模型可直接交给 sherpa-onnx/sherpa-ncnn 部署；含中文/英文多数据集配方与预训练模型 | **★★★ 训练小型 CTC/Transducer 声学模型的首选**（组合 B 路线）；需自行适配关键词搜索解码（配合 `KWStreamingSearch`） |
| [`k2-fsa/k2`](https://github.com/k2-fsa/k2) | 1,376 / 243 | Apache-2.0 | Cuda / C++；2026-12-16 | 可微 FSA/FST 算法库（PyTorch 兼容）；支持 CTC/Transducer 损失与图搜索 | **★★ 关键词+filler 图解码底座**：NTC-KWS 的噪声弧、关键词 WFST、WFST 约束解码都可用 k2/icefall 实现；学习曲线较陡 |
| [`NVIDIA/NeMo`](https://github.com/NVIDIA/NeMo) | 18,851 / 3,715 | Apache-2.0 | Python；2026-12-17 | 大模型/语音框架：CTC、RNN-T、TDT、标点、说话人、Whisper 等；教程完善、TDT 解码器齐全 | **★★ 复现 WCTC-Biasing（P14）与 TDT 相关工作的底座**；依赖较重、偏 GPU。模型许可分项核对 |
| [`X-LANCE/KWStreamingSearch`](https://github.com/X-LANCE/KWStreamingSearch) | 100 / 7 | 无（GitHub API 未识别；README 标 Apache-2.0） | Python；2025-06-25 | **论文官方流式关键词搜索解码实现**：`CTC/ctc_streaming_search.py`、`CTC/cdc_streaming_search.py`、`MFA/mfa_streaming_search.py`、`Transducer/trans_streaming_search.py`、`fusion_strategy.py`；对应 TDT-KWS（P64）、CDC-KWS（P66）、MFA-KWS（P12） | **★★★ 小型 ASR + 解码核心参考**：直接提供帧同步/帧异步/一致性融合解码器。风险：仓库无 LICENSE 文件（README badge 自称 Apache-2.0），商用前建议确认并保留出处；依赖/数据（Snips/MobvoiHotwords 等）另核 |

> 其他：`thewh1teagle/sherpa-rs`（313★，MIT，Rust 绑定 sherpa-onnx）适合 Rust 端侧集成；librispeech 等 recipe 的数据许可见 [06 数据集与资源](06_数据集与资源.md)。

---

## 2. B 组：唤醒词训练与端侧部署（11 个）

| 仓库 | Star / Fork | License | 语言 / 最近更新 | 特点与用途 | 与本项目相关性 / 许可风险 |
|---|---|---|---|---|---|
| [`Picovoice/porcupine`](https://github.com/Picovoice/porcupine) | 5,034 / 586 | Apache-2.0（仓库代码） | Python；2026-12-16 | 商用级端侧唤醒词引擎，跨平台（树莓派/Android/iOS/浏览器/嵌入式）；预置/自定义唤醒词，低误报、低资源占用，生态成熟 | **★★ 快速原型/对标基线**：可作精度/延迟参照。**风险高**：需 AccessKey，自定义唤醒词走 Picovoice Console，**商用必须购买授权**，不能以 Apache-2.0 仓库代替商业许可 |
| [`dscripka/openWakeWord`](https://github.com/dscripka/openWakeWord) | 3,024 / 379 | Apache-2.0 | Jupyter Notebook / Python；2025-12-30 | 开源唤醒词框架：用 **TTS 合成数据**训练自定义词，预置 “Hey Jarvis/alexa/Mycroft” 等模型；onnxruntime 推理，支持 x86/树莓派/Android 示例；文档友好、上手快 | **★★★ 二级/一级固定词快速起 baseline**：合成数据流程与嘉楠/报警盒“冷启动”思路一致；适合 PC/树莓派级，不是 MCU 级；需核对预训练模型与训练数据（TTS 音色许可） |
| [`espressif/esp-sr`](https://github.com/espressif/esp-sr) | 1,611 / 236 | NOASSERTION（需读 LICENSE） | C；2026-12-16 | 乐鑫官方语音识别库：WakeNet 唤醒词、MultiNet 命令词、语音前端（AFE/VAD/AEC/NS）、ESP32/ESP32-S3/ESP32-P4 支持；与 ESP-IDF 深度集成 | **★★★ 形态 A（ESP32 主控）必看**：中文唤醒词/命令词现成方案。**风险**：NOASSERTION，ESP-SR 模型/算法条款可能限制商用/需授权，量产前必须法务确认 |
| [`OHF-Voice/micro-wake-word`](https://github.com/OHF-Voice/micro-wake-word) | 987 / 135 | Apache-2.0 | Python/TF；2026-07-06 | 面向低功耗设备（TFLite Micro）的唤醒词训练框架；合成语音 + 数据增强训练；早期版本但迭代快；原 `kahrendt/microWakeWord` 已迁移并重定向至此 | **★★★ MCU/ESP32 级一级唤醒词训练首选**：产出的 `.tflite` 可直接用于 ESPHome `micro_wake_word`。注意官方说明“训练出好模型仍较难”，需要足够合成与负样本 |
| [`MycroftAI/mycroft-precise`](https://github.com/MycroftAI/mycroft-precise) | 967 / 241 | Apache-2.0 | Python；2023-11-25 | 轻量 RNN 唤醒词监听器；易训练自定义词（名字到咳嗽声）；曾经的开源语音助手默认唤醒引擎 | **★★ 经典教学/对照基线**；已停更（2023），新项目更建议 openWakeWord/microWakeWord；旧 TensorFlow 依赖安装较麻烦 |
| [`wenet-e2e/wekws`](https://github.com/wenet-e2e/wekws) | 781 / 151 | Apache-2.0 | Python；2026-07-23 | 端到端小足迹 KWS 训练工具链（WeKws 论文 P62）：支持多唤醒词、自定义词表、流式训练与部署、声纹组合路线；中文 recipe 可用 | **★★★ 一级固定词训练主力**：模型小（几十 k–几百 k 参数），适合 BC-ResNet/TC-ResNet 系列；教程基于 GSC 等公开集，中文需自备数据 |
| [`livekit/livekit-wakeword`](https://github.com/livekit/livekit-wakeword) | 335 / 67 | Apache-2.0 | Python；2026-12-17 | 2026 年新开源唤醒词库；README 自称 89%@0.5 FA/h（对比 openWakeWord 46%、nanowakeword 49%）；训练约 11 分钟；标准模型约 7 MB、micro 版 451 KB 可跑 ESP32 | **★★ 新锐候选**：若指标可复现，适合替代 openWakeWord；上线前需独立复测其宣称指标并核对依赖许可 |
| [`modelscope/kws-training-suite`](https://github.com/modelscope/kws-training-suite) | 165 / 34 | MIT | Python；2023-05-26 | 阿里达摩院开源的中文 KWS 训练套件：强制对齐、正/负/噪声数据配方（可自动下载 AISHELL-2、DNS-Challenge、MUSAN，约 170G）、60+ 关键词训练与部署流程；中文文档完整 | **★★★ 中文固定命令词训练起点**：与本项目“布防/撤防”类词表最贴近；缺点：2023 后未更新、依赖旧版本框架；数据许可（AISHELL-2 等）需自行核对（仅研究/需授权） |
| [`esphome/micro-wake-word-models`](https://github.com/esphome/micro-wake-word-models) | 140 / 89 | Apache-2.0 | 模型；2026-10-01 | ESPHome `micro_wake_word` 官方模型库（`.tflite` + manifest）；Apache-2.0 明确覆盖模型权重与 manifest | **★★ 可直接用于 ESP32 智能家居原型**；词多为英文（okay_nabu 等），中文需自行训练（可用 OHF-Voice/micro-wake-word） |
| [`arcosoph/nanowakeword`](https://github.com/arcosoph/nanowakeword) | 138 / 16 | Apache-2.0 | Python；2026-11-08 | 轻量唤醒词引擎：用极少数据训练自定义模型、CPU 上毫秒级推理、pip 安装；含 Colab 训练 notebook 与多平台示例（Home Assistant 等） | **★★ 快速个性化 Demo**；模型宣称精度需复测（livekit 对比宣称 49%@0.5 FA/h），适合原型/辅助，不建议作为唯一量产引擎 |
| [`voicute/onnx-wakeword`](https://github.com/voicute/onnx-wakeword) | 104 / 18 | MIT | C/Python；2026-12-03 | 纯离线推理引擎：**约 102 KB INT8** 模型，Causal TCN + mel 前端 + matched-head；支持 ESP32/Android/Web/Python/Wyoming；从 “输入关键词” 到导出模型的全路径开源（训练在线服务 voicute.com） | **★★ 超小端侧参考**：适合资源极度受限的 MCU 级方案；在线训练服务的输出模型/服务条款需单独核对，不必然涵盖在 MIT 代码许可内 |

---

## 3. C 组：模型实现 / 研究原型 / 论文官方代码（10 个）

| 仓库 | Star / Fork | License | 语言 / 最近更新 | 特点与用途 | 与本项目相关性 / 许可风险 |
|---|---|---|---|---|---|
| [`ARM-software/ML-KWS-for-MCU`](https://github.com/ARM-software/ML-KWS-for-MCU) | 1,263 / 432 | Apache-2.0 | C / TF；2019-04-10 | “Hello Edge”论文官方代码：DNN/CNN/DS-CNN 等小模型训练脚本与 Cortex-M 部署示例；KWS 入门经典 | **★★ MCU 端一级模型历史基线**；已停更，TensorFlow 1.x 脚本需移植；参考价值 > 直接复用 |
| [`castorini/honk`](https://github.com/castorini/honk) | 525 / 121 | MIT | Python；2023-05-22 | Google Speech Commands CNN 的 PyTorch 复现（ResNet 等），配套论文 Honk；结构清晰、训练脚本简单 | **★★ 小模型架构与训练教学参考**；停更，适合快速阅读/改 BC-ResNet 前身的基线 |
| [`mindorii/kws`](https://github.com/mindorii/kws) | 388 / 76 | MIT | Python；2023-03-24 | 端到端 KWS + VAD 架构（语音命令/唤醒词），含 TensorFlow/PyTorch 与移动端示例；较早把 VAD 与 KWS 联合考虑的项目 | **★★ 参考 VAD+KWS 联动设计**（降低静音误报与功耗）；停更，框架旧 |
| [`hyperconnect/TC-ResNet`](https://github.com/hyperconnect/TC-ResNet) | 232 / 56 | Apache-2.0 | Python；2023-03-24 | 论文 “Temporal Convolution for Real-time KWS on Mobile Devices” 官方代码：TC-ResNet 系列，1.4 ms/0.5M 参数级实时 | **★★ 一级模型轻量时序卷积基线**；适合超低延迟 MCU/DSP 场景；停更但结构仍有价值 |
| [`castorini/howl`](https://github.com/castorini/howl) | 216 / 31 | MPL-2.0 | Python；2024-07-25 | Firefox Voice 实际部署的开源唤醒词系统（数据集、训练、推理）；支持 Speech Commands、Common Voice | **★★ 实际部署经验与评测流程**；MPL-2.0（文件级 copyleft，注意修改文件分发义务）；已停更（Firefox Voice 项目结束） |
| [`harvard-edge/multilingual_kws`](https://github.com/harvard-edge/multilingual_kws) | 193 / 42 | 无（未声明） | Jupyter Notebook；2024-12-06 | 少样本跨语言 KWS 官方代码 + MSWC 数据集（50 语言）；Interspeech 2021 “Few-Shot Keyword Spotting in Any Language” 与 NeurIPS 2021 D&B | **★★ 多语言/少样本 QbE 研究起点**（对应 P37）；**无 license = 仅参考**，商用需联系作者；MSWC 数据许可另核 |
| [`ARM-software/keyword-transformer`](https://github.com/ARM-software/keyword-transformer) | 151 / 40 | Apache-2.0 | Jupyter Notebook；2022-04-29 | Interspeech 2021 Keyword Transformer (KWT) 官方实现：自注意力 KWS，1–3M 参数达 SOTA；含结构消融 | **★★ 小模型注意力骨干参考**（P02 综述中对比 BC-ResNet/TC-ResNet）；停更，适合做蒸馏/紧凑化教师或结构对照 |
| [`lingjzhu/clap-ipa`](https://github.com/lingjzhu/clap-ipa) | 102 / 8 | MIT | Jupyter Notebook；2026-06-15 | NAACL 2024 “The taste of IPA” 官方实现：CLAP-IPA 音素-语音对比嵌入，支持任意语言零样本 KWS 与强制对齐（IPAPACK，115+ 语言）；模型在 HuggingFace `anyspeech/clap-ipa-*` | **★★★ 跨语言零样本/音素引导首选复现**（P22）；适合做中文拼音/音素空间与手机端多语言命令；模型权重许可需读 HuggingFace 模型卡 |
| [`ncsoft/PhonMatchNet`](https://github.com/ncsoft/PhonMatchNet) | 64 / 9 | BSD-3-Clause | Python；2024-06-03 | PhonMatchNet 官方代码（P19）：音素引导的零样本用户自定义 KWS，PyTorch 分支可用（LibriPhrase/GSC/Qualcomm 数据）；原实现另有 C#/ML.NET 分支 | **★★ 零样本文本注册强基线**：BSD-3 友好；代码较旧但结构清晰，适合作为 04 方案二级路线 A 的参考 |
| [`aizhiqi-work/MM-KWS`](https://github.com/aizhiqi-work/MM-KWS) | 55 / 4 | Apache-2.0 | Python；2026-01-24 | Interspeech 2024 MM-KWS 官方代码：多模态提示（文本/语音嵌入）多语言用户自定义 KWS（P26 同类，WenetPhrase 相关） | **★★ 中文/多语言多模态注册参考**；Apache-2.0 较友好，需核对所用预训练模型与数据许可 |

**C 组补充：2026 三个前沿论文仓库（许可证需注意）**

| 仓库 | Star / Fork | License | 语言 / 最近更新 | 特点 | 风险与用法 |
|---|---|---|---|---|---|
| [`lokutor-ai/oido`](https://github.com/lokutor-ai/oido) | 154 / 13 | **GPL-3.0**（模型 CC-BY-4.0 / CC-BY-SA-4.0） | C；2026-12-14 | ESP32-S3 开放词表流式 ASR（P17）：固件、引擎、模型与板卡 RTF/延迟实测；v2 RTF 0.54/0.72 | **仅英文**；GPLv3 传染性 + streaming/int4 模型 ShareAlike；适合学习内存优化方法而非直接集成 |
| [`aizhiqi-work/DMA-KWS`](https://github.com/aizhiqi-work/DMA-KWS) | 19 / 7 | **无**（未声明） | Python；2026-09-17 | DMA-KWS 训练/微调代码（P15）：双阶段 CTC 音素搜索 + QbyT 音素匹配、多模态注册、持续适应 | **无 license**：只可读不可复制进产品；方法可自研复现。姊妹数据 [`GigaPhrase-1000`](https://github.com/aizhiqi-work/GigaPhrase-1000)（7★，无 license）同样需授权 |
| [`dhyzy123/ImKWS`](https://github.com/dhyzy123/ImKWS) | 1 / 0 | **无**（未声明） | Python；2026-06-21 | ImKWS（P78）：类别不平衡下的测试时自适应（解耦熵最小化 + 多视图一致性） | 无 license；新仓库，仅作为 TTA 思路参考 |

> 其他论文代码：`sherpa-onnx`/`icefall` 内已集成多种 zipformer/Transducer 模型；`Sonos/keyword-spotting-research-datasets` 见 D 组；`SynTTS-Commands-Official`（`lugan113/SynTTS-Commands-Official`，P87 合成命令数据代码）调研时未取得稳定 API 数据，可作为 04 文档合成数据流程参考并自行核对许可。

---

## 4. D 组：资源列表 / 评测基准 / 数据脚本（4 个）

| 仓库 | Star / Fork | License | 语言 / 最近更新 | 特点与用途 | 与本项目相关性 / 风险 |
|---|---|---|---|---|---|
| [`zycv/awesome-keyword-spotting`](https://github.com/zycv/awesome-keyword-spotting) | 295 / 44 | MIT | 列表；2022-05-23 | 最全的 KWS 论文/开源代码/软件/数据集/挑战赛合集，按年份整理到 2022 | **★★ 调研入口**；2022 后未更新，2023–2026 新工作以本 doc 的 02/07 文档与 papers/ 为准 |
| [`Picovoice/wake-word-benchmark`](https://github.com/Picovoice/wake-word-benchmark) | 164 / 30 | Apache-2.0 | Python；2026-07-18 | 科学对比不同唤醒词引擎的精度与运行时指标（准确率/延迟/CPU/内存）的开源框架 | **★★ 自建评测协议的参考**；用其方法但我们应统一到 FA 次/24h + 分层 FRR；注意 Porcupine 自身参与对比可能有立场偏差 |
| [`sonos/keyword-spotting-research-datasets`](https://github.com/sonos/keyword-spotting-research-datasets) | 142 / 20 | NOASSERTION（需核对） | 数据脚本；2020-09-23 | Sonos 发布的 KWS 研究数据集脚本（Hey Snips 等），多篇论文（P12/P13/P54/P64/P65/P66）使用 | **★★ Hey Snips 评测入口**；研究许可，勿直接商用；停更 |
| [`gusrud1103/LibriPhrase`](https://github.com/gusrud1103/LibriPhrase) | 41 / 5 | MIT（代码） | Python；2023-09-02 | LibriPhrase 生成配方（P18 发布）：从 LibriSpeech 筛选 Easy/Hard 短语对，开放词表 KWS 事实标准评测集 | **★★★ 方法对比必备评测集**；代码 MIT；数据衍生自 LibriSpeech（**CC BY 4.0**，须署名，见 06），但属英文朗读域，商用产品须建自有中文报警场景评测集 |

---

## 5. 其他值得关注（未逐项展开）

| 仓库 / 资源 | 快照（2026-12-17） | 一句话说明 |
|---|---|---|
| [`thewh1teagle/sherpa-rs`](https://github.com/thewh1teagle/sherpa-rs) | 313★ / 70，MIT | sherpa-onnx 的 Rust 绑定 |
| [`fwartner/home-assistant-wakewords-collection`](https://github.com/fwartner/home-assistant-wakewords-collection) | 588★ / 84，MIT | 社区 Home Assistant 唤醒词合集（模型/配置为主，含非正式来源，需核对） |
| [`esphome/wake-word-voice-assistants`](https://github.com/esphome/wake-word-voice-assistants) | 239★ / 161，Apache-2.0 | ESPHome 语音助手固件与配置 |
| [`rhasspy/wyoming-openwakeword`](https://github.com/rhasspy/wyoming-openwakeword) | 209★ / 49，Apache-2.0 | openWakeWord 的 Wyoming 协议服务（Home Assistant 生态） |
| [`rhasspy/openWakeWord-cpp`](https://github.com/rhasspy/openWakeWord-cpp) | 44★ / 8，MIT | openWakeWord 的 C++ 移植 |
| [`TaterTotterson/microWakeWords`](https://github.com/TaterTotterson/microWakeWords) | 204★ / 38，无 | Home Assistant VoicePE/Satellite1 固件与 microWakeWords（另有 AGPL-3.0 训练器 Docker 仓库） |
| [`mrusci/ondevice-learning-kws`](https://github.com/mrusci/ondevice-learning-kws) | 49★ / 1，MIT | 端侧少样本开放集 KWS 测试框架（对应 P45/P56 方向） |
| [`kaistmm/Metric-UD-KWS`](https://github.com/kaistmm/Metric-UD-KWS) | 40★ / 1，MIT | 用户自定义 KWS 度量学习官方代码（P42 同类） |
| [`wilkinghoff/kws-dailytalk`](https://github.com/wilkinghoff/kws-dailytalk) | 5★ / 0，GPL-3.0 | TACos（P44）官方代码与 KWS-DailyTalk 数据 |
| [`H-Ali13381/wakeword-forge`](https://github.com/H-Ali13381/wakeword-forge) | 26★ / 2，Apache-2.0 | 2026 年本地优先的个性化唤醒词训练 + ONNX 导出工具 |
| [`alefiury/multilingual_kws_pytorch`](https://github.com/alefiury/multilingual_kws_pytorch) | 10★ / 2，MIT | multilingual_kws 的非官方 PyTorch 复现 |
| [`google-research/google-research`](https://github.com/google-research/google-research) 内 `kws_streaming` | 39,800★ / 8,556，Apache-2.0 | Google KWS Streaming 模型库（BC-ResNet、DS-CNN、TC-ResNet、KWT、Attention 等大量模型与流式推理/量化代码），做一级模型架构对比的宝库 |
| `arXiv` 官方论文代码链接汇总 | — | 87 篇论文中标注代码链接的条目已写入 [02_论文清单与导读.md](02_论文清单与导读.md) 与 [`papers_meta.json`](papers_meta.json) 的 `code` 字段（如有） |

> 说明：`google-research/google-research` 是整个 monorepo 的 star（含非 KWS 项目），其 KWS 子目录为 `google-research/kws_streaming`，Apache-2.0。

---

## 6. 许可与商用风险速查

| 风险等级 | 仓库 | 说明 |
|---|---|---|
| **宽松（代码许可）** | sherpa-onnx、FunASR、PaddleSpeech、speechbrain、wenet、icefall、k2、NeMo、openWakeWord、OHF micro-wake-word、micro-wake-word-models、wekws、kws-training-suite、livekit-wakeword、nanowakeword、onnx-wakeword、ML-KWS-for-MCU、honk、mindorii/kws、TC-ResNet、keyword-transformer、clap-ipa、PhonMatchNet、MM-KWS、awesome-keyword-spotting、wake-word-benchmark、LibriPhrase | Apache-2.0 / MIT / BSD-3 为主，注意**保留版权与 NOTICE**；模型权重/训练数据常另有许可 |
| **弱 copyleft / 文件级** | howl（MPL-2.0） | 修改的文件需按 MPL 开源；链接使用通常可接受，需法务确认 |
| **强 copyleft** | oido（GPL-3.0） | 分发链接/衍生作品可能需开源；内部使用较自由，商用固件集成需评估；模型 CC-BY-SA-4.0（streaming/int4）带 ShareAlike |
| **无 license / 未声明** | KWStreamingSearch（仓库无 LICENSE 文件，README 标 Apache-2.0）、multilingual_kws、DMA-KWS、ImKWS、GigaPhrase-1000、sonos 数据集 | 默认保留所有权利；只读参考或联系作者授权，不复制代码/数据 |
| **NOASSERTION / 特殊条款** | esp-sr、porcupine、sonos datasets | 读 LICENSE/商业条款：esp-sr 可能限制商用；porcupine 商用需 AccessKey/付费授权 |
| **数据/模型独立许可** | WenetSpeech（non-commercial CC BY 4.0）、KeSpeech（非商业/禁演绎/禁分发）、WenetSpeech-Chuan（HF 页待核对）、Hey Snips（研究）、WenetPhrase（衍生自非商业 WenetSpeech）；可商用但须署名：MSWC、LibriSpeech/LibriPhrase 数据（CC BY 4.0） | 详见 [06_数据集与资源.md](06_数据集与资源.md)；训练/评测使用前建立许可台账 |

---

## 7. 建议的项目代码组合（与 04 方案对应）

1. **最小可用 Demo（2–4 周）**：`sherpa-onnx`（推理） + 预置中文 zipformer-KWS 模型 / `openWakeWord`（自定义 PC 端唤醒词） + `modelscope/kws-training-suite` 或 `wekws`（中文固定词训练） + `onnxruntime` 导出。快速验证系统闭环与操作点，不碰论文原型。
2. **端侧 MCU 原型（形态 A）**：`OHF-Voice/micro-wake-word`（或 `esp-sr`，先法务确认；或 `onnx-wakeword` 超小模型）训练 3–6 个紧急词/唤醒词；`esp-sr` 的 AFE/AEC/VAD 或自研前端；一级只跑固定词，触发后联网/切到更高算力。
3. **二级开放命令引擎（12 周内）**：`icefall` 中文 zipformer-CTC 底座（自有/可商用数据训练）+ `KWStreamingSearch` 的 CTC/TDT/CDC/MFA 解码（先确认许可，必要时按论文自研等价实现）+ 关键帧/音素验证（参考 `KWSStreamingSearch`、`PhonMatchNet`、`DMA-KWS` 思路）+ `sherpa-onnx` 部署。
4. **云端复核**：`FunASR`（Paraformer/SenseVoice + 热词偏置）或 Whisper + KG-Whisper（P11）式关键词提示；仅上传候选片段/特征，断网本地闭环。
5. **评测与回归**：`Picovoice/wake-word-benchmark` 的评测框架思想 + 自建中文报警场景测试集（FA 次/24h、分层 FRR）；LibriPhrase（CC BY 4.0 衍生）、GSC 仅作方法对比，WenetPhrase（衍生自非商业 WenetSpeech）不得进入商用训练/评测；商用数据以自有+合成+可商用许可为主。

---

*数据与核对：star/fork/license/语言/更新时间为 2026-12-17 GitHub API 快照（`github_repos.json` 242 条 + 2026-12-17 补查的新论文仓库）；各仓库功能描述来自其官方 README 与公开元数据。许可结论为工程提示，不构成法律意见。*
