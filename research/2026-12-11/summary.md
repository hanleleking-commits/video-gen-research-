# 数字人、世界模型与互动作品研究日报：2026-12-11

检索窗口：2026-12-05 至 2026-12-11。

## 1. 本日摘要

本周期最明确的变化不是单个生成模型画质跃升，而是“可执行状态—生成式渲染—agent 编排”开始形成稳定的系统分层。WorldScape 3.0 用可版本化、可验证的 Scene IR 承担物理真值，再让实时神经渲染器负责外观，代表世界模型从纯像素 rollout 转向“代码世界＋生成渲染”。WorldRehearsal、GraphGit 和 JanusWorld 则分别从 agent harness、事件日志和模型内生记忆三个方向处理长时一致性，说明记忆正在从“多塞历史帧”升级为可管理的系统组件。DejaWorld、MoBridge、Genius-Holo 展示了另一条主线：统一动作接口、预测动作后果，并将预测结果直接用于机器人决策或跨身体动作迁移。

数字人侧没有出现新的基础模型级突破，但工程入口明显改善：ComfyUI v0.48.0 把 OmniHuman 2.0 与 VEED Fabric H3 talking-avatar 能力纳入稳定节点体系；MetaPerson 2.2.0 增加面部 rig、VRM 表情和 Humanoid 动画支持，使生成头像更接近 Unity、WebXR 和虚拟直播资产管线。相比上期已报道的 Vidu S3 实时运行时，本日新增更偏向“如何被工作流和引擎调用”。

产业信号仍需谨慎：WorldScape 3.0 的 30 FPS 以上结果、Genius-Holo 的机器人表现主要来自论文作者评测；除 ComfyUI、MetaPerson、Dream-Cubed 外，多数项目尚无完整公开运行时。整体证据表明，短期最可落地的并非完全神经生成的开放世界，而是以确定性代码维护状态、用生成模型负责表演和视觉外观的混合架构。

## 2. 今日变化雷达

| 主线 | 新增强度 | 最重要信号 | 成熟度变化 | 相对上期变化 |
|---|---|---|---|---|
| 数字人 / 虚拟形象 | 中 | Talking-avatar API 节点与 VRM/rig 导出进入标准创作工具 | 从独立 demo 向节点工作流和引擎资产推进 | 上期重点是 Vidu S3 实时模型；本期新增主要在接入与资产管线 |
| 世界模型 | 高 | Scene IR、事件日志、生成器内生记忆和动作语义统一同时升温 | 多数仍是研究原型；出现端到端实时 runtime 论文证据 | 从“更快生成”进一步转向“状态可检查、可回放、可持续编辑” |
| Coding × 互动作品 | 高 | agent 开始编写、修补并验证世界状态；传统引擎重新成为权威状态层 | 可构建原型，规模化部署证据不足 | 相比上期的规则审计与共享锚点，本期形成更完整的 Scene IR—物理—渲染闭环 |

## 3. 最值得关注的 10 个进展

### 1. WorldScape 3.0：把生成世界建立在可执行 Scene IR 上

