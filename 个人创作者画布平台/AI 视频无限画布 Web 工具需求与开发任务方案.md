> 文档状态：可进入原型与技术验证  
> 产品定位：面向个人创作者的可视化 AI 导演桌  
> 规划范围：MVP → Beta → 商业化  
> 3D 导演策略：首版只预留模型与接口，不实现 3D 编辑器

## 1. 背景与目标

AI 视频创作通常分散在提示词、素材管理、图片生成、视频生成、分镜和剪辑工具中，创作者需要频繁下载、命名、搬运和追溯素材。本产品以无限画布作为统一工作空间，将创意、参考素材、生成过程和镜头组织放在同一空间，并最终收敛为可预览、可导出的故事板。

产品借鉴以下范式，但不以逐项复制任何单一平台为目标：

- Figma、FigJam、Miro：无限画布、分组和空间组织。
- ComfyUI：输入、参数、输出和生成来源可追溯。
- Flora、Freepik Spaces、Adobe Firefly Boards：生成式视觉画布与结果分支。
- Runway、Krea、LTX Studio：AI 视频、镜头和故事板流程。
- Spline、Blender、Unreal：仅借鉴 Scene、Camera、Shot 的导演心智；首版不实现专业 3D 能力。

### 1.1 产品目标

1. 用一个 Web 工作区完成“创意 → 素材 → 生成 → 分镜 → 预览 → 导出”。
2. 每个生成结果均可回溯模型、参数、输入素材和历史尝试。
3. 用卡片和连线表达关系，避免把产品做成需要编程知识的复杂节点工具。
4. 优先服务个人创作者，控制学习成本、推理成本和开发复杂度。
5. 为未来 3D 导演能力保留兼容结构，但不让未验证的需求拖慢 MVP。

### 1.2 非目标

首版不做：

- 实时多人协作、评论、多人光标和 CRDT。
- ComfyUI 级任意 DAG、插件市场或用户代码执行。
- Premiere、DaVinci 或 After Effects 级多轨 NLE。
- 本地模型部署、自建 GPU 推理集群。
- 3D 视口、模型导入、材质、骨骼、动画、物理或渲染。
- 移动端完整编辑、团队空间和企业权限。
- 无人确认即可批量消耗额度的全自动成片 Agent。

## 2. 用户与核心场景

### 2.1 目标用户

- 独立短视频、MV、广告和故事片创作者。
- 希望用 AI 快速探索视觉方向、制作分镜和生成镜头的导演或编剧。
- 不熟悉节点编程和专业 3D 软件，但需要可控、可追溯创作流程的用户。

### 2.2 核心用户任务

1. 收集文字、图片、视频和灵感参考。
2. 并行尝试多个提示词、模型参数或视觉方向。
3. 从结果中选择版本，并继续生成变体或视频。
4. 将采用素材组织为 Shot，调整镜头顺序和时长。
5. 预览故事节奏并导出 MP4。
6. 重新打开项目时恢复画布、关系和任务记录。

### 2.3 MVP 主流程

text

`创建项目   → 输入创意或上传参考素材   → 在画布上组织文本、图片和镜头卡片   → 文生图/图生图   → 选择图片并发起图生视频（可选文生视频）   → 选择镜头采用版本   → 添加到故事板并调整顺序、时长   → 单轨预览   → 异步导出 MP4 或下载单项素材`

## 3. 产品原则

1. **画布即项目主页**：素材、过程和结果不被拆散到多个孤立页面。
2. **默认简单，高级参数渐进呈现**：节点卡片展示核心信息，属性面板承载详细参数。
3. **生成采用分支而非覆盖**：修改参数后保留原结果和来源关系。
4. **关系可追溯但不自动执行**：连线表达输入、引用或顺序；生成必须由明确操作触发。
5. **故事板是画布的出口**：自由探索最终应能进入稳定的镜头序列。
6. **成本透明**：发起生成前展示预估消耗，运行中显示队列和进度，失败可诊断。
7. **能力由模型驱动**：界面只显示当前模型实际支持的参数，不假设不同供应商能力一致。

## 4. 信息架构

### 4.1 首页

- 最近项目。
- 新建、重命名、归档项目。
- 模板入口（Beta）。
- 运行任务和额度概览。

