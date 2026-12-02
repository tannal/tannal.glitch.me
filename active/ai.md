

# How secret frontier AI methods eventually become known

You're partly right. Since about 2023, OpenAI, Anthropic and Google publish much less. The GPT-4 technical report, for example, explicitly withheld its architecture, data and training methods. But secrets in this field tend to leak quickly, and history shows that today's secrets usually come out later.

## How the secrets get out

| Channel | Examples |
| --- | --- |
| **Open labs replicate and publish** | OpenAI hid how o1 worked (Sept 2024). About 4 months later, **DeepSeek-R1** published a full recipe (RL with verifiable rewards plus GRPO) that matched it. DeepSeek, Qwen, Kimi, GLM, MiniMax, Meta and AI2 write detailed technical reports. |
| **People move between labs** | Anthropic was founded by people from OpenAI. Thinking Machines (Schulman, Murati) and Discovery Loop (Dean, Vinyals) followed later. California doesn't enforce non-compete agreements, so know-how travels with people. |
| **Talks, podcasts, blogs** | Melvin Johnson's talk on Gemini 4 post-training (rubrics, hidden tests, dogfooding) gave away a lot of the method without code. |
| **Selective papers** | Labs still publish pieces: process reward models, deliberative alignment, Constitutional AI, interpretability, Google research papers. |
| **System cards, model cards, regulation** | Safety reports reveal training details. California's SB 53 (2025) and the EU AI Act add transparency requirements. |
| **Lawsuits and leaks** | Court documents in cases like Musk v. OpenAI and NYT v. OpenAI exposed internal emails and data practices. |
| **Reverse engineering** | Researchers probe models through their APIs. Carlini et al. (2024) extracted hidden layer sizes of production models from API outputs. Tokenizers, pricing and speed also reveal architecture hints. |
| **Independent rediscovery** | Good ideas are often simple, so several groups find them at about the same time. |
| **Patents** | Published about 18 months after filing. |

## What history suggests about "after 10 years"

| Secret | When it was revealed |
| --- | --- |
| Bletchley Park breaking Enigma (1940s) | About 30 years later (1970s) |
| GCHQ invented public-key cryptography (Ellis and Cocks, 1970–73) | 1997, about 25 years later. RSA had been rediscovered independently in 1977. |
| Google's internal infrastructure (GFS, MapReduce, Bigtable) | Published a few years after internal use; then open source (Hadoop) made it common knowledge |
| OpenAI's o1 reasoning recipe | About 4 months later (DeepSeek-R1) |

The pattern is that AI algorithms spread far faster than military secrets did: usually in 6–24 months, not decades. Within 10 years, core ideas are almost always public through papers, retrospectives, memoirs, oral histories and open-source code.

## What stays secret longer
The algorithms are rarely the real moat. Harder to copy:
- **The data:** the exact data mix, filtering, synthetic data pipelines, and the internal evaluation sets.
- **Infrastructure:** training at scale on tens of thousands of chips, fault tolerance, RL rollout systems.
- **Hands-on know-how:** which of thousands of small tricks actually matter, and the hyperparameters.
- **Feedback loops from products:** for example, 100k internal engineers dogfooding Gemini, or ChatGPT's user signals.
- **Team and culture:** fast iteration and good research judgment.

That's why openly published methods don't immediately produce equal models. You need compute, data, engineering and people too.

## How to follow along now
1. **Open technical reports:** DeepSeek, Qwen, Kimi, GLM, AI2 (OLMo, Tülu), and NVIDIA Nemotron. These are often the best public descriptions of frontier methods.
2. **Analysts:** Nathan Lambert's *Interconnects*, *SemiAnalysis* (often well informed, sometimes opinionated), and Hugging Face blog posts.
3. **Talks and podcasts:** AI Engineer conferences, Latent Space, Dwarkesh Patel, and NeurIPS/ICML invited talks.
4. **Primary documents:** system cards, model cards, safety frameworks, and job postings, which hint at what labs are building.
5. **Signals in hindsight:** when several open labs start doing the same thing at once, it's usually what the closed labs did a year earlier.

**In short:** the details of frontier algorithms are temporarily secret, not permanently. Open replication, people changing labs and independent rediscovery mean the core ideas usually become public within 1–2 years. The engineering, data and organizational know-how is what stays hidden longest.

| 架构类型 | Hugging Face 上的存在感 | 现状说明 |
| --- | --- | --- |
| Transformer / LLM | 极高 | 绝对主流 |
| 扩散模型 | 很高 | 图像/视频生成主力 |
| CNN / 传统视觉 | 中等 | 仍有大量经典模型 |
| State Space / Mamba | 中等偏高 | 新兴竞争者 |
| Boltzmann / RBM | 极低 | 基本只剩历史和研究兴趣 |
| 现代 Energy-Based | 低到中等 | 有一些实验性工作 |

| Trend | Core idea | Examples |
| --- | --- | --- |
| RLVR goes mainstream | Reward = an executable check (tests pass, answer matches). In 2026 it shows up in nearly every lab's training reports. | DeepSeek-R1, Qwen3, Magistral, Gemma 3, MiMo |
| GRPO becomes a family | Few labs run plain GRPO anymore. Each patches stability, length bias or sampling. Hugging Face's RL library (TRL) now uses the DAPO loss by default. | DAPO, Dr. GRPO, GSPO (Qwen), CISPO (MiniMax) |
| Hybrid rewards | Rule-based checks + outcome reward models + generative judges. Judges are kept anchored to verifiable signals. | Kimi K2, GLM-5 |
| Rubric-based RL | Replace one pass/fail bit with a detailed rubric: partial credit, edge cases, "would this patch get merged?" | Gemini 4 (below) |
| The reward becomes an environment | Agentic RL: one sandbox per rollout. The model opens files, runs commands and uses tools, and is rewarded on the final outcome. | Cursor Composer, Kimi K3, Nemotron 3 Ultra, MiniMax Forge |
| RL → distillation | Train domain expert models with RL, then merge them into one student via multi-teacher on-policy distillation. | DeepSeek-V4, MiMo-V2-Flash |
| Anti-reward-hacking and honesty | Treat graders as an attack surface. Penalize "fabrication", i.e. claiming tests ran when they didn't. | Gemini 4, Anthropic, OpenAI |
| AI-assisted R&D ("recursive self-improvement") | Models help build the next models. | Google's Koray Kavukcuoglu credits this for Gemini 4's pace. Anthropic says Claude "leads" about 26% of its R&D work. |

Christiano 2017 → InstructGPT → Constitutional AI → DPO → DeepSeekMath (GRPO) → DeepSeek-R1 → DAPO / GSPO.

