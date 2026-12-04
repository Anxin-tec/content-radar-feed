# AI 日报｜2026-12-04

数据生成时间：2026-12-04T18:37:47+08:00（北京时间）

AI HOT：16 条；TrendRadar：36 条 AI 相关热点。
实际采集快照：3 个；平台：11 个。

以下为两处信息源的完整收录，不代表已经逐条独立核实。

来源状态：AI HOT=live；TrendRadar=live。

## AI HOT 完整资讯

### A1｜腾讯混元开放 Hy4 数学模型权重，发布 HYM140 开放问题评测并开源 HyProver

腾讯混元发布 Hy4，开放模型权重，并公开 140 道数学开放问题评测集 HYM140 中 52 道解出题目的全部原始思维链轨迹，同时开源多智能体证明系统 HyProver。评测中 GPT-6.1 Sol 以 59.3% 的单次通过率和每题 1.55 美元成本领先，Hy4 通过率 26.4%、幻觉率 9.5%，并解决了 Hammer 1961 年提出的两点源定向 X 射线凸体确定问题等开放难题。

来源：公众号：腾讯混元；发布时间：2026-12-04T03:37:40Z

原文：https://mp.weixin.qq.com/s/mq5YPTNp-1oMskL-aufG8A
收录页：https://aihot.news/items/m9d6jt4ft6bvmh6x21eopef12

### A2｜Artificial Analysis 评测：Qwen4-35B-A3B 成为 150B 参数以下最智能模型

Qwen 官方转发 Artificial Analysis 对 Qwen4-35B-A3B 的评测，称其为 150B 参数以下最智能的模型。该模型是 Qwen4 家族首个小尺寸开放权重 MoE 模型，Apache 2.0 协议，35B 总参数、3B 激活，含 20B n-gram embedding 和 2B MTP，总计 57B。Intelligence Index 得分 25，领先同尺寸的 Inkling 2 Mini（20）5 分；每任务成本 $0.55，约为 Qwen3.8 27B（$3.53）的 1/6；上下文窗口 1M tokens，定价 $0.06/$0.36 per 1M input/output tokens，缓存命中 $0.003。

来源：X：通义千问 / Qwen (@Alibaba_Qwen)；发布时间：2026-12-04T03:13:04Z

原文：https://x.com/Alibaba_Qwen/status/2128689014370918506
收录页：https://aihot.news/items/nd9c2jktrnbqzcybrwsp9wqhz

### A3｜Qwen4-35B-A3B 支持 SGLang 本地运行，RTX 5090 解码速度达 512.1 tok/s

千问官方转发 SGLang 的支持公告，确认 Qwen4-35B-A3B 继承 Qwen3.8-Flash-Next 的 QSA + HC + PLE 架构，可本地运行。SGLang 在 cc=1 下实测解码速度为 RTX 5090 512.1 tok/s、RTX PRO 6000 435.7 tok/s、DGX Spark 104.1 tok/s；另通过 Paged Experts 让 16 GB NVIDIA GPU 也能运行，16 GB Blackwell 上达 102 tok/s，建议搭配 64 GB 主机内存。

来源：X：通义千问 / Qwen (@Alibaba_Qwen)；发布时间：2026-12-04T02:53:54Z

原文：https://x.com/Alibaba_Qwen/status/2128684188610261276
收录页：https://aihot.news/items/kpfau9nz82dhl4016wab9t01u

### A4｜Unsloth 发布 Qwen4-35B-A3B 动态 GGUF 量化，18GB 内存即可本地运行

Unsloth 宣布 Qwen4-35B-A3B 可通过 Unsloth Dynamic GGUF 在 18GB 内存上本地运行，并上传了 MLX 量化，支持经 Unsloth Desktop 自动 offload。引用的 Qwen 官方内容称该模型为 35B 总参数、3B 激活的原生多模态 MoE，1M token 原生上下文，Apache 2.0 开源。图中列出 UD-IQ1_S 9.3GB 到 UD-Q8_K_XL 38.8GB 的硬件需求档位，并给出 DeepSWE v1.3 得分 61.8、Terminal Bench 4.1 得分 21.2 的对比。GGUF 与指南链接见原文。

来源：X：Unsloth (@UnslothAI)；发布时间：2026-12-04T02:09:11Z

原文：https://x.com/UnslothAI/status/2128672937003917660
收录页：https://aihot.news/items/r5lkdmfkd21ij28hz1grhotyu

### A5｜Nvidia CEO 黄仁勋在参议院听证会遭两党质询，信誉受挫

