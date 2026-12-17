# 小型 ASR + 解码专题：论文深读、方法对比与代码地图

> **为什么单开这一篇**：报警盒的命令词不是固定不变的——不同项目要配“布防/撤防”“呼叫中心/取消呼叫”“打开 3 号报警点”这类短语，还要识别地点名、人员称谓、设备名。纯固定词表小模型每加一个词就要重训；纯文本双塔（第二类）对长短语、易混词和低误报仍不够稳。**小型 ASR（CTC / Transducer / TDT）+ 关键词解码**直接复用 ASR 的声学与语言知识，文本可编辑、支持短语与大词表、输出可解释，是“对标海康报警盒”的第二级核心引擎。
>
> **范围**：本专题重点解析 `papers_meta.json` 中 `1-asrdec` 类的 **15 篇（P03–P17）**，并交叉引用其他分类里同样涉及 CTC/Transducer 解码、两阶段验证、热词偏置与端侧部署的 **14 篇**；全量 87 篇导读见 [02_论文清单与导读.md](02_论文清单与导读.md)，训练方案见 [04_开放命令词识别训练方案.md](04_开放命令词识别训练方案.md)，GitHub 全景见 [05_GitHub热门项目.md](05_GitHub热门项目.md)。
>
> **数据快照**：论文与本地 PDF 截至 2026-12-17；GitHub star/fork 为 2026-12-17 当日快照（见 `github_repos.json`）。论文 PDF 均在 [`papers/`](papers/)。

---

## 0. 一页结论（TL;DR）

1. **最值得先复现的组合**：`CTC/Transducer 声学模型（icefall 或 sherpa-onnx）` + `关键词专用流式解码（KWStreamingSearch / sherpa-onnx KWS）` + `两级验证（CTC 粗定位 → 音素/声纹/云端模型精验）`。对应论文：**MFA-KWS（P12）**、**DMA-KWS（P15）**、**CaTT-KWS（P40）**、**TDT-KWS（P64）**、**CDC（P66）**；对应代码：`k2-fsa/sherpa-onnx`、`k2-fsa/icefall`、`X-LANCE/KWStreamingSearch`、`wenet-e2e/wekws`。
2. **“免费加词”最实用的两招**：① **WCTC-Biasing（P14）**：在 CTC 模型中间层用 wildcard CTC 检出关键词，再把偏置注入后续层，**不重训、不要 TTS**，日语 OOV F1 相对 +29%；② **sherpa-onnx / FunASR 的上下文热词偏置**：改 `keywords.txt` / hotword 列表即可调整权重，适合先上线再迭代。
3. **误报控制靠解码与多级验证，而不是一味加大模型**：MFA-KWS 用 CTC 音素同步 + TDT 帧异步多头融合，在 FAR 0.02–0.05 次/小时下相对 TDT-only 漏检降 70.1%–72.2%、加多头 MFA 后达 72.2%–82.6%，同时比帧同步解码快 **47%–63%**；DMA-KWS 在 FAR 0.05 次/小时下召回 **99.45%**，第二阶段仅触发 **1,953 次**；两阶段级联（P10）把常驻计算降到 **144.4k ops/25 ms**。
4. **端侧开放词表 ASR 已经不是幻想**：Oído（P17）在 **5 美元级 ESP32-S3**（240 MHz、无 NPU）上用 int4 权重 + 缓存预取跑通流式开放词表英语识别，单核 RTF **0.54–0.72**，端到端延迟 259–431 ms，代码/模型开源（代码 GPLv3，需注意合规）。
5. **中文优先看这 4 篇 + 1 个系统**：MFA-KWS（P12，中文关键词数据集 MobvoiHotwords 上有验证）、WCTC-Biasing（P14，日文 CTC 偏置）、DMA-KWS（P15，中英混合数据 + 多模态注册）、BBS-KWS（P82，中文 VKW 挑战赛双赛道冠军，类 ASR + 关键词偏置 + 音节建模）；系统底座看 **sherpa-onnx 的 `sherpa-onnx-kws-zipformer-zh-en-3M-2025-12-20`**。
6. **需要提前看的坑**：① 共享前缀/易混词（布防/撤防、呼叫/取消呼叫）——见 P32、P36、P15、P16；② 连续语音协同发音引起的误报——见 P24；③ 低信噪比下 CTC 过拟合噪声——见 P65；④ 阈值校准与类别不平衡——见 P36、P78；⑤ 许可：Oído 代码 GPLv3、模型 CC-BY-SA（int4/streaming）与 CC-BY-4.0；DMA-KWS、GigaPhrase-1000、ImKWS 仓库**未声明许可证**，商用前须联系作者。

---

## 1. 小型 ASR + 解码在开放命令词识别中的位置

### 1.1 三条技术路线对比

| 维度 | ① 固定词表小模型 | ② 文本/语音注册双塔 | ③ 小型 ASR + 关键词解码（本专题） |
|---|---|---|---|
| 代表论文 | P62 WeKws、P02 综述、P87 SynTTS-Commands、P70 MCU 能效 | P18 音频-文本一致、P23 U2-KWS、P27 CTC 对齐流式嵌入、P36 CORD-KWS、P49 GE2E-KWS、P50 PLCL | **P03–P17**、P40 CaTT-KWS、P64 TDT-KWS、P65 NTC-KWS、P66 CDC、P82 BBS-KWS |
| 新增命令词 | 重新采集/合成数据并重训（或增量学习 P67） | 改文本/拼音，或录 1–5 遍（嵌入向量） | 改关键词词表/发音词典/偏置列表，**通常无需重训声学模型**（P14 更进一步免重训注入偏置） |
| 模型规模 | 10k–1M 参数（TKWS 14.4k、EdgeSpot 128k、DS-CNN 等） | 0.4M–10M（GE2E-KWS Conformer 419KB 量化） | 1M–20M+（MFA-KWS 3.3M；DMA-KWS 主干；Oído 变体 int4 主要占 PSRAM） |
| 优点 | 极小、极稳、低功耗、低误报；适合常驻一级唤醒/紧急词 | 文本即改即用、支持多语言/零样本；不依赖完整 ASR；易于端侧 | 支持短语级/任意词表/大词表；可输出转写文本供云端复核；能利用语言模型、热词与上下文 |
| 代价/风险 | 换词成本高、只认闭集、共享前缀易混；难覆盖长尾地点/人名 | 跨模态对齐难、阈值随词漂移、长短语/共享前缀/连续语音误报（P32/P36） | 解码器复杂；误报随词表增大上升；端侧内存/延迟压力；需要带对齐或弱标注的语料；纯 ASR 解码对短语不敏感（需关键词专用搜索） |
| 报警盒中的分工 | **一级**：常驻“救命/报警/你好报警盒”等 3–8 个紧急词 + 声纹门控 | **可选一级/二级**：文本配置的 10–200 个短命令；1–5 shot 现场适配 | **二级**：开放词表短语命令、地点/人员/设备名、报警录音事后检索、端云复核 |

**结论**：报警盒最稳妥的是**三级分层**：一级固定词表小模型（极低功耗常驻）→ 二级小型 ASR + 关键词解码（可配置词表/短语，端侧或近端盒子算力）→ 三级云端复核（大模型/热词偏置/业务状态机）。三级的“门控/验证”设计可参考 P10、P40、P12、P15。

### 1.2 解码算法 5 分钟速览

