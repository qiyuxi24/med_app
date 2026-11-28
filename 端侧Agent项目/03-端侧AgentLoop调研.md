# 端侧 Agent Loop：框架、运行环境与复用度调研

**端侧 Agent · 大学生场景（QQ/微信消息 + 课表 + 生活琐事）**

| 项目 | 内容 |
|---|---|
| 文档版本 | v0.1（调研稿） |
| 日期 | 2026-11-28 |
| 调研问题 | ARM 端（Android）有没有现成的 Agent Loop 框架？能借鉴哪些开源项目？复用度多大？ |
| 结论 | **没有可直接用的「事件驱动端侧 Agent Loop」；可直接复用的是推理运行时（约 60% 能力面）与设备控制设计（约 30%）；Loop 与规划必须自研** |
| 证据等级 | A＝官方文档／官方 benchmark；B＝可信二手（技术媒体、聚合站）；C＝估算 |

---

## 0. 三条结论

**结论一：能装进 APK 的 Agent 框架只有一个，而且不能用。**
Google 的 **ADK for Android**（Kotlin，Apache-2.0）确实能在 App 内跑 Agent，但它的设备端模型通道是 **ML Kit GenAI → Gemini Nano**（`GenaiPrompt`）。这意味着：模型由机型决定，换不了 Qwen；国内多数机型（小米/华为/OPPO 主力机）没有 Gemini Nano。它可以借抽象，不能当底座。

**结论二：所有「手机 GUI Agent」明星项目，形态都是 PC + ADB，不是端侧。**
Mobile-Agent（阿里，9.4k stars，AndroidWorld 73.3）、Open-AutoGLM（智谱，9B，50+ App）、droidrun（8k stars，91.4%）三者共同点：Python 跑在电脑上，通过 ADB 或 Portal 控制手机。现场演示必须连一台电脑，且它们的动作是「点屏幕」，我们要的是「改数据」，目标函数不同。

**结论三：真正能省时间的是三样东西——推理运行时、模型 zoo、结构化输出约束。**
MNN（阿里，Apache-2.0，Qwen2.5-0.5B/1.5B 已预转换，自带完整 Android App）、LiteRT-LM（Google，Apache-2.0，官方 benchmark 到 47 tok/s 解码）、llama.cpp（MIT，GBNF 语法约束可保证 JSON 合法）。这三件决定了端侧能不能跑、跑多快、输出能不能解析。

---

## 1. ARM 端的运行环境长什么样

### 1.1 硬约束

| 维度 | 现状 | 对我们的含义 |
|---|---|---|
| 架构 | arm64-v8a 为主，ARMv8.2 起支持 fp16 | 量化模型用 int4/int8，CPU 后端也能跑 |
| 内存 | 主流 8 GB，可用堆 3—4 GB | 0.5B—1.5B Q4（0.4—1.0 GB）是安全区 |
| 加速器 | Adreno/Mali GPU（OpenCL）、Qualcomm Hexagon NPU（QNN）、MediaTek APU | NPU 通路碎片化，不能作为承诺 |
| 运行时 | **没有 Python**；JNI + Kotlin 协程 | 所有 Python 侧框架（Mobile-Agent/AutoGLM/droidrun）直接出局 |
| 权限 | 无 root；通知/无障碍/短信/日历均为用户授权 | 与端侧与否无关，授权摩擦照旧（F1） |
| 后台 | Android 14 起前台服务必须声明类型；厂商省电策略 | 常驻监听要按前台服务设计 |

### 1.2 官方 benchmark 给的速度天花板

LiteRT-LM 在 Galaxy S26 Ultra 上的官方数据（A）：

| 后端 | 预填充 tok/s | 解码 tok/s | 首 token 延迟 | CPU 内存峰值 |
|---|---|---|---|---|
| CPU | 557 | 47 | 1.8 s | 1733 MB |
| GPU | 3808 | 52 | 0.3 s | 676 MB |

**读法**：旗舰机 GPU 后端首 token 0.3 s、解码 52 tok/s，一个 50 token 的意图帧约 1.3 s 出完；中端机 CPU 后端约 2—4 s（C）。**这就是「端侧小模型只能做兜底、不能进热路径」的物理原因。**

### 1.3 模型格式与运行时对应

| 运行时 | 模型格式 | 中文模型可得性 | 结构化输出 | 许可 |
|---|---|---|---|---|
| MNN | `.mnn` | Qwen2.5-0.5B/1.5B/7B 等已预转换 | 靠 Prompt + 后校验（无 grammar） | Apache-2.0 |
| LiteRT-LM | `.litertlm` | Gemma / Llama / Phi / Qwen（需转换） | 内置 function calling | Apache-2.0 |
| llama.cpp | GGUF | Qwen 全系社区量化齐全 | **GBNF 语法约束**，可保证 JSON | MIT |
| ONNX Runtime | `.onnx` | 需自行导出 | 无 | MIT |

