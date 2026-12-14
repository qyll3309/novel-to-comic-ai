# B站学习记录与应用档案

本档案依据 2026-12-03《B站研究综合索引_v2》、R1《B站与外部学习记录》、R2研究证据索引、R3《深度学习记录》整理。公开视频地址按原记录保留（去除跟踪参数）。本次上传没有重新播放视频；“实际观察”均指历史报告记载的画面、字幕和工具覆盖，不是此次观测。严禁把名义时长、抽帧或播放完毕等同于完整观看。

## 一、第一、二批系统学习（V01–V13）

截至2026-12-03的历史快照：67个唯一BV，实际部分研读13部（名义原长3:13:09），51部仅标题/目录/简介线索，3部会员专享正片未研读；严格完整连续视听核验为0。第二批7部为全时间轴主要章节抽帧（名义2:07:07，包含于13部）；第一批有一部播放器自然结束但仍为视觉抽样。以上统计不代表完整学习时长。不同批次重叠的视频不可直接相加。

| 编号/视频 | 原长 | 历史学习覆盖及成果 |
|---|---:|---|
| V01 [程序员鱼皮：DeepSeek Super Agent](https://www.bilibili.com/video/BV1kr4h6fExw/) | 12:19 | 画面、即时字幕约59.6秒采样窗口、评论及主页；Agent动作循环、任务路由与独立上下文 |
| V02 [贝果Official：MOSS CharRef v2](https://www.bilibili.com/video/BV1CR1szrEd5/) | 01:12 | 画面抽样，播放器到尾；项目README；角色身份和画风可分离，但控制条件可能互相竞争 |
| V03 [大触来了：分镜真是太简单了](https://www.bilibili.com/video/BV1RmUYBuEUw/) | 05:40 | 人类漫画草图，实时字幕约45.2秒；画格主次、叙事中心 |
| V04 [小李xiaolxl：整页漫画与单字精修](https://www.bilibili.com/video/BV183sY63EeD/) | 03:26 | 分镜和编辑示例、字幕约35.6秒；配色及局部修补是候选，不证明三行提示万能 |
| V05 [唐国梁Tommy：Agent持续学习](https://www.bilibili.com/video/BV13kKV6CEC7/) | 09:05 | 内嵌画面、经验迁移、学习验收；保存知识不能代替陌生任务验证 |
| V06 [南哥AGI研习社：GraphRAG对比](https://www.bilibili.com/video/BV1maHxeYEB1/) | 34:20 | README、界面、命令、401失败和查询输出；未见完整最终比较，不判胜负 |
| V07 [记忆写入、巩固、检索、遗忘](https://www.bilibili.com/video/BV1opKr6FEBC/) | 09:02 | 即时字幕及主轴抽帧到尾；经验有生命周期与适用条件 |
| V08 [Agent记忆为何仍反复犯错](https://www.bilibili.com/video/BV1ECWH6dEkR/) | 16:00 | 28个节点、相关论文核证；错误反馈与实际学习成效分开 |
| V09 [Claude Code上下文压缩与恢复](https://www.bilibili.com/video/BV1nJ396JEmC/) | 14:35 | 20节点、公开文档核证；摘要可能丢失事实，外部状态支撑恢复 |
| V10 [Hermes Agent记忆架构](https://www.bilibili.com/video/BV17KoFBBEqM/) | 22:51 | 约23节点、版本差异核证；快照、原文历史、检索、工作状态分层 |
| V11 [五大Agent Memory项目对比上](https://www.bilibili.com/video/BV1p2DyB4Ee3/) | 15:11 | 约23节点；不同架构解决不同记忆问题 |
| V12 [多种记忆框架比较下](https://www.bilibili.com/video/BV1orQJB2Edt/) | 24:57 | 22节点、原论文/项目核证；特定模型和任务效果不能普遍化 |
| V13 [Claude Code六维记忆](https://www.bilibili.com/video/BV1z6SXBzEYh/) | 24:31 | 24节点、公开记忆文档；规则、动态事实、会话记录、周期复盘分开 |

V07–V13为同一UP主唐国梁Tommy的连续专题学习。三条未研读会员专享正片（BV1CYKY6nEok、BV1ebg16jELx、BV1kvgx66EZi）未计入实际研读。原有51条线索只表示待查，不当成已掌握。

原报告八份专题：Agent架构与经验召回；角色参考与画风解耦；整页漫画与阅读节奏；知识管理与经验迁移；记忆生命周期与上下文恢复；Hermes四层记忆；十种记忆框架与元学习；Claude Code六维记忆。八专题的综合应用如下：

- ReAct、路由与独立上下文：以真实动作和观察推进，按任务隔离资料，使用证据验证实际完成。不会因为使用多Agent自动提高质量。
- 角色参考与画风：历史MOSS资料记录身份指标50%→61%、姿态/场景85%→78%、采样耗时约1.4倍。这是作者特定条件的报告，不是本项目复测、当前产品通用指标或多角色中文漫画的结果。启发是条件控制存在权衡。
- 轻量索引先行：关键词定位后读取完整相关场景；稳定ID、版本和正确关联比扩大无关上下文更重要。GraphRAG在关系密集或整体性问题中可作为候选，不能因为复杂就优于文件索引。
- 记忆生命周期：写入、适用、修订、失效；动态状态及时回读。历史视频与后来公开文档曾出现摘要检索/原文检索口径差别，说明不能依视频固定当前工具机制。
- 学习验证：某个记忆系统在目标模型特定基准有收益，不意味着所有模型、偏好任务也提升。以留出任务、反例和成本检验，不宣称模型权重已经变化。
- 历史三项纯标准库合成实验曾复跑并与保存结果一致；不是实际漫画生成或平台记忆机制测试。原报告中4个声称完成的模拟记录有2个不真实，启发用实物与回读确认，而不是从状态文字推断完成。

## 二、R1 人类漫画与剪辑学习

历史记录四条播放器到结尾，采用时间点抽帧、可见字幕、作者说明，名义总长约5:39；未确认连续音轨和每帧内容。

| 视频 | 实际观察时间点（约） | 运用与证据边界 |
|---|---|---|
| [与成YUCHENG：分镜为何像流水账](https://www.bilibili.com/video/BV1XonG65EMw/) | 00:43–00:52 电梯按钮、画笔指向多余镜头 | 缩减机械重复动作；对真正有情绪价值的等待保留反应和结果 |
| [与成YUCHENG：电话分镜的叙事感](https://www.bilibili.com/video/BV1sdWo6YECw/) | 00:38 两端空间与反应；00:54 手写总结 | 先明确双方位置及行动，再切换镜头；跨空间信息不要误当同一现场 |
| [千舟cut：交叉剪辑](https://www.bilibili.com/video/BV1vU4y1V7f6/) | 00:45、01:42 多场景序列示例 | 区分同时发生的多地点与同一事件内外机位；飞艇实验外景独立降低双艇误读 |
| [与成YUCHENG：一格空镜](https://www.bilibili.com/video/BV1eWnr6hEvf/) | 00:35 天际线与月亮、人物反应之间的环境格 | 安静格承接情绪或人声；不必每场强制空镜，尚未单因素验证 |

## 三、R2 新增学习材料（跨组去重9部）

历史索引列出的A组三条名义46:06，C组六条51:53，合计97:59；不是实际连续观看。A组记录倍速折算，但存在开始偏差；不同视频与早期专题可能交叠，不能重复统计。按当时公开说明、实际报告中的画面或字幕覆盖分层使用，未能核到的内容仍未知。

| 视频 | 原长 | 学习方向 |
|---|---:|---|
| [老白的分镜：分镜是再创作](https://www.bilibili.com/video/BV1kD1AYvEFd/) | 17:48 | 提取叙事变化，不逐句机械翻译 |
| [邪道漫画水泥小火炉：漫画分镜易读](https://www.bilibili.com/video/BV1hHHC6YESj/) | 17:30 | 视觉引导、读序、信息承载 |
| [邪道漫画水泥小火炉：角色塑造](https://www.bilibili.com/video/BV1ruA3zoExy/) | 10:48 | 人物选择、动机与演出 |
| [MOSS：雷昂分镜演示](https://www.bilibili.com/video/BV1yUso6AE92/) | 12:26 | AI工作流及候选工具 |
| [MOSS漫画创作工作台](https://www.bilibili.com/video/BV1UExE6AEoQ/) | 04:13 | 图文工作台和操作分工 |
| [提示词、调色盘与单字精修](https://www.bilibili.com/video/BV183sY63EeD/) | 03:25 | 文字编辑（与V04同BV；两份记录名义时长相差1秒） |
| [老白的分镜：正反打](https://www.bilibili.com/video/BV1QB4y1r73i/) | 19:24 | 空间、视线及镜头方向 |
| [本本皇叔：同一段起床](https://www.bilibili.com/video/BV18vs16VEEi/) | 05:27 | 同事件的不同节奏 |
| [本本皇叔：分镜情绪](https://www.bilibili.com/video/BV1QPkHzMER7/) | 06:58 | 动作、镜头与情绪 |

## 四、R3 深度学习实录（五条视频）

历史日期2026-12-06；登录态浏览器打开作者合集，实际播放并在特定时间点取帧。五条名义总长约6分钟，未确认音轨或逐帧内容，取帧与时钟约有1秒误差。

| 视频 | 实际观察 | 可验证的项目应用 |
|---|---|---|
| [画漫画的阿C：对话如何引导阅读视线](https://www.bilibili.com/video/BV1JSs86mEbv/) | 00:42–01:10 修改首排气泡、角色尺寸，最后绘蓝色读序线 | 问答顺序同时由视觉距离、格线、尾尖影响；右起示例需适配中文左起 |
| [阿C：对话框布置](https://www.bilibili.com/video/BV1EQs86jEj5/) | 00:16群像/漂浮泡；00:29–00:35格内归属；00:46–00:51移泡加尾；末段对照 | 气泡几何先做小样，再决定重画或确定性修改 |
| [阿C：分格大小控制情绪](https://www.bilibili.com/video/BV1EGWv6sEuz/) | 00:27格面积；00:59–01:13星夜接触主格；01:19–01:40改下排与静默星空 | 画面焦点与格面积、首次入眼时机同查；安静格不是机械冗余 |
| [与成YUCHENG：双人对话](https://www.bilibili.com/video/BV16znd61EEs/) | 00:17–00:30正脸重复问题；00:37–00:48建立同桌、站位、结果；末段改前后 | 先建立对话双方关系和空间，再以近景表现反应与情绪 |
| [与成YUCHENG：一格空镜](https://www.bilibili.com/video/BV1eWnr6hEvf/) | 00:17–00:24密集表情和对白；00:37远景；00:41–00:49回人物 | 环境格可以承接对白/氛围；先验证手、杯、呼吸的小停顿是否足够 |

独立验证：R3气泡原型将回答下移37像素仍回读；让提问更接近首句后有一次顺读。咖啡馆两种成图都漏反驳前因，局部返工补回后第三名隔离读者实际读出。绘画实证不能归因于单个视频或单一技法；详细记录见 [实验记录](实验记录.md)。

## 五、专业资料与一手来源交叉核查

- [小学馆气泡讲座](https://shincomi.shogakukan.co.jp/training/006.html)：站位、气泡与说话者；日文读向须适配。
- [Kirtley等漫画读序眼动研究](https://doi.org/10.1002/acp.4018)：框线和文字位置影响视觉路径；不是中文漫画具体布局保证。
- [集英社和月伸宏访谈](https://jumpsq.shueisha.co.jp/contents/manganogokui7/interview4.html)：按情绪及展示空间分格。
- [Cohn/Campbell页面布局研究](https://visuallanguagelab.com/P/NCHC_pagelayouts2.pdf)、[跨文化注意力类型研究](https://visuallanguagelab.com/P/NC_Cross-Cultural.pdf)：格间隔断与聚焦方式；统计描述不等同固定构图规范。
- [CLIP STUDIO气泡示例](https://tips.clip-studio.com/ja-jp/articles/4811?org=1)、[气泡实作](https://tips.clip-studio.com/en-us/articles/863)：格、尾尖、填色、文字可分层调整；未运行软件。
- [DiffSensei论文](https://openaccess.thecvf.com/content/CVPR2025/papers/Wu_DiffSensei_Bridging_Multi-Modal_LLMs_and_Diffusion_Models_for_Customized_Manga_CVPR_2025_paper.pdf)：多角色身份与布局控制、文字后期，未复现。
- [长任务Agent工程案例](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)：跨会话真实文件与状态，不能因有记录就忽略记录错误。

这些引用按历史研究档案整理，并未在本次重新验证链接内容。现行项目仅将经本项目实证支持、或明确标为试行的经验转化为规则；不要求每次生产重看视频。未发布会员正片、视频帧、他人素材或完整原著。

使用方式见 [外部调研与知识运用](外部调研与知识运用.md)，其他社区证据见 [社区S系列](社区S系列.md)。