| 解码/训练方式 | 核心公式/机制 | 优点 | 缺点 | 本专题代表 |
|---|---|---|---|---|
| **CTC 关键词搜索** | 声学后验 `P(y_t|X)`（y 为字/词/音素 + blank）；在关键词序列与 filler 图上做 prefix beam / Viterbi；可用音素词典约束发音 | 训练对齐无关；帧级快；易做流式、易加词；天然支持通配符与噪声弧 | 条件独立假设；帧同步逐帧开销大；易受同音/近音干扰；`<blank>` 峰值与阈值需校准 | P07、P12、P14、P16、P64、P66 |
| **RNN-T / Transducer** | `P(y_t|X, y_{<u}) = Enc(X)·Joint(Pred(y_{<u}))`；对关键词图做流式搜索 | 自带语言/序列依赖，判别力强；流式延迟低 | 预测网络易过拟合；帧同步解码开销大；时长浪费 | P06、P08、P12、P13 |
| **TDT（Token-and-Duration Transducer）** | 在 Transducer 基础上联合预测 token 与持续帧数 `d`，一次跳过多帧 | 更快（跳过 ~35% 无关帧）；精度不降反升；参数增加可忽略（<0.1%） | 需要训练 duration 分支与配套解码器 | P12、P64 |
| **帧异步 / 多头融合** | 按置信度跳过无关帧（`λ_φ` 过滤）；CTC 与 TDT 两路分数用单帧/一致性（CDC）融合 | 相比帧同步加速 47%–63%；在低 FAR 下显著降漏检 | 实现细节多（对齐、分数归一化）；极低误报仍需后处理 | P12、P64、P66 |
| **两遍/两阶段与级联** | 第一遍 CTC/轻量模型高召回定位候选 → 第二遍解码器/音素匹配器/云端异构集成精验 | 把“召回”和“误报”解耦；可按预算选操作点；可端云分工 | 两级阈值需联合调；错误会级联；需要设计候选边界 | P05、P06、P10、P15、P40、P54 |
| **上下文偏置 / 层间偏置 / Prompt** | 在解码或隐层中注入关键词列表/声学提示，提高目标词概率 | 不重训即可加词/加专名；可处理 OOV | 偏置过强会提高误唤醒；需要防止“偏置词被硬凑出来” | P11、P14、P23、P82；sherpa-onnx keywords、FunASR hotword |
| **WFST/发音词典约束解码** | 关键词 + filler 构图，`HCLG`/`k2` FSA 搜索 | 可解释、可约束发音与语法 | 构图/维护复杂；开放词表下图会变大 | k2-fsa/k2、icefall、NTC-KWS 的 wildcard 弧 |
| **ASR-free 查询-文档双塔** | 查询与语音文档各编码到共享空间，逐帧点积判出现概率 | 无需 ASR 文本索引；流程简单；长查询/OOV 有优势 | 短查询/IV 仍逊于强 ASR 系统；需训练数据 | P04、P09 |

### 1.3 按需求选路线（报警盒场景）

| 报警盒需求 | 首选路线 | 论文 | 代码/工具 |
|---|---|---|---|
| 3–8 个紧急词常驻、电池/备电供电 | 一级固定词表小模型（BC-ResNet/TC-ResNet/DS-CNN + QAT） | P02、P62、P68、P70、P87 | `wenet-e2e/wekws`、`modelscope/kws-training-suite`、`OHF-Voice/micro-wake-word`（见 05） |
| 加“打开/关闭 3 号报警点”等可配置短语、换词不重训 | 小型 CTC/Transducer ASR + 关键词搜索 | P12、P14、P15、P82 | `k2-fsa/sherpa-onnx`、`X-LANCE/KWStreamingSearch`、`k2-fsa/icefall` |
| 已有 CTC ASR 模型，想给专名/地点加偏置 | 层间偏置 / wildcard CTC / context biasing | P14、P23、P82 | NeMo（论文基于 NeMo）、sherpa-onnx keywords、FunASR hotword |
| 误报高、需要两阶段验证 | CTC 定位 + 音素/QbyT/模型精验；端侧初筛 + 云端集成 | P15、P40、P10、P06、P05 | `KWStreamingSearch`、`DMA-KWS`（训练代码） |
| 低信噪比（走廊/车间/厨房） | 噪声感知 CTC（wildcard 噪声弧）+ 去噪联合训练 + TTA | P65、P73、P77、P78 | icefall/NTC-KWS 思路自研；TTA 可接任意 KWS |
| 大词表（园区报警点、人员、设备名） | 压缩检索 + 偏置解码 | P34、P14 | Massive OV-KWS（P34）思路；企业自研 |
| 纯端侧开放词表 ASR（无 NPU、低成本 MCU） | int4 量化 + 帧堆叠 + 内存预取 + 轻解码 | P17、P68、P70 | `lokutor-ai/oido`（GPLv3；模型 CC-BY-4.0/CC-BY-SA-4.0） |
| 端云协同复核 | 端侧特征初筛（不传原始音频）+ 云端正则/大模型验证 | P10、P11、P74 | 自研 + FunASR/Whisper 底座 |

---

## 2. 15 篇专题论文逐篇深读（P03–P17）

> 阅读顺序建议：先看 **P12 MFA-KWS** 和 **P15 DMA-KWS** 建立系统观，再读 P14（免重训偏置）、P07（对齐）、P13（SAR 解码）、P17（端侧 ASR），其余按需查阅。

