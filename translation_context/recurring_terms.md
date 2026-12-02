# 重复称呼、口癖与专名复查记录

更新时间：2026-12-02

用途与维护方式见[index.md](index.md)。

## 触发规则

处理完整文件时，只要英文原文中的同一名词、组合词、称呼或固定表达在短距离内出现 **2 次及以上**，就先把它视为潜在的专名、人物口癖或关系称呼，不在当前几行内孤立定译。

必须依次执行：

1. 在当前完整文件中确认说话人、指代对象、关系阶段和重复方式。
2. 使用仓库级搜索或 `python -X utf8 tools/audit_recurring_terms.py --query "英文短语"` 查找跨文件出现位置。
3. 判断其属于人物姓名、描述性称呼、口癖、地点/物品/车辆专名，还是普通重复用词。
4. 确认稳定译法后，同时登记到 `terminology.md`、`recurring_terms.json` 和本文件；涉及人物时同步更新 `characters.md`。
5. 未通读的后续文件只登记为复查队列，不直接做无上下文的全局替换。
6. 后续每处理一个文件，运行 `python -X utf8 tools/audit_recurring_terms.py --changed --fail-on-mismatch`，确保已登记表达没有再次漂移。

> `recurring_terms.json` 是机器可读的审计规则；`tools/audit_recurring_terms.py` 只检查和报告，不自动改写译文。

地名不受“短距离重复 2 次”限制：首次出现即参照 UI 定名，正式映射与歧义例外见[terminology.md](terminology.md)。审计通过只说明已登记规则一致，不等同于游戏内逐场景验收。

## 已确认条目

