# 数字人、世界模型与互动作品研究日报：2026-12-14

检索窗口：2026-12-08 至 2026-12-14。  
去重说明：已与本地最近一期完整日报（2026-12-11）对照；WorldScape 3.0、WorldRehearsal、GraphGit、ComfyUI v0.48.0 等若无实质更新不再重复收录。12 月 12—13 日目录没有可用于去重的完整日报。

## 1. 本日摘要

本周期最明确的数字人增量来自 SenseNova-Realita：它把单图角色、语音/文本驱动、流式音视频、动态动作提示和长时生成放进同一个开放推理栈，但“24 小时连续视频”和实时性能目前主要是官方演示，尚缺独立长时稳定性测试。WanGP 随后把 Vidu S3 与本地语言模型封装成可打断、可恢复、最多三角色对话的 Avatar App，说明实时头像正在从模型 demo 进入可运行的角色应用层。

世界模型侧没有新的、证据强度足以超过上期 WorldScape 3.0 的基础模型；增量集中在运行时和控制面。EdenLive 将传统程序或游戏引擎的低保真输出实时转换为神经渲染画面，并开放 WebRTC 服务、5B/14B 权重及文本建游戏的 agent 工作台；NavCWM 则继续强化“可执行 3D 代码负责路径与状态、视频模型只负责外观”的分层路线。

Coding 主线出现两个重要信号：Qwen-SVG 将图像、视频、文字和音频统一为浏览器可执行代码；LTX-2.5 Layout-to-Render 则允许 Blender/Unreal 的镜头、物体位置和动作直接约束生成式渲染。这意味着 coding agent 不必逐像素生成作品，而可以编写场景、时间线、状态机和验收规则，再由生成模型完成视觉表面。

产业侧最强信号是 Black Forest Labs 收购 mimic robotics：公司明确计划同时提供完整工业机器人系统和开放权重、API、企业模型，试图把世界模型、动作策略、硬件和工厂部署合并成一条产品链。不过已部署客户、成功率和 benchmark 名次主要来自官方材料，仍需客户或第三方复核。

基础设施方面，KHR_character 进入 release candidate，为骨骼角色、表情、视线和第一/第三人称显示提供可移植的 glTF 扩展，有望降低生成头像进入 Unity、WebXR 和多引擎运行时的资产摩擦。总体趋势不是“模型完全替代引擎”，而是代码和传统运行时掌握确定性状态、网络同步与物理，生成模型承担外观、表演和开放式内容补全。

## 2. 今日变化雷达

| 主线 | 新增强度 | 最重要信号 | 成熟度变化 | 相对上期变化 |
|---|---:|---|---|---|
| 数字人 / 虚拟形象 | 高 | Realita 开放流式音视频模型；WanGP 封装成可打断多角色应用 | 从模型/节点进入本地可运行应用 | 上期偏工作流节点，本期新增完整会话层 |
| 世界模型 | 中 | EdenLive、NavCWM继续验证“权威代码世界＋神经渲染” | 有权重、WebRTC 服务和部分代码 | 基础架构无跃迁，部署与接口明显增强 |
| Coding × 互动作品 | 高 | Qwen-SVG 将多媒体变成可执行代码；LTX 接受引擎 playblast | 代码表示和 3D 布局已可直接进入生成管线 | 从 agent 编排模型推进到代码本身成为媒体 |
| 工业应用 | 中—高 | BFL 将世界—动作模型、机器人硬件和工厂部署并入同一部门 | 从合作试点向完整产品组织推进 | 新增并购及 API/开放权重产品承诺 |
| 标准与安全 | 中 | KHR_character 进入候选阶段 | 尚未正式批准，但可开始引擎互操作测试 | 新增可移植角色资产标准；身份治理无明显新增 |

## 3. 最值得关注的 8 个进展

### 1. SenseNova-Realita V1.0：开放流式互动数字人模型

