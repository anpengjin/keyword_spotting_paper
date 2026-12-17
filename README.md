# 开放命令词识别（Open-Vocabulary Keyword Spotting）调研与工程资料库

> **目标**：面向“对标海康报警盒”的免按键语音/手势报警终端，系统梳理 2021–2026 年开放命令词识别（也称自定义关键词检出、用户自定义唤醒词、Query-by-Example KWS、Text-Defined KWS）的论文、代码、数据集与工程方案。
>
> 整理日期：2026-12-17 ｜ 论文全文：**87 篇 PDF**（2021–2026，全部在 `papers/` 下，按 8 类编号 P01–P87）｜ GitHub 元数据：**242 个仓库**（本文档重点点评 37 个）
>
> **本次更新（第二轮）**：新增 **19 篇** 论文（另剔除 1 篇离题的文档图像 KWS 论文；原 68 篇 → 现 87 篇），其中 15 篇归入新专题分类 **“小型 ASR + 解码”**（P03–P17）、4 篇分入开放词表/系统/鲁棒类（CLAD、端侧 SSL 蒸馏、AnalyticKWS、ImKWS）；分类由 7 类重排为 **8 类**；新增核心专题文档 **[07_小型ASR与解码专题.md](07_小型ASR与解码专题.md)**；全部 87 篇中文导读、数据集许可核对（WenetSpeech/KeSpeech/MSWC/LibriSpeech/MUSAN/OpenSLR RIR/DNS 等）与 GitHub 项目已刷新。

---

## 1. 先看什么（推荐阅读顺序）

| 顺序 | 文档 | 内容 | 适合谁 |
|---|---|---|---|
| 1 | [README.md](README.md) | 总览、结论速览、分类统计、目录结构 | 所有人 |
| 2 | [01_技术综述与趋势.md](01_技术综述与趋势.md) | 问题定义与指标、**8 条技术路线**、2021→2026 时间线、代表论文对比、10 条洞察/研究空白、对报警盒启示 | 算法/技术负责人 |
| 3 | [03_海康报警盒对标与需求规格.md](03_海康报警盒对标与需求规格.md) | 海康 DS-PEA 公开事实 vs 假设、功能需求 FR、**假设 KPI（K-01~K-17）**、测试/验证清单、合规安全 | 产品/项目负责人 |
| 4 | [04_开放命令词识别训练方案.md](04_开放命令词识别训练方案.md) | 三级架构、命令词表（含共享前缀易混对）、数据配方、模型选型（一级固定词 + 二级文本注册/小型 ASR+解码）、蒸馏/量化、评测协议、12 周路线图与风险 | 算法工程师 |
| 5 | **[07_小型ASR与解码专题.md](07_小型ASR与解码专题.md)** ★重点 | **15 篇小型 ASR + 解码论文逐篇深读**（P03–P17）+ 14 篇跨分类相关论文、解码算法对比、代码地图、3 条落地组合、研究空白 | 算法工程师/研究生 |
| 6 | [02_论文清单与导读.md](02_论文清单与导读.md) | **87 篇论文逐篇中文介绍**（定位/问题/方法/关键数字/局限/对我们的价值），按 8 类编排 | 算法工程师/研究生 |
| 7 | [05_GitHub热门项目.md](05_GitHub热门项目.md) | 37 个重点项目分 4 组点评（star/fork/license/语言/更新/特点/相关性/风险）、其他值得关注清单、许可速查、推荐代码组合 | 工程/算法工程师 |
| 8 | [06_数据集与资源.md](06_数据集与资源.md) | 中英文/多语言数据集、KWS 专用基准、噪声/混响、TTS 合成与 G2P、预训练模型、**许可台账模板与合规提示** | 数据/算法工程师 |
| 附 | [papers_index.csv](papers_index.csv) | 论文索引表（P01–P87，可在 Excel 筛选） | 所有人 |
| 附 | [references.bib](references.bib) | BibTeX（87 条），可导入 Zotero/LaTeX | 写论文的人 |
| 附 | [papers/](papers/) | 87 篇论文 PDF 原文 | 所有人 |
| 附 | `papers_meta.json` / `github_repos.json` | 机器可读元数据（标题、作者、摘要、分类、PDF 文件名、代码链接；GitHub star/fork/license 等快照） | 开发/二次分析 |

---

## 2. 一页结论（TL;DR）