| 条目 | 类型 | 固定处理 | 仓库出现范围 | 当前结论 |
|---|---|---|---|---|
| `Idol Hands` | 店名 | 偶像咖啡 | `res/meta/sets.rpy` | 8194地点UI新增定译，后续引用沿用 |
| `Security Room` | 场所 | 保安室 | `res/meta/sets.rpy` | 8194地点UI新增定译，后续引用沿用 |
| Tony 的 `champ` | 人物专属称呼 | 冠军 | 173 处 / 13 个文件 | `ano09.rpy`、`pizza_boxes.rpy`、`ton_baby.rpy` 与 `tony.rpy` 已统一；当前已复核文件中无旧译残留 |
| Tina 的 `babyface` | 人物专属称呼 | 小帅哥 | 42 处 / 10 个文件 | `ano09.rpy`、`ano11.rpy`、`ano13.rpy` 的称呼已统一；非称呼用法按具体指代自然翻译，不机械使用“娃娃脸” |
| Maria/Tony 的 `dollface` | 老派亲昵称呼 | 美人儿 | 3 处 / 3 个文件 | `ano09.rpy`、`ano11.rpy`、`ano13.rpy` 已全部统一 |
| `good boy` 家族 | 夸奖／支配式亲昵 | `That's my good boy`→这才乖嘛；`That's my boy`→这才对嘛；`You're such a good boy`→你真是个好孩子；短夸奖 `Good boy`→真乖 | 19 处 / 12 个文件 | 全库收敛并通过审计；`jen_shower` 的狗化玩笑、条件句和第三人称句由 `source_exceptions` 保留原译 |
| `The Blue Falcon` | 车辆专名 | 蓝色猎鹰号 | 6 处 / 1 个文件 | `ano09.rpy` 全部一致 |
| `The Sapphire Stallion` | 车辆候选名 | 蓝宝石种马号 | 2 处 / 1 个文件 | `ano09.rpy` 全部一致 |
| `The Overcompensator` | 车辆专名/笑点 | 过度补偿者 | 4 处 / 2 个文件 | `ano09.rpy`、`jos_trade.rpy` 当前核心译名一致 |
| `Mini Vulva` | 车辆专名/色情双关 | 迷你外阴 | `jos_trade.rpy` 3 处 | 车型名三处统一；不漂移为“迷你小穴／迷你小阴唇” |
| `SL-700 Crotch Rocket` | 车辆专名/色情双关 | SL-700胯下火箭 | `jos_trade.rpy` 2 处 | 纯电动踏板车车型名；编号与中文之间不加空格，保留胯下／高速摩托双关 |
| Tony 的 `capisce` | 人物口癖 | 懂了没？／明白吗？ | 25 处 / 10 个文件 | 允许按威胁、催促、确认语气微调，但必须保留 Tony 的固定语用功能 |
| Tony 对 Anon 的 `protégé` | 关系定位 | 徒弟 | 5 处 / 3 个文件 | `ano10.rpy`、`ano11.rpy` 已统一；只剩 `tin_vault.rpy` 待随完整场景复核 |
| `cannoli`（食品） | 食品术语 | 意式奶油甜馅卷 | 4 处食品用法 / 4 个文件 | `ano10.rpy`、`mar_cook.rpy`、`mar_baby.rpy`、`mar_dark.rpy` 已复核；`Holy cannoli` 感叹语排除 |
| `mustache ride` | 成人双关 | 骑胡子 | 4 处 / 2 个文件 | `ano10.rpy`、`ano15.rpy` 已全部复核并统一，保留早期 Anon 不懂含义的笑点 |
| Tony 的 `The Plumber` | 人物旧绰号 | 保持 `The Plumber` | 1 处 / 1 个文件 | `ano11.rpy` 已确认是旧黑帮专名，不翻译、不音译 |
| `Eddie Four-Fingers` / `Four-Fingers` | 人物姓名/绰号 | 四指Eddie／四指 | 3 处 / 2 个文件 | `ano11.rpy`、`ano13.rpy` 已统一为“四指Eddie”，保留英文名与绰号特征 |
| Dimitri 的 `little bunny` | 戏谑性固定称呼 | 小兔子 | 11 处 / 4 个文件 | `ano03.rpy`、`ano06.rpy`、`ano11.rpy` 已确认；`deb18.rpy` 3 处列入后续队列 |
| `borscht` | 俄式食品 | 罗宋汤 | 2 处 / 1 个文件 | `ano11.rpy` 两处已统一，并登记防止后续漂移 |
| `prosciutto` | 食品术语 | 意式风干火腿 | 4 处 / 1 个文件 | `ano13.rpy` 四处连续配料台词已统一 |
| `gorgonzola` | 食品术语 | 戈贡佐拉奶酪 | 4 处 / 1 个文件 | `ano13.rpy` 四处连续配料台词已统一 |
| `calzone` | 食品术语 | 意式烤饺 | 3 处 / 3 个文件 | `ano09.rpy`、`ano13.rpy`、`ano15.rpy` 已全部复核并统一 |
| `Beachside Apartments` | 地点专名 | 海滨公寓 | 3 处 / 3 个文件 | 资源表、`ano13.rpy`、`ano14.rpy` 当前核心译名一致 |
| `moderate affection points` | 系统提示 | 好感度中幅提升 | 2 处 / 2 个文件 | `ano12.rpy`、`ano14.rpy` 已统一，角色变量和随机数表达式保持原样 |
| `hydration is key` | 固定口号 | 补水最重要 | 2 处 / 2 个文件 | `ano13.rpy`、`ano15.rpy` 已统一 |
| `capicola` | 食品术语 | 卡皮科拉火腿 | `ano15.rpy` | Tony 的意大利式熟食比喻，已复核 |
| `Boy, boy, boy... very tall boy.` | 暗号/重复句 | 男孩，男孩，男孩……长得高高的男孩。 | `ano15.rpy` | 保留 Tony 的拙劣暗号和重复节奏 |
| `godfather` | 关系身份/黑帮笑点 | 教父 | 8 处 / 2 个文件 | `ano16.rpy` 与 `mar_baby.rpy` 已复核；保留《教父》笑点，不改成“干爹” |
| `pump another baby in me` / `put another baby in me` | 生育与性交双关 | 再让我怀上一个孩子 | `mar01.rpy` | 保留 Maria 主动要求受孕的成人含义，不弱化为普通“再要个孩子”。 |
| `rang my bell` | Maria 的成人双关 | 把我弄得够爽 | `mar01.rpy` | 结合高潮后的语境处理，不译成“刮目相看”等普通赞美。 |
| `workplace seminar` / `the seminar` | 连续笑点 | 职场性骚扰培训／培训 | 2 处 / 1 个文件 | `ano15.rpy` 已结合员工场景复核；不是 Tony/Maria 性行为暗语 |
| `The Falsettos` | 电视节目名 | 《假声》 | `mar_couch.rpy` | 保持节目标题格式，不按普通复数名词直译 |
| `horizontal pizzica` | 成人双关 | 横着做披萨 | `mar_couch.rpy` | 保留披萨店人物的性行为双关 |
| `lampredotto` | 意大利食品名 | 保留 `lampredotto` | `mar_couch.rpy` | 按第三语言规则保留意大利原文，不写“灯笼牛肚”；下文 Tony 说明是“老家的三明治”，Anon 先追问的节奏保留 |
| `primed pussy` | 成人起哄 | 水润润、正等着开干的骚屄 | `mar_couch.rpy` | 保留 Tony 粗俗起哄；不得误写为“骚屌” |
| `tap that` | 性行为动作 | 肏她一顿 | `mar_couch.rpy` | 明确动作含义，不弱化成普通“碰她” |
| `work that big cock` | 成人起哄 | 好好使唤那根大鸡巴 | `mar_couch.rpy` | 保留 Tony 粗俗、鼓动式口吻 |
| `strike` / `bases loaded` / `hit` / `knuckleball` | 棒球与性行为连续双关 | 按击球、满垒、安打、蝴蝶球语境连贯处理 | `mar_couch.rpy` | 必须把电视球赛解说与沙发性交作为连续双关整体复核 |
| `Devil's Threeway` | 三人性行为招式名 | 恶魔三人行 | `mar_dark.rpy` | 保留 Tony 夸张粗俗的命名方式 |
| `The Kidney Shifter` | 性行为招式名 | 移肾术 | `mar_dark.rpy` | 保留 Tony 夸张粗俗的命名方式 |
| `batter` / `little guys` / `cannoli` | 造人与食物连续双关 | 面糊／小家伙们／意式奶油甜馅卷 | `mar_dark.rpy` | 三组表达共同服务受孕与食物双关，需整体理解 |
| Debbie 的 `sweetie` | 高频亲昵称呼 | 亲爱的；歌曲/明确母性语境可译“宝贝” | 639 处 / 66 个文件 | 普通对话保持“亲爱的”，关系阶段由整句语气体现；`deb22.rpy`、`deb26.rpy`、`deb_lobby.rpy`、`deb_visit.rpy`、`jen11.rpy` 的 5 处异常列入后续完整场景复核 |
| Anon 对 Debbie 的 `ma’am` | 关系称谓 | 夫人 | Debbie 线多个文件 | 体现房东与房客之间带亲近感的礼貌；已统一明确命中，不与“女士”“长官”交替 |
| `bowl cut` / `bowl-` | Josie 对 Anon 的固定挖苦称呼 | 锅盖头／锅盖—— | `deb13.rpy`、`jos01.rpy`、`jos_trade.rpy`、`josie.rpy` | 已通读相关车行文件并统一；完整称呼与被打断形式必须区分 |
| `poor boy` | Yoo 对 Anon 的固定贫穷羞辱 | 穷小子 | `jos01.rpy`、`yoo.rpy` | 不按字面漂移为“可怜的小子／可怜的孩子”，保持对经济状况的攻击 |
| `Employee of the month` / `Emproyee of month` | Yoo 的车行业绩头衔 | 月度最佳员工 | `yoo.rpy` | 正确拼写、故意错拼和菜单提问指向同一头衔，三处统一 |
| `TPS report(s)` | 车行文书工作笑点 | TPS报告 | `jos01.rpy` | 与后面的普通费用报表区分，不泛化为所有报告 |
| `T-straps` | Josie 抢购的鞋款 | T字带凉鞋 | `jos01.rpy` | 同一场景四次重复，保持一致 |
| `Hattori Hanzō` | 人物姓名 | 保持 `Hattori Hanzō` | `jos01.rpy` | 英文姓名保持原状，不写“服部半藏” |
| `Consum-R` | 商店专名 | 购乐百货 | 跨多个剧情与资源文件 | UI、购物任务、工作地点引用统一中文品牌名 |
| Diane 对 Anon 的 `stud` | 人物调侃称呼 | 帅哥 | Diane 相关文件 | `deb26.rpy` 两处已统一；只在 Diane 直接称呼 Anon 时采用，普通名词含义按场景处理 |
| `Ara Ara` | 餐厅专名／店员招呼 | 啊啦啊啦 | `deb26.rpy` 及相关地点文件 | 与 UI 一致，保留店名与招呼语的俏皮呼应 |
| `Cowabunga` / `Heroes in a half-shell` | 连续文化笑点 | 卡瓦邦嘎／身披半壳的英雄 | `deb27.rpy` | 前者的喊叫与 Debbie 复述必须一致，后者承接忍者神龟笑点 |
| Jenny 的 `perv` / `pervert` | 人物固定辱称 | 变态 | `jen01.rpy`、`jen04.rpy` 及后续 Jenny 文件 | 已处理文件统一；后续出现时按关系阶段复核整句语气，不机械全局替换 |
| Jenny 的 `loser` | 人物固定辱称 | 废柴 | `jen06.rpy` 至 `jen08.rpy` 及后续 Jenny 文件 | 已处理文件统一；只约束 Jenny 对 Anon 的辱称，不套用其他角色或普通名词用法 |
| `The Electro Clit` | 情趣玩具产品名 | 电击阴蒂棒 | `jen08.rpy` 及后续相关文件 | 与轻量版区分；产品名在同场复述时保持一致 |
| `Electro Clit Light` | 情趣玩具产品名 | 电击阴蒂棒轻量版 | `jen08.rpy` 及后续相关文件 | 原版缺货时出现的低功率版本 |
| `Pink` | 商店专名 | 粉色诱惑 | 商场情趣用品店相关文件 | 用户确认的意译；UI 与全仓引用同步，排除颜色、人物和频道名称 |
| `Sluttygram` | 成人照片订阅网站专名 | 保持 `Sluttygram` | 字节码提示、`jen05.rpy`、后续 Jenny 文件 | 保持英文拼写和大小写；已恢复“浪荡格莱姆”“偷情网”等错误汉化 |
| `peaches / my peaches` | Jenny 线连续成人双关 | 桃子／我的桃子 | `jen22.rpy` | Jenny 用水果掩饰成人直播；后续“汁水、完事、满脸、头发沾到”同时承接舔屄与高潮场景，必须保留桃子这一核心双关 |
| `little whipping boy` | Jenny 线关系动态 | 出气筒 | `jen23.rpy`、`jen_cam.rpy` | Anon 拒绝继续任 Jenny 发泄和使唤；两处保持一致，不按字面翻成“挨鞭子的男孩” |
| `Errmyyoony orhz unnng eeewww iiiiiting.` | 含混歌曲复述 | 人人嗯嗯都在功夫格斗 | `jen23.rpy` | Anon 被 Jenny 坐脸时哼唱《Kung Fu Fighting》第一句；两次复述必须完全一致 |
| `Ooh nunks errr, assst aahh iiiiitning.` | 含混歌曲复述 | 那些家伙快得就像闪电 | `jen23.rpy` | 同一首歌第二句；两次复述必须完全一致 |
| Jenny 的 `wimp` | 人物挖苦称呼 | 窝囊废 | `jen05.rpy` 及后续 Jenny 文件 | 本场两次保持一致；其他角色也使用普通词义，不建立无说话人范围的全仓替换 |
| `head cheerleader` | Jenny 过去身份 | 啦啦队长 | `jen24.rpy`、`viv04.rpy` 及后续复述 | Jenny 在大学当过啦啦队长；与普通 `cheerleader`“啦啦队员”区分 |
| `cheerleading uniform / cheer uniform` | Jenny 旧服装 | 啦啦队制服 | `jen24.rpy` 及后续相关文件 | 两种英文说法统一，不缩成含混的“制服” |
| `PING`（成人直播） | 打赏提示音 | 叮 | `jen18.rpy`、`jen21.rpy`、`jen24.rpy` 及后续直播文件 | 保留星号、停顿标签和重复次数，只统一拟声译法 |
| `CAMslut` | 成人直播平台专名 | 保持 `CAMslut` | `jen12.rpy`、`jen13.rpy` 及后续相关文件 | 严格保持大小写；与小写泛称 `camslut` 区分 |
| `camslut` | 成人直播从业者泛称 | 成人直播骚货 | `jen24.rpy` 及后续复述 | 小写不是平台名；按句法自然处理，本场为 Anon 自嘲 |
| `boyfriend`（非 `ex-boyfriend`） | 关系身份／调侃 | 男朋友 | `jen10.rpy`、`jen25.rpy` 及后续复述 | `jen25.rpy` 中只是 Jenny 为吓退跟踪狂临时冒认，Anon 随后借题调侃；固定核心译法但不擅自坐实恋爱关系 |
| `stalker` | 人物定性 | 跟踪狂 | `jen25.rpy`、`jen26.rpy` 及后续相关文件 | 指反复尾随、躲在树篱中用望远镜偷窥 Jenny 的人；与动作 `stalking`“跟踪”区分 |
| `gummy worms` | 重复零食名称 | 虫形软糖 | `jen26.rpy` | 邀约、确认约会和电影院购买时多次出现，保持同一名称 |
| `lovey-dovey bullshit` | Jenny 线恋爱排斥口吻 | 卿卿我我的屁话（说辞）／卿卿我我的破玩意儿（安排、活动） | `jen27.rpy`、`jen_gfe.rpy` | 按指代对象区分：骂对方的说法用“屁话”，指具体恋爱式安排或活动用“破玩意儿”，不为字面统一互相替换 |
| `girlfriend experience` | Jenny 线付费关系安排 | 女友体验 | `jen_gfe.rpy`（概念始于 `jen28.rpy`） | `jen28.rpy` 建立一晚五百美元的假女朋友服务，`jen_gfe.rpy` 正式命名；不得写成真实女友身份 |
| `Pals` | 虚构电视节目专名 | 《好友》 | `jen_gfe.rpy` | Jenny 与 Debbie 童年常看的老情景喜剧；两次提及保持一致，Matt、Courtney 等剧中人物姓名保持英文 |
| `gawked at` | Jenny 成人直播边界 | 被人围观 | `jen_cam.rpy` | Jenny 拒绝的是面对观众表演；与仍愿意私下让 Anon 舔屄形成对比 |
| `grandmother / nana / grandma` | Jenny 线母系亲属称谓 | 外婆 | `jen_baby.rpy` | Debbie 是 Jenny 的母亲，对 Jenny 的孩子必须按母系关系称“外婆”；不得译为“奶奶” |
| `life was flashing before my eyes` | Jenny 泳池溺水笑点 | 看见人生走马灯 | `jen_pool.rpy` | Anon 两次因被压入水中、接近溺水而看见人生走马灯；不是因高潮“爽死了” |
| `cannonball` | 裸泳跳水连续动作 | 炸弹入水 | `jen_pool.rpy` | Anon 的跳水喊声与 Jenny 后续复述保持一致 |
| `skinny dipping` | 裸泳活动 | 裸泳 | `deb23.rpy`、`jen_pool.rpy` | 指不穿泳衣游泳，两条剧情线保持同一核心译法 |
| `Wanna fool around?` / `You wanna fool around?` | 私人性邀约 | 亲热一下 | 8 处 / 5 个文件 | Jenny 线、`deb_sink.rpy` 与 `jud_stall.rpy` 已按完整场景统一；按句法使用“想不想／还想不想亲热一下” |
| `wowie waffles` / `Magnificent muffins` / `Holy honey buns` | Judith 的食物式感叹 | 我的华夫饼呀／我的松饼呀／我的蜂蜜面包啊 | `jud02.rpy`、`jud_stall.rpy` | 保留幼稚、押头韵又古怪的角色口癖与食物意象，不抹平成普通感叹 |
| `Specs.` / `spectacles` | Judith 眼镜任务入口与物品称呼 | 眼镜 | `judith.rpy`、`specs_judith.rpy` | 菜单 `Specs.` 与储物柜中的私人备用眼镜均译“眼镜”，不按“规格”或“护目镜”处理 |
| `Bathroom fun.` | Judith 私下亲热任务入口 | 浴室亲热 | `judith.rpy`、`jud_stall.rpy` | `choice='stall'` 指向更衣室隔间亲热事件；菜单保持简短明确 |
| `faptic engine` / `Faptic Engine` | Tori／June 任务中的虚构触觉振动部件 | 触觉引擎 | `june.rpy`、`tori.rpy`、`tor03.rpy` | 菜单、询问、拆取和交付场景统一；后续完整通读相关文件时复核句法 |
| `key code` / `code`（Tori办公室门锁） | Tori 办公室电子密码锁的门禁信息 | 门禁密码 | `school_office2.rpy`、`tor01.rpy`、`note_tori.rpy` | 当前公共门锁提示统一为“门禁密码”；`tor01.rpy` 的旧译“钥匙密码／关键密码”待完整通读该文件时统一 |
| `Dress.`（Kassy／Cupid 菜单） | 女装店商品／任务话题 | 连衣裙 | `kassy.rpy` | 名词形式，指要找的裙装；不得译成动作“穿衣服” |
| `cafeteria duty` | Kevin 因科学课成绩不佳受到的食堂处罚 | 食堂帮工 | `ano01.rpy`、`kevin.rpy` | 固定差事称呼；不漂移为“食堂值日” |
| `master key` | 校内门锁／储物柜通用钥匙 | 万能钥匙 | `ano01.rpy`、`key_school.rpy`、`school_hall1.rpy`、`school_locker.rpy` 及相关文件 | 保留“万能”功能含义；不得漂移为“主钥匙”；斜体 `borrowed`／`borrow` 保留 Anon 对擅自拿钥匙的自我淡化 |
| `Mrs. [saga.cast.ursula.clan]` | Ursula 的姓氏敬称 | `[saga.cast.ursula.clan]夫人` | `school_office1.rpy` 及 Ursula 相关文件 | 保留变量并采用中文“姓氏＋夫人”语序；学生直接服从她时的 `ma'am` 按身份译“校长” |
| `Summerville College` | 学校正式名称 | 夏日学院 | `+prologue.rpy`、`school_pa.rpy` 及学校相关文件 | 沿用项目既有译名，不漂移为“夏日大学” |
| `Conda Hivic` | 校内广播中的虚构车型 | 保持 `Conda Hivic` | `school_pa.rpy` | 影射 Honda Civic；英文专名不音译，两次重复播报保持完全一致 |
| `main office`（学校） | 校务与失物处理地点 | 校务办公室 | `school_pa.rpy` 及学校相关文件 | 与 Ursula 的私人校长办公室区分 |
| `Friend-Uhh` / `Friend-uhh` | Konty 对 Anon 的错误称号 | 按原文保持 `Friend-Uhh` / `Friend-uhh` | `konty.rpy`、`tor01.rpy` | 来自启动时误把 `Uhh...` 识别成称号；大小写逐句服从英文原文，`tor01.rpy`当前昵称命中均保留Friend-Uhh，服从姓名/昵称原文规则；不作为普通语气词替换 |
| `K-bot` | Anon 给 Konty 取的昵称 | `K-bot` | `konty.rpy`、`tor01.rpy` | 保持英文、连字符和大小写，不写成 `KBot` 或中文名 |
| `Processing laughter...` | Konty 模拟笑声的系统提示 | 正在处理笑声…… | `konty.rpy`、`tor01.rpy` | 与下一句机械假笑构成连续笑点；`tor01.rpy`现译已为“正在处理笑声……”，8194复查确认 |
| `Ack ack ack!` | Konty 的机械假笑 | 啊咔、啊咔、啊咔！ | `konty.rpy`、`tor01.rpy` | 不按正常人类笑声抹平成“哈哈哈”；保留生硬机器感 |
| `BEEP BOOP!` | Konty 机器人提示音 | 哔——啵！ | `konty.rpy`、`tor01.rpy` | 与 Anon 反向回应的 `BOOP BEEP!` 区分并保持顺序 |
| `BOOP BEEP!` | Anon 模仿机器人语的反向回应 | 啵——哔！ | `konty.rpy` | 必须与前一句 `BEEP BOOP!` 形成音节倒序 |
| `Princess [saga.cast.jenny]` | Jenny 支配角色称谓 | [saga.cast.jenny]公主 | 9 处 / 5 个文件 | `jen21.rpy`、`jen24.rpy`、`jen_pool.rpy`、`jen_shower.rpy`、`jen_tv.rpy` 已统一；按中文语序把变量放在“公主”前，内部复述使用中文双引号 |
| `sex goddess` | Jenny 成人角色称谓 | 性爱女神 | `jenny_laptop.rpy`、`jen20.rpy`、`jen26.rpy`、`jen_cam.rpy`、`jen_baby.rpy` 等 | 从早期个人成人直播到后续共同直播、性交自夸和孕期表演均保持同一角色称谓 |
| `camgirl` | 成人直播从业者 | 成人女主播 | `jen15.rpy`、`jenny.rpy` | 指女性成人直播从业者；与平台专名 `CAMslut` 及泛称 `camslut` 区分 |
| `Boys' Locker Room` / `boys' locker room` / `guys' locker room` | 学校地点／普通指代 | 男生更衣室 | `ano01.rpy`、`jud01.rpy` 及相关文件 | 地点名称与普通指代统一；`tor05.rpy`现有命中也为“男生更衣室”，8194复查确认 |
| `Girls' Locker Room` / `girls' locker room` | 学校地点／普通指代 | 女生更衣室 | `ano01.rpy`、`jud02.rpy`、`school_girls.rpy` 及相关文件 | 地点名称与普通指代统一；不缩写为“女更衣室”；`school_girls.rpy` 的 `this locker room` 按场景明确为女生更衣室 |
| `white boy` | Val/Camila 对 Anon 的种族化辱称 | 白人小子 | `jud02.rpy` | 不译成表示外貌讨好的“小白脸”；`viv02.rpy` 已统一 |
| `sugar`（Melody 对 Anon） | Melody 专属亲昵称呼 | 甜心 | `mel01-06.rpy`、`mel_office.rpy`、`melody.rpy` | `mel_office.rpy` 已统一；mel01-06及melody现有sugar命中均为“甜心”，8194复查已确认；不扩大为整条路线游玩结论 |
| `skin flute` | Melody 的长笛／口交双关 | 肉箫 | `mel_office.rpy` | 与 `play/blow/master an instrument/private performance` 连续成组处理 |
| `quickie` | 成人语境口语 | 速战速决来一次 | `mar_couch.rpy` | 口语意为“速战速决的一次”，成人场景默认指快速性爱；不译“快餐”（fast food），也不弱化成笼统的“来个快的” |
| `finale`（Melody 线） | 才艺表演或私人舞蹈的最后环节 | 压轴（按句法扩展） | `mel02.rpy`、`mel03.rpy`、`mel06.rpy`、`mel_office.rpy` | 使用“压轴环节／压轴戏／压轴好戏”等自然句法；不译成普通“结局” |
| `pom-pom` / `pom-poms` | 啦啦队手持道具 | 啦啦球 | `roxxy.rpy`、`viv04.rpy`、`res/meta/prop.rpy`、`res/meta/step.rpy` | `roxxy.rpy` 与 `viv04.rpy` 已按完整场景统一；viv04现有10处已确认；资源文件须按具体语境复核，不漂移为“拉拉球／绒球／彩球” |
| `{i}*Hurk*{/i}` | 重复受击／受压闷哼 | `{i}*呃唔*{/i}` | `ano01.rpy`、`sam_stall.rpy` | 两处统一；保留 `{i}` 标签与星号，不因具体受击物不同改成咳嗽或惨叫 |
| `utility closet` | 学校设施名称 | 杂物间 | `mel05.rpy`、`school_boiler.rpy` | 两处统一；指学校走廊内的小型储物／设备房，不译成售卖杂货的“杂货间” |
| `bouncing ball` / `exercise ball`（Tammy） | 带假阳具的成人健身道具 | 健身球 | `tammy_bed1_scope.rpy`、`jen23.rpy` | 两处指同一件道具；不得在“弹力球／健身球”之间漂移 |
| `shovel`（Diane 菜园任务） | 剧情道具／园艺工具 | 铲子 | 19 处 / 5 个文件 | `tool_shovel.rpy`、`dia01.rpy`、`diane.rpy` 及相关资源文本当前统一；指替换 Diane 断掉旧铲子的完整园艺工具，不漂移为“铁锹” |
| Anon 父亲的 `Dad's old drill` / `old drill of Dad's` | 剧情道具／父亲遗物 | 旧电钻 | 6 处 / 3 个文件 | `tool_drill.rpy` 已统一；`bar04.rpy`、`mel01.rpy`现有对应译文已统一，8194复查确认，完整工具不得误译成“钻头” |

