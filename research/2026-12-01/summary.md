# 数字人、世界模型与互动作品研究日报：2026-12-01

检索窗口：2026-11-25 至 2026-12-01。日期以官方页面、arXiv 首次提交时间或代码仓库实际发布记录为准；已对照 11 月 27—30 日日报去重。

## 1. 本日摘要

本日最重要的新变化是 Mundo 在 11 月 30 日正式放出推理代码与权重：世界状态不再只藏在视频 latent 中，而是成为可由 Codex、Claude Code 或人工编辑的场景程序，再经 MuJoCo 执行、代理帧约束和视频模型渲染。这是本周期“代码编排持续运行的生成世界”最完整的公开实现。

Apollo World 将类似的分层架构推进到自动驾驶：多主体 agent 负责交通演化，布局或 Gaussian 重建保存空间约束，生成模型联合输出因果一致的多视角相机和 LiDAR；官方已展示十分钟以上的闭环虚拟行程，但尚未开放代码。

COMPASS 则给出另一种实时架构：VLM 在执行前把意图编译成有状态的 task field，运行时不再查询 VLM，而由该字段约束高频动作策略。它说明复杂 agent 推理可以离线编译，高频闭环留给确定性运行时和专用策略。

数字人方向没有新的 talking-head 或原生音视频基座。高质量增量主要来自工程表示：UniFoS 在无标定双目条件下实现 2K 上半身 Gaussian 新视角渲染，作者报告 15 FPS；有标定时为 30 FPS。Ojin 被纳入 Pipecat 视频服务文档，则提供了更直接的产品化链路：TTS 音频流可作为实时头像服务的输入。

4EVER、Jojo4D 等工作继续修补 4D 内容进入 XR 和虚拟制作时的闪烁、标定与几何漂移问题；但其代码尚未发布。安全侧，DeepFake-MIX 用超过 5 万个真实网络视频和 26 类伪造方法显示，实验室检测高分不能外推到社交平台内容。

总体上，本周期的主线已从“让模型生成更漂亮的片段”转向“让代码持有状态、物理、记忆和验收，让模型承担难以手写的视觉表现”。证据仍以论文实测、官方 demo 和开源研究代码为主；除自动驾驶内部系统外，尚无新增规模化客户部署、并发成本或生产 SLA 证据。

## 2. 今日变化雷达

| 主线 | 新增强度 | 最重要信号 | 成熟度变化 | 相对上期变化 |
|---|---:|---|---|---|
| 数字人 / 虚拟形象 | 中 | UniFoS 将无标定双目人体 Gaussian 推至 2K、15 FPS；Ojin 接入 Pipecat | 从论文渲染与单点 API 向 RTC/agent 管线靠近 | 上期侧重 LuxAvatar、BASE；今日新增实时空间显示与开源语音 agent 接口 |
| 世界模型 | 高 | Mundo 开源“场景程序＋MuJoCo＋视频渲染”；Apollo World 展示多主体闭环驾驶世界 | Mundo 已可运行；Apollo World 为内部系统/demo | 相对上期 LongLive、ShowNow 的记忆与低延迟，进一步补齐可执行状态与产业闭环 |
| Coding × 互动作品 | 高 | coding agent 开始生成世界程序、task field 和可回滚编辑图 | Mundo 可复现；COMPASS 论文页面虽给出代码链接，但当前链接不可用 | 代码从外围调用层进入状态、物理和控制接口 |
| 安全治理 | 中低 | DeepFake-MIX 揭示现有检测器的真实网络域差距 | 新增 benchmark 证据，未形成身份授权闭环 | 比上期“暂无新增”更具体，但仍只解决检测评测 |
| 产业部署 | 中 | Apollo World 已与实际自动驾驶栈闭环，Ojin/Pipecat 可直接接入 voice agent | 内部正式系统＋开发者组件；外部规模数据缺失 | 首次出现较强的生产系统信号，但 API、成本和客户证据仍不足 |

## 3. 最值得关注的 11 个进展

### 1. Mundo：可由 coding agent 编辑和执行的世界模型