1. **技术范式**：2021 年前主流是固定词表小模型；2021–2022 转向**文本/语音注册双塔**与**类 ASR 关键词偏置**；2023–2024 转向**多级验证/音素对齐/少样本端到端**；2025–2026 集中在**低误报区校准、共享前缀去偏、免重训偏置、帧异步解码、端侧测试时自适应、合成数据与 MCU 级开放词表 ASR**。论文重点已从“能不能做”变成“**低误报、可校准、能端侧部署**”。
2. **五条最值得记住的路线**（详见 [01](01_技术综述与趋势.md) 与 [07](07_小型ASR与解码专题.md)）：
   - **固定词表小模型**（一级常驻）：BC-ResNet/TC-ResNet/DS-CNN/EdgeSpot 级；一级紧急词/唤醒词首选。EdgeSpot-4 仅 128k 参数/29.4M MACs，10-shot@1%FAR 73.7→82.0%；STM32 上 14.4k 参数 TKWS 达 92.4% F1（P55、P70）。
   - **文本注册双塔 + 音素/CTC 对齐 + 校准**：文本即改即用；CORD-KWS 用校准头 + 帧级 CTC 顺序目标做到 LibriPhrase-easy/hard EER **0.43%/9.64%**（P36）；CTC 对齐流式嵌入仅 155k 参数（P27）；POB/EPS 专治共享前缀（P32）。
   - **小型 ASR + 关键词专用解码（本轮重点）**：MFA-KWS（P12）CTC 音素同步 + TDT + 多头帧异步，约 3.3M 参数，比帧同步解码快 **47%–63%**，低 FAR（0.02/0.05 次/h）漏检相对降 **72.2%/82.6%**；DMA-KWS（P15）CTC 粗定位 + QbyT 音素精验，LibriPhrase-Hard **6.13% EER/97.85% AUC**，FAR 0.05/h 召回 99.45%；WCTC-Biasing（P14）通配符 CTC + 层间偏置，免重训加词，OOV F1 相对 **+29%**；Oído（P17）在 ESP32-S3（无 NPU）跑通开放词表流式 ASR，单核 RTF **0.54–0.72**。
   - **少样本 QbE / 度量学习**：录 1–5 遍即可注册；GE2E-KWS（P49）419KB 量化 Conformer 的 AUC 超 7.5GB ASR encoder 23.6%；DS-KWS（P54）把 ASR 语料扩到 1,460h、锚类扩到 15.5 万，Hard 达 **6.13% EER/97.85% AUC**，Hey-Snips 99.13%@1FA/h。
   - **零样本音素引导 / 跨语言**：PhonMatchNet（P19，EER/AUC 相对 +67%/+80%）、CLAP-IPA（P22，115+ 语言音素-语音对比嵌入，95 种未见语言泛化）、MM-KWS（P26，发布中文 WenetPhrase）。