### 全仓审计项

| ID | 英文匹配 | 统一中文 | 适用范围与备注 |
|---|---|---|---|
| kas_proton_pack | proton pack | 质子背包 | 捉鬼装备全称；泛称不强制展开。 |
| kas_neutrona_wand | neutrona wand | 中子枪 | 捉鬼装备全称；泛称不强制展开。 |
| kas_muon_trap | muon trap | 缪子捕鬼器 | 捉鬼装备全称；泛称不强制展开。 |
| cuntech_name | Cuntech | Cuntech | 虚构公司专名保持英文原状，不音译、不汉化。 |
| talent_show | talent show | 才艺表演 | 学校活动名称全仓统一。 |
| jenny_boyfriend | boyfriend；成对语境中的 boyfriend and girlfriend | 男朋友；男女朋友 | 单独关系标签使用“男朋友”；成对表达允许自然译为“男女朋友”，避免破坏中文成对称谓。 |
| jenny_cheer_uniform | cheer uniform / cheerleading uniform | 啦啦队制服 | 资源名和剧情道具统一使用“啦啦队制服”。 |
| vehicle_mini_vulva | Mini Vulva key | 迷你外阴钥匙 | 保留道具的“钥匙”功能，不简化为仅“迷你外阴”。 |
| vehicle_crotch_rocket | SL-700 Crotch Rocket key | SL-700胯下火箭钥匙 | 保留车型编号和钥匙功能，统一双关译法；编号与中文之间不加空格。 |