### 4.2 项目工作区

- 顶部：项目名称、保存状态、撤销/重做、导出。
- 左侧：节点创建、上传素材、项目素材库。
- 中央：无限画布。
- 右侧：节点属性、生成参数、版本与来源。
- 底部：故事板/轻量时间轴，可折叠。

### 4.3 任务中心

- 排队中、运行中、失败和已完成任务。
- 进度、消耗、失败原因、取消和重试。

### 4.4 设置与后台

- 用户设置、模型使用条款和数据处理说明。
- 内部后台：任务诊断、供应商状态、用量和异常处理。

## 5. 分阶段功能范围

## 5.1 MVP：验证完整创作闭环

建议周期 12–16 周，4–6 人小团队。

### 项目与画布

- 登录及个人 Workspace。
- 项目创建、打开、重命名、归档和恢复。
- 每项目一个主画布。
- 平移、缩放、框选、多选、拖拽。
- Text、Image、Video、Generation、Shot、Group 节点。
- 复制、删除、锁定、分组、基础对齐和有向连线。
- 撤销、重做、自动保存和视口恢复。
- 属性面板、快捷键和基础小地图。

### 素材与媒体

- JPG、PNG、WebP、MP4 上传。
- 文件类型、大小、像素和视频时长校验。
- 缩略图、视频代理文件和媒体元信息。
- 项目素材库和安全下载。
- 软删除、引用检查及延迟回收。

### AI 生成

- 至少一个图片生成能力：文生图，图生图按供应商能力决定。
- 至少一个视频生成能力：优先图生视频，文生视频由技术验证决定。
- 提示词、负面提示词、宽高比、时长等有限参数。
- 模型能力描述与动态参数面板。
- 排队、执行、进度、取消、失败、超时和重试。
- 结果集合、采用版本、变体和完整来源追溯。
- 生成前成本估算，生成后内部用量记录。

### Shot、故事板与交付

- Shot 名称、描述、时长、状态、备注和采用资产。
- 拖拽调整故事板顺序。
- 单轨预览、基础画面适配和有限转场。
- 固化导出清单后异步生成 MP4。
- 下载图片、视频和导出结果。

### 平台保障

- 单任务和单用户并发限制。
- 内容安全、上传安全和资源级鉴权。
- 结构化错误码、任务诊断后台和基础告警。
- 数据库备份和恢复演练。

## 5.2 Beta：提高效率、复用和留存

MVP 验证后预估 6–10 周：

- 多图片/视频模型和统一模型路由。
- 批量生成、结果对比、变体、扩图和风格延续。
- 项目模板和 Shot 模板。
- 脚本拆解为待确认 Shot 草稿。
- 角色、地点和风格参考资产，支持跨镜头复用。
- 素材搜索、项目快照和恢复。
- 后台生成完成通知。
- 只读分享链接。
- 基础字幕或背景音乐，根据 MVP 反馈择一进入。
- Scene、Camera 占位节点及 Shot 关联；仍不提供 3D 编辑能力。

## 5.3 商业化阶段

- 免费试用、订阅、用量包和套餐权益。
- 额度预占、结算、失败返还和账单明细。
- 套餐级并发、存储、分辨率、模型和水印策略。
- 供应商成本路由、故障降级与账单对账。
- 分享权限、数据保留、删除和隐私策略。
- 客诉、争议任务和异常补偿后台。
- 团队空间、专业时间线、3D 导演和插件能力均需独立验证后立项。

## 6. 核心功能需求与验收

### FR-01 项目管理

- 用户可创建、重命名、归档和恢复项目。
- 默认列表不显示已归档项目。
- 所有访问执行资源级鉴权，禁止通过 ID 推断他人资源。

**验收**：账号 A 无法读取、修改或签名下载账号 B 的任何项目资产。

### FR-02 无限画布

- 支持节点创建、移动、多选、框选、复制、删除、分组和连线。
- 保存节点位置、尺寸、层级、分组、边及视口。
- 节点移动采用本地交互和防抖保存，不逐帧写数据库。
- 撤销/重做覆盖创建、移动、删除、连线和属性修改。

**验收**：刷新后完整恢复；300 个混合节点下拖拽、缩放达到可接受流畅度；保存失败有明确提示且本地草稿可恢复。