### P03 · Bifocal Neural ASR：用关键词检出动态切换 ASR 编码器
- **出处**：ICASSP 2021 ｜ [本地 PDF](papers/2021-08_Bifocal-Neural-ASR-Exploiting-Keyword-Spotting-for-Inference_2108.01704.pdf) ｜ [arXiv:2108.01704](https://arxiv.org/abs/2108.01704)
- **问题**：流式 RNN-T 对每一帧都运行大编码器，常驻设备算力/延迟吃紧。
- **方法**：引入 Bifocal LSTM，让每个音频帧的运行时计算路径根据“是否命中唤醒词/关键片段”动态走小编码器或大编码器；可扩展到 Trifocal（多档）。兼容量化、稀疏化与 time-reduction。
- **关键结果**：基线 RNN-T 总参数 63.5M、编码器 42.7M；Bifocal 在 WER 相对基线 **-1.9%** 的同时把编码器计算量从 11.1B 降到 7.86B（**-29.1%**），编码器参数增至 48.9M；Trifocal 变体可降 57%–69%，但 WER 变差 23%–28%。
- **局限**：依赖准确的唤醒/关键词检测器；两档模型存在切换时的状态一致性问题。
- **对报警盒的用法**：把一级 KWS 当作 ASR 的计算调度器——静默/非关键词段只跑极小网络，检测到候选命令后再切大模型做识别与校准确认。

### P04 · End-to-End Open Vocabulary Keyword Search：逐帧查询概率
- **出处**：Interspeech 2021 ｜ [本地 PDF](papers/2021-08_End-to-End-Open-Vocabulary-Keyword-Search_2108.10357.pdf) ｜ [arXiv:2108.10357](https://arxiv.org/abs/2108.10357)
- **问题**：传统关键词搜索（KWS 的检索含义，keyword search）依赖 LVCSR 的 lattices/WFST，词表受限、流程复杂，且评测集正负样本常被人工平衡，掩盖真实不平衡场景下的误报。
- **方法**：查询文本与语音文档联合建模，模型对每一帧输出“查询词是否在该帧出现”的概率，用带正类加权 `λ` 的二元交叉熵直接优化帧级定位，不做完整转写。
- **关键结果**：在 5 种低资源语言（阿萨姆语、孟加拉语、普什图语、土耳其语、祖鲁语等 Babel 数据）上，在人工平衡设置与真实不平衡设置下均优于同类端到端模型；作为强 LVCSR 关键词搜索系统的重打分器可显著提升其 MTWV/ATWV。
- **局限**：需要针对每个查询做一次前向（或缓存语音编码），极长查询/超大规模检索需要工程优化；短查询仍不如强 ASR 系统。
- **对报警盒的用法**：做**报警录音的事后检索**（“找一下谁说过‘救命’/某地点名”），无需对全部录音跑完整 ASR 并建索引。

### P05 · Anchored Speech Recognition：唤醒词锚点增强 Transducer 抗背景人声
- **出处**：ICASSP 2023 ｜ [本地 PDF](papers/2022-10_Anchored-Speech-Recognition-with-Neural-Transducers_2210.11588.pdf) ｜ [arXiv:2210.11588](https://arxiv.org/abs/2210.11588)
- **问题**：神经网络 Transducer 在串音/背景人声干扰下性能显著下降，尤其主说话人 SNR 较低时。
- **方法**：从唤醒词等锚点片段（anchor segment）用很小的辅助网络提取上下文嵌入；对 Emformer-Transducer 做 **encoder biasing**（把上下文嵌入注入编码器）与 **joiner gating**（门控联合网络），并加入辅助训练目标解耦词汇内容与说话风格（VIC 正则）。
- **关键结果**：在基于 LibriSpeech 合成的多 SNR、多重叠比例混合测试上，平均相对 WER 比带背景增强的强基线降低 **19.6%**；encoder biasing 与 joiner gating 分别贡献约 15.8% 与 18.7% 的 WER 相对改善；也测试了含噪锚点的鲁棒性。
- **局限**：需要先有锚点片段（唤醒词之后才开始识别）；评测为合成混合，真实多说话人场景需再验证。
- **对报警盒的用法**：双向对讲/警报播放时，用“报警盒唤醒词/对讲起始提示”做锚点，引导后续语音识别与命令检出，抑制电视声、旁人说话与自身播报。

### P06 · Exploring Seq2Seq Transformer-Transducer Models for Keyword Spotting
- **出处**：arXiv 2022（Amazon Alexa）｜ [本地 PDF](papers/2022-11_Exploring-Sequence-to-Sequence-Transformer-Transducer-Models_2211.06478.pdf) ｜ [arXiv:2211.06478](https://arxiv.org/abs/2211.06478)
- **问题**：把通用 ASR 模型直接用于 KWS 会有关键词稀疏、数据不平衡、决策不匹配的问题；专用 KWS 又缺少 seq2seq 的灵活性与文本可扩展性。
- **方法**：将转写中的目标关键词替换为特殊 token `<kw>`，训练 Transformer-Transducer 在音频流中检出 `<kw>`；推理时设计受传统 KWS 启发的帧级决策函数；提出基于最小贝叶斯风险（MBR）的序列判别损失，直接针对低误报/漏报操作点优化。
- **关键结果**：大规模模型上，TT-KWS+MBR 的 EER **3.27%**，与专用 KWS 基线 **3.38%** 相当；相比仅 RNN-T 损失，MBR 在 1%/0.5% 误报率下使漏检相对降低 **25.5%/30.4%**；与常规 KWS 分数融合后 EER 降至 **3.09%**，在 1%、5%、20% 等操作点均能改进。
- **局限**：需要 ASR 式序列训练；多关键词/开放词表要扩展 `<kw>` 机制；低误报区仍需专用决策/融合。
- **对报警盒的用法**：如果云端已有 Transformer-Transducer/Whisper 类模型，可用“特殊关键词 token”思路做命令词重打分，无需另起炉灶。

### P07 · Handling the Alignment for Wake Word Detection：对齐监督 vs CTC vs 混合
- **出处**：Interspeech 2023 ｜ [本地 PDF](papers/2023-02_Handling-the-Alignment-for-Wake-Word-Detection-A-Comparison_2302.08950.pdf) ｜ [arXiv:2302.08950](https://arxiv.org/abs/2302.08950)
- **问题**：唤醒词检测的训练数据需不需要强制对齐（forced alignment）？对齐标注成本高，是否值得？
- **方法**：系统比较三种训练范式：① 对齐相关（逐帧交叉熵，需要帧级对齐）；② 对齐无关（CTC 训练）；③ 混合（少量对齐数据预训练 + 大量无对齐数据微调），并扫描对齐/无对齐数据比例（20%、50% 等）。
- **关键结果**：在 274,194 条、约 523 小时自建唤醒词语料上，对齐无关的 CTC 系统在目标操作点优于逐帧 CE 系统；混合方案仅用 **约 20%**（约 4.6 万条）对齐数据就能达到初始 FRR 约束，50%（约 11.5 万条）时最佳；论文同时测量了 CTC 相对 CE 的检测延迟差异。
- **局限**：评测为单一目标唤醒词；CTC 可能改变触发时刻/延迟，需在系统工程中校准。
- **对报警盒的用法**：中文报警命令词如果请人做帧级对齐很贵，可以走“20% 精对齐 + 80% 无对齐/弱标注”混合配方，或直接用 CTC 对齐无关训练（P07 与 P64、P66 一脉相承）。

### P08 · Dual-Attention Neural Transducers：WW 帧计算量降 90%
- **出处**：ICASSP 2023 ｜ [本地 PDF](papers/2023-04_Dual-Attention-Neural-Transducers-for-Efficient-Wake-Word-Sp_2304.01905.pdf) ｜ [arXiv:2304.01905](https://arxiv.org/abs/2304.01905)
- **问题**：在带 catalog 神经偏置的流式 ASR 中，多头注意力计算是端侧运行时瓶颈；能否让唤醒词检测结果来动态切换注意力计算路径？
- **方法**：提出 dual-attention neural biasing：根据是否检出唤醒词/偏置词，动态选择运行时的注意力分支与 catalog 候选子集（catalog masking：300 个偏置候选可在 lead-in 段缩到 6 个）。
- **关键结果**：内部数据上唤醒词帧计算成本降低 **90%**，参数仅增加约 **1%**（约 83K）；唤醒词 F1 相对提升 **16%**（最高 17%），通用稀有词 WER 相对降 3%，专有名词测试集 WER 最高相对降 **28.6%**；catalog masking 把偏置分支 FLOPs 从 3.3M 降到 190K。
- **局限**：内部数据集；分支切换逻辑依赖唤醒词检出精度。
- **对报警盒的用法**：同一套主干网络，常驻时只跑 WW 帧轻量分支，命中后再跑热词偏置/大模型分支，适合 DSP/MCU 级端侧算力预算。

### P09 · End-to-End Open Vocabulary Keyword Search with Multilingual Neural Representations
- **出处**：IEEE/ACM TASLP 2023 ｜ [本地 PDF](papers/2023-08_End-to-End-Open-Vocabulary-Keyword-Search-With-Multilingual_2308.08027.pdf) ｜ [arXiv:2308.08027](https://arxiv.org/abs/2308.08027)
- **问题**：ASR-free 神经关键词搜索在短查询/词表内查询上仍不及强 ASR 基线；多语言预训练能否弥补？
- **方法**：P04 的期刊扩展：查询与语音文档各用 RNN 编码器映射到共享空间并逐帧点积；加入多语言预训练与详细分析（查询长度、IV/OOV、分数融合、权重参数等）。
- **关键结果**：多语言训练显著提升性能；对短查询和 IV 查询仍不及强 ASR 传统关键词搜索，但对**长查询**和 **OOV 查询**超过 ASR 系统（OOV 的 ATWV 相对提升由 2% 提高到 **10%**）；与 ASR 系统分数融合可使基线 IV/OOV ATWV 分别提升约 9%/36%。
- **局限**：帧级标注与训练成本；对短查询仍需与 ASR 系统互补。
- **对报警盒的用法**：长地点/事件描述的事后检索、以及 OOV 专有名词检索可走这条“轻量双塔”路线，和 ASR 系统做融合而非替代。

### P10 · Robust Wake-Up Word Detection by Two-stage Multi-resolution Ensembles
- **出处**：IberSPEECH 2026 ｜ [本地 PDF](papers/2023-10_Robust-Wake-Up-Word-Detection-by-Two-stage-Multi-resolution_2310.11379.pdf) ｜ [arXiv:2310.11379](https://arxiv.org/abs/2310.11379)
- **问题**：常驻唤醒词检测要在严格功耗/延迟下兼具高召回，但单一模型要么误报高、要么算力不够。
- **方法**：端侧轻量流式模型（第一级，低漏检优先）+ 服务端/近端验证级（第二级，低误报优先）。验证器将触发模型与更强异构模型（不同时间分辨率/架构）的隐状态做时序保持投影，再用单头自注意力轻量融合。上传声学特征而非原始音频以保护隐私。系统比较了 13/14 种模型（audioerm-2d、sgru、resnet15、bc-resnet、lambda-resnet18 等）。
- **关键结果**：常驻阶段仅 **25 ms、144.4k 次运算**（若始终跑强模型为 **456.6M** 次）；集成仅增加约 **0.2k** 可训练参数；在 70 小时自建语料上，集成模型在所有噪声条件下均优于最强单模型。
- **局限**：需要端云连接与特征传输；两阶段阈值需联合标定；合成/自建噪声数据需覆盖真实环境。
- **对报警盒的用法**：直接对标报警盒“端侧报警 + 云端复核”的业务：端侧处理 95% 以上静默音频，触发时才把声学特征/候选片段上传云端做确认与语义理解。

### P11 · Keyword-Guided Adaptation of ASR：KG-Whisper / KG-Whisper-PT
- **出处**：Interspeech 2024 ｜ [本地 PDF](papers/2024-06_Keyword-Guided-Adaptation-of-Automatic-Speech-Recognition_2406.02649.pdf) ｜ [arXiv:2406.02649](https://arxiv.org/abs/2406.02649)
- **问题**：Whisper 等大 ASR 在噪声与专业术语/专名上会出错，而静态 prompt 无法随音频内容动态变化。
- **方法**：在 Whisper 编码器表示上训练 KWS 模型，识别音频中出现了哪些候选关键词/术语，并把检出词动态拼成 prompt 引导解码器。两种落地：KG-Whisper 微调解码器；KG-Whisper-PT 只学习 prompt 前缀（约 15K 可训练参数）。
- **关键结果**：UWB-ATCC 与医疗数据上，KG-Whisper 相对最佳 Whisper 变体 WER 降 1.8%、关键词 F1 升 9%（医疗集 F1 达 96.58%）；KG-Whisper-PT 仅 15K 参数，跨未见语言平均 WER 比 Whisper 改善 **5.1%**。
- **局限**：依赖候选关键词列表；检出错误会生成错误 prompt；主要提升术语/专名而非通用领域。
- **对报警盒的用法**：云端复核时把“报警点名称、楼层、设备编号、人员称谓”作为候选词，KWS 检出后动态提示 Whisper/FunASR 解码，减少专名错转写。

### P12 · MFA-KWS：多头帧异步解码的 CTC+Transducer 关键词识别 ★
- **出处**：IEEE/ACM TASLP 2025 ｜ [本地 PDF](papers/2025-05_MFA-KWS-Effective-Keyword-Spotting-with-Multi-head-Frame-asy_2505.19577.pdf) ｜ [arXiv:2505.19577](https://arxiv.org/abs/2505.19577) ｜ 代码：[`X-LANCE/KWStreamingSearch`](https://github.com/X-LANCE/KWStreamingSearch)
- **问题**：基于 ASR 的 KWS 用 greedy/beam 搜索时在整个词表空间探索，没有显式偏向关键词，导致低效且并非最优。
- **方法**：面向流式的 **CTC + TDT（Token-and-Duration Transducer）** 双分支系统：
  1. CTC 分支做**关键词专属的音素同步解码**（keyword-specific phone-synchronous decoding），快速给候选；
  2. Transducer 分支用 TDT 替代 RNN-T（额外 duration 参数 <0.1%），由 duration 预测跳过无关帧；
  3. 提出**多头帧异步解码 MFA**（MFA-KWS），并系统比较单帧与一致性分数融合策略（最佳为 CDC-Last）；
  4. 用 `λ_φ` 过滤约 **35%** 的帧，速度与精度折中。
- **关键结果**：约 **3.3M** 参数；在固定关键词与任意关键词数据集（Snips、MobvoiHotwords、LibriKWS-20）上 SOTA；相对帧同步 MFS 基线提速 **47%–63%**；在 FAR=0.02/h 与 0.05/h 严格约束下相对 TDT-only 漏检降低 **70.14%/72.17%**，加入多头 MFA 解码后达 **72.22%/82.61%**（recall 从 98.56%/98.85% 提升到 99.60%/99.80%），噪声环境鲁棒。
- **局限**：CTC 需要音素/发音词典或文本转音素前端（中文需多音字、儿化、方言处理）；极低误报仍需业务阈值与二次验证。
- **对报警盒的用法**：**最直接的端侧“小型 ASR + 解码”蓝图**。建议先用 sherpa-onnx/icefall 的 zipformer-CTC 或 transducer 模型复现双分支，再用其公开的 KWStreamingSearch 解码器替换贪心搜索。

### P13 · Masked Self-distilled Transducer-based KWS with Semi-autoregressive Decoding
- **出处**：arXiv 2025 ｜ [本地 PDF](papers/2025-05_Masked-Self-distilled-Transducer-based-Keyword-Spotting-with_2505.24820.pdf) ｜ [arXiv:2505.24820](https://arxiv.org/abs/2505.24820)
- **问题**：RNN-T 的 prediction network 结构简单，在困难数据集/低误报场景下过拟合，自回归（AR）KWS 解码性能退化。
- **方法**：提出掩码自蒸馏（MSD）训练：随机掩码 prediction network 输出，迫使模型不过度依赖预测器；由此支持推理时**完全掩码预测器的非自回归（NAR）解码**；进一步提出**半自回归（SAR）解码**融合 AR 的序列依赖与 NAR 的过拟合抑制。编码器为 8 层 DFSMN（输入/隐藏/输出 440/768/320）。
- **关键结果**：在 Snips、LibriKWS-20、AISHELL-2、MobvoiHotwords 上，遮罩率约 0.35 最佳；MSD 使 AR/NAR 平均分别提升 **14.47%/18.03%**，SAR 相对标准 RNN-T 平均提升 **16.64%**；在极低误报（#FA 很小时）SAR/NAR 显著优于 AR。
- **局限**：预印本；SAR 的调度/缓存实现比普通 RNN-T 解码复杂；中文效果需自行复现。
- **对报警盒的用法**：如果采用 RNN-T 类流式解码，SAR 是“低误报区更稳、延迟更低”的变体；MSD 可作为一种免费的正则训练技巧加入现有训练流程。

### P14 · WCTC-Biasing：通配符 CTC + 层间偏置的免重训上下文偏置 ★
- **出处**：Interspeech 2025 ｜ [本地 PDF](papers/2025-06_WCTC-Biasing-Retraining-free-Contextual-Biasing-ASR-with-Wil_2506.01263.pdf) ｜ [arXiv:2506.01263](https://arxiv.org/abs/2506.01263)
- **问题**：CTC ASR 偏向训练词表，专有名词/OOV 识别差；已有上下文偏置方法常需重训、构 WFST 或 TTS 模块。
- **方法**：推理时利用 CTC 声学模型**中间层特征**做关键词检出：采用 **wildcard CTC**（允许模糊/通配匹配，快速且容忍发音差异）；一旦中间层检出目标关键词，就把偏置注入后续层（inter-layer biasing），相当于“边听边用已听到的线索提醒后面的层”。全程**不需要额外训练、不需要 TTS**，已有模型直接加。
- **关键结果**：日语 ASR 四个测试集（CSJ eval3、Common Voice、JSUT basic5000、TEDxJP-10K）上，无论 greedy 还是 LM beam search，关键词 F1 一致提升；TEDxJP-10K 在 LM + 关键词增强 beam search（KBBS）下 OOV 关键词 F1 相对提升约 **29%**。
- **局限**：受限于底层 CTC 模型质量；偏置强度需调，过高会引入“硬凑词”误识别；论文基于 NeMo，官方代码未单独发布（需按论文在 NeMo 上实现）。
- **对报警盒的用法**：如果报警盒已有本地 CTC 声学模型，这是**最低成本加新命令词/地点名**的方案：只需更新关键词/通配符序列与偏置强度，不用每次换词都重训模型。

### P15 · DMA-KWS：双阶段匹配 + 多模态注册 + 持续适应 ★
- **出处**：IEEE/ACM TASLP 2026（accepted）｜ [本地 PDF](papers/2026-05_Effective-User-defined-Keyword-Spotting-with-Dual-stage-Matc_2605.22120.pdf) ｜ [arXiv:2605.22120](https://arxiv.org/abs/2605.22120) ｜ 代码：[`aizhiqi-work/DMA-KWS`](https://github.com/aizhiqi-work/DMA-KWS)、数据：[`GigaPhrase-1000`](https://github.com/aizhiqi-work/GigaPhrase-1000)
- **问题**：用户自定义 KWS 的三大难题——易混词区分不足、不同发音者注册不一致、可靠数据成本高。
- **方法**：
  - **Stage 1**：CTC 解码 + 流式音素搜索（streaming phoneme search）定位关键词候选片段；
  - **Stage 2**：QbyT（Query-by-Text）+ 音素匹配器做细粒度验证，专门区分易混词；
  - **多模态注册**：融合用户语音嵌入与文本嵌入，支持“文字配置 + 用户录音”两种注册；
  - **持续适应**：仅更新约 **187K** 参数（LoRA 风格），结合合成与真实数据做轻量微调。
- **关键结果**：LibriPhrase-Hard **97.85% AUC / 6.13% EER**（SOTA）；跨域 GSC 99.21% AUROC / 3.93% EER，Qualcomm 99.90% AUROC / 1.52% EER；在 FAR=0.05 次/小时下召回 **99.45%**，第二阶段仅触发 **1,953 次**（证明两级分工非常省）。
- **局限**：训练管线复杂（多阶段+多模态）；依赖发音词典/音素前端；代码仓库未声明许可证，商用需确认。
- **对报警盒的用法**：与本项目“待机小模型 + 二级 CTC/音素搜索 + 用户录音注册 + 现场微调”的架构高度重合，建议作为**核心参考实现**之一。

### P16 · KFC-KWS：CTC 引导关键帧融合的多模态用户自定义 KWS
- **出处**：Interspeech 2026 ｜ [本地 PDF](papers/2026-06_KFC-KWS-Keyframe-Fusion-with-CTC-for-User-Defined-Keyword-Sp_2606.10365.pdf) ｜ [arXiv:2606.10365](https://arxiv.org/abs/2606.10365)
- **问题**：用户自定义关键词与易混词在整句表示中差异很小，全局池化会抹掉关键音素的局部差异。
- **方法**：利用 CTC 输出的尖峰后验分布（peaky posterior）选出高置信度音素帧作为 **keyframe**，实现音频、音素、文本三模态对齐；关键帧表示与整句表示通过交叉注意力融合，兼顾局部判别与全局上下文；总可训练参数约 **2.0M**（不含冻结预训练编码器）。
- **关键结果**：LibriPhrase 平衡 AUC **98.73%**，Hard 子集 **97.65% AUC / 7.75% EER**（优于 PLCL 等强基线）；消融显示去掉音素分支后 Hard EER 从 7.75% 恶化到 **18.32%**。
- **局限**：稀疏选帧会牺牲 Easy 子集部分性能（这是 Hard/Easy 权衡）；依赖 CTC 后验质量。
- **对报警盒的用法**：把“CTC 后验选关键帧”作为易混词（布防/撤防、报警/不报警）验证器的轻量增强，尤其适合端侧只对候选片段做二次精验。

### P17 · Oído：5 美元 MCU 上的实时开放词表语音识别 ★
- **出处**：arXiv 2026（v2，2026-11 更新）｜ [本地 PDF](papers/2026-10_O-do-Real-Time-Open-Vocabulary-Speech-Recognition-on-a-5-Mic_2610.13447.pdf) ｜ [arXiv:2610.13447](https://arxiv.org/abs/2610.13447) ｜ 代码：[`lokutor-ai/oido`](https://github.com/lokutor-ai/oido)
- **问题**：低成本 MCU 上的语音交互通常被限制在唤醒词或固定命令词，能否跑**开放词表**连续语音识别？
- **硬件约束**：ESP32-S3，240 MHz Xtensa LX7，8 MB PSRAM，16 MB Flash，**无神经网络加速器**。
- **方法/发现**：v1 的 13M 参数 Conformer-CTC 需 1.97 倍实时；实测瓶颈不是算力而是 **PSRAM/Flash 权重读取**（PSRAM 89 MB/s、Flash 32 MB/s）与逐帧开销。v2 重新按内存系统设计：80 ms 帧堆叠、64 通道前端、12/16 个 block、int4 权重主要驻留 PSRAM、异步数据缓存预取隐藏权重流、输出缓冲放 SRAM、廉价解码器（beam 2/top-3）、QAT 微调等。
- **关键结果**：真实板卡上流式 RTF 从 1.77 降到 **0.54（变体 B）/0.72（变体 A）**，语音结束后 **259 ms（B）/431 ms（A）** 输出最终文本；变体 A 在 0.64 s 分块流式 + 片上语言模型下 WER **7.1%/16.4%**（LibriSpeech test-clean/test-other），全上下文为 4.6%/10.7%；int4 QAT 后 WER 从 14.1%/22.0% 降到 4.61%/9.98%（非流式全上下文口径）。开源引擎、固件、模型与板卡实测数据。
- **许可**：代码 **GPLv3**；模型 **CC-BY-4.0**（int8 与 Spanish）或 **CC-BY-SA-4.0**（int4 与 streaming，衍生自 NVIDIA 模型），商用集成须评估 GPL 与 ShareAlike 风险。
- **对报警盒的用法**：证明“端侧小 ASR”不必依赖 NPU 也能实时；其内存访问优先的优化方法论（帧堆叠、int4、PSRAM 预取、beam 简化）可直接用于报警盒主控选型与模型压缩。当前为英文，中文需替换前端/模型并重训。

---

## 3. 跨分类相关论文：和“ASR + 解码”直接相关的 14 篇

| 编号 | 论文 | 解码/路由要点 | 关键数字 | 与本专题的关系 |
|---|---|---|---|---|
| P23 | U2-KWS（ASRU 2023） | 两遍 U2：CTC 召回候选 + Decoder 验证，两分支均注入关键词交叉注意力 | FAR 0.5 次/小时下唤醒率相对 +41%（AISHELL-1 等） | 与 P12、P15 同属“CTC 粗定位 + 二遍精验”；开放词表文本注册 |
| P27 | CTC-aligned Audio-Text Embedding（2024） | 用 CTC 为每帧找最优对齐并聚合帧嵌入与文本嵌入比较 | 155K 参数、解码复杂度 O(U)、首个流式动态对齐 | 轻量流式文本注册；可作一级开放词表检出的超小基线 |
| P36 | CORD-KWS（2026 预印本） | 对比学习加入绝对分数校准检测头 + 帧级 CTC 顺序目标 | LibriPhrase-easy/hard EER 0.43%/9.64% | 解决跨词固定阈值；与 ASR 解码头的校准互补 |
| P40 | CaTT-KWS（Interspeech 2022） | 流式 Transducer 检出候选 → 帧级音素预测器强制对齐验证 → Transformer 解码器验证 | 误报 0.13 次/小时；相对 Transducer 误报降 >90%，准确率仅降 <2% | 多级验证的经典范本；与 P15 双阶段思想一致 |
| P49 | GE2E-KWS（SLT 2024） | GE2E 批内注册质心训练；419KB 量化 Conformer 原生流式 | AUC 超 7.5GB ASR encoder 相对 23.6%、超 triplet 60.7% | 说明“大 ASR encoder”不一定优于小端侧模型；端侧零样本首选 |
| P50 | PLCL（2024） | 音素级对比学习统一音频-文本/音频-音频注册，维护音素记忆库造难负例 | LibriPhrase SOTA；Hard 集强 | 易混词消歧；与 P15/P16 同题竞争 |
| P54 | DS-KWS（2025） | Stage 1 CTC 定位 + 流式音素搜索；Stage 2 QbyT 音素匹配器；数据规模扩展 | LibriPhrase-Hard 6.13% EER/97.85% AUC；Hey-Snips 99.13%@1FA/h | 与 P15 同一团队/路线；强调数据规模与 15.5 万锚类 |
| P62 | WeKws（2022） | 端到端小足迹 KWS 训练工具链；refined max-pooling loss 学关键词结束位置 | 三数据集有竞争力；Apache-2.0 | 一级固定词表训练底座；可产出流式小模型与特征前端 |
| P64 | TDT-KWS（ICASSP 2024） | 把 Token-and-Duration Transducer 用于 KWS，提出帧异步关键词搜索解码 | 比常规 ASR 解码更准；显著提速；低 SNR 比 RNN-T KWS 鲁棒 | P12 的直接前作；KWStreamingSearch 已实现 |
| P65 | NTC-KWS（ICASSP 2025） | 噪声感知 CTC：WFST 中加入噪声插入自环弧与强噪声旁路弧 | 干净/带噪 Hey-Snips 上优于 SOTA 与 CTC-KWS 基线，低 SNR 更明显 | 提升 P12/P66 类 CTC 解码器在走廊/车间噪声下的鲁棒性 |
| P66 | CDC（ICASSP 2025） | 流式关键词搜索 + 跨层判别一致性；可在任意位置检起始 | 召回绝对 +6.8%、漏检相对 -46.3%，误报低至 0.05 次/小时 | P12 一致性分数融合（CDC-Last）的来源；KWStreamingSearch 已实现 |
| P68 | Hyper-Matched Filters（2025） | 关键词编码器作为超网络生成“关键词专属卷积核”，Perceiver 交叉注意力检测 | 最小 4.2M 参数匹配/超越数倍大模型；泛化 L2 口音 | 文本即插即用的另一种“动态解码器”；可作大词表端侧备选 |
| P70 | End-to-End Efficiency in KWS（IEEE Sensors 2025） | MCU 全链路（MFCC→网络）评测 STM32 N6/H7/U5；TKWS 14.4k 参数 | 最高 92.4% F1；N6（带 NPU）能量延迟积最佳 | 端侧硬件选型方法论；和 P17 的“内存/能效优先”互为补充 |
| P82 | BBS-KWS（VKW 挑战赛冠军系统） | 大骨干 + 关键词偏置 + 音节建模；ASR 模块 + KWS 多阶段/模糊匹配/CTC 前缀分数判定 | VKW 两赛道第一 | 中文“类 ASR + 关键词偏置”的实战范本；音节单元对中文很关键 |
| P24 | CLAD（ICASSP 2024） | 连续语音滑窗上同时做音频-文本与音频-音频 InfoNCE 对比学习 | LibriPhrase-Hard EER 30.30%/AUC 76.15%；2.2M 参数 | 连续语音/协同发音误报治理，可作为解码后的二次判别器 |
| P71 | Synaspot（ICASSP 2026） | 去声纹的多模态注册 + 轻量流式编码器 + 数学解码 | LibriPhrase/WenetPhrase 上更少参数优于流式方法 | 文本+语音混合注册的流式轻量方案，与 P15 互补 |

---

## 4. 15 篇专题论文对比总表

| 编号 | 论文/系统 | 模型与解码 | 规模/开销 | 流式 | 评测数据 | 关键结果 | 开源 |
|---|---|---|---|---|---|---|---|
| P03 | Bifocal RNN-T | RNN-T + Bifocal LSTM 动态编码器切换 | 编码器 42.7M→48.9M；计算 7.86B | ✓ | 42k h 内部语音助手 | 编码器计算 **-29.1%**，WER -1.9% | ✗ |
| P04 | E2E OV Keyword Search | 查询-文档联合模型，逐帧出现概率 | 未强调 | 帧级 | 5 种 Babel 语言 | 不平衡设置优于同类；可重打分 LVCSR KS | ✗ |
| P05 | Anchored ASR | Emformer-T + encoder biasing + joiner gating + VIC | 辅助网络仅训练时用 | ✓ | LibriSpeech 合成混合 | 平均 WER 相对 **-19.6%** | ✗ |
| P06 | TT-KWS | Transformer-Transducer + `<kw>` token + MBR 损失 | 大/小两档 | ✓ | 内部数据 | EER **3.27%**（KWS 基线 3.38%）；融合 **3.09%** | ✗ |
| P07 | Alignment for WW | 帧级 CE vs CTC vs 混合训练 | — | ✓ | 523 h 自建唤醒词 | CTC 目标点更优；20% 对齐数据达标 | ✗ |
| P08 | Dual-Attention Transducer | 动态注意力分支 + catalog masking | 参数 +~1%（83K） | ✓ | 内部语音助手 | WW 帧计算 **-90%**，F1 相对 **+16%** | ✗ |
| P09 | Multilingual KS | 双 RNN 编码器点积 + 多语言预训练 | — | 帧级 | 5 种低资源语言 | 长查询/OOV 超 ASR 基线；OOV ATWV +10% | ✗ |
| P10 | Two-stage Ensembles | 端侧流式初筛 + 云端异构自注意力集成 | 初筛 144.4k ops/25 ms；集成 +0.2k 参数 | ✓ | 70 h 自建 | 全噪声条件优于最强单模型 | ✗ |
| P11 | KG-Whisper / -PT | Whisper 编码器 KWS 生成动态 prompt | PT 仅 15K 可训练参数 | ✗（离线） | UWB-ATCC、医疗、跨语言 | 关键词 F1 +9%；跨语言 WER -5.1% | ✗ |
| P12 | MFA-KWS | CTC 音素同步 + TDT + 多头帧异步 + CDC 融合 | ~3.3M 参数；跳过 ~35% 帧 | ✓ | Snips、MobvoiHotwords、LibriKWS-20 | SOTA；提速 **47%–63%**；低 FAR 漏检降 72.2%/82.6%（recall 99.60%/99.80%） | ✓ `KWStreamingSearch`（README 称 Apache-2.0） |
| P13 | MSD-Transducer | 掩码自蒸馏 + NAR/SAR 解码 | 8 层 DFSMN 440/768/320 | ✓ | Snips、MobvoiHotwords、LibriKWS-20、AISHELL-2 | MSD：AR/NAR +14.47%/18.03%；SAR 平均 +16.64% | ✗ |
| P14 | WCTC-Biasing | 中间层 wildcard CTC 检出 + 后续层偏置 | 免重训/TTS | ✓ | CSJ、Common Voice、JSUT、TEDxJP-10K | OOV F1 相对 **+29%**（TEDxJP-10K, LM+KBBS） | 基于 NeMo，未单独开源 |
| P15 | DMA-KWS | CTC+流式音素搜索定位 → QbyT 音素匹配验证；多模态注册；LoRA 式适应 | 适应仅更新 187K 参数 | ✓ | LibriPhrase、GSC、Qualcomm、GigaSpeech | Hard **97.85 AUC/6.13 EER**；FAR 0.05/h 召回 99.45% | ✓ `DMA-KWS`、`GigaPhrase-1000`（无 license） |
| P16 | KFC-KWS | CTC 峰值后验选关键帧 + 交叉注意力融合 | ~2.0M 可训练参数 | ✗（整句） | LibriPhrase | 平衡 AUC **98.73%**；Hard 97.65/7.75% | ✗ |
| P17 | Oído | ESP32-S3 int4 流式 ASR（Conformer-CTC + 轻解码） | 240 MHz、8 MB PSRAM；12/16 block | ✓ | LibriSpeech 等 7 个测试集 | RTF **0.54/0.72**；延迟 259/431 ms；WER 7.1/16.4% | ✓ `oido`（代码 GPLv3；模型 CC-BY-4.0/CC-BY-SA-4.0） |

---

## 5. 代码地图：小型 ASR + 解码能直接复用什么

> star/fork/最近更新为 2026-12-17 GitHub API 快照；详细项目点评见 [05_GitHub热门项目.md](05_GitHub热门项目.md)。

### 5.1 核心代码库（与本专题直接相关）

| 仓库 | Star / Fork | License | 语言/最近更新 | 与本专题的关系 | 商用/落地提示 |
|---|---|---|---|---|---|
| [`k2-fsa/sherpa-onnx`](https://github.com/k2-fsa/sherpa-onnx) | 16,687 / 2,027 | Apache-2.0 | C++/Python/Kotlin 等；2026-12 活跃 | **部署首选**：流式 CTC/Transducer/zipformer KWS，支持命令行/Android/Web/嵌入式示例；提供 `sherpa-onnx-kws-zipformer-zh-en-3M-2025-12-20` 等 KWS 模型与关键词配置（`keywords.txt` + boost 分数） | 许可宽松；模型自带许可需逐个核对 |
| [`k2-fsa/icefall`](https://github.com/k2-fsa/icefall) | 1,542 / 445 | Apache-2.0 | Python/PyTorch；2026-12 活跃 | 基于 k2/FSAs 的 CTC、Transducer、Zipformer 训练 recipes；可训练自定义中文 KWS/ASR 底座，再用关键词图/偏置解码 | 许可宽松；recipe 依赖数据许可 |
| [`X-LANCE/KWStreamingSearch`](https://github.com/X-LANCE/KWStreamingSearch) | 100 / 7 | README 声明 Apache-2.0（GitHub API 未识别） | Python；2025-06 更新 | **论文官方解码实现**：`CTC/ctc_streaming_search.py`、`CTC/cdc_streaming_search.py`、`MFA/mfa_streaming_search.py`、`Transducer/trans_streaming_search.py`、分数融合 `fusion_strategy.py`；对应 TDT-KWS、CDC-KWS、MFA-KWS | README 明示 Apache-2.0，但建议核对仓库 LICENSE 文件 |
| [`modelscope/FunASR`](https://github.com/modelscope/FunASR) | 21,333 / 2,174 | MIT | Python；2026-12 活跃 | 工业级 ASR 工具链：Paraformer/SenseVoice、FSMN-VAD、热词/上下文偏置（contextual Paraformer 等）；未直接主打 KWS，但适合作为**云端复核 + 热词 ASR 底座** | MIT 宽松；模型许可分项核对 |
| [`wenet-e2e/wekws`](https://github.com/wenet-e2e/wekws) | 781 / 151 | Apache-2.0 | Python；2026-07 更新 | 端到端小足迹 KWS 训练工具链（WeKws 论文 P62），支持多唤醒词/可定制/声纹组合路线；适合一级固定词表模型训练 | Apache-2.0 |
| [`wenet-e2e/wenet`](https://github.com/wenet-e2e/wenet) | 5,260 / 1,193 | Apache-2.0 | Python/C++；2026-12 活跃 | 生产级 U2 CTC/Attention ASR，CTC prefix beam search、attention rescoring、上下文热词；U2-KWS（P23）的 U2 思想来源与工程底座 | Apache-2.0 |
| [`k2-fsa/k2`](https://github.com/k2-fsa/k2) | 1,376 / 243 | Apache-2.0 | C++/Python；2026-12 活跃 | FSA（WFST）算法库，关键词+filler 图约束解码、NTC-KWS 的噪声弧等可基于它实现 | Apache-2.0 |
| [`NVIDIA/NeMo`](https://github.com/NVIDIA/NeMo) | 18,851 / 3,715 | Apache-2.0 | Python；2026-12 活跃 | CTC/RNN-T/TDT 建模与解码，WCTC-Biasing（P14）即基于 NeMo；也可用于强制对齐/标点/说话人 | Apache-2.0 |
| [`modelscope/kws-training-suite`](https://github.com/modelscope/kws-training-suite) | 165 / 34 | MIT | Python；2023-05 最后更新 | 中文小足迹 KWS 训练套件：强制对齐、正/负/噪声数据配方（AISHELL-2、DNS、MUSAN 等）、60+ 关键词训练流程；适合快速产出中文固定词表基线 | MIT；数据需自备并遵守各自许可 |
| [`lokutor-ai/oido`](https://github.com/lokutor-ai/oido) | 154 / 13 | GPL-3.0（模型 CC-BY-4.0 / CC-BY-SA-4.0） | C/C++/Python；2026-12 更新 | ESP32-S3 开放词表流式 ASR 引擎、固件、模型与板卡测量；P17 官方实现 | **GPLv3 传染性**，商用产品集成需谨慎；streaming/int4 模型含 SA 条款 |
| [`aizhiqi-work/DMA-KWS`](https://github.com/aizhiqi-work/DMA-KWS) | 19 / 7 | 未声明 | Python；2026-09 更新 | P15 官方训练/微调代码（双阶段 CTC + QbyT 音素匹配、多模态注册、持续适应） | **无 license = 默认保留所有权利**，商用需联系作者 |
| [`aizhiqi-work/GigaPhrase-1000`](https://github.com/aizhiqi-work/GigaPhrase-1000) | 7 / 1 | 未声明 | 数据；2025-12 更新 | P15 发布的 1000 词用户自定义 KWS 评测/训练集（来自 GigaSpeech 短语筛选） | 无 license；上游 GigaSpeech 许可见 06 文档 |
| [`gusrud1103/LibriPhrase`](https://github.com/gusrud1103/LibriPhrase) | 41 / 5 | MIT | Python；2023-09 更新 | 开放词表 KWS 事实标准评测集（Easy/Hard），P12/P15/P16/P18–P36 大量使用 | MIT（代码）；数据衍生自 LibriSpeech（CC BY 4.0，须署名） |
| [`sonos/keyword-spotting-research-datasets`](https://github.com/sonos/keyword-spotting-research-datasets) | 142 / 20 | NOASSERTION | 数据脚本；2020 年后未更新 | Hey Snips 等 KWS 研究数据集脚本；P12/P13/P64/P54 使用 | 研究许可需核对，商用勿直接用 |

### 5.2 三条推荐落地组合

**组合 A：端侧流式“快上线”路线（固定命令词 + 少量热词）**
- 训练：`modelscope/kws-training-suite` 或 `wenet-e2e/wekws` 训练 BC-ResNet/TC-ResNet 一级唤醒词；`k2-fsa/icefall` 训练中文 zipformer CTC/Transducer 底座。
- 解码：`X-LANCE/KWStreamingSearch`（CTC/TDT/MFA 流式搜索）或 `k2-fsa/sherpa-onnx` 的 KWS（关键词文件 + boost 分数）。
- 部署：`sherpa-onnx`（Android/Linux/嵌入式），模型导出 ONNX + int8。
- 适合：先做“救命 / 布防 / 撤防 / 呼叫中心”等 10–30 条固定命令，2–4 周可出 Demo。

**组合 B：可配置短语 + 多模态注册（“换词不重训”路线）**
- 底座：`icefall`/`wenet` 训练 CTC 声学模型（中文音节/字/子词单元）+ 发音词典/拼音 G2P。
- 解码：参考 DMA-KWS（P15）实现 Stage 1 CTC + 流式音素搜索；Stage 2 用音素匹配器/QbyT 精验；或直接用 `sherpa-onnx` 的 zipformer-KWS 做文本配置。
- 注册与适应：文本注册（默认）+ 用户 1–5 句录音嵌入融合；LoRA 式 187K 参数微调或 AnalyticKWS 式闭式增量学习（P67）降低现场适配成本。
- 校准：加入 CORD-KWS（P36）式校准头或按关键词单独定阈值；共享前缀命令加入 POB 类测试（P32）。

**组合 C：端侧开放词表 ASR + 云端复核（前沿路线）**
- 端侧：`sherpa-onnx` 的 3M 中英 KWS/小 ASR 模型，或借鉴 Oído（P17）的 int4 + PSRAM 预取 + 帧堆叠工程；主控可选 ESP32-S3 / 带 NPU 的 MCU（P70 的 STM32 N6 实测 EDP 最佳）。
- 云端：FunASR/SenseVoice 或 Whisper + KG-Whisper（P11）式热词 prompt；两阶段级联（P10）只上传候选片段/声学特征。
- 适合：需要识别任意地点/人名/设备编号、且报警盒有 Wi-Fi/4G 的场景。

### 5.3 工程实现要点（从论文提炼）

1. **先定操作点再定模型**：报警盒按“误报次数/24h”反推阈值（如 ≤0.5 次/24h），低误报区的漏检/TAR 才是真实指标；P06、P12、P15 都显示低误报区排序会变。
2. **CTC 与 Transducer 互补**：CTC 召回快、易加词、天然对齐；TDT/Transducer 判别力强、可跳帧。双分支融合（P12）比单路更稳。
3. **别忽略共享前缀与音素级混淆**：中文“布防/不妨/撤防/拆房”“报警/不报警”“呼叫中心/取消呼叫”必须进入难负样本和验收集；P15、P16、P50 的“音素级对齐/关键帧/否定样本”是正解。
4. **帧异步与缓存预取是速度关键**：跳过 ~35% 无关帧（P12）、duration 跳帧（P64）、int4 权重+PSRAM 预取（P17）比单纯减层更有效。
5. **端云阈值解耦**：端侧第一阶段只求低漏检，云端/二阶段负责低误报；P10 的 0.2k 参数量级融合头 + 特征上传是低成本做法。
6. **数据先于结构**：P15、P54 显示把 ASR 语料从 460h 扩到 1,460h、难负样本锚类扩到 15.5 万带来的收益，比继续堆模型结构更大。中文数据配方见 04、06 文档。

---

## 6. 研究空白与 2026–2027 趋势判断

1. **中文“小型 ASR + 关键词解码”公开工作仍少**：MFA-KWS/CDC/TDT-KWS 主要在英文 + 少量中文数据集（MobvoiHotwords、AISHELL-2）验证；中文多音字、儿化、方言口音、音节建模（BBS-KWS 的 syllable 单元）与端侧 zipformer 解码尚缺少统一公开基准，是项目可形成差异化的地方。
2. **校准与开放集拒识成为中心**：CORD-KWS（P36）、POB（P32）、ImKWS（P78）都在解决“换词就换阈值”“共享前缀误触发”“类别极不平衡”；报警盒必须把“新词冷启动校准”作为产品能力。
3. **模型从“只做 KWS”走向“复用 ASR 主干”**：Bifocal/dual-attention 展示 KWS 可调度 ASR 计算；WCTC-Biasing/KG-Whisper 展示 KWS 可作为 ASR 的偏置/提示器；“一级 KWS + 二级小 ASR + 云端复核”会成为端侧语音交互的标准分层。
4. **端侧训练/测试时自适应**：P67 AnalyticKWS（闭式增量）、P56 OnDA（通道剪枝 + 在线学习）、P77/P78 TTA 让设备在安装后持续适应房间声学与用户口音；与“海康报警盒”长期在线、少人工运维的诉求高度匹配。
5. **MCU 级开放词表 ASR 刚起步**：Oído 在 EPS32-S3 上只做了英文；中文小 ASR（int4 zipformer/Conformer）在 8 MB PSRAM 级 MCU 上的实时性与准确率仍是空白，2–3 年内可能出现“MCU 级开放词表命令识别”的成熟方案，但需等芯片内存/算力再上一个台阶。
6. **安全与合规**：报警命令涉及“布防/撤防/救命”，必须防录音重放、冒用者与对抗音频；建议把 P59 ZP-KWS（说话人门控）、P75 VIC-KD（对抗鲁棒蒸馏）、P72 FakeWake（模糊词红队）纳入产品验收。

---

*生成与校验：本文件中的论文编号/链接/PDF 文件路径与 `papers_meta.json` 对齐；GitHub 数据来自 2026-12-17 的 GitHub API 快照（`github_repos.json`；补查的新论文仓库数据已并入 [05_GitHub热门项目.md](05_GitHub热门项目.md)）。*