### 补充字符串统一项

| ?? | 类别 | 统一中文 | 适用范围与备注 |
|---|---|---|---|
| camming career | 成人直播 | 直播事业 | Jenny 直播副业相关内心独白。 |
| camshow / camshows | 成人直播 | 成人直播 | 任务名和直播场景统一；不使用“摄像头表演”。 |
| on stream | 成人直播 | 在直播中 | 直播进行时的固定表达。 |
| chat（直播语境） | 成人直播 | 直播间观众 | 不直译为“聊天”。 |
| deprive ... of attention | 任务条件 | 冷落…… | 表示暂时不理会角色。 |
| foul play | 调查 | 人为犯罪／他杀迹象 | 调查死亡原因时使用。 |
| Outlood Express | 专名 | Outlood邮箱 | 邮件应用专名，保留 `Outlood`；不得译成快递。 |
| cookie jar | UI | 角色图鉴 | 解锁角色变体或场景。 |
| Third Quarter | 月相 | 下弦月 | 与 `First Quarter`“上弦月”配对。 |
| Waning Crescent / Waxing Crescent | 月相 | 残月／娥眉月 | 月相 UI 固定译法。 |

### 条目补录

- `lanolin oil`／`lanoline oil`：`jos_baby.rpy`孕期视频与产后探访各一处，统一“羊毛脂油”；后者为源码拼写变体，保留原文不纠正。角色转述的护理说法不作为医学建议。
- `TPS report(s)`：Yoshi 与 Josie 关于车行文书工作的重复笑点统一为“TPS报告”，与后面的普通费用报表区分。
- `T-straps`：Josie 在半价促销中反复寻找的露趾鞋款统一为“T字带凉鞋”。
- `Hattori Hanzō`：人物姓名保持英文原状，不翻译为“服部半藏”。
- `Mini Vulva`：小型汽车的色情双关车型名统一为“迷你外阴”，三处保持一致。
- `SL-700 Crotch Rocket`：纯电动踏板车车型名统一为“SL-700胯下火箭”，保留 `crotch rocket` 的双关。
- `poor boy`：Yoo 针对 Anon 贫穷身份的固定辱称统一为“穷小子”，不写成表示同情的“可怜的小子”。
- `Employee of the month`／`Emproyee of month`：统一为“月度最佳员工”；原文拼写差异只体现 Yoo 的破碎英语，不另造中文错字。