3. **误报治理是报警盒头号问题，且已有明确对策**：① 模糊词/近音攻击 → FakeWake（P72）、GraphemeAug（P84，AUC +61%）、LLM-Synth4KWS（P85，c-AUC +11.3%）；② 共享前缀/易混词（布防/撤防、呼叫/取消呼叫）→ POB+EPS（P32）、KFC-KWS CTC 关键帧（P16，去音素分支 Hard EER 7.75%→18.32%）、PLCL（P50）、CLAD（P24）；③ 跨词阈值失效 → CORD-KWS 校准检测头（P36）；④ 噪声/远场 → NTC-KWS 噪声通配 CTC（P65）、DCCRN-KWS（P73）、SSL 噪声预训练（P76）、AdaKWS/ImKWS 测试时自适应（P77/P78）；⑤ 低误报区决策 → TT-KWS+MBR（P06，1%/0.5% 误报下漏检相对 −25.5%/30.4%）、两阶段/多级验证（P10/P15/P40）。
4. **两阶段/端云协同是精度-成本-隐私的帕累托解**：P10 端侧初筛仅 **144.4k ops/25 ms**（强模型常驻需 456.6M ops），云端集成仅 +0.2k 参数且只传声学特征；DMA-KWS 在 FAR 0.05/h 下 Stage 2 仅触发 1,953 次；CaTT-KWS（P40）把误报压到 **0.13 次/h**（误报相对降 >90%，准确率仅降 <2%）。
5. **合成数据是冷启动标配，但必须真实数据校准**：Synth4Kws（P83，最优 TTS 配比 EER −30.1%/AUC +46.7%）、SynTTS-Commands（P87，CosyVoice 2 合成中英命令，英文 99.5%/中文 98%）、LLM-Synth4KWS（P85）、GraphemeAug（P84）。流程：多音色 TTS + 方言/情绪/距离增强 + LLM 易混族谱 → 真实远场少量校准。
6. **中文仍是最大短板，也是差异化机会**：开放词表基准以英文 LibriPhrase 为主；中文只有 WenetPhrase（衍生自非商业 WenetSpeech）、MobvoiHotwords、BBS-KWS 等有限资源；方言除 WenetSpeech-Chuan（四川话 10,000h，许可待核对）外公开数据极少；老人/儿童/构音障碍评测（P52 MDSC、P53 PFSTAR）稀缺。**建立“中文报警场景自有评测集 + FA 次/24h + 共享前缀/人群分层协议”就是产品护城河。**
7. **推荐起步技术栈**（详见 [04](04_开放命令词识别训练方案.md)、[05](05_GitHub热门项目.md)）：
   - 2 周 PoC：`k2-fsa/sherpa-onnx`（含 `sherpa-onnx-kws-zipformer-zh-en-3M-2025-12-20` 等中英 KWS 模型）+ `openWakeWord` 或 `OHF-Voice/micro-wake-word` 固定唤醒词；
   - 4–8 周自研：`wenet-e2e/wekws` 或 `modelscope/kws-training-suite` 做一级中文固定词；`k2-fsa/icefall` 中文 zipformer-CTC + `X-LANCE/KWStreamingSearch`（CTC/TDT/MFA 解码）做二级可配置命令；文本注册双塔（参考 PhonMatchNet/CORD 思路）作低算力备选；
   - 端侧：INT8/INT4 QAT + 帧异步解码（P12/P64）+ 缓存预取（P17）；一级 <300k 参数，二级 3M–15M 参数。**注意许可**：Oído 代码 GPLv3、模型 CC-BY-SA（int4/streaming）；DMA-KWS/ImKWS/KWStreamingSearch 仓库无 license 字段，只可读参考。
8. **对标海康报警盒的定位**：海康 DS-PEA 系列是“紧急求助报警盒”（一键报警、双向对讲、监听/广播、警灯警号、视频复核），并非语音命令产品。本项目做 **“一键报警盒的免按键升级版”**：一级固定紧急词/唤醒词（极低漏报、低功耗）+ 二级可配置命令（改词不重训、共享前缀可区分）+ 声纹门控/两阶段验证 + 断网本地闭环。所有量化 KPI（如一级 FRR ≤1% 近场/≤3% 远场 3–5 m，误报 ≤0.2 次/24h，二级 FRR ≤5%@≤0.5 次/24h 等）均为**假设 V0.1**，须用 pilot 数据与实机标定（见 [03](03_海康报警盒对标与需求规格.md) 第 4–5 节）。

---

## 3. 目录结构与论文分类统计

```
doc/
├── README.md                          # 本文件：总览、结论、分类统计
├── 01_技术综述与趋势.md                # 技术地图（8 条路线）、时间线、对比表、洞察与空白
├── 02_论文清单与导读.md                # 87 篇论文逐篇中文导读（按 8 类，P01–P87）
├── 03_海康报警盒对标与需求规格.md       # 对标分析、FR、假设 KPI、测试/验证清单、合规
├── 04_开放命令词识别训练方案.md         # 三级架构、词表、数据、模型、蒸馏/量化、评测、12 周路线图
├── 05_GitHub热门项目.md                # 37 个重点 repo 点评 + 许可风险 + 代码组合
├── 06_数据集与资源.md                  # 数据集/基准/噪声/TTS/G2P/预训练模型 + 许可台账
├── 07_小型ASR与解码专题.md ★重点       # 15 篇 asrdec 深读 + 14 篇跨类相关 + 算法对比 + 代码地图
├── papers_index.csv                    # 论文索引（P01–P87：分类、标题、作者、年份、venue、PDF）
├── references.bib                      # BibTeX（87 条）
├── papers_meta.json                    # 机器可读元数据（摘要、作者、分类、PDF、代码链接）
├── github_repos.json                   # GitHub 项目元数据（242 条，2026-12-17 抓取）
└── papers/                             # 87 篇 PDF 全文
```

### 论文分类统计（8 类，87 篇）