- **类型 / 日期 / 主线：**论文、GitHub、权重、demo；论文 2026-11-27，代码与权重 2026-11-30；世界模型、Coding。
- **链接：**[论文](https://arxiv.org/abs/2611.37932)、[项目页](https://mundo-world-model.github.io/)、[GitHub](https://github.com/Luo-Yihang/Mundo)。
- **相对上期：**此前未报道；11 月 30 日新增推理代码和权重是实质性变化。
- **贡献：**VLM/coding agent 从图像恢复对象、空间和物理属性，生成可执行场景程序；MuJoCo 推进状态，代理视频约束 MiniMax-H3 渲染。
- **Coding 接口：**Python CLI、`scene.json`、相机轨迹、上下文图、Codex/Claude Code backend，以及交互、导航示例。仓库为 Apache-2.0，但依赖模型各自适用独立许可证。
- **场景：**可编辑数字孪生、机器人 real-to-sim、互动电影布景、物理教学和品牌空间。
- **成熟度 / 证据：**已开源研究系统；官方代码＋论文实测。默认渲染使用 8 GPU，离消费级实时尚远。**重要性：高；必读。**

### 2. Apollo World：多主体 agent 驱动的闭环驾驶世界

- **类型 / 日期 / 主线：**论文、产品研究系统、demo；2026-11-26；世界模型、工业应用。
- **链接：**[论文](https://arxiv.org/abs/2611.36445)、[Apollo Go 官方项目页](https://www.apollogo.com/pages/technology/en/index.html)。
- **相对上期：**新增技术报告；早期宣传已存在，本次纳入原因是架构、训练与评测材料首次集中公开。
- **贡献：**交通参与者作为目标驱动 agent 响应自车和其他主体；生成器根据布局或 Gaussian 渲染联合生成多视角相机与 LiDAR。官方展示从短场景到十分钟以上虚拟行程。
- **Coding 接口：**接口是生产自动驾驶栈的感知—规划—控制闭环，而非公众 SDK。
- **场景：**危险场景回归、新城市验证、强化学习与合成传感器数据。
- **成熟度 / 证据：**内部正式研究系统、官方 demo；无代码、API、成本或第三方复现。**高；必读。**

### 3. COMPASS：把 agent 推理编译成实时 task field

- **类型 / 日期 / 主线：**论文、机器人 demo、部署工具；2026-11-27；Coding × 实时控制。
- **链接：**[论文](https://arxiv.org/abs/2611.37941)、[项目页](https://compass-field.github.io/)。
- **相对上期：**新增。
- **贡献：**VLM 仅在执行前生成带阶段和记忆的 potential field；运行时用该字段接受、修正或拒绝策略动作块，在接触区域仍把控制权交回运动策略。作者在四项双臂任务上报告平均成功率由 6.7% 升至 76.7%。
- **Coding 接口：**task-field 编译、动作块评分、证据触发状态迁移；项目页还介绍 ZMQ 控制器部署套件。
- **成熟度 / 证据：**500 余次真机实验；项目页的两个 GitHub 链接当前返回 404，故不能标为已开源。**高；必读。**

### 4. UniFoS：无标定双目人体的 2K 实时 Gaussian 渲染

- **类型 / 日期 / 主线：**论文、实时 demo；2026-11-27；数字人、空间计算。
- **链接：**[论文](https://arxiv.org/abs/2611.37087)、[项目页](https://shunyuanzheng.github.io/UniFoS)。
- **相对上期：**新增。
- **贡献：**冻结 3D 基础模型提供粗几何，再用双目约束细化深度和自校正相机，最终回归 pixel-aligned Gaussian。作者报告 2K 下有标定 30 FPS、无标定 15 FPS。
- **Coding 接口：**输入双目图和可选相机参数，输出可实时渲染的 Gaussian；适合接入沉浸式显示或 WebRTC。
- **成熟度 / 证据：**可运行 demo、论文实测；代码标注 coming soon。仅验证上半身，非语音表演系统。**高；必读。**

### 5. CoDance：把物理推理器和视频生成器放入同一 RL 回路

- **类型 / 日期 / 主线：**论文；2026-11-27；世界模型、物理基础设施。
- **链接：**[论文](https://arxiv.org/abs/2611.36916)。
- **相对上期：**新增。
- **贡献：**以共享物理反馈联合更新 VLM reasoner 与 flow 视频生成器。作者报告 Physics-IQ Verified IQ-Score 48.3、RBench 67.9；冻结视频模型后，在两个 WorldArena 任务上的闭环规划成功率为 41.5%。
- **Coding 接口：**可作为“物理计划 → 视频后果 → 任务评分”的服务，但未提供公开实现。
- **成熟度 / 证据：**论文实测；尚不能证明开放环境的长期物理可靠性。**高；必读。**

### 6. VideoBanana：用 checkpoint 树处理多轮视频编辑

- **类型 / 日期 / 主线：**论文、benchmark、agent；2026-11-26；Coding × 创作工具。
- **链接：**[论文](https://arxiv.org/abs/2611.35928)。
- **相对上期：**新增。
- **贡献：**agent 将对话目标拆成原子意图，在 verifier 评分的 checkpoint 树中选择入口；撤销变成回退，而非再次生成。作者报告最终轮编辑准确率由 50.6 提升至 85.3。
- **Coding 接口：**会话状态、checkpoint DAG、编辑器 adapter 和 verifier，可嵌入剪辑软件或创作 agent。
- **成熟度 / 证据：**论文原型；代码和 ChatVE-Bench 尚未实际交付。**中高；可读。**

### 7. 4EVER：减少 4D Gaussian 的闪烁与弹跳

- **类型 / 日期 / 主线：**论文、WebGL demo 设计；2026-11-27；数字人/虚拟制作基础设施。
- **链接：**[论文](https://arxiv.org/abs/2611.37956)、[项目页](https://fhahlbohm.github.io/4ever/)。
- **相对上期：**新增。
- **贡献：**用具有软边缘和时空抗锯齿的 4D ellipsoid 表示动态内容，仅对每像素最近的 primitives 做精确积分。作者报告相对既有方法平均 MSE 降低超过 10%。
- **Coding 接口：**目标包括移动端 WebGL viewer，但代码与 viewer 均为 coming soon。
- **成熟度 / 证据：**论文和项目页；尚不可复现。**中高；可读。**

### 8. GraphSteer：用场景图控制多对象视频关系

- **类型 / 日期 / 主线：**论文、benchmark、demo；2026-11-27；可控视频基础设施。
- **链接：**[论文](https://arxiv.org/abs/2611.37241)、[项目页](https://lilf4p.github.io/graphsteer/)。
- **相对上期：**新增。
- **贡献：**LLM 将提示词解析成对象—关系图，GNN 从视频 DiT 的 cross-attention 评分每条边，并在前 8 个去噪步骤修正 latent。CogVideoX-5B 多关系 per-edge accuracy 由 0.225 提至 0.392。
- **Coding 接口：**结构化 scene graph 可由剧情系统、关卡编辑器或 agent 自动生成。
- **成熟度 / 证据：**可运行 demo，代码即将发布；全关系同时满足率仍只有 0.150。**中高；可读。**

### 9. DeepFake-MIX：真实网络内容暴露检测器域差距

- **类型 / 日期 / 主线：**dataset、benchmark；2026-11-26；数字人安全。
- **链接：**[论文](https://arxiv.org/abs/2611.35896)。
- **相对上期：**新增，补上此前缺失的身份安全评测。
- **贡献：**收集超过 5 万段社交平台视频、覆盖 26 类 AIGC 伪造及原生压缩、遮挡、光照和头部运动干扰。论文显示，在 FF++ 上接近满分的检测器在真实集合上明显下降。
- **Coding 接口：**适合作为上传审核、模型发布和压缩链路的 CI 回归集。
- **成熟度 / 证据：**论文 benchmark；公开数据下载入口未可靠确认。**高；必读。**

### 10. Ojin × Pipecat：实时 voice agent 增加视频头像服务

- **类型 / 日期 / 主线：**SDK 集成、产品；2026-11-26 宣布纳入 Pipecat 视频服务；数字人、Coding。
- **链接：**[Ojin 官方说明](https://ojin.ai/insights/ojin-pipecat-a-lip-synced-face-for-your-voice-agent)、[Pipecat 文档索引](https://github.com/pipecat-ai/docs/blob/main/llms.txt)、[PyPI](https://pypi.org/project/pipecat-ojin/)。
- **相对上期：**新增官方生态集成；底层 `pipecat-ojin` 0.1.6 实际发布于 10 月 1 日，不能误写为本周新 SDK。
- **贡献：**在 `STT → LLM → TTS` 后插入 `OjinVideoService`，头像以独立 RTC 参与者发布视频，减少 bot 服务器的视频转发。
- **成熟度 / 证据：**正式开发者组件；BSD-2-Clause。端到端延迟、并发和价格未披露。**中高；可读。**

### 11. Parvulus：训练时学习世界动态，推理时移除生成解码器

- **类型 / 日期 / 主线：**论文、world-action policy；2026-11-27；机器人运行时。
- **链接：**[论文](https://arxiv.org/abs/2611.37870)。
- **相对上期：**新增。
- **贡献：**训练时用空间几何和动态生成解码器约束表征，部署时完全移除解码器。9.9M 参数策略在 LIBERO 上由作者报告 90%—92% 成功率、超过 100 Hz、延迟低于 10 ms。
- **Coding 接口：**适合作为高频控制服务；世界预测仅作为训练监督，不进入线上延迟路径。
- **成熟度 / 证据：**workshop 论文实测；代码、硬件和真实机器人结果未披露。**中高；可读。**

## 4. 数字人 / 虚拟形象能力进展

- **生成与驱动：**本周期没有新的高质量 talking-head、lip-sync、全身语音驱动或原生音视频模型。Ojin 的新增是运行时集成，不是生成模型突破。
- **3D/4D 表示：**UniFoS 将 3D foundation prior、显式双目约束和 Gaussian renderer 分层；4EVER改进动态体视频的时空采样。趋势是用显式几何保证视角一致性，用神经表示保持外观。
- **实时交互：**UniFoS 已给出 2K、15/30 FPS 的作者测试；Ojin 可通过 Pipecat 和 RTC 接入对话 agent。两者都未披露包含 ASR、LLM、TTS、头像和网络在内的端到端 P95。
- **音视频与情感：**本周期暂无高质量模型增量。Ojin 官方称表情可随声音情绪变化，但缺少独立评测。
- **工程部署：**最可落地的架构仍是“业务 agent/工具调用 → TTS 音频总线 → avatar service → RTC”；空间显示则为“双目捕获 → Gaussian 重建 → 客户端渲染”。
- **安全治理：**DeepFake-MIX 改善了检测评测，却不处理人物授权、撤销、训练数据来源和 C2PA 溯源。商业数字人仍需独立的身份授权账本。

## 5. 世界模型进展

- **架构与训练：**Mundo 和 Apollo World 都把世界演化与视觉生成分离；CoDance则尝试用共享奖励联合训练推理器和生成器。
- **可控/可玩生成：**Mundo 的对象、质量、摩擦、动作和相机均可代码编辑；GraphSteer提供对象关系控制，但尚不维护长期状态。
- **长时与物理一致性：**Mundo 用 MuJoCo 保存接触真值；Apollo World 用 agent state 保存交通状态。生成器不再是唯一事实来源。
- **空间表示：**scene program、layout、Gaussian reconstruction、轨迹和传感器 ray embedding 正成为跨模块接口。
- **机器人/游戏/仿真：**Apollo World 面向自动驾驶闭环；COMPASS 和 Parvulus 面向真机控制；Mundo可作为通用 real-to-sim 世界构建器。
- **实时部署：**当前形成两条路线：提前编译低频 agent 推理（COMPASS），或将世界生成仅留在训练阶段（Parvulus）。完整神经视频渲染仍昂贵。
- **评测：**除画质外，应同时检查状态—画面一致性、任务成功率、输入延迟、传感器一致性、回滚能力和代码可重放性。

## 6. Coding × 新型互动作品

### 链路一：可编程的生成式物理世界

`图像/视频 → Codex或Claude Code重建场景程序 → MuJoCo推进状态 → proxy video → Mundo写实渲染 → Web/引擎交互`

代码负责对象 ID、质量、摩擦、时间线、摄像机和胜负规则；模拟器负责物理真值；模型负责外观补全。Mundo 已有开源证据，主要瓶颈是多 GPU 成本与代理几何误差。

### 链路二：闭环自动驾驶数字孪生

`地图/驾驶记录 → 交通agent生成主体状态 → camera+LiDAR生成器 → 生产自动驾驶栈 → 转向/制动动作回写`

agent 负责其他交通参与者，传统栈负责自车决策，生成模型负责传感器观测。Apollo World 有官方闭环 demo，但尚无外部可复现证据。

### 链路三：可替换大脑的实时数字员工

`麦克风 → STT → LLM/function calling → TTS → OjinVideoService → RTC参与者`

代码负责权限、业务工具、打断和会话状态；头像服务只消费音频并输出表演。这条链路已有正式 SDK 入口，适合客服、讲师和直播助理；并发价格与延迟仍待压测。

### 链路四：多轮可撤销的互动影像创作

`自然语言修改 → VideoBanana意图图/checkpoint树 → 单轮编辑器 → verifier → 回退或提交`

代码持有编辑历史、依赖和撤销语义，生成模型执行局部视觉变化。现有证据是 benchmark，尚未成为可用剪辑插件。

### 链路五：编译后运行的机器人角色

`自然语言任务 → VLM编译task field → 高频策略提出动作块 → 字段验收/修正 → 物理证据更新阶段`

这能用于机器人表演、实体互动展览或数字孪生中的 NPC。COMPASS 真机证据较强，但公开代码链接当前不可用。

### 链路六：关系可验证的生成镜头

`剧情/关卡状态 → scene graph → GraphSteer约束视频扩散 → 关系检查 → 镜头输出`

剧情代码负责角色和物体关系，生成器负责画面。适合互动电影和教育动画，但当前“所有关系同时满足”仍只有 15%，必须保留验证与重试。

## 7. 工业应用与成熟度矩阵

| 场景 | 代表进展 / 技术栈 | 互动机制 | 当前成熟度 | 成本/延迟 | 主要阻碍 | 证据 |
|---|---|---|---|---|---|---|
| 游戏 | Mundo＋状态机＋MuJoCo＋视频渲染 | 对象和物理参数可代码修改 | 开源研究系统 | 默认 8 GPU；延迟未披露 | 生成成本、规则稳定性 | [Mundo](https://github.com/Luo-Yihang/Mundo) |
| 影视/虚拟制作 | 4EVER、VideoBanana、GraphSteer | 自由视角、关系控制、多轮撤销 | demo/论文 | 未披露 | 闪烁、关系失败、插件缺失 | [4EVER](https://arxiv.org/abs/2611.37956) |
| 直播与电商 | Pipecat＋Ojin＋RTC | 实时语音驱动头像 | 正式开发者组件 | 未披露 | 并发、口型延迟、肖像授权 | [Pipecat 索引](https://github.com/pipecat-ai/docs/blob/main/llms.txt) |
| 品牌互动 | Mundo＋脚本事件＋生成渲染 | 用户改变物体、材质和镜头 | 研究原型 | 多 GPU | 审核与会话成本 | [项目页](https://mundo-world-model.github.io/) |
| 教育培训 | Mundo/GraphSteer＋规则评分 | 修改物理条件或空间关系 | 原型 | 未披露 | 物理准确性、答案验收 | [GraphSteer](https://lilf4p.github.io/graphsteer/) |
| 企业数字员工 | Pipecat＋业务 API＋Ojin | 工具调用后由头像反馈 | 组件可用 | 未披露 | 权限、审计、SLA | [Ojin](https://ojin.ai/insights/ojin-pipecat-a-lip-synced-face-for-your-voice-agent) |
| 陪伴与社交 | RTC avatar＋长期记忆＋安全策略 | 可打断对话和视觉反馈 | 组件级原型 | 未披露 | 隐私、依赖与身份滥用 | [Pipecat](https://github.com/pipecat-ai/docs/blob/main/llms.txt) |
| 空间计算 | UniFoS/4EVER＋WebGL | 自由视角人体与体视频 | 实时 demo | 2K 15/30 FPS；硬件未完整披露 | 捕获设备、客户端带宽 | [UniFoS](https://arxiv.org/abs/2611.37087) |
| 机器人/仿真 | Mundo、COMPASS、Parvulus | 程序仿真、task field、动作策略 | 开源原型/真机论文 | Parvulus 作者称 <10 ms | 代码交付、安全认证、跨机型泛化 | [COMPASS](https://compass-field.github.io/) |
| 自动驾驶 | Apollo World＋生产自动驾驶栈 | 交通 agent 与自车闭环 | 内部正式研究系统 | 未披露 | 传感器保真、安全覆盖率 | [官方项目页](https://www.apollogo.com/pages/technology/en/index.html) |

## 8. 可复现资源与开发者入口

| 资源 | 状态与许可证 | 硬件/成本 | 是否值得复现 | 最小验证路径 |
|---|---|---|---:|---|
| [Mundo](https://github.com/Luo-Yihang/Mundo) | 11 月 30 日发布推理代码与权重；Apache-2.0，依赖模型另行授权 | 默认 8 GPU | 强烈建议 | 先运行 office 示例，再修改一个对象的质量、轨迹和相机，检查 proxy 与最终视频是否一致 |
| [Ojin for Pipecat](https://pypi.org/project/pipecat-ojin/) | 0.1.6；BSD-2-Clause；本周新增官方生态说明 | 云端服务，价格未披露 | 建议 | 在现有 Pipecat voice bot 的 TTS 后插入 `OjinVideoService`，测首帧、打断恢复和音画漂移 |
| [COMPASS](https://compass-field.github.io/) | 项目页给出 Code/RPS 链接，但当前 404 | 真机平台 | 等待仓库修复 | 先复刻二维 potential field，测试接受、拒绝和修正动作块 |
| [GraphSteer](https://lilf4p.github.io/graphsteer/) | 代码 coming soon | CogVideoX/Wan/Hunyuan 级 GPU | 发布后值得 | 用三对象两关系 prompt 复测 per-edge 与 all-relations 指标 |
| [UniFoS](https://shunyuanzheng.github.io/UniFoS) | 代码 coming soon | 双目输入和高端 GPU | 跟踪 | 测无标定条件下的头发、手部遮挡和快速转身 |
| [4EVER](https://fhahlbohm.github.io/4ever/) | Code/Viewer coming soon | 未披露 | 跟踪 | 对快速运动人体比较 4DGS 与 4EVER 的闪烁和边缘误差 |
| [VideoBanana](https://arxiv.org/abs/2611.35928) | 代码与 ChatVE-Bench 承诺发布 | 取决于编辑器后端 | 发布后值得 | 设计“改色→加物→撤销改色→重做”的五轮测试 |
| [DeepFake-MIX](https://arxiv.org/abs/2611.35896) | 数据入口待核验 | 评测成本可控 | 值得跟踪 | 在社交平台重编码、遮挡和侧脸子集上复测现有检测器 |
| [Apollo World](https://arxiv.org/abs/2611.36445) | 无代码/API | 未披露 | 仅跟踪 | 关注是否公开闭环 benchmark、传感器一致性指标和日志回放工具 |

## 9. 系统架构与技术趋势判断

1. **明显升温：可执行世界状态。** 场景程序、agent state、task field 和 checkpoint graph 正取代纯 prompt，成为可查询、回滚和测试的控制平面。
2. **明显升温：推理编译。** COMPASS 表明低频 VLM 推理可以在执行前编译，高频运行时只处理数值字段和动作策略；Parvulus进一步把生成解码器限制在训练阶段。
3. **主流架构趋于分层：**

   `用户/业务事件 → coding agent → 显式状态或程序 → 物理/规则运行时 → 生成模型渲染 → verifier与安全检查 → RTC/引擎输出`

4. **数字人双路线继续分化：**Ojin 类视频头像更适合快速接入业务；UniFoS/4EVER 类空间表示更适合 XR、自由视角和虚拟制作。
5. **未解决问题：**开放世界几何恢复、柔体和接触物理、长时身份与对象持久性、端到端 P95、单会话成本、并发、可观测性和失败回滚。
6. **安全仍落后于生成：**DeepFake-MIX证明检测器存在真实域差距；身份授权、撤销和水印并未因检测 benchmark 而解决。
7. **需降级看待：**只展示精选视频、不公开输入、状态轨迹、失败率和延迟的“世界模型”仍更接近视觉渲染 demo。Apollo World 的产业背景很强，但在外部复现前不应视为通用平台；GraphSteer 的全关系成功率也表明结构化控制远未解决。

## 10. 论文精读候选

1. **[Mundo](https://arxiv.org/abs/2611.37932)**  
   值得读：本周期代码、物理模拟与视频模型结合最完整。重点看 scene program、agent reconstruction、proxy-conditioned renderer 和失败案例。与 SimPWM 的差异是同时覆盖环境重建、相机探索和可编辑交互。复现风险主要是 8 GPU、MiniMax-H3 依赖和多模型许可证。

2. **[Apollo World](https://arxiv.org/abs/2611.36445)**  
   值得读：少见的多主体状态、相机和 LiDAR 联合闭环系统。重点看 Agent Dynamics、Agent Generation、跨传感器 attention 和 trip-level evaluation。风险是数据与系统均未开放，难以验证规模化指标。

3. **[COMPASS](https://arxiv.org/abs/2611.37941)**  
   值得读：提供“agent 推理如何进入高频运行时”的清晰接口。重点看 task field 编译、chunk admissibility、状态迁移和实机消融。风险是代码链接当前不可用，且依赖已有高质量接触策略。

4. **[CoDance](https://arxiv.org/abs/2611.36916)**  
   值得读：把物理 reasoner 与视频 generator 联合优化，而非只用 prompt 或后验过滤。重点看 coupled policy optimization、physics feedback 和 WorldArena 规划实验。风险是代码缺失、任务规模较小。

5. **[UniFoS](https://arxiv.org/abs/2611.37087)**  
   值得读：3D foundation prior 与显式几何约束的工程组合较务实。重点看相机自校正、深度细化和高分辨率 Gaussian head。风险是当前只展示上半身双目场景，代码未发布。

## 11. 下周跟踪与可行动建议

### 需要继续追踪

1. Mundo 是否提供低 GPU 配置、真实吞吐、显存和端到端交互延迟。
2. Mundo 的 coding agent 在复杂场景中生成错误质量、碰撞体或拓扑时，如何自动验收和回滚。
3. Apollo World 是否公开代码、闭环 benchmark、事故场景覆盖率及相机—LiDAR一致性指标。
4. COMPASS 与 Robot Policy Suite 的 GitHub 链接何时恢复，许可证如何。
5. UniFoS、4EVER、GraphSteer、VideoBanana 是否按承诺交付代码和评测集。
6. Pipecat/Ojin 在抢话、网络抖动、TTS 取消和多并发下的音画同步表现。
7. DeepFake-MIX 是否提供合法可下载的数据、来源许可和生成器级拆分。
8. “场景程序＋神经渲染”能否建立统一的状态—画面一致性测试，而不只比较感知画质。

### 本周可动手的小实验

**实验一：Mundo 可执行世界一致性测试**

- 目标：验证代码状态是否真正控制最终视频。
- 组件：Mundo、MuJoCo、office/domino 示例。
- 难点：GPU 资源、视频模型偶发忽略 proxy。
- 成功判据：连续修改质量、摩擦和碰撞时刻后，模拟轨迹与视频中的接触顺序在至少 8/10 次运行中一致。

**实验二：实时数字员工全链路压测**

- 目标：测量 voice agent 加头像后的真实交互成本。
- 组件：Pipecat、任一 STT/LLM/TTS、Ojin、WebRTC。
- 难点：取消旧 TTS、头像恢复空闲动作、音画时钟同步。
- 成功判据：首句视频 P95 小于 1.5 秒，打断后 500 ms 内停止旧表演，连续 20 轮无明显音画漂移。

**实验三：编译式运行时原型**

- 目标：验证“LLM 低频编译、确定性高频执行”能否用于互动 NPC 或机器人。
- 组件：LLM、二维 potential field、简单 Godot/Unity 或 MuJoCo 场景。
- 难点：把语言目标编译成可验证数值约束。
- 成功判据：运行时零 LLM 调用，NPC 能避开两个禁区、完成三阶段任务，并可通过事件日志重放。

**实验四：多对象关系生成的 verifier 回路**

- 目标：评估 GraphSteer 类结构化控制是否足以支持互动叙事镜头。
- 组件：现有视频模型、LLM scene graph、VLM 或检测器 verifier。
- 难点：遮挡、对象消失和关系在时间上的变化。
- 成功判据：三对象、两空间关系的最终镜头通过率达到 70%；失败样本可由自动重试显著改善，而非人工挑选。