| `Brazilian Bum Bum` / `Brazilian Bum Bum Cream` | Debbie 线润肤露产品名 | 巴西Bum Bum／巴西Bum Bum润肤霜 | `deb06.rpy`、`deb07.rpy`、`deb_mall.rpy`、`misc_lotion.rpy` | 保留产品名中的英文 `Bum Bum`；省略 `Cream` 时不擅自补产品类型，也不得直译成“巴西翘臀” |
| `horny toad` / `horny toad extract` | Tori 线血清任务材料 | 发情蟾蜍／发情蟾蜍提取物 | `tor05.rpy`、`misc_toad.rpy` | `horny` 与繁殖季相呼应，统一保留“发情”笑点；普通 `toad` 仍译“蟾蜍”，不得漂移为“角蟾／角蛙／色蛤蟆／发情的蛤蟆” |
| `vegetable stock` | Tori 线血清任务基底 | 蔬菜高汤 | `tor05.rpy`、`vee.rpy` | 作为温和血清基底及 Consum-R 购物选项统一，不漂移为“蔬菜汤底”；`chicken stock` 暂按既有剧情译“鸡汤”，不在未通读其他文件前批量改动 |
| `linens`（教堂艺术任务） | 画布材料任务名 | 亚麻布／白色亚麻布 | `ang.rpy`、`bar05.rpy` | `ang.rpy` 菜单使用“亚麻布”；`bar05.rpy` 完整场景需统一“白色亚麻布”，并说明 Angela 实际交付旧洗礼袍，不漂移为普通“床单” |
| `mon bel homme` | Viv 对 Anon 的法语昵称 | 我的帅哥 | `viv01-05.rpy`、`viv_office.rpy` | `viv01-05.rpy` 与 `viv_office.rpy` 已按完整场景统一；保持成熟、主动的法式调情口吻 |
| `special reward` | Viv 对一对一辅导奖励的递进承诺 | 特殊奖励 | `viv01-05.rpy` | `viv01.rpy` 为暧昧承诺，`viv02.rpy` 兑现为摸胸，`viv03.rpy` 兑现为法式接吻，`viv04.rpy` 再次许诺；`viv05.rpy` 最终兑现为首次性交，并解锁后续重复关系 |
| French kiss / French kissing | Viv 第三次辅导中的接吻教学与奖励 | 法式接吻 | `viv03.rpy` | 保持接吻行为的标准称呼，不漂移为额外增强性意味的“法式热吻” |
| `slab of clay` | Barbara 美术课材料 | 一块陶土 | `bar01.rpy` 及后续美术课文件 | 指学生拿来塑形的整块陶土，不漂移为“黏土板／泥板” |
| `art pad` / `artpad` | Barbara 美术线工具 | 画板 | `bar02.rpy` 及后续美术课文件 | 指夹纸绘画用的便携画板，不在“画板／画册”之间漂移 |
| `cutie pie`（Barbara 对 Mia） | 角色亲昵称呼 | 小可爱 | `bar02.rpy` 及 Barbara 美术线后续文件 | 保持 Barbara 热情、欣赏又略带调情的口吻；不提前建立稳定成人关系 |
| `collage` / `collages` | Barbara 美术线作品类型 | 拼贴画 | `bar03.rpy`、`barb.rpy` 及后续美术课文件 | Anon 将 `collage` 听成 `college` 时用“拼贴画／大学”保留误听笑点；普通任务名固定译“拼贴画” |
| `easel` / `easels` | 美术课绘画设备 | 画架 | `bar04.rpy` 及美术线 | 旧画架与 Anon 制作的新画架统一，不漂移为“支架” |