| Person(s) | Contribution |
| --- | --- |
| Richard Sutton & Andrew Barto | Foundations of RL; won the 2024 Turing Award, a nice link to your awards table |
| Paul Christiano, Jan Leike, Dario Amodei et al. | Deep RL from Human Preferences (2017), the founding RLHF paper |
| John Schulman | TRPO and PPO; led ChatGPT post-training. Later at Anthropic, then Thinking Machines |
| Daniel Ziegler, Nisan Stiennon et al. | First RLHF on language models (2019) and Learning to Summarize from Human Feedback (2020) |
| Long Ouyang, Jeff Wu, Ryan Lowe et al. | InstructGPT (2022), the template for SFT → reward model → PPO |
| Yuntao Bai, Jared Kaplan et al. (Anthropic) | HH-RLHF dataset and Constitutional AI / RLAIF (2022) |
| Jason Wei, Quoc Le, Hyung Won Chung | FLAN instruction tuning and chain-of-thought prompting |
| Eric Zelikman & Noah Goodman | STaR (2022): self-taught reasoning by bootstrapping on correct answers, a direct precursor of RLVR |
| Karl Cobbe, Hunter Lightman et al. | GSM8K verifiers and process reward models |
| Rafael Rafailov, Archit Sharma, Eric Mitchell, Stefano Ermon, Chelsea Finn, Chris Manning | DPO (2023) |
| Noam Brown, Jakub Pachocki, Łukasz Kaiser and the o1 team | Reasoning via RL and test-time compute (o1, 2024) |
| Zhihong Shao, Daya Guo et al. (DeepSeek) | GRPO (DeepSeekMath, 2024) and DeepSeek-R1 (2025, published in Nature), which made large-scale RLVR open and reproducible |
| Nathan Lambert (AI2) | Tülu 3, coined the term "RLVR", author of the open RLHF Book |

所以现在更强调 Agent UI（执行步骤、工具调用卡片、待确认操作、产物预览、历史可回溯），而不是单纯的对话气泡。

对很多企业场景，MCP 工具 + Skills + 良好 prompt/路由 已经足够，不需要立刻微调。

最佳实践是结合起来：MCP/Skills 负责接口和流程知识，小规模 SFT/RL 负责策略和校准。


很难快速扩到普通岗位或更广泛人群（一旦放松筛选，虚假和低质量问题就容易回来）
高度依赖持续找到足够多的“真正优质且在招”的公司和“真正愿意动”的顶尖工程师
在供给没那么稀缺、或者公司付费意愿没那么高的市场（比如国内很多中低端岗位），同样的模式会很难跑通

把“抛问题的人”当成优先互动对象，而不是广撒网加所有人。长期在这些场域里稳定输出有用回复，需求会自己找过来。

先装成用户：进 3-5 个 TG/论坛，先问“最近 Claude 稳定的有哪些？”“中转站怎么选？”，建立信任。

中国技术人不是没有能力做 hard tech，而是机会成本太高——同样的时间和脑力，去赚快钱的确定性远高于去啃芯片、基础模型、材料、机器人这些硬骨头。

有经典观点（张维迎等）反复被引用——在制度不确定、产权保护不够清晰的环境下，聪明人更倾向于做套利（利用信息差、政策差、供需差），而不是去做真正的创新。

中国团队重商业变现、营销和客户渠道，是真实且明显的现象，不是错觉。全球其他地方也有商业化压力，但很少像中国这样，把“怎么卖、怎么获客”放在如此核心、甚至优先于技术本身的位置。这既是竞争环境倒逼的结果，也塑造了中国互联网/科技公司的独特打法。

圈子和信任变得更重要：单打独斗难度上升，有实战小圈子、有复购客户的人优势明显。

| 赛道 | 状态 | 说明 |
| --- | --- | --- |
| 中转站 | 明显降温 | 竞争白热化，利润率下降，官方风控加严，很多人说“红利过了” |
| AI 课程 / 提示词 | 严重内卷 | 纯卖课越来越难，客户要的是“能直接用的结果” |
| 一人公司（OPC） | 成为主流叙事 | 政策也开始鼓励，大量讨论“用 AI 搭一人公司做企业交付” |
| FDE / 企业落地 | 快速上升 | 前线部署工程师、AI 落地实施成为新香饽饽，薪资和需求都在涨 |
| AI 接单服务 | 数据最硬 | 闲鱼上半年 AI 服务订单近千万单，编程建站、PPT、工作流部署、漫剧代工最火 |
| 出海 + SEO | 持续被推荐 | 国内卷存量，海外客单价更高 |
| 垂直行业交付 | 被反复强调 | 懂行业 + 会用 AI 的人，比纯工具人值钱得多 |



| 时期 | 主要快钱手法 | 核心逻辑 | 和现在AI玩法的相似性 |
| --- | --- | --- | --- |
| 2010-2015 移动互联网早期 | 应用市场刷量、ASO、换量、积分墙 | 流量套利 | 高 |
|  | 团购、O2O地推、补贴羊毛 | 利用平台烧钱 | 中 |
|  | 微商、代理分销（面膜、权健类） | 社交裂变+信任变现 | 高（和现在私域类似） |
| 2015-2018 | 公众号互推、软文、知识付费第一波 | 内容流量变现 | 很高 |
|  | 电商刷单、空包、评价套利 | 平台规则漏洞 | 中 |
|  | 共享单车/充电宝地推、押金玩法 | 风口补贴套利 | 中 |
| 2018-2021 | 抖音/快手早期带货、直播 | 新流量入口红利 | 很高 |
|  | 拼多多砍价、社交电商 | 下沉市场信息差 | 中 |
|  | 知识付费第二波（得到、喜马拉雅、千聊） | 焦虑变现 | 很高 |
|  | 跨境电商早期（速卖通、亚马逊铺货） | 供需差+物流 | 中高 |
| 2021-2023 | 直播带货成熟期、短视频矩阵 | 内容规模化 | 高 |
|  | NFT/数字藏品、元宇宙概念 | 纯情绪和叙事套利 | 高（更泡沫） |
|  | 社区团购地推、团长 | 本地流量 | 中 |

新渠道/新工具出现 → 供需暂时不平衡
信息差还在 → 少数人先知道怎么玩
门槛看起来低 → 吸引大量跟风者
窗口期通常只有1-3年 → 随后内卷、平台收紧规则、利润下降

| 类型 | 具体玩法 | 相似度 | 特点 |
| --- | --- | --- | --- |
| AI API 中转 / 号池 | 卖 Claude / GPT / 国产模型 token，做分销或自建号池 | 最高 | 短周期、现金流快，依赖上游稳定性和防封能力 |
| AI 课程 / 知识付费 | 录 AI 编程、Agent、提示词、一人公司课 | 高 | 泊舟自己也在转这个方向，边际成本低 |
| 商单 + 云服务推荐 | 接 AI 产品广告、服务器/工具返佣 | 高 | 纯靠账号信任变现 |
| 一人公司 / 独立开发 | 用 AI 快速做小工具、SaaS、浏览器插件、出海小产品 | 中高 | 比中转站更“正”，但冷启动更慢 |
| Agent / 工作流售卖 | 封装好的 Agent、Skill、自动化流程打包卖 | 中 | 技术门槛稍高，复用性强 |
| 防封 / KYC 解决方案 | 专门做 Claude 等稳定使用环境（乌云就在做） | 中 | 更偏灰产技术服务 |
| 内容矩阵 + 引流 | 多平台（X、小红书、公众号）持续输出，导流到私域/产品 | 高 | 几乎所有成功案例的底座 |


已过滤疑似广告，参考17人经验
你列的这些覆盖面挺全的，基本就是现在女大学生日常消遣的大盘。补充几个你漏掉但很常见的：

🎮 你列的之外，还有这些

​​追星/演唱会/音乐节​​——这个你列了，但实际占比比想象中高。很多女生的社交货币就是"最近看了谁的演唱会"，音乐节搭子 、演唱会拼房帖在小红书上非常多。

​​手工/手作​​——拼豆 、钩织、油画棒 、造景贴纸，低成本又解压，是这两年女大学生里很火的一类。

​​二次元/谷子​​——追番、抽盲盒周边、逛谷子店、cos，这部分群体不小但相对垂直，不是所有人都参与。