| 编号 | 分类键 | 篇数 | 论文编号 | 关键词 / 代表工作 |
|---|---|---|---|---|
| 0 | `0-survey` 综述与挑战赛 | 2 | P01–P02 | Auto-KWS 2021 定制唤醒挑战赛；小足迹 KWS 综述（61 页，覆盖模型/压缩/NAS/TinyML） |
| 1 | `1-asrdec` **小型 ASR + 解码（重点专题）** | **15** | **P03–P17** | Bifocal RNN-T、E2E OV Keyword Search、Anchored ASR、TT-KWS、对齐（CTC vs CE）、Dual-Attention Transducer、多语言关键词搜索、两阶段集成、KG-Whisper、**MFA-KWS**、MSD/SAR Transducer、**WCTC-Biasing**、**DMA-KWS**、KFC-KWS、**Oído（ESP32-S3 ASR）** |
| 2 | `2-openvocab` 开放词表 / 文本注册 | 19 | P18–P36 | 音频-文本一致性（LibriPhrase）、PhonMatchNet、iPhonMatchNet、AdaIN、CLAP-IPA、**U2-KWS**、CLAD、TTS 迁移、MM-KWS（WenetPhrase）、CTC 对齐流式嵌入、ParallelKWS、Text-Aware Adapter、模态对抗度量、MATE、最大词库、PromptKWS、CORD-KWS（校准）、**POB/EPS（共享前缀）**、PCOV-KWS |
| 3 | `3-fewshot` 少样本 / Query-by-Example | 15 | P37–P51 | Few-Shot Any Language、QbyE-MLPMixer、D-ProtoNets（splitGSC）、**CaTT-KWS**、无监督合成训练、度量学习、多语言 QbE、TACos（KWS-DailyTalk）、端侧开放集、LibriWord、Multi-sample DTW、XLSR+Hough、GE2E-KWS、PLCL、SSL 蒸馏 |
| 4 | `4-zeroshot` 零样本 / 个性化 / 端侧自适应 | 8 | P52–P59 | 构音障碍（MDSC）、儿童语音（PFSTAR）、DS-KWS（双数据扩展）、**EdgeSpot**、OnDA 通道剪枝、ProKWS、MALEFA、**ZP-KWS 声纹门控** |
| 5 | `5-systems` 系统与部署 | 12 | P60–P71 | 流式 Transformer、MAX78000 超低功耗、WeKws、端侧 SSL 蒸馏、**TDT-KWS**、**NTC-KWS**、**CDC**、AnalyticKWS（增量学习）、Hyper-Matched Filters、Keyword Mamba、MCU 全链路、Synaspot |
| 6 | `6-robust` 鲁棒性与安全 | 7 | P72–P78 | FakeWake（模糊词攻击）、DCCRN-KWS、KWS-Whisper、VIC-KD 对抗蒸馏、SSL 噪声预训练、AdaKWS、**ImKWS（不平衡 TTA）** |
| 7 | `7-data` 数据集与数据增强 | 9 | P79–P87 | KeSpeech、WenetSpeech、MSWC、BBS-KWS（VKW 冠军系统）、Synth4Kws、GraphemeAug、LLM-Synth4KWS、WenetSpeech-Chuan、SynTTS-Commands |

> 说明：论文以 arXiv 预印本为主，许多同时发表于 ICASSP / Interspeech / ASRU / SLT / TASLP / NAACL / NeurIPS D&B / IberSPEECH / ACL 等；2026 年部分为最新预印本或 accepted（已在 `papers_meta.json` 的 `venue_short` 标注）。PDF 来自 arXiv 或 NeurIPS 官方开放获取页面，仅用于个人研究学习，版权归原作者所有；其中 1 篇离题论文（文档图像 KWS）已剔除。

### 本轮新增论文速览（净增 19 篇，另剔除 1 篇离题论文）

- **小型 ASR + 解码（15 篇 → 全部在 P03–P17）**：Bifocal RNN-T（P03）、E2E OV Keyword Search（P04）、Anchored ASR（P05）、TT-KWS（P06）、Wake Word 对齐（P07）、Dual-Attention Transducer（P08）、多语言关键词搜索 TASLP（P09）、两阶段多分辨率集成（P10）、KG-Whisper（P11）、MFA-KWS（P12）、MSD/SAR Transducer KWS（P13）、WCTC-Biasing（P14）、DMA-KWS（P15）、KFC-KWS（P16）、Oído（P17）。
- **跨分类 4 篇**：CLAD（P24，`2-openvocab`）、端侧 SSL 蒸馏（P63，`5-systems`）、AnalyticKWS（P67，`5-systems`）、ImKWS（P78，`6-robust`）。
- **剔除**：`2308.03515`（文档图像关键词 spotting，非语音任务）。