---

## 2. 候选项目清单

| 项目 | 归属 | 形态 / 语言 | 许可 | 跑在哪 | 关键数字 | 对本项目 |
|---|---|---|---|---|---|---|
| **LiteRT-LM**（含 AI Edge Gallery） | Google | C++/Kotlin，Android 原生 | Apache-2.0 | 设备内 | 解码 47—52 tok/s，TTFT 0.3—1.8 s | **推理底座候选**，支持函数调用 |
| **MNN / MnnLlmChat** | 阿里 | C++ + Kotlin/Java App | Apache-2.0 | 设备内 | 核心 so 约 800 KB；Qwen2.5 0.5B/1.5B 预转换 | **推理底座首选**，省掉搭壳 |
| **llama.cpp（GBNF）** | ggml | C/C++，JNI 接入 | MIT | 设备内 | 语法约束使 JSON 合法；量化模型上约 8—15% 开销（B） | **结构化输出保障**，备选引擎 |
| **ADK for Android** | Google | Kotlin，KSP 注解 | Apache-2.0 | 设备内 | 制品 0.1.0，minSdk 24 | 只借 Agent/Tool 抽象；模型绑 Gemini Nano |
| PocketPal AI | 社区 | React Native + llama.rn | MIT | 设备内 | 9.7k stars | 借模型下载/加载/卸载的 UX |
| Mobile-Agent v3.5 | 阿里通义 | Python + GUI-Owl-1.5（2B—235B） | MIT | PC + ADB | AndroidWorld 73.3 / 71.6；8 GB 内存；10—15 s/步 | 借架构与评测协议，不可进 APK |
| Open-AutoGLM | 智谱 | Python Phone Agent + 9B 模型 | 代码 Apache-2.0 / 模型 MIT | PC + ADB | 覆盖 50+ 中文 App；含敏感操作确认与人工接管 | 借动作空间与确认机制设计 |
| droidrun | 社区团队 | Python + Portal APK | MIT | PC + ADB | AndroidWorld 91.4%，78 s/任务 | **借 Portal 的无障碍树桥接设计** |
| AndroidGen | 清华 THUDM | Python 框架 | 开源（待核） | PC/模拟器 | ExpSearch / ReflectPlan / AutoCheck / StepCritic | 借「反思 + 自检」模块划分 |
| AndroidWorld | Google DeepMind | Python 基准 | 待核 | 模拟器 | 116 个任务 | 借评测协议，样本要自建 |

### 2.1 为什么这些明星项目进不了 APK

| 项目 | 卡在哪 |
|---|---|
| Mobile-Agent | Python 3.10 环境 + ADB 连接 + 模型跑在 PC/云 |
| Open-AutoGLM | Phone Agent 走 ADB；9B 模型手机放不下 |
| droidrun | Python 3.11 + Portal 通过 ADB/ContentProvider 通信 |
| ADK Android | 能进 APK，但设备端模型只有 Gemini Nano，换不了 |

**一句话**：它们解决的是「在电脑上指挥手机」，我们要的是「在手机上自己判断」。形态不同，可借的是设计，不是二进制。

---

## 3. 按 Agent Loop 逐环拆：谁有、复用什么、还缺什么

| # | Loop 环节 | 需要什么 | 可直接用 | 改造用 | 必须自研 | 复用度 |
|---|---|---|---|---|---|---|
| 1 | 接入 / 感知 | 通知、短信、分享、无障碍、日历 | — | droidrun Portal 的树抽取思路；AutoGLM 的页面理解 | 白名单、脱敏、去重、价值打分 | **30%** |
| 2 | 理解 | 端侧模型 + 结构化输出 | Qwen2.5-0.5B/1.5B（MNN 预转换）；GBNF | Prompt、few-shot、JSON Schema | 规则层、意图帧、置信度路由 | **60%** |
| 3 | 任务化 | 事件→任务、实体链接 | — | AutoGLM 的动作空间抽象 | 课表实体、幂等键、冲突检测 | **10%** |
| 4 | 规划 / 重规划 | DAG、代价函数、预算 | — | ADK 的 Agent/Tool 抽象 | 全部（这是核心资产） | **5%** |
| 5 | 执行 | 工具调用 | CalendarContract、deeplink | droidrun 的 action 执行、AutoGLM 的确认/接管 | 白名单工具、风险分级、二次确认 | **40%** |
| 6 | 记忆 | 事件/任务/画像 | Room + SQLite | — | 三层模型、TTL、审计日志 | **10%** |
| 7 | 反思 / 评测 | 指标与样本 | — | AndroidGen 的 StepCritic、AndroidWorld 协议 | 自建 100 条样本、五指标 | **20%** |