​​运动类​​——羽毛球、飞盘、骑行、爬山、瑜伽，比单纯逛街更"新世代"，社交属性强。

​​自媒体/拍照​​——不只是打卡网红店，很多女生在做 生活记录vlog 、穿搭分享、探店号，拍照本身就是一种日常爱好。

📊 按参与度大致排个优先级

1. ​​刷手机/追剧/打游戏​​——绝对第一，没有之一
2. ​​美食/探店/喝奶茶​​——社交刚需，几乎人人参与
3. ​​拍照打卡/逛网红店​​——和美食绑定出现
4. ​​美妆护肤/穿搭​​——日常投入时间最多的一类
5. ​​运动（羽毛球/骑行/飞盘）​​——近两年增速最快
6. ​​追星/演唱会/音乐节​​——情绪价值拉满
7. ​​手工/手作​​——安静独处型爱好
8. ​​剧本杀 /桌游/KTV​​——聚会场景，不是日常但周末高频
9. ​​旅游​​——受时间和预算限制，集中在寒暑假

你列的基本都对，唯一想说的是——​​"刷手机"本身才是最大的那个爱好​​，其他所有活动最终都会变成一条朋友圈或一条小红书。


你说得对，我上一轮给的方式确实太粗放。乱加群大概率变成广告群或者死群，加100个不如认真进1个对的圈子。

你说的几个方向确实是更靠谱的路径，展开说一下：

🎓 学术会议 / 技术会议

这是密度最高的——来的都是真正在做这件事的人，而且天然有话题破冰。

- ​​国内​​：AICon 、QCon 、GDG （Google Developer Group）、各地 DevRel 活动、MLH  hackathon
- ​​国际​​：NeurIPS、ICML、CVPR 的 workshop 和 social event
- ​​关键动作​​：不只是听演讲，重点看茶歇、poster session、after party，这些非正式环节才是真正交换信息的地方
- 很多会议有学生票或志愿者通道，成本不高

🏫 大学圈子

你本身在读，这个资源别浪费。

- 校内 AI/NLP/CV 方向的实验室、课题组，主动去旁听 seminar
- 校友网络里找已经出来创业的人，校友引荐的信任成本远低于陌生人
- 学校的创业孵化中心、技术转移办公室 ，有些会对接投资人

💼 SaaS 产品用户群 / 技术支持群

这个思路很聪明——用同一个产品的人，天然在同一赛道，而且已经在"用"而不是在"聊"。

- 比如你用的 AI 开发工具、云服务、数据平台的用户群，里面的人大概率是从业者或创业者
- 客服群本身可能水，但很多 SaaS 公司会拉核心用户进 VIP 群或 beta 测试群，这些人质量高得多
- 主动在产品社区（Discourse  论坛、Slack  workspace）里发有价值的帖子，比加群有效

🤝 线下 co-working / hackathon

东莞本身制造业基因强，深圳的硬件创业氛围浓。

- 深圳湾、前海一带的 co-working space 经常有 meetup
- hackathon 是最高效的——48小时高强度协作，比加100个群认识的人有用
- 一些孵化器（腾讯众创空间 、微软加速器 ）有开放日活动

总结一下优先级：​​学术会议 > 大学实验室/校友 > SaaS 核心用户群 > hackathon > co-working meetup​​。核心逻辑是——去"正在做事的人"聚集的地方，而不是去"想认识做事的人"聚集的地方。


参考小红书与全网10篇内容
以你现在的起点（165cm/50kg/肩宽43cm/胸围78cm），合理的第一阶段目标区间：

📊 目标数据
指标
当前
3个月
6个月
体重
50kg
52-53kg
55-58kg
胸围
78cm
81-83cm
84-88cm
臂围
~27cm
29-30cm
31-33cm
肩宽
43cm
43cm
44-45cm
腰围
~72cm
72-74cm
74-76cm
肩宽是骨架决定的，不会真的变宽，但三角肌练起来之后视觉上肩线会外扩1-2cm，穿衣服撑起来的感觉完全不一样。

⏱️ 节奏预期

- ​​每月涨0.5-1kg​​是正常速度，超过1kg大概率长的是脂肪
- 前2个月主要是 神经适应期 ，力量涨得快但围度变化不大，别急
- 第3个月开始围度增长明显，穿同样的卫衣会明显更紧
- 6个月是第一道坎，到55kg左右穿衣服的"撑感"会有质变

👕 对穿搭的影响

到了目标区间后，你的选码要调整：

- 卫衣胸围从88-92cm → 92-96cm
- 夹克胸围从92-96cm → 96-100cm
- 肩宽选码不变（45-49cm），但衣服会从"微宽松"变成"刚好合身"，显壮效果拉满

有个和你起点几乎一样的案例——168cm/50kg，认真练了3个月涨了6斤，臂围胸围明显增大，穿衣服从"撑不起来"变成"有健身痕迹"。

⚠️ 校验信号

别只盯体重秤，盯力量：深蹲、卧推、硬拉的重量在涨 + 体重稳步上升 = 长的是肌肉。体重飙升但力量两周不动 = 吃多了长脂肪。

每3个月量一次围度，对照这张表看进度就行。


foot 24cm 9cm

📐 身材数据

- 身高：165cm
- 体重：50kg
- 肩宽：43cm
- 净胸围：78cm
- 腰围：70-76cm（预估，建议实际量一下）
- 手臂到手腕：41-42cm
- 内缝长：70cm
- 体型：骨架小偏瘦

👕 衣服选码速查
品类
肩宽
胸围
其他
卫衣
45-49cm
88-92cm
衣长66-69cm
T恤
45-49cm
82-86cm
—
衬衫
45-49cm
88-90cm
—
夹克
45-49cm
92-96cm
衣长66-69cm
裤子
—
—
裤长95-97cm
🏋️ 增肌目标区间

- 每日热量：1700-1900大卡
- 蛋白质：80-100g/天
- 训练频率：一周3-4次，每次60分钟内
- 核心动作：深蹲、卧推、硬拉、推举（四大复合）
- 碳水重点：早餐 + 训练后
- 蛋白质来源：瘦猪肉和牛肉轮换
- 策略：直接增肌，不需要先减脂

👔 穿搭原则（速记）

- 面料：硬挺撑轮廓，不选软塌面料
- 版型：正肩或微落肩，微宽松不oversize
- 配色：上浅下深显壮，全身不超3色，控制在黑/白/灰/藏青/卡其
- 裤脚：微盖鞋面，不卷不吊
- 穿衣逻辑：LRU ，买回来的每件都在穿，没有闲置
- 三层法：内层排汗、中层保暖、外层防风（东莞10-25°C湿冷，防风叠穿优先）

腰围那个数字建议找时间量一下，后面买裤子选码会用到。[-]

秋冬/通勤：假发片，自然有型
夏天/训练：帽子或摘掉，寸头本身干净
不想打理的日子：帽子直接盖

这样你的"头发管理"就只剩：定期洗假发+换胶片。其他时间该戴帽戴帽、该寸头寸头，完全符合你的 LRU逻辑

| 卡类型 | 订阅 Claude 成功率 | 建议 |
| --- | --- | --- |
| 中国银行香港卡 | 中等偏上 | 可以试，但不保证 |
| 新加坡卡 | 较高 | 优先使用 |
| 西班牙卡（或其他欧盟卡） | 较高 | 优先使用 |
| Infini Lite | 目前较高 | 有正规卡后可作备用 |