### 背包与 PC 物品名一致

同一件 Pink 情趣玩具在背包（`res/meta/prop.rpy`，源为 `prop.rpym` 的 `prop.*.name`）与 PC 直播愿望单（`src/mini/pc.rpy`）使用两套不同英文源键；Ren'Py 字符串表按整串精确匹配，不会自动对齐，必须人工保证同名。

| 背包英文源键 | PC 愿望单英文源键 | 统一中文 |
|---|---|---|
| `The Drilldo "Fuck-Hammer"` | `- The Dildo "Fuck-Hammer"` | 钻头阳具“操锤” |
| `Glow-in-the-dark butt plug` | `- Glow in the dark Butt plug` | 夜光肛塞 |
| `Dual Sybian` | `- Dual sybian (multi-controler)` | 双头赛马鞍（PC 保留“（多控制器）”） |
| `UltraVibe 2000` | `- UltraVibrator 2000` | 超感振动2000 |
| `The Doom Dong` | `- The Doom Dong` | 末日巨屌 |
| `Sex Doll "Dirty Harold"` | `- Sex Doll "Dirty Harold"` | 性爱娃娃“Dirty Harold” |
| `Darth Moan` | `- DarthMoan` | 呻吟达斯 |
| `Bad Monster` | `- BAD MONSTER` | 坏怪物 |
| `Electro Clit (Sold Out)`／`Electro Clit Lite` | `- Electro Clit`／`- Electro Clit\n  Lite version weak af :@` | 电击阴蒂棒／电击阴蒂棒轻量版 |
| `Orcette` | `- The Orcette` | 女兽人 |

- 愿望单的 `- Sex Doll …`、`- DarthMoan`、`- BAD MONSTER` 在 7944 源文里带 `- ` 项目符号，译文必须保留：`pc_editor` 依赖 `replace('- ', '{plain}- {/plain}')` 渲染，漏符号会与同列其它行错位。
- 愿望单 `else` 分支的 `- Electro Clit\n`（Jenny 尚无轻量版时只显示产品名）与 `/confirmation` 页的 `Congratulations!` 此前漏译，已补“电击阴蒂棒／恭喜！”。
- `UltraVibe 2000` 曾在背包、PC 各用一种中文，任务提示与 jen10 对白又保留英文；按用户 7944 定稿统一为“超感振动2000”，Ivy 复数口吻作“超感振动棒”。
- 机器规则新增 `item_ultravibe_2000`、`item_doom_dong`、`item_drilldo_fuck_hammer`、`item_darth_moan`、`item_dirty_harold_doll`、`item_dual_sybian`、`item_flesh_tube`、`item_whip_penance`、`item_crusader_strapon`；游戏专名另登记 `game_world_of_orcette`、`game_orcettes_dungeon`，只允许已复核的两种写法。

### 地名与专名

地名无需等待重复两次：首次出现即参照 UI。正式映射及歧义例外见 `terminology.md`；机器规则新增 16 个 `location_*` 条目，沿用已有的夏日学院和 Consum-R 规则。

已修复 Cosmic Cumics、Cupid、Saga Financial、Ara Ara、Sugar Tats、Pink 的英文残留及不同译法，覆盖对话、任务提示、物品说明和字节码提取文本；同时纠正把 Pink 商店后屋称为“粉红酒吧的密室”的地点误认。Raven Hill 的现有 11 处完整名称均为“渡鸦山”，登记规则防止再次出现“鸦山／鸦丘”等漂移。