### FR-03 素材上传

- 使用预签名 URL 直传对象存储。
- 上传完成并通过处理后，资产状态才进入 `READY`。
- 图片/视频节点优先加载缩略图或代理文件。

**验收**：非法文件不进入可访问状态；被 Shot 或 Generation 引用的资产不能被静默物理删除。

### FR-04 AI 生成节点

- 生成节点可绑定文字和素材输入。
- 参数面板根据模型能力动态显示。
- 每次重新生成创建新的 Attempt 或派生 Generation，不覆盖历史。
- 输出可选择为采用版本，可继续创建变体。

**验收**：任意结果均可查看模型、提示词、参数、输入资产、尝试记录和输出；重复点击不会创建重复收费任务。

### FR-05 任务状态与异常

- 支持验证、排队、提交、运行、结果处理、成功、取消、失败、超时和重试。
- 通过 SSE 更新状态，断线重连后补齐最新状态。
- 错误分为用户输入、额度、内容安全、供应商和平台错误。

**验收**：供应商重复/乱序回调不会使终态回退；任务超时后释放并发；用户看到可操作提示而不是供应商原始错误。

### FR-06 Shot 与故事板

- 一个 Shot 可引用选中的图片或视频资产。
- 同一资产可被多个 Shot 引用。
- 用户可调整镜头顺序、时长、备注和基础转场。

**验收**：刷新后顺序一致；缺少采用资产的 Shot 明确标记且阻止导出；预览顺序与导出清单一致。

### FR-07 预览与导出

- 轻量预览仅提供单轨镜头串联，不做专业剪辑。
- 创建导出任务时固化 Storyboard 版本和 Manifest。
- 导出异步执行，展示进度、失败阶段和重试入口。

**验收**：导出期间修改故事板不会改变当前任务；成功文件可被常见浏览器和播放器播放；失败不产生可下载的损坏成品。

### FR-08 3D 扩展占位

- 数据层支持 Scene、Camera 和 ShotBinding。
- 画布可在 Beta 显示 Scene/Camera 占位节点。
- 不可用能力返回稳定的 `CAPABILITY_NOT_AVAILABLE`，不展示为可执行操作。

**验收**：占位关系保存、恢复和 schema 往返不丢失；不加载 Three.js、Babylon.js 或其他 3D 引擎。

## 7. 推荐技术架构

### 7.1 总体架构

采用“模块化单体 API + 独立异步 Worker”，首版不拆大量微服务。

text

`Next.js Web   ├─ Infinite Canvas   ├─ Inspector / Asset Library   ├─ Storyboard / Preview   └─ SSE Task Updates           │ API/BFF（TypeScript）   ├─ Auth / Project / Canvas   ├─ Asset   ├─ Generation Orchestrator   ├─ Storyboard / Export   └─ Usage / Entitlement           │ PostgreSQL + Redis Queue + Object Storage/CDN           │ Workers   ├─ Provider Adapter Worker   ├─ Media Metadata/Proxy Worker   └─ FFmpeg Export Worker           │ External AI Providers`

### 7.2 推荐选型

- Web：TypeScript、React、Next.js。
- 画布：优先用 React Flow 类成熟节点画布做技术验证；自由绘制成为核心后再评估 Konva/Fabric。
- 状态：Zustand + TanStack Query；IndexedDB 仅作本地草稿缓冲。
- API：TypeScript + NestJS/Fastify，保持全栈语言一致。
- 数据库：PostgreSQL。
- 队列与限流：Redis + BullMQ 或同类方案。
- 存储：S3 兼容对象存储 + CDN。
- 媒体：FFmpeg Worker。
- 状态推送：SSE；MVP 不需要 WebSocket 协同协议。
- 部署：托管数据库、Redis、对象存储和容器平台；MVP 不要求 Kubernetes。
- 可观测：结构化日志、trace ID、任务指标和报警。

### 7.3 模块边界