**加权后：能力面复用约 55%，工时复用约 35—40%，直接复用的代码行数 <15%。**
理由很简单：能抄的是「怎么跑模型」，抄不到的是「怎么决定做什么」。

---

## 4. 三条技术路线

| 路线 | 组成 | 优点 | 致命问题 | 判定 |
|---|---|---|---|---|
| A. 官方 ADK + Gemini Nano | ADK Kotlin + `GenaiPrompt` | 一天能跑通一个 Agent Demo，抽象完整 | 模型绑机型；国内主力机没有 Gemini Nano；中文群消息理解弱 | **不采用**，只借抽象 |
| B. MNN/LiteRT + 自研 Loop | MNN 推理 + Kotlin Loop + 规则/小模型 | 模型自由、离线、隐私叙事完整、工期可控 | Loop 全自研；结构化输出要自己做校验 | **采用** |
| C. 移植 PC 侧框架 | Mobile-Agent / AutoGLM / droidrun | 现成 GUI 能力、评测数字漂亮 | 必须连电脑；动作是点屏不是改数据 | **不采用** |

### 4.1 推荐组合

```
推理：MNN（主）      —— Apache-2.0，Qwen2.5-0.5B/1.5B 预转换，自带 Android App 壳
备选：LiteRT-LM      —— 官方 benchmark 最好，若 MNN 在某机型上不稳再切
结构化：Prompt + JSON Schema 校验 + 一次重试（先用）
        若 JSON 合法率 <85%，切 llama.cpp + GBNF（后用）
感知：自研（通知/短信/无障碍白名单）
执行：自研（5 个工具）
Loop：自研（事件驱动 + 确定性 planner）
```

**为什么不是一上来就用 llama.cpp + GBNF**：它结构化最稳，但 Android 壳要自己搭（JNI、模型管理、会话），参考 PocketPal 也要 5—8 人日。MNN 有现成壳，先用它把 Demo 跑起来；JSON 合法性用「Schema 校验 + 重试一次 + 失败降级规则」兜住，够用就先不换。

---

## 5. 复用清单与工时（C 级）

| 模块 | 来源 | 复用方式 | 省下（人日） |
|---|---|---|---|
| 推理引擎 | MNN | 集成 `.so` + Kotlin 封装 | 8—10 |
| 模型 | MNN ModelScope 的 Qwen2.5-0.5B/1.5B | 直接下载 | 4—5（含转换） |
| App 壳 | MnnLlmChat | 参考工程结构（模型加载、会话、参数面板） | 4—5 |
| OCR | PP-OCRv6 | 集成 AAR | 3—4 |
| ASR | sherpa-onnx + SenseVoice-Small | 集成 | 3 |
| 结构化输出 | llama.cpp GBNF（备选） | JNI 接入 | 3 |
| 设备控制 | droidrun Portal 设计 | 重写为本地 Service | 1—2（只省设计时间） |
| Agent 抽象 | ADK Kotlin | 参考类结构 | 1—2 |
| 评测协议 | AndroidWorld | 参考任务/成功率定义 | 1 |
| **合计** | | | **约 30 人日** |

**自研不可压缩的部分**：规则层 6、意图帧与路由 4、任务化与幂等 5、planner 与重规划 10、记忆与审计 6、工具层 8、单机 UI 12、演示与材料 8。粗算核心 ≈ 59 人日 + 集成 25 人日 + 缓冲 10 ≈ **95 人日**（3 人 × 32 天，紧）。

---

## 6. 许可与合规红线

| 项 | 事实 | 处理 |
|---|---|---|
| MNN | Apache-2.0 | 保留 NOTICE，可商用 |
| Qwen2.5 权重 | Apache-2.0 | 可分发，标注来源 |
| LiteRT-LM / LiteRT | Apache-2.0 | 同上 |
| llama.cpp | MIT | 保留版权声明 |
| SenseVoice 权重 | 单独的 model-license（非 Apache） | 文档标注来源；不当作可自由商用 |
| PP-OCRv6 | Apache-2.0 | 同上 |
| Mobile-Agent | MIT（代码） | 可参考；但 Python 代码进不了 APK |
| Open-AutoGLM | 代码 Apache-2.0 / 模型 MIT | 只借设计，不整段搬 |
| droidrun | MIT | 只借 Portal 设计；其 ADB 通路不能作为产品依赖 |
| ADK Android | Apache-2.0 | 可 vendor，但模型通道受限 |