新增复核：Pink 按用户意见定为“粉色诱惑”；Retro Strike 改为“复古全中”，保留保龄球全中的含义；CineSaga 统一为 UI 的“传说影院”。Saga 品牌统一用“传说”：Saga Financial 为“传说金融”；背包源串 `A SAGA car dealership vest` 定稿“传说车行的制服背心”后，`deb13.rpy` 的 `Is this the Saga Car Dealership?` 由“SAGA汽车经销商”改为“传说车行”，与 `step.rpy` 的“车行”对齐。`World of Orcette`／`Orcette's Dungeon` 属游戏专名：物品栏与 jen17 保留英文，mel02 保留“兽人世界”、bar04 保留“兽娘地下城”（用户复核回退英文改动），两种写法以外不再新增译名。

本次以 sets.rpy 所列 18 个地点专名为核对范围；一般房间名、颜色、人物与频道名称不机械套用店名规则。审计通过只说明已登记规则一致，不等同于游戏内逐场景验收。

### 连续感叹句

7944的ano10_kitchen_retry2中，39869a88的Oh.与741a8ce2的My.、be8e9e9f的God.构成连续的extend表达，固定衔接为“我。”→“的。”→“天哪。”；第一段不能孤立改为“哦。”。旧dc2d0643已失效，修正须落在当前39869a88中。

## 句式回归与语境边界

### 扫描与判定方式

- 全仓分组扫描发现 1,421 组有多种译文的重复候选、461 对高相似候选。它们是检查线索，不是错误数；短感叹句、姓名或单复数变化及合理语境差异不要求字面相同。
- UI 与任务提示采用稳定句架；同一类“Speak with…about…”提示以“和…谈谈…”为主，保留主题和地点信息，任务剧情推进使用“剧情”。
- 相似检索以不少于 5 个词的原文、稀有词索引和 0.90 字符相似度筛选，并要求存在相同说话人类型。它是启发式检索，不保证找到所有同义改写；标点归一化只用于分组，不能覆盖原有疑问、否定或强调。
- “Yes/No”“can you spot me”等依前文决定实际含义；普通近义口语无需为减少候选数而强制重写。外语、月份、人名和程序占位符继续遵守既定规则。

### 基准演进

句式基准保存在 `sentence_patterns.json`，按文件、源句及必要时的 ID 限定适用范围，不是全局替换表。随批次扩展为：113 条（首次建立）→ 114 条（源文注释核对后）→ 141 条（任务模板回归）→ 204 条（非露骨前后对白）→ 433 条（全角色复核）→ 545 条（成人语境补充）→ 638 条（筛查复核）→ 827 条（连续审读补充）。

后续有意调整译法时同步更新基准；检查命令见下方“维护命令”。

### 同语境统一示例

- 相同原文在同一已核对语境中统一，例如 `deb_lobby` 两处分支的 I needed that. 用“这下可舒坦了。”，`deb_mall` 两处 Thanks again for today. 用“今天真是谢谢你了。”。不同人物、阶段或含义不作全局替换。
- `tin_dusk` 的 Cool. 与 Cool, cool, cool. 分别是确认约定后的回应与紧张重复，用“好。”和“好，好，好。”，保留重复次数；still on for tonight 保留“今晚的约定还算数”的确认意味。
- Jenny 催主角去健身房的同义分支统一挖苦口吻；早餐两个炒蛋、三片培根统一句架。Tina 两次感谢关心沿用同一译文，银行预约与金库业务保持前后连贯。Debbie 的 my pleasure 在回应感谢时用“不客气”，淋浴预约、蒸汽遮挡、做饭和睡前收尾按情境统一。
- 告别句同角色同语境统一：`tin_baby` 的 all／both 分别为“大家／你们俩回头见”，不擅自加“再来看”。Tony 的 visualization 统一为“想象法”，与 `ano15` 教学及 `mar_dark` 提醒一致。
- 道具名称中的 Dillon、Harold 保留英文，Dirty Harold 与商店商品名一致。月份及 June 姓名规则不变。

### 语境例外

- `tin02` 的“No, no, that's okay.”既可婉拒柜员帮助，也可回应对方道歉，分别用“不，不用了，谢谢。”和“不，不，没关系。”，不建立覆盖整文件的单一译法。
- `deb_lobby` 的 NO 回应是否太用力，按“没有”修正；这属于问答极性校正，不据此全局替换所有 NO。
- 相同英语在不同角色或动作中仍可采用不同译法。Diane 开工的 Dig in、Tina 的换位命令 Now、Erik 寒暄选项 Not much，以及 Jenny 事后抱怨的近似分支已登记，不把基准当全局替换表。

### 连续句组定译

以下按整组理解，不把各片段当成独立词典条目：

以下按整组理解，不把各片段当成独立词典条目：

- deb26_shop_sushi的“Oh. / My. / Goodness!!”统一连成“我。的。天哪！！”，保留中间计时extend；与ano10既有“我。的。天哪。”处理一致。
- deb_lobby的“I love you... / ... Too...”连成“我也……／……爱你……”。deb_tv对应口吃回应为“我……也……／……爱、爱你！！！”，不再另接“我也是”造成句义回头。
- jen_baby_food的原因说明采用“所以，我最近之所以没出现……／……是因为……／……我身边这个小男宠让我怀孕了！”，不叠加“原因／是因为／就是”。
- mar_pantry的“That was a... / good... / break.”按extend连成“刚才算是……好好……歇了一会儿。”；mar_baby接电话记录订单的“I got it”是“记下了”，不是“拿到了”。
- mel06舞台致辞中的who是接着介绍Melody的关系从句，译作“她——”，不是“谁——”；掌声送给“吉他手Kevin／主唱Eve”，保留人物变量。致辞中的“coming out to”在被打断后确有重说，保留重启。
- mel06的highfalutin／high flutin'分别涉及校长“唱高调”和主角吹长笛，后半不能译成“装腔作势”。后续吸尽学生才华的双关按中文语序连读，保留“才华”延后揭示，不添加行为细节。

本轮定译纳入sentence_patterns.json。具体ID限定只适用于该语境，不要求同英文的其他独立台词照搬。

### 成人语境边界