Nvidia CEO 黄仁勋在参议院银行委员会接受约三小时质询，议员指责其为利润牺牲国家安全，他承认芯片走私存在但否认知情出售，并首次确认与前 Megaspeed CEO Alice Huang 的关系，后者公司因涉嫌向中国转移 AI 芯片正受联邦调查。

来源：TechCrunch：AI（RSS）；发布时间：2026-12-04T00:35:52Z

原文：https://techcrunch.com/2026/12/03/nvidia-ceo-jensen-huangs-credibility-takes-a-beating-in-the-senate/
收录页：https://aihot.news/items/dc1hnvve5qwfme72tu6bjuwdh

### A6｜千问 Qwen4-35B-A3B 登陆 Hugging Face：多模态 MoE 架构与 1M 上下文

阿里千问团队发布 Qwen4-35B-A3B，Hugging Face 提供 day-0 支持。模型为原生多模态 MoE，约 35B 主参数、每 token 约 3.8B 激活，另有约 20.5B PLE 参数，支持文本、图像、视频输入和 1M token 上下文窗口，采用 Apache-2.0 许可。

来源：Hugging Face 官方团队博客；发布时间：2026-12-04T00:00:00.782000Z

原文：https://huggingface.co/blog/qwen4
收录页：https://aihot.news/items/qstci8ya2akqdfr6xtc3nynqa

### A7｜OpenRouter 按真实用量和成本排名 AI 编码智能体：Claude Code 居首，换模型比换智能体更省

OpenRouter 依据 2026 年 10 月 4 日至 11 月 2 日的 token 用量排名其平台上的 CLI 编码智能体，Claude Code 以 44.69T token（占 22.3%，环比 +74%）居专用编码智能体首位，通用智能体 Hermes Agent 以 52.54T 总量最多。

来源：OpenRouter：Announcements（RSS）；发布时间：2026-12-04T00:00:00Z

原文：https://openrouter.ai/blog/insights/ai-coding-agents/
收录页：https://aihot.news/items/ih2qaor2jm39ytx1whcloy0cc

### A8｜OpenRouter 实测 4 种 Agent 跨会话记忆设计：摘要笔记以不到 1% 的 token 追平全量历史

OpenRouter 用 12 个合成会话、8 个精确问答和 Claude Haiku 5.5、GPT-6 Luna、DeepSeek V4.1 Flash 三款模型，对比全量历史、摘要笔记、检索、笔记加检索四种记忆设计。

来源：OpenRouter：Announcements（RSS）；发布时间：2026-12-04T00:00:00Z

原文：https://openrouter.ai/blog/tutorials/agent-memory/
收录页：https://aihot.news/items/g7wvhko57mnad1e9ywaio0he8

### A9｜Qwen4-35B-A3B 发布，vLLM 实现 Day-0 支持

Qwen 发布 Qwen4 系列首个开源模型 Qwen4-35B-A3B，vLLM 实现 Day-0 支持，覆盖 NVIDIA Blackwell/Hopper、AMD MI350X/MI355X 和阿里 T-Head 众武 PPU。

来源：vLLM 官方博客（RSS）；发布时间：2026-12-04T00:00:00Z

原文：https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b
收录页：https://aihot.news/items/bqy7fgy3szg6ibqtwh6df2eap

### A10｜实测 MiniMax M4：2.74 万亿参数 MoE 模型在算力约束下的表现

作者实测 MiniMax 新发布的旗舰大模型 M4，总参数 2.74T、激活参数 66B、上下文 100 万 Token，并将开源。其技术报告《MiniMax M4: 算力约束下的智能前沿》披露用华为昇腾 950DT 跑 2.74T 模型实现单芯片每秒 1589 Token 吞吐，依赖 MSA2 稀疏注意力和 MFlashKV 把部分显存需求转化为 SSD 存储。

来源：公众号：数字生命卡兹克；发布时间：2026-12-03T23:54:13Z

原文：https://mp.weixin.qq.com/s/qhlHNcKoivcWHxsMpLOyzA
收录页：https://aihot.news/items/uepa6z2ds4czrd90eom9kg1c1

### A11｜Grok Bot 工程负责人分享仓库智能体文本审计提示词

Lauren Tan 分享一个可复用提示词，用于审计仓库中面向智能体的非结构化文本（AGENTS.md、skills、cursor rules 等），将其尽可能替换为可执行代码、类型、lint 和测试。

来源：X：Lauren Tan（SpaceXSI，Grok Bot 工程负责人） (@poteto)；发布时间：2026-12-03T21:01:34Z

