<div align="center">
  <img src="assets/banner.png" alt="Awesome 漫剧 · 开源 AI 漫剧工具集合" width="100%" />
</div>

# 🎬 Awesome 漫剧 · 开源 AI 漫剧 / AI 短剧工具集合

> ## 📌 置顶推荐 · 洛书 AI Canvas（低价 AI 影视 / 漫剧创作工作台）
>
> **在线使用**：<https://canvas.luoshu.wavesbig.cn>
>
> 基于开源项目 [*ddcat-ai/open-ai-canvas*（影策）](https://github.com/ddcat-ai/open-ai-canvas) 二次开发，接入自有低价渠道 —— 无限画布 + 剧本分镜 + 多模态生成 + Agent 工作流，主打一个**便宜可用**。
>
> | 能力 | 规格 | 价格 |
> |---|---|---|
> | 视频生成 | 480p | **¥0.06 / 秒** |
> | 视频生成 | 768p | **¥0.12 / 秒** |
> | 视频超分 | 1K | **¥0.08 / 秒** |
> | 视频超分 | 2K | **¥0.16 / 秒** |
> | 图片生成 | gpt-image-2.6 | **¥0.10 / 张** |
>
> 🙏 **致谢原项目**：本项目站在 [ddcat-ai/open-ai-canvas](https://github.com/ddcat-ai/open-ai-canvas)（MIT 协议，2064⭐，官网 <https://yingce.tv>）的肩膀上，感谢原作者开源。此处致谢原项目与自家部署版本，两者请勿混淆。

> 中文世界最全的开源漫剧工具地图：**按生产流水线分类 · License 红绿灯 · 数据每周自动刷新**

<!-- manyu:meta -->
📊 收录 **347** 个项目 ｜ 数据更新于 **2026-12-28** ｜ 由 GitHub Actions 每周自动刷新
<!-- /manyu:meta -->

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg)](./LICENSE)
[![Auto Refresh](https://img.shields.io/badge/data%20refresh-weekly-blue)](.github/workflows/refresh.yml)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](./CONTRIBUTING.md)

---

## 🧭 三步上手

| 你的需求 | 直接看 |
|---|---|
| 一句话 / 一个想法出片 | [火宝短剧](#一all-in-one-一站式平台) · [VideoClaw](#一all-in-one-一站式平台) |
| 手里有小说想改编漫剧 | [Toonflow](#一all-in-one-一站式平台) · [ArcReel](#一all-in-one-一站式平台) · [LumenX](#一all-in-one-一站式平台) · [网文改编专题](#四网文改编专题-征集中) |
| 想本地跑、数据不出本机 | [LocalMiniDrama](#一all-in-one-一站式平台) · [ComfyUI](#31-生图与角色一致性) 自建 |
| 只想补某一个环节 | 按 [生产流水线](#三生产流水线单环节工具) 找：生图 / 生视频 / 配音 / 翻译 / 合成 |

## 🚦 License 图例

| 标记 | 含义 |
|---|---|
| ✅ | 宽松协议（MIT / Apache-2.0 等），可自由商用 |
| 📚 | Copyleft（GPL / AGPL 等），可商用但有传染性，商用前读条款 |
| ⚠️ | 自定义协议或含 NC（禁商用）条款，**商用前必须读原仓库 LICENSE 原文** |
| ❌ | 无有效开源协议 / 明确仅限研究用途 |
| 🏢 | 超过 12 个月未更新，疑似停止维护 |

---

## 一、All-in-ONE 一站式平台

剧本到成片全流程覆盖，开箱即用。

<!-- manyu:table:allinone -->
| 项目 | ⭐ | 说明 | License |
|---|---|---|---|
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 91510 | 全球最大开源 AI 视频生产系统：12 条生产流水线、100+ 工具、Agent 驱动，一句话创意到成片 | 📚 AGPL-3.0 |
| [Toonflow-app](https://github.com/HBAI-Ltd/Toonflow-app) | 25543 | 无限画布 AI 视频创作平台：剧本创作、智能分镜、角色场景资产管理、生图生视频 | ✅ MIT |
| [huobao-drama](https://github.com/chatfire-AI/huobao-drama) | 18693 | 一句话生成完整短剧：剧本→分镜→视频→配音→FFmpeg 合成全自动 | ⚠️ CC BY-NC-SA |
| [waoowaoo](https://github.com/waooAI/waoowaoo) | 15142 | 工业级全流程 AI 影视生产平台，短片到真人级影视 | ⚠️ Elastic-2.0 |
| [dramaclaw](https://github.com/dramaclaw/dramaclaw) | 5210 | 通用 AIGC 视频引擎：剧本到成片一条流水线 | ⚠️ Elastic-2.0 |
| [Jellyfish](https://github.com/Forget-C/Jellyfish) | 7809 | 端到端生产工作台：章节脚本→分镜与关联资产 | ✅ Apache-2.0 |
| [ArcReel](https://github.com/ArcReel/ArcReel) | 7859 | 小说/剧本→角色场景道具资产→分镜→视频→剪映草稿 | 📚 AGPL-3.0 |
| [printfilm](https://github.com/yi1108/printfilm) | 7056 | 模板驱动 AI 短视频/漫剧平台（FastAPI），含计费与管理后台、开放 API | ✅ MIT |
| [moyin-creator](https://github.com/MemeCalculate/moyin-creator) | 4948 | AI 影视生产级工具，支持 Seedance 2.0，剧本到成片批量化 | 📚 AGPL-3.0 |
| [LocalMiniDrama](https://github.com/xuanyustudio/LocalMiniDrama) | 2748 | 纯 JavaScript 本地运行，数据零上传，支持 AI 真人剧+漫剧 | ✅ MIT |
| [AIComicBuilder](https://github.com/LingyiChen-AI/AIComicBuilder) | 2040 | AI 动态漫画生成器：脚本→分格→成片 | ✅ Apache-2.0 |
| [VideoClaw](https://github.com/HITsz-TMG/VideoClaw) | 1952 | AI 全自动化视频生成员工：一个想法→完整短剧/漫剧 | ✅ MIT |
| [lumenx](https://github.com/alibaba/lumenx) | 1578 | 阿里开源：小说文本→剧本分析→角色定制→分镜→动态漫剧视频 | ✅ MIT |
| [aid-studio](https://github.com/shijue-aid/aid-studio) | 2158 | 自托管 AI 短剧/动态漫画工作室，Docker/systemd 部署，多模型多供应商 | ✅ MIT |
| [OpenMontage](https://github.com/charliewwdev/OpenMontage) | 141 | 自托管AI短剧工坊：剧本→角色场景道具→分镜→视频→配音剪辑 | 📚 AGPL-3.0 |
| [ViMax](https://github.com/HKUDS/ViMax) | 13764 | Agentic 视频生成：导演 Agent 驱动，从想法到成片自动化 | ✅ MIT |
| [BigBanana-AI-Director](https://github.com/shuyu-labs/BigBanana-AI-Director) | 2522 | 工业级一站式 AI 短剧导演：定妆→搭景→分镜→成片全程可控 | ⚠️ 自定义（读原文） |
| [ai_story](https://github.com/xhongc/ai_story) | 2273 | AI 视频/动漫/漫剧自动化生成工具，故事输入成片输出 | ⚠️ 自定义（读原文） |
| [ai-fusion-video](https://github.com/Stonewuu/ai-fusion-video) | 1908 | 融光：基于 Agent 的全流程 AI 短剧/漫剧/视频创作平台 | ✅ MIT |
| [LingGuo-Drama](https://github.com/LingGuoAI/LingGuo-Drama) | 1728 | 灵果短剧 AI：一句话生成完整短剧/漫剧 | ⚠️ 自定义（读原文） |
| [infinite-creation](https://github.com/SwotAtmk/infinite-creation) | 538 | 提交小说/剧本，本地 ComfyUI 全流程出片 | ⚠️ 自定义（读原文） |
| [VideoAgent](https://github.com/HKUDS/VideoAgent) | 2274 | [EMNLP2026] "VideoAgent: All-in-One Agentic Framework for Vide… | ✅ MIT |
| [ai-shortVideo-pipeline](https://github.com/myccarl/ai-shortVideo-pipeline) | 853 | End-to-end AI short-video production pipeline. FastAPI orchest… | ✅ MIT |
| [TapCanvas](https://github.com/anymouschina/TapCanvas) | 765 | 面向 AI 影视、漫剧与多模态内容生产的 Agent 原生无限画布, 主推一键成片 agent，编排可控 | ✅ MIT |
| [Open-AI-Micro-Drama-Generator](https://github.com/Anil-matcha/Open-AI-Micro-Drama-Generator) | 633 | AI short drama & micro-drama video generator — turns any idea … | ⚠️ 自定义（读原文） |
| [AI-drama-pound](https://github.com/POUND0423/AI-drama-pound) | 679 | AI drama pound | ✅ MIT |
| [ViralForge](https://github.com/fendouai/ViralForge) | 611 | Agent-native viral video studio: deconstruct scripts, replicat… | ✅ Apache-2.0 |
| [aipdd-drama-agent](https://github.com/liujh0729-jpg/aipdd-drama-agent) | 529 | aipdd开源的集成画布与agent，实现短剧制作 | ⚠️ 自定义（读原文） |
| [motion-previs-studio](https://github.com/wassermanproductions/motion-previs-studio) | 404 | Open-source desktop app for AI-film motion, depth, pose, and c… | ✅ Apache-2.0 |
| [open-apex-drama](https://github.com/Sxuan-Coder/open-apex-drama) | 974 | 第三方红果短剧客户端，免登录、免广告、免费使用，支持真人剧、AI漫剧、AI短剧等多种短剧。支持Windows和安卓双端播放 | 📚 AGPL-3.0 |
| [Drama3-Studio](https://github.com/nkxx188/Drama3-Studio) | 493 | The simplest, most user-friendly Drama3 creation tool, deeply … | ✅ MIT |
| [OpenReels](https://github.com/tsensei/OpenReels) | 281 | Open-source AI pipeline that turns any topic into a publish-re… | ✅ MIT |
| [hongguo-android-cast](https://github.com/skydeadpeng/hongguo-android-cast) | 550 | 红果短剧（Hongguo Drama）+ 黄果漫剧（Huangguo）多端客户端：Android 手机 / Android … | 📚 GPL-3.0 |
| [juben](https://github.com/VanGong1999/juben) | 206 | multi-agent platform for short-drama planning, writing & evalu… | ✅ MIT |
| [MiniMaxH3-Studio](https://github.com/rookiestar28/MiniMaxH3-Studio) | 177 | Direct MiniMax H3 like a pro: Idea in, finished video out. A c… | ✅ Apache-2.0 |
| [hongguo-drama](https://github.com/jackotom/hongguo-drama) | 3759 | [暂停维护] 红果短剧桌面版 · 支持 M 系列 Mac、Intel Mac 和 Windows · 三来源搜索、播放、下载… | 📚 GPL-3.0 |
| [hongguoTV](https://github.com/N3urda/hongguoTV) | 3041 | 安卓 TV 红果短剧客户端 | 📚 GPL-3.0 |
| [hongguo-shortdramabox](https://github.com/kiroswu/hongguo-shortdramabox) | 841 | 红果短剧电脑版，非官方，极致小巧（约6M）、免安装、免登录、无广告、跨平台（支持Windows、MacOS和Linux）、跨… | ⚠️ 自定义（读原文） |
| [timeline-studio](https://github.com/chatman-media/timeline-studio) | 246 | Timeline Studio - Video Editing with AI | ✅ MIT |
| [HongGuoTV](https://github.com/ILikeVideo/HongGuoTV) | 195 | 红果TV：免费的 Android 电视短剧与漫剧客户端，支持可选登录、账号片单同步、点赞收藏、评论、彩色弹幕、全库搜索与遥控… | ⚠️ 自定义（读原文） |
| [vidbucks](https://github.com/eynalliomer/vidbucks) | 188 | Reference-to-video studio for AI coding agents: measures a ref… | ✅ MIT |
| [creatorhub](https://github.com/3441293738/creatorhub) | 5650 | 本地优先的 11 平台 AI 创作与矩阵工作台：采集监控与增长预警 → AI 文案拆解 → 视频二创无限画布 → 矩阵群发（… | ⚠️ 自定义（读原文） |
| [sielmi](https://github.com/Agions/sielmi) | 480 | sielmi 剧枢 — Rust Native + 6-Agent AI 影视叙事与剪映工程自动化创作桌面工作台 (Taur… | ✅ MIT |
| [luemi](https://github.com/Agions/luemi) | 141 | luemi · 映微 — 一字入微，声影成卷。全平台原生 AI 动态漫剧创作工作台（Flutter · OpenAI 兼容 … | ✅ MIT |
| [opentv](https://github.com/nexu-io/opentv) | 2732 | 🎬 Open-source Higgsfield & LibTV alternative — 200+ viral shor… | ✅ Apache-2.0 |
<!-- /manyu:table:allinone -->

## 二、🤖 编剧与 Agent Skills（漫剧圈新物种）

给 Claude Code / Codex 等 Agent 用的技能包，不装平台、直接在终端里排生产。

### 2.1 📝 编剧 / 网文改编

<!-- manyu:table:writing -->
| 项目 | ⭐ | 说明 | License |
|---|---|---|---|
| [webnovel-writer](https://github.com/lingfengQAQ/webnovel-writer) | 8298 | 基于 Claude Code 的长篇网文辅助创作系统：一致性与长程记忆 | 📚 GPL-3.0 |
| [human-writing](https://github.com/KKKKhazix/human-writing) | 5132 | 让 AI 写的中文读起来像一个具体的人，通用创作与改稿 Skill | ✅ MIT |
| [sepia](https://github.com/Nanako0129/sepia) | 4159 | 去 AI 味写作 Skill，任意 Agent 可装 | ✅ MIT |
| [screenwriting-skills](https://github.com/jtydhr88/screenwriting-skills) | 2438 | 专业影视编剧 Agent 技能集 | ✅ MIT |
| [short-drama](https://github.com/0xsline/short-drama) | 1797 | 专业短剧剧本创作：选题立项→分集撰写→质量自检→合规审核→海外 | ✅ MIT |
| [shanyin-screenwriting-master](https://github.com/Shanyin-ai/shanyin-screenwriting-master) | 1646 | 山音超级编剧：全格式影视编剧技能，1-3 分钟到长剧全覆盖 | ✅ MIT |
| [Chinese-WebNovel-Skill](https://github.com/Tomsawyerhu/Chinese-WebNovel-Skill) | 1223 | 中文网文小说写作 skill | ⚠️ 自定义（读原文） |
| [narrative-to-screen-reader](https://github.com/zhlmi/narrative-to-screen-reader) | 148 | 叙事转译：把手上的故事翻译成影视开发语言 | ⚠️ 自定义（读原文） |
| [novel-to-manju](https://github.com/senmanx/novel-to-manju) | 99 | 小说转漫剧短视频全流程提示词 Skill：爆款改文→剧本→人物场景资产 | ⚠️ 自定义（读原文） |
| [novel-to-ai-short-drama-skill](https://github.com/muxia0396/novel-to-ai-short-drama-skill) | 37 | 小说改编 AI 短剧：分镜、运镜、表演调度与时长 | ✅ MIT |
| [inkos](https://github.com/Narcooo/inkos) | 11898 | Story Creation AI Agent for novel, scripts, translation, inter… | 📚 AGPL-3.0 |
| [oh-story](https://github.com/zenstory-ai/oh-story) | 9975 | 网文写作 Agent 技能包：扫榜、拆文、大纲细纲、长短篇连载、伏笔追踪、去AI味与封面生成，适配 Claude Code … | ✅ MIT |
| [AI_NovelGenerator](https://github.com/YILING0013/AI_NovelGenerator) | 6733 | 使用ai生成多章节的长篇小说，自动衔接上下文、伏笔 | 📚 AGPL-3.0 |
| [AI-Novel-Writing-Assistant](https://github.com/ExplosiveCoderflome/AI-Novel-Writing-Assistant) | 3916 | 面向长篇小说创作的 AI Native 开源系统，用 Agent、世界观、写法引擎、RAG 和整本生产工作流，帮助新手从一句… | 📚 AGPL-3.0 |
| [ComfyUI_VNCCS](https://github.com/AHEKOT/ComfyUI_VNCCS) | 1862 | Visual Novel Character Creation Suite is a comprehensive tool … | ✅ MIT |
| [reveric](https://github.com/looplj/reveric) | 1268 | Agent Native 一站式 AI 小说，短剧桌面创作工作台 | ⚠️ 自定义（读原文） |
| [oh-story-dsh](https://github.com/zenstory-ai/oh-story-dsh) | 958 | DeepSeek Harness 故事创作插件：集成网文写作、短剧漫剧、小说改游戏与视频解说四个可视化工作台 ｜ DeepS… | ✅ MIT |
| [SonicVale](https://github.com/xcLee001/SonicVale) | 676 | 一个开源的多角色、多情绪 AI 配音生成平台，支持小说、剧本、视频等内容的自动配音与导出。 | 📚 AGPL-3.0 |
| [rea-toon](https://github.com/JuneYaooo/rea-toon) | 422 | AI 拆解学习短剧：为什么火、剧本怎么写、每一镜怎么拍 | Break down any short drama with … | ⚠️ 自定义（读原文） |
| [AI_novel](https://github.com/tyxben/AI_novel) | 281 | AI 小说推文自动化 - 小说一键转短视频（有声书+AI配图），适用于抖音/小红书 | ✅ MIT |
| [StarStage-drama-ai](https://github.com/dav-niu474/StarStage-drama-ai) | 118 | 🎬 AI短剧创作平台 — 从剧本到成片，一站式AI短剧制作工作台。支持70+大模型(GLM5.1/DeepSeek V4/Q… | ✅ MIT |
| [dramatica-flow](https://github.com/ydsgangge-ux/dramatica-flow) | 191 | 深度集成 Dramatica 理论与 5 层 Agent 写作管线的下一代 AI 自动写小说引擎，支持因果链管理、多线叙事与… | ✅ MIT |
| [Pagekin](https://github.com/EthanYoQ/Pagekin) | 3741 | 书童 Pagekin，免费 AI 小说写作软件，适合长篇小说和网文写作。Free, open-source AI novel… | 📚 GPL-3.0 |
| [hongguo-watch](https://github.com/jiabenguiyin/hongguo-watch) | 188 | 红果终端 · 开源非官方红果短剧手表版，适配圆屏和方屏安卓手表。支持短剧、漫剧、小说阅读、听书、AI 搜剧、离线缓存、DLN… | 📚 GPL-3.0 |
| [StarStage-drama-ai](https://github.com/dav-niu474/StarStage-drama-ai) | 118 | 🎬 AI短剧创作平台 — 从剧本到成片，一站式AI短剧制作工作台。支持70+大模型(GLM5.1/DeepSeek V4/Q… | ✅ MIT |
<!-- /manyu:table:writing -->

### 2.2 🧰 全流程技能包

<!-- manyu:table:skills -->
| 项目 | ⭐ | 说明 | License |
|---|---|---|---|
| [shuohao-skills](https://github.com/eternityspring/shuohao-skills) | 8084 | AI 短剧制作 skill 集合：拆角色、排大纲、出场景道具设定、写剧本、切分镜 | ✅ Apache-2.0 |
| [drama-skills](https://github.com/zenstory-ai/drama-skills) | 6360 | 短剧/漫剧 skill 合集：剧本、角色资产、分镜、图/视频提示词、审查，适配 Claude Code 与 Codex | ✅ MIT |
| [story-to-handdrawn-video](https://github.com/gnipbao/story-to-handdrawn-video) | 2647 | 中文故事文案→手绘白板动画视频 | ✅ MIT |
| [ai-shotlive](https://github.com/sorker/ai-shotlive) | 363 | 小说→剧本→分镜→提示词→关键帧→视频→AI 剪辑一站式 | ⚠️ 自定义（读原文） |
| [manju-laoli-skill](https://github.com/lixiaoxiao9888-create/manju-laoli-skill) | 4231 | 漫剧老李 AIGC 创作全流程多技能套装 | ✅ MIT |
| [XiaoLuo-AI-Drama-Skill](https://github.com/zhurui0523/XiaoLuo-AI-Drama-Skill) | 553 | 小罗 AI 漫剧创作技能包 | ⚠️ 自定义（读原文） |
| [short-drama-factory](https://github.com/lixiaoxiao9888-create/short-drama-factory) | 879 | Short-Drama Factory：抖音/红果爆款短剧工厂 | ✅ MIT |
| [screen-creative-skills](https://github.com/VanGong1999/screen-creative-skills) | 566 | 影视创作技能集合：编剧到导演全链路 | ✅ MIT |
| [OnlyShot](https://github.com/A-cat-with-carrots/OnlyShot) | 470 | 神仙鱼 AI 短剧工业流水线 Claude Skill | ✅ MIT |
| [Micro-Drama-Skills](https://github.com/zhaihao118/Micro-Drama-Skills) | 359 | AI 驱动的短剧全流程自动化制作系统（Claude Skills） | ⚠️ 自定义（读原文） |
| [DirectorSKILL](https://github.com/wuwangzhang1216/DirectorSKILL) | 582 | Claude Code AI 电影制作技能 | ✅ MIT |
| [workrally](https://github.com/Tencent/workrally) | 239 | 腾讯：面向 AI Agent 的 AIGC 漫剧视频创作全流程工具集 | ⚠️ 自定义（读原文） |
| [film-studio-skills](https://github.com/machina-exm/film-studio-skills) | 211 | 7 个可安装的电影制片厂 Agent 技能 | ⚠️ 自定义（读原文） |
| [ComfyUI-Agent-Kit](https://github.com/SlavaSexton/ComfyUI-Agent-Kit) | 133 | 给 AI coding agent 用的一个 ComfyUI 全能技能 | ✅ Apache-2.0 |
| [ai-film-skills](https://github.com/62656456/ai-film-skills) | 280 | Open Film Skills：21 个独立模块化电影技能 | ✅ Apache-2.0 |
| [ai-short-drama-skill](https://github.com/xixihhhh/ai-short-drama-skill) | 162 | Dramake：面向 Codex / Claude Code / WorkBuddy 的短剧技能 | ✅ MIT |
| [ai-short-drama](https://github.com/Hao0321/ai-short-drama) | 95 | AI 短剧故事架构与剧本创作 skill | ✅ MIT |
| [open-source-video-gen-skill](https://github.com/mini-yifan/open-source-video-gen-skill) | 50 | Vibe Video：一句话想法→成片，开源 MiniMax H3 方案 | ⚠️ 自定义（读原文） |
| [spark-video](https://github.com/JohnKeating1997/spark-video) | 37 | AI 视频生产 skill：premise→成片 | ⚠️ 自定义（读原文） |
| [humanizer](https://github.com/blader/humanizer) | 85126 | Agent skill that removes signs of AI-generated writing from text | ✅ MIT |
| [Recordly](https://github.com/webadderallorg/Recordly) | 38964 | Create polished demo videos without editing skills. Mac/Window… | 📚 AGPL-3.0 |
| [video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | 29493 | AI video skill for Claude Code & Codex — cinematic, editable p… | ✅ Apache-2.0 |
| [capcut-mate](https://github.com/Hommy-master/capcut-mate) | 2349 | 开源剪映小助手｜剪映API | 扣子插件 | Open-source CapCut automation toolkit t… | ✅ Apache-2.0 |
| [violin](https://github.com/shang-zhu/violin) | 1100 | Open-source Video Translation Skill | ✅ MIT |
| [Nomi](https://github.com/aqm857886159/Nomi) | 722 | Open-source AI video workbench. Bring any model or your local … | 📚 AGPL-3.0 |
| [DaVinci-AutoEdit-Agent](https://github.com/liuluhaixiu/DaVinci-AutoEdit-Agent) | 554 | AI自动剪辑的“第一次接触”，一款基于davinci mcp的全自动自媒体视频剪辑skill | ✅ MIT |
| [h3lite](https://github.com/Rimagination/h3lite) | 553 | A hardware-aware Codex skill for local MiniMax H3 video genera… | ✅ MIT |
| [marketplace](https://github.com/aiskillstore/marketplace) | 518 | Security-audited skills for Claude, Codex & Claude Code. One-c… | ⚠️ 自定义（读原文） |
| [ai-anime-series](https://github.com/10291124jcjc-dotcom/ai-anime-series) | 710 | AI 动画单元剧：固定原创角色，一句话出一集。角色设定图 + 宫格故事板 + 即梦 Seedance 一次生成。Claude… | ⚠️ 自定义（读原文） |
| [Orkas-VideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio) | 849 | Open-source alternative to Claude Motion and CapCut: your codi… | ✅ MIT |
| [pai-code](https://github.com/Utopai-Research/pai-code) | 360 | Local AI filmmaking studio — skills, canvas, timeline — driven… | ⚠️ 自定义（读原文） |
| [video-skills-toolkit](https://github.com/bozhouDev/video-skills-toolkit) | 180 | Video skills toolkit for Remotion talking-head, sketch story, … | ✅ MIT |
| [hyperframes](https://github.com/heygen-com/hyperframes) | 115197 | Open-source AI video editor: edit your own footage, or create … | ✅ Apache-2.0 |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 91510 | World's first open-source, agentic video production system. 12… | 📚 AGPL-3.0 |
| [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | 9219 | 艺术动画skill：35种艺术风格、9种解说语法，用代码让画动起来。 | ✅ MIT |
| [srt-whiteboard-animation](https://github.com/geeklee/srt-whiteboard-animation) | 6300 | 将 SRT 字幕做成暖米黄纸张底的流式笔迹白板手绘动画 skill：mask 分区遮罩编排 + stream 连续笔迹（in… | ✅ MIT |
| [anything2explainer](https://github.com/Vincentwei1021/anything2explainer) | 4338 | Topic in, narrated explainer video out. A Claude Code / Codex … | ⚠️ 自定义（读原文） |
| [video-talkcraft](https://github.com/Vincentwei1021/video-talkcraft) | 2999 | Agent skill that turns Claude Code / Codex into a motion-desig… | ⚠️ 自定义（读原文） |
| [image-blaster](https://github.com/neilsonnn/image-blaster) | 13160 | An image-to-world skillset for Claude | ✅ MIT |
| [OpenChatCut](https://github.com/0xsline/OpenChatCut) | 3852 | Open-source, local-first conversational AI video editor with a… | 📚 AGPL-3.0 |
| [lanshu-create-ai-presenter-video](https://github.com/cclank/lanshu-create-ai-presenter-video) | 3171 | Provider-neutral Codex Skill for producing verified AI present… | ✅ MIT |
| [adu-motion-video](https://github.com/adunext/adu-motion-video) | 1316 | 阿杜的 AI 剪辑 Skill｜全系列模板已升级为 MotionGit .motion 开放格式，下载后直接发给助手即可创作… | ✅ MIT |
| [video-fetcher-to-markdown](https://github.com/JimmySadek/video-fetcher-to-markdown) | 565 | Portable AI-agent skill: turn YouTube, Instagram, TikTok, X an… | ✅ MIT |
| [ai-promo-video-maker](https://github.com/liyupi/ai-promo-video-maker) | 562 | 一句话让 AI 帮你做产品宣传片！把产品名或网址告诉 Cursor、Claude Code、Codex 等 AI 编程工具，… | ✅ MIT |
| [editor-pro-max](https://github.com/soyenriquerocha/editor-pro-max) | 329 | AI-powered video editor by @soyenriquerocha — built with Remot… | ⚠️ 自定义（读原文） |
| [vibe-knowledge-video](https://github.com/xiazhuo123456789/vibe-knowledge-video) | 299 | Vibe知识大赏风格 AI 知识视频 Skill — 纯代码生成电影感知识短视频（无配音·双语字幕·合成BGM·历史文献再现… | ⚠️ 自定义（读原文） |
| [video-to-note](https://github.com/like-attract/video-to-note) | 240 | 本地优先的视频→结构化笔记服务：B站/抖音/本地视频，平台字幕+本地离线转写，LLM 生成带时间轴笔记；桌面应用 / MCP… | ✅ MIT |
| [video-copy-analyzer](https://github.com/ALBEDO-TABAI/video-copy-analyzer) | 215 | Video Copy Analyzer - AI-powered video transcription and copyw… | ⚠️ 自定义（读原文） |
| [boring-video-studio](https://github.com/sugarforever/boring-video-studio) | 217 | 小木头的个人视频流水线 Agent Skill | ✅ MIT |
| [whiteboard-teacher-video](https://github.com/liangdabiao/whiteboard-teacher-video) | 669 | MG动画视频skill, 抖音爆款Vibe知识大赏知识短片 ， 自动配音效，一键出片。图文讲解视频 skill —— 把讲解… | ⚠️ 自定义（读原文） |
| [ai-video-guide](https://github.com/lonely-dance-lab/ai-video-guide) | 101 | AI 视频不完全指南：系列文章配套的开源 skill 合集 | ✅ MIT |
<!-- /manyu:table:skills -->

### 2.3 🎬 导演 / 分镜 / 镜头设计

<!-- manyu:table:directing -->
| 项目 | ⭐ | 说明 | License |
|---|---|---|---|
| [Seedance2-Storyboard-Generator](https://github.com/liangdabiao/Seedance2-Storyboard-Generator) | 3145 | Seedance 分镜生成：故事→直接能拿去出图出视频的制作文档 | ⚠️ 自定义（读原文） |
| [seedance-2-5-video-director](https://github.com/liyue-aigc/seedance-2-5-video-director) | 990 | Seedance 2.5 视频导演 Skill：提示词、脚本、诊断、人物锁定 | ✅ MIT |
| [shanyin-director-master](https://github.com/Shanyin-ai/shanyin-director-master) | 685 | 山音超级导演：导演定调→节奏规划→剧本微调→分镜拆解 | ✅ MIT |
| [visual-skills](https://github.com/smixs/visual-skills) | 1052 | AI 电影导演技能集：电影语言与视觉叙事 | ✅ CC-BY-4.0 |
| [h3-storyboard-skill](https://github.com/phileiny/h3-storyboard-skill) | 206 | MiniMax H3 分镜/运镜 Claude Code skill | ✅ MIT |
| [short-drama-production](https://github.com/suihe1/short-drama-production) | 193 | 短剧生产总控 skill：专业导演分镜 + MiniMax H3 | ✅ Apache-2.0 |
| [Seedance-ShotDesign-Skills](https://github.com/woodfantasy/Seedance-ShotDesign-Skills) | 142 | Seedance 2.5 镜头设计技能 | ⚠️ MIT-0 |
| [seedance-2-5-fight-director](https://github.com/liyue-aigc/seedance-2-5-fight-director) | 173 | Seedance 2.5 高燃动作戏导演 skill（Codex） | ⚠️ 自定义（读原文） |
| [fight-video-create-skill](https://github.com/qualsenWeb/fight-video-create-skill) | 138 | AI 打斗视频创作/设计技能 | ⚠️ 自定义（读原文） |
| [fight-prompt-director](https://github.com/irenerachel/fight-prompt-director) | 113 | AI 动作导演：打斗场面提示词编排 | ✅ MIT |
| [seedance-skill](https://github.com/alchaincyf/seedance-skill) | 93 | 白模驱动的 AI 视频工作台（Seedance） | ✅ MIT |
| [acheng-director-skill](https://github.com/AharaOoO/acheng-director-skill) | 95 | 阿城导演：电影级导演综合引擎 | ✅ Apache-2.0 |
| [muse-video-skill](https://github.com/LuoJiangYong/muse-video-skill) | 631 | 视频创作虚拟剧组引擎：创意→剧本/分镜/美术/提示词 | ✅ MIT |
| [storyboard-director](https://github.com/kevinchin12/storyboard-director) | 43 | 提示词可控的分镜 skill（Codex） | ✅ MIT |
| [story-video-director](https://github.com/zlbigger/story-video-director) | 37 | 任意故事→图片素材、分镜、中文视听提示词与 API 清单 | ✅ MIT |
| [stickman-video-director](https://github.com/doorlessai/stickman-video-director) | 14958 | AI Agent Skill (Claude Code, Codex & more): Turn any script in… | ✅ MIT |
| [ComfyUI_MiniMaxH3_Director](https://github.com/AIMixer/ComfyUI_MiniMaxH3_Director) | 3193 | Multi-segment MiniMax H3 Director for official ComfyUI MiniMax… | ✅ Apache-2.0 |
| [open-ai-canvas](https://github.com/ddcat-ai/open-ai-canvas) | 2399 | 【影策】面向 AI 影视创作的开源无限画布工作台，集成多模态生成、分镜编排、素材管理与 Agent 工作流。 | ⚠️ 自定义（读原文） |
| [infinite-canvas](https://github.com/tigerowo/infinite-canvas) | 2008 | 开源 AI 创作工作台，集成无限画布、Agent、导演台、全景图、AI 生图、图片编辑、视频生成、画布编排等，兼容 Open… | 📚 AGPL-3.0 |
| [ai-moive-studio](https://github.com/869413421/ai-moive-studio) | 1699 | 自然语言驱动的无限画布工作流 Agent，让 AI 视频创作第一次真正变成可编辑的工作流。 AICON 面向创作者，提供从剧… | ✅ Apache-2.0 |
| [aimangastudio](https://github.com/morsoli/aimangastudio) | 1516 | 一个利用 AI 制作漫画的工具，支持脚本创作、分镜设计和角色风格控制。访问地址：https://aimangastudio.… | ⚠️ 自定义（读原文） |
| [StoryGen-Atelier](https://github.com/0xsline/StoryGen-Atelier) | 1072 | AI-assisted storyboard and video generation tool. Uses Gemini … | ✅ Apache-2.0 |
| [Maestro](https://github.com/Blizaine/Maestro) | 1164 | An all-in-one, 100% local AI video, image, and music studio. D… | ⚠️ 自定义（读原文） |
| [novanova-studio](https://github.com/Swayingleaves/novanova-studio) | 1329 | [NovaNova Studio] 一个 Agent 驱动的集 AI图片生成、AI视频生成、无限画布、自定义模型 API 、… | ⚠️ 自定义（读原文） |
| [storyai-3d-director-desk](https://github.com/jiguang132/storyai-3d-director-desk) | 925 | A browser-based 3D director desk demo built with React, Vite, … | ✅ MIT |
| [director](https://github.com/s1dashu/director) | 911 | Direct complete videos with multi-mode workflows for research,… | ✅ MIT |
| [ComfyUI-MiniMaxH3-TimelineDirector](https://github.com/Songssx/ComfyUI-MiniMaxH3-TimelineDirector) | 858 | Editable reference-media timeline director for ComfyUI MiniMax… | 📚 GPL-3.0 |
| [wind-comic](https://github.com/ChrisChen667788/wind-comic) | 787 | Multi-agent AI pipeline that turns one line of text into a fin… | ✅ MIT |
| [CineGen-ShortDrama](https://github.com/UllrAI/CineGen-ShortDrama) | 603 | AI Director - AI Manga, Anime, Animation, storyboard, Generati… | ⚠️ 自定义（读原文） |
| [chaojifeng-video-design](https://github.com/mileson/chaojifeng-video-design) | 588 | 超级峰的视频设计方法论｜面向 AI Agent 的视频主线、分镜、声画节奏、制作与交付验收 Skill | ✅ MIT |
| [director-desk](https://github.com/mangfufu/director-desk) | 604 | AI 短剧白模预演与摄影机调度工具 | ✅ MIT |
| [video-ai-talking](https://github.com/yizhi-chengzi/video-ai-talking) | 539 | 想做真人口播，又不必自己对着镜头念。上传一段真人出镜视频，写好字幕，本机配音并对口型，合成竖屏 MP4。密钥只留在浏览器里。 | ✅ MIT |
| [sielmi](https://github.com/Agions/sielmi) | 480 | 🎬 Dramaxis (剧枢) — 电影级多智能体影视叙事与智能解说平台 (Tauri 2 + Rust + React 1… | ✅ MIT |
| [OpenDirector](https://github.com/ThinkFlowLab/OpenDirector) | 1324 | Build an easy-to-use workflow for the next generation of video… | ✅ Apache-2.0 |
| [AI-Canvas-tauri](https://github.com/Tenney95/AI-Canvas-tauri) | 517 | AI画布、AI短剧创作工具：免费、轻量的无限画布，支持短剧剧本、角色管理、分镜、图像/视频生成和短剧剪辑，集成 ComfyU… | ⚠️ 自定义（读原文） |
| [open-storyboard-canvas](https://github.com/ganbo-gab/open-storyboard-canvas) | 423 | Local-first AI storyboard infinite canvas for storyboarding: 3… | ⚠️ 自定义（读原文） |
| [agent-storyboard](https://github.com/Yuuhann1999/agent-storyboard) | 414 | 本地优先的 Agent 视频分镜工作台：让 Codex、Claude Code 通过 MCP 写分镜、生成图片/视频素材和配… | ✅ MIT |
| [novelvids](https://github.com/Anning01/novelvids) | 440 | 从故事创作、角色资产管理、分镜设计，到 AI 图片与视频生成，打造完整的开源 AI 漫剧与短剧创作工作台。支持创作助手、无限… | ✅ MIT |
| [smy-seedance-storyboard](https://github.com/liangdabiao/smy-seedance-storyboard) | 313 | 你给一个故事，它还你一套能直接拿去出图、出视频的上美影短剧制作文档。** "上美影"= 上海美术电影制片厂，就是《大闹天宫》… | ⚠️ 自定义（读原文） |
| [Anim-Director](https://github.com/HITsz-TMG/Anim-Director) | 268 | Controllable Animation Video Generation with Large Models-base… | ⚠️ 自定义（读原文） |
| [seedance-storyboard-generator-realman](https://github.com/liangdabiao/seedance-storyboard-generator-realman) | 354 | 真人实拍质感AI短剧分镜生成器 - Seedance Realman Storyboard Skill 一个帮你把故事/剧本… | ⚠️ 自定义（读原文） |
| [Kinema](https://github.com/chillzhuang/Kinema) | 243 | 由 Codex、Claude Code 等工具驱动 AI漫剧、AI电影、AI解说的 AI大模型 影像智能体。控制章节与分镜的… | 📚 AGPL-3.0 |
| [ZJT](https://github.com/jeffstric/ZJT) | 543 | Open-source, AI-agent-driven platform that turns a marketing b… | ⚠️ 自定义（读原文） |
| [ai-costume-gallery-zh](https://github.com/Deeyu/ai-costume-gallery-zh) | 343 | AI 参考图库中文版｜服装（写实 1,407 套／动画 1,320 套）、脸型 1,499 张、姿势线稿与深度图各 1,43… | ⚠️ 自定义（读原文） |
| [3d-director-desk](https://github.com/xiaozangao/3d-director-desk) | 226 | 浏览器端 3D 运镜与分镜导演台，支持人物、道具、轨迹点和动作时间轴 | ✅ MIT |
| [oh-my-minimaxh3-director](https://github.com/TFboy1/oh-my-minimaxh3-director) | 197 | MiniMax H3 驱动的全自动 AI 视频导演流水线——自动分镜、工作流分配、参数确认、批量生成、剪映一键拼合。 | ✅ MIT |
| [video-shotcraft-dsh](https://github.com/kingselyjoe/video-shotcraft-dsh) | 250 | 面向 DeepSeek Harness 的电影感产品视频 Agent Skill，包含 152 张镜头配方卡、Remotio… | ✅ Apache-2.0 |
| [MuseDock](https://github.com/renmengwen/MuseDock) | 172 | MuseDock 是一个本地优先的 AI 短视频创作与编辑工作台。它将素材整理、脚本与分镜、配音字幕、画面生成、视频渲染和后… | ✅ Apache-2.0 |
| [MiniMax-H3-Director-Cut-Studio](https://github.com/karuvanan/MiniMax-H3-Director-Cut-Studio) | 168 | Premiere-inspired PySide6 director studio for MiniMax H3 Ref2V… | ⚠️ 自定义（读原文） |
| [Vibefilming](https://github.com/wangzai-double-milk/Vibefilming) | 144 | Open-source AI director agent that turns one plain sentence in… | ✅ MIT |
| [openframe](https://github.com/murongg/openframe) | 148 | 开源免费的 AI 漫剧创作工作台：从剧本到角色/场景、分镜、视频生成与导出（FCPXML/EDL），支持 Web 与桌面端。 | 📚 AGPL-3.0 |
| [reference-video-director](https://github.com/sgyno09-source/reference-video-director) | 139 | reference video director | ⚠️ 自定义（读原文） |
| [insightcut-jianying-image-video](https://github.com/SkyNotSilent/insightcut-jianying-image-video) | 114 | InsightCut — AI 图片视频与可编辑剪映草稿工作台：文稿转分镜、图片、配音和字幕，支持 Jianying dra… | ✅ MIT |
| [forest-laoli-h3](https://github.com/lixiaoxiao9888-create/forest-laoli-h3) | 176 | 漫剧老李 · MiniMax H3（海螺 3.0）短剧全流程 Skill v2.1.1 · forest-laoli-h3 … | ✅ MIT |
| [aid-studio](https://github.com/shijue-aid/aid-studio) | 2158 | 开源AI漫剧、AI短剧、AI电影与AI漫画创作平台，支持剧本、角色场景、智能分镜、图片与视频生成、配音、一键成片、多模型接入… | ✅ MIT |
| [ComfyUI_MiniMaxH3_Director](https://github.com/huangserva/ComfyUI_MiniMaxH3_Director) | 1694 | ComfyUI MiniMax H3 Director workflow | ✅ Apache-2.0 |
| [director_ai](https://github.com/freestylefly/director_ai) | 1866 | AI 漫剧制作 APP，能一键生成剧本、分镜及合成视频，让你在手机上也能快速制作漫剧。 | ⚠️ 自定义（读原文） |
| [video-director](https://github.com/win4r/video-director) | 630 | A Claude skill for directing, building and verifying code-rend… | ✅ MIT |
| [vibe-knowledge-film](https://github.com/HeyChengC/vibe-knowledge-film) | 2150 | 抖音爆款Vibe知识大赏知识短片skill，深度拆解爆款视频，复刻画风，导演分镜表，自动配音效，一键出片 | ⚠️ 自定义（读原文） |
| [KomaSlate](https://github.com/xeronsh/KomaSlate) | 418 | KomaSlate — 基于 DeepSeek Harness (DSH) 的开源 AI 短片制作工作室 | Local-f… | ⚠️ 自定义（读原文） |
| [chaojifeng-video-content-creator](https://github.com/mileson/chaojifeng-video-content-creator) | 123 | Agent Skill for Chinese-language video production: script, sto… | ✅ MIT |
| [dramacanva](https://github.com/echoD886/dramacanva) | 100 | Open-source frontend for AI filmmaking and short dramas: story… | ✅ MIT |
<!-- /manyu:table:directing -->

### 2.4 💬 提示词库

<!-- manyu:table:prompts -->
| 项目 | ⭐ | 说明 | License |
|---|---|---|---|
| [seedance2-skill](https://github.com/dexhunter/seedance2-skill) | 4718 | Seedance 2 最佳提示词生成 skill | ✅ MIT |
| [awesome-seedance](https://github.com/LearnPrompt/awesome-seedance) | 2942 | Evidence-led Seedance 提示词库，带实测画面对照 | ✅ MIT |
| [higgsfield-ai-prompt-skill](https://github.com/OSideMedia/higgsfield-ai-prompt-skill) | 983 | Higgsfield 电影感提示词 Claude skill | ✅ MIT 🏛️已归档 |
| [zy-cinematic-realism](https://github.com/popopo-99/zy-cinematic-realism) | 759 | 场景想法→克制电影写实感提示词 | ⚠️ 自定义（读原文） |
| [ai-shortfilm-prompts](https://github.com/jnMetaCode/ai-shortfilm-prompts) | 646 | 任意想法→AI 短片提示词 Claude Code Skill | ✅ MIT |
| [lanshu-awesome-ai-video-kit](https://github.com/cclank/lanshu-awesome-ai-video-kit) | 498 | 411 个提示词 · 15 模型 · 7 个 Claude skill，企业项目实战沉淀 | ✅ MIT |
| [minimax-h3-prompt-skill-T8](https://github.com/T8mars/minimax-h3-prompt-skill-T8) | 389 | MiniMax H3 Creative DNA 提示词案例 | ✅ MIT |
| [awesome-seedance-2.5-prompts-skills](https://github.com/AtlasCloudAI/awesome-seedance-2.5-prompts-skills) | 308 | 100+ 精选 Seedance 2.5 提示词，附真实出片 | ⚠️ 自定义（读原文） |
| [open-higgsfield](https://github.com/wide-trace/open-higgsfield) | 13386 | A studio for image and video generation — one prompt bar, each… | ⚠️ 自定义（读原文） |
| [hand-drawn-styles](https://github.com/threerocks/hand-drawn-styles) | 2817 | Claude Code skill：把内容套进内置手绘画风配方,产出可直接复制的生图提示词。内置儿童涂色/极简线条/蜡笔童涂… | ✅ MIT |
| [awesome-seedance-2-prompts](https://github.com/YouMind-OpenLab/awesome-seedance-2-prompts) | 2321 | 🎬 2000+ curated Seedance 2.0 video generation prompts — cinema… | ⚠️ 自定义（读原文） |
| [AI-automatically-generates-novels](https://github.com/wfcz10086/AI-automatically-generates-novels) | 985 | 一个基于ai +提示词 的aigc创作生产力工具， 已经有数百家工作室和个人作者通过该工具实现了快速、批量生成小说、剧本、镜头。 | ✅ Apache-2.0 |
| [make-prompt-seedance2](https://github.com/liangdabiao/make-prompt-seedance2) | 802 | 一句话：试错成本越来越高，提示词的重要性从来没有像今天这样大。seedance2结构化提示语和通用SKILL，整合了 See… | ⚠️ 自定义（读原文） |
| [prompt-lens](https://github.com/raojiacui/prompt-lens) | 761 | 反推出AI视频的提示词，并配有音频分析功能，可提取视频中的台词文案，并且一句话就可剪辑出你要的视频 | ✅ MIT |
| [ComfyUI-MiniMaxH3-Director](https://github.com/seesee75-commits/ComfyUI-MiniMaxH3-Director) | 379 | A timeline editor for MiniMax H3 inside ComfyUI - storyboard p… | 📚 GPL-3.0 |
| [seedance-tvc-director](https://github.com/nutllwhy/seedance-tvc-director) | 391 | A Seedance 2.5 TVC director Skill for 15s, 30s and custom comm… | ✅ MIT |
| [ComfyUI-MiniMax-H3-Guide](https://github.com/ethanfel/ComfyUI-MiniMax-H3-Guide) | 369 | Guided MiniMax H3 prompt preparation node for ComfyUI | 📚 GPL-3.0 |
| [seedance-prompt](https://github.com/zhouwei713/seedance-prompt) | 357 | Hermes skill for realistic AI video prompts for Seedance and t… | ✅ MIT |
| [ComfyUI-MiniMaxH3-Prompt-Writer](https://github.com/duckyshell/ComfyUI-MiniMaxH3-Prompt-Writer) | 356 | Multimodal MiniMax H3 prompt writer for ComfyUI with local and… | ✅ MIT |
| [minimax-h3-prompt-composer](https://github.com/BMB12d3/minimax-h3-prompt-composer) | 326 | Free offline prompt composer for MiniMax H3 video generation i… | ⚠️ 自定义（读原文） |
| [ComfyUI-MiniMax-H3-Promptor](https://github.com/1038lab/ComfyUI-MiniMax-H3-Promptor) | 285 | A powerful, ComfyUI Custom node automation suite for generatin… | 📚 GPL-3.0 |
| [story-shot-agent](https://github.com/neopen/story-shot-agent) | 260 | 剧本分镜智能体（PenShot）：电影/动漫/短剧/小说→分镜片段→视频提示词。基于 LLM 通过 LangGraph+Ll… | ✅ Apache-2.0 |
| [xiakeman-ai-short-drama](https://github.com/XiakeMan777/xiakeman-ai-short-drama) | 252 | AI漫剧 / AI仿真人短剧/Seedance2.0专用创作工具：剧本创作、剧本分析、小说改编、AI 分镜、图片资产和 Se… | ⚠️ 自定义（读原文） |
| [awesome-MiniMax-H3-cases](https://github.com/SkyNotSilent/awesome-MiniMax-H3-cases) | 209 | 2801 playable MiniMax H3 / Hailuo H3 cases, 731 complete publi… | ✅ MIT |
| [KupkaProd-Cinema-Pipeline](https://github.com/Matticusnicholas/KupkaProd-Cinema-Pipeline) | 208 | Autonomous AI movie studio — turn a text prompt into a fully p… | ⚠️ 自定义（读原文） |
| [qisi-video-remix](https://github.com/wyuzhi/qisi-video-remix) | 207 | 视频创意改编 Agent Skill：参考视频 → 剧本 → 分镜 → 分段生成提示词。By qisi | ✅ MIT |
| [ai-visual-director](https://github.com/jijiutong/ai-visual-director) | 199 | AI Visual Director Skill: Generate storyboards, characters, sc… | ✅ MIT |
| [fangxin-cut-skill](https://github.com/Fangx-AI/fangxin-cut-skill) | 188 | CutDirector: a ChatCut skill for talking-head editing, with re… | ⚠️ 自定义（读原文） |
| [lengyi-seedance2.5-prompt](https://github.com/woyin2024/lengyi-seedance2.5-prompt) | 158 | 专为Seedance 2.5量身打造的提示词skill，可以把任何想法/主题/小说片段，变成一支高级的30秒电影。A pro… | ✅ MIT |
| [ai-video-workflow](https://github.com/toki-plus/ai-video-workflow) | 122 | 全自动AI原生视频生成工作流，集成文生图(LibLib)/图生视频(即梦)/文生音乐(即梦)和AI提示词生成(豆包)，一键创… | ✅ MIT |
| [infinite-canvas](https://github.com/basketikun/infinite-canvas) | 11514 | 面向 AI 创作的开源无限画布工作台，集成 AI 生图、参考图编辑、视频生成、Agent 智能助手、画布编排、对话创作、提示… | ✅ MIT |
| [awesome-seedance](https://github.com/ZeroLu/awesome-seedance) | 2949 | The ultimate collection of high-fidelity Seedance 2.0 prompts … | ✅ MIT |
| [lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 33962 | A toolbox of film styles made in code for Claude Code: 99 read… | ⚠️ 自定义（读原文） |
| [awesome-opus5-5-videos](https://github.com/yihui-dev/awesome-opus5-5-videos) | 18230 | A growing collection of viral videos made with Claude Opus 5.5… | ✅ MIT |
| [mg-styles-15](https://github.com/Vincentwei1021/mg-styles-15) | 5131 | 15 motion design styles, each made by Claude Opus 5.5 writing … | ✅ MIT |
| [ecom-video-seedance-prompt](https://github.com/liangdabiao/ecom-video-seedance-prompt) | 155 | 这是一个基于deepseek-v4-flash-vision 视觉deepseek大模型的复刻带货爆款视频Skill, 会生… | ⚠️ 自定义（读原文） |
| [comfyui-AICG3D](https://github.com/JGRFW/comfyui-AICG3D) | 881 | 短剧工作台 | 无限时长视频的 MiniMax H3 工作流 | ComfyUI 本地短剧与长视频生成插件 | 2026-1… | 📚 GPL-3.0 |
| [your-best-AIGC-end-to-end-Director](https://github.com/shiz81463/your-best-AIGC-end-to-end-Director) | 273 | End-to-end AI vertical short-drama agent pipeline (Storyboard … | ⚠️ 自定义（读原文） |
| [video-to-mannequin](https://github.com/gnipbao/video-to-mannequin) | 180 | Agent Skill：将任意真人/群舞/卡通视频转换为高质感 3D 标准白模/红白模动作母版（含睁眼眼神复刻、防审核拦截着… | ✅ MIT |
| [ai-science-series](https://github.com/10291124jcjc-dotcom/ai-science-series) | 147 | AI 科普短剧 Skill：外星人陪你打赌，查证 + 剧情架构 + 自动出即梦分镜和视频提示词 | Realistic tw… | ⚠️ 自定义（读原文） |
<!-- /manyu:table:prompts -->

## 三、生产流水线单环节工具

### 3.1 🖼️ 生图与角色一致性

<!-- manyu:table:img -->
| 项目 | ⭐ | 说明 | License |
|---|---|---|---|
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | 153494 | 节点式生成工作流引擎，漫剧出图/出视频的事实标准底座 | 📚 GPL-3.0 |
| [PhotoMaker](https://github.com/TencentARC/PhotoMaker) | 10093 | 照片级人物一致性定制（腾讯 ARC） | ⚠️ 自定义（读原文） 🏢 |
| [Qwen-Image](https://github.com/QwenLM/Qwen-Image) | 8567 | 阿里文生图，中文文字渲染强，海报/字幕图好用 | ✅ Apache-2.0 |
| [IP-Adapter](https://github.com/tencent-ailab/IP-Adapter) | 6744 | 图像提示词适配器，角色参考控制的事实标准 | ✅ Apache-2.0 🏢 |
| [StoryDiffusion](https://github.com/HVision-NKU/StoryDiffusion) | 6543 | 一致性角色 + 漫画序列生成，连续分格不换脸 | ✅ Apache-2.0 🏢 |
| [Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI) | 40468 | Uncensored AI Image & Video Generator — Free AI image & video … | ✅ MIT |
| [InvokeAI](https://github.com/invoke-ai/InvokeAI) | 29518 | Invoke is a leading creative engine that uses image and video … | ✅ Apache-2.0 |
| [LivePortrait](https://github.com/KlingAIResearch/LivePortrait) | 19947 | Bring portraits to life! | ⚠️ 自定义（读原文） |
| [DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio) | 13549 | Enjoy the magic of Diffusion models! | ✅ Apache-2.0 |
| [InfiniteTalk](https://github.com/MeiGen-AI/InfiniteTalk) | 8626 | ​​Unlimited-length talking video generation​​ that supports im… | ✅ Apache-2.0 |
| [remove-ai-watermarks](https://github.com/wiltodelta/remove-ai-watermarks) | 6880 | Remove visible and invisible AI watermarks from images and vid… | ✅ Apache-2.0 |
| [Awesome-Video-Diffusion](https://github.com/showlab/Awesome-Video-Diffusion) | 5869 | A curated list of recent diffusion models for video generation… | ⚠️ 自定义（读原文） |
| [AgnesAI-Models](https://github.com/AgnesAI-Labs/AgnesAI-Models) | 5316 | Official Agnes AI gateway and model catalog for OpenAI-compati… | ⚠️ 自定义（读原文） |
| [editor](https://github.com/diffusionstudio/editor) | 3716 | The VS Code of video editing, built for agents | 📚 MPL-2.0 |
| [LightX2V](https://github.com/ModelTC/LightX2V) | 3120 | Lightweight Image Video Action Generation Inference Framework | ✅ Apache-2.0 |
| [VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun) | 2373 | 📹 A more flexible framework that can generate videos at any re… | ✅ Apache-2.0 |
| [MeiGen-AI-Design-MCP](https://github.com/jau123/MeiGen-AI-Design-MCP) | 1841 | Discover inspiration and create images and videos with the lat… | ✅ MIT |
| [comfyui-mcp](https://github.com/artokun/comfyui-mcp) | 1050 | Local-first, agent-native control plane for ComfyUI — MCP serv… | ✅ MIT |
| [awesome-generative-ai-apps](https://github.com/Anil-matcha/awesome-generative-ai-apps) | 940 | 50+ open-source generative AI apps you can clone, deploy, and … | ✅ MIT |
| [ComfyUI-WanAnimatePlus](https://github.com/wuwukaka/ComfyUI-WanAnimatePlus) | 431 | Seamless video connection and multi-reference image support fo… | ✅ Apache-2.0 |
| [ComfyUI-MiniMax-H3-Studio](https://github.com/thaakeno/ComfyUI-MiniMax-H3-Studio) | 148 | Reference-aware MiniMax H3 still-image production studio for C… | ✅ MIT |
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | 153494 | The most powerful and modular diffusion model GUI, api and bac… | 📚 GPL-3.0 |
| [Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) | 102766 | real time face swap and one-click video deepfake with only a s… | 📚 AGPL-3.0 |
| [Sana](https://github.com/NVlabs/Sana) | 10094 | SANA & Sol: Efficient Generative Models and Full-Stack Trainin… | ✅ Apache-2.0 |
| [backgroundremover](https://github.com/nadermx/backgroundremover) | 8238 | Background Remover lets you Remove Background from images and … | ✅ MIT |
| [gflow-cli](https://github.com/ffroliva/gflow-cli) | 2647 | gflow (gflow-cli) — Google Flow MCP server and CLI: Veo 3.1 an… | ✅ MIT |
<!-- /manyu:table:img -->

### 3.2 🎥 开源视频生成模型速查

<!-- manyu:table:video -->
| 模型 | ⭐ | 最低显存 | License | 点评 |
|---|---|---|---|---|
| [Wan2.2](https://github.com/Wan-Video/Wan2.2) | 21149 | 24GB（量化） | ✅ Apache-2.0 | 开源质量标杆，中文提示词原生支持，T2V+I2V |
| [CogVideo](https://github.com/zai-org/CogVideo) | 13438 | 16-24GB | ✅ Apache-2.0 🏢 | 智谱出品，可控性好，适合微调 |
| [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) | 12996 | 24GB（量化） | ⚠️ 自定义（读原文） | 腾讯，画质上限高，电影感强 |
| [LTX-Video](https://github.com/Lightricks/LTX-Video) | 11871 | 12-16GB | ✅ Apache-2.0 | 秒级出片，支持同步生成音频 |
| [SkyReels-V2](https://github.com/SkyworkAI/SkyReels-V2) | 7909 | 14GB+ | ⚠️ 自定义（读原文） | 昆仑万维，电影感镜头运动，支持无限时长 |
| [HunyuanVideo-1.5](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5) | 4657 | 14GB（卸载） | ⚠️ 自定义（读原文） | 轻量版，消费级显卡可跑 |
| [Index-anisora](https://github.com/bilibili/Index-anisora) | 2598 | — | ✅ Apache-2.0 | B 站二次元动漫风格视频模型，漫剧对口 |
| [seedance-2.0](https://github.com/Emily2040/seedance-2.0) | 8741 | — | ✅ MIT | Comprehensive production pipeline for quad-modal AI filmmaking… |
| [FastVideo](https://github.com/hao-ai-lab/FastVideo) | 4926 | — | ✅ Apache-2.0 | A unified inference and post-training framework for accelerate… |
| [ComfyUI-LTXVideo](https://github.com/Lightricks/ComfyUI-LTXVideo) | 4357 | — | ⚠️ 自定义（读原文） | LTX-Video Support for ComfyUI |
| [VBench](https://github.com/Vchitect/VBench) | 1890 | — | ✅ Apache-2.0 | [CVPR2024 Highlight] VBench - We Evaluate Video Generation |
| [ComfyUI-MiniMaxH3-Easy](https://github.com/nkxx188/ComfyUI-MiniMaxH3-Easy) | 961 | — | ✅ MIT | The easiest way to use MiniMax H3. One compact workflow for T2… |
| [awesome-video-generation](https://github.com/AlonzoLeeeooo/awesome-video-generation) | 796 | — | ✅ MIT | A collection of awesome video generation studies |
| [Stand-In](https://github.com/WeChatCV/Stand-In) | 797 | — | ✅ Apache-2.0 | [CVPR2026 🎉] Stand-In is a lightweight, plug-and-play framewor… |
| [ltx-video-mac](https://github.com/james-see/ltx-video-mac) | 484 | — | ✅ MIT | Native macOS app for local AI video on Apple Silicon — LTX-2, … |
| [ComfyUI-ALLinONE-MinimaxH3](https://github.com/LeonQ8/ComfyUI-ALLinONE-MinimaxH3) | 383 | — | 📚 GPL-3.0 | All-in-one MiniMax H3 node for ComfyUI - T2V, T2I, I2V, R2V, M… |
| [X-Dub](https://github.com/KlingAIResearch/X-Dub) | 253 | — | ✅ Apache-2.0 | [ICML 2026] Try X-Dub to sync any character in a video with an… |
| [awesome-ai-video-models](https://github.com/Anil-matcha/awesome-ai-video-models) | 228 | — | ⚠️ 自定义（读原文） | AI video generation model comparison: Seedance, Wan, and MiniM… |
| [ShotStream](https://github.com/KlingAIResearch/ShotStream) | 188 | — | ⚠️ 自定义（读原文） | [ECCV 2026] ShotStream: Streaming Multi-Shot Video Generation … |
| [vibeframe](https://github.com/kiyeonjeon21/vibeframe) | 187 | — | ✅ MIT | Frontier AI video generation for coding agents - Seedance, Run… |
| [ai-video-agent](https://github.com/xuanyuanzhifeng/ai-video-agent) | 171 | — | ⚠️ 自定义（读原文） | AI生成图片轮播视频和HTML动画视频 |
| [luemi](https://github.com/Agions/luemi) | 141 | — | ✅ MIT | 🎬 端到端 AI 漫剧 / 动画短剧 Multi-Agent 多智能体协作创作平台 (Kineo AI)。基于 Hub-an… |
| [reshot](https://github.com/maosika-ai/reshot) | 152 | — | ✅ Apache-2.0 | ReShot — copy the shot, not the actors. Video → depth map, Ope… |
| [AIGCCanvasFlow](https://github.com/MaLunan/AIGCCanvasFlow) | 134 | — | ✅ MIT | 基于 Vue 3 + VueFlow 的 AIGC 无限画布工作流编辑器。类似可灵、libTv等编辑器， |
| [cs-board](https://github.com/ChenShuo2004/cs-board) | 823 | — | ✅ MIT | 将参考声音和中文文案自动生成白板动画视频的本地 AI 工具。 |
| [awesome-text-to-video](https://github.com/jianzhnie/awesome-text-to-video) | 762 | — | ✅ Apache-2.0 | A Survey on Text-to-Video Generation/Synthesis |
| [Vidu-S](https://github.com/shengshu-ai/Vidu-S) | 551 | — | ⚠️ 自定义（读原文） | Vidu S: Real-Time Interactive, Editable, and Spatial Video Gen… |
<!-- /manyu:table:video -->

### 3.3 🎙️ 配音 / 口型 / 音频

<!-- manyu:table:audio -->
| 项目 | ⭐ | 说明 | License |
|---|---|---|---|
| [whisper](https://github.com/openai/whisper) | 116538 | 语音识别，字幕与时间轴制作标配 | ✅ MIT |
| [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) | 362 | 少样本中文音色克隆，漫剧配音主力 | ✅ MIT |
| [OpenVoice](https://github.com/myshell-ai/OpenVoice) | 38507 | 即时音色克隆，多语种 | ✅ MIT 🏢 |
| [fish-speech](https://github.com/fishaudio/fish-speech) | 34392 | 多语种 TTS，效果好（注意：模型权重 NC） | ⚠️ CC BY-NC-SA |
| [audiocraft](https://github.com/facebookresearch/audiocraft) | 24122 | Meta MusicGen/AudioGen，BGM 与音效生成 | ✅ MIT |
| [Wav2Lip](https://github.com/Rudrabha/Wav2Lip) | 13317 | 语音驱动口型老牌方案 | ❌ 仅研究用途，禁商用 🏢 |
| [LatentSync](https://github.com/bytedance/LatentSync) | 6472 | 字节开源，SD 架构口型同步 | ✅ Apache-2.0 🏢 |
| [rhubarb-lip-sync](https://github.com/DanielSWolf/rhubarb-lip-sync) | 2970 | 2D 动画口型自动生成，动态漫画对口 | ⚠️ 自定义（读原文） |
| [VoiceStudio](https://github.com/debpalash/VoiceStudio) | 136741 | VoiceStudio is the open-source, fully-local ElevenLabs alterna… | 📚 AGPL-3.0 |
| [index-tts](https://github.com/index-tts/index-tts) | 25697 | An Industrial-Level Controllable and Efficient Zero-Shot Text-… | ⚠️ 自定义（读原文） |
| [pipecat](https://github.com/pipecat-ai/pipecat) | 18237 | Open Source framework for voice agents, multimodal apps, and r… | ✅ BSD-2 |
| [agents](https://github.com/livekit/agents) | 16085 | A framework for building realtime voice AI agents 🤖🎙️📹 | ✅ Apache-2.0 |
| [ten-framework](https://github.com/TEN-framework/ten-framework) | 11291 | Open-source framework for conversational voice AI agents | ⚠️ 自定义（读原文） |
| [openai-agents-js](https://github.com/openai/openai-agents-js) | 4174 | A lightweight, powerful framework for multi-agent workflows an… | ✅ MIT |
| [no-cost-ai](https://github.com/zebbern/no-cost-ai) | 2511 | 80+ free AI services for chat, image, video, voice & APIs (may… | ✅ MIT |
| [cli](https://github.com/MiniMax-AI/cli) | 2288 | Generate text, images, video, speech, and music by MiniMax | ⚠️ 自定义（读原文） |
| [video-podcast-maker](https://github.com/Agents365-ai/video-podcast-maker) | 1766 | Topic → 4K narrated video for coding agents. v5.3.0: local TTS… | ✅ MIT |
| [MiniMax-MCP](https://github.com/MiniMax-AI/MiniMax-MCP) | 1623 | Official MiniMax Model Context Protocol (MCP) server that enab… | ✅ MIT |
| [clipforge](https://github.com/xixihhhh/clipforge) | 1786 | ClipForge（原『带货剪手』/ daihuo-jianshou）：开源 AI 带货短视频神器——上传一张商品图，AI … | 📚 AGPL-3.0 |
| [MOSS-TTSD](https://github.com/OpenMOSS/MOSS-TTSD) | 1439 | A multilingual model for long-form, multi-speaker dialogue syn… | ✅ Apache-2.0 |
| [JJYB_AI_VideoAutoCut](https://github.com/jianjieyiban/JJYB_AI_VideoAutoCut) | 1376 | JJYB_AI 智剪 - 智能视频自动剪辑与AI解说工具（离线TTS、原创解说、混剪、AI配音） | ⚠️ 自定义（读原文） |
| [agnes-video-generator](https://github.com/lcy362/agnes-video-generator) | 1469 | Free AI video generator — open-source & self-hosted. Text/imag… | ✅ MIT |
| [OmniChar](https://github.com/omnichar/OmniChar) | 639 | The open .char format for consistent characters. Face, body, w… | 📚 GPL-3.0 |
| [Phosphene](https://github.com/mrbizarro/Phosphene) | 814 | Phosphene is a free, open-source Mac app for making AI videos,… | ✅ MIT |
| [browser-whisper](https://github.com/tanpreetjolly/browser-whisper) | 240 | In-browser Whisper speech-to-text with WebGPU (WASM fallback).… | ✅ MIT |
| [ComfyUI-Drama3](https://github.com/PedroMarinhoDev/ComfyUI-Drama3) | 234 | Fish Audio Drama 3 text to speech, natively in ComfyUI: voice … | 📚 GPL-3.0 |
| [ai-highlight-clip](https://github.com/toki-plus/ai-highlight-clip) | 110 | AI驱动的长视频高光剪辑工具，自动将数小时的课程、访谈、直播回放转化为数十个爆款短视频。内置Whisper语音识别、大模型(… | ✅ MIT |
| [edge-tts](https://github.com/rany2/edge-tts) | 13010 | Python library and CLI for Microsoft Edge's online text-to-spe… | ⚠️ 自定义（读原文） |
| [ChatTTS-ui](https://github.com/jianchang512/ChatTTS-ui) | 7664 | 一个简单的本地网页界面，使用ChatTTS将文字合成为语音，同时支持对外提供API接口。A simple native we… | ⚠️ 自定义（读原文） |
| [flycut-caption](https://github.com/x007xyz/flycut-caption) | 1790 | A complete video subtitle editing React component with AI-powe… | ⚠️ 自定义（读原文） |
| [video-analyzer](https://github.com/byjlw/video-analyzer) | 1637 | Analyze videos using LLMs, Computer Vision and Automatic Speec… | ✅ Apache-2.0 |
| [sweety-handdraw-video](https://github.com/threerocks/sweety-handdraw-video) | 1419 | 从主题或文章制作完整手绘讲解视频：按部位描线、逐字书写、VoiceStudio 配音、五项内置制作依赖。 | ✅ MIT |
| [AI-generated-English-podcast-videos](https://github.com/liangdabiao/AI-generated-English-podcast-videos) | 198 | 一键生成英文教育短视频 - 自动生成双人流畅对话、语音讲解、教育单词图片。AI生成英语对话的播客视频！一键生成，下载视频，学… | ✅ MIT |
| [video-Ai-note](https://github.com/Jehuge/video-Ai-note) | 129 | 一个智能视频笔记生成工具，支持自动提取视频音频、转写文字，并使用 AI 生成结构化笔记,新增bilibili 视频下载功能。… | ⚠️ 自定义（读原文） |
| [AI-Short-Drama-Studio](https://github.com/JerrIsTheBesta/AI-Short-Drama-Studio) | 102 | 剧流 Studio：开源 AI短剧生成 / AI短剧工作台，支持 LLM、视觉理解、生图、图生视频、配音、字幕与视频剪辑。O… | ✅ MIT |
<!-- /manyu:table:audio -->

### 3.4 🌏 漫画翻译与出海

<!-- manyu:table:translate -->
| 项目 | ⭐ | 说明 | License |
|---|---|---|---|
| [manga-image-translator](https://github.com/zyddnys/manga-image-translator) | 10833 | 图片内文字一键翻译，生肉变熟肉 | 📚 GPL-3.0 |
| [koharu](https://github.com/koharu-rs/koharu) | 7216 | Rust 写的 ML 漫画翻译器，快 | ✅ Apache-2.0 |
| [BallonsTranslator](https://github.com/dmMaze/BallonsTranslator) | 5420 | 深度学习辅助漫画翻译，带图像/文本编辑 | 📚 GPL-3.0 |
| [pyvideotrans](https://github.com/jianchang512/pyvideotrans) | 20243 | Translate the video from one language to another and embed dub… | 📚 GPL-3.0 |
| [VideoLingo](https://github.com/Huanshere/VideoLingo) | 19856 | Netflix-level subtitle cutting, translation, alignment, and ev… | ✅ Apache-2.0 |
| [VideoCaptioner](https://github.com/WEIFENG2333/VideoCaptioner) | 16893 | 🎬 卡卡字幕助手 | VideoCaptioner - 基于 LLM 的智能字幕助手 - 视频字幕生成、断句、校正、字幕翻译… | 📚 GPL-3.0 |
| [OpenCreator](https://github.com/krillinai/OpenCreator) | 15209 | Formerly KrillinAI, VideoTranslation and Dubbing Tool for 120+… | ✅ Apache-2.0 |
| [VidBee](https://github.com/nexmoe/VidBee) | 11373 | Download video and audio from 1000+ sites, transcribe locally … | ✅ MIT |
| [SmartSub](https://github.com/buxuku/SmartSub) | 6447 | 视频转字幕、字幕翻译、AI 配音与声音克隆、字幕烧录——免费开源的一站式桌面工具。基于 Whisper / FunASR 等… | ✅ MIT |
| [YouDub-Desktop](https://github.com/liuzhao1225/YouDub-Desktop) | 6054 | Open-source AI video localization and dubbing for YouTube/Bili… | ✅ Apache-2.0 |
| [awesome-ai-media-cn](https://github.com/JuneYaooo/awesome-ai-media-cn) | 501 | AI 视频制作与自媒体运营工具精选合集 — 涵盖一键生成、文生视频、多平台分发、字幕翻译等 150+ 开源项目，每周更新。 | ⚠️ 自定义（读原文） |
| [iDuanJu](https://github.com/my-name-is-alan/iDuanJu) | 1273 | i短剧：免费开源的 iOS 多源短剧/视频/漫画/Telegram 聚合播放器（SwiftUI + QuickJS 插件沙箱… | 📚 GPL-3.0 |
| [xiaohu-video-translate](https://github.com/xiaohuailabs/xiaohu-video-translate) | 679 | 对 AI 说一句话，把外语视频自动配上中文字幕 —— 下载/转写/翻译/润色/烧录一条龙，全程本地，转写零 API 费 | ✅ MIT |
| [video-watermark-remover](https://github.com/xuliang2024/video-watermark-remover) | 1047 | 开源视频去水印工具：AI 无痕去水印、批量去水印、视频水印去除、抖音去水印，支持视频去字幕、去硬字幕与视频擦除，面向短剧出海… | ✅ Apache-2.0 |
| [baocut](https://github.com/JimLiu/baocut) | 2027 | BaoCut: an AI video agent with an editable timeline. Transcrib… | ⚠️ 自定义（读原文） |
<!-- /manyu:table:translate -->

### 3.5 ✂️ 合成与剪辑

<!-- manyu:table:compose -->
| 项目 | ⭐ | 说明 | License |
|---|---|---|---|
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) | 70854 | 视频合成、字幕烧录、转码的事实标准，各家流水线最后一步都靠它 | 📚 LGPL-2.1 / GPL-2.0 |
| [shotcut](https://github.com/mltframework/shotcut) | 16076 | cross-platform (Qt), open-source (GPLv3) video editor | 📚 GPL-3.0 |
| [NarratoAI](https://github.com/linyqh/NarratoAI) | 12259 | 利用 AI 大模型，一键解说并剪辑视频 | ✅ MIT |
| [openreel-video](https://github.com/Augani/openreel-video) | 6892 | OpenReel Video - Professional browser-based video editor. Open… | ✅ MIT |
| [short-video-factory](https://github.com/YILS-LIN/short-video-factory) | 6560 | 一键生成产品营销与泛内容短视频，AI批量自动剪辑，高颜值跨平台桌面端工具 One click generation of p… | 📚 AGPL-3.0 |
| [pyJianYingDraft](https://github.com/GuanYixuan/pyJianYingDraft) | 5402 | 轻量、灵活、易上手的Python剪映草稿生成及导出工具，构建全自动化视频剪辑/混剪流水线。本项目的CapCut版本正于 ht… | ✅ Apache-2.0 |
| [freecut](https://github.com/walterlow/freecut) | 2429 | FreeCut is a professional-grade video editor that runs entirel… | ✅ MIT |
| [Pallaidium](https://github.com/tin2tin/Pallaidium) | 1581 | PALLAIDIUM — a generative AI movie studio, seamlessly integrat… | 📚 GPL-3.0 |
| [pireel](https://github.com/pireel/pireel) | 1634 | Open-source AI video editor: captions, cuts, B-roll, export to… | 📚 AGPL-3.0 |
| [ai-video-editor](https://github.com/MartinDelophy/ai-video-editor) | 1093 | Open-source, local-first video editor where creators and AI ag… | ✅ MIT |
| [clips-studio](https://github.com/ColinGPT9/clips-studio) | 942 | Clips Kitty: Free open-source AI video clipper. Local Opus Cli… | ✅ Apache-2.0 |
| [autoclip](https://github.com/artbyjazi/autoclip) | 694 | Open-source, local-first AI video clipper. Long video in, capt… | ✅ MIT |
| [hotclip](https://github.com/xixihhhh/hotclip) | 633 | 免费开源的 AI 剪辑 / 直播切片工具:长视频、直播回放、播客一键切成爆款竖屏短视频,直发抖音/快手/B站/小红书/视频号… | 📚 AGPL-3.0 |
| [kinocut](https://github.com/KyaniteLabs/kinocut) | 334 | Guardrailed video editing MCP server for AI agents. FFmpeg, Hy… | ✅ Apache-2.0 |
| [playlet-clip](https://github.com/Anning01/playlet-clip) | 266 | 短剧自动化剪辑 | ✅ Apache-2.0 |
| [youmedhub](https://github.com/kociii/youmedhub) | 126 | 一个基于 AI的视频分析、剪辑工具 | ⚠️ 自定义（读原文） |
| [palmier-pro](https://github.com/palmier-io/palmier-pro) | 14917 | macOS video editor built for AI | 📚 GPL-3.0 |
| [aigcpanel](https://github.com/modstart-lib/aigcpanel) | 5956 | AIGCPanel 是一个简单易用的一站式AI数字人系统，支持视频合成、声音合成、声音克隆，简化本地模型管理、一键导入和使用… | ✅ Apache-2.0 |
| [video-autopilot-kit](https://github.com/Hao0321/video-autopilot-kit) | 2440 | Fill-in-your-own-data framework for YouTube / short-form video… | ✅ MIT |
| [StreamCap](https://github.com/ihmily/StreamCap) | 4596 | Multi-Platform Live Stream Automatic Recording Tool | 多平台直播流自动… | ✅ Apache-2.0 |
| [DramaClip](https://github.com/efarsoft/DramaClip) | 128 | DramaClip 是一款专注于短剧自动高光剪辑的智能系统，采用单系统双模式设计，无需部署多套系统，用户可根据需求自由选择“… | ✅ MIT |
<!-- /manyu:table:compose -->

## 四、📖 网文改编专题（征集中）

网文→漫剧是国内独有的最大场景。当前社区公认的参考链路：

```
网文 txt
  → shuohao-skills / drama-skills 拆角色、排大纲、切分镜
  → Toonflow / ArcReel / LumenX 生成角色资产与分镜图
  → Wan2.2 / HunyuanVideo 图生视频
  → GPT-SoVITS 配音 + Whisper 字幕
  → FFmpeg 合成成片
```

**实测笔记征集中**：欢迎用上面的链路跑一本你自己的小说，把成本、耗时、翻车点写成笔记提 PR，被收录的笔记在本节长期展示。

## 🤝 贡献

欢迎提 PR 收录新项目！请先读 [CONTRIBUTING.md](./CONTRIBUTING.md) 的收录标准。

快速通道：[点这里提 Issue 推荐项目](https://github.com/TWO-ICE/awesome-manyu/issues/new?template=recommend.yml)

## ⚠️ 免责声明

- 本仓库只做链接与信息整理，不托管任何项目代码；
- License 标注来自 GitHub API 与公开资料，可能滞后或错漏，**商用前请务必阅读原仓库 LICENSE 原文**；
- 与本项目收录的任何工具之间无利益关联。

## 🔄 数据保鲜

星数、License、活跃状态由 [GitHub Actions](./.github/workflows/refresh.yml) 每周一自动刷新。数据源在 [`data/projects.json`](./data/projects.json)，README 表格由 [`scripts/refresh.py`](./scripts/refresh.py) 自动生成——**收录新项目请改 JSON 并提 PR，不要直接改 README 表格**。发现数据不对？直接提 Issue。

---

⭐ 觉得有用就点个 Star，这是对整理者最大的激励。