- **Canvas**：画布文档、节点、边、视口、版本和自动保存；不调用模型。
- **Asset**：上传签名、元信息、代理文件、访问授权和生命周期。
- **Generation**：能力校验、创建任务、成本估算、队列和状态聚合。
- **Provider Adapter**：隔离供应商请求、轮询、回调、取消和错误差异。
- **Storyboard**：Shot、排序、采用资产和预览配置。
- **Export**：固化 Manifest、生成 FFmpeg 计划、异步输出 Asset。

### 7.4 Provider Adapter 契约

text

`validate(request) estimate(request) submit(request) -> providerJobId poll(providerJobId) cancel(providerJobId) normalizeResult(response) normalizeError(error)`

模型能力描述至少包括：

text

`supportsTextToImage supportsImageToImage supportsTextToVideo supportsImageToVideo supportsNegativePrompt supportedAspectRatios durationRange maxInputAssets supportsSeed supportsCancellation supportsWebhook`

## 8. 核心数据模型

所有核心实体使用 UUID/ULID，并包含 `created_at`、`updated_at`、`deleted_at` 和 `schema_version`。

### 8.1 Project 与 Canvas

- `Workspace(id, type, owner_user_id, name)`
- `Project(id, workspace_id, name, status, aspect_ratio, default_fps, default_resolution, settings_json)`
- `Canvas(id, project_id, current_version, document_json, viewport_json)`

画布采用“版本化文档 + 业务投影索引”：布局和展示属性写入 `document_json`，需要检索的节点类型、Asset、Generation、Shot 关系写入结构化表。保存携带 `base_version`，服务端乐观锁；首版不引入 CRDT。

### 8.2 画布图

`CanvasNode`：

- `id, canvas_id, kind`
- `position_x, position_y, width, height, z_index`
- `parent_node_id`
- `business_ref_type, business_ref_id`
- `properties_json, schema_version`

节点类型：

- `TEXT`
- `IMAGE_ASSET`
- `VIDEO_ASSET`
- `GENERATION`
- `SHOT`
- `GROUP`
- `SCENE_3D_PLACEHOLDER`
- `CAMERA_3D_PLACEHOLDER`

`CanvasEdge` 关系类型：

- `INPUT_TO`
- `GENERATED_FROM`
- `REFERENCES`
- `SEQUENCE_BEFORE`
- `BELONGS_TO_SCENE`
- `SHOT_USES_CAMERA`

### 8.3 Asset

- 类型：`IMAGE | VIDEO | AUDIO | DOCUMENT | EXPORT`
- 来源：`UPLOAD | GENERATED | DERIVED | EXPORT`
- 状态：`UPLOADING | PROCESSING | READY | FAILED | DELETED`
- 字段：存储 Key、MIME、大小、宽高、时长、校验和、缩略图、代理文件和 metadata。

画布节点删除不等于物理删除资产；引用清空后由延迟清理任务回收。

### 8.4 Generation

- `Generation`：用户生成意图、模型、提示词、标准化参数、能力版本、状态、估算/最终成本、幂等键。
- `GenerationInput`：输入资产、角色、次序和快照。
- `GenerationAttempt`：每次供应商尝试、Provider Job ID、时间、请求/响应摘要、错误和可重试标记。
- `GenerationOutput`：Attempt 对应的输出 Asset、安全状态和次序。

生成类型：

- `TEXT_TO_IMAGE`
- `IMAGE_TO_IMAGE`
- `TEXT_TO_VIDEO`
- `IMAGE_TO_VIDEO`
- `STORYBOARD_EXPORT`

### 8.5 Storyboard 与 Shot

- `Storyboard(id, project_id, name, version)`
- `Shot(id, storyboard_id, scene_id?, camera_id?, title, description, order_key, duration_ms, selected_asset_id, status, transition_in, transition_out, notes_json)`
- `ExportJob(id, storyboard_id, storyboard_version, manifest_json, status, progress, output_asset_id, settings_json, error_code)`

### 8.6 3D 预留模型

`Scene`：

json

`{   "schemaVersion": 1,   "coordinateSystem": "Y_UP",   "unit": "meter",   "entities": [],   "environment": null }`

`Camera` 预留 `transform_json` 和 `lens_json`，首版不提供编辑器。

领域接口预留：

text

`SceneRuntime   load(sceneDocument)   validate(sceneDocument)   getCamera(cameraId)   evaluateShot(shotId)   renderPreview(request)`

