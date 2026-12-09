# 数字人、世界模型与互动作品研究日报：2026-12-09

检索窗口：2026-12-03 至 2026-12-09。  
日期说明：截至 2026-12-09 上午（Asia/Shanghai），最新 arXiv 批次主要展示于 12 月 8 日、实际于 12 月 7 日 UTC 提交。已与本地 12 月 2、4、6、7、8 日日报去重；Vidu S3 的论文发布于 12 月 3 日，但代码和权重于 12 月 7 日开放，因此按“实质性新信息”纳入。

## 1. 本日摘要

本周期最强的产品化信号来自 Vidu S3：它不再只是实时数字人演示，而是同时交付量化权重、推理引擎、导演服务、浏览器 Studio、CLI 和托管 API，使“语音/文本/参考图驱动角色—流式视频输出”第一次形成相对完整的自托管开发栈。代价也很清楚：官方实时配置需要 8 张至少 32GB 显存的 NVIDIA GPU，所谓“消费级 GPU 实时”不等于单卡或低成本部署。世界模型侧，World Labs 发布 Atlas 14B 技术报告，把世界统一表示成带相机与时间戳的图像序列，在同一模型中覆盖稀疏重建、生成、深度和 Gaussian Splat 预测；代码和权重仍只是承诺于 2027 年初开放。WorldRender 则补上 coding world model 的数据基础：代码代理生成多级 3D proxy 与回访路线，视频模型学习把确定性几何重新渲染成具有长期外观记忆的画面。WorldBind、HoloCode 与 Code-Any-Shape 共同说明，代码正在成为 3D/4D 内容的中间表示：模型不直接输出难编辑的最终像素或网格，而是输出 Blender Python、GeoFunc 或共享 XYZ 对应关系。Short Hops 表明长时规划未必需要把世界模型 rollout 拉长；把离线经验组织成图、只让世界模型预测短跳，反而能显著降低模型误差被规划器利用的问题。PALA 与 Revelio 分别从物理筛选和稀疏编辑降低生成成本，但目前仍是论文原型。总体上，本周期新增已形成“代码维护状态和几何—世界模型生成外观—反馈与规则系统验收”的清晰架构；除 Vidu S3 和 Atlas 托管 API 外，尚无客户级并发、SLA、ROI 或规模部署证据。

## 2. 今日变化雷达

| 主线 | 新增强度 | 最重要信号 | 成熟度变化 | 相对上期变化 |
|---|---:|---|---|---|
| 数字人 / 虚拟形象 | 高 | Vidu S3 开放 Avatar/Editing 权重、推理代码、Studio 与 API | 从论文/演示升至可自托管原型和正式 API | 上期只有 DYNAMITE 行为数据；本期出现完整实时生成栈 |
| 世界模型 | 高 | Atlas 统一生成与重建；WorldRender 用多级 proxy 和回访数据训练长期一致性 | Atlas 有产品 API、权重待开放；WorldRender 为论文级数据资产 | 从“长期状态记忆”扩展到“空间重建—生成统一”和可扩展数据管线 |
| Coding × 互动作品 | 高 | Blender Python、GeoFunc、轨迹程序和 XYZ 对应成为生成模型控制接口 | 多数为可运行论文 demo，公开实现有限 | coding agent 从导演/模拟器构建进一步下沉到资产与场景中间表示 |
| 工业应用 | 中—高 | 数字人已有 API；3D 世界可导出 splat/mesh 并接创作工具 | 产品入口增加，但本地部署成本高 | 新增可真正接入应用的流式 RTC、WebSocket 和 H.264 链路 |
| 安全与治理 | 低 | Vidu 提供自定义社区许可证、AUP 和可选审核 | 有使用约束，但缺乏身份水印和授权撤销机制 | 未出现新的深伪检测、C2PA 或肖像治理技术 |

## 3. 最值得关注的 10 个进展

### 1. Vidu S3：实时数字人从论文变成可下载运行时