**一条纪律**：任何「借来的代码」都要在 README 里列出来源与许可，并在答辩时能说清「哪部分是别人的、哪部分是我们的」。评审最反感的是把开源件说成自研。

---

## 7. 风险

| # | 风险 | 概率 | 影响 | 缓解 |
|---|---|---|---|---|
| R1 | 端侧模型 JSON 合法率不达标 | 中高 | 高 | Schema 校验 + 重试 + 降级规则；两周内出数字，不行就切 llama.cpp GBNF |
| R2 | 内存峰值（1.5B + ASR 同时驻留） | 中 | 高 | 分时加载；ASR 仅 P1；闲置 10 分钟释放 |
| R3 | NPU 碎片化（QNN 需早期访问、MediaTek 各异） | 高 | 中 | 只承诺 CPU/GPU；NPU 作为加分项，不进指标 |
| R4 | ADK 绑 Gemini Nano，演示机没有 | 高 | 中 | 不用 ADK 做底座 |
| R5 | 误把 PC 侧框架当端侧方案 | 中 | 高 | 明确「现场不连电脑」为硬约束 |
| R6 | 模型首包过大 | 中 | 中 | 基础包只带分类器 + OCR；模型按需下载 |
| R7 | 许可证踩线（SenseVoice 权重） | 低 | 中 | 文档标注，不宣称可商用 |

---

## 8. 结论

1. **端侧 Agent Loop 没有现成答案**。ADK Android 是唯一原生框架，但模型绑死 Gemini Nano；GUI Agent 家族全部需要 PC + ADB。
2. **能复用的是「跑模型」这一层**：MNN 给模型与 App 壳，LiteRT-LM 给性能上限，llama.cpp 给结构化输出。三选二即可，不必全上。
3. **必须自研的是「决定做什么」**：意图帧、任务化、确定性 planner、重规划、打扰预算、审计。这块没有开源件，也恰好是评分点。
4. 复用后核心工作量约 **95 人日**（3 人 32 天，紧）；4 人可留出缓冲。

## 9. 下一步（两周内出数）

| # | 实验 | 产出 |
|---|---|---|
| 1 | MNN 跑 Qwen2.5-0.5B/1.5B，输入 20 条真实群消息 | JSON 合法率、首 token 延迟、内存峰值 |
| 2 | 同一批样本换 llama.cpp + GBNF | 合法率对比，决定是否切换 |
| 3 | 三台机型（旗舰/中端/老机）重复上两项 | 机型下限（哪台能演示） |
| 4 | 接入一条真实通知 → 出意图帧 → 改日历 | 端到端 300 ms 目标是否成立 |

---

## 附：来源

| 编号 | 标题 | 链接 |
|---|---|---|
| S1 | Android Developers《为 Android 构建 ADK 智能体》 | https://developer.android.google.cn/ai/adk |
| S2 | Google AI Edge《LiteRT-LM 概览》（含官方 benchmark） | https://ai.google.dev/edge/litert-lm/overview?hl=zh-CN |
| S3 | LiteRT-LM 仓库说明（函数调用、Agent skill） | https://chromium.googlesource.com/external/github.com/google-ai-edge/LiteRT-LM/ |
| S4 | MNN 文档《大语言模型》与预转换模型 | https://mnn-docs.readthedocs.io/en/latest/transformers/llm.html |
| S5 | MNN GitHub（Apache-2.0，MnnLlmChat） | https://github.com/alibaba/MNN |
| S6 | llama.cpp GBNF 结构化输出（Android/JNI 实践） | https://mvpfactory.io/blog/structured-output-and-tool-calling-with-on-device-llms-on-android-grammar |
| S7 | Mobile-Agent（X-PLUG）项目与 v3.5 论文 | https://github.com/X-PLUG/MobileAgent |
| S8 | Open-AutoGLM 开源说明（9B、50+ App、ADB） | https://github.com/zai-org/Open-AutoGLM |
| S9 | DroidRun 设备接入文档（Portal + 无障碍树） | https://docs.droidrun.ai/guides/device-setup |
| S10 | DroidRun 评测数据（91.4%、78 s、$0.075） | https://popularaitools.ai/tools/droidrun |
| S11 | AndroidGen 论文（ExpSearch/ReflectPlan/AutoCheck） | https://arxiv.org/pdf/2504.19298 |
| S12 | PocketPal AI（MIT，llama.rn） | https://github.com/a-ghorbani/pocketpal-ai |