---

## 4. 几个重要提醒

- **论文指标不可直接横比**：LibriPhrase-easy/hard、GSC、MSWC、Hey Snips、WenetPhrase、MobvoiHotwords 的划分、注册方式（文本/1-shot/5-shot）、阈值与负样本口径各不相同。报警盒产品应统一为 **FA 次/24h + 分层 FRR + P95 延迟 + 内存/功耗**，协议见 03/04 文档。
- **许可证是商业化硬约束（已刷新核对）**：
  - **可商用（须署名/守条款）**：MSWC（CC BY 4.0，明确含商业用途；不得识别说话人）、LibriSpeech（CC BY 4.0）、LibriPhrase 代码 MIT/数据 CC BY 4.0 衍生、GSC（CC BY 4.0）、MUSAN（CC BY 4.0）、OpenSLR 26/28 RIR（Apache-2.0）、Common Voice（CC0 1.0）、AISHELL-1/3（OpenSLR 标 Apache-2.0，但 AISHELL 官网有 “academic use” 表述，商用前请法务确认）。
  - **仅研究/非商业**：**WenetSpeech**（官网 non-commercial CC BY 4.0）、**KeSpeech**（非商业 + 禁演绎 + 禁分发）、**WenetPhrase**（衍生自 WenetSpeech）、Hey Snips、WSJCAM0、AISHELL-2（需商业授权）、Qualcomm Keyword Speech、ESC-50（CC BY-NC）、Code/模型如 F5-TTS 权重（CC-BY-NC）、XLS-R（CC-BY-NC）。
  - **待核对**：WenetSpeech-Chuan（HF 数据页未明示许可）、GigaSpeech（填表协议）、GigaPhrase-1000（无 license）、MDSC（AISHELL-6B 条款）、SynTTS-Commands 代码仓库许可。
  - **强 copyleft / 特殊条款**：Oído 代码 **GPL-3.0**、模型 CC-BY-4.0（int8/Spanish）或 **CC-BY-SA-4.0**（int4/streaming）；espeak-ng GPL-3.0；Porcupine 商用需 AccessKey/授权；esp-sr 为 NOASSERTION；DMA-KWS/ImKWS/KWStreamingSearch（仓库无 LICENSE 文件）/multilingual_kws 无 license → 只读参考。
  - 完整表格、证据与台账模板见 [06_数据集与资源.md](06_数据集与资源.md)。
- **“开放词表”≠“无需数据”**：开放的是推理时可加新词，底座仍需要覆盖音素/发音空间的大规模语料与难负样本；报警场景还要真实房间、噪声、老人/儿童/方言、自身播报回声与共享前缀易混对。
- **海康产品信息**：来自公开网页检索（DS-PEA 系列紧急求助报警盒；调研期间部分官网页面 404），文档已严格区分“公开事实”与“合理假设”；正式规格书、接口、认证与采购请以海康官方渠道为准。
- **假设性数字**：03 文档的 KPI（K-01~K-17）与 03/04/05/06 中标注“假设”的规模/配比均为立项讨论起点，不是实测结论或行业标准；需按验证清单 V-01~V-11 逐项标定。

---

## 5. 许可与免责声明

- 本仓库中的调研文档、索引与元数据（`*.md`、`papers_index.csv`、`references.bib`、`papers_meta.json`、`github_repos.json`）采用 **Apache License 2.0**（见 [LICENSE](LICENSE)）。
- `papers/` 下的论文 PDF 来自 arXiv、NeurIPS 等公开开放获取渠道，**版权归原作者及出版方所有**，仅用于个人学习与研究参考，不构成对论文内容的再分发授权；引用、商用或再发布请以论文原文及其出版方许可为准。
- 文中所列数据集、开源代码与预训练模型的许可**以其官方页面/仓库为准**，详见 [06_数据集与资源.md](06_数据集与资源.md) 与 [05_GitHub热门项目.md](05_GitHub热门项目.md)；本资料库中的整理结论为工程提示，不构成法律意见。