- bar06_office3_reuse_c1fe43f7：Give it to me发生在过程催促中，后续才谈不适和是否停下；改为催促继续，不提前写成射精请求。deb_tv_boobjob4_119f0064的射精位置留给后续明确的Let it out all over me，不提前添加。
- mel06_kevin_merge1_a65d97f3：take it all由Anon对Melody说，改正“全都给我”的方向错误。mel06_office4_a2237138恢复cum的高潮含义，删除误译的“塞满”。
- mar_couch_merge2_217e4446及其后续位置句：整组“你应该……／……射在……／……我里面。”；不因单句英文To cum就把后半位置重复补入。
- tin_vault两个641883c0结尾的块是Tina正在高潮，统一“我高潮了！！”；tin02的cum不凭词面写成“喷射”。这不构成所有角色、所有cum的全局替换规则。
- ano15两处Just go slow at first, eh?统一“一开始慢点来，嗯？”；mar_dark的Fuck her good, champ.与ano15同源场景统一“好好肏她，冠军。”。按用户纠正，Tina场景的pound保留原译“肏烂我的骚屄”的粗野催促，tin_dusk与tin_vault对应句同步恢复；不能仅按词典字面强弱把符合角色的夸张脏话改淡。
- lampredotto沿用原文意大利食品名；mar_couch下文已有三明治解释，不杜撰“灯笼牛肚”。

新增51条具体语境回归，sentence_patterns.json累计545条。仍按文件、源句及必要时的ID限定适用范围。

### 源文注释与旧块清理

`mel03_music_d1806a7d`、`mel03_outro_444d4056`、`mar_baby_post_intro_c838cfce`、`mar_baby_post_intro_62a8e3f7`已核实为英文注释错位，原中文符合各自场景，保留译文并恢复正确注释。扩大核对共恢复64处有唯一语句摘要证据的注释，并修复51处译文／显示控制内容，其中包括此前受错误注释误导而统一错的两处独白。旧版翻译块即使被7944列为orphan也不直接删除。

源文核对后曾有115条基准；随后按用户要求清理7944引擎确认的旧块，移除1条无剩余原文的基准，现有114条。区分“时间充足再翻找”和“小心但值得试试”，以及“给她空间”和“她会振作起来”，禁止再次仅因旧注释相同而合并。

后续Lint清理已按用户要求移除171个当前引擎不使用的旧版翻译块，替代上一阶段“保留orphan以兼容旧版”的处理方式。删除依据为实际引擎清单，不能仅凭文件名、译文重复或模糊相似度判断。

## 当前跨文件复查队列

- `Dad's old drill` / `old drill of Dad's`：`tool_drill.rpy` 已统一为“旧电钻”；`bar04.rpy`、`mel01.rpy`相关译文也已为“旧电钻”，8194复查确认，禁止把完整电钻写成“钻头”。
- `champ`：`ano15.rpy`、`ano16.rpy`、`mar02.rpy`、`mar_baby.rpy`、`mar_dark.rpy`、`pizza_boxes.rpy`、`ton_baby.rpy` 与 `tony.rpy` 已统一；当前已复核文件中无旧译残留。
- `babyface`：已处理的 `ano09.rpy`、`ano11.rpy`、`ano13.rpy` 统一为“小帅哥”；tina、tin01、tin02、tin_dusk、tin_vault、tin_baby当前称呼命中也均为“小帅哥”，8194复查确认。非称呼用法按具体指代自然翻译，不机械使用“娃娃脸”。
- `protégé`：`ano11.rpy` 已统一为“徒弟”；`tin_vault.rpy`现有1处也为“徒弟”，8194源译对照确认，无旧译待替换。
- `cannoli`：`ano10.rpy`、`mar_cook.rpy`、`mar_baby.rpy`、`mar_dark.rpy` 已统一为“意式奶油甜馅卷”；`Holy cannoli` 属感叹语，不机械替换。
- `little bunny`：`deb18.rpy`现有3处均为“小兔子”，8194复查确认，核心译法保持“小兔子”。
- `godfather`：`ano16.rpy` 与 `mar_baby.rpy` 已统一为“教父”，并保留与 Tony 黑帮背景相关的《教父》笑点。
- `bowl cut`：Josie 对 Anon 的固定挖苦称呼统一为“锅盖头”，截断形式译为“锅盖——”；`jos01.rpy`、`jos_trade.rpy`、`josie.rpy` 与 `deb13.rpy` 的当前命中均已按完整场景复核。
- `perv/pervert`：Jenny 对 Anon 的固定辱称核心译为“变态”；`jen01.rpy`、`jen04.rpy` 至 `jen08.rpy` 已随完整剧情统一，后续文件继续按关系阶段复核整句语气。
- `Wanna fool around? / You wanna fool around?`：核心性邀约译法为“亲热一下”；Jenny 线、`deb_sink.rpy` 与 `jud_stall.rpy` 已按完整场景统一，后续仍按关系阶段复核整句。
- `white boy`：Val/Camila 对 Anon 的种族化辱称统一译为“白人小子”；`jud02.rpy` 与 `viv02.rpy` 已完成复核。
- `sugar`（Melody）：核心译法定为“甜心”；`mel_office.rpy` 已统一，`mel01-06.rpy`与`melody.rpy`现有sugar命中也均为“甜心”，8194复查确认。
- `finale`（Melody线）：核心使用“压轴”；`mel03.rpy`现译已为“压轴环节”，8194复查确认。
- `pom-poms`：核心译法定为“啦啦球”；`roxxy.rpy` 已修复，`viv04.rpy`现有10处均为“啦啦球”；资源prop/step剩余语境仍须独立核对，不沿用已过期的viv04待办。
- 上述条目只登记，不在未通读完整文件前批量替换；进入对应文件时结合关系阶段完成统一。

## 维护命令

```powershell
# 检查全部已登记条目，只显示不一致项
python -X utf8 tools/audit_recurring_terms.py

# 查看某个条目的全部英文—中文对应
python -X utf8 tools/audit_recurring_terms.py --term vehicle_blue_falcon --show-all

# 临时搜索刚发现的重复短语
python -X utf8 tools/audit_recurring_terms.py --query "Blue Falcon"

# 每批必须运行：只检查本批修改过的 Ren'Py 文件，并在不一致时返回失败
python -X utf8 tools/audit_recurring_terms.py --changed --fail-on-mismatch

# 句式基准回归
python -X utf8 tools/audit_sentence_consistency.py --check-approved translation_context/sentence_patterns.json

# 重新生成候选（只读翻译文件，输出放临时目录）
python -X utf8 tools/audit_sentence_consistency.py --output .codex_tmp/sentence_consistency.json
```

## 相关文件

- 术语、称谓与地名正式映射：[terminology.md](terminology.md)
- 英文残留与语言例外：[english_residuals.md](english_residuals.md)
- 角色语气档案：[characters.md](characters.md)
- 句式基准（机器）：`sentence_patterns.json`
- 术语规则（机器）：`recurring_terms.json`

更新日志语境例外：`finale quest`表示支线的最终/收尾任务，不属于Melody演出语境，不要求套用“压轴”；该词组已登记为`melody_finale`的源文例外，演出中的finale规则不变。