- **类型 / 日期 / 主线：**模型、权重、推理代码、demo；2026-12-10；数字人、实时运行时。
- **官方链接：**[项目页](https://www.sensenova.ai/realita)、[模型卡](https://huggingface.co/sensenova/SenseNova-Realita-V1.0)。
- **相对上期的新变化：**首次收录；推理代码、FP8 和 GGUF 权重在窗口内公开。
- **核心贡献与技术：**从一张角色图开始，支持文本生成音视频、音频驱动视频，以及文本加参考声音生成音视频。动作提示可按 17 帧、约 0.71 秒的 chunk 更新；官方展示最长 24 小时连续生成。
- **Coding 接口：**LightX2V runner、基础/FP8/GGUF 权重、分段 motion prompt；适合接 ASR、LLM、TTS 或事件系统。
- **场景：**数字员工、陪伴角色、虚拟主播、互动展演和角色化智能体。
- **成熟度：**已开源、可运行 demo；尚非已验证生产服务。
- **证据 / 评级：**功能和指标为官方模型卡与 demo；第三方长期漂移、并发和延迟数据不足。**高 / 必读**。

### 2. WanGP v21.20 Avatar App：数字人从渲染模型进入多角色会话应用

- **类型 / 日期 / 主线：**开源应用、运行时；2026-12-12；数字人、Coding × 互动作品。
- **官方链接：**[GitHub](https://github.com/DeepBeepMeep/WanGP)、[项目网站](https://wangp.ai/)。
- **相对上期的新变化：**Vidu S3 已于上期报道；本期新增人格、语音、持久会话、打断和多角色编排层。
- **核心贡献与技术：**Deepy Prime 负责角色大脑，Vidu S3 负责动画；支持一对一或最多三角色同场、自然打断、恢复历史会话及联网工具调用。v21.11 还增加了实时视频编辑模式。
- **Coding 接口：**本地模型路由、对话状态、角色配置、工具调用和媒体图库；适合进一步挂接 function calling 或游戏事件。
- **场景：**本地虚拟陪伴、互动访谈、角色直播、多人剧情实验。
- **成熟度：**可运行社区应用；官方建议 24GB 以上显存获得较实时体验，16GB 会在视频回复前等待。
- **证据 / 评级：**项目官方说明，缺少独立端到端测试。**高 / 必读**。

### 3. Qwen-SVG：图像、视频、文字和音频统一为可执行代码

- **类型 / 日期 / 主线：**论文、GitHub、demo；2026-12-09；Coding × 互动作品。
- **官方链接：**[论文](https://arxiv.org/abs/2612.15631)、[GitHub](https://github.com/QwenLM/Qwen-SVG)。
- **相对上期的新变化：**首次收录。
- **核心贡献与技术：**CodeImage 用路径和渐变描述画面，CodeVideo 用关键帧和变换描述运动；CodeAudio 将量化余弦系数、增益和频带能量嵌入同一文档，由 JavaScript 解码声音。
- **Coding 接口：**产物可在浏览器执行、检查和局部编辑；对象、时间、文字、运动和音量均可直接修改。
- **场景：**可编辑互动信息图、有声动画、教育解释器、网页角色和生成式 UI。
- **成熟度：**研究原型和样例代码；未见可下载模型权重，复杂写实内容能力有限。
- **证据 / 评级：**论文实测＋公开样例。**高 / 必读**。

### 4. EdenLive：将程序世界实时转换为生成式画面

- **类型 / 日期 / 主线：**论文、GitHub、模型权重、WebRTC runtime；论文 2026-12-07，开放资源在本周期确认；世界模型、Coding。
- **官方链接：**[GitHub](https://github.com/VAST-AI-Research/EdenLive)、[论文](https://arxiv.org/abs/2612.11880)。
- **相对上期的新变化：**首次收录。
- **核心贡献与技术：**上游游戏或程序维护规则和状态并输出 proxy video；EdenLive 根据第一帧和提示词将其重渲染为详细画面。开放 5B/14B 双向及四步自回归模型。
- **Coding 接口：**实时服务、WebRTC、TURN 配置、CSV/JSONL manifest、动态 prompt；EdenGolem 工作台可由文本生成粗糙可玩游戏。
- **关键结果：**官方报告 5B 在单张 RTX 5090、1280×704 下约 24.7 FPS；需注意这是推理吞吐，不等于多人端到端 P95 延迟。
- **场景：**生成式游戏、互动电影预演、虚拟演播室、低成本风格化数字孪生。
- **成熟度：**已开源、可运行；工作台的 FLUX 首帧模块受非商业许可约束。
- **证据 / 评级：**官方实测，已有社区反馈但缺系统性第三方评测。**高 / 必读**。

### 5. LTX-2.5 Layout-to-Render：Blender/Unreal 布局直接约束生成视频

- **类型 / 日期 / 主线：**模型适配器、ComfyUI workflow、Python pipeline；2026-12-10；Coding、虚拟制作。
- **官方链接：**[模型卡](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Layout-To-Render)、[官方文档](https://docs.ltx.io/open-source-model/reference/workflow-asset-compatibility)。
- **相对上期的新变化：**首次收录该 LTX-2.5 专用适配器和两阶段工作流。
- **核心贡献与技术：**灰模 playblast 提供镜头、对象位置和动作，第一帧提供美术风格；IC-LoRA 将二者结合为成片。
- **Coding 接口：**ComfyUI JSON、`ltx_pipelines.ic_lora`、Blender/Unreal 视频输入和中间关键帧。
- **场景：**虚拟制作、广告预演、互动电影镜头、代码生成 3D 场景后的视觉精修。
- **成熟度：**模型与 workflow 可用；权重需同意 Hugging Face 条款，并依赖完整 LTX-2.5 22B 组件。
- **证据 / 评级：**官方模型卡；尚无独立导演控制评测。**中高 / 必读**。

### 6. Navigation Code World Model：导航规划与视觉渲染解耦

- **类型 / 日期 / 主线：**论文、GitHub、benchmark；代码于 2026-12-10 更新，论文早于窗口；世界模型、机器人。
- **官方链接：**[论文](https://arxiv.org/abs/2611.41729)、[Apache-2.0 代码](https://github.com/chenhongjin811/NavCWM-Code)、[项目页](https://chenhongjin811.github.io/NavCWM/)。
- **纳入原因 / 相对上期：**论文早于窗口，但本周期新增 proxy-to-RGB adapter、rollout 和 Target-Bench 评测资源。
- **核心贡献与技术：**coding agent 生成可执行 3D 场景，语义规划器在该场景中计算路径，视频模型只负责把几何和轨迹渲染为目标视角。
- **Coding 接口：**场景代码、路径规划器、渲染 adapter 和 benchmark；当前场景代码生成与部分完整管线仍待开放。
- **场景：**机器人导航、可解释训练模拟、游戏 NPC 路径预演。
- **成熟度：**部分开源研究原型。
- **证据 / 评级：**论文实测；当前仓库不能视作完整一键复现。**中高 / 可读**。

### 7. Black Forest Labs 收购 mimic robotics：世界模型进入完整工业机器人栈

- **类型 / 日期 / 主线：**产业并购、产品路线、客户案例；2026-12-10；世界模型、工业应用。
- **官方链接：**[BFL 公告](https://bfl.ai/blog/black-forest-labs-acquires-mimic-robotics)、[双方新闻稿](https://www.globenewswire.com/news-release/2026/12/10/3418852/0/en/black-forest-labs-acquires-mimic-robotics-to-unite-frontier-ai-research-and-real-world-robot-deployment.html)。
- **相对上期的新变化：**首次收录。
- **核心贡献：**mimic 团队、灵巧手、数据采集硬件和工厂部署并入 BFL Robotics；公司宣布同时向制造企业交付完整机器人系统，并向开发者提供 FLUX world-action 开放权重、API 和企业模型。
- **Coding 接口：**模型 API、开放权重、企业集成以及视频示范驱动的任务适配。
- **场景：**装配、包装、线束和柔性物体操作。
- **成熟度：**正式组织和产品路线；官方称已有 Audi 等场景测试，但规模、故障率和 SLA 未公开。
- **证据 / 评级：**并购事实为一手材料；性能与客户成效属于官方声称。**高 / 必读**。

### 8. KHR_character 进入候选阶段：头像资产向跨引擎标准化迈进

- **类型 / 日期 / 主线：**标准候选、开发者规范；窗口内 SIGGRAPH Asia / UnitedXR 材料；数字人、工程部署。
- **官方链接：**[Khronos 会议材料](https://www.khronos.org/assets/uploads/developers/presentations/glTF_BOF_SIGGRAPH_Asia_Kuala_Lumpur_Dec26.pdf#page=17)、[KHR_character 提案](https://github.com/KhronosGroup/glTF/pull/2512)。
- **相对上期的新变化：**从草案推进为 release candidate；尚未正式 ratify。
- **核心贡献：**扩展覆盖角色标识、骨骼角色映射、参考姿态、morph/joint/UV 表情，以及第一/第三人称可见性、相机和 look-at 提示。
- **Coding 接口：**标准 glTF 扩展；可由引擎、Web 查看器、生成式资产管线和验证器读取。
- **场景：**数字人跨 Unity/WebXR/社交平台复用、虚拟试穿、游戏角色和空间计算。
- **成熟度：**候选标准，需要真实资产和多实现验证。
- **证据 / 评级：**标准组织一手材料。**中高 / 可读**。

## 4. 数字人 / 虚拟形象能力进展

- **生成与驱动：**Realita 是本周期唯一达到“新模型＋权重＋推理入口”证据强度的数字人新增。它将语音驱动和文本动作控制放进同一流式生成过程。
- **3D/4D 表示：**没有高质量的新 3DGS/NeRF 身份模型。真正的增量来自 KHR_character：生成出的骨骼和表情资产有机会以标准格式进入运行时。
- **实时交互：**WanGP 已展示打断、恢复和多角色对话，但实时性高度依赖显存；Realita 的 0.71 秒动作 prompt chunk 不等于端到端对话首帧延迟。
- **音视频与情感：**Realita 原生联合音视频比“TTS 后驱动嘴型”更容易保持韵律与动作一致；情感可控性、多语言质量和 turn-taking 仍缺系统评测。
- **工程部署：**当前可行架构是 `ASR/文本 → LLM 与角色状态 → 分段 speech/motion plan → 流式头像模型 → WebRTC`，并以状态机处理抢话、静默和降级。
- **安全与身份治理：**本周期没有新的授权撤回、水印或深伪检测成果。开源模型降低部署成本，也同步提高肖像和声音滥用风险。

**产品判断：**本地虚拟陪伴、展览角色和低并发数字员工已可做完整原型；高并发客服、严格口型 SLA 和长时间无人值守直播仍需专项验证。

## 5. 世界模型进展

- **架构与训练：**本周期没有新的基础架构跃迁，重点是把神经渲染置于可执行世界之上。
- **可控/可玩生成：**EdenLive 用实时 proxy video 作为高带宽控制信号，比纯文本或稀疏按键更适合确定镜头、碰撞和角色位置。
- **长时与物理一致性：**可靠路线仍是由代码保存状态、物理和历史；神经模型只需维持局部外观连续，而不必独自记住所有世界事实。
- **空间表示：**NavCWM 的 3D scene code 和 KHR_character 的骨骼/视线语义，分别解决环境和角色的可执行空间接口。
- **机器人/游戏/仿真：**BFL–mimic 将视频—动作模型与硬件、采集和真实工厂形成闭环，是强产业信号，但公开证据仍以厂商材料为主。
- **实时部署：**EdenLive 报告单卡 5090 约 24.7 FPS；生产评估还必须测编码、网络、解码、输入采集和多会话调度后的 P95/P99。
- **评测：**除画质外，应加入状态偏差、返回旧地点的一致性、指令响应时间、动作成功率、故障恢复和每会话 GPU 成本。

## 6. Coding × 新型互动作品

### 链路一：可打断的本地多角色虚拟空间

**Realita/Vidu S3 → WanGP 角色配置、记忆、工具调用和打断状态机 → 多角色持续对话 → 陪伴、展览、互动直播**

代码负责角色身份、长期记忆、发言权、网络工具和失败恢复；头像模型负责语音、口型和表演；WebRTC/播放器负责低延迟传输。WanGP 已有可运行证据，但三角色并发时的实际 GPU 占用和延迟未披露。

### 链路二：代码即有声动画作品

**Qwen-SVG → SVG/JavaScript 时间线、对象树和音频系数 → 浏览器实时执行与局部修改 → 教育动画、互动信息图、品牌网页**

coding agent 可以读取和修改对象名称、关键帧、字幕与声音，而不必重新采样整段视频。现有样例可运行，但更适合图形化短动画，不是写实视频替代品。

### 链路三：传统游戏变成生成式视觉世界

**游戏/ECS 输出 proxy video → EdenLive WebRTC renderer → 实时风格化画面 → 生成式游戏、互动电影和虚拟演播室**

代码和引擎负责物理、多人同步、存档及商业规则；生成模型负责材质、光影和开放式视觉细节。EdenLive 已开放服务代码和模型，是本周期最完整的可运行链路。

### 链路四：coding agent 自动完成虚拟制作镜头

**agent 生成 Blender/Unreal 场景与相机 → LTX Layout-to-Render → 约束一致的视觉成片 → 广告预演、互动影视和虚拟制作**

3D 布局提供可验证的镜头和物体轨迹；生成模型将灰模转为目标美术风格；传统合成软件继续处理字幕、剪辑、声音和交付。组件均可获得，但尚缺一套经过验证的端到端 agent 产品。

### 链路五：可解释的导航世界模型

**coding agent 构建场景代码 → NavCWM 规划路径 → 视频 adapter 预览未来 → 机器人导航或 NPC 行为**

代码负责几何、目标点和路径合法性；模型负责对未来观察进行视觉化，供人或策略复核。目前为部分开源研究系统，不能视为已部署导航产品。

### 链路六：视频示范到工业动作系统

**工人示范视频 → FLUX world-action 模型 → 机器人控制器和安全规则 → 柔性装配与包装**

模型承担跨对象变化的动作泛化；代码负责设备接口、工作单、急停、权限、日志和质量验收；机器人控制栈负责实时闭环。BFL 已宣布完整产品路线，但客户级成功率和持续运行数据仍需第三方确认。

## 7. 工业应用与成熟度矩阵

| 场景 | 代表进展 | 技术栈与互动机制 | 当前成熟度 | 成本/延迟 | 主要阻碍 | 证据 |
|---|---|---|---|---|---|---|
| 游戏 | EdenLive、NavCWM | ECS、proxy video、WebRTC、路径规划 | 可运行研究 demo | 5B 官方约 24.7 FPS/5090 | 多人并发、画面漂移、许可 | [EdenLive](https://github.com/VAST-AI-Research/EdenLive) |
| 影视/虚拟制作 | LTX Layout-to-Render | Blender/Unreal、ComfyUI、关键帧 | 可用工具组件 | 未披露 | 几何变形、导演级重复性 | [模型卡](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Layout-To-Render) |
| 直播与电商 | Realita、WanGP | LLM、流式头像、打断状态机 | 原型可运行 | 24GB+ 显存建议；服务成本未披露 | 并发、审核、肖像授权 | [WanGP](https://github.com/DeepBeepMeep/WanGP) |
| 品牌互动 | Qwen-SVG、Realita | 浏览器代码、角色状态、工具调用 | 图形动画可运行；写实角色原型 | 未披露 | 视觉品质和跨设备一致性 | [Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) |
| 教育培训 | Qwen-SVG＋头像 | 可执行讲解动画、语音、测验状态机 | 可快速做原型 | 未披露 | 内容正确性、无障碍与审核 | [论文](https://arxiv.org/abs/2612.15631) |
| 企业数字员工 | Realita | ASR/LLM、权限、CRM 工具、WebRTC | 客户试点前水平 | 未披露 | SLA、打断、敏感数据 | [Realita](https://www.sensenova.ai/realita) |
| 陪伴与社交 | WanGP Avatar App | 多角色记忆、人格、媒体工具 | 本地社区应用 | 16GB 可运行，24GB+ 推荐 | 隐私、情感安全、长期记忆 | [GitHub](https://github.com/DeepBeepMeep/WanGP) |
| 空间计算 | KHR_character | glTF、骨骼、表情、look-at、WebXR | 候选标准 | 运行成本未披露 | 引擎互操作和真实资产验证 | [Khronos](https://www.khronos.org/assets/uploads/developers/presentations/glTF_BOF_SIGGRAPH_Asia_Kuala_Lumpur_Dec26.pdf#page=17) |
| 机器人/仿真 | BFL Robotics、NavCWM | VAM、控制器、场景代码、硬件安全 | 客户试点/正式组织 | 未披露 | 尾部失败、安全认证、数据闭环 | [BFL](https://bfl.ai/blog/black-forest-labs-acquires-mimic-robotics) |

## 8. 可复现资源与开发者入口

| 资源 | 许可/要求 | 是否值得复现 | 最小验证路径 |
|---|---|---|---|
| [SenseNova-Realita](https://huggingface.co/sensenova/SenseNova-Realita-V1.0) | 需逐项核对模型及 MiniMax-H3 派生条款；提供 FP8/GGUF | 是 | 单角色运行 10 分钟，记录首帧时间、音画同步、prompt 切换和身份漂移 |
| [WanGP v21.20](https://github.com/DeepBeepMeep/WanGP) | WanGP Community License 2.0；底层模型另计 | 是 | 建立双角色会话，测试打断、恢复、工具调用和 30 分钟显存稳定性 |
| [Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) | 当前以论文和样例为主 | 是，低成本 | 在浏览器运行样例，修改人物动作、字幕和声音参数，验证可局部编辑性 |
| [EdenLive](https://github.com/VAST-AI-Research/EdenLive) | 模型和依赖许可需分别核对；工作台 FLUX 部分非商业 | 高 | 用现有游戏录屏做离线 V2V，再部署单会话 WebRTC 服务测端到端延迟 |
| [LTX Layout-to-Render](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Layout-To-Render) | 权重 gated；依赖 LTX-2.5 22B 栈 | 高 | Blender 制作 3 秒灰模镜头，以首帧定风格，检查相机和物体轨迹误差 |
| [NavCWM-Code](https://github.com/chenhongjin811/NavCWM-Code) | Apache-2.0；完整管线尚未全部开放 | 中 | 先运行 proxy-to-RGB 和 Target-Bench，不把仓库误判为一键复现 |
| [KHR_character PR](https://github.com/KhronosGroup/glTF/pull/2512) | 候选规范 | 高，适合引擎团队 | 转换一个含骨骼、表情和 gaze 的头像，在两个 viewer 中比较行为一致性 |

## 9. 系统架构与技术趋势判断

明显升温的是三类接口：

1. **代码媒体表示：**Qwen-SVG 让内容本身变成可执行、可 diff、可测试的代码。
2. **权威状态与生成式表面分层：**EdenLive、NavCWM 和上期 WorldScape 共同指向代码世界负责真值，视频模型负责呈现。
3. **流式角色运行时：**Realita 和 WanGP 把数字人从离线视频生成推进到有记忆、可打断和可调用工具的持续会话。

正在形成的复用架构是：

`用户/agent 输入 → 权限与角色状态 → Scene IR/ECS/时间线 → 物理和业务规则 → 生成式渲染/数字人表演 → 感知与验收回写`

代码负责状态、权限、确定性、日志、版本和成本上限；生成模型负责外观、表演和开放式补全；传统引擎负责物理、多用户同步、资产管理及安全降级。

仍未解决的问题包括：长时身份和场景漂移、端到端尾延迟、多人生成成本、生成表面与权威状态错位、角色资产跨引擎一致性，以及肖像、声音和训练数据许可。

需要降级看待的说法包括：把单模型吞吐称作端到端实时、把精选 24 小时视频等同于 24 小时稳定互动、把并购和产品计划等同于规模部署，以及把能播放的生成画面等同于可存档、可联网的完整游戏世界。

## 10. 论文精读候选

1. **[Qwen-SVG](https://arxiv.org/abs/2612.15631)**  
   值得读：代码首次被系统化为图像、视频、文本和音频的共同生成表示。重点看第 3 节表示设计、第 4 节九类任务及音频编码。与像素模型的差异是可执行性和显式对象控制。风险是写实能力、复杂场景规模和模型权重尚不充分。

2. **[EdenLive](https://arxiv.org/abs/2612.11880)**  
   值得读：当前最具体的“传统运行时＋生成式 renderer”公开实现之一。重点看 proxy conditioning、chunk-AR、蒸馏和实时服务。风险是官方 FPS 与实际游戏端到端延迟存在差距，且运动对象仍可能失真。

3. **[Navigation Code World Model](https://arxiv.org/abs/2611.41729)**  
   值得读：将导航中的语义规划和视觉预测拆成可解释模块。重点看场景代码、路径规划、Target-Bench 和 renderer adapter。风险是仓库只开放部分流程，复现仍依赖外部模型与数据。

4. **[SenseNova-Realita 模型资料](https://www.sensenova.ai/realita)**  
   虽不是传统论文，但值得精读其 streaming chunk、提示切换和长时生成设计。重点验证音画联合生成、状态缓存和 FP8/GGUF 部署。风险是缺少独立 benchmark 与生产负载数据。

## 11. 下周跟踪与可行动建议

### 继续跟踪

1. Realita 的 24 小时演示是否会公开完整、未剪辑输出和漂移统计。
2. vLLM-Omni 对 Realita、Vidu S3 等流式模型的支持是否正式合并，而非停留在 issue。
3. WanGP 三角色模式在 24GB/32GB 显存上的并发、首帧和中断恢复表现。
4. EdenLive 在动态角色、遮挡和高速镜头下的结构错误率。
5. LTX Layout-to-Render 对相机路径、物体位置和动作时间的量化误差。
6. NavCWM 是否补齐场景代码合成、路径规划和完整 benchmark 数据。
7. KHR_character 能否获得 Unity、Godot、Three.js 或商业头像平台的真实实现。
8. BFL Robotics 是否公布 FLUX world-action API、开放权重、客户 SLA 和可复核工厂数据。

### 本周可动手实验

#### 实验一：可打断数字员工原型

- **目标：**验证开源头像能否支持真实多轮服务，而非只生成连续说话视频。
- **组件：**WanGP/Realita、ASR、本地 LLM、角色状态机、WebRTC。
- **难点：**打断后音视频缓存清理、嘴型恢复、上下文一致性。
- **成功判据：**20 次随机打断均能在 1 个回复周期内停止旧发言并正确继续；30 分钟无显存持续增长。

#### 实验二：引擎权威状态＋生成式画面

- **目标：**验证 EdenLive 是否能在不破坏玩法的情况下替换游戏视觉层。
- **组件：**简单 Three.js/Godot 场景、proxy recorder、EdenLive 5B。
- **难点：**高速对象、遮挡、WebRTC 延迟和生成画面与碰撞状态错位。
- **成功判据：**关键对象位置在 90% 以上帧可辨识；输入到显示的 P95 延迟满足目标玩法；失败时能自动降级为原始 renderer。

#### 实验三：Blender 灰模到生成式镜头

- **目标：**量化 LTX Layout-to-Render 的导演可控性。
- **组件：**Blender、LTX-2.5 adapter、ComfyUI 或 Python pipeline。
- **难点：**角色形变、遮挡后身份变化和镜头偏移。
- **成功判据：**三个镜头的相机方向、主要对象屏幕位置和动作时点均落入预设容差，且同输入重复三次无需手工重做布局。

#### 实验四：可执行有声互动说明书

- **目标：**检验 Qwen-SVG 是否适合 coding agent 持续修改的互动媒体。
- **组件：**Qwen-SVG 样例、浏览器、JavaScript 测试与像素截图比较。
- **难点：**生成代码合法性、音频解码和复杂动画可维护性。
- **成功判据：**agent 能在不重新生成整份作品的前提下修改文字、角色动作和音量；自动测试可验证时长、对象存在和关键帧位置。