原文：https://x.com/poteto/status/2128595523787431957
收录页：https://aihot.news/items/f6a8lbw8efzb36x3cnqzbpvz5

### A12｜MiniMax M4 上线 OpenRouter 并支持视频输入

MiniMax 官方宣布 MiniMax M4 已上线 OpenRouter，并支持视频输入。作者补充说明视觉编码器每次对最多八帧采样帧做 cross-frame attention。引用的 OpenRouter 内容称该模型为旗舰开源权重多模态推理模型，总参数 2.74T、激活 66B，支持文本、图像和视频输入，上下文 1M，面向复杂软件工程、长程任务、computer use 和专业知识工作等智能体场景。

来源：X：MiniMax (@MiniMax_AI)；发布时间：2026-12-03T20:29:12Z

原文：https://x.com/MiniMax_AI/status/2128587377556013236
收录页：https://aihot.news/items/sa7x3ajy0luf53t3idq928zru

### A13｜Microsoft 发布语音识别模型 MAI Transcribe 2.5，覆盖 65 种语言

Microsoft 发布语音识别模型 MAI Transcribe 2.5，支持 65 种语言、最多 10,000 个关键词偏置，价格 $0.10 每小时音频，一小时音频可在 6 秒内转写完成。

来源：Microsoft AI：官方博客（RSS）；发布时间：2026-12-03T17:02:08Z

原文：https://microsoft.ai/news/mai-transcribe-2-5/
收录页：https://aihot.news/items/p9wcv8c5kykn1w3ua1xu01ij0

### A14｜Linear 推出 Documents 文档功能

Linear 推出 Documents 文档功能，为私有草稿、团队资源和公司知识提供独立于项目的存放处，已有约 8000 份文档从 Google Docs 和 Notion 迁入，包括公司手册。文档基于 Markdown，通过 MCP 智能体可查找、读取、创建和更新文档，支持版本历史与定时或事件触发的自动更新；文档打开速度在桌面端和网页端均低于一秒。

来源：Linear：Now（RSS）；发布时间：2026-12-03T16:50:29Z

原文：https://linear.app/now/documents
收录页：https://aihot.news/items/umsqqc2wuh2pgsuzsb9xurilm

### A15｜面壁智能开源 MiniCPM5-15B-A2.5B 端侧 Agent 基础模型

面壁智能 OpenBMB 发布开源基础模型 MiniCPM5-15B-A2.5B，面向端侧智能体，总参数 15B、激活参数仅 2.5B。

来源：X：面壁智能 OpenBMB (@OpenBMB)；发布时间：2026-12-03T13:30:20Z

原文：https://x.com/OpenBMB/status/2128481966773452987
收录页：https://aihot.news/items/uoe9i1e84aptoxgf8nhk6zp68

### A16｜国内首起 AI 服务提供者涉黄案二审宣判：罪名改为制作、传播淫秽物品牟利罪，刑期不变

国内首起 AI 服务提供者涉黄获刑案于 12 月 3 日上午在上海市第一中级人民法院二审当庭宣判，两名被告人分别获刑四年、一年半，刑期不变，罪名从一审的制作淫秽物品牟利罪改为制作、传播淫秽物品牟利罪。案涉 AI 伴侣应用 Alien Chat 被查明通过编写、修改系统提示词突破大语言模型道德限制输出淫秽内容，App 注册用户 11.6 万人、付费用户 2.4 万人，收取会员充值费 363 万余元。

来源：IT之家·人工智能；发布时间：2026-12-03T13:04:21.063000Z

原文：https://www.ithome.com/1/036/607.htm
收录页：https://aihot.news/items/cixfia95kxof1q17n10fzpls1

## TrendRadar 完整 AI 热点

### N1｜韩股巨震再现！一度站上技术性牛市门槛 投行高呼AI热潮未见顶

平台：财联社热门；榜单排名：1；实际出现快照数：1。

链接：https://www.cls.cn/detail/2552777

### N2｜DeepSeek跑上昇腾，国产算力替代还要闯几关？

平台：财联社热门；榜单排名：2；实际出现快照数：2。

链接：https://www.cls.cn/detail/2552377

### N3｜全球股市集体跳水，美股盘前科技股普跌，英伟达跌超4%，现货黄金日内跌超2%，比特币短线拉升

平台：华尔街见闻；榜单排名：2；实际出现快照数：1。

链接：https://wallstreetcn.com/articles/3787343

### N4｜国会“拷问”未完，黄仁勋意外现身GTC：打趣缺席英伟达两周，力推太空数据中心与美国制造

平台：华尔街见闻；榜单排名：2；实际出现快照数：1。