- **类型**：论文 / 系统 / demo  
- **链接与日期**：[arXiv](https://arxiv.org/abs/2612.15307)，2026-12-09  
- **主线**：世界模型 / Coding × 互动作品  
- **相对上期的新变化**：首次收录；比上期“共享 3D 锚点”更进一步，明确采用可版本化、可执行的白盒场景作为权威状态。
- **核心贡献**：从单图、视频、文本或多模态输入构造 Scene IR；支持运行中扩展、编辑、关节化与物体操作。CPU 侧只推进一次权威物理状态，GPU 侧并行生成各玩家视图；几步因果渲染器配合自适应 KV cache，论文报告超过 30 FPS。
- **Coding 接口**：Scene IR、版本更新、确定性验证工具、规则/物理引擎、集中式 session server；论文还使用 Unreal Engine 资产库。
- **场景**：多人生成式空间、可编辑互动电影、数字孪生、虚拟训练场。
- **成熟度 / 证据**：研究原型、端到端 demo；论文实测，代码和权重尚未确认公开。
- **重要性 / 阅读优先级**：高 / 必读。

### 2. WorldRehearsal：用 agent harness 给冻结视频模型补控制与记忆

- **类型**：论文 / agent 框架  
- **链接与日期**：[arXiv](https://arxiv.org/abs/2612.13168)，2026-12-08  
- **主线**：世界模型 / Coding × 互动作品  
- **相对上期的新变化**：首次收录。
- **核心贡献**：agent 解释指令、规划动作并维护持久世界状态，冻结的视频模型只负责合成观察。作者在五个 backbone 上报告导航平均提升 31.84 分、场景重访提升 36.92 分。
- **Coding 接口**：状态存储、prompt/reference 编译器、动作规划器和视频生成适配器；不要求重新训练视频模型。
- **场景**：低成本生成式展览、长时互动叙事、基于既有视频模型的可玩原型。
- **成熟度 / 证据**：研究原型；论文实测，未见完整生产部署证据。
- **重要性 / 阅读优先级**：高 / 必读。

### 3. DejaWorld：以 in-context 示例解释不同机器人的动作含义

- **类型**：论文 / 世界—动作模型  
- **链接与日期**：[arXiv](https://arxiv.org/abs/2612.15199)，2026-12-09  
- **主线**：世界模型 / 机器人  
- **相对上期的新变化**：首次收录。
- **核心贡献**：检索与当前机器人、相机、控制约定相关的视频—动作示例，在上下文中完成动力学落地；部署时可随着经验积累适应新配置，无需参数更新。论文还让 GPT 视觉语言策略先预览候选动作后果再决策。
- **Coding 接口**：经验检索库、候选动作生成器、视频后果预测 API、策略 reranker。
- **场景**：多型号机器人控制、柔性产线换型、机器人仿真预检。
- **成熟度 / 证据**：研究原型；论文实测。
- **重要性 / 阅读优先级**：高 / 必读。

### 4. GraphGit：把机器人记忆做成可审计的场景图提交历史

- **类型**：论文 / 机器人系统  
- **链接与日期**：[arXiv](https://arxiv.org/abs/2612.13192)，2026-12-08  
- **主线**：世界模型 / Coding × 工业应用  
- **相对上期的新变化**：首次收录。
- **核心贡献**：每次世界变化被记录为带类型和因果作者的 scene-graph commit；世界模型预测下一项变更，执行后再与观察到的提交比较，无需单独训练 verifier。论文覆盖 RoboMME 仿真及真实 Piper X 机械臂。
- **Coding 接口**：append-only 日志、typed diff、版本化 scene graph、VLA executor 和完成条件比较器。
- **场景**：库存计数、遮挡环境操作、人机协作追责、可恢复的机器人工作流。
- **成熟度 / 证据**：真实机器人研究验证；论文实测。
- **重要性 / 阅读优先级**：高 / 必读。

### 5. JanusWorld：让视频生成器同时充当记忆编码器

- **类型**：论文 / 模型  
- **链接与日期**：[arXiv](https://arxiv.org/abs/2612.13205)，2026-12-08  
- **主线**：世界模型 / 支撑基础设施  
- **相对上期的新变化**：首次收录。
- **核心贡献**：记忆写入和读取共享同一预训练视频 DiT，避免独立记忆编码器与生成特征空间错位；最终去噪调用同时产出视频和紧凑记忆。作者报告 MBench 比最强基线高 7.56 分，MIND 的 LPIPS 改善 16.7%。
- **Coding 接口**：适合封装为带 `memory_state` 输入输出的流式 generation session。
- **场景**：可反复探索的空间、跨镜头虚拟角色、持续生成的互动视频。
- **成熟度 / 证据**：研究原型；论文实测。
- **重要性 / 阅读优先级**：高 / 必读。

### 6. Genius-Holo：统一理解、未来视频与机器人动作

- **类型**：论文 / 世界—动作模型  
- **链接与日期**：[arXiv](https://arxiv.org/abs/2612.15208)，2026-12-09  
- **主线**：世界模型 / 机器人  
- **相对上期的新变化**：首次收录。
- **核心贡献**：以 MoT 和可解码的 T-RAE 视频潜空间联合训练视觉语言理解、世界预测和动作生成；支持分别或联合输出动作与未来视频。作者报告在 LIBERO、RoboTwin 2.0 及四项真实机器人任务上取得领先结果。
- **Coding 接口**：统一结构化任务 prompt；可将未来视频作为调试、选择动作和人工确认界面。
- **场景**：可视化机器人规划、复杂装配、远程监督。
- **成熟度 / 证据**：真实机器人研究验证；指标为官方论文结果。
- **重要性 / 阅读优先级**：高 / 必读。

### 7. MoBridge：在人手、机器人和镜头之间迁移动作

- **类型**：论文 / 模型  
- **链接与日期**：[arXiv](https://arxiv.org/abs/2612.13011)，2026-12-08  
- **主线**：世界模型 / 数字角色 / 机器人  
- **相对上期的新变化**：首次收录。
- **核心贡献**：将身体动作、镜头轨迹与目标外观分离，并用 TCP 一致性监督把人手或源机器人的动作迁移到目标身体，无需成对的跨身体视频。
- **Coding 接口**：潜动作、camera trajectory、target embodiment 和初始图像可以作为独立控制通道。
- **场景**：人类示范转机器人数据、NPC 动作重定向、同一动作脚本驱动不同角色。
- **成熟度 / 证据**：研究原型；论文实测。
- **重要性 / 阅读优先级**：中高 / 可读。

### 8. ComfyUI v0.48.0：Talking Avatar 进入标准节点图

- **类型**：开发工具 / API 节点  
- **链接与日期**：[官方 GitHub Release](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0)，2026-12-09  
- **主线**：数字人 / Coding × 互动作品  
- **相对上期的新变化**：首次收录；补足上期实时模型到创作工作流的连接。
- **核心贡献**：加入 ByteDance OmniHuman 2.0 Talking Avatar 节点和 VEED Fabric H3 节点，同时增加 LTX 视频合成等能力。
- **Coding 接口**：节点图、workflow JSON、ComfyUI 服务端队列及 partner API；可由 agent 自动生成或修改工作流。
- **场景**：批量数字讲师、直播切片、营销视频、agent 驱动的内容流水线。
- **成熟度 / 证据**：正式开源工具发布；模型执行依赖相应服务和条款。
- **重要性 / 阅读优先级**：高 / 必读。

### 9. MetaPerson 2.2.0：生成头像向 VRM 与 Humanoid 资产靠拢

- **类型**：产品 / SDK  
- **链接与日期**：[官方发布说明](https://docs.metaperson.avatarsdk.com/business-integration/release_notes/desktop/)，2026-12-09  
- **主线**：数字人 / 工程部署  
- **相对上期的新变化**：首次收录。
- **核心贡献**：为 Humanoid 模型增加面部 rig、Armature 根节点导出、带面部动画的 VRM 导出和 Avatar SDK Move 支持。
- **Coding 接口**：[REST/OpenAPI Cloud API](https://api.avatarsdk.com/)、JS 集成和标准 3D/VRM 资产出口。
- **场景**：Unity/Godot/WebXR 虚拟角色、VTuber、虚拟试衣与品牌角色。
- **成熟度 / 证据**：正式产品；功能由官方发布说明确认，质量和生成成本未见第三方评测。
- **重要性 / 阅读优先级**：中高 / 可读。

### 10. Dream-Cubed：以可执行方块而非视频像素生成游戏世界

- **类型**：论文 / dataset / GitHub / 模型权重  
- **链接与日期**：[论文](https://arxiv.org/abs/2604.22847)、[官方代码与权重](https://github.com/SakanaAI/DreamCubed)；论文早于窗口，但 2026-12-09 作为 NeurIPS 2026 Spotlight 展示，故纳入。
- **主线**：Coding × 互动作品 / 世界模型  
- **相对上期的新变化**：首次收录；窗口内新增是会议重点展示，并非模型刚发布。
- **核心贡献**：直接在 Minecraft block token 上训练离散和连续扩散模型，支持 biome 条件生成、方块级 inpainting/outpainting；输出天然可编辑、可碰撞、可运行。
- **Coding 接口**：训练与推理脚本、JSON 配置、方块张量和 Minecraft 导入流程。
- **场景**：AI 辅助关卡设计、可编辑沙盒、程序化地图和生成式教育游戏。
- **成熟度 / 证据**：已开源研究项目；论文实测。人类创作数据为 CC BY-NC 4.0，且受 Minecraft EULA 和原作者授权限制。
- **重要性 / 阅读优先级**：中高 / 可读。

## 4. 数字人 / 虚拟形象能力进展

- **生成与驱动**：本周期缺少新的高质量 talking-head 基础论文。主要增量是 OmniHuman 2.0、Fabric H3 经 ComfyUI 节点进入可编排工作流。
- **3D/4D 表示**：MetaPerson 将生成资产推进到 facial rig、Armature 和 VRM 表情动画；这比只输出视频更适合实时角色，但尚未看到复杂毛发、服装碰撞或长时身份一致性的独立评测。
- **实时交互**：相对上期 Vidu S3，本期没有新的可核验低延迟指标。流式数字人仍需对中断、视线、手势和多轮状态分别验收，不能用 lip-sync demo 代替。
- **音视频与情感表达**：ComfyUI 降低了组合 TTS、头像和后期合成的门槛，但情感、语义手势与跨语言韵律仍依赖上游模型。
- **工程部署**：节点图适合离线批量生产；VRM/rig 适合 Unity、Web 与直播运行时。二者尚未自动组成低延迟双向对话系统，仍需 WebRTC、ASR、LLM、TTS、打断管理和状态机。
- **安全与身份治理**：本周期没有新的高质量水印或授权机制发布。生产系统仍应保存肖像授权、声音授权、生成记录和人工审核日志。

## 5. 世界模型进展

- **架构与训练**：WorldScape 3.0、GraphGit 共同强化“显式状态优先”；JanusWorld则探索生成器自身承担压缩记忆。二者不是互斥路线：结构状态适合规则与审计，神经记忆适合外观和不可完全符号化的信息。
- **可控与可玩生成**：WorldRehearsal表明，可先用 agent harness 改善控制和重访，不必等待重新训练大模型；Dream-Cubed证明结构化输出在编辑性上优于纯视频。
- **长时与物理一致性**：当前最可靠的方法仍是把物理、碰撞和对象状态交给确定性运行时；论文中的“无限时 rollout”不等于无限时无漂移。
- **空间表示**：Scene IR、scene graph commit、视频 DiT 记忆分别覆盖几何真值、事件历史和视觉历史。
- **机器人/仿真**：DejaWorld、Genius-Holo、MoBridge分别解决新身体适配、语义—预测—控制统一和跨身体动作迁移。
- **实时部署与评测**：只有 WorldScape 3.0 报告超过 30 FPS 的完整渲染链路，但仍缺公开硬件、并发、尾延迟和长时故障率的产品级披露。

## 6. Coding × 新型互动作品

### 链路一：持续可编辑的多人生成世界

**多模态输入 → agent 构建并修补 Scene IR → 权威物理服务器推进一次状态 → 多路神经渲染 → 多人生成式游戏/数字展览**

代码负责对象、碰撞、权限、事件和版本；模型负责场景构建建议与视觉风格；传统引擎负责物理真值。WorldScape 3.0 提供运行证据，但尚非公开产品。

### 链路二：冻结视频模型变成有记忆的互动电影

**用户指令 → agent 解析剧情与空间状态 → WorldRehearsal 维护记忆和参考图 → 视频模型生成下一段 → 状态抽取回写**

代码负责剧情图、角色关系、指令作用域和回滚；模型负责镜头与表演。适用于互动叙事、品牌体验和展览原型；当前为论文系统。

### 链路三：可审计的机器人数字员工

**摄像头观察 → GraphGit 写入 typed scene-graph commit → 世界模型预测下一变更 → VLA 执行 → 新观察验证 commit**

代码负责事件日志、因果作者、验收和异常恢复；模型负责理解与动作。真实机械臂已有论文验证，距离工业部署仍缺安全认证、异常覆盖与 SLA。

### 链路四：一套动作脚本驱动多种角色和机器人

**人手/源角色动作 → MoBridge 潜动作＋镜头分解 → 目标身体解码 → 角色表演或机器人示范数据**

代码负责动作时间线、骨骼映射和目标身体配置；模型负责跨身体重定向与视觉补全。可用于 NPC 动作复用、数字人表演和机器人合成数据；目前只是研究证据。

### 链路五：agent 自动搭建数字人内容流水线

**脚本/商品数据 → coding agent 生成 ComfyUI workflow → TTS＋Talking Avatar 节点 → 合成与质检 → 发布系统**

代码负责批量任务、成本上限、失败重试、字幕和审核；模型负责声音、表演和画面。ComfyUI 节点已可运行，但 partner API 成本、许可和稳定性需逐项确认。

### 链路六：结构化生成的可玩沙盒

**自然语言/局部方块 → Dream-Cubed 生成 block tensor → Minecraft/自研 voxel runtime 加载 → 玩家编辑和脚本事件**

代码和引擎完全掌握可玩性，模型只负责地图与结构提案，因此比像素视频更容易做碰撞、多人同步和存档。已有开源证据，但数据许可限制商业使用。

## 7. 工业应用与成熟度矩阵

| 场景 | 代表进展 | 所需技术栈与互动机制 | 当前成熟度 | 成本/延迟 | 主要阻碍 | 证据 |
|---|---|---|---|---|---|---|
| 游戏 | WorldScape 3.0、Dream-Cubed | Scene IR/voxel、物理、session server、神经渲染 | 可运行研究 demo | WorldScape 声称 >30 FPS；成本未披露 | 开源性、并发、长时漂移、版权 | [WorldScape](https://arxiv.org/abs/2612.15307)、[Dream-Cubed](https://github.com/SakanaAI/DreamCubed) |
| 影视/虚拟制作 | WorldRehearsal、MoBridge | 剧情状态机、视频模型、镜头轨迹、动作重定向 | 研究原型 | 未披露 | 可重复编辑、导演级控制、资产交付 | [WorldRehearsal](https://arxiv.org/abs/2612.13168) |
| 直播与电商 | ComfyUI Talking Avatar | TTS、头像节点、字幕、工作流队列 | 工具可用 | API 价格和端到端延迟未披露 | 肖像授权、并发、人工审核 | [ComfyUI v0.48.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0) |
| 品牌互动 | MetaPerson＋Web/Unity | REST API、VRM、WebRTC、LLM 状态机 | 正式产品组件 | 未披露 | 角色一致性、端到端对话体验 | [MetaPerson](https://docs.metaperson.avatarsdk.com/business-integration/release_notes/desktop/) |
| 教育培训 | 数字讲师＋WorldScape | talking avatar、可执行场景、评分规则 | 可做原型 | 未披露 | 教学正确性、学习数据治理 | 同上 |
| 企业数字员工 | ComfyUI/实时 avatar＋GraphGit 式日志 | ASR/LLM/TTS、事件系统、审计日志 | 单向内容成熟；实时服务仍早期 | 未披露 | 打断、幻觉、身份与权限 | [GraphGit](https://arxiv.org/abs/2612.13192) |
| 陪伴与社交 | JanusWorld 式记忆＋数字人 | 长期记忆、角色状态、实时音视频 | 研究原型 | 未披露 | 隐私、情感依赖、安全 | [JanusWorld](https://arxiv.org/abs/2612.13205) |
| 空间计算 | VRM＋Scene IR | WebXR/Unity、多人同步、空间锚点 | 组件级可用 | 未披露 | 端侧预算、眩晕与重定位 | [MetaPerson](https://docs.metaperson.avatarsdk.com/business-integration/release_notes/desktop/) |
| 机器人/仿真 | DejaWorld、Genius-Holo、GraphGit | VLA、后果预测、日志、控制器 | 真实机器人研究验证 | 未披露 | 安全边界、尾部失败、实时控制 | [DejaWorld](https://arxiv.org/abs/2612.15199)、[Genius-Holo](https://arxiv.org/abs/2612.15208) |

## 8. 可复现资源与开发者入口

| 资源 | 许可/要求 | 是否值得复现 | 最小验证路径 |
|---|---|---|---|
| [ComfyUI v0.48.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0) | ComfyUI 开源；partner 模型另受服务条款约束 | 是 | 导入最小 Talking Avatar workflow，测首帧时间、单分钟成本、lip-sync 和失败重试 |
| [MetaPerson Cloud API](https://api.avatarsdk.com/) | 商业 API；提供 OpenAPI/Swagger | 是 | 单照片生成头像，导出 VRM，检查 facial blendshape、骨骼和 Unity/Godot 导入 |
| [Dream-Cubed](https://github.com/SakanaAI/DreamCubed) | 代码与数据许可需分别核对；人类地图数据非商业 | 研究值得 | 直接运行预训练模型生成 32³ chunk，再导入 voxel viewer 检查连通性 |
| [WorldScape 3.0](https://arxiv.org/abs/2612.15307) | 未确认完整代码/权重 | 暂做架构复现 | 用简单 ECS/Three.js 场景实现版本化 Scene IR，再接现成视频模型做外观层 |
| [WorldRehearsal](https://arxiv.org/abs/2612.13168) | 未确认完整发布 | 高 | 用 JSON 世界状态、参考帧检索和现有 I2V 模型复现 3 次离开—返回测试 |
| [GraphGit](https://arxiv.org/abs/2612.13192) | 未确认完整代码 | 高 | 在仿真环境记录对象增删移动的 typed diff，并实现执行后自动验收 |
| [JanusWorld](https://arxiv.org/abs/2612.13205) | 未确认权重 | 中 | 先复现实验协议，对比关键帧、独立编码器和生成器内生记忆 |
| [Dream-Cubed 数据集说明](https://huggingface.co/datasets/dream-cubed/DreamCubedHuman/blob/main/README.md) | CC BY-NC 4.0，附 Minecraft EULA 和原作者限制 | 仅研究 | 先完成许可证清单，不直接进入商业训练集 |

## 9. 系统架构与技术趋势判断

明显升温的方向是：可版本化世界状态、事件溯源、模型外部 agent memory、动作语义统一和生成式渲染与传统物理分层。单纯增加视频上下文长度的重要性相对下降，因为它不能提供可验证的对象状态、因果作者或回滚能力。

正在形成的主流架构是：

`用户/agent 输入 → 指令编译与权限检查 → Scene IR/ECS/事件日志 → 物理与规则引擎 → 生成式渲染或数字人表演 → 感知回写与验收`

其中代码负责确定性、持久化、权限、商业规则和可观测性；模型负责语义理解、资产提案、动作或视觉合成；引擎负责低延迟物理和多人一致性。

未解决的问题包括：长时神经外观漂移、可重复导演控制、端到端 P95/P99 延迟、多人生成成本、在线安全审核、肖像与训练数据许可，以及生成画面与权威状态不一致时的纠错闭环。

需要降级看待的宣传包括：没有公开硬件与并发条件的“实时”、只有精选视频的“无限世界”、把短期 demo 称为工业部署，以及将高画质等同于动作遵循或物理正确。当前证据更支持混合系统，而非完全由视频模型接管世界状态。

## 10. 论文精读候选

1. **[WorldScape 3.0](https://arxiv.org/abs/2612.15307)**  
   值得读：当前最完整的“代码世界＋神经渲染”系统蓝图。重点阅读 Scene IR、实时因果渲染、多 agent authoritative simulation。复现风险：资产库、训练数据和完整 runtime 未公开。

2. **[WorldRehearsal](https://arxiv.org/abs/2612.13168)**  
   值得读：验证外部 agent 系统能否低成本增强现有视频模型。重点阅读状态表示、reference 编排和五种 backbone 的消融。风险：依赖自动评测，实际交互延迟需另测。

3. **[GraphGit](https://arxiv.org/abs/2612.13192)**  
   值得读：将软件工程的版本控制、typed diff 和验收机制迁移到机器人世界模型。重点阅读 commit schema、因果作者和真实机械臂实验。风险：场景图感知误差可能污染整个历史。

4. **[DejaWorld](https://arxiv.org/abs/2612.15199)**  
   值得读：把机器人适配从重新训练转为部署时的 in-context dynamics grounding。重点阅读检索策略、未见配置适配和候选动作预览实验。风险：经验库规模与在线检索延迟未充分产品化。

5. **[JanusWorld](https://arxiv.org/abs/2612.13205)**  
   值得读：生成器兼任记忆编码器的简洁设计。重点阅读两阶段训练、最后一步去噪写记忆和重访评测。风险：是否能迁移到不同 backbone、多人状态和结构化规则仍未知。

## 11. 下周跟踪与可行动建议

### 继续跟踪

1. WorldScape 3.0 是否发布代码、权重、Scene IR schema 和明确硬件配置。
2. ComfyUI Talking Avatar 节点的实际首帧延迟、分钟成本、失败率和数据上传范围。
3. MetaPerson VRM 的标准 blendshape、Unity/Godot 兼容性及商业授权范围。
4. WorldRehearsal 是否公开状态格式和多 backbone adapter。
5. GraphGit 在感知错误、并发人机操作和日志回滚下是否仍可靠。
6. JanusWorld 的记忆容量、长期覆盖和随机访问能力。
7. DejaWorld 随经验增长时的检索成本、隐私与错误示例污染。
8. “>30 FPS”世界模型在多人并发下的 P95 延迟和单位会话 GPU 成本。

### 本周可动手验证的小实验

1. **Scene IR＋生成渲染最小原型**  
   目标：验证世界状态与画面外观解耦。组件：Three.js/ECS、JSON Patch、物理引擎、任一 I2V API。难点：镜头与几何条件对齐。成功判据：修改门的状态后，碰撞、存档和生成画面连续三轮保持一致。

2. **Talking-avatar 工作流回归测试**  
   目标：评估 ComfyUI 新节点能否进入批量生产。组件：ComfyUI v0.48、OmniHuman 2.0/Fabric H3、TTS、自动字幕。难点：API 费用与非确定性。成功判据：20 条脚本成功率超过 95%，并记录首帧时间、总耗时、成本、lip-sync 和身份漂移。

3. **GraphGit 式互动状态日志**  
   目标：验证 typed diff 是否比自然语言摘要更适合长时 agent。组件：简单 Unity/Godot 房间、scene graph、事件日志、LLM planner。难点：把观察映射成稳定对象 ID。成功判据：在物体被遮挡或由第二玩家移动后，agent 仍能正确回答位置和因果作者。

4. **生成式世界重访测试**  
   目标：比较关键帧、结构化状态和模型记忆三种方案。组件：同一 I2V/world model、固定相机轨迹、LPIPS 与人工评分。难点：保证输入条件公平。成功判据：完成 10 次离开—返回循环，量化身份、布局和局部物体状态的累计漂移。