- **类型 / 日期 / 主线：**模型、GitHub、权重、SDK/API、产品；论文 2026-12-03，代码和权重 2026-12-07；数字人、Coding × 互动作品。
- **官方链接：**[论文](https://arxiv.org/abs/2612.05429)、[GitHub](https://github.com/shengshu-ai/Vidu-S3)、[模型卡](https://huggingface.co/GensPI/Vidu-S3)、[API 文档](https://platform.vidu.com/vidu-stream/doc/s3-editing/realtime/introduction)。
- **相对上期的新变化：**此前日报未收录；本次关键增量是代码、四组量化模型及产品 API 实际开放。
- **核心贡献：**Avatar 从单图、语音、文本和运行时参考图连续生成口型、表情、身体和镜头运动；Editing 对直播流执行角色、服装、背景、局部与特效编辑。Pro 为 MoE，Avatar 132.8B/23.6B active，Editing 125B/15.8B active；另有 19.2B、12.8B Mini。
- **Coding 接口：**S3-Director、S3-Engine、浏览器 Studio、CLI、HTTP＋WebSocket＋RTC、H.264 流；提示和参考图可在会话中更新。
- **场景：**可打断数字主播、直播带货、虚拟陪伴、互动客服、实时换装和品牌直播特效。
- **成熟度 / 证据 / 评级：**已开源＋正式托管 API；性能和约 2.3 秒端到端延迟主要为官方声称。实时自托管配置需 8×≥32GB GPU、70—150GB 磁盘，离线 CLI 需 4 GPU。[官方仓库硬件说明](https://github.com/shengshu-ai/Vidu-S3#quick-start)。**高 / 必读**。

### 2. Atlas：用视图合成统一世界生成与 3D 重建

- **类型 / 日期 / 主线：**技术报告、模型、API、产品；2026-12-08；世界模型、空间计算。
- **官方链接：**[官方报告页](https://worldlabs.ai/blog/atlas-paper)、[技术报告](https://worldlabs.ai/papers/atlas.pdf)。
- **相对上期：**Atlas 产品早已发布，本次新增是完整技术报告及“2027 年初开放代码和权重”的明确计划。
- **核心贡献：**14B 自回归扩散模型逐帧生成，以相机、时间戳和 scale anchor 表示 posed spacetime images；同一模型处理任意数量输入视图、世界生成、动态场景、深度和 Gaussian Splat。
- **关键结果：**作者在 Orbia 报告综合分 85.8、相机控制 93.3；Atlas-3D 在七个深度数据集上的平均 AbsRel 为 25.5。均为作者评测，暂无第三方复现。
- **Coding 接口：**现有 Web 应用和开发者 API，可输出视图、深度、splat/mesh 并接 Blender、游戏引擎或空间应用。
- **成熟度 / 证据 / 评级：**正式托管产品；本地代码/权重待 2027 年。**高 / 必读**。

### 3. WorldRender：给“代码世界＋视频渲染器”补上训练数据

- **类型 / 日期 / 主线：**dataset、benchmark、世界模型；2026-12-07；世界模型、Coding。
- **官方链接：**[论文](https://arxiv.org/abs/2612.11702)。
- **相对上期：**全新。
- **核心贡献：**461 个场景、4,110 条轨迹、30.48 小时视频；每条数据含 RGB、三种细节级别的彩色/白盒 proxy、深度、法线、光流和材质缓冲。coding agent 编写可执行路径程序并检查可导航性。
- **关键技术：**利用 proxy 的真实深度从目标视图反查历史可见表面，选择互补记忆帧，避免从生成画面估深造成累计误差。
- **Coding 接口：**Unreal/3D proxy、轨迹程序、控制点、注视指令、Python 生产队列及结构化 benchmark。
- **场景：**生成式游戏训练、虚拟摄影、长期可探索世界、代码代理生成的场景写实化。
- **成熟度 / 证据 / 评级：**论文称数据将开源，但本次未核验到可下载入口，按“待开放”处理。论文实测，**高 / 必读**。

### 4. WorldBind：用世界坐标把角色、动作和镜头绑定起来

- **类型 / 日期 / 主线：**论文、demo；2026-12-07；4D 角色、互动作品。
- **官方链接：**[论文](https://arxiv.org/abs/2612.11686)、[项目页](https://worldbind.github.io/)。
- **相对上期：**全新。
- **核心贡献：**RGB 表示外观，着色后的 XYZ 世界坐标显式连接参考图、动作指导视频和场景；一个模型覆盖六种 4D 合成任务。
- **Coding 接口：**LLM agent 在 Blender 中编排人物、运动、相机和共享坐标；传统 3D 工具提供确定性空间关系，视频模型负责写实渲染。
- **场景：**多角色虚拟制作、镜头重定向、角色动作替换、互动分镜。
- **成熟度 / 证据 / 评级：**论文与项目 demo；未核验到代码或权重。**高 / 必读**。

### 5. Code-Any-Shape：单次前向生成可执行 3D 程序

- **类型 / 日期 / 主线：**论文、dataset、benchmark、模型；2026-12-07；Coding × 3D 资产。
- **官方链接：**[论文](https://arxiv.org/abs/2612.11712)、[项目页](https://dyfcalid.github.io/code-any-shape/)。
- **相对上期：**全新。
- **核心贡献：**定义受限 Python 几何语言 GeoFunc，构建含 61.7 万 image–3D–code 三元组、1.98 万类别的 CAS-600K；以执行、几何和程序长度奖励做 SFT＋RL。
- **结果：**作者称与多轮 render-and-repair agent 达到相近精度，但单对象成本约低 200 倍；CAS-Bench 执行率最高 99.7%。
- **Coding 接口：**程序可 lint、执行、参数编辑和复用，适合作为 agent 与 Blender/游戏引擎之间的安全中间语言。
- **场景：**低成本道具生成、可参数化电商资产、程序化关卡部件。
- **成熟度 / 证据 / 评级：**论文实测；未核验到公开模型、数据和执行器。**高 / 必读**。

### 6. HoloCode：多 agent 共同维护一份 Blender 场景代码

- **类型 / 日期 / 主线：**论文、demo；2026-12-07；Coding × 互动作品。
- **官方链接：**[论文](https://arxiv.org/abs/2612.11499)、[项目页](https://holocode3d.github.io/)。
- **相对上期：**全新。
- **核心贡献：**Arranger 生成对象名和 3D transform 的 Blender Python；Modeler 绑定检索或生成的几何；Refiner 根据渲染反馈修改同一份代码，降低悬浮、穿插和比例错误。
- **Coding 接口：**`bpy`、对象级 transform、渲染回看、GRPO 可执行性奖励。
- **场景：**可编辑虚拟片场、展览空间、游戏关卡预制、数字孪生初稿。
- **成熟度 / 证据 / 评级：**NeurIPS 2026 论文与精选 demo，代码未核验。**高 / 必读**。

### 7. Short Hops, Long Plans：让世界模型只负责可靠的短跳

- **类型 / 日期 / 主线：**论文、规划方法；2026-12-07；世界模型、机器人。
- **官方链接：**[论文](https://arxiv.org/abs/2612.11606)。
- **相对上期：**全新。
- **核心贡献：**将离线数据构造成图，图搜索负责长路径，JEPA 世界模型只规划到相邻 waypoint。
- **关键结果：**作者复现显示 HamJEPA 在 PushT 的成功率随目标距离由 25 步增至 50/75 步，从 92% 跌至 31%/17%；短跳图规划将 50/75 步成功率提高到 70%/63%。
- **Coding 接口：**离线轨迹索引、图搜索、waypoint API、短时 MPC。
- **场景：**机器人导航、长流程 NPC、交互任务规划。
- **成熟度 / 证据 / 评级：**论文实测，未核验到公开实现。**高 / 必读**。

### 8. PALA：把物理筛选放在去噪早期

- **类型 / 日期 / 主线：**论文、推理框架；2026-12-07；支撑基础设施。
- **官方链接：**[论文](https://arxiv.org/abs/2612.11706)、[项目页](https://pala-video.github.io/)。
- **相对上期：**全新。
- **核心贡献：**早期并行探索多条去噪轨迹，用 V-JEPA 2 派生的物理 reward surrogate 排名并提前剪枝；只对胜出轨迹进行后期美学梯度优化。
- **Coding 接口：**可封装为生成队列的候选调度器或 CI 质量门，保持 Wan2.2、Cosmos3-Nano 等生成器冻结。
- **场景：**物理事件视频、产品演示、训练数据生成。
- **成熟度 / 证据 / 评级：**论文实测；代码和权重未核验。**中高 / 可读**。

### 9. Revelio：局部编辑只重算需要变化的 token

- **类型 / 日期 / 主线：**论文、视频编辑加速；2026-12-07；数字内容基础设施。
- **官方链接：**[论文](https://arxiv.org/abs/2612.11698)。
- **相对上期：**全新。
- **核心贡献：**单次前向预测稀疏 edit map，只去噪被标记 token，其他 token 从输入 latent 原样复制；作者报告 DiT 计算量降低 2.8—3.9 倍。
- **Coding 接口：**用户或 agent 可直接移动、缩放、重绘 edit map，适合多轮局部修改和确定性保护区。
- **场景：**数字人服装/道具修改、直播局部特效、互动角色定制。
- **成熟度 / 证据 / 评级：**论文原型；全局风格迁移时稀疏优势基本消失。**中高 / 可读**。

### 10. Spatial Bottleneck：给场景记忆 token 固定 3D 地址

- **类型 / 日期 / 主线：**论文、世界表示；2026-12-07；世界模型。
- **官方链接：**[论文](https://arxiv.org/abs/2612.11483)。
- **相对上期：**全新。
- **核心贡献：**每个 latent slot 对应固定 3D cell，以同一套 ray-to-cell bias 控制多视角写入和新视角读取，不增加可学习参数。
- **关键结果：**CLEVR-TR 的 500-token 模型提升 3.04dB；MultiShapeNet 六个配置提升 0.70—1.08dB。仍主要是合成场景结果。
- **Coding 接口：**空间寻址使 token 可以被区域屏蔽、替换和调试，为对象级编辑与持久世界状态提供接口。
- **成熟度 / 证据 / 评级：**研究原型，无公开实现证据。**中 / 可读**。

## 4. 数字人 / 虚拟形象能力进展

- **生成与驱动：**Vidu S3 是本期唯一达到完整工程栈级别的新增。它把语音、文本、人物设定、参考物体与直播视频统一接入持续生成会话，不再局限于音频驱动口型。
- **3D/4D 表示：**WorldBind 用共享 XYZ 显式绑定人物外观、动作和镜头；它更接近虚拟制作的 4D 角色合成器，而非传统 talking head。
- **实时交互：**Vidu 支持会话中断、参考图更新和实时视频输出，但官方约 2.3 秒端到端延迟仍属于“可对话流式视频”，不是游戏角色所需的逐帧低延迟。
- **音视频与情感：**官方展示自然语音、口型和情绪，但缺少独立第三方的情感、多语言、抢话和长会话身份稳定性测试。
- **工程部署：**S3-Director 管理对话与提示，S3-Engine 承担视频推理和编码，Studio/RTC 面向客户端；这一拆分比单一 notebook 更接近真实产品。
- **安全与身份治理：**社区许可证含 AUP，托管服务有内容审核；未见肖像授权凭证、水印、撤销机制或深伪检测接口的新证据。

**产品判断：**直播、导购和虚拟讲解已可进入受控试点；大规模客服、陪伴和社交仍需验证并发成本、长会话漂移、内容审核与身份授权。

## 5. 世界模型进展

- **架构与训练：**Atlas 将重建和生成统一成相机条件视图预测；Spatial Bottleneck 则说明场景 latent 的容量之外，还必须有稳定空间地址。
- **可控 / 可玩生成：**WorldRender 让引擎 proxy 决定布局与相机，视频模型负责材质和外观，控制来源比纯文本更可验证。
- **长时与物理一致性：**WorldRender 用 proxy depth 找回历史外观；Short Hops 通过图搜索避免长 rollout。两者都将长时问题拆给外部结构，而不是无限扩大视频上下文。
- **空间表示：**Atlas 的 posed images、WorldBind 的 XYZ、WorldRender 的 proxy 和空间 bottleneck 都在回归显式几何。
- **机器人 / 游戏 / 仿真：**Short Hops 适合规划；WorldRender 适合生成式游戏的数据和渲染层；Atlas 更偏空间重建与内容生产，尚未证明可作为 action-conditioned 物理模拟器。
- **实时部署与评测：**本期没有新的低延迟世界模型运行时。评测重点开始从 FVD 转向相机遵循、回访一致性、输入保持、远目标成功率和绝对计算成本。

## 6. Coding × 新型互动作品

### 链路一：可打断的生成式数字主播

**Vidu S3 Avatar → Director＋WebSocket/RTC＋H.264 → 语音、评论和商品图实时改变表演 → 直播、电商、客服**

代码负责 ASR/LLM、商品库存、评论事件、审核和会话状态；生成模型负责口型、表情、身体、镜头与参考物体交互；RTC 负责传输。代码、权重和 API 已存在，但规模并发成本未披露。

### 链路二：代码世界的写实渲染器

**WorldRender 多级 proxy → Blender/Unreal 场景程序＋历史帧检索 → 可回访且外观一致的探索视频 → 游戏、互动电影、虚拟导览**

代码维护碰撞、对象状态、路线和相机；传统引擎提供真实深度；视频模型生成写实外观。数据和方法有论文证据，完整开放运行时仍待核验。

### 链路三：单图生成可编辑虚拟片场

**HoloCode＋Code-Any-Shape → Blender Python/GeoFunc → 对象可选、可缩放、可换材质的 3D 场景 → 影视预演、展览、品牌空间**

资产模型生成单体几何，Arranger 编写布局，Refiner 根据渲染反馈修复穿插；传统渲染器执行并验收。已有论文 demo，尚非开箱即用产品。

### 链路四：角色、动作与镜头的 4D 编排

**WorldBind → Blender agent＋共享 XYZ 对应 → 同一角色执行新动作并接受新镜头 → 互动短片、虚拟制作、游戏过场**

代码负责世界坐标、角色选择和相机路径；视频模型负责身份与外观连续性；Blender 提供可编辑预览。项目有演示，代码未开放。

### 链路五：长任务的“图搜索＋短时想象”

**Short Hops → 离线经验图＋waypoint planner＋短时 JEPA → 长距离任务不依赖不稳定 rollout → 机器人、训练 NPC、教育模拟**

传统图搜索保证全局可达性，世界模型只处理局部动力学，执行器处理控制与碰撞。现有证据来自研究环境，工业应用属于本报告推断。

### 链路六：生成内容的自动质量门

**PALA＋Revelio → 物理评分器/稀疏 edit map/任务队列 → 先淘汰物理错误、再局部修复 → 广告、训练数据、虚拟人素材流水线**

代码负责预算、候选并行、审核阈值和重试；生成模型负责候选与局部修改；传统合成工具负责最终交付。两项技术尚未形成公开产品集成。

## 7. 工业应用与成熟度矩阵

| 场景 | 代表进展 | 技术栈与互动机制 | 当前成熟度 | 成本/延迟 | 主要阻碍 | 证据 |
|---|---|---|---|---|---|---|
| 游戏 | WorldRender、Short Hops | proxy、状态机、图搜索、视频 renderer | 论文原型 | 未披露 | 在线速度、错误恢复、资产许可 | [WorldRender](https://arxiv.org/abs/2612.11702) |
| 影视/虚拟制作 | WorldBind、HoloCode、Atlas | Blender、XYZ、相机 API、splat/mesh | demo＋正式 API | 未披露 | 代码未开放、镜头稳定性 | [Atlas](https://worldlabs.ai/blog/atlas-paper) |
| 直播与电商 | Vidu S3 | RTC、LLM、参考图、流式 Avatar | 开源原型＋正式 API | 官方约 2.3 秒；自托管 8 GPU | 并发成本、审核、肖像权 | [文档](https://www.vidu.com/vidu-stream/docs) |
| 品牌互动 | Vidu Editing、Revelio | 摄像头流、提示更新、局部编辑 | API 可用＋研究原型 | 未披露 | 多轮漂移、审核 | [Vidu API](https://platform.vidu.com/vidu-stream/doc/s3-editing/realtime/introduction) |
| 教育培训 | Atlas、Short Hops | 空间重建、规则图、局部规划 | API＋研究推断 | 未披露 | 事实正确性和可追责性 | [Short Hops](https://arxiv.org/abs/2612.11606) |
| 企业数字员工 | Vidu S3 | 知识库、LLM、TTS、Avatar、RTC | 客户试点条件已具备 | 约 2.3 秒为官方口径 | SLA、隐私、长会话稳定性 | [GitHub](https://github.com/shengshu-ai/Vidu-S3) |
| 陪伴与社交 | Vidu S3 | persona、记忆、可打断语音视频 | 产品原型 | 未披露 | 情感安全、依赖风险、身份盗用 | [产品页](https://www.vidu.com/vidu-stream) |
| 空间计算 | Atlas、WorldBind | posed views、双目/相机、splat、4D 合成 | API＋demo | 未披露 | 实时重建、设备算力 | [Atlas 报告](https://worldlabs.ai/papers/atlas.pdf) |
| 机器人/仿真 | Short Hops、Spatial Bottleneck | 经验图、JEPA、空间 latent、MPC | 研究原型 | 未披露 | sim-to-real、安全验证 | [Spatial Bottleneck](https://arxiv.org/abs/2612.11483) |

## 8. 可复现资源与开发者入口

| 资源 | 许可证 / 硬件 | 最小验证路径 | 建议 |
|---|---|---|---|
| [Vidu S3 GitHub](https://github.com/shengshu-ai/Vidu-S3)＋[权重](https://huggingface.co/GensPI/Vidu-S3) | 自定义社区许可证；实时 8×≥32GB GPU，CLI 4 GPU | 先运行 Avatar Mini 离线样例，再验证 Studio 会话中断和参考图更新 | **最高优先级**，但需要较大算力预算 |
| [Vidu S3 托管 API](https://platform.vidu.com/vidu-stream/doc/s3-avatar/realtime/steps/avatar-full-create) | 商业服务条款；按平台计费 | 创建会话、建立 WebSocket/RTC、测首帧和中断恢复 | 适合无 8 GPU 团队 |
| [Atlas API/工具入口](https://worldlabs.ai/) | 产品条款；价格与额度以控制台为准 | 2—3 张图重建场景，导出 splat/mesh，进入 Blender | 值得验证空间内容管线 |
| [WorldRender 论文](https://arxiv.org/abs/2612.11702) | 数据下载与许可证尚未核验 | 先在现有 Unreal 场景复刻“proxy depth→历史帧检索” | 等正式数据入口 |
| [Code-Any-Shape](https://arxiv.org/abs/2612.11712) | 代码/权重未核验 | 自建小型 GeoFunc 子集，测试 lint＋执行＋参数编辑 | 思路价值高，完整复现风险高 |
| [HoloCode](https://arxiv.org/abs/2612.11499) | 未核验开放实现 | 用 Blender Python 实现 Arranger→Render→Refiner 最小闭环 | 适合创作工具团队 |
| [WorldBind](https://arxiv.org/abs/2612.11686) | 未核验开放实现 | 用 Blender 输出 RGB＋XYZ guidance，测试角色/镜头对应 | 等代码后复现 |
| [Revelio](https://arxiv.org/abs/2612.11698) | 未核验开放实现 | 在现有视频编辑 DiT 上做“mask 外 latent 复制”消融 | 适合低成本局部编辑研究 |

## 9. 系统架构与技术趋势判断

明显升温的方向：

1. **代码成为生成内容的中间表示。**GeoFunc、Blender Python、轨迹程序和世界坐标比纯 prompt 更可执行、可编辑、可测试。
2. **确定性几何与生成渲染分层。**引擎保存对象、相机、碰撞与深度，视频模型负责难以手工制作的材质、光照和人物表演。
3. **外部记忆与图结构取代无限长 rollout。**WorldRender 检索历史视图，Short Hops 检索经验图，减少世界模型自回归漂移。
4. **实时产品开始交付完整运行时。**Vidu S3 的价值不只在模型，而在 Director、Engine、Studio、RTC、量化权重和 API 同时开放。
5. **生成预算成为可编程资源。**PALA 决定何时候选剪枝，Revelio 决定哪些 token 值得计算。

正在形成的复用架构是：

`用户目标/事件 → coding agent 生成场景与状态程序 → 传统引擎执行几何和规则 → 世界模型生成外观/表演 → verifier 检查物理、身份和状态 → 稀疏修复或重生成 → RTC/游戏引擎持续输出`

关键未解问题包括：单实例 GPU 成本、生产并发、跨小时身份和外观漂移、生成画面与程序状态冲突时的仲裁、可执行代码的沙箱安全、肖像授权、版权、第三方评测以及错误恢复。

需要降级看待的说法包括：把 8 GPU 的实时系统表述为普通单机可部署；把相机条件视图生成直接等同物理模拟；把项目页精选视频等同可复现系统；把作者 benchmark 领先等同真实生产质量。Atlas 的开放权重和 WorldRender 的开放数据目前都属于未来计划或尚未核验入口。

## 10. 论文精读候选

1. **[Atlas](https://worldlabs.ai/papers/atlas.pdf)**  
   值得读：把生成、重建、深度与 splat 统一为视图预测。重点读模型表示、RICE 相机编码、hierarchical rollout、Atlas-3D 和限制。复现风险是权重未发布、训练规模巨大。

2. **[WorldRender](https://arxiv.org/abs/2612.11702)**  
   值得读：直接连接 coding agent、3D proxy、长期记忆和视频渲染。重点读数据引擎、trajectory program、target-to-history memory tracing 和 revisit benchmark。风险是资源尚未实际开放。

3. **[Vidu S3](https://arxiv.org/abs/2612.05429)**  
   值得读：少见的模型与流式产品栈同时开放。重点读流式因果架构、MoE/量化、Avatar instruction following、延迟口径和 S3-Game。风险是复现需要多 GPU，论文结果主要由作者提供。

4. **[WorldBind](https://arxiv.org/abs/2612.11686)**  
   值得读：共享 XYZ 作为角色、动作和相机之间的显式接口。重点读 cross-time reprojection、RGB/XYZ conditioning 与六任务统一。风险是无公开代码，复杂场景对应错误仍难诊断。

5. **[Short Hops, Long Plans](https://arxiv.org/abs/2612.11606)**  
   值得读：对“延长世界模型 rollout 即可长时规划”的直接反例。重点读失败诊断、图边定义、latent distance 饱和和跨 JEPA 迁移。风险是环境较小、工业动力学更复杂。

## 11. 下周跟踪与可行动建议

持续跟踪：

1. Vidu S3 的社区复现能否在官方 8 GPU 配置外缩减到 4 GPU 或单机多卡。
2. Vidu 的 2.3 秒延迟是否包含 ASR、LLM、TTS、网络和解码，以及 P95/P99 表现。
3. Atlas 是否发布稳定 API schema、价格、速率限制和 Blender/Unity 示例。
4. WorldRender 数据、benchmark 与训练代码何时真正可下载。
5. WorldBind、HoloCode、Code-Any-Shape 是否开放代码、模型和许可证。
6. Vidu S3-Game 是否像 Avatar/Editing 一样提供公开权重和运行时。
7. 生成式数字人的身份授权、水印和撤销接口是否补齐。
8. 长时世界评测能否同时检查程序状态、空间回访、物理因果与运行成本。

本周可动手实验：

1. **Vidu 托管 API 延迟审计**  
   目标：测量首帧、端到端、打断恢复和参考图切换延迟。组件：API、WebSocket/RTC 客户端、时间戳日志。难点：统一音频起点和渲染帧口径。成功判据：得到 P50/P95 及连续 20 分钟稳定性数据。

2. **代码场景→生成渲染最小闭环**  
   目标：验证 WorldRender/HoloCode 架构。组件：Blender Python、低模 proxy、深度/法线输出、一个可控视频模型。难点：像素与相机严格对齐。成功判据：修改一行对象 transform 后，画面按预期变化且未编辑对象保持稳定。

3. **短跳规划对照实验**  
   目标：比较长 rollout MPC 与经验图＋短时世界模型。组件：PushT 或二维导航环境、离线轨迹、图搜索、短时预测器。难点：图邻接和 waypoint 可达性。成功判据：远目标成功率提高且世界模型调用次数下降。

4. **数字人局部编辑保护实验**  
   目标：验证 Revelio 思路能否降低换装时的人脸漂移。组件：现有视频编辑模型、人脸保护 mask、latent paste、身份相似度指标。难点：VAE 重建仍会改变 mask 外像素。成功判据：服装变化成功，同时身份分数和背景误差优于全帧重生成。