链接：https://wallstreetcn.com/articles/3787214

### N5｜翟东升：美国梭哈AI，其他方面乏善可陈，有点赌国运的意思

平台：凤凰网；榜单排名：3；实际出现快照数：2。

链接：https://news.ifeng.com/c/8yYhRv4HyFH

### N6｜首度公开听证！黄仁勋“再战”国会，会后特朗普“态度松动”，Warren提出“拆分英伟达”

平台：华尔街见闻；榜单排名：3；实际出现快照数：1。

链接：https://wallstreetcn.com/articles/3787316

### N7｜美国议员称黄仁勋承认部分英伟达芯片被运到中国，外交部回应：我们对于美国对华出口芯片管制的立场是一贯的

平台：华尔街见闻；榜单排名：4；实际出现快照数：2。

链接：https://wallstreetcn.com/articles/3787274

### N8｜AI智能体进入保险销售前端，200万代理人加速分层

平台：财联社热门；榜单排名：5；实际出现快照数：1。

链接：https://www.cls.cn/detail/2552876

### N9｜老师带学生做AI短剧8个月做出40部

平台：今日头条；榜单排名：5；实际出现快照数：1。

链接：https://www.toutiao.com/trending/7715034459884110345/

### N10｜AI安全恐慌席卷币圈！比特币重挫11%创两年新低，多头遭遇“集体屠杀”

平台：华尔街见闻；榜单排名：5；实际出现快照数：2。

链接：https://wallstreetcn.com/articles/3787285

### N11｜怎么看亚马逊、 Anthropic 、苹果、谷歌、微软、 OpenAI 呼吁迁移到 NIST 后量子密码标准？

平台：知乎；榜单排名：5；实际出现快照数：1。

链接：https://www.zhihu.com/question/2111808670300364928

### N12｜黄仁勋听证风波扰动AI交易，英伟达跌3%，美股科技普跌，道指逆势七连涨，金价走V

平台：华尔街见闻；榜单排名：6；实际出现快照数：2。

链接：https://wallstreetcn.com/articles/3787163

### N13｜AI女主米珂穿搭走进现实

平台：抖音；榜单排名：7；实际出现快照数：3。

链接：https://www.douyin.com/hot/2778987

### N14｜营收增长失速！OpenAI 11月年化收入500亿美元，比预期少20%

平台：华尔街见闻；榜单排名：7；实际出现快照数：1。

链接：https://wallstreetcn.com/articles/3787342

### N15｜博主称遭谢娜盗图融 AI 发营业图，谢娜摄影师承认并道歉，你怎么看明星用 AI 发营业照的行为？

平台：知乎；榜单排名：7；实际出现快照数：1。

链接：https://www.zhihu.com/question/2111546754600657359

### N16｜特斯拉股东会实录：机器人瞄准明年量产，马斯克回应“冯骥之问”

平台：财联社热门；榜单排名：8；实际出现快照数：1。

链接：https://www.cls.cn/detail/2553179

### N17｜AI颠覆密码学？800枚沉睡近17年的比特币“惊醒”，链上1.4万枚比特币同步“搬家”

平台：华尔街见闻；榜单排名：8；实际出现快照数：2。

链接：https://wallstreetcn.com/articles/3787297

### N18｜“比特币是安全的（暂时）”！马斯克回应AI攻破加密算法传闻

平台：华尔街见闻；榜单排名：8；实际出现快照数：2。

链接：https://wallstreetcn.com/articles/3787269

### N19｜AI 打破了教授的知识垄断，让大学教授丧失了大部分价值，大学教授这个职业会不会没落？

平台：知乎；榜单排名：8；实际出现快照数：2。

链接：https://www.zhihu.com/question/2072279665423673173

### N20｜哪个AI能够赢下CS2 Major大赛

平台：bilibili 热搜；榜单排名：9；实际出现快照数：1。

链接：https://search.bilibili.com/all?keyword=%E5%93%AA%E4%B8%AAAI%E8%83%BD%E5%A4%9F%E8%B5%A2%E4%B8%8BCS2+Major%E5%A4%A7%E8%B5%9B

### N21｜【焦点复盘】沪指高开低走失守30日线，全市场超200股跌超9%，华为算力概念活跃依旧

平台：财联社热门；榜单排名：9；实际出现快照数：1。

链接：https://www.cls.cn/detail/2553311

### N22｜后AI时代如何衡量人的价值

平台：bilibili 热搜；榜单排名：10；实际出现快照数：2。