首版只校验版本和基础结构，`renderPreview` 固定返回能力不可用。

## 9. 生成任务状态机

text

`DRAFT → VALIDATING → QUEUED → SUBMITTING → RUNNING       → PROCESSING_OUTPUT → SUCCEEDED  VALIDATING → BLOCKED 运行阶段 → CANCEL_REQUESTED → CANCELLED 可重试失败 → RETRY_WAIT → QUEUED 不可恢复失败 → FAILED 超时 → TIMED_OUT`

关键规则：

1. 创建任务必须有幂等键。
2. 重试创建新 Attempt，不覆盖旧记录。
3. Webhook 校验签名、事件去重，并禁止终态回退。
4. 自动重试仅用于限流、平台瞬时错误和供应商明确可重试错误。
5. 参数非法、额度不足和内容安全拒绝不自动重试。
6. 输入参数、模型能力版本和输入素材快照必须固化。
7. 任务成功但取消请求已发出时，应保留结果；展示及计费规则在商业化前冻结。

标准错误码：

- `USER_INPUT_INVALID`
- `INPUT_ASSET_NOT_READY`
- `QUOTA_INSUFFICIENT`
- `CONTENT_REJECTED`
- `PROVIDER_RATE_LIMITED`
- `PROVIDER_UNAVAILABLE`
- `PROVIDER_JOB_FAILED`
- `PROVIDER_RESULT_INVALID`
- `OUTPUT_DOWNLOAD_FAILED`
- `OUTPUT_PROCESSING_FAILED`
- `PLATFORM_TIMEOUT`
- `CANCEL_NOT_SUPPORTED`
- `INTERNAL_ERROR`

## 10. 开发 Epic 与任务

## E0 产品与技术验证（第 1–2 周）

- 冻结 MVP 流程、页面线框和非目标。
- 对比候选画布库，验证 500 个简单节点性能。
- 验证 1 个图片、1 个视频供应商的提交、轮询、回调和取消。
- 验证对象存储直传、视频代理和跨域播放。
- 验证 FFmpeg 使用 10 个测试镜头导出 MP4。
- 形成模型能力矩阵、单位成本和限流风险表。
- 初始化 monorepo、CI、环境和可观测基础。

**退出标准**：关键选型有可复现验证；模型和媒体主链路可行；明确首版日成本上限。

## E1 账户、项目与权限（第 3–4 周）

- 登录和会话管理。
- 自动创建个人 Workspace。
- 项目 CRUD、归档和恢复。
- 项目、资产和任务资源级鉴权。

**验收**：用户只能访问自己的项目；会话失效时本地未保存草稿不会无提示丢失。

## E2 无限画布（第 3–6 周）

- 平移、缩放、视口恢复。
- Text、Image、Video、Generation、Shot、Group 节点。
- 选择、多选、拖拽、复制、删除、分组、锁定和连线。
- 撤销/重做、快捷键和属性面板。
- 自动保存、乐观锁、断网恢复及 schema 迁移。

**依赖**：E1。可与 E3 并行。

## E3 素材与媒体管线（第 3–6 周）

- 预签名直传、进度和失败重试。
- 类型、大小、时长和安全校验。
- 元信息、缩略图和视频代理文件。
- 素材库、安全下载、软删除和延迟回收。

**依赖**：E1、E0 媒体验证。

## E4 生成编排（第 5–9 周）

- Provider Adapter 与能力描述。
- Generation、Input、Attempt、Output 模型。
- 状态机、队列、并发限制、超时和退避。
- 图片及视频供应商接入。
- Webhook/Polling、取消、错误归一化和 SSE。
- 成本估算、内部用量记录、内容安全和任务诊断后台。

**依赖**：E1、E3；可与 E2 基础节点并行开发。

## E5 生成画布体验（第 7–10 周）

- 生成节点及动态参数面板。
- 输入节点连接和角色校验。
- 运行/失败/完成状态。
- 多输出结果、采用版本、复制配置、变体和来源查看。

**依赖**：E2、E3、E4。

## E6 Shot、故事板与预览（第 9–12 周）

- Shot 实体和画布节点。
- 采用资产、镜头状态和备注。
- 故事板排序、版本和轻量单轨播放器。
- 基础时长、画面适配和有限转场。

