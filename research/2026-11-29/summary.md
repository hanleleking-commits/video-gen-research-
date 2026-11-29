# 数字人、世界模型与互动作品研究日报：2026-11-29

检索窗口：2026-11-23 至 2026-11-29。

## 1. 本日摘要

本周期最重要的变化，是“生成模型持续运行”所需的记忆、编译、低延迟编码和可执行验收层开始同时出现。Agentic LongLive 用异步 LLM agent 维护人物、物体和场景记忆，并把记忆图像预填进视频模型的 attention sink；作者报告在 14 分钟故事中维持身份与场景状态，同时以 34.3 FPS 运行，但硬件需求达到 6—11 张 B200，说明技术可行性已出现，商业成本仍很高。[论文](https://arxiv.org/abs/2611.34907)｜[代码](https://github.com/NVlabs/LongLive)

Coding 侧出现两项强信号：Real2SimLab 把 coding agent 输出的 Blender、MuJoCo 等模拟程序冻结、离线重跑并用原 benchmark 评分；“Solve Vision with Code”则显示，在具有符号真值的视觉任务上，代码生成的可验证视频明显优于直接视频生成。二者共同说明：现阶段需要规则精确、可复现的视觉世界，程序合成往往比让视频模型隐式“想明白”更可靠。

数字人方向的新进展集中于可编辑表示和运行时：LuxAvatar 将单图身份重建为 FLAME 可驱动的 3D Gaussian 代理，再用两步因果视频 shader 完成实时动画与重光照；MEMO 则从同步多机位视频恢复每帧可导出的动态 mesh。这比只输出最终视频更接近 Unity、Unreal、Blender 和虚拟制作资产管线。

世界模型方面，Dianjing 只训练 MiniMax-H3 的 0.34% 参数、使用约 65 小时机器人视频，即把强视频先验适配为 action-conditioned world model；HOG-WAM 则证明结构化梯度预测可提高机器人策略对传感器噪声的鲁棒性。与此同时，LiveVAE 把视频 VAE 的编码和解码都改成固定窗口的因果流式计算，作者报告最高 13.4 倍端到端加速，但代码和权重尚未真正交付。

相对 11 月 28 日日报，本日增量从 ShowNow、WorldInteract、SimPWM 所代表的“低延迟交互与显式物理接口”，进一步推进到“异步长期记忆、能力编译器、程序化 real-to-sim 和流式 VAE”。截至本次检索，新增证据仍主要是论文、作者代码和项目演示；没有发现新的正式商业 API、客户试点或规模化部署证据。

## 2. 今日变化雷达

| 主线 | 新增强度 | 最重要信号 | 成熟度变化 | 相对上期变化 |
|---|---|---|---|---|
| 数字人 / 虚拟形象 | 中高 | LuxAvatar 将单图头像、3D 控制和实时重光照合并；MEMO 输出逐帧 mesh | 从视频演示推进到可导出几何与流式 shader；LuxAvatar 尚未开源 | 上期侧重分层 mesh 和语音表演，本期增加实时光照与动态场景 mesh |
| 世界模型 | 高 | Agentic LongLive 增加异步实体记忆；Dianjing 以极少可训练参数完成物理动作适配 | 出现可运行的长期记忆系统和统一 real-to-sim 验收平台 | 从输入响应和物理接口转向持久状态、鲁棒性与可验证执行 |
| Coding × 互动作品 | 高 | Real2SimLab 统一执行 agent 生成的模拟程序；NeurCo 将视频模型能力编译为执行策略 | coding agent 从内容生产工具变成世界状态、模拟和测试基础设施 | 新增程序优于像素推理的量化证据，以及可复现 benchmark harness |

## 3. 最值得关注的 12 个进展

### 1. Agentic LongLive：视频生成器与记忆 agent 异步并行

- **类型 / 主线：** 论文、GitHub、模型、benchmark / 世界模型、Coding × 互动作品
- **官方链接 / 日期：** [论文](https://arxiv.org/abs/2611.34907)，2026-11-25；[Apache-2.0 仓库](https://github.com/NVlabs/LongLive)，项目代码于 11 月 24 日公布。
- **相对上期的新变化：** 11 月 28 日日报未收录；这是 LongLive 从模型自身短期缓存升级为独立 agent 管理长期实体状态。
- **核心贡献：** agent 为人物、物体和地点维护文本状态与参考图，将全局图和镜头记忆图预填到生成器 attention sink。LongStory-Online 上，作者报告持久状态、人物身份和地点重访一致性分别提高 26.3、44.9、40.4 个百分点。
- **Coding 接口：** JSON 状态更新、实体卡、异步任务队列、VAE 编码和 KV/sink 预填；规划器为 Qwen3-8B LoRA，并以 RL 学习“记住什么”。
- **场景：** 长时互动电影、持续直播角色、长期机器人视频仿真、带状态回访的生成世界。
- **成熟度 / 证据：** 已开源研究系统；论文实测＋官方 demo。34.3 FPS 配置需 6 张 B200，其他后端可需 8—11 张。**重要性：高；必读。**

### 2. Real2SimLab：统一执行并验收 coding agent 生成的模拟世界

- **类型 / 主线：** 平台、GitHub、benchmark / Coding × 世界模型
- **链接 / 日期：** [论文](https://arxiv.org/abs/2611.34849)，2026-11-25；[Apache-2.0 代码](https://github.com/Real2SimHub/Real2SimLab)。
- **相对上期：** 新增；补上此前 GameAnything、CodeWAM 等项目缺少跨 benchmark 统一验收的问题。
- **核心贡献：** 支持 47 种 coding agent、5 种非 agent 方法和 6 个 benchmark；冻结 agent 交付的程序，断网离线重跑，再调用各 benchmark 的官方 scorer。
- **Coding 接口：** sandbox、Docker、统一任务规范、程序产物、运行记录和 reward API；可承载 Blender、ManiSkill、Matplotlib 等运行时。
- **场景：** 视频转数字孪生、物理场景重建、机器人仿真生成、coding agent 回归测试。
- **成熟度 / 证据：** 已开源平台；官方代码可运行，尚无独立规模化验证。**高；必读。**

### 3. Solve Vision with Code：程序合成比视频生成更可靠地完成符号视觉推理

- **类型 / 主线：** 论文、benchmark / Coding × 互动作品
- **链接 / 日期：** [论文](https://arxiv.org/abs/2611.34813)，2026-11-25。
- **相对上期：** 新增；为“代码负责规则、模型负责外观”的分工提供直接对照实验。
- **核心贡献：** coding agent 与视频模型接收相同首帧和文本任务，agent 编写渲染程序生成答案视频，再由同一规则评测器评分。作者报告闭源 agent 最高 0.923，比最强视频模型高逾 0.22。
- **Coding 接口：** 图像解析、程序生成、确定性渲染和规则评分；论文区分能迁移的 depictive program 与硬编码数值的 propositional program。
- **场景：** 规则型教育动画、工业可视化、游戏逻辑验证、可审计的合成训练视频。
- **成熟度 / 证据：** benchmark 论文实测；适用范围限于可由首帧和规则计算的问题。**高；必读。**

### 4. LuxAvatar：单图、可驱动、可实时重光照的头部数字人

- **类型 / 主线：** 论文、项目 demo / 数字人
- **链接 / 日期：** [论文](https://arxiv.org/abs/2611.34940)，2026-11-25；[项目页](https://sypj-98.github.io/luxavatar/)。
- **相对上期：** 新增；相比上期 Head Anything 的少图静态头模，增加流式动画、FLAME 驱动和环境光编辑。
- **核心贡献：** 单张肖像重建 intrinsic 3D Gaussian head proxy，以 FLAME 参数驱动几何；两步因果自回归 neural shader 根据 PBR buffer、参考图与目标光照生成视频。
- **Coding 接口：** FLAME 参数、相机轨迹、环境贴图、normal/base-color/roughness buffer，可嵌入引擎或虚拟制作渲染图。
- **场景：** 虚拟主播、远程会议、虚拟摄影棚灯光预演、互动角色换光。
- **成熟度 / 证据：** 可运行 demo，论文实测；未发现代码、权重或端到端硬件/并发披露。**高；必读。**

### 5. LiveVAE：流式生成管线的编码与解码同时加速

- **类型 / 主线：** 论文、GitHub、推理基础设施
- **链接 / 日期：** [论文](https://arxiv.org/abs/2611.34912)，2026-11-25；[仓库](https://github.com/MeiGen-AI/LiveVAE)。
- **相对上期：** 新增；直接针对 ShowNow、LongLive 等实时系统仍受 VAE 阻塞的问题。
- **核心贡献：** 使用 7×7 空间窗口和一帧历史的因果注意力，使 KV cache 长度固定；在 MiniMax-H3 上作者报告编码快 5.2—6.2 倍、解码快 3.0—3.3 倍，优化版最高 13.4 倍端到端加速。
- **Coding 接口：** 可保持原 latent space，理论上作为原 VAE 的 drop-in replacement；包含 fused attention、区域编译和 FP8 FFN 路线。
- **场景：** 低延迟世界模型、视频编辑、数字人首帧/首包加速、多路生成服务。
- **成熟度 / 证据：** 仓库目前只有 README，明确称代码和权重稍后加入；不能视为已开源可运行。**高；必读。**

### 6. Dianjing：用 0.34% 参数把视频模型适配成机器人世界模型

- **类型 / 主线：** 论文、项目 demo / 世界模型
- **链接 / 日期：** [论文](https://arxiv.org/abs/2611.34435)，2026-11-25；[项目页](https://xmz111.github.io/Dianjing/)。
- **相对上期：** 新增；相比 SimPWM 的显式模拟器路线，Dianjing 验证“强视频先验＋轻量动作接地”。
- **核心贡献：** 冻结 33B MiniMax-H3，仅训练 0.34% 参数；训练重点放在决定运动与布局的高噪声阶段，使用约 65 小时、两类机器人视频。
- **Coding 接口：** 统一物理动作条件、原生历史条件和 rollout API，可作为规划器的候选未来预测器。
- **场景：** 机器人策略评估、少数据新机型适配、合成 rollout。
- **成熟度 / 证据：** 论文实测，在 WorldOracle 五条赛道中四条排名第一；未确认代码或权重。**高；必读。**

### 7. Neural Rendering Compiler：为视频模型建立能力手册与编译策略

- **类型 / 主线：** 论文、benchmark / Coding × 生成视频
- **链接 / 日期：** [论文](https://arxiv.org/abs/2611.34680)，2026-11-25。
- **相对上期：** 新增；把“提示词工程”提升为模型特定的探测、IR 和编译过程。
- **核心贡献：** NeurCo 先探测冻结视频模型能否可靠执行对象、约束、事件和相机要求，再将统一中间表示编译为模型特定执行策略。VComBench 包含 380 项多约束任务。
- **Coding 接口：** `对象—约束—事件—相机` IR、能力探针、策略重写、生成后验收；类似编译器的 target-specific lowering。
- **场景：** 互动广告、虚拟制作镜头编排、跨供应商视频模型路由。
- **成熟度 / 证据：** 论文原型；要求满足率提升有限，例如 Wan 从 46.8% 到 52.3%，不能视为可靠渲染器。**高；必读。**

### 8. MEMO：动态 Gaussian 场景每一时刻都可导出 mesh

- **类型 / 主线：** 论文、GitHub、dataset / 数字人、4D 表示
- **链接 / 日期：** [论文](https://arxiv.org/abs/2611.34939)，2026-11-25；[代码](https://github.com/royorel/MEMO)；[项目页](https://memo-4d.github.io/)。
- **相对上期：** 新增；上期 AvatarAnyone 面向单人分层 mesh，本期扩展到完整动态场景和逐帧网格。
- **核心贡献：** 每个 Gaussian 的位置和旋转由时间 Gaussian kernel 表示，始终保持有效表面元素；无需训练时反复提取 mesh，之后可在任意时刻做 marching tetrahedra。
- **Coding 接口：** CLI 支持训练、渲染、指定时间 mesh 导出、PLY 输入输出和自动评测，可接 Blender 或引擎资产管线。
- **场景：** 多机位数字演员、动作冻结和重拍、动态数字孪生、虚拟制作。
- **成熟度 / 证据：** 已开源；建议至少 40 GB 显存，A100 单场景训练约 15 分钟。主代码 Apache-2.0，但部分 rasterizer 和数据仅限非商业研究。**高；必读。**

### 9. HOG-WAM：用未来结构梯度提高机器人策略抗噪声能力

- **类型 / 主线：** 论文、GitHub、benchmark / 世界模型、机器人
- **链接 / 日期：** [论文](https://arxiv.org/abs/2611.34811)，2026-11-25；[MIT 代码](https://github.com/iPPLab/HOG-WAM)。
- **相对上期：** 新增；从“生成未来是否好看”转向“未来结构监督能否改善动作策略”。
- **核心贡献：** 训练时增加未来 HOG 的辅助 DiT，推理时移除，不增加线上策略计算。作者报告 RoboTwin-Plus 混合噪声成功率从 78.86% 提至 82.86%，四项 Franka 真机任务噪声条件下由 17% 提至 24%。
- **Coding 接口：** JAX/Flax 训练、RoboTwin-Plus corruption protocol、LIBERO Plus 评测和测试脚本。
- **场景：** 工业机器人、低质量相机、视觉扰动下的在线操作。
- **成熟度 / 证据：** 代码和配置已开放，但未附训练后 checkpoint，完整复现成本高。**中高；可读。**

### 10. WorldExpand：以稀疏互补全景构建更完整的 3D 世界

- **类型 / 主线：** 论文、项目 demo / 世界模型、3D 基础设施
- **链接 / 日期：** [论文](https://arxiv.org/abs/2611.34810)，2026-11-25；[项目页](https://yuyangyin.github.io/WorldExpand_web/)。
- **相对上期：** 新增；解决单张全景背后、遮挡后和拐角处缺失内容的问题。
- **核心贡献：** 先按覆盖增益选择少量观察点，再用 Gaussian warp 约束的联合全景 diffusion 同时生成四个视角，减少密集视频扩展的冗余与累计误差。
- **Coding 接口：** 相机位姿、覆盖评分、联合全景生成、现有 3D reconstruction pipeline。
- **场景：** 虚拟展厅、游戏关卡草模、室内数字孪生、机器人仿真场景初始化。
- **成熟度 / 证据：** 论文和 demo；未确认代码。**中高；可读。**

### 11. AnyCam：用场景锚点对象表达可控相机

- **类型 / 主线：** 论文、demo / 可控视频、世界模型基础设施
- **链接 / 日期：** [论文](https://arxiv.org/abs/2611.34944)，2026-11-25。
- **相对上期：** 新增；为运行时摄影机提供比单目相机参数更具尺度信息的条件。
- **核心贡献：** 将场景中的锚点对象重建为 3D，并沿目标轨迹渲染，作为尺度明确、视角完整的相机信号；AnyCam-AR 支持流式少步生成。
- **Coding 接口：** 锚点 mesh、相对相机轨迹、源视频及时间对齐的 source/target frame layout。
- **场景：** 互动摄影、产品展示、绕角色镜头、虚拟制作预演。
- **成熟度 / 证据：** 研究 demo；代码和速度数据未确认。**中高；可读。**

### 12. MoSk：统一不同骨架格式的动作基础模型

- **类型 / 主线：** 论文、模型 / 数字人、动作基础设施
- **链接 / 日期：** [论文](https://arxiv.org/abs/2611.34022)，2026-11-25；[仓库](https://github.com/KAIST-VICLab/MoSk)。
- **相对上期：** 新增；为 Motion Mamba、3AGameFactory 等生成和重定向组件提供跨骨架语义表示。
- **核心贡献：** 以关节名称 embedding 统一 SMPL、KIT、Kinect 等骨架，在 146.5 万段、约 2175 小时动作上做自监督 masked modeling；作为训练期对齐教师改善多个动作生成器。
- **Coding 接口：** 规范化 3D 关节序列、动作 encoder、识别头和训练期 representation alignment；推理时不增加生成器成本。
- **场景：** 跨角色动作生成、动作检索、NPC 行为识别、骨架重定向。
- **成熟度 / 证据：** 论文实测；仓库明确标注代码和预训练权重“即将发布”。**中高；可读。**

## 4. 数字人 / 虚拟形象能力进展

**生成与驱动：** LuxAvatar 是本周期最直接的数字人增量：从单张照片生成可由 FLAME 驱动的头部代理，并同时控制相机和环境光。MoSk 则补充动作层的跨骨架语义，但尚不是可以直接生成完整数字人的产品。

**3D/4D 表示：** LuxAvatar 的 Gaussian proxy 适合快速 rasterization 和神经着色；MEMO 的显式 mesh 更适合碰撞、编辑、导出与传统 DCC。二者显示 Gaussian 与 mesh 并非二选一，而是“Gaussian 负责优化与渲染、mesh 负责交付和交互”的混合管线。

**实时交互：** LuxAvatar 宣称实时、Agentic LongLive 可超过 24 FPS，但两者都没有给出面向普通消费 GPU 的完整端到端 SLA。LiveVAE 若按论文结果落地，可显著缩短数字人视频的编码、解码和首包时间；目前仍需等待代码。

**音视频与情感表达：** 本周期没有新的高质量语音驱动口型、原生音视频或情感表达基座。Agentic LongLive 解决的是视觉身份、服装、地点和物体状态记忆，不等同于情感记忆或全双工对话。

**工程部署：** MEMO 已提供较完整 CLI、模型、数据和评测；LuxAvatar 具备 FLAME、PBR buffer、环境贴图等明确接口，但没有公开实现。可进入产品试验的是“现有 avatar 系统＋MEMO/MoSk 类离线资产工具”，而不是直接部署本周期所有新模型。

**安全与身份治理：** 本周期没有新的授权、水印或肖像撤销系统。新增的 [Counter-DECEIVR](https://arxiv.org/abs/2611.34032) 可通过最小反事实编辑解释深伪检测器为何翻转判断，但代码要等论文接收后发布，且它解释检测器，并不证明检测器在开放世界中可靠。

## 5. 世界模型进展

- **架构与训练：** Dianjing 表明强视频模型可能已携带大部分外观和动力学先验，动作接地不一定需要全量训练；训练预算应集中在决定运动和布局的高噪声阶段。
- **可控 / 可玩生成：** AnyCam 提供更稳定的相机尺度接口，NeurCo 提供模型能力编译器。前者控制摄影机，后者决定哪些要求可直接交给模型、哪些应重写或外置执行。
- **长时与物理一致性：** Agentic LongLive 将实体状态移出视频模型短窗口，用外部 agent 管理。它改善记忆，但不能保证碰撞、重力或规则正确；仍需 NoPeWorld、SimPWM 或传统物理引擎。
- **空间表示：** WorldExpand 负责从少量观察补全空间，MEMO 负责动态几何交付。二者都比纯视频流更适合进入引擎和仿真。
- **机器人 / 游戏 / 仿真：** Dianjing 与 HOG-WAM 分别解决动作接地和视觉噪声；Real2SimLab 则负责检验 coding agent 是否真的生成了可执行模拟，而不是只生成相似视频。
- **实时部署：** LiveVAE 将瓶颈从模型主干扩展到 latent 编解码层；Agentic LongLive 则用异步并行隐藏记忆 agent 的延迟。两者都以更多 GPU、缓存和调度复杂度换取实时性。
- **评测：** LongStory-Online 衡量实体持久性，Real2SimLab 汇总物理 benchmark，VComBench 衡量组合要求。仍缺少统一覆盖物理、身份、多主体、规则和成本的长期互动评测。

## 6. Coding × 新型互动作品

### 链路一：持续记住人物与地点的互动电影

**用户选择/剧情事件 → 状态机生成下一镜头 prompt → Agentic LongLive 更新实体 JSON 与记忆图 → attention sink 预填 → 流式视频 → 互动电影或实时品牌叙事。**

代码负责剧情状态、事件权限、实体 ID、分支回滚和审核；记忆 agent 负责选择需保持的外观与地点；视频模型负责表演和画面。已有开源系统和长时 demo，但 B200 成本使其更适合展演、虚拟制作或少量高价值会话。

### 链路二：可审计的视频转数字孪生

**真实视频 → coding agent 编写 Blender/MuJoCo 程序 → Real2SimLab 冻结并断网重跑 → 官方 scorer 验收 → 可交互仿真与合成数据。**

代码和模拟器负责物理参数、对象状态和可复现性；生成模型可辅助资产、材质和缺失视角；传统 solver 负责物理执行。平台已有运行证据，但生成程序的复杂接触和材质真实性仍受限。

### 链路三：程序精确、模型写实的教育或规则动画

**首帧＋自然语言规则 → coding agent 解析几何与逻辑 → Canvas/WebGL/Blender 程序渲染 → 规则评测器 → 教学动画、工业说明和可玩解谜。**

“代码解题”论文表明，对于符号可计算任务，代码比视频扩散更可靠。生成模型适合最后的风格化和材质增强，不应掌管计数、轨迹或规则真值。现有证据是 benchmark，不是通用视觉内容生产系统。

### 链路四：实时可换光的虚拟主播

**单张授权肖像 → LuxAvatar 3D Gaussian proxy → FLAME/面捕驱动 → 环境贴图与相机事件 → 两步 causal shader → RTC 推流。**

代码负责面捕数据、灯光 cue、镜头切换、语音和业务状态；模型负责身份外观与复杂光照。已有 demo，但代码、口型、音频同步、并发和肖像治理尚未交付。

### 链路五：生成视频模型的“编译器”

**创作者脚本 → 对象/约束/事件/相机 IR → NeurCo 查询目标模型能力手册 → 直接执行或改写策略 → 生成后规则验收。**

这使同一互动作品可以路由到 Wan、MiniMax 或其他模型，而不是为每个模型手写提示词。论文证明满足率有所提高，但仍只有约 52%—69%，工业系统必须保留重试、回退到传统渲染和人工审片。

### 链路六：低延迟机器人世界模型服务

**机器人状态与动作 → Dianjing 预测候选未来 → HOG-WAM/策略排序 → 规则安全层 → 真机或仿真执行 → 遥测回写。**

视频模型负责难以手写的视觉后果；代码负责动作协议、候选调度、超时和安全约束；传统控制器负责最终执行。Dianjing 和 HOG-WAM 有 benchmark/真机小规模证据，但还不是经过安全认证的工业控制栈。

### 链路七：动态场景资产进入游戏引擎

**同步多机位视频 → MEMO 动态 Gaussian 优化 → 任意时刻 mesh/PLY 导出 → Blender 清理与骨骼/碰撞处理 → Unity/Unreal 运行。**

MEMO 已有可运行代码和预训练场景，是本周期最清晰的“研究表示进入传统资产管线”案例；限制是多机位采集、40 GB 以上显存和部分非商业依赖。

## 7. 工业应用与成熟度矩阵

| 场景 | 代表进展与技术栈 | 互动机制 | 当前成熟度 | 关键成本/延迟指标 | 主要阻碍 | 证据 |
|---|---|---|---|---|---|---|
| 游戏 | NeurCo、Agentic LongLive、传统状态机 | 玩家事件改写 prompt，实体记忆保持世界状态 | 开源研究原型 | LongLive 完整系统 6—11 张 B200 | 成本、规则可靠性、多人并发 | [LongLive](https://github.com/NVlabs/LongLive) |
| 影视/虚拟制作 | LuxAvatar、MEMO、Blender/Unreal | 面捕、灯光和相机脚本驱动数字演员 | demo / 可运行研究工具 | MEMO 建议 ≥40 GB 显存 | 拓扑清理、音频表演、许可证 | [MEMO](https://github.com/royorel/MEMO) |
| 直播与电商 | LuxAvatar＋RTC＋语音 agent | 实时换光、镜头和口播事件 | 研究 demo | 未披露端到端 P95 | 口型、并发、肖像授权 | [LuxAvatar](https://sypj-98.github.io/luxavatar/) |
| 品牌互动 | Agentic LongLive＋NeurCo | 投票改变剧情，品牌资产持续出现 | 原型 | 34.3 FPS 为多 B200 配置 | 成本、审核、品牌一致性 | [论文](https://arxiv.org/abs/2611.34907) |
| 教育培训 | Solve Vision with Code＋规则渲染 | 参数和操作步骤实时可视化 | benchmark 原型 | 未披露 | 从符号任务扩展到开放场景 | [论文](https://arxiv.org/abs/2611.34813) |
| 企业数字员工 | LuxAvatar＋业务 agent＋状态机 | 语音、工具调用、表情和灯光反馈 | 组件级原型 | 未披露 | SLA、权限审计、情感表达 | [LuxAvatar](https://arxiv.org/abs/2611.34940) |
| 陪伴与社交 | Agentic LongLive＋长期关系数据库 | 人物、物品和地点跨会话保持 | 研究原型 | 多 GPU，单会话成本未披露 | 隐私、依赖、记忆删除 | [项目页](https://nvlabs.github.io/LongLive/Agentic-LongLive/) |
| 空间计算 | WorldExpand＋MEMO＋WebGL/引擎 | 补全空间、时间滑杆与自由视角 | demo / 开源组件 | MEMO 模型 40 GB 级显存 | 采集、端侧性能、几何误差 | [WorldExpand](https://arxiv.org/abs/2611.34810) |
| 机器人/仿真 | Dianjing、HOG-WAM、Real2SimLab | 动作 rollout、噪声鲁棒策略、程序验收 | 开源 benchmark / 研究原型 | Dianjing 基于 33B 模型；线上延迟未披露 | 真机长尾、安全认证 | [Real2SimLab](https://github.com/Real2SimHub/Real2SimLab) |

## 8. 可复现资源与开发者入口

| 资源 | 许可证 / 要求 | 是否值得复现 | 最小验证路径 |
|---|---|---:|---|
| [Agentic LongLive](https://github.com/NVlabs/LongLive) | Apache-2.0；完整实时配置需多张 B200 | 高，但成本高 | 先运行已有 LongLive-2.0 小模型，比较有无实体记忆的 10 镜头回访一致性 |
| [Real2SimLab](https://github.com/Real2SimHub/Real2SimLab) | Apache-2.0；Docker、目标 benchmark 运行时 | 高 | 选一个 coding agent 和一个轻量 benchmark，验证“生成—冻结—断网重跑—评分” |
| [MEMO](https://github.com/royorel/MEMO) | 主代码 Apache-2.0；部分 rasterizer/数据非商业；建议 ≥40 GB | 高 | 下载 elephant 模型，导出 10 个时刻的 mesh，再导入 Blender |
| [HOG-WAM](https://github.com/iPPLab/HOG-WAM) | MIT；JAX/CUDA 12；无训练后 checkpoint | 中 | 先运行数据与 corruption protocol，复核 FastWAM baseline，再决定是否训练 |
| [MoSk](https://github.com/KAIST-VICLab/MoSk) | 许可证未确认；代码和权重待发布 | 暂不复现 | 发布后先测两个不同骨架格式的线性动作识别 |
| [LiveVAE](https://github.com/MeiGen-AI/LiveVAE) | 许可证未确认；当前只有 README | 跟踪 | 发布后替换 Wan2.2 VAE，测编码、解码延迟与 LPIPS/PSNR |
| [LuxAvatar](https://sypj-98.github.io/luxavatar/) | 无公开代码或许可证 | 跟踪 | 先复核 demo 的长序列身份、遮挡和动态光照失败案例 |
| [Dianjing](https://xmz111.github.io/Dianjing/) | 未确认代码和权重 | 跟踪 | 若开放，使用同一动作比较基础 H3 与动作适配模型的因果差异 |
| [WorldExpand](https://yuyangyin.github.io/WorldExpand_web/) | 未确认代码 | 跟踪 | 发布后对单全景比较稠密视频扩展与四视角联合扩展的重建质量 |
| [Counter-DECEIVR](https://arxiv.org/abs/2611.34032) | 代码待论文接收 | 仅跟踪 | 发布后检查反事实是否稳定揭示检测器捷径，而非制造新的伪影 |

## 9. 系统架构与技术趋势判断

1. **明显升温：异步 agent 与生成器并行。** Agent 不再阻塞式地“先规划、再生成”，而是在视频播放或仿真运行期间更新下一时刻的记忆和控制条件。
2. **明显升温：程序成为世界表示。** Real2SimLab、CodeWAM、3AGameFactory 和 Solve Vision with Code 都说明，可执行程序比自由生成像素更容易保存状态、验证规则和回归测试。
3. **成为主流的接口：结构化 IR 与窄协议。** 实体 JSON、FLAME 参数、相机轨迹、动作向量、mesh/PLY、模拟程序和 scorer，比自然语言提示词更适合工业组合。
4. **实时优化从主干扩展到全栈。** 仅加速 DiT 不够；VAE、KV cache、memory prefill、网络传输、异步队列和首帧延迟都进入系统设计。
5. **数字人正在形成双表示管线：** Gaussian/神经 shader 负责高保真外观，mesh/骨架/FLAME 负责编辑、碰撞、驱动和引擎交付。
6. **可复用架构正在收敛：**

   `用户事件/业务 API → agent/剧情规划 → 显式实体状态与程序 → 物理/规则运行时 → 世界模型或数字人渲染 → 验收与安全守卫 → RTC/引擎输出 → 遥测与回放`

7. **仍未解决：** 普通 GPU 上的低成本实时运行、多用户状态隔离、复杂接触物理、分钟级音视频身份一致性、P95/P99 延迟、生成失败回滚、肖像授权和记忆删除。
8. **需要降级的宣传：** 只有项目视频、没有代码、模型、许可证和延迟配置的“实时”能力；只报告平均 FPS、不报告首帧和输入响应时间；只生成相似画面却没有状态或规则验收的“数字孪生”。

## 10. 论文精读候选

1. **[Agentic LongLive](https://arxiv.org/abs/2611.34907)**  
   值得读：首次把长期实体记忆与实时视频生成做成明确的异步系统。重点看 entity memory、attention-sink prefill、RL memory planner 和 LongStory-Online。复现风险是多 B200 配置、外部图像模型和复杂调度。

2. **[Real2SimLab](https://arxiv.org/abs/2611.34849)**  
   值得读：为 coding agent 生成模拟世界提供统一、可执行的评测契约。重点看冻结产物、离线重跑、benchmark adapter 和防数据污染流程。风险是不同 benchmark 的指标仍不可直接等价比较。

3. **[Solve Vision with Code](https://arxiv.org/abs/2611.34813)**  
   值得读：直接比较代码与视频作为视觉推理介质。重点看同输入同 evaluator 的实验设计，以及 depictive/propositional program 分析。风险是 VBVR-Pro-Bench 偏符号化，不能外推到开放世界视觉质量。

4. **[LuxAvatar](https://arxiv.org/abs/2611.34940)**  
   值得读：Gaussian proxy、PBR buffer 与 causal shader 的混合数字人架构。重点看 teacher-to-two-step distillation、混合重光照数据和长序列稳定性。风险是代码缺失、真实光照与遮挡泛化未独立验证。

5. **[Dianjing](https://arxiv.org/abs/2611.34435)**  
   值得读：研究“视频基座距离 action-conditioned world model 还有多远”。重点看高噪声阶段训练、动作注入消融和 WorldOracle 配对真实执行评测。风险是依赖闭源 33B 基座，难以完整复现。

## 11. 下周跟踪与可行动建议

### 继续跟踪

1. LiveVAE 是否真正发布 MiniMax-H3/Wan2.2 权重、推理代码和许可证。
2. Agentic LongLive 在 H100、消费 GPU 或多租户 serving 上的成本和 P95 首帧延迟。
3. LuxAvatar 是否开放代码，以及口型、牙齿、头发、遮挡和快速转头的失败率。
4. Dianjing 是否开放动作适配层，并能否迁移到不同相机、机械臂和长时任务。
5. Real2SimLab 的 6 个 benchmark 是否全部可一键复现，47 个 agent 接口是否依赖商业 API。
6. NeurCo 的 IR 能否发展为跨模型、跨引擎的稳定接口，而不只是 prompt 重写。
7. MEMO 导出的逐帧 mesh 在 Unity/Unreal 中的拓扑稳定性、碰撞和压缩成本。
8. 数字人身份授权、水印、撤销和长期记忆删除是否出现与上述运行时结合的实现。

### 本周可动手验证的小实验

#### 实验一：可验证的 real-to-sim 最小闭环

- **目标：** 判断 coding agent 能否从 5—10 秒物理视频生成可重放模拟。
- **组件：** Real2SimLab、一个支持的 agent、轻量 Blender/Matplotlib benchmark。
- **预计难点：** 坐标、时间步、物理参数和离线依赖。
- **成功判据：** 交付程序在断网只读环境中重跑成功，三次结果一致，并由官方 scorer 输出有效分数。

#### 实验二：长期互动故事的外部实体记忆

- **目标：** 不复现完整 LongLive，仅验证外部实体记忆是否降低角色漂移。
- **组件：** 任意参考图视频 API、简单 JSON 状态库、图像生成器、10 镜头脚本。
- **预计难点：** 记忆图过强会锁死构图，过弱则不能保持身份。
- **成功判据：** 第 1、5、10 镜头的人物身份、服装和地点回访一致率明显高于只传上一帧的基线。

#### 实验三：MEMO 动态 mesh 引擎导入

- **目标：** 验证逐帧 mesh 是否能作为互动作品资产，而不只是论文可视化。
- **组件：** MEMO elephant 模型、Blender、Unity 或 Unreal。
- **预计难点：** 百万级面数、逐帧拓扑变化、材质和碰撞生成。
- **成功判据：** 导出 10—30 个时间点，完成自动减面、材质保留和引擎内时间轴播放，且无明显破面。

#### 实验四：程序渲染与视频模型的混合编译

- **目标：** 验证“代码保证规则、生成模型负责风格”是否优于纯视频生成。
- **组件：** coding agent、Canvas/WebGL 或 Blender、任意视频风格化模型、10 个计数/轨迹任务。
- **预计难点：** 风格化阶段可能破坏精确几何和对象数量。
- **成功判据：** 混合方案保持 100% 规则正确率，同时主观画质优于纯程序渲染；若生成阶段破坏规则，能够自动回退到原渲染。