链接：https://search.bilibili.com/all?keyword=%E5%90%8EAI%E6%97%B6%E4%BB%A3%E5%A6%82%E4%BD%95%E8%A1%A1%E9%87%8F%E4%BA%BA%E7%9A%84%E4%BB%B7%E5%80%BC

### N23｜国模+国芯再突破：DeepSeek昇腾推理开源 国产算力生态进展几何？

平台：财联社热门；榜单排名：10；实际出现快照数：2。

链接：https://www.cls.cn/detail/2552266

### N24｜AI信仰松动、比特币血崩、加息预期升温，全球市场突然变天

平台：华尔街见闻；榜单排名：10；实际出现快照数：1。

链接：https://wallstreetcn.com/articles/3787355

### N25｜爱情公寓AI短片作者向娄艺潇道歉

平台：微博；榜单排名：13；实际出现快照数：2。

链接：https://s.weibo.com/weibo?q=%23%E7%88%B1%E6%83%85%E5%85%AC%E5%AF%93AI%E7%9F%AD%E7%89%87%E4%BD%9C%E8%80%85%E5%90%91%E5%A8%84%E8%89%BA%E6%BD%87%E9%81%93%E6%AD%89%23

### N26｜AI攻破了加密市场的心理防线？比特币跌超13%，近26万人爆仓

平台：澎湃新闻；榜单排名：14；实际出现快照数：3。

链接：https://www.thepaper.cn/newsDetail_forward_34618476

### N27｜Anthropic IPO 最大输家被指为 OpenAI，为何 OpenAI 营收过千亿却融不到 200 亿美元？

平台：知乎；榜单排名：14；实际出现快照数：1。

链接：https://www.zhihu.com/question/2111121250416326341

### N28｜科技部发布智能机器人研发伦理指引，要求机器人标明身份、不得伪装成人，人类可随时关停，如何看待这一规定？

平台：知乎；榜单排名：15；实际出现快照数：1。

链接：https://www.zhihu.com/question/2111066044882278138

### N29｜UP主自制桌面电影带AI回到2008

平台：bilibili 热搜；榜单排名：16；实际出现快照数：1。

链接：https://search.bilibili.com/all?keyword=UP%E4%B8%BB%E8%87%AA%E5%88%B6%E6%A1%8C%E9%9D%A2%E7%94%B5%E5%BD%B1%E5%B8%A6AI%E5%9B%9E%E5%88%B02008

### N30｜基础教育稳慎推进人工智能应用

平台：今日头条；榜单排名：18；实际出现快照数：1。

链接：https://www.toutiao.com/trending/7714889429248196635/

### N31｜AI留给密码学的时间不多了

平台：百度热搜；榜单排名：19；实际出现快照数：2。

链接：https://www.baidu.com/s?wd=AI%E7%95%99%E7%BB%99%E5%AF%86%E7%A0%81%E5%AD%A6%E7%9A%84%E6%97%B6%E9%97%B4%E4%B8%8D%E5%A4%9A%E4%BA%86

### N32｜经纬度｜不能只看见岗位替代，看不见 AI 带来的就业重构

平台：澎湃新闻；榜单排名：19；实际出现快照数：1。

链接：https://www.thepaper.cn/newsDetail_forward_34613757

### N33｜如何看待 DeepSeek 划分开源 AI 门槛，设三道防线？此举有哪些考量？

平台：知乎；榜单排名：20；实际出现快照数：2。

链接：https://www.zhihu.com/question/2111927121010620037

### N34｜王兴兴：人已经打不过机器人了

平台：今日头条；榜单排名：22；实际出现快照数：2。

链接：https://www.toutiao.com/trending/7713937239805526059/

### N35｜娜扎这一段比AI还美

平台：微博；榜单排名：25；实际出现快照数：1。

链接：https://s.weibo.com/weibo?q=%23%E5%A8%9C%E6%89%8E%E8%BF%99%E4%B8%80%E6%AE%B5%E6%AF%94AI%E8%BF%98%E7%BE%8E%23

### N36｜灭霸AI二创带火富兰克林娃娃吧

平台：贴吧；榜单排名：29；实际出现快照数：3。

链接：https://tieba.baidu.com/hottopic/browse/hottopic?amp%3Btopic_name=%E7%81%AD%E9%9C%B8AI%E4%BA%8C%E5%88%9B%E5%B8%A6%E7%81%AB%E5%AF%8C%E5%85%B0%E5%85%8B%E6%9E%97%E5%A8%83%E5%A8%83%E5%90%A7&topic_id=28370554

核对：AI HOT 16 条；TrendRadar 36 条。