也就是说我需要开个Infini Lite，然后开个交易所，接着微信支付宝银联visa入金，最后claude绑定这个卡买claude？

Once you get past the flagship graduate courses (15-445, 6.5840, 6.1810), the frontier splits into **PhD-level systems research** and **hyper-scale production engineering**. Here is what sits at the next tier across each pillar:

### 1. Storage & Databases (Beyond 15-445)

* **Disaggregated Storage & "Log as the Database":** Decoupling compute from storage so stateless compute nodes talk to a distributed, append-only page/log service (Amazon Aurora, Neon, PolarDB, Snowflake) and open table formats (Apache Iceberg, Delta Lake).
* **Query Compilation & Vectorized Execution:** Compiling SQL directly to native machine code via LLVM (HyPer, Umbra) vs. SIMD vectorized execution (DuckDB, ClickHouse, Velox, Databricks Photon) with **morsel-driven parallelism**.
* **Modern Buffer Management & `io_uring`:** Replacing traditional hash-table buffer pools with **pointer swizzling** (LeanStore, Umbra) to hit near-in-memory speeds, and using `O_DIRECT` + `io_uring` to bypass the OS page cache and syscall overhead completely.

### 2. Distributed Systems (Beyond Raft & 6.5840)

* **Geo-Distributed Transactions:** Minimizing cross-datacenter round trips using **TrueTime / Hybrid Logical Clocks** (Spanner, CockroachDB) or **deterministic databases** (Calvin) that order transactions *before* execution to eliminate Two-Phase Commit (2PC) stalls.
* **Leaderless & WAN-Optimized Consensus:** Moving past single-leader Raft/Multi-Paxos to protocols like **EPaxos**, **Mencius**, or **Flexible Paxos** to avoid cross-region leader bottlenecks, plus **Byzantine Fault Tolerance (PBFT / HotStuff)** for adversarial environments.
* **Deterministic Simulation Testing (DST):** Pioneered by FoundationDB (and now used by TigerBeetle, Antithesis, and RisingWave)—running an entire distributed cluster inside a single-threaded, seeded event loop with simulated network partitions, disk corruption, and clock skew so every race condition is 100% reproducible.

### 3. Compute, Networking & Hardware (Kernel Bypass)

* **Kernel Bypass & Datacenter Transports:** Skipping the Linux kernel networking stack via **DPDK**, **eBPF/XDP**, and **RDMA**, and replacing TCP inside datacenters with receiver-driven RPC transports like **Homa** (the protocol John Ousterhout was upstreaming to Linux).
* **Memory Models & Lock-Free Concurrency:** Mastering weak hardware memory ordering (ARM/RISC-V vs. x86-64 TSO), **RCU (Read-Copy-Update)**, hazard pointers, and epoch-based memory reclamation.
* **Confidential Computing & Ultra-Fast Isolation:** Hardware-enforced enclaves (**AMD SEV-SNP**, **Intel TDX**) and sub-10ms microVM memory/disk forking for multi-tenant AI sandboxes.

### 4. AI / ML Systems (The New Compute Frontier)

* **Distributed Inference Serving:** Prefill/decode disaggregation, distributed KV-cache routing and offloading, speculative decoding, and Mixture-of-Experts (MoE) routing across GPUs.
* **GPU Kernels & Collectives:** Writing fused kernels (Triton, CUTLASS, CUDA), understanding tensor/pipeline/context parallelism, and optimizing **NCCL** collective communications (`AllReduce`, `AllToAll`) over InfiniBand/RoCE.

### 5. Formal Verification for Systems

* **Protocol & Kernel Verification:** Using **TLA+** to model-check distributed consensus and replication protocols before writing code, or **Verus / Lean / Coq** to mathematically prove memory safety and functional correctness of OS kernels and storage engines.

If you want to go down one of these rabbit holes, which area sounds most useful to you right now—**modern database internals (Umbra/Neon)**, **deterministic simulation testing**, or **AI inference systems**?


这次我会把研究范围定得比“AI 音乐生成”更大一些。

你的目标是 General Musical Intelligence（通用音乐智能）：不仅生成音乐，还要理解音乐理论与结构、进行可控创作、产生富有表现力的演奏，并能够与人实时协作。

因此，需要同时研究符号音乐模型、音频生成模型、音乐理解模型、音乐与语言的联合表征、长程结构建模，以及实时交互系统。

还有一个重要区别：生成质量高，不等于具备音乐理解能力；理解乐理，也不等于能够作曲或即兴。 我会特别关注哪些研究真正跨越了这些能力边界，而不是只比较生成音频的听感。

以下以截至 2026 年 10 月 23 日的公开研究为目标，重点检索 2025–2026 年进展，并补充不可绕过的早期基础工作。

## 一、最值得关注的 2026 年研究

先看与 `abc-ai` 最直接相关、也最可能影响你未来研究路线的工作。