**依赖**：E2、E3；完整 AI 镜头体验依赖 E5。

## E7 导出与下载（第 11–14 周）

- 不可变 Export Manifest。
- FFmpeg 导出队列和 Worker。
- 分辨率、FPS 和画面适配配置。
- 进度、失败、重试、产物入库和下载。
- 过期导出产物清理。

**依赖**：E3、E6、E0 导出验证。

## E8 3D 能力预留（第 11–13 周）

- 定义 Scene、Camera、ShotBinding schema。
- schema 版本、迁移和 round-trip 测试。
- `SceneRuntime` 接口和不可执行实现。
- Shot 可选关联 Scene/Camera。
- Scene/Camera 占位节点放在 Beta；MVP 可仅实现数据模型。

**依赖**：E2、E6；不阻塞 E4、E5 和 E7。

## E9 质量、安全与可观测（全程）

- 日志、trace ID、队列和供应商监控。
- 错误告警、死信任务和人工诊断。
- 限流、上传防护、Webhook 防重放和密钥管理。
- 数据备份、恢复演练、隐私删除和对象清理验证。
- 依赖及容器安全扫描。

## E10 Beta 创作效率

- 模板、脚本拆 Shot 草稿。
- 角色/地点/风格参考资产。
- 批量生成、结果对比、快照和恢复。
- 分享链接、通知和素材搜索。

## E11 商业化

- 套餐、权益、额度账本和预占。
- 成功结算、失败释放、取消结算。
- 支付订阅、用量明细、供应商对账。
- 并发/分辨率/水印权益、退款和补偿后台。

## 11. 优先级与依赖路径

text

`E0 → E1 → (E2 + E3) → E4 → E5 → E6 → E7 → MVP 上线`

- E9 横向覆盖全部阶段。
- E8 只做数据模型和接口，不进入 3D 实现。
- E10 必须基于 MVP 使用反馈，不应抢占 P0 资源。
- E11 在模型成本、用户留存和导出转化获得验证后实施。

### 延后能力的立项条件

|能力|启动条件|
|---|---|
|实时协作|显著比例用户需要共同编辑同一项目|
|专业时间线|单轨预览无法满足主要交付场景|
|3D 导演|用户研究证明空间调度显著提高成片效率或控制力|
|插件生态|核心领域模型稳定且出现明确第三方集成需求|
|自托管模型|成本或隐私需求达到明确商业阈值|
|自动成片 Agent|手动流程已稳定、可测、可解释，且有防误消费机制|

## 12. 非功能指标

### 性能

- 项目列表 API P95 < 500ms。
- 常规画布读取 P95 < 1s。
- 标准桌面网络首个可交互时间 < 3s。
- 300 个混合节点拖拽目标 45–60 FPS。
- 自动保存防抖 1–3 秒。
- 任务状态传播 P95 < 5 秒。
- 大视频直传对象存储，不经过 API 中转。

### 可靠性

- 核心 API 月可用性目标 99.9%。
- Worker 至少一次投递，业务处理保持幂等。
- 长任务有心跳、超时和接管机制。
- 导出基于不可变 Manifest。
- 数据库每日备份，发布前完成恢复演练。

### 安全与隐私

- 所有资源查询执行所有权鉴权。
- 对象存储默认私有，使用短期签名 URL。
- Provider Webhook 验签、防重放、去重。
- 密钥存入 Secret Manager，日志不记录令牌、完整签名 URL和不必要的敏感输入。
- 产品条款明确第三方模型服务商的数据处理方式。

### 成本

- 视频生成前展示估算消耗。
- 用户并发和自动重试次数设上限。
- 缩略图、代理视频和导出产物设置生命周期。
- 画布只加载预览文件，不并发拉取全部原始视频。
- MVP 不建设 Kubernetes、GPU 集群、CRDT 和复杂微服务。

## 13. 测试与发布门禁

### 13.1 单元与契约测试

- 任务状态机合法转移。
- 模型参数能力校验与错误归一化。
- Shot 排序和 Export Manifest。
- 画布及 3D 占位 schema 迁移。
- Asset 引用和清理规则。
- Provider Adapter 模拟服务与契约测试。

### 13.2 集成测试

