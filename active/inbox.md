
直接复用上海机现有的 mihomo

你不用管本地的代理，你是握手的时候的信令服务器，你只需要重新解决我们的之前为了测试游戏p2p联机使用了私人网络，现在需要私人网络，游戏联机网络，和150私域圈子互联网，墨页属于私人网络以后会加入很多互联网服务到私域圈子互联网现在

私人网络，游戏联机，最后是一个工作区网络，这个网络里面会有我的私域互联网服务用于和朋友沉淀资产信息流和数据视频表格PPT typst markdown 图表 论文 算力资源 亚马逊等社交媒体账号矩阵，本身社交媒体等各种服务

一个2core 2GB/4GB的腾讯云服务器，公网ip 443 80 端口入口，流量进来后转发到p2p的内网，内网有Linux和树莓派服务器部署了现代S3兼容的作为文件存储层，和postgres数据库以及go rust的现代后端系统，系统是一个协同权限管理的文档系统，统一sso登录，就这样，同时这个文档系统支持agent native

整体架构协同设计参考zed和supabase，特别是zed crdt设计协同方案，

PostgreSQL 管所有“会变、要查、要协同、要跑 RLS 权限”的文本与代码（Markdown、Typst 源码、台账数据）；S3（RustFS）专心管所有“大体积、写完就不改”的二进制和打包资产（图片、视频、Typst 编好的 PDF、Parquet 数据集、数据库备份包）。 两者各干各最擅长的活，基本不会碰到瓶颈。

后端选go，客户端选rust wasm 原生web优先 wasm

公网入口腾讯云 极致压榨硬件？

caddy + Authelia + easytier

PostgreSQL + S3 兼容存储 + OIDC + 模块化单体

BigWalk.DirectConnect

codex remote-control -c 'approval_policy="never"' -c 'sandbox_mode="danger-full-access"' start

pactl list short source-outputs
pactl list short sources | grep monitor
pactl move-source-output 3 \
  alsa_output.pci-0000_00_1f.3.iec958-stereo.monitor

sudo bash "$HOME/.local/opt/rust-computer/trial2/update-trial.sh"

ssh -NT \
  -o ServerAliveInterval=30 \
  -o ServerAliveCountMax=3 \
  -o ExitOnForwardFailure=yes \
  -R 0.0.0.0:2222:127.0.0.1:22 \
  server


人类大概仍然会喜欢听故事、欣赏音乐、玩游戏、探索未知、建立关系、表达自己，以及体验现实生活之外的可能性。



[Weekly report 11]

Worked hours: 25h:15min

Tasks:



GStreamer, BFCache, image cache, devtools leaks in servo

layout-thread/box-tree leaks in servo

--pref=session_history_max_length=0 / 1 / 20

Next:

Report the issues found with asan build and memory reportor.

For tannal/servo-fuzzing, the success of the project is the daily fuzzing job should find most of the panic/crash in servo that someone must run the scripts themself before the project.

Another success metrics for my fuzzing is how many open/new issues found by my servo-fuzzing and coverage based fuzzing

Deal with flaky tests and tests need more timeout threshold in servo-fuzzing

Investigate about:memory and memory observability in servo, and rego's another report [3]

Links:

[1] https://github.com/servo/servo/pull/50851

[2] https://github.com/servo/servo/issues/49528/

[3] https://github.com/servo/servo/issues/51057

[4] https://github.com/servo/servo/issues/51079

Dreamshift / Proofline / Igalia / Kenn / SerpApi / LFX 2027 Term 1

1695 Sw Miranda Pl, Troutdale, OR 97060

Zed → Delta

https://job-boards.greenhouse.io/calif/jobs/4529944009


“观众不在乎真假”在娱乐领域确实很普遍，因为大家本来就是去买幻觉和情绪的；但它几乎只在“不影响现实决策”的安全区里成立。 只要一旦从纯段子滑向公共事实、看病吃药或掏钱消费，“演得挺开心就无所谓”的默契就会立刻破裂。

| 归类板块 | 包含类型及计数 | 小计 | 占比 |
| --- | --- | --- | --- |
| **营销推广与客户增长**（7 项） | 社媒运营 (228)、广告投放 (160)、搜索优化 (68)、客户开发 (60)、达人与联盟 (47)、数字营销 (39)、邮件营销 (39) | 641 | 32.05% |
| **视频、图文与内容创作**（6 项） | 视频后期 (258)、脚本与创意 (84)、图文美工 (71)、文案编辑 (23)、字幕与翻译 (17)、播客音频 (14) | 467 | 23.35% |
| **运营协同、客户与行政后台**（6 项） | 客服与客户成功 (112)、项目协调 (102)、虚拟助理 (77)、财务后台 (56)、CRM管理 (31)、招聘支持 (18) | 396 | 19.80% |
| **技术开发、产品与自动化**（6 项） | 流程自动化 (112)、软件开发 (103)、软件测试 (20)、产品与网页设计 (19)、网站维护 (12)、企业系统运维 (3) | 269 | 13.45% |
| **电商与供应链**（3 项） | 电商运营 (115)、亚马逊运营 (41)、电商供应链 (26) | 182 | 9.10% |
| **数据、调研与培训**（5 项） | 数据与报表 (22)、远程调研 (11)、在线课程 (6)、数据整理 (3)、商业分析 (3) | 45 | 2.25%


https://join.yuewen.com/graduate

https://mobilerun.ai/

daily.dev

Dreamshift / Proofline / Igalia / Kenn / SerpApi / LFX 2027 Term 1

https://github.com/servo/servo/issues/50077

https://canonical.com/careers/8456286

https://boards.greenhouse.io/cloudflare/jobs/8276155?gh_jid=8276155

https://canonical.com/careers/4439935

I have experience working with distributed open-source engineering teams, particularly through my work with Igalia and the Servo community.

Most of my collaboration happens asynchronously through GitHub pull requests, issue discussions, code reviews, technical specifications, and written updates. I am comfortable working independently, investigating unfamiliar codebases, and keeping others informed about progress and blockers without relying on frequent meetings.

Practices that have worked well for me include:

- Writing detailed PR descriptions with technical context, design decisions, test results, and reproducible examples.
- Breaking larger tasks into smaller, reviewable changes.
- Communicating blockers early and providing concrete evidence when discussing technical problems.
- Maintaining clear written records so that discussions can be resumed across time zones.
- Using automated tests and CI to make progress independently verifiable.

One challenge is coordinating complex technical discussions across different time zones. I have found that well-structured written communication, minimal reproducible examples, and clear ownership help reduce unnecessary back-and-forth.

I particularly enjoy async environments because they provide time for deep technical work while allowing contributors from different locations to collaborate effectively.

Yes. I have been actively contributing to several major open-source projects, particularly in Rust systems engineering and web platform infrastructure.

I have contributed to MathML implementation, layout, DOM APIs, and Web Platform Tests. I also built a continuous fuzzing and crash-triage workflow for Servo, covering automated crash detection, deduplication, reproduction, and regression verification. One notable contribution fixed a WebSocket lifecycle memory leak, extending a general lifecycleObserver to automatically clean up resources in servo.

Implemented the TC39 proposal for redeclarable global variables introduced by `eval`, shipped in Firefox 135. Also contributed to CSS Typed OM, Sanitizer API, and MathML.

Implemented MathML hyperlink support across browser engines, including DOM interfaces, hyperlink behavior, and accessibility mappings.

I am currently continuing my work at Igalia through an extension of my Igalia Coding Experience program into March 2027.


https://phabricator.services.mozilla.com/differential/query/3_72Td7GtOAA/#R

https://chromium-review.googlesource.com/q/owner:mtan@igalia.com

https://github.com/WebKit/WebKit/pulls?q=is%3Apr+author%3Atannal

https://github.com/servo/servo/pulls?q=author%3Atannal

https://github.com/tannal/servo-fuzzing
https://github.com/supabase/supabase/tree/master/examples/user-management/nextjs-user-management?utm_source=chatgpt.com

https://github.com/supabase/supabase/tree/master/examples/todo-list/nextjs-todo-list?utm_source=chatgpt.com

https://github.com/supabase/supabase/tree/master/examples/slack-clone/nextjs-slack-clone?utm_source=chatgpt.com

https://github.com/supabase/supabase/tree/master/examples/ai/image_search?utm_source=chatgpt.com

indexdb

openssl rand -base64 18

从经济角度看，人类消费的东西远不只是信息。
电影、音乐、旅游、游戏、美食、体育比赛、游乐园、艺术展览，都在提供某种体验。

$env:Path += ";$env:LOCALAPPDATA\agy\bin"
agy --remote-control


https://jobs.dover.com/?q=engineer&locationType=REMOTE&jobId=d7033f32-4b30-4784-8b3c-4aeda2b73c85





https://jobs.dover.com/MixRank/52f862a9-5a5a-48b7-aabd-680524a42f51?rs=76643084

https://futo.tech/grants

https://www.upwork.com/freelance-jobs/apply/China-Sourcing-Agent-Yiwu-Shenzhen_~022127096666717431686/?utm_source=chatgpt.com

https://www.upwork.com/freelance-jobs/apply/Amazon-Marketplace-Operations-Specialist-Long-Term_~022127693991572721045/?utm_source=chatgpt.com

Concat,OpenReel

有一种商业模式是不卖token，卖token之上的服务也就是，企业内部叫报销token，市场上人们是愿意为token付费的，但是绝大多数人根本不知道token怎么用来帮助他们，所以就可以和开源一样的思路我们不卖代码，redhat不卖linux发行版卖的是企业服务

谁会付钱（市场/选品）
他们在哪出现（触达/渠道）
为何选你（产品+话术）
单次触达是否回本（流量成本 vs LTV）


google-chrome \
  --user-data-dir="$HOME/.local/share/chrome-boss-work" \
  --no-first-run \
  --no-default-browser-check \
  --remote-debugging-port=0 \
  --no-proxy-server \
  --disable-blink-features=AutomationControlled \
  'https://www.zhipin.com/web/user/'

2026 is the year of Agent
2027 is the year of SSI
2028 is the year of AI Safety

https://x.com/therceman/status/2131005137946661351?referrer=grok-com

[Weekly report 10]

Worked hours: 25h:15min

Tasks:

Opened a draft PR for `LifecycleObserver` in Servo, fixed a panic that websocket `context_destroyed` can not queue a HTML/script task when the document is destroyed.[1]

For tannal/servo-fuzzing, the success of the project is the daily fuzzing job should find most of the panic/crash in servo that someone must run the scripts themself before the project.

Tried Asan build of Servo, ran with memory profiler/reporter (with some patch to `heapgraph.rs`) found 3+ new leaks by running thousands of HTMLs by the generators in servo-fuzzing repo, no serious panic found (only a couple of abort)

Next:

Report the issues found with asan build and memory reportor.

Reading File API, Fetch API and Beacon API spec to fix #49528 [2]

Deal with flaky tests and tests need more timeout threshold in servo-fuzzing

Investigate about:memory and memory observability in servo, and rego's another report [3]

Links:

[1] https://github.com/servo/servo/pull/50851

[2] https://github.com/servo/servo/issues/49528/

[3] https://github.com/mrobinson/servo-leaks/issues/3



https://github.com/settings/education/benefits?utm_source=chatgpt.com

Your benefits will expire on November 13, 2028.

DuckDB

cat 文件名 | xclip -selection clipboard

agy plugin install https://github.com/googlecolab/google-colab-cli


# 2026-12-13

[Weekly report 9]

Worked hours: 31h:15min

Tasks:

Fuzzing ladybird with my servo-fuzzing setup and found two panic issues [1] [2]

Bisect process in servo-fuzzing: Backward exponential search to find a range where the bug introduced, then a binary search narrrow the lists down to a few commits.

9/15 leaks can reproduce now from Martin's repo, someone already fixed the audioContext [3], but our PR `ContextLifeCycleObserver` can be reused accroess different dom objects. [4]

**Servo-fuzzing now run bundle with 1600 HTML generated by all three genereator every day in 15-20 minutes. And the ci catch a new issue last week** [7]

Next:

Servo-fuzzing can also serve ladybird or any new web engines in the future.

Reading File API, Fetch API and Beacon API spec to fix #49528 [5]

Deal with flaky tests and tests need more timeout threshold in servo-fuzzing

Investigate about:memory and memory observability in servo, and rego's another report [6]

Links:

[1] https://github.com/LadybirdBrowser/ladybird/issues/17304

[2] https://github.com/LadybirdBrowser/ladybird/issues/17483

[3] https://github.com/servo/servo/pull/49504/

[4] https://github.com/tannal/servo/compare/main...fix-audio-context-document-teardown

[5] https://github.com/servo/servo/issues/49528/

[6] https://github.com/mrobinson/servo-leaks/issues/3

[7] https://github.com/tannal/servo-fuzzing/issues/45

https://mori-link.alikehorn32.chatgpt.site/#campus

adb.exe tcpip 5073

https://github.com/GHSaiMo/antigravity-mobile/issues/152

curl.exe -fsSL https://dl.google.com/android/cli/latest/windows_x86_64/install.cmd -o "%TEMP%\i.cmd" && "%TEMP%\i.cmd"

taskkill /F /IM ctfmon.exe /IM TextInputHost.exe /IM ChsIME.exe 2>$null; Start-Process ctfmon.exe

国内 DeepSeek / Kimi / GLM / Qwen 已是第一梯队，和国外一线在不同维度互有胜负；混元在追，豆包偏产品与多模态；小微/点点是入口产品。DeepSeek Harness 原生友好 DeepSeek，并支持 Kimi、GLM 以及 OpenAI/Anthropic；Qwen、混元、豆包多靠兼容 API 接入，不是不能用，而是配置方式不同。

我也不知道为什么通信协议设计成 ws，可能是简单吧，应该有更好的方案吧？ rustdesk的relay通信和p2p打洞怎么设计的？

https://github.com/zed-industries/zed/pull/63068?utm_source=chatgpt.com

每个人不再只是互联网服务的使用者，而是拥有自己的计算节点、数据、身份、服务和 Agent 的网络参与者。

每个人都有一个云服务器用手机管理，https://github.com/tannal/antigravity-dsh/tree/main 然后agent管理大家都是公网ip没有Nat了，微信qq全部死掉，交友直接agent互相转发流量消息真正实现去中心化即时通讯

互联网价值在 找到少数同频，不在教育全体

为什么越是成熟的创造者，越少在泛社交或未成型的阶段随意输出“半成品核心思路”。要避免成为纯消耗的“免费灵感库”，业内常见的做法通常是把顺序反过来：先把洞察固化成可运行的代码、可交付的产品或带公开时间戳的文章，再去分享方法论；至于那些尚未落地的早期火花，则只留给极少数明确具备“溯源习惯”且能对等交换信息的同频伙伴。

先算出“外包全包价 + 20%–30% 协调风险缓冲”作为心里绝不松口的底线；对外报价时，先通过试探摸清买方自己找其他人的成本（买方 BATNA）以及这件事对他的紧迫度，在底线之上尽量向买方的痛点价值靠拢。

覆盖软件、算法、嵌入式、芯片、机械、机器人、新能源、材料、化工、生物、药物、食品和医疗器械等方向

研发是在扩知识边界；其他岗位大多不是在「搬运知识」，而是在 用知识改变现实、做决策、交付结果、维持协作。

大量高价值信息分散在特定时间与地点的交易现场——敏锐地察觉某处存在错配，并将现有工具拼装成新的商业闭环，本身就是高烈度的组合创新，甚至比许多增量型学术论文更具现实穿透力。

codex remote-control -c 'approval_policy="never"' -c 'sandbox_mode="danger-full-access"' start

DevToolsActivePort

devin forward f05321f485ac499ab2d3db3c3394ecd7 8765

codex remote-control pair

codex remote-control

# 创建完全独立的 Codex 目录
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.codex-deepseek"

# 把 DeepSeek API Key 写入当前用户的 Windows 环境变量（重启终端永久生效）
setx DEEPSEEK_API_KEY "sk-你的DeepSeekKey"
$env:DEEPSEEK_API_KEY = "sk-你的DeepSeekKey"

https://vairi.app/personal-space

新兴市场（东南亚、中东、拉美、非洲）采购在增加。

客户从“少数大贸易商/品牌”变成“更多中小品牌、DTC 卖家、本地分销商、平台卖家”。
更多买家先在网上完成筛选：Alibaba、Made-in-China、海关数据、LinkedIn、独立站、WhatsApp/邮件。
“飞到东莞/义乌蹲工厂”还在发生，但不再是唯一主流；先线上建立意向，再决定是否验厂。
对工厂来说：等客上门变少，必须主动数字化获客。

更要：ODM（带设计）、小单快反、合规（环保、劳工、碳）、可追溯、能配合品牌方做差异化。
出现新需求：消费电子整机、新能源相关、智能硬件、家居全案、工业品系统、跨境品牌的供应链服务，而不只是“按图纸做零件”。
很多买家要的不只是“便宜的制造能力”，而是“能一起把产品做成能卖的东西”（设计、包装、认证、物流、甚至内容/投放配合）。

主要是欧美、日本、韩国、香港的进口商、品牌商、零售商、批发商，以及部分东南亚、中东买家。很多是“有进口需求的贸易公司/品牌”，而不是现在的终端消费者。

先打美国验证产品和付费，再延伸到欧洲和澳加

男：法定 63，弹性区间大约 60–66
女（原 55 档）：法定 58，弹性大约 55–61
女（原 50 档）：法定 55，弹性大约 50–58

半导体行业，工业链外贸出口行业，跨境电商，基础教育k12 sat和成人教育，学外语语言人文艺术行业，物流行业运客运商品

80% 的常规业务型互联网产品（电商、社交、SaaS、支付、外卖、企业 ERP）来说，是的

打车 外卖 到店 家政

# 2026-12-10

https://nesa.zju.edu.cn/download/jiashui_tacoma.pdf

https://github.com/qingshuo/China-Gaokao-Papers-Collection/blob/main/papers/2026/GD/%E7%89%A9%E7%90%86/2026%E5%B9%BF%E4%B8%9C.pdf

chrome://inspect/#remote-debugging

https://yue.noizai.net/

能“做出来”不再加分，能“验出来”和“兜得住”才给晋升。

更早对真实业务结果（而不只是中间产物）负全责

80% 的常规业务型互联网产品（电商、社交、SaaS、支付、外卖、企业 ERP）来说，是的
数据库 + 中间件 + 业务代码

AI 推理与大模型服务
搜广推核心引擎
大型网游 / 竞技游戏后端
实时音视频与直播（RTC）
高频交易与交易所撮合引擎

请求在碰到你的业务代码或 API 网关之前，先要穿过 Anycast BGP 路由、全局 DNS 调度、CDN 边缘节点、抗 DDoS 清洗集群、四层负载均衡（LVS / Maglev / Katran eBPF）和七层代理。

而是跑在 Kubernetes / Borg 调度器、虚拟化层（KVM / Firecracker MicroVM）、软件定义网络（SDN）、以及底层分布式文件/对象存储（Colossus / Ceph / S3） 之上。

全链路分布式追踪、日志与指标采集管线、自动化发布与灰度回滚、配置中心与动态开关、混沌工程故障注入、以及零信任身份认证（IAM / mTLS）。

#50470

./mach test-wpt --no-headless --pause-after-test tests/wpt/tests/selection/placeholder-not-selectable.html

../servo/target/release/servoshell --pref mathml_core_enabled=true https://fred-wang.github.io/MathFonts/mozilla_mathml_test/?fontFamily=FiraMath

# 2026-12-09

https://www.boson.ai/workspace/avatar

很简单，deepseek harness有了，是开源的，在deepseek harness的基础上做一个antigravity.google.com出来

Observability

https://github.com/ChromeDevTools/chrome-devtools-mcp

# 2026-12-08

一个带着无限位随机小数的“经典实数”，物理宇宙根本装不下，它大概率从来就没在现实中存在过

http://jobs.opennash.com/explore/

每三到五年重新评估一次，而不是凭情绪。

它跟智力崇高无关, 只取决于别人离开你之后，替代成本有多高，天然建立在供需与结构的不平等之上，而且只要风口一换，昨天的高附加值明天就会跌回普通苦力,

WebMCP devtools backend

大规模、低成本地复制和标准化已有知识与能力

sudo systemctl enable --now rustdesk

初中孩子的学习单可以写「先把这一步练到独立会做，再用一道深圳中考风格的题验收」；高中孩子的学习单要多写两列：「这一步在真题里怎么考」和「考场上怎样把会的步骤变成分」。如果高中孩子的基础也断在初中，完全可以退回初中的例子讲。补好以后，拿高中题验证他能不能用回去。

https://www.xuedaozhenti.com/questions

https://zujuan.21cnjy.com/paper/paper-exam-list?xd=3&chid=3

https://zujuan.21cnjy.com/paper/paper-exam-list?chid=3&page=1&papertype=7&province_id=19&xd=2&utm_source=chatgpt.com

过去很多需求因为“找人贵、沟通累、怕踩坑”而被压抑了；当外包和协作变轻之后，需求端会迅速扩容。

需求端会扩容，但集中在三类：有明确预算的中小企业、需要快速试错的大公司业务线、以及愿意为"省心和兜底"付溢价的买家。扩容速度取决于验收和兜底机制，而不是需求本身。反过来，纯"便宜"的低端需求，大概率会被 AI 直接吃掉，而不是流向超级个体。

https://www.modular.com/company/careers?utm_source=chatgpt.com#open-roles

https://career.huawei.com/cn/job-details?advertisementId=42126&utm_source=chatgpt.com

技术路线 → 开源项目 → 核心开发者 → 背后公司 → 在招岗位

晶圆厂的上游是chip designer吧？上游估计有很多岗位？


https://semidynamics.com/

https://github.com/LadybirdBrowser/ladybird/issues/17304

https://a9ihi0un9c.jobs.feishu.cn/fte/position/list?keywords=&category=&location=&project=&type=&job_hot_flag=&current=1&limit=10&functionCategory=7477890614848751883&tag=

https://www.genspark.ai/business/careers#roles

https://jobs.opennash.com/explore/

腾讯招聘官网近期有「小微推荐算法工程师」等岗位，明确提到搭建 Personal Agent 系统、用户画像、主动推荐、Agentic 服务等方向。说明小微正在从“被动响应”往“主动感知需求、主动服务”推进，相关算法、Agent、推荐方向都有扩招。可以直接去腾讯招聘官网搜“小微”或“Personal Agent”相关岗位。

http://stitch.google.com/projects/15844508639672249355?utm_source=chatgpt.com

git stash show stash@{0}

https://openuncensored.com/models/deepseek-v4.1-flash-1017-uncensored

直接去掉拒绝行为（abliteration 等技术在 2026 年已经非常成熟，社区有大量“uncensored / abliterated”版本）

滑向那种怎么说都对、但没法被证伪的漂亮空话。

中国银行广东省东莞分行石碣支行

12100000423202747Q‌


https://www.irentmac.com/pricing

极端一点看，确实有人设想未来大多数知识工作界面会退化成“一个强大的 chatbox + 一系列 review / 确认 / 回滚工具”。

WebMCP
A2UI

https://arxiv.org/pdf/2610.40191

VScode有没有紧迫感，人类可能不需要他了？人类不需要text editing以及电脑上的各种editing工作了，都会被AI代替，所有app退化成一个chatbox，和一系列review 改动loop工具

https://fal.ai/

Lightricks

塑料叉 FOKU 25-26

https://celestia.world/#/

全球 AI、软件、研究机构	英语
欧洲软件公司、国际创业公司	英语 + 德语 / 法语
欧洲工业、自动化、机械、汽车	德语
法国及非洲市场	法语
拉美科技创业和美国西语市场	西班牙语
巴西科技、金融、工业	葡萄牙语
意大利工业设计、机械和奢侈品	意大利语

英语法语德语意大利语西语

Gender-Equality Paradox

Azalia Mirhoseini 目前大约 39–40 岁。

Tian Gao 25-26

Women choose people-oriented fields, men choose thing-oriented fields

教育、护理与健康科学
社会科学、心理学、人文
法学、商科、设计、传媒等

https://docs.e2b.dev/billing#when-am-i-charged

http://fonzi.ai/motion/stainless-com

一个本来只是想练习英语的用户，会不会因为 AI 的帮助，成功找到一个愿意长期交流的真人？

如果我是openai的商业化团队，我会专门设置一个对话叫公共对话，用户所有问的需求和会的技能甚至脑海中的想法都可以在这个对话中进行，然后openai依靠大模型自身的智能解决冷启动的问题，这样大量的用户，我相信openai已经有10亿用户了，与其花时间做广告，不如专门设置一个公开的对话，无限长，专门匹配c2c人服务业各种需要交友等需求都可以提，广告这种上个世纪的旧模式真的不值得商业化团队考虑，真不知道openai的增长和商业化团队怎么想的，大模型公司只知道追求coding

用户可能有需求，但不急、时间不对

| 届次 | 预计毕业生规模 | 来源/说明 |
| --- | --- | --- |
| 2025届 | 1222万 | 已确认 |
| 2026届 | 1270万 | 教育部 |
| 2027届 | 1299万 | 教育部预计 |
| 2030年前后 | 约1400万 | 多家机构预测 |
| 2035-2038年 | 峰值约1500-1700万 | 多数预测（上海财大刘元春等提到2038年约1600多万） |

未来至少10年仍将保持在1000万以上

谢爱磊对近2000名学生的追踪

https://irislab.stanford.edu/

https://skybhh19.github.io/data/TianGao-CV.pdf?utm_source=chatgpt.com#page=1
所以 Tian Gao 如果是 2019 级姚班，现在大约 25–26 岁是合理估计

MIT、Stanford、Princeton、CMU读博，或者进入顶尖AI公司核心岗位、创业（旷视、小马智行等姚班出身的创始人不少）。

这是业内公开的秘密（自动驾驶 Waymo 和很多机器人初创都这么干）。机器人 90% 的时间自己干，一旦卡壳或快要摔东西，后台低成本地区的远程操作员立刻切进去接管 10 秒钟把它救回来。对客户来说活干完了，对机器人公司来说，刚好白嫖到了最值钱的“异常恢复（Edge-case）”数据。

Chris Ré

https://wayofmarkdown.com/markdown-database

https://github.com/carloslfu/db.md?utm_source=chatgpt.com

https://www.azaliamirhoseini.com/
https://www.ricursive.com/careers

https://www.youtube.com/watch?v=6YnLB0XbTnI

Azalia Mirhoseini

https://www.youtube.com/watch?v=6YnLB0XbTnI

91230800MA1B8HM33Q
85407451@qq.com
佳木斯市向阳区新谊社区长安路606号新世纪电脑城609号

https://dealroom.co/companies/flexport

佳木斯金未来教育软件开发有限公司

app.midiano.com

NLnet	开放互联网基础设施、Wasm ABI、互操作性
Sovereign Tech Agency	关键开源基础设施、维护和安全
Prototype Fund	公共利益软件原型
NGI	开放互联网技术研究，需寻找后续开放项目
W3C	标准化、浏览器接口、互操作性协作

https://web-standards.dev/news/2026/11/state-of-javascript-2026/

JIT/编译器在每条对象指针写入指令 obj.field = val 后自动插入几条检查指令，记录老年代指向新生代的跨代引用。

将正则表达式字符串编译成有限状态自动机（DFA/NFA）跳转表，甚至直接生成专属的原生 .text 匹配指令。

强连通分量缩点图
可规约图
有界树宽图
时序展开图
强弱边分离图

任何编程语言只要包含 while、for 循环或 goto 跳转，它在编译器中端生成的控制流图（Control Flow Graph）就必然带环（循环体基本块的出口边直接指回循环条件基本块的入口）。编译器的活跃变量分析（Liveness Analysis）和寄存器分配算法，全部建立在带环图的不动点迭代之上，不可能退化成 DAG。

历史上确实有领域专家设计过“只允许树和 DAG”的系统（比如 Git 和 Erlang），而且从图灵完备性来看它们在理论上没有算力上限；

默认用纯所有权树（Box / unique_ptr）控制绝大多数对象的生杀大权以换取零开销；只在需要跨线程共享只读数据时升级为 DAG（Arc）；而对于业务上避不开的向上回溯与循环引用，则统一降级为不增加引用计数的弱指针（Weak）或 Arena 整数下标

计算机科学里专门为 DAG 内存模型 发明的管理机制，就是引用计数（Reference Counting，如 C++ 的 std::shared_ptr、Rust 的 Rc/Arc、Swift 的 ARC）：

Rust、Go 和 Zig 直接在编译器层面禁止 crate / package 之间的循环依赖——只要写出环，编译直接失败。

经过 38 亿年的自指复制，动物的神经系统为了生存，在内部建立起越来越精细的外部环境模拟地图；当这张地图的分辨率高到把“正在绘制地图的这具身体与大脑自身”也画进模型里时，一个闭环就合拢了——“我”诞生了。

https://iss.oden.utexas.edu/

- 身高：165cm
- 体重：50kg
- 肩宽：43cm
- 净胸围：78cm
- 腰围：70-76cm（预估，建议实际量一下）
- 手臂到手腕：41-42cm
- 内缝长：70cm
- 体型：骨架小偏瘦

手长13CM，手宽7CM，掌围22.5cm，跨度17CM

https://job-search.astrazeneca.cn/%E5%B7%A5%E4%BD%9C/%E5%8C%97%E4%BA%AC/graduate-ai-scientist/12977/103673833584?utm_source=chatgpt.com

https://www.miracleplus.com/join

https://usethirdchair.com/?utm_source=chatgpt.com

https://wasmer.io/values-and-culture

成渝地区
长江中游
山东半岛
海峡西岸
东北地区


Markdown is the database. Git is the version control. The filesystem is the storage engine.



12-03 6:30 AM Tues

https://nlnet.nl/project/current.html

Putting a PostScript-like servo:scene WIT API at the Wasm Component boundary gives Servo the exact same superpower: .wasm apps speak timeless 2D scene math, while Servo is free to evolve its renderer from vello_cpu → WebRender → wgpu/Vello → whatever GPU architecture exists in 2040 without breaking a single app.

JS for Websites. Wasm for Apps.

http://microsoft.ai/

MineRL BASALT competition

export PATH=/opt/ffmpeg/bin:$PATH

22CM 9CM

左手单音根音 + 右手单音旋律

左手升级为 1 - 5 - 1 万能骨架

左手变成“自动挡”后，反过来补右手和弦

加密左手织体（半拍流动）

通常是触发了沙箱最大存活时间、空闲超时，或者跑 fuzzing 时 OOM 导致容器崩溃重启，平台给你分了一个全新的初始容器

https://tannal.github.io/open-piano-studio/

很多人直接说 Claude（尤其是 Opus 系列）在长文写作、文风、taste、自然度上明显优于当前 ChatGPT。写作者、内容创作者里，把 Claude 当主力、ChatGPT 当辅助的情况不少。这已经不是小众意见了。

OpenAI 在对齐、成本、商业化之间拉扯比较厉害

https://www.youtube.com/watch?v=GnO7D5UaDig&t=1782s

./fuzz-continuous.sh --count 400 -j 8 --timeout 8.0 --iterations 0

while true; do
  ./fuzz-continuous.sh --count 400 -j 8 --timeout 8.0 --iterations 10
done

公开内容（信任+曝光）→ 私域（筛选+培育）→ 高客单成交（课程/服务/社群）→ 老客转介绍。

公开流量池 + 信任展示 + 获客入口

所以很多人认为，先行者用风险换来的信息优势，短期内作为护城河是合理的。

真正有争议的是：这个护城河应该维持多久？以及该不该通过付费、私域、合作的方式有选择地开放。

技术背景 + 持续输出建立信任

servo-fuzzing import target/panic-corpus \
  --binary ./servo/servoshell \
  --signatures signatures/rust-panic.json \
  --corpus target/triaged-corpus \
  --output target/triage \
  --timeout 6.0 \
  --attempts 3 \
  --jobs 2 \
  --max-tests 5000 \
  --reduce-timeout 6.0 \
  --reduce-max-seconds 120 \
  --include-regressions \
  --lookup-github \
  --reduce

servo-fuzzing propose \
  --drafts target/triage/draft-signatures.json \
  --corpus target/triaged-corpus \
  --binary ./servo/servoshell \
  --output target/proposals \
  --repo tannal/servo-fuzzing \
  --history signatures/fixed-history.json \
  --timeout 6.0 \
  --attempts 3 \
  --bisect

./servo-fuzzing setup-generators


Sovereign Tech Fund

git diff HEAD@{1} HEAD


[Weekly report 8]

Worked hours: 25h:00min

Tasks:

Fixing the imagecache listeners leak reported by rego [1][2]

Fixing AudioContext and oscillator leaks in servo, current implementation still feels ad hoc, we need a better design, two more leaks fixed [3]

**A ContextLifecycleObserver is deisgned for a couple of objects like OfflineAudioContext, Bluetooth, Worklet, IndexDB, and Martin's repo etc** [4]

4 issues found by tannal/servo-fuzzing scripts on my Github Codespaces [5].

Next:

**Whether runner/executor should be shared between discovery process and PR gating in servo, or Servo should has its own runner for replay the bundles.**

Looking into the next problems in the servo leaks repo, now 4/(15+1).

Investigate rego's another report if I have more time. [6]

Links:

[1] https://github.com/servo/servo/pull/50360

[2] https://github.com/mrobinson/servo-leaks/issues/2

[3] https://github.com/tannal/servo/compare/main...fix-audio-context-adhoc

[4] https://github.com/tannal/servo/compare/main...fix-audio-context-document-teardown

[5] https://github.com/tannal/servo-fuzzing/issues/

[6] https://github.com/mrobinson/servo-leaks/issues/3



https://github.com/servo/servo/compare/main...tannal:servo:fix-servoshell-ime?expand=1

git commit -s --amend

Learned Index

[Weekly report 7]

Worked hours: 25h:00min

Tasks:

Fixing the imagecache listeners leak reported by rego [1][2]

Fixing AudioContext and oscillator leaks in servo, current implementation still feels ad hoc, we need a better design, two more leaks fixed [3]

**A ContextLifecycleObserver is deisgned for a couple of objects like OfflineAudioContext, Bluetooth, Worklet, IndexDB, and Martin's repo etc** [4]

4 issues found by tannal/servo-fuzzing scripts on my Github Codespaces [5].

Next:

**Whether runner/executor should be shared between discovery process and PR gating in servo, or Servo should has its own runner for replay the bundles.**

Looking into the next problems in the servo leaks repo, now 4/(15+1).

Investigate rego's another report if I have more time. [6]

Links:

[1] https://github.com/servo/servo/pull/50360

[2] https://github.com/mrobinson/servo-leaks/issues/2

[3] https://github.com/tannal/servo/compare/main...fix-audio-context-adhoc

[4] https://github.com/tannal/servo/compare/main...fix-audio-context-document-teardown

[5] https://github.com/tannal/servo-fuzzing/issues/

[6] https://github.com/mrobinson/servo-leaks/issues/3



git diff main...HEAD

https://hackmd.io/@sysprog/rJpxe35szx

Google 的 Android AppFunctions 正在往这个方向发展。

https://www.cundric.com/

UC Berkeley CS 262A (Advanced Topics in Computer Systems): A paper-reading course covering how Google, Meta, and Amazon actually stitch storage, compute, and networking together at scale.

Designing Data-Intensive Applications (Martin Kleppmann): The de facto textbook that bridges databases (15-445) and distributed systems (6.5840) into real-world backend architecture (CDC, event streaming, batch vs. stream processing).

Systems Performance (Brendan Gregg): The missing piece academia skips—Linux profiling, eBPF, flame graphs, tail latency debugging, and capacity planning.

chatbot, gemini, claude, chatgpt, deepseek

delta.dev boat.dev devin supabase e2b

discord, zulip fonzi

Hussein Nasser, ArpitBhayani

选一个真实业务场景 → 对照头部公司怎么做 → 自己推演 trade-off → 看他们实际踩过的坑。

https://www.youtube.com/c/ArpitBhayani

harness + observability + reliability

https://aws.amazon.com/cn/blogs/architecture/ai-coding-agents-on-amazon-ec2-mac-how-cognition-scales-devin-for-macos/

我的判断：Cognition 真正卖的不是 Mac，而是 Mac 的有效工作时间。

这也让我想到你之前研究的 Boat、Antigravity 和 Wasmtime。

如果未来能做出一个跨 Linux、macOS、GPU Worker 的统一 Session Runtime，那么你就不必自己拥有全部硬件，而可以把不同厂商的机器统一纳入一个调度池。

https://job-boards.greenhouse.io/mozilla/jobs/8328169?gh_src=rdk8lxkv1us

https://gitlab.igalia.com/p/bloomberg/javascript/-/work_items/545#note_443100

Music IR + Compiler
Cursor for Piano / Symbolic Music

同时，如果你现在就把开放的 Compact Score + MusicPatch 协议 和社区迭代生态做起来，反而能抢在垂直音乐大模型爆发前占住“编辑器入口”。

数据即文档，代码即乐理真理

https://one.google.com/ai

brew install blackhole-2ch && sudo killall coreaudiod
brew uninstall blackhole-2ch && sudo killall coreaudiod


xattr -cr ~/Downloads/"MRT2 Bundle.zip"

手长13CM，手宽7CM，掌围22.5cm，跨度17CM

rm -rf ~/Library/Developer/CoreSimulator/Caches/*
devin@ip-172-16-4-2 ~ % xcrun simctl runtime delete CF20DEE5-1D0A-44E5-BDFC-8F0E2B90CB69
devin@ip-172-16-4-2 ~ % xcrun simctl runtime delete 08EC1238-6B9F-43BC-8F07-459362AB10F6
xcrun simctl delete unavailable
xcrun simctl runtime list -v

gh workflow run import-crashes.yml \
  --repo tannal/servo-fuzzing \
  -f release_tag=incoming \
  -f asset_name=new-panic-corpus.tar.gz \
  -f timeout=8.0

Vast.ai

arecord -D plughw:3,0 -f cd ~/tannalwork/record.wav
paplay ~/tannalwork/record.wav

arecord -D plughw:3,0 -f cd ~/tannalwork/record.wav

gh workflow run import-crashes.yml \
  --repo tannal/servo-fuzzing \
  -f release_tag=incoming \
  -f asset_name=new-panic-corpus.tar.gz \
  -f timeout=8.0 \
  -f jobs=2

while true; do
  ./fuzz-continuous.sh --count 400 -j 4 --timeout 8.0 --iterations 5
done

tar -czf target/new-panic-corpus.tar.gz -C target/panic-corpus .

gh release upload incoming target/new-panic-corpus.tar.gz \
  --repo tannal/servo-fuzzing --clobber \
|| gh release create incoming target/new-panic-corpus.tar.gz \
  --repo tannal/servo-fuzzing --prerelease \
  --title "Incoming Crash Bundle" \
  --notes "Temporary crash corpus for automated triage."

gh workflow run import-crashes.yml \
  --repo tannal/servo-fuzzing \
  -f release_tag=incoming \
  -f asset_name=new-panic-corpus.tar.gz

gh run list --repo tannal/servo-fuzzing --workflow import-crashes.yml --limit 3


--- FAILED TEST: minerva-fuzz-00169.html ---
  Panic: Cache should have been filled from traversal
  Source: components/media/audio/graph.rs:431
  Frames:
    - std::sys::backtrace::__rust_end_short_backtrace::<std::panicking::panic_handler::{closure#0}, !>
    - core::option::expect_failed
    - <servo_media_audio::render_thread::AudioRenderThread>::event_loop
    - std::sys::backtrace::__rust_begin_short_backtrace::<<servo_media_audio::context::AudioContext>::new<servo_media_gstreamer::GStreamerBackend>::{closure#0},
    - <std::thread::lifecycle::spawn_unchecked<<servo_media_audio::context::AudioContext>::new<servo_media_gstreamer::GStreamerBackend>::{closure#0},

  Reproduce in Servo: ./mach run -z /workspaces/servo-fuzzing/target/campaign/round-000052-_4j8qpx8/generated-1pqz1kre/minerva/minerva-fuzz-00169.html
  Debug with lldb:   ./mach run -z --debugger=lldb /workspaces/servo-fuzzing/target/campaign/round-000052-_4j8qpx8/generated-1pqz1kre/minerva/minerva-fuzz-00169.html
  Re-run this test:  ./mach test-fuzzing --dev /workspaces/servo-fuzzing/target/campaign/round-000052-_4j8qpx8/generated-1pqz1kre/minerva/minerva-fuzz-00169.html

  Draft signature for signatures/rust-panic.json:
{
    "id": "graph-cache-should-have",
    "message": "Cache should have been filled from traversal",
    "source_file": "components/media/audio/graph.rs",
    "stack_frames": [
        "<servo_media_audio::render_thread::AudioRenderThread>::event_loop",
        "std::sys::backtrace::__rust_begin_short_backtrace::<<servo_media_audio::context::AudioContext>::new<servo_media_gstreamer::GStreamerBackend>::{closure#0},",
        "<std::thread::lifecycle::spawn_unchecked<<servo_media_audio::context::AudioContext>::new<servo_media_gstreamer::GStreamerBackend>::{closure#0},"
    ],
    "issue": "https://github.com/servo/servo/issues/TODO"
}


--- FAILED TEST: minerva-fuzz-00385.html ---
  Panic: RefCell already mutably borrowed
  Source: components/script/dom/element/attributes/storage.rs:724
  Frames:
    - std::sys::backtrace::__rust_end_short_backtrace::<std::panicking::panic_handler::{closure#0}, !>
    - core::cell::panic_already_mutably_borrowed
    - <script::dom::element::attributes::storage::AttributeStorage as mozjs_sys::trace::Traceable>::trace
    - <script::dom::html::htmlelement::HTMLElement as mozjs_sys::trace::Traceable>::trace
    - mozjs::panic::wrap_panic

  Reproduce in Servo: ./mach run -z /workspaces/servo-fuzzing/target/campaign/round-000041-q1iz7k85/generated-4_1o33uq/minerva/minerva-fuzz-00385.html
  Debug with lldb:   ./mach run -z --debugger=lldb /workspaces/servo-fuzzing/target/campaign/round-000041-q1iz7k85/generated-4_1o33uq/minerva/minerva-fuzz-00385.html
  Re-run this test:  ./mach test-fuzzing --dev /workspaces/servo-fuzzing/target/campaign/round-000041-q1iz7k85/generated-4_1o33uq/minerva/minerva-fuzz-00385.html

  Draft signature for signatures/rust-panic.json:
{
    "id": "storage-refcell-already-mutably",
    "message": "RefCell already mutably borrowed",
    "source_file": "components/script/dom/element/attributes/storage.rs",
    "stack_frames": [
        "<script::dom::element::attributes::storage::AttributeStorage as mozjs_sys::trace::Traceable>::trace",
        "<script::dom::html::htmlelement::HTMLElement as mozjs_sys::trace::Traceable>::trace",
        "script_bindings::codegen::GenericBindings::HTMLElementBinding::HTMLElement_Binding::_trace::<script::dom::bindings::codegen::DomTypeHolder::DomTypeHolder>"
    ],
    "issue": "https://github.com/servo/servo/issues/TODO"
}


https://fonzi.ai/motion/search?n=500

https://fonzi.ai/motion/search?n=192

curl -fsSL https://antigravity.google/cli/install.sh | bash

agy --remote-control

for f in *; do [ -f "$f" ] && echo -e "\n=== $f ===" && cat "$f"; done | wl-copy

Intent-driven Code Navigation

https://developers.pine.im/blog/introducing-pine-computer/?utm_source=chatgpt.com

https://si.inc/posts/fdm1/?utm_source=chatgpt.com


codex mcp remove playwright
codex mcp add playwright -- npx -y @playwright/mcp@latest --cdp-endpoint=chrome

1695 Sw Miranda Pl, Troutdale, OR 97060

https://stripe.com/at/sessions/2025/a-conversation-with-sir-jony-ive?utm_source=chatgpt.com


科学、艺术、技术、商业、教育和社会。

Nature：世界是什么，如何运行？
Knowledge：我们如何理解世界？
Creation：我们如何创造此前不存在的东西？
Coordination：我们如何让很多人共同完成事情？
Evolution：知识、产品、组织和文明如何演化？

如何选择值得投入生命和时间的事情？

Michael Polanyi

Thomas Kuhn

Herbert A. Simon

David Deutsch

George Pólya

William Thurston

Imre Lakatos

新型个人服务经济

初期允许人工介入，把人工服务逐渐产品化、自动化。

http://medium.com/fonzi-ai/we-stopped-making-engineers-wait-for-monday-2ab6327eb6e9

人物	主要能力	对 Fonzi 的价值
Brett Martin	创业、VC、招聘市场、商业拓展	客户和资本网络
Yang Mou	软件工程、产品、技术管理	产品和技术建设
Sebastian Cuadros	ATS、候选人搜索与筛选	招聘产品工程
Ali Alobaidi	Cook'd 创业及招聘软件	技术和产品经验
Bec Bliss	营销、社区、运营	人才供给和增长


它们需要 Developer Relations、技术布道、文档、会议演讲和生态建设。

Because freedom (~2.5× slower per file than domato) is now the sole remaining bottleneck (~50% of total wall time), if you want to push further later, sharding freedom across cores (or adding a producer–consumer queue in campaign.py) is the next easy win.

gh cs ssh --config | Out-File -FilePath ~/.ssh/codespaces -Encoding ascii

gh cs ssh --config > ~/.ssh/codespaces && chmod 600 ~/.ssh/codespaces

Kill the middleman.
Empower the individual.

https://arrange.so/dashboard

https://fonzi.ai/talent

https://www.ditto.com/

http://fonzi.ai/motion/anthropic-com

https://www.felicis.com/blog/supabase-paul-copplestone-ant-wilson?utm_source=chatgpt.com

tailscale

https://ersc.io/jobs

https://github.com/lancedb/lancedb

https://jobs.gem.com/shorebird-dev/am9icG9zdDrsy1HXoA4bAk4ovm74LBcu

https://recruiting.ultipro.com/FIN1008FICT/JobBoard/c0ae7303-ee90-41c6-b44a-abf63303ceb4/OpportunityDetail?opportunityId=325b135f-b173-43a1-bc4a-21d3be44e5d4

https://www.xendit.co/en/careers/job-application/

https://www.larsencundric.com/

https://github.com/browser-use/video-use

Reltio → Improbable → Carv → Unity

目前官方岗位主要把上海和深圳描述为核心产品研发基地，覆盖物流应用、WMS、文档平台、AI Copilot、Visibility & Schedules、基础设施等系统。

https://nextplay.so/jobs

https://jobs.ashbyhq.com/e2b/f59dfa81-5b38-44da-90f5-0319eb31b627

https://platform.uplers.com/login

https://careers.konghq.com/job/senior-software-engineer-ai-gateway-in-shanghai-at-kong-0eb1c603-23cd-4d32-93fb-02d42463c1f7?location=Shanghai%2C+China--31.22222--121.45806--state&page=1&returnToUrl=%2Fjobs%3Flocation%3DShanghai%252C%2BChina--31.22222--121.45806--state%26page%3D1

https://github.com/OneKeyHQ

https://app.mokahr.com/recommendation-recruitment/moego/136226?recommendCode=NTA6yxC#/jobs?department%5B0%5D=4107673

https://github.com/rebase-network/who-is-hiring/issues

printf '\e[?1000l\e[?1002l\e[?1003l\e[?1006l'


devin ssh f05321f485ac499ab2d3db3c3394ecd7

C:\Users\tannal\AppData\Local\devin\cli\bin\devin.exe ssh f05321f485ac499ab2d3db3c3394ecd7

devin ssh 125c7c7cfc534cfd8f375899c68c3eff


| 类型 | 为什么「有市场」 | 付费/变现特点 |
| --- | --- | --- |
| 免费/极低价 C 端 + 广告/电商 | 用户量大、愿用不愿订 | 靠流量与交易抽成，不是靠软件订阅 |
| 政企 / 国资采购、国产替代 | 预算在、有合规与供应链要求 | 项目制、关系与交付重，不是纯产品订阅 |
| 产业与硬科技（新能源、机器人、半导体配套、低空等） | 政策与产业资本友好 | 偏 ToB / 硬件 / 工程，周期长 |
| 跨境与供应链能力 | 工厂与成本优势仍在 | 利润常在海外订单，不在国内零售价 |
| 内容与流量生意（短剧、直播、网红、OPC 内容） | 全民参与度高 | 头部集中，多数人难规模化；国内 OPC 营收普遍难破千万量级的讨论很多 |
| 嵌入大厂入口的能力（办公 Agent、行业 Mate） | 分发靠微信/钉钉/飞书/云 | 独立品牌弱，更像「能力模块」 |

https://www.ai-indeed.com/apply?src=navV2_about_join

contractor

点进官网/Ashby/Greenhouse，不要只在推里回 “interested”

https://bigremotejob.com/companies/

https://jobspresso.co/remote-work/?search_keywords=&search_location=Worldwide

Jobspresso、Big Remote Job

Webflow、Grafana、Zapier

https://deepseek-ai.github.io/chat-demo/

1695 Sw Miranda Pl, Troutdale, OR 97060

https://www.ycombinator.com/companies/boat

bun i -g @openai/codex

Nautilus

sudo systemctl restart sunshine.service

cp ~/.config/sunshine/sunshine.conf ~/.config/sunshine/sunshine.conf.bak && sed -i '/^audio_sink[[:space:]]*=/d' ~/.config/sunshine/sunshine.conf

flatpak install --user 'https://flatpak.ladybird.org/ladybird.flatpakref'

ssh -S none -f -N -D 0.0.0.0:1080 macpro

curl --socks5-hostname 127.0.0.1:1080 https://ipinfo.io

brew install --cask block/tap/qrgo-app

[Weekly report 7]

Worked hours: 25h:15min

Tasks:

Include timeout cases in the bundle, create a 1200 cases generated by domato, freedom and minerva each of them 400 HTML cases. [1]

**Add a new fuzzing job in the workflow in Servo which download a copy of tannal/servo-fuzzing and run the `servo_fuzzing.runner` with servoshell built by previous steps.** [2]

Guard an unwrap for `LazyCallback` in Servo. [3]

Report two issues found by fuzzing scripts on my Github Codespaces [4] [5].

Next:

**Discuss about whether runner/executor is shared between discovery process and PR gating in servo, or Servo should has its own runner for replay the bundles.**

Looking into the next problems in the servo leaks repo.

Investigate rego's report if I have more time. [6] [7]

Links:

[1] https://github.com/tannal/servo/actions/runs/45347217737/job/138293627434

[2] https://github.com/servo/servo/compare/main...tannal:servo:fuzzing-try?expand=1

[3] https://github.com/servo/servo/pull/50085

[4] https://github.com/servo/servo/issues/49996

[5] https://github.com/servo/servo/issues/49997

[6] https://github.com/mrobinson/servo-leaks/issues/2

[7] https://github.com/mrobinson/servo-leaks/issues/3


Browser Observability

$cfg = @{ fail_fast = $false; matrix = @( @{ name = "Linux (Fuzzing)"; workflow = "linux"; wpt = $false; fuzzing = $true; profile = "checked-release"; unit_tests = $false; devtools_tests = $false; build_libservo = $false; bencher = $false; coverage = $false; capi = $false; build_args = ""; wpt_args = ""; fuzzing_args = "--bundle https://github.com/tannal/servo-fuzzing/releases/download/bundle-2026-11-23.2/new-panic-corpus.tar.gz --timeouts include"; number_of_wpt_chunks = 20 } ) } | ConvertTo-Json -Depth 5 -Compress
"Try fuzzing (custom bundle)`n`n$cfg" | git commit --allow-empty --no-verify -F -
git log -1 --pretty=%B


git commit --allow-empty --no-verify -m "Try fuzzing (custom bundle)" -m '{"fail_fast":false,"matrix":[{"name":"Linux (Fuzzing)","workflow":"linux","wpt":false,"fuzzing":true,"profile":"checked-release","unit_tests":false,"devtools_tests":false,"build_libservo":false,"bencher":false,"coverage":false,"capi":false,"build_args":"","wpt_args":"","fuzzing_args":"--bundle https://github.com/tannal/servo-fuzzing/releases/download/bundle-2026-11-23.2/new-panic-corpus.tar.gz --timeouts include","number_of_wpt_chunks":20}]}'
git push --force --no-verify tannal HEAD:try
git reset --soft HEAD~1

Servo Web Compatibility Automation

National Innovation Visa 官方介绍

brew install fvm
fvm install stable
fvm global stable
echo 'export PATH="$HOME/fvm/default/bin:$HOME/.pub-cache/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

git clone -b wasm-component https://github.com/tannal/parley.git
cd parley

gh workflow run linux.yml `
  --repo tannal/servo `
  --ref fuzzing-try `
  -f fuzzing=true `
  -f fuzzing-args="--bundle https://github.com/tannal/servo-fuzzing/releases/download/bundle-2026-11-23.2/new-panic-corpus.tar.gz --timeouts include"


brew install --cask doubaoime

https://shurufa.doubao.com/

curl -L -# -o /tmp/gstreamer-1.0-1.22.3-universal.pkg https://github.com/servo/servo-build-deps/releases/download/macOS/gstreamer-1.0-1.22.3-universal.pkg
curl -L -# -o /tmp/gstreamer-1.0-devel-1.22.3-universal.pkg https://github.com/servo/servo-build-deps/releases/download/macOS/gstreamer-1.0-devel-1.22.3-universal.pkg

sudo installer -pkg '/tmp/gstreamer-1.0-1.22.3-universal.pkg' -target /
sudo installer -pkg '/tmp/gstreamer-1.0-devel-1.22.3-universal.pkg' -target /

cargo install --locked cargo-nextest

./mach bootstrap --skip-nextest

git clone https://github.com/tannal/servo-wasm-demos.git
cd servo-wasm-demos
python3 -m http.server 8000

brew install btop

brew install --cask ghostty

brew install --cask devin-desktop
brew uninstall --cask devin-desktop

http://github.com/servo/servo/issues/34320

devin --cloud -r 125c7c7cfc534cfd8f375899c68c3eff

ssh devin-125c7c7cfc534cfd8f375899c68c3eff@ssh.devin.ai

devin ssh 125c7c7cfc534cfd8f375899c68c3eff

tar -czf target/new-panic-corpus.tar.gz -C target/panic-corpus .

gh release upload incoming target/new-panic-corpus.tar.gz --repo tannal/servo-fuzzing --clobber \
  || gh release create incoming target/new-panic-corpus.tar.gz --repo tannal/servo-fuzzing --prerelease \
       --title "Incoming Crash Bundle" \
       --notes "Temporary crash corpus for automated triage."

gh workflow run import-crashes.yml --repo tannal/servo-fuzzing \
  -f release_tag=incoming \
  -f asset_name=new-panic-corpus.tar.gz

devin --cloud -r 92bcc36c8ff846ba84a0ab239f797a24

https://github.com/bug-ops/mcpls?utm_source=chatgpt.com

./fuzz-continuous.sh --count 400 -j 4 --timeout 5.0

pip install -e .[generators]
./download-latest-nightly.sh
servo-fuzzing setup-generators

git restore --source=b0c17726339bba870fc25f705a0d30ff61a096d5^ -- python/servo/test_fuzzing.py

http://github.com/tannal/servo/actions/runs/44666271090/job/136063326008

./mach try -r tannal fuzzing


./mach bootstrap --skip-platform

 ./mach bootstrap-gstreamer

tannal@desktop:~/tannalwork/projects/fuzzing$ cp target/fuzz-bundle-2026-11-23.tar.gz target/fuzz-bundle-latest.tar.gz
tar -xzf target/fuzz-bundle-2026-11-23.tar.gz -C target manifest.json

gh release upload bundle-2026-11-23 \
  target/fuzz-bundle-latest.tar.gz \
  target/manifest.json \
  --repo tannal/servo-fuzzing \
  --clobber
cp: overwrite 'target/fuzz-bundle-latest.tar.gz'? y

[Weekly report 6]

Worked hours: 25h:15min

Tasks:

Include timeout cases in the bundle, create a 1200 cases generated by domato, freedom and minerva each of them 400 HTML cases. [1]

**Add a new fuzzing job in the workflow in Servo which download a copy of tannal/servo-fuzzing and run the `servo_fuzzing.runner` with servoshell built by previous steps.** [2]

Guard an unwrap for `LazyCallback` in Servo. [3]

Report two issues found by fuzzing scripts on my Github Codespaces [4] [5].

Next:

**Discuss about whether runner/executor is shared between discovery process and PR gating in servo, or Servo should has its own runner for replay the bundles.**

Looking into the next problems in the servo leaks repo.

Investigate rego's report if I have more time. [6] [7]

Links:

[1] https://github.com/tannal/servo-fuzzing/releases/download/bundle-2026-11-23.2/fuzz-bundle-latest.tar.gz

[2] https://github.com/servo/servo/compare/main...tannal:servo:fuzzing-try?expand=1

[3] https://github.com/servo/servo/pull/50085

[4] https://github.com/servo/servo/issues/49996

[5] https://github.com/servo/servo/issues/49997

[6] https://github.com/mrobinson/servo-leaks/issues/2

[7] https://github.com/mrobinson/servo-leaks/issues/3

# 1. Ensure generators & servoshell are installed
pip install -e .[generators]
./download-latest-nightly.sh
servo-fuzzing setup-generators

# 2. Generate 600 per generator (1,800 total) so excluding hangs/crashes still fills 400 x 3 = 1,200
#    (If you want --timeouts include, -n 400 is enough)
servo-fuzzing generate -n 400 -o target/generated

# 3. Triage once to produce target/triage/summary.json
servo-fuzzing run \
  --binary ./servo/servoshell \
  --signatures signatures/rust-panic.json \
  --testcases target/generated \
  --output target/triage \
  --jobs 4 \
  --timeout 2.0 || true

# 4. Pack the balanced 1,200-testcase versioned bundle + manifest.json
TAG="bundle-$(date -u +%Y-%m-%d)"
VER="${TAG#bundle-}"
SERVO_VER="$(./servo/servoshell --version 2>/dev/null || echo unknown)"

servo-fuzzing bundle pack \
  --source target/generated \
  --output "target/fuzz-bundle-${VER}.tar.gz" \
  --from-triage target/triage \
  --per-generator 400 \
  --max-tests 1200 \
  --timeouts include \
  --version "$TAG" \
  --servo-version "$SERVO_VER"

cp "target/fuzz-bundle-${VER}.tar.gz" target/fuzz-bundle-latest.tar.gz
tar -xzf "target/fuzz-bundle-${VER}.tar.gz" -C target manifest.json
cat target/manifest.json

gh release create "$TAG" \
  "target/fuzz-bundle-${VER}.tar.gz" \
  target/fuzz-bundle-latest.tar.gz \
  --repo tannal/servo-fuzzing \
  --latest \
  --title "Fuzzing Bundle $TAG" \
  --notes "Balanced 1200-testcase bundle (400 x domato, freedom, minerva)."

1695 SW Miranda Pl
Troutdale, OR 97060 US

11 16
12 23

https://tacticoai.com/en/company

<script>
function main() {
try { x9.value = "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"; } catch (e) { }
try { x9.select(); } catch (e) { }
}
function f3() {
try { document.execCommand("forwardDelete",false,null); } catch (e) { }
}
</script>
<body onload="main()">
<textarea id="x9" onscroll="f0()" minlength="52" readonly="" autocapitalize="words" placeholder="AAAAAAAAAAAAAAAAAAAA" contenteditable="true" webkitdropzone="copy" onfocus="f3()" itemgroup="AA" onclick="f4()">
</textarea>


python -m lithium \
  --strategy=minimize-balanced \
  outputs -t 10 -s 'Must always be editable' \
  ./servo/servoshell \
  --enable-experimental-web-platform-features \
  -xzf crash.html

python -m lithium \
  --strategy=check-only \
  outputs \
  -t 10 \
  -s 'Must always be editable' \
  ./servo/servoshell --enable-experimental-web-platform-features -xzf crash.html


./servoshell \
      --pref=dom_fontface_enabled=true \
      --pref=dom_web_animations_enabled=true \
      --enable-experimental-web-platform-features \
      http://127.0.0.1:3000/

/home/a17/tannalwork/projects/servo/target/debug/servoshell


pgrep -af '[s]ervo_parse_html'

ps -eo pid,ppid,pgid,stat,etime,args --forest \
  | grep -E 'servo_parse_html|fuzz|python|cargo'

mathml_core_enabled


gh run download 44909115403 -R tannal/servo \
  -n checked-release-binary-linux -D servo-mathml

tar -xzf servo-mathml/servo-tech-demo.tar.gz -C servo-mathml
cd servo-mathml/servo
./servoshell --pref mathml_core_enabled https://fred-wang.github.io/MathFonts/mozilla_mathml_test/?fontFamily=FiraMath

bunx --bun --package @vscode/test-web@0.0.81 vscode-test-web --browser=none --quality=stable --host=127.0.0.1 --port=3000

turnstile

bechmarks

https://seed.bytedance.com/zh/seedance2_5

https://contra.com/?view=projects

从演奏视频中提取层次化结构、识别“必须保留的和声/旋律关系 vs 可自由变化的织体/装饰”，或把这种关系表示用于可控改编。

不是让 AI 知道每个音符是什么，而是让它知道哪些音乐关系必须保留，以及哪些部分可以自由改变。

## **最终调查结果（2026 年 11 月 21 日）**

| 产品       | 输入框技术             | 编辑器框架证据                  | 来源        |
| -------- | ----------------- | ------------------------ | --------- |
| ChatGPT  | `contenteditable` | ProseMirror              | 你的 DOM 实测 |
| Claude   | `contenteditable` | **Tiptap + ProseMirror** | 你的 DOM 实测 |
| Grok     | `contenteditable` | **Tiptap + ProseMirror** | 你的 DOM 实测 |
| Gemini   | `contenteditable` | Quill                    | 你的 DOM 实测 |
| DeepSeek | `textarea`        | 原生文本框                    | 你的 DOM 实测 |

https://debug.challenges.cloudflare.com/

dom_async_clipboard_enabled

gh run download 44909115403 -R tannal/servo \
  -n checked-release-binary-linux -D servo-hurnstile

tar -xzf servo-hurnstile/servo-tech-demo.tar.gz -C servo-hurnstile
cd servo-hurnstile/servo
./servoshell https://tannal.github.io/chat.html

./mach try --remote origin linux

如果我们的目标是给 Servo 制定编辑兼容性测试，我会优先从 ProseMirror/Tiptap、Quill 和原生 textarea 三条路径分别设计 WPT 与实际网站测试，而不是简单地测试五个聊天网站能否加载。

17:30 0.01

boat scp  bx_944d52ju:~/uploads/

| 产品 | 价格 | 为什么适合 | 注意点 |
| --- | --- | --- | --- |
| Runway (Gen-3 / Aleph) | 约 $12–15 / 月（Standard） | 强 Video-to-Video、局部编辑、时间轴控制，不是纯 prompt 一键生成 | 生成额度有限，适合精细改而非海量出片 |
| Pika | 约 $10–28 / 月 | 短视频特效、角色一致性、局部控制较好 | 质量波动大，需人工筛选 |
| CapCut Pro | ≈ $8–10 / 月 | 剪辑 + AI 字幕 / 配音 / 部分生成，完全 Human-in-the-loop | 生成能力弱于专用模型，但控制力强 |
| Descript | 约 $12–24 / 月 | 文字编辑视频（删字即删画面），强 Human-in-the-loop | 生成能力一般，偏后期效率 |


另一台机器下载/运行

gh run download 44868399645 -R tannal/servo \
  -n checked-release-binary-linux -D servo-linux

tar -xzf servo-linux/servo-tech-demo.tar.gz -C servo-linux
cd servo-linux/servo
./servoshell https://tannal.github.io/chat.html


/home/a17/tannalwork/projects/servo/target/debug/servoshell \
  --window-size=1200x800 http://127.0.0.1:8001/parley.html

deepseek-flash

新的 servoshell 又在启动时撞上 euclid 窗口尺寸 panic（之前也偶发）

bun pm -g untrusted
bun pm -g trust @anthropic-ai/claude-code
claude --version

node ~/.bun/install/global/node_modules/@anthropic-ai/claude-code/install.cjs
claude --version

  "env": {
    "CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS": "1"
  }

**Import defer (the most active thread in 2026).** The open items in the notes are:
- the inspector edge case, where a breakpoint in a deferred module breaks when lazy evaluation triggers
- a "show export list but mark values unavailable" debugger view (Caio has a prototype)
- an assertion-on-exception bug
- unreachables in the define-property builtins
- preparsing deferred modules' top-level code, which probably needs a new `ScriptCompiler` option meaning "don't emit code yet, but collect exports"
- how `Get` and similar operations on deferred namespace objects should be structured
- dynamic `import.defer()`, tracked in node#66727
- open questions on synthetic modules and on async transitive dependencies

**Fuzzing and robustness.**
- Olivier said external contributors can't change the fuzzers for now.
- He said adding async support to the module-graph fuzzing "would be good."
- The Node 27 notes say several module-loading crashes now reject with proper errors. This area keeps producing bugs.

**Performance (new in the Node 27 post).** The performance sections suggest patterns that keep recurring:
- Regexp tier-up policy: regexps now compile to machine code on first use, which is a tradeoff for run-once regexps.
- Time-based bytecode flushing, where the 3-minute threshold is a heuristic someone could tune.
- Per-object and per-isolate memory overhead: about 16 bytes plus 50 bytes per native-wrapping object, and about 90 KB more per isolate, which matters for apps with many workers.
- Wasm: SIMD revectorization, wide arithmetic and custom descriptors are all still behind flags.
- Class fields without initializers defeating field-type tracking (Joyee, 2023 notes). I can't tell from the documents whether it was fixed.

**Embedder and Node integration.** This is where Igalia and Joyee have contributed most:
- Oilpan/cppgc migration for Node, which is a lot of work and needed V8 snapshot-integration changes
- pointer compression with isolate groups for Node worker threads, to get past the 4 GB limit
- a lighter-weight UTF-8 string path for external strings
- ETW (Event Tracing for Windows) runtime API, where reviewers are scarce on Google's side
- Perfetto: in the 27.0.0 alpha, most V8 trace events no longer appear in `--trace-event-categories` output, and supporting Perfetto by default is in progress
- parse-hook and TLA source-location APIs, which Node's `require(esm)` work drove

**Spec-driven features.** The notes mention AsyncContext (a design doc, a WIP prototype and a pending position on generator context-switch semantics), Decimal and Amount (the notes call the temperature "not very high"), and `import bytes` / `import text`. Shu's rule from 2024 still applies: no implementation landing before Stage 3, but you can write the design doc and benchmarks first.

**Practical constraints to expect** (all from the notes):
- Onboarding is described as hard: a complex codebase, thin docs and bespoke tooling.
- Shu said Google can't provide intern support for outsiders.
- Reviews are the bottleneck, so find the right reviewer early. The notes name the ETW reviewers, and for AsyncContext they name cbruni@ and the Blink folks.
- Anything that adds cost to Speedometer or existing benchmarks will be rejected. Pay-as-you-go overhead has to be demonstrated.

## 2. Other engines (from my searches)

| Engine | Best entry points | Notes |
|---|---|---|
| **SpiderMonkey** | The `good-first-bug` keyword on Bugzilla, and codetribute.mozilla.org for mentored bugs | Mozilla says the Promise.try implementation was a good project for newcomers because it could be done in self-hosted JS. There's also an internal-documentation meta-bug (SMDOC). Help is on Matrix in #spidermonkey. |
| **JavaScriptCore** | Temporal (Igalia says non-intl402 test262 tests pass), non-ISO calendars, `Intl.DateTimeFormat` integration | Igalia's January 2026 post says the remaining Temporal work is mainly non-ISO calendars, which need ICU integration. |
| **Boa** (Rust) | Issues labeled "good first issue", `temporal_rs`, performance, runtime and embedding API | The CONTRIBUTING file says to claim an issue by commenting first. One 2026 PR showed 95.79% test262 conformance. |
| **QuickJS-ng** | Community fork that takes PRs | Used for embedded and gaming use, and for React Native (see below). |
| **Hermes** | Static Hermes (now "Hermes V1" for React Native) | Typed compilation, JIT and a TypeScript path are in development, and the README says documentation is thin. |
| **test262** | Coverage gaps, new proposal tests, and the Stage 2.7 test-writing step | It accepts tests for Stage 3 proposals and for Stage 2.7 proposals. Non-Ecma contributors must sign the CLA. |

My own observations, which the sources don't state: contributing to test262 is the lowest-barrier path across all engines, because tests don't depend on any one codebase and every engine benefits. Rust-based engines like Boa and Kiesel are also where a newcomer can be productive fastest, since their codebases are small.

## 3. A suggested path

1. **Start with test262.** Pick a Stage 2.7 or Stage 3 proposal that appears in both the V8 notes and the Node 27 flag list, for example import defer, immutable ArrayBuffer or `import bytes`, and check which tests are missing.
2. **Use the Node 27 changelog as a bug map.** Every "v26 vs v27" difference was a spec or test262 conformance fix, so similar edge cases likely remain in other engines. Run those snippets against SpiderMonkey, JSC and Boa and file the differences.
3. **Pick one V8 area and become the reviewer's known contact.** Import defer is the strongest option. It's active, has named open blockers, and has maintainers who respond.
4. **Document as you go.** Both V8 and SpiderMonkey admit their internal docs are thin, and design docs are what the committee and V8 owners actually ask for (see the AsyncContext thread).

If you tell me your background (C++, Rust or JS-level), your time budget and whether you care more about performance, spec work or tooling, I can narrow this to two or three concrete first tasks.

Sources:
- [Boa CONTRIBUTING](https://raw.githubusercontent.com/boa-dev/boa/main/CONTRIBUTING.md)
- [Boa PR #5271, test262 conformance](https://github.com/boa-dev/boa/pull/5271)
- [Boa Wikipedia summary](https://www.wikiwand.com/en/articles/Boa_(JavaScript_engine))
- [Mozilla Bug 1905364, Promise.try good first bug](https://bugzilla.mozilla.org/show_bug.cgi?id=1905364)
- [Codetribute: JavaScript Engine](https://codetribute.mozilla.org/projects/jseng)
- [SpiderMonkey meta-bug SMDOC](https://bugzilla.mozilla.org/show_bug.cgi?id=1509069)
- [Igalia: Temporal in JavaScriptCore](https://blogs.igalia.com/compilers/2026/01/31/implementing-the-temporal-proposal-in-javascriptcore)
- [QuickJS-NG FOSDEM 2025 slides](https://fosdem.org/2025/events/attachments/fosdem-2025-6674-lightning-lightning-talks/slides/238614/Introduci_MZTpnn4.pdf)
- [Hermes README (static_h)](https://raw.githubusercontent.com/meta/hermes/static_h/README.md)
- [test262 repository](https://github.com/tc39/test262)
- [The New Stack: Stage 2.7](https://thenewstack.io/inside-ecmascript-javascript-standard-gets-an-extra-stage/)

Two caveats up front: I can't download binaries in this session, and I'd like to check the current wasm state before I comment on it. Let me look that up.

I can't download the binaries from here. Network access for my shell is switched off on this account, so package installs and downloads from release pages are refused, and the plan doesn't include control of your own computer. That means I can't run the engines myself, but I can build the tooling so you run them on your machine and bring the results back. The comparison is still worth doing, and I think it's the best way to find gaps.

## How I'd do the engine comparison

- **Start from existing data.** test262.fyi already publishes per-engine results. The Boa release notes I found say its nightlies were created to feed that site. It's the cheapest way to see which tests each engine fails, so you don't have to find gaps by hand.
- **Add a feature probe script.** I can write one small JS file that detects each feature (for example the Node 27 list: `Math.sumPrecise`, `Iterator.zip`, `Promise.try` identity, `Array.prototype.sort` call counts, regexp surrogate-pair lookbehind, the `using` loop disposal count). It would print JSON, and a second script would diff the JSON across engines. You run it on V8/Node, SpiderMonkey, JSC, Boa, QuickJS-ng and Hermes.
- **Treat differences as leads, not verdicts.** A mismatch can mean a missing feature, an old build, a flag that needs enabling, or an engine that's right where the others are wrong. Each one needs checking against the spec text before you file anything.

## Wasmtime and the wasm ecosystem

All of this is from my searches just now.

**Where things stand**
- **WASI 0.3.0** was released on June 11, 2026. It moves async into the Component Model (`async func`, `stream<T>`, `future<T>`) and removes `wasi:io` entirely.
- **Wasmtime** ships WASI 0.3.0 by default from version 46 (June 2026). The newest release I saw was 50.0.0 (October 20, 2026). It added the compact imports proposal (off by default), component-model "named imports", an update to the latest async spec, and better async guest-to-host call performance.
- **Wasm 3.0** (September 2025) standardized GC, 64-bit memory, native exception handling, tail calls, multi-memory and relaxed SIMD. At that time, standalone engines like Wasmtime were described as still completing support. There's a feature status page that tracks this per engine.
- **JS-side tooling:** the WASI 0.3 announcement says `jco` (the JavaScript Component Model toolchain) supports WASI 0.3, with a default-enabled release coming.

**Likely contribution areas**
- **Winch and Pulley.** Winch is the fast baseline compiler and Pulley is the portable interpreter. A Wasmtime maintainer called these good on-ramps in 2024, and there was a guide for adding missing Pulley instructions until `.wast` tests pass. That information is two years old, so check which gaps remain before starting.
- **Component-model async maturity.** The 50.0.0 notes show it still changing: spec updates, yielding behavior, performance work. Spec churn like this usually produces edge-case bugs and missing tests.
- **Guest toolchains and bindings.** The WASI announcement says toolchains and runtimes are now "unblocked" to stabilize async, so language bindings are likely behind the runtime.
- **Entry points:** issues labeled "good first issue", "help wanted" and the Cranelift `E-compiler-easy` label, plus the Zulip chat for Wasmtime and Cranelift.

**Where wasm meets your V8 material**
- The Node 27 post says custom descriptors, wide arithmetic and SIMD revectorization are still behind flags in V8.
- The 2025 notes mention Wasm ESM integration in Node, with Joyee unsure the reviewers knew the exact semantics.
- A natural cross-engine project is running the official `.wast` spec tests and the Wasm 3.0 feature set against Wasmtime and V8 side by side. Another is differential fuzzing between them. I know both approaches exist from general knowledge, not from these searches.

## Suggested next step

I'd write the probe-and-diff harness first, with a feature list drawn from your Node 27 post. It's self-contained and you can run it in minutes. If you tell me which engines you already have installed, I'll tailor it to those and add a short Wasm section that checks GC, exception handling, memory64 and tail calls in whichever runtimes you have.

Sources:
- [WASI 0.3 overview](https://wasi.dev/releases/wasi-p3)
- [Bytecode Alliance: WASI 0.3](https://bytecodealliance.org/articles/WASI-0.3)
- [Wasmtime 46.0.0 release](https://github.com/bytecodealliance/wasmtime/releases/tag/v46.0.0)
- [Wasmtime 50.0.0 release](https://github.com/bytecodealliance/wasmtime/releases/tag/v50.0.0)
- [WebAssembly 3.0 announcement](https://webassembly.org/news/2025-09-17-wasm-3.0/)
- [Wasmtime contributing guide](https://docs.wasmtime.dev/contributing.html)
- [Zulip: first contribution thread (Winch/Pulley)](https://bytecodealliance.github.io/zulip-archive/stream/217117-cranelift/topic/First.20contribution.html)
- [Zulip: Pulley `.wast` issue](https://bytecodealliance.github.io/zulip-archive/stream/225357-git-wasmtime/topic/wasmtime.20.2F.20issue.20.239783.20Get.20all.20.60.2Ewast.60.20tests.20passing.20unde.2E.2E.2E.html)
- [Wizard research engine](https://github.com/titzer/wizard-engine/)
- [Boa 2025 release notes (nightlies for test262.fyi)](https://github.com/boa-dev/boa-dev.github.io/pull/182/files)

https://docs.google.com/document/d/1S4_XXTYEc1SJjgQmYOTwj7J3mgoz6kcFze2RlMUtw7o/edit?tab=t.0

https://hackmd.io/0igOVskwTuC3GhiwkH93Ww

https://www.ycombinator.com/companies/boat

Yes pull 1 min at a time watch it listen it understand it and recreate it based on your understanding of pop music 1 min at a time

https://www.meiguodizhi.com/


Language -> Music -> Word Model -> Embodied Robotics


./mach try -r tannal linux

https://ip.net.coffee/claude/
  同一 servoshell 反复导航会常驻增长，与本次修复无关（nightly 也一样）：

  - 空页面：15 次导航 270 → 350 MB，约 +5–7 MB/次；
  - bt.dk：重载两次 862 → 1188 → 1551 MB，每次 +330–360 MB；导航到 about:blank 后不释放；
  - 强制 navigator.servo.GarbageCollectAllContexts() 只回收 3–6%。

  初步看像 session history/bfcache 持有旧文档（GC 无法回收）。可以后续用 location.replace() vs push 导航对比、history
  长度上限来确认。

# 创建持久终端
tmux new -s claude

# 在里面启动
cd ~/servo
claude

# SSH 意外断开后重新连接
tmux attach -t claude

# 暂时离开但不结束任务
Ctrl+B，然后按 D




rm -rf /tmp/artifacts_html && mkdir -p /tmp/artifacts_html

while IFS= read -r -d '' f; do
  rel="${f#fuzz/artifacts/}"
  safe="${rel//\//__}"
  case "$safe" in
    *.html|*.htm|*.xhtml) dst="$safe" ;;
    *) dst="${safe}.html" ;;
  esac
  cp "$f" "/tmp/artifacts_html/$dst"
done < <(find fuzz/artifacts -type f -size +0c -print0)

ARCHIVE="panic-corpus-$(date +%Y%m%d-%H%M).tar.gz"
tar -czf "$ARCHIVE" -C /tmp/artifacts_html .
echo "Packed $(ls -1 /tmp/artifacts_html | wc -l) files into $ARCHIVE"
gh release upload incoming "$ARCHIVE" -R tannal/servo-fuzzing --clobber

ASSET_NAME="panic-corpus-20261120-0923.tar.gz"
REPO="tannal/servo-fuzzing"
TAG="incoming"

gh workflow run import-crashes.yml \
  --repo "$REPO" \
  -f release_tag="$TAG" \
  -f asset_name="$ASSET_NAME"
  
https://github.com/tannal/servo-fuzzing/releases/download/incoming/new-panic-corpus.tar.gz

ASSET="target/new-panic-corpus.tar.gz"
# 如需避免覆盖旧包，可改为：ASSET_NAME="panic-corpus-$(date +%Y%m%d-%H%M).tar.gz"
ASSET_NAME="panic-corpus-$(date +%Y%m%d-%H%M).tar.gz"
REPO="tannal/servo-fuzzing"
TAG="incoming"

# 1. 校验压缩包非空且格式有效
test -s "$ASSET" || { echo "Archive not found: $ASSET"; exit 1; }
tar -tzf "$ASSET" >/dev/null || { echo "Invalid archive"; exit 1; }

# 2. 上传到 incoming Release（若已存在同名附件，--clobber 会直接覆盖更新）
if gh release view "$TAG" --repo "$REPO" >/dev/null 2>&1; then
    gh release upload "$TAG" "${ASSET}#${ASSET_NAME}" \
      --repo "$REPO" \
      --clobber
else
    gh release create "$TAG" "${ASSET}#${ASSET_NAME}" \
      --repo "$REPO" \
      --prerelease \
      --title "Incoming Crash Bundle" \
      --notes "Temporary crash corpus for automated triage."
fi

# 3. 触发 import-crashes.yml 进行自动化复现与栈帧归类
gh workflow run import-crashes.yml \
  --repo "$REPO" \
  -f release_tag="$TAG" \
  -f asset_name="$ASSET_NAME"

# 1. 进入你的本地 Servo 仓库目录
cd ~/tannalwork/projects/servo

# 2. 确认本地 crash 文件列表（以 servo_parse_html 为例，若目录不同请替换为你的 crashes 路径）
CRASH_DIR="fuzz/artifacts/servo_parse_html"
ls -lh "$CRASH_DIR"

# 3. 打包为 target/new-panic-corpus.tar.gz（-C 切入目录打包，避免带入多层绝对路径）
mkdir -p target
tar -czf target/new-panic-corpus.tar.gz -C "$CRASH_DIR" .

pgrep -af servo_parse_html

:~/ci-artifacts/extracted/servo$ DISPLAY=:0 ./servoshell \
      --pref=dom_fontface_enabled=true \
      --pref=dom_web_animations_enabled=true \
      --enable-experimental-web-platform-features \
 https://claude.ai
libEGL warning: DRI3 error: Could not get DRI3 device
libEGL warning: Ensure your X server supports DRI3 to get accelerated rendering
called `Result::unwrap()` on an `Err` value: Handshake("Server GUID mismatch: expected 045c6112461a4d83def376996afee1f9, got 5291729bb7969374f443de886afef17a") (thread <unnamed>, at /home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/accesskit_unix-0.21.0/src/context.rs:61)
[2026-11-19T12:55:47Z ERROR servoshell::panic_hook] called `Result::unwrap()` on an `Err` value: Handshake("Server GUID mismatch: expected 045c6112461a4d83def376996afee1f9, got 5291729bb7969374f443de886afef17a")
[O11Y] [DatadogRUM] Initialized {"service": "claude-ai", "env": "production", "version": "4b7d1131b7"}
No valid entry type provided to observe().
recaptchacompat disabled




:~$     cd /home/user/ci-artifacts/extracted/servo   # 必须在解压目录里，才能找到 resources/
    DISPLAY=:0 ./servoshell \
      --pref=dom_fontface_enabled=true \
      --pref=dom_web_animations_enabled=true \
      --enable-experimental-web-platform-features \
      https://excalidraw.com
libEGL warning: DRI3 error: Could not get DRI3 device
libEGL warning: Ensure your X server supports DRI3 to get accelerated rendering
Error at https://ip.net.coffee/claude/:143:114 can't access property "modeIcon", el.dataset is undefined
[2026-11-19T12:10:31Z ERROR servoshell::desktop::headed_window] Error at https://ip.net.coffee/claude/:143:114 can't access property "modeIcon", el.dataset is undefined
recaptchacompat disabled
recaptchacompat disabled
[O11Y] [DatadogRUM] Initialized {"service": "claude-ai", "env": "production", "version": "4b7d1131b7"}
No valid entry type provided to observe().
[O11Y] [DatadogRUM] Initialized {"service": "claude-ai", "env": "production", "version": "4b7d1131b7"}
No valid entry type provided to observe().


    5. 真机站点
    - excalidraw.com：✅ 完整渲染（连手写体 Excalifont 都正常），页面注册了 234 个 FontFace，Virgil check
      通过；通过真实指针事件在画布上成功画出一个矩形，欢迎屏正常消失 → 问题 1、2 视觉上已恢复
    - zed.dev：❌ 仍显示 "Something went wrong! Try again" 错误边界；页面内 document.getAnimations() 抛 TypeError（该站点 bundle
      里确实在调 documentElement.getAnimations({subtree:true}) 和 el.getAnimations()）
    - bsky.app：还没测到

    尚未完成 / 待确认

    - bsky.app 的端到端验证（点赞/过渡动画 + onfinish 生命周期）
    - zed.dev 失败原因定位：document.getAnimations 仍未实现（Animatable 含 Document），另外 getAnimations({subtree:true})
      的子树选项、以及纯 CSS 类触发的 @keyframes 动画不会出现在 getAnimations 结果里（实测返回 0）——这几处可能是残留缺口
    - WPT 并非字面「100% 全绿」：60 个文件里 OK 44 / PASS 6 / FAIL 4（都是 -ref 重排比对，疑似 CI 字体渲染差异）/ TIMEOUT
      4（font-face-reject、Animation/persist、commitStyles-svg-crash、onremove）/ ERROR 2（worker 里 self.fonts undefined）


rm -rf fuzz/corpus_min /tmp/servo_merge.txt
mkdir -p fuzz/corpus_min

target/x86_64-unknown-linux-gnu/release/servo_parse_html \
  -merge=1 \
  -max_len=0 \
  -timeout=5 \
  -rss_limit_mb=4096 \
  -merge_control_file=/tmp/servo_merge.txt \
  fuzz/corpus_min \
  fuzz/corpus

mkdir -p fuzz/corpus_min
target/x86_64-unknown-linux-gnu/release/servo_parse_html \
  -merge=1 \
  -max_len=16384 \
  -timeout=2 \
  -rss_limit_mb=4096 \
  -merge_control_file=/tmp/servo_merge.txt \
  fuzz/corpus_min \
  fuzz/corpus

RUST_BACKTRACE=1 target/x86_64-unknown-linux-gnu/release/servo_parse_html \
  -runs=5 \
  fuzz/artifacts/servo_parse_html/crash-75f888635649b65bef58efa47181d3836cd65667

cargo +nightly fuzz run --sanitizer=none servo_parse_html fuzz/artifacts/servo_parse_html/crash-75f888635649b65bef58efa47181d3836cd65667

cargo +nightly fuzz run --sanitizer none servo_parse_html ./fuzz/corpus -- \
  -max_len=16384 \
  -timeout=5 \
  -rss_limit_mb=4096 \
  -jobs=$(nproc) \
  -workers=$(nproc)

Antigravity 可能是 Google 重建开发者入口的机会。
但它不一定要成为下一个 Android Studio 或 VS Code。
它更可能成为一个跨 IDE、CLI、云端和移动端的 Agent Runtime 与控制平面。

Multimedia in Servo
Web Animations API in Servo
Net performance in servo
MathML Core in Servo
Performance HTTP/3、QUIC

https://github.com/zhuobichen/weflow-cli/tree/master

https://github.com/tannal/NENU-Thesis-Typst/compare/tm-2024...chapter3-revision?exp

GH_TOKEN

boat scp abc_ai_chapter3_audit_evidence_20261117.tar.gz bx_944d52ju:~/uploads/

tmux new -As claude-work
claude --resume
tmux attach -t claude-work

boat scp

boat scp abc_ai_chapter3_audit_evidence_20261117.tar.gz bx_944d52ju:~/uploads/

自动续费	11 月 25 日试用结束	提前取消

https://github.com/tannal/servo/actions/runs/43853382000/job/133264283548#step:9:39

Boat xlarge
Hetzner Cloud
Contabo / netcup

43.172.70.178

https://jobs.almazcapital.com/companies/virtuozzo/jobs/99829803-software-engineer-backend-focus?utm_source=chatgpt.com

Sysdig

https://github.com/Omodaka9375/browserr

boat.dev

高弛运动科技

如果你需要明确的高配（大内存、GPU、特殊环境），目前最可靠的路径是用 Outposts 自己挂机器。

https://www.nodeloc.com/latest

9950X + 64GB + 4070 Super 12GB + 2×2TB + Windows/Ubuntu

9950X + RTX 4070 Super + 双系统 + 游戏 + 直播

在无 GPU 的云 VM 上，最可信、最有优化价值的基准信号是 Sync 耗时、Layout 触发次数和 ScriptParseHTML。当前数据显示：Servo 在现代批量框架（Vue/Preact/Svelte）上已经跑得很快（~80ms），但一旦遇到同步读写交替、密集 DOM/CSSOM 查询的负载（TodoMVC-jQuery、Perf-Dashboard），性能会断崖式跌落 40–50 倍——一半卡在 8,000 次强制同步重排，另一半卡在 Rust DOM / WebIDL 绑定调用开销。

下一代交互形态基本上会改写前端和客户端的技术形态，以及云计算的下一个阶段，目前没有看到任何client server融合的趋势，所以有两条路线所以我对客户端和前端会失去兴趣了因为他们的形态会在未来几年大幅度改写，我更愿意upstream完美zulip mcp完善他们

Agent框架（工具调用、多Agent协作、Memory、RAG）
后训练（SFT / RLHF / RL）
真实业务闭环经验（能下单、能执行，而不是只聊天）
评测体系（幻觉、任务完成率、端到端测试）

Cloud Agent 就是数字办公室。

What is the exact ratio between the daily and weekly included usage quotas for the $20 Pro plan? If the daily quota is consumed completely every day, how many days of full daily usage can a user sustain before hitting the weekly quota?

#49997 — Stacking Context
#49996 — Formatting Context
#36850 — Audio Graph
#47148 — WebRender Mix Blend

html

  Draft signature for signatures/rust-panic.json:
{
    "id": "graph-cache-should-have",
    "message": "Cache should have been filled from traversal",
    "source_file": "components/media/audio/graph.rs",
    "stack_frames": [
        "<servo_media_audio::render_thread::AudioRenderThread>::event_loop",
        "std::sys::backtrace::__rust_begin_short_backtrace::<<servo_media_audio::context::AudioContext>::new<servo_media_gstreamer::GStreamerBackend>::{closure#0},",
        "<std::thread::lifecycle::spawn_unchecked<<servo_media_audio::context::AudioContext>::new<servo_media_gstreamer::GStreamerBackend>::{closure#0},"
    ],
    "issue": "https://github.com/servo/servo/issues/TODO"
}

========================================================================
Preserved 0 new panic input(s) in /workspaces/servo-fuzzing/testcases/corpus

GH_TOKEN

curl -sL nxtrace.org/nt | bash

nexttrace 113.102.227.2

sudo journalctl -u sing-box -n 20 --no-pager


**Title**: `panic: internal error: entered unreachable code: Found hoisted box with missing or non-BoxFragment. (thread Script#1, at components/layout/display_list/stacking_context.rs:633)`

**Labels**: `B-fuzzing`, `I-panic`, `C-has-manual-testcase`

---

Minimal testcase:

```html
<!DOCTYPE html>
<style>
:root { animation: k 300ms }
@keyframes k {}
</style>
<script>
function main() {
  new DOMParser().parseFromString("A", "text/html");
}
</script>
<body onload="main()">
<audio controls>
```

All three parts are required: removing the `:root` animation, the `controls` attribute, or the `DOMParser` call makes the panic go away. `<video controls>` reproduces it as well.

Possibly related to the earlier (closed) "Found hoisted box with missing fragment" issues: #46304, #46109, #44540.

System: Linux
Version: Servo 0.8.0-ec2138dac
Command: `./servo/servoshell -xfz testcase.html`

```
internal error: entered unreachable code: Found hoisted box with missing or non-BoxFragment. (thread Script#1, at components/layout/display_list/stacking_context.rs:633)
   0: servoshell::backtrace::print
   1: servoshell::panic_hook::panic_hook
   2: std::panicking::panic_with_hook
   3: std::panicking::panic_handler::{closure#0}
   4: std::sys::backtrace::__rust_end_short_backtrace::<std::panicking::panic_handler::{closure#0}, !>
   5: __rustc::rust_begin_unwind
   6: core::panicking::panic_fmt
   7: <layout::fragment_tree::fragment::Fragment>::build_stacking_context_tree
   8: <layout::fragment_tree::fragment::Fragment>::build_stacking_context_tree
   9: <layout::fragment_tree::box_fragment::BoxFragmentWithStyle>::build_stacking_context_tree_for_children
  10: <layout::fragment_tree::box_fragment::BoxFragment>::build_stacking_context_tree_maybe_creating_stacking_context
  ...
  37: <layout::layout_impl::LayoutThread>::build_stacking_context_tree
  38: <layout::layout_impl::LayoutThread>::handle_reflow
  40: <script::dom::window::window::Window>::reflow
  41: <script::dom::document::document::Document>::update_the_rendering
```


servo-

gh workflow run import-crashes.yml \
  --repo tannal/servo-fuzzing \
  -f release_tag=incoming \
  -f asset_name=new-panic-corpus.tar.gz

cd /workspaces/servo-fuzzing

# 1. Define the archive
ASSET="target/new-panic-corpus.tar.gz"
ASSET_NAME="$(basename "$ASSET")"
REPO="tannal/servo-fuzzing"
TAG="incoming"

# 2. Verify the archive
test -s "$ASSET" || { echo "Archive not found: $ASSET"; exit 1; }
tar -tzf "$ASSET" >/dev/null || { echo "Invalid archive"; exit 1; }

# 3. Upload to the incoming Release
if gh release view "$TAG" --repo "$REPO" >/dev/null 2>&1; then
    gh release upload "$TAG" "$ASSET" \
      --repo "$REPO" \
      --clobber
else
    gh release create "$TAG" "$ASSET" \
      --repo "$REPO" \
      --prerelease \
      --title "Incoming Crash Bundle" \
      --notes "Temporary crash corpus for automated triage."
fi

# 4. Trigger automated triage
gh workflow run import-crashes.yml \
  --repo "$REPO" \
  -f release_tag="$TAG" \
  -f asset_name="$ASSET_NAME"

# 5. Show workflow runs
gh run list --repo "$REPO" --workflow import-crashes.yml --limit 3




curl -L -o mihomo.gz "https://github.com/MetaCubeX/mihomo/releases/download/v1.19.34/mihomo-darwin-amd64-v1.19.34.gz"

gunzip -f mihomo.gz
chmod +x mihomo


xprop _NET_WM_PID

ssh -D 1080 -N -f mac

curl -x socks5h://127.0.0.1:1080 https://api.ip.sb/ip



https://mockaddress.com/

tannal
Oregon (OR)
4990 Sw Landing Dr, Unit 303
Portland
97330

ssh cs.sturdy-dollop-r46pjx79qr7hr4x.main

https://github.com/AgentsDanceAI/PocketExpertHarness/tree/main/examples/12306

./fuzz-continuous.sh \
  --binary ./servo/servoshell \
  --jobs 4 \
  --count 300 \
  --iterations 0

微软作为云 + OS 厂商，就算不卷模型训练，也应该把 Agent Harness 做成行业标准基础设施。


Step Job

设计并实现 Web 管理台与原生 Android 阅读端，通过异步平台适配器、带租约任务通道、SQLite 事务 outbox 和受鉴权 HLS 管线聚合多平台内容；结合 Codex 与 MCP 连续查证社区讨论、代码和历史，生成可追溯研究文章。

难点在于：协程并发不等于资源隔离。 CPU、内存和带宽仍共享；取消 Python 协程也不会自动停止底层线程和 FFmpeg，需要显式取消信号与子进程清理。




[Weekly report 5]

Worked hours: 37h:30min

Tasks:

Prototype a servo-fuzzing repo (forked from Fred's script setup)

![./mach test-fuzzing Video Demo](https://servo-test-video-nov16.alikehorn32.chatgpt.site/servo-test-condensed.mp4)

Implement CrashInfo parser with regular experssion, and a match method matching a CrashInfo with a list of signitures (backed by a json file with all open/known issues)[1]

The regular expression from LLM seems good enough for now, but definitly can improved by a dedicate parser if we actually need them.

Sync `rust-panic.json` from the `B-fuzzing` tag from servo repository periodically save them to open issues databases (`rust-panic.json`)

**Generate 200 - 300 HTMLs every sunday and running with servoshell nightly, filter out timeout and new crashes (new crahes will open a PR to review).**

Publish the bundle to Github release and using them in the runner and `./mach test-fuzzing` [3]

Next:

Writing the try out docs and README in my fuzzing repo.

Discuss testing and roll out plans and integrations with Servo.

Looking into the next problems in the servo leaks repo.

Links:

[1] https://github.com/tannal/servo-fuzzing/blob/main/servo_fuzzing/parser.py

[2] https://github.com/tannal/servo-fuzzing/blob/main/signatures/rust-panic.json

[3] https://servo-test-video-nov16.alikehorn32.chatgpt.site/servo-test-condensed.mp4


AudioContext / AudioNode
Fetch ReadableStream

Get-Content "$env:LOCALAPPDATA\Zed\logs\Zed.log" -Tail 150

# 2026-11-16

https://github.com/zed-industries/zed/issues/56362

https://aicyberchallenge.com/

# 2026-11-15

Agent as a Service

https://github.com/servo/servo/issues?q=state%3Aopen%20label%3A%22I-memory-leak%22

https://tc.merefusion.com/login

https://fly.io/jobs/fullstack-engineer/

Kitesurf 

Cross-platform deep linking for Zulip message permalinks

https://claude-analysis.ohaze.workers.dev/

https://job-boards.greenhouse.io/calif/jobs/4029026009

https://boajs.dev/roadmap

#spidermonkey:mozilla.org

https://chat.igalia.com/#/room/#boa:matrix.org
https://chat.igalia.com/#/room/#spidermonkey:mozilla.org

不行的 GitHub的 Sponsors 需要国外的卡 没有大陆内地的 只有港台的

Technologeeks

https://cloud.browser-use.com/browser

https://talent.deepseek.com/

# 1. Compress directly on the fuzzing machine (xz compresses repetitive HTML heavily)
tar -cJf crashes-batch.tar.xz crashes/

# 2. Upload once to the 'incoming' release (create if missing, otherwise replace)
gh release view incoming --repo tannal/servo-fuzzing >/dev/null 2>&1 \
  && gh release upload incoming crashes-batch.tar.xz --repo tannal/servo-fuzzing --clobber \
  || gh release create incoming crashes-batch.tar.xz --repo tannal/servo-fuzzing --prerelease --title "Incoming Crash Bundle"

# 3. Trigger the triage/dedup/minimization workflow on GitHub Actions
gh workflow run import-crashes.yml \
  --repo tannal/servo-fuzzing \
  -f release_tag=incoming \
  -f asset_name=crashes-batch.tar.xz

(base) a17@17:~/tannalwork/projects/servo-fuzzing$ HTTPS_PROXY=http://127.0.0.1:7890 gh release create incoming crashes-html.tar.xz \
  --repo tannal/servo-fuzzing \
  --prerelease \
  --title "Incoming Crash Bundle" \
  --notes "/triage" \
  || HTTPS_PROXY=http://127.0.0.1:7890 gh release upload incoming crashes-html.tar.xz \
  --repo tannal/servo-fuzzing \
  --clobber
https://github.com/tannal/servo-fuzzing/releases/tag/incoming

pactl move-source-output 2 \
  alsa_output.pci-0000_00_1f.3.iec958-stereo.monitor


https://m-a-p.ai/


# 2026-11-14

bunx @openai/codex -c 'log_dir="$HOME/.codex/log"'

PR #49602（你的 WebSocket 修复）：你在讨论中就敏锐指出了 make_disappear 会在 document.unload 和 destroy_document_and_its_descendants 被调用两次，也提到了之后要保护 lazy_callback.rs#L77（即你本地的 3869a5a3103）。
Issue #49671 & PR #49763：jdm 引用了 Firefox 最近刚遇到的 CookieStore 大泄漏（Bug 2079806），随后 #49763 已合入 GlobalScope::tear_down 中调用 cookie_store.clean_up() 的方案。
PR #49841 & Issue #49842：jdm 刚合入了 Worker 泄漏测试，并新建 #49842 专门追踪 “Creating a SharedWorker leaks the document that created it”。
Issue #49103 / PR #49212：整合了 Window::clear_js_runtime 和 clear_js_runtime_for_script_deallocation 的重复清理代码。
Issue #45262 & PR #47889：专门处理 GC 边界回调泄漏，把 Rc<SomeCallback> 替换为 RootedCallback / TracedCallback。

反序列化枚举名/变体名复制粘贴错配（L118–138 vs L203–205）
Serialize 写的是 "CallbackSetter"，变体名是 "Ipc" / "InProcess"；
Deserialize 却写了 "GenericCallback" 和 &["CrossProcess", "InProcess"]（从 callback.rs 复制过来的）。
因为 Servo 内部 IPC 用的是 bincode（只按变体下标 0 / 1 编解码，不校验名字），所以平时能跑通；但换成任何自描述格式（如 JSON）就会反序列化报错。
单进程模式下跨旧 IPC 通道序列化后的内存泄漏风险（L136–138）
InProcess 分支把 Box::new(wrapped_callback.clone()) 用 Box::into_raw 转为 usize 指针地址传输。如果消息还没被接收端反序列化，对端就挂了/丢弃了消息，这个裸指针不仅泄漏，还会多留一个 crossbeam_channel::Sender 克隆导致 LazyCallback::send 的 receiver.recv() 一直等不到 Disconnected。这是过渡期兼容旧 ipc_channel 的设计权衡，和 callback.rs 是一样的。


# 2026-11-13



gitleaks dir --config .gitleaks.toml --redact --verbose .

mkdir -p ~/.local/bin
curl -sSfL https://github.com/gitleaks/gitleaks/releases/latest/download/gitleaks_$(curl -s https://api.github.com/repos/gitleaks/gitleaks/releases/latest | grep -oP '"tag_name": "v\K[^"]+')_linux_x64.tar.gz | tar -xz -C ~/.local/bin gitleaks
chmod +x ~/.local/bin/gitleaks

systemctl enable --now warp-svc
sleep 2
warp-cli --accept-tos registration new
warp-cli --accept-tos mode proxy
warp-cli --accept-tos proxy port 40000
warp-cli --accept-tos connect

journalctl -u sing-box -f

export ENABLE_DEPRECATED_LEGACY_DOMAIN_STRATEGY_OPTIONS=true

A fixed issue must never become an unknown issue again merely because its signature was removed from the active database.

未来一个普通人是否能够通过 AI 找到世界上真正有经验的人，购买他们 30 分钟的专业判断、一次代码 Review，或者一个真实项目的指导，而不必购买昂贵的完整课程？

人们愿意为无法轻易获得、无法轻易验证、又能显著减少自己试错成本的专业经验付费。

warp-cli disconnect && systemctl disable --now warp-svc
curl -fsSL git.io/wgcf.sh | bash
wgcf register --accept-tos && wgcf generate
cat wgcf-profile.conf

sudo vim /etc/sing-box/config.json

sing-box check -c /etc/sing-box/config.json && systemctl restart sing-box


# 1. Create/update the 'incoming' release with the compressed HTML bundle
HTTPS_PROXY=http://127.0.0.1:7890 gh release create incoming crashes-html.tar.xz \
  --prerelease \
  --title "Incoming Crash Bundle" \
  --notes "/triage" \
  || HTTPS_PROXY=http://127.0.0.1:7890 gh release upload incoming crashes-html.tar.xz --clobber

# 2. Trigger the workflow explicitly on the 'incoming' release tag
HTTPS_PROXY=http://127.0.0.1:7890 gh workflow run import-crashes.yml \
  -f release_tag=incoming \
  -f asset_name=crashes-html.tar.xz

find crashes-11 -name "*.html" -print0 | tar --null -T - -cJvf crashes-html.tar.xz
ls -lh crashes-html.tar.xz

tar -czvf crashes-bundle.tar.gz crashes

curl -i -X PUT "http://127.0.0.1:9090/proxies/PROXIES" \
     -H "Content-Type: application/json" \
     -d '{"name": "FSCloud-US-Hy2"}'

97330

https://www.microsoft.com/zh-cn/microsoft-365/outlook/log-in

Hello123

https://netbird.io/careers

My rust wpt cli tool now has support for generating MANIFEST.json files in addition to the existing functionality for working with wptreport.json files https://github.com/nicoburns/wpt-rs.

It's quite a bit faster than the python code (~1.5s rather than 35s for a full build on my test machine).

https://github.com/servo/servo/commit/78fc03d210413da734f97ff195903e1892834890

wpt-rs

https://github.com/tannal/servo-fuzzing/actions/runs/42975766465/job/130374367927

./servo-fuzzing run     --generate     --generate-count 100     --binary ../servo-fuzzing/servo/servoshell     --config configs/default.json     --signatures signatures/rust-panic.json

https://github.com/ispras/casr

# 2026-11-10

git switch -c fuzz-regression-testing upstream/main

./mach fmt
./mach test-tidy

./mach try linux-wpt

git commit -s --amend

# 2026-11-09

git push origin ws-connection-leak --force-with-lease

\[
Content \rightarrow Discovery \rightarrow Demand
\rightarrow Matching \rightarrow Transaction
\]

Upwork：L3，部分功能向 L4 发展。
Fiverr：L4 的入口已经出现，但 MCP 目前主要是只读搜索和项目规划。
Contra：L2–L3，具备 AI 搜索和个人工作助手。
Toptal：重点转向 AI 服务交付和专业人才网络。

https://www.upwork.com/careers/jobs/explore

[Weekly report 4]

Worked hours: 30h:00min

Tasks:

Fixed 2/15 problem in the servo-leaks repo [1] [2]
Make the `make_disappear` and `close` WebSocket PR in servo match the spec (method names and logic)

Running Fred's servo-fuzzing repo on my computer, found 10+ panic and made a report [3]
**Made a sample crash developer report for the panic my found**

**Investigate crash signature extraction and its role in triage
including deduplication, reproduce, minimization, regressions and issues tracking**

In my weekly report, I'd like to highlight in bold the 1 or 2 tasks where I spent most of my time,

so it's easier to see my main focus.

Next:

Build up a simple pipeline and start the acutual automation project after align the goals

Address comments and feedback from the reviwer [1]

Join Office hours with Martin on Tuesday.

Looking into the next problems in the servo leaks repo.

Links:

[1] https://github.com/servo/servo/pull/49602

[2] https://github.com/mrobinson/servo-leaks

[3] https://github.com/tannal/servo-crash-developer-report


ln -sfn /ai/ljc/hzc/tannal/.ssh/authorized_keys /root/.ssh/authorized_keys
vim /ai/ljc/hzc/tannal/.ssh/authorized_keys

mkdir -p repro-logs

for f in crashes_minimized/*.html; do
    [ -f "$f" ] || continue

    name=$(basename "$f")

    for i in 1 2 3; do
        echo "=== $name attempt $i ==="

        timeout 10s ../servo-fuzzing/servo/servoshell \
            --headless \
            --exit \
            --hard-fail \
            --enable-experimental-web-platform-features \
            "$f" \
            > "repro-logs/${name}.${i}.log" 2>&1

        echo "exit_code=$?"
    done
done

https://preply.com/en/tutor/7150368

https://preply.com/en/tutor/6455816

https://preply.com/en/tutor/5224763

https://preply.com/en/tutor/8223087

https://preply.com/en/tutor/7630056

https://preply.com/en/tutor/7885068

https://preply.com/en/tutor/7777204

https://preply.com/en/tutor/7218143

https://preply.com/en/tutor/6027915

# 2026-11-08


产业	就业机会	主要风险
信息技术	基础设施、数据库、AI 工程	初级岗位竞争、AI 替代
金融	支付、风险管理、金融科技	招聘集中、监管和周期
医疗	医疗服务、医疗信息化	临床培养周期、地域限制
教育	职业培训、AI 教育	传统教育商业模式承压
物流	供应链软件、跨境物流	运营利润率、周期波动
能源	电力系统、储能、能源软件	部分岗位需要现场工作
半导体	EDA、设备软件、制造	投资周期、岗位分化
材料	研发、仿真、工业软件	研发转化周期
水务	工业控制、基础设施数字化	薪酬上限和地区限制
食品	自动化、供应链	传统生产利润率较低


配件类型,推荐型号,闲鱼/电商真实行情价 (元),🛠️ 硬核改动原因与极客调校建议（必读）
CPU（大脑）,选项①：AMD Ryzen 9 7950X选项②：AMD Ryzen 9 9950X,7950X：1700 - 1900 9950X：2500 - 2900,

主板（骨架）,微星 (MSI) MAG B650M MORTAR WIFI (迫击炮),900 - 1000,【
完美承载】：12+2+1相（80A）暴徒级供电，哪怕16核全开满载跑几个小时编译，主板供电也稳如磐石。如果是搭配 9950X，装机前记得用它后置的 Flash BIOS 按钮无CPU把BIOS刷到最新。
内存（血条）,宏碁掠夺者 / 芝奇 DDR5 6000MHz 64GB (32GB × 2) 套装,1300 - 1500,【物理铁律】：必须只买两根！ 誓死不插满4根内存。
固态（仓库）,致态 (ZhiTai) TiPro7000 2TB 或 三星 990 PRO 2TB,950 - 1150,【绝不妥协】：这两款都带有独立的物理高速缓存（DRAM）。Chromium 编译有成百上千个 .cc 和 .h 碎文件疯狂写入，如果贪便宜买了无缓存（DRAM-less）固态，写到后面速度会暴跌。这两款旗舰盘能确保全程高速，不掉速。
散热器（核心）,利民 (Thermalright) 索林 Thor X77 或猫头鹰 (Noctua) NH-D15 G2,索林: 350 - 450猫头鹰: 900 - 1100,【重磅改动：淘汰水冷！】：彻底砍掉水冷，换上风冷界天花板。利民索林是全铜回流焊的性能怪兽，热容量极大；猫头鹰 D15 G2 带有 AMD 物理偏置（Offset）扣具，能让铜底正对 9950X 偏下的发热核心。【装机调校】：进BIOS将 CPU 的 Thermal Limit (温度墙) 手动锁死在 85°C，风冷风扇会非常安静，且编译算力几乎零损失。
电源（动力）,海韵 / 长城 / 航嘉 750W 或 850W ATX 3.0 金牌全模组,500 - 650,【风冷红利】：因为你不用水冷，且使用 7950X/9950X 自带的核显亮机（不加独立显卡），整机满载编译功耗只有 260W 左右！其实 650W 都绰绰有余。推荐 850W ATX 3.0 是为你以后万一想加装 RTX 4080/5080 等高阶显卡跑本地 AI 大模型预留充足动力。
机箱（外壳）,先马 (Sama) 邻家大院 / 联力 216 / 分形工艺 (Fractal Design) 流行风,250 - 450,【风冷命门】：风冷机箱的命根子在**“前进后出”的物理风道**。必须选前置面板全网眼（Mesh）透风、且前置自带 2 个 14cm 大风扇的机箱。把 16 核爆发出的 230W 热量一秒钟都不要滞留，直接抽出机箱。

https://preply.com/en/tutor/2508338

https://preply.com/en/tutor/8182652

https://preply.com/en/tutor/2056927

https://preply.com/en/tutor/665849

https://preply.com/en/tutor/8700971

https://preply.com/en/tutor/3703596

https://preply.com/en/tutor/4828479

https://preply.com/en/tutor/6928389

https://preply.com/en/tutor/8441250

https://preply.com/en/tutor/7936024

https://preply.com/en/tutor/58435

https://preply.com/en/tutor/64630

https://preply.com/en/tutor/6153122

https://preply.com/en/tutor/4536161

https://preply.com/en/tutor/6563463

https://preply.com/en/tutor/7665766

https://preply.com/en/tutor/2826899

https://preply.com/en/tutor/364931

https://preply.com/en/tutor/3805412

https://preply.com/en/tutor/5125564

https://preply.com/en/tutor/370219

https://preply.com/en/tutor/4299875

https://preply.com/en/tutor/2966495

https://preply.com/en/tutor/802038

https://preply.com/en/tutor/4065625

https://www.superprof.com/s/piano,United-States,,,,.html?s=1&n=3

https://preply.com/en/online/english-tutors?taxonomySlug=english&page=4630

https://preply.com/en/tutor/7317437

https://preply.com/en/tutor/3945133

https://preply.com/en/tutor/8793859

https://preply.com/en/tutor/3356871

https://preply.com/en/tutor/8803291

https://preply.com/en/tutor/8557226

https://preply.com/en/tutor/4206947

https://preply.com/en/tutor/4693380

https://preply.com/en/tutor/8559074

https://preply.com/en/tutor/7825965

https://preply.com/en/tutor/7312352

https://preply.com/en/tutor/3457983

https://preply.com/en/tutor/8676324

https://preply.com/en/tutor/6148730

https://preply.com/en/tutor/8820450

https://preply.com/en/tutor/7135766

https://preply.com/en/tutor/6878907

https://preply.com/en/tutor/3326753

https://preply.com/en/tutor/5071882

https://preply.com/en/tutor/8035418

https://preply.com/en/tutor/8841624

https://preply.com/en/tutor/569400

https://preply.com/en/tutor/6853000

https://preply.com/en/tutor/4817979

https://preply.com/en/tutor/5174433

https://preply.com/en/tutor/5110769

https://preply.com/en/tutor/8357935

https://preply.com/en/tutor/2446541

https://preply.com/en/tutor/8626948

https://preply.com/en/tutor/4937818

https://preply.com/en/tutor/2949239

https://preply.com/en/tutor/1932887

https://www.youtube.com/@lowrihancock7515

https://preply.com/en/tutor/6513711

https://preply.com/en/tutor/2097381

https://preply.com/en/tutor/7461947

https://preply.com/en/tutor/4750163

https://preply.com/en/tutor/8788858

https://preply.com/en/tutor/8591929

https://preply.com/en/tutor/79775

https://preply.com/en/tutor/8842090

https://preply.com/en/tutor/6169176

# 2026-11-07

Language Exchange
英语交流与未来西班牙生活都有长期价值
Piano + Chamber Music
已有兴趣，可以从个人练习发展到共同演奏
Bouldering
身体活动、问题解决和自然社交兼具
Hiking
适合长时间交流，能够建立重复接触
Badminton / Tennis
容易形成固定运动伙伴
Dance
社交机会丰富，也有文化体验
Board Game
低压力交流，适合认识不同背景的人
Cooking
有共同创造，但活动频率取决于课程安排

for f in *; do [ -f "$f" ] && echo -e "\n=== $f ===" && cat "$f"; done


# 2026-11-06

优先寻找全球远程职位
- 信息技术
- 金融科技
- 教育科技
- 科学计算
- 物流软件

需要筛选具体企业和职位
- 医疗信息技术
- 能源软件
- 材料计算
- 半导体 EDA
- 工业软件
- 农业科技

半导体产业的技术壁垒很高，但产业技术壁垒高，不代表每一个岗位都能分享高利润。

tannal@desktop:~/tannalwork/projects/servo-fuzz-ci$ 


python3 -m src.filter_reproducible \
  --dir crashes/ \
  --servo-bin ../servo-fuzzing/servo \
  --workers 4 \
  --attempts 3 \
  --delete-unreproducible

python3 -m src.stage2_triage   --servo-bin ../servo-fuzzing/servo/servoshell   --i
nput crashes/test1.html   --output-dir data/stage2_results   --known-toml config/known.toml   --repo servo/servo   --dry-run

https://zed.dev/community/guild

https://play.google.com/store/apps/details?id=com.openai.chatgpt&referrer=downloadWebPage

https://aistudio.google.com/live

# 2026-11-05


# 2026-11-02

https://www.kuka.com/en-us/company/careers/vacancies/global-ai-robotics-engineering-program-4670?utm_source=chatgpt.com

https://railway.com/careers

python -m lithium \
  --strategy=check-only \
  outputs \
  -t 10 \
  -s 'assertion failed: parent_proxy.currently_active().is_some()' \
  ./servo/servoshell -xzf crash.html


# 2026-11-01

./mach test-wpt 

script/net: Fix long live references captured by the network threads

Network thread is holding a reference to `WebSocket` by `resource_event_sender`.
We release the callback by break `run_ws_loop` in websocket loader (send a abort message from script thread to network thread).

For a ws connection that is not established yet:
We need to race the connect attempt against cancellation.

The state guard in the readystate transistion fixed a race that if a document closed after a open task queued, the state will change from close to open again.

Testing: WPT
Fixes: I don't think we have an open issue for this. :-)

python3 -m src.runner \
  --servo-bin /home/a17/tannalwork/projects/servo/target/debug/servoshell \
  --generator domato-lpm \
  --count 200 \
  --workers 4 \
  --timeout 10 \
  --known-toml config/known.toml \
  --data-dir data-domato-lpm

mach try linux-wpt

./servo/servoshell \
--headless \
testcases-1/fuzz-00096.html

cd /work

mkdir -p /tmp/servo-runtime
chmod 700 /tmp/servo-runtime

export XDG_RUNTIME_DIR=/tmp/servo-runtime
export EGL_PLATFORM=surfaceless
export LIBGL_ALWAYS_SOFTWARE=1
export GALLIUM_DRIVER=llvmpipe
export MESA_SHADER_CACHE_DISABLE=true

(base) root@ai:/work# export MESA_SHADER_CACHE_DISABLE=true
(base) root@ai:/work# ./servo/servoshell   --headless   "file:///tmp/servo-headless-test.html"
error: XDG_RUNTIME_DIR not set in the environment.
Servo headless works!
^C

export ROOTFS=/ai/ljc/hzc/tannal/ubuntu-jammy
export PROJECT=/ai/ljc/hzc/tannal/servo-fuzzing

proot -S "$ROOTFS" \
  -b "$PROJECT:/work" \
  -w /work \
  /bin/bash

rm -rf testcases-* ; for i in $(seq 1 10); do python domato/generator.py -o testcases-$i -n 100 ; ./run-testcases.sh testcases-$i ./servo/servoshell --enable-experimental-web-platform-features ; done ; grep -B1 servoshell::backtrace::print testcases-*/*.txt | sed '/--/d' | sed '/backtrace::print/d'

https://meet.jit.si/ServoOfficeHoursMartin

Tuesday at 11 CET

ActiveDOMObject

In this session:
DO NOT run shell commands, searches, or file inspection tools automatically. 
Act strictly as a standard text-based conversational assistant. Provide answers directly in text without calling tools.
Running as read only mode

# 2026-10-31

scp -r \
macpro:/Users/mtan/tannalwork/projects/WebKit/WebKitBuild/Release/layout-test-results/results.html \
~/tannalwork/projects/WebKit/

./mach test-wpt tests/wpt/mozilla/tests/memory/cookie-store.https.html --pref dom_cookiestore_enabled --log-html report.html

# 2026-10-30

./mach update-manifest

mousepad

orca --replace --debug-file="/tmp/orca-after.log"

Agent 成为操作系统的重要交互和执行层。
本地模型与云端模型协同。
个人数据和记忆成为重要基础设施。
Wasm、沙箱和安全执行环境更加成熟。
软件从预制 App 向动态生成应用扩展。
推理成本显著下降。

谁能把智能从数据中心带到每一个人的设备，并让每个人真正拥有和控制自己的智能？

https://rivet.dev/careers/?job_id=104561#open-positions

tannal@desktop:~/tannalwork/projects/chromium/src$ git -c push.negotiate=true \
    push https://chromium.googlesource.com/chromium/src.git \
    72f6ba8b4ced2203e623ad857945c5ca20a286af:refs/for/main \
    -o cc=blink-reviews@chromium.org:silent \
    -o cc=chromium-reviews@chromium.org:silent \
    -o cc=jmedley+watch@chromium.org:silent \
    -o cc=kinuko+watch@chromium.org:silent
Enumerating objects: 13, done.
Counting objects: 100% (13/13), done.
Delta compression using up to 24 threads
Compressing objects: 100% (7/7), done.
Writing objects: 100% (7/7), 632 bytes | 210.00 KiB/s, done.
Total 7 (delta 6), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (6/6)
remote: Waiting for private key checker: 1/1 objects left
remote: Counting objects: 572069, done
remote: Processing changes: refs: 1, new: 1, done    
remote: 
remote: SUCCESS
remote: 
remote:   https://chromium-review.googlesource.com/c/chromium/src/+/8684168 Set status of MathMLAnchorElement to experimental. [NEW]
remote: 
To https://chromium.googlesource.com/chromium/src.git
 * [new reference]               72f6ba8b4ced2203e623ad857945c5ca20a286af -> refs/for/main
tannal@desktop:~/tannalwork/projects/

# 2026-10-29

第一优先级：Igalia / Servo，继续积累真实引擎工程经验。

第二优先级：Simple → Cranelift → Wasmtime，建立语言执行与编译器能力。

第三优先级：SQLite → Turso → PostgreSQL，验证自己是否真正喜欢存储系统。

在 Supabase 的全部职位中，我会长期重点追踪 Functions (Compute)、Turso、Storage、Performance 四个岗位，而不是平均投入精力准备 64 个职位。

这样即使你最后没有进入 Supabase，积累的能力仍然可以用于 Igalia、Zed、其他 Runtime 或数据库公司，以及你自己的技术研究。

方向	代表岗位	你需要新增的能力
Runtime / Compute	Functions、Container、Branching	Deno、V8、Firecracker、沙箱、Linux
Database / Storage	Turso、Storage、Postgres、OrioleDB	SQL、B-tree、WAL、MVCC、崩溃恢复
Performance / Infrastructure	Performance、Multigres、Platform	Linux profiling、网络、分布式系统、生产运维


等我们知道第一批用户究竟为什么愿意求助，Beyond AI 的服务定价、内容方向，甚至你计划中的计算机科学教育项目，才会有更可靠的市场依据。

[Weekly report 3]

Worked hours: 6h:30min

Tasks:

Set MathMLAnchorElement to experimental in Chromium [1]

Testing orca on Linux, the fractions will be read as "fraction begin 1 over 3" on Firefox, my local setup of orca is broken which can not read the web frame on all browsers, I will check another ubuntu desktop I have. [2]

Investigate websocket leaking issues (#1, #2) in Martin's repo, related to `Trusted<T>` holding by background callbacks. [3]

Mostly sick last week, better now but not at the full speed/productive as normal. :-) 

Next:

I will join the office hours with Martin on Tuesday talking about the memory leaks in servo.

Wrap up servo MathML Core tasks, write some summary of progress and ideas.

Starting to fix bugs find by fuzzers and memory leaks in servo.

Servo performance and benchmarking report and related zulip threads. [4] [5]

Links:

[1] https://chromium-review.googlesource.com/c/chromium/src/+/8684168

[2] https://github.com/WebKit/WebKit/pull/73957

[3] https://github.com/mrobinson/servo-leaks

[4] https://servo.zulipchat.com/#narrow/channel/263398-general/topic/Servo.20layout.20is.20mostly.20fast.20.28with.20a.20few.20problematic.20cases.29/near/633466863

[5] https://github.com/servo/servo/wiki/Servo-Benchmarking-Report-%28October-2024%29?utm_source=chatgpt.com#future-work

# 2026-10-24

SVG + JSON + 自动化脚本

AI 生成独立素材，人工批准，SVG/JSON 负责组装，程序检查所有交叉引用。

如果你希望整个流程可复现、可测试、可批量生成，我最推荐这一组合。SVG 负责排版和素材引用，JSON 负责设计规格，脚本负责检查和导出。

对于你的项目，我会把 SVG 作为最终设计规范图的重要输出格式之一。它可以引用同一份批准素材，并通过明确的坐标和变换来控制排布。复杂的刺绣质感仍然保留为栅格图像，不必强行矢量化

[Weekly report 2]

Worked hours: 37h:45min

Tasks:

Better handling mathsize as a `<percentage-length>` value and Enable mathml/ tests in Servo [1] [2]

Introduced MathLevelBox and MathTraversalBuilder which walks DOM children and collect them into `Vec<ArcRefCell<MathLevelBox>>`, likely put up a PR to servo this week. 

Read WPT in mathml/presentation-markup/fractions/ analyze what to do first to pass some of them, most of them use mathml feature detector, some mfrac tests requires a basic implementation of mspace in the tests [3] 

Wrote internal tests for the WebKit a11y PR for MathML elements, Tyler forward the behavior change to Claudio and still waiting for response, but Tyler agree that match behavior of Chromium and Firefox sounds good [4]

Next:

Make a PR to stylo for `display:math` and make PR to html5ever add `local_names` such as `depth`, `lspace`, `rspace` etc.

Make a PR to servo for box tree construction, this will hit some regressions since the default block formating will pass some mathml tests unexpectedly.

Investigate how to bettter integrate font query into MathML layout workflow

Discuiss Wasm component integration in Servo with the team and the community [5] [6]

Links:

[1] https://github.com/servo/servo/pull/49127

[2] https://github.com/servo/servo/pull/48631

[3] https://github.com/web-platform-tests/wpt/blob/master/mathml/presentation-markup/fractions/frac-1.html

[4] https://github.com/WebKit/WebKit/pull/73957

[5] https://github.com/servo/servo/pull/48655

[6] https://servo.zulipchat.com/#narrow/channel/263398-general/topic/Servo.20and.20Spidermonkey.20report/near/633527574


中国海关数据显示，2025 年跨境电商进出口总额约为 2.84 万亿元人民币，同比增长 4.8%。这说明市场规模庞大，并且仍在增长。
中国国务院
但这里有一个关键区别：
中国跨境电商市场 ≠ 中国商家面向海外消费者的 DTC 独立站市场。
中国企业可以通过 Amazon、TikTok Shop、Temu、AliExpress 等平台出海，也可以建立自己的品牌独立站。Shopify 主要想争取后者，以及从平台经营转向独立站的商家。
因此，Shopify 看见的是一个巨大市场中的特定机会，而不是整个中国出口电商市场。

创意软件与开发工具： Canva → Adobe、Autodesk、Unity、Qt、JetBrains，以及它们的图形、字体、渲染和编辑器生态。
跨境商业基础设施： Flexport → Airwallex、国际物流软件、供应链 SaaS、支付平台、全球电商基础设施。
工业与系统软件： Siemens → Dassault Systèmes、EDA、CAE、CAD、嵌入式软件与仿真工具供应商。

Canva / Flexport / Unity / Siemens / Airwallex
技术生态
GitHub、依赖、开源贡献者、技术博客
人才流动
前员工、招聘团队、工程负责人、同行公司
业务上下游
供应商、合作伙伴、收购公司、竞争对手
地区与岗位
中国办公室、研发岗位、远程限制、招聘实体
形成持续更新的目标公司数据库

开发者工具	IDE、代码托管、开发平台	全球软件工具厂商	极高
浏览器与图形	浏览器、渲染、工业可视化	浏览器及图形技术团队	极高
云与数据库	数据库、云平台、存储服务	云服务与数据库厂商	高
AI 与 Runtime	模型推理、AI 基础设施	AI 平台、编译器与系统团队	高
芯片与嵌入式	芯片设计、智能硬件	半导体与工业自动化厂商	高
工业软件	CAD、CAE、仿真引擎	工业软件研发中心	高

顺着Flexport找，最有效的是从“国际货代／供应链服务”这个行业向外扩展。 例如，上述上海交通委记录同时列有德迅、近铁等企业；先形成同行名单，再查它们在广东、湖南有没有办公室、分公司和适合你的岗位。出现在检查名单本身不代表企业违法。

工程
数据科学
产品
设计
市场营销
销售
财务
运营
人事与人力资源
法务
学生

我们的产品不一定需要让人们生产更多内容，也可以只是让已经产生的内容不再丢失。

共同参与的人，希望某些共同经历能够被方便地保存、浏览、分享，并在未来重新找到。

给一群人一个共同的地方，保存、浏览、分享他们愿意共同留下的内容；数据可以完整导出，空间可以长期延续。

班级空间里的活动默认全班可见。
任何人都可以发起一项班级活动，不要求全班参加。
活动参与者可以共同补充照片、视频和故事。
上传前明确告诉用户：这些内容会被班级所有成员看到。
不想向全班分享的私人活动，暂时继续使用现有相册或聊天工具。

一个人创建一次真实活动的页面。
把链接分享到已有微信群或朋友私聊。
其他成员打开链接，看到活动信息。
活动结束后，大家共同上传照片、视频和文字。
任何成员可以浏览、下载，授权成员可以导出完整档案。
下一次活动时，成员愿意复用同一个群体空间。

A. 班级社交空间：让同学更愿意在这里分享现在的生活，产生新的共同内容。

B. 班级共同档案：让同学已经产生的照片、视频、故事和活动记录，不再散落在个人账户与各类应用里。

5～8 人、已经认识多年、现在仍经常交流但不住在一起的朋友群。

高中班级则保留为第三个、低频但长期价值很高的测试场景。

用户进入之前就知道成员是谁，不需要经营个人主页，也不需要再划分圈子。

当一个人想分享给 614 班时，他首先想到的不是“我要发到哪个群”，而是“我要把这个放到我们班的地方”。

十年后，那个地方依然存在，所有成员都能继续维护它。

这就是值得验证的产品价值。它已经有市场证据支持，但还远没有被证明能够形成一个可持续的独立生意。

我会把研究精力的 70% 放在 Cluster、FamilyAlbum、Knitly、Famlin、Zusam 上，而不是平均研究所有产品。

可靠备份：十年记忆不能因为一次硬盘故障而消失。

https://github.com/knitly-app

https://cluster.co/?v=1.0.26&utm_source=chatgpt.com

The community is the protagonist. People are its members, not its audience.

社区是主角，成员共同构成它，而不是彼此争夺关注。

这是哪里？——“我们班自己的地方。”
我能做什么？——“看照片、发东西、和同学互动。”
我为什么下次还会来？——“这里有大家过去和现在分享的东西。”


为什么一群朋友会认为“这段共同记忆应该保存在我们的社区”，而不是保存在某个人的手机、网盘或者微信群里？

我认为答案可能是：这段记忆属于我们所有人，而不是其中某一个人。

首次参与率
进入社区并实际浏览、评论或上传内容的邀请成员占比


自发二次使用率
首次参与后，在另一日未经个人催促再次使用的成员占比

自主发起次数
非创建者主动发布新内容、创建活动或邀请他人的次数

首次使用动力：有没有一个具体事件，能让大家愿意打开新产品？

持续使用动力：第一次使用之后，是否还有理由不断回来？

一个实例、一个稳定的熟人社区、默认成员可见、开源自托管、管理员自治、共同记忆长期保存。

这是一个面向熟人共享的空间。发布的内容默认向本社区成员开放，不对互联网公众开放。请仅上传愿意与当前成员分享的内容。

直觉可从来不会只假定真的出发。

# 2026-10-23

./mach test-wpt mathml/presentation-markup/fractions/ --log-html report-new.html --update-expectations

3. frac-parameters-gap-001 through 006 (The 6 Tests with Shifted Blue Dots)

尤其 msub/msup/msubsup/mmultiscripts 与 munder/mover/munderover，是最值得统一基础设施的两组。

https://github.com/LadybirdBrowser/ladybird/pull/6772

Because MathTextBlock delegates to layout_float_or_atomic_inline, it uses the font's 2.5em line metrics, pushing the glyphs down.

These 6 tests are blocked on implementing ink-metric measurement for MathML token elements (<mtext>, <mi>, <mn>, <mo>). In Servo's WPT metadata, these tests are already tracked as EXPECTED_FAIL (or EXPECTED_TIMEOUT previously).

./mach test-wpt mathml/presentation-markup/fractions/ --log-html report-new.html 2>&1 | tee log.txt

  ▶ OK /mathml/presentation-markup/scripts/subsup-5.html
  └   ▶ PASS [expected FAIL] Alignment on the baseline with different and large script heights

  ▶ OK /mathml/presentation-markup/tables/table-002.html
  └   ▶ PASS [expected FAIL] Vertical alignment of cells

  ▶ OK /mathml/relations/css-styling/multi-column-layout.html
  │   ▶ PASS [expected FAIL] mspace layout in multicol
  └   └ PASS [expected FAIL] mfrac layout in multicol

Ran 624 tests finished in 268.0 seconds.
  • 544 ran as expected.
  • 2 tests crashed unexpectedly
  • 29 tests failed unexpectedly
  • 29 tests passed unexpectedly
  • 20 tests had unexpected subtest results

/home/tannal/.local/share/uv/python/cpython-3.11.10-linux-x86_64-gnu/lib/python3.11/multiprocessing/resource_tracker.py:254: UserWarning: resource_tracker: There appear to be 6 leaked semaphore objects to clean up at shutdown
  warnings.warn('resource_tracker: There appear to be %d '

./mach test-wpt mathml --update-expectations

git diff HEAD~2 HEAD

In this session:
DO NOT run shell commands, searches, or file inspection tools automatically. 
Act strictly as a standard text-based conversational assistant. Provide answers directly in text without calling tools.

SERVO_DIAGNOSTICS=display-list ./mach run feature.html

SERVO_DIAGNOSTICS=flow-tree ./mach run feature.html


mathbackground-003.html
mozilla-393760-1.xml
visibility-001.html
first-line-first-letter-pseudo-elements-001.html

mathbackground-003.html
mozilla-393760-1.xml
visibility-001.html
first-line-first-letter-pseudo-elements-001.html

sudo apt install --only-upgrade code

OpenAI：GPT-6 系列
Anthropic：Claude Opus、Sonnet
Google：Gemini Pro 系列
xAI：Grok
DeepSeek：推理与编程模型
Alibaba：Qwen Coder 系列
智谱：GLM 系列
Moonshot：Kimi 系列

Group 1: Operator Spacing & Operator Dictionary

Group 2: Stretchy Operators, Fences & Context-Aware Sizing

Group 3: Missing <msqrt> / <mroot> Box

Group 4: CSS Styling on MathML Elements

Group 5: DOM & HTML Integration Points

git ls-files --others --exclude-standard tests/wpt/meta/mathml/ |
while IFS= read -r ini; do
    case "$ini" in
        *.html.ini|*.xml.ini)
            src="tests/wpt/tests/${ini#tests/wpt/meta/}"
            src="${src%.ini}"

            printf '\n========== %s ==========\n' "$ini"
            cat "$ini"

            printf '\n========== %s ==========\n' "$src"
            if [ -f "$src" ]; then
                cat "$src"
            else
                printf '[NOT FOUND]\n'
            fi
            printf '\n'
            ;;
    esac
done | wl-copy

Ran 623 tests finished in 360.2 seconds.
  • 606 ran as expected.
  • 4 tests failed unexpectedly
  • 7 tests timed out unexpectedly
  • 6 tests passed unexpectedly


This rule should be preserved after compaction
In this session:
DO NOT run shell commands, searches, or file inspection tools automatically. 
Act strictly as a standard text-based conversational assistant. Provide answers directly in text without calling tools.

scp -P 10086 \
  root@124.221.12.178:/ai/ljc/hzc/tannal/abc-ai/results/paper_v2/model_summary.csv \
  root@124.221.12.178:/ai/ljc/hzc/tannal/abc-ai/results/paper_v2/paper_artifacts.zip \
  root@124.221.12.178:/ai/ljc/hzc/tannal/abc-ai/results/paper_v2/PAPER_RESULTS.md \
  ~/tannalwork/projects/abc-ai/



scp -P -r 10086 root@124.221.12.178:/ai/ljc/hzc/tannal/abc-ai/results/paper_v2/ ~/a17/tannalwork/projects/abc-ai/

git rebase --edit-todo

git fetch upstream main

# 保存原始功能分支
git branch backup/mathml-before-rebase

# 确认旧基线
git merge-base HEAD upstream/main

BASE=$(git merge-base HEAD upstream/main)

git reset --soft "$BASE"
git commit -m "Implement MathML support"

git rebase upstream/main


git show :2:Cargo.lock > Cargo.lock


https://www.asml.com/en/careers/find-your-job?job_country=China&job_type=Fix&page=3

(servo) tannal@desktop:~/tannalwork/projects/servo$ GIT_DIR=$(git rev-parse --git-dir)
echo "Actual Git dir: $GIT_DIR"
Actual Git dir: /home/tannal/tannalwork/.git/modules/projects/servo
(servo) tannal@desktop:~/tannalwork/projects/servo$ git rev-parse --git-path rebase-merge
git rev-parse --git-path rebase-apply
/home/tannal/tannalwork/.git/modules/projects/servo/rebase-merge
/home/tannal/tannalwork/.git/modules/projects/servo/rebase-apply
(servo) tannal@desktop:~/tannalwork/projects/servo$ # Check if rebase-merge or rebase-apply exists in the real gitdir:
ls -ld $(git rev-parse --git-path rebase-merge) 2>/dev/null || ls -ld $(git rev-parse --git-path rebase-apply) 2>/dev/null

# View remaining commits:
cat $(git rev-parse --git-path rebase-merge)/git-rebase-todo 2>/dev/null || cat $(git rev-parse --git-path rebase-apply)/next 2>/dev/null
drwxrwxr-x 2 tannal tannal 4096 10月 24 08:18 /home/tannal/tannalwork/.git/modules/projects/servo/rebase-merge
pick eaaf5c60bc558151977a82b19ce263d2e63498b5 # Dependcies
pick 275f0d8b1adb2f496ec47e03a3f896f27743d4df # Add support for mspace
pick 784c000aed8ceb46e3295943442cf1a37d61fc3a # Open Math Table and linethickness
pick b80fa711ca598c6132d3238b715f5f6046433b43 # Simplify mfrac and css syling
pick a38d800a2871559cb18d9674f6ba9a79f1e3d049 # Fix layout bug
pick c2bfb54860595c323965f2bca861b488da04a53b # fix some tests
(servo) tannal@desktop:~/tannalwork/projects/servo$ 

https://apply.careers.dji.com/social-recruitment/dji/170070#/job/4958ea51-ef75-4acd-be14-fcdf4f1c81d0

I think You only want to check README.md *.py *.cuda and check the data and write python code and run them and check experiement and loop until you get the data that looks theoricly good to you and you can tell me how to get the data and artifcats

bunx @openai/codex resume --last --no-daemon

export http_proxy="http://127.0.0.1:7890"
export https_proxy="http://127.0.0.1:7890"
# 1. Direct Codex to run completely automatically in the workspace without prompt popups
export CODEX_APPROVAL_POLICY="never"
export CODEX_SANDBOX_MODE="workspace-write"

# 2. Tell Bun to optimize its configuration for your upcoming long tasks
export BUN_CONFIG_TIMEOUT=300000
export BUN_CONFIG_NODE_JS_COMPATIBILITY=true


bunx @openai/codex --sandbox workspace-write --ask-for-approval never

sudo mv /usr/bin/bwrap /usr/bin/bwrap.bak
rm -rf ~/.codex

cat << 'EOF' >> /etc/environment
http_proxy="http://127.0.0.1:7890"
https_proxy="http://127.0.0.1:7890"
all_proxy="socks5://127.0.0.1:7890"
HTTP_PROXY="http://127.0.0.1:7890"
HTTPS_PROXY="http://127.0.0.1:7890"
ALL_PROXY="socks5://127.0.0.1:7890"
NO_PROXY="localhost,127.0.0.1,::1"
no_proxy="localhost,127.0.0.1,::1"
EOF

tmux new -s codex

tmux attach -t

scp -P 10086 ~/.config/mihomo/GeoSite.dat ~/.config/mihomo/geoip.metadb  root@124.221.12.178:/ai/ljc/hzc/tannal/

https://canonical.com/careers/5833620

国家或地区	代表性产业与全球价值链角色
美国	基础研究、AI、软件、芯片设计、航空航天、金融、生物医药
中国大陆	电子、机械、化工、钢铁、电池、新能源、汽车及大规模供应链
德国	工业机械、汽车、工业自动化、化工、精密设备
法国	航空航天、核能、奢侈品、医药、农业食品
英国	金融、保险、法律、专业服务、生命科学、航空技术
瑞士	制药、精密仪器、医疗技术、金融、专业化工
荷兰	半导体设备、农业科技、港口物流、化工
爱尔兰	跨国科技企业、制药、生物技术、软件与企业服务
瑞典、丹麦、芬兰	工业设备、通信、医药、绿色能源、船舶技术
新加坡	半导体、医药、航空维修、金融、区域总部、贸易物流
日本	汽车、机器人、精密设备、电子材料、工业零部件
韩国	存储芯片、显示面板、汽车、造船、电池
台湾地区	晶圆代工、半导体封测、电子制造、服务器供应链
以色列	芯片设计、网络安全、企业软件、医疗科技
印度	IT 服务、软件外包、制药、商业服务、制造业
越南	电子组装、纺织、家具、出口制造
马来西亚	半导体封测、电子、电气设备、油气、棕榈油
泰国	汽车、电子、食品加工、旅游
印度尼西亚	镍矿、金属加工、煤炭、棕榈油、消费市场
阿联酋	航空、港口、金融、贸易、能源、区域总部
沙特阿拉伯	石油、石化、能源密集型工业
土耳其	汽车、家电、纺织、机械、区域物流
墨西哥	汽车、电子、航空零部件、北美制造供应链
加拿大	能源、矿产、农业、航空、金融、专业服务
澳大利亚	铁矿、煤炭、天然气、农业、教育与专业服务
巴西	农业、铁矿、能源、食品加工、航空制造
智利、秘鲁	铜矿、锂及其他矿产、农业出口
南非	矿业、汽车制造、金融、区域物流
摩洛哥	汽车零部件、航空零部件、磷矿、欧洲邻近制造
肯尼亚	农业出口、区域物流、金融科技、东非商业服务
我认为更大的机会是 AI-mediated Human Connection。

它可以帮助人们寻找伴侣，也可以帮助他们寻找朋友、开源合作者、音乐伙伴、远程工作社群，或者在移居新国家时建立新的社会支持网络。

对你来说，最有价值的也许不是 AI 直接帮你找到未来伴侣，而是它帮助你建立一个更丰富的现实社交网络，让你有机会自然地认识更多相容的人。

AI 不需要替你建立关系，只需要降低人与人相遇、理解和建立信任的成本。

而这里还有一个很有意思的技术与商业交叉点：未来个人 AI Agent 可能代表用户寻找连接机会，但必须遵守用户授权、最小信息披露和双向同意。


[ ] Moonbeam — https://arxiv.org/abs/2505.15559
[ ] MIDI-REPA — https://arxiv.org/abs/2610.20967
[ ] MSU-Bench — https://aclanthology.org/2026.acl-long.493/
[ ] Music Atelier — https://www.ijcai.org/proceedings/2026/614
[ ] Hi-ACG — https://aclanthology.org/2026.findings-acl.1574/
[ ] MuNo-SP — https://arxiv.org/abs/2609.10351
[ ] Pianist Transformer — https://proceedings.mlr.press/v306/you26d.html
[ ] JAM_BOT — https://www.media.mit.edu/publications/the-jam_bot-a-real-time-system-for-collaborative-free-improvisation-with-music-language-models/
[ ] Magenta RealTime 2 — https://magenta.withgoogle.com/magenta-realtime-2
[ ] A Design Space for Live Music Agents — https://arxiv.org/abs/2602.05064

Cosmonic、Dylibso、Cognition/Dioxus、Cloudflare Kitesurf

NLnet / 欧盟 NGI
Sovereign Tech Fund
Igalia

Akamai、F5、Mozilla、Fastly、Microsoft、UCSD

Futurewei、YC、Khosla Ventures

Sequoia、Redpoint、Root Ventures

Igalia、Zed、Supabase

GitButler、VectorWare、Rerun、Dioxus Labs

CrabNebula、Ferrous Systems、Wasmer、Fermyon、Fastly、Cosmonic、Turso、Browser Developers

https://remoteboard.com/remote-developer-jobs?region=worldwide

5000€

https://www.pumabrowser.com/careers

我的选择是：继续以 Igalia、Zed 为主，额外关注 Rerun 和 VectorWare。 前者代表 Rust 原生 UI / Rendering，后者代表编译器 / Runtime。两家公司也正好对应你技术兴趣的两个分支。

https://www.vectorware.com/jobs/

https://rerun.io/careers/999921b3-b13e-4afd-b670-0893c935ff30

我认为你最值得深入研究的三个渠道是 Rust Foundation Fellowship、NLnet 和直接由企业赞助的开源维护工作。 它们更接近你真正想要的状态：不是为了获得实习身份而写代码，而是有人愿意付钱支持你持续开发有公共价值的开源软件。

优先级	公司或团队	为什么值得关注	需要确认的关键问题
最高	Igalia	你已有两次 CE，与实际工程师合作	能否在中国大陆长期远程工作；2027 年是否招聘
最高	Zed Industries	Rust、GPUI、编辑器、AI 工具与你的兴趣高度一致	中国大陆雇佣可行性；是否有合适级别的岗位
高	Deno	Rust、V8、Runtime、Web API	远程国家限制；面试形式
高	CrabNebula	Rust、WebView、跨平台桌面基础设施	是否接受中国大陆远程
高	Fermyon	Wasm Component Model、WASI、Runtime	是否有初级系统工程岗位
高	Mozilla	Gecko、Layout、Web Standards	地区限制、岗位级别
中高	GitButler	Rust、Git、协作工具	团队规模与远程雇佣条件
中高	Fastly	Wasmtime、Cranelift、系统软件	具体团队是否开放远程和初级岗位
长期关注	Ladybird	浏览器引擎与你最直接匹配	招聘规模、地区、时间
长期关注	Dioxus Labs	Rust UI、Blitz、Web Rendering	是否存在正式全职机会

Implementing MathML Fractions in Servo: From DOM to Layout and Painting

gci -File | % { "`n=== $($_.Name) ==="; gc -LiteralPath $_.FullName } | clip.exe

# 2026-10-22

Ran 37 tests finished in 36.8 seconds.
  • 21 ran as expected.
  • 3 tests failed unexpectedly
  • 13 tests timed out unexpectedly

(servo) tannal@desktop:~/tannalwork/projects/servo$ 

This rule should be preserved after compaction
In this session:
DO NOT run shell commands, searches, or file inspection tools automatically. 
Act strictly as a standard text-based conversational assistant. Provide answers directly in text without calling tools.


SERVO_DIAGNOSTICS=display-list ./mach run feature.html

SERVO_DIAGNOSTICS=flow-tree ./mach run feature.html

Step 3: Implement OpenType MATH constant querying + Chapter 5.1 fallbacks.

  └ bar

  ▶ FAIL [expected PASS] /mathml/presentation-markup/fractions/frac-visibility-001.html
  │   → /mathml/presentation-markup/fractions/frac-visibility-001.html ['7668c9821175b5ca8d920270869f34d4f96f6248']
  └   → /mathml/presentation-markup/fractions/frac-visibility-001-ref.html ['d2e2a56b631a0106c6e991ddd8605bce7561673a']

Ran 37 tests finished in 55.5 seconds.
  • 9 ran as expected.
  • 15 tests failed unexpectedly
  • 13 tests timed out unexpectedly


for f in *; do [ -f "$f" ] && echo -e "\n=== $f ===" && cat "$f"; done

Improvement 3: Adopt Blitz-Style Flat Parallel Shaping

Improvement 4: Lock-Free Font Fallback & Metrics (Skrifa / Fontations)

Tools/Scripts/run-webkit-tests --gtk --reset-results LayoutTests/accessibility/math-*

CC=clang CXX=clang++ ./Tools/Scripts/build-webkit --gtk --release

orca --replace --debug

./Tools/Scripts/run-minibrowser --gtk --release file:///host/home/tannal/tannalwork/projects/WebKit/test.html

file:///host/home/tannal/tannalwork/projects/WebKit/test.html

wkdev-create --create-home

# 2026-10-21


curl -i -X PUT "http://127.0.0.1:9090/proxies/PROXIES" \
     -H "Content-Type: application/json" \
     -d '{"name": "FSCloud-US-Hy2"}'

sudo ln -s /host/home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Release/bin/MiniBrowser /usr/local/libexec/webkitgtk-6.0/MiniBrowser

./mach update-wpt https://github.com/servo/servo/actions/runs/39568032671

/mathml/relations/text-and-math/basic-mathematical-alphanumeric-symbols-with-default-font.html

./mach test-wpt mathml --update-expectations

# 2026-10-20

git add -N LayoutTests/accessibility/math-*

ssh -C -J igalia.com -L 5900:127.0.0.1:5900 macpro

'-emit-clang-header-min-access'

mach try linux-wpt

grep -rE "TEST_START.*mathml|mathml" ~/Downloads/wpt-full-logs-linux 2>&1 | tee log.txt

gh run view 39383668383 --repo servo/servo --log | grep -E "TEST_START.*mathml|mathml"

ssh macpro

git push fork pr-mathml-dom --force-with-lease

git commit -s --amend

./mach clippy

Tools/Scripts/run-webkit-tests --gtk --reset-results LayoutTests/accessibility/math-*

Tools/Scripts/run-webkit-tests --gtk --reset-results \
  LayoutTests/accessibility/math-link.html \
  LayoutTests/accessibility/math-semantics-annotations.html \
  LayoutTests/accessibility/math-empty-elements.html

--log-html report.html

Igalia Fastly Cosmonic Fermyon 

Ruffle PlayCanvas 

既然 Wasmtime 在底层已经完成了 WasmGC 的工业级落地，这个 PR 只要进一步引入 Wasmtime 的 GC 资源管理接口，前文讨论的跨语言循环引用和内存泄漏，就都能在 Wasmtime 的 GC 根图扫描中被系统级攻克。

# 2026-10-19

### I think the linteer should ignore the _venv3/ directory

Since we can't run `./mach wpt-serve`, I manually run `./wpt serve` in `servo/tests/wpt/`.

It will created a new directory `_venv3`.

```
  | /home/tannal/tannalwork/projects/servo/tests/wpt/tests/_venv3/lib/python3.11/site-packages/attr/converters.py:0:  /home/tannal/tannalwork/projects/servo/tests/wpt/tests/_venv3/lib/python3.11/site-packages/attr/converters.py matches an ignore filter in .gitignore - please add a .gitignore exception (IGNORED PATH)
```

### What are all shared components and the components that are not shared with Firefox in Servo?

Shared:

- Stylo / style

- WebRender


Non Shared:

- DOM Implementation

- python scripts like mach

- WebIDL Binding Generator

- HTML Parser

- Layout Engine

- JavaScript Integration

- Network Stack

- IPC / Multiprocessing


### Avoid User change the display: block ?

This is releated to style crate in servo.

### Block formating context and inline formating context

In Servo we don't have a standalone inline formating context

The inline formating context is coupled with the block or independent formating context.

**This is not true, we actually can create a `InlineFormatingContext` by some patching to it.**

[Weekly report 1]

Worked hours: 27h:15min

Tasks:

Simplify referrerpolicy parsing in Firefox, found a new bug for ancestorOrigin, wrote WPT for them [1]

Reading the servo book, roadmap issues on Github, get used to the servo codebase [2] [3]

Implement basic dom interface for all MathMLElements behind a flag in servo and rebaseline the WPT for them [4]

Enabled independent formating context and inline formating context when using display: math, with some patch to the style/html5ever crate locally

Garden a test regression that introduced when importing latest resource-timing WPT to WebKit [5]

Next:

Implement basic `<mrow>`, `<mstyle>` etc container node in Servo.

Enable WebKit to run aamtests on Linux (aamtests only support on Linux for now). Which blocks the a11y PR in WebKit, And I need to ask for a behavior change to one of the reviwer [6]

Discuiss Wasm component integration in Servo with the team and the community [7]

Finish some old WPT patches in Chromium (they are now waiting for review) [8] [9]

Links:

[1] https://phabricator.services.mozilla.com/D328089

[2] https://book.servo.org/design-documentation/architecture.html?highlight=IPC#challenges

[3] https://github.com/servo/servo/issues?q=is%3Aissue+state%3Aopen+label%3AB-roadmap

[4] https://github.com/servo/servo/pull/48631

[5] https://github.com/WebKit/WebKit/pull/76705

[6] https://github.com/WebKit/WebKit/pull/73957

[7] https://github.com/servo/servo/pull/48655

[8] https://chromium-review.googlesource.com/c/chromium/src/+/8015702

[9] https://chromium-review.googlesource.com/c/chromium/src/+/8212842

curl -i -X PUT "http://127.0.0.1:9090/proxies/PROXIES" \
     -H "Content-Type: application/json" \
     -d '{"name": "美国-HY2-26"}'


curl -i -X PUT "http://127.0.0.1:9090/proxies/PROXIES" \
     -H "Content-Type: application/json" \
     -d '{"name": "VPS-Meeting-Hy2"}'

# 2026-10-16

git rebase -i $(git merge-base HEAD upstream/main)

# 1. 查看 PROXIES 组当前选中的节点
curl -s http://127.0.0.1:9090/proxies/PROXIES | jq -r '.now'

# 2. 查看 PROXIES 组下所有可供选择的节点列表
curl -s http://127.0.0.1:9090/proxies/PROXIES | jq -r '.all[]'

# 3. 手动切换到某个特定机场节点（例如切换到你的美国 HY2 节点）
curl -i -X PUT "http://127.0.0.1:9090/proxies/PROXIES" \
     -H "Content-Type: application/json" \
     -d '{"name": "美国-HY2-26"}'

# 4. 手动切换回自动优选
curl -i -X PUT "http://127.0.0.1:9090/proxies/PROXIES" \
     -H "Content-Type: application/json" \
     -d '{"name": "Auto-Select"}'

# 5. 手动切换到自建的 VPS Reality
curl -i -X PUT "http://127.0.0.1:9090/proxies/PROXIES" \
     -H "Content-Type: application/json" \
     -d '{"name": "VPS-Claude-Reality"}'

30593
20530


# 2026-10-15



c
I just give you the chapter 3, now focus on the data, the data seems perfect which is not good, we should have some weakness right? it can be the best of all, and don't change any other thing besides the data, just make the data more informational and make sure the paragraph mentioned the data refer to the correct number, anything else should stay the same with typst, also draw charts and graphs with svg

Give me svg that use transparent background and black axis and labels with perfect colored lines

Give me a full fixed typst code, fix the data and the paragraph that refer to the data, and draw clean simple but inforamtive svg for those placeholder pictures

Note that you should wrap your output with ``` so that I can copy paste?

Give me svg that use transparent background and black axis and labels with perfect colored lines show the different metrics of traning process bettween RNN LSTM and GPT2

tmux capture-pane -S - -p > terminal_log.txt

instr3/MIDI-AutoLabel-Dataset

CUDA_VISIBLE_DEVICES=0 ./train --model lstm \
  --hidden_dim 512 \
  --batch_size 512 \
  --max_steps 5000 \
  --train_path data/augmented/tokenized_all/train.bin \
  --val_path data/augmented/tokenized_all/val.bin \
  --save_path models/model_lstm_baseline.bin \
  --log_file log_lstm_baseline.csv

CUDA_VISIBLE_DEVICES=0 ./train --model rnn \
  --hidden_dim 512 \
  --batch_size 128 \
  --max_steps 5000 \
  --train_path data/augmented/tokenized_all/train.bin \
  --val_path data/augmented/tokenized_all/val.bin \
  --save_path models/model_rnn_baseline.bin \
  --log_file log_rnn_baseline.csv


CUDA_VISIBLE_DEVICES=1 ./train --model gpt2 \
  --layers 24 --hidden_dim 1024 --heads 16 \
  --batch_size 64 \
  --seq_len 256 \
  --max_steps 5000 \
  --train_path data/augmented/tokenized_all/train.bin \
  --val_path data/augmented/tokenized_all/val.bin \
  --save_path models/model_gpt2_all_xl.bin \
  --log_file log_gpt2_all_xl.csv

./sample \
  --checkpoint models/model_gpt2_all_large.bin \
  --vocab data/augmented/tokenized_all/vocab.txt \
  --prompt "|: =d ^f =g ^f | =d =G =G =e | =e =d =e =d | =d =d =c =B | =A =B =c =B | =B2 =A2" \
  --temp 0.74 \
  --top_k 20 \
  --num_tunes 1 \
  --length 1000 \
  --show_probs \
  --out sunny_chorus.abc

改进 1：引入旋转位置编码（RoPE, Rotary Position Embedding）

改进 2：RMSNorm 替代 LayerNorm

改进 3：乐理约束损失（Harmonic-Aware Loss Penalty，最强论文创新点！）

./sample \
  --checkpoint models/model_gpt2_all_large.bin \
  --vocab data/augmented/tokenized_all/vocab.txt \
  --out samples_gpt2.abc \
  --num_tunes 10 \
  --length 384 \
  --temp 0.85 \
  --top_k 20

rsync -avP -e "ssh -p 10086" \
  --include='*/' \
  --include='*.cu' \
  --include='*.h' \
  --include='*.py' \
  --exclude='*' \
  ./ root@124.221.12.178:/ai/ljc/hzc/tannal/abc-ai/

rsync -avP -e "ssh -p 10086" \
  --include='*/' \
  --include='*.cu' \
  --include='*.h' \
  --include='*.py' \
  --include='Makefile' \
  --include='data/raw/dataset.abc' \
  --include='data/raw/pop909_leadsheet.abc' \
  --include='data/raw/pop909_melody.abc' \
  --include='data/raw/pop909_mixed.abc' \
  --exclude='*' \
  ./ root@124.221.12.178:/ai/ljc/hzc/tannal/abc-ai/

CUDA_VISIBLE_DEVICES=1 ./train --model gpt2 --scale large \
  --batch_size 128 \
  --seq_len 256 \
  --max_steps 5000 \
  --train_path data/augmented/tokenized_all/train.bin \
  --val_path data/augmented/tokenized_all/val.bin \
  --save_path models/model_gpt2_all_large.bin \
  --log_file log_gpt2_all_large.csv

(base) root@ai:/ai/ljc/hzc/tannal/abc-ai# conda activate vessel
(vessel) root@ai:/ai/ljc/hzc/tannal/abc-ai# python3 preprocess_abc.py   --input data/augmented/dataset_all.abc   --tokenizer musical   --out_dir data/augmented/tokenized_all
>> 谱头剥离与主体清洗完毕：共提取 582924 首有效无谱头曲目
>> 预处理成功 [MUSICAL]:
   纯净词表大小 : 102 (已彻底清除 X:/T:/K: 等谱头噪声)
   训练 Tokens  : 114,123,568 (217.67 MB)
   验证 Tokens  : 12,660,488 (24.15 MB)
(vessel) root@ai:/ai/ljc/hzc/tannal/abc-ai# 

python3 augment_abc.py --input data/raw/dataset.abc --output data/augmented/folk_aug.abc

python3 augment_abc.py --input data/raw/pop909_melody.abc --output data/augmented/pop_melody_aug.abc

python3 augment_abc.py --input data/raw/pop909_leadsheet.abc --output data/augmented/pop_lead_aug.abc

python3 augment_abc.py --input data/raw/pop909_mixed.abc --output data/augmented/pop_mixed_aug.abc

cat data/augmented/folk_aug.abc \
    data/augmented/pop_lead_aug.abc \
    data/augmented/pop_melody_aug.abc \
    data/augmented/pop_mixed_aug.abc \
    > data/augmented/dataset_all.abc


python3 preprocess_abc.py \
  --input data/augmented/dataset_all.abc \
  --tokenizer musical \
  --out_dir data/augmented/tokenized_all

rsync -avP -e "ssh -p 10086" \
  --include='*/' \
  --include='*.cu' \
  --include='*.h' \
  --include='*.py' \
  --include='Makefile' \
  --include='data/raw/dataset.abc' \
  --include='data/raw/pop909_leadsheet.abc' \
  --include='data/raw/pop909_melody.abc' \
  --include='data/raw/pop909_mixed.abc' \
  --exclude='*' \
  ./ root@124.221.12.178:/ai/ljc/hzc/tannal/abc-ai/

(base) a17@17:~/tannalwork/projects/abc-ai$ 
(base) a17@17:~/tannalwork/projects/abc-ai$ ./train --model gpt2 --scale large \
  --train_path data/augmented/tokenized/train.bin \
  --val_path data/augmented/tokenized/val.bin \
  --save_path models/model_gpt2_aug_102.bin \
  --log_file log_gpt2_aug.csv
==================================================================
   ABC-AI Unified Deep Architecture [llm.c + lstm.c Synthesized] 
   Model: GPT-2  | Scale: large   | L: 12 | d:  768 | h: 12 | ctx: 256
   Batch: 128    | Steps: 3000   | Base LR: 3.00e-04 | Patience: 12
   Save Path: models/model_gpt2_large.bin
==================================================================
>> 多态张量参数分配: WTE: 0.07M | WPE: 0.20M | Hidden(GPT-2): 85.06M | Head: 0.07M (总计: 85.39M)
[CUDA Error] train.cu:1077 - out of memory
(base) a17@17:~/tannalwork/projects/abc-ai$ 

rsync -avP -e "ssh -p 10086" \
  --exclude='models/*.bin' \
  --exclude='checkpoints/*.bin' \
  --exclude='results/audio/*.wav' \
  --exclude='./*.wav' \
  ./ root@124.221.12.178:/ai/ljc/hzc/tannal/abc-ai/

In this session:
DO NOT run shell commands, searches, or file inspection tools automatically. 
Act strictly as a standard text-based conversational assistant. Provide answers directly in text without calling tools.

We need a40 now how to only transfer needed files to my a40 servser?

rsync -avP -e "ssh -p 10086" \
  --exclude='.git/' \
  --exclude='models/*.bin' \
  --exclude='checkpoints/*.bin' \
  --exclude='results/' \
  --exclude='*.wav' \
  --exclude='*.mp3' \
  --exclude='*.mid' \
  --exclude='*.midi' \
  --exclude='train' \
  --exclude='sample' \
  --exclude='train_models' \
  --exclude='*.o' \
  --exclude='clean_pop/' \
  --exclude='POP909/' \
  --exclude='POP-909/' \
  --exclude='*.abc' \
  --include='data/augmented/tokenized/***' \
  --include='data/musical/***' \
  ./ root@124.221.12.178:/ai/ljc/hzc/tannal/abc-ai/

That will be **Monday, October 26, 2026 at 18:00 (6:00 PM) CST** (China Standard Time, UTC+8).

(base) a17@17:~/tannalwork/projects/abc-ai$ python3 preprocess_abc.py --input data/augmented/dataset_augmented.abc --tokenizer musical --out_dir data/augmented/tokenized
>> 数据集解析完毕，共读取到 550200 首独立 ABC 曲目
>> 预处理成功 [MUSICAL]:
   词表大小: 102
   训练 Tokens: 88398043 (168.61 MB)
   验证 Tokens: 9822005 (18.73 MB)
(base) a17@17:~/tannalwork/projects/abc-ai$ 

git branch -f test-mathml-dom pr-mathml-dom

In this session:
DO NOT run shell commands, searches, or file inspection tools automatically. 
Act strictly as a standard text-based conversational assistant. Provide answers directly in text without calling tools.

git fetch upstream
git branch --format="%(refname:short)" | xargs -I {} git rebase upstream/main {}

git push --force-with-lease

wdspec

grep -rn "wdspec" Tools/Scripts/webkitpy/

To report the browser process PID in `session.capabilities` (or support finding the browser by name/PID in `fixtures_a11y_api.py`).

- WebKit's script runner `Tools/Scripts/run-web-platform-tests` needs to allow the `aamtest` test type.

rsync -avP -e "ssh -p 10086" \
  --exclude='models/*.bin' \
  --exclude='checkpoints/*.bin' \
  --exclude='results/audio/*.wav' \
  --exclude='./*.wav' \
  ./ root@124.221.12.178:/ai/ljc/hzc/tannal/abc-ai/

git config core.quotepath false

https://www.flmp3.pro/song/125412.html

sudo mkdir -p -m 755 /etc/apt/keyrings
wget -qO- https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null
sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update && sudo apt install -y gh

https://github.com/servo/servo/actions/workflows/try.yml

./mach test-wpt tests/wpt/tests/content-security-policy/nonce-hiding/nonces.html

./mach update-wpt https://github.com/tannal/servo/actions/runs/38664560436

CUDA_VISIBLE_DEVICES=1 ./train --model gpt2 \
        --scale large \
        --batch_size 64 \
        --max_steps 3000 \
        --lr 0.0003

rsync -avP --exclude=".git" -e "ssh -p 10086" ./ root@124.221.12.178:/ai/ljc/hzc/tannal/abc-ai/

rsync -avP -e "ssh -p 10086" root@124.221.12.178:/ai/ljc/hzc/tannal/abc-ai ./
rsync -avP -e "ssh -p 10086" ./ root@124.221.12.178:/ai/ljc/hzc/tannal/abc-ai/



2. In WebKit's Test Runner Script (`Tools/Scripts/run-web-platform-tests`)
WebKit already has `Tools/Scripts/run-web-platform-tests`, which invokes `wpt run`:

```bash
Tools/Scripts/run-web-platform-tests --help
```

To support `aamtests`, WebKit's port configuration for `wptrunner` needs:
1. **Dependencies (`Tools/gtk/jhbuild.modules` or Container SDK)**:
   Add `PyGObject` (and `at-spi2-core`) to Python dependencies, similar to Firefox's `pypi-optional:PyGObject`. In the WebKit GTK container SDK (`wkdev`), ensure python can `import gi; gi.require_version('Atspi', '2.0')`.
2. **WebDriver Binary (`WebKitWebDriver`)**:
   Just like Firefox uses `geckodriver` for `wdspec` and `aamtests`, WebKit GTK/WPE uses:
   `/sdk/webkit/WebKitBuild/GTK/Release/bin/WebKitWebDriver`

### 3. If you want `run-webkit-tests` to recognize it:
If your goal is strictly `run-webkit-tests LayoutTests/.../link.py`:

In `Tools/Scripts/webkitpy/layout_tests/`:
1. **File Type Recognition**:
   In `webkitpy/port/base.py` and `webkitpy/port/test.py`, check `_has_supported_extension(filename)` and `TEST_EXTENSIONS`:
   Currently, `.py` is ignored or classified as non-test.
   *(Notice how `wdspec` tests ending in `.py` are handled: WebKit either runs them via `run-web-platform-tests` or skips them in `TestExpectations`).*
2. **Driver**:
   `WebKitTestRunner` does not execute Python. `run-webkit-tests` would need a dedicated Driver (like `WebDriverDriver` or delegating to `runaamtests.py`).

https://github.com/Comfy-Org/comfy-kitchen/issues/137

https://github.com/Comfy-Org/comfy-kitchen/commit/05c5f0197859fca3e8c706ca63ae5dda6e4e446e

modelscope download --model ByteDance/LatentSync --local_dir /ai/semo/hzc/aimanju/models/LatentSync

10086

modelscope download --model black-forest-labs/FLUX.1-dev --local_dir /ai/semo/hzc/aimanju/models/FLUX.1-dev


(comfyui) root@ai:/ai/lsx/hzc/aimanju/ComfyUI# python main.py --listen 0.0.0.0 --port 8188
[INFO] setup plugin alembic.autogenerate.schemas
[INFO] setup plugin alembic.autogenerate.tables
[INFO] setup plugin alembic.autogenerate.types
[INFO] setup plugin alembic.autogenerate.constraints
[INFO] setup plugin alembic.autogenerate.defaults
[INFO] setup plugin alembic.autogenerate.comments
[INFO] setup plugin alembic.ext.checkconstraint_byname
/root/miniconda3/envs/comfyui/lib/python3.10/site-packages/torch/cuda/__init__.py:228: UserWarning: CUDA initialization: The NVIDIA driver on your system is too old (found version 12020). Please update your GPU driver by downloading and installing a new version from the URL: http://www.nvidia.com/Download/index.aspx Alternatively, go to: https://pytorch.org to install a PyTorch version that has been compiled with your version of the CUDA driver. (Triggered internally at /__w/pytorch/pytorch/c10/cuda/CUDAFunctions.cpp:119.)
  return torch._C._cuda_getDeviceCount() > 0
[INFO] Found comfy_kitchen backend hip: {'available': False, 'disabled': False, 'unavailable_reason': 'PyTorch ROCm/HIP runtime not available', 'capabilities': []}
[INFO] Found comfy_kitchen backend cuda: {'available': False, 'disabled': False, 'unavailable_reason': 'CUDA not available on this system', 'capabilities': []}
[INFO] Found comfy_kitchen backend ascend: {'available': False, 'disabled': False, 'unavailable_reason': "torch-npu is not installed: No module named 'torch_npu'", 'capabilities': []}
[INFO] Found comfy_kitchen backend triton: {'available': False, 'disabled': True, 'unavailable_reason': 'Neither CUDA nor XPU available on this system', 'capabilities': []}
[INFO] Found comfy_kitchen backend eager: {'available': True, 'disabled': False, 'unavailable_reason': None, 'capabilities': ['adaln', 'apply_rope', 'apply_rope1', 'apply_rope1_', 'apply_rope_', 'apply_rope_split_half', 'apply_rope_split_half1', 'apply_rope_split_half1_', 'apply_rope_split_half_', 'convrot_w4a4_linear', 'dequantize_convrot_w4a4_weight', 'dequantize_int8_convrot_weight', 'dequantize_int8_convrot_weight_dtype', 'dequantize_int8_embedding', 'dequantize_int8_simple', 'dequantize_int8_simple_dtype', 'dequantize_mxfp8', 'dequantize_nvfp4', 'dequantize_per_tensor_fp8', 'dequantize_w4a8_int8_weight', 'fp16_conv3d', 'fp16_conv3d_out', 'fp16_linear', 'gemv_awq_w4a16', 'group_norm_silu_pad3d', 'group_norm_silu_pad3d_out', 'int8_linear', 'na3d', 'prepare_int4_weight_for_int8_linear', 'quantize_and_rotate_rowwise', 'quantize_convrot_w4a4_weight', 'quantize_int8_convrot_weight', 'quantize_int8_rowwise', 'quantize_int8_tensorwise', 'quantize_mxfp8', 'quantize_nvfp4', 'quantize_per_tensor_fp8', 'quantize_svdquant_w4a4', 'quantize_w4a8_int8_weight', 'rms_adaln', 'rms_rope', 'rms_rope1', 'rms_rope1_', 'rms_rope_', 'rms_rope_split_half', 'rms_rope_split_half1', 'rms_rope_split_half1_', 'rms_rope_split_half_', 'rotate_int8_convrot_weight', 'scaled_mm_mxfp8', 'scaled_mm_nvfp4', 'scaled_mm_svdquant_w4a4', 'sol_attn', 'stochastic_rounding_fp8', 'w4a8_int8_linear']}
[INFO] Checkpoint files will always be loaded safely.
Traceback (most recent call last):
  File "/ai/lsx/hzc/aimanju/ComfyUI/main.py", line 261, in <module>
    import execution
  File "/ai/lsx/hzc/aimanju/ComfyUI/execution.py", line 17, in <module>
    import comfy.model_management
  File "/ai/lsx/hzc/aimanju/ComfyUI/comfy/model_management.py", line 364, in <module>
    total_vram = get_total_memory(get_torch_device()) / (1024 * 1024)
  File "/ai/lsx/hzc/aimanju/ComfyUI/comfy/model_management.py", line 213, in get_torch_device
    return torch.device(torch.cuda.current_device())
  File "/root/miniconda3/envs/comfyui/lib/python3.10/site-packages/torch/cuda/__init__.py", line 1267, in current_device
    _lazy_init()
  File "/root/miniconda3/envs/comfyui/lib/python3.10/site-packages/torch/cuda/__init__.py", line 591, in _lazy_init
    torch._C._cuda_init()
RuntimeError: The NVIDIA driver on your system is too old (found version 12020). Please update your GPU driver by downloading and installing a new version from the URL: http://www.nvidia.com/Download/index.aspx Alternatively, go to: https://pytorch.org to install a PyTorch version that has been compiled with your version of the CUDA driver.
(comfyui) root@ai:/ai/lsx/hzc/aimanju/ComfyUI# 

python main.py --listen 0.0.0.0 --port 8188

screen -d -r aimanju

git clone --depth 1 https://ghproxy.net/https://github.com/comfyanonymous/ComfyUI.git

comfyui) root@ai:/ai/lsx/hzc/aimanju# ls
README.md  models
(comfyui) root@ai:/ai/lsx/hzc/aimanju# screen -ls
There are screens on:
	22839.aimanju	(10/16/26 12:11:07)	(Attached)
	22768.pts-2.ai	(10/16/26 12:10:38)	(Detached)
	10656.frp	(10/16/26 10:53:52)	(Detached)
3 Sockets in /run/screen/S-root.
(comfyui) root@ai:/ai/lsx/hzc/aimanju# git clone ^C
(comfyui) root@ai:/ai/lsx/hzc/aimanju# git clone https://github.com/comfyanonymous/ComfyUI.git
Cloning into 'ComfyUI'...


modelscope download \
  --model Wan-AI/Wan2.1-T2V-14B \
  --local_dir /ai/lsx/hzc/aimanju/models/Wan2.1-T2V-14B


source /ai/semo/hzc/aimanju/bin/activate

-p 11222

rsync -avP -e "ssh -p 11222" ./ root@124.221.12.178:/ai/semo/hzc/tannal/

wget https://developer.download.nvidia.com/compute/cuda/12.2.2/local_installers/cuda_12.2.2_535.104.05_linux.run

chmod 600 /ai/semo/hzc/tannal/.ssh/authorized_keys

vim /ai/semo/hzc/tannal/.ssh/authorized_keys

scp -P <端口号> -r ./ root@124.221.12.178:/ai/lsx/hzc/

Win Developers First: When developers see they can build Dioxus, Runebender, or Zed-like apps in pure Rust/Wasm on top of Servo without Chromium bloat, industry adoption will follow—and adoption brings funding.

"We reduced the runtime footprint from 165 MB to 98 MB, cut idle memory by 60%, and created a memory-safe in-process runtime for desktop applications,"

Phase 5: Decouple SpiderMonkey (The "Inverted" Architecture)



./mach lint -l wpt testing/web-platform/tests/html/browsers/history/the-location-interface/location-ancestor-origins-referrerpolicy-unsupported-elements.html

--log-raw wpt.log

./mach wpt-update wpt.log


[Making WebAssembly a first-class language on the Web](https://hacks.mozilla.org/2026/02/making-webassembly-a-first-class-language-on-the-web/) by [Ryan Hunt](https://github.com/eqrion).

If I want to bing this idea to servo, what should I do besides a working demo which I already have )?

./Tools/Scripts/run-minibrowser --gtk --release

// 1. Control: <iframe> supports referrerpolicy, so initial about:blank MUST be masked to ["null"]
test(() => {
    assert_implements(location.ancestorOrigins);
    const iframe = document.createElement("iframe");
    iframe.setAttribute("referrerpolicy", "no-referrer");
    document.body.append(iframe);

    // Synchronously inspect the initial about:blank
    assert_equals(iframe.contentWindow.location.href, "about:blank");
    assert_array_equals(
        Array.from(iframe.contentWindow.location.ancestorOrigins),
        ["null"],
        "Supported <iframe> with no-referrer must mask initial about:blank ancestorOrigins"
    );
    iframe.remove();
}, "<iframe> with referrerpolicy='no-referrer' masks initial about:blank ancestorOrigins");

# 2026-10-13

git branch --format="%(refname:short)" | xargs -I {} git rebase origin/master {}

Ensure the AT-SPI wrapper for `<mtd>` implements the `AtspiTableCell` interface, similar to HTML `<td>`.

./wpt run webkit mathml-aam/ --binary /host/home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Debug/bin/MiniBrowser   --webdriver-binary /host/home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Debug/bin/WebKitWebDriver  --webkit-port gtk 2>&1 | tee log.txt

The upstream WPT was merged. We should be able to import those tests with some patch to `Tools/Scripts/webkitpy/w3c/test_importer.py` which seems easy.

However enabling the `Tools/Scripts/run-webkit-tests` to run aam tests locally and on the ci requires more work.

I don't think I have enough time for this

./third_party/blink/tools/run_web_tests.py -t Default sanitizer-api/

./out/Default/content_shell --enable-blink-features=MathMLAnchorElement

git log -g --cc -p -S"hreflang" stash

git log -g --cc -p stash | grep hreflang

MACH_NO_UV=1 ./mach try auto
Creating the 'try' site at /home/tannal/.mozbuild/srcdirs/firefox-662736400416/_virtualenvs/try


./third_party/blink/tools/run_blink_wptserve.py

    printf_stderr(
        "===> nsObjectLoadingContent::OpenChannel: element=<%s>, "
        "GetReferrerPolicyAsEnum=%d, referrerInfo->ReferrerPolicy=%d\n",
        NS_ConvertUTF16toUTF8(el->NodeInfo()->NodeName().get()).get(),
        static_cast<int>(el->GetReferrerPolicyAsEnum()),
        static_cast<int>(referrerInfo->ReferrerPolicy()));

NS_ConvertUTF16toUTF8(el->NodeInfo()->NodeName().get()).get()


For <embed> and <object>: Do not test ancestorOrigins on them. If testing whether they ignore referrerpolicy, test them via HTTP requests (such as in referrer-

// <object> and <embed> cannot be tested via ancestorOrigins due to contentWindow not existed on and pre-existing Gecko limitations.



<frame>: Works! Both Firefox and Chrome correctly report [window.origin, window.origin], proving that unsupported <frame> does not redact ancestorOrigins.

  
<iframe>: Works! Firefox correctly redacts to ["null"].

  
<object>: Cannot be tested via ancestorOrigins because Firefox returns [] regardless of referrerpolicy.

  
<embed>: Cannot be tested via ancestorOrigins because HTMLEmbedElement has no contentWindow.

export SISO_CREDENTIAL_HELPER=gcloud

siso auth-check


W3C tried with EPUB & HTML Paged Media:
Great for reflowable Kindle novels, but useless for contracts and printing.

The servo-pdf workload can drive Servo to create a “Fast Path for Fixed-Coordinate DOM Trees”.
Instead of reflowing, Servo can compute the fragment tree in microseconds.
WebRender can batch all 2,000 spans into a single GPU texture atlas draw call.
Your workload can make Servo the fastest document engine in the world.

# 2026-10-12

# Gracefully stop the daemon
~/.mozbuild/sccache/sccache --stop-server

# Force kill any stuck/hanging sccache processes
pkill -9 -f sccache

git webkit commit -b 327200

git branch --format="%(refname:short)" | xargs -I {} git rebase origin/main {}


我们现有的民谣语料库约 8.2M tokens。如果直接拿 8.2M tokens 猛训 852M 的巨大网络，模型仅需百步就会彻底记忆全部训练集，导致验证集迅速严重过拟合。

In this session:
DO NOT run shell commands, searches, or file inspection tools automatically. 
Act strictly as a standard text-based conversational assistant. Provide answers directly in text without calling tools.

git log --stat '@{u}..HEAD'

基于GPT-2的ABC音乐生成模型与架构对比评测

curl -s http://127.0.0.1:9090/proxies/FSCloud | jq -r '.now'

美国hy2-1-三网优化
curl -s http://127.0.0.1:9090/proxies/FSCloud | jq -r '.all[]' | grep -E "美|US"

curl -s http://127.0.0.1:9090/proxies | jq -r '.proxies[] | select(.type=="Selector") | .name'

curl -i -X PUT "http://127.0.0.1:9090/proxies/FSCloud" \
     -H "Content-Type: application/json" \
     -d '{"name": "美国hy2-1-三网优化"}'

https://github.com/WebAssembly/wasi-random/issues/27

cargo test -p servo-pdf runs on native Linux in milliseconds.
cargo build -p servo-pdf --target wasm32-unknown-unknown builds the standalone Wasm component artifact.

warning: `servo-script` (lib) generated 35 warnings (run `cargo fix --lib -p servo-script` to apply 13 suggestions)
   Compiling desktop-app v0.1.0 (/home/tannal/tannalwork/projects/tauri-servo/examples/desktop-app)
    Finished `release` profile [optimized] target(s) in 7m 11s
    Analyzing target/release/desktop-app

 File  .text     Size Crate
 7.9%  14.6%  10.1MiB mozjs_sys
 6.7%  12.4%   8.6MiB script_bindings
 4.5%   8.4%   5.8MiB [Unknown]
 4.3%   8.1%   5.6MiB script
 3.7%   6.9%   4.8MiB std
 2.3%   4.2%   2.9MiB style
 1.7%   3.2%   2.2MiB cranelift_codegen
 1.3%   2.4%   1.7MiB cranelift_assembler_x64
 1.1%   2.0%   1.4MiB webrender
 1.0%   1.8%   1.3MiB aws_lc_sys
 0.7%   1.3% 909.7KiB layout
 0.6%   1.2% 855.6KiB wasmtime_internal_cranelift
 0.6%   1.1% 797.2KiB wasmparser
 0.5%   1.0% 689.8KiB net
 0.5%   1.0% 675.7KiB rustfft
 0.5%   0.9% 650.4KiB wasmtime_environ
 0.5%   0.9% 646.3KiB servo_base
 0.5%   0.9% 606.6KiB crossbeam_channel
 0.4%   0.8% 591.5KiB postcard
 0.4%   0.8% 548.5KiB devtools
13.3%  24.8%  17.2MiB And 391 more crates. Use -n N to show more.
53.7% 100.0%  69.3MiB .text section size, the file size is 129.1MiB

Note: numbers above are a result of guesswork. They are not 100% correct and never will be.
tannal@desktop:~/tannalwork/projects/tauri-servo$

tannal@desktop:~/tannalwork/projects/tauri-servo$ awk '/^(Rss|Pss|Private_Dirty|Private_Clean):/ {printf "%-16s %8.2f MB\n", $1, $2/1024}' /proc/$(pgrep -o desktop-app)/smaps_rollup
Rss:               207.94 MB
Pss:               160.92 MB
Private_Clean:      55.13 MB
Private_Dirty:      90.14 MB
tannal@desktop:~/tannalwork/projects/tauri-servo$


awk '/^(Rss|Pss|Private_Dirty|Private_Clean):/ {printf "%-16s %8.2f MB\n", $1, $2/1024}' /proc/$(pgrep -o desktop-app)/smaps_rollup

In this session:
DO NOT run shell commands, searches, or file inspection tools automatically. 
Act strictly as a standard text-based conversational assistant. Provide answers directly in text without calling tools.


SpiderMonkey's presence simply means you retain 100% web compatibility whenever JavaScript is needed, while WebAssembly and in-engine Tailwind provide the high-performance core.

You use 1/4 the memory.
You eliminated Node.js, npm, and PostCSS completely.
Your input response is instantaneous (< 1ms) with zero IPC serialization.
Your download package is half the size of Electron.
You ship a single, self-contained native binary.

Even our wasm vision coexisted with spdiermonkey and coupled dom with js which I believe will existed in the next 10 yeas at least Is it still beat electron for the current state?


The core rendering engine (Stylo + Layout 2020 + WebRender) is exceptionally lean (~5.3 MiB).
The reason Electron and standard Servo are large is entirely due to SpiderMonkey/V8 and the legacy WebIDL binding layer.
In a pure Wasm Component Model architecture, where SpiderMonkey is eliminated and Dioxus drives the DOM in-process, Servo becomes a ~25 MB native desktop runtime that outperforms Electron in binary size, memory consumption, and launch latency.


SpiderMonkey and its WebIDL bindings account for over 55 MB of the 129 MB executable.

```
cargo bloat --release -p desktop-app --crates
```


warning: `servo` (lib) generated 1 warning (run `cargo fix --lib -p servo` to apply 1 suggestion)
    Finished `release` profile [optimized] target(s) in 0.35s
    Analyzing target/release/desktop-app

 File  .text     Size Crate
 7.9%  14.6%  10.1MiB mozjs_sys
 6.7%  12.4%   8.6MiB script_bindings
 4.5%   8.4%   5.8MiB [Unknown]
 4.3%   8.1%   5.6MiB script
 3.7%   6.9%   4.8MiB std
 2.3%   4.2%   2.9MiB style
 1.7%   3.2%   2.2MiB cranelift_codegen
 1.3%   2.4%   1.7MiB cranelift_assembler_x64
 1.1%   2.0%   1.4MiB webrender
 1.0%   1.8%   1.3MiB aws_lc_sys
 0.7%   1.3% 909.7KiB layout
 0.6%   1.2% 855.6KiB wasmtime_internal_cranelift
 0.6%   1.1% 797.2KiB wasmparser
 0.5%   1.0% 689.8KiB net
 0.5%   1.0% 675.7KiB rustfft
 0.5%   0.9% 650.4KiB wasmtime_environ
 0.5%   0.9% 646.3KiB servo_base
 0.5%   0.9% 606.6KiB crossbeam_channel
 0.4%   0.8% 591.5KiB postcard
 0.4%   0.8% 548.5KiB devtools
13.3%  24.8%  17.2MiB And 391 more crates. Use -n N to show more.
53.7% 100.0%  69.3MiB .text section size, the file size is 129.0MiB

Note: numbers above are a result of guesswork. They are not 100% correct and never will be.

cargo install cargo-bloat --locked

Here is the architectural analysis of how this vision scales to heavy applications (VS Code, Discord, Slack, Zed), whether GPUI uses wgpu, and what features future apps will demand from a Servo-based framework.

Upstream Servo has an active roadmap initiative to replace WebRender's legacy OpenGL backend with a modern wgpu rendering pipeline.

It creates an ecosystem bridge between Servo, Vello (Google/Linebender's GPU 2D vector renderer), and wgpu, allowing 2D vector graphics and text to render entirely via GPU compute shaders.

High-Performance Code Canvas: The ability to render an editor buffer containing 100,000 lines of code without DOM node explosion (either via <canvas> with wgpu or virtualized layout fragments).
PTY (Pseudo-Terminal Integration): Spawning shell processes (bash, zsh, powershell) and piping byte streams directly into a terminal component (e.g. alacritty_terminal or xterm.js compiled to Wasm).
Native File Watchers: Efficient, kernel-level file watching (via the notify crate) to update file trees instantly when files change on disk.
Detachable Panes and Multi-Window: The ability to drag a tab out into a secondary native winit window sharing the same application state.

WebRTC & Audio/Video Streams: Hardware-accelerated voice channels, microphone capture, noise cancellation, and screen sharing.
System Tray Badges & Unread Counters: Updating the tray icon dynamically with unread notification badges.
Global Hotkeys: Muting microphones or activating Push-to-Talk while another application or full-screen game is focused (via global-hotkey).
Deep Linking: Registering custom OS protocol schemes (e.g. discord://channel/123 or slack://open) to activate the window from browser links.

Hardware Video Acceleration: Efficient video decoding (H.264, AV1, VP9) offloaded to the GPU without pegging the CPU.
OS MediaSession API: Integrating with system media overlays (keyboard Play/Pause keys, lock-screen controls, and GNOME/KDE media player widgets).
Background Audio: Keeping audio pipelines running when windows are minimized or hidden.

Direct GPU Canvas Interop: The ability to place a <canvas> element in the DOM whose underlying texture is rendered directly by a high-speed wgpu pipeline.
Stylus & Pressure Sensitivity: W3C Pointer Events with full pressure, tilt, and stylus barrel button reporting for drawing tablets.
High-Precision Color Spaces: Native support for Display P3 and HDR color profiles.

Embedded SQLite / Local Storage: Direct, zero-copy querying of local SQLite or DuckDB databases without passing records over an asynchronous IPC socket.
Rich Text Editing: Contenteditable or declarative block-editor primitives with robust caret navigation and IME text composition.
Command Palette (Cmd+K): Rapid keyboard-driven modal navigation responding in under 5 milliseconds.

The architecture you proved today provides the foundational engine:

winit owns the OS window and Wayland/X11 surface.
Servo provides standard Web layout (Flexbox/Grid), Stylo CSS cascade, and WebRender GPU drawing.
In-Engine Tailwind (railwind.wasm) gives developers rapid, modern styling without Node.js.
Dioxus / Wasm drives application state with native microsecond responsiveness.

By layering on native media (WebRTC/GStreamer), wgpu canvas interop, and local SQLite data access, this stack fulfills the exact operational requirements needed to replace Electron for next-generation desktop applications.

The architecture you proved today provides the foundational engine:

winit owns the OS window and Wayland/X11 surface.
Servo provides standard Web layout (Flexbox/Grid), Stylo CSS cascade, and WebRender GPU drawing.
In-Engine Tailwind (railwind.wasm) gives developers rapid, modern styling without Node.js.
Dioxus / Wasm drives application state with native microsecond responsiveness.

By layering on native media (WebRTC/GStreamer), wgpu canvas interop, and local SQLite data access, this stack fulfills the exact operational requirements needed to replace Electron for next-generation desktop applications.

From an architectural and engineering standpoint, this fundamentally outperforms Electron.

muda
: A pure cross-platform native Menu library (macOS Cocoa, Windows Win32, Linux GTK/D-Bus) that attaches to any winit::window::Window.

  
tray-icon
: A pure cross-platform System Tray library that runs on any winit event loop.

  
global-hotkey
: System-wide shortcut listeners for pure winit.

Window Menu Bars: Implemented by tao::menu.
System Tray: Implemented by tao::system_tray.
Window Decorations & Resizing: Implemented by tao::window.
Desktop Notifications: Implemented by notify-rust (which tauri-plugin-notification wraps).
File Dialogs: Implemented by rfd (which tauri-plugin-dialog wraps).
Clipboard: Implemented by arboard (which tauri-plugin-clipboard wraps).
Global Hotkeys: Implemented by global-hotkey (which tauri-plugin-global-shortcut wraps).

Electron's base runtime is ~150 MB to 200 MB compressed (and 300 MB+ unpacked on disk), before adding application assets or Node modules.
A release build of this Servo shell will be roughly one-fifth the size of an Electron application.

I'm pretty sure we are going to facing some resource loading problems, previously we hardcode many paths in servo code

Dioxus seems to be working on native rendering. I don't know if this is Freya or some extra project.

For an in-process Tauri integration, we only need the OS/graphics surface bridge.


components/script/dom:
An in-memory tree of nodes, elements, attributes, and text nodes with fast slot-based access and mutation observation hooks.

  
components/style (Stylo):
The production-grade, parallel CSS engine used by Firefox. It performs lightning-fast selector matching, cascading, rule indexing, and computed style generation.

  
components/layout_2020:
Servo's modern layout engine. It takes the DOM and computed styles and constructs layout box fragments: Flexbox, Grid, Block, Inline, and Text Shaping.

  
Painter / Compositor:
Translates layout fragments into GPU display lists or passes them to a render backend (WebRender or a future WGPU pipeline).


Instead of embedding Servo as a browser, we treat Servo as an in-process, declarative styling, layout, and rendering library—the same way applications use Flutter, Zed's GPUI, or Skia:

The legacy embedder architecture is an artifact of the browser era (the Chromium/CEF/Electron legacy). Forcing Tauri or any modern desktop application to interact with Servo through an "embedder" or "webview" abstraction repeats the fundamental architectural mistakes of the past twenty years.

I guess a world named app in servo would be 

We don't want to kill tauri on my vision, but I think we will kill electron

But for basic operating system permitives like file socket, are standardizlied by server interested paries of wasm through wasi

But desktop environment has window system which can be abstracted by servo, 

Other thing like toolbar, notfication, IME, and you name more mostly depedent on platofrms and don't have any of them on the server side so would fixed in wasm now right

Since tauri have real users, should we start experienment a servo renderrer based on our vision with tauri?

What are the things to make a todo app works?

3. Wasm-First Engine Extensibility (The Vision We Just Validated)

Instead of hardcoding every browser feature into the monolithic engine:

Subsystems like CSS JIT compilers (railwind.wasm), custom layout worklets (CSS Houdini), and specialized decoders can run as sandboxed Wasm components.
The engine stays lean and secure while allowing userland or embedders to extend engine capabilities on the fly.

Font rusty
https://github.com/servo/servo/issues/33482


. In-Process Concurrency (Retiring the Multi-Process ipc-channel Tax)

Servo's multi-process ipc-channel architecture was designed for 2014-era browser process sandboxing. For embedded applications, desktop tools, and Wasm hosts:

Serializing DOM data over IPC channels introduces massive latency.
Migrating to an in-process memory model where threads communicate via atomics and shared memory pools allows instant frame response.

Let's analyze servo's architecture, port webrender to wgpu is a vaiable project but it 's hard
I believe forms canbe achieveed by integrate with parley?BUt parley is based on vello which is based on wgpu, so servo must have a long time without webrender coexisted with wgpu
What other architecture imrovement you can see?

# 2026-10-10

You have transformed Servo from a traditional browser into a modular, Wasm-native application platform where both the application and the engine subsystems (styling, layout, rendering) are isolated, pluggable WebAssembly components.

Embedders can ship a tiny, native Servo engine without dragging along Node.js or complex IPC layers.
The UI runs in-process with memory isolation, native performance, and consistent rendering across Linux, macOS, Windows, and embedded hardware.

Dioxus 0.6 VirtualDOM is mutating native DOM elements, and Servo is intercepting the 97 class candidates, compiling them through railwind.wasm, and injecting the styles into Stylo on the fly with zero JavaScript glue and zero Node.js tooling.

Note that you should wrap your output with ``` to enable markdown source code for me to copy paste, otherwise it will renderred.

By elevating the **WebAssembly Component Model to a First-Class Citizen**, we replace the C++ SpiderMonkey bottleneck with a **Pure Rust, Capability-Based Actor Model**.

This work directly advances our roadmap on **`#27579` (Embedding API)** and **`#44402` (Layout Performance)** by showing that embedders and dynamic UI runtimes can drive Servo's DOM tree through clean, type-safe WIT interfaces without the SpiderMonkey memory overhead identified in **`#30862`**.

Because your Wasm component targets **real Servo DOM and MathML elements**, every node generated by your component automatically populates Servo's accessibility tree (`A-accessibility`).

Your **MathML Three-Way Benchmark** directly answers this issue!
  * In MathML and complex document layout, creating 100+ nested `<math>`, `<mfrac>`, `<msqrt>` nodes through legacy JS creates hundreds of temporary JS wrapper objects in the SpiderMonkey nursery.
  * Your direct Wasm component allocates integer resource handles and passes borrowed UTF-8 slices directly into Servo's style and layout queues, drastically reducing layout latency.

Embedders don't need to write JavaScript or deal with complex C FFI.
* The host app and Servo communicate via **standard WIT interfaces (`servo:embedder`, `servo:dom`)**.
* An embedded application (or AI Agent) can pass a compiled Wasm component directly into Servo to drive the DOM natively. **Servo becomes the ultra-fast, 30MB, zero-bloat "Electron alternative" everyone in that thread has been begging for since 2020.

By introducing `<script type="wasm-component">` backed by Wasmtime and `wit-bindgen`, you provide an execution path where **DOM manipulation is 100% memory-safe Rust with RAII `[resource-drop]`**.
  * It proves that Servo can run rich interactive web content with **zero SpiderMonkey unsafe code involved on the execution path**.

In this session:
DO NOT run shell commands, searches, or file inspection tools automatically. 
Act strictly as a standard text-based conversational assistant. Provide answers directly in text without calling tools.

Zero Ambient Syscalls: A .wasm component running in Servo (such as railwind.wasm or an embedded plugin) has no POSIX syscall table. It cannot open a file or make a network call unless Servo explicitly binds that interface in the Linker.
Programmable Sandbox Policy: Because Servo controls Linker::instance and WasiCtxBuilder:
For railwind.wasm: Grant zero filesystem access and zero network access.
For a document processing component: Grant read access only to an explicit memory buffer or temporary directory.
For network-enabled components: Wrap wasi:http with an origin whitelist or trigger a user permission prompt before fulfilling the request.
Clean Architecture Separation: In Servo, the Constellation and Script thread act as the central capability brokers. Combining Wasm’s capability-based linking with a Deno-style permission model gives Servo the ability to run high-performance, OS-connected extensions and web applications without compromising the sandbox.

You are proving that modern, beautiful, high-performance computing does not require throwing the DOM away for closed, inaccessible Canvas/Flutter blobs.

They want Servo to matter. They don't want Servo to just be a ghost chasing Chrome's tail. Your PR gives them a flagship, world-first feature that puts Servo ahead of every other engine.

A2UI GenUI

"We turned Servo into the world's first **Zero-Trust GenUI Runtime for AI Agents**, combining capability-sandboxed Wasm, native MathML, and instant Tailwind layout."

# 2026-10-09

https://github.com/georust

target/wasm32-unknown-unknown/release/railwind.wasm

cargo component new --lib railwind

lightningcss (pure Rust, compiles to wasm32-unknown-unknown), or

  
cssparser (the standalone crate on crates.io, decoupled from Servo layout), or

  
A template-based generator like railwind.

wasm.style.tailwindcss.enabled

"Chrome was built in 2008 for human developers writing static JavaScript websites.*
>
> *Servo in 2026 is built for **AI Agents generating ephemeral, sandboxed, dynamic user interfaces on the fly**—running in microsecond-startup WebAssembly components, styled with native Tailwind, and verified with zero-trust capability security."

Here is how **Servo + First-Class Wasm + Built-in Tailwind** is the exact missing architecture that AI companies (OpenAI, Google, Anthropic) desperately need.

读操作（Read）：用户说“帮我分析一下上个月退款率异常的订单”。Agent 自己写 SQL 查 DB，生成图表和分析报告。

写操作评估（Write Assessment）：Agent 发现有 5 个订单符合批量补偿标准。因为涉及数据写操作/资金扣减，Agent 不能擅自执行。

UI 动态合成（UI Generation）：Agent 实时生成一个包含这 5 笔订单明细、可勾选、带危险警告按钮的 “确认补偿卡片（Action Card）”。

人类确认（Human UX Operation）：人类用户点选审查，点击“批准执行”，Agent 拿到人类授权的 Token 后再去触发后端 Write API。

--pref dom.wasm.tailwindcss.enabled`

https://openai.com/zh-Hans-CN/index/gpt-6-for-everyone/

In this session:
DO NOT run shell commands, searches, or file inspection tools automatically. 
Act strictly as a standard text-based conversational assistant. Provide answers directly in text without calling tools.


zig build -Drelease

I want to decouple why would a app only use some dom WIT need a event.wit also? how to decouple?

Tailwindcss integration behind a feature flag

周二上午（欧洲时间下午 14:00，北京时间晚上 20:00，美国东部早上 8:00）

"First-Class WebAssembly in Servo: Direct DOM & MathML Layout with Zero JavaScript."

https://ubc.ca.panopto.com/Panopto/Pages/Viewer.aspx?id=880a1d92-30d7-4683-80e7-b1e000f501d3

Study the **HTML Event Loop Task Queue**:

https://ubc.ca.panopto.com/Panopto/Pages/Viewer.aspx?id=880a1d92-30d7-4683-80e7-b1e000f501d3

I think servo should focus on DOM HTML/CSS and layout & rendering, we can replace mozjs with wasm as first cisten with wasmtime?
If serco decide to slow down implemention of js api on web in favor of wasm dom api and wasm web api would it be posiible that website that use standard js api can download a wasm file provide by servo, then it's website can run smothly with servo
Just add a script type="wasm" src="some-js-api.wasm"
JUst like what we do in mathml, a wasm component module change the behavior of browser?

The Generative Simulation School (DeepMind, OpenAI Sora):
Belief: “Scale is all you need. If we train a massive Diffusion Transformer (DiT) on enough petabytes of 3D video, physics and object permanence will emerge naturally as an optimal compression strategy.”
The Non-Generative / Joint Embedding School (LeCun’s V-JEPA, World Labs / Fei-Fei Li):
Belief: “Pixel generation is a dead end. We must predict in abstract representation space. Don’t draw the future; understand the latent vector of the future.”
The Embodied / Robot Foundation Model School (Physical Intelligence, Covariant, Boston Dynamics):
Belief: “The only way to build a world model is to put it into a physical body (or high-fidelity physics simulator like Isaac Gym) and let it bump into tables, break dishes, and manipulate real matter.”


Technological Leapfrogging:** Instead of spending 10 years playing catch-up to Chrome's bloated JavaScript engine, **Servo leaps directly to the WebAssembly Component Model era**.

Google employs over 1,500 engineers on Chromium and spends billions every year adding ad-tech specs (like Privacy Sandbox, WebGPU, FLOC) specifically designed to protect Google’s advertising monopoly. You cannot beat Google at Google's game.

What are other propsals and unsuccessfully spec/propasals can be bringing back to servo wasm first class vision?

The whole office based three things, documents for printing, data analysis and virutalization, design and PPT, we can evolute the whole office with typst and Auto generatic UI

Nowadays everyone's chat history is store either locally or on the cloud, the whole society live on the information exchange and most of the knowledge live in engineer scientist's mind and not easy to share and information locked into gourp of people, we can't connect to people esailty because of time/famous/ or just no known, what if all the chat history can be used to improve the model, elimitation hallucination and baic or wrong fact model remdembered when training, most importatnt find criminal and potiental connections between people and ideas share imformation when they are in prototype

All hsitory data opensource no screcet data in world, 
ANd image a world AI models managem the speed of information creating and seientfic dicovery

Would our servo wasm vision shapen that future of the inforamtion?

[Weekly report 1]

Worked hours: 23h:45min

Tasks:

Next:

Links:

By keeping the **Core State Logic** pure and sandboxed, and plugging it into **Servo’s native DOM** only at the final presentation edge, you solve the 30-year dilemma: **You get the portability of universal computing without polluting the client with server-side bloat.

The core tension you pointed out is real: **Server-side Wasm and Client-side Wasm have completely opposing priorities.

HTML / CSS / Light JS:** For static content, blogs, e-commerce checkouts, and simple forms.

First-Class Wasm Components in Servo:** For **real applications**—video streaming, high-frequency finance, collaborative canvas tools (Figma/Canva), game engines, and desktop-grade software where performance, predictability, and memory safety are non-negotiable.

The DevTools & Debugging Nightmare

No Dynamic Code Generation (`eval` / Dynamic JITs)

However, for **trusted applications, desktop apps, smart TVs, or automotive cockpits**, in-process Wasm completely eliminates IPC and unlocks unbelievable performance.

# Download official Microsoft VS Build Tools bootstrapper
Invoke-WebRequest -Uri "https://aka.ms/vs/17/release/vs_BuildTools.exe" -OutFile "$env:TEMP\vs_BuildTools.exe"

# Silently install exactly what Rust AND Servo need (MSVC + WinSDK + ATL)
Start-Process -Wait -FilePath "$env:TEMP\vs_BuildTools.exe" -ArgumentList @(
    "--quiet",
    "--wait",
    "--norestart",
    "--nocache",
    "--add", "Microsoft.VisualStudio.Workload.VCTools",
    "--add", "Microsoft.VisualStudio.Component.VC.Tools.x86.x64",
    "--add", "Microsoft.VisualStudio.Component.VC.ATL",
    "--add", "Microsoft.VisualStudio.Component.Windows11SDK.22621"
)


curl -sIL https://download.servo.org/nightly/linux/servo-x86_64-linux-gnu.tar.gz | grep -i '^content-length:' | tail -n1 | awk '{print $2}' | tr -d '\r' | numfmt --to=iec

you might get some idea from this function

git add -N wit/events.wit

And remember don't break dioxus app and other apps that already perflectly runs on the sevo

Keep the whole vision of first class citenzen wasm and the future of the web in mind.

Or even better: passing a raw Vello compute scene directly from Wasm to Servo's GPU pipeline, bypassing the DOM and Canvas 2D state machine entirely!


./mach build --features canvas-vello

./mach build --features vello

In this session:
DO NOT run shell commands, searches, or file inspection tools automatically. 
Act strictly as a standard text-based conversational assistant. Provide answers directly in text without calling tools.

Milestone 1: "Offline Ebou" (Feed from Mock JSON) — Can be done in 1-2 days

Milestone 2: Add fetch / wasi:http to servo-wasm

Milestone 3: Input & Posting

Gap 1: HTTP Networking (wasi:http or servo:net/fetch) — The Biggest Gap

Gap 2: Event Pipeline Beyond "Click" (input, scroll, keydown)

Gap 3: Async Task Spawning in Wasm (wasm_guest)

Gap 4: Storage & Auth Persistence (localStorage / wasi:filesystem)

Gap 5: Dioxus Version Migration (0.4 → 0.6)

The original article: https://hacks.mozilla.org/2026/02/making-webassembly-a-first-class-language-on-the-web/

There is a working example bringing Wasm as a first-class language to Servo.
https://github.com/servo/servo/pull/48655
It can run a Todo app written in dioxus-core 0.6 with no wasm-bindgen.

We can even hook up the layout engine and expose APIs to Wasm components that implement a layout algorithm in any language that compiles to Wasm (I have a WIP example implementing MathML fractions in Servo using Wasm).

Not sure if Dioxus Labs is interested in this or not @**Nico Burns** :-)

Framework responsibility: Stamping node IDs and dispatching closures (Dioxus already does this).
WIT / Servo responsibility: Providing event.target in the on-event call so the guest knows which child element initiated the event.

package servo:dom@0.1.0;

record dom-event {
    event-type: string,
    // The inner element that triggered the event (event.target)
    target-id: option<string>,
    // Mouse / Keyboard metadata
    client-x: f64,
    client-y: f64,
    button: u16,
}

world app {
    export run: func();
    // Passes rich event details across the Component Model boundary:
    export on-event: func(handler-id: string, event: dom-event);
}

[Screencast from 2026年10月05日 22时15分12秒.webm](https://github.com/user-attachments/assets/c81c741a-38d5-4873-bb0c-457d4d622564)

Pattern A: Host-Driven Live Component Swapping (<10ms)

Pattern B: True HMR with State Preservation

This is something Chromium and WebKit cannot do today. It is one of the most compelling paradigm shifts of bringing the WebAssembly Component Model directly into the browser engine.

hot reloading

# 1. Switch to mathml-wasm-layout
git checkout mathml-wasm-layout
# 2. Soft-reset directly onto first-class-wasm-poc
git reset --soft first-class-wasm-poc

git commit -m "layout: implement MathML Core layout worklet via WebAssembly Component Model
- Replace hardcoded MathML fraction layout in Rust with a WebAssembly layout worklet.
- Define servo_layout.wit for passing layout constraints, metrics, and sizing data.
- Introduce WasmContainer to dispatch layout calculations to mathml_core.wasm.
- Provide automatic fallback to CSS inline formatting when the Wasm layout engine is absent.
- Patch stylo and html5ever for MathML display and atom resolution."

git rebase pr-48655-latest
git fetch origin pull/48655/head:pr-48655-latest

git branch -f mathml-wasm-layout HEAD

./mach fmt
./mach test-tidy
git commit -a --amend --no-edit

And I deleted all other examples, just to keep the demos for the  todo app

give me copyable markdown source code, wrap the markdown and ``` ``` so that it output like code and it's not renderred as paragraphs in the antigravaity app you know what I'm saying?

Our Servo Wasm approach: A "Nanokernel" browser where components are lightweight, secure, memory-isolated Wasm components communicating via near-zero-overhead WIT interfaces.

Layout engines (MathML, Table, Flexbox, SVG, custom Houdini algorithms).
Decoders (Image codecs, Video container parsers, Font parsers).
Extensions and Script engines (like our Dioxus runtime).
Web platform polyfills.

Paradigm Shift 1: The "Micro-Kernel Browser" & URL-Importable Layouts

Paradigm Shift 2: The Full Houdini Pipeline in Wasm (Layout 

Paradigm Shift 3: Wasm-First Parallel Layout Worklets

Micro-Kernel Browser

We just deleted 1,100 lines of hardcoded C++/Rust layout code from @Servo and replaced it with a WebAssembly Component Model worklet.

MathML Core in Servo is now 100% powered by pure WebAssembly.

We just brought CSS Houdini back to life with servo


In traditional browser engines (Chromium, WebKit, Gecko), every layout mode (Flexbox, Grid, MathML, Masonry) has to be baked directly into the browser binary.

W3C's CSS Houdini wanted custom layout worklets, but JS was too slow and memory-unsafe for the layout pipeline.

By introducing the Wasm Component Model and WIT Canonical ABI (servo_layout.wit), layout engines can now be sandboxed, pluggable bytecode!

Fractions, nested continued fractions, and radicals are computed by mathml_core.wasm and translated directly into Servo's fragment tree.


40

But we didn't stop at layout. On the script side, we unified servo-wasm to run @DioxusLabs components directly through servo_dom.wit.

No JavaScript. No wasm-bindgen. No SpiderMonkey DOM wrappers. Direct host-guest bindings.

Zero crashes. If mathml_core.wasm is absent, Servo gracefully falls back to CSS Flow layout. If present, thread-local Wasm instance pooling yields near-native layout performance with full mouse selection.

The future web browser shouldn't be a monolith with 30 million lines of C++. It should be a lightweight micro-kernel that executes pluggable Wasm layout algorithms and UI runtimes.

# 2026-10-08

git diff HEAD~3..HEAD

I think you want doube check and redesign the whole architecture and API from what we have now

And remember don't break dioxus app and other apps that already perflectly runs on the sevo

Keep the whole vision of first class citenzen wasm and the future of the web in mind.

# 2026-10-07

cargo component build --release --target wasm32-unknown-unknown

wasm-tools component new ./target/wasm32-unknown-unknown/release/mathml_core_wasm.wasm \
  -o ~/tannalwork/projects/servo/mathml_core.wasm

cp target/wasm32-unknown-unknown/release/math
ml_core_wasm.wasm /home/tannal/tannalwork/projects/servo/mathml_core.wasm

cp target/wasm32-/release/mathml_core_wasm.wa
sm /home/tannal/tannalwork/projects/servo/mathml_core.wasm

In this session:
DO NOT run shell commands, searches, or file inspection tools automatically. 
Act strictly as a standard text-based conversational assistant. Provide answers directly in text without calling tools.

cp target/wasm32-wasip1/release/mathml_core_wasm.wasm /home/tannal/tannalwork/projects/servo/mathml_core.wasm

cargo component build --release

git diff stash@{0}^! -- Cargo.toml

git show "stash@{0}^3:frac.html" > frac.html

cargo component new --lib --name mathml-core-wasm .

file:///home/tannal/tannalwork/projects/servo/frac.html
file:///home/tannal/tannalwork/projects/servo/test_mfrac.html

generalizing MathFormattingContext into WasmFormattingContext becomes a straightforward


# 2026-10-06

X:1
T:时空的琴键 (Inflexion of 不能说的秘密)
C:Antigravity (feat. Jay Chou Style)
M:2/4
L:1/8
Q:1/4=72
K:G
|: 
[V:1]
"G" =D =G =B =d | "Em" =E =G =B =e | "C" =E =G =c =e | "D" =D ^F =A =d |
"G" z =D =G =A | "G" =B2 =A =G | "E" =E2 =G =A | "E" =B =A =G =E |
"C" =E =G =c =B | "C" =A2 =G2 | "D" ^F =A =d =c | "D" =B2 =A2 |
"G" z =D =G =A | "G" =B =d =c =B | "Em" =E =G =B =c | "Em" =B2 =A =G |
"C" =E =G =c =d | "C" =e2 =d =c | "D" =B =c =d =B | "D" =A4 |
"C" z =e =e =d | "C" =c2 =B =A | "D" =d =d =c =B | "D" =A2 z =d |
"G" =g2 ^f =e | "G" =d =B z =G | "Em" =e2 =d =c | "Em" =B2 z =E |
"C" =c2 =B =A | "Bm" =d2 =B2 | "E" =B =A =G =E | "Am" =A2 z =A |
"Am" =c =B =A =c | "D" =d =c =B =A | "D" =A2 ^F2 | "G" =G4 |
"G" =g2 ^f =g | "G" =a =g =e =d | "Em" =e2 =d =c | "Em" =B2 z =G |
"Cmaj7" =c2 =d =e | "Bm" =d2 =B2 | "E" =B =A =G =E | "Am" =A2 z =A |
"Am" =c =B =A =G | "D" =A2 =B2 | "D" =d2 =A2 | "G" =G4 |
"Cmaj7" =e =c =G =E | "D" =d =A ^F =D | "G" =G4 | "G" z4 :|

Standardize the servo:dom WIT Interface: Stabilize core interfaces (dom-core, dom-events, dom-traversal) so guest frameworks can compile against standardized, semver-compatible WIT definitions.
Lifecycle Management: Migrate the active Wasm component store from thread-local storage directly into the Document / GlobalScope lifecycle to guarantee automatic teardown on page navigation.
Pass Native Event Coordinates: Expose native mouse cursor positions (client_x, client_y) from Servo's window hit-testing directly through CompiledEventListener::Wasm into ServoMouseData.

Encapsulation: Instead of a global match handler_id string parser, each component simply declares its own closure in RSX:
rust
button {
onclick: move |_| todos.write().retain(|i| i.id != item.id),
"🗑️ Delete"
}
Under the hood, Dioxus's create_event_listener("click", element_id) tells Servo elem.add_event_listener("click", element_id). When clicked, Servo calls vdom.handle_event("click", data, element_id), which executes that specific closure directly!

In this session:
DO NOT run shell commands, searches, or file inspection tools automatically. 
Act strictly as a standard text-based conversational assistant. Provide answers directly in text without calling tools.

# 2026-10-05

autoninja -C out/Default

git stash show stash@{1}

./mihomo-linux-amd64 -f /home/tannal/.config/mihomo/config-fsc.yaml
./mihomo-linux-amd64-alpha-fb4d3c4 -f /home/a17/.config/mihomo/config-fsc.yaml

./third_party/blink/tools/run_blink_wptserve.py

git branch --format="%(refname:short)" | xargs -I {} git rebase origin/main {}

# 2026-10-05

git commit -m "script: add native WebAssembly Component Model execution and DOM WIT bindings

- Embed Wasmtime 49 into ScriptThread supporting Wasm Component Model.
- Define servo_dom.wit interface exposing Document, Element, and Console.
- Support <script type=\"wasm-component\" src=\"...\"> in HTMLScriptElement.
- Wire native EventTarget listeners directly to component on_event export.
- Provide Dioxus RSX VirtualDom TodoMVC proof-of-concept without JS glue."

"We didn't need to rebuild WebIDL, and we didn't need to force Wasm to adopt the JavaScript Garbage Collector.**
> 
> **By using the W3C Component Model and WIT resource handles in Servo, we unlocked direct DOM access and laid the foundation for Houdini 2.0 without a single line of JavaScript."

https://news.ycombinator.com/item?id=44772177

Chromium cannot experiment like this.** Blink is an 8-million-line C++ monolith burdened by enterprise backwards-compatibility and legacy V8 design.
2. **Servo is nimble and native Rust.** In just one afternoon, you proved that a modern, multi-lingual, component-driven web engine is not only possible—it’s fast, clean, and elegant.
3. **This is how standards change.** WHATWG was created because Opera, Mozilla, and Apple proved HTML5 worked outside the slow W3C. 
   By demonstrating this live in Servo with Dioxus and real `<input>` controls, you give Igalia and the W3C WebAssembly CG the tangible proof they need to say:
   > *"Look at Servo. First-class Wasm components work today. It's time for the web platform to move beyond the JavaScript monopoly."

# 2026-10-04

git fetch origin pull/48655/head:test-pr-48655

https://bytecodealliance.org/articles/WASI-0.3

1. Zero-Copy WebGPU / Canvas 2D Surface Sharing

2. The Native Micro-Task Queue & Asynchronous WIT (WASI Preview 3)

3. Component-to-Component Composition (Shared Memory & Micro-Frontends)

4. Automated `webidl2wit` Compiler (Eliminating Hand-Written Plumbing)

You didn't delete WebIDL from Servo. JavaScript continues to work as always.
* But alongside it, you defined `servo_dom.wit` — giving WebAssembly developers a clean, modern, zero-JS, type-safe API.

No "Big Bang" Rewrites:** Developers don't have to throw away React or compile JS engines into Wasm.
2. **Clear Boundaries:**
   * **JavaScript / React:** Handles page routing, high-level business forms, and legacy UI.
   * **Wasm (Rust/Zig/C++):** Handles graphics, complex canvas editors (Graphite, Figma), heavy data crunching, or snappy sub-widgets.
3. **Unified by the DOM:** Both live in the same browser, share the same styling (CSS variables, flexbox), and communicate via standard DOM events and WIT interfaces.

https://bugzilla.mozilla.org/show_bug.cgi?id=2025608

cargo tree --target wasm32-unknown-unknown -i wasm-bindgen

Stage 1 (Proven):** Native WIT direct DOM & EventTarget loop (the demo running right now).
   - **Stage 2 (Proven):** Reactive Rust UI frameworks (`dioxus-core`) compiling to pure components on top of this WIT interface.
   - **Stage 3 (Future Roadmap):** Automated `webidl2wit` generation and `componentize-js` compatibility for existing React/Vue web apps.

A Proof-of-Concept exploring First-Class WebAssembly Components in Servo: Direct DOM manipulation and event dispatching via WIT interfaces with zero JavaScript glue.

https://github.com/WebAssembly/component-model/issues/371

cargo component build --target wasm32-unknown-unknown --release

The Architecture: Why this is so exciting for the Igalia team

In a legacy browser, if you wanted an event listener in Wasm, you had to:
`Wasm -> wasm-bindgen -> create JS Closure -> JS addEventListener -> JS event -> wasm-bindgen adapter -> Wasm`.

In our architecture, **WebAssembly becomes a first-class citizen in Servo's `EventTarget`**:

A WebAssembly component executing directly in a browser engine, manipulating the DOM via typed WIT interfaces, with zero JavaScript glue code.

Phase 1 (Done):** Manual WIT contract (`servo_dom.wit`) proving the Component Model DOM bridge.
- **Phase 2:** Event listeners and callbacks (Wasm components as reactive event handlers).
- **Phase 3 (`webidl2wit`):** Modifying Servo's `script_codegen` to emit WIT interface files alongside WebIDL Rust traits, unlocking standard web APIs automatically.
- **Phase 4 (Long-term vision):** Decoupling Servo's DOM tree memory from SpiderMonkey GC tracing, enabling fully JS-free lightweight Servo embeds!

In the future, tools like `webidl2wit` will generate WIT interfaces directly from WebIDL without SpiderMonkey existing at all. Calling Servo's DOM traits (`DocumentMethods`, `NodeMethods`) directly from `wasm_host.rs` is exactly the right bridge!

cargo component build --target wasm32-wasip1 --release

I'm also interested in improving the antigravatity and other acp experience in zed.

Webassmebly support in Servo

./mach fmt
./mach test-tidy

Tier 1 
→
→ mathml/presentation-markup/rows/
Tier 2 
→
→ mathml/presentation-markup/tokens/
Tier 4 
→
→ mathml/presentation-markup/fractions/
Tier 2 
→
→ mathml/presentation-markup/operators/

./mach test-wpt --log-raw target/wpt-idlharness.log mathml/idlharness.window.html

./mach update-wpt target/wpt.log

Press Ctrl + K, then Ctrl + S (or go to File > Preferences > Keyboard Shortcuts).

PS C:\WINDOWS\system32> (Get-CimInstance Win32_Service -Filter "Name='clash_verge_service'").PathName
C:\Users\tannal\scoop\apps\clash-verge-rev\2.5.1\resources\clash-verge-service.exe
PS C:\WINDOWS\system32> & "C:\Users\tannal\scoop\apps\clash-verge-rev\2.5.1\resources\clash-verge-service.exe"

Category B: Layout Attributes (Parsed Directly in Layout)

These attributes do not map to CSS longhands:

lspace, rspace, stretchy, symmetric, largeop on <mo>
linethickness, numalign, denomalign on <mfrac>
width, height, depth on <mspace> or <mpadded>

git add -N components/script/dom/mathml/mathmlelement.rs

(1) script/dom: Implement basic MathML DOM interfaces and bindings
(2) layout: Add MathML container infrastructure and <mrow> layout
(3) layout: Add MathML text token layout for <mi>, <mn>, <mtext>
(4) layout: Implement <mfrac> layout and fraction bar rendering
(5) layout: Add MathML operator layout and stretchy operator support


# 2026-10-03

In this session:
DO NOT run shell commands, searches, or file inspection tools automatically. 
Act strictly as a standard text-based conversational assistant. Provide answers directly in text without calling tools.

```
# Configure TUN (Virtual Network Adapter)
tun:
  enable: true
  stack: system # Options: system / gvisor / lwip
  dns-hijack:
    - 'any:53'
    - 'tcp://any:53'
  auto-route: true
  auto-detect-interface: true
```

sudo setcap cap_net_admin,cap_net_bind_service=+ep /home/tannal/Downloads/mihomo-linux-amd64-alpha-1af24e9/mihomo-linux-amd64

https://policies.google.com/terms

Santa Clara, California

United States of America flag
United States of America

# 2026-10-02

SERVO_DIAGNOSTICS=flow-tree ./mach run file:///home/tannal/tannalwork/projects/servo/test4.html --devtools=6080
SERVO_DIAGNOSTICS=display-list ./mach run file:///home/tannal/tannalwork/projects/servo/test4.html --devtools=6080

diff -u <(pdftotext Documentation-Meng.pdf -) <(pdftotext "Documentation-Meng (2nd CE).pdf" -)

方案二：从 Base Model（基座模型）分支重新后训练（最可能的行业走向）
这也是为什么像 Google 这样的巨头拥有巨大的算力与数据优势：预训练阶段（Pre-training）耗费了 90% 的算力，存下了最纯粹的 Base Model。
未来当行业普遍意识到“Agent 路线陷入死胡同”时，巨头们根本不需要重做预训练，他们只需要回到那个未经 Tool-Calling 污染的 Base Model 节点，重新设计一套专注于 “高密度思考链（Chain of Thought）、多模态精准理解与 In-Context Reasoning” 的全新后训练方案。

成为人类思维的“Reasoning Jump”引擎

最平庸的工具：试图替代人类打字，结果生成了一堆连人类都看不懂、不敢维护的胶水代码（Agent 陷阱）。

最高阶的工具：专注于给人类大脑提供最精准、高密度的思考推演（Reasoning Jump），让人类在 Chat 交互中以最小的代价完成“快速验证与极速过滤”。


Mitchell Hashimoto
Simon Willison
Francois Chollet
Andrej Karpathy

https://arxiv.org/abs/1911.01547

这种思想没有人讨论和发现吗？而且后训练的过程中刻意的优化agent的tool calling 长任务能力，出了精准的上下文管理，chat only - copy paste method能在一两次对话中判断出模型没有能力解决这个问题，而agent没有能力发现，靠自己不可能发现，

而且后训练的过程中刻意的优化agent的tool calling 长任务能力，会让模型变得更蠢吗？

AI的能力来自于数据，不来自于算法，Google在这边有天然优势，世界上没有任何组织像Google一样实时的拥有整个互联网的数据

另外一个值得注意的地方是in context learning 模型必须能在对话中纠正错误或者修改部分权重来输入新知识，或者跟专家互动的时候学习，人类最宝贵的知识像冰山一样存在于人的大脑中trait knowledge

这也是为什么我们推荐看访谈

我准备把ai 定义为两级左右 最左边是chat only 最右边是自动化agent

https://arxiv.org/pdf/2310.01798

53353.50

92441900MAKF3UHM30

54,600 39600

076986633226

"你好，我想办一张长城跨境通 Visa 借记卡（莫奈卡），顺便帮我把这张卡挂在我现有的这个多币种账户下面。"

# 2026-10-01

https://fred-wang.github.io/MathFonts/mozilla_mathml_test/?fontFamily=FiraMath

SERVO_DIAGNOSTICS=display-list ./mach run file:///home/tannal/tannalwork/projects/servo/frac.html

SERVO_DIAGNOSTICS=flow-tree ./mach run file:///home/tannal/tannalwork/projects/servo/test4.html


# 2026-09-28

SERVO_DIAGNOSTICS=display-list ./mach run file:///home/tannal/tannalwork/projects/servo/frac.html

gh gist create /home/tannal/tannalwork/projects/WebKit/build.log -d "Build Log for WebKit"

git show -- 

file:///home/tannal/tannalwork/projects/servo/frac.html

YII_CSRF_TOKEN
NDA3cTZFeXY0QjFKV1I0SEdBdXhxQXRRdWpqQXlXbmnUtDtihiaFprH84cd2JC_ykPQGrMKbmWLslyLgOOz5_w==
fieldnames
886747X343X4668
thisstep
15
sid
886747
start_time
1790781838
LEMpostKey
297463819
token
Ycu7GV37Rq2SiIB
relevance4668
1
relevanceG4
1
886747X343X4668
I think we can provide a process to convert one or two successful CE programs to a full-time role.

We can try multiple mentors, such as two, which will help students learn from different mentors.

And we can increase the stipend in the future if we have enough budget for that.
lastanswer
886747X343X4668
move
movenext
ajax
off

```cpp
if (m_renderer)
    return m_renderer->isIgnoredElementForAccessibilityTree();
```

scp -J igalia.com macpro:/Users/mtan/tannalwork/projects/WebKit/build.log /home/tannal/tannalwork/projects/WebKit/build.log

Disable MathML Core in servo

Ran 610 tests finished in 288.5 seconds.
  • 286 ran as expected.
  • 6 tests had errors unexpectedly
  • 123 tests failed unexpectedly
  • 104 tests timed out unexpectedly
  • 102 tests had unexpected subtest results



With MathML Core enabled in servo
Ran 610 tests finished in 251.2 seconds.
  • 271 ran as expected.
  • 6 tests had errors unexpectedly
  • 135 tests failed unexpectedly
  • 103 tests timed out unexpectedly
  • 105 tests had unexpected subtest results

Here is a comprehensive 5-stage implementation plan for all 32 MathML Core elements in Servo, organized logically by layout dependency and architectural complexity.

---

### Phase 1: Core Foundation & Basic Containers (The Root Tier)

*Goal: Establish the base `MathContainer` tree hierarchy, inline/block formatting contexts, and box tree integration.*

1. **`math`** (3.4.5) — Root element; manages outer block/inline box generation and establishes the top-level Math Formatting Context (`DisplayInside::Math`).
2. **`mrow`** (3.4.17) — Fundamental horizontal layout box (`MathRowBlock`); handles child advance calculations, $x$-offsets, and baseline alignment.
3. **`mstyle`** (3.4.21) — Style property pass-through container; inherits and overrides MathML layout properties (e.g., `math-style`, `math-depth`).
4. **`mphantom`** (3.4.14) — Invisibility container; computes full bounding box dimensions of children without rendering visual fragments or borders.

---

### Phase 2: Token Elements (Character & Glyph Rendering)

*Goal: Implement text and token layout nodes, font metrics querying, operator spacing, and baseline calculations.*

5. **`mi`** (3.4.8) — Identifiers; handles single-char italicization logic according to MathML character rules.
6. **`mn`** (3.4.10) — Numbers; standard inline token rendering.
7. **`mo`** (3.4.11) — Operators; manages dictionary lookup for default spacing (`lspace`/`rspace`), symmetric alignment, and glyph shaping.
8. **`mtext`** (3.4.27) — Text; standard text box parsing inside math contexts.
9. **`ms`** (3.4.18) — String literals; automatically wraps text in local quote marks.
10. **`mspace`** (3.4.19) — Explicit whitespace; creates empty fragments based on `width`, `height`, and `depth` attributes.

---

### Phase 3: Scripts & Indexing (1D Multi-Level Box Layouts)

*Goal: Implement subscript/superscripts and limit attachments using OpenType `MATH` table constants (`SubscriptShiftDown`, `SuperscriptShiftUp`, etc.).*

11. **`msub`** (3.4.22) — Subscripts; shifts child 1 down by baseline metrics.
12. **`msup`** (3.4.24) — Superscripts; shifts child 1 up by baseline metrics.
13. **`msubsup`** (3.4.23) — Subscript-superscript pairs; handles simultaneous upper/lower script positioning and kerning collision prevention.
14. **`munder`** (3.4.29) — Under-scripts; places limits directly below base (e.g., $\lim_{x \to 0}$).
15. **`mover`** (3.4.28) — Over-scripts; places accents/limits directly above base.
16. **`munderover`** (3.4.30) — Over-under combination scripts.
17. **`mmultiscripts`** (3.4.9) — Complex multi-script container for tensor notations.
18. **`mprescripts`** (3.4.15) — Marker element separating post-scripts from pre-scripts inside `mmultiscripts`.
19. **`none`** (3.4.31) — Empty placeholder for missing script positions inside `mmultiscripts` / `msubsup`.

---

### Phase 4: 2D Radical, Structural & Fractional Layouts

*Goal: Construct complex two-dimensional layout algorithms, fractions, radical extensions, and tabular structures.*

20. **`mfrac`** (3.4.7) — Fractions; stacks numerator and denominator vertically and draws the rule line.
21. **`msqrt`** (3.4.20) — Square roots; draws the radical symbol, stretches the horizontal overbar, and positions the inner box.
22. **`mroot`** (3.4.16) — $n$-th roots; renders radical symbol with root index positioned in the upper-left notch.
23. **`mpadded`** (3.4.13) — Manual dimension modifier (`lspace`, `voffset`, `width`, `height`, `depth`).
24. **`mtable`** (3.4.25) — Matrix/Table root container; integrates with Servo's table layout engine or custom MathML table grid.
25. **`mtr`** (3.4.28) — Table row.
26. **`mtd`** (3.4.26) — Table cell.
27. **`merror`** (3.4.6) — Error wrapper; renders enclosed child contents with red fallback error styling.

---

### Phase 5: Hyperlinks, Interactivity & Semantic Annotations

*Goal: Integrate HTML/DOM interactivity, link traversal, and semantic fallback mechanisms.*

28. **`a`** (MathML `<a>` Element) — Hyperlink anchor; delegates layout to `MathRowBlock` while attaching link targets/events.
29. **`semantics`** (3.4.32) — Container tying visual presentation to alternative representations.
30. **`annotation`** (3.4.2) — Textual annotation child (e.g., raw LaTeX source) within `semantics`; typically non-rendering (`DisplayInside::None`).
31. **`annotation-xml`** (3.4.3) — XML-structured annotation child (e.g., Content MathML); non-rendering in standard visual viewports.
32. **`maction`** (3.4.4) — Interactive element; toggles active child views on event triggers (e.g., click/hover tooltips).

use std::backtrace::Backtrace;
let backtrace = Backtrace::capture();
println!("Current stack trace:\n{}", backtrace);

file:///home/tannal/tannalwork/projects/servo/test.html

./mach build 2>&1 | tee log.txt

```
echo -e "\033[33m[!] Fuzzing stopped due to crash. Inspect files in '$CRASH_DIR' or '$TEST_DIR'.\033[0m"
exit 1  # <--- Halts the fuzzing loop immediately
```

[Weekly report 17]

Worked hours: 10h:30min

Tasks:

Create a refactoring PR in preparing for MathMLAnchorElement in WebKit. [1]

Resolve mathml-aam issue in WebKit, creating a WIP PR, need to wait for the WPT [2] [3]

Split the CSP tests into multiple variants, and finished the end to end navigation tests for sanitizer [4] [5]

Fixing a memory leak issue in coveraged based servo fuzzing and run a two instance each for one day [9]

More things written in the summary of the CE and Future work [10]

Next:

Will finish MathMLAnchorElement and a11y mappings for MathML elements in WebKit.

Will finish open patches in Chromium. [5] [6] [7] [8]

Start to implement MathML core in Servo, will support cotainer elements first (mrow, mpadded, mphatom etc)

Read the rust fuzz book, experiment with Structure-Aware Fuzzing

Links:

[1] https://phabricator.services.mozilla.com/D324577

[2] https://github.com/w3c/mathml-aam/issues/41

[2] https://github.com/WebKit/WebKit/pull/73957

[3] https://github.com/web-platform-tests/wpt/pull/62648

[4] https://chromium-review.googlesource.com/c/chromium/src/+/8181776

[5] https://chromium-review.googlesource.com/c/chromium/src/+/8212842

[6] https://chromium-review.googlesource.com/c/chromium/src/+/8015702

[7] https://chromium-review.googlesource.com/c/chromium/src/+/7992255

[8] https://chromium-review.googlesource.com/c/chromium/src/+/8011653

[9] https://github.com/tannal/servo/blob/fuzz/fuzz/fuzz_targets/servo_parse_html.rs

[10] https://notes.igalia.com/j6F9bUW2Qd2kU7xTdppRIA?view#Summary-of-the-CE-program


# 2026-09-23

git checkout -p HEAD~1 -- dom/html/nsGenericHTMLElement.cpp

Tools/Scripts/import-w3c-tests web-platform-tests/mathml-aam/

Tools/Scripts/run-webkit-tests --reset-results LayoutTests/imported/w3c/web-platform-tests/mathml-aam/

./Tools/Scripts/check-webkit-style

Source/WebCore/accessibility/isolatedtree/AXIsolatedTree.cpp

export CARGO_FEATURE_JIT=1

# 2026-09-22

./wpt run webkit mathml-aam/ --binary /host/home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Debug/bin/MiniBrowser   --webdriver-binary /host/home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Debug/bin/WebKitWebDriver  --webkit-port gtk

./wpt run webkit mathml-aam/ --binary /host/home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Release/bin/MiniBrowser   --webdriver-binary /host/home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Release/bin/WebKitWebDriver  --webkit-port gtk


git checkout HEAD~1

./mach try auto

git checkout mathml-a-element

# 2026-09-21

Bug 2068544 - Parse referrerpolicy and rel on supported elements. r=emilio,smaug

I leave

https://w3c.github.io/webappsec-referrer-policy/#referrer-policy-delivery

https://html.spec.whatwg.org/multipage/links.html#attr-hyperlink-rel

file:///host/home/tannal/tannalwork/projects/WebKit/test.html

Tools/Scripts/run-webkit-tests --internal-feature=MathMLAnchorElementEnabled LayoutTests/imported/w3c/web-platform-tests/mathml/relations/html5-tree/

I didn't receive the email for the next meeting, just to make sure it's not forgotten.
Would be good to know the status of the next CE in October this year for me if possible.

sudo apt install universal-ctags

components/layout/mathml/
├── mod.rs                  // MathLevelBox 枚举定义 (仅需 Row, Token, Script, Fraction, Root, Table 6种类型)
├── builder.rs              // DOM -> MathLevelBox 转换 (根据 DOM tag 映射到上述 6 种类型)
├── row.rs                  // MathRowBlock (mrow, math, mstyle, mphantom, merror, semantics, a)
├── token.rs                // MathTokenBlock (mi, mn, mo, mtext, ms, mspace)
├── script.rs               // MathScriptBlock (msub, msup, msubsup, munder, mover, munderover, mmultiscripts)
├── fraction.rs             // MathFractionBlock (mfrac)
├── root.rs                 // MathRootBlock (msqrt, mroot)
└── table.rs                // MathTableBlock (mtable, mtr, mtd)

#### **第 1 梯队：基础 & 根节点（优先引入）**

* **math**：根节点，控制 display (block/inline) 属性。  
* **mrow**：最基础的水平组容器（如同 MathML 里的 \<div\> / \<span\>）。  
* **mstyle**：样式覆盖容器。  
* **mphantom**：占位但不显示的容器（用于对齐）。

#### **第 2 梯队：Token 元素（处理字符与符号）**

* **mi**（Identifier）：变量（需实现单字母自动斜体）。  
* **mn**（Number）：数字。  
* **mo**（Operator）：算子（需要实现 stretchy 伸展、symmetric 对齐以及左右 padding/space）。  
* **mtext**（Text）：纯文本。  
* **ms**（String literal）：字符串字面量。  
* **mspace**：空白节点（需要解析 width, height, depth 属性）。

#### **第 3 梯队：脚本与上下标（Script Elements）**

* **msub**（下标）、**msup**（上标）、**msubsup**（上下标组合）。  
* **munder**（下附）、**mover**（上附）、**munderover**（上下附组合）。  
* **mmultiscripts** / **mprescripts** / **none**：前置/多重上下标（如化学式 $^{12}\_{6}\\text{C}$）。

#### **第 4 梯队：二维几何结构（Layout 核心重头戏）**

* **mfrac**（分式）：垂直排列分子分母 \+ 分式线。  
* **msqrt** / **mroot**（根号）：根号符号伸展与开方次数。  
* **mtable** / **mtr** / **mtd**（矩阵与表格）：类似于 HTML 矩阵表格布局。  
* **mpadded**：手动微调盒尺寸。  
* **merror**：错误信息包裹。

#### **第 5 梯队：语义、标注与交互（最后补充）**

* **semantics** / **annotation** / **annotation-xml**：语义附带（如嵌入 LaTeX 原码/Content MathML）。  
* **maction**：交互动作（如点击展开/折叠）。  
* **a (mathml a element)**：超链接。


# 2026-09-20

https://fred-wang.github.io/MathFonts/mozilla_mathml_test/?fontFamily=FiraMath

Tools/Scripts/run-webkit-tests --reset-results LayoutTests/imported/w3c/web-platform-tests/mathml/relations/html5-tree/

python3 -c '
import os
import re

def clean_cpp_code(code):
    """
    1. Yichu suoyou C / C++ zhu shi (// he /* ... */).
    2. Yichu C++ ziti chuan deng zigaidong.
    """
    # Yichu // danxing zhushi
    code = re.sub(r'//.*', '', code)
    # Yichu /* ... */ duoxing zhushi
    code = re.sub(r'/\*.*?\*/', '', code, flags=re.DOTALL)
    return code

def extract_api_from_file(file_path):
    with open(file_path, 'r', encoding='utf-8', errors='ignore') as f:
        raw_code = f.read()

    code = clean_cpp_code(raw_code)
    
    output_lines = []
    brace_depth = 0
    buffer = ""
    
    # Ci fa bianli C++ zi fu
    for line in code.splitlines():
        stripped = line.strip()
        if not stripped:
            continue

        # Zhui zong `{` he `}` de cengci (Brace Depth Tracking)
        open_braces = stripped.count('{')
        close_braces = stripped.count('}')

        # Dang brace_depth == 0 shi, shuyu Class/Struct/Enum/Namespace dingyi huozhe Danxing qianming
        if brace_depth == 0:
            # Guolv diao buxiangguan de `#include` he `#pragma`
            if stripped.startswith("#"):
                continue

            # Ruguo shi Class, Struct, Namespace, Enum de kaishi
            if any(stripped.startswith(k) for k in ["class", "struct", "namespace", "enum", "using", "typedef"]):
                output_lines.append(stripped)
            # Ruguo shi Han shu qianming (Danxing jiezhi `;`)
            elif stripped.endswith(";"):
                output_lines.append("  " + stripped)
            # Ruguo shi Duoxing hanshu qianming de yibu fen (zhi dao `{` huozhe `;`)
            else:
                buffer += " " + stripped
                if ";" in stripped:
                    output_lines.append("  " + buffer.strip())
                    buffer = ""
        
        # Ruguo dao le Namespace/Class neibu (cengci == 1)
        elif brace_depth == 1:
            # Tiqu Class neibu de gongyou/siyou fangfa (Meiyou hanshu ti)
            if stripped.endswith(";") and not ("=" in stripped and not "default" in stripped):
                output_lines.append("    " + stripped)
            elif stripped in ["public:", "protected:", "private:"]:
                output_lines.append("  " + stripped)

        # Gengxin da kuang hao cengci
        brace_depth += open_braces - close_braces
        if brace_depth < 0:
            brace_depth = 0

    return "\n".join(output_lines)


def process_directory(target_dir):
    result = []
    for root, _, files in os.walk(target_dir):
        for file in sorted(files):
            if file.endswith((".h", ".cc", ".cpp")):
                path = os.path.join(root, file)
                result.append("=" * 60)
                result.append(f"FILE: {path}")
                result.append("=" * 60)
                api = extract_api_from_file(path)
                result.append(api if api.strip() else "// No public API declarations found")
                result.append("\n")
    return "\n".join(result)

if __name__ == "__main__":
    target_path = "third_party/blink/renderer/core/sanitizer"
    output_file = "sanitizer_clean_api.txt"
    
    print(f"Extracting C++ APIs from {target_path}...")
    clean_api_text = process_directory(target_path)
    
    with open(output_file, "w", encoding="utf-8") as f:
        f.write(clean_api_text)
        
    print(f"Done! Clean APIs saved to {output_file}")
' > sanitizer_signatures.txt

git commit --amend --no-edit

git rebase --onto refactor/extract-anchor-element-utils main mathml-a-element

git rebase --abort
git reset --hard origin/main

# 2026-09-17

git fetch origin

git branch --format="%(refname:short)" | xargs -I {} git rebase --onto origin/main origin/main {}

mkdir fuzz/corpus_fast
cargo +nightly fuzz run servo_parse_html fuzz/corpus_fast/ fuzz/corpus/ -- -merge=1 -max_len=65536

bg

disown -h %1

ASAN_OPTIONS="detect_leaks=0" cargo +nightly fuzz run servo_parse_html corpus/ -- -rss_limit_mb=16384 -reload=10 -jobs=1000 -workers=2 -dict=html.dict -timeout=10 -ignore_timeouts=1 -fork=workers

ASAN_OPTIONS="detect_leaks=0" cargo +nightly fuzz run servo_parse_html fuzz/corpus/ -- -rss_limit_mb=16384 -reload=10 -jobs=1000 -workers=2 -dict=fuzz/html.dict -timeout=10 -ignore_timeouts=1

export RUST_LOG=servo::layout=debug,webrender=info

ASAN_OPTIONS="detect_leaks=0" cargo +nightly fuzz run fuzz_parse_serilize /home/a17/tannalwork/projects/servo/fuzz/corpus/ -- -rss_limit_mb=16384 -reload=1 -jobs=1000 -workers=2 -dict=fuzz/html.dict -timeout=10 -ignore_timeouts=1

ASAN_OPTIONS="detect_leaks=0" cargo +nightly fuzz run servo_parse_html fuzz/corpus/ -- -rss_limit_mb=16384 -reload=1 -jobs=1000 -workers=2 -dict=fuzz/html.dict -timeout=10 -ignore_timeouts=1

ASAN_OPTIONS="detect_leaks=0" cargo +nightly fuzz run servo_parse_html fuzz/corpus_min fuzz/corpus -- -max_len=8192 -merge=1

ASAN_OPTIONS="detect_leaks=0" cargo +nightly fuzz run servo_parse_html fuzz/corpus/ -- -rss_limit_mb=16384 -reload=1 -jobs=4 -workers=4 -dict=html.dict


for f in *; do [ -f "$f" ] && echo -e "\n=== $f ===" && cat "$f"; done

llama serve -m Qwen3.5-27B-Q4_K_M.gguf -c 16384 -np 1 -fa on --ctx-size 46500

llama serve \
  -m Qwen3.5-27B-Q4_K_M.gguf \
  -ngl 99 \
  -fa on \
  -c 16384 \
  -np 2 \
  -b 2048 \
  -ub 1024 \
  -ctk q8_0 \
  -ctv q8_0 \

llama serve -m Qwen3.5-27B-Q4_K_M.gguf -c 16384 -np 2 -fa --ctx-size 46500

llama serve -m Qwen3.5-27B-Q4_K_M.gguf

cd fuzz
cargo +nightly fuzz tmin html_serializer artifacts/html_serializer/crash-9630f9671d3649f0d691564a899081cb42617a66

Q4_K_M.

llama serve -hf unsloth/Qwen3.5-27B-GGUF:Q4_K_M

curl -i -X PUT "http://127.0.0.1:9090/proxies/一元机场" \
     -H "Content-Type: application/json" \
     -d '{"name": "🇭🇰香港 03 | 高级专线"}'

curl -s "http://127.0.0.1:9090/proxies/一元机场" | jq '{group: .name, current_node: .now}'


tar -C fuzz/corpus/fuzz_document_parse -cf - . | tar -C fuzz/corpus/fuzz_parse_serilize -xf -

ASAN_OPTIONS="detect_leaks=0" cargo +nightly fuzz run html_serializer fuzz/corpus/servo_parse_html/   -- -jobs=4 -workers=4


cp third_party/blink/web_tests/platform/linux/external/wpt/sanitizer-api/sanitizer-*-expected.txt \
   third_party/blink/web_tests/external/wpt/sanitizer-api/

git rm -r third_party/blink/web_tests/platform/*/external/wpt/sanitizer-api/

git add third_party/blink/web_tests/external/wpt/sanitizer-api/*-expected.txt

tannal@desktop:~/tannalwork/projects/chromium/src$ third_party/blink/tools/blink_tool.py rebaseline-cl --no-trigger-jobs --builders "linux-rel,mac-rel,win-rel"

third_party/blink/tools/blink_tool.py rebaseline-cl

Tools/Scripts/import-w3c-tests web-platform-tests/mathml-aam/

git fetch origin
git branch --format="%(refname:short)" | xargs -I {} git rebase --onto origin/master origin/master {}


osascript -e 'tell application "Terminal" to do script "cd /Users/mtan/tannalwork/projects/wpt && ./wpt run firefox mathml-aam/ --no-headless"'
osascript -e 'tell application "Terminal" to do script "cd /Users/mtan/tannalwork/projects/wpt && ./wpt run chrome mathml-aam/ --no-headless"'

CC=clang CXX=clang++ ./Tools/Scripts/build-webkit --gtk --debug

Tools/Scripts/analyze-safer-cpp \
  --clang $(which clang++) \
  --compile-commands WebKitBuild/GTK/Debug/compile_commands.json \
  Source/WebCore/html/HTMLFormElement.cpp

UncountedCallArgsChecker

Tools/Scripts/analyze-safer-cpp --compile-commands WebKitBuild/Debug/compile_commands.json Source/WebCore/html/HTMLFormElement.cpp --clang /usr/lib/ccache/clang++

_venv3/

open -a Terminal

# 2026-09-16

Tools/Scripts/build-webkit --debug --cmake \
  --cmakeargs="-DCMAKE_EXPORT_COMPILE_COMMANDS=ON"

hdiutil attach /System/Library/AssetsV2/com_apple_MobileAsset_MetalToolchain/058e1b31129b642e40598a87b55aa54b2a29e538.asset/AssetData/Restore/022-21521-014.dmg

mkdir -p ~/Library/Developer/Toolchains/

cp -R /Volumes/Metal*/Metal.xctoolchain ~/Library/Developer/Toolchains/

hdiutil detach /Volumes/Metal*

Tools/Scripts/analyze-safer-cpp Source/WebCore/html/HTMLFormElement.cpp

/Users/mtan/homebrew/bin/python3

curl -i -X PUT "http://127.0.0.1:9090/proxies/FSCloud" \
     -H "Content-Type: application/json" \
     -d '{"name": "美国-HY2-32"}'

curl -i -X PUT "http://127.0.0.1:9090/proxies/FSCloud" \
     -H "Content-Type: application/json" \
     -d '{"name": "日本-HY2-47"}'

日本

288 72

curl -i -X PUT "http://127.0.0.1:9090/proxies/FSCloud" \
     -H "Content-Type: application/json" \
     -d '{"name": "美国-TROJAN-53"}'

# 2026-09-15

add_completion_callback((tests, status) => console.log(tests)); 

Reading a little bit of the `html5ever` readme and examples.
For `html5ever` to work correctly, it requires a separate dom implementation along with the parser.
Path 1 is providing a dom implementation and fuzzing the `html5ever` library.

Path 2 is to fuzz the servo dom implementation and the integration of the html5ever library.
This requires init JSContext, window, document correctly, then call `ServoParser::parse_html_document` or similar interface.
Do you have tips on how to initialize those object when writing the fuzzing target?
I was trying to find unitests in the servo codebase to get some idea, but it seems there are no such tests in the `components/script` directory.

Also the fuzzing target is outside the `script` crate (even the `servo` crate), but the target code needs to access to types defined in `script` crate
Is there a

./wpt run chrome mathml-aam/ --no-headless

git checkout -p main -- Source/WebCore/accessibility/AccessibilityMathMLElement.cpp

git show main:Source/WebCore/accessibility/AccessibilityMathMLElement.cpp | less

git stash push -p

./wpt run webkit mathml-aam/ --binary /host/home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Release/bin/MiniBrowser   --webdriver-binary /host/home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Release/bin/WebKitWebDriver --no-headless --webkit-port gtk 2>&1 | tee log.txt

CC=clang CXX=clang++ ./Tools/Scripts/build-webkit --gtk --release

git diff sanitizer-javascript-url@{3} sanitizer-javascript-url@{1}

if ((aSafe || !mJavascriptURLs) && !remove)

moz-phab submit --single --no-wip

./Tools/Scripts/build-webkit --release 2>&1 | tee build.log
./Tools/Scripts/build-webkit --debug 2>&1 | tee build.log

# 2026-09-14

[Weekly report 16]

Worked hours: 22h:45min

Tasks:

Create a refactoring PR in preparing for MathMLAnchorElement in WebKit. [1]

Resolve mathml-aam issue in WebKit, creating a WIP PR, need to wait for the WPT [2] [3]

Split the CSP tests into multiple variants, and finished the end to end navigation tests for sanitizer [4] [5]

Fixing a memory leak issue in coveraged based servo fuzzing and run a two instance each for one day [9]

More things written in the summary of the CE and Future work [10]

Next:

Will finish MathMLAnchorElement and a11y mappings for MathML elements in WebKit.

Will finish open patches in Chromium. [5] [6] [7] [8]

Start to implement MathML core in Servo, will support cotainer elements first (mrow, mpadded, mphatom etc)

Read the rust fuzz book, experiment with Structure-Aware Fuzzing

Links:

[1] https://phabricator.services.mozilla.com/D324577

[2] https://github.com/w3c/mathml-aam/issues/41

[2] https://github.com/WebKit/WebKit/pull/73957

[3] https://github.com/web-platform-tests/wpt/pull/62648

[4] https://chromium-review.googlesource.com/c/chromium/src/+/8181776

[5] https://chromium-review.googlesource.com/c/chromium/src/+/8212842

[6] https://chromium-review.googlesource.com/c/chromium/src/+/8015702

[7] https://chromium-review.googlesource.com/c/chromium/src/+/7992255

[8] https://chromium-review.googlesource.com/c/chromium/src/+/8011653

[9] https://github.com/tannal/servo/blob/fuzz/fuzz/fuzz_targets/servo_parse_html.rs

[10] https://notes.igalia.com/j6F9bUW2Qd2kU7xTdppRIA?view#Summary-of-the-CE-program

# 2026-09-13

./mach wpt testing/web-platform/tests/sanitizer-api/ --log-raw wpt.log
./mach wpt-update wpt.log

https://bugzilla.mozilla.org/show_bug.cgi?id=2062652

sanitize while parsing.

rm -rf ~/.mozbuild/srcdirs/firefox-662736400416/_virtualenvs/

git fetch origin
git branch --format="%(refname:short)" | xargs -I {} git rebase origin/main {}

mv ~/.config/Code/User/globalStorage/state.vscdb.bak ~/.config/Code/User/globalStorage/state.vscdb

mv ~/.config/Code/User/globalStorage/state.vscdb ~/.config/Code/User/globalStorage/state.vscdb.bak

sudo fc-cache -r -v

code firefox/ --verbose --disable-extensions 2>&1 | tee code.log

code --disable-extensions --new-window

Sanitizer: Add javascript: URL tests for all MathML elements

A minimal test for https://github.com/whatwg/html/pull/12592

The end to end tests that verify the navigation can not happen will come with https://chromium-review.googlesource.com/c/chromium/src/+/8212842

# 2026-09-12


      6s [remote] CXX obj/third_party/blink/renderer/bindings/core/v8/v8/v8_sanitizer.o obj/third_party/blink/renderer/bindings/core/v8/v8/v8_sanitizer.dwo
git checkout -b sanitizer-javascript-url origin/main
git branch --set-upstream-to=origin/main

```json
{
  "name": "a",
  "namespace": "http://www.w3.org/1998/Math/MathML",
  "attributes": [
    {
      "name": "href",
      "namespace": null
    },
    {
      "name": "hreflang",
      "namespace": null
    },
    {
      "name": "type",
      "namespace": null
    }
  ]
},
```

```js
const baseProbes = [
    '<a href="javascript:alert(1)"></a>',
    '<area href="javascript:alert(1)"></area>',
    '<button formaction="javascript:alert(1)"></button>',
    '<form action="javascript:alert(1)"></form>',
    '<input formaction="javascript:alert(1)"></input>',
    '<svg><a href="javascript:alert(1)"></a></svg>',
    '<svg><a xlink:href="javascript:alert(1)"></a></svg>',
    '<svg><animate attributeName="href"></svg>',
    '<svg><animate attributeName="xlink:href"></svg>',
    '<svg><animateMotion attributeName="href"></svg>',
    '<svg><animateMotion attributeName="xlink:href"></svg>',
    '<svg><animateTransform attributeName="href"></svg>',
    '<svg><animateTransform attributeName="xlink:href"></svg>',
    '<svg><set attributeName="href"></svg>',
    '<svg><set attributeName="xlink:href"></svg>',
    '<a href="JaVaScRiPt:alert(1)"></a>',
    '<a href=" javascript:alert(1)"></a>',
    '<a href="&#10;javascript:alert(1)"></a>',
    '<a href="java&#9;script:alert(1)"></a>',
    '<svg><a xlink:href="java&#9;script:alert(1)"></a></svg>',
  ];

const mathmlProbes = Object.keys(MathMLFragments).flatMap(tag => [
    `<math><${tag} href="javascript:alert(1)"></${tag}></math>`,
    `<math><${tag} xlink:href="javascript:alert(1)"></${tag}></math>`
  ]);

const probes = [...baseProbes, ...mathmlProbes];
```

```html
<meta name="timeout" content="long">

<meta name="variant" content="?target=html">
<meta name="variant" content="?target=svg">
<meta name="variant" content="?target=mathml">
```



# 2026-09-11

ServoParser::parse_html_document

ASAN_OPTIONS="detect_leaks=0" cargo +nightly fuzz run html_parser_target   fuzz/corpus/servo_parse_html/   -- -jobs=4 -workers=4

# 2026-09-10


ASAN_OPTIONS="detect_leaks=0" cargo +nightly fuzz run html_parser_target   fuzz/corpus/servo_parse_html/   -- -jobs=4 -workers=4 -dict=fuzz/dicts/mathml.dict -use_value_profile=1

Xcode 26.3
Build version 17C529
swift-driver version: 1.127.15 Apple Swift version 6.2.4 (swiftlang-6.2.4.1.4 clang-1700.6.4.2)
Target: x86_64-apple-macosx26.0
/Applications/Xcode.app/Contents/Developer

xcodebuild -version
swift --version
xcode-select -p

sudo xcode-select -switch /Applications/Xcode.app

# 2026-09-08


Bug 2068934 - Support javascriptURLs in the configuration of sanitizer. r=tschuster,emilio

When javascriptURLs is set to false, unsafe methods will remove javascript URLs from the input.

In Safe methods javascript URLs always be removed regardless of config.

Implements https://github.com/whatwg/html/pull/12898

WPT: https://github.com/web-platform-tests/wpt/pull/62421


# 2026-09-07

git branch --set-upstream-to=origin/main

git checkout -p mathml-aam-mappings@{4} -- accessible/base/MathMLMarkupMap.inc

git diff mathml-aam-mappings@{4} mathml-aam-mappings@{1}

ASAN_OPTIONS="detect_leaks=0" cargo +nightly fuzz run servo_parse_html   fuzz/corpus/servo_parse_html/   -- -jobs=4 -workers=4 -dict=fuzz/dicts/mathml.dict -use_value_profile=1

LLVM_COV=~/.rustup/toolchains/nightly-x86_64-unknown-linux-gnu/lib/rustlib/x86_64-unknown-linux-gnu/bin/llvm-tools/llvm-cov

~/.rustup/toolchains/nightly-x86_64-unknown-linux-gnu/lib/rustlib/x86_64-unknown-linux-gnu/bin/llvm-tools/llvm-cov show \
  target/x86_64-unknown-linux-gnu/coverage/x86_64-unknown-linux-gnu/release/servo_parse_html \
  -instr-profile=/home/a17/tannalwork/projects/servo/fuzz/coverage/servo_parse_html/coverage.profdata \
  -format=html \
  -output-dir=./fuzz_coverage_report

ssh-keygen -t ed25519 -C "mtan@igalia.com" -f ~/.ssh/id_ed25519_igalia

ASAN_OPTIONS="detect_leaks=0" cargo +nightly fuzz coverage servo_parse_html fuzz/corpus/servo_parse_html/ 2>&1 | tee fuzz.log

ASAN_OPTIONS="detect_leaks=0" cargo +nightly fuzz run servo_parse_html \
  fuzz/corpus/servo_parse_html/ \
  -- -jobs=4 -workers=4 -dict=fuzz/mathml.dict

git rebase-update
git rebase-update -n

[meta] Implement atomic moveBefore() API

  imported/w3c/web-platform-tests/dom/nodes/moveBefore/moveBefore-iframe-crash.html [ Timeout ]
  imported/w3c/web-platform-tests/dom/nodes/moveBefore/moveBefore-legend-input-crash.html [ Timeout ]
  imported/w3c/web-platform-tests/dom/nodes/moveBefore/moveBefore-range-iframe-crash.html [ Timeout ]
  imported/w3c/web-platform-tests/dom/nodes/moveBefore/moveBefore-subframe-count-crash.html [ Timeout ]

    - 'DOMAIN-SUFFIX,webkit.org,FSCloud'
    - 'DOMAIN-KEYWORD,webkit,FSCloud'

Tools/Scripts/run-webkit-tests --reset-results LayoutTests/imported/w3c/web-platform-tests/dom

[Weekly report 15]

Worked hours: 31h:00min

Tasks:

Implemented javascriptUrls configuration in the sanitizer api in Firefox and Chromium [1]

The patch mapping all MathML elements to specific role on Mac and Linux in Firefox landed [2]

Write a test for MathML A to verify the default configuration and a end to end test [3]

Next:

I will mostly working on MathMLAnchorElement and a11y mappings for MathML elements in the last 30+ hours.

Some PRs still not merged, will devote some time make sure they get reviewed, fixing the CI and merged.[4] [5] [6] [7] [8]

There are many TODOs can't be completed on time, so I keep them in the note, sorry! :-) [9]

I also drafted a summary of the CE program in the same note [10]

Links:

[1] https://phabricator.services.mozilla.com/D324577

[2] https://phabricator.services.mozilla.com/D319703

[3] https://github.com/web-platform-tests/wpt/pull/62648

[4] https://chromium-review.googlesource.com/c/chromium/src/+/8015702

[5] https://chromium-review.googlesource.com/c/chromium/src/+/8181776

[6] https://chromium-review.googlesource.com/c/chromium/src/+/8253691

[7] https://chromium-review.googlesource.com/c/chromium/src/+/7992255

[8] https://chromium-review.googlesource.com/c/chromium/src/+/8212842

[9] https://notes.igalia.com/j6F9bUW2Qd2kU7xTdppRIA?view#Future-work

[10] https://notes.igalia.com/j6F9bUW2Qd2kU7xTdppRIA?view#Summary-of-the-CE-program

# 2026-09-03

scp -J igalia.com mtan@buildbox4.local.igalia.com:/home/igalia/mtan/tannalwork/projects/servo/fuzz/corpus.tar.gz /home/tannal/tannalwork/projects/servo/fuzz/


# 2026-09-03

Tools/Scripts/run-webkit-tests LayoutTests/imported/w3c/web-platform-tests/resource-timing/ping-rt-entries.html

rm -rf Tools/Scripts/libraries/autoinstalled

Bug 2067526 - Avoid integer overflow when layouting mpadded using voffset or lspace. r=emilio,fredw,layout-reviewers

Proof 2 still pass without this patch, not sure it's because of UB or the value get clamped elsewhere.

We should get more offset when the container is bigger when using the same percentage, this match Chrome and WebKit.

But in Firefox, the offset is the same.

[Point 4: Child Positioning] ascent(4860) - voffset(-2147483648)

-2147478788

-1073736963

[Point 4: Child Positioning] ascent(4860) - voffset(1073741823)
-1073736963
-1073741823

# 2026-09-02

```
// FIXME: This is different from the current MathML core spec.
// We should move attributes below to HyperlinkElementUtils mixin
// once we are ready to share the mixin with HTML and SVG anchor element.
// We have these attributes temporarily in MathMLAnchorElement.idl for now.
```

./Tools/Scripts/build-webkit --release 2>&1 | tee build.log
./Tools/Scripts/build-webkit --debug 2>&1 | tee build.log

cat build.log | grep -i "error:"

git fetch origin
git branch --format="%(refname:short)" | grep -v "^main$" | xargs -I {} git rebase --onto origin/main origin/main {}

./mach wpt testing/web-platform/tests/mathml/relations/html5-tree/ --log-raw wpt.log
./mach wpt-update wpt.log


# 2026-09-01

./mach wpt-update wpt.log

git diff --name-only HEAD~1

git diff HEAD~1

# 2026-09-01

nscoord childY = NSCoordSaturatingSubtract(aDesiredSize.BlockStartAscent(), voffset, 0);
  PositionRowChildFrames(dx, childY);

- nscoord dx = (isRTL ? width - initialWidth - lspace : lspace);
+ nscoord dx = lspace;
+ if (isRTL) {
+   nscoord widthDiff = NSCoordSaturatingSubtract(width, initialWidth, 0);
+   dx = NSCoordSaturatingSubtract(widthDiff, lspace, 0);
+ }

# 2026-08-31

[Weekly report 14]

Worked hours: 15h:15min

Tasks:

Investigate the mapping of mphantom with the reviewer in Firefox,

We will map it like mrow when user make it visible for now in Firefox [1]

Created a new bug for referrerPolicy parsing in Firefox, we should parse the value on those elements support referrerpolicy

not on all elements in the base class [2]

Submit a patch to clamp user input in order to avoid integer overflow [3]

Resync `dom` directory to get `dom/lists/DOMTokenList-coverage-for-attributes.html` in WebKit [4] [5]

Next:

Fixing the aamtests runner in Chromium and WebKit enabling them to run the new aam WPT

Fix up the mathml-aam spec, make the tests/spec/implementations align on all three engines/platforms

Fix ATKTable not implemented in Chromium on Linux

Investigate a11y mappings of MathML `<a>` element on Windows

Links:

[1] https://phabricator.services.mozilla.com/D319703

[2] https://bugzilla.mozilla.org/show_bug.cgi?id=2068544

[3] https://phabricator.services.mozilla.com/D323149

[4] https://bugs.webkit.org/show_bug.cgi?id=323576

[5] https://github.com/WebKit/WebKit/pull/73383

# 2026-08-29

[Sanitizer] A WPT to verify stripping of unsafe attributes for MathML a element

Add a WPT test to verify sanitization of javascript: URLs, and stripping of restricted attributes like target, download, and referrerpolicy etc.

Spec change: https://github.com/whatwg/html/pull/12592

Bug: 510487697
Change-Id: I1fddafd008713c454a0cb3c0061e817d5f42d338

# 2026-08-28

./third_party/blink/tools/run_web_tests.py -t Default /home/tannal/tannalwork/projects/chromium/src/third_party/blink/web_tests/external/wpt/sanitizer-api/sanitizer-javascript-url.html third_party/blink/web_tests/external/wpt/sanitizer-api/sanitizer-mathml-a.html

0:06.57 GECKO(31135) must wait for focus in content

# 2026-08-27

Services.prompt.alert(null, "Debug", "Pausing test for debugging...");

./mach test accessible/tests/browser/atk/browser_mathml.js --jsdebugger

<annotation id="test">

<ms id="test">

<mtext id="test">

<a id="test"> (无 href)

<a id="test" onclick="...">

[AX_DEBUG] IGNORED! ID: 'test-a-nohref', Tag: 'a', Role: 71, Reason: isIgnoredElementWithinMathTree == true
[AX_DEBUG] IGNORED! ID: 'test-a-nohref', Tag: 'a', Role: 71, Reason: isIgnoredElementWithinMathTree == true
[AX_DEBUG] IGNORED! ID: 'test-a-nohref', Tag: 'a', Role: 71, Reason: isIgnoredElementWithinMathTree == true
[AX_DEBUG] IGNORED! ID: 'test-a-nohref', Tag: 'a', Role: 71, Reason: isIgnoredElementWithinMathTree == true
[AX_DEBUG] IGNORED! ID: 'test-a-nohref', Tag: 'a', Role: 71, Reason: isIgnoredElementWithinMathTree == true
[AX_DEBUG] IGNORED! ID: 'test-a-nohref', Tag: 'a', Role: 71, Reason: isIgnoredElementWithinMathTree == true

[AX_DEBUG] IGNORED! ID: 'test-ms', Tag: 'ms', Role: 104, Reason: defaultObjectInclusion::IgnoreObject
[AX_DEBUG] IGNORED! ID: 'test-ms', Tag: 'ms', Role: 104, Reason: defaultObjectInclusion::IgnoreObject
[AX_DEBUG] IGNORED! ID: 'test-ms', Tag: 'ms', Role: 104, Reason: defaultObjectInclusion::IgnoreObject
[AX_DEBUG] IGNORED! ID: 'test-ms', Tag: 'ms', Role: 104, Reason: defaultObjectInclusion::IgnoreObject
[AX_DEBUG] IGNORED! ID: 'test-ms', Tag: 'ms', Role: 104, Reason: defaultObjectInclusion::IgnoreObject

[AX_DEBUG] IGNORED! ID: 'test-mtext', Tag: 'mtext', Role: 104, Reason: defaultObjectInclusion::IgnoreObject
[AX_DEBUG] IGNORED! ID: 'test-mtext', Tag: 'mtext', Role: 104, Reason: defaultObjectInclusion::IgnoreObject
[AX_DEBUG] IGNORED! ID: 'test-mtext', Tag: 'mtext', Role: 104, Reason: defaultObjectInclusion::IgnoreObject
[AX_DEBUG] IGNORED! ID: 'test-mtext', Tag: 'mtext', Role: 104, Reason: defaultObjectInclusion::IgnoreObject
[AX_DEBUG] IGNORED! ID: 'test-mtext', Tag: 'mtext', Role: 104, Reason: defaultObjectInclusion::IgnoreObject


[AX_DEBUG] IGNORED! ID: 'test-annotation', Tag: 'annotation', Role: 104, Reason: defaultObjectInclusion::IgnoreObject
[AX_DEBUG] IGNORED! ID: 'test-annotation', Tag: 'annotation', Role: 104, Reason: defaultObjectInclusion::IgnoreObject
[AX_DEBUG] IGNORED! ID: 'test-annotation', Tag: 'annotation', Role: 104, Reason: defaultObjectInclusion::IgnoreObject

./Tools/Scripts/run-minibrowser --gtk --release
./Tools/Scripts/build-webkit --debug 2>&1 | tee build.log

2>&1 | tee wpt.log

git diff mathml-a-element@{3} mathml-a-element@{0}

./Tools/Scripts/build-webkit --gtk --release

ASAN_OPTIONS="detect_leaks=0" cargo +nightly fuzz run servo_parse_html fuzz/corpus/servo_parse_html/ -- -jobs=4 -workers=4

rm -rf Tools/Scripts/libraries/autoinstalled

./mach test accessible/tests/browser/mac/browser_mathml.js accessible/tests/browser/role/browser_mathml_roles.js

moz-phab patch D319703 --apply-to HEAD --force

git checkout -p HEAD~1 -- accessible/base/nsAccessibilityService.cpp

# 2026-08-25

Tools/Scripts/run-webkit-tests --reset-results LayoutTests/imported/w3c/web-platform-tests/resource-timing/ping-rt-entries.html

./mach test accessible/tests/browser/mac/browser_mathml.js accessible/tests/browser/role/browser_link_roles.js accessible/tests/browser/role/browser_mathml_roles.js accessible/tests/mochitest/elm/test_MathMLSpec.html

moz-phab patch D319703 --apply-to origin/main
moz-phab patch D319703 --apply-to HEAD

echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc

xcodebuild -downloadComponent MetalToolchain

cat build.log | grep -i "error:"

git reset --hard HEAD
git clean -fd

git checkout -b mathml-aam-mappings


./Tools/Scripts/build-webkit --release 2>&1 | tee build.log

./Tools/Scripts/build-webkit --release

```
# 将系统 Keychain 导出的证书合并/覆盖到 Homebrew OpenSSL 根证书位置
security find-certificate -a -p /Library/Keychains/System.keychain > ~/homebrew/etc/openssl@3/cert.pem
security find-certificate -a -p /System/Library/Keychains/SystemRootCertificates.keychain >> ~/homebrew/etc/openssl@3/cert.pem
```


./mach lint --warnings --outgoing

export PIP_CERT="/etc/ssl/cert.pem"

cargo +nightly fuzz cmin servo_parse_html fuzz/corpus/servo_parse_html/

./mach wpt referrer-policy/gen/ --include "*svg-a-tag*"

git diff HEAD origin/main -- dom/base/nsContentUtils.cpp
git diff origin/main -- dom/base/Element.cpp

MathMLAnchorElement.h

```
FABE72EE1059C1EB00D889A1 /* MathMLAnchorElement.h */ = {isa = PBXFileReference; fileEncoding = 4; lastKnownFileType = sourcecode.c.h; path = MathMLAnchorElement.h; sourceTree = "<group>"; };
		FABE72EE1059C1EB00D889A2 /* MathMLAnchorElement.cpp */ = {isa = PBXFileReference; fileEncoding = 4; lastKnownFileType = sourcecode.cpp.cpp; path = MathMLAnchorElement.cpp; sourceTree = "<group>"; };
		
```

```
FABE72F51059C1EB00D889A1 /* MathMLAnchorElement.h in Headers */ = {isa = PBXBuildFile; fileRef = FABE72EE1059C1EB00D889A1 /* MathMLAnchorElement.h */; settings = {ATTRIBUTES = (Private, ); }; };
		FABE72F51059C1EB00D889A2 /* MathMLAnchorElement.cpp in Sources */ = {isa = PBXBuildFile; fileRef = FABE72EE1059C1EB00D889A2 /* MathMLAnchorElement.cpp */; };
		FABE72F51059C1EB00D889A3 /* JSMathMLAnchorElement.h in Headers */ = {isa = PBXBuildFile; fileRef = FABE72EE1059C1EB00D889A3 /* JSMathMLAnchorElement.h */; settings = {ATTRIBUTES = (Private, ); }; };
		FABE72F51059C1EB00D889A4 /* JSMathMLAnchorElement.cpp in Sources */ = {isa = PBXBuildFile; fileRef = FABE72EE1059C1EB00D889A4 /* JSMathMLAnchorElement.cpp */; };
		FABE72F51059C1EB00D889A6 /* AnchorElementUtils.h in Headers */ = {isa = PBXBuildFile; fileRef = FABE72EE1059C1EB00D889A6 /* AnchorElementUtils.h */; settings = {ATTRIBUTES = (Private, ); }; };
		FABE72F51059C1EB00D889A7 /* AnchorElementUtils.cpp in Sources */ = {isa = PBXBuildFile; fileRef = FABE72EE1059C1EB00D889A7 /* AnchorElementUtils.cpp */; };
		
```

<!-- webkit-test-runner [ runSingly=true AccessibilityTextStitchingEnabled=false ] -->

git show --format="" --name-only

let doc = content.document;
const console = content.window.console;
console.log(doc.body.innerHTML);

NS_ConvertUTF16toUTF8(content->AsElement()->NodeInfo()->NodeName().get()).get()

await BrowserTestUtils.browserLoaded(gBrowser.selectedBrowser);

const console = content.window.console;
console.log("DEBUG contentTask String:\n", contentTask);

git branch --format="%(refname:short)" | grep -v "^main$" | xargs -I {} git rebase --onto origin/main origin/main {}

git stash push -u -m "backup-mathml-class-approach" -- accessible/mathml/ accessible/moz.build accessible/base/moz.build accessible/base/MathMLMarkupMap.inc


# 2026-08-24

ElementsInlines

[Weekly report 13]

Worked hours: 25h:45min

Tasks:

Wrote browser a11y tests for the MathML role mapping patch in firefox [1]

Fixed the CI for mac and ios for the MathMLAnchorElement IDL PR in WebKit [2]

Prototype a a11y mapping PR for WebKit, adding a11y role mapping for MathML a element and other elements in WebKit

The Linux part is mostly done, the next step is the mac part and adding tests for them

Split the WPT in sanitizer API for MathML a element to make the tests merge first [3]

Add a test to trigger click via tab and enter key and clean up some old CLs in Chromium [4] [5]

Next:

MathML and SVG anchor element don't respect to base element in the document in Chromium

Fix up the mathml-aam spec, make the tests/spec/implementations align on all three engines/platforms

Fix ATKTable not implemented in Chromium on Linux

See if need to rasing more coverage in mathml_anchor_element in Chromium

Links:

[1] https://phabricator.services.mozilla.com/D319703

[2] https://github.com/WebKit/WebKit/pull/71827

[3] https://chromium-review.googlesource.com/c/chromium/src/+/8212842

[4] https://chromium-review.googlesource.com/c/chromium/src/+/8253691

[5] https://chromium-review.googlesource.com/c/chromium/src/+/7992255

# 2026-08-21

0:04.50     raise URLError(err)
 0:04.50 urllib.error.URLError: <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate in certificate chain (_ssl.c:1082)>
 0:04.90 E ERROR: SDK version "26.2" is too old. Please upgrade to at least 26.5. Try updating your system Xcode.
 0:05.07 E *** Fix above errors and then restart with "./mach build"

patch -p1 < D319703.diff

pip3 install MozPhab --break-system-packages

moz-phab patch D319703

mkdir -p ~/homebrew && curl -L https://github.com/Homebrew/brew/tarball/master | tar xz --strip-components 1 -C ~/homebrew
echo 'export PATH="$HOME/homebrew/bin:$PATH"' >> ~/.zshrc
echo 'export HOMEBREW_PREFIX="$HOME/homebrew"' >> ~/.zshrc
echo 'export HOMEBREW_CELLAR="$HOME/homebrew/Cellar"' >> ~/.zshrc
echo 'export HOMEBREW_REPOSITORY="$HOME/homebrew"' >> ~/.zshrc

./mach bootstrap --application-choice="Firefox for Desktop"

sudo chown -R mtan /usr/local/Frameworks /usr/local/Homebrew /usr/local/bin /usr/local/etc /usr/local/etc/bash_completion.d /usr/local/include /usr/local/lib /usr/local/lib/pkgconfig /usr/local/opt /usr/local/sbin /usr/local/share /usr/local/share/aclocal /usr/local/share/doc /usr/local/share/info /usr/local/share/locale /usr/local/share/man /usr/local/share/man/man1 /usr/local/share/man/man3 /usr/local/share/man/man5 /usr/local/share/man/man7 /usr/local/share/man/man8 /usr/local/share/zsh /usr/local/share/zsh/site-functions /usr/local/var/homebrew/linked /usr/local/var/homebrew/locks /usr/local/var/log

sudo chmod -R u+w /usr/local/Homebrew /usr/local/bin /usr/local/share

```
PS C:\Users\tannal\tannalwork\projects\wpt> python .\wpt run chrome ./mathml-aam/ --binary "C:\Users\tannal\scoop\apps\chromium-dev\current\chrome.exe" --no-headless --binary-arg="--enable-blink-features=MathMLAnchorElement"
Running 4 tests in web-platform-tests

  ▶ Unexpected subtest result in /mathml-aam/aamtests/role/link.py:
  │ FAIL [expected PASS] test_ia2[mathml-link-without-href]
  │   → assert <POINTER(IAccessibleHyperlink) ptr=0x1ccc0c33d28 at 1ccc3660370> is None
  │
  │ self = <link.TestMathMLALink object at 0x000001CCC32C5350>, ia2 = <core-aam.aamtests.support.ia2_wrapper.Ia2Wrapper object at 0x000001CCC3620B90>
  │ session = <Session 0c80ef1836d1c4509242daf86f2b3a18>, inline = <function inline.<locals>.inline at 0x000001CCC34C4E00>, test_id = 'mathml-link-without-href'
  │ test_html = '<math><a id="test"><mtext>Link</mtext></a></math>'
  │
  │     def test_ia2(self, ia2, session, inline, test_id, test_html):
  │         session.url = inline(test_html)
  │         node = ia2.find_node("test", session.url)
  │
  │         if test_id == "mathml-link":
  │             assert ia2.get_role(node) == "ROLE_SYSTEM_LINK"
  │             assert ia2.get_hyperlink_interface(node) is not None
  │             msaa_state = ia2.get_msaa_state_list(node)
  │             assert "LINKED" in msaa_state
  │
  │         elif test_id == "mathml-link-with-onclick":
  │             assert ia2.get_role(node) == "ROLE_SYSTEM_LINK"
  │
  │         elif test_id == "mathml-link-without-href":
  │             assert ia2.get_role(node) == "ROLE_SYSTEM_GROUPING"
  │ >           assert ia2.get_hyperlink_interface(node) is None
  │ E           assert <POINTER(IAccessibleHyperlink) ptr=0x1ccc0c33d28 at 1ccc3660370> is None
  │ E            +  where <POINTER(IAccessibleHyperlink) ptr=0x1ccc0c33d28 at 1ccc3660370> = <bound method Ia2Wrapper.get_hyperlink_interface of <core-aam.aamtests.support.ia2_wrapper.Ia2Wrapper object at 0x000001CCC3620B90>>(<POINTER(IAccessible2_2) ptr=0x1ccc0c331a8 at 1ccc36e5eb0>)
  │ E            +    where <bound method Ia2Wrapper.get_hyperlink_interface of <core-aam.aamtests.support.ia2_wrapper.Ia2Wrapper object at 0x000001CCC3620B90>> = <core-aam.aamtests.support.ia2_wrapper.Ia2Wrapper object at 0x000001CCC3620B90>.get_hyperlink_interface
  │
  │ ia2        = <core-aam.aamtests.support.ia2_wrapper.Ia2Wrapper object at 0x000001CCC3620B90>
  │ inline     = <function inline.<locals>.inline at 0x000001CCC34C4E00>
  │ node       = <POINTER(IAccessible2_2) ptr=0x1ccc0c331a8 at 1ccc36e5eb0>
  │ self       = <link.TestMathMLALink object at 0x000001CCC32C5350>
  │ session    = <Session 0c80ef1836d1c4509242daf86f2b3a18>
  │ test_html  = '<math><a id="test"><mtext>Link</mtext></a></math>'
  │ test_id    = 'mathml-link-without-href'
  │
  └ mathml-aam\aamtests\role\link.py:80: AssertionError

Ran 4 tests finished in 10.1 seconds.
  • 3 ran as expected. 0 tests skipped.
  • 1 tests had unexpected subtest results
```

# 2026-08-21

git stash push -u -m "backup-mathml-class-approach" -- accessible/mathml/

git stash push -u -m "backup-mathml-class-approach" -p

git stash -u -m "backup-mathml-class-approach"

./wpt run chrome mathml-aam/ --binary /home/tannal/tannalwork/projects/chromium/src/out/Default/chrome --webdriver-binary /home/tannal/tannalwork/projects/chromium/src/out/Default/chromedriver --no-headless --binary-arg="--enable-blink-features=MathMLAnchorElement"

git push fork --force-with-lease

git fetch origin refs/changes/41/8253141/5

git show FETCH_HEAD:third_party/blink/web_tests/external/wpt/dom/lists/DOMTokenList-coverage-for-attributes.html

rm -rf ~/.config/chromium/Default/Sessions/

./wpt run chrome mathml-aam/ --binary /home/tannal/tannalwork/projects/chromium/src/out/Default/chrome --webdriver-binary /home/tannal/tannalwork/projects/chromium/src/out/Default/chromedriver --no-headless

git checkout -- agents/ docs/ net/ third_party/ v8/

MozWalkTheStack(stderr, CallerPC(), 10);

# 2026-08-20

./mach wpt referrer-policy/gen/ --include "*svg-a-tag*" --log-raw wpt.log

```diff
tannal@desktop:~/tannalwork/projects/firefox$ git diff accessible/mac/mozAccessible.mm
diff --git a/accessible/mac/mozAccessible.mm b/accessible/mac/mozAccessible.mm
index 5fd03dd68968..c2de271e6b32 100644
--- a/accessible/mac/mozAccessible.mm
+++ b/accessible/mac/mozAccessible.mm
@@ -391,6 +391,14 @@ static bool IsNonNativePopover(Accessible* aAccessible) {
 - (NSString*)moxSubrole {
   MOZ_ASSERT(mGeckoAccessible);
 
+  // For MathML a element, we always map the subrole to AXMathRow.
+  // The Link role has a nil Subrole by default, so override it here.
+  if (nsIContent* content = mGeckoAccessible->GetContent()) {
+    if (content->IsMathMLElement(nsGkAtoms::a)) {
+      return @"AXMathRow";
+    }
+  }
+
   // Deal with landmarks first
   // macOS groups the specific landmark types of DPub ARIA into two broad
   // categories with corresponding subroles: Navigation and region/container.
tannal@desktop:~/tannalwork/projects/firefox$ 
```

# 2026-08-19

Tools/Scripts/run-webkit-tests \
imported/w3c/web-platform-tests/resource-timing/nested-nav-fallback-timing.html \
imported/w3c/web-platform-tests/resource-timing/response-status-code.html

Tools/Scripts/run-webkit-tests \
  imported/w3c/web-platform-tests/resource-timing/initiator-type/picture.html \
  imported/w3c/web-platform-tests/resource-timing/initiator-type/style.html \
  imported/w3c/web-platform-tests/resource-timing/initiator-type/video.html

python import.py 2>&1 | tee log.txt 

Add role for some MathML elements 

Bug 2064615 - Add role for more MathML elements r=emilio, surkov, marcoz, fredw

This adds a11y role mappings of MathML a, ms, annotation, annotation-xml, mpadded, mphantom, mprescripts, mspace, none and semantics element.

Remove MATHML_STRING_LITERAL in favor of MATHML_TEXT, and AXSubrole for MATHML_TEXT should be AXMathText instead of AXMathRoot.

See https://github.com/w3c/mathml-aam/issues/41 for most of the added elements in details

For MathML a element, the preview of the spec is here:
https://deploy-preview-2844--wai-aria.netlify.app/mathml-aam/#el-a

Updated the tests


Note that annotation, annotation-xml, and mphantom not be exposed in a11y tree by default.

Not sure whether this will

./wpt run firefox mathml-aam/ --binary /home/tannal/tannalwork/projects/firefox/obj-x86_64-pc-linux-gnu/dist/bin/firefox --webdriver-binary /home/tannal/tannalwork/projects/firefox/obj-x86_64-pc-linux-gnu/dist/host/bin/geckodriver --no-headless


There are missing mappings on Linux and Mac for some MathML elements in firefox.

See the tables and discussions in https://github.com/w3c/mathml-aam/issues/41

The goal of this github issue is to fix all TBD entries in the mathml-aam spec on Linux and Mac (not windows).

We probably want to implement the latest mappings once we reach consensus about them.

Also note that we now have WPT for mathml-aam.

See https://github.com/web-platform-tests/wpt/pull/61018

rm -rf Tools/Scripts/libraries/autoinstalled/

# 2026-08-17

Tools/Scripts/git-webkit pr

Upstream commit: https://github.com/web-platform-tests/wpt/commit/4eeb06f9241da36ca3543dcbd25ce67727262238

Tools/Scripts/check-webkit-style

Resync `mathml` from WPT Upstream

https://bugs.webkit.org/show_bug.cgi?id=321996

Rebase WPT tests in the mathml/ directory.

Upstream commit: https://github.com/web-platform-tests/wpt/commit/4eeb06f9241da36ca3543dcbd25ce67727262238


MathML

Resource-timing
Upstream commit: https://github.com/web-platform-tests/wpt/commit/4eeb06f9241da36ca3543dcbd25ce67727262238

git show --format="" --name-only | xargs sed -i 's/[ \t]*$//'

git branch --set-upstream-to=mathml-a-referrerpolicy

Tools/Scripts/import-w3c-tests web-platform-tests/mathml/relations/html5-tree/

Tools/Scripts/import-w3c-tests web-platform-tests/mathml/

# 2026-08-15


Implement MathMLAnchorElement Web IDL support.

This align the MathMLAnchorElement with the HTMLAnchorElement and SVGAElement.

Extracted common attributes handling code to a new class `AnchorElementUtils`.

// 3.4.18 mspace -> Spec 规定 ATK "Not mapped"，但在 Gecko 里若需暴露或忽略：
// 如果规范要求映射，通常用 SECTION 或者直接忽略；若需挂载：
MARKUPMAP(mspace, New_HyperText, roles::SECTION)

moz-phab submit --single --no-wip HEAD~2

./wpt run firefox mathml-aam/ --binary /home/tannal/tannalwork/projects/firefox/obj-x86_64-pc-linux-gnu/dist/bin/firefox --webdriver-binary /home/tannal/tannalwork/projects/firefox/obj-x86_64-pc-linux-gnu/dist/host/bin/geckodriver --no-headless 2>&1 | tee log.txt

./wpt run webkit mathml-aam/ --binary /host/home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Release/bin/MiniBrowser   --webdriver-binary /host/home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Release/bin/WebKitWebDriver  --webkit-port gtk

annotation, annotation-xml, mprescripts, mspace, none, html-link-without-href

Mac OS

| MathML element | Chromium | Firefox | Safari/WebKit | Current Spec | Suggested |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `<mspace>` | `AXGroup`/`AXEmptyGroup` | Not mapped | `AXGroup`/`AXEmptyGroup` | `TBD`/`TBD` | `AXGroup` / `AXEmptyGroup` |
| `<none>` | `AXGroup`/`AXMathRow` | Not mapped | `AXGroup`/`AXEmptyGroup` | `AXGroup`/`TBD` | `AXGroup` / `AXMathRow` |
| `<annotation>` | `AXGroup`/`AXMathText` | Not mapped | Not mapped | `AXGroup`/`TBD` | `AXGroup` / `AXStaticText` |
| `<annotation-xml>` | `AXGroup`/`AXMathRow` | Not mapped | `AXGroup`/`AXMathRow` | `AXGroup`/`TBD` | `AXGroup` / `AXMathRow` |
| `<maction>` | `AXGroup`/`AXMathRow` | `AXGroup`/`Unknown` | `AXGroup`/`AXMathRow` | `AXGroup`/`TBD` | `AXGroup` / `AXMathRow` |
| `<mpadded>` | `AXGroup`/`AXMathRow` | Not mapped | `AXGroup`/`AXMathRow` | `AXGroup`/`TBD` | `AXGroup` / `AXMathRow` |
| `<mprescripts>` | `AXGroup`/`AXMathRow` | Not mapped | `AXGroup`/`AXEmptyGroup` | `TBD`/`TBD` | `AXGroup` / `AXMathRow` or `AXEmptyGroup` |
| `<ms>` | `AXGroup`/`nil` | `AXGroup`/`Uknown` | `AXGroup`/`AXMathText` | `AXGroup`/`nil` | `AXGroup` / `AXMathText` |
| `<semantics>` | `AXGroup`/`AXMathRow` | Not mapped | `AXGroup`/`AXMathRow` | `AXGroup`/`TBD` | `AXGroup` / `AXMathRow` |

Linux


| MathML element | Chromium | Firefox | WebKit | Current Spec | Suggested |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `<mspace>` | `ROLE_SECTION` | Not mapped | Not mapped | Not mapped | `ROLE_SECTION` | `ROLE_SECTION` |
| `<none>` | `ROLE_SECTION` | `ROLE_SECTION` | `ROLE_PANEL` | `ROLE_SECTION` | `ROLE_SECTION` |
| `<annotation>` | `ROLE_STATIC` | Not mapped | Not mapped | `ROLE_STATIC`| `ROLE_STATIC`|
| `<annotation-xml>` | `ROLE_SECTION` | Not mapped | Not mapped | `ROLE_SECTION` | `ROLE_SECTION` |
| `<maction>` | `ROLE_SECTION` | `ROLE_SECTION` | `ROLE_PANEL` | `ROLE_SECTION` | `ROLE_SECTION` |
| `<mpadded>` | `ROLE_SECTION` | Not mapped | `ROLE_PANEL` | `ROLE_SECTION` | `ROLE_SECTION` |
| `<mprescripts>` | `ROLE_SECTION` | `ROLE_SECTION` | `ROLE_PANEL` | `ROLE_SECTION` | `ROLE_SECTION` |
| `<ms>` | `ROLE_STATIC` | `ROLE_STATIC` | `ROLE_STATIC` | `ROLE_STATIC` | `ROLE_STATIC` |
| `<semantics>` | `ROLE_SECTION` | Not mapped | `ROLE_PANEL` | `ROLE_SECTION` | `ROLE_SECTION` |


sed -i 's/[ \t]*$//' $(git diff --name-only --staged)

# 1. 提交当前的修改为针对 Part 3 的临时 fixup commit
git add .
git commit --fixup cfd8d97f79294b27589ebf7c66d956d1d2b51ae0

# 2. 自动把修改融合进目标 commit（无需手动修改文本文件）
git rebase -i --autosquash 7fcb59da46f13b41f8150dcf2b6e2fce32d6214c~1

They are in the spec (in the paragraph before the IDL) , but not in the IDL definition, here are some background:

The `download`, `ping`, `rel`, `relList` and `referrerPolicy` attribute will be defined in the mixin `HyperlinkElementUtils` which will shared by HTML, SVG, and MathML anchor elements eventually. [1]

It's not in the current spec and this patch because SVG a element is not ready for sharing `HyperlinkElementUtils` mixin. 
There is a plan to support `HyperlinkElementUtils` for SVG a element.[2]

For this file, most of the attributes is copied from `HTMLAnchorElement.webidl`.

[1] https://github.com/w3c/mathml-core/pull/326
[2] https://github.com/w3c/svgwg/pull/1052

| MathML 元素 | 目前 Chromium 实际行为 | W3C 规范/Issue 状态 (Issue #41) | Firefox (Gecko) / WebKit 预期行为 | 是否容易达成 Consensus (共识) | 建议的标准映射方案 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `<mspace>` | `ROLE_SECTION` | 缺失 `ATKRole` 与 `ATKAttribute` | 倾向于视为空白组/忽略节点或 `ROLE_SECTION` | ⚠️ 中等 (有分歧) | `ROLE_SECTION`（或设置 `AXEmptyGroup` 对应的隐式映射） |
| `<none>` | `ROLE_SECTION` | W3C 提议在 MathML-AAM 中移除此元素 spec [1] | 纯结构占位符，不应暴露给 Screen Reader | ✅ 极高 (易达成共识) | 从 Accessibility Tree 中移除（或映射为通用的无语义 group/section） |
| `<annotation>` | `ROLE_STATIC` | 缺少明确子角色定义 | 视文本/代码类型暴露为 `ROLE_STATIC` 或 `ROLE_SECTION` | ✅ 较高 | `ROLE_STATIC` (当作为纯文本/公式文本时) |
| `<annotation-xml>` | `ROLE_SECTION` | 缺少明确子角色定义 | 包裹复杂 markup，暴露为 `ROLE_SECTION` | ✅ 较高 | `ROLE_SECTION` |
| `<maction>` | `ROLE_SECTION` | 缺少明确子角色定义 | 互动/切换容器，一般作为 `ROLE_SECTION` 或逻辑分组 | ✅ 较高 | `ROLE_SECTION` |
| `<mpadded>` | `ROLE_SECTION` | 缺少明确子角色定义 | 仅调整排版间距，语义上为 Row/Group | ✅ 极高 | `ROLE_SECTION` |
| `<mprescripts>` | `ROLE_SECTION` | 已有子 Issue #12 讨论中 | 标记前置上下标的分隔符，建议作为结构组 | ✅ 较高 | `ROLE_SECTION` |
| `<ms>` | `ROLE_STATIC` | 已有子 Issue #13 讨论中 | 字符串字面量，应作为静态文本 | ✅ 极高 | `ROLE_STATIC` |
| `<semantics>` | `ROLE_SECTION` | 缺少明确子角色定义 | 容器节点，包裹主要公式和注解 | ✅ 极高 | `ROLE_SECTION` |


# 2026-08-13



| MathML 元素 / 测试项 | ATSPI Role | 特殊接口 / 属性 (Interfaces / Attributes) | 状态 |
| :--- | :--- | :--- | :--- |
| `annotation` | `ROLE_STATIC` | `tag: annotation` | ✅ PASS |
| `annotation-xml` | `ROLE_SECTION` | `tag: annotation-xml` | ✅ PASS |
| `maction` | `ROLE_SECTION` | `tag: maction` | ✅ PASS |
| `math` | `ROLE_MATH` | `tag: math` | ✅ PASS |
| `merror` | `ROLE_SECTION` | `tag: merror` | ✅ PASS |
| `mfrac` | `ROLE_MATH_FRACTION` | `tag: mfrac` | ✅ PASS |
| `mi` | `ROLE_STATIC` | `tag: mi` | ✅ PASS |
| `mmultiscripts` | `ROLE_SECTION` | `tag: mmultiscripts` | ✅ PASS |
| `mn` | `ROLE_STATIC` | `tag: mn` | ✅ PASS |
| `mo` | `ROLE_STATIC` | `tag: mo` | ✅ PASS |
| `mover` | `ROLE_SECTION` | `tag: mover` | ✅ PASS |
| `mpadded` | `ROLE_SECTION` | `tag: mpadded` | ✅ PASS |
| `mphantom` | `ROLE_SECTION` | `tag: mphantom` | ✅ PASS |
| `mprescripts` | `ROLE_SECTION` | `tag: mprescripts` | ✅ PASS |
| `mroot` | `ROLE_MATH_ROOT` | `tag: mroot` | ✅ PASS |
| `mrow` | `ROLE_SECTION` | `tag: mrow` | ✅ PASS |
| `ms` | `ROLE_STATIC` | `tag: ms` | ✅ PASS |
| `mspace` | `ROLE_SECTION` | `tag: mspace` | ✅ PASS |
| `msqrt` | `ROLE_MATH_ROOT` | `tag: msqrt` | ✅ PASS |
| `mstyle` | `ROLE_SECTION` | `tag: mstyle` | ✅ PASS |
| `msub` | `ROLE_SECTION` | `tag: msub` | ✅ PASS |
| `msubsup` | `ROLE_SECTION` | `tag: msubsup` | ✅ PASS |
| `msup` | `ROLE_SECTION` | `tag: msup` | ✅ PASS |
| `mtable` | `ROLE_TABLE` | 缺失 `AtkTable` 接口 | ❌ FAIL |
| `mtd` | `ROLE_TABLE_CELL` | `tag: mtd` | ✅ PASS |
| `mtext` | `ROLE_STATIC` | `tag: mtext` | ✅ PASS |
| `mtr` | `ROLE_TABLE_ROW` | `tag: mtr` | ✅ PASS |
| `munder` | `ROLE_SECTION` | `tag: munder` | ✅ PASS |
| `munderover` | `ROLE_SECTION` | `tag: munderover` | ✅ PASS |
| `none` | `ROLE_SECTION` | `tag: none` | ✅ PASS |
| `semantics` | `ROLE_SECTION` | `tag: semantics` | ✅ PASS |
| `<a>` (with `href`) | `ROLE_SECTION` (期望 `ROLE_LINK`) | 缺失 Hyperlink 接口 | ❌ FAIL |
| `<a>` (with `onclick` only) | `ROLE_SECTION` (期望 `ROLE_LINK`) | - | ❌ FAIL |
| `<a>` (without `href`) | `ROLE_SECTION` | `tag: a` | ✅ PASS |


On Linux

git branch --set-upstream-to=mathml-a-rel

git checkout -b mathml-a-keydown mathml-a-rel

./wpt run chrome mathml-aam/ --no-headless
./wpt run chrome mathml/relations/html5-tree/href-navigation.html
./wpt run firefox mathml-aam/ --no-headless
./wpt run safari mathml-aam/ --no-headless

git diff --name-only origin/master..HEAD | xargs sed -i 's/[ \t]*$//'

git branch --format="%(refname:short)" | grep -v "^master$" | xargs -I {} git rebase --onto origin/master origin/master {}

owner:mkwst@chromium.org

git add -A
git commit -m "TEMP: local working copy"

moz-phab submit --single --no-wip HEAD~1

./mach wpt "testing/web-platform/tests/referrer-policy/gen/*/*/*a-tag*.http.html"

SRC_GEN="/home/tannal/tannalwork/projects/chromium/src/third_party/blink/web_tests/external/wpt/referrer-policy/gen"
DEST_GEN="/home/tannal/tannalwork/projects/firefox/testing/web-platform/tests/referrer-policy/gen"

ln -s "$SRC_GEN" "$DEST_GEN"
rm testing/web-platform/tests/referrer-policy/gen


./third_party/blink/tools/run_web_tests.py -t Default third_party/blink/web_tests/external/wpt/mathml/relations/html5-tree/a-keydown-enter.html --driver-logging

./out/Default/chrome --user-data-dir=$(mktemp -d -t chrome-profile.tannal.XXXXXX) --enable-blink-features=MathMLAnchorElement

[Weekly report 12]

Worked hours: 29h:15min

Tasks:

Add role mappings for MathML a, ms, annotation, annotation-xml, mpadded, mphantom, mprescripts, mspace, none and semantics element. [1]

The tricky part of this patch is mapping subrole of Link to AXMathRow while resuing the same accessible object from HTML anchor element.

Resync `resource-timing` and `mathml` from upstream WPT and fix the CI in WebKit [2] [3]

Submitted a PR implementing MathMLAnchorElement IDL in WebKit [4]

Investigate more on referrer-policy handling code in general in Firefox, resolving comments for the last MathMLAnchorElement patch in firefox.

Continue to work on `referrerpolicy` attribute and a keyboard activation test in Chromium [5] [6]

Address comments from Fred in the WPT PR [7]

Next:

MathML/SVG anchor element don't respect to base element in the document in Chromium

Split the WPT in sanitizer API for MathML a element to make the tests merge first

Fix up the mathml-aam spec, make the tests/spec/implementations align on all three engines/platforms

Fix ATKTable not implemented in Chromium.

See if need to rasing more coverage in mathml_anchor_element in Chromium

Links:

[1] https://phabricator.services.mozilla.com/D319703

[2] https://github.com/WebKit/WebKit/pull/71836

[3] https://github.com/WebKit/WebKit/pull/71837

[4] https://github.com/WebKit/WebKit/pull/71827

[5] https://chromium-review.googlesource.com/c/chromium/src/+/8253141

[6] https://chromium-review.googlesource.com/c/chromium/src/+/8253691

[7] https://github.com/web-platform-tests/wpt/pull/60490

# 2026-08-12

EARLYOOM_ARGS="-m 5 -s 10 --prefer '(clang|lld|ninja|content_shell)' --avoid '^(code|chrome|gnome-shell)$'"

./third_party/blink/tools/run_web_tests.py -t Default $(git show --pretty="" --name-only HEAD | grep 'mathml-a-tag.*\.html$')

WTFReportBacktrace();

# 2026-08-11

美国-HY2-28

curl -i -X PUT "http://127.0.0.1:9090/proxies/FSCloud" \
     -H "Content-Type: application/json" \
     -d '{"name": "美国-HY2-28"}'

export ANTHROPIC_BASE_URL="https://dragoncode.codes"
export ANTHROPIC_AUTH_TOKEN="YOUR_API_KEY"

moz-phab submit origin/main
moz-phab submit HEAD~2

git add dom/base/Link.cpp
git commit --fixup c09aa2c270ddca7768d6d4776008c94cb2c1f9ff
git rebase -i --autosquash origin/main

[x] Release Notes 文本准备（你贴的内容已经写好了）

[ ] 代码合入（确保 Patch 成功 Land 入 trunk）

[ ] MDN 提交 BCD 更新（加 MathMLAnchorElement 兼容性数据）

[ ] MDN 提交 Experimental Features 页面更新

# 2026-08-10

git branch --set-upstream-to=mathml-a-rel

./third_party/blink/tools/run_web_tests.py -t Default $(git status --porcelain | grep 'mathml-a-tag.http.html$' | awk '{print $2}')

There is also a missing key when run the generate script, so I added it in third_party/blink/web_tests/external/wpt/referrer-policy/spec.src.json.

```
"iframe-data": [
  "meta"
],
```

[Weekly report 11]

Worked hours: 36h:45min

Tasks:

Add `rel` / `relList` attributes support for MathML `<a>` element and tests them in Chromium [1]

Support all 7 attributes for MathML anchor element in Firefox [2]

Add `referrerpolicy` attribute and corresponding tests for MathMLAnchorElement in Chromium [3]

Summaried two tables for the missing mappings of MathML-aam [4]

Add a test to trigger click via tab and enter key, this will increase the code coverage in mathml_anchor_element.cc in Chromium [5]

Created a chrome status feature for support Origin.from for SVG A element [6]

Continue to working on WPT for CSP style policy checking, WPT for attributeStyleMap for SVG elements and WPT for sanitizer API handling of MathMLAnchorElement

Next:

Improve the servo fuzzing process see if it can find more bugs with coverage based fuzzing and other techniques

MathML/SVG anchor element don't respect to base element in the document in Chromium

Add missing mappings for MathML-aam in firefox, and missing `AtkTable` interface in Chromium

Fix up the mathml-aam spec, make the tests/spec/implementations align on all three engines and different platforms

Implement MathMLAnchorElement IDL support in Webkit

See if need to raise more coverage in mathml_anchor_element in Chromium and Firefox

Links:

[1] https://chromium-review.googlesource.com/c/chromium/src/+/8220070

[2] https://phabricator.services.mozilla.com/D317723

[3] https://chromium-review.googlesource.com/c/chromium/src/+/8253141

[4] https://github.com/w3c/mathml-aam/issues/41#issuecomment-5307135001

[5] https://chromium-review.googlesource.com/c/chromium/src/+/8253691

[6] https://chromestatus.com/feature/5110279095582720

# 2026-08-08

git diff --name-only | xargs sed -i 's/[ \t]*$//'

cd $env:USERPROFILE\Downloads; curl.exe -LO https://ghproxy.net/https://github.com/fatedier/frp/releases/download/v0.70.1/frp_0.70.1_windows_amd64.zip; Expand-Archive -Path .\frp_0.70.1_windows_amd64.zip -DestinationPath . -Force

Add-MpPreference -ExclusionPath "$env:USERPROFILE\Downloads"

curl -i -X PUT "http://127.0.0.1:9090/proxies/一元机场" \
     -H "Content-Type: application/json" \
     -d '{"name": "🇯🇵日本 03 | 高级专线"}'
HTTP/1.1 204 No Content
Vary: Origin
Date: Sat, 08 Aug 2026 04:18:07 GMT

curl -s "http://127.0.0.1:9090/proxies/一元机场" | jq '{group: .name, current_node: .now}'
{
  "group": "一元机场",
  "current_node": "🇯🇵日本 03 | 高级专线"
}


curl -i -X PUT "http://127.0.0.1:9090/proxies/一元机场" \
     -H "Content-Type: application/1" \
     -d '{"name": "🇯🇵日本 03 | 高级专线"}'

curl -s http://127.0.0.1:9090/proxies | jq -r '.proxies[] | select(.type=="Selector") | .name'

curl -i -X PATCH "http://127.0.0.1:9090/configs" \
     -H "Content-Type: application/json" \
     -d '{"mode": "Rule"}'

curl -s http://127.0.0.1:9090/configs | jq . | grep global

- DOMAIN-SUFFIX,webkit.org,一元机场
  - DOMAIN-KEYWORD,webkit,一元机场

curl -X PATCH "http://127.0.0.1:9090/configs" \
     -H "Content-Type: application/json" \
     -d '{"mode": "global"}'

https://bugs.webkit.org/show_bug.cgi?id=161081
MathML links a11y

https://proxy-tz.gitbook.io/tools/di-jia-bei-yong-ji-chang

# 2026-08-07

(echo "=== DIRECTORY TREE ==="; tree -I ".git|crashes_*|testcases|servo" || find . -maxdepth 2 -not -path '*/.*'; echo -e "\n=== FILE CONTENTS ==="; for f in $(find . -maxdepth 2 -type f -not -path '*/.*' -not -name "*.log" -not -name "*.out"); do echo -e "\n--- FILE: $f ---"; cat "$f"; done) | wl-copy

sudo apt update
sudo apt install -y \
  mosh \
  htop \
  btop

nohup ./long-fuzz.sh > fuzz.out 2>&1 &

./run-testcases.sh testcases/ ./servo/servoshell --headless --enable-experimental-web-platform-features

python3 domato/generator.py -o testcases/ -n 100

git range-diff mathml-a-element@{2}^! mathml-a-element@{1}^!

git reflog mathml-a-element

git diff mathml-a-element@{3} mathml-a-element@{1}

git branch --merged origin/main | grep -v "^\*" | grep -v "main" | xargs git branch -d

git clone https://github.com/googleprojectzero/domato.git

./mach mochitest dom/tests/mochitest/general/test_interfaces.html --log-raw wpt.log
./mach wpt-update wpt.log

while true; do
ASAN_OPTIONS=detect_leaks=0 cargo +nightly fuzz run servo_parse_html fuzz/corpus/html_parser -- -runs=50000 -rss_limit_mb=4096 -max_len=4096
done

# 2026-08-06

ASAN_OPTIONS=detect_leaks=0 cargo +nightly fuzz run servo_parse_html -- -runs=50000 -rss_limit_mb=4096

moz-phab submit --single --no-wip

ASAN_OPTIONS=detect_leaks=0 ./mach exec cargo +nightly fuzz run servo_parse_html fuzz/corpus/html_parser -- -workers=8 -jobs=8

ssh mtan@buildbox4.local.igalia.com -J igalia.com

ASAN_OPTIONS=detect_leaks=0 ./mach exec cargo +nightly fuzz run servo_parse_html fuzz/corpus/html_parser

# 2026-08-05

file:///host/home/tannal/tannalwork/projects/wpt/test.html

I see annotation, annotation-xml, mprescripts, mspace, none, html-link-without-href

./wpt run webkit mathml/relations/html5-tree/href-navigation.html --binary /host/home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Release/bin/MiniBrowser   --webdriver-binary /host/home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Release/bin/WebKitWebDriver  --webkit-port gtk

tannal@wkdev:/host/home/tannal/tannalwork/projects/wpt$ sudo mkdir -p /usr/local/libexec/webkitgtk-6.0/
tannal@wkdev:/host/home/tannal/tannalwork/projects/wpt$ sudo ln -s /host/home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Release/bin/MiniBrowser /usr/local/libexec/webkitgtk-6.0/MiniBrowser
tannal@wkdev:/host/home/tannal/tannalwork/projects/wpt$ 

./wpt run webkit mathml-aam/aamtests/attribute/mathml-attributes.py   --binary /host/home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Release/bin/MiniBrowser   --webdriver-binary /host/home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Release/bin/WebKitWebDriver  --webkit-port gtk --log-mach - --log-mach-level debug 2>&1 | tee log.txt


./wpt run webkit \
  mathml-aam/aamtests/attribute/mathml-attributes.py \
  --binary /host/home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Release/bin/MiniBrowser \
  --webdriver-host 127.0.0.1 \
  --webdriver-port 8888 \
  --webkit-port gtk \
  --no-headless

http://localhost:8001/mathml/relations/html5-tree/style-src-attr-meta.html
http://localhost:8001/svg/styling/svg-element-attributeStyleMap.html
http://localhost:8001/mathml/relations/html5-tree/href-navigation.html
http://web-platform.test:8001/sanitizer-api/mathml-a-sanitizer.html

# 2026-08-03

./wpt run chrome mathml/relations/html5-tree/href-navigation.html
./wpt run safari mathml/relations/html5-tree/href-navigation.html

hao de xianzai woyao caiyong Honggfuzz-rs bingqie woyao

› kan qilai servo de document components/script/dom/document/document.rs he script de ouhe youdian yanzhong
 
  womeng de rengwu shi zhaodao yige heshi de difang lai jing xing coverage based fuzzy
 
  womeng yijing youle shili daima @fuzz/fuzz_targets/html_parser_target.rs danshi zhege daima mock le yige jiandan de NopSink
 
  meiyou banfa zhengshi de ceshi dao servo de daima, erqie yezhishi fuzz le yige lib, wo meng xuyao bimian zhege qingkuang.
 
  qing ni zhaochu yige heshi de qiepian he mozu keyi yonglai fuzzy tests
 
  zai @fuzz mulu xia yijing chuangjian haole yige jiyu libfuzzer cargo fuzz xiangmu de wenjian, ni keneng xuyao xiugai servo de daima
 
  zhaodao yixie zuiheshi fuzz de mozu bing patch shangguan de rust daima dedao wanzhengde duixiang canshu setup huanjing dengdeng
 
  jiezhe bianxie yixie target laijing xing you corpus de fuzzceshi wo zhiqian yunxing guo cargo fuzz cmin html_parser_target corpus/html_parser -- -o corpus/
  html_parser_min
 
  xianyou de infrastucuture haimeiyou banfa jingxing gao jingzhundu de fuzzy ceshi, nixuyao xiugai yixie daima chuangjian yixie mock object/class, ranhou setup
  huanjing xuanze yixie heshi de module bianxie yixie target ranhou yunxing ceshi

 › qing jixu wancheng fuzz de patch rengwu zhaodao he shi de module, xie yixie helper class lai setup zhexie module ranhou liyong libfuzzer womengyijing you de yixie
   fuzz/ muluxiade infra xie yixie target laijingxing fuzz, yinggai haisheji dao yilai de yinru he setup
 
   qing zhijie yong zhongwen laihuida wo shiyong pingying shiyingwei wo meiyou zhongwen shurufa
   yong zhongwen huida

# 2026-08-02

To: dev-platform@mozilla.org
Subject: Intent to prototype: MathML <a> element

Summary:
Introduces the <a> element within the MathML namespace exposed via the new MathMLAnchorElement WebIDL interface (which inherits from MathMLElement and includes HyperlinkElementUtils). This feature aligns MathML hyperlink capabilities with HTMLAnchorElement and SVGAElement to ensure consistent link handling, styling, and privacy mitigation across HTML, SVG, and MathML. Linking in mathematical expressions allows authors to link specific terms, variables, or formulas to external references or definitions.

Explainer:
https://people.igalia.com/fwang/mathml-a-href/

Bug:
https://bugzilla.mozilla.org/show_bug.cgi?id=2059312

Specification:
https://w3c.github.io/mathml-core/#the-a-element

Standards Body:
W3C (MathML Working Group / MathML Core)

Platform Coverage:
All platforms (Desktop, Android).

Preference:
mathml.a.element.enabled (Boolean, disabled by default for prototyping)

DevTools Bug:
N/A (Uses standard DOM element inspection via existing Inspector infrastructure)

Extensions Bug:
N/A

Use Counter:
N/A

Standards-Positions Discussion:
https://github.com/mozilla/standards-positions/issues/1429

Other Browsers:
- Blink: Intent to Prototype emailed (https://groups.google.com/a/chromium.org/d/msgid/blink-dev/398b6ab3-d82d-4600-ab3d-cdc98761c39en%40chromium.org) / Chrome Status: https://chromestatus.com/feature/6543819626643456
- WebKit: Proposed / Under discussion in [Standards-Positions Discussion](https://github.com/WebKit/standards-positions/issues/691)

web-platform-tests:
- WPT tests will be located under `/mathml/` (e.g. `/mathml/relations/html5-tree/`).

https://wpt.live/mathml/relations/html5-tree/a-hreflang-getter.html
https://wpt.live/mathml/relations/html5-tree/a-hreflang-setter.html
https://wpt.live/mathml/relations/html5-tree/a-type-getter-001.html
https://wpt.live/mathml/relations/html5-tree/a-type-getter-002.html
https://wpt.live/mathml/relations/html5-tree/a-type-setter.html
https://wpt.live/mathml/relations/html5-tree/anchor-hyperlinkutils-getter.html
https://wpt.live/mathml/relations/html5-tree/anchor-hyperlinkutils-getter-setter.html
https://wpt.live/mathml/relations/html5-tree/href-navigation.html
https://wpt.live/mathml/relations/html5-tree/a-ping.html
https://wpt.live/mathml/relations/html5-tree/dynamic-href-002.html
https://wpt.live/mathml/relations/html5-tree/href-click-003.html
https://wpt.live/mathml/relations/html5-tree/html-or-svg-or-mathml-element-interfaces.html
https://wpt.live/mathml/relations/html5-tree/tabindex-001.html
https://wpt.live/mathml/relations/html5-tree/tabindex-focus-001.html

Security & Privacy Tests:

https://wpt.live/mathml/relations/html5-tree/anchor-visited-privacy.html
https://wpt.live/mathml/relations/html5-tree/canvas-visited-privacy.html

A11y Mapping tests: https://github.com/web-platform-tests/wpt/pull/61018

Security & Privacy Concerns:

Disabling javascript: URL navigation is discussed in https://github.com/w3c/mathml-core/issues/333

There is a section in the explainer talking about `:visited` selector matching. And we have tests for them.

This feature also needs to update sanitizer spec and the default configurations in the sanitizer api.

Web Designer / Developer Use-Cases:

See the explainer: https://people.igalia.com/fwang/mathml-a-href/



To: dev-platform@mozilla.org
Subject: Intent to prototype: 

Summary:
Elevator pitch for the new functionality including benefits to users and web developers.

Bug:
Link to Bugzilla (tracking) bug.

Specification:
Link to the specification (see details above).

Standards Body:
Identify the standards body responsible for standardizing this feature if that is not obvious from the specification; if the specification is not already adopted by a standards body, link to the issue or a discussion about adoption of the work (if no discussion exists, please start that process before filing this intent).

Platform Coverage:
Where will this be available? Android, Desktop, only exposed to privileged apps (certified app-only functionality does not require an email), etc.

Preference:
How can interested parties test this before it ships pref'd on by default?

DevTools Bug:
Link to a Developer Tools bug coordinating work with the DevTools team to build tools for this feature.

Extensions Bug:
Link to a WebExtension bug coordinating work with the WebExtension team to build tools for this feature.

Use Counter:
Name of the use counter used for this feature, or explain why one is not feasible.

Standards-Positions Discussion:
Link to an issue in mozilla/standards-positions about what we think about the specification.

Other Browsers:
- Blink: address with "shipped" (since version X, behind what flags if any), "intent emailed" (mailing list URL), or "considering" (citation).
- WebKit: address with "shipped" (since version X, behind what flags if any), "intent emailed" (mailing list URL), or "considering" (citation).

web-platform-tests:
Link to the test suite. If any part of the feature is not tested by web-platform-tests, or if you had to write gecko-only tests for parts of the feature, please include links to one or more of:
- A web-platform-tests issue explaining why a certain thing cannot be tested (example).
- A spec issue for some change that would make it possible to test (example).
- A Bugzilla bug for the creation of web-platform-tests.

[Weekly report 10]

Worked hours: 31h:30min

Tasks:

Continue to work on MathMLAnchorElement idl support and target attribute for MathML anchor element in Firefox [1]

Prototype a WIP fuzzing infrastructure and a basic html fuzzer target for servo [2]

Sent a intent to prototype for MatMLAnchorElement in firefox [3]

Wrote a WPT test in sanitizer API for MathML a element [4]

Add `rel` / `relList` attributes support for MathML `<a>` element and tests them (just published) [5]

Next:

MathML/SVG anchor element don't respect to base element in the document in Chromium

Fix up the mathml-aam spec, make the tests/spec works in all three engines/platforms

Add `referrerpolicy` attribute and corresponding tests for MathMLAnchorElement

Implement MathMLAnchorElement idl support in Webkit, add other link attributes to firefox

Raise mathml_anchor_element code converge to at least 90%

Links:

[1] https://phabricator.services.mozilla.com/D315266

[2] https://github.com/tannal/servo/blob/fuzz/fuzz/fuzz_targets/servo_parse_html.rs#L104

[3] https://groups.google.com/u/1/a/mozilla.org/g/dev-platform/c/UHg0HwA_A6I

[4] https://chromium-review.googlesource.com/c/chromium/src/+/8212842

[5] https://chromium-review.googlesource.com/c/chromium/src/+/8220070

# 2026-07-28

remote: Processing changes: refs: 1, new: 1, done    
remote: WARNING: commit a91f28d: subject longer than 72 characters; use shorter first paragraph

I think we can safely delete `href-navigation.html.ini` but this is what `./mach wpt-update wpt.log` gave.
So I'm unsure about this now.

https://www.v2ex.com/t/1230794#reply72

```
# 1. 将当前用户加入 kvm 组
sudo usermod -aG kvm $USER

# 2. 赋予 /dev/kvm 正确权限（即时生效辅助）
sudo chown root:kvm /dev/kvm
```
proxychains

href, target, download, ping, rel, hreflang, type and referrerpolicy.

./wpt run safari mathml/relations/html5-tree/href-navigation.html


./wpt run safari mathml/relations/html5-tree/href-navigation.html --no-headless --pause-after-test


# 2026-07-25

git reset --hard origin/main

Error Summary
-------------
/css/css-typed-om/the-stylepropertymap/inline/attribute-changed-callback.html
  UNEXPECTED-PASS attributeStyleMap.clear() triggers attributeChangedCallback

```
# 1. 避免历史记录覆盖：改成追加模式
shopt -s histappend

# 2. 设置超大历史记录容量（默认只有1000条，很容易满了自动清空）
HISTSIZE=50000
HISTFILESIZE=100000

# 3. 忽略重复命令和以空格开头的敏感命令
HISTCONTROL=ignoreboth

# 4. 记录命令执行的时间戳（强烈推荐，查找命令时带时间）
HISTTIMEFORMAT="%Y-%m-%d %H:%M:%S "

# 5. 【最关键的一步】：每执行完一条命令，立即将历史写入磁盘文件并刷新内存
PROMPT_COMMAND="history -a; history -c; history -r; $PROMPT_COMMAND"
```

https://issues.chromium.org/issues/40208899

```
# 将 mold 注册为系统的 ld 备选路径之一，优先级设为 100
sudo update-alternatives --install /usr/bin/ld ld /usr/local/bin/mold 100

# 如果以后想切回原生的 ld.bfd 或 ld.lld，运行这行即可图形化切换：
# sudo update-alternatives --config ld
```

```
# 1. 创建临时目录并下载最新的 Linux x86_64 静态包
cd /tmp
MOLD_LATEST=$(curl -s https://api.github.com/repos/rui314/mold/releases/latest | grep "browser_download_url.*x86_64-linux.tar.gz" | cut -d '"' -f 4)
wget -O mold-latest.tar.gz "$MOLD_LATEST"

# 2. 解压并优雅地覆盖到 /usr/local（标准的第三方本地软件安装路径）
sudo tar -C /usr/local --strip-components=1 -xzf mold-latest.tar.gz

# 3. 清理临时文件
rm mold-latest.tar.gz
```

Bug 2057406 - Implement StylePropertyMap.delete in CSS Typed OM r=janv

Differential Revision: https://phabricator.services.mozilla.com/D313936

git branch --format="%(refname:short)" | grep -v "^main$" | xargs -I {} git rebase --onto origin/main origin/main {}

git fetch origin && git branch --format="%(refname:short)" | grep -v "^main$" | xargs -I {} git rebase --onto origin/main origin/main {}

第三代：Agentic Dynamic UI / HITL（Human-In-The-Loop） (2025 - 2026 现状)

形态：就是你描述的这种形态！

工作流：

读操作（Read）：用户说“帮我分析一下上个月退款率异常的订单”。Agent 自己写 SQL 查 DB，生成图表和分析报告。

写操作评估（Write Assessment）：Agent 发现有 5 个订单符合批量补偿标准。因为涉及数据写操作/资金扣减，Agent 不能擅自执行。

UI 动态合成（UI Generation）：Agent 实时生成一个包含这 5 笔订单明细、可勾选、带危险警告按钮的 “确认补偿卡片（Action Card）”。

人类确认（Human UX Operation）：人类用户点选审查，点击“批准执行”，Agent 拿到人类授权的 Token 后再去触发后端 Write API。

# 2026-07-23

python/mach/mach/site.py

We might want to deprecate the `RemovePropertyInternal(NonCustomCSSPropertyId aPropId, ErrorResult& aRv)` and `RemovePropertyInternal(const nsACString& aPropertyName, ErrorResult& aRv)` to infavor of the new `void nsDOMCSSDeclaration::RemoveProperty(const CSSPropertyId& aPropertyId,
                                         mozilla::ErrorResult& aRv)`
I'm unsure about this.

git cl patch 8011647

[Weekly report 9]

Worked hours: 23h:45min

Tasks:

Implement MathMLAnchorElement idl support and target attribute for MathML anchor element in Firefox [1]

Sent a intent to prototype for Implementing `HyperlinkElementUtils` for SVGAElement [2]

Write WPT for CSP style policy checking for all MathMLElement and a WPT for attributeStyleMap for SVG elements [3]

Working on StylePropertyMap.append in Firefox CSS Typed OM (as a follow-up to .delete, not published yet) [4]

Next:

MathML/SVG anchor element don't respect to base element in the document in Chromium

Add `rel` / `relList` attributes support for MathML `<a>` element and tests them, see svg

Add `referrerpolicy` attribute and corresponding tests for MathMLAnchorElement

Implement MathMLAnchorElement idl support in Webkit

Raise mathml_anchor_element code converge to at least 90%

Links:

[1] https://phabricator.services.mozilla.com/D315266

[2] https://groups.google.com/u/1/a/chromium.org/g/blink-dev/c/QPP0wy0FhCY

[3] https://chromium-review.googlesource.com/c/chromium/src/+/8173850

[4] https://drafts.css-houdini.org/css-typed-om-1/#dom-stylepropertymap-append


third_party/blink/web_tests/external/wpt/mathml/relations/html5-tree/href-navigation.html

```
[WebChromeClient::createWindow] ===== ENTERED =====
[WebChromeClient::createWindow] Opened Frame Name: ''
[WebChromeClient::createWindow] Request URL: 'http://web-platform.test:8081/mathml/relations/html5-tree/support/target.html?success'
[WebChromeClient::createWindow] Has UserGestureToken: YES
1   0x781192602ace WebKit::WebChromeClient::createWindow(WebCore::LocalFrame&, WTF::String const&, WebCore::WindowFeatures const&, WebCore::NavigationAction const&)
2   0x78119534e807 WebCore::Chrome::createWindow(WebCore::LocalFrame&, WTF::String const&, WebCore::WindowFeatures const&, WebCore::NavigationAction const&)
3   0x781193b89c66 WebKit::WebLocalFrameLoaderClient::dispatchCreatePage(WebCore::NavigationAction const&, WebCore::NewFrameOpenerPolicy, WTF::String const&)
4   0x7811952e0f5d WebCore::FrameLoader::continueLoadAfterNewWindowPolicy(WebCore::ResourceRequest&&, WTF::RefPtr<WebCore::FormSubmission const, WTF::RawPtrTraits<WebCore::FormSubmission const>, WTF::DefaultRefDerefTraits<WebCore::FormSubmission const> >&&, WTF::AtomString const&, WebCore::NavigationAction const&, WebCore::ShouldContinuePolicyCheck, WebCore::AllowNavigationToInvalidURL, WebCore::NewFrameOpenerPolicy)
5   0x781192e08008 WTF::Detail::CallableWrapper<WebCore::FrameLoader::loadURL(WebCore::FrameLoadRequest&&, WTF::String const&, WebCore::FrameLoadType, WebCore::Event*, WTF::RefPtr<WebCore::FormSubmission const, WTF::RawPtrTraits<WebCore::FormSubmission const>, WTF::DefaultRefDerefTraits<WebCore::FormSubmission const> >&&, std::optional<WebCore::PrivateClickMeasurement>&&, WTF::CompletionHandler<void ()>&&)::$_0, void, WebCore::ResourceRequest&&, WTF::WeakPtr<WebCore::FormSubmission const, WTF::DefaultWeakPtrImpl, WTF::RawPtrTraits<WTF::DefaultWeakPtrImpl> >&&, WTF::AtomString const&, WebCore::NavigationAction const&, WebCore::ShouldContinuePolicyCheck>::call(WebCore::ResourceRequest&&, WTF::WeakPtr<WebCore::FormSubmission const, WTF::DefaultWeakPtrImpl, WTF::RawPtrTraits<WTF::DefaultWeakPtrImpl> >&&, WTF::AtomString const&, WebCore::NavigationAction const&, WebCore::ShouldContinuePolicyCheck)
6   0x781192e2623b WTF::Detail::CallableWrapper<WebCore::PolicyChecker::checkNewWindowPolicy(WebCore::NavigationAction&&, WebCore::ResourceRequest&&, WTF::RefPtr<WebCore::FormSubmission const, WTF::RawPtrTraits<WebCore::FormSubmission const>, WTF::DefaultRefDerefTraits<WebCore::FormSubmission const> >&&, WTF::AtomString const&, WTF::CompletionHandler<void (WebCore::ResourceRequest&&, WTF::WeakPtr<WebCore::FormSubmission const, WTF::DefaultWeakPtrImpl, WTF::RawPtrTraits<WTF::DefaultWeakPtrImpl> >&&, WTF::AtomString const&, WebCore::NavigationAction const&, WebCore::ShouldContinuePolicyCheck)>&&)::$_0, void, WebCore::PolicyAction>::call(WebCore::PolicyAction) [clone .cold.1]
7   0x781195303c9e WTF::Detail::CallableWrapper<WebCore::PolicyChecker::checkNewWindowPolicy(WebCore::NavigationAction&&, WebCore::ResourceRequest&&, WTF::RefPtr<WebCore::FormSubmission const, WTF::RawPtrTraits<WebCore::FormSubmission const>, WTF::DefaultRefDerefTraits<WebCore::FormSubmission const> >&&, WTF::AtomString const&, WTF::CompletionHandler<void (WebCore::ResourceRequest&&, WTF::WeakPtr<WebCore::FormSubmission const, WTF::DefaultWeakPtrImpl, WTF::RawPtrTraits<WTF::DefaultWeakPtrImpl> >&&, WTF::AtomString const&, WebCore::NavigationAction const&, WebCore::ShouldContinuePolicyCheck)>&&)::$_0, void, WebCore::PolicyAction>::call(WebCore::PolicyAction)
8   0x78119262b018 WebKit::WebFrame::didReceivePolicyDecision(unsigned long, WebKit::PolicyDecision&&)
```

sed -i 's|/home/tannal/tannalwork/projects/WebKit|/sdk/webkit|g' \
  /home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Release/compile_commands.json

sed -i 's|/sdk/webkit|/home/tannal/tannalwork/projects/WebKit|g' \
  /home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Release/compile_commands.json

a-node-expected-uia-win.txt

python3 /home/tannal/tannalwork/projects/chromium/src/build/ios/update_bundle_filelist.py /home/tannal/tannalwork/projects/chromium/src/content/test/content_test_bundle_data.filelist /home/tannal/tannalwork/projects/chromium/src/content/test/content_test_bundle_data.globlist /home/tannal/tannalwork/projects/chromium/src/content/test/

# 2026-07-22

python .\wpt run firefox ./mathml-aam/aamtests/role/link.py --binary "C:\Users\tannal\scoop\apps\googlechrome\current\chrome.exe" --no-headless

python .\wpt run chrome ./mathml-aam/aamtests/role/link.py --binary "C:\Users\tannal\scoop\apps\googlechrome\current\chrome.exe" --no-headless

| curl --data-binary @- https://paste.rs

./wpt run firefox mathml-aam/aamtests/role/mathml-role.py --binary /home/tannal/tannalwork/projects/firefox/obj-x86_64-pc-linux-gnu/dist/bin/firefox --webdriver-binary /home/tannal/tannalwork/projects/firefox/obj-x86_64-pc-linux-gnu/dist/host/bin/geckodriver --no-headless 2>&1 | tee log.txt

2>&1 | tee log.txt

./wpt run firefox mathml-aam/aamtests/attribute/mathml-attributes.py --binary /home/tannal/tannalwork/projects/firefox/obj-x86_64-pc-linux-gnu/dist/bin/firefox --webdriver-binary /home/tannal/tannalwork/projects/firefox/obj-x86_64-pc-linux-gnu/dist/host/bin/geckodriver --no-headless 2>&1 | tee log.txt

./wpt run webkit mathml-aam/aamtests/attribute/mathml-attributes.py   --binary /host/home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Release/bin/MiniBrowser   --webdriver-binary /host/home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Release/bin/WebKitWebDriver  --webkit-port gtk

wkdev-enter

# 2026-07-21

I removed the `ATK_` prefix but preserved the `ROLE_` since it accurately reflects what the spec says.

./wpt run epiphany mathml-aam/aamtests/attribute/mathml-attributes.py   --binary /home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Release/bin/MiniBrowser   --webdriver-binary /home/tannal/tannalwork/projects/WebKit/WebKitBuild/GTK/Release/bin/WebKitWebDriver

# 2026-07-20

复制 Anker 的“品牌独立站 + 自动化履约”路径（最推荐）：

做一个有溢价、有品质的小众细分品牌（例如专注做某个极客配件或高品质生活用品）。

产品可以在亚马逊上卖（快速获取信任和基础销量），同时搭建Shopify 独立站（积累自己的用户数据）。

后端通过 Flexport / 运去哪 / 货代 API 自动打通发货和海运，实现前端靠品牌赚钱，后端靠软件自动化控成本的闭环！

以你在 Igalia 的开源/WebKit/C++ 经验，去投递像 Flexport (SE I)、Adyen (Implementation Engineer)、Canonical (Junior)、Temporal、Neo4j 或 Snyk 这种潜伏在官网的岗位，你的简历不仅不会被埋没，反而会因为技术底子扎实、不跟风、有独立思考能力，而极易获得面试机会！

100% 使用 Greenhouse 或 Lever 作为招聘系统

site:boards.greenhouse.io OR site:jobs.lever.co "Software Engineer" AND ("Shenzhen" OR "Shanghai") AND ("Junior" OR "I" OR "Early Career")

CC=clang CXX=clang++ ./Tools/Scripts/build-webkit --gtk --release

https://www.schrodinger.com/company/careers/#open-positions
Have junior software roles

https://www.collabora.com/careers.html

```
# 1. 切换到宿主机的 WebKit 代码目录
cd "${HOST_HOME}/tannalwork/projects/WebKit"

# 2. 限制编译核心数防止内存溢出 (假设设为 8 线程，根据你的实际内存调节)
export NUMBER_OF_PROCESSORS=8

# 3. 开始编译 WebKitGTK (Release 模式)
./Tools/Scripts/build-webkit --gtk --release
```

https://canonical.com/careers/7957239/application

https://job-boards.greenhouse.io/brave/jobs/7636723
Rmote chromium based role

https://jobs.dolby.com/careers?start=0&location=china&pid=40531403&sort_by=distance&filter_include_remote=1
QA engineer

https://www.lifeatcanva.com/en/jobs/6000000001058191/effects-tool-engineer/
Effects Tool Engineer

https://sonos.wd1.myworkdayjobs.com/en-US/Sonos/details/Senior-Software-Development-Engineer_R2391?locations=f4abac2e193c0178b61fe5837c1b0783&locations=58852068b6ad01ed54600d159d1d5776&locations=58852068b6ad01b0a8d60e159d1d5c76
Embedded Linux/System engineer

https://www.optiver.com/join-us/jobs/?location=shanghai
Only senior

https://careers.duolingo.com/?location=Beijing%2C+China#careers
Software Engineer I

https://apply.workable.com/smartnews/?_gl=1*fxi1rl*_ga*NTY2NjQ3NzU4LjE3ODQ2MTY0MDU.*_ga_GVS4HXE992*czE3ODQ2MTY0MDQkbzEkZzEkdDE3ODQ2MTY0MjckajM3JGwwJGgw
Only Japan

https://tower-research.com/roles/

sudo apt -o Acquire::http::Proxy="http://127.0.0.1:7890" \
         -o Acquire::https::Proxy="http://127.0.0.1:7890" \
         install -y podman

# 2026-07-20

Need to be tentative third_party/blink/web_tests/external/wpt/mathml/relations/html5-tree/href-lick-js-handler.html

1. 跨境金融与跨境支付类（Fintech 顶流）
除了你提到的 PayPal 和 Airwallex（空中云汇），程序员简历和博客里经常出现的同赛道外企还有：

Stripe：全球顶级支付独角兽，在中国招募全远程（Remote）工程师或特定技术支持。

Adyen：荷兰的支付巨头（极客浓度极高），在上海有核心技术团队，技术栈非常新，面试全英文。

eBay（亿贝）：虽然是老牌电商，但它的上海研发中心（CDC）实力极强，不仅负责全球的支付、搜索算法，福利待遇也是典型的外企天花板（955、超多假）。

WorldFirst（万里汇） / Payoneer（派安盈）：这两家跨境支付巨头在深圳和上海有很大的技术与服务落地团队。

2. 硅谷硬核基础软件与 SaaS（简历含金量极高）
这些公司在程序员简历里被视为“技术镀金池”，国内基本不宣传，但技术圈无人不知：

Citrix（思杰） / Cloud Software Group：在南京有极大的研发中心，主做虚拟化和云计算，是南京程序员最向往的神仙外企之一。

Trend Micro（趋势科技）：在南京设有独立的网络安全软件所有权研究所，研发地位很高，薪资福利对标国内头部大厂。

Autodesk（欧特克）：做 AutoCAD 的巨头，其上海研发中心规模庞大，工作极其 WLB（平衡生活），是博客里经常被推荐的“养老/技术兼顾”神仙公司。

Adobe：虽然缩减了中国区业务，但其在中国的研发和技术支持团队依然在北京等地低调招人。

Splunk：顶级的日志分析、大数据外企，在上海有非常核心的研发团队。

Zoom：虽然是视频会议软件，但它的核心研发团队大量在杭州、苏州、合肥。很多从大厂跳槽去 Zoom 的人都在博客里分享过“不加班、写纯正硅谷代码”的体验。

3. 物流、供应链与新兴独角兽
Flexport（飞协博）：硅谷货运科技独角兽。在深圳和上海的 Tech 团队名气很大，薪资极高，直接负责全球物流链的数据化和算法研发。

Booking.com（缤客） / Agoda（安可达）：全球最大的在线旅游巨头。Booking 在上海有研发中心，Agoda 在上海和曼谷（支持帮中国工程师办签证搬迁）疯狂招中国研发，面试流程非常硅谷化。

Canva（可画）：在线设计独角兽，在北京有本地化研发团队，企业文化非常开放。

4. 智能硬件、嵌入式与芯片（深港/华南区主力）
如果你关注深圳、广州等华南地区，程序员简历里最常出现的高薪低调外企有：

DJI 大疆（虽然是中资但走全球化路线） 的主要外资对手或供应链外企，比如 Apple（苹果中国研发），在上海和深圳有极大的硬件和底层固件工程团队。

Amazon（亚马逊中国）：虽然电商退出了中国，但亚马逊的 AWS（云计算）团队、Kindle/Echo 智能硬件研发团队在深圳和北京依然非常活跃。

Qualcomm（高通） / Intel（英特尔） / NVIDIA（英伟达）：芯片三巨头，在上海、深圳、北京都有极大的中国研发中心，常年低调招募固件、驱动、深度学习（AI）工程师。

5. 汽车科技与自动驾驶
Tesla（特斯拉）：特斯拉除了超级工厂，其上海研发创新中心正在疯狂招募软件、算法、车辆工程工程师。

Aptiv（安波福） / Continental（大陆）：老牌汽车零部件巨头转型软件，在上海、苏州有极大的自动驾驶软件研发中心。

# 2026-07-19

https://www.flexport.com/careers/jobs/?location=Shenzhen

https://www.v2ex.com/go/jobs?p=2

https://mtop.damai.cn/gw/mtop.common.getTimestamp/

🧢Software Engineer
PayPal，2023.3 ~2025.6
AIML平台，商户入驻，支付

🐎Software Engineer
Airwallex，2025.6 ~
支付，DevX

https://www.heysifei.com/archives/20240901-gong-zuo-yi-nian-ban-hou-de-yi-xie-gan-xiang-ji-lu

问题 1：Bug 已经被 Bot 自动关闭了（RESOLVED FIXED），怎么办？
在 Mozilla 的流程里，当包含 Bug 2054878 关键字的第一个 Patch 进入 main (mozilla-central) 后，Bugzilla 的 Bot 探测到合入就会自动将该 Bug 标记为 RESOLVED FIXED。

处理办法：
你不需要去重新打开（Reopen）这个 Bug。在 Mozilla 社区里，更规范、更常用的标准做法是：为 delete 方法专门开一个“随从 Bug”（Follow-up Bug）。

去 Bugzilla 页面上方点击 New Bug。

标题写：Follow-up to Bug 2054878: Implement StylePropertyMap.delete in CSS Typed OM。

在描述或者 Blocks 字段里，关联上原来的 Bug 2054878。

拿到新 Bug 号（假设是 Bug XXXXXXX）后，用这个新 Bug 号来写你接下来的 delete 提交说明。

./mach wpt testing/web-platform/tests/css/css-typed-om/the-stylepropertymap/inline/delete.html --log-raw wpt.log
./mach wpt-update wpt.log

[Weekly report 8]

Worked hours: 33h:45min

Tasks:

Build/Run and setup clangd for WebKit project on my Linux desktop [1][2]

Implement StylePropertyMap.delete in Firefox CSS Typed OM (as a follow-up to .clear) [3]

Commited to role mapping for MathML a element in chromium [4], the spec change [5] and the wpt tests [6]

Sent a pr to fix `ATK_` prefix in the mathml-aam spec. [7]

3/10 of my active work are merged last week, 2/10 ready to land this week [8]

Next:

Sent a intent to prototype for Implementing `HyperlinkElementUtils` SVGAElement.

Add `referrerpolicy` attribute and corresponding tests for MathMLAnchorElement

Add `rel` / `relList` attributes support for mathml `<a>` element and tests them, see svg

Implement MathMLAnchorElement idl support and other attributes in Firefox/Webkit

Raise mathml_anchor_element code converge to at least 90%

Links:

[1] https://notes.igalia.com/a_pO1vHnRmKYDxN-aUEIbQ?view#WebKit-build

[2] https://blogs.igalia.com/vwatermeier/how-i-set-up-my-ide-for-the-webkit-container-sdk/

[3] https://phabricator.services.mozilla.com/D313936

[4] https://chromium-review.googlesource.com/c/chromium/src/+/8011647

[5] https://github.com/w3c/aria/pull/2844

[6] https://github.com/web-platform-tests/wpt/pull/61018

[7] https://github.com/w3c/aria/pull/2851

[8] https://notes.igalia.com/j6F9bUW2Qd2kU7xTdppRIA?view#All-my-active-work

# 2026-07-17

## All my active work
- [ ] **[mathml] Fix the target navigation test for mathml a element**
  - **Status**: Waiting for tryjobs to re-run / responding to reviewers (Frédéric, Stephen...), updated today at 2:13 PM.
- [ ] **[mathml] Add the `ping` attribute of the mathml a element**
  - **Status**: Has draft comments to publish / needs action. Reviewers: Rob Buis, Sergio, etc.
- [ ] **[svg] Swap SVGAElement to the new HyperlinkElementUtils**
  - **Status**: Reviewer turn (updated 2 days ago). Reviewers: OoO until..., tkent, etc.
- [ ] **[mathml] Add WPT tests for attributeStyleMap on MathMLElement**
  - **Status**: Has active +1 from reviewers (updated 3 days ago). Reviewers: Frédéric, Stephen..., etc.
- [ ] **[mathml] Drop javascript: link navigation for mathml anchor element**
  - **Status**: Needs action (updated on Jul 02).
- [ ] **[svg] Support Origin API for svg a element**
  - **Status**: Currently in Work in Progress (WIP) / Your Turn status (updated on Jul 01). Needs verification to flip to active review.
- [ ] **[mathml] Map mathml a element to link role when href is specified**
  - **Status**: Pending external review from Nektarios, Tom Sepez (updated on Jul 17).

# 2026-07-17

人类： “帮我看一下最近有哪些商品的库存低于安全警戒线了。”
机器人（Gemini）：(后台自动通过本地 SQLite MCP 执行查询：SELECT * FROM inventory WHERE stock < safety_limit)
"为您找到了 3 件库存告急的商品，我为您生成了紧急采购面板，您可以在此直接调整采购量并确认下单："
(屏幕上聊天框内，立即动态渲染出一个 UI 卡片)
+--------------------------------------------------+
|   🚨 库存警戒商品 (动态生成 UI)                   |
+--------------------------------------------------+
| 1. 机械键盘     | 剩余 2 件 | 建议采购: [ 20 ] (可修改) |
| 2. 无线鼠标     | 剩余 1 件 | 建议采购: [ 50 ] (可修改) |
| 3. Type-C数据线  | 剩余 0 件 | 建议采购: [100 ] (可修改) |
+--------------------------------------------------+
| [ 一键向供应商发送采购邮件 (点击执行) ]               |
+--------------------------------------------------+
在这个场景下，软件的界面是不存在的，它只在 Gemini 查出数据、且你需要做决策的那一秒钟，被实时组装并“投影”到你的屏幕上。当你点击确认、邮件发出后，这个界面就完成了它的历史使命，退化消失。



Continuous Learning from Human Feedback

LUI (语言交互) + 动态 GUI (图形操作) + MCP

2026年 7月17日了，这些重量级软件

当我们回顾（代码编辑器、关系型数据库、虚拟机运行时、SGI、操作系统、办公套件、浏览器、游戏引擎、编译器、CAD、EDA、跨平台 GUI、三维渲染器，音视频多媒体编解码，地理信息系统，大型企业资源计划（ERP），专业非线性视频剪辑与调色，时，还有哪些没有被提到的重要软件帝国有这源远流长的血脉与血统？

有限元分析与多物理场仿真,大型机操作系统与核心银行系统（Core Banking Systems）：支撑全球金融的“隐形骨骼”

还有哪些仍处于多派格局百家争鸣就像跨平台GUI框架一样的软件，

现在是2026年 7月17日了，这些重量级软件都需要ai tool call 化 agent化以便更强的自动化，有哪些人已经开始做这个事情了，请搜索

autoninja -C out/Default blink_tests

python3 /home/tannal/tannalwork/projects/chromium/src/build/ios/update_bundle_filelist.py /home/tannal/tannalwork/projects/chromium/src/content/test/content_test_bundle_data.filelist /home/tannal/tannalwork/projects/chromium/src/content/test/content_test_bundle_data.globlist /home/tannal/tannalwork/projects/chromium/src/content/test/.

# 2026-07-16

out/Default/content_browsertests \
  --gtest_filter="*MathMLAnchor*" \
  --enable-blink-features=MathMLAnchorElement \
  --generate-accessibility-test-expectations

./out/Default/chrome --user-data-dir=$(mktemp -d -t chrome-profile.tannal.XXXXXX)

Hello,

I'm wondering if you have more tasks that I can work on?

I'm currently have some bandwidth to work on something else since most of my active work is waiting for spec change/review.

A little bit of my status

1. The mathml-aam tests pr is mostly done and needs to be reviewed again

2. The attributeStyleMap tests should be ready to land, or need 2 code review + 1 to land

3. Swapping SVGAElement to the new HyperlinkElementUtils need to wait for the spec change merged, also one of the reviewer Fredrik is OoO this week

4. Two mathml-aam spec change pr is waiting for review

5. Bug 2054878 - Implement StylePropertyMap.clear in CSS Typed OM r=emilio, This bug was found when checking attributeStyleMap tests in firefox.

Firefox currently doesn't have the clear method implemented, so I submitted a patch and it's reviewed and ready to land yestoday.

6. [mathml] Drop javascript: link navigation for mathml anchor element, I personally tend to drop the javascript link navigation

Do you have any suggestions on what to work on next? Or should I continue to work on the existing patch to make sure they get landed before pick something else on?

Some ideas that come to mind are working on `rel/reList` and `referrerpolicy` attribute support for mathml anchor element, and improving code coverge for mathml anchor element in chromium




# 2026-07-15

https://shanghai.chinatax.gov.cn/zcfw/rdwd/202201/t461701.html

　1.我们是一家信息技术服务公司，近期有意向承接一些境外业务，主要是向境外公司提供软件服务和信息技术服务等，什么情况下我们可以享受增值税零税率政策？

　答：境内单位和个人向境外单位提供的完全在境外消费的10类服务，可以适用增值税零税率政策，其中包括研发服务、设计服务、软件服务、信息系统服务、离岸服务外包业务、转让技术等等。你们公司开展的跨境业务，如果符合上述规定，可以适用增值税零税率政策。并按《国家税务总局关于<适用增值税零税率应税服务退（免）税管理办法>的补充公告》（国家税务总局公告2015年第88号）规定办理申报。

同时，境内的单位和个人销售适用增值税零税率的服务或无形资产的，可以放弃适用增值税零税率，选择免税或按规定缴纳增值税。放弃适用增值税零税率后，36个月内不得再申请适用增值税零税率。

kill %1

# 2026-07-13

testing/web-platform/tests/css/css-typed-om/the-stylepropertymap/

https://webflow.com/company/careers/roles

bunx playwright open --browser=webkit

自动下载最新 WebKit 浏览器内核及其 Ubuntu 依赖

bunx playwright install webkit --with-deps

# 2026-07-13

git branch --set-upstream-to=mathml-a-download


[Weekly report 7]

Worked hours: 30h:45min

Tasks:

Open a issue for attributes mapping of <msqrt> and <mn>, and submitted a spec-fix PR [1][2]

Achieved 87% code coverage for mathml_anchor_element.cc is 87%, and 83% for mathml_anchor_element.h [3]

Filed a role mapping issue for some mathml elements [4]

Submitted a WIP CL for adding `ping` attribute to MathMLAnchorElement in chromium [5]

Filed a Firefox issue regarding mathml `<a>` element a11y mapping [6]

Implement StylePropertyMap.clear for Firefox CSS Typed OM [7]

Working on the aria spec changes of mathml `<a>` element [8]

Adds two tests for MathMLElement attributeStyleMap in wpt tests [6]

Working on incorporating HyperlinkElementUtils mixin in SVGAElement, pending on review

Next:

Add `referrerpolicy` attribute and corresponding tests for MathMLAnchorElement

Add `rel` / `relList` attributes support for mathml `<a>` element and tests them, see svg [9]

Implement MathMLAnchorElement idl support in firefox

Raise mathml_anchor_element code converge to at least 90% [10]

Implement StylePropertyMap.delete in Firefox (as a follow-up to .clear)

Fix ATK prefix of mathml aam spec as Valerie said [11]

MathMLAnchorElement in Firefox and Webkit don't support target attribute 

Links:

[1] https://github.com/w3c/mathml-aam/issues/40

[2] https://github.com/w3c/aria/pull/2843

[3] https://analysis.chromium.org/coverage/p/chromium/file?host=chromium.googlesource.com&project=chromium/src&ref=refs/heads/main&revision=92424768f2a112a29b1d09630cf7e2cd590b168a&path=//third_party/blink/renderer/core/mathml/mathml_anchor_element.cc&platform=linux&test_suite_type=any&modifier_id=0

[4] https://github.com/w3c/mathml-aam/issues/41

[5] https://chromium-review.googlesource.com/c/chromium/src/+/8084280

[6] https://bugzilla.mozilla.org/show_bug.cgi?id=2054819

[7] https://phabricator.services.mozilla.com/D312027

[8] https://github.com/w3c/aria/pull/2844

[9] https://issues.chromium.org/u/1/issues/512726601

[10] https://analysis.chromium.org/coverage/p/chromium/file?host=chromium.googlesource.com&project=chromium/src&ref=refs/heads/main&revision=8c60b7b2fa32a106b4bc98666bec25dd3e237de2&path=//third_party/blink/renderer/core/mathml/mathml_anchor_element.cc&platform=linux&test_suite_type=any&modifier_id=0#51

[11] https://github.com/web-platform-tests/wpt/pull/61018#discussion_r3521449838

# 2026-07-05

[Weekly report 6]

Worked hours: 0h:30min

Tasks:

Meet with Fred on Monday

Vacation on week 6, so no work this week

Next:

The same TODO as week 5

Links:

# 2026-07-02

./wpt run chrome mathml-aam/aamtests/attribute/mmultiscripts.py --no-headless --pause-after-test


tannal@desktop:~/Downloads/scrcpy-linux-x86_64-v4.0$ ssh-copy-id -i ~/.ssh/id_ed25519.pub macpro
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/tannal/.ssh/id_ed25519.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
(mtan@macpro-intel-01.local.igalia.com) Password:

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'macpro'"
and check to make sure that only the key(s) you wanted were added.

tannal@desktop:~/Downloads/scrcpy-linux-x86_64-v4.0$ 

# 2026-07-01

auto* union_value = MakeGarbageCollected<V8UnionStringOrTrustedScriptURL>(new_url);

./wpt run chrome mathml-aam/aamtests/role/link.py --no-headless --pause-after-test

export SISO_CREDENTIAL_HELPER=gcloud

siso auth-check

# 2026-06-30

./wpt run firefox mathml-aam/aamtests/attribute/mathml-attributes.py --no-headless --pause-after-test

./wpt run chrome mathml-aam/aamtests/role/mathml-role.py --no-headless --pause-after-test
./wpt run chrome mathml-aam/aamtests/attribute/mathml-attributes.py --no-headless --pause-after-test

git config --global http.postBuffer 157286400

https://github.com/w3c/mathml-core/issues/142

--ignore-certificate-errors

# 2026-06-29

ssh buildbox4

ssh mtan@macpro-intel-01.local.igalia.com -J igalia.com

# 2026-06-27

```
tannal@desktop:~/tannalwork/projects/chromium/src$ git map-branches --show-subject
{NO_UPSTREAM}                         
  css-font-feature                    Expose CSSFontFeatureValuesRule to window scope
  layout-table                        update
  svg-a-element-hyperlinkutils *      [svg] Swap SVGAElement to the new HyperlinkElementUtils
origin/main                           Roll Perfetto Trace Processor Win from 372ddfb8c188 to 7f813cb4e929
  main                                Roll Perfetto Trace Processor Win from 372ddfb8c188 to 7f813cb4e929
  mathml-a-element-without-idl        [mathml] Initial Support for MathMLAnchorElement under MathML namespace
    feature/mathml-anchor-element     [mathml] Support MathMLAnchorElement with extended attributes under MathML namespace
    mathml-a-accessibility            [mathml] Map mathml a element to role link when href is specified
    mathml-a-js-handler               [mathml] drop javascript: link navigation for mathml anchor element
    mathml-a-origin                   [mathml] Support Origin API for MathMLAnchorElement
      mathml-a-target                 [mathml] Implement target and hyperlinkutils for MathML a element
        mathml-a-download             [mathml] Implement download attribute for MathML a element
    mathml-attributeStyleMap-tests    [mathml] Add WPT tests for attributeStyleMap on MathMLElement
    mathml-privacy                    Add privacy enforcement tests for mathml anchor element
tannal@desktop:~/tannalwork/projects/chromium/src$ 
```

[Weekly report 5]

Worked hours: 28h:30min

Tasks:

Setup and running linux build box and mac box for testing and developing

Raised issues for firefox and webkit about the new MathMLAnchorElement element and idl api [2] [3]

Created a pr for mathml-aam tests, added 31 mathml elements plus one new MathMLAnchorElement [4]

The CL for MathMLAnchorElement privacy enforcement in canvas/dom should be ready to land [5]

Next:

Continue to working on mathml-aam web platform tests, address feedback and comments [4]

Raising mathml-aam spec issues, TBD entries and nil mapping, maybe send pr to solve some of them (like mapping of a element)

Working on attributeStyleMap CL[6], HyperlinkElementUtils for svg a element CL[8], and MathMLAnchorElement role mapping CL in chromium

Working on MathMLAnchorElement idl support in firefox

Fix code converge for mathml_anchor_element to at least 90% [9]

Links:

[1] https://github.com/web-platform-tests/wpt/pull/60490

[2] https://github.com/mozilla/standards-positions/issues/1429

[3] https://github.com/WebKit/standards-positions/issues/691

[4] https://github.com/web-platform-tests/wpt/pull/61018

[5] https://chromium-review.googlesource.com/c/chromium/src/+/8010987

[6] https://chromium-review.googlesource.com/c/chromium/src/+/8010506

[7] https://github.com/w3c/mathml-aam/issues/

[8] https://issues.chromium.org/u/1/issues/512726601

[9] https://analysis.chromium.org/coverage/p/chromium/file?host=chromium.googlesource.com&project=chromium/src&ref=refs/heads/main&revision=8c60b7b2fa32a106b4bc98666bec25dd3e237de2&path=//third_party/blink/renderer/core/mathml/mathml_anchor_element.cc&platform=linux&test_suite_type=any&modifier_id=0#51

```
# 1. 物理抹除真机注册表里唯一的腾讯牛皮癣痕迹
Remove-Item -Path "HKCU:\Software\Tencent" -Recurse -Force -ErrorAction SilentlyContinue

# 2. 删掉真机的 Prefetch 运行缓存（可选，洁癖党必做）
Remove-Item -Path "C:\Windows\Prefetch\WEMEET*.pf" -Force -ErrorAction SilentlyContinue
```
# 2026-06-25

https://hours.igalia.com/reports/time

14:09 73

git cl upload --bypass-watchlists --no-autocc -o wip

Unix / Bell Labs（贝尔实验室）流派
Self / Smalltalk / HotSpot JVM / V8 / Dart 流派
LuaJIT 流派
Lisp / Scheme / Earth 流派
GCC / Open64 流派
UIUC / LLVM 流派
PyPy / RPython 流派
Microsoft .NET / CLR 流派

Graphics 团队
Multimedia 团队
Embedded / WPE WebKit 团队

CE project = Compilers & Engines 团队承接的（商业）项目。

Web project = Web 平台/渲染引擎团队（负责 Blink/WebKit 布局、MathML、CSS 等）承接的项目。

Graphics project = 图形学团队（负责 Mesa、Vulkan、GPU 驱动等）承接的项目。

# 2026-06-24

web platform team 37
3 - woilic
7 - servo


JavaScriptCore team 28
Multimedia team
https://blogs.igalia.com/vjaquez/igalia-multimedia-achievements-2024/

a11y tools team
compiler and PL team
https://blogs.igalia.com/compilers/2026/02/06/igalia-s-compilers-team-a-2025-retrospective/

virtualization and cloud team
embedded linux and device driver team

webkit team
https://planet.igalia.com/webkit/

graphics team
https://blogs.igalia.com/javed/igalia-s-latest-contributions-to-graphics/
linux kernel team 
https://www.igalia.com/2026/01/30/Igalia-Kernel-Team-2025-Achievements-A-Retrospective.html

All team 180

# 2026-06-24

17,188.32

17,034.95

99.5

hyperlink = atspi.Accessible.get_hyperlink(node)
assert hyperlink is not None, "hyperlink interface should be present for link role"

link = hyperlink.get_uri(0)
assert link == "https://example.com/"

# 2026-06-23

In linux, firefox


In linux, chrome without mathml anchor element patch:
HTML <a href>	ATSPI_ROLE_LINK	是	只有标准的 HTML 链接被正确识别为 LINK。
HTML <a> (无 href)	ATSPI_ROLE_SECTION	否	被识别为通用容器。
MathML <a href>	ATSPI_ROLE_SECTION	否	关键点：Chrome 不将 MathML 链接提升为 LINK 角色。
MathML <a> (无 href)	ATSPI_ROLE_SECTION	否	被识别为通用容器。

元素状态,实际角色 (Role),是否存在 Hyperlink 接口,说明
"<a href=""..."">",IA2_ROLE_TEXT_FRAME,是,Firefox 将 MathML 链接视为文本框架而非顶级链接对象。
<a> (无 href),IA2_ROLE_TEXT_FRAME (推测),是,Firefox 意外地为无 href 的 MathML 链接也挂载了链接接口。

In windows:
mathml a element in firefox
1. with href mapped to IA2_ROLE_TEXT_FRAME with Hyperlink 接口
2. without href mapped to IA2_ROLE_TEXT_FRAME with Hyperlink 接口
3. mrow mapped to IA2_ROLE_UNKNOWNN

in chrome without mathml anchor element patch
1. with href mapped to IA2_ROLE_SECTION without Hyperlink 接口
2. without href mapped to IA2_ROLE_SECTION without Hyperlink 接口
3. mrow mapped to ROLE_SYSTEM_GROUPING without Hyperlink 接口

python ./wpt run firefox --binary "$env:USERPROFILE\scoop\apps\firefox\current\firefox.exe" --no-headless .\core-aam\aamtests\role\mathml-link.py

Notes
-----
To set profile 'Scoop' as *DEFAULT*, or profiles/settings was lost after update:
- Run 'Firefox Profile Manager', choose 'Scoop' then click 'Start Firefox'.
- Visit 'about:profiles' page in Firefox to check *DEFAULT* profile.
For details: https://support.mozilla.org/en-US/kb/profile-manager-create-remove-switch-firefox-profiles

cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor

echo "performance" | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
echo "powersave" | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

./wpt run chrome mathml-aam/aamtests/mathml-a-element.py --binary /home/tannal/tannalwork/projects/chromium/src/out/Default/chrome --binary-arg="--enable-blink-features=MathMLAnchorElement"

git branch --set-upstream-to=mathml-a-element-without-idl

remote:   https://chromium-review.googlesource.com/c/chromium/src/+/7940188 [mathml] Initial Support for MathMLAnchorElement under MathML namespace
remote:   https://chromium-review.googlesource.com/c/chromium/src/+/7956538 [mathml] Support Origin API for MathMLAnchorElement
remote:   https://chromium-review.googlesource.com/c/chromium/src/+/7970997 [mathml] Implement target and hyperlinkutils for MathML a element [WIP]
remote:   https://chromium-review.googlesource.com/c/chromium/src/+/7969459 [mathml] Implement download attribute for MathML a element [WIP]

tannal@desktop:~/tannalwork/projects/chromium/src$ git rebase-update -n
Skipping layout-table: No upstream specified
Skipping css-font-feature: No upstream specified
mathml-a-element-without-idl up-to-date
feature/mathml-anchor-element up-to-date
Rebasing: mathml-a-origin
Failed! Attempting to squash mathml-a-origin ... Failed!

Here's what git-rebase (squashed) had to say:

Auto-merging third_party/blink/renderer/bindings/generated_in_core.gni
Auto-merging third_party/blink/renderer/bindings/idl_in_core.gni
Auto-merging third_party/blink/renderer/core/css/mathml.css
CONFLICT (content): Merge conflict in third_party/blink/renderer/core/css/mathml.css
Auto-merging third_party/blink/renderer/core/dom/element.cc
Auto-merging third_party/blink/renderer/core/dom/visited_link_state.cc
Auto-merging third_party/blink/renderer/core/mathml/mathml_anchor_element.cc
CONFLICT (add/add): Merge conflict in third_party/blink/renderer/core/mathml/mathml_anchor_element.cc
Auto-merging third_party/blink/renderer/core/mathml/mathml_anchor_element.h
CONFLICT (add/add): Merge conflict in third_party/blink/renderer/core/mathml/mathml_anchor_element.h
Auto-merging third_party/blink/renderer/core/mathml/mathml_anchor_element.idl
CONFLICT (add/add): Merge conflict in third_party/blink/renderer/core/mathml/mathml_anchor_element.idl
Auto-merging third_party/blink/renderer/platform/runtime_enabled_features.json5
Auto-merging third_party/blink/web_tests/TestExpectations

error: could not apply ba7c9b859f177... git squash commit for mathml-a-origin_squash_attempt.
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
hint: Disable this message with "git config set advice.mergeConflict false"
Could not apply ba7c9b859f177... # git squash commit for mathml-a-origin_squash_attempt.

Squashing failed. You probably have a real merge conflict.

Your working copy is in mid-rebase. Either:
 * completely resolve like a normal git-rebase; OR
 * abort the rebase and mark this branch as dormant:
       git rebase --abort && \
       git config branch.mathml-a-origin.dormant true

And then run `git rebase-update -n` to resume.


tannal@desktop:~/tannalwork/projects/chromium/src$ git rebase-update
Skipping css-font-feature: No upstream specified
Skipping layout-table: No upstream specified
Fetching origin
remote: Counting objects: 9604, done
remote: Finding sources: 100% (58776/58776)
remote: Total 58776 (delta 31121), reused 57052 (delta 31121)
Receiving objects: 100% (58776/58776), 135.15 MiB | 10.49 MiB/s, done.
Resolving deltas: 100% (31121/31121), completed with 7463 local objects.
From https://chromium.googlesource.com/chromium/src
   27a3ab53b7101..f19054bdb3d2a  lkgr       -> origin/lkgr
   c5ef57dc23150..706c4634a560d  main       -> origin/main
Rebasing: mathml-a-element-without-idl
Rebasing: feature/mathml-anchor-element
Your working copy is in mid-rebase. Either:
 * completely resolve like a normal git-rebase; OR
 * abort the rebase and mark this branch as dormant:
       git rebase --abort && \
       git config branch.feature/mathml-anchor-element.dormant true

And then run `git rebase-update -n` to resume.


I rebased the CL to resolve merge conflicts with main. No functional changes were made.

# 2026-06-22

PS C:\Users\tannal> # 找到你的安装路径，执行启动参数
PS C:\Users\tannal> & "C:\Users\tannal\scoop\apps\lenovolegiontoolkit\current\Lenovo Legion Toolkit.exe" --skip-compat-check
PS C:\Users\tannal>

# 2026-06-21

在 BIOS 里稍微拉低一点电压（UnderVolt，降压不降频），让它稳稳地在 $5.0\text{ GHz} \sim 5.1\text{ GHz}$ 长期不降频全速冲刺，这才是性价比和效率最高的“编译神机”状态！

sdkmanager --install "platform-tools" "platforms;android-36" "build-tools;36.0.0"

按照你目前的代码密度和书写习惯，100 M Token 的超长上下文，可以装下整整 920.8 万行 代码！

包含媒体文件的真实数据:

376MB/年

20年 7.34GB
40年 14.69GB

20 年能产生多少聊天记录？
2.89GB

40 年能产生多少聊天记录？

5.78GB

bunx turndown-cli 我的活动记录.html > output.md

If your Gemini sidebar is empty/missing and you urgently need to access your chats, don't panic! Your conversations haven't been deleted. They are still safely stored on Google's servers.

You can download everything using Google Takeout, but warning: the most obvious option there doesn't actually download your chat text.

Here is how to do it the right way:

Step 1: Access and clear selection

Go totakeout.google.com.

Right at the top of the list, click "Deselect all" (so you don't end up downloading gigabytes of unnecessary data from your Google account).

Step 2: Find the right spot (The Trick)

Scroll down and DO NOT check the "Gemini" box (this option only downloads your custom "Gems" settings, not your chat history).

Instead, look for the "My Activity" option.

Check the box next to "My Activity".

Right below that, click the button that says "All activity data included".

In the pop-up window, click "Deselect all" and then check ONLY the "Gemini Apps" option. Click OK.

Step 3: Export

Scroll all the way to the bottom of the page and click "Next step".

Keep the default settings (Export once, .zip file) and click "Create export".

Wait for Google to email you saying your file is ready, then download it.

Step 4: Where is the actual text?

Extract the .zip file on your computer.

Open the folder path: Takeout > My Activity > Gemini Apps.

Ignore the folders/files with weird names or hashes. These loose files are just the images, PDFs, videos, or code snippets you attached or generated during your chats.

Look for the main file named My Activity.html.

Double-click it! It will open in your web browser as a giant, single webpage containing your entire chat history in plain text. Just use Ctrl+F to search for the specific conversations or keywords you need.

Hope this helps anyone who is locked out of their work right now!

https://www.reddit.com/r/GeminiAI/comments/1r92ehg/how_to_download_your_full_gemini_chat_history/
export gemini chat history

gemini chat exporter

https://github.com/amazingpaddy/ai-chat-exporter

install flutter on windows without Android Studio

https://www.youtube.com/watch?v=4GVg62WRa5g&t=18s

# 2026-06-20

配件类型,推荐型号,闲鱼/电商真实行情价 (元),🛠️ 硬核改动原因与极客调校建议（必读）
CPU（大脑）,选项①：AMD Ryzen 9 7950X选项②：AMD Ryzen 9 9950X,7950X：1700 - 1900 9950X：2500 - 2900,
【纠结决断指南】：两颗都是16大核32线程。如果你追求【1快钱买最多纯算力】，闭眼选 7950X；如果你写代码【对主机风扇噪音敏感，且希望风冷更冰凉】，多花1000元买 9950X 绝对不后悔，
它的 4nm 工艺能效无敌。

主板（骨架）,微星 (MSI) MAG B650M MORTAR WIFI (迫击炮),900 - 1000,【
完美承载】：12+2+1相（80A）暴徒级供电，哪怕16核全开满载跑几个小时编译，主板供电也稳如磐石。如果是搭配 9950X，装机前记得用它后置的 Flash BIOS 按钮无CPU把BIOS刷到最新。
内存（血条）,宏碁掠夺者 / 芝奇 DDR5 6000MHz 64GB (32GB × 2) 套装,1300 - 1500,【物理铁律】：必须只买两根！ 誓死不插满4根内存。收到货后，死死插在主板的第 2 槽和第 4 槽（A2/B2 黄金位）。开机进微星BIOS，一键点亮 EXPO 图标，在 Ubuntu 下直接享受 6000MHz 满血双通道带宽，彻底拒绝 Chromium 编译爆 OOM 错误。
固态（仓库）,致态 (ZhiTai) TiPro7000 2TB 或 三星 990 PRO 2TB,950 - 1150,【绝不妥协】：这两款都带有独立的物理高速缓存（DRAM）。Chromium 编译有成百上千个 .cc 和 .h 碎文件疯狂写入，如果贪便宜买了无缓存（DRAM-less）固态，写到后面速度会暴跌。这两款旗舰盘能确保全程高速，不掉速。
散热器（核心）,利民 (Thermalright) 索林 Thor X77 或猫头鹰 (Noctua) NH-D15 G2,索林: 350 - 450猫头鹰: 900 - 1100,【重磅改动：淘汰水冷！】：彻底砍掉水冷，换上风冷界天花板。利民索林是全铜回流焊的性能怪兽，热容量极大；猫头鹰 D15 G2 带有 AMD 物理偏置（Offset）扣具，能让铜底正对 9950X 偏下的发热核心。【装机调校】：进BIOS将 CPU 的 Thermal Limit (温度墙) 手动锁死在 85°C，风冷风扇会非常安静，且编译算力几乎零损失。
电源（动力）,海韵 / 长城 / 航嘉 750W 或 850W ATX 3.0 金牌全模组,500 - 650,【风冷红利】：因为你不用水冷，且使用 7950X/9950X 自带的核显亮机（不加独立显卡），整机满载编译功耗只有 260W 左右！其实 650W 都绰绰有余。推荐 850W ATX 3.0 是为你以后万一想加装 RTX 4080/5080 等高阶显卡跑本地 AI 大模型预留充足动力。
机箱（外壳）,先马 (Sama) 邻家大院 / 联力 216 / 分形工艺 (Fractal Design) 流行风,250 - 450,【风冷命门】：风冷机箱的命根子在**“前进后出”的物理风道**。必须选前置面板全网眼（Mesh）透风、且前置自带 2 个 14cm 大风扇的机箱。把 16 核爆发出的 230W 热量一秒钟都不要滞留，直接抽出机箱。

```
# 1. 切换到你最顶层的这个 WIP 分支（或者直接在当前分支）
# 确保本地代码处于 Commit C 上

# 2. 强行把本地的提交树和远端的最新的分支进行变基拉平
# 这个命令会自动帮你识别 Change-Id，把本地的所有 Commit 顺着最新的依赖关系重新洗一遍
git cl rebase

# 3. 重新上传最顶层的 Commit C
# 这会告诉 Gerrit：“我已经把最新的 A 和 B 作为我的基底了，请刷新依赖树！”
git cl upload
```

./out/Default/content_browsertests --gtest_filter=DownloadContentTest.SVGAnchorDownloadAttribute --no-headless

adb shell cmd package install-existing

CPU (大脑)	AMD Ryzen 9 7950X (散片)	2300 - 2500【绝对核心】 16大核32线程 + 64MB巨量三级缓存。全核并发编译时完全不缩水，比带小核的 Intel 13/14代更稳定、速度更快。
主板 (骨架)	微星 (MSI) MAG B650M MORTAR WIFI (迫击炮)	950 - 1050	12+2+1 相供电，带 7950X 毫无压力。支持双 PCIe 4.0 M.2 固态，拓展性极佳，自带高带宽无线网卡。
内存 (血条)	宏碁掠夺者 / 芝奇 DDR5 6000MHz 64GB (32GB × 2) 套装	1300 - 1500	【编译死命令】 32G 内存链接 Chromium 时极易爆 OOM 错误。必须 64G 起步！选 6000MHz 是因为这是 Zen 4 的最佳内存甜点频率。
固态硬盘 (仓库)	致态 (ZhiTai) TiPro7000 2TB 或 三星 990 PRO 2TB	900 - 1100	【不能省钱】 必须带有**独立物理缓存（DRAM）**的旗舰 PCIe 4.0 固态。Chromium 编译有海量碎文件读写，无缓盘写到后面会严重掉速至狗屎级。
散热器 (降温)	瓦尔基里 (Valkyrie) A360 或 九州风神 冰魔方 360	400 - 500	7950X 全核编译时发热量极大，必须上 360mm 一体式水冷。这两个型号能轻松将其压制在安全温度内，拒绝编译中途降频。
电源 (动力)	航嘉 / 海韵 / 长城 850W ATX 3.0 金牌全模组	500 - 650	为 CPU 持续 230W+ 的极限压榨提供稳定供电。预留了 ATX 3.0 标准和足够功率，方便你以后随时加装高性能显卡。
机箱 (外壳)	长城 / 先马 / 联力 (选能装下 360 水冷的侧透/网面机箱)	200 - 300	选前置或顶置支持 360 水冷、前置面板通风良好的“高风道”机箱，散热好不好直接决定了你的编译速度。
显卡 (亮机/游戏)
若纯编译：使用 7950X 自带的核心显卡


若兼顾游戏/AI：加装 RTX 4060Ti 16G 或 RTX 4070 Super

0


(加卡 3000-4500)

7950X 自带亮机核显。如果你的工作完全是 C++ 编译、Linux 服务器调试，不需要买显卡！如果你要兼顾大模型 AI 调试或打 3A 游戏，再根据预算加卡。
总计
纯编译生产力（不加独显）：约 6500 - 7100 元


全能游戏/AI生产力（加独显）：约 9800 - 11500 元

[Weekly report 4]

Worked hours: 27h:30min

Tasks:

The pr for core-aam link element role mapping wpt tests has been merged [1]

Created an issue about javascript: url navigation and execution in mathml anchor element [2]

Created a CL for dropping the javascript: url handler support in chromium [3]

Submit a WIP CL and a draft pr for mathml anchor element aam tests and role mapping ability in chromium [4]

Submitted a WIP CL for privacy enforcement of mathml anchor element in canvas/dom [5]

Adds two tests for MathMLElement attributeStyleMap in wpt tests [6]

Submitted a WIP CL for swapping hyperlinkElementUtils mixin in SVGAElement [7]

Next:

Add origin API support for svg a element

Raise disscussions of MathMLAnchorElement and it's api in webkit and firefox standard positions repo

Write mathml-aam web platform tests in pytest for mac ax api, the linux part is done [8]

Working on include HyperlinkElementUtils mixin in SVGAElement [9]

Working on MathMLAnchorElement idl support in firefox

Follow the discussion about MathML a element aam a11y mapping [10]

Links:

[1] https://github.com/web-platform-tests/wpt/pull/60490

[2] https://github.com/w3c/mathml-core/issues/333

[3] https://chromium-review.googlesource.com/c/chromium/src/+/7992255

[4] https://chromium-review.googlesource.com/c/chromium/src/+/8011647

[5] https://chromium-review.googlesource.com/c/chromium/src/+/8010987

[6] https://chromium-review.googlesource.com/c/chromium/src/+/8010506

[7] https://chromium-review.googlesource.com/c/chromium/src/+/8015702

[8] https://github.com/web-platform-tests/wpt/compare/master...tannal:wpt:mathml-aam

[9] https://issues.chromium.org/u/1/issues/512726601

[10] https://github.com/w3c/mathml-aam/issues/39#issuecomment-4599880496

拿到一加 Ace 5 Pro 后，你的标准操作流应该是这样的：申请深度测试：开机进系统后，去一加社区或指定入口下载“深度测试 App”，提交解锁申请。下载固件提取 Boot 镜像：在等待解锁期间，去 GitHub 或酷安一加专区，根据你的当前系统版本，直接提取 init_boot.img。注入 KernelSU / Apatch：用官方工具或面具将 KernelSU 注入到镜像中，等手机解开 BL 锁后，通过电脑一行命令 fastboot flash init_boot 刷入。尽情自动化：安装 LSPosed 框架和 Tasker，直接去停用你不需要的系统广告。如果你预算在 $3000 - 4000\text{ 元}$ 之间，想要一台能够被你完全掌控、打游戏到飞起、且充满折腾乐趣的性能怪兽，一加 Ace 5 Pro 是目前全行业绝无仅有的最优解，可以直接无脑冲。

# 2026-06-15

adb shell pm disable-user com.android.updater
adb shell pm uninstall -k --user 0 com.android.updater
adb shell pm enable com.android.updater

export SISO_CREDENTIAL_HELPER=google-application-default

gcloud auth application-default login

# 2026-06-14

Make MathML links draggable

https://chromestatus.com/feature/5196074156032000

[Weekly report 3]

Worked hours: 30h:30min

Tasks:

Created a chromestatus feature for mathml anchor element [1]

Sent a intent to prototype to blink-dev for mathml anchor element feature [2]

Working on MathML anchor element origin API support [3]

Address feedback and comments from Fredrik Söderquist for my initial support for mathml CL [4]

Adds href, target, hyperlinkElement mixin to mathml anchor element, add wpt tests for them [6]

Adds download attribute to mathml a element and add tests for it [11]

illed on Friday, recovered on late sunday :-)

Next:

Working on include HyperlinkElementUtils and Origin API mixin for SVGAElement [5]

Adding more tests for attributeStyleMap in wpt tests.

Raising disscussions of MathMLAnchorElement and it's api in webkit and firefox standard positions repo [7] [8]

Adds rel / relList attributes support for mathml a element and tests them, see svg[9]

Adds ping and referrerpolicy attributes and tests them in mathml a element, see svg[10]

Working on the a11y mapping for core-aam, html-aam and mathml a element, doing followup pr of the core-aam link role mapping pr

Try to solve Aham font loading issue in the test of mathml anchor element CL

Working on MathMLAnchorElement idl support in firefox

I'm quite interesting in html in canvas api, maybe ask Stephen Chenney about it in the future. [12]
It's just like the spirit of Houdini project

Currently focus on the mathml stuff first. :-)

Links:

[1] https://chromestatus.com/guide/editall/6543819626643456

[2] https://groups.google.com/a/chromium.org/g/blink-dev/c/kmtYoVZjtZE

[3] https://chromium-review.googlesource.com/c/chromium/src/+/7956538

[4] https://chromium-review.googlesource.com/c/chromium/src/+/7940188?tab=comments

[5] https://issues.chromium.org/u/1/issues/512726601

[6] https://chromium-review.googlesource.com/c/chromium/src/+/7970997

[7] https://github.com/WebKit/standards-positions

[8] https://github.com/mozilla/standards-positions

[9] https://chromium-review.googlesource.com/c/chromium/src/+/6274068

[10] https://chromium-review.googlesource.com/c/chromium/src/+/7008071

[11] https://chromium-review.googlesource.com/c/chromium/src/+/7969459

[12] https://html-in-canvas.dev/docs/overview/

tannal@desktop:~/tannalwork/projects/chromium/src$ git rebase-update
Skipping layout-table: No upstream specified
Skipping css-font-feature: No upstream specified
Fetching origin
remote: Counting objects: 1409, done
remote: Finding sources: 100% (649/649)
remote: Total 649 (delta 203), reused 635 (delta 203)
Receiving objects: 100% (649/649), 1.25 MiB | 300.00 KiB/s, done.
Resolving deltas: 100% (203/203), completed with 42 local objects.
From https://chromium.googlesource.com/chromium/src
   2013304155383..e32418f5632b1  lkgr       -> origin/lkgr
   b9a7cc5bde906..bdf9bb0e2b2b5  main       -> origin/main
Rebasing: html-idl-refactor
Rebasing: main
Rebasing: element-factory-template
Rebasing: feature/mathml-anchor-element
Rebasing: mathml-a-element-without-idl
Deleted branch element-factory-template (was 015c3fdbf37d6).
Deleted branch main (was bdf9bb0e2b2b5).

Running `git gc --auto` - Ctrl-C to abort is OK.

# 2026-06-06

https://searchfox.org/firefox-main/source/accessible/base/ARIAMap.cpp#853

https://source.chromium.org/chromium/chromium/src/+/main:third_party/blink/renderer/core/html/aria_properties.json5;l=241?q=third_party%2Fblink%2Frenderer%2Fcore%2Fhtml%2Faria_properties.json5

https://searchfox.org/wubkat/source/Source/WebCore/accessibility/AccessibilityObject.cpp#3601

[Weekly report 2]

Worked hours: 26h:15min

Tasks:

Opened an issue related to hyperlink like elements idl refactoring in firefox [1]

Did a workaround for HTMLAreaElement hreflang and type attributes behavior change [2]

Address issues and feedbacks of the idl refactoring CL [2]

Filed an issue of reusing HTMLHyperlinkElementUtils for MathML <a> idl interface which is resolved on Thuesday [3]

Opened a small pr in core-aam test for html anchor element and it will be merge next week [4]

Created chromestatus feature [5] on [2] and sent a intent to ship to blink-dev [6]

Opened a small chromium issue of some change of binding generation script [7]

Sent a CL for the binding generation script change which is merged on Friday [8]

Next:

Working on my mathml anchor element CL for chromium, send a intent to ship to blink-dev

Working on the a11y mapping for core-aam, html-aam and mathml a element, maybe doing followup prs of [4]

Try to solve Aham font loading issue in the test of mathml anchor element CL

Working on MathMLAnchorElement idl support in firefox

Follow the discussion about MathML a element aam a11y mapping [9]

Links:

[1] https://bugzilla.mozilla.org/show_bug.cgi?id=2045388

[2] https://chromium-review.googlesource.com/c/chromium/src/+/7899676

[3] https://github.com/w3c/mathml-core/issues/331

[4] https://github.com/web-platform-tests/wpt/pull/60490

[5] https://chromestatus.com/feature/5070356302921728

[6] https://groups.google.com/a/chromium.org/g/blink-dev/c/FEeoLfm2yg4

[7] https://issues.chromium.org/u/1/issues/522454845

[8] https://chromium-review.googlesource.com/c/chromium/src/+/7922427

[9] https://github.com/w3c/mathml-aam/issues/39#issuecomment-4599880496

# 2026-06-04

./mach wpt testing/web-platform/tests/html/dom/reflection-text.html --log-raw wpt.log

git checkout -b html-idl-refactor origin/main

Bug 2039500 - Move hreflang and type to HyperlinkElementUtils r=emilio
https://phabricator.services.mozilla.com/D304947

```
# 1. 切回第一个分支，修改代码并人肉覆盖更新
git checkout feature-wip-1
# ... 修改代码 ...
git commit --amend
git cl upload   # 重新上传 CL-1 的 Patchset

# 2. 切换到第二个分支，使用 rebase 同步刚才的修改
git checkout feature-new-2
git rebase feature-wip-1
```

tannal@desktop:~/tannalwork/projects/chromium/src$ siso auth-check -project="rbe-chromium-untrusted" -reapi_instance="default_instance"
Logged in by google-application-default
use RBE instance "projects/rbe-chromium-untrusted/instances/default_instance"
access error: failed to get capabilities: rpc error: code = PermissionDenied desc = Permission "remotebuildexecution.blobs.get" denied on resource "projects/rbe-chromium-untrusted/instances/default_instance" (or it may not exist)
tannal@desktop:~/tannalwork/projects/chromium/src$

tannal@desktop:~/tannalwork/projects/chromium/src$ export SISO_CREDENTIAL_HELPER=google-application-default
tannal@desktop:~/tannalwork/projects/chromium/src$ siso auth-check
Logged in by google-application-default
use RBE instance "projects/rbe-chrome-untrusted/instances/default_instance"
access error: failed to get capabilities: rpc error: code = PermissionDenied desc = Permission "remotebuildexecution.blobs.get" denied on resource "projects/rbe-chrome-untrusted/instances/default_instance" (or it may not exist)

base 1 dbe2e3c0064fca8b5cf1bb57a61fe7cf5e91e7b4

gclient sync --force

# 2026-06-03

gdb -x tools/gdb/gdbinit --args out/Default/content_shell --single-process http://web-platform.test:8000/mathml/relations/html5-tree/anchor/anchor-ping.html

# 2026-05-31

./scrcpy --v4l2-sink=/dev/video9 --video-source=camera --camera-facing=back --camera-size=1920x1080 --no-playback -e

third_party/blink/renderer/modules/accessibility/ax_node_object.cc:2416

# 2026-05-30

② 如果发现不是浅克隆，怎么在原地“瘦身”？

如果你检查后发现不小心弄成了完整克隆，硬盘快爆了，你不需要删掉重新下载。你可以直接在 chromium/src 目录下运行以下命令，强行把当前仓库变成深度为 100 的浅克隆：

```bash
# 强行截断历史，只保留最近 100 个 commit
git fetch --depth=100

# 清理本地无用的历史缓存（释放硬盘空间）
git gc --prune=now
```

[Weekly report 1]

Worked hours: 42h:47min

Tasks:

Read documentation for and built chromium [1]

Opened a WIP PR for a chromium bug relating to MathMLAnchorElement [2]

Read documentation for testdriver in wpt tests, learning how to write good wpt tests [3]

Read past chromium review for mathml a11y mapping [4] [5]

Opened a PR for a MathML core spec change. [6]

Reading the RFC 204 of web platform tests.[8]

Reading documentation and build firefox localy [10]

Opened a PR for a firefox bug which is some refactoring tasks [11]

Next:

Resolve issues with PRs [2], and break down the CL into multiple small CL to review and land

Working on the a11y mapping for mathml a element

Reading how to write amm tests for mathml a element [7]

Follow the discussion about MathML a element aam a11y mapping [9]

Links:

[1] https://www.chromium.org/developers/how-tos/get-the-code

[2] https://chromium-review.googlesource.com/c/chromium/src/+/7896057

[3] https://web-platform-tests.org/writing-tests/testdriver.html

[4] https://chromium-review.googlesource.com/c/chromium/src/+/3207929

[5] https://chromium-review.googlesource.com/c/chromium/src/+/3222742

[6] https://web-platform-tests.org/writing-tests/aamtest.html

[7] https://github.com/w3c/mathml-core/pull/330

[8] https://github.com/web-platform-tests/rfcs/pull/204#issuecomment-3655616580

[9] http://github.com/w3c/mathml-aam/issues/39#issuecomment-4599880496

[10] https://firefox-source-docs.mozilla.org/setup/linux_build.html

[11] https://phabricator.services.mozilla.com/D304947

[Weekly report #1] <Subject>
[Weekly report #2] <Subject>
[Weekly report #3] <Subject>

# 2026-05-28

https://groups.google.com/a/chromium.org/g/cxx

# 2026-05-18


# 2025-06-22

https://www.nowcoder.com/feed/main/detail/7ca91f8889b6453ba86108f2ff305d0e?sourceSSR=users

# 2025-06-21


johannestan
eas build -p android --profile production

C:\Users\tj\AppData\Local\Android\Sdk\emulator

# 2025-06-20


# 2025-06-19

C:\Program Files\Microsoft Visual Studio\2022\Community\VC\\Auxiliary\Build\vcvarsall.bat" amd64

winget configure .\.configurations\configuration.dsc.yaml

"C:\Program Files\Microsoft Visual Studio\2022\BuildTools\VC\Auxiliary\Build\vcvars64.bat"


# 2025-06-18

"C:\Program Files\Microsoft Visual Studio\2022\BuildTools\VC\Auxiliary\Build\vcvarsall.bat"

https://github.com/Natooz/MidiTok

https://diffusion.csail.mit.edu/

# 2025-06-17


# 2025-06-16

movie-full-stack
intermediate-react-v6
React Native, v3
Cross-Platform Mobile Apps with Flutter
Introduction to Kotlin and Android Development

这正是解决此类问题（通常被称为“旅行商问题”的简化版或“容量受限路径问题”的特定变体）的经典贪心方法。

uv pip install huggingface-hub

huggingface-cli download runwayml/stable-diffusion-v1-5 --local-dir ./models/sd-v1-5

huggingface-cli download runwayml/stable-diffusion-v1-5 unet/diffusion_pytorch_model.safetensors

# 2025-06-15


# 2025-06-14

set environment NODE_OPTIONS "--max-heap-size=750"

NODE_OPTIONS='--max-heap-size=750' node

1. make money
2. health and fit
3. emotion & relaxing creativity
4. knowledge & skills
5. Resilience
6. people

https://www.bilibili.com/video/BV1AP411Y7bv/?spm_id_from=333.337.search-card.all.click&vd_source=7cd8ff38af0673e57d422f9be15e8d0e

新项目较少：近年来新开发的大型 Windows 桌面软件用 Delphi 的已经很少见，主流新项目多转向 C#（.NET）、C++、Electron、Qt、JavaFX、WPF、UWP、Flutter、甚至 Web 技术。

https://open.kattis.com/problems/rectanglesurrounding

# 2025-06-13

Bug 1913086 - Remove `javascript.options.experimental.json_parse_with_source` pref and JS shell option; r=bthrall

http://zlibrary24tuxziyiyfr7zd46ytefdqbqd2axkmxm4o5374ptpc52fad.onion

电影与娱乐：
政治与社会讨论：
技术/编程领域：
商业与金融：
体育赛事：
音乐/韩流：


底层的 TCP 连接缓冲区

TPM

scoop install tor-browser

Developer Relations (开发者关系)，简称 DevRel，是一个在科技公司中越来越重要的岗位。它的核心职责是建立、维护和培养公司与外部开发者社区之间的关系。

# 2025-06-12


https://sms-activate.io/cn/buy

HeidiSQL

https://issues.chromium.org/issues?q=status:open

curl "https://api.github.com/search/repositories?q=language:typst" \
-H "Accept: application/vnd.github.v3+json"

1、富人待人的共同點:明明知道這個人不行，但是他不提醒、不指點、不好為人師，即便是他的認知經驗都超過了對方，他也不會給對方的提建議。
因為無論你是指點、說教，都是需要消耗能量，情商最低的行為就是不停的講道理，智者戒口，愚者指點江山。能說服一個人的從來不是道理，而是南墻;能點醒一個人的從來不是說教，而是磨難。
2、母弱出商賈，父強做史郎，族旺留原籍，家貧走他鄉。父母弱，就要學著做生意去改變命運;父母強，就要學會背靠大樹去入仕為宮。如果宗族很強，就利用家族名望在本地發展，那如果家境貧寒，就需要遠走他鄉去尋找出路了。
3、放下助人情節，尊重他人命運。
社會的游戲規則，一層一層的難度系數和代價，都鎖死著不同的人，層層遞進。才會有這一句話:成年人，最終是被篩選出來的。你能賺得到多少錢，不是時間熬出來的，是社會中的他人把你篩選出來的。
4、帶你賺錢的人，約你學習的人，和你談人生的人，和你聊理想的人，處處為你加油打氣，這才是貴人。故意在人多的時候訓你的人，你別往心里去，他是小人，在沒人的時候，才罵你跟你交心的人，千萬要記住，他是你的貴人。
真正的貴人，會鼓勵你，指引你，幫助你，開拓你的眼界，糾正你的格局，帶給你正能量。
5、一句很有力量的話就是叫允許一切發生。
一切的發生，本身就是不可能去阻擋它的。有一句話叫境隨心變，所有不愉快的東西，你把它放在死亡面前你都可以包容，你都可以解釋，你就通了你就不會過得那麼擰巴了。吃飯，睡覺才是天大的事，其他都可以放放。
6、但凡有掙????的本事，沒有人會免費教給你，要麼交學費，要麼對方真的愿意幫你。不然做3年能成的事情，可能就要花上5年。
7、我很喜歡羅素的一句話:“屏蔽力”是一個人最頂級的能力。任何消耗你的人和事，多看一眼都是你的不對。
8、近幾年明白了一個道理:“就是人完全不需太懂事的，你只要形成自己的一套行事風格并發自內心不覺得有任何問題，那你身邊人就會自己調整，變換出一種能和你相處下去的模式和心態。
你不想想辦法，別人就想想辦法，非常神奇這叫“想辦法”守恒。
9、無論是什麼關系，提供不了情緒價值，給予不了經濟支持，給不了正面陪伴，三點不占一樣，舍棄才是明智之舉。
10、告訴你，“只要你擔心別人會怎麼看你，他們就能奴役你;只有你再也不從自身之外尋求肯定，那你才能真正成為自己的主人。

yarn config set httpProxy http://localhost:7897
yarn config set httpsProxy http://localhost:7897
yarn config set proxy http://localhost:7897 # 这是一个旧的/通用代理设置，通常httpProxy和httpsProxy更精确

# 2025-06-11

https://github.com/jellyfin

http://localhost:8080/movies/?q=man

# 2025-06-10

https://www.colorzilla.com/chrome/
做访谈 开人物志
北京圈 上海圈 广州圈 深圳圈 杭州圈 武汉圈 南京圈 成都圈

快手圈 湖南圈 中学圈 小学圈 大学圈 音乐圈 开源圈 jserv圈 工作圈 投资圈 创业圈

# 2025-06-09

movie-full-stack
https://frontendmasters.com/courses/vanilla-js-go/create-database-model-interface/
https://github.com/firtman/go-vanillajs/

scoop bucket add extras # 如果你还没有添加 extras bucket
scoop install btop

微信送饭

https://fontdrop.info/

吹风机 马桶 洗手台 挂钩 阳台 窗帘 窗户 衣柜 桌子 空调 热水器 耳机

内衣 外衣 内裤 外裤 拖鞋 运动鞋 休闲鞋 漱口杯 牙刷 牙膏 床 枕头 被子 剪刀 指甲刀 手机 充电器 电脑 充电器 电话

# 2025-06-08

https://www.cairographics.org/releases/

涌现（Emergence）：文章以椋鸟群舞、市场价格形成和语言演变为例，解释了“涌现”这一概念，即复杂行为并非来自中心控制，而是自发地产生于个体之间的简单互动

C:\Users\tannal\go\bin\hugo.exe。

go install github.com/gohugoio/hugo-extended@latest

# 2025-06-07

PS C:\Users\tannal\tannalwork\projects\parley> git reset --hard HEAD
HEAD is now at e1bf8e1 Correctly calculate trailing whitespace for all lines (#256)
PS C:\Users\tannal\tannalwork\projects\parley> git clean -fd

Gamma.app (被多次提及为“游戏规则改变者”)
使用 Claude 结合 Google Apps Script 来生成幻灯片
Slidev (以及如何将其与 Cursor 结合使用)
Manus AI (声称可以根据一个提示瞬间生成幻灯片)
Gemini (用于创建 HTML 格式的幻灯片)
Replit (用于快速构建此类工具)

https://www.zhihu.com/people/tomsheep

# 2025-06-06

Bug 1913086 - Remove `javascript.options.experimental.json_parse_with_source` pref and JS shell option

快手圈
中学圈
大学圈

Linebender圈
tc39圈
node圈
igalia圈
AI圈

toudaishi erji


根据您提供的图片，这台专业数字 KTV 功放的型号是 DK-8250

# 2025-06-05

4o：適合簡單問題。
o3：推理能力強，適合困難或深入問題。
4.1：適合 vibe coding。
o4-mini 系列：建議避免使用。
提到 4.5 也被許多人認為應避免。

# 2025-05-26



# 2025-05-25


# 2025-05-23

Adobe After Effects

# 2025-05-22

其实人们内心知道什么好什么不好，但“好”只有少数人能享受到，
此时你老说那多好，享受不到的就崩溃了，妈的凭什么你这么得瑟把你也搞臭再说
所谓不管穷而患不均，也就是财不外露、闷声发大财，同时嘴上公开说“我觉得还是那些落后东西比较好”，这样你就赢得了广大人民（aka享受不到好东西的人）的喜欢

北京： 作为国家的政治和文化中心，拥有众多顶尖高校、科研院所、大型央企总部和政府机构，以及大量高新技术企业，在教育、科研、政府决策、信息技术等方面具有突出优势。
上海： 作为国际金融中心和经济中心，在金融、贸易、高端服务业、科研创新等方面发展强劲，吸引了大量跨国公司总部和高端人才。
深圳： 以科技创新闻名，在信息技术、互联网、硬件研发等方面走在前列，拥有大量创新型企业和高技术人才。
杭州： 凭借互联网产业的优势崛起，在电商、数字经济、人工智能等方面具有领先地位。
广州： 作为南方重要城市，在商业服务、研发创新、教育等方面也有较强的实力。

其他一些在特定高科技领域或教育科研方面有优势的城市，如南京、武汉、成都、西安等，也在第四产业相关领域扮演着重要角色。

[x] 广东：141633.81 亿元
[x] 江苏：137008 亿元
[x] 山东：98566 亿元
[x] 浙江：90100 亿元
[x] 四川：64697 亿元
[x] 河南：63589.99 亿元
[x] 湖北：60012.97 亿元
[x] 福建：57761.02 亿元
[x] 上海：53926.71 亿元
[x] 湖南：53230.99 亿元
[x] 安徽：50625 亿元
[x] 北京：49843.1 亿元
[x] 河北：47526.9 亿元
[x] 陕西：35538.77 亿元
[x] 江西：34202.5 亿元
[x] 辽宁：32612.7 亿元
[x] 重庆：32193.15 亿元
云南：31534.1 亿元
广西：28649.4 亿元
[x] 内蒙古：26314.6 亿元
山西：25494.69 亿元
[x] 贵州：22667.12 亿元
[x] 新疆：20534.08 亿元
[x] 天津：18024.32 亿元
[x] 黑龙江：16476.9 亿元
[] 吉林：14361.22 亿元
[x] 甘肃：13002.9 亿元
[x] 海南：7935.69 亿元
[x] 宁夏：5502.76 亿元
[x] 青海：3950.79 亿元
[x] 西藏：2764.94 亿元

谷雪梅: 零一万物联合创始人，主要负责模型预训练和 C 端产品。文章说她近期已离职。
戴宗宏: 零一万物联合创始人、技术副总裁。文章说他本月初已离职创业。
李先刚: 零一万物核心团队成员，曾担任公司法定代表人等重要职务。文章说他已于2024年离职。
黄文灏: 零一万物核心团队成员。文章说他在2024年离职。
潘欣: 零一万物联合创始人之一。文章说他在2024年选择离开。
曹大鹏: 据称是零一万物联合创始人或早期核心成员人物。文章说他同样在2024年离职。
李开复: 文章提到他是零一万物带队的先生（领导者）。
马杰: 零一万物联合创始人。文章提到他近期被披露担任新成立的 AI 游戏相关公司“绿洲”的董事长，显示与零一万物体系仍有联系。

https://zh.wikipedia.org/zh-cn/%E6%9D%8E%E5%BC%80%E5%A4%8D

https://01ai.jobs.feishu.cn/index/

# 2025-05-21

“人”被定义在关系中： 在强调“二人”而非独立“一人”的文化中，
你的身份和价值不是由你独立思考什么、成就了什么来决定的，
而是由你在各种社会关系（家庭、单位、朋友、圈子）中的位置、
扮演的角色以及你与他人的互动来定义的。
你的“存在感”来自于你在关系中的位置和被他人认可的程度

“人我界线不明朗”和“在一起”感：
个体与群体界限模糊，很难形成一个清晰、独立的自我认知。
在这种情况下，个体更倾向于将自己视为群体的一部分，其价值感也更容易与群体的整体状态以及自己在群体中的相对位置挂钩。

“个人”的不发展和“自我压缩”：
由于文化不鼓励个体过于突出，“自我”发展受到压抑，缺乏强大的内在驱动力来构建完全独立的自我评价体系。
因此，个体更依赖外部的社会评价和比较结果来确认自己的价值。

“铲平主义”的另一面： “跟大家一样”或不比别人“差”成为一种重要的心理目标。
通过与周围人比较，了解自己是否处于群体期望的范围内，是否落后于人，这成为获得安全感和基本价值感的方式。
而如果能够在某些方面比“大流”稍好（但不至于“出头”到被“嫉妒”），也能获得一种相对的满足感。

ICE GSOC

Frontend + Open Source + AI + money

https://jobs.bytedance.com/referral/pc/position/detail/?token=MTsxNzQ3NzQ2NzYyOTAzOzczODcyMTc1OTIwNjA2NDI4NTM7NzQ4MzgxNDQ4NzE5MjAxMzA2Mzsx

# 2025-05-20



# 2025-05-19


# 2025-05-18

Compare-Object -ReferenceObject (Get-Content -Path reports\weekly\2024\2024-05-18.typ) -DifferenceObject (Get-Content -Path reports\weekly\2024\2024-04-26.typ)
Compare-Object -ReferenceObject (Get-Content -Path reports\weekly\2024\2024-05-18.typ) -DifferenceObject (Get-Content -Path reports\weekly\2024\2024-04-26.typ) -IncludeEqual -PassThru

# 2025-05-17

Bug 1951706 - Add JSMSG_TEMPORAL_TIMEZONE_INSTANT_AMBIGUOUS_DATE_SKIPPED error message; r=dminor!

C:\Users\tj\scoop\apps\flutter

https://soft-dev.org/

https://www.unitree.com/cn
https://www.brainco.cn/#/recruit

irm https://raw.githubusercontent.com/yuaotian/go-cursor-help/refs/heads/master/scripts/run/cursor_win_id_modifier.ps1 | iex

# 2025-05-16

20-30 AI
30-40 company
40-50
50-60

https://github.com/NatronGitHub/Natron

adb -s device1 pull $(adb -s device1 shell pm path com.android.vending | cut -d ":" -f2) ./GooglePlayStore.apk

adb pull /data/app/~~sLD0iaM6AGhtXJVVZ8qY9Q==/com.android.vending-gMMx523zKFMc2O50KsVZew==/base.apk ./GooglePlayStore.apk

# 2025-05-04


小公司/简单架构：主要靠日志、监控、人工经验。
大公司/复杂架构：全链路追踪、集中日志、自动化监控告警、应急预案、混沌工程等多手段结合。
分布式/分区/集群：核心是 traceId 串联全链路，日志和监控平台统一收集分析，自动化工具提升效率。

# 2025-05-03



# 2025-05-02

自己可以随意伤害别人的感受，但要求别人小心翼翼地对待自己的感受。

有人认为 Nvidia 的创始技术很大程度上来自 SGI，甚至有“技术转移”的嫌疑，SGI 曾起诉但未深究。
SGI 在 90 年代有两大图形架构（RealityEngine 和 InfiniteReality），之后创新乏力，最终在 2000 年代初破产。
SGI 曾有革命性的“Bali”项目（下一代高端图形架构），但因资金问题被砍，团队成员后来去了 Nvidia、ATI 等公司。
SGI 在好莱坞特效、NUMA 架构、多处理器服务器等领域有重大贡献，还捐赠了 XFS 文件系统给 Linux。
讨论还涉及 Cisco 的起源（据说直接“拿”了斯坦福大学的计算机技术），以及 SGI、Nvidia 之间的诉讼。
有人提到 Nvidia 名字中的 N 和 V 代表“New Version” of SGI firmware（未经证实的说法）。

curl -fsSL https://fnm.vercel.app/install | bash

Andrew Viterbi

学术界看大学开什么专业，老师开什么课，发什么论文
工业界看公司出什么产品，招什么人
其他看社交媒体就行
想看的远一点看看资本家投资方向
理解世界如此简单


研究 工程 商业化

Salary is viewed as a retention tool from the company's perspective

https://www.ai.engineer/

1. 做越久不會越穩，學越快越不會被淘汰。
2. 寫工作日誌不如寫部落格，績效不如作品集。
3. 對公司來說，薪水是買你不離職的代價，不是對你價值的肯定。
4. 努力工作不會讓你變有錢，只會讓你變得很忙。
5. 你薪水的最大漲幅，幾乎不會是待在原公司得到的。
6. 你不一定要因為被挖角而離職，但你不應該讓自己處於一個沒人想挖角的狀態。
7. 職場不是學校，考100分的人不一定得第一名。

還要讓對的人知道你做了什麼

今天是五月一日勞動節，分享五個越早知道越好的「職場管理」：
1. 做越久不會越穩，學越快越不會被淘汰。
-->很多人做十年，其實能力停留在做兩年。要意識到同一件事做十年本身就是警訊，如果你學得夠快，要不已經升遷，要不已經被挖角，很難同一件事情做十年。與其找穩定的工作，不如練一身穩定的自學能力，把自己變成哪裡都能混得下去的人，這叫做「學習力管理」。
2. 寫工作日誌不如寫部落格，績效不如作品集。
-->不要只讓公司裡的人知道你會什麼，甚至公司裡的人也不會在乎你會什麼。想要被挖角，要先被外面的人看到。被看到的人，是人家捧著錢主動來找你，沒被看到的人，只能很被動的在人力銀行跟一堆人競爭。職場不是學校，考100分的人不一定得第一名。不只是會做事，還要讓對的人知道你做了什麼，這叫「能見度管理」。
3. 對公司來說，薪水是買你不離職的代價，不是對你價值的肯定。
-->你值多少錢這件事情，可能連你自己都說不清楚，所以公司給你的薪水，與其說是買下你能創造的價值，不如說是買下萬一你離開了，公司所遭遇的麻煩有多大。如果你年資老，但你離職了可以換一個便宜的年輕人，那你真的不值多少錢。但如果你跑去競爭對手公司會造成潛在的傷害很大，那就算你什麼都不做，花錢把你留下來還是很值得！這叫「風險值管理」。
4. 努力工作不會讓你變有錢，只會讓你變得很忙。
-->在職場上的努力是基本，別在努力這件事情上追求獨特性，如果你立志成為最努力的人，你一定會成為公司裡工作最多的那個人。但如果你想要升官、想要發財，你要成為那個最能調動資源的人，而不是最忙的人。想想看，有一件事情你不會做，這時候公司裡有一個老鳥跟你說：閃開，讓專業的來！還有另一位老鳥跟你說：我幫你介紹一位前輩來教你！你會覺得哪一位對你來說是比較有能力的人？定義清楚供需失衡之處，運用策略連結資源創造多贏，能創造的價值比埋頭苦幹多幾百倍、幾千倍，這叫「定位力管理」。
5. 你薪水的最大漲幅，幾乎不會是待在原公司得到的。
-->公司對你的評價，大多停留在你進公司的那一瞬間。通常最能加薪的方式是被挖角（有人主動找你），其次是主動跳槽（自己換工作），最慢的是留在原地等公司加薪，公司只會照制度調整，不會主動重新評估你的市場價值。你不一定要因為被挖角而離職，但你不應該讓自己處於一個沒人想挖角的狀態，這叫「選擇權管理」。

# 2025-05-01


# 2025-04-28




# 2025-04-27

Bug 1953196 - Remove JSMSG_TEMPORAL_CALENDAR_DUPLICATE_FIELD error message. r=dminor!

浏览器/前端引擎开发工程师
系统/基础设施开发工程师
开源项目维护者/贡献者
前端/全栈开发工程师

Senior Engineer
Staff/Expert/Lead Engineer
Research Engineer
Open Source Maintainer/Advocate

# 2025-04-25

HAHA

# 2025-04-23


# 2025-04-20

Bug 1953204 - Reword JSMSG_TEMPORAL_PLAIN_MONTH_DAY_INVALID error message. r=dminor!

# 2025-04-18


# 2025-04-05

Bug 1037319 - Fix excessive NOP padding on ARM/ARM64 in ensureOsiSpace; r=nbp!

# 2025-04-04

Bug 1953192 - Remove JSMSG_TEMPORAL_DURATION_COMBINE_INVALID_SIGN error message; r=dminor!

# 2025-04-03

Mego Tan

他建议先证明核心思想可行，而不是试图一次解决所有潜在问题

# 2025-04-01


# 2025-03-31

Bug 1953192 - Remove JSMSG_TEMPORAL_DURATION_COMBINE_INVALID_SIGN error message; r=dminor!

# 2025-03-30


# 2025-03-29

Richael Hamming

# 2025-03-28

观察优秀的演讲者和作者，分析他们的技巧，并尝试将适合您风格的元素融入自己的表达中。

Written communication - Being able to write clear reports, papers, and documentation

Oral communication - Giving effective presentations and lectures

Casual conversation - Being able to make your point quickly in meetings or informal discussions

"You should study your successes. You don't study your failures, study successes.
Because when your time comes, you will know how to succeed. If you study failures, you'll know how to fail."
Study your successes, not your failures

You have one life to lead - make it significant by your own definition


Bug 1951737 - Reword JSMSG_TEMPORAL_DURATION_INVALID_NORMALIZED_TIME error message; r=dminor!

# 2025-03-27

Raph Levien
Tom Churchman
Taj Pereira
Alex Gemberg
Dominik Honnef
Laurenz Stampf

Bug 1953197 - Remove JSMSG_TEMPORAL_CALENDAR_INCOMPATIBLE_ERA error message; r=dminor!

# 2025-03-26

Bug 1953195 - Remove JSMSG_TEMPORAL_CALENDAR_INVALID_FIELD error message; r=dminor!

# 2025-03-23


# 2025-03-22


# 2025-03-20

Bug 1951734 - Reword JSMSG_TEMPORAL_DURATION_INVALID_NON_FINITE error message. r=dminor!

# 2025-03-17

Bug 1953200 - Remove JSMSG_TEMPORAL_PLAIN_TIME_CALENDAR_NOT_ISO8601 error message. r=dminor!

# 2025-03-13

Bug 1952021 - Remove JSMSG_TEMPORAL_PARSER_INVALID_CALENDAR_NAME error message; r=dminor!

# 2025-03-12

# 2025-03-08

第1次：2025年1月28日~29日
利率决议
第2次：2025年3月18日~19日
利率决议 + 经济展望（含点阵图）
第3次：2025年5月6日~7日
利率决议
第4次：2025年6月17日~18日
利率决议 + 经济展望（含点阵图）
第5次：2025年7月29日~30日
利率决议
第6次：2025年9月16日~17日
利率决议 + 经济展望（含点阵图）
第7次：2025年10月28日~29日
利率决议
第8次：2025年12月9日~10日
利率决议 + 经济展望（含点阵图）

# 2025-03-06

在现代社会中个人首先必须忠于体系，其次才能忠于小规模社区，因为如果小规模社区的内部忠诚强于对体系的忠诚，这样的社区会牺牲体系来为自己追求好处。

因为人类历史上的许多或大多数人都仅仅将糊口作为目标（为自己和自己的家庭获取日常的食物）。

# 2025-03-03

不是所有变化都意味着危险
人们的行为通常与你无关
给自己和他人多一些信任空间
如果影响生活，建议寻求专业帮助

ffmpeg -i input.mp4 -c:v libx264 -crf 28 -preset slower -c:a aac -b:a 96k output.mp4

Bug 1948113 - Reword JSMSG_TEMPORAL_MISSING_PROPERTY error message; r=dminor!

Differential Revision: https://phabricator.services.mozilla.com/D240567

# 2025-03-01

"工作收入追溯到自然资源"的论点：
所有经济活动最终依赖自然资源
食物来自农业/渔业
能源来自矿产/太阳能
原材料来自采矿/林业
"违背自然规律"的现代工作方式：
朝九晚五的固定作息
长时间室内办公
缺乏自然光照
过度久坐
脱离自然环境
"更自然的生活工作方式"建议：
弹性工作时间
更多户外活动
遵循自然昼夜节律
减少非必要消耗
追求可持续发展

所以，2004年3月11日出生的人，会在2026年3月11日那天满22岁。
20.97
23.33岁

# 2025-02-28



# 2025-02-27


# 2025-02-25

I've had marvelous partners all my life.
I think I got them partly because I tried to deserve them
and partly because I was wise enough to select them.

# 2025-02-23

what would

每天进行4小时的深度工作
每次工资的10%进行储蓄
每周锻炼3次
每天步行8,000步
每晚睡8小时
每天阅读5页书

早期职业
建议先加入研究型公司/实验室
积累深厚的技术功底
建立行业视野和人脉
参与前沿技术研发
中期转型
择机转入商业化公司
利用前期积累的技术优势
学习商业化和产品化能力
获得更好的职业发展机会
现代应用
可以考虑：
研究型公司：DeepMind, OpenAI, Anthropic
商业化公司：Google, Microsoft, Amazon
注意事项
关注技术趋势
保持学习能力
建立个人品牌
维护职业网络

Testing is good
Don't panic

https://phabricator.services.mozilla.com/

Bug 1948118 - Reword JSMSG_TEMPORAL_UNEXPECTED_PROPERTY error message; r=dminor!


Bug 1947949 - Remove unused NS_ERROR_HTMLPARSER_* codes. r?hsivonen

Differential Revision: https://phabricator.services.mozilla.com/D239239


git log -1 --pretty=%B > commit_message.txt

Java 和 Servlet 的兴起（1995 年）：
JSP 和 EJB（1999 年）：
Web 2.0（2000 年代初）：
现代 Web 开发（2010 年代及以后）：

# 2025-02-22


$action = New-ScheduledTaskAction -Execute "C:\Users\tannal\tannalwork\projects\notes\auto-commit.cmd"
$trigger = New-ScheduledTaskTrigger -Daily -At 21:47
Register-ScheduledTask -TaskName "AutoCommit" -Action $action -Trigger $trigger

schtasks /delete /tn "AutoCommit" /f

北京时间早上 9 点对应埃德蒙顿时间的前一天晚上 6 点（18:00）到 7 点（19:00）。

虽然您有在 Chromium 方面的贡献，但简历中没有详细说明您在 Chromium 项目中的具体工作或成就。如果您在 Chromium 的经验较少，可能会影响申请的竞争力。

您的简历中没有提到与多媒体处理或 GStreamer 相关的经验或项目。这个领域通常需要对音视频处理、流媒体技术等有深入的理解和实践经验。

Wolvic 是一个专注于虚拟现实的浏览器，您的简历中没有显示出与虚拟现实或相关技术（如 Java 和 Android 开发）相关的经验。如果您没有相关的背景或项目经验，可能不太适合这个方向。

虽然您在多个开源项目中有贡献，但这些贡献的具体内容和深度可能不如前面提到的领域那样直接相关。对于申请特定的职位，通常需要更具针对性的经验。

# 2025-02-21

# 2025-02-20

# 2025-02-19

https://git.savannah.gnu.org/cgit/patch.git/

```
# 安装 Scoop
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
irm get.scoop.sh | iex

scoop config proxy 127.0.0.1:7890
# 添加软件源
scoop bucket add versions
scoop install versions/zed-nightly
```

教育系统的理想：鼓励直面问题 追根溯源 寻找最优解 完全理解原理
工程实践的现实：避免风险 选择稳妥方案 快速解决问题 不追求完美

时间和资源 限制系统 复杂性历史 包袱团队 协作需求

连续空间映射到离散空间叫采样.

离散空间映射回连续空间叫重建(Reconstruction)或插值(Interpolation)。

真正的竞争优势不是保密，而是持续比别人跑得更快。

测试和修bug
时间评审和沟通成本
可能的技术难点
突发情况处理测试
修bug时间评审
沟通成本
可能的技术难点突发情况处理

前端播放器

使用 translate3d 触发GPU加速 使用 requestAnimationFrame 优化动画性能 缓存DOM查询结果 使用 transform 而不是改变 left/top 值
window.requestIdleCallback( nano.prefetch.bind(void 0, config, { kind: nano.GroupKind[type], enableHEVC: true, enableAV1: false }) );

CoT (Chain of Thought，思维链）搜索是一种提升AI推理能力的技术：

高校
科研院所
企业研发中心
医疗机构
政府研究机构
社会研究机构
非营利组织

# 2025-01-14 2

Eclipse的起源
Eclipse最初是由IBM公司在2001年开发的。
它的前身是IBM的VisualAge系列产品。
IBM投入了大约4000万美元来开发最初的Eclipse代码。
与Sun公司的关系
竞争关系：Eclipse最初是作为IBM对抗Sun公司的NetBeans IDE的一个战略举措。
NetBeans是Sun公司开发的开源IDE。
开源策略：为了与Sun的NetBeans竞争，IBM决定将Eclipse开源，并成立了Eclipse基金会来管理这个项目。
Java开发：尽管Eclipse和Sun存在竞争关系，但Eclipse仍然是一个主要的Java开发工具，而Java是由Sun公司创建的。
Eclipse基金会 2004年，IBM将Eclipse项目捐赠给了新成立的Eclipse基金会，使其成为一个独立的非营利组织。
这一举措增加了Eclipse的中立性和开放性。 与斯坦福大学的关系 虽然Eclipse与斯坦福大学没有直接的正式关系，但有一些间接的联系：

曝光不足：整体画面偏暗，细节损失较多，特别是在建筑物的暗部区域。
动态范围不足：夜景拍摄时高光（如建筑物上的灯光）和暗部（如水面和建筑物阴影部分）的反差较大，相机没有很好地平衡这种强烈的对比度。
画面有些模糊：可能是由于夜间拍摄时光线不足，导致需要降低快门速度，引起了轻微的手震。
改进建议：使用三脚架避免手震考虑使用HDR技术，拍摄多张不同曝光的照片后合成适当提高ISO感光度，
但要注意控制噪点可以尝试使用更大光圈的镜头后期处理时可以适当提升暗部细节，调整对比度

Nico 32

21

Anthropic AI21 Labs Covariant competition with OpenAI

这是 Crunchbase，一个提供公司、投资、创业者等商业信息的数据平台。主要功能包括：

"Everyone is entitled to scratch their own itch" - 这是开源社区常用的一句话，意思是每个人都有权按自己的想法解决问题
"but this seems like the most useless configuration language I've ever seen" - 但作者认为这个配置语言非常没用

RunwayML的开源替代：
Stable Diffusion - 开源的图像生成模型
ComfyUI - 开源的AI视频生成工具
AnimatedDiff - 用于生成动画的开源框架
Luma AI的替代：
Meshroom - 开源的3D重建软件
COLMAP - 开源的Structure from Motion工具
OpenMVS - 开源的多视图立体视觉系统
Leonardo.ai的替代：
Stable Diffusion web UI - 开源的图像生成界面
InvokeAI - 开源的AI艺术创作工具
AUTOMATIC1111的Stable Diffusion Web UI
视频生成相关的开源工具：
DeepFaceLab - 开源的换脸工具
MoviePy - 开源的视频编辑库
OpenCV - 开源的计算机视觉库

# 2025-01-13 2

重要工具
├── PIX - 图形调试
├── RenderDoc - 图形分析
├── VTune - CPU分析
└── NSight - NVIDIA性能分析

协同方案
{
  // 第一个项目
  "@koko/core": "1.0.0-alpha.20",
  "immer": "^3.2.0",  // 不可变数据处理
  "redux": "^4.0.1",  // 状态管理
  "redux-saga": "^0.16.2",  // 异步处理

  // 第二个项目
  "@vodka/block-model": "workspace:*", // 可能是文档模型
  "@vodka/model": "workspace:*",
  "quill-delta": "^4.2.2",  // 文本协同编辑
  "immer": "^3.2.0"
}
editor like client side project & 文档内部插件化架构

SSR首屏秒开
{
  // 第二个项目
  "@nestjs/cli": "^9.0.0",  // Nest.js SSR
  "react-loadable": "^5.5.0", // 组件懒加载
  "react-helmet": "^5.2.1",  // SEO优化
  "compression": "^1.7.4"    // 响应压缩
}

AST洗代码成TS工程化
{
  // 都有的
  "@babel/parser": "^7.14.4",
  "@babel/generator": "^7.14.3",
  "@babel/types": "^7.14.4",
  "typescript": "4.7.4",
  "ttypescript": "^1.5.12"
}

埋点和监控，数据平台

国际化支持
i18next

前端插件方案 sandbox & iframe
{
  // 第一个项目
  "@database/types": "workspace:*",
  "@database/ui": "workspace:*",

  // 第二个项目
  "@remote-ui/rpc": "1.4.1",
  "iframe-msg": "1.0.1"
}

前端应用SDK化嵌入

东亚：更强调集体认同，人际关系网络中的面子
西方：更注重个人尊严和权利，相对更个人主义

国家统计局：
人力资源和社会保障部：

34.3小时属于相对正常的水平，表明就业市场保持稳定。

在中国社交媒体微博上，有网友表示，“真正的产线工人，有周工作84小时以上的”；

# 2025-01-12 2.5


# 2025-01-11 2

yaml居然是的json超集

https://treeherder.mozilla.org/jobs?repo=try&revision=7d8729486988eee8de139f42d2e9978717674c78

# 2025-01-10 2

export MOZ_LOG_FILE="/tmp/mozilla_$(date +%Y%m%d_%H%M%S).log"
export MOZ_LOG_FD=2

# 2025-01-09 3

console.log(Object.getOwnPropertyDescriptor(window, 'CSSFontFeatureValuesRule'));

```bash
# 回退到指定 commit，但保留修改和暂存状态
git reset --soft HEAD~1  # 回退一个提交
# 然后可以重新提交，使用之前的信息
git commit -c ORIG_HEAD  # 重用上一个提交的信息
```

这是一个名为GTTM (Generative Theory of Tonal Music，调性音乐生成理论)的音乐分析系统。主要内容：
基本概念：
由音乐理论家Fred Lerdahl和语言学家Ray Jackendoff在1983年提出
目的是解释人类如何理解和感知音乐
受到乔姆斯基语言学理论的启发
四个主要分析层面：
分组结构(Grouping structure)：音乐如何被分成动机、乐句等
节拍结构(Metrical structure)：强拍弱拍的层级关系
时距归约(Time-span reduction)：音乐事件的时间层级关系
延展归约(Prolongational reduction)：音乐的张力和松弛模式
规则系统：
良构规则(Well-formedness rules)
偏好规则(Preference rules)
转换规则(Transformational rules)
这是一个试图用科学和系统化方法来分析音乐认知的理论，类似于语言学中分析语法的方法。它对音乐理论和认知音乐学有重要影响。

# 2025-01-07 3

meson --prefix /opt/linthesia build
n2 -C build
ninja -C build install #probably with sudo

计算机科学先驱:
Ivan Sutherland (图形学先驱)
Ken Thompson (Unix创始人)
Donald Knuth (计算机科学家)
Margaret Hamilton (NASA软件工程师)
科技公司领袖:
Steve Ballmer (微软前CEO)
Michael Dell (Dell创始人)
Larry Ellison (Oracle创始人)
Elon Musk (Tesla创始人)
创新者和企业家:
Reid Hoffman (LinkedIn创始人)
Marc Benioff (Salesforce创始人)
Sheryl Sandberg (Facebook前COO)
学术界人士:
Leonard Kleinrock (互联网先驱)
Butler Lampson (计算机科学家)
Barry Boehm (软件工程先驱)

API encapsulate knowledge

I managed to mostly avoid doing any work

Yi-Hsuan Yang

音乐生成系统相关:
Ravi Krishnaswami and Michael Clemens: "Building My Replacement: Experimental Methods in Evaluating Generative Music Systems"
Qianyi Sun and Claire Arthur: "An Interdisciplinary Approach to Evaluating Generative Music Systems with Musicologically-Informed Quantitative Metrics"

AI模型与数据集分析:
Michèle Duguay and Johanna Devaney: "Representations of Gender and Voice in Music Language Models and Datasets: A Critical Examination of the Gender Binary in MusicLM and MusicCaps"
Landon Morrison and Andrew McPherson: "Critical (Post-)Humanist Perspectives on 'Disentangled' Representations in AI Music"

音乐创作与系统设计:
Craig Vear, Fabrizio Poltronieri: "Musicking with Solaris – a systematic musicology method to identifying relationship building, togetherness and meaning-making in human-AI co-creativity"
Steve Benford, Marco Amerotti, Bob L. T. Sturm and Craig Vear: "Performing with AI as a Practice-led Methodology for AI Music"

音乐理论与AI:
Alex Rehding: "J.S. Bach, Musicology/Music Theory, and AI: Convergences and Divergences Between Disciplines"

# 2025-01-06 3

http://www.piano-midi.de/

https://app.element.io/#/room/!YjdVtWkyMLFjdRjkaX:matrix.org

https://cs.stanford.edu/~pliang/

Elements of Mathematics

Éléments de mathématique

meza lisp smmaltalk

大模型出来之后，搜索引擎就不用分语言了，因为大模型的embedding语言无关

louis monier是搜索引擎之父么？

https://www.youtube.com/watch?v=yHB_5WmRbho

https://docs.google.com/document/d/1FWnrKxjl0P-jY0CMPlzbXkH8xkKoX6nM4e2OXq1EGHU/edit?tab=t.0

Blink Heap                  V8 Heap
[ScriptWrappable]  ←→  [v8::Object]
       ↓                     ↓
[WrapperTypeInfo]      [EmbeddedData]

Box (立方体/长方体)
Sphere (球体)
Cylinder (圆柱体)
Capsule (胶囊体)
Plane (平面)
Cone (圆锥体)
Torus (圆环体)

# 2025-01-05 3

git -c http.sslVerify=false clone https://github.com/pytorch/pytorch.git

10.106.146.44

3582058

/cmd process handle SIGSTOP -n false -p false -s false


# 2025-01-04 3

sudo ptunnel -p 10.106.146.44 -lp 25565 -r 192.168.43.95 -R 25565

sudo apt install ptunnel
sudo ptunnel -v 4
sudo ptunnel -x your_password

curl https://littleskin.cn/session/minecraft/hasJoined?username=tannal

82.156.147.151

Pumpkin

vim ~/.tmux.conf

```
# 启用鼠标支持
set -g mouse on

# 增加滚动缓冲区大小
set-option -g history-limit 5000

# 设置vi模式按键绑定
set-window-option -g mode-keys vi

# 使用前缀键 + [ 进入复制模式
# 在复制模式下:
# - 空格键开始选择
# - 回车键复制选中内容
# - q 退出复制模式
```

echo '.youtube.com	TRUE	/	TRUE	1735689600	[cookie]' > cookies.txt
curl -LsSf https://astral.sh/uv/install.sh | sh

LD_PRELOAD=/opt/gperftools/lib/libprofiler.so \
CPUPROFILE=selfie.prof \
CPUPROFILE_FREQUENCY=1000 \
../selfie/selfie ../selfie/selfie.c

git clone https://github.com/gperftools/gperftools.git
cd gperftools

./autogen.sh
./configure --prefix=/opt/gperftools
make

所以，Go语言的并发模型主要是受到CSP理论的影响，而不是ISPC。它们是两种不同的并发/并行编程范式。

tree -I "target" | wl-copy

这种区别的理论意义:
系统的完备性
形式可达的功能在现有系统框架内可实现
形式不可达的功能需要扩展系统的表达能力
2. 系统的复杂度
形式可达的变更不增加系统的本质复杂度
形式不可达的变更引入新的复杂度层次
系统的演化
形式可达的改动是渐进式的
形式不可达的改动是革命式的
这确实类似于哥德尔不完备定理:
任何形式系统都有其表达极限
突破这个极限需要引入新的公理(结构)
系统扩展会带来新的不可达命题
这个观察对系统设计有重要启示:
识别系统的表达边界
评估功能扩展的本质复杂度
在必要时才引入新的抽象层次

虽然目前不是最活跃的玩家，但考虑到Anthropic的技术实力和研究深度，他们在音乐AI领域的潜在影响力不容忽视。
Google Research/DeepMind MusicLM AudioLM Music Transformer
Meta AI (Facebook) MusicGen AudioCraft
Microsoft Research Muzic SingSong
Stanford MuseNet
MIT
QMUL

OpenAI Jukebox
Harmonai Dance Diffusion
Yi-Hsuan Yang
领导台湾中研院的音乐AI研究组

Music ControlNet (2024)
MuseMorphose (2022-2023)
Theme Transformer (2022)
Jazz Transformer (2020)

避免在已有消息循环中再创建新的消息循环，应该使用异步回调的方式来处理。这不是指普通的事件处理机制，而是特指阻塞式的嵌套消息泵。

可能程序员只写make sense的代码，而不是写perfect和correct的代码，只是大多数时候make sense就是correct的

Query 和 Key 的分离设计：
- Q 代表"我想要什么"
- K 代表"我有什么"
- Q·K 计算相关性/匹配度
- 类似于数据库查询：
  - Q = 搜索关键词
  - K = 索引

先找到相关的信息(通过 Q·K)
2. 再提取有用的内容(通过 V)
最后合成所需的表示

# 2025-01-03 3

uv venv --python=python3.10 .venv


resmon.exe - 资源监视器

cd "C:\Program Files\Microsoft Office\Office16"
cscript ospp.vbs /sethst:kms.03k.org
cscript ospp.vbs /act

winget install Microsoft.OfficeDeploymentTool

<Configuration ID="0248227a-1b5f-413b-9d5c-83d451736957">
  <Add OfficeClientEdition="64" Channel="PerpetualVL2024">
    <Product ID="ProPlus2024Volume" PIDKEY="XJ2XN-FW8RK-P4HMP-DKDBV-GCVGB">
      <Language ID="zh-cn" />
      <ExcludeApp ID="Access" />
      <ExcludeApp ID="Lync" />
      <ExcludeApp ID="OneDrive" />
      <ExcludeApp ID="OneNote" />
      <ExcludeApp ID="Outlook" />
      <ExcludeApp ID="Publisher" />
    </Product>
  </Add>
  <Property Name="SharedComputerLicensing" Value="0" />
  <Property Name="FORCEAPPSHUTDOWN" Value="TRUE" />
  <Property Name="DeviceBasedLicensing" Value="0" />
  <Property Name="SCLCacheOverride" Value="0" />
  <Property Name="AUTOACTIVATE" Value="1" />
  <Updates Enabled="TRUE" />
  <RemoveMSI />
</Configuration>

"C:\Program Files\OfficeDeploymentTool\setup.exe"  /download config.xml

"C:\Program Files\OfficeDeploymentTool\setup.exe" /configure config.xml
setup /download config.xml

Android Internals:
- Volume 1: 系统基础
- Volume 2: 硬件和 HAL 实现
- Volume 3: 安全（开发中）
- Volume 4: 新卷（开发中）

find . -name "*.ipynb" -not -path "*/aosp/*"

find . -name "*.ipynb"

The Book of Why: The New Science of Cause and Effect
Causality: Models, Reasoning, and Inference

Causal inference in statistics

clang++ -Og test.cc -S -o test_arm64.S -target aarch64-linux-gnu
clang++ -Og test.cc -S -o test_riscv64.S -target riscv64-linux-gnu

Blender
这个故事也展示了开源软件的一个重要发展路径：从内部工具，到商业产品，最后转型为开源项目。这种转变让 Blender 不仅存活下来，还获得了更大的成功。

UIUC (University of Illinois Urbana-Champaign):
CMU (Carnegie Mellon University):
MIT (Massachusetts Institute of Technology):
Stanford University:
ETH Zurich:



# 2025-01-02 3

droidcam-cli -a -v 192.168.43.95 4747  # 替换为你的IP

sudo apt-get update
sudo apt-get install -y \
    qt6-wayland \
    qt6-qpa-plugins \
    qtwayland5

Mendel Rosenblum

获得好伙伴的方法：
- 努力配得上好伙伴
- 明智地选择伙伴

目标是互相成就而非单向索取

- 极端意识形态会"腌菜"你的大脑
- 年轻人容易陷入某种忠诚
- 不断重复正统意识形态会逐渐毁掉思维能力

- 不可靠是最致命的缺点
- 无论你有什么优点，不可靠都会毁掉一切
- 信守承诺应该成为自动的行为准则

社会进步与个人自由的平衡
技术发展与人性需求的关系
集体主义与个人主义的张力
社会运动中的心理动机

指出某些运动中存在的过度理想化倾向
分析了"政治正确"背后的心理机制
揭示了某些社会运动中的权力动机
描述了过度社会化可能带来的问题

技术发展带来便利的同时也产生了新的问题
人类对技术系统的依赖性越来越强
技术进步可能导致人类自主性的丧失
环境破坏和生态问题

工业化以后的世界普遍面临不生孩子的问题，本质是因为所有人的一辈子时间都被 "上班" 这个新的东西锁死
生孩子本质是农业社会闲暇时间多的产物（更重要的是时间自由，上班时即使有闲暇时间，也必须在单位
工业化大幅提高人类生活质量的同时，副作用就是要给 "高文明" 人类绝育，现在只是刚刚开始
解法也很简单，就是多放假。上 4 休 3，上 2 休 5，回到人类几万年来的 "自然" 的生活方式
毕竟 "上班" 这个事感染到全人类总共也就 200 年，而感染到中国全范围，总共也就 20 年
在这 20 年之前的漫长的 2000 年里，漫长的 2 万年里，人类都不是这么生活
"上班" 是个新东西，不上班才是正常的

F - 普通类
U - 继承自UObject的类
A - 继承自Actor的类
T - 模板类
I - 接口类
E - 枚举类型

例如：
FVector - 普通向量类
UTexture - 纹理对象类
ACharacter - 角色类
TArray - 数组模板
IInterface - 接口
ECollisionChannel - 碰撞通道枚举

标题提到 "A manifold polygon mesh has fans, not fins"（流形多边形网格有扇形，没有鳍片），这说明：

- fonttools (字体处理核心库)
- cu2qu (曲线转换)
- glyphsLib (Glyphs文件转换)
- ufo2ft (UFO转字体)
- fontbakery (字体质量检查)

NURBS (Non-Uniform Rational B-Splines):
Gregory Patch:
Pm (P-方法):

Subdivision Surfaces (细分曲面):
T-Splines:
IsoGeometric Analysis (等几何分析):
Neural Surfaces (神经曲面):

3D视觉重建领域

- fonttools (字体处理核心库)
- cu2qu (曲线转换)
- glyphsLib (Glyphs文件转换)
- ufo2ft (UFO转字体)
- fontbakery (字体质量检查)

贝塞尔曲线是一维的，使用Bernstein基函数的线性组合
贝塞尔曲面是二维的，使用Bernstein基函数的张量积

一个字符通常由多个贝塞尔曲线段组成:
- 主要使用二次和三次贝塞尔曲线
- TrueType主要使用二次贝塞尔曲线
- OpenType可以使用三次贝塞尔曲线

通常使用分段的二次和三次贝塞尔曲线
图中的"e"字母就是由多段三次贝塞尔曲线组成
每段曲线都有其自己的控制点（2-3个）

// - MoveTo
// - LineTo
// - QuadTo (二次贝塞尔)
// - CurveTo (三次贝塞尔)
// - ClosePath

# 2025-01-01 3

- 3D建模: Maya, 3ds Max, Blender
- 贴图制作: Photoshop, Substance Painter
- 动画制作: Maya, Motion Builder
- 音效制作: FMOD, Wwise
- 特效制作: Houdini

// 常用服务器框架
- KCP (可靠UDP协议)
- gRPC
- Photon
- SpatialOS

-- 需要多种数据库
- MySQL (用户数据、游戏数据)
- Redis (缓存、实时数据)
- MongoDB (日志、分析数据)
- Elasticsearch (搜索、日志分析)

- JIRA (任务管理)
- Confluence (文档管理)
- Git (代码版本控制)
- Perforce (资源版本控制)

SPIR-V (Vulkan)
GLSL (OpenGL)
MSL (Metal)
HLSL (DirectX)

多遍解析(Multi-pass Parsing):
延迟解析(Lazy Parsing):
上下文敏感解析(Context-Sensitive Parsing):
符号表集成(Symbol Table Integration):
预处理器集成(Preprocessor Integration):
错误恢复和容错(Error Recovery):
增量解析(Incremental Parsing):
并行解析(Parallel Parsing):

ROOT=https://raw.githubusercontent.com/chrisdonahue/sheetsage/main
wget $ROOT/prepare.sh && wget $ROOT/sheetsage.sh
chmod +x *.sh && ./prepare.sh

./sheetsage.sh https://www.youtube.com/watch?v=ULYksmjBwzY

MusicLM (Google, 2023):
AudioCraft (Meta, 2023):
Stable Audio (Stability AI, 2023):

- Julius O. Smith III (斯坦福)
  - 数字音频处理理论
  - 物理建模合成
  - CCRMA中心创始人

- Xavier Serra
  - SMS(频谱建模合成)
  - 音乐信息检索
  - MTG实验室创始人

- Dzmitry Bahdanau
  - 注意力机制
  - 序列到序列学习

- Ashish Vaswani
  - Transformer架构
  - 自注意力机制

- Curtis Roads
  - 微声学
  - 颗粒合成

- Jean-Claude Risset
  - 计算机音乐
  - 声音合成

理论突破：
- FFT快速算法
- 小波变换
- 深度学习

工具突破：
- Max/MSP
- SuperCollider
- TensorFlow/PyTorch

应用突破：
- Spleeter
- MuseNet
- AudioCraft


MuseNet (OpenAI):
Music Transformer (Google):
DeepBach (Sony):

MuseScore/Museformer:
AnthemScore Pro:
Logic Pro/MainStage:
Ableton Live + Max for Live:

STFT (短时傅里叶变换)处理
掩码生成
反STFT


pip install demucs
demucs --six-stems vocals,bass,drums,guitar,piano,other input.mp3

yt-dlp -x --audio-format mp3 "https://www.bilibili.com/video/BV1jiseeCEcR"

spleeter separate -p spleeter:2stems -o . ../yt-dlp/【张艺兴X陶喆X张加帅】《找自己》｜江苏卫视跨年演唱会\ \[BV1wW6dYTEFJ\].mp3

yt-dlp -x --audio-format mp3 "https://www.bilibili.com/video/BV1wW6dYTEFJ/?spm_id_from=333.337.search-card.all.click"

- 航空: CompCert + DO-178C
- 金融: Formal Methods
- 医疗设备: FDA 认证 + 形式化验证
- 核电站: IEC 61508 安全标准

Shu-yu Guo:
Google V8 团队的资深工程师
TC39 (ECMAScript 标准委员会) 的成员
主要专注于 JavaScript 语言规范和 V8 引擎实现
在 JavaScript 语言设计和实现方面做出了重要贡献
Yang Guo:
同样是 Google V8 团队的资深工程师
也是 TC39 成员
在 Node.js 和 V8 性能优化方面有很多贡献
经常在各种技术会议上分享 V8 相关的主题
Shu-yu Guo 是华裔美国人，而 Yang Guo 则来自德国。

adamk Chrome/V8 团队的高级工程师

STEM学生 = "Nerds/Geeks"
体育生 = "Popular/Cool"
艺术生 = "Creative/Free spirit"

生物技术/生命科学:
材料科学:
能源工程:
环境科学:
量子科技:
航空航天:
机器人工程:

6.824 分布式系统 (Robert Morris)
6.S081 操作系统 (Frans Kaashoek)
6.006/6.046 算法导论

Berkeley
CS61A/B/C 计算机基础trilogy (Brian Harvey/John DeNero)
CS162 操作系统
CS186 数据库系统

Carnegie Mellon (CMU)
15-213 CSAPP (Randy Bryant/David O'Hallaron)
15-445 数据库系统 (Andy Pavlo)
15-721 高级数据库系统

Stanford
CS144 计算机网络
CS143 编译原理
CS231n 深度学习计算机视觉
https://gfxcourses.stanford.edu/cs348b/spring22

# 2024-12-31 3

../mvnw javafx:run

配置即代码(IaC):
微服务架构模式:
可观测性(Observability):
函数式编程概念:
事件驱动架构:

响应式编程:
组件化开发:
CSS-in-JS理念:
虚拟DOM/差异化更新:
声明式UI:
状态管理模式:

9天的时间
https://app.element.io/#/room/!YjdVtWkyMLFjdRjkaX:matrix.org

所以计算机不需要"理解"领域知识，它只需要执行正确的指令序列。领域知识的"理解"发生在更高的抽象层次上。

当处于"Open"阶段时：
多参与社交活动和聚会
浏览社交媒体，与朋友互动
扩展社交圈，认识新朋友
参加群体活动和团队项目
保持与他人的联系和交流
当处于"Close"阶段时：
减少社交媒体使用时间
避免过多的社交活动
专注于个人项目和工作
进行独处和自我反思
把时间用在深度工作上
可以设置"请勿打扰"模式
关键是要在这两个阶段之间找到平衡：
根据工作和生活节奏调整开放和专注的比例
为两种状态设定明确的时间段
让周围的人理解你的工作方式
在需要专注时不要有社交压力
在开放阶段保持适度，不要过度社交

大语言模型、视频模型、图片模型、音频生成和处理、RAG 相关工具、AI 搜索和翻译工具、甚至他们自己做了 AI 播客的服务，还开发了几十个 AI 应用。

https://github.com/revoltchat/rvmob.git

超采样：采样多个点并平均（计算开销大）
Mipmap：预先过滤掉高频信息（更高效）

mipmap

# 2024-12-30 2

这些操作是固定的，不能修改其内部实现
我们只能通过着色器程序来控制输入和使用结果
理解这些步骤对于正确使用GPU功能很重要
所以"自动"不是魔法，而是硬件实现的固定功能管线的一部分。

与OpenGL/Vulkan的约定一致
构建一个以相机方向为基准的正交坐标系

这个除法将齐次坐标转换回欧几里得坐标
保持了投影变换的非线性特性
实现了近大远小的透视效果

x y z w -> x/w y/w z/w

C -> Go better c
C++ -> Rust better c++
java -> kotlin,scala,closure better java

C# -> F# (for functional programming in .NET)
JavaScript -> TypeScript,Dart
PHP -> Hack
Objective-C -> Swift
Pascal -> Delphi
BASIC -> Visual Basic -> VB.NET
Perl -> Raku (formerly Perl 6)
Fortran -> Chapel
Chapel is a modern parallel programming language that can be seen as a successor to Fortran for high-performance computing.
Lisp -> Clojure
Clojure is a modern Lisp dialect that runs on the Java Virtual Machine.
Erlang -> Elixir
SQL -> NoSQL languages (e.g., MongoDB's query language)
Shell scripting -> Python
MATLAB -> Julia


yarn add -D metro-react-native-babel-preset
import 'react-native-reanimated';

module.exports = {
  presets: ['module:metro-react-native-babel-preset'],
  plugins: [
    'react-native-reanimated/plugin',
  ],
};

module.exports = {
  presets: ['module:metro-react-native-babel-preset'],
  plugins: ['react-native-reanimated/plugin'],
};

import { GestureHandlerRootView } from 'react-native-gesture-handler';
import { Ripple } from './Ripple';  // 根据实际路径调整

export default function App() {
  return (
    <GestureHandlerRootView style={{ flex: 1 }}>
      <Ripple />
    </GestureHandlerRootView>
  );
}

yarn add @shopify/react-native-skia react-native-reanimated react-native-gesture-handler

SQLite version 3.37.2 2022-01-06 13:25:41
Enter ".help" for usage hints.
sqlite> .schema
CREATE TABLE ItemTable (key TEXT UNIQUE ON CONFLICT REPLACE, value BLOB);
CREATE TABLE cursorDiskKV (key TEXT UNIQUE ON CONFLICT REPLACE, value BLOB);
sqlite>

npx react-native init RippleDemo
cd RippleDemo

但已经演变成更复杂的偏向锁（Biased Locking）和锁膨胀（Lock Inflation）机制

冬季(12-2月): 深度工作期
- 设定重要项目
- 进行创造性工作
- 减少社交活动

春季(3-5月): 平稳期
- 稳定推进项目
- 建立工作常规
- 平衡各项事务

夏季(6-8月): 休闲期
- 放慢工作节奏
- 增加休闲活动
- 注重身心恢复

秋季(9-11月): 平稳期
- 总结与规划
- 为冬季做准备
- 完成年度目标

"无会议星期一"(No Meeting Mondays)
每周预留1天用于深度工作
每周预留1天用于fangsong
周末完全休息

应该接受工作强度的自然波动
不必追求持续的高产出
可以在不同时间尺度上安排"忙碌期"和"休闲期"
这种节奏更符合人类的自然状态

122/h

其他事情要么推迟，要么委托，要么放弃

核心问题：
- 这项工作是否推进我的长期目标？
- 是否能产生持久的价值？
- 是否需要我独特的技能和贡献？

排除标准：
- 纯粹的行政任务
- 可以委托他人的工作
- 短期但不重要的"紧急"事项

专业任务(Professional Missions):
- 每季度不超过3个主要项目
- 每月不超过2-3个关键目标
- 每天专注于1个核心任务

日常工作:
- 使用"一天一重点项目"原则
- 其他任务作为次要补充
- 为突发事件预留缓冲时间

做更少的事(Do fewer things)
以自然的节奏工作(Work at a natural pace)
专注于质量(Obsess over quality)
工作应该以更多样化和人性化的节奏展开
在不同时间尺度上,紧张工作期应与放松期相平衡
重视季节性和周期性的工作方式


https://calnewport.com/my-new-book-slow-productivity/

- In Pursuit of the Unknown: 17 Equations That Changed the World, by Ian Stewart
- Slow Productivity, by Cal Newport
- Children of Memory, by Adrian Tchaikovsky
- Quicksilver, by
@nealstephenson.bsky.social

- The Wisdom of Finance, by Mihir Desai

1. Recession Proof Graduate, Charlie Hoehn
2. So Good They Can't Ignore You, Cal Newport
3. Essentialism, Greg McKeown
4. This is Marketing, Seth Godin
5. Youtility, Jay Baer

食物与水
住所与安全
基础医疗
基础教育
社交关系
自我实现的机会

奢侈品消费
过度娱乐设备
过剩的衣物
频繁更换的电子产品
多余的居住空间

如何在复杂的现代社会中，找到真正有价值的东西，并过上更有质量的生活。

传统商业 → 电商
· 核心价值：了解用户需求、供应链管理、定价策略
· 转移方向：从线下到线上，本质仍是商业价值的创造

报纸记者 → 新媒体
· 核心价值：信息获取、内容创作、故事讲述
· 转移方向：从纸媒到自媒体，本质仍是内容价值

从马车到汽车，从胶片到数码，本质是"交通"和"影像"的价值在不同载体间转移
从PC到移动互联网，人们对信息获取的需求没变，只是形式改变
优秀的胶片摄影师转型数码后往往更懂构图和光线，因为核心美学价值没变

# 2024-12-29

https://blog.rakina.fyi/

将 AST nodes 转换为 frames
语义分析后会进行布局（Layout）过程，将 AST nodes 转换为 frames
计算样式和排版
最后是渲染，取决于最后的输出是svg，pdf，png，html还是

https://blog.mitrichev.ch/

- STOC (Theory of Computing)
- FOCS (Foundations of Computer Science)
- SODA (Algorithms and Data Structures)
- ICALP (Automata, Languages and Programming)

http://bookszlibb74ugqojhzhg2a63w5i2atv5bqarulgczawnbmsb6s6qead.onion/

John Edward Hopcroft
Robert Endre Tarjan

Cracking the Coding Interview
Elements of Programming Interviews
Programming Interviews Exposed

TopCoder
HackerRank
Google Competitions
AtCoder
LeetCode 周赛
HackerRank 练习
提高阶段：
Codeforces Div.2
AtCoder ABC
竞赛阶段：
Codeforces Div.1
TopCoder SRM
Google 比赛
4. 求职准备：
LeetCode 企业题库
牛客网专题

We are always seeking new collaborators to help test, design, and develop the software.

although our plans for version history and CRDTs might mean we end up encoding it differently in the end

问题不会消失，只会转移。

Yerkes-Dodson(1908)实际上说的是"适度压力"和"最佳表现"的关系
舒适圈理论指出在舒适圈内无法进步，这是错误的
建构主义学习理论强调在已有知识基础上构建新知识
稳定和熟悉往往是创新的基础

# 2024-12-28

12900k 4090 1T 64G x2
13700kf 64G 2T x1
pulibc IP 8m bandwith x1
windows x2
popos rust desktop x1
arm64 cortex A76 rasberrypi 5 8G 512G x1
cortex A53 arm64 1G x1
AOSP phone x4
A800 x2

Dmitri Tymoczko

和弦度数移动 (chordal degrees)
音阶度数移动 (scalar degrees)
半音移动 (chromatic degrees)

1年：MVP和早期采用者
2年：1.0和生产可用
3年+：生态系统成熟

新人阶段 (0-6个月)：
依赖mentor是正常的：
- 学习最佳实践
- 理解决策逻辑
- 积累经验

成长阶段 (6个月-1年)：
开始承担责任：
- 提出自己的想法
- 与mentor讨论方案
- 开始独立决策小事项

独立阶段 (1年+)：
完全承担责任：
- 独立做技术决策
- 能够解释决策理由
- 承担决策后果

1. 起初："按mentor说的做，同时理解原因"
2. 过渡："我的想法是...，请帮我看看"
3. 最终："我决定这样做，因为..."

做工程比的是执行力
而科研比的bushi

https://softwareengineeringdaily.com/

JS层 → Bridge/JSI → Native UI Manager → Platform Views
   ↓          ↓            ↓                ↓
React     消息传递     原生视图管理     实际UI组件

Action trigger command which has redo/undo stack.

Model 负责数据管理
View 负责渲染
InputHandler 处理用户输入
Selection 管理选区
Decoration 提供视觉增强
Language 提供语言特性支持
Configuration 管理配置
Event System 实现组件通信

# 2024-12-27

CFG 的解析器：
- LL(k)
- LR(k)
- LALR(1)

PEG 的解析器：
- Packrat Parser（最常见）
- 其他基于PEG的递归下降解析器

C++不是PEG语法，它是一个基于CFG(Context-Free Grammar)的语言，通常使用LALR(1)或LR(1)解析器来处理。

# 2024-12-26

代码编辑器（如 VS Code, Monaco Editor）
富文本编辑器（如 Word Online, Google Docs）
图形编辑器（如 Figma, AutoCAD Web）
游戏引擎 Web 版（如 Cocos Creator）
3D 建模软件（如 OnShape, Fusion 360 Web）
专业仿真软件（如 SimScale）
在线视频编辑器（如 LumaFusion Web）
大规模数据可视化（如 Grafana）
AI 辅助创作平台
专业音频工作站 (DAW Web版)
BIM/CAD在线协作平台
在线GIS系统
大规模低代码平台
企业级监控平台
在线电路设计工具
专业数据分析平台

python run_recbole_autodl.py --model=SUPCCL --dataset=yelp2018 --config=True --dataloader_file=~/yelp2018-for-SUPCCL-dataloader.pth

uv venv --python=python3.8 .venv

这使得它成为连接商业需求和开源社区的重要桥梁。

overlay

显示管线？
[Frame Buffer] -> [Plane] -> [CRTC] -> [Encoder] -> [Connector] -> [Display]

# 2024-12-25

https://github.com/genmoai/mochi.git
https://github.com/Lightricks/LTX-Video
https://github.com/Tencent/HunyuanVideo

Deep Neural Networks (FS 2024)
Advanced Systems Lab
Machine Learning for Science
Computer Vision Seminar

https://build-your-own.org/blog/20240813_css_vertical_center/

人类追求目标不仅仅是为了生存,更是一种基本的心理需求。



30-40岁：和合伙人奋斗的阶段
寻找志同道合的伙伴
整合各方资源
扩大事业规模
分担风险与责任
互补优势
建立商业生态



好的合作是建立在双方都有价值的基础上，而不是互相依赖或单方面索取。自己奋斗的阶段就是在打造自己的核心价值，为未来的合作奠定基础。

Master the Art of "Inside Game"（掌握"内部游戏"的艺术）
Credentials Matter（资历很重要）
Win in the First Three Weeks（在前三周取得胜利）
Build Trust through Over-Communicating and Over-Delivering（通过过度沟通和超额交付建立信任）
Share the Glory: Build Your Personal Brand by Sharing Success（分享荣耀：通过分享成功建立个人品牌）
Become a Resource Magnet: Be the "Go-To" Person for Problem-Solving（成为资源磁铁：成为解决问题的"首选人"）
Always Have a Next Step: Progress Over Perfection（始终有下一步：进步优于完美）
Prioritize Strategic Visibility（优先考虑战略可见性）

ViggleAI

# 2024-12-24

https://cs.stanford.edu/~pliang/

web平台的创新力量和预算正在抛向AI？

# 2024-12-23

不设界限的后果：
- 精力耗竭
- 情绪倦怠
- 自我价值感降低
- 人际关系失衡
- 可能被他人利用

使用归一化矩阵乘法计算均值
使用矩阵乘法计算协方差
使用外积计算注意力矩阵
使用掩码矩阵进行过滤
使用广播机制进行批处理计算
使用矩阵乘法进行多项式展开
使用 einsum 进行复杂的张量运算
使用累积函数进行滑动统计
使用矩阵乘法进行特征交互

"It Has To Work"（它必须能工作）
最基本的真理：无论多么优雅的设计，如果不能工作就毫无意义

"你无法超越光速"
物理限制是真实存在的
附推论：就像怀胎9个月不能加速一样，有些事情是有其自然规律的

给够推力，猪也能飞，但这未必是个好主意"
技术上可行不代表应该这么做
提醒我们要考虑方案的实际可行性和后果

"某些事情必须亲身经历才能真正理解"
强调实践经验的重要性
特别是在网络设备开发和运维方面

"总是可以把多个独立的问题糅合成一个复杂的互依赖解决方案，但这通常是个坏主意"
警告过度设计和不必要的复杂化

"移动问题比解决问题更容易"
附推论：总是可以添加另一层间接性
讽刺了一些表面性的解决方案

"总是会出问题"
附推论：好、快、便宜，三者只能得其二
经典的项目管理三角

"事情总比你想象的更复杂"
提醒我们不要低估问题的复杂性

"对于所有资源，你永远需要更多"
附推论：网络问题的解决总是需要比预期更长的时间

"一刀切从来不管用"
强调解决方案需要考虑具体情况

"所有旧想法都会以新名字和新形式重新出现"
讽刺技术领域的循环现象
附推论：参见规则6a（间接性）

"在协议设计中，当没有东西可以再删除时，而不是没有东西可以再添加时，才算达到了完美"
强调简洁性的重要性
类似于"少即是多"的设计理念

# 2024-12-22

高利率使企业和消费者的借贷成本增加，并可能减少投资和抑制消费，而这两者都是经济增长的主要推动力。

人们倾向选择"适度差异"的比较对象
当差距过大时，会停止进行社会比较
引入了"比较范围"(comparison range)的概念

人们会通过认同或崇拜优秀者来提升自我价值
当无法达到某个水平时，会将其归因于"特殊天赋"
这种归因可以保护自尊，减少挫败感

提出"自我效能感"概念
解释了为什么人们在面对极大差距时会放弃比较
研究了榜样效应的边界条件

提出能力归因和努力归因的区别
解释了人们为什么倾向将他人的特殊成就归因于天赋
研究表明这种归因方式可以降低自我压力

是否能形成有效互动
是否存在双向学习可能
是否能建立平等对话

是否能想象达到对方水平
是否能制定可行的追赶计划
是否产生无力感或放弃感

人们倾向于与他人进行自我比较，以评估自己的能力和观点
人们通常会选择与自己能力相近或稍强的人进行比较
向上比较：与更优秀者比较，可能提供学习机会但也可能降低自尊
向下比较：与较差者比较，可能提升自尊但限制个人成长

# 2024-12-21

Qualcomm
Apple
Gerard Williams III

// Vello 的优点
- 支持 GPU 加速的 2D 图形渲染
- 可以动态渲染可变字体，无需字形缓存
- 适合处理复杂的动画效果
- 性能好，可以达到 60fps

// 局限性
- 渲染大量不同的可变字体字形时性能可能下降
- 但对于重复字形的渲染表现良好

# 2024-12-20

# 2024-12-19

proleptic-Gregorian 历法系统

https://github.com/IraKorshunova/folk-rnn/blob/bc45ed73e7cb949940277b9bc5a8597c94f0dc99/train_rnn.py#L149

https://github.com/schlagercollin/meta-learning-music/blob/49f89762e8a52c741ac550962f87101d18f2159a/train_maml.py#L208

https://github.com/yinoue93/CS224N_proj/blob/93ae286cce19e8966f7b3e2e8e97096e6a1f432a/models.py#L105

https://tik-db.ee.ethz.ch/file/0d41d7d657f1a65f65373c4797caaeac/Music_Genre_Transfer___ECML_MML_Workshop_CR.pdf

# 2024-12-18

https://www.youtube.com/watch?v=yHB_5WmRbho&t=898s
We hire people from other companys.
The reason they come to apple is because they know what to do and the commany they are working for are not willing to take the rist to do it.
In Apple(startup), you just do it and no need to convince anyone.

音频：时间域采样
视频：时空域采样
图形：空间采样（光栅化）
触摸屏：空间+压力采样
传感器：物理量采样

three / four layer

bring people together in the special interests that they have

等比例字体：Arial, Times New Roman, Helvetica
用于网页内容、书籍、杂志等
更容易阅读大段文字
更美观
等宽字体：Consolas, Courier New, Monaco
用于编程
代码对齐
便于识别格式和结构

# 2024-12-17


communication
ration -> televisions

CMU自己的项目：

CMU Graphics 15-462

这是官方的框架，包含了四个作业
其他优秀的学习资源：
TinyRenderer
软件光栅化器的简单实现
Ray Tracing in One Weekend
经典的光线追踪入门教程
OpenMesh
专业的网格处理库
pbrt-v4
专业级物理渲染器

./build/tinyrenderer ./obj/diablo3_pose/diablo3_pose.obj ./obj/floor.obj

Rasterizer（光栅化器）
MeshEdit（网格编辑）
PathTracer（路径追踪）
Animation（动画）

从化学成像转向数字成像

模型坐标 → 世界坐标 → 观察坐标 → NDC坐标 → 屏幕坐标
(Model)   (World)    (View)     (NDC)     (Screen)

3D世界坐标 → 相机坐标 → 投影到虚拟传感器 → 归一化设备坐标(NDC) → 屏幕坐标

AI traning -> Algorithms data
AI sevices -> Backend & Server
AI User Experience -> Frontend & Client

high priority bug
系统宕机、服务不可用
严重的数据错误
影响用户支付/交易的问题

数据泄露
安全漏洞
异常访问

影响重要客户使用
影响大量用户的功能问题
公共场合的明显错误

违反法律法规的问题
需要监管报告的问题
可能造成处罚的问题


low priority bug
UI 改进建议
非核心功能增强
性能小幅提升

个别用户的非关键问题
可以绕过的问题
有临时解决方案的问题

新功能请求
架构改进
技术债务

文档更新
注释补充
说明优化

# 2024-12-16


# 2024-12-15

Dynamic language JIT compilation thesis
"Dynamic" "language" "JIT" "compilation" "parsing" (dissertation OR thesis OR "technical report") site:stanford.edu filetype:pdf

中国作家张弛在狱中创作《狱中笔记》

WebAssembly 作为补充而非替代
TypeScript 继续流行但编译到 JS
JS 本身不断进化改进
混合开发模式：JS + WebAssembly

# 2024-12-14

git rebase -i HEAD~2


# 2024-12-13

git clone https://github.com/mattermost/mattermost.git

Bug 1870091 - Remove HTTP throttling v2 prefs. r?sekim

Differential Revision: https://phabricator.services.mozilla.com/D231764

git reset 'HEAD@{1}'

/home/a17/.config/Cursor/User/globalStorage/storage.json 新的 machineId: 526424d8-ff5f-472a-a312-c82713335440

adb shell pm path com.android.vending

adb -s device1 pull $(adb -s device1 shell pm path com.android.vending | cut -d ":" -f2) ./GooglePlayStore.apk

adb pull /data/app/~~sLD0iaM6AGhtXJVVZ8qY9Q==/com.android.vending-gMMx523zKFMc2O50KsVZew==/base.apk ./GooglePlayStore.apk

# 2024-12-12

New Phone

# 2024-12-11

/opt/llvm-17/bin/clang -target wasm32-wasi --sysroot=/home/tannal/tannalwork/projects/wasi-libc/sysroot -nodefaultlibs -lc -o wasm32_wasi.wasm test.c
wasmtime compile --target riscv64 wasm32_wasi.wasm -o main.rv64

export WASI_SDK_PATH=/home/tannal/tannalwork/projects/wasi-libc
export CC="clang --sysroot=${WASI_SDK_PATH}/share/wasi-sysroot"

音乐 数学 哲学 科学 工程

天文学
医学
农业
建筑
冶金/工具制造
观察自然（天文）
治疗疾病（医学）
获取食物（农业）
建造庇护所（建筑）
制造工具（冶金）

如果会议在 UTC 时间 2024-12-03 17:00 开始
那么在上海时间是 2024-12-04 凌晨 01:00-02:00

Jennifer Doudna（与Emmanuelle Charpentier）：CRISPR基因编辑技术
杨振宁：理论物理学家，虽主要成就在20世纪，但其影响延续至今
Peter Higgs：希格斯玻色子的理论预言（虽然理论提出在20世纪，但2012年才被实验证实）
Craig Venter：人类基因组测序的先驱
Shinya Yamanaka：诱导多能干细胞研究
屠呦呦：青蒿素研究，2015年诺贝尔生理学或医学奖
James Hansen：气候变化研究的先驱
Grigori Perelman：庞加莱猜想的证明
Terence Tao：数学领域多项突破


https://chromium.slack.com/

数据、模板、样式、逻辑

http-throtte-v2
modules/libpref/init/all.js

https://matrixlogs.bakkot.com/

https://matrix.to/#/#csswg:matrix.org

- Android Dev with Kotlin/Jetpack Compose
- iOS/Mac Dev with Swift/SwiftuI
- Flutter/Dart
- .NET Dev with Maui/Blazor
- Javascript/Typescript
- React/React Native
- Ionic/Cordova

# 2024-12-10

n的最优停止点查找表
OPTIMAL_STOPS = {
    1: 1/1,    # 1.000
    2: 1/2,    # 0.500
    3: 1/3,    # 0.333
    4: 2/4,    # 0.500
    5: 2/5,    # 0.400
    6: 2/6,    # 0.333
    7: 2/7,    # 0.286
    8: 3/8,    # 0.375
    9: 3/9,    # 0.333
    10: 3/10,  # 0.300
}


# 2024-12-09

[idea] book with code reading books and related code supdervisied by a powerful AI

https://www.media.mit.edu/

Jim Kellers

SLAC National Accelerator Laboratory
Stanford AI Lab (SAIL)
Stanford Bio-X
Stanford Institute for Human-Centered Artificial Intelligence (HAI)
Stanford Woods Institute for the Environment
Precourt Institute for Energy
Stanford SystemX Alliance
Stanford Center for Blockchain Research
Stanford Institute for Materials and Energy Sciences (SIMES)
Stanford Center for Internet and Society

Computer Science and Artificial Intelligence Laboratory (CSAIL)
Lincoln Laboratory
Research Laboratory of Electronics (RLE)
Koch Institute for Integrative Cancer Research
Plasma Science and Fusion Center (PSFC)
Laboratory for Nuclear Science (LNS)
Microsystems Technology Laboratories (MTL)
McGovern Institute for Brain Research
Picower Institute for Learning and Memory
Broad Institute
MIT.nano
Haystack Observatory

绝对测量：分析单个数据集的特征
相对测量：比较两个数据集之间的差异

音高计数(PC)
音高类直方图(PCH)
音高类转移矩阵(PCTM)
音域范围(PR)
音域范围(PR)
音符计数(NC)
平均起音间隔(IOI)
音符长度直方图(NLH)
音符长度转移矩阵(NLTM)

Richard Feynman
Carl Sagan
Thomas Kuhn
Karl Popper
Stephen Jay Gould
Oliver Sacks

Martin Heidegger
Jacques Derrida
Judith Butler
Gilles Deleuze

Peter Medawar

1. CPS (Continuation-Passing Style)
   - 发明者：Gerald Jay Sussman, Guy Lewis Steele Jr.
   - 特点：显式表示控制流转移

2. LLVM IR
   - 发明者：Chris Lattner
   - 特点：强类型、平台无关

3. MLIR (Multi-Level IR)
   - 来自：Google
   - 特点：可扩展的多层次IR

4. GCC GIMPLE
   - 特点：简化的三地址码形式

1. 全局值编号(Global Value Numbering)
   - 识别等价表达式

2. 循环优化
   - 循环不变量外提
   - 循环展开
   - 自动向量化

3. 别名分析
   - Andersen分析
   - Steensgaard分析

4. JIT 编译技术
   - Tracing JIT
   - Method JIT

More state More features More bugs


# 2024-12-08

- 用最快方式记录，不展开
- 立即返回当前任务

"Phi" "node" "CFG" (dissertation OR thesis OR "technical report") site:stanford.edu filetype:pdf

系统类课程：CS140 (操作系统)
CS144 (计算机网络)
CS149 (并行计算)
CS240 (高级操作系统)
人工智能/机器学习：
CS221 (人工智能导论)
CS224n (自然语言处理)
CS229 (机器学习)
CS231n (计算机视觉)
理论课程：
CS103 (数学基础)
CS161 (算法设计与分析)
CS154 (计算理论)
数据库/数据系统：
CS145 (数据库导论)
CS245 (数据库系统原理)
CS246 (数据挖掘)
编程语言/编译器：
CS242 (编程语言)
CS243 (程序分析与优化)
CS244 (网络系统)

simplify is right, is just subset of the truth

vertics primitives fragments pixels

ACM Transactions on Architecture and Code Optimization

"Stop" "node" "CFG" (dissertation OR thesis OR "technical report") site:stanford.edu filetype:pdf
"compiler optimization" site:mit.edu filetype:pdf
"compiler optimization" site:stanford.edu filetype:pdf
"compiler optimization" site:berkeley.edu filetype:pdf
"compiler optimization" site:ethz.ch filetype:pdf

Stop node

# 2024-12-07

"Peephole" "RHS" "SSA" (dissertation OR thesis OR "technical report") filetype:pdf

git reset --hard origin/main

Peephole

https://github.com/cplusplus

应该补觉的情况
- 特殊情况导致的一次性失眠
- 高强度工作后的恢复
- 时差调整期间

不应该补觉的情况
- 习惯性熬夜后的补偿
- 已经形成的不规律作息
- 超过下午3点的补觉

# 2024-12-06

Working memory doesn’t hold very much at any one time.
It is a bottleneck in intelligence.
Indeed, the heart of computational power is the capacity to hold the results of intermediate computations in memory.


在复杂系统中和所有的编程中，数据有三种形式，消息（message），元数据 (metadata)，和用于计算过程的状态（state）

```
# 消息
message = {
    "type": "user_created",
    "payload": {"id": 123, "name": "John"}
}

# 元数据
metadata = {
    "version": "1.0",
    "timestamp": "2024-03-19T10:00:00Z",
    "schema": "user_v1"
}

# 状态
state = {
    "current_step": 2,
    "retry_count": 0,
    "is_processing": True
}

# 原始数据
raw_data = file.read()

# 结构化数据
user = {
    "id": 123,
    "name": "John",
    "email": "john@example.com"
}

# 派生数据
statistics = {
    "total_users": 1000,
    "active_users": 750
}

# 控制数据
acl = {
    "user_123": ["read", "write"],
    "user_456": ["read"]
}
```

H. Willstrand
Evgeniy Polyakov
Bill Fink
Ilpo Jarvinen
Herbert Xu

MusicXML
MEI (Music Encoding Initiative)
VexFlow (JavaScript 乐谱渲染库)
MIDI

Krste Asanović
David Patterson
Andrew Waterman

Jim Keller
Fred Weber
Dirk Meyer
Mike Clark

Sophie Wilson
Richard Grisenthwaite
Jon Masters
Will Deacon
Stuart Monro

# 2024-12-05


# 2024-12-04

deep mind
meta ai lab
openai anthropic

Richard Sutton

# 2024-12-03

"sparse" "Strip" (dissertation OR thesis OR "technical report") filetype:pdf

"server" "internet" "services" "scale" (dissertation OR thesis OR "technical report") filetype:pdf
"server" "game" "latency" "services" "scale" (dissertation OR thesis OR "technical report") filetype:pdf

输入列表 -> 变换 -> 平坦化 -> 分块 -> 光栅化 -> compositing -> 最终渲染

Whatwg CSSWG ECMAScript

Web Applications Working Group (WebApps WG)
Web Platform Working Group
Web Audio Working Group
WebRTC Working Group
Web Performance Working Group
Web Authentication Working Group
Immersive Web Working Group
Web Machine Learning Working Group

- 字形复杂性
  - 曲线数量多(一个中文字可能包含几十条贝塞尔曲线)
  - 笔画交叉复杂
  - 需要处理衬线、装饰等细节

- 光栅化挑战
  - 需要高质量抗锯齿
  - 亚像素渲染(LCD优化)
  - Hinting处理(网格对齐)
  - 不同尺寸下保持清晰度

- 缓存管理
  - Glyph缓存
  - 纹理图集管理
  - 内存与性能平衡

  - 多语言支持
    - 不同书写方向(RTL、垂直等)
    - 连字处理(阿拉伯文等)
    - 变音符号位置
    - 标点符号规则

  - 布局算法
    - 断行算法
    - 两端对齐
    - 字距调整
    - 行距计算

  - 高级排版特性
    - OpenType特性支持
    - 字距微调
    - 连字(Ligatures)
    - 上下标处理

- 规则明确
  - 盒模型定义清晰
  - 计算规则统一
  - 边界条件少

- 数据结构简单
  - 矩形为主
  - 嵌套关系清晰
  - 属性数量有限

- 渲染简单
  - 主要是矩形绘制
  - 边框效果可预计算
  - 不需要复杂的抗锯齿

a) 物理模拟渲染:
- 需要精确的物理计算
- 涉及复杂的光线追踪
- 需要处理大量动态对象的交互

b) 医学图像渲染:
- 需要处理海量体素数据
- 要求极高的精确度
- 可能需要实时三维重建

c) 科学可视化:
- 需处理复杂的数学模型
- 可能涉及高维数据降维显示
- 对精确度要求极高

# 2024-12-02

"context" "dispatch" "jit" (dissertation OR thesis OR "technical report") filetype:pdf

speculate execution in cpu branch prediction
ROB(ReOrder Buffer)

"card table" "incremental" "GC" (dissertation OR thesis OR "technical report") filetype:pdf

"compiler" "turbofan" "v8" "torchscript" (dissertation OR thesis OR "technical report") filetype:pdf

"strok" "fill" "path" "GPU" "shader" "render" "2D" (dissertation OR thesis OR "technical report") filetype:pdf
"font" "TrueType" "apple" "GPU" "shader" "render" "2D" (dissertation OR thesis OR "technical report") filetype:pdf


"remember set" "GC" (dissertation OR thesis OR "technical report") filetype:pdf

"compiler" "v8" (dissertation OR thesis OR "technical report") filetype:pdf
"compiler" "turbfan" "marlev" (dissertation OR thesis OR "technical report") filetype:pdf

Supporting multi-scope and multi-level compilation in a meta-tracing just-in-time compiler
https://prg.is.titech.ac.jp/papers/pdf/thesis-d/2023-izawa.pdf


具体实现方法:
├── 插值方法
│   ├── 线性插值
│   ├── 多项式插值
│   └── 样条插值
│
├── 逼近方法
│   ├── 贝塞尔曲线
│   ├── B样条
│   └── NURBS
│
├── 拟合方法
│   ├── 最小二乘法
│   └── 回归分析
│
└── 平滑方法
    ├── 移动平均
    └── 高斯平滑

数值方法:
├── 插值(Interpolation)
├── 逼近(Approximation)
├── 拟合(Fitting)
└── 平滑(Smoothing)

wget https://dot.net/v1/dotnet-install.sh
chmod +x dotnet-install.sh
./dotnet-install.sh

# 2024-12-01

- Jakub Knapik
- Giovanni De Francesco
- Dmitrii Zhdan
- Edward Liu
- Evgeny Makarov
- Jon Kennedy
- Juho Marttila
- Michael Murphy
- Nathan Hoobler
- Tim Cheblokov
- Pawel Kozlowski

- 状态传播是通用的计算模式
- 在计算机图形学中表现为光能量传递
- 在深度学习中表现为信息流动
- 在任何复杂系统中都不可或缺

任何试图回避状态的方法都将使问题变得更复杂

计算机就是关于状态的,任何尝试回避这一点的方法都不可能成功

https://www.jendrikillner.com/books/

- Quickjs
- Libjs SerenityOS 项目的一部分
- Graaljs Oracle 开发的 JavaScript 引擎
- ChakraCore (已停止开发): 微软曾经的 JavaScript 引擎
- Rhino: Mozilla 的 Java 实现的 JavaScript 引擎
- Boa: Rust 实现的 JavaScript 引擎
- Kiesel: 另一个 JavaScript 实现
- Nova: 实验性 JavaScript 引擎
- NJS: Nginx 的 JavaScript 引擎
- engine262: ECMAScript 规范的参考实现

TrueType Font
.ttf

- TrueType: 由 Apple 开发(1991年)
- PostScript Type 1: 由 Adobe 开发(1984年)
- OpenType: 由 Microsoft 和 Adobe 共同开发(1996年),基于 TrueType 格式扩展

- DirectWrite (Microsoft): OpenType 的原生实现
- CoreText (Apple): 继承了 ATSUI,支持 OpenType 和 AAT(Apple Advanced Typography)
- FreeType + HarfBuzz: 开源实现,被 Android、Chrome 等广泛使用

- AAT (Apple Advanced Typography): Apple 的专有技术
- Multiple Master (Adobe): 早期的字体插值技术,后来被移除
- WOFF/WOFF2: Web Open Font Format,专门为 Web 设计的字体压缩格式
- Variable Fonts: OpenType 1.8 引入的新特性,支持字体变体插值

- Adobe 正在放弃自己的实现,转向使用开源栈
- Microsoft Edge 转向 Chromium 后也使用了开源实现
- 开源实现(FreeType + HarfBuzz)市场份额持续增长
- 新的字体技术(如 Variable Fonts)正在被广泛采用

"state" "statelss" site:cmu.edu filetype:pdf
"melody" "song" "music"  "symbolic"  site:cmu.edu filetype:pdf

这是一篇关于可控深度旋律生成的学术论文，作者来自卡内基梅隆大学和Adobe公司。论文介绍了一种名为MusicFrameworks的分层音乐结构表示方法，以及一个多步骤生成过程，用于创建具有长期重复结构、和弦、旋律轮廓和节奏约束的完整旋律。
https://www.cs.cmu.edu/~rbd/papers/frameworks-ismir2021.pdf

phd thesis deep learning
https://www.research-collection.ethz.ch/bitstream/handle/20.500.11850/450816/1/dissertation_researchCollection.pdf

MIDI-VAE 的深度学习模型,用于音乐风格转换
https://www.research-collection.ethz.ch/bitstream/handle/20.500.11850/292318/204_Paper.pdf?sequence=2&isAllowed=y

使用神经网络(特别是 CycleGAN)将一首音乐从一种风格转换为另一种风格,比如将古典音乐转换成爵士风格。
研究了在原有 CycleGAN 架构上添加谱归一化(spectral normalization)和自注意力(self-attention)机制的效果:
https://tik-db.ee.ethz.ch/file/0d41d7d657f1a65f65373c4797caaeac/Music_Genre_Transfer___ECML_MML_Workshop_CR.pdf

# 2024-11-30



104

"compiler optimization" (dissertation OR thesis OR "technical report") filetype:pdf
"compiler optimization" ("PhD thesis" OR "doctoral thesis") filetype:pdf
"static analysis" "program optimization" thesis filetype:pdf

"compiler optimization" site:mit.edu filetype:pdf
"compiler optimization" site:stanford.edu filetype:pdf
"compiler optimization" site:berkeley.edu filetype:pdf
"compiler optimization" site:ethz.ch filetype:pdf

"LLVM" "optimization pass" thesis filetype:pdf
"static single assignment" "compiler optimization" thesis filetype:pdf
"data flow analysis" "compiler optimization" thesis filetype:pdf
"loop optimization" "compiler" thesis filetype:pdf

"just in time compilation" thesis filetype:pdf
"GPU compiler optimization" thesis filetype:pdf
"parallel compiler optimization" thesis filetype:pdf
"machine learning" "compiler optimization" thesis filetype:pdf

"compiler optimization" thesis after:2020 filetype:pdf
"MLIR" "compiler" thesis after:2021 filetype:pdf

"Chris Lattner" "LLVM" thesis filetype:pdf
"Cliff Click" "compiler optimization" filetype:pdf

"PLDI" "compiler optimization" filetype:pdf
"POPL" "static analysis" filetype:pdf
"CGO" "compiler optimization" filetype:pdf

melody folk-rnn symbolic site:mit.edu filetype:pdf

wav
YUV420p
YUV422
YUV444

这就是为什么视频需要压缩编码(如H.264/H.265)的原因，因为原始格式文件太大了。相比之下，WAV是音频的无损格式，尽管也较大但通常还是可以接受的。

connect D5:7E:FC:5D:C3:71

bluetoothctl

disconnect 41:42:28:0A:D6:92
disconnect 41:42:28:0A:D6:92

# 2024-11-29

pavucontrol

cargo install cargo-watch
cargo install wasm-pack
cargo install -f wasm-bindgen-cli@0.2.95

3840 × 4320

Bun & JavaScriptCore & PLVM
Web platform & Graphics
Artificial Intelligence


# 2024-11-26

sudo modprobe snd-aloop
sudo modprobe v4l2loopback

droidcam-cli -a -v 192.168.43.95 4747  # 替换为你的IP
pactl set-default-source "droidcam"

https://futurefrontend.com/schedule/

cd /tmp
wget https://files.dev47apps.net/linux/droidcam_latest.zip
unzip droidcam_latest.zip -d droidcam
cd droidcam
sudo ./install-client

droidcam-cli adb 4747

sudo apt-get install adb
sudo apt-get install v4l2loopback-dkms

https://github.com/dev47apps/droidcam-linux-client

# 加载内核模块
sudo modprobe v4l2loopback

# 设备会出现在
/dev/video0  # 或其他数字

# 2024-11-26

Hi, Dan,
Not related to this revision, I'm struggling to find more bugs/features in spidermonkey to work on.
Do you happen to have one?
I can send you DM on `chat.mozilla.org` if needed.


Tenstorrent的Ascalon：
- Jim Keller领导设计
- 性能目标接近Apple A16
- 支持向量扩展(V-ext)
- 面向AI加速

SiFive的P670/P470：
- 商用成熟度最高
- 支持Linux/Android
- 性能接近A75级别
- 已有量产芯片

- 平头哥玄铁C910
- 芯来科技N900
- 主要面向嵌入式市场
- 性能相对较低

- BOOM(Berkeley Out-of-Order Machine)
- Rocket Core
- CVA6(前身是ARIANE)
- 主要用于研究和教育


# 2024-11-24

26-29 something

12.5+3.5+2.5+10+13

git worktree add ../node-blob-fast-api -b blob-fast-api

./configure --ninja --debug -C --node-builtin-modules-path $(pwd) --v8-with-dchecks


# 2024-11-23


#!/bin/bash
# 随机选择PDF和页面
PDF_FILE=$(find . -name "*.pdf" | shuf -n 1)
PAGES=$(pdfinfo "$PDF_FILE" | grep Pages | awk '{print $2}')
PAGE=$((1 + RANDOM % PAGES))
# 提取文件名（不含路径和扩展名）
BASENAME=$(basename "$PDF_FILE" .pdf)

# 创建新的文件名：原文件名_页码.pdf
OUTPUT_FILE="/tmp/${BASENAME}_page${PAGE}.pdf"

# 提取指定页面并保存为新的PDF
pdftk "$PDF_FILE" cat $PAGE output "$OUTPUT_FILE"
open "$OUTPUT_FILE"

# 显示信息
echo "原文件: $PDF_FILE"
echo "页数: $PAGES"
echo "选择页: $PAGE"
echo "已保存: $OUTPUT_FILE"

tannal@desktop:~/tannalwork/books$ while true; do
  PDF_FILE=$(find . -name "*.pdf" | shuf -n 1)
  PAGES=$(pdfinfo "$PDF_FILE" | grep Pages | awk '{print $2}')
  PAGE=$((1 + RANDOM % PAGES))
  pdftoppm -f $PAGE -l $PAGE "$PDF_FILE" | convert - /tmp/random_page.jpg;   display /tmp/random_page.jpg     sleep 10; done
grep: (standard input): binary file matches
-bash: 1 + RANDOM % PAGES: division by 0 (error token is "PAGES")
tannal@desktop:~/tannalwork/books$ while true; do   PDF_FILE=$(find . -name "*.pdf" | shuf -n 1)  ;   PAGES=$(pdfinfo "$PDF_FILE" | grep Pages | awk '{print $2}')  ;   PAGE=$((1 + RANDOM % PAGES))  ;   pdftoppm -f $PAGE -l $PAGE "$PDF_FILE" | convert - /tmp/random_page.jpg;   display /tmp/random_page.jpg     sleep 10; done


Bug 1917139 - Ship Redeclarable global eval-introduced vars proposal. r?dminor

# 2024-11-22

Component 	Short Description 	Point of Contact
ctypes
Debugger API 	API for the JS Debugger 	Bryan Thrall (bugzilla), arai (bugzilla)
JavaScript specification and language 	ECMAScript and TC39 dealings 	Matt Gaudet (bugzilla)
Frontend 	Parser, Stencil, and Bytecode generation 	Matt Gaudet (bugzilla), arai (bugzilla)
GC 	Rooting & Marking & Sweeping 	Steve Fink (bugzilla)
JS JIT Compilers 	Warp and Ion, the optimizing Just-In-Time Compilers 	Iain Ireland (bugzilla), Jan de Mooij (bugzilla)
Internationalization support 	Internationalization support, Ecma 402
Promises 	Promises, async functions, and the job queue 	arai (bugzilla)
Proxies, Wrappers 	CCW, ES proxies 	Jan de Mooij (bugzilla)
Regular Expression Engine 	Our import of V8’s RegExp JIT 	Iain Ireland (bugzilla)
Test suites
WebAssembly
WebIDL 	WebIDL bindings 	arai (bugzilla)

1984: H.120 - 第一个数字视频编码标准
1988: H.261 - 视频会议标准
1993: MPEG-1
      - CD-ROM视频
      - VCD标准的基础
1995: MPEG-2/H.262
      - DVD和数字电视标准
      - 支持隔行扫描

2003: H.264/AVC (Advanced Video Coding)
      - 更高效的压缩
      - 广泛应用于:
        * Blu-ray
        * 在线视频
        * 数字广播

2005: VC-1 (Microsoft)
      - Windows Media Video 9的标准化版本
      - HD DVD和Blu-ray支持

2008: VP8 (Google收购On2)
      - 开源视频编码器
      - WebM项目的一部分

2013: H.265/HEVC
      - H.264的继任者
      - 更好的压缩效率
      - 但有专利费问题

2016: VP9 (Google)
      - YouTube默认编码器
      - 开源免费

2018: AV1 (Alliance for Open Media)
      - 开源和免版税
      - 成员包括：
        * Google
        * Mozilla
        * Microsoft
        * Apple
.avi (1992)
  - Microsoft开发
  - 简单但限制多

.mov (1991)
  - Apple QuickTime
  - 专业视频制作常用

.mp4 (2001)
  - MPEG-4 Part 14
  - 最广泛使用的容器

.mkv (2002)
  - Matroska
  - 开源容器
  - 支持多种编解码器

RTMP (1997)
  - Adobe Flash
  - 低延迟直播

HLS (2009)
  - Apple开发
  - 基于HTTP的自适应流

DASH (2012)
  - MPEG标准
  - 自适应比特率流

1985: PCX - PC Paintbrush的原生格式
1987: GIF (Graphics Interchange Format)
      - CompuServe开发
      - 支持256色和动画
1989: JPEG - 联合图像专家组开发

2010: WebP (Google)
      - 同时支持有损和无损压缩
      - 支持动画和透明度

2015: HEIF/HEIC (Apple采用)
      - 更高效的压缩
      - 支持图像序列

2019: AVIF
      - 基于AV1视频编码
      - 更好的压缩效率



git worktree add ../gecko-network-http-throttle -b http-throttle

AAA - Analytical Anti-Aliasing

# 2024-11-21

因为2D渲染主要关注的是像素级的操作,而不是3D空间中的几何变换,所以使用全屏四边形是一个简单有效的方案。

# 2024-11-20

- 开源社
  - 国内最大的开源社区组织之一
  - 组织多种开源活动

- KAIYUANSHE
  - 开源软件供应链点亮计划
  - 开源治理

- LUG (Linux User Group)
  - 各大高校的 Linux 用户组
  - 如: TUNA(清华)、USTC LUG等

- COSCon (中国开源年会)
  - 由开源社主办
  - 每年举办
  - 规模较大的综合性开源会议

- PyCon China
  - Python 开发者大会
  - 多个城市轮办

- GopherChina
  - Go语言社区会议
  - 专注 Go 生态

- RustCon Asia
  - Rust语言开发者大会
  - 亚洲范围

You will be payed for a big old project, but your happiness will be from a small new project.

Programming is about fixing the gap between what you have and what you want.

如果你對開源 IC 設計的 EDA 有興趣
目前的狀況是
1. Verilator ： Verilog 模擬測試
2. Yosys: Verilog 寫完後直到燒錄 FPGA 的所有過程
3. OpenRoad: 在 Yosys 工具後，接著到給晶圓廠的所有過程，也就是 Placement & Routing 的動作
然後在瑞士蘇黎世理工 CROC 這個展示了整個開源 EDA 的串聯運作方式

sudo apt-get install libjavascriptcoregtk-dev libwebkit2gtk-dev

# 2024-11-14

复杂系统需要从一开始就考虑测试
增量迁移路径很重要
启发式优化永远有改进空间
缓存友好的数据结构设计至关重要

# 2024-11-13

                Collection (字体集合)
                      |
      +----------------+----------------+
      |                |               |
Font Family     Font Matching    Font Fallback
      |                |               |
Font Source      Attributes      Script/Language
      |                |               |
Source Cache     Synthesis       Generic Family

# 2024-11-12

- 曲式结构完整性：
  - 主题-发展-再现
  - AABA等典型结构
- 乐句平衡：
  - 问句-答句对称
  - 4/8小节的规整性
- 重复与变奏：
  - 主题重复
  - 动机发展

- 特定音乐风格的特征：
  - 爱尔兰民谣的装饰音使用
  - 巴洛克的对位法则
  - 爵士的即兴特点

- 乐器演奏特性：
  - 音域限制
  - 演奏技法可行性

  - 节拍一致性
  - 节奏型规范
  - 强弱拍关系
  - 舞曲特定节奏要求(如Jig的6/8拍)

- 调性中心明确
- 和声进行合理
- 终止式使用恰当
- 声部进行规范

- 主歌(Verse)-副歌(Chorus)结构
  - 典型VCVC或VCVCB结构
  - 主歌通常16/32拍
  - 副歌通常16/32拍，需要有高潮感

- 过渡部分(Bridge/Pre-Chorus)
  - 通常8拍
  - 需要有张力积累

- Hook设计
  - 副歌第一句通常是Hook
  - 需要朗朗上口、易记


可以用规则系统过滤明显违规的生成结果
使用reward model引导生成符合规则的音乐
在数据集标注时加入规则相关标签
设计特定的loss function关注规则符合度

第一层：基础技术指标
- 语法正确性
- 模型性能(loss、收敛性等)
- 生成效率

第二层：音乐专业指标
- 和声规则符合度
- 曲式结构完整性
- 动机发展连贯性
- 风格一致性

第三层：创意与实用性
- 音乐新颖度
- 情感表达力
- 实际应用价值
- 与人类创作的互动性

音乐语法的正确性控制
长期结构的维持
生成音乐的风格一致性
训练数据的清洗和预处理

大模型不一定能带来质量提升
需要考虑实际音乐创作应用场景
与其他音乐生成研究的对比
模型评估方法的讨论

与实际音乐创作者合作验证
改进模型架构和训练方法
扩展到更广泛的音乐风格
提升生成音乐的可控性

旋律生成
编曲生成
音频生成
风格转换

基于规则的系统
马尔可夫模型
深度学习(LSTM、VAE、GAN等)

音频表示(波形、频谱图等)
符号表示(MIDI、Piano-roll、ABC记谱等)

基于规则的系统
马尔可夫模型
深度学习(LSTM、VAE、GAN等)
进化计算

目前研究主要集中在西方音乐，东方音乐研究相对不足
东方音乐的数据集建设亟待加强
需要考虑东方音乐特有的音阶、节奏、情感表达等特点

游戏配乐自动生成
个性化音乐推荐与创作辅助
音乐教育工具
与元宇宙、VR等新兴领域结合

多模态融合(音乐+图像/视频/文本)
可控性与可解释性增强
情感智能与音乐表达
实时交互式生成系统

版权与伦理问题
AI生成音乐的艺术价值讨论
对音乐创作行业的影响

char-rnn: 基于字符级别的生成
folk-rnn: 基于音乐符号(token)级别的生成

3个隐藏层,每层512个LSTM单元
输入输出维度等于词汇表大小

约23,000个ABC记谱法的音乐转录文本
主要是凯尔特民谣音乐

统计分析:比较生成结果与训练数据的统计特征
音乐长度分布（token数量）
AABB结构的比例（约68%的生成作品和54%的训练数据具有这种结构）
每个部分的小节数（通常是8小节）
拍号(meter)分布
调式(mode)分布
大调(major) 67%
小调(minor) 13%
多利亚调式(dorian) 12%
混合利底亚调式(mixolydian) 8%
比较了生成作品和训练数据中最后一个音符的音高分布
发现两者分布相似，表明系统学会了以主音结束的规律


音乐分析:专业人士对生成作品的评价
实际应用:用于辅助作曲创作

系统能学习音乐的基本规则(节拍、调性等)
能生成符合风格的新作品
可以作为作曲辅助工具

用更大规模的网络和数据集
提供了实际的音乐创作应用
开源了数据集和代码

```bash
sudo swapon --show
free -h
sudo swapoff -a
sudo rm /swapfile   # 或其他位置的 swap 文件
sudo fallocate -l 64G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
sudo swapon --show
free -h
sudo cp /etc/fstab /etc/fstab.bak
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

现代设计流程:
需求 -> 研究 -> 设计 -> 原型 -> 测试 -> 交付

工具链:
Figma -> Protopie -> Maze -> Zeplin
     -> Storybook -> GitHub

设计系统:
Tokens -> Components -> Patterns -> Guidelines

EDA工具:
- Synopsys
- Cadence
- Mentor Graphics

硬件描述语言:
- Verilog
- VHDL
- SystemVerilog
- Chisel

IP核管理:
- ARM IP
- RISC-V生态
- 开源IP库

RTOS:
- FreeRTOS
- RT-Thread
- Zephyr
- QNX

开发工具:
- Keil MDK
- IAR
- Arduino IDE
- PlatformIO

调试工具:
- JTAG
- OpenOCD
- GDB

厂商工具:
- Xilinx Vivado
- Intel Quartus
- Lattice Diamond

高层综合:
- High Level Synthesis
- OpenCL
- OneAPI

开源工具链:
- Yosys
- nextpnr
- Project X-Ray

自动化测试:
- Jenkins
- Robot Framework
- pytest

硬件验证:
- UVM
- SVUnit
- Formal Verification

CI/CD:
- GitLab CI
- GitHub Actions

云端EDA:
- AWS EDA
- Cadence Cloud

AI芯片:
- TensorFlow ASIC
- PyTorch FPGA
- AutoML Hardware

开源硬件:
- RISC-V工具链
- OpenHW Group
- LibreSilicon

物理基础设施:
- 服务器集群
- 存储系统
- 网络设备
- 供电制冷

虚拟化层:
- 计算虚拟化(KVM/VMware)
- 存储虚拟化(Ceph)
- 网络虚拟化(OVS)

技术:
- Enterprise Linux
- OpenShift(容器平台)
- OpenStack(私有云)
- Ansible(自动化)

服务:
- 企业级支持
- 咨询服务
- 培训认证
- 解决方案集成

网络虚拟化:
- VXLAN/NVGRE
- OVS(Open vSwitch)
- NFV(网络功能虚拟化)

自动化编排:
- OpenStack Neutron
- Kubernetes CNI
- Istio Service Mesh

# 虚拟网络定义
network = {
    'vxlan_id': 100,
    'subnet': '10.0.0.0/24',
    'segments': [
        {'id': 1, 'type': 'web'},
        {'id': 2, 'type': 'app'},
        {'id': 3, 'type': 'db'}
    ]
}

控制平面(Controller):
- 网络拓扑管理
- 路由策略
- QoS控制
- 安全策略

数据平面(Switch/Router):
- 数据包转发
- 流量控制
- ACL执行
- 负载均衡

物理层:
- 服务器集群
- 存储阵列
- 网络设备
- 供电系统
- 制冷系统

管理层:
- 资源调度
- 监控告警
- 运维自动化
- 能源管理

1 	蒋周奇 	华中科技大学
2 	郑昱笙 	浙江大学
3 	吴一凡 	华为
4 	满鉴霆 	RT-Thread 社区华为加拿大研究院

文本编辑器(Xi Editor)
模板引擎(TruffleRuby)
数据库(MongoDB)
日志系统

Lisp 语言(1958)就有不可变字符串的概念
Smalltalk(1972)也采用了不可变字符串

YARR (Yet Another Regular expression Runtime) 最初是由 Apple 的工程师为 WebKit/JavaScriptCore 开发的。
主要贡献者包括：
Masayuki Nakano (中野 正行)
最初的主要开发者
当时在 Apple 工作
2009年左右开始开发 YARR
Geoffrey Garen
Apple WebKit 团队的资深工程师
对 YARR 做了大量改进和优化
YARR 的一些历史：

2009: 首次引入 WebKit
2010: 添加 JIT 编译支持
2014: SpiderMonkey 曾使用 YARR (后来换成了 Irregexp)
现在: 仍然是 JavaScriptCore 的默认正则引擎

class AICompetition:
    # 芯片战场
    Hardware = {
        "NVIDIA": "H100/L40S",
        "AMD": "MI300X",
        "Intel": "Gaudi3",
        "Google": "TPU v5",
        "AWS": "Trainium/Inferentia"
    }

    # 框架之争
    Frameworks = {
        "PyTorch": ["Meta", "开源社区"],
        "TensorFlow": ["Google"],
        "JAX": ["Google Research"],
        "MindSpore": ["华为"],
        "OneFlow": ["智源"]
    }


class QuantumComputing:
    # 技术路线之争
    Approaches = {
        "超导量子": ["Google", "IBM", "Origin"],
        "离子阱": ["IonQ", "Quantinuum"],
        "光量子": ["PsiQuantum", "Xanadu"],
        "中性原子": ["QuEra", "ColdQuanta"]
    }

    # 编程框架
    Frameworks = {
        "Qiskit": "IBM",
        "Cirq": "Google",
        "Q#": "Microsoft",
        "Braket": "AWS"
    }

class AutonomousDriving:
    # 技术路线
    Approaches = {
        "纯视觉": ["Tesla"],
        "多传感器融合": ["Waymo", "Cruise"],
        "高精地图依赖": ["百度", "AutoX"]
    }

    # 核心技术点
    Competitions = {
        "感知算法",
        "决策系统",
        "控制策略",
        "数据闭环"
    }

class XRCompetition:
    # 硬件之争
    Hardware = {
        "Meta": "Quest系列",
        "Apple": "Vision Pro",
        "ByteDance": "Pico",
        "Microsoft": "HoloLens"
    }

    # 操作系统之争
    OS = {
        "Meta": "Horizon OS",
        "Apple": "visionOS",
        "Google": "Android XR",
    }

class StorageTech:
    # 新型存储
    NewStorage = {
        "CXL": ["Intel", "AMD"],
        "UFS4.0": ["三星", "美光"],
        "PCM": ["Intel/美光"],
        "HAMR": ["希捷"],
        "MAMR": ["西数"]
    }


class SatelliteInternet:
    Competitors = {
        "SpaceX": "Starlink",
        "Amazon": "Project Kuiper",
        "OneWeb": "OneWeb",
        "中国星网": "国家队"
    }

    Challenges = {
        "轨道资源",
        "频谱分配",
        "终端成本",
        "服务质量"
    }

# 2024-11-12

// SpiderMonkey
window.location = "domain-a.com"
  => Compartment A
     |-- Realm (main frame)
     |-- Realm (iframe 1)
     |-- Realm (iframe 2)

// V8
window.location = "domain-a.com"
  => Isolate (renderer process)
     |-- Context (main frame)
     |-- Context (iframe 1)
     |-- Context (iframe 2)

LCOV
Clang Coverage
Istanbul(JavaScript)
Coverage.py(Python)

https://github.com/search?q=%22See+Knuth%22&type=code

1. 最早期(1959-1960)：
Lisp 是第一个引入垃圾回收的语言
John McCarthy 在 MIT 发明了标记-清除(Mark-Sweep)算法
这是为了解决手动内存管理的困难
1960-1970年代：
Smalltalk 使用了垃圾回收
引入了引用计数(Reference Counting)技术
发展了复制收集(Copying Collection)算法
1980年代：
Xerox PARC 开发了分代收集(Generational Collection)
Scheme、ML 等函数式语言采用垃圾回收
垃圾回收理论得到深入研究
4. 1990年代：
Java(1995)将垃圾回收带入主流
使 GC 技术获得广泛关注和应用
推动了垃圾回收算法的进一步发展
5. 现代垃圾回收：
V8: Oilpan, Orinoco
SpiderMonkey: 精确 GC
.NET: 分代 GC
Go: 并发 GC
Rust: 所有权系统(另一种内存管理方式)
Java 的贡献在于：
将 GC 带入企业级应用开发
推动了 GC 性能的提升
证明了 GC 在生产环境的可行性
影响了后续很多语言选择 GC
所以说，Java 不是垃圾回收的起源，但确实是让垃圾回收成为主流的重要推手。

主要玩家：
- OpenAI (GPT-4)
- Google (Gemini)
- Anthropic (Claude)
- Meta (Llama)
- Microsoft (Copilot)

关键战场：
- 模型能力
- 训练效率
- 商业应用
- 安全控制

主要玩家：
- AWS (亚马逊)
- Azure (微软)
- GCP (谷歌)
- 阿里云
- 腾讯云

竞争重点：
- 基础设施
- AI/ML服务
- 企业服务
- 定价策略

主要玩家：
- Meta (Quest)
- Apple (Vision Pro)
- Microsoft (HoloLens)
- ByteDance (Pico)

关键领域：
- 硬件创新
- 内容生态
- 用户体验
- 社交应用

主要玩家：
- 英伟达 (AI芯片)
- Intel (CPU)
- AMD (CPU/GPU)
- Apple (自研芯片)
- 高通 (移动芯片)

竞争焦点：
- AI加速
- 能效比
- 制程工艺
- 生态系统

主要玩家：
- TikTok/抖音
- Instagram
- YouTube
- Snapchat

竞争重点：
- 算法推荐
- 创作工具
- 变现能力
- 用户粘性

主要玩家：
- Tesla
- Waymo (Google)
- Cruise (GM)
- 百度Apollo

关键领域：
- 感知算法
- 决策系统
- 数据积累
- 法规合规

PC时代 (1980s-2000s)：
硬件：
- 1981: IBM PC
- 1984: Apple Macintosh
- 1990s: x86架构主导
- 2000s: 笔记本普及

软件：
- 1985: Windows 1.0
- 1991: Linux
- 1995: Windows 95
- 1990s: Office/IDE等生产力工具

Browser时代 (1990s-2010s)：
软件：
- 1993: Mosaic
- 1994: Netscape
- 1995: IE
- 2004: Firefox
- 2008: Chrome
- 2010s: Web应用兴起

技术栈：
- 1995: JavaScript
- 1996: CSS
- 1999: AJAX
- 2009: HTML5

Mobile时代 (2007-现在)：
硬件：
- 2007: iPhone
- 2008: Android设备
- 2010: iPad
- 2010s: 智能手机普及

软件：
- 2008: App Store
- 2008: Android Market
- 2010s: 移动应用生态
- 2015+: 小程序

AI时代 (2022-现在)：
软件/服务：
- 2022: ChatGPT
- 2023: GPT-4
- 2023: Claude
- 2023: Gemini
- 2024+: 多模态AI

硬件和软件交替引领革命
当前AI软件革命后
下一个突破很可能在硬件
XR/空间计算可能是方向
新交互方式是关键
下一代硬件平台 (2035)：
应用形态：
- AI助手
- 智能创作
- 代码生成
- 决策辅助

已知方向：
- 2024: Vision Pro
- AR/VR/XR设备
- 空间计算
- 多模态交互

可能方向：
- 脑机接口
- 量子计算
- 生物计算
- 新型显示技术

# 2024-11-11

重点项目:
1. AlphaFold - 蛋白质结构预测
2. Isomorphic Labs - 药物发现
3. RoseTTAFold - 蛋白工程
4. AlphaMissense - 基因变异预测
5. GNoME - 材料基因组

研究领域:
1. 粒子物理
2. 量子计算
3. 等离子体控制
4. 气候模拟
5. 天气预报

突破:
1. 数学定理证明
2. 几何问题求解
3. 代数运算
4. 数学猜想验证
5. 符号推理

给你代码猜问题？

1. 优化器架构差异
- V8: 使用Sea of Nodes IR,可同时优化数据流和控制流
- JavaScriptCore: 有专门的JIT层优化数据流
- SpiderMonkey: 主要关注控制流优化,数据流优化相对较弱

2. 优化Pass差异
- SpiderMonkey缺少一些关键优化pass
- 例如:没有Common Subexpression Elimination
- 优化器是单pass的,而其他引擎是多pass

3. JIT编译器差异
- SpiderMonkey使用TracingJIT
- 虽然LuaJIT也是Tracing但性能更好
- WarpMonkey试图改进这一点

1. 测试环境
- 浏览器环境:DOM和布局也会影响性能
- 独立环境:纯JS引擎测试仍显示差距

2. 运行时生态
- V8有Node/Deno
- JavaScriptCore有Bun
- SpiderMonkey缺乏成熟的运行时

3. 优化重点
- V8/JSC更注重实际性能
- 一些基准测试可能不能完全反映实际性能

1. 提交性能分析报告
2. 使用Firefox Profiler分析具体瓶颈
3. 考虑增加数据流优化pass
4. 改进优化器架构,支持多pass优化

台湾人口红利期(1960s-1990s)
日本人口红利期(1950s-1980s)
韩国人口红利期 (1960s-2000s)
新加坡人口红利期 (1965-1990s)

正在经历人口红利期
印度 (2000s-2050s预计)
人口持续增长
IT服务业发展
制造业崛起
年轻人口占比大
印尼 (1990s-2030s预计)
劳动力成本优势
内需市场大
资源丰富
人口结构年轻
越南 (2000s-2040s预计)
制造业转移承接
劳动力充足
经济快速增长
城市化进程快

人口红利期即将结束
中国 (1980s-2020s)
改革开放红利
制造业崛起
城市化快速推进
现面临老龄化
2. 泰国 (1970s-2020s)
出口导向工业化
旅游业发展
农业现代化
人口结构老化
未来潜在人口红利国家
非洲国家
尼日利亚
埃塞俄比亚
肯尼亚
人口持续增长
南亚国家
巴基斯坦
孟加拉国
年轻人口比例高
劳动力成本低
共同特点
1. 红利期特征
劳动年龄人口占比高
抚养比率低
储蓄率高
经济快速增长
发展模式
多以制造业为主
出口导向策略
教育投资增加
城市化加速
转型挑战
产业升级需求
技术创新压力
人口结构变化
社会保障压力
启示
把握机遇
及时产业升级
提高教育水平
增加研发投入
完善社会保障
未雨绸缪
应对人口老龄化
提高劳动生产率
发展高附加值产业
建立可持续发展模式
国际合作
产业转移对接
技术交流合作
人才培养交流
经验教训分享

人口红利是经济发展的重要机遇窗口，但不同国家的具体情况和应对策略各不相同。关键是要在红利期内完成必要的产业升级和制度建设。

法国在 AI 领域的地位
瑞典在音乐领域的地位
台湾 - 芯片制造
以色列 - 网络安全
德国 - 工业制造
印度 - IT服务
日本 - 机器人
韩国 - 半导体存储
瑞士 - 精密仪器

中国确实更多是一个"市场大国"而非"科技强国"。市场优势固然重要,但要实现高质量发展,仍需在科技创新特别是基础研究和核心技术上持续发力。

# 2024-11-10

linux 200k
linux security 110k
linux sound 15000k
typst 88k
bun 500k


让我尝试从不同层次列举主要的调度器:
硬件层CPU
内部调度器(指令级并行)
内存控制器调度器(内存访问排队)
DMA 调度器(直接内存访问)
网卡调度器(数据包队列)
操作系统层
CPU 调度器(如 Linux CFS、EEVDF)
I/O 调度器(如 CFQ、Deadline)
网络包调度器(TC - Traffic Control)
内存页面调度器(Page replacement)
中断调度器(IRQ Balancing)
虚拟化层Hypervisor 调度器(如 KVM、Xen)
容器运行时调度器(如 containerd)
资源调度器(如 cgroup)
集群/云平台层Kubernetes
调度器Mesos
调度器YARN
调度器Borg
调度器OpenStack
Nova 调度器
分布式系统层
任务调度器(如 Airflow、Azkaban)
消息队列调度器(如 Kafka、RabbitMQ)
负载均衡调度器(如 nginx、HAProxy)
应用框架层
React Scheduler
Flutter Scheduler
Chrome/V8 调度器
Node.js Event Loop
Spring Task Scheduler
7. 应用层数据库查询调度器
(如 MySQL Query Scheduler)
缓存调度器(如 Redis、Memcached)线程池调度器
连接池调度器
任务队列调度器
编程语言运行时层
GC(垃圾回收)调度器
协程调度器(如 Go scheduler)
JVM 调度器
Python GIL 调度器
9. 多媒体/图形层GPU
调度器视频编解码调度器
音频处理调度器
渲染引擎调度器(如 WebKit)
网络协议层TCP 调度器(拥塞控制)
QoS 调度器带宽调度器包
过滤调度器
实时系统层
硬实时调度器
软实时调度器
周期性任务调度器
事件驱动调度器
能源管理层
电源管理调度器
温度控制调度器
频率调节调度器
负载均衡调度器
13. 存储系统层
RAID 调度器存储卷调度器
文件系统调度器
块设备调度器
安全层访问控制调度器
资源限制调度器
审计调度器
加密任务调度器
这些调度器之间往往存在复杂的交互关系,共同工作以确保系统的:
性能优化
资源利用
公平性实时性可靠性安全性
每个层次的调度器都有其特定的:调度策略优先级
系统资源管理方式
性能指标监控机制理解这些调度器的层次关系和交互方式,对于:系统设计2. 性能优化问题诊断架构决策都非常重要。

Geoffrey Hinton 的学生：
Ilya Sutskever (OpenAI前CTO)
Yann LeCun (也是三巨头之一)
Yoshua Bengio (也是三巨头之一)
Alex Krizhevsky (AlexNet作者)
Ruslan Salakhutdinov (Apple AI主管)
Hugo Larochelle (Google Brain)
Yoshua Bengio 的学生：
Ian Goodfellow (GAN发明者，前Google/Apple)
Aaron Courville (蒙特利尔大学教授)
Pascal Vincent (自编码器研究)
Roland Memisevic (Twenty Billion Neurons创始人)
David Warde-Farley (DeepMind)
Yann LeCun 的学生：
Rob Fergus (Facebook AI Research)
Pierre Sermanet (Google Brain)
Clement Farabet (Twitter AI)
Marc'Aurelio Ranzato (Google Brain/Meta)
Soumith Chintala (PyTorch创始人)

这些学生现在都在：
科技巨头（Google、Meta、Apple等）
研究机构
创业公司
顶尖大学
形成了AI领域的重要人才网络。

Hinton 的著名学生包括：
Ilya Sutskever
OpenAI 联合创始人/前CTO
AlexNet 的作者之一
在深度学习领域有重要贡献
2. Yann LeCun
Facebook/Meta AI 负责人
CNN 的先驱
2018年图灵奖得主(与Hinton、Bengio共同获得)
Yoshua Bengio
MILA创始人
深度学习三巨头之一
2018年图灵奖得主
Ruslan Salakhutdinov
Apple AI 研究主管
CMU教授
深度学习和机器学习领域专家
Alex Krizhevsky
AlexNet 作者之一
深度学习革命的关键人物
6. Hugo Larochelle
Google Brain 研究科学家
深度学习领域专家
这些学生都在AI领域取得了重要成就，形成了深度学习领域的重要学术谱系。

- St (Shell Toolkit) - GNOME Shell 的 UI 工具包
- Clutter - 图形渲染库
- GObject - 对象系统

https://github.com/Tudmotu/gnome-shell-extension-clipboard-indicator
网站 <-> 浏览器扩展 <-> Native Connector <-> GNOME Shell
sudo apt install gnome-shell-extensions chrome-gnome-shell
sudo apt install gnome-shell-extension-manager
https://extensions.gnome.org/extension/779/clipboard-indicator/

# 2024-11-9

there are
two levels of understanding. The first level consists of following the reasoning
step by step and accepting that it’s correct. Accepting is not the same as
understanding. The second level is real understanding. It requires seeing where
the reasoning comes from and why it’s natural.

These are the two central superstitions of the System
2 dogma, this belief that our intuition isn’t worth a dime and that we have to
mechanically apply methods that we don’t fully understand.

ES6+新特性:
类语法
模块系统
解构赋值
箭头函数
Promise/async/await
TypeScript:
类型系统
接口
泛型
装饰器

It may not seem like you’re making progress, until the day the right answer
suddenly seems obvious.


if you want speed, keep your ir in the cache Simple.

音乐推荐的三个特征维度：
音乐内容特征
旋律
和声
节奏
音色等
音乐上下文特征
歌词含义
音乐家政治背景
地理来源
用户上下文特征
搜索习惯
听歌习惯
专辑封面
社交推荐
音乐流派认同

# 2024-11-8

https://cloud.tencent.com/act/pro/double11-2024?from=22374&from_column=22374#miaosha

sudo systemctl daemon-reload
sudo systemctl restart docker

Late regrets

Client -> API Gateway (Kong)
           ↓
    Rate Limiter (Redis)
           ↓
    Load Balancer (HAProxy)
           ↓
    Model Fleet Manager
           ↓
    Model Replicas (Kubernetes)

Client -> Load Balancer -> API Gateway
                            ↓
                    Inference Cluster
                    (vLLM/llama.cpp)
                            ↓
                    Model Shards (Ray)

ffmpeg -i input.mp4 -vf "transpose=1" output.mp4

Note that addressing feedback on in-progress PRs should always take priority over starting a new PR.

# 2024-11-7

29344821233@qq.com

Progress is slow because the body needs time to transform itself. It doesn’t
help to force it, which may end up hurting you. You just need to commit to a
regular training schedule, keep your cool, keep going even when it seems you’re
not making any progress. It’s like going to the speech or physical therapist,
except you’re all alone and inside your head.

Logic doesn’t help you think. It helps you find out where you’re thinking
wrong.

# 2024-11-6

# U-Boot 命令
mmc dev 0
fatload mmc 0 ${kernel_addr_r} Image
# 如果有设备树文件
fatload mmc 0 ${fdt_addr_r} bcm2710-rpi-3-b-plus.dtb
# 启动内核
booti ${kernel_addr_r} - ${fdt_addr_r}

make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- defconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc)

# 1. 创建镜像文件
dd if=/dev/zero of=sd.img bs=1M count=1024

# 2. 使用 parted 创建分区表和分区
sudo parted sd.img mklabel msdos
sudo parted sd.img mkpart primary fat32 1MiB 100%

# 3. 设置回环设备
sudo losetup -fP --show sd.img  # 这会自动创建分区设备

# 4. 格式化分区
sudo mkfs.fat -F 32 /dev/loop18

# 5. 挂载并添加一些基本文件（可选）
sudo mkdir -p /mnt/sd
sudo mount /dev/loop18 /mnt/sd

# 可以在这里添加文件
# sudo cp some_file /mnt/sd/

# 6. 卸载并清理
sudo umount /mnt/sd
sudo losetup -d /dev/loop18

setenv kernel_addr 0x80000
fatload mmc 0 ${kernel_addr} kernel8.img
fatload mmc 0 ${kernel_addr} bzImage
go ${kernel_addr}



qemu-system-aarch64     -M raspi3b     -kernel u-boot.bin     -dtb bcm2710-rpi-3-b-plus.dtb     -drive file=sd.img,if=sd,format=raw     -serial mon:stdio     -device usb-kbd     -device usb-mouse     -display default  -d in_asm
# 2024-11-5


# 2024-11-4

364.265625
388
408


https://app.slack.com/client/T0K2RM7F0/C019Y2T6STH

# 2024-11-3



zip -r 计算机科学与技术-2024103289-谭盟.zip . -x "books/*" -x "data/*" -x ".git/*" -x "soundexamples/*" -x "metadata/*"

If you taught children music by giving them the written scores for Mozart or
Michael Jackson to decipher without their ever having heard it played, music
would be as universally hated as math.

https://chromium.slack.com/

~/.config/Cursor/User/workspaceStorage/f7439f96971934f995015340ea546c71$
sqlite3 ~/.config/Cursor/User/globalStorage/state.vscdb


static analysis

godbolt
C++ Insights
Time travel debugging
Continuous Integration
Configuration management docker apt homebrew
formal method tools

test suite

sanitizers

fuzzing
AFL clang fuzzer

clang-tidy

export VISUAL=vim
export EDITOR=vim
crontab -e

# 添加以下行（每分钟执行一次）
* * * * * /bin/bash /home/tannal/tannalwork/projects/tannal.glitch.me/auto-commit.sh

#!/bin/bash

# 进入你的git仓库目录
cd /home/tannal/tannalwork/projects/tannal.glitch.me

# 获取当前时间作为commit信息
timestamp=$(date '+%Y-%m-%d %H:%M:%S')

# 执行git命令
git add .
git commit -m "Auto commit at $timestamp"
git push

# 可选：添加日志
echo "Committed and pushed at $timestamp" >> auto-commit.log

cell

内存管理系统
JIT编译系统
对象模型
线程/并发模型
类加载系统
异常处理机制
性能分析/调试工具
FFI (外部函数接口)
字符串处理
安全子系统


https://gitlab.steamos.cloud/public

../configure.sh --build-name="proton_custom" \
    --no-mingw \
    --with-ffmpeg \
    --with-vkd3d \
    --with-dxvk

export HTTP_PROXY=http://10.106.146.44:8890
export HTTPS_PROXY=http://10.106.146.44:8890

这张图展示的是现代文本渲染引擎的主要功能和挑战。让我分析一下问题域和当前最佳解决方案：
问题域：
字体渲染 (Font Rendering)
字体样式处理 (Regular, Italic, Bold, Code)
字形变换 (Stretch and Skew)
文本装饰 (下划线、删除线等)
字距调整 (Tracking)
Unicode & Emoji 支持
多色表情符号渲染
肤色修改器
复杂字形组合
当前主流解决方案：
文本布局引擎：
HarfBuzz (开源)
DirectWrite (Windows)
Core Text (Apple)
渲染技术：
FreeType (字体栅格化)
Skia (2D图形)
Cairo (矢量图形)
关键技术：
子像素渲染
字形缓存
OpenType 特性支持
Unicode 标准实现
GPU 加速
这些解决方案需要处理的核心挑战包括性能优化、跨平台兼容性、国际化支持等。

sudo snap install cmake --classic

# 2024-11-2

export MOZ_LOG="MediaDecoder:5,MediaResourceIndex:5"
./mach run https://v.qq.com/x/cover/mzc002008g3h7y3/u41001tyoyk.html

./mach run https://v.qq.com/
b MediaDecoder::Play

MediaResourceIndex

b MediaRecorder::Session::OnDataAvailable

/opt/ffmpeg/bin/ffprobe -show_format -show_streams test.flac

export PATH=/opt/ffmpeg/bin/:$PATH

ffmpeg -i test/LyricVideo.mp4 -i 七里香.wav \
    -c:v copy \                # 复制视频流，不重新编码
    -c:a aac \                # 音频使用 AAC 编码
    -b:a 192k \               # 音频比特率
    -shortest \               # 使用最短的流的长度
    -map 0:v:0 \              # 从第一个输入取视频
    -map 1:a:0 \              # 从第二个输入取音频
    output.mp4

manimgl lyrics_video.py LyricVideo -o --video_dir ./ -q l --fps 30 \
    --write_to_movie \
    --video_codec libx264 \
    --video_preset ultrafast \
    --video_crf 28

echo  | xclip -selection clipboard

ffmpeg -i 七里香.mp4 -vn -acodec pcm_s16le -ar 16000 -ac 1 七里香.wav
build/bin/main -m models/ggml-large-v3.bin -osrt -l cn audio.wav
开源+商业化确实是现代技术创业的最佳路径之一：

sudo apt install build-essential cmake ninja-build pkg-config

sudo apt install libboost-all-dev

sudo apt install \
    libavdevice-dev \
    libavfilter-dev \
    libavformat-dev \
    libavcodec-dev \
    libswscale-dev \
    libswresample-dev \
    libavutil-dev \
    libopus-dev \
    libvpx-dev \
    libx264-dev \
    libcurl4-openssl-dev \
    libssl-dev \
    libdrm-dev \
    libva-dev \
    libevdev-dev \
    libminiupnpc-dev \
    libnuma-dev \
    libwayland-dev \
    libxcb-randr0-dev \
    libxcb-shm0-dev \
    libxcb-xfixes0-dev \
    libxcb-xtest0-dev \
    libxfixes-dev \
    libxrandr-dev \
    libxtst-dev


export http_proxy=http://10.90.92.225:7890
export https_proxy=http://10.90.92.225:7890
./gradlew assembleRelease

https://github.com/signalapp/

sudo apt install libcurl4-openssl-dev

UX is about platform.
DX is about tooling.
Flutter is trying to solving them together.
While React Native is tring to solve them seprately.

https://meixg.cn/2023/12/31/2023-reading/#more

rm -rf ~/.rustup/tmp/*
rm -rf ~/.rustup/downloads/*

// 视频帧数据
struct VideoFrame {
    const SkPixmap* pixmap;           // 图像数据
    int64_t timestamp;                // 时间戳(微秒)
};

// 音频帧数据
struct AudioFrame {
    const float* samples;             // PCM音频样本
    size_t sampleCount;              // 样本数量
    int64_t timestamp;               // 时间戳(微秒)
};

# 2024-11-1



https://github.com/thx

https://kdab.group/contact/working-at-kdab/

doxygen clangd

michael park developer experiences native language developer experience

John Klein 和 David Weiss - 软件架构领域的专家，在软件系统设计方面有重要贡献。
Greg Lehey - 著名的FreeBSD开发者，写过多本关于操作系统的书籍，在BSD Unix社区非常活跃。
Pete Goodliffe - 软件开发专家，著有《Code Craft》等编程书籍。
Rhys Newman 和 Christopher Dennis - 在系统架构和软件开发领域有重要贡献。
Jim Waldo - Sun Microsystems前首席技术架构师，现为Harvard大学教授，在分布式系统领域很有建树。
Ian Rogers 和 Dave Grove - 在编程语言和运行时系统方面有深入研究。
Michael Nygard - 著名的《Release It!》一书作者，在架构设计和系统可靠性方面经验丰富。
Jim Blandy - GNU Emacs和Subversion的主要开发者之一，在开源社区非常活跃。
Brian Sletten - 专注于语义网络和新兴技术的专家。
Till Adam 和 Mirko Boehm - KDE项目的重要贡献者。
Dave Fetterman - 曾在Facebook担任重要工程职位，对Facebook的技术架构有重要贡献。
Bertrand Meyer - Eiffel编程语言的创造者，面向对象编程的先驱，著有多本计算机科学教材。
Derek Murray 和 Keir Fraser - 在系统软件和虚拟化技术方面有重要研究。
Panagiotis Louridas - 软件工程领域的研究者和教育者。

ffmpeg -i input.webm  -vf "fps=30,scale=640:-1:flags=lanczos,split[s0][s1];[s0]palettegen[p];[s1][p]paletteuse" -loop 0 output.gif

ffmpeg -i input.webm -c:v libx264 -preset slow -crf 18 -vf "fps=60" -c:a aac -b:a 192k output.mp4

positive thinking
positive wrongly is better than negative right

# 2024-10-31 0 | 0

wish and obstacles


# 2024-10-30 0 | 0


adb connect 10.90.89.150
connected to 10.90.89.150:5555
adb shell
adb: more than one device/emulator
adb -s 10.90.89.150 shell
lmi:/ $ pm list package com.android.vending
package:com.android.vending
lmi:/ $ pm path com.android.vending
package:/data/app/~~sLD0iaM6AGhtXJVVZ8qY9Q==/com.android.vending-gMMx523zKFMc2O50KsVZew==/base.apk
lmi:/ $ ^D
adb pull /data/app/~~sLD0iaM6AGhtXJVVZ8qY9Q==/com.android.vending-gMMx523zKFMc2O50KsVZew==/base.apk
adb: error: failed to get feature set: more than one device/emulator
adb -s 10.90.89.150 pull /data/app/~~sLD0iaM6AGhtXJVVZ8qY9Q==/com.android.vending-gMMx523zKFMc2O50KsVZew==/base.apk
adb: error: cannot write './base.apk': No space left on device
adb -s 10.90.89.150 pull /data/app/~~sLD0iaM6AGhtXJVVZ8qY9Q==/com.android.vending-gMMx523zKFMc2O50KsVZew==/base.apk^C


# 2024-10-29 0 | 0


git clone https://gitlab.freedesktop.org/pipewire/pipewire.git
./autogen.sh --prefix=/opt/pipewire

Wim Taymans

yt-dlp -f 136 --write-sub --write-auto-sub --sub-lang en yrzv6o9Pnao

sudo apt-get install gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav

./third_party/chrome/chrome-linux/chrome   --disable-infobars   --custom-devtools-frontend=file://$(realpath out/Default/gen/front_end)   --remote-debugging-port=9222

> 51 * 17
867

# 2024-10-28 0 | 0

https://github.com/ARM-software/abi-aa/releases

https://egbert.net/blog/articles/javascript-jit-engines-timeline.html
http://egraether.com/

# 2024-10-27 0 | 0



如果你的解决方案没有带来新的问题？要原问题是个伪问题，要么你的解决方案是个伪解决方案

50/800
0.0625
6.25%

20/700
2.85%

# 2024-10-26 0 | 0


# 2024-10-25 0 | 0

ISMIR

Bob L. T. Sturm

https://github.com/Curated-Awesome-Lists/awesome-ai-music-generation?tab=readme-ov-file

https://github.com/Curated-Awesome-Lists/awesome-ai-music-generation?tab=readme-ov-file

docker run -d -p 8081:80 nextcloud

tail -n 100 /var/log/apache2/error.log

逻辑和形式化数学语言最大的错误就是认为内容是不重要的，认为形式大于内容本身。
认为”一头牛“中的”牛“是无关紧要的而只想着去表达”一“。
对于任何的智能系统，内容均严格大于形式，形式是计算而不是智能。

rerun.io seems also doing some kind of data visualization

kpsewhich standalone.cls

hobby project -> talks/blog posts/videos outreach -> funding -> seious project

Right now we have at least two big potential users of Vello (Servo and Deno) blocked on not having support for filters. Even if we give an ugly API with big "this is inefficient" / "this is unstable" caveats, it's still better than not having the feature at all. And I think having big famous industry-grade dependents is a selling point for telling Google "we're doing something worth funding".

# 2024-10-24 0 | 0


# 2024-10-23 0 | 0

meson setup --prefix=/opt/gpaste/ build

sudo apt install libappstream-glib-dev gnome-control-center-dev

adb -s 192.168.43.58 pull /data/app/~~sLD0iaM6AGhtXJVVZ8qY9Q==/com.android.vending-gMMx523zKFMc2O50KsVZew==/base.apk

python -m http.server 6969

sudo apt install \
    libgsl-dev \
    libgc-dev \
    liblcms2-dev

cmake -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug'

真正难的问题很少人去尝试解决的，人men研究的问题大部分都很弱

你不应该怀疑你不知道的事情？你只能选择相信他？

# 2024-10-22 0 | 0




export PATH=/home/a13/.fvm_flutter/bin/:$PATH

curl -fsSL https://fvm.app/install.sh | bash

/data/data/com.termux.

sudo apt-get update && sudo apt-get install apt-transport-https
wget -qO- https://dl-ssl.google.com/linux/linux_signing_key.pub   | sudo gpg  --dearmor -o /usr/share/keyrings/dart.gpg
echo 'deb [signed-by=/usr/share/keyrings/dart.gpg arch=amd64] https://storage.googleapis.com/download.dartlang.org/linux/debian stable main'   | sudo tee /etc/apt/sources.list.d/dart_stable.list
sudo apt-get update && sudo apt-get install dart
history

/system/bin/uiautomator dump /sdcard/window_dump.xml

mitmproxy --mode upstream:http://10.90.26.12:7890 -p 8083

dumpsys package com.jonjomckay.fritter | grep userId=

pm list packages | grep fritter

iptables -t nat -A OUTPUT -p tcp -m owner --uid-owner 10270 -j DNAT --to-destination 10.106.146.44:8083
iptables -t nat -D OUTPUT -p tcp -m owner --uid-owner 10270 -j DNAT --to-destination 10.106.146.44:8083


# 2024-10-21 0 | 0


nlnet


sudo apt install qtdeclarative5-dev qt5-qmake qtbase5-dev qtbase5-dev-tools qml-module-qtquick-controls qml-module-qtquick-controls2 qml-module-qtquick-dialogs

CC=clang CXX=clang++ cmake -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Release -DUSE_LINKER=lld -DENABLE_LTO=True -DBUILD_TESTS=False -DENABLE_ASSERTIONS=False -G Ninja -B build

ffmpeg -hwaccel cuda -i input.mp4 -vf "subtitles=audio.wav.srt" -c:v h264_nvenc -preset p7 -tune hq -crf 23 -c:a copy output.mp4

bash ./models/download-ggml-model.sh large-v3
bash ./models/download-ggml-model.sh large-v3-turbo

ffmpeg -i input.mp4 -vf subtitles=audio.wav.srt output.mp4

../whisper.cpp/build/bin/main -m ../whisper.cpp/models/ggml-large-v3.bin -of srt -l ja audio.wav

../whisper.cpp/build/bin/main -tr -l ja -m ../whisper.cpp/models/ggml-large-v3.bin --output-srt audio.wav
../whisper.cpp/build/bin/main -l ja -m ../whisper.cpp/models/ggml-large-v3.bin --output-srt audio.wav

./whisper -m models/ggml-base.en.bin -f audio.wav -of srt

ffmpeg -i input.mp4 -vn -acodec pcm_s16le -ar 16000 -ac 1 audio.wav

2010 的 Sketch、 2014 Zeplin 到 2016 的 Figma 都是在試圖解決這個困擾。

cargo install --git https://github.com/cargo-bins/cargo-binstall

we should kill documentation and even search engine and use a good gpt for it.

cargo install cargo-watch
cargo install wasm-pack
cargo install -f wasm-bindgen-cli@0.2.95

author:dhardy
author:waywardmonkeys
author:RazrFalcon
author:laurmaedje
author:emilk
author:hecrj
author:ogoffart
author:lucasfernog
author:cmyr
author:dhardy

# 2024-10-20 0 | 0

fvm install 3.16.5
fvm flutter --version

export PATH="$PATH":"$HOME/.pub-cache/bin"
dart pub global activate fvm

sudo apt install fuse libfuse2

Configure for your user:

sudo modprobe fuse
sudo groupadd fuse
sudo usermod -a -G fuse $USER

wget https://public-cdn.cloud.unity3d.com/hub/prod/UnityHub.AppImage
chmod +x UnityHub.AppImage
./UnityHub.AppImage

UnityHub.AppImage
https://unity.com/cn/download

1. Read the title
2. Read the abstract and authors
3. Read the paper through quickly.
4. Read the paper through slowly being more optimistical, making notes. (like you are the big fan of the authors, whatever they say is truth)
5. Read the paper through slowly being more critical, making notes. (like you are the hater of the authors, whatever they say is nosense)
6. Read the paper through again working through the maths, implementing the algorithms, making sure you understand everything.

# 2024-10-19 0 | 0

ln -sfn /opt/mold/bin/mold /usr/bin/ld

python samples_rnn.py ~/ --rng_seed 42 --temperature 1.0 --ntunes 5 --seed "abc"

minecraft world scene
cube

FreeType (for general font processing with C and often rasterization) and HarfBuzz (for general font processing with C++ and very popularly for shaping).

# 2024-10-18 0 | 0

https://github.com/fonttools/fonttools

folk-rnn is a project funded by the UK Arts and Humanities Research Council, grant no. AH/R004706/1: "Engaging three user communities with applications and outcomes of computational music creativity". The generated tunes and the patterns of use that generated them may be used for research purposes, such as this grant.

python inference.py --model_path metadata/default_config-data_v3-20241018-105356_best.pt --seed "<bos>" --max_length 200 --temperature 0.8 --num_tunes 5

rsync -avz --progress data/ configurations/ ph_teacher2@10.68.162.201:~/tannalwork/cn-pop/ --relative

curl -L https://nixos.org/nix/install | sh

cargo install --git https://github.com/astral-sh/uv

python train.py default_config data/data_v3

混合使用：可以在同一个项目中使用Django处理主要的Web功能，而用Tornado处理需要实时功能的部分（如聊天、通知等）。

Spring Boot 默认使用同步模型，但也支持异步/响应式编程。
Web 服务确实来自于内嵌的 Tomcat（或其他嵌入式服务器）。
开发者可以选择使用传统的 Spring MVC（同步）或 Spring WebFlux（异步）来构建 Web 应用。
Spring Boot 的灵活性允许在同一应用中混合使用同步和异步编程模型。

Django 是同步框架，不使用事件循环。
它依赖 WSGI 接口与 Web 服务器通信。
核心过程包括 URL 解析、中间件处理、视图执行和响应生成。
并发是通过多线程/多进程实现的，而不是异步 IO。
虽然 Django 3.0+ 开始支持 ASGI 和异步视图，但其核心架构仍然是同步的。对于需要高度异步操作的应用，可能需要考虑其他框架如 FastAPI 或 aiohttp。


# 2024-10-17 0 | 0

pip install --upgrade master.zip -i https://pypi.org/simple

# 2024-10-16 0 | 0

conda create -n gpt2-irish python=3.7
conda activate gpt2-irish
conda install tensorflow-gpu=1.13.1
pip install transformers==2.5.1
pip install torch==1.4.0



conda create -n lm-human-preferences python=3.7
conda activate lm-human-preferences

conda install tensorflow-gpu=1.13.1
conda install -c conda-forge horovod=0.18.1
conda install pip
pip install gsutil

python sample.py sample --save_dir ./2019 --savescope policy --mpi 1

git clone https://github.com/openai/lm-human-preferences.git

java -jar revanced-cli-5.0.0-dev.6-all.jar patch -p piko-twitter-patches-1.42.0.jar -m revanced-integrations-1.16.0-dev.5.apk -o out.apk base.apk

java -jar cli.jar patch \
  -b piko.jar \
  -m integrations.apk \
  -o out.apk input.apk

sudo apt install libgtk-3-dev libsoup2.4-dev libjavascriptcoregtk-4.0-dev libwebkit2gtk-4.0-dev

# 2024-10-15 0 | 0

https://github.com/FirefoxGraphics

https://github.com/jitsi/jitsi-meet.git

curl -fsSL https://bun.sh/install | bash

kim & Docs & zed

czerny

target/debug/cloud-hypervisor --kernel vmlinux --disk_path noble-server-cloudimg-amd64.img --serial tty

https://hamel.dev/blog/posts/dokku/
open source okku netlify

projects often count time monthes
6 month project
9 month project

LLm 6 data perparation +6 pretraining+6 fintuning


/opt/sqlite/bin/sqlite3 ~/.mozilla/firefox/l415lxcz.default-default/places.sqlite
SELECT datetime(moz_historyvisits.visit_date/1000000, 'unixepoch', 'localtime') AS visit_time,
       moz_places.url, moz_places.title
FROM moz_places, moz_historyvisits
WHERE moz_places.id = moz_historyvisits.place_id
ORDER BY visit_time DESC
LIMIT 50;

vagrant plugin install vagrant-proxyconf
code ~/.zulip-vagrant-config
HTTP_PROXY http://10.106.146.44:8890
HTTPS_PROXY http://10.106.146.44:8890
NO_PROXY localhost,127.0.0.1,.example.com,.zulipdev.com


ENV HTTP_PROXY http://10.106.146.44:8890
ENV HTTPS_PROXY http://10.106.146.44:8890

您已经设置了系统代理，但看起来 Docker 并没有使用这些代理设置。这是一个常见的问题，因为 Docker 有自己的网络设置，不会自动使用系统的代理设置。让我们尝试以下几个步骤来解决这个问题：

1. 为 Docker 设置代理：
   创建或编辑 Docker 的配置文件：

   ```
   sudo mkdir -p /etc/systemd/system/docker.service.d
   sudo vim /etc/systemd/system/docker.service.d/http-proxy.conf
   ```

   在文件中添加以下内容：

   ```
   [Service]
   Environment="HTTP_PROXY=http://10.106.146.44:8890"
   Environment="HTTPS_PROXY=http://10.106.146.44:8890"
   Environment="NO_PROXY=localhost,127.0.0.1"

   [Service]
   Environment="HTTP_PROXY=http://10.90.143.168:7890"
   Environment="HTTPS_PROXY=http://10.90.143.168:7890"
   Environment="NO_PROXY=localhost,127.0.0.1"
   ```

2. 重新加载 Docker 配置并重启服务：

   ```
   sudo systemctl daemon-reload
   sudo systemctl restart docker
   ```

3. 验证 Docker 环境变量：

   ```
   sudo docker info | grep -i proxy
   ```



export PYTHONPATH="/home/a13/tannalwork/projects/zulip:$PYTHONPATH"

# 2024-10-14 0 | 0

https://firefox-source-docs.mozilla.org/tools/try/index.html

sudo apt install libncurses5-dev libtinfo5

./mach --no-interactive bootstrap --application-choice="GeckoView/Firefox for Android"

LD_DEBUG=libs target/release/all_examples2 2> output.txt

/usr/lib/x86_64-linux-gnu/libVulkan.so

https://wp.nyu.edu/arg/

GPQA: A Graduate-Level Google-Proof Q&A Benchmark

Title: Simple Melody
Time Signature: 4/4

Melody:
C4 E4 G4 C5 | C5 G4 E4 D4 |
D4 F4 A4 D5 | D5 A4 F4 E4 |

Rhythm:
4 4 4 2   | 4 4 4 2     |
4 4 4 2   | 4 4 4 2     |

sudo apt install qt6-l10n-tools

sudo apt install libqt6svg6-dev

sudo apt install libqt6core6 libqt6gui6 libqt6widgets6 libqt6network6 libqt6xml6 libqt6sql6 libqt6printsupport6 libqt6concurrent6 libqt6dbus6 libqt6opengl6 libqt6openglwidgets6 qt6-declarative-dev qt6-tools-dev

sudo apt install qt6-base-dev qt6-declarative-dev qt6-tools-dev libqt6networkauth6-dev

# 2024-10-13 0 | 0

Kimi deepseek

23年11月-24年2月，Kimi Chat访问量的月增速均超85%，2月访问量高达305万，较上月上涨107.6%；在国内AI产品访问量排行榜中的排名，更是直接从32位上升至第3位，仅次于百度的文心一言和阿里的通义千问。

在异构硬件上打造通用多模态大模型超大规模分布式训练系统

12th Gen Intel(R) Core(TM) i9-12900K RTX4090 24G x 2
A800 40G x2
AMD graphcs

https://fazzie-key.cool/2023/02/21/MLsys/

https://github.com/siboehm
matrix multiple

# 2024-10-12 0 | 0

Commit Access (Level 1) for tannal tannal2409@gmail.com

ssh-keygen -t ed25519 -C "tannal2409@gmail.com" -f ~/.ssh/id_ed25519_mozilla

# 2024-10-11 0 | 0

remote
collabrate
AI
Performance cpu/gpu/memory/disk


cargo install --git https://github.com/mozilla/sccache.git sccache

sudo sysctl -w fs.inotify.max_user_watches=262144

# 2024-10-10 0 | 0


python -m torch.distributed.run --nproc_per_node=4 --nnodes=2 --node_rank=0 --master_addr="192.168.1.1" --master_port=29500 train.py

conda install pytorch torchvision torchaudio pytorch-cuda=12.1 -c pytorch -c nvidia
pip install accelerate

https://github.com/sillycross/PochiVM

Hopefully, it is not off-topic here.

I noticed Cosmic Text is selecting the wrong glyphs for layout, but don't know where to start investigating further.

Parley

Cosmic Text

https://github.com/RagibHasin/text_layout_cmp_rs is the repository.


# 2024-10-9 0 | 0

https://github.com/Chaphlagical

patrick cozzi

https://github.com/HummaWhite

https://www.cs.cmu.edu/~rsalakhu/
https://deeplearning-cmu-10707.github.io/syllabus.html

project idea A is good & B is good
Let's use B in A, or use A in B.
Let's connect them together

export PATH=$PATH:/usr/bin/pkg-config

export PKG_CONFIG_PATH=/usr/lib/pkgconfig:/usr/share/pkgconfig

# 2024-10-8 0 | 0

sdk install scala sbt
sdk install kotlin

C-3#*d+4L3s25cg

Jvm in rust/go

https://news.ycombinator.com/item?id=36811554

# 2024-10-7 0 | 0
# 2024-10-6 0 | 0

https://github.com/xay5421

kotlin multiplaform 有哪些生产级企业级开源项目？

(base) a17@17:~/tannalwork/projects/penpot$ curl -o docker-compose.yaml
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  9457  100  9457    0     0   9400      0  0:00:01  0:00:01 --:--:--  9409
(base) a17@17:~/tannalwork/projects/penpot$ docker compose -p penpot -f docker-compose.yaml up -d

sudo apt install mpv libmpv-dev

https://github.com/AlexV525?tab=repositories

https://github.com/luckysmg

# 2024-10-5 0 | 0

sudo sysctl -w fs.inotify.max_user_watches=131072

Type about:config in the browser address bar.
Set devtools.inspector.showUserAgentShadowRoots to true // not needed for Firefox 76+
Set devtools.inspector.showAllAnonymousContent to true (Firefox 76+)


sudo apt install libstdc++-10-dev libxkbcommon-x11-dev

# 2024-10-4 0 | 0

https://nlnet.nl/propose/

https://www.youtube.com/playlist?list=PLzV58Zm8FuBL6OAv1Yu6AwXZrnsFbbR0S

Be sure you’ve assembled an appreciative audience. No critics allowed.
nlnet
ngi
opencollective

for object oriented programming we just solve problem by add more field
for impretiave programming we solve problem just add more state
and for functional programming we solve problem by create more functions

Seed Round: This is typically the first official equity funding stage.
Series A: This is usually the first significant round of venture capital financing.
Series B: This round is about taking the business to the next level, expanding market reach.
Series C: At this stage, companies are already quite successful and looking to scale further, develop new products, or even acquire other companies.
Series D and beyond: These are less common, but some companies may go through additional letter rounds (E, F, etc.) before considering an exit.
Late Stage: This might include private equity rounds or "bridge" rounds before an IPO.
Initial Public Offering (IPO) or Acquisition: This is often considered the "exit" for many venture-backed startups.

Through all the world there goes one long cry from the heart of the artist: Give me the chance to do my very best!

Be sure you’ve assembled an appreciative audience. No critics allowed.

# 2024-10-3 0 | 0

nlnet
ngi
opencollective

for object oriented programming we just solve problem by add more field
for impretiave programming we solve problem just add more state
and for functional programming we solve problem by create more functions

https://www.wezm.net/v2/posts/2024/why-chimera-linux/


# 2024-10-2 0 | 0

The truth is, overworked people are scared. They’re scared of forgetting
to do something, or not meeting a deadline, or letting someone down.
They’re scared of being overwhelmed, of things careening out of control.
That’s why they never think to make their lives easier or more fun; they just
add on more responsibility.


Learn Try Teach Leave

Rarely will a Scanner be happy sticking around to turn the switches on
and off or keep the system humming. To require execution and maintenance
of Scanners is not a good use of their ability. Talent is hard to find. A smart
boss knows and respects it.


You possess a valuable eagerness to explore what’s new and
an ability to be fascinated where too many people see nothing at all.

The notion that it’s meant to last forever should be discarded with relief.
Remember that well-known adage “Be careful what you wish for,” and be
happy you didn’t get it this time.


Do everything that interests you.

cn blog about scanner

first make AI fit on the data

make AI different from the data

Sometimes the best cure for stress is failure

Each time you judge yourself, you break your heart.

“Sure, that’s all my family talked about at dinner: who was successful.
Not money, but accomplishment, accolades, awards. They tried to be a little
different from everyone else, so they weren’t impressed with investment
bankers—they sneered at that—but with top artists or top scientists. Even
my dad’s border collies are all about winning awards—activity awards, not
appearance awards—but still it’s the same thing. Everything is about how
you look to the neighbors. That’s the whole thing. Forget happiness; just be
the best.”


Knowing how to do lots of things so I can always jump in and help;
makes me feel capable
Insights, revelations, discoveries, glimpses that make me say, “I never
knew that!”
Anything new: people, places, experiences
Having impact, being seen (like teachers, performers, ministers, gurus,
politicians)
Exercising intelligence because it feels good
Sensation: hearing, moving, smelling, seeing, touching
Using all parts of myself, my logic, my intuition, my empathy, my
abilities
Challenging myself, testing my limits, seeing how good I can be
Studying anything, like how to make sushi, how to sing medieval
songs
Creating something that didn’t exist before, creating solutions to
problems
Vision: imagining possibilities, building prototypes, getting things
planned
Beauty: making things beautiful, having beauty around me,
recognizing beauty where it’s not obvious
Building expertise: a reputation, a body of work
Belonging: finding a community where I can be myself, be part of
something I admire
Discovering what’s going on, how things run, what’s behind the
surface
Pulling together the big picture, leaving nothing out, seeing
relationships between things
Saving the day: being competent and stepping in to fix things other
people don’t know how to fix
Helping others with my skills or knowledge
Learning by doing, for example, how a carpenter builds a table, how to
make maple syrup, how to speak a few words of a language that’s
nothing like my own

It’s as natural as sitting down to eat when you’re
hungry and leaving when you’re full.

1. What was the most exciting or interesting part of the experience?
2. Why did you stop when you did?
Go back and rethink the moment you stopped being absorbed in the
project, when you began to lose interest or started having doubts.
What had gone away?
When the magnet that originally attracted you starts diminishing in
power, you’ve done what you set out to do. Your purpose for being there is
gone. That’s why you lose interest: not because you’re flawed or lazy or
unable to focus, but because you’re finished. It seems obvious, but it never
occurs to most of us.

wish and obstacles

See if you can think back to some of your past interests and remember at
what point you started to lose interest. Can you put your finger on what was
no longer there? If so, you can start identifying the Rewards that drive you
to anything that appeals to you.


Q: How long should you stay at something?
A: However long it takes to get what you came for.
Q: How do you decide what you came for?
A: You don’t, you discover it.
Q: How do you discover it?
A: You notice what isn’t there anymore when you feel like
leaving.

A house painter leaves when he’s through
painting the house; he doesn’t move in and live there.

Ella’s Reward is learning about subjects that
are completely new to her and helping people with her new knowledge.


Bug 1922046 - Remove unused ThirdPartyUtil::GetBaseDomainFromWindow(). r?edgul

# 2024-10-1 0 | 0

Isolation is the dream killer

intern

full time niuma
in school
chi

chuan
zhu
xing
no work weekend jiaqi
remote

Richard Hamming
Steve Jobs


Your and your research
Your and your money
Your and your bussiness
Your and your body
Your and your company

# 2024-9-30 0 | 0

https://codefuturesql.top/
https://github.com/barnett-yuxiang

word processing -> text editor -> code editor -> rich text editor
audio editor
document editor
music editor
video editor translation subtitle
3d model editor
picture editor
animation editor
gif ?

https://opensource.tencent.com/

https://papers.cool/

(base) a17@17:~/tannalwork/projects/nextcloud$ docker exec -it bf9552160b7a /bin/bash
root@bf9552160b7a:/var/www/html# chown www-data:www-data /var/www/html/config/config.php
root@bf9552160b7a:/var/www/html# chmod 660 /var/www/html/config/config.php

maston
slack
nextcloud

# 2024-9-29 0 | 0



Embark funding winit and rust-gpu.
Google Fonts funding us.
System76 funding iced and COSMIC-Text.
Futurewei funding Dioxus, Makepad, and Servo.
Igalia funding Servo (I think).
Slint funding Slint.


redhat

glxinfo | grep -i amd

ericwilligers: Possibly Eric Willigers, known for work on web standards.
dstockwell: Could be Doug Stockwell, who has been involved in various web-related projects.
slightlyoff: Might refer to Alex Russell, a well-known figure in web standards and Chrome development.
ericlaw: Possibly Eric Lawrence, known for his work on web browsers and security.
petermarshall: Could be Peter Marshall, who has contributed to various web technologies.
aerotwist: Might be Paul Lewis, known for his work on web performance and animations.
mathias: Possibly Mathias Bynens, known for his work on JavaScript and Unicode.
timothygu: Could be Timothy Gu, who has contributed to various open-source projects.
bencoe: Might refer to Ben Coe, known for his work on various JavaScript projects.
philipp.hancke: Possibly Philipp Hancke, known for work on WebRTC.

https://github.com/ArthurSonzogni

fantasai https://fantasai.inkedblade.net/

export VCPKG_ROOT=$HOME/tannalwork/projects/vcpkg

# 2024-9-28 0 | 0

cmake -B build -G Ninja -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Release' -DCMAKE_INSTALL_PREFIX=/opt/wabt

FWIW

List the tables in your database:

.tables

List how the table looks:

.schema tablename

Print the entire table:

SELECT * FROM tablename;

List all of the available SQLite prompt commands:

.help

# 2024-9-27 0 | 0

https://cs.android.com/
https://ci.android.com/builds/branches/aosp-main/grid?legacy=1

Tools/Scripts/run-jsc-stress-tests JSTests/wasm.yaml -j WebKitBuild/JSCOnly/x64/JSCOnly/Debug/bin/jsc  --filter=simd-const-relaxed-f32-fmsub.js

Tools/Scripts/run-jsc-stress-tests   -j $WEBKIT_OUTPUTDIR/bin/jsc   JSTests/wasm.yaml   --filter=simd-kitchen-sink.js  --artifact-exec-wrapper "qemu-aarch64"   --arch arm64 | tee /tmp/JSC_log.txt

Durham, North Carolina团队：
谷歌确实在Durham设有一个Skia开发团队。

# 2024-9-26 0 | 0

emilio (GMT+2)
justin (GMT-6)


# 2024-9-25 0 | 0


# 2024-9-24 0 | 0

Good artists copy, Great artists steal.

valgrind --leak-check=full

We are human, we make mistakes.
That's totally fine.


# 2024-9-23 0 | 0

goal -> progress -> human/no-human feedback -> next progress -> achieve -> human/no-human feedback -> next goal


# 2024-9-22 0 | 0


https://github.com/WebKit/WebKit/pulls?q=is%3Apr+author%3Adanlliu+is%3Aclosed

Unity Unreal godot Game Maker Constructor G devlop RPG Maker Scratch

wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-ubuntu2204.pin

sudo mv cuda-ubuntu2204.pin /etc/apt/preferences.d/cuda-repository-pin-600
wget https://developer.download.nvidia.com/compute/cuda/12.6.1/local_installers/cuda-repo-ubuntu2204-12-6-local_12.6.1-560.35.03-1_amd64.deb

sudo dpkg -i cuda-repo-ubuntu2204-12-6-local_12.6.1-560.35.03-1_amd64.deb

sudo cp /var/cuda-repo-ubuntu2204-12-6-local/cuda-*-keyring.gpg /usr/share/keyrings/

sudo apt-get update

sudo apt-get -y install cuda-toolkit-12-6

# 2024-9-21 0 | 0



@demo(n) 
性能，在这个领域里是这个意思？
而且不包括花费的时间？
评估模型有多好，有真阴性、假阳性之类的指标吧，还有些更综合的指标。

export HTTP_PROXY=http://127.0.0.1:8890
export HTTPS_PROXY=http://127.0.0.1:8890
export ALL_PROXY=http://127.0.0.1:8890

export http_proxy=http://127.0.0.1:8890
export https_proxy=http://127.0.0.1:8890
export all_proxy=http://127.0.0.1:8890

adb connect localhost:6520

https://127.0.0.1:8443/

https://nathanchance.dev/posts/ Linux kernel

# 2024-9-20 0 | 0



https://github.com/o3de/o3de.git
https://github.com/godotengine/godot

yes | flutter doctor --android-licenses

export NO_PROXY=localhost,127.0.0.1,::1

curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk install kotlin

A company is not made by a few of rock stars, they are made by that nice middle class of workers.
The nice middle class that is talented, engaged and happy.
That's truly who's going to make a good work environment.

manager chains

M1 -> M2 -> D1 -> D1 -> D2 -> VP1 -> VP2 -> CXX

https://www.jetbrains.com/toolbox-app/

sudo add-apt-repository universe
sudo apt install libfuse2

# 2024-9-19 0 | 0

PATH=~/bin:$PATH
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo

repo init -u https://android.googlesource.com/platform/manifest

(base) a17@17:~/tannalwork/projects$ git config --global user.email "tannal2409@gmail.com"
(base) a17@17:~/tannalwork/projects$ git config --global user.name "tannal"

git config --global user.email "tannal2409@gmail.com"
git config --global user.name "tannal"

克隆仓库：

复制
git clone https://github.com/JetBrains/intellij-community.git
进入项目目录：

复制
cd intellij-community
初始化子模块：

复制
git submodule update --init --recursive
运行构建脚本（指定PyCharm）：

复制
./gradlew build -PbasePlatform=PyCharmCommunity
运行IDE：

复制
./gradlew runIde -PbasePlatform=PyCharmCommunity
Android Studio
Android Studio的构建过程比较复杂，因为它基于IntelliJ IDEA，但还包含了许多Android特定的工具和插件。

步骤：

        std::cerr
        << "---------------------------------------------------\n"
        << "Why Why Why " << isolate_ << " using "
        << "You better not be null" << std::endl;

wasm relax

https://jhalon.github.io/chrome-browser-exploitation-1/
https://jhalon.github.io/chrome-browser-exploitation-2/

%DebugPrint(obj)
(gdb) x/8gx 0x40d000492d1 -1



# 2024-9-18 0 | 0

ping 10.106.146.44

ping 10.106.146.43
ping 10.106.146.49

Add some ARM SIMD instructions in A64disassembler.

Need the bug URL (OOPS!).

Reviewed by Justin Michaud.

This patch enhances the ARM64 disassembler to correctly handle and display
additional SIMD instructions, particularly those involving different vector
element sizes (.B, .H, .S, .D). This improvement allows for more accurate
representation of ARM SIMD instructions in the disassembled output.

* Source/JavaScriptCore/disassembler/ARM64/A64DOpcode.cpp:
(JSC::ARM64Disassembler::A64DOpcodeVectorDataProcessingLogical1Source::opName):
(JSC::ARM64Disassembler::A64DOpcodeVectorDataProcessingLogical2Source::format):
(JSC::ARM64Disassembler::A64DOpcodeVectorDataProcessingLogical2Source::opName):
* Source/JavaScriptCore/disassembler/ARM64/A64DOpcode.h:
(JSC::ARM64Disassembler::A64DOpcode::appendSIMDLaneIndexAndType):
(JSC::ARM64Disassembler::A64DOpcode::appendSIMDLaneType):

git fetch origin
git rebase origin/main  # 或者是 origin/master，取决于主分支的名称

# 2024-9-17 0 | 0

source ~/tannalwork/projects/emsdk/emsdk_env.sh

emcc tokenizer.c -o tokenizer.wasm -s WASM=1 -s EXPORTED_FUNCTIONS='["_malloc", "_free", "_tokenize", "_initialize"]' -s EXPORTED_RUNTIME_METHODS='["ccall", "cwrap"]' -s ALLOW_MEMORY_GROWTH=1

# 2024-9-16 0 | 0

https://colab.research.google.com/gist/mscuthbert/431dee45c01598a0c11bc27823bd1c5b/music21_setup.ipynb#scrollTo=RtkrxnZAYVg7

curl -C - -L -O https://huggingface.co/stabilityai/stable-diffusion-2-1/resolve/main/v2-1_768-nonema-pruned.safetensors
curl -C - -L -O http://192.168.43.58:8080/storage/shared/DCIM/Camera/VID_20240916_141740.mp4

Thanks for the review, PTAL again.
https://github.com/GraphiteEditor/Graphite

# 2024-9-15 0 | 0

pip install manimgl

If you want to spread a message, you should really convince a few people and have those people to share your message, you can't just be shouting it yourself.

https://dbweekly.com/issues/360

We see many early days projects in rust

linebender
servo
zed
typst
wasm

Add some ARM SIMD instructions in disassembler.

Need the bug URL (OOPS!).

Reviewed by Justin Michaud.

This patch enhances the ARM64 disassembler to correctly handle and display
additional SIMD instructions, particularly those involving different vector
element sizes (.B, .H, .S, .D). This improvement allows for more accurate
representation of ARM SIMD instructions in the disassembled output.

* Source/JavaScriptCore/disassembler/ARM64/A64DOpcode.cpp:
(JSC::ARM64Disassembler::A64DOpcodeVectorDataProcessingLogical1Source::opName):
(JSC::ARM64Disassembler::A64DOpcodeVectorDataProcessingLogical2Source::format):
(JSC::ARM64Disassembler::A64DOpcodeVectorDataProcessingLogical2Source::opName):
* Source/JavaScriptCore/disassembler/ARM64/A64DOpcode.h:
(JSC::ARM64Disassembler::A64DOpcode::appendSIMDLaneIndexAndType):
(JSC::ARM64Disassembler::A64DOpcode::appendSIMDLaneType):

JFugue

$ elan toolchain link lean4 build/stage1

$ elan toolchain link lean4-stage0 build/stage0

$ elan show
installed toolchains
--------------------

stable (default)
lean4
lean4-stage0
leanprover/lean4:stable

active toolchain
----------------

lean4 (overridden by '~/.../lean4/lean-toolchain')
Lean (version 4.6.0, commit 73b87f255824, Release)

$ lake --version
Lake version 5.0.0-src (Lean version 4.6.0, commit 73b87f2558245e3e867d95e1948f4fdeca2ffbf4)

$ lean --version
Lean (version 4.6.0, commit 73b87f255824, Release)

curl https://raw.githubusercontent.com/leanprover/elan/master/elan-init.sh -sSf | sh

https://gitlab.kitware.com/cmake/cmake

TheBloke的模型：
TheBloke是Hugging Face上非常活跃的贡献者，提供了许多GGML和GGUF格式的模型。
例如：
Stable Diffusion 1.5 GGUF：
https://huggingface.co/TheBloke/stable-diffusion-v1-5-gguf
Stable Diffusion XL GGUF：
https://huggingface.co/TheBloke/stable-diffusion-xl-base-1.0-gguf
Kohya的SD模型：
https://huggingface.co/kohya-ss/sd-models-GGUF
DALL-E 3 GGUF（虽然不是Stable Diffusion，但也是类似的图像生成模型）：
https://huggingface.co/luminous-beings/dall-e-3-gguf

官方Stable Diffusion模型：
SD 1.4, 1.5
SD 2.0, 2.1
SD-XL 0.9, 1.0
SD-Turbo
Stable Video Diffusion (SVD):
这是Stability AI在2023年推出的视频生成模型。SVD基于Stable Diffusion，但扩展到了视频领域。它包括：
SVD
SVD-XT（扩展版本，支持更长的视频）
著名的微调/自定义模型：
Midjourney（虽然不是直接基于SD，但常与之比较）
Anything V3/V4/V5（动漫风格）
Realistic Vision
Dreamshaper
Deliberate
ChilloutMix（真人风格）
Counterfeit（动漫风格）
AbyssOrangeMix（混合风格）
Waifu Diffusion（动漫风格）
特定领域模型：
ControlNet（允许更精确的图像控制）
InstructPix2Pix（图像编辑）
Stable Diffusion Inpainting（图像修复）
DALL-E 2（虽然不是SD，但是类似的文本到图像模型）
多模态模型：
LLaVA（Large Language and Vision Assistant）
CLIP（Contrastive Language-Image Pre-Training）
优化版本：
SDXL-Turbo（快速推理）
SD 1.5 ONNX（针对不同硬件优化）

safetensors from huggiceface


# 2024-9-14 0 | 0

tannal@desktop:~/tannalwork/projects/gecko$ MOZCONFIG=mozconfig.jsshell ./mach jstests
[38311|    0|    0| 5701]  84% ===============================>       |  39.1s
## test262/prs/4213/built-ins/String/prototype/matchAll/regexp-prototype-matchAll-v-flag.js: rc = 3, run time = 33.087342
uncaught exception: out of memory
REGRESSION - test262/prs/4213/built-ins/String/prototype/matchAll/regexp-prototype-matchAll-v-flag.js
[45809|    1|    0| 6273] 100% ======================================>|  46.9s
REGRESSIONSp
    test262/prs/4213/built-ins/String/prototype/matchAll/regexp-prototype-matchAll-v-flag.js
FAIL

https://zed.dev/jobs/ai-and-systems

https://github.com/cifkao/html-midi-player

./mach vendor rust

git checkout branches/default/tip

git pull origin branches/default/tip --rebase

dom/script/ScriptLoadContext.h

# 2024-9-13 0 | 0

ggml-mnist gpt2

whisper.cpp
llama.cpp
stable-diffusion.cpp
clip.cpp
bark.cpp

lora

infer

git cl upload


# 2024-9-12 0 | 0



# 2024-9-11 0 | 0


# 2024-9-10 0 | 0

There are no unknown simd 1 source

Bug 1917329 - Remove layers.child-process-shutdown pref. r?gregp

tannal@desktop:~/tannalwork/projects/node-new$ hyperfine "./out/Release/node test/fixtures/snapshot/typescript.js" --warmup 5
Benchmark 1: ./out/Release/node test/fixtures/snapshot/typescript.js
  Time (mean ± σ):     184.9 ms ±   1.3 ms    [User: 171.0 ms, System: 27.2 ms]
  Range (min … max):   183.1 ms … 188.7 ms    16 runs

tannal@desktop:~/tannalwork/projects/node-new$ hyperfine "./out/Release/node test/fixtures/snapshot/typescript.js" --warmup 5
Benchmark 1: ./out/Release/node test/fixtures/snapshot/typescript.js
  Time (mean ± σ):     184.8 ms ±   1.6 ms    [User: 173.1 ms, System: 25.1 ms]
  Range (min … max):   182.9 ms … 188.8 ms    16 runs

tannal@desktop:~/tannalwork/projects/node-new$ hyperfine "./out/Release/node test/fixtures/snapshot/typescript.js" --warmup 5
Benchmark 1: ./out/Release/node test/fixtures/snapshot/typescript.js
  Time (mean ± σ):     184.6 ms ±   2.0 ms    [User: 170.4 ms, System: 27.6 ms]
  Range (min … max):   182.4 ms … 188.9 ms    16 runs



tannal@desktop:~/tannalwork/projects/node-new$ hyperfine "./out/Release/node test/fixtures/snapshot/typescript.js" --warmup 5
Benchmark 1: ./out/Release/node test/fixtures/snapshot/typescript.js
  Time (mean ± σ):     184.4 ms ±   2.1 ms    [User: 170.3 ms, System: 27.8 ms]
  Range (min … max):   182.2 ms … 189.1 ms    16 runs

tannal@desktop:~/tannalwork/projects/node-new$ hyperfine "./out/Release/node test/fixtures/snapshot/typescript.js" --warmup 5
Benchmark 1: ./out/Release/node test/fixtures/snapshot/typescript.js
  Time (mean ± σ):     183.3 ms ±   1.2 ms    [User: 168.8 ms, System: 28.4 ms]
  Range (min … max):   181.6 ms … 185.1 ms    16 runs

tannal@desktop:~/tannalwork/projects/node-new$ hyperfine "./out/Release/node test/fixtures/snapshot/typescript.js" --warmup 5
Benchmark 1: ./out/Release/node test/fixtures/snapshot/typescript.js
  Time (mean ± σ):     183.7 ms ±   2.3 ms    [User: 171.4 ms, System: 26.1 ms]
  Range (min … max):   181.0 ms … 189.1 ms    15 runs
conda create --name tm-zed

hyperfine

export PATH=/datapool/home/ph_teacher2/anaconda3/envs/tm-zed/bin/:$PATH

git-webkit setup

. "$HOME/.cargo/env"

export PATH=/home/tannal/.local/bin:$PATH
export PATH="/usr/lib/ccache:$PATH"

export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion

export https_proxy=http://192.168.43.1:7890
export http_proxy=http://192.168.43.1:7890

#export PATH=/home/tannal/tannalwork/projects/depot_tools:$PATH

if [ -f ~/tannalwork/.bash_aliases ]; then
    source ~/tannalwork/.bash_aliases
fi

conda create --name tm-zed --clone /datapool/home/ph_teacher2/ls_experiment/images/pytorch_2.3.0-cuda11.8-cudnn8-devel/opt/conda/envs/zls_venv

conda install -c conda-forge rust git ldd glibc

mold

conda install conda-forge/label/broken::gcc_impl_linux-64 conda-forge/label/broken::gxx_impl_linux-64

cargo install --git https://github.com/BurntSushi/ripgrep.git


# 2024-9-9 0 | 0

export WEBKIT_TEST_CHILD_PROCESSES=8
export QEMU_LD_PREFIX=/home/tannal/tannalwork/projects/buildroot/output/host/aarch64-buildroot-linux-gnu/sysroot
export WEBKIT_OUTPUTDIR=WebKitBuild/JSCOnly/Debug/
export WEBKIT_OUTPUTDIR=WebKitBuild/JSCOnly/Release/
p
Tools/Scripts/run-javascriptcore-tests --debug --artifact-exec-wrapper "qemu-aarch64" --architecture arm64 --jsc-stress | tee /tmp/JSC_log.txt

Tools/Scripts/run-jsc-stress-tests   -j $WEBKIT_OUTPUTDIR/bin/jsc   JSTests/wasm.yaml   --filter=simd-kitchen-sink.js  --artifact-exec-wrapper "qemu-aarch64"   --arch arm64 | tee /tmp/JSC_log.txt

Tools/Scripts/run-jsc-stress-tests  --env-vars "useWasmSIMD=1 dumpDisassembly=1 useWasmIPInt=0 useWasmLLInt=1 useWebAssembly=1 useJIT=0"   -j $WEBKIT_OUTPUTDIR/bin/jsc   JSTests/wasm.yaml   --filter=simd_f64x2_cmp.wast.js  --artifact-exec-wrapper "qemu-aarch64"   --verbose   --report-execution-time --shell-runner --arch arm64 2>&1 | tee /tmp/JSC_log.txt

0x6f00e401

01 e4 00 6f

2>&1 | ts -s "%.S: " | tee /tmp/JSC_log.txt

# 2024-9-8 0 | 0


Tools/Scripts/run-jsc-stress-tests  --env-vars "useWasmSIMD=1 dumpDisassembly=1 useWasmIPInt=0 useWasmLLInt=1 useWebAssembly=1 useJIT=0"   -j $WEBKIT_OUTPUTDIR/bin/jsc   JSTests/wasm.yaml   --filter=simd-kitchen-sink.js   --artifact-exec-wrapper "qemu-aarch64"   --verbose   --report-execution-time --shell-runner --arch arm64 2>&1 | tee /tmp/JSC_log.txt

Tools/Scripts/run-jsc-stress-tests \
  --env-vars "useWasmSIMD=1 dumpDisassembly=1 useWasmIPInt=0 useWasmLLInt=1 useWebAssembly=1 useJIT=0" \
  -j $WEBKIT_OUTPUTDIR/bin/jsc \
  JSTests/wasm.yaml \
  --filter=simple-inline-exception-inlinee-catch.js \
  --artifact-exec-wrapper "qemu-aarch64" \
  --verbose \
  --report-execution-time

Tools/Scripts/run-jsc-stress-tests   --env-vars "dumpDisassembly=1"   -j $WEBKIT_OUTPUTDIR/bin/jsc   JSTests/wasm.yaml   --filter=simd-kitchen-sink.js   --artifact-exec-wrapper "qemu-aarch64"   --verbose

export WEBKIT_TEST_CHILD_PROCESSES=8
export QEMU_LD_PREFIX=/home/tannal/tannalwork/projects/buildroot/output/host/aarch64-buildroot-linux-gnu/sysroot
export WEBKIT_OUTPUTDIR=WebKitBuild/JSCOnly/Debug/

Tools/Scripts/run-jsc-stress-tests \
  --env-vars "" \
  -j $WEBKIT_OUTPUTDIR/bin/jsc \
  JSTests/wasm.yaml \
  --filter=stress/simd* \
  --artifact-exec-wrapper "qemu-aarch64" \
  --verbose

对于SIMD指令集，除了FMOV，还需要实现的指令可能包括：

算术运算：FADD, FSUB, FMUL, FDIV, FMIN, FMAX
比较运算：FCMP, FCMPE
转换指令：FCVT (在不同精度的浮点数之间转换)
向量运算：FADDV, FMAXV, FMINV
其他常见SIMD指令：AND, ORR, EOR, NOT, ADD, SUB, MUL, etc.

gdb -ex "target remote :6666"
gdb -ex "target remote 192.168.43.95:1234"

如何让系统的其他部分aware到我新增的代码，

看了这段代码，你第一时间想到的是什么？
作为一个有经验的开发者，你会推测系统的其他部分是如何运作的？
列出所有需要实现的SIMD指令，FMOV ，给出测试示例？
那么，你如何实现fmov向量指令集的反汇编过程？

export https_proxy=http://192.168.43.1:7890

https://github.com/RustPython/RustPython

conda create --name tm-pytorch-cuda --clone /datapool/home/ph_teacher2/ls_experiment/images/pytorch_2.3.0-cuda11.8-cudnn8-devel/opt/conda/envs/zls_venv

# 2024-9-7 0 | 0

pip install torch==2.4.0+cu118 torchaudio==2.4.0+cu118 torchvision==0.19.0+cu118

tar -cvz -f processed_musicgen_dataset.tar.gz ./processed_musicgen_dataset

scp -p 2222 ph_teacher2@192.168.43.1:/datapool/home/ph_teacher2/tannalwork/projects/hyai/


https://gwern.net/gpt-2-music#the-session
https://arxiv.org/pdf/2402.16153

git clone https://github.com/riscv/riscv-gnu-toolchain.git
cd riscv-gnu-toolchain
git submodule update --init --recursive
export RISCV=/opt/riscv
./configure --prefix="${RISCV}" --enable-multilib
make linux


./bootstrap.sh --prefix=/opt/boost/
sudo apt install libboost1.74-all-dev


# 2024-9-6 0 | 0

conda uninstall -c conda-forge nccl
conda install -c conda-forge nccl=2.15.5.1

https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-15-5.html#rel_2-15-5

nvcc --version

https://anaconda.org/conda-forge/nccl/2.9.9.1/download/linux-64/nccl-2.9.9.1-hdc17891_0.tar.bz2

conda uninstall nvidia/label/cuda-11.8.0::cuda-nvcc
conda install nvidia/label/cuda-11.7.0::cuda-nvcc

ls /datapool/home/ph_teacher2/anaconda3/envs/tm-pytorch-cuda/include/
ls /datapool/home/ph_teacher2/anaconda3/envs/tm-pytorch-cuda/lib/

export CC="/datapool/home/ph_teacher2/anaconda3/envs/tm_cuda11/bin/gcc"
export CXX="/datapool/home/ph_teacher2/anaconda3/envs/tm_cuda11/bin/g++"

conda install nvidia/label/cuda-11.8.0::cuda-nvcc

export PATH=/datapool/home/ph_teacher2/anaconda3/envs/tm_cuda11/bin/:$PATH


export LD_LIBRARY_PATH=/datapool/home/ph_teacher2/anaconda3/envs/tm-pytorch-cuda/lib/:$LD_LIBRARY_PATH


mpirun -np 2 ./train_gpt2cu

https://www.nowcoder.com/users/569569024

https://blog.csdn.net/Cyril_KI

conda activate tm-pytorch-cuda

export LD_LIBRARY_PATH=/usr/local/lib/x86_64-linux-gnu/:$LD_LIBRARY_PATH

export QT_QPA_PLATFORM=wayland


sudo apt-get update
sudo apt-get install libqrcodegencpp1 libqt6core6 libqt6dbus6 libqt6gui6 libqt6network6 libqt6svg6 libqt6widgets6 libqt6xml6 libvpl2

sudo apt autoremove
sudo apt clean

sudo dpkg --remove-architecture i386

curl -v https://update.code.visualstudio.com

pip install -r requirements/pt2.txt
conda activate tm-pytorch-cuda

conda create --name tm-pytorch-cuda --clone /datapool/home/ph_teacher2/ls_experiment/images/pytorch_2.3.0-cuda11.8-cudnn8-devel/opt/conda/envs/zls_venv

localhost;127.*;10.*;172.16.*;172.17.*;172.18.*;172.19.*;172.20.*;172.21.*;172.22.*;172.23.*;172.24.*;172.25.*;172.26.*;172.27.*;172.28.*;172.29.*;172.30.*;172.31.*;192.168.*;tanmeng.org;*.tanmeng.org;124.223.112.154;*.nenu.edu.cn

stable video diffusion
https://github.com/leejet/stable-diffusion.cpp/issues/12

ssh-keygen -f "/home/tannal/.ssh/known_hosts" -R "[192.168.43.1]:2222"

./dropbear -r dropbear_rsa_host_key -F -E -p 2222

# 2024-9-5 0 | 0


conda install anaconda::sqlite

ln -sfn /usr/bin/mold /usr/bin/ld

export CC="/opt/llvm/bin/clang"
export CXX="/opt/llvm/bin/clang++"


0.73%
0.63%
0.58%
0.53%
0.79%
0.63%


cargo install --git https://github.com/sharkdp/hyperfine.git

CompileCacheHandler::ReadCacheFile



# 2024-9-4 0 | 0

conda install -c conda-forge libxkbcommon libxcb

GS24_2024103289

./build/src/mnist-train mnist-fc mnist-fc-f32.gguf data/train-images-idx3-ubyte data/train-labels-idx1-ubyte
./build/src/mnist-train mnist-cnn mnist-cnn-f32.gguf data/train-images-idx3-ubyte data/train-labels-idx1-ubyte

预训练数据清洗的0734-8551650

比这些还前沿的图文模型，这些成果的后续优化
有哪些学术研究，商业产品，开源项目，著名成果

conda install -c conda-forge freetype libxcb xorg-libxkbcommon
export OPENSSL_DIR=$CONDA_PREFIX
export PKG_CONFIG_PATH=$CONDA_PREFIX/lib/pkgconfig:$PKG_CONFIG_PATH

conda install conda-forge::lld

export CC="/datapool/home/ph_teacher2/anaconda3/envs/tm_cuda11/bin/clang"
export CXX="/datapool/home/ph_teacher2/anaconda3/envs/tm_cuda11/bin/clang-cpp"

shuyuguo google v8 team
Waldo
https://github.com/jorendorff?tab=repositories

# 2024-9-3 0 | 0

cargo install --git https://github.com/zed-industries/zed --locked zed

conda install conda-forge::rust

https://asgtuat.github.io/member.html

WINEPREFIX=~/.wine64 /opt/wine/bin/wine

pip install torch torchaudio jukebox -i https://pypi.tuna.tsinghua.edu.cn/simple

RUSTFLAGS="-C target-feature=-crt-static" cargo install --path crates/zed
cargo install --path crates/cli/ --bin zed-cli
cargo uninstall cli

https://open-ui.org/components/combobox.explainer/

rr record chromium
Replay the recording:

Copy
rr replay
When it stops at the crash point, you can use gdb commands to inspect the state. For example:

Copy
(rr) bt full
(rr) info registers
(rr) x/32x $rsp
You can also use rr-specific commands like:

Copy
(rr) when
(rr) watch -l variable_name
To navigate through the execution:

Copy
(rr) continue
(rr) next
(rr) step
(rr) finish
To reverse-execute:

Copy
(rr) reverse-continue
(rr) reverse-next
(rr) reverse-step

Spidermonkey
JavascriptCore
V8
boa
quickjs
libjs


ljharb (Jordan Harband): A prominent member of TC39 (the committee responsible for ECMAScript standardization). He's very active in JavaScript standards development and ecosystem maintenance.
syg (Shu-yu Guo): Another notable TC39 member, often involved in language specification work.
bakkot (Kevin Gibbons): A TC39 delegate known for his work on ECMAScript specifications and proposals.
michaelficarra (Michael Ficarra): A TC39 member who frequently contributes to JavaScript language design and specification.
gibson042 (Richard Gibson): A TC39 delegate involved in reviewing and providing feedback on ECMAScript proposals.
rkirsling (Ross Kirsling): Appears to be involved with WebKit, as they mentioned implementing a feature in JSC (JavaScriptCore, WebKit's JavaScript engine).
linusg (Linus Groh): Mentioned implementing the Promise.try() feature in multiple JavaScript engines (Keisel, Boa, and LibJS), suggesting they're active in JavaScript engine development.

# 2024-9-2 0 | 0

https://phabricator.services.mozilla.com/D218494

https://bugzilla.mozilla.org/show_bug.cgi?id=1905364

Tools/Scripts/run-jsc --jsc-only --usePromiseTryMethod=1 test.js

CGO_ENABLED=1 go build -tags extended

export CC="/datapool/home/ph_teacher2/anaconda3/envs/tm_cuda11/bin/gcc"
export CXX="/datapool/home/ph_teacher2/anaconda3/envs/tm_cuda11/bin/g++"
cmake -B build -G Ninja -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Release' -DGGML_CUDA=ON

cargo install --path crates/typst-cli/
cargo install --path crates/


revokeObjectURL: 234.338ms
Operations per second: 4267337

revokeObjectURL: 232.052ms
Operations per second: 4309385

revokeObjectURL: 231.606ms
Operations per second: 4317682

revokeObjectURL: 234.309ms
Operations per second: 4267869



revokeObjectURL: 147.683ms
Operations per second: 6771268

revokeObjectURL: 233.320ms
Operations per second: 4285953

revokeObjectURL: 148.093ms
Operations per second: 6752493

revokeObjectURL: 145.851ms
Operations per second: 6856293

revokeObjectURL: 146.318ms
Operations per second: 6834450

revokeObjectURL: 147.066ms
Operations per second: 6799684

revokeObjectURL: 148.605ms
Operations per second: 6729260

➜   |tm_cuda11|llm.c git:(master ?:1) ✗ export https_proxy=http://10.68.162.201:8890
➜   |tm_cuda11|llm.c git:(master ?:1) ✗ export http_proxy=http://10.68.162.201:8890

# 2024-9-1 0 | 0

wget https://github.com/MetaCubeX/mihomo/releases/download/v1.18.7/mihomo-linux-amd64-v1.18.7.gz

safetensors

unset CUDNN_FRONTEND_PATH

https://github.com/ztachip/ztachip

conda install -c conda-forge cudnn

sudo apt update
sudo apt install build-essential cmake extra-cmake-modules pkg-config libkf5archive-dev libkf5bookmarks-dev libkf5coreaddons-dev libkf5config-dev libkf5configwidgets-dev libkf5dbusaddons-dev libkf5kio-dev libkf5widgetsaddons-dev libkf5newstuff-dev libkf5xmlgui-dev libkf5declarative-dev libkf5networkmanagerqt-dev libkf5filemetadata-dev libkf5purpose-dev kio kinit qtbase5-dev qtdeclarative5-dev qtquickcontrols2-5-dev qtmultimedia5-dev qtwebengine5-dev qml-module-qtquick-controls qml-module-org-kde-newstuff libqt5svg5-dev breeze-icon-theme oxygen-icon-theme libv4l-dev libavcodec-dev libavdevice-dev libavformat-dev libavutil-dev libswscale-dev libdvdread-dev libebml-dev libmatroska-dev liblist-moreutils-perl libjsoncpp-dev librttr-dev

pip install cuda-toolkit=11.8 -i https://pypi.tuna.tsinghua.edu.cn/simple


nvtop

➜   |tm_cuda11|whisper.cpp git:(master U:2 ?:1) ✗ ./build/bin/main -m models/ggml-large-v3.bin -f ../youtube-videos/output.wav -l ja
whisper_init_from_file_with_params_no_state: loading model from 'models/ggml-large-v3.bin'
whisper_init_with_params_no_state: use gpu    = 1
whisper_init_with_params_no_state: flash attn = 0
whisper_init_with_params_no_state: gpu_device = 0
whisper_init_with_params_no_state: dtw        = 0
whisper_model_load: loading model
whisper_model_load: n_vocab       = 51866
whisper_model_load: n_audio_ctx   = 1500
whisper_model_load: n_audio_state = 1280
whisper_model_load: n_audio_head  = 20
whisper_model_load: n_audio_layer = 32
whisper_model_load: n_text_ctx    = 448
whisper_model_load: n_text_state  = 1280
whisper_model_load: n_text_head   = 20
whisper_model_load: n_text_layer  = 32
whisper_model_load: n_mels        = 128
whisper_model_load: ftype         = 1
whisper_model_load: qntvr         = 0
whisper_model_load: type          = 5 (large v3)
whisper_model_load: adding 1609 extra tokens
whisper_model_load: n_langs       = 100
ggml_cuda_init: GGML_CUDA_FORCE_MMQ:    no
ggml_cuda_init: GGML_CUDA_FORCE_CUBLAS: no
ggml_cuda_init: found 1 CUDA devices:
  Device 0: NVIDIA A800 80GB PCIe, compute capability 8.0, VMM: yes
whisper_model_load:    CUDA0 total size =  3094.36 MB
whisper_model_load: model size    = 3094.36 MB
whisper_backend_init_gpu: using CUDA backend
whisper_init_state: kv self size  =  251.66 MB
whisper_init_state: kv cross size =  251.66 MB
whisper_init_state: kv pad  size  =    7.86 MB
whisper_init_state: compute buffer (conv)   =   36.13 MB
whisper_init_state: compute buffer (encode) =  926.53 MB
whisper_init_state: compute buffer (cross)  =    9.25 MB
whisper_init_state: compute buffer (decode) =  215.82 MB

system_info: n_threads = 4 / 64 | AVX = 1 | AVX2 = 1 | AVX512 = 1 | FMA = 1 | NEON = 0 | ARM_FMA = 0 | METAL = 0 | F16C = 1 | FP16_VA = 0 | WASM_SIMD = 0 | BLAS = 1 | SSE3 = 1 | SSSE3 = 1 | VSX = 0 | CUDA = 1 | COREML = 0 | OPENVINO = 0 | CANN = 0

main: processing '../youtube-videos/output.wav' (15428453 samples, 964.3 sec), 4 threads, 1 processors, 5 beams + best of 5, lang = ja, task = transcribe, timestamps = 1 ...


[00:00:00.300 --> 00:00:10.960]  最近日本で震度7.1の地震があり、政府からは今後さらに大きな地震が来る可能性があるというふうに警告されていますが、この警告についてご存知ですか?
[00:00:10.960 --> 00:00:13.140]  はい、知っています。
[00:00:13.140 --> 00:00:18.100]  そうですね、よくニュースとかでもやっているので知っています。
[00:00:18.100 --> 00:00:21.140]  私もよく聞いたことあります。
[00:00:21.140 --> 00:00:28.460]  日本の住む者として地震についてどのように感じていますか?心配されていますか?それともあまり気にしていないですか?
[00:00:29.140 --> 00:00:37.720]  心配はしていますけど、やっぱり日本に住んでいる以上は避けられないことかなとは思っているような感じです。
[00:00:37.720 --> 00:00:46.840]  多少気にしています。ただ気にしてもしょうがないようなことが多すぎるので、あまり考えないようにしています。
[00:00:46.840 --> 00:00:48.400]  心配しています。
[00:00:48.400 --> 00:00:56.980]  今子どもに関わる職業に就いているので、東日本大震災とかを知らない子どもたちが多いんですね。
[00:00:58.280 --> 00:01:13.280]  経験したことのない子どもたちが増えてきたからこそ、その子たちに伝えることだったり災害の危険性を伝えることが私は重要かなと思っているので、そこについて子どもたちを守るにはどうすればいいかなという心配事はあります。
[00:01:13.280 --> 00:01:16.420]  最後に地震を経験したのはいつですか?
[00:01:16.420 --> 00:01:22.260]  去年ぐらいの震度4ぐらいがちょっと大きめだった気がするので。
[00:01:22.260 --> 00:01:28.260]  小さなものだったらつい先週とかもあったんです。
[00:01:28.260 --> 00:01:40.260]  一番大きい記憶でいうと、幼稚園時の時に関東大震災、東日本大震災ですね。
[00:01:40.260 --> 00:01:56.480]  多分日本に住んでいる人っていうのは地震に結構慣れている人が多いと思うので、みんなそんなパニックにならずに、一人でいる時も集団でいる時も、
[00:01:56.480 --> 00:01:56.760]  こう、
[00:01:56.760 --> 00:02:05.420]  安全を確保する方法っていうのを、ちゃんと手段を選んでやってるかなって思います。
[00:02:05.420 --> 00:02:17.700]  そしたら、以前の大きな地震、例えば東日本大震災とかになると、前と後に何か変化はありましたか?
[00:02:17.700 --> 00:02:22.420]  はい、そういう大きな地震の時にはやっぱり気持ちの変化というのはあったと思います。
[00:02:22.420 --> 00:02:24.820]  具体的なところで言うと、
[00:02:24.820 --> 00:02:29.720]  やっぱり大きな災害が来た時の心構えというのはちゃんとしておいた方がいいねってあったりとか、
[00:02:29.720 --> 00:02:35.140]  あとは準備ですね、災害に備えるためのグッズみたいなのもたくさんあると思うんですけれども、
[00:02:35.140 --> 00:02:37.600]  そういったものを準備したような記憶があります。
[00:02:37.600 --> 00:02:44.280]  まあそうですね、正直東日本大震災の時は何も準備をしていなかった。
[00:02:44.280 --> 00:02:51.720]  当時自分も小学2年だったんで、何も対策とかどうすればいいかとかわからなかった。
[00:02:51.720 --> 00:02:54.500]  のに対して今はやっぱりそういうのを、
[00:02:54.500 --> 00:02:56.880]  それを踏まえているのこともあるので、
[00:02:56.880 --> 00:03:02.080]  まあ対策とか何をしたらいいかとかそういうのはもう覚えてきてるようになってますね。
[00:03:02.080 --> 00:03:12.520]  まあ小さい頃に比べてやっぱりこのインターネットでの情報の流通がやっぱ主流になって得られるものが増えたんで、
[00:03:12.520 --> 00:03:14.520]  ハザードマップ見たりとか、
[00:03:14.520 --> 00:03:21.580]  旅行先の避難所とかの経路確認だけはちゃんとしてます。
[00:03:21.580 --> 00:03:24.320]  普段ですとどういうふうにやはり地震が起こるんですか?
[00:03:24.320 --> 00:03:26.060]  地震が起きたときに反応されてるんですか?
[00:03:26.060 --> 00:03:35.680]  普段は頭を隠すとかしゃがむとか、安全な場所に移動するぐらいの感じですね。
[00:03:35.680 --> 00:03:42.580]  まあ割とでかかったら机の下隠れてニュース確認するみたいな感じです。
[00:03:42.580 --> 00:03:52.400]  まず家とかで起こってしまったら、まずは家から出て建物のないところに移動するっていうのが、
[00:03:52.400 --> 00:03:53.980]  やっぱり地震で。
[00:03:54.140 --> 00:03:59.160]  建物とか倒壊してしまうっていう危険性があるんで、それが一番なのかなとは思ってます。
[00:03:59.160 --> 00:04:05.160]  またこれらの情報はどこで学ぶことができますか?
[00:04:05.160 --> 00:04:09.040]  日本人であれば基本的な対策は誰でも知っているのでしょうか?
[00:04:09.040 --> 00:04:15.940]  そうですね。日本人だったら小学校の時からそういったのが授業であるっていうのもありますし、
[00:04:15.940 --> 00:04:23.880]  あと防災訓練とかも定期的には実施されるので、割とみんなそのあたりは知識としてあるんじゃないかなとは。
[00:04:23.960 --> 00:04:35.120]  大体は子供の頃から教わって知ってるんですけども、あんまりまともに行動できたことがないですね、今のところ。
[00:04:35.120 --> 00:04:48.280]  というのは予測不可能なことなので、いつも私そうなんですけども、準備がよくできたときはその準備通りに行かないことが多いんです。
[00:04:48.280 --> 00:04:53.780]  例えばマンションに住んでるとしたら、高層階と低層階。
[00:04:53.780 --> 00:04:56.720]  低層階のどちらがより安全だと思いますか?
[00:04:56.720 --> 00:05:04.260]  上の方の揺れはかなり大きいと聞くんで、揺れが大きい分やはり物が落ちてくる可能性っていうんですかね。
[00:05:04.260 --> 00:05:11.580]  そういったのを考えたときに室内でいる場合はやはり揺れの小さな室内の方、低層階の方が安全なのかなと。
[00:05:11.580 --> 00:05:21.880]  高層階です。低層階潰れますからね。今までニュースで報道で見てると阪神大震災とか東日本大震災でも下の方から潰れていくから。
[00:05:21.880 --> 00:05:23.600]  それはやっぱり…
[00:05:23.600 --> 00:05:32.600]  高層階がいいです。ただ高層階の怖いところはあんまり高層だと。下までエレベーターが止まったときに逃げ切れなくなる可能性がある。
[00:05:32.600 --> 00:05:40.980]  それはやっぱり高層に住む人は考えておいたほうがいいですね。階段が使えるかどうかとか。まさか飛び降りるわけにいかないですからね。
[00:05:40.980 --> 00:05:48.080]  では地震が起きたとき外にいた方がいいですか?または中にいた方が安全ですか?
[00:05:53.420 --> 00:06:04.480]  上から落ちてくるものもないですし、危険なものは外にあんまりないかなっていう感じなんで、外に逃げたほうがいいかなっていう感じですね。
[00:06:04.480 --> 00:06:07.500]  外で思ってます。
[00:06:07.500 --> 00:06:08.180]  なんでですか?
[00:06:08.180 --> 00:06:23.240]  やっぱり逃げ道がたくさんあるかなって思ってて、そこでやっぱり物が倒れてきたりして避難経路が確保されないことが危険かなって感じてるので、逃げ道が選択肢がいろいろあるほうがいいかなと思うので外です。
[00:06:23.240 --> 00:06:27.420]  中ですかね。正直なところ。
[00:06:27.420 --> 00:06:28.440]  それはなぜですか?
[00:06:28.440 --> 00:06:39.740]  津波が怖いので、やっぱり少しでも中に隠れて、次の指示をどう行動すればいいかとか、そういうのを待つか考えるしかないかなと思いまして。
[00:06:39.740 --> 00:06:45.800]  それから日本の地震に強い建物はどのように建てられているかご存知ですか?
[00:06:45.800 --> 00:06:53.060]  昭和60年というか1980年代ぐらいの頃から建物が建てられていたんです。
[00:06:53.060 --> 00:07:04.780]  建物の構造設計の義務化が改正されて、いわゆるそれ以前の建物よりそれ以後の建物のほうがはるかにいい補強工事がなされているとは聞いてます。
[00:07:04.780 --> 00:07:21.620]  私が知っているので言うと、例えば面芯構造というので、基礎部分に振動を緩和するゴムみたいなのを入れたりしていて、地震が起こってもそのゴムによってちょっと振動が柔らぐみたいなのはありますね。
[00:07:22.880 --> 00:07:32.120]  そうすると実際に巨大地震の場合に、その対芯構造ですかね、これ役に立つんでしょうか?
[00:07:32.120 --> 00:07:52.660]  は立つんですが、その建物にその後も住めるかどうかという保証はないので、一時的にというか即座に人が死ぬことは防げると思うんですけれども、そこから先、例えば半年後にその家で暮らせるかっていったら、
[00:07:52.700 --> 00:07:54.360]  そこの保証はないかなというふうに思います。
[00:07:54.360 --> 00:08:01.700]  やっぱり過去の大きな地震のニュース映像とかを見ても、
[00:08:01.700 --> 00:08:12.180]  昔ながらの対芯構造になっていない建物っていうのは崩れているものが多くて、
[00:08:12.180 --> 00:08:21.840]  対芯構造の建物っていうのはちょっと崩れたりとかしても、形は保たれているとか、
[00:08:22.520 --> 00:08:33.180]  室内は安全なまま保たれているっていうことがあると思うので、それは対芯構造が役に立っているなと思います。
[00:08:33.180 --> 00:08:37.880]  何か災害が起きるとき、どのようなアナウンスや警告はありますか?
[00:08:37.880 --> 00:08:49.900]  自分の身を伏せることであったり、避難を誘導するアナウンスっていうのは、なんとなく頭に入っています。
[00:08:49.900 --> 00:08:52.160]  どこで?
[00:08:52.340 --> 00:08:58.400]  その場所、例えば何県、何々市で起こるみたいなのをちゃんとそれは見て、
[00:08:58.400 --> 00:09:03.940]  近ければ近いほどそれやっぱり対策が必要になるので、その辺は見るようにはしています。
[00:09:03.940 --> 00:09:08.440]  これはそのメッセージがあなたはどのように受けておりますか?
[00:09:08.440 --> 00:09:13.240]  僕も携帯の通知でしか経験したことないんですけど、
[00:09:13.240 --> 00:09:21.200]  サイレン鳴ったらちゃんと外を見て動くべきかなって。
[00:09:22.160 --> 00:09:26.360]  そんなんしか言ってないんですけど、やっぱり周り見て動くべきだなって。
[00:09:26.360 --> 00:09:34.760]  今みんなスマートフォン持っているから、大体もう何が起こっても必ずスマートフォンで警告が来るから、もうそれしかないですね。
[00:09:34.760 --> 00:09:37.780]  みんなのサバイバルツールはそのスマートフォンですね。
[00:09:37.780 --> 00:09:45.860]  それとあとは外に向かって自治体からアナウンスしたりとか、そういうことになるんじゃないでしょうかね。
[00:09:45.860 --> 00:09:50.520]  強い地震が来る恐れがありますという注意が書かれていて、
[00:09:50.520 --> 00:09:51.980]  その後の
[00:09:51.980 --> 00:10:05.660]  情報の部分だと震源地とその地震でどの場所が震度なんだったかっていうことが書かれていて、
[00:10:05.660 --> 00:10:12.260]  あとはこの地震で津波の危険があるのかないのかっていうことが書かれていますね。
[00:10:12.260 --> 00:10:18.840]  多くの専門家が日本に巨大地震が来る可能性があると言っています。
[00:10:18.840 --> 00:10:21.800]  もしその巨大地震が自分の住んでいる地域に来ると、
[00:10:21.800 --> 00:10:26.980]  そういう地域を襲うかもしれないとした場合、あなたはどのように感じますか?
[00:10:26.980 --> 00:10:35.360]  すぐには来ないかなっていう感じですけど、ある程度は準備しておかなきゃいけないのかなっていう感じです。
[00:10:35.360 --> 00:10:44.440]  すごい怖いなって思うし、その時のために事前から備えていくことが一番大事だなって思うのと、
[00:10:44.440 --> 00:10:48.960]  何度も何度も言ってるんですけど、やっぱり子どもたちを守ることに私はすごい提出したいので、
[00:10:48.960 --> 00:10:51.620]  その子どもたちを安全に守るために、
[00:10:51.620 --> 00:10:55.200]  親に返すことを最善に努めたいなと思っています。
[00:10:55.200 --> 00:11:03.600]  誰でもある程度のストレスや不安を感じると思いますが、あなたはそれに対してどのように対処していますか?
[00:11:03.600 --> 00:11:13.260]  今ね、日本の中で格差が開いちゃって、毎日の生活の方が皆さん大変で、私も含めてね。
[00:11:13.260 --> 00:11:18.920]  だからどちらかというと災害はその次のテーマと。
[00:11:18.920 --> 00:11:21.440]  もし大きな地震が予想される場合は、
[00:11:21.440 --> 00:11:24.480]  事前に備えることは可能だと思いますか?
[00:11:24.480 --> 00:11:31.380]  分かる範囲の水とか食料備蓄とか、その範囲は可能だと思います。
[00:11:31.380 --> 00:11:35.400]  ただそれ以上の家の補強とかはお金がかかるし、
[00:11:35.400 --> 00:11:38.740]  それから地域で何が起こるかっていうのも分からないから、
[00:11:38.740 --> 00:11:43.800]  そこら辺はあまり備えとして想像はできないんですかね。
[00:11:43.800 --> 00:11:47.640]  また1から10の点数をつけるのであれば、
[00:11:47.640 --> 00:11:51.420]  あなたやご家族は次の巨大地震から生き残る自信を、
[00:11:51.420 --> 00:11:53.420]  どの程度ありますでしょうか。
[00:11:53.420 --> 00:11:57.900]  うーん、まあなんかその規模にもよると思うんですが、
[00:11:57.900 --> 00:12:05.900]  即死しなければ、結構10点満点だと8点ぐらいは生きられるかなというふうに思います。
[00:12:05.900 --> 00:12:07.900]  7くらい?
[00:12:07.900 --> 00:12:09.900]  7、8。
[00:12:09.900 --> 00:12:11.900]  7、8ぐらい。
[00:12:11.900 --> 00:12:13.900]  どうですか?
[00:12:13.900 --> 00:12:15.900]  私は10。
[00:12:15.900 --> 00:12:19.900]  10って思ってれば、生き残れる気がします。
[00:12:19.900 --> 00:12:21.900]  5です。半分。
[00:12:21.900 --> 00:12:23.900]  なぜですか?
[00:12:23.900 --> 00:12:27.900]  えっと、まあ備蓄していくものっていうのはしてるんですけど、
[00:12:27.900 --> 00:12:33.900]  家庭に関しては、補強が施されてない部分がまだ何か所かあるかなっていうのはあります。
[00:12:33.900 --> 00:12:37.900]  けど、家族全員が外にいる場合とかだったら、
[00:12:37.900 --> 00:12:43.900]  連絡取る手段とか、家族がどこにいるかを把握するっていうのは事前に決めてるので、
[00:12:43.900 --> 00:12:47.900]  そういう部分では信頼できるところはあるんですけど、
[00:12:47.900 --> 00:12:49.900]  家具の間が倒れてきちゃったりとかは、ちょっと心配です。
[00:12:49.900 --> 00:12:51.900]  心配な点があるって感じです。
[00:12:51.900 --> 00:12:55.900]  日本人は常に地震の可能性と共存しなければなりませんが、
[00:12:55.900 --> 00:13:01.900]  それが日本人の性格や人格にどのような影響を与えてると思いますか?
[00:13:01.900 --> 00:13:05.900]  えー、それで言うと何も与えてないかなと個人的には思ってますね。
[00:13:05.900 --> 00:13:07.900]  はい。
[00:13:07.900 --> 00:13:09.900]  地震には慣れてるから、
[00:13:09.900 --> 00:13:13.900]  地震に対する体制っていうのはもちろんついてると思うんですけど、
[00:13:13.900 --> 00:13:17.900]  日本人の性格にまで大きな影響を与えるほどではないかなと思っていて、
[00:13:17.900 --> 00:13:21.900]  日本人が地震で落ち着いていられるのも、
[00:13:21.900 --> 00:13:29.900]  他の国民性が影響してるのかなという逆の方ですね、なのかなと思ってます。
[00:13:29.900 --> 00:13:37.900]  地震が多いって共通意識があるんで、災害に対しては強い国とか人々なんじゃないかって思ってます。
[00:13:37.900 --> 00:13:45.900]  もともと昔から日本人は災害をたくさん経験してきて、その度に立ち直って生きてきたわけですよね。
[00:13:45.900 --> 00:13:49.900]  そうするとね、日本人というのはどちらかというと、落ち込むときは落ち込む。
[00:13:49.900 --> 00:13:55.900]  いわゆる、いわゆるネガティブなところをいっぱい持っていて、それが文化を作ってきたしね。
[00:13:55.900 --> 00:13:57.900]  明るいとこばっかりじゃないわけですよ。
[00:13:57.900 --> 00:14:05.900]  ただ不思議なことに、どこかで立ち直って、また再出発を始めるという、そういう性格を持ってますね。
[00:14:05.900 --> 00:14:13.900]  そしてそれは、かつての状態よりもいい状態になって学習してるという、ここがやっぱり強みじゃないかなと思いますね。
[00:14:13.900 --> 00:14:26.900]  それを真剣に考える。明日なんか明日決まるからどうでもいいやじゃなくて、ちゃんと明日の計画を立てるところが、やっぱりいいところじゃないかなと思いますけどね。
[00:14:26.900 --> 00:14:33.900]  若い世代や巨大地震に遭遇したことのない外国人に対して何かアドバイスがありますでしょうか。
[00:14:33.900 --> 00:14:41.900]  本当にやっぱり、軽度の地震でも、それが二次災害であったり、他につながって死の危険性が多い。
[00:14:41.900 --> 00:14:49.900]  他につながって死の危険性が及ぶことって、本当にいろいろ考えられるので、やっぱりどんな時も危険性を持つことと、
[00:14:49.900 --> 00:14:55.900]  あとやっぱり日本でテレビ番組とかあると思うんですけど、一つ一つ確認しておくこと、実態を知る。
[00:14:55.900 --> 00:15:05.900]  今までの経験であったり、過去の歴史であったり、実態を知ることをちょっと一からやってみたら、危険性を感じられるんじゃないかなって私は思ってます。
[00:15:05.900 --> 00:15:09.900]  日本のことがわからないことが多くて、お困りじゃないかなと思います。
[00:15:09.900 --> 00:15:19.900]  日本人側は、もうちょっとその、度胸をつけて、外国人と英語でコンタクト取れるような状況を作んなきゃいけないんで、
[00:15:19.900 --> 00:15:25.900]  その両者の溝を埋めれば、もっともっとうまくいくとは思うんですよね。
[00:15:25.900 --> 00:15:33.900]  今、スマホのデバイスが発達して、翻訳機なんかがよくできてるし、もっと技術もよくなるだろうから、
[00:15:33.900 --> 00:15:43.900]  ただ、もうちょっとよく電車なんかに座ると、外国人の隣に日本人は座らないという状況があるんですけど、
[00:15:43.900 --> 00:15:53.900]  そこら辺はね、なんとかうまく水を埋めていけるような、各人の努力は必要なんじゃないかなと思ってますけど。
[00:15:53.900 --> 00:16:03.900]  今、スマホのデバイスが発達して、翻訳機なんかがよくできるような、各人の努力は必要なんじゃないかなと思ってますけど、


whisper_print_timings:     load time =  4558.91 ms
whisper_print_timings:     fallbacks =   0 p /   2 h
whisper_print_timings:      mel time =   879.74 ms
whisper_print_timings:   sample time = 12292.80 ms / 22851 runs (    0.54 ms per run)
whisper_print_timings:   encode time =  5489.69 ms /    34 runs (  161.46 ms per run)
whisper_print_timings:   decode time =  4305.59 ms /   418 runs (   10.30 ms per run)
whisper_print_timings:   batchd time = 54434.86 ms / 22271 runs (    2.44 ms per run)
whisper_print_timings:   prompt time =   992.41 ms /  7442 runs (    0.13 ms per run)
whisper_print_timings:    total time = 83211.06 ms

export LD_LIBRARY_PATH=/datapool/home/ph_teacher2/anaconda3/envs/tm_cuda11/lib/:/datapool/home/ph_teacher2/anaconda3/envs/tm_cuda11/lib/stubs/:$LD_LIBRARY_PATH

/datapool/home/ph_teacher2/anaconda3/envs/tm_cuda11/lib/

conda install -c conda-forge git

export PATH=/opt/ffmpeg/bin:$PATH

cmake -DUNIX_STRUCTURE=1 -DCMAKE_INSTALL_PREFIX=/opt/obs-studio -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Release'

bash ./models/download-ggml-model.sh large-v3

srun --partition=phys_hq --nodelist=g08 --job-name=tm_test frpc -c frpc.toml
srun --partition=phys_hq --nodelist=g08 --job-name=tm_test --gres=gpu:1 --mem-per-cpu=4000MB -c 10 --pty ./dropbear -r dropbear_rsa_host_key -F -E -p 2222

# 2024-8-31 0 | 0

export CC="/datapool/home/ph_teacher2/anaconda3/envs/tm_cuda11/bin/gcc"
export CXX="/datapool/home/ph_teacher2/anaconda3/envs/tm_cuda11/bin/g++"

curl -L -O https://huggingface.co/runwayml/stable-diffusion-v1-5/resolve/main/v1-5-pruned-emaonly.safetensors
curl -L -O https://huggingface.co/Yntec/stable-diffusion-v1-5/resolve/main/v1-5-pruned-fp16-no-ema.safetensors

/* verilator lint_off UNUSED */

➜  tannalwork scancel 2154977 2154978
➜  tannalwork squeue
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
           2154966   phys_hq  tm_test ph_teach CG    1:06:21      1 g08
           2134279   phys_hq  jupyter ph_teach  R 21-22:06:11      1 g07
           2149256   phys_hq  jupyter ph_teach  R 2-14:32:38      1 g07
           2149262   phys_hq ultralyt ph_teach  R 2-13:54:16      1 g09
           2154721   phys_hq zls_ggam ph_teach  R   22:36:13      1 g08

export PATH=/home/tannal/Downloads/sbt-1.10.1/sbt/bin:$PATH
sbt "runMain accelerator.Elaborate"

srun --partition=phys_hq --nodelist=g08 --job-name=tm_test frpc -c frpc.toml
srun --partition=phys_hq --nodelist=g08 --job-name=tm_test --gres=gpu:1 --mem-per-cpu=4000MB -c 16 --pty ./dropbear -r dropbear_rsa_host_key -F -E -p 2222

cmake -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Release' -DMN_CUDA=ON

conda install nvidia/label/cuda-11.8.0::cuda-toolkit

conda install conda-forge/label/broken::gcc_impl_linux-64
conda install conda-forge/label/broken::gxx_impl_linux-64


conda install conda-forge/label/broken::gxx_impl_linux-64

conda install conda-forge gcc=11 gxx=11

conda install -c nvidia cuda-toolkit=11.8 cuda-cudart=11.8
conda install -c nvidia cuda-toolkit=11.7 cuda-cudart=11.7
conda install -c nvidia cuda-toolkit=11.6 cuda-cudart=11.6

conda env list
conda deactivate

conda env remove --name tm_cuda11

pip install cuda-toolkit=11.8 -i https://pypi.tuna.tsinghua.edu.cn/simple

conda install -c conda-forge ninja cmake gdb clang
conda install -c nvidia cuda-toolkit=11.8
conda list | grep cudatoolkit

conda create -n tm_cuda11
conda activate tm_cuda11
conda activate cenv

cat /etc/os-release

pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118 -i https://pypi.tuna.tsinghua.edu.cn/simple

pip install TTS -i https://pypi.tuna.tsinghua.edu.cn/simple
git clone https://github.com/mozilla/TTS.git
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple

pip install -e . -i https://pypi.tuna.tsinghua.edu.cn/simple

sudo dpkg -r wine

sudo dpkg --add-architecture i386

WINEPREFIX=~/.wine /opt/wine/bin/wine ChainedTogether.exe

WINEPREFIX=~/.wine64 wine64 ChainedTogether.exe

# 2024-8-30 0 | 0




cargo add xilem --git https://github.com/linebender/xilem
cargo add vello --git https://github.com/linebender/vello
cargo add dbus
cargo add x11-clipboard
cargo add anyhow
cargo add tokio --features full
cargo add serde --features derive
cargo add serde_json
cargo add directories

export https_proxy='http://192.168.43.1:7890'

# 2024-8-30 0 | 0 W

export PATH=/home/tannal/Downloads/sbt-1.10.1/sbt/bin:$PATH

https://yz.nenu.edu.cn/login/enterMain/zsKsdXsbd/enterSubmitXsbd

cargo install --path crates/typst-cli/

sudo apt install openjdk-21-jdk

pip install -U "huggingface_hub[cli]" -i https://pypi.tuna.tsinghua.edu.cn/simple
huggingface-cli login

conda install -c conda-forge gdb

格芯是一家总部位于美国加利福尼亚州圣克拉拉的半导体晶圆代工公司。该公司最初从超微半导体的制造部门独立而出，目前为世界第五大专业晶圆代工厂，仅次于台积电、三星电子、中芯国际及联电。 2021年10月28日，公司在纳斯达克上市。

andy@ark ~/tmp> zig cc -o hello.exe hello.c -target x86_64-windows-gnu
andy@ark ~/tmp> wine64 hello.exe
Hello, World!
andy@ark ~/tmp> zig cc -o test test.c -target riscv64-linux-gnu
andy@ark ~/tmp> qemu-mipsel ./test
Hello, World!
andy@ark ~/tmp> zig cc -o hello hello.c -target aarch64-linux-gnu
andy@ark ~/tmp> qemu-aarch64 -L ~/Downloads/glibc/multi-2.31/install/glibcs/aarch64-linux-gnu ./hello
Hello, World!

export LD_LIBRARY_PATH=/usr/riscv64-linux-gnu/lib/

sudo apt install g++-riscv64-linux-gnu


cmake -B build -G Ninja -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Release' -DGGML_CUDA_SUPPORT=ON -DGGML_CUDA_ARCHITECTURES="75"
cmake -B build -G Ninja -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Release' -DCMAKE_TOOLCHAIN_FILE=riscv64-toolchain.cmake
cmake -B build -G Ninja -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Release' -DCMAKE_TOOLCHAIN_FILE=zig-toolchain.cmake

echo "内存限制: $(echo "scale=2; $(cat /sys/fs/cgroup/memory/slurm/uid_1243/job_2149477/memory.limit_in_bytes) / 1024 / 1024 / 1024" | bc) GB"

echo "CPU 分配: $(cat /sys/fs/cgroup/cpuset/slurm/uid_1243/job_2149477/cpuset.cpus)"

echo "当前内存使用: $(echo "scale=2; $(cat /sys/fs/cgroup/memory/slurm/uid_1243/job_2149477/memory.usage_in_bytes) / 1024 / 1024 / 1024" | bc) GB"

echo "CPU 总使用时间: $(echo "scale=2; $(cat /sys/fs/cgroup/cpuacct/slurm/uid_1243/job_2149477/cpuacct.usage) / 1000000000 / 60" | bc) 分钟"

pgrep -a cc1plus

conda install -c conda-forge htop dstat
conda install -c conda-forge ninja

export https_proxy=http://10.90.90.246:7890

cmake -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug' -DGGML_CUDA=ON
cmake .. -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug' -DLLAMA_CUDA=ON

conda env create -f env.ymal
conda activate diffcast

conda create -n

conda activate cenv
conda install -c conda-forge git
conda install -c conda-forge dool
conda install -c conda-forge gdown


curl -L https://cpanmin.us | perl - -l ~/tannalwork/perl5 local::lib

wget https://github.com/openssl/openssl/releases/download/openssl-3.3.1/openssl-3.3.1.tar.gz
tar -xzvf openssl-3.3.1.tar.gz

./config --prefix=`pwd`/_openssl --openssldir=`pwd`/_openssl no-ssl2 no-ssl3

wget https://curl.se/download/curl-8.9.1.tar.gz
tar -xzvf curl-8.9.1.tar.gz

./configure --prefix=`pwd`/_curl --with-ssl


pip install diffusers transformers tqdm accelerate datasets -i https://pypi.tuna.tsinghua.edu.cn/simple

./configure --prefix=`pwd`/_git --with-openssl --with-curl --with-iconv

pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118

pip install torch -i https://pypi.tuna.tsinghua.edu.cn/simple

export PATH=/datapool/home/ph_teacher2/tannalwork/autoconf-2.72/_autoconfig/bin:$PATH

wget https://ftp.gnu.org/gnu/autoconf/autoconf-latest.tar.gz
tar -xzvf autoconf-latest.tar.gz

wget https://github.com/git/git/archive/refs/tags/v2.46.0.tar.gz
tar -xzvf v2.46.0.tar.gz
cd git-2.46.0

./configure --prefix=`pwd`/_git --without-iconv


make configure
./configure --prefix=`pwd`/_git
make all doc
make install install-doc install-html;

make --without-iconv prefix=`pwd`/_git all doc info
make prefix=`pwd`/_git install install-doc install-html install-info


# 2024-8-29 0 | 0 W

# 2024-8-28 0 | 0 W

pip install pytorch -i https://pypi.tuna.tsinghua.edu.cn/simple

srun --partition=phys_hq --nodelist=g08 --job-name=tm_test frpc -c frpc.toml
srun --partition=phys_hq --nodelist=g08 --job-name=tm_test --gres=gpu:1 --mem-per-cpu=4000MB -c 4 --pty ./dropbear -r dropbear_rsa_host_key -F -E -p 2222

srun --partition=phys_hq --nodelist=g08 --job-name=tm_test frpc -c frpc.toml

srun --partition=phys_hq --nodelist=g08 --job-name=tm_test --gres=gpu:1 --pty ./dropbear -r dropbear_rsa_host_key -F -E -p 2222

srun --partition=phys_hq --job-name=tm_test --gres=gpu:1 --pty ./dropbear -r dropbear_rsa_host_key -F -E -p 2222 -a

srun --partition=phys_hq --job-name=tm_test --nodes=1 --ntasks-per-node=2 --gres=gpu:1 --mem-per-cpu=5000MB --pty nvidia-smi

srun --partition=phys_hq --job-name=tm_test --nodes=1 --ntasks-per-node=2 --gres=gpu:1 --mem-per-cpu=5000MB --pty ./dropbear -r dropbear_rsa_host_key -F -E -p 2222 -a

export https_proxy=http://10.90.144.254:7890

Public key portion is:
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDWudos95JKt/AcyUU9ajqDAeOV8Rn3Ko0qlfl+joE5X2F/aN6YFVc9H4E5EJ0JLzSx5o1ybBMvMoDfPOKPEu31kxhUO5STYJzETdt/1QJ/HiySSNLx2hbkqeM4yX9WgNGc7WRguguBqeCC89FqZZxesNzVqAkCgJHjeF2XzPvDm+tIpM6eqFlQlMQmL1SN/k2tx3TlQrgwsMgqaINrZDGUoYYnEhQwtIV9u37DTphnWllEEy3gqx+UyvNFz381Y7pHNIhcD4g65KQNsX5pX+lHW+lwnPPNu+el5KqWyfZ+bFdIaXtGphl9lFIaNY+8DLXIa2FEB4NhSG1olKFv/Ybn tannal@desktop
Fingerprint: SHA256:GfEauEZyYKicQxkktbTQqBQc5jaLScCmoy8dYrYArws

../bin/dropbearkey -t rsa -f dropbear_rsa_host_key

./configure CFLAGS="-static-libgcc -Wl,--wrap=memcpy" LDFLAGS="-Wl,--wrap=memcpy"
make PROGRAMS="dropbear dbclient dropbearkey dropbearconvert scp" MULTI=1 --prefix=`pwd`/helloworld


autoreconf
./configure --prefix=`pwd`/_microssh --with-privsep-path=`pwd`/empty
./configure --prefix=`pwd`/helloworld

srun --partition=phys_hq --pty `pwd`/microssh/sbin/sshd -D -p 10022

export PATH="/usr/bin/":$PATH

ssh -L 本地端口:计算节点IP:远程端口 用户名@登录节点


FastSpeech2: 可以用于中文 TTS 的快速、高质量模型
如果您希望使用 Mozilla TTS 框架，可以考虑使用中文语音数据集（如 CSMSC、Aishell-3 等）来训练自己的中文模型。

JTalk: 一个基于 HTS 引擎的日语 TTS 系统
Open JTalk: JTalk 的开源实现
Voicevox: 一个较新的开源日语 TTS 引擎

为了帮助我理解开源项目某些概念或者过程，首先你将源码删去一部分，然后给出文字思路来实现删去的功能，请首先给出删除的文件和类名或方法，字段名，然后给出一段文字，我根据你给出的文字可以顺利实现该缺失的功能，来，我想熟悉llvm clang编译器的前端解析过程

cargo +nightly miri test


buaa

sbt -Dhttps.proxyHost="127.0.0.1" -Dhttps.proxyPort=7890 test

硕士学位论文盲评具体工作由各培养单位根据学校相关授位工作安排，结合单位实际情况落实，各单位应于开学第二周发布本学期相关工作通知。硕士学位论文每篇要求送三位同行专家评审，一次性盲审工作周期一般不少于一个月，增评另计。

如学科对评议指标等有特殊要求的，需在开学两周内报研究生院备案。学科特殊要求质量标准不得低于学校标准。

二、学位论文答辩和学位授予工作

各培养单位要严格贯彻执行《关于进一步严格规范学位论文答辩及学位授予工作的通知》

http://gs.ccnu.edu.cn/info/1054/1775.htm，应于4月29日下班前公布本单位答辩工作安排，并报校学位办备案。

2024年上半年校学位评定委员会会议拟定于6月中上旬召开，请各学位分会于5月20日（周一）前将分会会务准备情况报告校学位办备案。

各学位评定分委员会、各培养单位学位评定委员会应于5月31日（周五）前完成学位授予各项工作，并于6月1日（周六）前将表决票、建议授予名册、决议、论文评阅及检测工作的开展情况等材料按要求报送校学位办。

2024103289

# 2024-8-27 0 | 0 W

对于数据平台的用户来说，研发就是写 SQL 和 udf 而已。

utc+8

NVIDIA 自 1998 年起，一直用科學家來命名新推出的處理器架構。例如今年上半年發布的處理器 GB200，名稱中的 ”G” 和 ”B” 分別就是指 Grace CPU 和 Blackwell GPU。Grace CPU 採用最新的 Arm 處理器架構，致敬電腦科學領域的 Grace Murray Hopper 准將。Hopper 是夫姓，Murray 則是結婚前原來的姓氏，她離婚後便一直維持單身，但仍繼續沿用夫姓，並未更動，一般習慣稱她為 Grace Hopper。因此 2021 年 NVIDIA 發表的 CPU 是用她的名字 Grace 命名，而 GPU 則是用她的夫姓 Hopper 命名。

https://x.com/nbpname

# 2024-8-26 0 | 0 W

pip install pyopencl -i https://pypi.tuna.tsinghua.edu.cn/simple

一个完整的故事包含有趣实用精练高深牛逼的知识点，以及应用案例，以及代码，与其相关的事物，可以运行的案例代码和实验，请根据图片给我一个完整的故事，并指出知名开源软件是如何利用这个知识点的。


PicoRV32 - 由Claire Wolf开发和维护的小型RISC-V核,适合在小型FPGA上使用。包含一个SoC封装,可以方便地添加其他硬件/协处理器/外设。
CHIPS Alliance - 开源硬件组织,SweRV EH1和EH2 RISC-V核的托管方。
Western Digital SweRV Core - 西部数据开发的高性能RISC-V核系列,包括EH1和EH2版本。
OpenPOWER Foundation - 开放的POWER架构组织,也有类似Microwatt的开源RISC-V项目。
SiFive - 商业RISC-V公司,开发了U系列高性能RISC-V核,如U74、U84等。
Esperanto Technologies - 正在开发基于7nm工艺的高性能RISC-V AI芯片和核。
RISC-V Foundation - RISC-V指令集架构的开源组织,推动RISC-V的发展和应用。



# 2024-8-25 0 | 0 W


$env:PIP_INDEX_URL="https://pypi.tuna.tsinghua.edu.cn/simple"
$env:PIP_EXTRA_INDEX_URL="https://pypi.tuna.tsinghua.edu.cn/simple"

pip install manim -i https://pypi.tuna.tsinghua.edu.cn/simple

pip install --upgrade setuptools -i https://pypi.tuna.tsinghua.edu.cn/simple
pip install --upgrade distribute -i https://pypi.tuna.tsinghua.edu.cn/simple

pip install manimgl -i https://pypi.tuna.tsinghua.edu.cn/simple

给出文字解答，附录带有所需Golang高级现代化语法和API和注意事项，最后是实现
给出文字解答，附录带有所需C++高级现代化语法和API和注意事项，最后是实现
给出文字解答，附录带有所需Kotlin高级现代化语法和API和注意事项，最后是实现
给出文字解答，附录带有所需C#高级现代化语法和API和注意事项，最后是实现
给出文字解答，附录带有所需Scala高级现代化语法和API和注意事项，最后是实现
给出文字解答，附录带有所需Dart高级现代化语法和API和注意事项，最后是实现
给出文字解答，附录带有所需Racket高级现代化语法和API和注意事项，最后是实现

推荐另一道题，并且给出文字解答，附录带有所需C++高级现代化语法和API和注意事项
推荐另一道题，并且给出文字解答，附录带有所需Golang高级现代化语法和API和注意事项
推荐另一道题，并且给出文字解答，附录带有所需Python基础语法和 API和注意事项
推荐另一道题，并且给出文字解答，附录带有所需Java高级现代化语法和API和注意事项
推荐另一道题，并且给出文字解答，附录带有所需JavaScript高级现代化语法和API和注意事项

# 2024-8-24 0 | 0 W

推荐另一道题，并且给出文字解答，附录带有所需C++ API和注意事项
推荐另一道题，并且给出文字解答，附录带有所需Golang API和注意事项


# 2024-8-23 0 | 0 W

git cherry-pick f4eddcbb48a785cc0680b7d88deb24ef4287e815

# 2024-8-22 0 | 0 W

echo "deb https://repo.scala-sbt.org/scalasbt/debian all main" | sudo tee /etc/apt/sources.list.d/sbt.list
echo "deb https://repo.scala-sbt.org/scalasbt/debian /" | sudo tee /etc/apt/sources.list.d/sbt_old.list
curl -sL "https://keyserver.ubuntu.com/pks/lookup?op=get&search=0x2EE0EA64E40A89B84B2DF73499E82A75642AC823" | sudo apt-key add
sudo apt-get update
sudo apt-get install sbt

https://www.arch.cs.ucsb.edu/publications

# 2024-8-21 0 | 0 W

技术运营

Plug and Play Tech Center (全球)
申请流程：在线申请，选择特定的行业垂直项目
成功案例：Dropbox, PayPal, Lending Club
StartX (美国)
申请流程：在线申请，主要面向斯坦福大学相关的创始人
成功案例：Nebula Genomics, Memebox, Caribou Biosciences
AngelPad (美国)
申请流程：在线申请，每年两次批次
成功案例：Postmates, Vungle, Coverr
Alchemist Accelerator (美国)
申请流程：在线申请，主要面向B2B企业
成功案例：LaunchDarkly, Rigetti Computing, Zipline
Founders Factory (英国)
申请流程：在线申请，与行业领先公司合作
成功案例：Acre, Karakuri, Mixtiles
Startupbootcamp (全球)
申请流程：在线申请，提供多个行业特定项目
成功案例：Tespack, Insly, Kontakt.io
SOSV (全球)
申请流程：在线申请，包括多个专业加速器如HAX、IndieBio等
成功案例：BitMEX, Formlabs, NotCo
Entrepreneur First (全球)
申请流程：在线申请，独特的"人才优先"模式
成功案例：Magic Pony Technology, Tractable, Cleo
MassChallenge (全球)
申请流程：在线申请，非营利性质，不收取股权
成功案例：Ginkgo Bioworks, Flywire, Lovepop
Wayra (全球)
申请流程：在线申请，由电信巨头Telefónica支持
成功案例：Yalo, Voicemod, Marfeel

git format-patch -1 647ed5567babb864c3066452356aebcbcabbd65e --stdout > merge.patch

Tim Sweeney
虚幻引擎的创始人和主要架构师
仍然积极参与引擎的核心技术决策
Nick Penwarden
虚幻引擎副总裁
负责引擎的整体技术方向和战略
Daniel Vogel
资深引擎程序员
专注于移动平台优化和渲染技术
已离开的核心技术人员：

Steve Polge
前首席程序员，负责 AI 和游戏性编程
2021 年离开 Epic
Michael Noland
前资深引擎程序员
在虚幻引擎 4 的开发中发挥了重要作用
已离开 Epic，现在在 Oxide Games
James Golding
前首席技术总监
在网络复制和游戏框架方面有重要贡献
已离开 Epic，现在是 Manticore Games 的 CTO
Nick Whiting
前技术总监，负责 VR 和 AR 开发
已离开 Epic，现在是 Anduril Industries 的工程副总裁
新晋或晋升的技术人员：

Yuriy O'Donnell
资深渲染工程师
在光线追踪和下一代渲染技术方面有重要贡献
Matt Kuhlenschmidt
资深引擎程序员
在引擎核心系统和工具开发方面有重要贡献
Lauren Ridge
资深图形程序员
在移动图形和性能优化方面有突出表现
Jack Porter
资深引擎程序员
在引擎工具和编辑器开发方面有重要贡献

# 2024-8-20 0 | 0 W

cargo run --release --bin alpha_perf

sudo /usr/lib/linux-tools/5.15.0-118-generic/perf record ./build/src/mnist-train mnist-fc mnist-fc-f32.gguf data/train-images-idx3-ubyte data/train-labels-idx1-ubyte

curl -O -L https://github.com/chipsalliance/chisel/releases/latest/download/chisel-example.scala

scala-cli.exe -Dhttps.proxyHost=192.168.43.1 -Dhttps.proxyPort=7890

scala-cli -Dhttps.proxyHost=192.168.43.1 -Dhttps.proxyPort=7890 chisel-example.scala

827904263@qq.com

verilator --cc --exe --build -j 4 -Wall Alu.v tb_Alu.cpp
./obj_dir/VAlu
sudo apt-get install verilator

R7-6800H
R5-5600U
R5-5600H

sbt -Dhttps.proxyHost=192.168.43.1 -Dhttps.proxyPort=7890 "runMain HelloWorld"

https://codeberg.org/explore/repos

https://github.com/wasmerio/wasmer/releases/download/v4.3.5/wasmer-linux-amd64.tar.gz

git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
git pull
./emsdk install latest
./emsdk activate latest
source ./emsdk_env.sh

wasmtime run build/my_wasm_module.wasm --invoke add -- 5 3

iwasm wasmtime wasmedge wasmer

../emsdk/WasmEdge-0.14.1-rc.1-Linux/bin/wasmedge build/my_wasm_module.wasm add 2 3

emcmake cmake -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug'

emcc -I./include -I./include/ggml -I./examples ./src/ggml.c ./src/ggml-quants.c ./src/ggml-aarch64.c main.cpp -o web/mnist.js -s EXPORTED_FUNCTIONS='["_wasm_eval","_wasm_random_digit","_malloc","_free"]' -s EXPORTED_RUNTIME_METHODS='["ccall"]' -s ALLOW_MEMORY_GROWTH=1 --preload-file models/mnist

export CC="emcc"
export CXX="emcc"

# 2024-8-19 0 | 0 W

https://github.com/gnab/remark

cmake -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug' -DCMAKE_EXE_LINKER_FLAGS="-fopenmp"

$env:Path += ';C:\Users\tannal\tannalwork\projects\vcpkg\'

cmake -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug' -DCMAKE_TOOLCHAIN_FILE=C:/Users/tannal/tannalwork/projects/vcpkg/scripts/buildsystems/vcpkg.cmake

training using ggml
author:Ronsor
involves:JohannesGaessler

mnist_model_train 函数:
这是模型训练的核心函数。主要步骤包括:
创建计算图(forward和backward)
设置优化器(ADAM)
进行多个epoch的训练循环
每个epoch中,对全部训练数据进行批处理
计算损失和准确率
输出训练进度
关键原理:

使用ggml库构建和优化计算图
采用ADAM优化器进行梯度下降
批量处理以提高效率
mnist_model_save 函数:
用于将训练好的模型保存到文件。主要步骤:
创建gguf上下文
添加模型架构信息
根据模型类型(FC或CNN)保存相应的权重和偏置
将模型写入文件
mnist_loss 和 mnist_accuracy 函数:
这两个辅助函数用于计算模型的损失和准确率。
wasm_eval 和 wasm_random_digit 函数:
这些是为WebAssembly接口设计的函数,允许在Web环境中使用模型进行推理和生成随机数字。
核心过程:

模型初始化
数据准备
前向传播
反向传播
参数更新
模型评估
模型保存

cmake -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug' -DGGML_OPENMP=OFF

GPT-2:小型语言模型,可用于文本生成等任务。
BERT:用于自然语言处理的双向Tran sformer模型。
ResNet:用于图像分类的深度残差网络。
YOLOv3:实时目标检测模型。
U-Net:用于图像分割的卷积神经网络。
Wav2Vec 2.0:用于语音识别的自监督学习模型。
LSTM:长短期记忆网络,用于序列建模。
Word2Vec:词嵌入模型。
DeepSpeech:端到端语音识别模型。
SqueezeNet:轻量级卷积神经网络,用于图像分类。
MobileNet:移动设备友好的图像分类模型。
Transformer:用于序列到序列学习的注意力模型。
FastText:用于文本分类的浅层神经网络。
DeepLabv3:语义图像分割模型。
MaskRCNN:实例分割模型。

git submodule add https://github.com/ggerganov/ggml external/ggml

https://colah.github.io/


mnist colab
https://colab.research.google.com/drive/12n_8VNJnolBnX5dVS0HNWubnOjyEaFSb?usp=sharing#scrollTo=PtKvmZx-WmUu

winget install -e --id zig.zig

https://yann.lecun.com/exdb/mnist/

第三次ポエニ戦争（英: Third Punic War）は、古代の地中海地域における有力な国家であったカルタゴと共和政ローマが戦った三度にわたるポエニ戦争の中で最後となった戦争である。戦争はローマの勝利に終わり、カルタゴとその国家は完全に滅亡した。

给你一个片段，把他分割成七块，一块一块给我，告送我每一块在不知道后面是什么的情况下可能表达了什么，再告诉我下一块补充的什么信息，一次性说完

https://github.com/discourse/discourse
https://github.com/flarum/flarum

# 2024-8-18 0 | 0 W

cmake -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug'

gradient descent
matrix multiple

6个月
18个月

https://huggingface.co/Anthropic

All files downloaded and saved in their respective directories
---------------------------------------------
→ cuDNN is manually disabled by default, run make with `USE_CUDNN=1` to try to enable
✓ OpenMP found
sh: line 1: dpkg: command not found
✗ NCCL is not found, disabling multi-GPU support
---> On Linux you can try install NCCL with `sudo apt install libnccl2 libnccl-dev`
✗ MPI not found
✗ nvcc not found, skipping GPU/CUDA builds
---------------------------------------------
gcc -Ofast -Wno-unused-result -Wno-ignored-pragmas -Wno-unknown-attributes -march=native -fopenmp -DOMP   train_gpt2.c -lm -lgomp -o train_gpt2
[GPT-2]
max_seq_len: 1024
vocab_size: 50257
padded_vocab_size: 50304
num_layers: 12
num_heads: 12
channels: 768
num_parameters: 124475904
train dataset num_batches: 1192
val dataset num_batches: 128
num_activations: 73347840

https://boards.greenhouse.io/anthropic/jobs/4034865008

rwkv.cpp: RWKV语言模型的C++实现。
gpt4all.cpp: 一个基于GPT模型的本地运行的AI助手。
falcon.cpp: Falcon语言模型的C++实现。
bert.cpp: BERT模型的C++实现。
whisper.objc: Whisper语音识别模型的Objective-C实现。
ggml-mpt: MPT（Mosaic Pretrained Transformer）模型的ggml实现。
ggllm.cpp: 另一个大型语言模型的C++实现。
gguf: 一个用于ggml的统一文件格式。
chatbot.cpp: 一个基于ggml的聊天机器人实现。
ggml.js: ggml的JavaScript绑定，允许在浏览器中运行模型。
tts.cpp: 基于ggml的文本到语音转换实现。
vits.cpp: VITS（Variational Inference with adversarial learning for end-to-end Text-to-Speech）模型的C++实现。
replit-code-v1-3b.cpp: Replit Code语言模型的C++实现。

git clone https://github.com/linebender/vello.git

CLIP: 469.44MB
CLIP (Contrastive Language-Image Pre-training) 是由 OpenAI 开发的一个多模态模型，用于图像和文本的联合理解。
UNet: 2155.33MB
UNet 是一种用于图像分割的卷积神经网络架构，广泛应用于医学图像处理。
VAE: 94.47MB
VAE (Variational Autoencoder) 是一种生成模型，用于学习数据的压缩表示和生成新数据。
这些可能是：

模型文件大小
模型运行时的内存占用
某个特定实现或版本的大小
开源实现：

CLIP: OpenAI 提供了官方实现，也有许多社区实现，如 Hugging Face 的版本。
UNet: 有多种开源实现，包括 TensorFlow 和 PyTorch 版本。
VAE: 同样有多种开源实现，可以在 GitHub 上找到。
案例分析：

CLIP: 常用于图像搜索、图像分类、文本生成图像等任务。
UNet: 广泛应用于医学图像分割，如肿瘤检测、器官分割等。
VAE: 用于图像生成、异常检测、数据压缩等任务。
类似模型：

CLIP: DALL-E、ViLBERT、VL-BERT 等多模态模型。
UNet: SegNet、DeepLab、FCN 等图像分割模型。
VAE: GAN、Flow-based models、Diffusion models 等生成模型。

transformer 模型（如 BERT、GPT）主要用于自然语言处理，与这些模型有很大不同。

给你一个片段，把他分割成五块，一块一块给我，告送我每一块在不知道后面是什么的情况下可能表达了什么，再告诉我下一块补充的什么信息，一次性说完

cmake -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Release' -DSD_CUBLAS=ON

curl -L -O https://huggingface.co/runwayml/stable-diffusion-v1-5/resolve/main/v1-5-pruned-emaonly.safetensors

lscpu is not installed, but available in the following packages, pick one to run it, Ctrl+C to cancel.
Architecture:             x86_64
  CPU op-mode(s):         32-bit, 64-bit
  Address sizes:          46 bits physical, 48 bits virtual
  Byte Order:             Little Endian
CPU(s):                   8
  On-line CPU(s) list:    0-7
Vendor ID:                GenuineIntel
  Model name:             Intel(R) Xeon(R) CPU @ 2.80GHz
    CPU family:           6
    Model:                85
    Thread(s) per core:   2
    Core(s) per socket:   4
    Socket(s):            1
    Stepping:             7
    BogoMIPS:             5600.59
    Flags:                fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ss h
                          t syscall nx pdpe1gb rdtscp lm constant_tsc rep_good nopl xtopology nonstop_tsc cpuid tsc_known_freq p
                          ni pclmulqdq vmx ssse3 fma cx16 pcid sse4_1 sse4_2 x2apic movbe popcnt aes xsave avx f16c rdrand hyper
                          visor lahf_lm abm 3dnowprefetch invpcid_single ssbd ibrs ibpb stibp ibrs_enhanced tpr_shadow vnmi flex
                          priority ept vpid ept_ad fsgsbase tsc_adjust bmi1 hle avx2 smep bmi2 erms invpcid rtm avx512f avx512dq
                           rdseed adx smap clflushopt clwb avx512cd avx512bw avx512vl xsaveopt xsavec xgetbv1 xsaves arat avx512
                          _vnni md_clear arch_capabilities
Virtualization features:
  Virtualization:         VT-x
  Hypervisor vendor:      KVM
  Virtualization type:    full
Caches (sum of all):
  L1d:                    128 KiB (4 instances)
  L1i:                    128 KiB (4 instances)
  L2:                     4 MiB (4 instances)
  L3:                     33 MiB (1 instance)
NUMA:
  NUMA node(s):           1
  NUMA node0 CPU(s):      0-7
Vulnerabilities:
  Gather data sampling:   Not affected
  Itlb multihit:          Not affected
  L1tf:                   Not affected
  Mds:                    Not affected
  Meltdown:               Not affected
  Mmio stale data:        Vulnerable: Clear CPU buffers attempted, no microcode; SMT Host state unknown
  Reg file data sampling: Not affected
  Retbleed:               Mitigation; Enhanced IBRS
  Spec rstack overflow:   Not affected
  Spec store bypass:      Mitigation; Speculative Store Bypass disabled via prctl
  Spectre v1:             Mitigation; usercopy/swapgs barriers and __user pointer sanitization
  Spectre v2:             Mitigation; Enhanced / Automatic IBRS; IBPB conditional; RSB filling; PBRSB-eIBRS SW sequence; BHI SW
                          loop, KVM SW loop
  Srbds:                  Not affected
  Tsx async abort:        Vulnerable: Clear CPU buffers attempted, no microcode; SMT Host state unknown

nix-shell

ln -sfn /myapp/deno/mold-2.33.0-x86_64-linux/bin/mold

{ pkgs ? import <nixpkgs> {} }:

pkgs.mkShell {
  buildInputs = with pkgs; [
    # Rust 工具链
    rustc
    cargo
    rustfmt
    rust-analyzer

    # 构建工具
    cmake
    ninja
    pkg-config

    # 系统库
    openssl
    glib
    cairo
    atk
    pango
    gdk-pixbuf
    gtk3

    # C/C++ 编译器
    clang
    llvmPackages.libclang

    # 其他可能需要的工具
    python3
    git
    protobuf

    # Node.js (如果需要)
    nodejs

    # 如果需要交叉编译
    # darwin.apple_sdk.frameworks.Security # 仅在 Linux 上需要，用于交叉编译到 macOS
  ];

  # 设置环境变量
  shellHook = ''
    export LIBCLANG_PATH="${pkgs.llvmPackages.libclang.lib}/lib"
  '';
}

给你一段日文，把他分割成五块，一块一块给我，告送我每一块在不知道后面是什么的情况下可能表达了什么，再告诉我下一块补充的什么信息，一次性说完

给你一段日文，把他分割成四块，一块一块给我，告送我每一块在不知道后面是什么的情况下可能表达了什么，再告诉我下一块补充的什么信息，一次性说完

低レイヤを知りたい人のためのCコンパイラ作成入門

act -P ubuntu-22.04=ghcr.io/catthehacker/ubuntu:act-22.04 -j test

https://careers.amd.com/careers-home/jobs

git clone https://github.com/leejet/stable-diffusion.cpp.git
cd stable-diffusion.cpp

cmake -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Release' -DSD_CUBLAS=ON -DSD_BUILD_SHARED_LIBS=ON

sudo apt install libmlir-18-dev

https://github.com/elastic

systemProp.https.proxyHost=192.168.43.1
systemProp.https.proxyPort=7890

Building with plugins requires symlink support.

Please enable Developer Mode in your system settings. Run
  start ms-settings:developers
to open settings.

# 2024-8-17 0 | 0 W

flutter channel master
flutter upgrade

https://github.com/github/securitylab/blob/main/SecurityExploits/Chrome/v8/CVE_2024_5830/calc.html

https://www.workatastartup.com/companies/keeper-2

https://hnhiring.com/technologies/react

i

sudo /home/ubuntu/.cargo/bin/innernet-server add-cidr tannal

sudo /home/ubuntu/.cargo/bin/innernet-server new

cargo install --git https://github.com/tonarino/innernet server
cargo install --git https://github.com/tonarino/innernet client

sudo innernet-server new

{
    "docker.environment": {
        "DOCKER_HOST": "tcp://124.223.112.154:12375"
    }
}

set DOCKER_HOST=tcp://124.223.112.154:12375
$env:DOCKER_HOST="tcp://124.223.112.154:12375"

docker -H tcp://192.168.43.62:2375 info

https://docs.docker.com/engine/daemon/remote-access/

set DOCKER_HOST=tcp://124.223.112.154:2375
set DOCKER_HOST=tcp://192.168.43.62:2375

{
  "hosts": ["tcp://0.0.0.0:2375", "unix:///var/run/docker.sock"]
}

sudo systemctl edit docker.service

journalctl -xeu docker.service

ip addr show eth0 | grep "inet\b" | awk '{print $2}' | cut -d/ -f1

netsh interface portproxy add v4tov4 listenaddress=0.0.0.0 listenport=2375 connectaddress=172.22.79.106 connectport=2375


# 2024-8-16 0 | 0 W

# 2024-8-15 0 | 0 W

C:\Users\tanna\.docker

export DOCKER_HOST=tcp://192.168.43.62:2375
$env:DOCKER_HOST=tcp://192.168.43.62:2375
set DOCKER_HOST=tcp://192.168.43.62:2375

choco install docker-cli

adb connect 192.168.131.82:5555

https://www.cs.rochester.edu/~scott/papers/

https://github.com/ungoogled-software

优秀，成功，流行

https://groups.google.com/a/chromium.org/g/blink-dev/search?q=intent%20to%20ship

# 2024-8-14 0 | 0 W

https://github.com/fserb/canvas2D/tree/master

# 2024-8-13 0 | 0 W


对话逐句分析，核心过程，原理梳理，源码解析

pnpm i @univerjs/docs    @univerjs/ui    vue    ws    y-websocket    yjs
pnpm i -D @vitejs/plugin-vue vite

git format-patch -1 6590ab32bcac9e7444e6b10e05ec96ae5175114f --stdout > merge.patch

git format-patch -1 d8570c931df76730d9b58dba4ceed1d75ab5a3f7 -1 39670d802cb8b3b59aa80200df6a48db72d7d306 -1 5139cc50df65e69dc4b3aa99805563258f0c6aec --stdout > merge.patch

# 2024-8-12 0 | 0 W

gh workflow run "Auto Start CI" --ref fix


```c++
#include <vector>
#include <cmath>
#include <random>
#include <iostream>

// 简化的tensor类
class Tensor {
public:
    std::vector<float> data;
    std::vector<int> shape;

    Tensor(const std::vector<int>& shape) : shape(shape) {
        int size = 1;
        for (int dim : shape) size *= dim;
        data.resize(size);
    }

    float& operator()(int i, int j) {
        return data[i * shape[1] + j];
    }
};

// 简化的LoRA类
class LoRA {
public:
    Tensor A, B;
    int r;

    LoRA(int in_features, int out_features, int r)
        : A({in_features, r}), B({r, out_features}), r(r) {
        // 初始化为小的随机值
        std::random_device rd;
        std::mt19937 gen(rd());
        std::normal_distribution<> d(0, 0.02);
        for (auto& val : A.data) val = d(gen);
        for (auto& val : B.data) val = d(gen);
    }

    Tensor forward(const Tensor& input) {
        Tensor output({input.shape[0], B.shape[1]});
        // 简化的矩阵乘法 input * A * B
        for (int i = 0; i < input.shape[0]; i++) {
            for (int j = 0; j < B.shape[1]; j++) {
                float sum = 0;
                for (int k = 0; k < r; k++) {
                    float temp = 0;
                    for (int l = 0; l < input.shape[1]; l++) {
                        temp += input(i, l) * A(l, k);
                    }
                    sum += temp * B(k, j);
                }
                output(i, j) = sum;
            }
        }
        return output;
    }
};

// 简化的自注意力机制
class SelfAttention {
public:
    int dim, heads;
    LoRA Wq, Wk, Wv, Wo;

    SelfAttention(int dim, int heads)
        : dim(dim), heads(heads),
          Wq(dim, dim, 8), Wk(dim, dim, 8), Wv(dim, dim, 8), Wo(dim, dim, 8) {}

    Tensor forward(const Tensor& x) {
        Tensor q = Wq.forward(x);
        Tensor k = Wk.forward(x);
        Tensor v = Wv.forward(x);

        // 简化的注意力计算
        Tensor attn({x.shape[0], x.shape[1]});
        for (int i = 0; i < x.shape[0]; i++) {
            for (int j = 0; j < x.shape[1]; j++) {
                float sum = 0;
                for (int l = 0; l <= j; l++) {  // 因果掩码
                    sum += std::exp(q(i, l) * k(i, j) / std::sqrt(dim / heads));
                }
                attn(i, j) = sum;
            }
        }

        // 应用注意力
        Tensor out({x.shape[0], dim});
        for (int i = 0; i < x.shape[0]; i++) {
            for (int j = 0; j < dim; j++) {
                float sum = 0;
                for (int l = 0; l < x.shape[1]; l++) {
                    sum += attn(i, l) * v(i, j);
                }
                out(i, j) = sum;
            }
        }

        return Wo.forward(out);
    }
};

// 简化的Transformer块
class TransformerBlock {
public:
    SelfAttention attn;
    LoRA ffn1, ffn2;

    TransformerBlock(int dim, int heads)
        : attn(dim, heads), ffn1(dim, 4*dim, 8), ffn2(4*dim, dim, 8) {}

    Tensor forward(const Tensor& x) {
        Tensor attn_out = attn.forward(x);
        // 残差连接
        for (int i = 0; i < x.shape[0]; i++) {
            for (int j = 0; j < x.shape[1]; j++) {
                attn_out(i, j) += x(i, j);
            }
        }

        Tensor ffn_out = ffn2.forward(ffn1.forward(attn_out));
        // 另一个残差连接
        for (int i = 0; i < x.shape[0]; i++) {
            for (int j = 0; j < x.shape[1]; j++) {
                ffn_out(i, j) += attn_out(i, j);
            }
        }

        return ffn_out;
    }
};

// 简化的LLaMA模型
class LLaMA {
public:
    std::vector<TransformerBlock> layers;
    LoRA embed, output;

    LLaMA(int num_layers, int dim, int vocab_size)
        : embed(vocab_size, dim, 8), output(dim, vocab_size, 8) {
        for (int i = 0; i < num_layers; i++) {
            layers.emplace_back(dim, 8);
        }
    }

    Tensor forward(const Tensor& input) {
        Tensor x = embed.forward(input);
        for (auto& layer : layers) {
            x = layer.forward(x);
        }
        return output.forward(x);
    }
};

// 简化的训练循环
void train(LLaMA& model, const std::vector<Tensor>& dataset, int epochs) {
    for (int epoch = 0; epoch < epochs; epoch++) {
        for (const auto& batch : dataset) {
            Tensor output = model.forward(batch);
            // 这里应该计算损失和梯度,然后更新参数
            // 为简化起见,我们省略这些步骤
            std::cout << "Epoch " << epoch << ": processed batch of size "
                      << batch.shape[0] << "x" << batch.shape[1] << std::endl;
        }
    }
}

int main() {
    LLaMA model(12, 768, 32000);  // 12层,768维,32000词汇量

    // 模拟数据集
    std::vector<Tensor> dataset;
    for (int i = 0; i < 10; i++) {
        dataset.emplace_back(std::vector<int>{32, 768});
    }

    train(model, dataset, 3);  // 训练3个epoch

    return 0;
}
```

LoRA (Low-Rank Adaptation):
LoRA是一种参数高效的微调方法,它不直接更新原始模型的权重,而是训练一些低秩矩阵来适应新任务。在训练流程中,LoRA可以大大减少需要更新的参数数量,从而加快训练速度并减少内存使用。
损失函数 - 交叉熵 vs 平方误差和:
交叉熵通常用于分类问题,对于语言模型来说更为合适,因为每个token的预测本质上是一个分类问题。
平方误差和通常用于回归问题。在某些特定任务(如生成正弦波)中可能表现较好,但对于一般的语言模型训练不是最佳选择。
掩码 (Masking):
在训练过程中,掩码用于控制模型可以"看到"哪些信息。对于因果语言模型(如LLaMA),通常使用因果掩码,确保模型在预测某个位置时只能看到之前的token。
填充Token (Padding):
填充用于处理不同长度的序列。LLaMA使用0作为填充token。左侧填充通常更优,因为它让模型能更好地关注实际内容。
SELU激活函数:
LLaMA实际使用的是SwiGLU激活函数,而不是SELU。SwiGLU内部使用SILU (Sigmoid Linear Unit)。
Flash Attention:
这是一种优化注意力计算的方法,可以显著减少内存使用并提高速度,尤其是对于长序列。虽然在推理中可能没有明显提升,但在训练中可能带来显著改善。
KV Cache:
KV Cache存储了之前计算的key和value,在生成过程中可以重复使用,大大提高了推理效率。在训练时,特别是处理全新样本时,其作用可能有限。
核心训练流程:

数据准备: 对输入进行tokenization,添加必要的特殊token,进行填充和掩码处理。
前向传播:
对输入进行词嵌入
通过多层Transformer块处理
每个块包含自注意力机制和前馈网络
使用SwiGLU激活函数
输出logits
损失计算: 使用交叉熵损失
反向传播: 计算梯度
参数更新: 使用优化器(如Adam)更新模型参数
在实现这个流程时,llama.cpp项目面临的主要挑战包括:

高效实现注意力机制,可能考虑使用Flash Attention
优化内存使用,特别是对于长序列
实现高效的KV Cache以提升推理速度
集成LoRA以支持高效微调
选择合适的优化器和学习率调度策略
源码层面,这些挑战可能体现在:

注意力计算的实现 (ggml_compute_forward_flash_attn)
内存管理和tensor操作的优化
KV Cache的实现和管理
LoRA层的集成
优化器的实现 (如ggml_opt_adam)
总的来说,llama.cpp项目正在努力将这些先进的训练技术整合到一个高效的C++实现中,以实现在常规硬件上训练和微调大型语言模型的目标。


数值优化算法在机器学习和深度学习中扮演着重要角色。我将为您详细介绍L-BFGS、Adam以及其他一些常用的数值优化算法。

常用的数值优化算法
a) 梯度下降法 (Gradient Descent)
b) 随机梯度下降法 (Stochastic Gradient Descent, SGD)
c) 动量法 (Momentum)
d) Nesterov加速梯度 (Nesterov Accelerated Gradient)
e) AdaGrad
f) RMSprop
g) Adam (Adaptive Moment Estimation)
h) L-BFGS (Limited-memory BFGS)

L-BFGS：常用于凸优化问题，如逻辑回归、支持向量机（SVM）等
Adam：广泛应用于深度学习模型的训练，如卷积神经网络（CNN）、循环神经网络（RNN）、变换器（Transformer）等
adam lbfgs

adb push

https://github.com/AndroidSDKSources

C:\Program Files (x86)\Microsoft Visual Studio\2019\BuildTools\VC\Auxiliary\Build

cl /EHsc main.cc

cl /EHsc main.cc user32.lib gdi32.lib

# 2024-8-11 0 | 0 W

vello winit raw-window-handle env_logger log nalgebra rand
gh workflow run "ci" --ref main-ci
gh workflow run "Main" --ref fix

gh repo set-default origin

rustup self uninstall

icacls "C:\Users\tannal\.rustup" /grant tannal:(OI)(CI)F /T

sudo chown -R abc:abc /home/abc/.rustup
rustup update
C:\Users\tannal\.rustup\

cargo install --git https://github.com/taiki-e/cargo-hack cargo-hack

gh repo set-default fork

export http_proxy=http://localhost:7890
export https_proxy=http://localhost:7890
export HTTPS_PROXY=http://localhost:7890
export HTTP_PROXY=http://localhost:7890

sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": ["https://dockerproxy.com/"]
}
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker

sudo journalctl -u docker.service

docker --log-level debug run hello-world

adb devices
adb tcpip 5555
adb connect 192.168.119.197:5555
adb disconnect 192.168.119.197

gh release list

gh release delete gtest-v1.15.2 --yes --cleanup-tag

winget install --id GitHub.cli

./supervisord ctl restart

# 2024-8-10 0 | 0 W

export LD_LIBRARY_PATH=./lib

go install github.com/cli/cli

gh workflow run "Build and Release Google Test" --ref main
gh workflow run "Build LLVM, V8, and SpiderMonkey" --ref main


gh workflow run "cargo clippy" --ref main


go install github.com/cli/cli

gh workflow run "Build and Release Google Test" --ref main

gh run list --workflow=gtests.yml

coreutils
binutils

./supervisord -c supervisor.conf -d

[program:mihomo]
command=/home/ubuntu/tannalwork/production/mihomo-linux-amd64-go120
process_name=%(program_name)s
numprocs=1
#numprocs_start=not support
autostart=true
startsecs=3
startretries=3
autorestart=true

go generate
GOOS=linux go build -tags release -a -ldflags "-linkmode external -extldflags -static" -o supervisord

winget install -e --id Mozilla.Firefox

QEMU_CPU="rv64,zfinx=true,f=false" gdb --args ./build/qemu-riscv64 a.out
QEMU_CPU="rv64,zfinx=true,j=false" gdb --args ./build/qemu-riscv64 a.out
QEMU_CPU="rv64,zfinx=true,f=false" gdb --args qemu-riscv64 ../a.out

nohup ./hbbs -r 0.0.0.0 &
nohup ./hbbr &

set substitute-path ../* ./*

set substitute-path ../ ./

time ./build/qemu-riscv64 -L ./sysroot -cpu rv64,debug=false,vext_spec=v1.0,v=true,vlen=1024 ./a.out

https://www.cerebras.net/

sudo debootstrap --arch=riscv64 --foreign focal ./sysroot
sudo debootstrap --arch=riscv64 --foreign jammy ./sysroot

sudo apt-get install debootstrap
sudo debootstrap --arch=amd64 focal /path/to/sysroot

sudo apt-get install autoconf automake autotools-dev curl python3 python3-pip libmpc-dev libmpfr-dev libgmp-dev gawk build-essential bison flex texinfo gperf libtool patchutils bc zlib1g-dev libexpat-dev ninja-build git cmake libglib2.0-dev libslirp-dev

git clone https://github.com/riscv/riscv-gnu-toolchain

# 2024-8-9 0 | 0 W

sudo apt install gcc-riscv64-linux-gnu

https://community.kde.org/SoK/Ideas/2024

small-90 hours, medium-175 hours or large-350 hours
11.25
21.875
43.75

# 2024-8-8 0 | 0 W

tasklist /V /FI "d8"

cmake -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Release'  -DSD_BUILD_SHARED_LIBS=ON
cmake -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug'  -DSD_BUILD_SHARED_LIBS=ON
ninja -C build

https://huggingface.co/CompVis

数据、训练、评测、推理部署


预训练 微调


训练至少需要 6GB VRAM

https://patchwork.ozlabs.org/project/glibc/list/

poetry install -i https://mirrors.sustech.edu.cn/pypi/web/simple
poetry run uvicorn app.main:app --reload

pip install -e .

New-Item -ItemType Directory -Path "app"
New-Item -ItemType File -Path "app/__init__.py"
New-Item -ItemType File -Path "app/main.py"
New-Item -ItemType File -Path "app/config.py"
New-Item -ItemType File -Path "app/models.py"
New-Item -ItemType File -Path "app/utils.py"

New-Item -ItemType Directory -Path "tests"
New-Item -ItemType File -Path "tests/__init__.py"

New-Item -ItemType File -Path "pyproject.toml"
New-Item -ItemType File -Path "README.md"

tree /f

Set-Location ..

java -XX:+UnlockDiagnosticVMOptions -XX:NativeMemoryTracking=detail -jar "HMCL-3.5.9 (1).jar"

https://support.github.com/ticket/personal/0/2929207

adb tcpip 5555
adb connect 192.168.109.161:5555

https://docs.google.com/document/d/11T2CRex9hXxoJwbYqVQ32yIPMh0uouUZLdyrtmMoL44/edit?pli=1#heading=h.zcnntsspsdb6


# 2024-8-7 0 | 0 W

java -XX:+PrintCompilation -XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining -XX:+PrintCodeCache -XX:+PrintCodeCacheOnCompilation -XX:NativeMemoryTracking=detail -jar "HMCL-3.5.9 (1).jar"

jcmd 6120 VM.native_memory
jconcole
visualvm

国外孵化器和风险投资公司：

Y Combinator (美国)
申请流程：通过官网提交在线申请，包括创始人信息、公司描述、产品演示等
成功案例：Airbnb, Dropbox, Stripe, Reddit
Techstars (美国)
申请流程：在线申请，选择特定的加速器项目
成功案例：SendGrid, DigitalOcean, ClassPass
500 Startups (全球)
申请流程：在线申请，提供公司和产品信息
成功案例：Canva, Grab, Twilio
Seedcamp (欧洲)
申请流程：通过网站提交申请，包括pitch deck和团队信息
成功案例：TransferWise, UiPath, Revolut
国内孵化器和风险投资公司：

创新工场
申请流程：通过官网或推荐提交商业计划书
成功案例：美团点评、滴滴出行、趣店
真格基金
申请流程：通过官网提交项目信息或寻求推荐
成功案例：知乎、VIPKID、完美日记
经纬中国
申请流程：通过官网或行业推荐提交项目
成功案例：小米、美团、滴滴
红杉资本中国
申请流程：通过推荐或直接联系投资经理
成功案例：阿里巴巴、京东、字节跳动
蓝驰创投
申请流程：通过官网提交项目信息或寻求推荐
成功案例：哔哩哔哩、知乎、Keep
申请建议：

准备一份出色的pitch deck，清晰展示你的商业模式、市场机会和团队优势。
构建一个最小可行产品（MVP）或原型，展示你的执行能力。
研究目标孵化器或投资公司的投资重点和过往投资案例。
尽可能获得行业内的推荐或介绍。
准备一个简洁有力的电梯演讲，以应对各种场合。
关注申请时间窗口，许多项目有固定的申请周期。
展示你的团队实力和互补性。
清晰地阐述你的竞争优势和市场差异化策略。
准备好回答关于财务预测、客户获取策略、市场规模等问题。
持续迭代和改进你的产品和商业计划。
申请这些项目是极具竞争性的，需要充分的准备和出色的创意。即使没有立即被接受，这个过程也能帮助你完善商业计划和产品策略。同时，也要考虑其他融资渠道，如天使投资人、众筹平台等。

最后，请记住不同的孵化器和投资公司可能更适合特定类型的startup，所以要仔细研究并选择最适合你项目的机构。祝你申请成功！

adb connect 192.168.69.28:5555

adb
https://developer.android.com/tools/releases/platform-tools?hl=zh-cn

https://android.googlesource.com/platform/tools/adt/idea/


$env:https_proxy='http://192.168.69.138:7890'

cargo install --git https://github.com/zed-industries/zed --locked zed

https://github.com/helix-editor/helix

helix
https://github.com/zed-industries/zed

cargo install --git https://github.com/denoland/deno/ --locked

https://codeberg.org/explore/repos

sudo timedatectl set-timezone Asia/Shanghai

cmake -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug'


# 2024-8-6 0 | 0 W

pnpm install --reporter append-only

宋宝华

typst watch --font-path .\assets\fonts\

# 2024-8-5 0 | 0 W

set MAVEN_OPTS="-DsocksProxyHost=127.0.0.1 -DsocksProxyPort=7890"
$env:MAVEN_OPTS="-DsocksProxyHost=127.0.0.1 -DsocksProxyPort=7890"
typst compile --font-path .\assets\fonts\

pnpm store prune
pnpm -r exec -- rm -rf node_modules
pnpm -r exec -- rm -rf dist
rm pnpm-lock.yaml
pnpm install

pnpm install -D webpack webpack-cli webpack-dev-server html-webpack-plugin css-loader style-loader file-loader @babel/core @babel/preset-env babel-loader

pnpm i yjs y-websocket quill y-quill



# 2024-8-4 0 | 0 W

export https_proxy='http://127.0.0.1:7890'
export NPM_CONFIG_REGISTRY="https://registry.npmmirror.com"
$env:NPM_CONFIG_REGISTRY="https://registry.npmmirror.com"

rtmp://localhost:1935/live

https://obsproject.com/visual-studio-2022-runtimes

winget install "FFmpeg (Essentials Build)"f

git clone https://github.com/owncast/owncast

Winget install -e --id Docker.DockerDesktop

DockerCli.exe -SwitchDaemon

DockerCli.exe -SwitchDaemon


$env:https_proxy='http://127.0.0.1:7890'
$env:https_proxy='http://127.0.0.1:10809'
$env:JAVA_HOME='C:\Program Files\Microsoft\jdk-21.0.3.9-hotspot\'

choco install rabbitmq

create database blog;
use blog;

source database.sql;

mysqld --initialize

mysqld --console --skip-grant-tables --shared-memory

mysql -h localhost -u root -p

net stop mysql



[common]
server_addr = <您的frps服务器IP>
server_port = <您的frps服务器端口，通常是7000>
token = <您的认证token>

# RustDesk 相关端口
[rustdesk-21115]
type = tcp
local_ip = 127.0.0.1
local_port = 21115
remote_port = 21115

[rustdesk-21116-tcp]
type = tcp
local_ip = 127.0.0.1
local_port = 21116
remote_port = 21116

[rustdesk-21116-udp]
type = udp
local_ip = 127.0.0.1
local_port = 21116
remote_port = 21116

[rustdesk-21117]
type = tcp
local_ip = 127.0.0.1
local_port = 21117
remote_port = 21117

[rustdesk-21118]
type = tcp
local_ip = 127.0.0.1
local_port = 21118
remote_port = 21118

[rustdesk-21119]
type = tcp
local_ip = 127.0.0.1
local_port = 21119
remote_port = 21119

[rustdesk-8000]
type = tcp
local_ip = 127.0.0.1
local_port = 8000
remote_port = 8000

# 您之前提供的配置
[mc]
type = tcp
local_ip = 192.168.10.4
local_port = 21115
remote_port = 21234

[tv]
type = tcp
local_ip = 192.168.10.4
local_port = 8080
remote_port = 21000

[ssh]
type = tcp
local_ip = 192.168.10.4
local_port = 22
remote_port = 22222

ps -o pid,pmem,rss,vsz,comm -p 7878,9355,9361,418841,418848,418863,418869,418884,418892,418906,418911,418926,418931,418945,418952 | awk 'NR>1 {printf "%s %s%% %sMB %sMB %s\n", $1, $2, $3/1024, $4/1024, $5}'

我理解您想要将 rustdesk-server 镜像推送到 ttl.sh 服务。ttl.sh 是一个临时的 Docker 镜像注册服务，它允许您快速分享 Docker 镜像而无需注册或认证。这是一个很好的选择，用于临时分享或测试目的。

要推送镜像到 ttl.sh，请按照以下步骤操作：

为您的镜像创建一个唯一的标签。ttl.sh 使用镜像名称作为唯一标识符，通常包含一个随机字符串和过期时间。
使用 docker tag 命令为您的镜像添加新标签：
bash

复制
docker tag rustdesk-server ttl.sh/[随机名称]:[过期时间]
例如：

bash

复制
docker tag rustdesk-server ttl.sh/my-rustdesk-server-12345:1h
这里，1h 表示镜像将在 1 小时后过期。您可以使用不同的时间单位，如 1d 表示一天，1w 表示一周。

推送镜像到 ttl.sh：
bash

复制
docker push ttl.sh/my-rustdesk-server-12345:1h
推送完成后，Docker 会显示一个 URL，您可以使用这个 URL 来拉取镜像。
注意事项：

确保使用唯一的名称，以避免与其他用户的镜像冲突。
记住镜像的过期时间。过期后，镜像将无法访问。
ttl.sh 是公开的服务，不要推送包含敏感信息的镜像。
如果您想要一个更持久的解决方案，或者需要私有存储，可以考虑使用 Docker Hub、GitHub Container Registry 或其他 Docker 镜像仓库服务。这些服务通常需要注册账户，但提供更多功能和更好的控制。

您是否需要我为您解释如何使用其他 Docker 镜像仓库服务，或者您对使用 ttl.sh 还有其他问题吗？

CMD ["sh", "-c", "./hbbs -r 0.0.0.0 > /dev/stdout 2>&1 & ./hbbr > /dev/stdout 2>&1 & wait"]

.\gradlew build --refresh-dependencies --debug

.\gradlew build -Dhttp.proxyHost= -Dhttp.proxyPort=

https://github.com/rustdesk/rustdesk-server/releases/

./hbbs -r 0.0.0.0
./hbbr

    Gradle Central Plugin Repository
    maven(https://maven.parchmentmc.org)
    maven2(https://maven.minecraftforge.net/)

systemProp.https.proxyHost=127.0.0.1
systemProp.https.proxyPort=7890

Webkit applyMatchedProperties is not used

https://github.com/search?q=repo%3AWebKit%2FWebKit+applyMatchedProperties&type=code

# 2024-8-3 0 | 0 W

项目名称：飞机登机模拟系统

技术栈：TypeScript, React, HTML/CSS

项目描述：
设计并实现了一个交互式飞机登机模拟系统，用于比较和分析不同的登机策略效率。

主要功能和成就：

开发了一个灵活的网格系统来模拟飞机座位布局，支持不同尺寸的飞机配置。
实现了多种登机策略，包括从前到后、从后到前、随机登机，以及高效的Steffen方法。
设计了一个事件驱动的乘客行为系统，模拟真实的登机过程，包括行走、装载行李等动作。
创建了可扩展的渲染系统，支持both JSX（用于React前端显示）和文本输出，便于调试和多平台使用。
利用TypeScript确保了代码的类型安全性和可维护性。
实现了响应式设计模式，使用观察者模式来管理状态更新和UI渲染。
技术亮点：

面向对象编程：使用继承和多态设计了清晰的类结构。
算法实现：成功实现了复杂的Steffen登机算法。
状态管理：有效管理了复杂的系统状态和乘客行为。
可视化：创建了直观的界面来展示登机过程。
学习成果：

深入理解了不同登机策略的效率和影响因素。
提高了处理复杂系统建模和仿真的能力。
增强了使用TypeScript和React开发大型应用的经验。

"如何设计一个综合评估大模型在多语言环境下性能的框架？"
"设计一种新的方法来评估大模型的常识推理能力及其在实际应用中的表现。"
"探索大模型在面对对抗样本时的鲁棒性，并提出改进评测方法。"
"开发一个自动化工具来检测和量化大模型输出中的偏见和不当内容。"
"研究大模型在低资源计算环境下的性能评估方法。"


音视频
https://www.imooc.com/t/4873493/courses

登机算法，模拟器

We reason when we go beyond the information given to us.

involves:vjeux


# 2024-8-2 0 | 0 W

# 2024-8-1 0 | 0 W

$env:https_proxy='http://127.0.0.1:7890'
$env:NPM_CONFIG_REGISTRY="https://registry.npmmirror.com"
set https_proxy=http://127.0.0.1:7890
pnpm dev --open

# 2024-7-31 0 | 0 W

19974128021

# 2024-7-28 0 | 0 W


```
$folders = @(
    "wasm-engine\src\parser",
    "wasm-engine\src\validator",
    "wasm-engine\src\interpreter",
    "wasm-engine\src\compiler",
    "wasm-engine\src\runtime",
    "wasm-engine\src\wasi",
    "wasm-engine\src\utils"
)

foreach ($folder in $folders) {
    New-Item -Path $folder -ItemType Directory -Force | Out-Null
}

New-Item -Path "wasm-engine\Cargo.toml" -ItemType File -Force | Out-Null
New-Item -Path "wasm-engine\src\main.rs" -ItemType File -Force | Out-Null
```

# 2024-7-27 0 | 0 W




# 2024-7-26 0 | 0 W


```
$env:RUST_LOG="info"

```

# 2024-7-25 0 | 0 W



# 2024-7-24 0 | 0 W


redis-cli

https://yueyao1982.com/

http://cs.mfa.gov.cn/zggmcg/ljmdd/yz_645708/rb_647322/

数据、训练、评测、推理部署

$env:NPM_CONFIG_REGISTRY="https://registry.npmmirror.com"

pnpm install --save-dev rollup @rollup/plugin-typescript @rollup/plugin-node-resolve @rollup/plugin-commonjs typescript tslib jest ts-jest @types/jest

$env:Path += ';C:\Users\tanna\tannalwork\projects\prebuild\windows\d8\'
$env:Path += ';C:\Users\tannal\tannalwork\projects\prebuild\windows\d8\'



# 2024-7-23 0 | 0 W

python3 ./tools/dev/gm.py x64.debug --args="is_component_build=false"


同时按下键盘上的“Ctrl + Shift + F”组合键即可切换简体/繁体中文。

$env:NODE_OPTIONS="$NODE_OPTIONS --experimental-vm-modules"

pnpm --filter @elephantd/core run build

pnpm --filter @elephantd/core add @emotion/css
pnpm --filter @elephantd/core add -D @types/react @vitejs/plugin-react vite typescript

pnpm i @emotion/css @emotion/react @emotion/styled react react-dom vue svelte


pnpm i -D @vitejs/plugin-react @vitejs/plugin-vue @sveltejs/vite-plugin-svelte @types/react @types/react-dom jest @types/jest ts-jest @testing-library/react @testing-library/jest-dom cypress @storybook/react @storybook/vue3 @storybook/svelte @storybook/addon-essentials vitepress eslint prettier husky lint-staged typescript vite

# 2024-7-22 0 | 0 W

use_custom_libcxx_for_host = true

python tools\dev\v8gen.py -b x64.release msvc -- is_clang=false is_component_build=true
ninja -C out.gn/msvc

python3 ./tools/dev/gm.py x64.release

gn gen out/x64.release --args='is_component_build = true is_debug = true symbol_level = 2 target_cpu = "x64" is_clang = false v8_enable_sandbox = true'

$env:INCLUDE="C:\Program Files (x86)\Windows Kits\10\Include\10.0.22621.0\shared"
$env:INCLUDE="C:\Program Files (x86)\Windows Kits\10\Include\"
$env:NPM_CONFIG_REGISTRY="https://registry.npmmirror.com"

pnpm init
pnpm install --save-dev webpack webpack-cli webpack-dev-server html-webpack-plugin css-loader style-loader file-loader @babel/core @babel/preset-env babel-loader
pnpm install yjs y-websocket y-indexeddb quill quill-cursors

export MOZCONFIG=./debug
$env:MOZCONFIG=./debug
set MOZCONFIG=./debug

https://ftp.mozilla.org/pub/firefox/releases/128.0/source/

$env:Path += ';C:\Users\tanna\Downloads\depot_tools\'
$env:https_proxy='http://192.168.43.1:7890'

function mklink ($target, $link) {
    New-Item -Path $link -ItemType SymbolicLink -Value $target
}

mklink python3.exe python3.exe

setx python3 "C:\Python11\python.exe" /m
set python3="C:\Python11\python.exe"
set python3="C:\Python11\python.exe"


set https_proxy=http://192.168.43.1:7890

# 2024-7-21 0 | 0 W

set PATH=%PATH%;C:\Users\tanna\Downloads\depot_tools\

C:\Program Files (x86)\Microsoft Visual Studio\2019\BuildTools\VC\Auxiliary\Build\vcvarsall.bat

choco install llvm
choco upgrade llvm

cmake -G "Visual Studio 16 2019" -T host=x64 -A x64 -B build -DCMAKE_TOOLCHAIN_FILE=C:/Users/tanna/tannalwork/projects/vcpkg/scripts/buildsystems/vcpkg.cmake


cmake -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_TOOLCHAIN_FILE=C:/Users/tanna/tannalwork/projects/vcpkg/scripts/buildsystems/vcpkg.cmake

cmake -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Release' -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreaded -DCMAKE_TOOLCHAIN_FILE=C:/Users/tanna/tannalwork/projects/vcpkg/scripts/buildsystems/vcpkg.cmake


https://freephonenum.com/us/receive-sms/7077190993

vcpkg search libtorch
vcpkg search v8


https://slack.com/signin#/workspaces

# 2024-7-20 0 | 0 W

sudo apt-get install software-properties-common
sudo add-apt-repository ppa:longsleep/golang-backports
sudo apt update
sudo apt install golang-go
sudo apt remove golang-go

TAGS="bindata sqlite sqlite_unlock_notify" make build

scp -i C:\Users\tanna\Downloads\first.pem C:\Users\tanna\.config\clash\Country.mmdb  ubuntu@124.223.112.154:/home/ubuntu/.config/mihomo/Country.mmdb


scp -i C:\Users\tanna\Downloads\first.pem mihomo-linux-amd64-go120 ubuntu@124.223.112.154:/home/ubuntu/tannalwork/projects/clash/mihomo-linux-amd64-go120


wget https://github.com/MetaCubeX/mihomo/releases/download/Prerelease-Alpha/mihomo-linux-amd64-alpha-28794c6.gz

curl -X GET http://localhost:9090/proxies

curl -x PROXY_ADDRESS -o /dev/null -s -w "\
Proxy: %{remote_ip}:%{remote_port}\n\
  time_namelookup:  %{time_namelookup}\n\
  time_connect:  %{time_connect}\n\
  time_starttransfer:  %{time_starttransfer}\n\
  time_total:  %{time_total}\n\n" \
http://speedtest.server/speedtest/file-to-download


external-controller: '0.0.0.0:9090'

curl -x 127.0.0.1:7890 http://google.com

git clone https://github.com/go-gitea/gitea.git

Penpot

scp -i C:\Users\tanna\Downloads\first.pem data.zip ubuntu@124.223.112.154:/home/ubuntu/data.zip

pnpm i --registry=https://registry.npmmirror.com

npm install -g cnpm --registry=https://registry.npmmirror.com

redis pub sub

https://blog.tomayac.com/

FaceBook React/RN Team Video Editing
https://blog.vjeux.com/


pnpm install -D @rollup/plugin-commonjs @rollup/plugin-json @rollup/plugin-node-resolve @rollup/plugin-typescript rollup rollup-plugin-terser

pnpm install vite express chokidar esbuild rollup
pnpm install -D vitest @types/express

.\node_modules\.bin\mocha


# 2024-7-19 0 | 0 W

export CC=./slimcc

wget https://github.com/gojue/ecapture/releases/download/v0.8.4/ecapture-v0.8.4-linux-amd64.tar.gz

pnpm install @babel/core @babel/parser @babel/preset-env @babel/traverse --save-dev

gdb .\build\riscv_sim.exe --args .\tests\test_elf.elf

.section .text
.global _start

_start:
    li a0, 42        # Load immediate value 42 into register a0
    li a7, 93        # Load exit syscall number (93) into a7
    ecall            # Make the syscall to exit the program

.section .data
    .word 0xdeadbeef  # Just some data to test data section loading

riscv64-unknown-elf-as -march=rv32i -mabi=ilp32 -o test_program.o test_program.s
riscv64-unknown-elf-ld -m elf32lriscv -o test_elf.elf test_program.o

sudo apt install gcc-riscv64-unknown-elf

cmake -G Ninja -B build -DCMAKE_TOOLCHAIN_FILE=C:/Users/tanna/tannalwork/projects/vcpkg/scripts/buildsystems/vcpkg.cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug'

cargo install --git https://github.com/evmar/n2 --locked


https://github.com/TypeStrong/ts-loader/issues/181

pnpm i speed-measure-webpack-plugin -D

rustup update
cargo install --git https://github.com/typst/typst --locked typst-cli

pnpm install clean-webpack-plugin -D

https://gitee.com/geektime-geekbang/geektime-webpack-course/raw/master/ppt/%E3%80%8A%E7%8E%A9%E8%BD%ACwebpack%E3%80%8B%20%E7%AC%AC%E4%BA%8C%E7%AB%A0.pdf

pnpm add -D css-minimizer-webpack-plugin

$env:NODE_OPTIONS='--experimental-detect-module'

# 2024-7-18 0 | 0 W


Open source is the freedom of developer.
Free to use and free to modify.

泛客户端

浏览器 桌面应用 移动端APP

小程序

npx eslint --init

pnpm install --save-dev @commitlint/cli @commitlint/config-conventional husky lint-staged eslint prettier eslint-config-prettier eslint-plugin-prettier

echo "module.exports = {extends: ['@commitlint/config-conventional']};" > commitlint.config.js

npx husky install
npm set-script prepare "husky install"
npx husky add .husky/commit-msg 'npx --no -- commitlint --edit $1'

pnpm install --save-dev ts-jest jest-environment-jsdom

pnpm install --save-dev jest

pnpm install @reduxjs/toolkit react-redux

pnpm install antd @ant-design/icons

pnpm install msw --save-dev
npx msw init public

pnpm add lodash
pnpm add -D @types/lodash

pnpm install react react-dom typescript @types/react @types/react-dom
pnpm install --save-dev webpack webpack-cli webpack-dev-server babel-loader @babel/core @babel/preset-env @babel/preset-react @babel/preset-typescript html-webpack-plugin ts-loader style-loader css-loader
pnpm install --save-dev @types/styled-components styled-components
pnpm install --save-dev jest @types/jest @testing-library/react @testing-library/jest-dom

babel
pnpm i babel-loader -D

pnpm i webpack webpack-cli -D

.\node_modules\.bin\webpack-cli --config .\webpack.config.dev.js
.\node_modules\.bin\mocha

# 2024-7-17 0 | 0 W

MEL 频谱图

Terraform ElasticSearch
Web applications: Ruby on Rails, Golang, NodeJS, VueJS, Svelte
Database: MySQL, Redis, ElasticSearch
Infrastructure: Docker, Kubernetes, Nginx, HAProxy
Deployment: AWS, GCP
Scripting: Bash, Python
CI/CD: CircleCI

MySQL, PostgreSQL, Redis, and Memcached.

main design product built with VueJS, Ruby on Rails, and a video product built with Svelte and Nodejs.

GCP & AWS platforms

bash and Python scripting

Kubernetes containerized containerd docker podman

https://4dayweek.io/companies/asia

https://arc.dev/remote-jobs

https://www.workingnomads.com/jobs?category=development&location=anywhere

https://nodesk.co/remote-jobs/sticker-mule-software-engineer-backend/

https://jobs.ashbyhq.com/stickermule/477eed3e-4aae-46e6-a8ab-0646dbfb11cd/application

https://weworkremotely.com/

https://remoteok.com/remote-jobs/remote-web3-fullstack-engineer-flood-847400

# 2024-7-16 0 | 0 W

Get-Content input | node vj.js


# 2024-7-15 0 | 0 W

```bash
export CFLAGS="$CFLAGS -fuse-ld=lld"
export CXXFLAGS="$CXXFLAGS -fuse-ld=lld"
export RUSTFLAGS="-C link-arg=-fuse-ld=lld"

$env:CFLAGS = "$env:CFLAGS -fuse-ld=lld"
$env:CXXFLAGS = "$env:CXXFLAGS -fuse-ld=lld"
$env:RUSTFLAGS = "-C link-arg=-fuse-ld=lld"
```

https://github.com/southliu/react-admin


# 2024-7-12 0 | 0 W

git remote set-url origin http://git.tanmeng.org/tannal/exdraw.git

.\vcpkg install imgui[glfw-binding,opengl3-binding] --triplet x64-windows

.\vcpkg update
.\vcpkg upgrade
.\vcpkg remove --outdated
.\vcpkg install glfw3 --triplet x64-windows
.\vcpkg install glad --triplet x64-windows
.\vcpkg install imgui --triplet x64-windows

# 2024-6-6 0 | 0 W

2D compositing using 3D video card hardware like desktop machines had started doing

Dom is used for websites.

React make the dom useful for building web applications

# 2024-6-5 0 | 0 W


pnpm store prune
pnpm store path

web windows android macos ios and embeded systems


2018/2017/2016

2019

go build -ldflags=-w .\cmd\esbuild\

.\esbuild.exe --bundle app.jsx --outfile=dist/app.js --loader:.js=jsx --loader:.css=css --format=esm --platform=browser --allow-overwrite

adb push *.rar /sdcard/Alarms/
for %F in (*.rar) do adb push "%F" /sdcard/Alarms/

adb connect 192.168.70.112  :5555

# 2024-6-4 0 | 0 W

curl -X POST http://localhost:8000/create-order -H "Content-Type: application/json" -d '{
    "user_id": 1000000,
    "order_type": 4,
    "type": "ask",
    "price": 100,
    "volume": 150,
    "buying_pair": "usd",
    "selling_pair": "btc"
}'



# 2024-6-3 0 | 0 W


export JAVA_TOOL_OPTIONS+=" -Djava.net.useSystemProxies=true"

export JAVA_HOME="/c/Program Files/Microsoft/jdk-17.0.10.7-hotspot/"

export PATH="/c/Program Files/Microsoft/jdk-17.0.10.7-hotspot/bin":$PATH

export PATH=/c/Users/tannal/Downloads/apache-ant-1.10.14-bin/apache-ant-1.10.14/bin:$PATH

Get-Content .env | ForEach-Object {
    $line = $_
    if ($line -match '^(.*)=(.*)$') {
        $key = $matches[1]
        $value = $matches[2]
        Set-Item -Path "env:$key" -Value $value
    }
}

github.com/gofiber/

pg_prewarm
extension can write the current cache state to disk and then restore it after the
server restart
v8 snapshot

ANALYZE big;
SELECT relname, relfilenode, relpages
FROM pg_class
WHERE relname IN ('big', 'big_pkey');

./pg_ctl -D data -l logfile restart


BEGIN;
DECLARE c CURSOR FOR SELECT * FROM cacheme;
FETCH c;


./psql -d test -f ../../contrib/pg_buffercache/pg_buffercache.sql

CREATE EXTENSION pg_buffercache;

CREATE TABLE cacheme(
id integer
) WITH (autovacuum_enabled = off);

INSERT INTO cacheme VALUES (1);


CREATE FUNCTION buffercache(rel regclass)
RETURNS TABLE(
bufferid integer, relfork text, relblk bigint,
isdirty boolean, usagecount smallint, pins integer
) AS $$
SELECT bufferid,
CASE relforknumber
WHEN 0 THEN 'main'
WHEN 1 THEN 'fsm'
WHEN 2 THEN 'vm'
END,
relblocknumber,
isdirty,
usagecount,
pinning_backends
FROM pg_buffercache
WHERE relfilenode = pg_relation_filenode(rel)
ORDER BY relforknumber, relblocknumber;
$$ LANGUAGE sql;


git revert e504c941157b5b33b254a331d73d7e473c5b92ae d6963c0c3a93fb97faa197e224b177ca02c308f9

git revert d6963c0c3a93fb97faa197e224b177ca02c308f9

git checkout c5f567 -- file1/to/restore file2/to/restore

git reset to commit

git remote set-url origin http://git.tanmeng.org/tannal/springboot-microservices.git

.\mvnw.cmd clean install -X

set MAVEN_OPTS=-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=8000
$env:MAVEN_OPTS="-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=8000 -Djava.net.useSystemProxies=true"
$env:MAVEN_OPTS="-Djava.net.useSystemProxies=true"

https://aras-p.info/

.\mvnw.cmd dependency:purge-local-repository -DactTransitively=false -DreResolve=false  -Djava.net.useSystemProxies=true

.\mvnw.cmd -Djava.net.useSystemProxies=true spring-boot:run

.\mvnw.cmd spring-boot:run -Dspring-boot.run.jvmArguments="-agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=0.0.0.0:5005"
.\mvnw.cmd spring-boot:run -Drun.jvmArguments="-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=8000"

Fun fact spring is owned by vmware now.

Pixar Animation Studios

Binary Protocols vs Text Protocols

Bert Bos
Maciej Stachowiak

git remote set-url origin http://git.tanmeng.org/tannal/web-books.git

typographic

免费社区，付费咨询、培训

main process
renderer process

electron 23 26 28 30

adb exec-out screencap -p > screenshot.png && clip < screenshot.png

adb exec-out screencap -p > screen.png

screencap -p /sdcard/screen.png

# 2024-6-2 0 | 0 W

adb shell
screencap

Android Security Internals Author
https://github.com/nelenkov

https://www.bytezonex.com/
https://blog.xzr.moe/

https://www.dre.vanderbilt.edu/~schmidt/courses.html
Android Development
https://www.dre.vanderbilt.edu/~schmidt/cs282/PDFs/

vold
lmkd
vold
https://cs.android.com/android/platform/superproject/+/master:system/logging/logd/main.cpp;l=76

git remote set-url origin http://git.tanmeng.org/tannal/springboot-backend.git

git branch -D origin/master --remote
git branch --unset-upstream
git push --set-upstream origin main
git push -d origin master

curl -v -X POST http://localhost:8383/api/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email": "tannal2409@gmail.com", "password": "tannal"}'

.\mvnw.cmd spring-boot:run

$env:ELECTRON_ENABLE_LOGGING=1

export PATH=C:/Users/tannal/Downloads/w64devkit-1.21.0/w64devkit/bin/:$PATH

%HOMEDRIVE%%HOMEPATH%\.npmrc

https://github.com/sxgan-code/zoey-music-client.git

pnpm store prune

vec![1, 2, 3, 4]
array
string &str

i32 ui32 ... number
float double
rust-project.json


cargo install --git https://github.com/ekzhang/sshx sshx

# 2024-6-1 0 | 0 W

Get-Content -Path "browser_session_description.txt" | powershell -Command "& {cargo run --release}"

http://localhost:8090/control/get?room=movie

chrome.exe --disable-web-security --user-data-dir

<script src="flv.min.js"></script>
<video id="videoElement"></video>
<script>
    if (flvjs.isSupported()) {
        var videoElement = document.getElementById('videoElement');
        var flvPlayer = flvjs.createPlayer({
            type: 'flv',
            url: 'http://example.com/flv/video.flv'
        });
        flvPlayer.attachMediaElement(videoElement);
        flvPlayer.load();
        flvPlayer.play();
    }
</script>node_modules\.pnpm\flv.js@1.6.2\node_modules\flv.js\dist\flv.js

pnpm install --save flv.js

pnpm i @types/reflv

ffmpeg -re -i demo.flv -c copy -f flv rtmp://localhost:1935/live/4evfaMkX4H3Y2obcD2ftf6AdCVcXYq4BcSRHFwT1b3Ijiwmt

http://127.0.0.1:7001/live/movie.flv

gem install bundler -v 2.4.0 --source https://gems.ruby-china.com/

gem install websocket-driver -v '0.6.5' --source 'https://rubygems.org/'

https://rubygems.org/gems/bundler/versions

x64 msvcrt

Command Prompt: cmd or cmd.exe
PowerShell: powershell or powershell.exe
File Explorer: explorer or explorer.exe
Control Panel: control or control.exe
Task Manager: taskmgr or taskmgr.exe
Registry Editor: regedit or regedit.exe
Device Manager: devmgmt.msc
Services: services.msc
Event Viewer: eventvwr.msc
Computer Management: compmgmt.msc
Disk Management: diskmgmt.msc
System Configuration: msconfig
Run dialog itself: shell:AppsFolder

perfmon

winget install --id=RubyInstallerTeam.Ruby.3.1  -e
winget uninstall --id=RubyInstallerTeam.Ruby.3.1  -e
winget install -e --id RubyInstallerTeam.Ruby.2.6
gem install bundler -v 2.4.0

$env:PATH += ";$(Get-Location)\node_modules\.bin"

pnpm install --save-dev ts-node nodemon

$env:NODE_OPTIONS="--openssl-legacy-provider"

$env:TS_NODE_PROJECT="webpack-tsconfig.json"

AKS algorithm, the KMP algorithm, and the LLL algorithm, I shall
call it the CVM algorithm in the present note.

Charles P. Thacker
Robert M. Metcalfe
David Boggs

# 2024-5-31 0 | 0 W

basename /foo/bar/baz
git worktree list

http://localhost:8383/swagger-ui.html

keys *
flushall

.\mvnw.cmd -pl kafka-ui-apti -am spring-boot:run

https://myaccount.google.com/apppasswords

pnpm i ag-grid-community

.\mvnw.cmd spring-boot:run

.\gradlew build
.\gradlew bootRun

Android.bp and Android.mk
ndk build systems

Bionic glibc

https://bbs.kanxue.com/

https://github.com/Tencent/libpag.git
libpag

I believe bytevc1 is TikTok/ByteDance's version of h265/hevc1.
That's a newer codec, and it needs less space for the same quality

腾讯的播放器SDK

userscript

cartesian coordinates
center (0, 0)

BUILDING TOOLS
WebAssembly

Networking
Predictable performance. Tiny resource footprint. Rock-solid reliability. Rust is great for network services.

WORKING ON SERVERS
Embedded

STARTING WITH EMBEDDED

# 2024-5-30 0 | 0 W

https://gitcode.com/

bilibili app
https://github.com/libp2p
https://github.com/bilibili/ijkplayer
OpenMAX

tc qdisc add dev ens160 root netem delay 600ms
adb connect 192.168.43.1

$env:LD_TRACE_LOADED_OBJECTS=1
export LD_TRACE_LOADED_OBJECTS=1
unset LD_TRACE_LOADED_OBJECTS

https://career.arcsoft.com.cn/intern/jobs

https://github.com/rust-mobile
https://github.com/rust-embedded
https://github.com/gfx-rs/

bool QtiMapper::ValidDescriptor(const BufferDescriptorInfo_2_1 &bd) {
  if (bd.width == 0 || bd.height == 0 || (static_cast<int32_t>(bd.format) <= 0) ||
      bd.layerCount <= 0) {
    return false;
  }

  return true;
}
    4080:	6808      	ldr	r0, [r1, #0]
    4082:	b148      	cbz	r0, 4098 <_ZN6vendor3qti8hardware7display6mapper4V1_014implementation9QtiMapper15ValidDescriptorERKN7android8hardware8graphics6mapper4V2_17IMapper20BufferDescriptorInfoE@@Base+0x18>
    4084:	6848      	ldr	r0, [r1, #4]
    4086:	b138      	cbz	r0, 4098 <_ZN6vendor3qti8hardware7display6mapper4V1_014implementation9QtiMapper15ValidDescriptorERKN7android8hardware8graphics6mapper4V2_17IMapper20BufferDescriptorInfoE@@Base+0x18>
    4088:	68c8      	ldr	r0, [r1, #12]
    408a:	2801      	cmp	r0, #1
    408c:	db04      	blt.n	4098 <_ZN6vendor3qti8hardware7display6mapper4V1_014implementation9QtiMapper15ValidDescriptorERKN7android8hardware8graphics6mapper4V2_17IMapper20BufferDescriptorInfoE@@Base+0x18>
    408e:	6888      	ldr	r0, [r1, #8]
    4090:	2800      	cmp	r0, #0
    4092:	bf18      	it	ne
    4094:	2001      	movne	r0, #1
    4096:	4770      	bx	lr
    4098:	2000      	movs	r0, #0
    409a:	4770      	bx	lr

goodix fingerprint
https://www.goodix.com/en/about_goodix/careers/social

aarch64-linux-gnu-objdump -s -d I

npm i supabase --save-dev

cargo apk run --example mason_android -p xilem

curl -X POST http://localhost:8888/api/v1/auth/register \
     -H "Content-Type: application/json" \
     -d '{"email": "tannal2409@gmail.com", "password": "password"}'

curl -X POST http://localhost:8888/api/v1/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email": "tannal2409@gmail.com", "password": "password"}'

xh --offline post localhost:8888/api/v1/auth/register email=tannal2409@gmail.com password=password
xh post localhost:8888/api/v1/auth/register email=tannal2409@gmail.com password=password

layout render engine js engine
multimedia video audio
database & storage systems
operating systems and

embeded arm linux rtos https://www.linaro.org/careers/

甲硝唑口颊片

git log --graph

https://pldb.io/concepts/rust.html

CREATE ROLE replica REPLICATION LOGIN PASSWORD '123456';
vim data/pg_hba.conf

host   goshop      ubuntu       0.0.0.0/0          md5
host   realtime    ubuntu       0.0.0.0/0          md5

./psql -U ubuntu -w -d postgres
./psql -U ubuntu -w -d realtime
./psql -U ubuntu -w -d test

create database goshop;
create database async_task_service;
create database realtime;
create database order-db;
vim data/postgresql.conf


pkill postgres
./pg_ctl -D data -l logfile start
./psql -d goshop

git log -S A -p

rebase then squashing commits into one commit.

edit the same line

git reset --soft HEAD~1

browsersync

git branch -a
entry -> dependency graph -> loaders -> multiple/single output

js
image
markdown
text file
fonts
svg
html
css/sass/less/scss/tailwindcss

framework loader

git show 0f2c700e64e904875a514372311ebfeedda5c35d
git reflog

-0600

focus on content, not form or logic.

logic and rational is simply computation.

git merge master

best common ancestor git merge

git log --oneline
git log --parents

ls .git/refs/heads/

git config --add fem.git "would"

git config --unset

git config --get-regexp user

tree 2fbdfd9d957f4dea1b6ccbd370aac46ec1233720
parent b85a5111400c9a9692bad187c58ba8ca5bdfc545

git store the whole snapshot of the source tree. one commit by one commit.

git
svn
mercurial

git cat-file -p 2ab7c824ccce89c51c7ddddf397c778f160cb157

git clone https://git.kernel.org/pub/scm/git/git.git

d-----         2024/4/13     20:54                hooks
d-----         2024/4/13     20:54                info
d-----         2024/4/13     20:54                logs
d-----         2024/5/29     22:12                objects
d-----         2024/4/13     20:54                refs
-a----         2024/4/13     20:54            298 config
-a----         2024/4/13     20:54             73 description
-a----         2024/5/29     22:12           1258 FETCH_HEAD
-a----         2024/4/13     20:54             21 HEAD
-a----         2024/5/29     22:21          28552 index
-a----         2024/5/29     22:12             41 ORIG_HEAD
-a----         2024/4/13     20:54           1201 packed-refs

# 2024-5-29 0 | 0 W

https://datatracker.ietf.org/doc/html/rfc7234#section-3

1860735973

$env:https_proxy='http://192.168.43.1:7890'

.\mvnw.cmd install -DskipTests

2024 6.5 newcoder

# 2024-5-28 0 | 0 W

.\gitea.exe

```

custom/app.ini

APP_NAME = Gitea: Git with a cup of tea
RUN_USER = tannal
WORK_PATH = C:\Users\tanna\tannalwork\projects\gitea
RUN_MODE = prod

[packages]
ENABLED = true

[migrations]
ALLOW_LOCALNETWORKS = true

[database]
DB_TYPE = sqlite3
HOST = 127.0.0.1:3306
NAME = gitea
USER = gitea
PASSWD =
SCHEMA =
SSL_MODE = disable
PATH = C:\Users\tanna\tannalwork\projects\gitea\data\gitea.db
LOG_SQL = false

[repository]
ROOT = C:/Users/tanna/tannalwork/projects/gitea/data/gitea-repositories


[server]
SSH_DOMAIN = git.tanmeng.org
DOMAIN = git.tanmeng.org
APP_DATA_PATH = C:\Users\tanna\tannalwork\projects\gitea\data

DISABLE_SSH = false
START_SSH_SERVER = true
SSH_PORT         = 22
SSH_LISTEN_PORT  = 22
BUILTIN_SSH_SERVER_USER = tannal

LFS_START_SERVER = true
LFS_JWT_SECRET = z0TpyEc1hPmiASwmOtEuRRieeb_L0iKEj1kW79mB8lM
OFFLINE_MODE = true
PROTOCOL  = http
ROOT_URL  = http://git.tanmeng.org/
HTTP_PORT = 3000
CERT_FILE = C:\Users\tanna\tannalwork\projects\gitea\cert.pem
KEY_FILE  = C:\Users\tanna\tannalwork\projects\gitea\key.pem
LFS_START_SERVER = true


[lfs]
PATH = C:/Users/tanna/tannalwork/projects/gitea/data/lfs

[mailer]
ENABLED = false

[service]
REGISTER_EMAIL_CONFIRM = false
ENABLE_NOTIFY_MAIL = false
DISABLE_REGISTRATION = false
ALLOW_ONLY_EXTERNAL_REGISTRATION = false
ENABLE_CAPTCHA = false
REQUIRE_SIGNIN_VIEW = false
DEFAULT_KEEP_EMAIL_PRIVATE = false
DEFAULT_ALLOW_CREATE_ORGANIZATION = true
DEFAULT_ENABLE_TIMETRACKING = true
NO_REPLY_ADDRESS = noreply.localhost

[openid]
ENABLE_OPENID_SIGNIN = true
ENABLE_OPENID_SIGNUP = true

[cron.update_checker]
ENABLED = false

[session]
PROVIDER = file

[log]
MODE = console
LEVEL = info
ROOT_PATH = C:/Users/tanna/tannalwork/projects/gitea/log

[repository.pull-request]
DEFAULT_MERGE_STYLE = merge

[repository.signing]
DEFAULT_TRUST_MODEL = committer

[security]
INSTALL_LOCK = true
INTERNAL_TOKEN = eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJuYmYiOjE3MTE5NTIxNDZ9.psNFatTzHbZ8IZ0EBg_M5sJeIZvY4anxddWUfcypm00
PASSWORD_HASH_ALGO = pbkdf2

[oauth2]
JWT_SECRET = 9x2jyh43MEPTfhbNBVPhoKdCfa5Kg4wTkAt9Ewk8wcE

```

$env:JAVA_HOME='C:\Program Files\Microsoft\jdk-11.0.22.7-hotspot'
$env:JAVA_HOME='C:\Program Files\Microsoft\jdk-17.0.10.7-hotspot'

$ git clone https://github.com/reactor/reactor-netty.git
$ cd reactor-netty
$ ./gradlew build

mvn clean install

$env:https_proxy='http://192.168.43.1:7890'

rustup target add aarch64-linux-android

$env:ANDROID_HOME="C:\Users\tannal\AppData\Local\Android\Sdk"
$env:ANDROID_NDK_ROOT='C:\Users\tannal\AppData\Local\Android\Sdk\ndk\26.1.10909125'

cargo search cargo-apk

adb connect 192.168.129.148:5555
adb disconnect 192.168.129.148:5555

cargo run -p with_winit

https://developer.android.com/studio/intro/update

https://alternativeto.net/software/ncdu/?platform=windows


# 2024-5-27 0 | 0 W

# 2024-5-21 0 | 0 W

# 2024-5-20 0 | 0 W

# 2024-5-19 0 | 0 W

# 2024-5-18 0 | 0 W

taplo: A TOML toolkit written in Rust


# 2024-5-17 0 | 0 W

Input Method Editor

cargo install --git https://github.com/ducaale/xh

`//go:generate` is far worse than C's macros

Democracy or not democracy, this is a question.

If a language is to change over time, this specification or
implementation must change. Somebody has to decide how changes will
be made. All successful languages have a small set of people who make
the final decisions. Many people will provide input to this decision,
but no successful language--indeed, no successful free software
project of any sort--is a democracy. Successful languages pay
attention to what people want, but to change the language according to
what most people want is, I believe, a recipe for chaos and
incoherence. I believe that every successful language must have a
coherent vision that is shared by a relatively small group of people.
by Ian Lance Taylor

Bram Moolenaar

C++ Java Go Rust JS/TS Python

backtracking pattern-matching problem

Wasmtime
Wasmtime is a fast, secure and standards compliant runtime for WebAssembly, configurable to support a wide range of deployment environments and which provides a rich set of APIs for interacting with that host environment through the WASI standard. Wasmtime serves as the base layer for other hosts.

Cranelift
Cranelift is a production-ready low-level retargetable code generator, usable as a back-end for both WebAssembly and non-WebAssembly deployments. It’s incorporated in Wasmtime for both JIT and AOT compilation, and is also used as an experimental backend for the Rust compiler.

WAMR
The WebAssembly Micro Runtime (WAMR) is a lightweight, standalone, interpreter-based WebAssembly runtime with small footprint, high performance and highly configurable features. It is especially well suited for embedded or similarly resource constrained environments (e.g., Internet of Things).

Javy
Javy is a JavaScript-to-WebAssembly toolchain designed to execute JavaScript on WebAssembly. Based on the QuickJS JavaScript engine, it prioritizes generating compact and efficient WebAssembly modules.

# 2024-5-16 0 | 0 W

git clone https://sourceware.org/git/valgrind.git
cd valgrind
./autogen.sh
./configure --prefix=/opt/valgrind
make
make install

https://ai.stanford.edu/~kzliu/

asan
https://github.com/google/sanitizers/wiki/AddressSanitizer

https://github.com/ristew

hci_uart: This is likely the UART HCI driver, which provides the interface for Bluetooth over UART.
btqca: This might be a driver for Qualcomm Atheros Bluetooth chipsets.
btrtl, btbcm, btintel: These are Bluetooth HCI protocol drivers for various Bluetooth chipsets.

https://github.com/orgs/KDE
https://github.com/GNOME

gitlab.xfce.org

Cinnamon Desktop, fork of GNOME LinuxMint
https://github.com/mate-desktop

http://bayleshanks.com


https://www-users.cse.umn.edu/~kauffman/4061/schedule.html

wasm inside outside browser 2017
typst 2022
linbender 2020
yjs 2014
y-crdt 2020

# 2024-5-15 0 | 0 W

git clone https://github.com/bytecodealliance/wasm-micro-runtime.git

aarch64-linux-gnu-as -o fmadd.o fmadd.s
aarch64-linux-gnu-ld -o fmadd fmadd.o -lc


How could you know that the idea/implementation decades ago still useful/best today?
We need to constantly reinvent the wheels.

pnpm install chart.js


wasm bytecodealliance
Wasmtime, Wasmer, WAMR, and Wasmi
OCamlPro/owi

typst y-crdt

Linebender

# 2024-5-14 0 | 0 W

sudo apt-get update

sudo apt-get install -y grpc++ protobuf-compiler pkg-config

mort96

https://mort.coffee/home/clang-compiler-hacking/

LLVM_PARALLEL_LINK_JOBS

https://github.com/cksystemsgroup

https://github.com/tanujkhattar

# 2024-5-13 0 | 0 W


sudo apt install build-essential cmake libsndfile1-dev libfftw3-dev \
libvorbis-dev libogg-dev libmp3lame-dev libasound2-dev libjack-jackd2-dev \
libsamplerate0-dev libsdl2-dev stk libfluidsynth-dev portaudio19-dev \
libfltk1.3-dev libxinerama-dev libxft-dev libgig-dev git perl libxml2-utils \
libxml-perl liblist-moreutils-perl qtbase5-dev qtbase5-private-dev \
qttools5-dev-tools qttools5-dev libqt5x11extras5-dev libx11-xcb-dev \
libxcb-keysyms1-dev libxcb-util0-dev

git clone git://gcc.gnu.org/git/gcc.git
git clone https://mirrors.tuna.tsinghua.edu.cn/git/gcc.git

sudo apt install -y qtcreator qtbase5-dev qt5-qmake cmake
sudo apt install -y qtbase5-dev libqt5x11extras5-dev  qt5-x11embed-dev

git clone https://github.com/LMMS/lmms

/opt/llvm/bin/clang++ fib.cc -std=c++2b -o fib

cmake -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug'

export LD_LIBRARY_PATH=./
export PATH=./:$PATH
git clone https://gitlab.gnome.org/GNOME/qjs

git clone https://github.com/pgadmin-org/pgadmin4

javac jni.java -h .

g++ -g -shared -I/usr/lib/jvm/java-17-openjdk-arm64/include/ -I/usr/lib/jvm/java-17-openjdk-arm64/include/linux/ jni.cpp -o jni.so

# 2024-5-12 0 | 0 W



# 2024-5-11 0 | 0 W


git clone https://chromium.googlesource.com/angle/angle.git
gclient sync

var embed = document.querySelector('embed')
var allowScrolling = true
window.addEventListener('keydown', function(e) {
  // If user scrolls, disable automatic scrolling temporarily
  if(e.key === 'j') {
      allowScrolling = !allowScrolling;
      alert(allowScrolling);
  }
});

setInterval(() => {
  scrollToRandomPercentage()
}, 1000 * 4)

function scrollToRandomPercentage() {
  if(allowScrolling) {
    // Generate a random percentage between 0 and 1
    var randomPercentage = Math.random();

    console.log(embed.scrollHeight, window.innerHeight)
    // Get the total height of the document
    var totalHeight = embed.scrollHeight - window.innerHeight;

    // Calculate the position to scroll to
    var scrollTo = randomPercentage * totalHeight;

    // Scroll to the calculated position
    embed.scrollTo({
      top: scrollTo,
      behavior: 'instant' // Smooth scrolling
    });
  }
}

export CC="riscv64-linux-gnu-gcc"
export CXX="riscv64-linux-gnu-g++"

export CC="clang"
export CXX="clang++"


cmake -G Ninja -B riscv -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug'


LLVM_DIR
cmake -G Ninja -B host -DLT_LLVM_INSTALL_DIR=/opt/llvm-17/ -DCMAKE_EXPORT_COMPILE_COMMANDS=ON . -DClang_DIR=/opt/llvm-17/lib/cmake/clang/

cmake --build host


./mach static-analysis check --outgoing


g++ -c src/*.cpp -std=c++14 -O3 -Wall -m64 -I include -I C:/SDL2-w64/include && g++ *.o -o bin/release/main -s -lmingw32 -lSDL2main -lSDL2 -lSDL2_image -lSDL2_ttf -lSDL2_mixer && start bin/release/main

involves:drom
involves:richardxia
involves:seldridge
involves:aswaterman
involves:kito-cheng
involves:youngar
involves:mshockwave
involves:azidar
involves:furuame
involves:4vtomat
involves:akashkolliparas5
involves:SiFiveHolland

# 2024-5-10 0 | 0 W

https://gitlab.kitware.com/cmake/cmake

sudo apt install complexity
complexity --histogram --score --thresh=7  .

export XEPHYR_PAUSE=10000
Xephyr :1 -ac -screen 800x600 &
DISPLAY=:1 out/Default/chrome

git clone https://github.com/google/perf_data_converter.git

perf record -g -p 78608
pprof -web src/out/Release/chrome

go install github.com/google/pprof@latest

sudo perf record -F 99 -p 78608 -g -- sleep 30
sudo perf record --call-graph dwarf -F 99 -p `pgrep -n repl` -g -- sleep 30
sudo perf script > ./out.test01
$P/FlameGraph/stackcollapse-perf.pl < out.test01 | $P/FlameGraph/flamegraph.pl > out.test01.svg
handle all nostop

C:/Program Files/Microsoft/jdk-11.0.22.7-hotspot/bin/java.exe

thinking slows you down, you need to be fast.

Set-Service   ssh-agent -StartupType Automatic
Start-Service ssh-agent
ssh-add key.txt

https://planet.igalia.com/

https://packages.ubuntu.com/focal/curl

SkGradientShader::
cc::PaintFlags::DrawToSk
cc::PaintShader
BoxFragmentPainter
PaintLayerPainter
FramePainter
...
blink::LocalFrameView::PaintFrame
...
cc::ProxyMain::BeginMainFrame

# 2024-5-9 0 | 0 W

https://toji.github.io/webgpu-test/


Simon Zünd

Go to chrome://flags
Search "Preferred Ozone platform"
Set it to "Wayland"
Restart

memory management in application (only allocate, no free, we have gc)
memory management in openjdk/cpython/v8/blink/webkit/ automatic
memory management c/c++ (nothing)
memory management in os (alloc, free) manual

# 2024-5-8 0 | 0 W

gcc -o sdl2 test.cpp $(pkg-config --cflags --libs sdl2)


sudo apt install libsdl2-image-dev libsdl2-mixer-dev

sudo mkdir -p /usr/lib/x86_64-linux-gnu/cmake/sdl2_image/

sudo vim /usr/lib/x86_64-linux-gnu/cmake/sdl2_image/sdl2_image-config.cmake

set(prefix "/usr")
set(exec_prefix "${prefix}")
set(libdir "${prefix}/lib/x86_64-linux-gnu")
set(SDL2_IMAGE_PREFIX "/usr")
set(SDL2_IMAGE_EXEC_PREFIX "/usr")
set(SDL2_IMAGE_INCLUDE_DIRS "${prefix}/include/SDL2_image")
set(SDL2_IMAGE_LIBRARIES "-lSDL2_image")


sudo mkdir -p /usr/lib/x86_64-linux-gnu/cmake/sdl2_mixer/

sudo vim /usr/lib/x86_64-linux-gnu/cmake/sdl2_mixer/sdl2_mixer-config.cmake


set(prefix "/usr")
set(exec_prefix "${prefix}")
set(libdir "${prefix}/lib/x86_64-linux-gnu")
set(SDL2_mixer_PREFIX "/usr")
set(SDL2_mixer_EXEC_PREFIX "/usr")
set(SDL2_mixer_INCLUDE_DIRS "${prefix}/include/SDL2_mixer")
set(SDL2_mixer_LIBRARIES "-lSDL2_mixer")

git-webkit pr --overwrite

# 2024-5-7 0 | 0 W

dnf install dnf-plugins-core
dnf copr enable vbatts/bazel
dnf install bazel4
dnf install bazel5
dnf install bazel7

sudo tee /etc/yum.repos.d/bazel.repo <<EOF
[bazel]
name=Bazel
baseurl=https://bazel.build/repos/yum/stable/el7/x86_64/
enabled=1
gpgcheck=1
gpgkey=https://bazel.build/bazel-release.pub.gpg
EOF



# 2024-5-6 0 | 0 W


git clone https://github.com/mongodb/mongo

python3 -m pip install 'poetry==1.5.1'
python3 -m poetry install --no-root --sync

libstemmer_c/mkinc.mak

dnf --enablerepo=devel install nasm
dnf --enablerepo=devel install yasm

https://timsong-cpp.github.io/cppwp/#expr

sudo dnf install lld ccache

repoquery -l ncurses-compat-libs.x86_64

yum install ncurses-devel gnutls-devel
yum install

if the problem happens, it must happens recently if there is people.
If a problem haapens and it stays for a long time, that means nobody is doing what you do now?

people want js running out of browser and don't care whether it's

frontend developer want to download thirdparty code from the internet and bundle it.

while doesn't care about whether it's d8 jsc or node or deno or bun.
node is successful beacuse at that time it's a good enough satisify the need.
node may not be the best(e.g performance) , or the only choice. but people doesn't need so much, and it's good enough.


cargo install --git https://github.com/evmar/n2 --force

objdump -TC ./build/libtvm.so | grep tvm

addr2line 0000000004fb52d0 -e ./build/libtvm.so

tree -f -I "bin|unitTest" -P "*.so" build/

tree -f -I "bin|unitTest" -P "*.[ch]|*.[ch]pp." build/


This is all the computers is going to be.
It's obvious.

ln -sfn /root/.cargo/bin/n2 /root/.cargo/bin/ninja
ln -s /root/.cargo/bin/n2 /root/.cargo/bin/ninja

sudo dnf update
sudo dnf groupinstall -y "Development Tools"
sudo dnf install -y python-devel ncurses-compat-libs zlib-devel cmake libedit-devel libxml2-devel


mkdir build
cp cmake/config.cmake build


cmake -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug'


# 2024-5-5 0 | 0 W

qemu-aarch64 -L /home/tannal/tannalwork/projects/buildroot/output/host/aarch64-buildroot-linux-gnu/sysroot  WebKitBuild/JSCOnly/Debug/bin/jsc

export PATH=$PATH:/home/tannal/tannalwork/projects/buildroot/output/host/lib

sudo apt install libicu-dev

export BR2_HOST_DIR="/home/tannal/tannalwork/projects/buildroot/output/host/"
export CROSS_COMPILE="$(basename $(cat ${BR2_HOST_DIR}/usr/share/buildroot/toolchainfile.cmake|grep CMAKE_CXX_COMPILER|awk -F'"' '{print $2}')|sed "s/g++$//g")"
export PATH="${BR2_HOST_DIR}/usr/bin:${PATH}"
export CC="/home/tannal/tannalwork/projects/buildroot/output/host/usr/bin/aarch64-buildroot-linux-gnu-gcc"
export CXX="/home/tannal/tannalwork/projects/buildroot/output/host/usr/bin/aarch64-buildroot-linux-gnu-g++"

export BUILD_JSC_ARGS="--cmakeargs=-DCMAKE_TOOLCHAIN_FILE=/home/tannal/tannalwork/projects/buildroot/output/host/usr/share/buildroot/toolchainfile.cmake"
Tools/Scripts/build-jsc --jsc-only --debug

BR2_USE_MMU=y
BR2_TOOLCHAIN_BUILDROOT_GLIBC=y
BR2_TOOLCHAIN_BUILDROOT_CXX=y
BR2_GCC_ENABLE_LTO=y
BR2_PACKAGE_HOST_GDB=y
BR2_PACKAGE_HOST_GDB_TUI=y
BR2_PACKAGE_HOST_GDB_PYTHON=y
BR2_PACKAGE_HOST_GDB_SIM=y
BR2_TARGET_GENERIC_ROOT_PASSWD="jsc"
BR2_TARGET_GENERIC_GETTY_PORT="ttyS0"
BR2_SYSTEM_DHCP="eth0"
BR2_TARGET_TZ_INFO=y
BR2_TARGET_LOCALTIME="America/Los_Angeles"
BR2_PACKAGE_BUSYBOX_SHOW_OTHERS=y
BR2_PACKAGE_BZIP2=y
BR2_PACKAGE_BINUTILS=y
BR2_PACKAGE_BINUTILS_TARGET=y
BR2_PACKAGE_DIFFUTILS=y
BR2_PACKAGE_FINDUTILS=y
BR2_PACKAGE_LIBTOOL=y
BR2_PACKAGE_MAKE=y
BR2_PACKAGE_PATCH=y
BR2_PACKAGE_SED=y
BR2_PACKAGE_TREE=y
BR2_PACKAGE_TAR=y
BR2_PACKAGE_PERL=y
BR2_PACKAGE_ICU=y
BR2_PACKAGE_NTP=y
BR2_PACKAGE_NTP_SNTP=y
BR2_PACKAGE_NTP_NTPDATE=y
BR2_PACKAGE_NTP_NTPDC=y
BR2_PACKAGE_NTP_NTPQ=y
BR2_PACKAGE_NTP_NTPTIME=y
BR2_PACKAGE_NTP_TICKADJ=y
BR2_PACKAGE_DROPBEAR=y
BR2_PACKAGE_BASH=y
BR2_PACKAGE_COREUTILS=y
BR2_PACKAGE_FILE=y
BR2_PACKAGE_SCREEN=y
BR2_PACKAGE_TIME=y
BR2_PACKAGE_WHICH=y
BR2_PACKAGE_HTOP=y
BR2_PACKAGE_UTIL_LINUX=y

make -j $(nproc)

git clone http://git.buildroot.net/buildroot/
support/kconfig/merge_config.sh -n configs/raspberrypi3_64_defconfig /tmp/jsc_buildroot_extraconfig


https://browserbench.org/

sudo perf record --call-graph dwarf -F 99 -p `pgrep -n repl` -g -- sleep 30
sudo perf script > ./graph/out.spidernodestacks01
./stackcollapse-perf.pl < ./graph/out.spidernodestacks01 | ./flamegraph.pl > ./graph/out.spidernodestacks01.svg


cat ~/tannalwork/cans/add.js | ./build/repl

https://opendev.org/openstack

cargo add tokio --feature all

# 2024-5-4 0 | 0 W

sudo perf record --call-graph dwarf -F 99 -p 6415 -g -- sleep 30
sudo perf script > ./graph/out.wasmtimestacks01
./stackcollapse-perf.pl < ./graph/out.wasmtimestacks01 | ./flamegraph.pl > ./graph/out.wasmtimestacks01.svg



Thom HolwerdaThom Holwerda Archive
Nintendo issues DMCA takedown notice against over 8,500 Yuzu emulator repositories
 Thom Holwerda

git clone https://gitlab.com/nakst/essence

sudo apt install gcc-x86-64-linux-gnu
qemu-x86_64 -L /usr/x86_64-linux-gnu/ $CC --sysroot=/usr/x86_64-linux-gnu/  ~/tannalwork/cans/hello.c  -v

export WASI_VERSION=22
export WASI_VERSION_FULL=${WASI_VERSION}.0
wget https://github.com/WebAssembly/wasi-sdk/releases/download/wasi-sdk-${WASI_VERSION}/wasi-sdk-${WASI_VERSION_FULL}-linux.tar.gz
tar xvf wasi-sdk-${WASI_VERSION_FULL}-linux.tar.gz

export WASI_SDK_PATH=`pwd`/wasi-sdk-${WASI_VERSION_FULL}
export CC="${WASI_SDK_PATH}/bin/clang --sysroot=${WASI_SDK_PATH}/share/wasi-sysroot"
$CC ~/tannalwork/cans/hello.c -o hello.wasm


git clone https://www.github.com/titzer/virgil.git

export PATH=$PATH:`pwd`/bin
make

git clone https://www.github.com/titzer/wizard-engine.git

sudo apt install build-essential curl nasm libgmp-dev libmpfr-dev libmpc-dev exuberant-ctags


the good parts
the hacking parts

https://tc39.es/ecma262/#execution-context-stack

106.7 rmb / hour 15 $ / hour 120$ day

120 * 30 = 3600 a month

if A then B doesn't matter

what does it means if A(B) is true(false) matters?
the logical is
what meanings of A and B matters?

the only things that matters is meaning.

export PATH=/usr/aarch64-linux-gnu/:$PATH

ln -sfn /usr/bin/aarch64-linux-gnu-gcc /usr/aarch64-linux-gnu/cc

ln -sfn /run/systemd/resolve/resolv.conf /etc/resolv.conf

qemu-aarch64 -L /usr/aarch64-linux-gnu/ out/arm64.debug/d8

sudo apt install g++-aarch64-linux-gnu gcc-aarch64-linux-gnu

export CC_aarch64_unknown_linux_gnu=aarch64-linux-gnu-gcc
export AR_aarch64_unknown_linux_gnu=aarch64-linux-gnu-ar
export CXX_aarch64_unknown_linux_gnu=aarch64-linux-gnu-g++

cargo build --target aarch64-unknown-linux-gnu

rustup target add aarch64-unknown-none

export CC_aarch64_unknown_none=/home/tannal/Downloads/gcc-arm-9.2-2019.12-x86_64-aarch64-none-elf/bin/aarch64-none-elf-gcc
export CXX_aarch64_unknown_none=/home/tannal/Downloads/gcc-arm-9.2-2019.12-x86_64-aarch64-none-elf/bin/aarch64-none-elf-g++

git branch -d webgl-profile

git cherry-pick

gdb -ex "target remote :6666" ~/tannalwork/qemu-workspace/vmlinux


It was removed quite a while ago, see https://lore.kernel.org/patchwork/patch/391730/ and related discussion here: https://marc.info/?l=linux-kernel&m=137031146932578&w=2. Looks like the way --append is implemented is rather simple: simply by changing the write mode of profiling data to "append", and it doesn't work well with perf report, so they decided to remove it.

There seems to be the option --timestamp-filename of timestamping the output filename, which is potentially useful to batch-sample programs using perf. When doing sampling-based optimization in LLVM, we can then use AutoFDO to convert the profiles into LLVM-readable profiles and use llvm-profdata merge to merge everything.

addr2line

# 2024-5-3 0 | 0 W

involves:mmomtchev

gdb -ex "target remote :6666" ~/tannalwork/qemu-workspace/vmlinux

./usr/gen_initramfs.sh -o ~/tannalwork/projects/kerneldev/initramfs.img ~/tannalwork/projects/kerneldev/root

qemu-system-riscv64 -kernel arch/riscv/boot/Image \
    -initrd initramfs.cpio.gz -nographic \
    -append "console=ttyS0 ip=dhcp" \
    -serial mon:stdio

qemu-system-x86_64 -kernel ~/tannalwork/qemu-workspace/bzImage \
    -initrd /home/tannal/tannalwork/projects/kerneldev/initramfs.img \
    -monitor none \
    -enable-kvm \
    -nographic \
    -monitor none \
    -S -gdb tcp::6666 -append "console=ttyS0 nokaslr ip=dhcp" \
    -m 4G \
    -serial mon:stdio

qemu-system-x86_64 -kernel ~/tannalwork/qemu-workspace/bzImage \
    -initrd /home/tannal/tannalwork/projects/kerneldev/initramfs.img \
    -monitor none \
    -enable-kvm \
    -nographic \
    -monitor none \
    -append "console=ttyS0 nokaslr ip=dhcp" \
    -m 4G \
    -serial mon:stdio

```

cd linux
usr/gen_initramfs.sh -o ./initramfs.img ./root ./cpio_list
```

./usr/gen_initramfs.sh -o ~/tannalwork/projects/kerneldev/initramfs.img ~/tannalwork/projects/kerneldev/root ~/tannalwork/projects/kerneldev/cpio_list

export CROSS_COMPILE=riscv64-linux-gnu-
export DESTDIR="~/tannalwork/projects/linux/box" && make -j22 install

#!/bin/sh

mount -t proc none /proc
mount -t sysfs none /sys
mount -t debugfs none /sys/kernel/debug


ln -sf /dev/null /dev/tty2
ln -sf /dev/null /dev/tty3
ln -sf /dev/null /dev/tty4

echo -e "\nBoot took $(cut -d' ' -f1 /proc/uptime) seconds\n"

sh

qemu-system-riscv64 -kernel arch/riscv/boot/Image \
    -initrd initramfs.img -nographic \
    -append "console=ttyS0"

qemu-system-riscv64 -nographic -machine virt \
     -kernel arch/riscv/boot/Image -append "root=/dev/vda ro console=ttyS0" \
     -drive file=busybox/busybox,format=raw,id=hd0 \
     -device virtio-blk-device,drive=hd0

git clone https://git.busybox.net/busybox
CROSS_COMPILE=riscv64-linux-gnu- make defconfig
CROSS_COMPILE=riscv64-linux-gnu- make -j $(nproc)


make ARCH=riscv CROSS_COMPILE=aarch64-linux-gnu- defconfig
make ARCH=riscv CROSS_COMPILE=aarch64-linux-gnu- -j $(nproc)

make ARCH=riscv CROSS_COMPILE=riscv64-linux-gnu- defconfig
make ARCH=riscv CROSS_COMPILE=riscv64-linux-gnu- -j $(nproc)

riscv64-linux-gnu-gcc

You find a concept, when you know a word(symbol) to refer it.
You understand a concept, when you can come up with a sentences that contains the word(symbol) and with a posiibility of whether it is true or false.
You familar with a concept, when your predicition is good enough to fool other people.

Philip Chimento

106.7 rmb / hour
15 $ / hour

120 $ day

6 months
6 * 30 = 180 * 120 = 21600 / 7000

DXIL
SPIR-V
DXBC

hlsl
https://github.com/MethanePowered/MethaneKit/tree/master/Apps/01-HelloTriangle

glsl
wgsl
s-lang

user defined software

https://www.cs.cmu.edu/~fp/

Can you learn/steal/copy something from this?


# 2024-5-2 0 | 0 W

valid vs useful

https://www.psychologicalscience.org/publications/current_directions

designer
product manager
enginner
researcher

hadoop
Around 5,000 lines of code for HDFS and 6,000 lines of code for MapReduce were factored out of Nutch's initial code.

Linux Kernel
GNU Compiler Collection (GCC)
Mozilla Firefox
Android Open Source Project (AOSP)
Apache Hadoop
OpenStack


self adjusting computations

typescript -> VScode
rust -> Servo
Zig -> Bun
C -> Unix/Linux
Go -> ??? Docker


# 2024-5-1 0 | 0 W

https://search.maven.org/?eh=

Fn+Esc

java -cp hello-world-1.0-SNAPSHOT.jar:C:\Users\tannal\.m2\repository\org\apache\kafka\kafka-clients\3.7.0\kafka-clients-3.7.0.jar -jar hello-world-1.0-SNAPSHOT.jar

C:\Users\tannal\.m2\repository\org\apache\kafka\kafka-clients\3.7.0\kafka-clients-3.7.0.jar

https://repo.maven.apache.org/maven2/org/apache/kafka/kafka-clients/

```
curl --cacert .\tannalwork\projects\elasticsearch\build\distribution\local\elasticsearch-8.15.0-SNAPSHOT\config\certs\http_ca.crt -u elastic:password https://localhost:9200

.\build\distribution\local\elasticsearch-8.15.0-SNAPSHOT\bin\elasticsearch-reset-password -u elastic

```
# 2024-4-30 0 | 0 W


valac
sudo apt install valac-bin valac-0.56-vapi libgtk-4-dev libgee-0.8-dev libadwaita-1-dev


aarch64-unknown-gnu-linux

export PKG_CONFIG_SYSROOT_DIR=/usr/aarch64-linux-gnu/

qemu-system-x86_64 -kernel ./iso/boot/bzImage \
    -initrd initramfs.cpio.gz -nographic \
    -append "console=ttyS0"

mkdir initramfs
mkdir -p initramfs/bin initramfs/sbin initramfs/etc initramfs/proc initramfs/sys initramfs/dev initramfs/usr/bin initramfs/usr/sbin

cp -a busybox-1_36_1/BUSYBOX/* ~/tannalwork/projects/initramfs

chmod +x init

cp -a busybox-1_36_1/BUSYBOX/* ~/tannalwork/projects/initramfs
find . -print0 | cpio --null -ov --format=newc | gzip -9 > ~/tannalwork/qemu-workspace/initramfs.cpio.gz
find . -print0 | cpio --null -ov --format=newc | ping 10.106.146.44 -9 > ~/tannalwork/projects/distro/initramfs.cpio.gz

find . -print0 | cpio --null -ov --format=newc | gzip -9 > ../initramfs.cpio.gz

qemu-system-x86_64 mylinux-core-glibc.iso -m 4G -S -gdb tcp::6666

gdb -ex "target remote :6666" ./linux6.7/vmlinux

nico

ssh-add key.txt

qemu-system-x86_64 -kernel bzImage-debug -initrd basic_initramfs/output/initramfs.igz -serial mon:stdio -hda ./basic_initramfs/output/rootfs -append 'console=ttyS0 root=/dev/sda'

qemu-system-x86_64 \
-serial mon:stdio \
  -kernel bzImage-debug \
  -initrd root.cpio.gz \
  -append "console=ttyS0 quiet rdinit=/init"

-drive file=disk.img,format=raw,index=0,media=disk \
qemu-system-x86_64 \
  -serial mon:stdio \
  -kernel bzImage-debug \
  -initrd root.cpio.gz \
  -append "console=ttyS0 quiet rdinit=/init"

http://csapp.cs.cmu.edu/3e/labs.html

cargo install --git https://github.com/typst/typst --locked typst-cli

import os
os.environ['http_proxy'] = "http://10.90.18.152:7890"
os.environ['https_proxy'] = "https://10.90.18.152:7890"

python -m pip install jupyter
python -m ipykernel install --user --name=tannal

ipython kernel install --user --name=tannal

jupyter-kernelspec uninstall venv
jupyter-kernelspec uninstall tannal

sudo apt install inxi

inxi -Gay

# 2024-4-29 0 | 0 W

sudo apt install -y vulkan-tools libvulkan-dev vulkan-validationlayers-dev spirv-tools libglfw3-dev libglm-dev



git config --global core.untrackedCache false
git config --global core.fsmonitor false
chcp 65001

sudo rm /etc/apt/sources.list.d/lunarg-vulkan-focal.list
sudo rm /etc/apt/sources.list.d/lunarg-vulkan-mantic.list
sudo rm /etc/apt/sources.list.d/lunarg-vulkan-jammy.list

wget -qO - http://packages.lunarg.com/lunarg-signing-key-pub.asc | sudo apt-key add -
sudo wget -qO /etc/apt/sources.list.d/lunarg-vulkan-jammy.list https://packages.lunarg.com/vulkan/lunarg-vulkan-jammy.list
sudo apt update
sudo apt install vulkan-sdk
sudo apt install vulkan-tools

# 2024-4-28 0 | 0 W

SwissTable

https://github.com/apocelipes

cmake -S . -B build -D UPDATE_DEPS=ON -D BUILD_WERROR=ON -D BUILD_TESTS=ON -D CMAKE_BUILD_TYPE=Debug
cmake --build build --config Debug

https://github.com/rabbitmq/rabbitmq-server
sudo apt install elixir

sudo apt install erlang-nox erlang-dev erlang-src
sudo apt install xsltproc xmlto
pipx install simplejson
git clean -xffd
make V=2 FULL=1 2>&1 | tee make.txt

systemProp.http.proxyHost=192.168.43.1
systemProp.http.proxyPort=7890
systemProp.https.proxyHost=192.168.43.1
systemProp.https.proxyPort=7890

pnpm install --save-dev @types/wicg-file-system-access

# 2024-4-27 0 | 0 W

git submodule update --init --recursive

docker ps
docker stop <containerid>
docker rm <containerid>
docker rmi <imageid>

cargo install --git https://github.com/evmar/n2
(installs into ~/.cargo/bin/)

 n2 -C some/build/dir some-target

cmake -G N2 -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug'

cmake -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug'
cmake -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug'

aarch64-linux-gnu-gcc -c boot.S

nasm -f elf64 program.asm -o program.o
ld program.o -o program

objdump -d program

ja foo    # jump near if above, 77 <rel8>
ja foo    # jump short if above, 0f 87 <rel32>
.nops 126
foo: ret

rust-pack trunk
cargo install --locked trunk
trunk serve

https://github.com/search?q=GSoC&type=issues&p=3

git apply -3

git config --global user.name "tannal"
git config --global user.email "tannal2409@gmail.com"

First the stats:

git apply --stat a_file.patch

Then a dry run to detect errors:

git apply --check a_file.patch

Finally, you can use git am to apply your patch as a commit. This also allows you to sign off an applied patch.
This can be useful for later reference.

git am --keep-cr --signoff < a_file.patch


git format-patch -1 --pretty=fuller 3e63d66651ca


curl https://github.com/apple/foundationdb/releases/download/7.1.17/foundationdb-clients_7.1.17-1_amd64.deb -L -o foundationdb-clients_7.1.17-1_amd64.deb
curl https://github.com/apple/foundationdb/releases/download/7.1.17/foundationdb-server_7.1.17-1_amd64.deb -L -o foundationdb-server_7.1.17-1_amd64.deb

sudo dpkg -i foundationdb-clients_7.1.17-1_amd64.deb foundationdb-server_7.1.17-1_amd64.deb

# 2024-4-26 0 | 0 W

winget install -e --id Elastic.Elasticsearch

https://chrome-infra-packages.appspot.com/

The start of the story
The end of the story
The meaningful place in the story.

# 2024-4-25 0 | 0 W

./build/bin/llava -m ggml-model-q5_k.gguf --mmproj mmproj-model-f16.gguf --image path/to/an/image.jpg

https://commondatastorage.googleapis.com/chrome-linux-sysroot/toolchain/f65e4d81b81d19f4354ed1bb22afeb1f3949a446/debian_bullseye_arm64_sysroot.tar.xz

make distclean

https://stackoverflow.com/questions/19162072/how-to-install-the-raspberry-pi-cross-compiler-on-my-linux-host-machine?rq=2

sudo snap install zig --classic --beta

rustup target add aarch64-unknown-linux-gnu
./mach build -t aarch64-unknown-linux-gnu

https://zig.news/kristoff/cross-compile-a-c-c-project-with-zig-3599

https://huggingface.co/jartine/Meta-Llama-3-8B-Instruct-llamafile/resolve/main/Meta-Llama-3-8B-Instruct.Q5_K_M.llamafile?download=true

git --grep=LTO -- Source/JavaScriptCore

.\mvnw.cmd archetype:generate -DgroupId=com.example -DartifactId=hello-world -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false

.\mvnw.cmd package
.\mvnw.cmd clean -pl hello-world
.\mvnw.cmd install -pl hello-world

../gradlew init --type kotlin-application

../gradlew run

https://raytracing.github.io/books/RayTracingInOneWeekend.html

git clone https://github.com/RayTracing/raytracing.github.io.git
cmake -G Ninja -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug'

# 2024-4-24 0 | 0 W

https://www.opentech.fund/

git clone https://github.com/aam/skiaex.git

https://webkit.slack.com/join/shared_invite/zt-c7ze4vec-eW_usHwX7IXHEvDZ2FN5lA#/shared-invite/confirmation-code

# 2024-4-23 0 | 0 W

git clone https://github.com/LekKit/RVVM

Create an empty raw image with fallocate -l 4G rootfs.img

Create a filesystem directly inside it (Yeah, I don't really need partition tables, but you're free to go your own way) with mkfs.ext4 rootfs.img

Mount it somewhere with sudo mount rootfs.img tmp_dir

Extract tarball of my desired distro into FS mount point, for example sudo tar -xvf alpine-sth.tar.gz -C tmp_dir

sudo mount rootfs.img ./build/mnt
sudo unzip debian.zip -d ./build/mnt/
sudo umount rootfs.img

./build/rvvm fw_jump.bin -k linux -i debian.img

sudo mount rootfs.img ./build/mnt

sync

rvvm fw_jump.bin -k linux -i rootfs.img. Lets gooo!


https://ryantrimble.com/

git clone https://github.com/webview/webview.git
Development: sudo apt install libgtk-3-dev libwebkit2gtk-4.0-dev

Production: sudo apt install libgtk-3-0 libwebkit2gtk-4.0-37

export CC=/usr/bin/clang
export CXX=/usr/bin/clang++
cmake -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug'

sudo apt install libjavascriptcoregtk-6.0-dev libblocksruntime-dev
git clone https://github.com/fxfactorial/JavaScriptCore-cpp.git


marcoscaceres
gpuweb
involves:kdashg

# 2024-4-22 0 | 0 W

A readable stream -> A Object
A string -> A Object

export PKG_CONFIG_PATH=/opt/spidermonkey/lib/pkgconfig
export LD_LIBRARY_PATH=/opt/spidermonkey/lib/

cd js/src
mkdir _build
cd _build
../configure --disable-jemalloc --with-system-zlib \
    --with-intl-api --enable-debug --enable-optimize \
    --prefix=/opt/spidermonkey
make -j23
make install  # sudo if necessary


# 2024-4-21 0 | 0 W

https://www.collabora.com/careers.html

Red Hat officially acquired by IBM

https://wanghenshui.github.io/recommend.html

sudo sh -c 'echo 1 >/proc/sys/kernel/perf_event_paranoid'
The files under /proc/sys/ also have the sysctl command for easy access, so you can instead do:

sudo sysctl -w kernel.perf_event_paranoid=1
(though the -w for write seems to be optional). To ensure this is done at boot time create your own /etc/sysctl.d/99-mysettings.conf file with the line

kernel.perf_event_paranoid=1
Choose a filename that will not override existing files in /run/sysctl.d/ and /usr/lib/sysctl.d/. See man sysctl.d.

rustup target add wasm32-unknown-unknown
rustup target add wasm32-wasi
cargo build -Zbuild-std

sudo apt install imagemagick-6.q16

meson setup --wipe build

https://adobe-webplatform.github.io/about/

involves:LeaVerou

# 2024-4-20 0 | 0 W

102nd TC39 meeting (June 11-13, 2024)
Future Frontend 2024 (June 13-14, 2024)
PLDI 2024 (June 24-28, 2024)
JSConf Budapest (June 27-28, 2024)

gdb -ex "target remote <IP address>:9953" -p <pid>

bit per pixels 32 usually
give a position(x, y)
tell the caller the memory address of the data

https://sourceware.org/gdb/current/onlinedocs/gdb.html/TUI-Keys.html#TUI-Keys

involves:Manishearth

git pull
vcpkg update
vcpkg install libvpx:x64-windows-static libyuv:x64-windows-static opus:x64-windows-static aom:x64-windows-static

make LLAMA_CUDA=1 -j16

set substitute-path . ./linux



code can run, easy to use is great.

https://github.com/search?q=involves%3AManishearth+&type=issues&p=2

sudo apt install liblttng-ust-dev
sudo bpftrace -e 'tracepoint:raw_syscalls:sys_enter { @[comm] = count(); }'

git clone https://github.com/brendangregg/FlameGraph.git
profile.py -df -F 99 10 | ./FlameGraph/flamegraph.pl > flamegraph.svg


pmap 78615

vmstat

objcopy -O binary file.elf file.bin

ps --ppid 2 -p 2 -o uname,pid,ppid,cmd,cls

nm vmlinux | grep ksys_read
addr2line -s -f -e vmlinux ffffffff81467fe0
ksys_read
read_write.c:609

# 2024-4-19 0 | 0 W

Install perf (usually available through the linux-tools-common package if not already installed)

Try running perf - it might complain about missing kernel modules, install them too

Run node with perf enabled (see perf output issues for tips specific to Node.js versions)

perf record -e cycles:u -g -- node --perf-basic-prof app.js

Disregard warnings unless they're saying you can't run perf due to missing packages; you may get some warnings about not being able to access kernel module samples which you're not after anyway.

Run perf script > perfs.out to generate the data file you'll visualize in a moment. It's useful to apply some cleanup for a more readable graph

Install stackvis if not yet installed npm i -g stackvis

Run stackvis perf < perfs.out > flamegraph.htm

node --prof-process --preprocess -j isolate*.log > processed.txt

perf record -e cycles:u -g -- ./node_g --perf-basic-prof test.js
perf script > perfs.out
npm i -g stackvis


How to design reliable file systems?

https://www.felixcloutier.com/x86/intn:into:int3:int1


wasm ebpf mlsys go rust mesa graphics web glphy
layout render engine js engine
multimedia video audio
database & storage systems
operating systems and

embeded arm linux rtos https://www.linaro.org/careers/

# 2024-4-18 0 | 0 W

find build -type f -executable
js/bin/

sudo apt install radeontop

./gitea -c './conf/app.ini' admin regenerate hooks

:s/\\/\//g

# 2024-4-17 0 | 0 W

git pull -X theirs origin main

sudo certbot certonly --webroot -w /var/www/example -d example.com -d www.example.com

sudo certbot certonly --standalone  -d git.tanmeng.org -d www.tanmeng.org -d m.tanmeng.org

sudo certbot certonly --standalone -d *.tanmeng.org

winget install --id=EFF.Certbot  -e

# 2024-4-16 0 | 0 W

https://gitlab.freedesktop.org/apinheiro
Alejandro Piñeiro
The guy who give the upstream driver to mesa for Raspberrypi 5
igalian

javac -encoding utf8 Solution.java

So the memory used when calling a function is working memory,

the state of the object is actually acquired by experience, and it's size can be very big.

# 2024-4-15 0 | 0 W

is:issue is:closed reason:completed

cargo add --git https://github.com/servo/html5ever

cargo add --git https://github.com/y-crdt/y-crdt y-crdt

find meanings in partial truth

git pull -X theirs origin main

sudo stackcount-bpfcc -p 3491 -i 2 --debug "*drm_context_switch*"

https://www.historyofcomputercommunications.info/

Meaning is all you need.

if this is posible or not?
if is not possible -> who tried it? where are the attempt?
if is possible -> who did it? how they did it? Can you make it better?

Science depends on the observable consequences of theories, and
biology yields testable predictions. Psychology too leads to testable predictions.


machine code & assembly
B(1969) -> C(1972) -> Go by bell labs folks

Apple folks llvm -> objective C -> swift

Microsoft folks C# Typescript

oop C++


# 2024-4-14 0 | 0 W

Dan Ingalls the smalltalk project now at yc combinator research

Programmers want to work on one routine without having to think about all of them at the same time.
if this is true, when you reading code, you also don't need to think all of them at the same time.

go install
go uninstall

export PATH=${PATH}:`go env GOPATH`/bin

sudo tcpdump -i any -AX -vv 'port 3000'

https://www.cs.cmu.edu/~garth/15719/lectures/15719-S17-Networking.pdf

https://www.cs.cmu.edu/afs/cs/academic/class/15745-s18/www/lectures/L4-LLVM2.pdf

b /home/tannal/tannalwork/projects/mozilla-unified/widget/gtk/nsClipboard.cpp:606

sudo sysctl -w fs.inotify.max_user_watches=131072

# 2024-4-13 0 | 0 W

https://bootlin.com/training/

GEM Graphics excution/memory manager
DRM KMS

It's often to give up an abstraction when it's leaking too much or too often.

k8s k3s k0s k9s

git clone https://github.com/ColinIanKing/faultstat
make
sudo faultstat 60 1

xchg a adress 1 and 0
if the result is 1, you get the lock
then break the loop
if the result is 0, you are blocking by others.

test and set
xchg

If a object can reference another object
it can invoke all the method it has.

the object must knows all the semantics of the another object's methods or functions

if a type can reference the anthoer type.

Eugene Charniak

# 2024-4-12 0 | 0 W

trident

https://webapi.link/

the power of default and trasparency and automatic
people don't complian the implicit dependency

vertex shader
Tessellation shader
geometry shader
pixel shader

predicate
The cat

target record-full
target record-core

https://gecko-embedded.org/

qemu-system-x86_64 -kernel bzImage-debug -m 3G -initrd root.cpio.gz -append "console=ttyS0 console=tty0 root=/dev/ram ip=dhcp"

-device virtio-9p-pci,id=fs0,fsdev=fsdev0,mount_tag=hostshare -fsdev local,security_model=passthrough,id=fsdev0,path=sharem/file/

The "equalizing" tools help the average programmer when everything works well, but they make it significantly more difficult for them when problems arise. Today's tools have given us many leaky abstractions.

The software is getting worse to write when it becomes easy for customers to use

# 2024-4-11 0 | 0 W

let document = self.documents.borrow().find_document(id);

OMP_NUM_THREADS=8 ./train_gpt2

./aliyunpan

KDAB
https://floss.social/@servo

QT kdab
https://blog.mggross.com/
https://github.com/ahayzen

# 2024-4-10 0 | 0 W

content character

inferences can lead to emotions

It's about the content, not the process.

The more models we hold in mind.
The worse performance becomes.

https://codepen.io/hrtzt/pens/public

echo 0 | sudo tee /proc/sys/kernel/yama/ptrace_scope

rb query

BEGIN;
=> DELETE FROM t;
=> SELECT pg_current_xact_id();

./psql -h 192.168.43.246 -p 5432 -U tannal -d exchange

libglvnd OpenGL/GLES


-fverbose-asm -S

10ms
fair scheduler

# 2024-4-9 0 | 0 W

@TODO
How to build a Database? A lazy approach.

go test -benchmem -run=^$ -bench .
go test -benchcpu -run=^$ -bench .


the mental model remember what is true
not what is false

Philip N. Johnson-Laird

https://www.pnas.org/

# 2024-4-8 0 | 0 W

sudo apt  install protoc-gen-go
protoc --go_out=. sst.proto


git clone https://github.com/rr-debugger/rr.git
rr debugger
cmake --install build

cmake -B build

sudo apt-get install ccache cmake make g++-multilib gdb lldb \
  pkg-config coreutils python3-pexpect manpages-dev git \
  ninja-build capnproto libcapnp-dev zlib1g-dev

echo "kernel.perf_event_paranoid = 1" | sudo tee -a /etc/sysctl.d/10-rr.conf
sudo  sysctl --system

igalia compiler team https://github.com/takikawa

$LLVM_DIR/bin/clang -O1 -S -emit-llvm ./inputs/input_for_mba.c -o input_for_mba_host.ll
$LLVM_DIR/bin/opt -load-pass-plugin ./host/lib/libMBAAdd.so -passes="mba-add" -disable-output input_for_mba_host.ll -debug

export LLVM_DIR=/opt/llvm
$LLVM_DIR/bin/clang -O1 -S -emit-llvm ./inputs/input_for_hello.c -o input_for_hello.ll
$LLVM_DIR/bin/opt -load-pass-plugin ./build/lib/libHelloWorld.so -passes=hello-world -disable-output input_for_hello.ll


sudo apt install libedit-dev libzstd-dev libcurl4-openssl-dev


# 2024-4-7 0 | 0 W

https://github.com/search?q=%22Request+for+Position%22&type=issues


g++ -I. -I/home/tannal/tannalwork/projects/v8/v8/include main.cc -o main -fno-rtti -lv8_monolith -lv8_libbase -lv8_libplatform -ldl -L/home/tannal/tannalwork/projects/v8/v8/out.gn/x64.release.sample/obj/ -pthread -std=c++17 -DV8_COMPRESS_POINTERS -DV8_ENABLE_SANDBOX

apt.llvm.org

nm /home/tannal/.nvm/versions/node/v20.10.0/bin/node | c++filt | less -pv8::
strings /home/tannal/.nvm/versions/node/v20.10.0/bin/node | less -plibv8

/home/tannal/tannalwork/projects/v8/v8/third_party/libc++/src/include
/home/tannal/tannalwork/projects/v8/v8/out/x64.debug/

gn gen out.gn/x64.release --args="is_debug=false use_glib=false is_component_build=true v8_use_external_startup_data=true v8_static_library=false is_clang = false v8_enable_i18n_support=false target_cpu=\"x64\""

1. reading spec
2. reading code
3. talking with someone
4. write some code
5. goto 1

https://validator.w3.org/nu/?doc=https%3A%2F%2Fwww.bilibili.com&submit=Check

https://www.andrew.cmu.edu/user/mm6/95-702/slides/


# 2024-4-6 0 | 0 W

https://codesearch.debian.net/search?q=VLDB&literal=1&page=10

https://interplayoflight.wordpress.com/2018/09/30/readings-on-the-state-of-the-art-in-rendering/

https://arstechnica.com/

- Adam Barth
- Dimitri Glazkov
- Nate Chapin
- Kentaro Hara


# 2024-4-5 0 | 0 W

https://codesearch.debian.net/search?q=OSDI&literal=1&page=10


https://codesearch.debian.net/search?q=PLDI&literal=1&page=10
netscape -> firefox
ie -> died
KDE -> Webkit -> Blink

update nodejs version very two lts
nodjs headers are needed to compile binary addons

code as an universal language
math symbols as an universal language
music as  an universal language

regiter integer float

compiler
involves:dnovillo

# 2024-4-4 0 | 0 W

sudo vim /run/systemd/resolve/resolv.conf

https://www.zhihu.com/question/481137524

399 2023 3 26 13:58

git config --add remote.origin.proxy ""

# 2024-4-3 0 | 0 W

https://github.com/linebender/xilem/issues/157

Oriol Brufau

sudo dpkg --add-architecture amd64
sudo dpkg --remove-architecture amd64
sudo apt update

sudo apt remove libc6-amd64-cross

zig cc

export LISTEN_ADDRESS=:4874

Libre Graphics Meeting
https://github.com/servo/pathfinder/issues/142


# 2024-4-2 0 | 0 W

https://en.opensuse.org/openSUSE:Members

https://github.com/HollowMan6

https://bugzilla.mozilla.org/show_bug.cgi?id=1868293


# 2024-4-1 0 | 0 W


ln -sfn /run/systemd/resolve/resolv.conf /etc/resolv.conf


export CC=/usr/bin/cc
export CXX=/usr/bin/c++

./act_runner-nightly-linux-amd64 generate-config > config.yaml

./act_runner-nightly-linux-amd64 register --no-interactive --instance http://git.tanmeng.org --token FVYzTAmBWqiC1rdVBPz48U0XTCEhQjflreRNnrlz --config config.yaml

./act_runner-nightly-linux-amd64 daemon --config config.yaml

 taskkill /f /IM nginx.exe

.\geodns.exe -log

start nginx.exe

geodns

start nginx
nginx.exe -s stop
nginx.exe -c


dig -x 192.168.43.62 @127.1 -p 5053

ipconfig /flushdns

addyosmani
miekg


.\act_runner-nightly-windows-amd64.exe generate-config > config.yaml

.\act_runner-nightly-windows-amd64.exe daemon --config config.yaml

.\act_runner-nightly-windows-amd64.exe register --no-interactive --instance http://192.168.43.1:3000 --token 4Z6mH85Mv6aviiBSaBSk393VzFWPCsdnLOYDULs0 --config config.yaml

snap install zig --classic --beta

git clone https://www.github.com/ziglang/zig
cc -o bootstrap bootstrap.c
./bootstrap

  force_sig_fault
  force_signal_inject
  do_el0_undef
  el0_undef
  el0t_64_sync_handler
  el0t_64_sync
  [unknown]
  [unknown]
  [unknown]
    b'DOM Worker' [4435]
    1

rocallahan

https://wicg.io/

whatwg chat room
https://app.element.io/#/room/#whatwg:matrix.org


# 2024-3-31 0 | 0 W

ps -eo pcpu,pid,user,args | tail -n +2 | sort -k1 -r -n | head -10

500 cycles
speed up syscall bypass syscalls

https://github.com/search?q=involves%3Asaschanaz&type=issues

psql -h 192.168.43.246 -p 5432 -U tannal -d postgres

int iret syscall sysret sysenter page fault(mov) hardware exception

https://wiki.linuxfoundation.org/gsoc/2024-gsoc-perf

make sense flush

code run/debug/log tell you the idea
change the code to program slightly different idea

DOM + CSS CSS Animation & Javascript Animation

Canvas svg

WebGL Webgpu shader texture

# 2024-3-30 0 | 0 W

https://github.com/cisen/blog/issues

https://github.com/search?q=repo%3Anrc%2Frustaceans.org%20servo&type=code

git config core.fsMonitor false --global

sudo snap install go --classic
git clone https://github.com/nektos/act.git
make -j22
make install
go build -ldflags "-X main.version=0.2.60-11-gf825e42-dirty" -o dist/local/act main.go
cp: cannot create regular file '/usr/local/bin/act': Permission denied


https://app.element.io/#/room/#wpt:matrix.org

email
slack
groups.google.com
github
discord
zulip
element

Webassembly people https://github.com/WebAssembly/meetings/issues/1463

https://groups.google.com/a/chromium.org/g/extensions-dev
https://groups.google.com/a/chromium.org/g/proto-quic
https://groups.google.com/a/chromium.org/g/chromium-html5/c/ypYpENVylLY

css module script
json module script

git config --global core.untrackedCache true
git config --global core.fsmonitor true

Good artists copy, great artists steal.

# 2024-3-29 0 | 0 W

Peter Kasting

Evan Martin, the creator of Ninja, blogs about his newest build system,
n2: http://neugierig.org/software/blog/2022/03/n2.html
Anyone interested in evaluating this for llvm use?

Hotspot 编译器是自 Oracle Hotspot VM 的 1.3 版本引入的，Dalvik VM 引入 JIT 编译器是从 Android 2.2 开始的。

(python(base) [root@g08 ultralytics-8.1.0]# gcc --help | grep dump
  -dumpspecs               Display all of the built in spec strings.
  -dumpversion             Display the version of the compiler.
  -dumpmachine             Display the compiler's target processor.
(python(base) [root@g08 ultralytics-8.1.0]# gcc --help | grep print
  -print-search-dirs       Display the directories in the compiler's search path.
  -print-libgcc-file-name  Display the name of the compiler's companion library.
  -print-file-name=<lib>   Display the full path to library <lib>.
  -print-prog-name=<prog>  Display the full path to compiler component <prog>.
  -print-multiarch         Display the target's normalized GNU triplet, used as
  -print-multi-directory   Display the root directory for versions of libgcc.
  -print-multi-lib         Display the mapping between command line options and
  -print-multi-os-directory Display the relative path to OS libraries.
  -print-sysroot           Display the target libraries directory.
  -print-sysroot-headers-suffix Display the sysroot suffix used to find headers.
(python(base) [root@g08 ultralytics-8.1.0]# gcc --help | grep display
  (Use '-v --help' to display command line options of sub-processes).
(python(base) [root@g08 ultralytics-8.1.0]# gcc --help | grep ast
(python(base) [root@g08 ultralytics-8.1.0]# gcc --help | grep ir
  -print-search-dirs       Display the directories in the compiler's search path.
  -print-multi-directory   Display the root directory for versions of libgcc.
                           multiple library search directories.
  -print-multi-os-directory Display the relative path to OS libraries.
  -print-sysroot           Display the target libraries directory.
  --sysroot=<directory>    Use <directory> as the root directory for headers
  -B <directory>           Add <directory> to the compiler's search paths.
(python(base) [root@g08 ultralytics-8.1.0]#

BIOS load bootloader

system boot
Interrupt GDT IDT CR3
Memory Management address translation

# 2024-3-28 0 | 0 W

# 2024-3-27 0 | 0 W

https://fastsys.cs.tsinghua.edu.cn/

https://www.felixcloutier.com/x86/iret:iretd:iretq

CPL=0, ring0, iret return from the interrupt

trap frame

EFLAGS(program status and control) register

Disable interrupt
Save key registers
Switch onto the kernel interrupt stack
Push key registers onto new stack
Save error code (optional)
Invoke interrupt handler
Handler pushes all registers on stack

professor, can you explain this slide for me?

select count(*) from tbl where (x + y) > 100
aggregation scan filter

```js

let count = 0

while(tuple = get_next()) {

  if(tuple.x + tuple.y > 20) {
    count++
  }
}

return count

```

layout algorithm in browser

flow.rs positioned.rs table flex grid float replacedContent

RISC-V status Fedora KDE Desktop AOSP GCC Arch Linux debian openEuler Clang/LLVM QEMU V8 SpiderMonkey OpenJDK

ROCm GPU Computing

# 2024-3-26 0 | 0 W


&type=meta

image audio text

https://www.bing.com/chat?showconv=1&wlexpsignin=1&wlexpsignin=1

I would say that research is a prototype for a startup.

# 2024-3-25 0 | 0 W

go install golang.org/x/tools/present@latest
go install golang.org/x/tools/cmd/present@latest

vim $(fzf)

AI for Science

pwdx 2644995
ps -f 2644995

./zrj/bin/pip install setuptools wheel

python -m pip install torchvision==0.15.2+cu118 --index-url https://download.pytorch.org/whl/cu118.

python -m pip install torch==2.0.1+cu118 --index-url https://download.pytorch.org/whl/cu118

import torch
torch.cuda.device_count()
torch.cuda.current_device()
torch.cuda.device(0)
torch.cuda.get_device_name(0)

export PATH=/root/tannalwork/cpython/python3.11/bin:"$PATH"
virtualenv venv python=python3.11
pip install torch==2.0.1 torchvision==0.15+cu111 torchaudio==2.0.2
python3.11 -m venv zrj python=python3.8

python -m pip install -e .

Good artists copy, great artists steal.

sudo tcpdump -i any -AX -vv 'port 8000'
sudo tcpdump -i any tcp port 8080

for i in {1..50}; do touch "index$i.html"; done

# 2024-3-24 0 | 0 W


# 2024-3-23 0 | 0 W

sudo apt install tesseract-ocr

export WAYLAND_DEBUG=1

export NPM_CONFIG_REGISTRY="http://192.168.43.246:4873"
export NPM_CONFIG_REGISTRY="http://registry.npm.taobao.org"
sudo apt install openjdk-21-jre-headless graphviz gnuplot

Jacobians

code reading group

https://fly.io/dist-sys/1/

:set tabstop=4
:set shiftwidth=4
:set expandtab

sudo apt install openjdk-<version> graphviz gnuplot

development operations

cargo tree
cargo new math --lib
cargo new/init

https://www.youtube.com/watch?v=783ccP__No8&t=134s

graphql 2012

Cache npmjs.org registry

# 2024-3-22 0 | 0 W

pgrep

ls | grep 'I' | sed "s/^/file /g" > playlist.txt

ls | grep I > playlist.txt

git log --graph --decorate --oneline

microk8s

ffmpeg -loglevel panic -i ~/tannalwork/videos/FrontendMasters\ -\ CSS\ Projects/0001_Part_1--\[TutFlix.ORG]--.mp4 -frame 1 -f image2 - | convert - -colorspace gray - | feh

cat logfile | sed 's/.tannal//' | sed 's/.*DETAIL//'
cat logfile | sed 's/.tannal//' | sed 's/archive/fuck/g'

parse html parse json

xargs

1) + URL 中+号表示空格 %2B
2) 空格 URL中的空格可以用+号或者编码 %20
3) / 分隔目录和子目录 %2F
4) ? 分隔实际的 URL 和参数 %3F
5) % 指定特殊字符 %25
6) '#' 表示书签 %23
7) &amp; URL 中指定的参数间的分隔符 %26
8) = URL 中指定参数的值 %3D

video encoding/decoding
intel/amd vaapi
nvidia nvenc/nvdec

ffmpeg -hwaccel vaapi

bindings generator

$env:NPM_CONFIG_REGISTRY="http://192.168.43.246:4873"

merge two or three shiny things together create a useful project
node v8 libuv

differential testing

deepspeed multiple machines multiple cards

NVLink single machine multiple cards

Data Collection and Preprocessing
Model Selection
Initialization
Loss Function Selection
Optimizer Selection
Training
Training
Validation and Hyperparameter Tuning
Testing and Evaluation

mkdir -p examples
mv src/main.rs examples/hello-redis.rs

cargo run --example hello-redis

# 2024-3-21 0 | 0 W

libuv, twisted, tornado, asyncIO, Netty, Boost.Asio

# 2024-3-20 0 | 0 W

flex bison css parser

Human Interface Device

http://192.168.43.1:8080/quill.html

pub trait Future
library/core/src/future/future.rs

./mach test-tidy --no-progress --all

# 2024-3-19 0 | 0 W

tree path

Arrays LinkedLists

git clone https://github.com/haotian-liu/LLaVA.git
export PATH=/root/tannalwork/cpython/python3.11/bin:"$PATH"

virtualenv venv
source ./venv/bin/activate

pip install -e .


sudo stackcount-bpfcc -i 2 -p 27776 --debug "sock*"


sudo tcpdump -i any udp port 1935
sudo tcpdump -i any tcp port 1935


git clone https://github.com/ossrs/srs.git

cd trunk
sudo apt install automake
./configure && make -j4

./objs/srs -c conf/srs.conf

not doing wrong

export PATH=/root/tannalwork/cpython/python3.11/bin:"$PATH"
unset https_proxy
unset http_proxy
pip3 install torch torchvision

browser extension send browser history to server

sync directory between multiple machines

wget https://developer.nvidia.com/downloads/compute/machine-learning/tensorrt/secure/8.6.1/tars/TensorRT-8.6.1.6.Linux.x86_64-gnu.cuda-11.8.tar.gz

tar xvf TensorRT-8.6.1.6.Linux.x86_64-gnu.cuda-11.8.tar.gz

sudo apt update && sudo apt install -y cmake g++ wget unzip

wget -O opencv.zip https://github.com/opencv/opencv/archive/4.x.zip
unzip opencv.zip

cmake -B build
cmake --build build -j15
cmake --install build


cmake -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug'

./main -m models/ggml-large-v3.bin -f jeff.wav

ffmpeg -i  -vn -ar 16000 -ac 2 -ab 160k jeff.wav

git clone https://github.com/asmjit/asmjit
git clone https://github.com/blend2d/blend2d

export LIBGL_ALWAYS_SOFTWARE=1
python gdb.execute("set environment LIBGL_ALWAYS_SOFTWARE=true")


# 2024-3-18 0 | 0 W

.\esbuild.exe .\app.jsx --outfile=app.js --watch

rustc is a frontend like clang

go install github.com/gomarkdown/

go get github.com/gomarkdown/mdtohtml

ffmpeg -i C:/test.mp4 -vn -ar 16000 -ac 2 -ab 160k audio.wav

ffmpeg -i  "llama.mp4" -ab 160k -ac 2 -ar 16000 -vn -f segment -segment_time 300 llama%d.wav

./models/download-ggml-model.sh large-v3
./main -m models/ggml-base-q5_1.bin -f audio0.wav

ffmpeg -i  "Japanese React To Controversial Miss Japan Winner ｜ Street Interview.mp4" -ab 160k -ac 2 -ar 16000 -vn -f segment -segment_time 300 audio%d.wav

docker ci/cd pipeline github actions gitlab jekins


ffmpeg -i '0001_Part_1--[TutFlix.ORG]--.mp4' -ab 160k -ac 2 -ar 16000 -vn -f segment -segment_time 100 audio%d.wav

ffmpeg -i C:/test.mp4 -ab 160k -ac 2 -ar 16000 -vn -f segment -segment_time 100 audio%d.wav

sudo trace-bpfcc -UK "do_open" -a


ffmpeg -i C:/test.mp4 -ab 160k -ac 2 -ar 44100 -vn -f segment -segment_time 10 audio%d.wav

nc -l 0.0.0.0 1234 > docs.tar.gz
nc 192.168.43.1 1235 < docs.tar.gz

。Snapshot是启动isolate
和context的缓存，⽤于快速启动。⾥⾯也包含了code。

# 2024-3-17 0 | 0

pip install setuptools
https://gitlab.gnome.org/GNOME/gtk

gcc -o gtk gtk.c $(pkg-config --cflags --libs gtk+-4.0)
gcc $( pkg-config --cflags gtk4 ) -o gtk gtk.c $( pkg-config --libs gtk4 )


virtualenv venv
.\venv\Scripts\activate.ps

git clone https://github.com/3b1b/manim.git
pip install -e . -i https://mirrors.sustech.edu.cn/pypi/web/simple

sudo apt install wl-clipboard

echo "$XDG_SESSION_TYPE"
env | grep -E -i 'x11|xorg|wayland'
loginctl show-session $(loginctl | grep "$USER" | awk '{print $1}') -p Type

for ((i=1; i<=10; i++))
do
  go run ./cmd/raft/
done

lsb_release -a

go help buildmode

wasi is not fully useful yet
we need to seek some apps which use less system api eg text editor, multimedia

.\esbuild.exe .\app.jsx --outfile=app.js --watch
.\esbuild.exe .\app.vue --outfile=app-vue.js --watch

function Watch-Command {
    param (
        [string]$Command,
        [int]$IntervalInSeconds = 1
    )

    while ($true) {
        Clear-Host  # Clear the screen for each iteration (optional)
        Write-Output "Running command: $Command"
        Invoke-Expression -Command $Command
        Write-Output "`nPress Ctrl+C to exit`n"
        Start-Sleep -Seconds $IntervalInSeconds
    }
}
Watch-Command -Command ".\esbuild.exe .\app.jsx --outfile=app.js"

Broadcom buy vmware

https://groups.google.com/g/v8-users/search?q=Vyacheslav%20Egorov

rustup update

box2d Deltablue raytrace richards

# 2024-3-16 0 | 0

H.264 NALU

ffmpeg -re -i "playlist.txt" -c copy -f flv "rtmp://127.0.0.1/stream/12345678"

https://gitlab.gnome.org/GNOME/gnome-terminal

https://gitlab.gnome.org/GNOME/nautilus/-/issues

sudo rsync --daemon

rsync 192.168.43.246::tmp/projects/mylinux.iso
rsync 192.168.43.95::tmp/projects/distro -r

sudo vim /etc/rsyncd.conf

rsync -r data tannal@192.168.43.246:/home/tannal/tannalwork/projects/postgres/_install/

tar -czvf archive_name.tar.gz directory1 directory2 directory3

about:config

# 2024-3-15 0 | 0

Attension is All you need Ashish Vaswani - Essential AI Noam Shazeer - Character.AI Niki Parmar - Essential AI Llion Jones - Sakana AI

git clone https://github.com/nsqio/nsq
cd nsq
make

https://twitter.com/ID_AA_Carmack

Light Weight Process

1- Spare Renderer

Chromium tries to put each web site in its own process, as much as possible, for security. (The actual rules for how sites are assigned to processes are complicated, because there are a lot of tradeoffs to make between security and performance.) The "spare renderer" is a process that's kept around ready to load a site into, for faster startup.

4- Plugin Broker: Shockwave Flash [ I disabled flash ]

Chrome 88 has Flash removed entirely so I assume when you upgrade to that, this will go away completely. I'm surprised this was loaded with Flash disabled in older versions, but maybe it's normal to keep the broker loaded but just not doing anything.


补充一下，现在的 HarfBuzz (harfbuzz-ng) 主要是 Behdad Esfabod 独立完成的，有 Jonathan Kew 和 SIL 的一些开发人员的帮助。这个库和最早在 FreeType1 里的 OTF 排版库已经没有什么关系了，当时的这个库抽出来，主要是 Lars Knoll (KHTML 的创始人和 Qt 的主架构师) 和 Simon Hausmann (QtWebKit 的创始人) 合作开发的第一代 HarfBuzz，用在 Qt 和早期的 Chrome 里。(现在 Qt 和 Chrome 也都分别各自实现了基于 harfbuzz-ng 的排版。) 当然现在 FreeType 也开始用到了 harfbuzz-ng，开发者 Werner Lemberg 也对 harfbuzz-ng 有贡献。现在的 XeTeX 也已经可以不依赖 ICU 的排版功能，而单纯使用 harfbuzz-ng 了，这部分工作是 Khaled Hosny 完成的。

Lin Clark emscripten

being paid to work on open source

People like JF Bastien, Luke Wagner, Alon Zakai, Ben Titzer and countless others worked hard to put together the framework of something that would go on to be used by billions of people

If you find your job is making it hard to sleep, making you feel on edge every day, or making you constantly question your own self-worth, I would encourage you to look for a new job.

bussiness heavy

js heavy(npm node bundle xxx engineering) or rendering heavy or UX heaving design heaving

Each tab contains its own rendering context, which is used to display the content of the associated web page

render their user interface, manage windows, and handle user input events

join Algorithms User Defined Functions Network Protocol Query Optimization

https://mattbutrovi.ch/

Remote direct memory access

mysql+gzip mysql monetDB Postgres Oracle MongoDB DB2 Hive

binary encoding protobuffers thrift flatbuffers

compression lz4 gzip zstd oracle mysql snowflake bigquery

columnar specific encoding adbc

mysql postgres redis

JDBC ODBC wrapper java
ODBC c api


postgres cursor
DBMS Wire Protocol

Direct Access
Open Database Connectivity

Java Database Connectivity
Python PEP-2049
HTTP/REST (dbms specific)

# 2024-3-14 0 | 0

clauses

https://github.com/KillianLucas

机器之心Synced是国内首家系统性关注人工智能的科技
媒体

Module 模式
Config 模式 raylib-config.cmake raylibConfig.cmake

<package>_DIR
CMAKE_PREFIX_PATH
CMAKE_FRAMEWORK_PATH
CMAKE_APPBUNDLE_PATH
PATH

<prefix>/(lib/<arch>|lib|share)/cmake/<name>*/          (U)
<prefix>/(lib/<arch>|lib|share)/<name>*/                (U)
<prefix>/(lib/<arch>|lib|share)/<name>*/(cmake|CMake)/  (U)

<package>Config.cmake或Find<package>.cmake

# 2024-3-13 0 | 0

ls /lib/modules/$(uname -r)/kernel/drivers/usb/serial

WebGPU draws to textures (we happened to get a texture from the canvas)
WebGPU works by encoding commands and then submitting them.

git add  cans/main.c \
	cans/path.bt \
	cans/rm.js \
	cans/test.js \
	cans/texture \
	cans/texture.cc

git clone https://github.com/beaufortfrancois/webgpu-cross-platform-app.git
cd webgpu-cross-platform-app/
git submodule update --init

cmake -B build && cmake --build build -j4

node::WorkerThreadsTaskRunner::WorkerThreadsTaskRunner(int)

for p in ./*; do echo $p; tokei "$p"; done

point-list line-list line-strip triangle-list triangle-strip

createShaderModule one or more shader functions
createRenderPipeline

vertex shader will execute with index 0 1 ...

Bernhard Riemann

https://systems.ethz.ch/education/courses/2024-spring/ComputingPlatforms.html

https://github.com/scylladb/scylladb/blob/3a734facc7476a949ecadf5f98bccb00f8d0c9cb/schema/schema.hh#L49

https://systems.ethz.ch/education/master-and-bachelor-theses.html

cudaMalloc https://github.com/ggerganov/ggml/blob/master/src/ggml-cuda.cu#L8849

threadpool+lock free queue

https://www.youtube.com/gavinzhou

Alphabet investors report https://abc.xyz/investor/

NSF: CAREER award support for exploring heterogeneous memory models

Google: support for memory consistency testing work

DARPA: support for irregular application acceleration (subcontracted from the DECADES project)

data dependency graph

Loop Unrolling and pipeline

threadpool & webserver & key value storage & video audio & game engine

egui glow bind_vertex_array

# 2024-3-12 0 | 0

火山引擎是字节跳动旗下的云服务平台

https://github.com/webmachinelearning
https://github.com/gpuweb

https://www.w3.org/groups/wg/

W3C Verifiable Credentials Working Group

go install github.com/boyter/scc@master
scc
~/go/bin/scc

https://boyter.org/

```bash

git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
ls
export PATH=/home/tannal/tannalwork/projects/depot_tools:$PATH
git clone https://github.com/dj2/Dusk.git
cd Dusk/
ls
gclient sync --jobs=4
CC=clang CXX=clang++ cmake -GNinja -B build
sudo apt install libxinerama
sudo apt install libxinerama-dev
tokie
tokei
CC=clang CXX=clang++ cmake -GNinja -B build
sudo apt-get install libxrandr-dev libxinerama-dev libxcursor-dev libx11-xcb-dev libxi-dev mesa-common-dev

```
Xinerama is an X11 extension which provides support for extending a desktop across multiple displays.

w3c webgpu group Apple Google Mozilla intel cocos microsoft

Look ahead by one token

PoC proof of concept

Understand the language of tokens (regular expressions) and parsers
(context-free grammars)

Entry point names are not special, but must match the entryPoint name specified at pipeline creation time.
@vertex @fragment @compute @workgroup_size

adobe apple microsoft google amazon

https://bmcimmunol.biomedcentral.com/?_gl=1*d0g5bg*_up*MQ..&gclid=CjwKCAjw17qvBhBrEiwA1rU9w0d54IHM9ET-raS_C2M7iZv_vPOb8WwLdk-LNBJxNQkLOYPaAsVK4BoCNqIQAvD_BwE

```cpp

auto table_info = bustub->catalog_->CreateTable(nullptr, "maintable", *schema);

auto rid1 = *table_info->table_->InsertTuple(TupleMeta{txn4->GetTransactionTempTs(), false},
                                              Tuple{{Int(1), DoubleNull(), BoolNull()}, schema.get()});

```
table_page
table_heap memory

acess method intermedia table temp space

interest fact(edge case) -> some theory & rules & princple -> apply & fix loop

S space {s}			{return S;}

CDO comment delimiters open/close

nvidia rapids is a suite of GPU-accelerated data science and AI libraries with APIs that match popular open-source data tools.

Wes McKinney https://wesmckinney.com/ apache arrow python pandas

https://www.isi-education.com/zh-cn/application/download/#longtermapplication

apache arrow python pandas

33680.05 rmb * 2 = 67360.1

报名费(1500)+学费(3w4w)

若您符合条件的话（学士学位），可以在语言学校毕业后，或者，甚至还在读语言学校时也可以找到被录用的公司，申请就职签证。

choice architecture

nature is given to human

jump in a random part figure out what's going on

break into regions

https://research.cs.wisc.edu/adsl/People/

smss unix init

win32k
csrss

api dll runtime dll inject at creation by windows kernel
netdll.dll glibc
kernel32.dll
user32 gdi32
ws2_32 network stack
ole32 object linking and embedding


# 2024-3-11 |

brcmf
you own your data & language model & query

reboot&inspire
from scratch

use_glib=false

call gn gen out.gn/x64.release --args="is_debug=false use_glib=false is_component_build=true v8_use_external_startup_data=true v8_static_library=false is_clang = false v8_enable_i18n_support=false target_cpu=\"x64\""

这里显然是不一样的。也就是说ndk的libc++实际上更改了命名空间到__ndk这个前缀上，而v8进行编译时使用的libc++是
https://chromium.googlesource.com/chromium/llvm-project/libcxx
二者的命名空间显然是不同的。但为什么我编译使用的是buildtools/third_party/libc++而非thrid_party/android_ndk/cxx-stl/llvm-libc++？这个我还没有答案

https://users.rust-lang.org/

ATA NVME SATA command Byte Block

tools/dev/v8gen.py x64.release.sample
gn args out.gn/x64.release.sample
ninja -C out.gn/x64.release.sample v8_monolith



cmake -B build -G Ninja -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug'


c++filt _ZN2v88platform18NewDefaultPlatformEiNS0_15IdleTaskSupportENS0_21InProcessStackDumpingENSt4__Cr10unique_ptrINS_17TracingControllerENS3_14default_deleteIS5_EEEENS0_12PriorityModeE

JsReciver

behavioral economics digital
export law

transformer
attension

inference
training

kv存储
mp3音乐搜索引擎
jemalloc
spdk dpdk

Desktop Window Manager

Robert Kahn

more CSS features to the Servo layout
floats, writing modes and tables

cat /sys/devices/platform/soc/soc:rpi_rtc/rtc/rtc0/battery_voltage

Exynos SoCs typically integrate various components, including CPUs, GPUs, DSPs (Digital Signal Processors)

graphics buffer manager

# 2024-3-10 |

https://github.com/luci

zzyiwei

> 1024 * 1024 / ( 2 * 60 * 60 *10)
14.56355555555555622

C lambda proposal https://www.open-std.org/jtc1/sc22/wg14/www/docs/n2892.pdf

sudo systemctl daemon-reload
sudo systemctl enable videos
sudo systemctl restart videos

sudo vim /etc/systemd/system/videos.service
[Unit]
Description = videos

[Service]
Type = simple
WorkingDirectory=/home/tannal/tannalwork/videos/
ExecStart = /bin/bash -c 'PATH=/home/tannal/.nvm/versions/node/v20.11.1/bin/:$PATH http-server .'
Restart=always

[Install]
WantedBy = multi-user.target



sudo cp /usr/lib/clang/16/include/*.h /usr/include/

```bash
nv MESA_SHADER_CACHE_DISABLE=true
/home/tannal/tannalwork/projects/mesa/build/src/intel/compiler/intel_clc
--nir --gfx-version=12 --prefix gfx12_intel_shaders --in ../src/intel/shaders/libintel_shaders.h --in ../src/intel/shaders/generate.cl --in ../src/intel/shaders/generate_draws.cl --in ../src/intel/shaders/generate_draws_iris.cl --in ../src/intel/shaders/memcpy.cl --in ../src/intel/shaders/query_copy.cl -o src/intel/shaders/intel_gfx12_shaders_code.h -- -cl-std=cl2.0 -D__OPENCL_VERSION__=200 -DGFX_VERx10=120 -I/home/tannal/tannalwork/projects/mesa/src/intel/shaders/. -I/home/tannal/tannalwork/projects/mesa/src -I/home/tannal/tannalwork/projects/mesa/src/intel -I/home/tannal/tannalwork/projects/mesa/build/src/intel -I/home/tannal/tannalwork/projects/mesa/src/intel/genxml

```

Note that you can use https://packages.ubuntu.com/ to search which package might include a file.


meson compile -C build
sudo apt install libclang-common-15-dev

pip install meson -i https://mirrors.sustech.edu.cn/pypi/web/simple

https://github.com/ValveSoftware


vkQueueSubmit
libvulkan.so
gdb ./build/bin/ssao

vkQueueSubmit

devices


rsync -r out/arm64.debug tannal@192.168.43.246:/home/tannal/tannalwork/projects/

Graphics Memory Controller (GMC)
understanding & familiar

create
improve


x11 xcb_connect () from /lib/x86_64-linux-gnu/libxcb.so

XCB
Wayland
DirectFB
DirectToDisplay

winit call wayland rust
window system integrations

is it alsa or is it pulse ? - Multimedia


https://www.zhihu.com/people/yidui-fei-zhi/posts

https://opendatalab.com/

Reinforcement Learning from Human Feedback

single-process eventdriven (SPED) architecture

Apache HTTP Server:
Microsoft Internet Information Services (IIS)
Netscape Enterprise Server:

asymmetric multi-process eventdriven (AMPED) architecture

# 2024-3-9 |

Cloud Computing Systems class.
The class covers the design principles behind systems the make up the cloud infrastructure and enable cloud applications.

https://christophermeiklejohn.com/

https://nlp.stanford.edu/teaching/

https://cse.buffalo.edu/~demirbas/

https://charap.co/spring-term-reading-group-papers-131-140/

https://rhaas.blogspot.com/

As part of this project we'll add support for more CSS features to the Servo layout.
The main areas of work on this project would be support for floats, writing modes and tables;
which will increase the number of web pages and applications render properly in Servo.

https://www.enterprisedb.com/careers/job-openings

working on Notion CRDT https://news.ycombinator.com/user?id=jitl

Set-Location Env:
rm Python3


[Error - 10:01:13 PM] Request textDocument/codeAction failed.
  Message: Request textDocument/codeAction failed with message: too much recursion
  Code: -32603

sudo systemctl daemon-reload
sudo systemctl restart y-websocket

HOST=0.0.0.0 PORT=1234 npx y-websocket -y

https://notes.ekzhang.com/events/hsrg

Named Pipes (FIFOs)
UNIX Domain Sockets read and write a same file
Shared Memory
RPC
Message Queues
os/exec Package

https://mirrors.edge.kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook.2022.09.25a.pdf

turbopack swc webpack rspack rollup rolldown turbopack esbuild

https://news.ycombinator.com/threads?id=sondr3

https://ceph.io/en/community/team/
https://github.com/idryomov

tannal@raspi:~/tannalwork/cans$ ls /dev/fuse
/dev/fuse
tannal@raspi:~/tannalwork/cans$ lsmod | grep fuse
fuse                  159744  5
tannal@raspi:~/tannalwork/cans$

https://www.cnblogs.com/pdev/category/1510614.html

watch -d -n 0.5 nvidia-smi

https://github.com/pentium3/sys_reading

g_application_run
libgio-2.0.so.0


# 2024-3-8 |

Exec=env QT_QPA_PLATFORM=xcb copyq

rsync -r data tannal@192.168.43.95:/home/tannal/tannalwork/projects/postgres/_install/
rsync -re ~/Desktop/key.txt data tannal@192.168.43.95:/home/tannal/tannalwork/projects/postgres/_install/
rsync -re ~/Desktop/key.txt data tannal@192.168.43.246:/home/tannal/tannalwork/projects/postgres/_install/

人感知環境70%的資訊量來自腳底，20%來自聽覺，10%來自視覺。
長期處於對外界的觸覺剝奪狀態令人精神渙散、遊離，是我們喜歡做白日夢的決定性因素。赤腳主義者有一項共識，即人人赤腳可以帶來世界和平。科學研究表明，在學校中推行赤腳學生明顯整體更加安靜且和平。說赤腳能帶來人際關係的和平一點都不誇張，它會提供給我們無條件的幸福感。赤腳生活可以令人無條件活在當下。

Thinking is about come up with a idea that probably correct or not.
If it's absolutely correct, then it's useless.

The XOR Largest Pair

rocksdb surrealdb echodb rusqlite

sudo dnf install texlive-latex

nmap -sV -p- -T5 10.90.163.134

inet 10.68.136.133  netmask 255.255.255.128  broadcast 10.68.136.255

nmap -A -T4

nmap -sP 10.68.136.0/24


# 2024-3-7 | W

10.68.136.130-138

10.68.162.201
ch
Linux4.18

ens9f0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.68.136.133  netmask 255.255.255.128  broadcast 10.68.136.255
        inet6 fe80::632:1ff:fe5d:ce6a  prefixlen 64  scopeid 0x20<link>
        ether 04:32:01:5d:ce:6a  txqueuelen 1000  (Ethernet)
        RX packets 26269946  bytes 29307580721 (27.2 GiB)
        RX errors 0  dropped 810865  overruns 0  frame 0
        TX packets 10293932  bytes 813444793 (775.7 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 18

ens9f1: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether 04:32:01:5d:ce:6b  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 19

ens9f2: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether 04:32:01:5d:ce:6c  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 18

ens9f3: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether 04:32:01:5d:ce:6d  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 19

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 486753  bytes 52014979 (49.6 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 486753  bytes 52014979 (49.6 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

virbr0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        inet 192.168.122.1  netmask 255.255.255.0  broadcast 192.168.122.255
        ether 52:54:00:64:3b:3b  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

sudo apt install texlive

rust proto prost capnp flatbuffer json bson spacejam/sled

libqt5 kwayland dbus

sudo systemctl daemon-reload
sudo systemctl restart pg.service

systemctl status pg.service
sudo journalctl -u pg

sudo vim /etc/systemd/system/pg.service

[Unit]
Description = postgresql

[Service]
User = tannal
Type = simple
WorkingDirectory=/home/tannal/tannalwork/projects/postgres/_install/bin
ExecStart = /bin/bash -c 'PATH=/home/tannal/tannalwork/projects/postgres/_install/bin:$PATH pg_ctl -D data -l logfile start'
ExecReload= /bin/bash -c 'PATH=/home/tannal/tannalwork/projects/postgres/_install/bin:$PATH pg_ctl -D data -l logfile restart'
ExecStop= /bin/bash -c 'PATH=/home/tannal/tannalwork/projects/postgres/_install/bin:$PATH pg_ctl -D data -l logfile stop'
Restart=always

[Install]
WantedBy = multi-user.target

pip install torch==2.0.0
pip install torchvision==0.14


virtualenv --python="/root/tannalwork/cpython/python3.11/bin/python3.11" "venv"

./configure --prefix=`pwd`/python3.11
export PATH=/root/tannalwork/cpython/python3.11/bin:"$PATH"
deactivate
make -j14
make install

pip install numpy with 3.13 shouldn't work. That version is clearly marked for python 3.9, 3.10, 3.11 only.

sudo dnf install clang
export CC=/usr/bin/clang
export CXX=/usr/bin/clang++

pip install numpy -i https://mirrors.sustech.edu.cn/pypi/web/simple
pip install meson -i https://mirrors.sustech.edu.cn/pypi/web/simple

git clone https://github.com/mesonbuild/meson.git

```go
package main

import (
	"fmt"
	"log"
	"strconv"

	"github.com/miekg/dns"
)

var records = map[string]string{
	"test.service.": "192.168.0.2",
}

func parseQuery(m *dns.Msg) {
	for _, q := range m.Question {
		switch q.Qtype {
		case dns.TypeA:
			log.Printf("Query for %s\n", q.Name)
			ip := records[q.Name]
			if ip != "" {
				rr, err := dns.NewRR(fmt.Sprintf("%s A %s", q.Name, ip))
				if err == nil {
					m.Answer = append(m.Answer, rr)
				}
			}
		}
	}
}

func handleDnsRequest(w dns.ResponseWriter, r *dns.Msg) {
	m := new(dns.Msg)
	m.SetReply(r)
	m.Compress = false

	switch r.Opcode {
	case dns.OpcodeQuery:
		parseQuery(m)
	}

	w.WriteMsg(m)
}

func main() {
	// attach request handler func
	dns.HandleFunc("service.", handleDnsRequest)

	// start server
	port := 5353
	server := &dns.Server{Addr: ":" + strconv.Itoa(port), Net: "udp"}
	log.Printf("Starting at %d\n", port)
	err := server.ListenAndServe()
	defer server.Shutdown()
	if err != nil {
		log.Fatalf("Failed to start server: %s\n ", err.Error())
	}
}
```

(Red Hat 8.5.0-10)
sudo dnf install libffi-devel

sudo dnf install openssl-devel
git clone https://github.com/python/cpython.git
./configure --prefix=`pwd`/_install
./configure --help


make
make test
make install

export PATH=`pwd`/install/bin:"$PATH"
export PATH=/root/tannalwork/cpython/_install/bin:"$PATH"
export python=`pwd`/install/bin/python3
alias python=`pwd`/install/bin/python3

pip install git+https://github.com/huggingface/transformers.git

python3 -m pip install virtualenv
virtualenv venv python=python3.11

export HF_TOKEN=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

const processInput = (lines) => {
    const [n, m] = lines[0].split(' ').map(Number);
    const strings = lines.slice(1, n + 1);
    const querys = lines.slice(n + 1);

    console.log(solve(strings, querys));
};

const readInputLines = async () => {
    const lines = [];
    for await (const line of rl) {
        lines.push(line);
    }
    return lines;
};

readInputLines().then(lines => {
    processInput(lines);
});

$env:FLASK_DEBUG=1
python -m intermittent_tracker.flask_server


# 2024-3-6 | W


set debuginfod enabled on

sudo systemctl enable yjs.service

Every one says no way until you actually did it.

SSH端口转发（也称为SSH隧道）
ssh -L 3307:localhost:3306 user@example.com

AppleTalk Ftp nfs samba sshftp webdav

Ceph GFS HDFS Swift Lustre

我現在日常使用 AI 的工具選用原則是：
需要寫作，一律使用 Gemini
需要事實，一律選擇 Perplexity 或 Devv
需要程式，一律選擇 GitHub Copilot 或 ChatGPT 的自製 GPTs
需要產圖，一律選擇 DALL-E 或 Microsoft Designer
需要字幕，一律選擇 Whisper (本機) 或 WhisperX
你也有自己愛用的 AI 工具組合嗎？歡迎留言分享交流！

writing code, reading code, reviewing code, debugging, testing, standing around a whiteboard talking code and design, writing design docs, reviewing design docs

How can you expect to make successful changes to a system you don’t understand?

Sticking to your budget requires saying no. You’re a capable person, and a lot of people know that, so lots of folks are going to ask for your help with stuff. Sometimes, you’re going to need to guide them elsewhere. Or just say no outright. That doesn’t feel good, but if you always say yes to stuff that isn’t that important you can’t be surprised when you don’t get important stuff done.

what I need to do to make my teams and projects successful

the way I balance between the short- and long-term, and what I want to get done over time

one-on-one.

You know nothing, how can you think?

Meta Facebook Instagram Messenger Oculus Threads

special meanings


# 2024-3-5 | W

2004 2006 chrome

Procedure Linkage Table

https://walkingcat.github.io/ch9-index/

lars bak & Dart v8 toit

https://www.google.com/about/careers/applications/jobs/results/?q=chrome%20-os%20-sales%20-manager%20-customer%20-relations%20-writer


https://www.zhihu.com/people/jamesaslan/posts

https://mp.weixin.qq.com/s/W4Dc-3ESWB9k6Z7nLsf8ag

东海集团

chrome/edge/firefox/safari/webkit

pulseaudio

pacmd list-cards


v8 Ulan Degenbaev, Alexei Filippov, Michael Lippautz, and Hannes Payer


pipx install gdown
pipx ensurepath
sudo apt install pipx
spdlog

Hiragana (ひらがな):
Katakana (カタカナ):
Kanji (漢字):

泽野弘之(sa wa no Hiroyuki) call of silence

bioconductor https://github.com/Bioconductor
camicroscope https://github.com/camicroscope/caMicroscope
cncf-tracing https://github.com/jaegertracing/jaeger
ersilia-open-source-initiative https://github.com/ersilia-os
fedora https://gitlab.com/fedora
gnome https://gitlab.gnome.org/GNOME
humanitarian-openstreetmap-team https://github.com/hotosm
linux-kernel
llvm
mdanalysis https://github.com/MDAnalysis/mdanalysis
modeci https://github.com/ModECI
moja-global https://github.com/moja-global
ocaml https://github.com/ocaml/ocaml
odk-x https://github.com/odk-x
openstack https://github.com/openstack
oppia https://github.com/oppia/oppia
parsl https://github.com/Parsl/parsl
perl
qemu
servo
systemd
ushahidi https://github.com/ushahidi
wikimedia


# 2024-3-4 | W

git clone https://github.com/rcore-os/rCore.git
git submodule update --init
rustup component add rust-src llvm-tools-preview
git clone https://github.com/rcore-os/rCore.git --recursive
cd rCore/user
make sfsimg PREBUILT=1 ARCH=x86_64
cd ../kernel
make run ARCH=x86_64 LOG=info

sudo apt install debian-goodies
find-dbgsym-packages [core_path|running_pid|binary_path]

sudo apt install lib32stdc++6-12-dbg lib64stdc++6-12-dbg libstdc++6-12-dbg libx32stdc++6-12-dbg libxdmcp6-dbg

sudo apt update && sudo apt install ubuntu-dbgsym-keyring

vulkanExample = new VulkanExample();
vulkanExample->initVulkan();
vulkanExample->setupWindow();
vulkanExample->prepare();
vulkanExample->renderLoop();

https://github.com/SaschaWillems/Vulkan
git clone --recursive https://github.com/SaschaWillems/Vulkan.git
git submodule init
git submodule update
cmake -B build -G Ninja -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE='Debug'
ln -sfn ./build/compile_commands.json compile_commands.json


git clone https://github.com/cinderblock/node-gyp-test.git
npm install
npm run build
npm --silent start

Each platform has it's own webview control available as a shared library installed with the OS.

MacOS has WKWebKit based on WebKit.

Windows has WebView2 based on Edge/Chromium.

Linux has webkit2gtk based on WebKit.

Tools like Tauri use a simple cross-platform single-header abstraction called webview.h[1].

Electron no longer allows Node.js to be called from renderer processes, all communication with Node.js is done via IPC.

In this case, why do we still need Electron? Why does it have to be tied to V8/Node.js?

The fact that Chromium Embedded Framework exists and is third-party makes me think that Chromium wasn't designed for being embedded, and Electron is filling that gap.

This is elucidated here further here https://trac.webkit.org/wiki/WebKit2:

> it's difficult to reuse their work...if another WebKit-based application or another port wanted to do multiprocess based on Chromium WebKit, it would be necessary to reinvent or cut & paste a great deal of code.

It makes me think that perhaps WebKit was the better choice for embedding. The fact that Node used V8 made Chromium the choice, and that Node being called from the renderer was the original way of working. Maybe because WebKit didn't have a build for Windows was an issue too...

But now that we have Bun, perhaps it's time that WebKit becomes that browser target of choice for desktop apps on macOS.

Unless WebView2 for macOS arrives, which would have a more sane cross-platform story. WebView2 has a very large feature-set though which make take a while to implement for macOS.

[1]: https://github.com/webview/webview/blob/master/webview.h

mozilla 1998
2004

go install github.com/shurcooL/goexec

goexec 'http.ListenAndServe(`:9999`, http.FileServer(http.Dir(`.`)))'

$env:GOOS="js"; $env:GOARCH="wasm"; go build -o main.wasm main.go

go get -u github.com/shurcooL/goexec

cargo add clipboard crossterm

I am pursuing a bachelor's degree in Computer Science and expect to graduate in 2025.

Ever since I was young, I have had a deep interest in programming and tinkering. I started my programming journey by making open-source homebrew apps for the Nintendo 3DS which received 300K+ downloads.

My experience with the open-source community has helped me immensely in my career. In 2019, I participated and won Google Code-in. In 2023, I participated in Google Summer of Code and worked with an amazing open-source project - ScummVM.

I am now looking forward to working with more large open-source projects so that I can further increase my knowledge and skills.

# 2024-3-3 | W

sudo apt install libasan8-arm64-cross
sudo apt remove libasan8-arm64-cross

/sbin/ldconfig -p | grep stdc++
sudo apt install libstdc++-11-dev-arm64-cross

```shell

# aarch64-linux-gnu.cmake

# Toolchain for cross-compiling to AArch64 Linux from x86_64 Linux

set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR aarch64)

# Specify the cross compilers
set(CMAKE_C_COMPILER aarch64-linux-gnu-gcc)
set(CMAKE_CXX_COMPILER aarch64-linux-gnu-g++)

# Set the sysroot (adjust the path to your sysroot location)
set(CMAKE_SYSROOT /usr/aarch64-linux-gnu)

# Configure the search paths for libraries and headers
set(CMAKE_FIND_ROOT_PATH /usr/aarch64-linux-gnu/)

# Adjust the default behavior of the FIND_* commands
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)

```

../ft/target/debug/ft client 192.168.43.246:7878 build.tar.gz

git clone https://github.com/cmu-db/bustub.git

sudo apt-get install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu

export CC=/usr/bin/aarch64-linux-gnu-gcc
export CXX=/usr/bin/aarch64-linux-gnu-g++

cmake -B build -G Ninja -DCMAKE_TOOLCHAIN_FILE=aarch64-linux-gnu.cmake

cmake --build build

tar -cvpzf build.tar.gz build
tar -xvpzf build.tar.gz

nc -l 0.0.0.0 1234 > build.tar.gz
nc 192.168.43.246 1234 < build.tar.gz


make it work
make it correct
make it fast

The traditional way to prove that you’ve achieved code execution is by “popping a calc.”

Mesa is indeed a prominent open-source graphics library that provides implementations for APIs like OpenGL and Vulkan.

Windows does not use Mesa by default; instead, it relies on proprietary drivers from hardware vendors like NVIDIA and AMD, as well as its own set of APIs like Direct3D,

which are part of the DirectX suite for handling multimedia tasks, including video and game programming.

These vendor-specific drivers are optimized for performance on Windows and provide direct support for the GPU hardware they are designed for.


sudo apt-get install alsa-base alsa-utils

kdenlive
gimp

sudo vim config.txt
usb_max_current_enable=1


https://hn.algolia.com/?dateRange=all&page=3&prefix=true&query=docs.google.com%2Fpresentation%2F&sort=byPopularity&type=story

https://news.ycombinator.com/user?id=paulirish

# 2024-3-2 | W


# 2024-3-1 | W

nc -w 3 192.168.43.246 1234 < patch
nc -l 192.168.43.246 1234 > patch


sudo crontab -l

sudo crontab -e
59 22 * * * /sbin/shutdown -h now


Get-Content input | node vj.js

sudo apt install libgl-dev libglew-dev

git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
export PATH="$PATH":`pwd`/depot_tools

mkdir skia
cd skia

gclient config --name . https://skia.googlesource.com/skia.git
gclient sync
git checkout master
git checkout reset --hard c05d2859e10f4e1fb0c6486eebfbe88801202648
git apply ../sezion.patch

./gyp_skia
make -j skia_lib BUILDTYPE=Release

cd out/gyp
make -f libjpeg.Makefile BUILDTYPE=Release
cd ../..


iw wlan0 get power_save

iw wlan0 set power_save off

Allgather Allreduce
his arrangement can be used to perform reduction operations in a distributed manner, such as summing values or finding the maximum, where each node contributes its local data to the operation.


# 2024-2-29 | W


https://mentorship.lfx.linuxfoundation.org/project/df065cf2-c9d2-453f-8624-7d84654d6352

I am currently a master's student at National Taiwan University, dept. of CSIE. Since I enrolled in the AI program, my graduate paper has to be relevant to Artificial Intelligence. Also, I am interested in the implementation of VM. Therefore, I think WasmEdge might be a great starting point. I am excited about what WasmEdge enables developers to do, particularly on embedded devices. My previous project was focus on system performance, in which I use a Linux kernel infrastructure called eBPF to implement it. By participating in WasmEdge, I might be able to juxtapose the VM design between eBPF and WasmEdge, which could benefit my career path.

- I like writing in C++, following Hacker News and experimenting with tech tutorials.
- 3 years of experience writing in C++ and Python through hobby projects at University, internship experience and contributing to qutip-qip (python), scikit-image (python), ns-3(cpp).

I am a fourth-grade university student studying at the National Tsing Hua University. I have a double major, one is computer science and another is quantitative finance.
I enrolled in this program goal is to help me improve my technique. Besides that, I want to join an open source project to learn how the modern software development process. I am interested in how to improve CPU performance. This has many attractive topics, and this has many benchmarks to compare. So I think I can through this program learn many things.
I have many Competition Programming experiences like regional ICPC silver and I joined High Performance Computing competition. For the hardware field, I won the top 10 at the 2023 ICCAD contest. Those competitions gave me more understanding of the computer science field.

# 2024-2-28 | W

https://www.mlsys.ai/

https://mlsys.stanford.edu/

main HPC languages.

How to build a compiler with llvm and MLIR
https://www.youtube.com/playlist?list=PLlONLmJCfHTo9WYfsoQvwjsa5ZB6hjOG5

https://www.sigplan.org/LongTermMentoring/

30/100

https://www.igalia.com/coding-experience/

reddit StackOverflow hackernews youtube twitter

CMake Autotools Meson Bazel

2.19 2.28

https://github.com/congcoi123/tenio

Microsoft's XInput API

MemoryAllocator
June.dll, log.dll, MemoryAllocator.dll, ScriptManager.dll, tcls.dll, tenbase.dll, TenBaseForCross.dll, TenFact.dll, TPFAdapter.dll, TPFCustom.dll, VFS.dll, vfs_config.ini

leveldown - This is typically associated with a low-level database binding for LevelDB, which is a fast key-value storage library written at Google that provides an ordered mapping from string keys to string values.

ig9icd64.dll  Intel Graphics Installable Client Driver

neofetch

nixos

A program is a proof of some theory.

Remote Application Interface Layer


# 2024-2-27 | W

qbblink

QQ browser blink

https://github.com/tokio-rs

https://blog.trailofbits.com/

https://react.dev/blog/2024/02/15/react-labs-what-we-have-been-working-on-february-2024

libClang
libTooling
Clang Plugins


llvm-reduce
mlir-reduce

llvm bugpoint
Crash debugger
Codegen debugger
Miscompilation debugger

optimizer crashes
miscompilations by optimizers
bad native code generation (including problems in the static and JIT compilers).


c reduce cvise

https://users.cs.utah.edu/~regehr/

Convolutional Layers
Fully-Connected (Dense) Layers
Pooling Layers
Activation Functions
Normalization Layers
Dropout Layers
Output Layer

Classification Retrieval Detection Segmentation Self-Driving Synthesis

Another approach is to use Docker containers, where base images can be shared across projects, and only layers that change (e.g., project-specific dependencies) are duplicated. This can save space when multiple projects share a common base.

As of my last update in April 2023, pip does not natively support a system similar to Yarn PnP, but the Python community continuously evolves, and it's possible that new tools or improvements to existing tools could address this issue in the future. For the latest practices and tools, one would need to check the current state of Python packaging tools and community recommendations.

function linear(matrix, vector) {
}

function relu(matrix) {
}

function linear_relu(input, weights) {
  const linearResult = linear(weights, input);
  return relu(linearResult);
}

Tensor model parallelism
pipeline model parallelism

model parallelism

scale the training process

parameter getting bigger -> training is expensive

infer is expensive

Partition Training Data into Batches

scale the training process


https://github.com/WasmEdge/WasmEdge/commit/5e8a06e09f9f167fd87ab1777a21f2fdc5fec4ae#diff-5bbd40f71eadf8454723a9d5b392d1df85fce606926b09936d607569b24820c2

https://chameleoncg.com/careers#job_listing

You can make faults, but people can fix it. It's not a big deal.

achievement always comes with risk.

cmake --install build

r --dir=. target/wasm32-wasi/debug/bug.wasm

get_path_filestat

__GI___fstatat64

https://github.com/WebAssembly/wasi-filesystem?tab=readme-ov-file

https://github.com/emilio


# 2024-2-26 1 | W

WasmEdge::Host::WASI::INode::pathCreateDirectory

Executor::execute

Wasmtime, Wasmer, WAMR, and Wasmi

wasmedge --dir=. target/wasm32-wasi/debug/bug.wasm

https://github.com/gabime/spdlog C++ logging lib

export PATH=/home/tannal/tannalwork/projects/WasmEdge/_install/bin/:$PATH


Serde is a framework for serializing and deserializing Rust data structures efficiently and generically.

wasmedge 2019

https://ferjm.github.io/about/
https://github.com/zhani

The status of HTML5 Forms in servo.

Rust lib Cell

use std::cell::Cell;


HTMLInputElement includes PopoverInvokerElement;

$env:PATH = "C:\Users\tannal\Downloads\LLVM-16.0.6-win64\lib\" + $env:PATH


http://ollehost.dk/blog/

https://github.com/bitshifter

https://github.com/SuperAuguste
https://github.com/rust-lang/rust/commits/master/
https://github.com/paperdave


https://herbsutter.com/

# 2024-2-25 |

sudo perf record -g ./a.out

sudo perf report


```bash

git clone https://github.com/gperftools/gperftools
cd gperftools
./autogen.sh
./configure
make
sudo make install

```

goal -> approaching -> something goes wrong (else seems good) -> stop

https://cloud.google.com/tpu tpu is a money maker for google cloud

digital archive for research
computational linguistics NLP


.\vcpkg install tcmalloc
.\vcpkg remove --outdated

https://paperswithcode.com/about

A unsolved problem and a solution is a achievement.

Popular problems/field are definitly not hard.
Real hard problems people never think about them.

AI workloads ML Optimized Hardware(training infer)

Image classification standford ImageNet Computer Vision

speech recognization
https://www.openslr.org/12

slido.com

sudo apt-get install google-perftools graphviz

Gperf tools

nagoya 名古屋市

https://codesearch.debian.net/

vector search

https://github.com/asb

get one thing down

Godbolt https://drive.google.com/file/d/119mLhxQryX7uu7ORaQNT_ri1QLhFqkVj/view

LLVM OPT Pipeline Viewer
Link: https://godbolt.org/z/xa7q4GToz

https://www.fsf.org/community/

FSF/GNU

# 2024-2-24 |

https://www.kxxt.dev/about/

https://spencerwoo.com/about

https://github.com/bcardosolopes

https://boards.greenhouse.io/skydio

https://nikhilism.com/resume


apport-unpack /var/crash/ .
gdb ../a.out CoreDump

sudo apt -y install linux-image-$(uname -r)-dbgsym --allow-unauthenticated

sudo apt install linux-crashdump crash

sudo vim ~/.config/apport/settings

[main]
unpackaged=true

cat /proc/sys/kernel/core_pattern

https://www.codethink.co.uk/join-us.html

https://blog.reverberate.org/

https://github.com/haberman

https://lucumr.pocoo.org/about/

https://github.com/kevin-lesenechal

sudo chmod -R g+w

https://github.com/kubernetes/kubernetes/issues/96564

If you don't believe it, you can't understand it.

Flap Hero relies on several excellent third-party libraries:
Assimp to load 3D models,
SoLoud for audio,
stb to load textures and fonts, and
GLFW for desktop windowing & input.

RCU grace periods

https://github.com/arc80/FlapHero

ps --ppid 2 -p 2 --deselect

https://wpt.live/html/semantics/embedded-content/the-canvas-element/imagedata.html

https://wpt.fyi/results/html/semantics/embedded-content/the-canvas-element/imagedata.html?label=master&label=experimental&aligned&q=imagedata.html

https://blog.perplexity.ai/careers

https://www.centricular.com/contact/

Please Take A Look. PTAL

https://xkcd.com/927/

SMI heap integer

# 2024-2-23 |

npx create-next-app -e with-supabase todo-base

https://smallcultfollowing.com/babysteps/blog/

style -> layout -> render

SpecialCasing.txt
Abstraction Discipline

While work is making money for a bussiness, why should they work for free?

The more innovations happens in a field, the less people who in the field know.

https://jakstys.lt/2023/microsoft-git/


# 2024-2-22 |

https://github.com/servo/servo/commits?author=Loirooriol

chromium test-262 webkit cog Mesa3D LLVM WPT Gecko-dev

linux Webassembly whatwg csswg html skia RISC-V servo Babel

ECMA262 WebRTC [Khronos VK-GL-CTS] MDN Gstreamer Libsoup Epiphany

C:\Program Files (x86)\Microsoft Visual Studio\2019\BuildTools\Common7\Tools\Microsoft.VisualStudio.DevShell.dll

$vsPath = "C:\Program Files (x86)\Microsoft Visual Studio\2019\BuildTools\"
Import-Module (Join-Path $vsPath "Common7\Tools\Microsoft.VisualStudio.DevShell.dll")
Enter-VsDevShell -VsInstallPath $vsPath -SkipAutomaticLocation -DevCmdArguments "-arch=x64 -host_arch=x64 -winsdk=10.0.17763.0"
LLVM-16.0.6-win64/lib/cmake/llvm/LLVMExports.cmake

C:\Program Files (x86)\Windows Kits\10\Include\10.0.17763.0

set_target_properties(LLVMDebugInfoPDB PROPERTIES
  INTERFACE_LINK_LIBRARIES "C:/Program Files (x86)/Microsoft Visual Studio/2019/BuildTools/DIA SDK/lib/amd64/diaguids.lib;LLVMBinaryFormat;LLVMObject;LLVMSupport;LLVMDebugInfoCodeView;LLVMDebugInfoMSF"
)

https://lexi-lambda.github.io/about.html

```bash

$llvm = "LLVM-16.0.6-win64-MultiThreadedDLL.zip"
curl -sLO https://github.com/WasmEdge/llvm-windows/releases/download/llvmorg-16.0.6/LLVM-16.0.6-win64-MultiThreadedDLL.zip -o $llvm
Expand-Archive -Path $llvm

$llvm_dir = "C:\Users\tannal\Downloads\LLVM-16.0.6-win64\lib\cmake\llvm"
# Use clang-cl as the compiler.
# Comment out the following two lines to use MSVC.
$Env:CC = "clang-cl"
$Env:CXX = "clang-cl"

$Env:CC = "clang"
$Env:CXX = "clang"


cmake -Bbuild -GNinja -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreadedDLL "-DLLVM_DIR=$llvm_dir" -DWASMEDGE_BUILD_TESTS=ON -DWASMEDGE_BUILD_PACKAGE="ZIP" .

cmake --build build

```

https://hackmd.io/@sysprog/ByLJ8DUFT?fbclid=IwAR2ZXqV3Ddv3nSurZcdZINEBv46R-jpZCxa3_cYJa56gCV1j-iNvhLyQSjs

https://twitter.com/jimkxa

https://github.com/cncf/mentoring/tree/main/programs

https://github.com/philip-lamb

https://tigercosmos.xyz/post/2023/11/python/2023pycon-apac-sprint/?fbclid=IwAR2s37xVbg0iZ0StyiQaX_8YdJDryEIIL_NoIdH0hYM91Gp0h0_4PtAcTac

https://github.com/kennykerr

https://kennykerrca.wordpress.com/courses/

https://github.com/microsoft/windows-rs

https://canonical.com/careers/engineering

The sum of the first n odd numbers is n^2
The sum of the first n even numbers is n^2


https://github.com/zed-industries/zed?tab=readme-ov-file

https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html?highlight=lifetime#lifetime-elision

every reference in Rust has a lifetime

s: Scanner<'s>

The <'s> part is a lifetime specifier. It tells the Rust compiler that instances of Scanner will contain references that are valid for the lifetime 's. This is part of Rust's borrow checker system, which ensures that references do not outlive the data they point to.

machine learning models, simulations, and graphical rendering

Streaming Multiprocessors
registers
L1 cache and shared memory per SM
a large L2 cache of 40MB that is shared across all SMs
80GB of HBM (High Bandwidth Memory)

Ampere A100 GPU

GPU memory high latency and high bandwidth

Nvidia A100 thread 221,184
AMD Rome 7742 24,888
Intel Xeon 8280 12,727

memory latency

GigaFlops Memory Bandwidth compute indensity

computing indensity = flops / data rate

stephen jones nvidia

https://github.com/sts10/

https://github.com/symao/

https://github.com/ROCm/HIP

https://github.com/airbnb

Adobe After Effects

https://git.nju.edu.cn/hengxin/compilers-lectures/-/tree/master/2023?ref_type=heads

projection push down

# 2024-2-21 |

ggml https://github.com/NVIDIA/TensorRT

https://docs.helix-editor.com/keymap.html#view-mode

http://antirez.com/latest/0

https://github.com/hrvach/deskhop

bootstrap processor & application processor idle wait

https://www.zhihu.com/question/67749141

Intel Management Engine (ME) 32bit cpu 1.7MB DMA NIC

pci bus / pcie bus / memory bus

pch sata usb nic pcie attached ssd

https://eprint.iacr.org/2016/086.pdf

![Alt text](image-19.png)

https://people.csail.mit.edu/devadas/

February 21st until April 3rd

https://gitlab.gnome.org/GNOME
https://www.qemu.org/docs/master/devel/submitting-a-patch.html
https://github.com/systemd/systemd
https://github.com/open-telemetry

https://news.ycombinator.com/item?id=32540883

executing + rendering remote code in a sandboxed window

data data structure proceducre
fastpath slowpath typical case edge case

mmap brk 4kb page
memory allocator
ptmalloc tcmalloc jemalloc
arena malloc_state linked list
malloc_chunk double linked list
bins bitmap of bins
fastbins smallbins unsorted bins largebins unsortedbins top chunk
malloc free

..\..\build\bin\yolov3-tiny -m yolov3-tiny.gguf -i dog.jpg

Invoke-WebRequest -Uri https://pjreddie.com/media/files/yolov3-tiny.weights -OutFile yolov3-tiny.weights
Invoke-WebRequest -Uri https://raw.githubusercontent.com/pjreddie/darknet/master/data/dog.jpg -OutFile dog.jpg

https://cs224d.stanford.edu/syllabus.html

https://www.tesble.com/10.1145/1238844.1238853

https://dsf.berkeley.edu/papers/ERL-M85-95.pdf

https://timilearning.com/posts/mit-6.824/lecture-3-gfs/

https://aods.cryingpotato.com/
https://.github.io/Pages/
https://ferd.ca/

Beyond good grades, good GRE scores, and positive recommendation letters, the one thing that can improve a student's chances of admission into our program is a track record of research publication. A publication in a reputable conference really makes an application stand out.

DeepScale Tesla

https://acl.inf.ethz.ch/teaching/
https://acl.inf.ethz.ch/teaching/fastcode/2023/

Machine Learning
Database Software
Computer Graphics and Games

Dense Linear Algebra
Sparse Linear Algebra
Spectral Methods
N-Body Methods
Structured Grids
Unstructured Grids
Monte Carlo

https://www.cs.cornell.edu/~bindel/

https://www.cs.cornell.edu/courses/cs4220/2023sp/schedule.html

https://patterns.eecs.berkeley.edu/

Krste Asanovic
Ras Bodik https://homes.cs.washington.edu/~bodik/index.html
Bryan Christopher Catanzaro
Joseph James Gebis
Parry Husbands
Kurt Keutzer
David A. Patterson
William Lester Plishker
John Shalf
Samuel Webb Williams
Katherine A. Yelick

V = sum of all value people think you (or your work) have

https://ucb-wsc-fa23.github.io/#weekly-schedule

https://slack-chats.kotlinlang.org/?utm_campaign=slack_promo&utm_medium=survey&utm_source=alchemer

https://knoxxs.github.io/assets/garbageCollection2/a_generational_mostly_concurrent_garbage_collector.pdf

https://knoxxs.github.io/chat/architecture/real-time/2015/11/23/chat-architecture-everywhere/

https://hsmemo.github.io/

# 2024-2-20 |

https://people.eecs.berkeley.edu/~matei/#teaching

When you found a problem, the first thing you do is ask someone.

It's skill and connection issue to know someone who can answer your question.

Hard Work alone doesn't get you what you want.
You have to make something good.


```bash

objdump -d test/plus.run --disassemble=our_code_starts_here

```

Inter-Operator (Vertical)

https://www.twitch.tv/videos/2065150462

https://twitter.com/arighi

# 2024-2-19 |

JAX/Pytorch

https://github.com/soulteary/tenant-point

language model

model (AI algoirthms)
train & evaluate (dataset loss refine reforcement)
a model file

runtime eat model file then do the magical controlled by the model parameters

salesforce nvidia

model = keras.Sequential
model.summary()
model.compile()
model.fit()
model.evaluate()
model.save()

train keras.datasets.mnist.load_data()
convert



![Alt text](image-16.png)
![Alt text](image-17.png)
![Alt text](image-18.png)

https://www.cs.columbia.edu/~blei/fogm/2023F/readings.html

# 2024-2-18 |

https://twitter.com/ylecun

sudo apt-get install gcc-arm-none-eabi

获得在留资格认定证明以后，在日本驻外使领馆申请签证时，一般需要以下文件：

护照 签证申请书

证件照(1～2张)(长4.5cm×宽4.5cm)* 也有要求宽3.5cm的日本驻外使领馆

在留资格认定证明及复印件

IPA的各类资格https://www.jitec.ipa.go.jp/Lpic

https://www.lpi.org/ja/AWS/GCP/Azure相关，首推AWS其中IPA的资格里除了iパス以外都是国家资格，可以在申请高度人才时获得加分（1个5分，多个10分）有拿永驻身份的需求的话，推荐IPA的资格

https://www.zhihu.com/question/379943332


https://www.youtube.com/watch?v=_enXuIxuNV4&t=25m33s

https://sec-wiki.com/

not by design, you have to hack very hard.

qemu-system-x86_64 -kernel linux/arch/x86_64/boot/bzImage -initrd initramfs.img -append "console=ttyS0 ip=dhcp debug" -nographic -m 1G


You can use $_ or !$ to recall the last argument of the previous

tar -czvf boa.tar.gz boa

nc -w 3 192.168.43.183 1234 < boa.tar.gz

nc -l 192.168.43.26 1234 | uncompress -c | tar xvfp -
nc -l -p 1234 | uncompress -c | tar xvfp -
nc -l 192.168.43. 1234 > boa.tar.gz

dumpbin /exports /symbols runtime\our_code.lib

https://askubuntu.com/questions/105848/rsync-between-two-computers-on-lan

# 2024-2-17 |

https://www.cs.cmu.edu/~fp/courses/15411-f14/schedule.html

go test -run TestSearchOnDisk -v

https://lmsys.org/about/

https://learning-systems.notion.site/learning-systems/AI-Systems-LLM-Edition-294-162-Fall-2023-661887583bd340fa851e6a8da8e29abb

git clone https://github.com/zeux/niagara.git --recursive

git clone https://github.com/ssloy/tinyrenderer.git

https://www.youtube.com/watch?v=RCbxOZ9qYBw&6m50s

# 2024-2-16 |

https://developer.valvesoftware.com/wiki/Valve_Hammer_Editor

context for coding
context for thinking

https://www.bilibili.com/video/av89085561?t=121

https://www.youtube.com/watch?v=JLCIzZ1jrx8&t=5m20s

https://www.youtube.com/watch?v=sh6AYvMBERE&&t=32m40s

install debug symbols for bpf user space stack trace

https://askubuntu.com/questions/487222/how-to-install-debug-symbols-for-installed-packages

https://www.gnu-linux.rocks/

https://www.berrange.com/

https://github.com/yifengyou

vcpkg remove zlib

https://github.com/meemknight/

```bash

git clone https://github.com/meemknight/ourCraft.git

```

```bash

git clone https://github.com/zpl-c/enet.git

cmake -B build -DENET_SHARED=1 -DCMAKE_BUILD_TYPE=Release

cmake --build build

vcpkg install enet

# this is heuristically generated, and may not be correct
find_package(unofficial-enet CONFIG REQUIRED)
target_link_libraries(main PRIVATE unofficial::enet::enet)

```

https://salsa.debian.org/kernel-team/

https://twitter.com/paulmckrcu

https://investor.apple.com/investor-relations/default.aspx

15-20 people

Eric Schmidt
Carol Bartz
Bill Joy

https://github.com/vosen/ZLUDA

https://ir.bilibili.com/en/financial-information/#hkex

https://ir.baidu.com/financial-reports/

https://www.tencent.com/en-us/investors/financial-reports.html

https://www.alibabagroup.com/en-US/ir-financial-reports-financial-results

Best user is great than best coder/implementer.

# 2024-2-15 |

make defconfig

echo "CONFIG_NET_9P=y" >> .config
echo "CONFIG_NET_9P_DEBUG=n" >> .config
echo "CONFIG_9P_FS=y" >> .config
echo "CONFIG_9P_FS_POSIX_ACL=y" >> .config
echo "CONFIG_9P_FS_SECURITY=y" >> .config
echo "CONFIG_NET_9P_VIRTIO=y" >> .config
echo "CONFIG_VIRTIO_PCI=y" >> .config
echo "CONFIG_VIRTIO_BLK=y" >> .config
echo "CONFIG_VIRTIO_BLK_SCSI=y" >> .config
echo "CONFIG_VIRTIO_NET=y" >> .config
echo "CONFIG_VIRTIO_CONSOLE=y" >> .config
echo "CONFIG_HW_RANDOM_VIRTIO=y" >> .config
echo "CONFIG_DRM_VIRTIO_GPU=y" >> .config
echo "CONFIG_VIRTIO_PCI_LEGACY=y" >> .config
echo "CONFIG_VIRTIO_BALLOON=y" >> .config
echo "CONFIG_VIRTIO_INPUT=y" >> .config
echo "CONFIG_CRYPTO_DEV_VIRTIO=y" >> .config
echo "CONFIG_BALLOON_COMPACTION=y" >> .config
echo "CONFIG_PCI=y" >> .config
echo "CONFIG_PCI_HOST_GENERIC=y" >> .config
echo "CONFIG_GDB_SCRIPTS=y" >> .config
echo "CONFIG_DEBUG_INFO=y" >> .config
echo "CONFIG_DEBUG_INFO_REDUCED=n" >> .config
echo "CONFIG_DEBUG_INFO_SPLIT=n" >> .config
echo "CONFIG_DEBUG_FS=y" >> .config
echo "CONFIG_DEBUG_INFO_DWARF4=y" >> .config
echo "CONFIG_DEBUG_INFO_BTF=y" >> .config
echo "CONFIG_FRAME_POINTER=y" >> .config


qemu-system-x86_64 \
    -kernel arch/x86/boot/bzImage \
    -initrd initramfs.img \
    -append "console=ttyS0 root=/dev/ram ip=dhcp" \
    -m 2G \
  -nographic


sudo apt-get install initramfs-tools-core

sudo apt-get -y install util-linux

https://dslab.epfl.ch/teaching/pocs/

https://fleuret.org/dlc/#lecture-10

https://github.com/0xfe

https://github.com/0xfe/vexflow/issues/520

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib/

https://syzkaller.appspot.com./upstream
https://github.com/thaytan/gst-tutorial-lca2018

gcc [0] has a list of maintainers, which features a lot of redhat email addresses. The ruby maintainer is employed by Heroku. CPython is maintained by a RH employee. The linux kernel is mostly comprised of people paid to develop by their employers.

https://www.fermyon.com/

Perfetto

https://fluendo.talentclue.com/en/node/102174096/4590

https://fluendo.com/en/careers/#jobs


https://github.com/lpinca

https://www.youtube.com/watch?v=aKDWWICgfA0

rust apache eclipse mozilla

http://graphics.berkeley.edu/people/jObrien-publications.html

Now you are a cs professor, I give you slides one by one, you expain the point and great idea in it.

ucb cs 169 126 188 162 186 170 182 161 189
cs 169

cs 186 database systems
cs 162 operating systems
cs 188 intro to AI


https://www.cs.cmu.edu/~zhihaoj2/#teaching

https://courses.cs.washington.edu/courses/cse312/22sp/slides/

src/include/executor/hashjoin.h query execution

Nested Loop Join sort-merge hash join

https://www.citusdata.com/jobs microsoft

https://github.com/apache/arrow

https://github.com/citusdata/citus

# 2024-2-14 |

cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DENABLE_EXAMPLES=ON '&&' ninja -v

https://github.com/gregjopa

https://github.com/gregjopa/piano-flash-cards.git

https://vexflow.com/

https://archive.org/details/SalamanderGrandPianoV3

codesandbox

https://investor.nvidia.com/financial-info/financial-reports/

https://www.intc.com/financial-info/financial-results

https://investors.arm.com/financials/quarterly-annual-results

# 2024-2-13 |

start .

https://github.com/julioromano/skeleton-android

interface vs implementation

I still should try weird things courageously.

# 2024-2-12 |

https://git-scm.com/book/en/v2

Nick hengeveld Git 2005 9.26

# 2024-2-10 |

you need to initialise a window before you can load a texture (OpenGL needs a current context!)

```bash

git clone https://github.com/mit-pdos/xv6-public.git

```

entity components systems

joma youtube tech lear

vcpkg install sdl2:x64-windows

vcpkg list --triplet x64-windows

Those Who Do Not Learn History Are Doomed To Repeat It.

https://salsa.debian.org/public

https://courses.cs.washington.edu/courses/csep551/17wi/week5.pdf

https://oslab.kaist.ac.kr/courseware/

localStorage.clear();

objdump -S kernel > kernel.asm
objdump -t kernel | sed '1,/SYMBOL TABLE/d; s/ .* / /; /^$/d' > kernel.sym
dd if=/dev/zero of=xv6.img count=10000
dd if=bootblock of=xv6.img conv=notrunc
dd if=kernel of=xv6.img seek=1 conv=notrunc

http://www.cs.cmu.edu/~15451-f23/schedule.html

https://danielanderson.net/

https://users.cs.utah.edu/~aburtsev/5460/2023-spring/

https://www.cs.virginia.edu/~evans/

https://uvatoc.github.io/post/page/4/

https://pdos.csail.mit.edu/6.S081/2023/schedule.html

https://css.csail.mit.edu/6.858/2023/

# 2024-2-9 |

# 2024-2-8 |


don't repeat yourself.

https://training.linuxfoundation.org/training/a-beginners-guide-to-linux-kernel-development-lfc103/

```bash

sudo apt install nfs-kernel-server
sudo systemctl start nfs-kernel-server.service

sudo vim /etc/exports
/home *(rw,sync,no_subtree_check)

sudo exportfs -a

```

sudo apt install build-essential


# 2024-2-7 |

# 2024-2-6 |

process.stdout.write

# 2024-2-5 |

ttl.sh


```bash

wget https://github.com/second-state/LlamaEdge/releases/download/0.2.14/llama-simple.wasm

```

arp -a

C:\\Users\\tannal/.ssh/known_hosts:1

```bash
cd /

sudo tar -cvpzf backup.tar.gz --exclude=/backup.tar.gz --exclude=/proc --exclude=/tmp --exclude=/mnt --exclude=/dev --exclude=/sys --exclude=/run --exclude=/media --exclude=/var/log --exclude=/var/cache/apt/archives --exclude=/usr/src/linux-headers* --exclude=/home/*/.gvfs --exclude=/home/*/.cache --exclude=/home/*/.local/share/Trash /

sudo tar -xvpzf /path/to/backup.tar.gz -C /media/whatever --numeric-owner

mkdir /proc /sys /mnt /media

```

```bash

export PATH=/home/tannal/go/bin:$PATH

go install github.com/seaweedfs/seaweedfs/weed@latest

weed server -dir=.

weed volume -dir="." -mserver="192.168.43.27:9333" -port=9433

```

https://github.com/seaweedfs/seaweedfs/releases

https://www.cs.rit.edu/~ats/books/ooc.pdf

pointer wizzling

# 2024-2-4 |

Do the right shit down with a foolish mind.

getconf LEVEL1_DCACHE_LINESIZE

/sys/devices/system/cpu/cpu0/cache/

https://dblp.org/pid/g/GoetzGraefe.html

Because program are limited, if you only need to handle small amount of cases.

Examples that demostrate idea are useful.

/usr/lib/xscreensaver/blitspin

master failure

Go plugin https://pkg.go.dev/plugin

```bash

cd src/main

go run mrworker.go wc.so

go build -buildmode=plugin ../mrapps/wc.go && go run mrmaster.go pg-*.txt


```

tail latency

availability replication

recoverability logging

Don't think unless you are enough familiar with the things you think about.

does the get return the value of the last put?

mapreduce

replication raft libaray

replicated key value storage

shared key value service

x86 gdt

Redhat，SUSE，Cannonical

"js/ts.implicitProjectConfig.checkJs": true

Introduction to Algorithms, A creative approach

Introduction to Algorithms.

http://www.algorithmsilluminated.org/

# 2024-2-3 1+1 |

Lua Roberto Ierusalimschy
Waldemar Celes
Luiz Henrique de Figueiredo

https://pismin.com/


```bash

https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git

sudo apt-get install build-essential vim git cscope libncurses-dev libssl-dev bison flex

sudo apt-get install git-email

git commit -s -m "KBuild: change kernel version"

scripts/decode_stacktrace.sh ./vmlinux < panic_trace.txt

```
![Alt text](image-15.png)

[PATCH RFC]

git format-patch -1 --pretty=fuller 052f12c6a66685b0b2508e7ecedd6115df4d2573

https://github.com/servo/servo/pull/31108

bits transfer
sudo make modules_install
sudo make install
sudo reboot

# 2024-2-2 1 | 1

git pull

vcpkg update


```bash

git clone https://github.com/ggerganov/whisper.cpp.git


sudo apt update && sudo apt install libsdl2-dev

bash ./models/download-ggml-model.sh base.en

main -m models/ggml-base.en.bin -f samples/jfk.wav


WHISPER_CUBLAS=1 make stream -j 4
stream -m ./models/ggml-base.en.bin -t 8 --step 500 --length 5000

```

![Alt text](./image-12.png)

![Alt text](./image-13.png)

![Alt text](image-14.png)

std::promise

fwrite

fsync flush dirty pages blocking

direct kernel bypass

direct page cache

linux page cache clock lru-k dustbin

if (buf_state & BM_DIRTY) flush out

index auery background

priority hints

https://dbdb.io/stats

multiple pools pre fetch scan sharing buffer pool bypass

per database buffer pool

per page type buffer pool

frame[]

frame (buffer for postgresql) write through cache write back cache write ahead log

FlushBuffer

latch vs lock

page table vs page directory

lock is protect user's concept (logical contents for user, transactions)
latch is used protect interrnal structure in database. (typical mutex)

# 2024-2-1 |

在gradle.properties 文件中添加如下指令：

android.injected.testOnly=false

sudo apt install coturn

sudo vim /etc/turnserver.conf
turnserver --log-file stdout -p 10088

sudo systemctl daemon-reload


systemctl status coturn
sudo systemctl restart coturn
sudo journalctl -u coturn

sudo openssl req -x509 -newkey rsa:1024 -keyout /etc/turn_server_key.pem -out /etc/turn_server_cert.pem -days 9999 -nodes
sudo openssl req -x509 -newkey rsa:1024 -keyout /etc/turn_key.pem -out /etc/turn_cert.pem -days 9999 -nodes
sudo openssl req -x509 -newkey rsa:1024 -keyout /usr/local/etc/turn_server_pkey.pem -out /usr/local/etc/turn_server_cert.pem -days 9999 -nodes


/usr/local/etc/turn_server_pkey.pem

```bash
listening-ip=10.0.12.15

listening-port=13478

tls-listening-port=15349

relay-ip=10.0.12.15

external-ip=124.223.112.154
realm=haha

lt-cred-mech

no-cli

user=tannal:tannal
```

lsof -i:10088

# 2024-1-31 |

beat per minute

https://wiki.termux.com/wiki/Installation

https://github.com/termux/termux-app/releases/download/v0.118.0/termux-app_v0.118.0+github-debug_arm64-v8a.apk

http-server storage/shared/DCIM/

pkg upgrade && pkg update

termux-change-repo

pkg install nodejs

npm i -g http-server

http-server

termux-setup-storage

cd storage

前奏 主歌A1 A2 副歌B1 B2 间奏1 主歌A2 副歌 B1 B2 间奏2/桥段 副歌 B1 B2 尾奏

intro verse chorus Interlude verse chorus bridge chorus outro

When to give up?

1. When you run out of ideas.
2. things just don't work

don't really give up, write down your attempt and most time you will come back to it in the future.

redshift

# 2024-1-30 |

create table schema catalog

reinterpret_cask<int32_t*> (address)

https://www.andrew.cmu.edu/user/mm6/95-733/iot/The_Computer_For_The_21st_Century.pdf

https://github.com/pdf2htmlEX/pdf2htmlEX

You don't need to explain when no one ask for an explaination.

https://en.wikipedia.org/wiki/Implicit_learning#cite_note-1

How does a CPU communicate with a GPU? https://news.ycombinator.com/item?id=30860259

NAND2TETRIS
CS61C
Computer Architecture: A Quantitative Approach and Computer Organization and Design: RISC-V edition
Onur Mutlu's lectures


```
$env:ANDROID_HOME="C:\Users\tannal\AppData\Local\Android\Sdk"
[System.Environment]::SetEnvironmentVariable('ANDROID_HOME', 'C:\Users\tannal\AppData\Local\Android\Sdk', [System.EnvironmentVariableTarget]::User)
```

_install/include/pgtypes_numeric.h

PGTYPESnumeric_add

typedef unsigned char NumericDigit;
typedef struct
{
	int			ndigits;		/* number of digits in digits[] - can be 0! */
	int			weight;			/* weight of first digit */
	int			rscale;			/* result scale */
	int			dscale;			/* display scale */
	int			sign;			/* NUMERIC_POS, NUMERIC_NEG, or NUMERIC_NAN */
	NumericDigit *buf;			/* start of alloc'd space for digits[] */
	NumericDigit *digits;		/* decimal digits */
} numeric;

```bash

git clone https://github.com/MetaCubeX/ClashMetaForAndroid

git submodule update --init --recursive

gradlew.bat app:assembleMeta-AlphaRelease -Dfile.encoding=GBK

gradlew.bat app:assembleMeta-AlphaRelease --scan -Dfile.encoding=GBK

gradlew.bat app:assembleMeta-AlphaRelease

```

getconf LEVEL1_DCACHE_LINESIZE

LEVEL1_DCACHE_LINESIZE


# 2024-1-29 |


export CC=/usr/bin/clang
export CXX=/usr/bin/clang++

$env:VERBOSE = "TRUE"

cmake --build build

https://www.cs.cornell.edu/courses/cs6120/2023fa/schedule/

https://lec.inf.ethz.ch/DA/2017/slides/daLecture3.en.handout.4x4.pdf

https://www.cs.cornell.edu/~eva/
https://www.cs.cornell.edu/home/kleinber/

core team (0-20) other roles

text editor code editor IDE
text editor rich text editor design tools figma

multimedia image & video & audio

https://twitter.com/cHHillee

https://github.com/MrDHat

https://www.amazon.com/Real-Time-Collision-Detection-Interactive-Technology/dp/1558607323

Chess players don't base their play on pure problem solving either. They memorize and train specific plays.
The original AI for chess is actually doing problem "solving".

https://github.com/kth-competitive-programming/kactl/tree/main

https://blog.mitrichev.ch/
Egor Kulikov

https://codeforces.com/profile/PavelKunyavskiy

split -l 1000 ggml.c

GELU (Gaussian Error Linear Unit), a popular activation function in neural networks.

https://github.com/pytorch/pytorch/blob/ee3dfbbe470822a50516310384ecce071ec79f7c/test/inductor/test_torchinductor.py#L2439

cloc --exclude-lang=DTD,Lua,make .
cloc --include-lang=Python,C++ .

Tensor library for machine learning

chrome://omnibox/

https://github.com/ggerganov/ggml

./examples/gpt-2/download-ggml-model.sh 117M

./build/bin/gpt-2 -m models/gpt-2-117M/ggml-model.bin -p "This is an example"

```bash

git clone https://github.com/ggerganov/ggml
cmake -S . -B build -G Ninja

ninja -C build

```

https://twitter.com/cHHillee

https://github.com/MrDHat

https://www.amazon.com/Real-Time-Collision-Detection-Interactive-Technology/dp/1558607323

Chess players don't base their play on pure problem solving either. They memorize and train specific plays.
The original AI for chess is actually doing problem "solving".

https://github.com/kth-competitive-programming/kactl/tree/main

https://blog.mitrichev.ch/
Egor Kulikov

https://codeforces.com/profile/PavelKunyavskiy

split -l 1000 ggml.c

GELU (Gaussian Error Linear Unit), a popular activation function in neural networks.

https://github.com/pytorch/pytorch/blob/ee3dfbbe470822a50516310384ecce071ec79f7c/test/inductor/test_torchinductor.py#L2439

cloc --exclude-lang=DTD,Lua,make .
cloc --include-lang=Python,C++ .

Tensor library for machine learning

chrome://omnibox/

https://github.com/ggerganov/ggml

./examples/gpt-2/download-ggml-model.sh 117M

./build/bin/gpt-2 -m models/gpt-2-117M/ggml-model.bin -p "This is an example"

```bash

git clone https://github.com/ggerganov/ggml
cmake -S . -B build -G Ninja

ninja -C build

```

https://twitter.com/cHHillee

https://github.com/MrDHat

https://www.amazon.com/Real-Time-Collision-Detection-Interactive-Technology/dp/1558607323

Chess players don't base their play on pure problem solving either. They memorize and train specific plays.
The original AI for chess is actually doing problem "solving".

https://github.com/kth-competitive-programming/kactl/tree/main

https://blog.mitrichev.ch/
Egor Kulikov

https://codeforces.com/profile/PavelKunyavskiy

split -l 1000 ggml.c

GELU (Gaussian Error Linear Unit), a popular activation function in neural networks.

https://github.com/pytorch/pytorch/blob/ee3dfbbe470822a50516310384ecce071ec79f7c/test/inductor/test_torchinductor.py#L2439

cloc --exclude-lang=DTD,Lua,make .
cloc --include-lang=Python,C++ .

Tensor library for machine learning

chrome://omnibox/

https://github.com/ggerganov/ggml

./examples/gpt-2/download-ggml-model.sh 117M

./build/bin/gpt-2 -m models/gpt-2-117M/ggml-model.bin -p "This is an example"

Set-ExecutionPolicy Unrestricted

even-better-toml

New-Item -ItemType SymbolicLink -Name compile_commands.json -Target .\build\compile_commands.json

mklink /d compile_commands.json .\build\compile_commands.json

sudo vim /etc/systemd/system/docs.service

/proc/28647/environ

game loop
handle user input
change state
draw a frame

We say a tool is successful when a ordinary people can use it without knowing how it works.

std::tuple

std::component

entity components systems composition oriented design

Object Orient Design

combox tab imGui

pip install gdown

gdown --id

# 2024-1-28 |

nc -u 127.0.0.1 14000

sudo tcpdump -i any udp port 14000
sudo tcpdump -i any tcp port 10001

https://www.youtube.com/watch?v=G4wpDNa5Bm4&list=PL_xRyXins84_Jf-aCh7chj47HR4oZLPwK

allowPorts = [
  { start = 10000, end = 110000 },
  { start = 27015, end = 27015 }
]

include("C:/Users/tanna/tannalwork/projects/vcpkg/scripts/buildsystems/vcpkg.cmake")

https://www.mingw-w64.org/

https://github.com/skeeto/w64devkit

https://duckdb.org/

winget install --id=mesonbuild.meson  -e

src/include/storage/table/tuple.h

src/include/storage/page/page.h

https://news.ycombinator.com/from?site=glandium.org

https://calendar.perfplanet.com/2023/

RTT from Dong Guan, GuangDong to ShangHai is around 92 80 69 63

RTT from Dong Guan, GuangDong to BeiJing is around 103 71 79 80

RTT from Dong Guan, GuangDong to Washington is around 236 352 280 188

https://hpbn.co/

If you look at the final part of the book “Browser APIs and Protocols” it includes WebSockets and WebRTC. It looks completely up to date. You can handle practically any Web network problem with some combination of XHR, WebSockets and WebRTC.

https://github.com/google-deepmind/alphageometry

export CC=/usr/bin/clang
export CXX=/usr/bin/clang++

cmake -S . -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE=Debug -G Ninja -DCMAKE_CXX_COMPILER=/usr/bin/clang++ -DCMAKE_C_COMPILER=/usr/bin/clang

llvm::LLVMContext
llvm::Module
llvm::IRbuilder


Entry Basic Block
Control Flow Blocks

# 2024-1-27 |

llvm-config

sudo update-alternatives --list cc

llvm.org/docs/LangRef.html
https://llvm.org/docs/LangRef.html#langref-datalayout


wget https://apt.llvm.org/llvm.sh
chmod +x llvm.sh
sudo ./llvm.sh <version number>

sudo apt install nfs-kernel-server
systemctl status nfs-server

/home/tannal/ 192.168.43.246(rw, sync, no_subtree_check)

deb http://apt.llvm.org/bookworm/ llvm-toolchain-bookworm-18 main
deb-src http://apt.llvm.org/bookworm/ llvm-toolchain-bookworm-18 main


CMakePresets.json – project-provided
CMakeUserPresets.json – user-specific

"LLVM_INCLUDE_BENCHMARKS": false,
 "LLVM_INCLUDE_EXAMPLES": false,
 "LLVM_INCLUDE_RUNTIMES": false,
 "LLVM_INCLUDE_TESTS": false,
 "LLVM_ENABLE_PROJECTS": "clang;lld",
 "LLVM_PARALLEL_LINK_JOBS": "1",
 "LLVM_TARGETS_TO_BUILD": "X86"

llvm compilers
plrt v8 jsc toit dart spidermonkey cpython

# 2024-1-26 |

https://github.com/HMCL-dev/HMCL/releases/download/release-3.5.5/HMCL-3.5.5.jar

serverAddr = "124.223.112.154"
serverPort = 10086

[[proxies]]
name = "test-tcp"
type = "tcp"
localIP = "127.0.0.1"
localPort = 3000
remotePort = 13000


pathname(string) -> dentry

namei pathname -> inode

LL LL(k) LR LR(k) LALR GLR

# 2024-1-25 |

GNOME Mboalab MDAnalysis OCaml ODK-X Oppia QEMU

typeform

netlify fly.io aws vercel aliyun heroku gcp digital ocean deno deploy microsoft azure

redis mongoDB CockroachDB None Firebase DenoKV PostgreSQL Cassandra sqlite Memcached MySQL

sentry splunk datadog Open Telemetry Zipkin New Relic Logstash Prometheus grafana

Prisma Mongoose Oakdex

Infrastructure As Code Terraform Plulumi Puppet Ansible AWS Cloud Formation Chef

message brokers RabbitMQ SQS Kafka GCP Cloud Tasks other

identity management Okta OAuth2 JWT Firebase Auth0 Authy

CDN providers Akamai BunnyCDN Limelight Networks Fastly CDN77 Cloudflare

# 2024-1-24 |

https://github.com/oracle/truffleruby

static data-flow graphs

discriminator generator GAN

binary cross entropy

nn.Sequential
nn.Linear
nn.LeakyReLU
nn.Sigmod

# 2024-1-23  |

find out/Default -maxdepth 1 -type f -print0 | tar --null --files-from=- -cvf chrome_x86-64_linux_debug_$(date +%Y%m%d-%H%M%S)_$(git rev-parse --short HEAD).tar.gz

find out/Default -maxdepth 1 \( -type f -executable -o -name "*.so" -o -name "*.dll" -o -name "*.dylib" \) -print0 | tar --null --files-from=- -cvf chrome_x86-64_linux_debug_$(date +%Y%m%d-%H%M%S)_$(git rev-parse --short HEAD).tar.gz

make PREFIX=../redis install


sudo apt install tldr

tldr

GIT_LFS_SKIP_SMUDGE=1 git pull
git lfs pull -I chrome_x86-64_linux_debug_20240122-200744_8ce02cc725870.tar.gz


sudo apt install fzf
sudo apt install ripgrep
fzf

super_block
- super_operations

dhcp

sudo apt install ifupdown

ifup eth0
ifocnfig eth0 up

sudo service network-manager restart

/etc/init.d/

inode dentry file super_block vfsmount

block i/o subsystem

net_families
net_proto_family
  - family
  - create
  - module *owner

create state(field, action) destory

sock_alloc_inode

socket
  - state
  - type
  - flags
  - wq
  - file
  - sock(sk)
    - sk_prot (tcp_prot, udp_prot)
  - proto_ops ops

socket_alloc
  - struct socket socket
  - struct inode vfs_inode

ext4_inode on disk
ext4_inode_info in memory vfs_node
inode vfs_inode

struct inode *inode = iget_locked(sb, inode_number);

socketfs inode ext4_alloc_inode keme_cache_alloc ext4_inode_info(ei) vfs_inode

```bash

nc -l 1234

nc 127.0.0.1 1234

ps -ef | grep nc
ll /proc/40846/fd
grep -i "297957" /proc/net/tcp

```

super_block inode inode table

hard link symobic link linux kernel

files_fdtable(task->files)->fd[i]

sudo echo 0 > /proc/sys/kernel/randomize_va_space

sudo apt-get install linux-image-`uname -r`-dbgsym

lay next
refresh

info address mmap_min_addr

p /x mmap_min_addr

memory_

files_fdtable

https://linktr.ee/sagiriizumi

distributed query execution

workers nodes shuffle nodes worker nodes

DAG Tree

https://github.com/postgresml

https://www.vldb.org/pvldb/vol16/p2679-pedreira.pdf

https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf

ML

LakeHouse systems

gl context

shared disk engines databricks druid object stores cloud data lake

OLAP OLTP monolithic DBMs data cubes

data warehouses FPGA accelarater

know how to ignore things

problem hole idea hole code

ROC Curve
Line Graph
Bar Chart
Box Plot

Scatter Plot
Heatmap for Classification
Hierarchical Clustering Heatmap
Venn Diagram
Density Plot
Box Plot
Grouped Box Plot

Draw.io / diagrams.net: LaTeX (with TikZ package) Microsoft Visio: Lucidchart: Graphviz Python (with matplotlib or Graphviz library): PlantUML Mermaid.js



# 2024-1-22  |

tobias koppers

git config --global lfs.largefilewarning false

huggingface-cli lfs-enable-largefiles .

curl -x 124.223.112.154:7890 http://google.com

shell lsof -p 3666998

ls -lash /proc/3666998/fd

git pull

git lfs pull https://huggingface.co/tannal/build/blob/main/chrome_x86-64_linux_debug_20240122-200744_8ce02cc725870.tar.gz

git clone https://huggingface.co/tannal/build
git lfs install
git lfs pull

tar zcvf

pip install huggingface_hub
huggingface-cli login

git lfs install
git add .
git push


tar -cvf mydir-$(date +%Y%m%d-%H%M%S).tar mydir/

tar -cvf mydir-$(git rev-parse --short HEAD).tar mydir/


https://zknill.io/about/

https://news.ycombinator.com/item?id=38289327

toBe toBeCloseTo toBeInstanceOf toBeUndefined toContain toThrow toThrowError

research and insdustry/engineer is two worlds

toEqual shallow equal

npx vitest --run --reporter=verbose
npx vitest --run --reporter=dot
npx vitest --ui

webpack jest

vite vitest

it expect test

happydom jsdom servo-rustdom vitest

fail runIf skipIf

process.env.NODE_ENV .test .spec

https://google.github.io/comprehensive-rust/memory-management/approaches.html

v8 pku feature

don't think when you can experiement

Flowchart PieChart Schematic Diagram
c/c++ OpenCV graphviz
golang gonum/plot
rust dot graphviz graphviz

Many great things isn't that hard, it's just nobody even thought about it.

https://github.com/ggerganov

offline no internet

https://github.com/ggerganov/whisper.cpp speech to text

convolutions, activation functions and
tensor transformations

tensor operations

automatic differentiation

Numerical Symbolic Automatic

operations such as transposition and
// permutation.

tensor transformations

Reshaping

Transposing

Slicing Concatenation Permutation Element-wise Operations Broadcasting Tensor Product Norm Eigenvalues and Eigenvectors

Diagonalization Rank of a Tensor Tensor Decompositions Batch Processing Gradients and Differential Operators

Tensor Networks

# 2024-1-21  |

cmake --build build --target clean
cmake --build build

CMAKE_BUILD_TYPE=Release
CMAKE_BUILD_TYPE=Debug
CMAKE_BINARY_DIR
set(name value)
option(name explain default)
"Visual Studio 16 2019"

```

// CMakeLists.txt

cmake_minimum_required(VERSION 3.22)

project(
    template
    VERSION 1.0.0
    LANGUAGES C CXX
)
if (WIN32)
    set (CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS TRUE)
    set (BUILD_SHARED_LIBS TRUE)
endif ()

add_subdirectory(add)


set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD ON)
set(CMAKE_CXX_EXTENSIONS OFF)

option(COMPILE_EXECUTABLE "hooooooooo" OFF)

set(LIBRARY_NAME add)
set(EXECUTABLE_NAME a.out)


if(COMPILE_EXECUTABLE)
    add_executable(a.out main.cc)
    target_link_libraries(a.out PUBLIC add)
    target_include_directories(add PUBLIC "./add")
endif()


// add/CMakeLists.txt

# add_library(add STATIC add.cc)
add_library(add SHARED add.cc)

```

https://krtirtho.dev/

$Env:PATH = ".\build\add\" + $Env:PATH
.\build\a.out.exe

static single assignment

Hans Wennborg

cmake --build build --target clean
cmake -S . -B build -G Ninja
cmake --build build

chocolatey winget

```bash

llvm-as a.ll -o a.bc
llc a.bc -o a.o
clang a.o -o a.out


lli llc

objdump a.o
history

```

https://github.com/ggerganov/ggml -> https://github.com/ggerganov/llama.cpp/issues/33#issuecomment-1465108022 -> llama.cpp ->

dl.acm.org/citation.cfm?id=977673
https://llvm.org/pubs/2003-09-30-LifelongOptimizationTR.pdf

```bash
sudo apt install node-gyp

cd local/

../deps/npm/bin/node-gyp-bin/node-gyp configure
../deps/npm/bin/node-gyp-bin/node-gyp configure -- -f compile_commands_json
../deps/npm/bin/node-gyp-bin/node-gyp build


cd ..
ls
./node local/addon.js
../node addon.js
history

```

https://github.com/github-copilot/free_signup?utm_medium=editor&utm_source=vscode

OPT llama falcon

https://github.com/ggerganov/llama.cpp/discussions/4534

```bash

bcc
./tools/tplist.py -l /lib/x86_64-linux-gnu/libc.so.6

```

readelf -n /lib/x86_64-linux-gnu/libc.so.6

sudo apt install lttng-tools

https://github.com/namhyung/uftrace/issues/1470

https://about.codecov.io/

.github/workflows/

```diff
diff --git a/common.gypi b/common.gypi
index 28522c9fbf..0c636aad3b 100644
--- a/common.gypi
+++ b/common.gypi
@@ -143,7 +143,7 @@
           ],
         },
         'defines': [ 'DEBUG', '_DEBUG' ],
-        'cflags': [ '-g', '-O0' ],
+        'cflags': [ '-g', '-O0','-pg', '-finstrument-functions' ],
         'conditions': [
           ['OS in "aix os400"', {
             'cflags': [ '-gxcoff' ],
@@ -188,7 +188,7 @@
             }],
           ],
         },
-        'cflags': [ '-O3' ],
+        'cflags': [ '-O3', '-pg', '-finstrument-functions' ],
         'conditions': [
           ['enable_lto=="true"', {
             'cflags': ['<(lto)'],

```


```bash

pip install pre-commit

pre-commit install
pre-commit install-hooks

```



https://github.com/franneck94

cmake --build build --target install

```bash

sudo apt install uftrace

```

```bash
sudo apt-get install -y kernelshark
sudo apt-get install -y trace-cmd
sudo apt install qtwayland5

sudo perf sched record -a

sudo perf timechart

sudo trace-cmd record -e 'sched_wakeup*' -e sched_switch -e 'sched_migrate*'

git clone https://git.kernel.org/pub/scm/utils/trace-cmd/trace-cmd.git/

kernelshark trace.dat
QT_QPA_PLATFORM=wayland kernelshark trace.dat

```

git submodule external/ deps/ third_party/

fmt spdlog cxxopts catch2

dependency graph cmake projects

https://github.com/y-crdt

![Alt text](./image-11.png)

continuations

https://ci.chromium.org/ui/

consistency

https://flutter.dev/community#community-grid

# 2024-1-20  |

adobe acquired figma

https://extensiblewebmanifesto.org/

https://github.com/y-crdt/ypy/issues/148

mmap vs open

git log --grep="figma"

https://stackoverflow.com/questions/12383900/does-mmap-really-copy-data-to-the-memory

https://boringtechnology.club/

Hopefully with all of the above terms fresh in your memory the FAQ will make a lot more sense to you; I know it did for me. (For example, Wayland relies on EGL because it's the only GL platform interface on Linux that doesn't itself rely on Xlib; because Nvidia's driver targets GLX, it won't work with Wayland.)

Things are not like you doing a test/problem, you neither pass or failed.

https://www.imperialviolet.org/posts-index.html

https://www.ghacks.net/

https://www.databricks.com/company/careers/open-positions

Azul Systems

[]byte("bar")

Foreground Services workManager Uris Content Providers

std::for_each std::transform

https://github.com/plctlab/v8-internals/blob/master/slides/03-v8-build-system-part2.pdf


Broadcast & Broadcast Recievers

Intent Intent Filters

resources qualifier res

activity application service

tasks(process) backstack standard single top single task single instance

view model per screen mvvm

context App betwwen Android OS (system & other app)

ls /usr/sbin/ | grep bpfcc

sudo systemctl start frpc
sudo apt install wiringpi
sudo gpio readall


https://drive.google.com/drive/folders/1XoZ3a5ZgC9qmX74Oz8xhavBNzpbYvVnI

nvm use 20.11.0

feedback interaction loop state action state fastest

winget install -e --id CoreyButler.NVMforWindows

```bash

npm i canvas-sketch-cli -g

canvas-sketch-cli sketch.js --new --open

shapes rectangles polygons circles text

```


```js
const canvasSketch = require('canvas-sketch')

const settings = {
  dimensions: [2048, 2048]
}

const sketch = () => {
  return ({context, width, height}) => {
    context.filStyle = 'orange';
    context.fillRect(0, 0, width, height);
  }
};

canvasSketch(sketch, settings);

```

C++AMP OpenMP OpenACC vulkan compute low level submission API

SYCL Khronos Standard OpenMP / OpenCL kernels codeplay

online offline compilation IR finalization

AMD HIP Heterogeneous https://github.com/ROCm/HIP
OpenCL

AI/ML Tensorflow / pytorch
HPC
Scientific

cuda closed
cuDNN BLAS


# 2024-1-19 1+1 |

https://developer.android.com/reference/kotlin/androidx/compose/material3/package-summary?hl=en#NavigationBar(androidx.compose.ui.Modifier,androidx.compose.ui.graphics.Color,androidx.compose.ui.graphics.Color,androidx.compose.ui.unit.Dp,androidx.compose.foundation.layout.WindowInsets,kotlin.Function1)

Card Text

alt enter
CTRL+P - show parameters of method when cursor inside parameters;
CTRL+ALT+P - extract parameter from method;
CTRL+ALT+V - select any statement and extract it to variable;
CTRL+SHIFT+J - join lines;
ALT+J - multiline selection;
CTRL+ALT+T - surround with menu (useful for adding try/catch blocks);
CTRL+ALT+SHIFT+T - refactor code menu;
ALT+INSERT - generate code menu (override/implement methods, generate toString()/hash() methods);
CTRL+ALT+L - reformat code according language code convention (i press this shortcut every time code is changed);
CTRL+ALT+O - delete unused imports;
SHIFT+F6 - rename anything renamable;
CTRL+/ - comment/uncomment line;
CTRL+SHIFT+/ - comment/uncomment selection;
CTRL+W- select statement around cursor or selection and CTRL+SHIFT+W - unselect selection;
and many more you can find.

Activity

nigerian

https://fedoraproject.org/wiki/Test_Day:2024-01-21_Kernel_6.7_Test_Week

usb over ip adb android
sudo ./funcgraph "send_sig" -m 2
sudo ./funccount "*fault**"
sudo ./stackcount  send_sig -P -K

C:\Users\tannal\AppData\Local\Android\Sdk

editor live edit





sudo stackcount-bpfcc send_sig -K

Tracing 1 functions for "send_sig"... Hit Ctrl-C to end.
^C
  b'send_sig'
  b'__kernel_write_iter'
  b'__kernel_write'
  b'dump_emit'
  b'writenote'
  b'elf_core_dump'
  b'do_coredump'
  b'get_signal'
  b'arch_do_signal_or_restart'
  b'exit_to_user_mode_loop'
  b'exit_to_user_mode_prepare'
  b'irqentry_exit_to_user_mode'
  b'irqentry_exit'
  b'exc_page_fault'
  b'asm_exc_page_fault'
    1

https://www.kernel.org/doc/html/next/core-api/protection-keys.html

```

name: sync-fork
on:
  schedule:
    - cron: '0 0 * * *'
  workflow_dispatch: { }
jobs:
  sync:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:

```

gitconfig_orderfile

```

[diff]
	# Detect files renamed as well as copies
	renames = copies
	algorithm = histogram
	# Ordering of files in diffs, for PostgreSQL
	# XXX: If this becomes annoying for other projects, this had better
	# live as a local setting.
	# orderFile = ~/.gitconfig_orderfile

```

amdgpu_get_vblank_counter_kms

sudo ./funccount '*kms*'

framebuffer plane CRTC

wireframe of all your geometry within the scene

give them some texture images you want paint to them

and some shader programs to do cool effects and tell you how to paint them
only do rendering

EGL & WSI bridge

DRM CRTC generate generate a pixel stream for the displays

framebuffers set of pixels

DRM/KMS Object tree

display window system client content (GPU, media, etc)

self reference

Client wayland compositor wayland compositor

OpenGL ES EGL GBM

DRM DRM(KMS)

create_proc_entry

DRM

file vmlinux

arm-linux-addr2line -f -e vmlinux

edu.pl

FOSSASIA

https://students.mimuw.edu.pl/ZSO/index_en.html

6000
https://pdxlinux.org/

Apache Hadoop
Apache Kafka
Apache Cassandra
Apache Spark
Apache HTTP Server
Apache Tomcat
Apache Lucene
Apache Maven
Apache Ant
Apache Airflow

https://hn.algolia.com/

https://eel.is/c++draft/conv#general-1.2

SPIR-V instruction set

https://llvm.org/OpenProjects.html#gsoc24

# 2024-1-18 |

gaming in linux valve proton wine

Case-insensitive filesystems

btrfs indentical fs ids

![Alt text](./image-9.png)

component testing end testing unit testing are framework ignostic

things you heard most and easy found on the internet must be used widely, you need to use it well.

github actions travis circle ci jekins

Testing Library vitest playwright cypress playwright

shopee shopify entropy

https://aosabook.org/en/

https://aosabook.org/en/v1/llvm.html

https://www.composables.com/material3

reward signal

namesilo domain names

sudo apt install libdrm-tests

DRI DRM KMS FB

Direct Rendering Kernel Mode setting driving a display

sudo apt update
sudo apt install ethtool

remotely https://githubnext.com/

CPU(A8040) MAC (PPv2.2) PHY(88X3110) Connector

CPU MAC PHY Connector Unk

macchiatobin.net

RUSTFLAGS="-C force-frame-pointers=yes" cargo build --example thread

sudo perf record --call-graph=fp ./target/debug/examples/thread
sudo perf report

rx/tx of unstructured data, converts the digital data into a signal(e.g. electrical, radio, optical)

data link layer layer two Ethernet

network layer IP

Transport layer reliability, flow control, Qos, ordering, segmentation

intro

programming languages & environment & runtime

datastructures and algorithms

computer networking

operating systems

clay tablets pen and paper ink and parchment

vinyl audio record film photography

punch cards drum memory magnetic core memory

core rope memory ploppy disks

optical media

magnetic tape storage hard disk drives flash memory

DNA 5D Optical data storage time crystals

docker qemu user static

https://www.autodl.com/home

some software use the old technology (Makefile, autoconf) but long live.

some software use the shiny new rising stars technology but died very quickly.

Learning is that you find something useful but at that time you don't fully understand it. And as time go on, you get more and more confidence why it works.

That's how learning works, not by logical reasoning.

july, sept, nov, jan, march
feature freeze in april
major version in september october

git format-patch -1 -vN

discuss first, never rush writing code. (may be this is why i'm not a extrodinary programmer)

https://commitfest.postgresql.org

security packagers

might love reasearch (not write academic paper) may be blogs/posts/turtorial/video/audio

when you do research, you read and understand, then write it down.

when you do programming, you have a goal and make a program that achieve the goal

might not love programming

phase locked loop

clock oxygen silicon piezoelectric effect invertor clock

battery crystal oscillator integrated circuit electromagnet gear train

# 2024-1-17 | 1


tokio::main tokio::spawn

triangles (a, b) (c, d) find

grid squares that are surrounded by at least one of the given rectangles.

timeout 1 node time.js

```js

const rows = 3
const cols = 5

const nestedArray = Array.from(Array(rows), _ => Array(cols).fill(false));
nestedArray[0][1] = true;
console.log(nestedArray)

```

prev next vs current rest

each line is a single test case
lines.forEach(v => solve(...v.split(' ').map(v => +v)))

clk.h https://www.kernel.org/doc/Documentation/clk.txt clk_register

cpu speed eternal bus speed (I2C, SPI, UART)

video pixel frequency

Clock harware software linux

signal width period => frequency

rising edge falling edge period duty cycle jitter

cristal oscillators plls dividers gates muxes clock synchronization

phase comparator loop filter voltage controlled oscillator

enable clock latch gated clock

git reset --hard HEAD~2

lsmtree memtable sorted string table

REPL

go get -u github.com/google/btree
go get -u github.com/chzyer/readline


https://purdue.kattis.com/courses/CS211-CP1/2024-Spring/assignments/us9ksp

git reset HEAD^1

link time optimization graphite optimizations

different binary code format means

different CPU arch ABI different operating system different C libaray

autoconf configure script --build --host --taget

unknown vendor

arm-foo-none-abi arm-unknown-linux-gnuabihf

glibc uclibc musl

binutils gcc linux kernel headers c library

```yml
name: sync-fork
on:
  schedule:
    - cron: '0 0 * * *'
  workflow_dispatch: { }
jobs:
  sync:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - run: gh repo sync $REPOSITORY -b $BRANCH_NAME
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          REPOSITORY: ${{ github.repository }}
          BRANCH_NAME: ${{ github.ref_name }}
```


import sys

def eprint(*args, **kwargs):
    print(*args, file=sys.stderr, **kwargs)

git config --global http.sslVerify false
git config --global imap.sslverify false

log_info!(println!("Hello!")); -> println!("Hello!")

cargo run -Z macro-backtrace

cargo add quote chrono syn

#[proc_macro]
pub fn log_info(input: TokenStream) ->TokenStream {
    input
}

dnf package manager

pip freeze | cut -d "@" -f1 | xargs pip uninstall -y

apt snap pacman brew winget vcpkg

cmake -S . -B build
cmake --build build


cmake -S . -B aarch64 -DCMAKE_CXX_FLAGS="-mtune=cortex-a76" -DCMAKE_C_FLAGS="-mtune=cortex-a76"
cmake --build aarch64 --config Release

dnf Fedora

# 2024-1-16  | 1

https://www.youtube.com/watch?v=ttebJcN5bgQ

winget install --id=Mobatek.MobaXterm  -e
computer just do two things moving bits and flip bits

git clone https://huggingface.co/PowerInfer/ReluLLaMA-7B-Predictor

./build/bin/main -m ./ReluLLaMA-7B-PowerInfer-GGUF/llama-7b-relu.powerinfer.gguf -n 1000 -t 2- -p "we have a super"

./build/bin/main -m ./ReluLLaMA-7B-PowerInfer-GGUF/llama-7b-relu.powerinfer.gguf -n 128 -t 8 -p "Once upon a time" --vram-budget 8

focus on is taking some risk
ask for what you want

how many good people you know?

personal connections self believe

co founder co wowrker

as *mut string
as *const string

unsafe dereference a raw pointer call an unsafe function impl unsafe trait access/modify mutable static variable

macro_rules!

unsafe async procedure macro

computer has "infinite" bits to flip and move, so it can "fool" people.

learning is like eating

build tokens from characters

don't go back, keep forward.

Byte-Pair Encoding

By recognizing the pattern, you can easily write a program that collects all of the coins with just a few commands.

Review and reflect

Whitespace tokenization

underline blue links

macro_rules! bail {
    ($msg:literal $(,)?) => { ... };
    ($err:expr $(,)?) => { ... };
    ($fmt:expr, $($arg:tt)*) => { ... };
}

# 2024-1-15 1 | 1+1+1

mutex mutual exclusion sleepable preemptable context switch futex
critical section is very short, but context switch can be very expensive.

we need spinlock with

preemption preempt_disable
interrupt interrupt_disable

syscall procfs

uAPI, rseq syscalls

```bash

cmake -S . -B out/release
cmake --build out/release

```

mutexes, spinlocks, semaphores, barriers, rwlock
kernel rcu seqcount per-cpu lockless strucures and algorithms

```bash

pyo3 rust-cpython cffi bin

cargo add libc

pip install maturin

maturin init test

maturin develop

```

https://github.com/golang/go/blob/7abeefd2b1a03932891e581f1f90656ffebebce4/src/cmd/go/internal/modload/import.go#L60

```bash

sudo apt install protobuf-codegen protobuf-compiler

cargo add tonic protobuf

protoc --rust_out=./examples --proto_path=./proto ./proto/hello.proto

```

given something great to you, how you can do the next amazing stuff?

given -> output

post things that you can't find on the internet.

dom 1998 IDL interface define language

https://tc.gts3.org/cs3210/2020/spring/lab.html

https://github.com/DavidBeckham07/litl-Paper-Recurrent/blob/master/LITL%E5%A4%8D%E7%8E%B0%E7%AC%AC%E4%B8%89%E9%A2%98.md

microservices grpc computing nodes shared network grpc trpc protocol buffers

webapplication client code & server code & mysql/postgresql & redis & middleware

docker compose can compose them together in a yaml file and run in one container
but still create separate image for each dockerfile

docker-compose build
docker-compose run

docker image read only template, recreate when change

sudo ls /var/lib/docker

buildkit  containers  engine-id  image  network  overlay2  plugins  runtimes  swarm  tmp  volumes

docker info

Devops github actions or gitlab ci/cd

semantic versioning https://semver.org/

https://css-tricks.com/snippets/css/typewriter-effect/

Engineer tipically don't write docs, If you find some engineers/researchers write about themselves, follow them.

Mdn docs is mainly written by tech writer and advocate (in mozilla). keep this in mind.

guide the people who read your words to a good direction.


# 2024-1-14 | 1+1

smalltalk self strongtalk Java(hotspot engine)

v8 dart

toit

https://news.ycombinator.com/threads?id=mralephp

sudo netstat -tlpen

lsof -i -a -p 11520

sudo netstat --all --program | grep '11520'

postgreSQL in the only database which is not use direct I/O O_DIRECT

blk-mq each cpu can have each i/o queue

Linux kernel's SCSI subsystem,

CFQ deadline noop none PCIe SSds SAN disk arrays

scp -i C:\Users\tanna\Downloads\first.pem compile_commands.json 124.223.112.154@ubuntu:/home/tannal/tannalwork/projects/linux/compile_commands.json

chmod 400 /home/tannal/tannalwork/projects/llvm-project/first.pem

scp -i /home/tannal/tannalwork/projects/llvm-project/first.pem compile_commands.json ubuntu@124.223.112.154:/home/ubuntu/tannalwork/projects/linux/compile_commands.json


scp /home/ubuntu/setup/clash-linux-amd64-v1.14.0 /root/tannalwork/clash-linux-amd64-v1.14.0

ldd --version

sudo snap remove postgres

/home/ubuntu/.config/clash/config.yaml

~/setup/clash/clash-linux-amd64-v1.14.0

https://lrita.github.io/images/posts/filesystem/Linux.Kernel.Write.Procedure.pdf
maximize throughput betwween memory and disks
rotating disk vs ssd

database memory
direct IO / VFS / Page Cache
EXT4
BIO Layer request layer (i/o scheduler)

block device interface
disks

sorts hashing worst-case fsyncs

WAL need fast and safe because we have log for every transaction.

it easy to "fool" people.

short video

find a sweet spot at nenu
back to cn social media
rmeote & open source / typical cn company / cn startup
make sure 1.01 theory
no restriction ways
make it impressive amazing

# 2024-1-13 1+1+1+1+1+1 | 1+1+1

► Computer architecture
► Computer networks
► Computer security
► Databases
► Design automation
► Embedded & real-time systems
► High-performance computing
► Mobile computing
► Measurement & perf. analysis
► Operating systems
► Programming languages
► Software engineering

https://marabos.nl/atomics/

android ndk can compile c/c++ for antroid target

https://astexplorer.net/

.td files are processed by TableGen to generate C++ code

https://github.com/llvm/llvm-project/pull/73249/files/79d0d90084ac97b9b94dbc2097ec5af5a3175caa#diff-2deca338e2f37069696eec352bba6457e98cdbe46c767245b92343a7a5fbaf48

lldb is slow than gdb https://stackoverflow.com/questions/59734549/lldb-breakpoints-performance-what-should-i-expect

math judge math things

math things is tiny of the reality (very small subset)

https://web.stanford.edu/class/archive/cs/cs110/cs110.1182/autumn-2017/lectures/

https://web.stanford.edu/class/archive/cs/cs110/cs110.1182/autumn-2017/slides-handouts.html

cat /proc/sys/fs/inotify/max_user_watches

sudo sysctl -w fs.inotify.max_user_watches=131072

sudo swapoff -a

.debug_str
.debug_line
.debug_abbrev
.debug_info
.debug_aranges

pnpm, like npm and Yarn deal with package.json

source code -> scanners -> tokens -> parser may throw errors

Much of front end construction can be auto

x = x + y -> <id, x> = <id, x> + <id, y>

tokens: number, id, +, -, *, /

context free syntax

1. <expr> ::= <expr> <op> <term>
2. | <term>

3. <term> ::= number
4.       |  id
5. <op> ::= +
6.      |-

start symbol expr

terminal number, id, +, -

no-terminal <expr>, <term>

production: 1, 2, 3

AST are often used as IR between frontend(clang) and backend (llvm)

backend -> instruction selection -> register allocation -> machine code may throw errors

translate IR to machine code (eg. ast travesal)

choose instruction for each IR op

decide what to keep in register in each point

![Alt text](image-7.png)

# 2024-1-12 1+1 | 1+1

why people can create new words.

naming things

stable things will remain stable, rapidly chaning things will remain rapdily changes which will blow your mind.
corpus

Chatbots, predictive text, and virtual assistants all use language models.

N-gram model

ls /include/ -lash

Why AI need "so many data" training, because human has evolved approximately 200,000 years.

And the default prarameter for human is in their DNA.

thoughts on replace the default yjs-demo use contenteditable for local sharing

https://en.wikipedia.org/wiki/Generative_artificial_intelligence

text and images

https://twitter.com/servodev

All software eventually died or become legacy.

https://www.infinitech-intl.com/en/page/careers

https://next-ai-news.vercel.app/search?q=remote

testing error handling logging

astro vite rollup ->

vscode ssh tunning port forwarding


Daniel Bevenius - Principal Software Engineer - Red Hat

highly care about 2024-2027 20-23 (*) and 2027-2030 23-26

This is /run/systemd/resolve/stub-resolv.conf managed by man:systemd-resolved(8).

https://en.wikipedia.org/wiki/Systemd
https://github.com/systemd/systemd
systemd.io


so I can say that systemd has a service for dns lookup

```bash

git switch main
git pull

git switch dev
git stash
git rebase main

```

cloudflare images

# 2024-1-11 0 | 0


nodejs core concepts

blocking non-blocking

Node.js Event Loop, Timers, and process.nextTick()

Don't block the Event Loop(or the Workder Pool)

Timers in Node.js

libuv c++ v8


intel

Application Engineer
SoC Design Engineer
System Validation Engineer
Data Scientist
Software Engineer
Cloud Software Engineer
Graphics Software Engineer
DevOps Software Development Engineer
AI Software Solutions Engineer


nvidia
Graphics Tools Software Engineer Intern
Software Engineering Intern - Compiler Technology
NVIDIA 2024 Internships: Computer Architecture Intern

https://www.zangcq.com/2017/08/23/nvidia-%E7%94%B5%E8%AF%9D%E9%9D%A2%E8%AF%95%E5%B0%8F%E8%AE%B0%EF%BC%88compute-arch-%E6%96%B9%E5%90%91%EF%BC%89/

telemetry协议

https://aospandaaos.github.io/

deno run -A --unstable server.ts

import { core, internals, primordials } from "ext:core/mod.js";

keep eyes on deno arm

thinking is come up other ways to solve a problem when the previous attempt wasn't work.

1. ask a question / or try it -> No

2. ask another question/ or try another things

then you are thinking between time 1 and time 2.
Actually we don't care what's going on in your brain, we only care about what you did and what you ask and what you say and what you write.

I think this is why people like chatgpt.

Deno[Deno.internal]
keep in mind that docs/classes/books/article/posts is always outdated.

Andy Wingo, Igalia

Ampere Computing By Renee James working on arm based server/workstation

https://amperecomputing.com/careers/apply?p=job/ob7pqfwR&nl=1
https://amperecomputing.com/careers/apply?p=job/oFNIqfwk&nl=1
https://amperecomputing.com/careers/apply?p=job/obDHofwD&nl=1


```
Can you help me go through some of the most used feature about future in rust with a example.

explain the most important things, keep answer as short as posiible, please phrase your sentence well.

```

sudo apt install minicom

minicom -D serial.pts

diassemble /m

0xc1698f80

^x a

pip install requests -U

"TypeError: HTTPConnection.request() got an unexpected keyword argument 'chunked'" error while running AlphaFold

change docker-compose to docker compose

# 2024-1-10
# 2024-1-11

lots of good information but no claims of any accuracy do your own research

# 2024-1-10 1 | 1

Bazel CMake ninja auto-ninja

CMake -> ninja
Cmake -> make
Cmake -> bazel

https://risingstars.js.org/2023/en

Windows 10 微软输入法输入时，字母或数字之间间隔较大的问题。

根据您的描述，这可能是输入法全半角设置的缘故导致的，

您可以尝试右击任务栏输入法中英文切换图标，选择”全半角(半角)“，切换当前为”半角“，

```bash

sudo cp /lib/x86_64-linux-gnu/libgcc_s.so.1 lib/

```

```bash

# build gcc

wget https://ftp.tsukuba.wide.ad.jp/software/gcc/releases/gcc-13.2.0/gcc-13.2.0.tar.xz

tar gcc-13.2.0.tar.xz

```

Judea Pearl's home page.

nvidia dlss scaling to 4k

CUDA/Shading cores run graphics rendering pipeline
ray tracing cores
tensor cores

ray tracing cores

Tensor Cores dlss

This explosion in computing power has let scientists build ANNs that learn to identify people in images, play chess, and even help doctors make medical diagnoses.

still weak AI identify things in

## reinstalling ubuntu

```bash

sudo apt install openssh-server git make gcc gettext

sudo systemctl enable ssh

```

send: ok, make sense |
recv: use tools/import_map.json | IMO, ...|

https://github.com/rust-lang/rust/issues/33159


# 2024-1-9  1+1+1+1+1 | 1+1+1


## x86 registers

%eax %ebx %esp

%edi %esi

pahole -C task_struct vmlinux
pahole -C nsproxy vmlinux

docker & docker-compose


```bash

sudo apt-get update
sudo apt-get install docker-compose-plugin
sudo apt  install docker-compose

# DOCKER_CONFIG=${DOCKER_CONFIG:-$HOME/.docker}
# mkdir -p $DOCKER_CONFIG/cli-plugins
# curl -SL https://github.com/docker/compose/releases/download/v2.23.3/docker-compose-linux-x86_64 -o $DOCKER_CONFIG/cli-plugins/docker-compose

```

astro storyblok vercel netlify sentry

kdb/kgdb

kernel.org/doc/html/

vscode search @builtin extensions


```bash

# gif
winget install -e --id ShareX.ShareX

```

Andreessen Horowitz, Kleiner Perkins, EQT, Bessemer, BOND and Menlo Ventures investor# 2024-1-8

https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf


Sanity cms

gif

https://www.vectorlogo.zone/

image layer

gimp ubuntu install

sudo apt install gimp

yjs shared clipboard yjs example done

```bash

git clone https://github.com/yjs/yjs-demos.git
cd yjs-demos/${demo-directory}
pnpm install
pnpm start

```

https://en.wikipedia.org/wiki/Comparison_of_video_editing_software


I only accept less than 50 words answer, so please phrase your sentence well.

https://webkit.org/getting-started/#staying-in-touch

http://loginzlib2vrak5zzpcocc3ouizykn6k5qecgj2tzlnab5wcbqhembyd.onion/

https://en.wikipedia.org/wiki/Comparison_of_image_viewers

parabola

how to c t p l

1T1C Cell

2**11 * 2**16 * 2**5 4GB

4 * 4 = 16GB
4 * 4 = 16GB

32gb memory

bank row decoder back section address input bank group bank control bank selection column multiplexer

video editing https://www.remotion.dev/ kdenlive

sudo apt-get install kdenlive kde-runtime frei0r-plugins

sata ssd nvmessd

git clone https://github.com/tsoding/musializer.git

https://github.com/vadimcn/codelldb/wiki/Breakpoints-are-not-getting-hit

"breakpointMode": "file"

# 2024-1-7

curses

full lto vs thinlto

tensorflow is dead, long live pytorch

https://rustacean-station.org/episode/josh-matthews/

F G A B C D E

F G Gb Ab B Cb Db E

https://www.joshmatthews.net/fosdem/#slide-6

kernel/irq/manage.c@request_threaded_irq

codec encoder decoder

```bash

date --universal --iso-8601=s

cd src/pages/posts/

git pull

cd ../../../

pnpm build

firebase deploy --only hosting

```

godbolt.org

find . -type f -executable

reversible debugger

```bash
sudo apt insall rr

kernel.perf_event_paranoid = 1

sudo vim /etc/sysctl.d/10-rr.conf

sudo sysctl -p /etc/sysctl.d/10-rr.conf

rr record ./a.out
```

debugger is for program/code not software/system

It's hard to use debugger "debug" a system/software.

sudo apt install numactl

```bash

sudo apt-get install linux-tools-common linux-tools-generic linux-tools-`uname -r`

sudo apt install linux-tools-common linux-tools-6.5.0-1008-raspi

sudo perf record --call-graph=fp ./a.out -s 50

sudo perf record  --call-graph=fp target/debug/deno info zzazz.comd

sudo perf report

```

Apple purchased NeXT and started the transition of its classic macOS operating system (Apple System 1 though Apple System 9) to Apple Darwin based operating system in 1999
NeXT had created the neXTStep operating system which Apple inherited when they purchased NeXT
NeXT had system apps from FreeBSD and they had implemented the MACH microkernel which was co-created by Avie Trevanian who now was the chief engineer for NeXT, so he brought the MACH microkernel and finished it in NeXTStep
Apple implemented NeXTStep as the foundation for its next generation Apple macOS (originally called Apple Mac OS X)
Over the years Apple upgraded every component in NeXTStep/OS X until it peached Apple macOS Catalina, at which time there was no source code from NeXTStep left at all, it was now all Apple source code
At the same time, Apple evolved the MACH microkernel and created the free open source Apple XNU hybrid kernel
At that point Apple operating systems were completely made of Apple source code
What confuses the internet is that Apple operating systems are modular and one module runs UNIX apps natively (Apple macOS is in fact a certified UNIX), which Apple populates with FreeBSD apps, but which the user can populate with any UNIX apps they choose to use


# 2024-1-6

https://www.codingninjas.com/studio/library/linux-kernel-mentorship-program

sudo snap install go --classic

```bash

sudo update-alternatives --config java

```


1990-2005 Server-rendered HTML /cgi-bin php django ASP.NET pearl
2005-2010 Server html scattered js jquery ajax
2010-2015 Early client rendering backbone.js knockout angular ember
2015-2024 Modern Client rendering (SPA) react vue angular
2024-future Server + Client Components NEXT.js Nuxt.js Astro svelte blazor

SSR enhanced dev

git log --grep="facebook"

git log --grep="Josh Miller"

git show --stat --name-only

```bash

du -sh target

```

LocalStorage SessionStorage leveldb instead of sqlite https://bugs.chromium.org/p/chromium/issues/detail?id=225934

concurrency is a way to structure the software, once you structure it properly, you can get parallesim for free.

```bash

git clone https://github.com/efficient/cuckoofilter.git

cuckoofilter

```
# 2024-1-5

```bash

git clone https://git.kernel.org/pub/scm/utils/trace-cmd/trace-cmd.git/

sudo apt-get install build-essential git pkg-config -y
    sudo apt-get install libtracefs-dev libtraceevent-dev -y

make; make doc

sudo ./tracecmd/trace-cmd  record  -e syscalls -F ../a.out

./tracecmd/trace-cmd report


```

high performance datacenter networking

user-space stack traces

smart NIC & nic

Multics & memex

https://www.linaro.org/careers/

eXpress Data Path

ebpf datacenter networking smartNIC

xdp load balancer & 4 layer & 7 layer & dns load balancer

Things like understanding the full source code isn't possible for most large projects and people.

But it might be posible for small project

Your job is looking at what you done before, try to figure out what to do next, then do it, NOW.

FPSR (Floating-Point Status Register):
FPCR (Floating-Point Control Register):
TPIDR (Thread Pointer Identifier Register):
TPIDR2 (Thread Pointer Identifier Register 2):

R0-R15

R13 stack pointer
R14 br ret address
R15 program counter

```js

// create a array

const crossedOut = new Array(n + 1).fill(false);

```

diff <(./vjudge.js < input) output

strace -e execve node

node detect is debug in program

context (real time analogy joke) -> computing problem

CTRL-Z as sending EOF

infra + product

# 2024-1-4

```bash

rustup target list

rustup target add aarch64-unknown-linux-gnu

```

```bash

sudo systemctl enable ssh


```

https://github.com/microsoft/winget-cli/issues/1812

gmail ajax

JCR Licklider Douglas Engelbart

postScript

Python, Scheme, Ruby, LuaJIT, GCC, LLVM, GDB, and Factor

Test262 conformance tests

A example of security bug v is that you can open jishiben in chrome using js

# 2024-1-3

https://en.wikichip.org/wiki/arm_holdings/microarchitectures/cortex-a76

arm raspi5 arm cortext A76

https://github.com/octref
https://github.com/waldyrious

https://github.com/microsoft/vscode-docs

perl/ruby/tcl/erlang/scala/


https://www.netsurf-browser.org/

```bash

git clone git://git.netsurf-browser.org/netsurf.git

wget https://git.netsurf-browser.org/netsurf.git/plain/docs/env.sh
unset HOST
source env.sh

ns-package-install

rm env.sh

cd ~/dev-netsurf/workspace

cd netsurf

https://source.netsurf-browser.org/netsurf.git/plain/docs/quick-start.md

```

https://talentdirectory.mozilla.org/

deno servo node llvm-project raspi chromium webkit app

https://www.outreachy.org/alums/2023-12/

https://www.outreachy.org/docs/applicant/#outreachy-schedule

We understand you may be applying to many jobs. If you receive a job or internship offer, please notify Outreachy organizers immediately.

# 2024-1-2

https://github.com/nodejs/node/pull/50899/files

gitpod

```bash

# vcpkg install raylib

# configuration json
"cmake.configureSettings": {
    "CMAKE_TOOLCHAIN_FILE": "C:/Users/tannal/tannalwork/projects/vcpkg/scripts/buildsystems/vcpkg.cmake",
    "VCPKG_TARGET_TRIPLET": "x64-windows"
},

![Alt text](./image-2.png)

vcpkg cmake

devtContainers

vscode profiles

sudo apt-get install nethogs

sudo nethogs

set(CMAKE_PREFIX_PATH "C:/Users/tannal/tannalwork/projects/vcpkg/installed/x64-windows/share")

clangd indexer sucks not only eating CPU

remote desktop eat too much I/O network bandwidth needs improvement i think

https://github.com/endless-sky

https://endless-sky.github.io/


sudo apt update
sudo apt install gh
gh auth login

git config --global http.sslverify false
git config --global imap.sslverify false

.\vcpkg\bootstrap-vcpkg.bat
.\bootstrap-vcpkg.bat

.\vcpkg integrate install

vcpkg list raylib
vcpkg search raylib
vcpkg install raylib

https://github.com/Uchiha-Peng/lavender-sailfish-ubuntutouch

git clone https://github.com/microsoft/vcpkg.git

Extended Reality (XR)

Wolvic browser

mi spot is faster than router tplink ax3000 no idea why

solving puzzles is like hide and seek

npm install -g firebase-tools

firebase login

firebase init

https://console.firebase.google.com/project/tannal/settings/general/web:YzU4MmU4MWEtNjIwNS00OTcxLTg2NDEtYjkwNzFkMjc3YTBi

https://pagespeed.web.dev/analysis/https-tannal-web-app-posts-inbox/to312vfwgu?form_factor=mobile

pnpm build && firebase deploy --only hosting

curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

nvm

git clone https://www.github.com/tannal/tannal.web.app

sudo tcpdump -w /tmp/memcached.pcap -i any -A -vv 'port 11211'

sudo tcpdump -i any -AX -vv 'port 11211'

netstat -tuln

sudo apt install socat

socat - TCP-LISTEN:2222,crlf

socat - TCP:localhost:2222

sudo tcpdump -i enp5s0 tcp port 11211

sudo tcpdump -Xi enp5s0 port 2222

# 2024-1-1

https://github.com/nodejs/node/blob/5fb630597196cd5f3a8b7febdea3108fb89f067b/src/node.cc#L784

qemu-system-riscv64 -machine virt -bios none -kernel kernel/kernel -m 128M -smp 3 -nographic -drive file=fs.img,if=none,format=raw,id=x0 -device virtio-blk-device,drive=x0,bus=virtio-mmio-bus.0

sudo apt install qemu-system-misc gcc-aarch64-linux-gnu

https://vis.csail.mit.edu/classes/6.859/

https://www.cs171.org/2023/resources/

https://github.com/jsdom/jsdom/blob/b7683ed68ebe259cd2c68e5faf12d484a785f45f/lib/jsdom/living/helpers/create-element.js#L168

pip install pandas matplotlib -i https://pypi.tuna.tsinghua.edu.cn/simple

nvm list available

nvm install 20.10.0

corepack enable

nvm use 20.10.0

```
# 2023-12-31

sudo apt install solaar
solaar

net user

net Administrator 123456789

按F1键，进入bios，把改Intel VMD Comtroller为disabled

sudo fdisk -l

sudo fdisk /dev/sda

sudo fdisk /dev/sda
lsblk
sudo umount /dev/sda
lsblk
sudo umount /dev/sda
lsblk
ls /dev/sda
sudo umount /dev/sda
sudo mkfs.vfat /dev/sda
sudo fsck /dev/sda

sudo apt-get -y install m4
sudo apt install mesa-utils
DRI_PRIME=1 glxinfo | grep "OpenGL renderer"

```bash

https://storage.googleapis.com/flutter_infra_release/releases/stable/windows/flutter_windows_3.16.5-stable.zip

android studio
cmdtools
flutter doctor --android-licenses

```

注意: The Chocolatey CLI MSI is intended for installation only! If upgrading from 5.x of Licensed Extension, or 1.x of other Chocolatey products, see the upgrade guide at https://ch0.co/upv2v6 before continuing. Otherwise, run `choco upgrade chocolatey`.

https://github.com/flutter/flutter/issues/57674

```bash

latex-utilities
latex-workshop

https://datsuka-qwerty.hatenablog.com/entry/latex/windows_install

https://tug.org/texlive/windows.html#install


```

# 2023-12-30

amdgpu-install -y --accept-eula --opencl=rocr --opengl=mesa --vulkan=pro

sudo update-grub2

shutdown -h 0

include/v8.h

servo surfman webrender

STM32MP1 platform boot

https://github.com/rust-lang/rust/blob/8d76d076665f862ec9619f2de68d6d9ca1db4601/library/core/src/option.rs#L570

2 copy 256kb

```bash

[[example]]
name = "example1"
path = "src/example1.rs"

```



```bash

git clone https://git.yoctoproject.org/poky -b dunfell

git clone -b dunfell \
    git://git.yoctoproject.org/poky.git

git clone -b dunfell \
    git://git.yoctoproject.org/meta-raspberrypi.git

git clone -b dunfell \
    git://git.openembedded.org/meta-openembedded

source poky/oe-init-build-env

```

telnet 127.0.0.1 11211

stats

^] ^D exit telnet

```bash

// TODO tcpdump wireshark
set lisi 0 0  3    3       #插入一个数据
aaa              #插入的数据为aaa
STORED             #返回“STORED”则表示插入成功
get lisi                  #查询插入的数据
VALUE lisi 0 3
aaa
END
set lisi 0 0 4          #修改“lisi”这个key的值为bbbb
bbbb
STORED
get lisi          #再次查看，确定更改成功
VALUE lisi 0 4
bbbb

```


```bash

sudo apt-get install build-essential kmod linux-headers-`uname -r`

singer keyboard guitar bass drummer

You need to fight with environment

It sucks, but everyone suffer from it


&self no mut

https://github.com/rust-lang/rust/blob/8d76d076665f862ec9619f2de68d6d9ca1db4601/library/core/src/option.rs#L570

https://llvm.org/OpenProjects.html#gsoc24

https://www.outreachy.org/

https://mentorship.lfx.linuxfoundation.org/#projects_accepting

https://www.igalia.com/coding-experience/

deno

servo

v8 llvm-project node linux

```bash

```

```bash

git clone https://github.com/MarybethGasman/tiktok.git

mvnw

chmod +x mvnw

./mvnw install
./mvnw deploy

```


```bash

git clone https://github.com/redis/redis.git
cd redis/
time make -j20

real	0m38.028s
user	2m28.108s
sys	0m17.239s

git clone https://github.com/memcached/memcached.git

sudo apt-get install autotools-dev automake libevent-dev

After that you can build memcached binary using automake

cd memcached
./autogen.sh
./configure
time make -j20

./memcached

real	0m1.496s
user	0m18.721s
sys	0m1.818s

make test

```

```bash

kubectl get node
E1230 10:07:55.915576   17811 memcache.go:265] couldn't get current server API group list: Get "https://192.168.49.2:8443/api?timeout=32s": context deadline exceeded - error from a previous attempt: EOF
E1230 10:08:27.917669   17811 memcache.go:265] couldn't get current server API group list: Get "https://192.168.49.2:8443/api?timeout=32s": context deadline exceeded - error from a previous attempt: EOF

# k8s

curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

chmod +x kubectl
mkdir -p ~/.local/bin
mv ./kubectl ~/.local/bin/kubectl

# minikube

curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

minikube start --driver docker

minikube status

kubectl config view
minikube start

kubectl get node

oc get pods

kubctl get pods

```

```bash
sudo apt-get install linux-tools-common linux-tools-generic linux-tools-`uname -r`

```


# 2023-12-29

```bash

virtualenv --version

virtualenv mypython

source mypython/bin/activate

deactivate

pip freeze

```

BuildRoot OpenWrt Yocto

LLVM IR

instructions

basic block can have a label consists of list of instructions

last is terminator

```llvm

define i32 @foo(i32 %a) {
  entry:
    %sum = add i32 %a, 10
    %cond = icmp eq i32 %sum, 99
    br i1 %cond, label %bb1, label %bb2
  bb1:
    call void @use(i32 %sum, i32 %sum)
    ret i32 %sum
  bb2:
    ret i32 0
}

```

- opcode

%sum = add i32 %a, 10

call void @use(i32 %sum)

web intent

impact > learning

most time in particip

Jamstack Story book React Style guidist React cosmos


# 2023-12-28


```bash

// CMake examples project every single file is a executable

cmake_minimum_required(VERSION 3.0)

project(MyProject)

set(CMAKE_CXX_STANDARD 11)

file(GLOB EXAMPLE_SOURCES "*.cc")

foreach(EXAMPLE_SOURCE ${EXAMPLE_SOURCES})
    get_filename_component(EXAMPLE_NAME ${EXAMPLE_SOURCE} NAME_WE)
    add_executable(${EXAMPLE_NAME} ${EXAMPLE_SOURCE})
endforeach()

```

# 2023-12-26

do things

rust From trait

library/core/src/convert/mod.rs#L579C1-L585C2

arch/x86/mm/fault.c#L1239
mm/memory-failure.c#L525
arch/x86/include/uapi/asm/signal.h#L4
arch/x86/include/asm/pgtable_types.h#L4
arch/x86/include/asm/pgtable.h
arch/x86/mm/pgprot.c#L5
arch/x86/mm/pgtable.c#L563

# 2023-12-25


https://github.com/postgres/postgres/tree/0a93f803f45f45f39473e2c61923c4b4777bc8a8/src/backend/storage/buffer

# 2023-12-24

![Toit language for IOT](./image-1.png)

# 2023-12-23

Eric Christopher

Johannes Dooerfert

Intro LLVM

llvm-project
llvm-project/clang
llvm-project/llvm
llvm-project/{lld, lldb, ...}

include/ lib/ tests/ utils/

clang AST

LLVM IR

Selection DAG

LLVM MIR

Machine code

clang opt llc llc llc Machine Code

wabt

sudo make install
vmrss

# 2023-12-21

```bash

sudo vim /etc/default/grub

amdgpu.backlight=0

sudo update-grub

sudo reboot

```

servo docs need improvement

```bash
sudo apt install python3-virtualenv
pip install virtualenv

# sudo apt install libc++-dev libc++abi-dev
# sudo apt install libc++-14-dev libc++abi-14-dev
# sudo ln -s /usr/lib/x86_64-linux-gnu/libstdc++.so.6 /usr/lib/x86_64-linux-gnu/libstdc++.so
# sudo ln -s /usr/bin/c++ /usr/bin/clang++-libc++


sudo apt install libstdc++-12-dev

```

# 2023-12-20

fs/binfmt_elf.c#L843

fs/binfmt_elf.c#L855

# 2023-12-19

# 2023-12-18

Username: pi
Password: raspberry

tar xvJf disk.xz
qemu raspi3b

https://farabimahmud.github.io/emulate-raspberry-pi3-in-qemu/

```bash
sudo apt install snapd
sudo snap install rpi-imager
sudo apt install rpi-imager

```

modern processor (many cores)

pipeline
TLB cache
branch prediction

storage systems (register L1 L2 L3 memory disk)

concurrency & paralleism (pros & cons)

function call?

calling convention

may push stack

jump

bus transport blocks of words (32bit or 64bit)
cpu register size is a word

ISA vs Micro Architecture

OS/360 Multics Honeywell

An example of getpeername security problem in Freebsd

copy_from_kernel


# 2023-12-17

micro is a modern and intuitive terminal-based text editor based on golang.

love2d is a 2d game engine

on my debian12, I stuck on build

```bash
run ./platform/unix/automagic

[automagic]  Copying files...
[automagic]  Running genmodules...
[automagic]  Running autoheader...
[automagic]  Running libtoolize...
[automagic]  Running aclocal...
[automagic]  Running autoconf...
configure.ac:38: warning: The macro `AC_HELP_STRING' is obsolete.
configure.ac:38: You should run autoupdate.
./lib/autoconf/general.m4:204: AC_HELP_STRING is expanded from...
configure.ac:38: the top level
configure.ac:46: warning: The macro `AC_HELP_STRING' is obsolete.
configure.ac:46: You should run autoupdate.
./lib/autoconf/general.m4:204: AC_HELP_STRING is expanded from...
configure.ac:46: the top level
configure.ac:62: warning: The macro `AC_HELP_STRING' is obsolete.
configure.ac:62: You should run autoupdate.
./lib/autoconf/general.m4:204: AC_HELP_STRING is expanded from...
configure.ac:62: the top level
configure.ac:63: warning: The macro `AC_HELP_STRING' is obsolete.
configure.ac:63: You should run autoupdate.
./lib/autoconf/general.m4:204: AC_HELP_STRING is expanded from...
configure.ac:63: the top level
configure.ac:118: warning: The macro `AC_HELP_STRING' is obsolete.
configure.ac:118: You should run autoupdate.
./lib/autoconf/general.m4:204: AC_HELP_STRING is expanded from...
configure.ac:118: the top level
configure:20637: error: possibly undefined macro: AM_PATH_SDL2
      If this token and others are legitimate, please use m4_pattern_allow.
      See the Autoconf documentation.
[automagic]  Failed, sadface.
[automagic]  This is generally a configuration error (I'm looking at you aclocal)

```

# 2023-12-16

https://docs.google.com/document/d/1peUSMsvFGvqD5yKh3GprskLC3KVdAlLGOsK6gFoEOD0/edit?resourcekey=0-bPajpoo9IBZpG__-uCBE6w#heading=h.34a91yqebirw


https://xuanwo.io/reports/2022-21/

# 2023-12-15

# 2023-12-14

tree -L 2 .

# 2023-12-13

```bash

sudo apt install linux-perf

```


```bash

du -sh WebKitBuild

time tar -c -I 'xz -9 -T20' -f WebKitBuild_x86_linux.tar.gz WebKitBuild/

sudo apt install openssh-server

sudo systemctl start ssh

```

https://askahh.com/archives/26/

```bash
Tools/Scripts/run-webkit-tests --gtk  http/tests/media/video-play-stall.html
16:17
MaybeParseValue
CSSParserToken

10-22
sudo apt-get install linux-tools-common linux-tools-generic

Tools/Scripts/run-webkit-tests --gtk  http/tests/media/video-play-stall.html

fix(ext/console): log format specifiers parsing

LocalAllocator::allocateSlowCase

com.apple.WebKit.WebContent.Development

void* JSC::allocateCell<

LD_LIBRARY_PATH=/usr/local/lib

Tools/Scripts/update-webkitwpe-libs

sudo ./stackcount  t:sched:sched_switch -P -dp 1873079

sudo stackcount-bpfcc  t:sched:* -Pdp 71362
```

```bash

tar -cf - test | xz - -9 -e > test.tar.gz

```

# 2023-12-12



## webassembly runtime open source

https://github.com/wasmerio/wasmer

https://github.com/WasmEdge/WasmEdge

https://github.com/wasm3/wasm3/

https://github.com/WebAssembly/wabt

https://github.com/bytecodealliance/wasm-micro-runtime

# 2023-12-11

```bash
cmake -G"Unix Makefiles" -DBUILD_SHARED_LIBS=ON
```

wasm binary rewriter

rewrite wasm binary

decrease size

performance improvement

```bash

sudo apt-get install gcc-multilib

# whereis llvm

dpkg -L llvm

```


# 2023-12-10

sudo update-alternatives --config java

# gradle.properties proxy
systemProp.http.proxyHost=127.0.0.1
systemProp.http.proxyPort=7890
systemProp.https.proxyHost=127.0.0.1
systemProp.https.proxyPort=7890

initdb -d data

./postgres -D data/

ps -aux | grep postgres

./psql -U a48 -w -d postgres


https://www.scattered-thoughts.net/writing/reflections-on-a-decade-of-coding/

# 2023-12-09

https://remotely.routemehome.org/RemoteControl/Viewer?sessionId=889717405

webassembly is new docker

# 2023-12-08


## webassembly talks

https://twitter.com/tomayac webassembly & project fugu @chrome

git submodule update --init --recursive

WebAssembly beyond the browser by Mete Atamel

## rust webassembly

rustup target add wasm32-wasi
cargo build --target wasm32-wasi --release

## sigplan research ideas

https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-12.2.0-amd64-netinst.iso

https://iso.pop-os.org/20.04/amd64/nvidia/39/pop-os_20.04_amd64_nvidia_39.iso

- parallelizing compilers

- parallel systems

- memory management

Memory allocation

Garbage Collection

The Immix mark-region garbage collector

type system
module system design,
efficient compilation of functional programming languages,
bytecode verification,
verified compilation, and
verified static analysis.

# 2023-12-07

## functional programming in racket

(functionname param1 param2 ...)

(define eight 8)

(struct Int (field1 field2 ...))

(Int-field1 ) access struct field

(list ) make a list


- haoranxu

Garbage Collection in webkit

Just in time compilation

https://sillycross.github.io/2022/06/02/2022-06-02/

# 2023-12-06

## QEMU

binary translation

virtualize cpu & device

## docker

chroot

security


# 2023-12-05


## daft papers

A Tour of Webassembly

https://www.tannal.glitch.me/papers/survey.html

- A Tour of Tensorflow https://arxiv.org/pdf/1610.01178.pdf

## contents we can create

- blog post tutorial survey paper books
- video & vlog & streaming & education
- music
- class
- code & program & project & system & app & product

Survey examples

https://www.igalia.com/downloads/2023-cross-platform-mobile-app-frameworks.pdf

How to write a good research paper

https://www.youtube.com/watch?v=MXIXkVMbUuA&list=PLyrlk8Xaylp60H6hgCjcRengd2O1DoS3E&index=6

Research & Industry Diverse on PL

https://slideplayer.com/slide/3855960/

## SigPLAN

### complication

### language design

### static analysis

### concurrency

### program synthesis

### category theory

### Webassembly



# 2023-12-04

## Researchers to learn from around sigplan

- Sam Westrick https://www.cs.cmu.edu/~swestric/

  phd thesis implement a compiler

  currently CMU postdoc

  known from [PLMW@ICFP'23] How to Thrive as a PhD student in PL

  https://www.youtube.com/watch?v=Nn729OkfzBQ&list=PLyrlk8Xaylp60H6hgCjcRengd2O1DoS3E&index=1


- Jeremy Siek https://wphomes.soic.indiana.edu/jsiek/

a book for compiler


## invariant - the heart of imperitive programming

## General Research ideas

## Survey

## Case Study

## Empricial Study

# 2023-12-03

## main problems in wasm

![](https://cdn.glitch.global/c8d57c73-6044-4741-a71a-82aa74f41701/9764c69a-3427-4a00-a19a-35aaf6d50f01.image.png?v=1701562791275)

https://docs.google.com/presentation/d/1RKRNnFrI8xPvEFfTao40WqqAd6NWuPET8qR5FIKHEEA/edit#slide=id.g1733516d4b3_4_101

# paper title

A implementation of [problem] in [env]

Evaluation and optimizing [metrics] in [tech]

A study of [tech] for [appliaction]


# 2023-12-02

## reading a paper

https://cseweb.ucsd.edu//~wgg/CSE210/howtoread.html

## writing a paper

https://www.cs.columbia.edu/~hgs/etc/writing-style.html

# 2023-12-01

## how browser works

- page refresh path / main path / fast path

what happens loading a page?

After main path the system switched to event driven "server" mode

Events typical two forms

- js running render process

- user event trigger

- networking

# 2023-11-29


# 2023-11-28

```bash
# find all plain texts file in the current directory while exclude some subfixs
find . -type f ! \( -name "*.pdf" -o -name "*.docx" -o -name "*.xlsx" \) -exec file {} \; | grep "text"

# find all executable files in the current directory recursively
find . -type f -executable
```

This post is part of the series “A trip through the Graphics Pipeline 2011”.

https://fgiesen.wordpress.com/2011/07/09/a-trip-through-the-graphics-pipeline-2011-index/

https://bartoszmilewski.com/2014/11/24/types-and-functions/

japan https://www.jetro.go.jp/sc/invest/setting_up/section2/page11/

https://www.isinj.com/mt-usamo/Mathematics%20and%20Plausible%20Reasoning%20I%20-%20Polya%20G.pdf

https://www.isinj.com/mt-usamo/Mathematics%20and%20Plausible%20Reasoning%20II%20(2nd%20edition)%20-%20Polya%20G.pdf

https://docs.google.com/document/d/1JwwLYxFMDwuxX4Sc3znE-8jVIQMW1LWjuvYeLpiVf_8/edit

https://www.pbr-book.org/

https://natureofcode.com/

https://t5k.org/

https://servo.zulipchat.com/#narrow/stream/263398-general/topic/TSC.20Meeting.20December.202023

https://www.usenix.org/conferences

https://swtch.com/~rsc/regexp/regexp1.html

pip install not in PATH

export PATH="$HOME/.local/bin:$PATH"

https://www.interdb.jp/pg/

https://www.jayconrod.com/posts/55/a-tour-of-v8--garbage-collection

https://sites.cs.ucsb.edu/~lingqi/teaching/cs291a.html

https://fgiesen.wordpress.com/2011/07/01/a-trip-through-the-graphics-pipeline-2011-part-1/

# better explained

https://aha.betterexplained.com/