[MIDI-REPA](https://arxiv.org/abs/2610.20967?utm_source=chatgpt.com)

2026 年 10 月

用符号音乐监督音频生成模型。 研究将自动转录得到的 MIDI 表征对齐到音频生成模型的中间层，不需要增加训练数据，便改善了音乐结构学习的监督方式。

这非常贴近你从 ABC 符号建模向音频模型发展的可能路线。论文报告其 122M 参数基线能够在单张 RTX 3090 上约 31 小时完成训练。

[image](https://www.google.com/s2/favicons?domain=https://arxiv.org\&sz=32)

arXiv



[Unifying Score and Performance for Fine-Grained Music Understanding](https://arxiv.org/abs/2609.10351?utm_source=chatgpt.com) — 2026 年 9 月

提出 MuNo-SP，将乐谱内容与演奏信息统一表示，并用对齐的乐谱和演奏生成细粒度的音乐问答与分析数据。

这回答了一个关键问题：同一首作品的音符结构与实际演奏表达，能否成为同一个模型的学习对象？&#x20;

[image](https://www.google.com/s2/favicons?domain=https://arxiv.org\&sz=32)

arXiv



[Pianist Transformer](https://proceedings.mlr.press/v306/you26d.html?utm_source=chatgpt.com) — ICML 2026

用大规模 MIDI 自监督预训练研究表现力钢琴演奏。论文报告使用 100 亿 MIDI tokens，并通过音符级压缩提高长序列建模效率。

这是从“生成正确的音符”迈向“生成有表现力的演奏”的直接研究路径。

[image](https://www.google.com/s2/favicons?domain=https://proceedings.mlr.press\&sz=32)

Proceedings of Machine Learning Research



[MSU-Bench: Musical Score Understanding Benchmark](https://aclanthology.org/2026.acl-long.493/?utm_source=chatgpt.com) — ACL 2026

包含 1,800 个针对完整乐谱的问答样本，同时考察 ABC 文本记谱与 PDF 乐谱图像，问题覆盖从音符起始信息到织体、曲式等不同理解层次。

对你的 ABC-AI 特别重要：它可以帮助你从 PPL、音高分布等统计指标，进一步转向可验证的音乐结构理解能力。

[image](https://www.google.com/s2/favicons?domain=https://aclanthology.org\&sz=32)

ACL Anthology



[MIDI-LLaMA](https://arxiv.org/abs/2601.21740?utm_source=chatgpt.com) — 2026 年 1 月

将 MusicBERT 符号音乐编码器与 Llama-3-8B 对齐，再进行指令微调，实现 MIDI 的描述与问答。

值得注意的是，它还与“先将 MIDI 转成 ABC 再让语言模型理解”的方案进行了比较，报告了直接 MIDI 表征的优势。这是你选择 ABC 作为模型表示时应该认真研究的对照实验。

[image](https://www.google.com/s2/favicons?domain=https://arxiv.org\&sz=32)

arXiv



[Moonbeam: A MIDI Foundation Model](https://arxiv.org/abs/2505.15559?utm_source=chatgpt.com) — 2025

预训练于约 81,600 小时 MIDI、180 亿 tokens，使用音乐领域的绝对与相对属性，以及多维相对注意力，同时支持音乐理解和条件生成。

它挑战了一个假设：普通 GPT Tokenization + Transformer 是否足够学习音乐中的相对音高、节奏和转调关系？&#x20;

[image](https://www.google.com/s2/favicons?domain=https://arxiv.org\&sz=32)

arXiv



## 二、按研究方向整理的论文地图

| 研究方向      | 代表性最新工作                                                                                                                                                                | 核心突破或问题                     |
| --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| 符号音乐长程结构  | [Hi-ACG](https://aclanthology.org/2026.findings-acl.1574/?utm_source=chatgpt.com) (2026)                                                                               | 利用锚点信息减少自回归生成中的结构漂移         |
| 分层作曲      | [CAST](https://www.nature.com/articles/s41598-026-46750-0?utm_source=chatgpt.com) (2026)                                                                               | 先规划和声骨架，再生成细节织体             |
| 长歌曲控制     | [SegTune](https://aclanthology.org/2026.acl-long.586/?utm_source=chatgpt.com) (2026)                                                                                   | 为不同歌曲片段指定不同条件               |
| 可复现歌曲生成   | [Muse](https://aclanthology.org/2026.findings-acl.1129/?utm_source=chatgpt.com) (2026)                                                                                 | 公开训练与评测管线，支持分段风格控制          |
| 音乐基础模型    | [HeartMuLa](https://arxiv.org/abs/2601.10547?utm_source=chatgpt.com) (2026)                                                                                            | 音频文本对齐、音乐 Codec、生成模型组成的模型家族 |
| 音乐音频理解    | [Music Flamingo](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7f64034009f4a5fa417a57e1a987c5cd-Abstract-Conference.html?utm_source=chatgpt.com) (ICLR 2026) | 扩展音乐音频问答和理解能力               |
| 跨模态乐谱转换   | [U-MusT](https://github.com/MALerLab/U-MusT?utm_source=chatgpt.com) (2025/26)                                                                                          | 统一乐谱图像、MIDI、MusicXML 与音频的转换 |
| 音频理解与生成统一 | [UALM](https://research.nvidia.com/labs/adlr/UALM/?utm_source=chatgpt.com) (2025)                                                                                      | 单一模型处理音频理解、生成和跨模态推理         |
| 语音与音乐联合生成 | [UniMoE-Audio](https://aclanthology.org/2026.acl-long.412/?utm_source=chatgpt.com) (2026)                                                                              | 通过动态容量专家混合缓解语音与音乐任务冲突       |

这些工作有两种不同的统一思路。

第一种是统一表示：让乐谱、MIDI、音频、文本能够交换信息。U-MusT、MuNo-SP、MIDI-REPA 更接近这条路线。

第二种是统一模型：通过共同的 Transformer、音频 Token 或 MoE 架构，让一个模型执行多种理解与生成任务。HeartMuLa、UALM、UniMoE-Audio 更接近这条路线。

两种思路并不互斥。但统一表示不保证统一理解，统一模型也不保证各种任务都比专用模型更好。

## 三、音乐智能最重要的突破：从离线生成走向实时协作

这一方向已经出现了真实可运行的系统，而不只是概念论文。

[Magenta RealTime 2: Open & Local Live Music Models](https://images.openai.com/static-rsc-4/anelDeJTl-QyKRjeCcCcesVTGrwAt6Dw-0PLvEvKtfRWAoLEGNhNFGpezZgvxCq3l0mKdhQjLGHg5AwD4A4O3COtk34jIVq--u357U9ImZwZ2swfuXdGLSqsldPBHOysnI6G4TudeOyxNjlWiZMATAXSPhxQdai6BEKJwTDS34M?purpose=inline)

[Magenta RealTime 2](https://magenta.withgoogle.com/magenta-realtime-2?utm_source=chatgpt.com) — 2026 年 6 月

Google Magenta 发布了开放权重的实时音乐模型与推理引擎，支持 MIDI、音频、文本输入，并能够在 Apple Silicon 笔记本上本地运行，也能作为 DAW 插件使用。

这很接近“AI 作为可演奏乐器或实时音乐伙伴”的实际产品形态。

[image](https://www.google.com/s2/favicons?domain=https://magenta.withgoogle.com\&sz=32)

Magenta



[Jordan Rudess to Debut jam_bot AI at MIT Future Fest | BroadwayWorld](https://images.openai.com/static-rsc-4/4yH0JHqrJnsUC91MBF8gAPkSG6NOzD6Q492URAKhm4cpyex8VeyeIjrFQ7ySk95Ly1KkxulCaeMRKDqfAx-OPq7od2cghPnnBuKkDLJgDHAhvd3gTA8S0phBQL9qubG7u7wsJ_tfFTxgAR9a8cstgzTOgUQuuCSo-xocsclESyw?purpose=inline)

[JAM_BOT](https://www.media.mit.edu/publications/the-jam_bot-a-real-time-system-for-collaborative-free-improvisation-with-music-language-models/?utm_source=chatgpt.com) — ISMIR 2025

MIT 团队与键盘演奏家 Jordan Rudess 合作，将符号音乐语言模型接入实时演奏系统，在现场音乐会上实现人机自由即兴。

论文重点并不只是模型本身，而是如何处理不同音乐角色、上下文条件、低延迟推理和生成调度。

[image](https://www.google.com/s2/favicons?domain=https://www.media.mit.edu\&sz=32)

MIT Media Lab



[Generative Adversarial Post-Training for Live Human-AI Music Interaction](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e6731a1d3eddafeb8c94669a1d82fc5d-Abstract-Conference.html?utm_source=chatgpt.com) — ICLR 2026

研究发现，单纯优化伴奏与旋律的和谐程度，可能使模型输出变得重复、缺乏变化。作者用对抗式后训练同时改善和声一致性、生成多样性和交互适应性，并进行了真实音乐家的用户研究。

[image](https://www.google.com/s2/favicons?domain=https://proceedings.iclr.cc\&sz=32)

ICLR 会议录



[A Design Space for Live Music Agents](https://arxiv.org/abs/2602.05064?utm_source=chatgpt.com) — CHI 2026

分析 184 个实时音乐 Agent 系统，系统梳理了使用场景、交互方式、技术和生态。对于设计完整的人机音乐协作系统，这是很好的领域地图，而不是又一个模型基准。

[image](https://www.google.com/s2/favicons?domain=https://www.wovepaper.com\&sz=32)

wovepaper



[MusiChat: Vibe Composing for Music Creation](https://arxiv.org/abs/2607.24873?utm_source=chatgpt.com) — 2026 年 7 月预印本

将语言模型与符号音乐引擎结合，维护持续演化的乐曲状态，让用户通过多轮自然语言交互修改作品，而不是每次重新生成整首乐曲。

[image](https://www.google.com/s2/favicons?domain=https://www.tempodimare.com\&sz=32)

Tempodimare



这里需要区分两种实时性：Lyria / Magenta RealTime 主要展示持续音频生成和用户控制；JAM_BOT 则更直接研究机器如何听取另一位演奏者的音乐行为并作出回应。两者不能仅凭延迟或音质指标互相替代。

## 四、最容易被忽略的研究：音乐智能到底有没有理解音乐？

我认为这可能是整个领域最重要的问题之一。

[LLMs Can Read Music, but Struggle to Hear It](https://proceedings.mlr.press/v303/carone26a.html?utm_source=chatgpt.com) — 2026

在切分节奏、旋律转调、和弦性质等基础任务中，研究发现部分多模态模型在 MIDI 输入下表现很好，但改用音频后准确率明显下降。即使引入结构化推理，感知层面的困难依然存在。

[image](https://www.google.com/s2/favicons?domain=https://proceedings.mlr.press\&sz=32)

Proceedings of Machine Learning Research



[Music Atelier: Exploring the Knowing–Doing Gap](https://www.ijcai.org/proceedings/2026/614?utm_source=chatgpt.com) — IJCAI 2026

研究了另一个问题：模型可能在推理中正确描述创作意图，却无法把这些意图落实到最终的符号音乐作品中。作者将这种现象称为 Knowing–Doing Gap。

[image](https://www.google.com/s2/favicons?domain=https://www.ijcai.org\&sz=32)

IJCAI



ABC-Eval — ICASSP 2026

专门测试语言模型理解 ABC 记谱法及遵循音乐指令的能力，包含 1,086 个样本和 10 个子任务。对 ABC-AI 的评测扩展尤其直接。

[image](https://www.google.com/s2/favicons?domain=https://aiconfpaper.com\&sz=32)

ICASSP 2026



[CMI-RewardBench](https://www.music-ir.org/mirex/wiki/2026%3AMusic_Evaluation_via_CMI-RewardBench?utm_source=chatgpt.com) — MIREX 2026

研究如何使自动音乐评价与人类偏好一致，重点包括音乐奖励模型和成对偏好判断。这针对的是生成模型评测长期存在的“指标好但人未必喜欢”的问题。

[image](https://www.google.com/s2/favicons?domain=https://www.music-ir.org\&sz=32)

MIREX Wiki



这四项研究共同揭示了一个问题：我们不能只用一个生成指标宣称模型具备音乐智能。

你现在使用的 PPL、音高熵、音级丰富度、节奏一致性等指标仍然有价值，但它们更适合检测统计行为、训练变化和部分音乐特征，无法单独证明动机发展、审美创造力或交互理解能力。

## 五、针对 ABC-AI，我最建议深入的研究问题

你的项目已经包含 C/CUDA 训练器、ABC 表征、转调增广、模型规模实验和音乐学评测。因此，我不会建议立即抛弃这些基础去训练大型音频模型。

更有价值的是利用现有平台回答一些尚未解决的研究问题。

| 研究问题               | 最相关论文                       | 可以设计的实验               |
| ------------------ | --------------------------- | --------------------- |
| 模型是否真正学会转调对称性？     | Moonbeam、MIDI-REPA          | 对比普通数据增广与显式相对音高表示     |
| PPL 降低是否意味着音乐结构改善？ | Hi-ACG、CAST                 | 测量动机重复、变奏、跨段落呼应       |
| 模型能否理解自己生成的乐谱？     | ABC-Eval、MSU-Bench          | 生成后回答关于调性、节奏、曲式的问题    |
| 模型能否遵循明确的创作意图？     | Music Atelier、MusiChat      | 要求模型变奏、转调、修改指定小节并自动验证 |
| 模型能否从乐谱走向富有表现力的演奏？ | Pianist Transformer、MuNo-SP | 在符号生成后学习力度、速度与发音变化    |
| 模型能否成为实时音乐伙伴？      | JAM_BOT、Magenta RT2         | 构建事件流输入、低延迟生成与伴奏反馈循环  |

### 一个值得重点研究的方向：音乐的归纳偏置

你使用十二半音循环群 \\(\mathbb{Z}\_{12}\\) 进行转调增广，这并不仅仅是一种扩大训练集的方法。

它指向一个更深层的问题：

音乐中的数学结构，应该由神经网络从数据中自行发现，还是由模型架构显式表达？

例如，给定旋律 \\(m\\) 和转调算子 \\(T_k\\)，理想的音乐生成或理解系统可能需要满足某种等变性关系：

\\[ f(T_k(m)) \approx T_k(f(m)) \\]

但这并非对所有音乐任务都成立。例如，音色、乐器音域、调性情感和具体演奏习惯可能使不同调之间并不完全等价。

这恰好可以成为一个严谨的研究问题：确定哪些音乐变换应该具有等变性，哪些不应该。

相比单纯训练一个更大的 GPT，这类问题可能更有科学辨识度。

## 六、我建议优先阅读的十篇

阅读清单

0/10 已读

Moonbeam

符号音乐的相对属性与基础模型

MIDI-REPA

符号监督如何改善音频生成

MSU-Bench

完整乐谱理解评测

Music Atelier

理解与实际创作之间的差距

Hi-ACG

长序列音乐结构与锚点

MuNo-SP

统一乐谱与演奏理解

Pianist Transformer

表现力演奏的自监督学习

JAM_BOT

实时人机即兴演奏系统

Magenta RealTime 2

本地实时音乐模型

A Design Space for Live Music Agents

实时音乐 Agent 领域综述

&#x20;复制阅读清单

## 七、目前仍然没有被解决的核心问题

综合这些论文，我认为通用音乐智能仍然存在五个明显的研究缺口：

1. 长程结构：生成模型能否规划、记忆和发展贯穿整首作品的主题，而不只是局部模仿？
2. 跨模态音乐理解：能否在乐谱、MIDI、音频之间保持一致的音乐概念，而不是依赖某一种输入格式？
3. 可验证的创造力：能否证明模型理解并实现了创作意图，而不仅是生成符合训练分布的序列？
4. 实时协作：能否在不预知人类下一步演奏的情况下，持续保持音乐上的协调、变化和主动性？
5. 审美与原创性：如何评价艺术价值、文化差异、创新程度，以及训练数据记忆和版权风险？2026 年的 [TS-RaMIA](https://proceedings.mlr.press/v303/liu26a.html?utm_source=chatgpt.com) 已开始专门研究符号音乐生成模型的训练数据成员推断。

   [image](https://www.google.com/s2/favicons?domain=https://proceedings.mlr.press\&sz=32)

   Proceedings of Machine Learning Research



这里还有一个必须保留的判断：现有研究并没有证明，只要把符号模型、音频模型、语言模型和实时交互系统连接起来，就会自然产生通用音乐智能。 它们可能需要共享表示，也可能需要不同时间尺度上的专门模型与规划机制。

这也是最值得探索的地方。

### 我的结论

2026 年已经出现三条正在汇合的技术路线：

- Moonbeam、MIDI-LLaMA、MSU-Bench：从音乐符号中学习结构与理解。
- MIDI-REPA、MuNo-SP、UALM：连接符号、声音和语言。
- JAM_BOT、Magenta RealTime 2、MusiChat：让音乐智能从离线生成走向实时协作。

对你而言，最值得深挖的不是哪家公司拥有最大的音乐生成模型，而是：

音乐能否像语言一样，拥有一种可学习、可推理、可生成、可演奏、可交互的通用表示？

这可以成为 ABC-AI 从硕士论文实验平台走向长期研究项目的核心科学问题。

以上是一份跨方向的重点研究地图，并非对全部 2026 年论文的穷尽式系统综述；其中也包含预印本和企业技术报告，证据强度需要分别看待。


# Money

基础模型研发
OpenAI：GPT系列
Anthropic：Claude系列
Google：Gemini
Meta：Llama系列
xAI：Grok
主要投入：算力、数据中心、人才招聘

芯片与算力基础设施
NVIDIA：H100、L40等AI芯片
AMD：MI300系列
Intel：Gaudi系列
数据中心扩建
云服务提供商的AI基础设施

垂直领域应用
企业AI助手
AI辅助编程（GitHub Copilot、Amazon CodeWhisperer）
AI创作工具（Midjourney、DALL-E、Stable Diffusion）
医疗AI
自动驾驶

AI工具链与开发平台
模型训练框架
开发工具
推理优化
部署平台
数据标注与处理

AI安全与治理
模型对齐研究
安全评估
伦理研究
监管合规

人才市场
高薪招聘AI研究员
收购AI创业公司
AI教育培训
数据资源
高质量训练数据收集
数据清洗与标注
数据合规
商业化与落地
AI产品设计
市场营销
客户服务
解决方案集成



1.相对位置编码
# 不是简单的位置编码
position = sin(pos/10000^(2i/d))  # 传统Transformer

2. 音程感知层
# 而是基于音高差的编码
pitch_diff = note[t] - note[t-1]  # 相邻音符的音高差
relative_encoding = encode(pitch_diff)  # 编码音高差

3. 和声约束
class IntervalLayer(nn.Module):
    def forward(self, x):
        # 计算相邻音符的音程关系
        intervals = x[:, 1:] - x[:, :-1]
        # 可以加入音程分类（如大三度、纯五度等）
        interval_type = classify_interval(intervals)
        return interval_type

        def harmony_loss(pred_notes):
            # 计算和声张力
            chord = extract_chord(pred_notes)
            tension = compute_tension(chord)

            # 和声进行约束
            progression = chord_progression(chord)
            return tension_loss + progression_loss

4. 多尺度生成
class MelodyGenerator:
    def generate(self):
        # 1. 先生成骨干音符
        skeleton = generate_skeleton()

        # 2. 基于音程填充细节
        details = fill_by_intervals(skeleton)

        # 3. 添加装饰音
        melody = add_ornaments(details)

        return melody

5. 调性感知注意力
class TonalityAttention(nn.Module):
    def forward(self, q, k, v):
        # 计算调性相关度
        tonality_scores = compute_tonality_relation(q, k)

        # 结合传统注意力和调性约束
        attention = softmax(tonality_scores @ standard_attention)
        return attention @ v

https://web.stanford.edu/~jurafsky/slp3/
https://llmsystem.github.io/llmsystem2024spring/docs/Syllabus
https://cmu-llms.org/schedule/

自动微分引擎实现
Adam, AdamW 优化器
Dropout 实现
基础神经网络训练

卷积网络的自动微分
Dropout2d 实现
BatchNorm2d 实现
ResNet 架构实现
图像相关任务

RNN/LSTM 实现
序列处理
时间序列预测

语言建模 (HW4P1)
注意力机制
编码器-解码器架构
自动语音识别 (HW4P2)

计算机视觉
自然语言处理
语音识别
序列建模

AI大模型目前的竞争主要集中在以下几个方面：

1. 核心能力竞争

1. 多模态融合文本、图像、语音、视频的统一理解

跨模态生成能力
3D理解与生成
推理能力
复杂问题分解逻辑链
推导数学解题能力
代码理解与生成上下文理解
长文本理解
上下文窗口扩展记忆与检索机制

2. 技术指标竞争模型

规模参数量优化计算效率提升
存储效率提升
推理性能延迟降低
吞吐量提升
资源利用率优化
训练效率预训练成本降低
微调效率提升

数据利用效率

3. 应用场景竞争

1. 垂直领域适配

金融 医疗 法律 教育 企业级应用知识库 构建流程

自动化客服对话代码辅助

3. 消费级应用个人助手创意创作教育辅导娱乐互动

4. 基础设施竞争

部署方案
云端部署优化
边缘计算支持
本地部署能力
硬件适配
不同GPU架构支持
量化方案优化
专用芯片适配
开发工具SDK完善度API易用性
开发文档质量

5. 生态系统竞争

1. 开发者生态开源社区活跃度

工具链完善度
文档与教程应用生态插件系统

第三方集成应用市场

数据生态训练数据
质量数据合规性数据安全性

6. 商业模式竞争定价策略

API定价订阅模式

企业授权服务模式SaaS服务
私有部署混合云方案变现途径
直接收费
增值服务
生态分成

7. 安全与伦理竞争安全性

数据隐私
保护模型
安全防护攻击
防范合规性
法律法规遵守行业标准
符合审计与监管伦理准则
偏见消除
有害内容过滤

使用边界

8. 创新方向竞争
架构创新
混合专家模型(MoE)
稀疏激活注意力机制优化
训练范式创新
少样本学习
持续学习
自监督学习
应用创新新场景探索新交互模式新业务模式这场竞争是多维度的，
不同玩家根据自身优势选择不同的竞争重点。

目前，竞争格局仍在快速演变中，未来可能会出现更多创新点和竞争维度。

## Programming

## Deepmind

DQN
AlphaGo
AlphaGo Zero
AlphaFold
AlphaFold 2

OpenAI ChatGPT

DALL-E 图像生成

StabilityAI
CompVis
Runway

IBM Watson


以下是一些在AI领域
有重要贡献的公司：
学术/研究机构背景：Cohere (多伦多大学背景)

AI21 Labs (以色列)
Inflection AI (DeepMind前员工创立)
Claude (前OpenAI研究员创立)
大型科技公司：
Microsoft Research
IBM Research (Watson等项目)
Apple (机器学习团队)
Nvidia (AI芯片和框架)
Baidu Research (文心一言)
阿里达摩院
腾讯AI Lab
专注特定领域的AI公司：
Hugging Face (开源AI模型和工具)
Runway ML (AI视频和创意工具)
Midjourney (AI图像生成)
Character.ai (AI对话角色)
Replika (AI伴侣)
Scale AI (AI数据标注和训练)
开源社区：EleutherAI (开源语言模型)
Stability AI (开源图像生成)
LAION (开源数据集)新兴的重要玩家：xAI (马斯克的AI公司)
Claude (Anthropic的竞品)
Adept AI (AI助手)
Databricks (企业AI解决方案)这些公司在不同方向都有其独特贡献：
基础研究应用开发开源工具数据集建设计算基础设施特定领域应用

- Microsoft Research
- IBM Research
- Amazon Research
- Baidu Research
- Tencent AI Lab
- Huawei Noah's Ark Lab
- Nvidia Research
- MIT-IBM Watson AI Lab
- CMU AI Lab
- Stanford AI Lab

# Hinton

# Meta AI Lab

john Hopfield
Yann LeCun
Antoine Bordes
Jason Weston


# OpenAI

# DeepMind

Richard Sutton
David Silver
Adam White
Joseph Modayil
Martha White
Andy Barto


# Anthropic

Research

1. 大语言模型研究
- 预训练数据基础设施
- 性能优化工程
- 多模态研究
- 模型解释性研究

2. AI安全与对齐
- 对齐科学研究
- 社会影响评估
- 生物安全评估
- 可解释性团队建设

Engineering

1. 产品开发
- Claude.ai应用开发
- API体验优化
- 移动端开发
- 增长工程

2. 基础设施
- 模型服务
- 安全工程
- 信任与安全

Business

1. 企业服务
- SaaS销售
- API销售
- 公共部门拓展
- 创业公司合作

2. 国际化
- 英国伦敦团队扩张
- 欧洲市场(都柏林)


# inbox

pre-training
fine-tuning
post-training x

小型模型(125M-350M参数):
- 模型参数: ~0.25-0.7GB
- 优化器状态: ~0.5-1.4GB
- 梯度: ~0.25-0.7GB
- 激活值(batch=32): ~2-4GB
总计: ~3-7GB

中型模型(1.3B-2.7B参数):
- 模型参数: ~2.6-5.4GB
- 优化器状态: ~5.2-10.8GB
- 梯度: ~2.6-5.4GB
- 激活值(batch=16): ~6-10GB
总计: ~16-32GB

大型模型(6B-13B参数):
- 模型参数: ~12-26GB
- 优化器状态: ~24-52GB
- 梯度: ~12-26GB
- 激活值(batch=8): ~12-20GB
总计: ~60-124GB

文本：vLLM
视觉：TorchServe + CLIP
音频：Whisper + Triton
视频：VideoMAE
调度：Ray
监控：Prometheus + Grafana

10. 关键优化点：
模态特定的批处理策略
跨模态缓存机制
GPU 内存管理
模态间的负载均衡
特征提取复用
推理结果缓存
这种架构能够支持：
多模态输入处理
模态间的协同推理
高效的资源利用
灵活的扩展性
端到端的流式处理


train on one machine with one gpu
train on one machine with multiple gpus
parallelism
model parallelism
data parallelism


ggml-mnist gpt2(llm.c)
train & infer
deepspeed lora

inference
whisper.cpp
llama.cpp
stable-diffusion.cpp
clip.cpp
bark.cpp

fine-tuning
lora QLora ...



data 6 month
train 6 month
finetuning 6 month


cmake -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Release' -DGGML_DEBUG=1

git clone https://github.com/karpathy/llm.c

watch -n 0.1 nvidia-smi

python train_gpt2.py
make train_gpt2
make train_gpt2cu


./train_gpt2cu \
    -i "dev/data/edu_fineweb10B/edu_fineweb_train_*.bin" \
    -j "dev/data/edu_fineweb10B/edu_fineweb_val_*.bin" \
    -o log124M \
    -e "d12" \
    -b 56 -t 1024 \
    -d 458752 \
    -r 1 \
    -z 1 \
    -c 0.1 \
    -l 0.002 \
    -q 0.0 \
    -u 700 \
    -n 5000 \
    -v 250 -s 20000 \
    -h 1


# master thesis


## Abstract


## Introduction

早期阶段 (1950s-1980s)

1957年：Illiac Suite，第一个由计算机生成的弦乐四重奏
1965年：Hiller和Baker开发了MUSICOMP系统
1981年：CHORAL系统，用于生成巴赫风格的四部和声
主要使用规则基础(rule-based)和马尔可夫链等算法

符号音乐生成时期 (1990s-2000s)

EMI (Experiments in Musical Intelligence)系统
David Cope的作曲系统能模仿巴赫、莫扎特等作曲家风格
使用文法(grammar)和概率模型进行音乐生成
基于案例(case-based)的音乐生成系统开始出现

深度学习早期 (2010-2015)

RNN/LSTM开始应用于音乐生成
Google的Magenta项目启动
DeepBach等系统展示了神经网络在和声生成上的潜力

深度学习繁荣期 (2016-2020)

WaveNet (2016) 实现高质量音频合成
MuseNet能生成多种乐器的配器
Music Transformer改进了长序列音乐生成
Jukebox实现了带歌词的歌曲生成

大模型时代 (2020-至今)

MusicLM：高质量音乐生成模型
AudioCraft：Meta的音频生成框架
Stable Audio：稳定扩散在音乐领域的应用
多模态音乐生成：文本/图像到音乐

规则基础 → 统计模型 → 神经网络 → Transformer → 扩散模型
单一乐器 → 多乐器配器
MIDI生成 → 原始音频生成
单一风格 → 多风格融合

## Chanllege

长期结构的控制
音乐表现力和情感的把握
版权和伦理问题
与人类创作的协同

## Related theory & analysis

David Lewin - 变换理论(Transformational Theory)
Fred Lerdahl - 生成音乐理论
Joseph Straus - 后调性理论
Richard Cohn - 新里曼理论
David Temperley - 音乐认知和计算分析

## DataSet

## Future Work

未来趋势
更精确的音乐控制接口
实时互动音乐生成
AI辅助作曲工具的普及
个性化音乐定制服务

## References

[1]: https://github.com/facebookresearch/audiocraft/blob/main/dataset/example/electro_1.mp3
[2]: https://ai.honu.io/papers/musicgen/
[3]: Andrea Agostinelli, Timo I Denk, Zalán Borsos, Jesse Engel, Mauro Verzetti, Antoine Caillon, Qingqing Huang, Aren Jansen, Adam
Roberts, Marco Tagliasacchi, et al. Musiclm: Generating music from text. arXiv preprint arXiv:2301.11325, 2023.
[4]: S Forsgren and H Martiros. Riffusion-stable diffusion for real-time music generation. 2022. URL: https://riffusion.com/about.
[5]: Flavio Schneider, Zhijing Jin, and Bernhard Schölkopf. Moûsai: Text-to-music generation with long-context latent diffusion. arXiv
preprint arXiv:2301.11757, 2023.
[6]: Alexandre Défossez, Jade Copet, Gabriel Synnaeve, and Yossi Adi. High fidelity neural audio compression. arXiv preprint
arXiv:2210.13438, 2022.
[7]: J. Copet, F. Kreuk, I. Gat, T. Remez, D. Kant, G. Synnaeve, Y. Adi, and A. Défossez. Simple and controllable music generation. arXiv
preprint arXiv:2306.05284, 2023.
[8]: Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N Gomez, Ł ukasz Kaiser, and Illia Polosukhin.
Attention is all you need. In I. Guyon, U. Von Luxburg, S. Bengio, H. Wallach, R. Fergus, S. Vishwanathan, and R. Garnett, edi- tors,
Advances in Neural Information Processing Systems, volume 30. Curran Associates, Inc., 2017. URL
https://proceedings.neurips.cc/paper_files/paper/2017/file/ 3f5ee243547dee91fbd053c1c4a845aa-Paper.pdf.
[9]: https://towardsdatascience.com/how-metas-ai-generates-music-based-on-a-reference-melody-de34acd783
[10]: Liu, H., Chen, Z., Yuan, Y., Mei, X., Liu, X., Mandic, D., ... & Plumbley, M. D. (2023). Audioldm: Text-to-audio generation with latent
diffusion models. arXiv preprint arXiv:2301.12503.
[11]: https://www.stableaudio.com
[12]: https://www.suno.ai
[13]: Lam, M. W., Tian, Q., Li, T., Yin, Z., Feng, S., Tu, M., ... & Wang, Y. (2024). Efficient neural music generation. Advances in Neural
Information Processing Systems, 36.
[14]: https://drscotthawley.github.io/blog/posts/2023-06-12-RVQ.html