- PostgreSQL 乐观锁和事务。
- 队列重投与 Worker 幂等。
- 签名上传和授权下载。
- Webhook 重复、乱序和延迟。
- SSE 断线重连。
- FFmpeg 处理不同编码、FPS 和分辨率。

### 13.3 P0 端到端场景

1. 新用户创建项目并保存文本节点。
2. 上传图片，刷新后恢复。
3. 文本生成图片并选择采用结果。
4. 图片生成视频并绑定 Shot。
5. 多个 Shot 排序、预览和导出。
6. 生成失败后重试成功。
7. 重复点击不产生重复任务。
8. 取消运行中任务。
9. 刷新后继续看到任务状态。
10. 删除仍被引用的资产。
11. 跨账号访问被拒绝。
12. 导出期间修改故事板不影响当前导出。

### 13.4 故障与性能测试

- API 在任务入队后重启。
- Worker 在供应商提交后、保存响应前中断。
- 供应商无响应、重复回调或输出 URL 过期。
- Redis 短时不可用、对象上传中断、FFmpeg 遇到损坏视频。
- 100/300/500 节点画布基准。
- 10/30/100 Shot 导出压力。

### 13.5 发布门禁

- P0 E2E 全通过，无未解决高危安全问题。
- 上传、生成、导出三条主链路有指标、日志和告警。
- 备份恢复演练通过。
- 模型供应商失败场景经过演练。
- 成本上限和并发限制已启用。
- 内部人员可按 User、Project、Generation、Attempt 定位完整链路。

## 14. 里程碑

|里程碑|周期|结果|
|---|--:|---|
|M0 需求与技术验证|第 1–2 周|原型、选型、能力矩阵、成本和风险结论|
|M1 项目/画布/素材|第 3–6 周|可创建项目、上传素材、组织并恢复画布|
|M2 AI 图片闭环|第 7–9 周|从输入到图片结果、追溯、重试完整可用|
|M3 视频与故事板|第 10–12 周|生成镜头、选择版本、排序和预览|
|M4 导出与 MVP|第 13–16 周|MP4 导出、灰度、监控和成本控制|
|M5 Beta|第 17–24 周|模板、参考资产、批量生成、分享和快照|
|M6 商业化|第 25 周后|套餐、额度、支付、对账和成本路由|

## 15. 成功指标

### 激活

- 首次会话成功生成图片的用户比例。
- 首次会话创建至少 3 个节点的用户比例。
- 首次成功生成耗时。

### 创作闭环

- 创建 Shot 的项目占比。
- 完成视频生成、故事板预览和导出的项目占比。
- 生成资产被 Shot 采用的比例。

### 质量与成本

- 图片、视频和导出任务成功率。
- 自动保存失败率和重试后成功率。
- 每个激活用户、每个导出项目的平均推理成本。
- 无结果失败任务成本占比。

### 留存

- 7 日内重新打开项目的用户比例。
- 7 日内再次发起生成或继续编辑的用户比例。

不建议仅用生成次数衡量成功；高生成量可能只代表无效尝试和成本浪费。

## 16. 开发前必须冻结的决策

1. 首发地区及可用模型供应商。
2. 首版视频能力以图生视频为主，还是同时支持文生视频。
3. 单项目素材、节点、视频时长和存储上限。
4. 导出分辨率、FPS、最大成片时长和转场集合。
5. 内测额度、平台每日成本上限和用户并发数。
6. 供应商是否可使用输入内容改进模型，以及对应用户授权。
7. 内容安全拒绝、申诉和人工支持路径。
8. 音频和字幕进入 Beta 还是独立立项。
9. 任务成功与取消竞争时的展示和计费规则。
10. Shot 与画布节点关系：推荐一个 Shot 可被多个视图节点引用。

## 17. 建议团队配置

- 1 名产品/交互设计复合角色。
- 1–2 名前端工程师。
- 1–2 名后端或全栈工程师。
- 1 名媒体、AI 接入或基础设施工程师，可由后端兼任。
- QA 由研发共同承担自动化，发布前引入专项测试支持。

执行策略：优先购买模型能力和托管基础设施；每阶段最多接入两个关键供应商；内部后台以可诊断为目标，不先建设完整运营平台。