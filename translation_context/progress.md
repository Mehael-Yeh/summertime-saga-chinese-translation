# 翻译精修进度

当前完美存档Mod交付范围：按用户2026-10-07最终授权提交当前项目变更，连续卡口及线路终点验证不再作为本次提交条件。现有原生验证、工具测试与未解析诊断按实际范围保留；取消验证要求不改写历史结果或将未验证项记为通过。

顺序卡口工具保留作可选诊断：按原生依赖推进、保留累计副作用，后续条件替换已完成卡口的冲突条件，并比较最终原生事实与生成档。全链原生适配尚未完成，已按用户最新要求移出本次提交条件；旧局部测试仍不自动成为支线走通证据。

本次范围调整已同步工具说明、style_guide及新生成报告的gate_only元数据；历史原生报告不改写。来源解析与响应对照14项针对性测试通过，上下文格式检查0差异，git diff --check通过。本批未新增原生卡口执行覆盖，也未提交／推送。

最近整理：2026-12-08
用途与维护方式见[index.md](index.md)。

## 进度摘要

| 日期 | 范围 | 结果 |
| --- | --- | --- |
| 2026-12-08 | 8648热修复 | 迁移Kassy线36个对白节点，补译游戏内热修复日志。 |
| 2026-12-03 | 8642全文复核 | 核读74个变更文件；2844项增量均与原节点及英文匹配。未逐场游玩。 |
| 2026-12-02 | 8642译文迁移 | 补齐2844项非空原文；编译与静态检查通过，未逐场游玩。 |
| 2026-10-07 | 完美存档电视91台记住账号 | 原生Television／PPV频道授权hdd遗漏已补入，沿用原生自动登录；8194新生成／读档后真实开机、切台、退出／重新打开均无需输入账号密码；55项针对性测试通过，原生会话ram清除保留。测试准备下午客厅，不代表完整进屋或节目播放，旧档须重建 |
| 2026-10-07 | 完美存档同类后果复检 | 从注册回调筛出82项候选，核对15处普通道具标签／字段删除来源；确认原先投影会保留校园淋浴间中途noop=True，本轮通用删除处理已清除；新生成读档核对五道具标签及五字段删除通过，汽车／电视临时标签正常移除。未新增生产代码，不扩展为全剧情、每日重置或全部交互验收 |
| 2026-10-07 | Ross挂画与办公室道具完成状态修复 | 补普通道具标签及noop／lock原生删除后果，挂画egypt及四道具实际点击进入查看场景通过；54项针对性测试通过，Tony、周日两时段、椅子／床下回归通过；空办公室直接准备，不代表完整进屋或Ross支线播放，旧档须重建 |
| 2026-10-07 | Smith校长办公室初始状态对照（结论已更正） | 原始初始化及旧构造档均noop=True；此对照遗漏ano01.annie删除禁用字段，不能证明完成世界的正常限制。此前正常限制判断撤回，由Ross挂画与办公室道具完成状态修复记录取代；历史原始报告保留 |
| 2026-10-07 | 完美存档周日302与首次交互历史修复 | 图鉴区分中午／下午，分别补入couch.noon／couch.dusk并通过实际入口至noon2／dusk2后续菜单；处理26个原生独立一次性程序、补椅子used且保留挡门行为，床下定向实际按钮通过；50项针对性测试通过，Tony双分支复测通过；旧生成档须重建，未认证全部剧情或床下进屋流程 |
| 2026-10-07 | 完美存档Tony菜单历史记忆修复 | 补入原生菜单选择交集的ogle／poly／trio写入及局部集合展开；8194新生成quick-6实际读取、双选项和两分支至后续菜单通过，16项投影测试通过；未播放完整场景或复走白天预约，旧构造档须重新生成 |
| 2026-10-07 | 旧版更新日志性能兼容验证 | 同一优化代码在7944／7722原生引擎验证；首次中文文字渲染0.462→0.091秒／0.439→0.073秒，354／331条及22／21标题完整滚动、中英切换和旧版入口通过；各12条旧原文英文后备登记待译；未重发旧发行包 |
| 2026-10-07 | 更新日志打开卡顿 | 改为按版本段和视野逐步排版、语言／内容缓存；8194首次中文文字渲染约0.560秒→0.076秒；370条／24标题、中英切换及最终底部验证通过，372组译文不变；5项针对性测试通过 |
| 2026-10-07 | 完美存档继承最近存档主角姓名 | 普通／自动／快速存档按时间选取，旧档及中文姓名兼容，无可用姓名回退Anon；7722／7944／8194原生生成载荷、元数据及当前姓名／随机状态保护验证通过；仅姓名功能回归 |
| 2026-10-07 | 用户确认交付当前项目变更 | 取消连续卡口及线路终点提交条件；交付完美存档Mod、翻译／字体修复、验证工具与上下文记录；已验证范围及未解析诊断分别保留 |
| 2026-10-07 | 生成档原生字段局部对照 | 三版新进程读档均为第1天主角房间；8194已有独立局部记录44项中43项符合规则，1项菜园日期戳差异保留并核对日期条件；缺少全链参照，未全量验收／提交 |
| 2026-10-07 | 当前状态求解与顺序卡口核心 | 修复数值阈值及旧世界见证复用，三版阈值两个原生分支复核通过；顺序保留／冲突替换／差异定位工具测试通过，全量277项；全链原生适配及生成档对照尚未完成，未提交／推送 |
| 2026-10-07 | 验收范围改为仅卡口 | 按用户要求取消线路终点验收；保留完整前置、隔离原生任务、分支及状态变化核对，全部卡口尚未通过，未提交／推送 |
| 2026-10-07 | 源码卡口与原生脚本参数验证 | 三版直接解析347／363／376个rpy／rpym，0解析失败；原生脚本、队列与嵌套状态对照，265项回归通过；全卡口仍未验收，未提交／推送 |
| 2026-10-07 | 场景一次性入口与实际分支验证 | 修复原生clear入口退役，三版生成／读取及实际导航通过；新增实际执行分支记录与来源对照，扩展交互扫描继续进行，全部卡口仍未验收，未提交／推送 |
| 2026-10-07 | 卡口前置链与原生资格判断 | 修复Partial、事件通配参数和控制流前置链；118项测试通过，三版原生条件复核完成；全部卡口响应仍未验收 |
| 2026-10-06 | 字体支持脚本结构误分类 | 保留init字体助手，修正运行时／对白分类；12项审计回归、变更及全量347文件校验通过 |
| 2026-10-06 | Notes驱动的原生任务依赖调度 | 移除名称启发及往返预算，按真实前置状态变化重试；实际推进多条线路，75项测试及分段证据核验通过，全线路仍未验收 |
| 2026-10-06 | 原生线路执行与三版实际借阅回归 | 三版生成／重启读取及书架加篮／Jane借阅通过；隔离执行支持临时简单模式、原生快进和有效检查点；全线路终点仍未验证，未提交／推送 |
| 2026-10-06 | 借书证已持有仍被拦截 | 原生资格奖励与clear终点识别补齐，三版确认办证观察者已注销；40项算法及compile／Lint完成，未场景游玩，旧档须重生成 |
| 2026-10-06 | Jenny电脑连接前置遗漏 | 通用设备标签与认证绑定解析补齐；三版构造数据及compile／Lint检查完成，未进行场景游玩，旧档须重生成 |
| 2026-10-06 | 全物品库存及真实获取生命周期 | 三版211／212／212件可携带物品入包；收集／加篮撤下唯一物品，真实免费结账、取消／弃篮退库存及保存读取通过；旧构造档须重生成 |
| 2026-10-06 | 全注册编号流程及原生菜单前置复检 | 补入无done清单的一次性流程和每日重置；三版13条编号流程、整周菜单事件条件检查，未分类及动态上下文仍待审 |
| 2026-10-06 | 移除单事件补丁，改用原生完成模型 | 三版同一代码生成／重启读档、Jenny房间、初次见面条件和本版生育终点通过；未分类字段及互斥动态分支保留待审，不称全支线通关 |
| 2026-10-06 | 完成副作用检查与重复购买免扣款 | 已拥有物品正常加篮、结账但不扣款；混合篮仅收新物品费用；三版原生购买对话及取消／离店事务回归通过；完成副作用检查不等于全剧情通关 |
| 2026-10-06 | Maria产后关系与重复互动遗漏 | 补齐已生育一子／恢复状态及后厨重复入口，夜间预约改为就绪；三版原生生成、新进程菜单条件和时钟后派发通过；7944／8194另测储藏室，旧档须重新生成 |
| 2026-10-06 | 背包预拥有与场景陈列并存 | 按用户最终选择保留原生道具图层及点击入口，不复制对象；三版原生图层对照、重复获取、读档和场景进入验证；旧档需重新生成 |
| 2026-10-06 | 唯一道具归属与重复获取复核 | 按用户澄清恢复唯一商品入包；三版原生重复领取与结账转移检查，背包202／203／203件；不复制对象，不代表所有购买对白或剧情分支验收 |
| 2026-10-06 | 构造档空白场景、子场景拦截和未来提示 | 补齐原生日程／场所状态，保留商店库存，登记未来终点并停用地点初访介绍；7722／7944／8194原生子场景与时钟推进验证，旧档须重新生成；未提交／推送 |
| 2026-10-06 | 一次性角色误入联系人导致资料页崩溃 | 以原生资料字段及立绘筛选；7722／7944各16个、8194为22个有效联系人；逐个中英资料页、旧档无效联系人和资料页回退修复通过，未提交／推送 |
| 2026-10-06 | 构造存档遗漏联系人、地点和背包修复 | 补齐原生独立状态；7722／7944／8194为21／28／28联系人、33个剧情地点、202／203／203库存；三版原生重启界面、读写和导航通过；旧档需重新生成，未提交／推送 |
| 2026-10-06 | 7722兼容及无版本绑定的自动生成 | 同一Mod在7722／7944／8194原生生成、房间读档、275／306／321图鉴、另存与重启导航通过；终点改由本版原生描述识别，标题双语；未提交／推送 |
| 2026-10-06 | 完美存档改为当前版本运行时生成 | 移除预制存档；7944／8194原生生成、房间读档、306／321图鉴、另存与重启导航通过；点击仅生成且保持当前游戏，quick-1至5不变；未提交／推送 |
| 2026-10-06 | 完美存档取消版本限制及双版本原生测试 | 移除版本号拦截，保留完整性与接口检查；8194生成／读取／另存和新进程导航通过，7944可写入但读取缺少jos_shop_ready节点失败；未知版本不继承通过，未提交／推送 |
| 2026-10-06 | 完美存档Mod（构造状态） | 用户接受直接构造方案；8194读取页五角星固定覆盖quick-6，读档到房间、321图鉴导入、双语与隔离原生读写通过；不代表全部对白实际执行，未提交／推送 |
| 2026-10-06 | 8194Josie第三至第五阶段 | 全文件966条英中核对及中文连读，修改56条（26/24/6）；保留男朋友关系边界、搬家期限及不可达住处TODO；仅文本级，未提交或推送 |
| 2026-10-05 | 8194孕期、生产通知、产后及办公室双关 | 孕育文件386条全读（含前批76条复读、新审310条），办公室117条复核，共修改59条；仅文本级通过，hard措辞疑问收敛；睡眠Tina条件待运行时核实，未提交或推送 |
| 2026-10-05 | 8194怀孕通知电话局部精修 | 核对jos_baby_wait首次与redo重复通知，修正7条寒暄、否定答句及口语；其余孕期与生产分支仍待审，不判整文件通过，未提交或推送 |
| 2026-10-05 | 8194餐桌、办公室新增场景验收 | 整文件英中核对并中文复读232条，修正25条；餐桌文本级通过；办公室射精指代、答句及两种收尾已修复，hard双关措辞仍待润色，不判整文件文风通过；未做游戏内验收 |
| 2026-10-05 | 8194新增场景精修：jos_lounge、jos_shop | 整场英中核对并中文复读112条，修正29条；区分首次/重复入口、手机转场、展厅邀约及内射/拔出收尾；仅文本级通过，未进行游戏内镜头、小游戏或事件调度验收 |
| 2026-10-05 | 8194新增翻译的位置归位 | 涉及31个翻译文件；合并追加的字符串表，old/new按源码行号整理并统一置末；英中内容及对白动作参数保持一致 |
| 2026-10-04 | 8194第一批上下文与规范复核 | 重新核对Josie的抱怨、反讽及关系未确认时的打断，调整Yoshi的尴尬解释和Jiang的敷衍回应；统一弯引号、咳咳、吸溜和相关感叹词；本工作区累计修改60条译文，未增加全文件或游戏内验收结论 |
| 2026-10-04 | 8194新增文本精修第一批：jiang、nyu01、jos02—jos05 | 修改37条译文；修复欠款误译、否定答句、动作主体、关系定位、拆句与口语；仅本批改动计入审读记录，剩余新增文件仍待精修，未进行游戏内逐场验收 |
| 2026-10-04 | 7944→8194新增翻译、节点迁移、短信显示与语言切换 | 新增2493个对白节点；37256个有效译文节点的源码路径、行号与顺序核对通过；文档与机器台账同步，未逐场游玩验收 |
| 2026-09-12 | 剩余语义修复、Lint 清理、编译包验证、发包后静态检查、mister 语境、英文残留、地名与间距专项、非露骨前后对白专项、全库筛查 | 结构与术语审计通过；逐条记录见下方批次记录 |
| 2026-09-13 | 连续审读、任务／界面／道具／角色资料批次、日记验收、提取文本拆分与命名、输入代码兼容、目录规范化 | 固定清单 65 条收敛；日记 294 条文本级通过；目录与一次性清单归档完成 |

## 状态说明

- **8194后续顺序**：`jos02`—`jos05`已完成整场文本审读；下一步对照新增短信、角色资料与任务提示；最后复查分支衔接和游戏内显示。第一批未修改第三语言参数及本体TODO占位。
- **新增场景当前覆盖**：`jos_lounge.rpy`、`jos_shop.rpy`、`jos_table.rpy`、`jos_office.rpy`、`jos_baby.rpy`均完成整文件文本级场景审校；办公室hard双关措辞已收敛，孕育文件覆盖首次／重复通知、孕期菜单、生产通知、男女婴医院探访、护士／睡眠及产后返岗。睡眠Tina条件仍待运行时核实；上述场景均未游戏内验收；本次用户已授权验收后提交推送，授权不延伸至未来批次。
- **历史批次与当前版本**：下方旧批次的完成、待审和产物结论仅适用于当时范围；8194当前遗留疑问见下一节，不以旧版文本阅读替代新版运行时验收。
- **完美存档当前方案**：用户在讨论正常自动通关的限制后明确回复“可以接受”，授权直接构造完成状态；此前必须实际跑完对白并取得正常图鉴的要求已由本次方案替代。最新实现与验证见本文件末尾构造存档批次；先前未完成记录保留历史范围。
- **完成**：已通读完整文件，完成英文对照、纯中文复读、原文复核及格式校验。
- **规则修复**：仅修复可高置信确认的姓名、标签或变量问题，尚未对完整剧情逐条精修。
- **待处理**：尚未完成完整场景级精修。

## 当前遗留复查

8642尚待实机核对通灵板逐字动画、无线电交接和菜单宽度。日志改名及来源注释合并只涉及脚本定位，不增加游玩覆盖。下列8194专项记录仍按原版本解读，未取得新证据的项目不作结案。

### 遗留疑问的8194复查

本表为8194历史状态，复查日期2026-10-05。核对现有译文、角色档案、8194本体源码及已保存的专项引擎结果；没有新增人工审读覆盖或整场游玩结论。机器证据见extracted_language_review.json的context_review_8194。

| 遗留范围 | 本轮结论 | 后续所需证据 |
| --- | --- | --- |
| 角色表的Diane、Erik、Judith、Kevin、Tammy等“待补充” | 与已有场景档案和连续阅读记录矛盾，已回写实际范围；Eve已有初始语气，后续关系仍需补充 | 新场景逐线阅读，小游戏和外部任务出口实际验证 |
| 旧术语待统一：protégé、旧电钻、Melody的sugar/finale、Konty笑声、Tina的babyface、Debbie的小兔子及男生更衣室 | 当前译文已有统一结果，逐项源译对照后移除过期待办；不等于相关路线全验收 | 后续新增同词仍按语境和机器规则复查 |
| maria_lounge.becca、tina_lounge.becca、Nyu入口及Josie省略号 | 8194仍为本体TODO占位，无新剧情可补；继续保留开发标识 | 上游提供真实台词后重新提取，不能自行编写 |
| deb11两百美元与多两百美元 | 8194源15、21仍存在金额表述差异；保留原文两种说法 | 上游修订或明确剧情证据 |
| deb16求助句的说话人 | 8194源69仍标hym，邻近求救为lsd；原脚本疑点未解决 | 镜头/音效及上游说话人确认，不改程序标识 |
| mel05 Gluteous Maximum、tor03 crack/棒球双关 | 8194源541及637—642保留旧表达，无新增解释；现译保留，未自动结案 | 结合动作镜头复核双关呈现 |
| step源389典故、492 stopcocks、765口音联想及611 wait(f)拼接 | 当前译文仍保留上述表述和变量，版本迁移未提供完成这些疑问的证据 | 典故语境审读；wait实际输出和完整任务提示显示 |
| Yumi对Harold的sir | ano02、ano03现有警局上下级语境仍支持“长官”；档案明确适用范围 | 新警局剧情出现时再核对，不推广至其他人的sir |
| 电脑提示、应用名与密码输入 | 8194界面仍混用直接值和翻译查询；已纠正“补old/new即可显示”及历史别名验证的过度结论 | 认证类接口、实际中英显示、IME输入和成功/失败/读档 |
| 日记延迟写入、短信时间、jen16入口互斥与jen20写入时机 | 历史静态证据保留，8194专项短信显示测试没有证明调度时机 | 当前版本事件派发与重挂载、日期边界和互斥实际路径 |
| 园艺、血清、乐器等小游戏；道具点击、扣款、事件及共享镜头 | 连续阅读和静态路径已记录，尚无本次实际游玩证据可解除待审 | 对应小游戏结果、任务生命周期和资源镜头 |
| Pink package、卡牌名及Rump等图像语义 | 仍缺跨资源确认，不因字面映射通过判作定稿 | 对应商品/卡牌图片与实际说明共同核对 |
| 设置、联系人、更新日志 | 设置12次字符串查询、联系人18次语言切换、日志370条/24标题专项结果已存在；由“未验证”缩小为具体未验收范围 | 设置真实鼠标悬浮、完整手机导航；已有组件/日志截图不扩大为全界面验收 |
| 官方原包迁移 | 自动化11项测试和真实API只读来源查询通过；尚未执行大附件复制和线上删除 | 首次手动发包的真实上传、摘要确认与旧附件清理结果 |
| Josie产后睡眠人数条件 | 8194提取源码jos_baby.rpy:846引用Tina双胎状态；译文保留all/both范围、修复性别指代，未改逻辑，不认定为Josie双胎已验收 | 核对官方运行时条件及对应镜头人数，必要时向上游确认；不能仅改中文掩盖条件问题 |

所有旧批次中的“某段起继续”仅是当时阅读进度；是否已经读完须结合后续同文件批次及台账，不能据旧日志重复开待办。历史7944源码指纹不会被本次8194复查覆盖。

## 已完成文件

| 文件 | 剧情线/场景 | 主要角色 | 状态 | 主要修复 | 校验 |
|---|---|---|---|---|---|
| `tl/zh_hans/src/plot/mar01.rpy` | Maria线；Tony/Maria 生育后的披萨店成人场景与关系安抚 | Maria、Tony、Anon | 完成 | 通读完整场景并精修感谢、生育双关、顾客掩饰、性交与高潮、负罪感安抚；统一中文省略号、成人动作强度和 Maria 主动粗俗口吻；保留所有英文姓名与变量 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/mar02.rpy` | Maria线；Tony与Anon讨论 Maria 产后继续发生关系及再生育计划 | Tony、Anon、Maria（被提及） | 完成 | 通读完整场景并精修 Tony 的支持与施压、Anon 的犹豫和关系推进；统一 Tony 专属称呼 `champ` →“冠军”；保留性行为动作强度、粗俗语气和英文姓名 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/mar_baby.rpy` | Maria线；怀孕确认、单胎/双胎生产、医院探访、产后恢复与返回披萨店 | Maria、Tony、Anon、新生儿 | 完成 | 通读单胎与双胎全部分支；精修怀孕生产、教父关系、产后关怀和成人双关；修复“听醒”“娃娃脸”等误译；统一 `champ`、`cannoli`、单复数代词及英文姓名 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/mar_cook.rpy` | Maria线；Maria在厨房为Anon准备食物并推进亲密关系 | Maria、Anon | 完成 | 通读完整场景并精修 40 个翻译块；统一 cannoli 等意大利食物术语；修复厨房动作、暧昧双关、成人语气和 Maria 对 Anon 的称呼；保留英文姓名、变量与 Ren’Py 结构 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/maria.rpy` | Maria 线；公寓与披萨店的通用入口、出口、菜单及储藏室短互动 | Maria、Anon、Tony（被提及） | 完成 | 精修 58 个对话块和 4 个菜单文本；按关系阶段区分“小子”与“帅哥”，将后期 `lookin’ for trouble` 处理为性邀约式“找刺激”；修复菜单主题、工钱占位符外围中文及储藏室连续互动 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/maria_lounge.rpy` | Maria 线；公寓客厅夜间访问、无人应门及 Tony 休息日拦截 | Maria、Tony、Anon | 完成 | 精修 13 个翻译块；纠正整文件多处译文错位和截断，恢复夜间内心独白、敲门声、Maria 邀请进门、无人应门及让 Tony 休息的完整逻辑；按实际生效方式保留 TODO 块中的中文拦截文本 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/mar_dark.rpy` | Maria线；夜间造人、内射/拔出分支、骑乘、“恶魔三人行”及双重插入 | Maria、Tony、Anon | 完成 | 通读 369 组英文—中文对应；精修 Tony 的造人指导和粗俗起哄、Maria 后期主动口吻、Anon 的迟疑与参与；统一 `champ`、`capisce/capiche`、`Devil's Threeway`、`The Kidney Shifter`、`cannoli` 及成人动作强度 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/mar_couch.rpy` | Maria线；Tony熟睡、半醒或看球时，Maria与Anon在沙发上发生性行为，并以棒球双关贯穿多条场景 | Maria、Tony、Anon、Carmella | 完成 | 通读 640 个翻译块；精修射精、内射、上垒、满垒、界外球和“横着做披萨”等双关；统一 Tony 的 `champ`→“冠军”、The Falsettos→《假声》以及 Carmella 英文姓名；恢复露骨性行为和 Maria 主动语气，全文消除活动译文中的 ASCII 省略号和直角引号 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/mar_door.rpy` | Maria线；久未造访后的卧室性交、央求、拔出/内射与续战分支 | Maria、Anon、Tony（被提及） | 完成 | 精修后期关系中的主动邀约、央求与 Anon 掌控节奏；明确区分内射期待和拔出后的保密要求；统一连续拆句、女性高潮和动作义“肏” | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/mar_kitchen.rpy` | Maria线；披萨店后厨的试探、速战速决与食物式成人双关 | Maria、Anon | 完成 | 精修 38 个翻译块；保留 Maria 经营者的警觉和后期直接欲望；统一 `au jus`→“肉汁”、`Yes, ma’am.`→“是，老板娘”及未完成连续句 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/mar_pantry.rpy` | Maria线；储藏室工作压力、性邀约、内射/拔出与事后交接 | Maria、Anon、Tony（被提及） | 完成 | 精修 90 个翻译块；恢复“休息”双关、再次怀孕诉求和拔出分支差异；统一女性高潮、`Cum in me`、`Gimme another baby` 及连续拆句 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb01.rpy` | Debbie线开端；陌生索款威胁、父亲债务疑云及 Diane 园艺工作分支 | Debbie、Anon、Diane（被提及） | 完成 | 通读 77 个翻译块；理顺电话冲突、Debbie 强装镇定、Anon 主动分担和菜园分支；统一 `sweetie`→“亲爱的”、中文省略号、内心独白括号与父亲称谓 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb02.rpy` | Debbie线早期；父亲遗留报纸、填字游戏双关、意外亲吻与 Anon 首次性反应 | Debbie、Anon | 完成 | 通读 71 个翻译块和 4 个选项；恢复 `Dick` 的英文填字与性双关，修复捡笔动作、碰头安慰、勃起反应及错位内心独白；统一 `sweetie`、省略号、中文括号与英文填字答案 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb03.rpy` | Debbie线早期；承担家务、修剪草坪、地下室毛巾事故与首次明确身体吸引 | Debbie、Anon、Jenny | 完成 | 通读 219 个翻译块和 3 个选项；修复父亲责任承接、`my boy` 误译、洗衣动作、裸体/勃起场景、Debbie 的掩饰、蜘蛛借口及三分支连续性；统一全角括号和中文省略号 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb04.rpy` | Debbie线早期；浴室水管爆裂、家庭维修责任与 Jenny 湿衣试探 | Debbie、Jenny、Anon | 完成 | 通读 188 个翻译块并精修 154 处；理顺关总水阀、获取扳手、湿衣脱衣试探和四类维修见证分支；强化 Debbie 的经济压力与照顾者鼓励、Jenny 的尖刻挑衅及 Anon 承接父亲责任的成长 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb05.rpy` | Debbie线早期；家务分担、卧室送衣、腿部按摩与暧昧边界 | Debbie、Anon | 完成 | 通读完整场景并精修约 171 处；理顺家务承接、背痛与压力、乳液气味和私人物品分心、按摩中的身体吸引及 Debbie 及时叫停；统一 `sweetie`、中文省略号、全角括号，并保留早期关系阶段的含蓄强度 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb06.rpy` | Debbie线早期；按摩回忆、偷拿润肤露、使用内裤自慰被撞见及事后边界谈话 | Debbie、Anon | 完成 | 通读 126 个翻译块；理顺按摩记忆、气味诱发的性冲动、Debbie 撞见后的震惊与自我安慰，以及她理解自慰但明确禁止在卧室或使用内裤的边界；统一 `sweetie`、润肤露、自慰、内裤、中文省略号、中文双引号和全角括号 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb07.rpy` | Debbie线早期暧昧推进；夜间共看爱情片、意外触碰勃起及双方首次持续性幻想 | Debbie、Anon | 完成 | 通读 141 个翻译块；理顺选片争论、电影情色转折、脚部误触、Debbie 对尺寸的震惊与幻想、Anon 的尴尬掩饰及温柔告别；以“挺得住”保留 `solid` 的承受/勃起双关，并回扣“巴西 Bum Bum”产品名 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb08.rpy` | Debbie线；商场同行、Cupid试衣、首次接吻与事后回避 | Debbie、Anon、Kassy、Jenny（被提及） | 完成 | 通读 375 个翻译块和 6 个选项；精修购物邀请、童年照片笑点、女装店调侃、更衣室拉链、电影回调、首次接吻及双方不同的事后心理；修复反译、连续拆句、拉链方向和关系阶段，统一省略号、中文双引号与内心括号 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb09.rpy` | Debbie线；首次接吻后的性梦、Ursula乱入噩梦及关系认知变化 | Debbie、Anon、Ursula | 完成 | 通读 33 个翻译块；理顺 Debbie 安抚与性诱惑的连续拆句、Ursula 的学校羞耻威胁及 Anon 醒后的自我审视；修复称谓误译、机翻语序、ASCII 省略号和半角内心括号，保留梦境露骨强度 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb10.rpy` | Debbie线；Debbie自慰幻想、Anon与Jenny偷窥及Jenny借机要挟 | Debbie、Anon、Jenny | 完成 | 通读 88 个翻译块；精修门外误判、自慰幻想、Anon确认幻想对象、Jenny撞破偷窥及后续要挟；修复连续拆句、自慰俚语、女性高潮、双关笑话、中文引号、省略号和内心括号，区分幻想中的欲望与现实中的同意 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb11.rpy` | Debbie线；早餐性梦、小丑噩梦、梦遗惊醒及Jenny隔门挖苦 | Anon、Debbie、Jenny | 完成 | 通读 88 个翻译块；理顺Jenny炫耀新裙、Debbie桌下口交、人物变成小丑、阴茎变羊驼及咬伤惊醒的梦境递进；修复连续拆句、口交拟声、食物性双关、梦遗笑点、中文省略号和内心括号，保留梦境欲望与现实关系的区别 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb12.rpy` | Debbie线；借性焦虑请求指导、再次接吻、Jenny撞见及重新划定边界 | Debbie、Anon、Jenny | 完成 | 通读 128 个对话块和 3 个选项；理顺梦境话题转为性焦虑的试探、商场接吻回扣、“纯教学”自我辩护、大学接吻技巧、扁桃体炎掩饰及Jenny的尖刻揭穿；修复代词、连续拆句、中文省略号、双引号与内心括号，区分真实吸引、主动试探和现实边界 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb13.rpy` | Debbie线；汽车发动机损坏、Josie 保修/付款分支、Jiang 上门修车及车内关系推进 | Debbie、Anon、Josie、Jiang | 完成 | 通读 486 个对话块和 4 个选项；理顺车辆损坏、八千美元维修费、延长保修与自费分支，精修 Josie 的电话性暗示和 `bowl cut` 固定挖苦、Jiang 的修车/性双关，以及 Debbie 与 Anon 从责任感安慰推进到独处接吻、触碰勃起但仍拒绝进一步性接触的边界变化；统一中文省略号、双引号、内心括号和车辆术语 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb14.rpy` | Debbie线；再次偷拿内裤自慰、Debbie撞见、观看自慰、射精及浴室私下自慰 | Debbie、Anon、Mia（被提及） | 完成 | 通读 193 个对话块和 5 个选项；区分接受、退让及同龄女生建议分支，保留 Debbie 的真实吸引与照顾者边界、Anon 的欲望和越界责任；统一中文省略号、内心括号、菜单标点及 Anon 对 Debbie 的 `ma’am`“夫人”称呼 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb15.rpy` | Debbie线；浴室偷窥、擅自闯入与隐私边界重申 | Debbie、Anon、Jenny（被提及） | 完成 | 通读 40 个对话块和 2 个选项；理顺 Anon 将此前亲密许可误判为更广泛同意、闯入浴室后被 Debbie 制止及双方事后自责的逻辑；保留 Debbie 对 Anon 的吸引与明确隐私边界，统一中文省略号、内心括号和连续拆句 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb16.rpy` | Debbie线；Jenny遗留色情片、房东房客剧情映照、共同自慰与事后关系确认 | Debbie、Anon、Jenny、色情片角色 | 完成 | 通读 281 个翻译块；理顺 Anon 被色情片挑起欲望、Debbie 撞见后允许继续、双方互相观看自慰与描述幻想、Debbie 高潮、Anon 射精及事后罪恶感安抚；统一 `landlady`“房东太太”、中文省略号、内心括号和 Anon 对 Debbie 的 `ma’am`“夫人”，保留“只此一次”的真实边界 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb17.rpy` | Debbie线；共同自慰后的夜间反思、潜入卧室触摸 Anon 及主动停止越界 | Debbie、Anon | 完成 | 通读 66 个翻译块；理顺 Debbie 从罪恶感、自我否认转向偷看、隔着内裤触摸、直接抚弄阴茎及性交幻想，保留她以“帮忙”为借口的自我合理化和最终主动离开的真实边界；统一中文省略号、内心括号、成人动作强度及睡梦语气 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb18.rpy` | Debbie线；俄罗斯打手入侵、Anon保护 Debbie、浴室照顾与首次主动手淫 | Debbie、Anon、Jenny、Dimitri、Igor、Yumi、Harold、Raz（被提及） | 完成 | 通读 178 个翻译块；理顺打手入侵、Anon受伤、报警掩护、Debbie自责及以照顾和奖励为由主动手淫的关系推进；保留 Dimitri 的性威胁、Igor 的迟钝笑点、Debbie 照顾者式色情口吻及“只能到手淫”为止的新边界；统一中文省略号、内心括号和姓名变量 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb19.rpy` | Debbie线；失眠夜谈、丧亲孤独、主动同床与首次性交 | Debbie、Anon、Jenny（被提及）、Diane（被提及） | 完成 | 通读 304 个翻译块；理顺助眠药、亡夫留下的空床、Anon 不愿趁脆弱推进关系及 Debbie 主动邀请同床的情感基础；完整精修亲吻、身体爱抚、口交、摩擦、首次插入性交、互相表白、拔出/内射及多阶段停止分支，保留每个分支的真实同意边界和次日谨慎重复约定；统一中文省略号、内心括号、女性高潮表达及 `ma’am`“夫人” | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb20.rpy` | Debbie线；厨房偷听、向 Diane 复盘关系升级及道德顾虑疏导 | Debbie、Diane、Anon | 完成 | 通读 154 个翻译块；理顺从献殷勤、自慰被撞见、摆姿势帮助射精、共同洗澡到手淫的完整复盘；区分 Debbie 的羞耻、受用与年龄/照顾者负罪感，强化 Diane 开放直白的闺蜜调侃，并保留 Anon 偷听后选择给 Debbie 时间消化的边界 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb21.rpy` | Debbie线；Jenny母女冲突、陪看烘焙节目、沙发亲密升级及乳交被撞见 | Debbie、Anon、Jenny | 完成 | 通读 305 个翻译块；理顺 Debbie 因 Jenny 冷落而受伤、Anon 安慰和表白、舔舐与高潮后主动止步、继续依偎、乳交及 Jenny 撞见后的冲突；修复损坏文本、英文姓名音译、连续拆句和成人动作表达，并保持 Debbie 的照顾者语气、真实欲望与越界负罪感并存 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb22.rpy` | Debbie线；深夜进入Anon房间、欲望自辩、主动口交及梦魇分支 | Debbie、Anon、Diane（被提及）、Jenny（被提及）、Ursula（梦境） | 完成 | 通读 121 个对话块和 2 个菜单选项；理顺 Debbie 从房东/照顾者负罪感到接受自身欲望、主动触摸与口交、Anon 醒来后的惊慌逃离，以及追赶/回床分支和 Ursula 梦魇；统一内心括号、省略号、连续拆句与重复台词，并保留 Debbie 成熟照顾口吻和真实成人欲望 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb23.rpy` | Debbie线；深夜口交后的回避、渡鸦山私谈和解及Cupid泳衣试穿 | Debbie、Anon、Kassy | 完成 | 通读完整场景；理顺 Debbie 因趁 Anon 熟睡口交而自责回避、双方在渡鸦山区分熟睡时无法回应与醒来后的真实愿望、和解后再次主动口交，以及Cupid蓝色／紫色／白色泳衣试穿和试衣间“搭扣卡住了”的掩饰；保留 Debbie 的身体不自信、房东身份顾虑与真实欲望 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb24.rpy` | Debbie线；泳池裸泳、Diane推动Debbie正视欲望、浴袍搜索及拒绝同床 | Debbie、Diane、Anon、Jenny（浴室分支） | 完成 | 通读 342 个翻译块；修复 Anon 未来家庭归属的指代错译，理顺跨块连续句；精修手淫、口交、乳交、隔衣磨蹭、舔阴／舔肛及泳池挑逗；统一女性复数、中文括号、省略号和浴袍搜索分支口吻 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb25.rpy` | Debbie线；泳池挑逗后的欲望失控、夜间游荡、首次主动性交及次日退缩 | Debbie、Anon、Jenny（被提及）、Diane（被提及）、色情片角色 | 完成 | 通读 428 个翻译块；精修 Debbie 在家中转移注意力却不断联想到 Anon 的连续场景、主动口交与首次明确要求插入、性交和高潮、内射／拔出分支、事后爱意及次日因年龄差和房东责任退缩；修复眼镜蛇和 `gotten into` 双关、连续拆句、女性高潮、复述引号及成人表达强度 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/deb26.rpy` | Debbie线；Diane出谋划策、Cupid礼服、Ara Ara正式约会与关系公开 | Debbie、Anon、Diane、Jenny、Hana、Titomi | 完成 | 通读853个翻译块；理顺Diane劝Anon坚定沟通、送礼服、正式约会、未来承诺、女体盛与普通点餐分支、回家性交及次日公开亲密；统一`Charge`结账语义、`succulent`误读笑点、Diane的`stud`称呼、Anon对Debbie的`ma’am`“夫人”；地名现按专项规则统一为丘比特、啊啦啊啦；英文姓名保留 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA构建通过 |
| `tl/zh_hans/src/plot/deb27.rpy` | Debbie线；傍晚泳池调情、裸体跳水、被发现风险与泳池性交 | Debbie、Anon、Jenny（被提及）、邻居（被提及） | 完成 | 通读133个翻译块；精修泳池邀约、忍者神龟笑点、裸体跳水、性交、被邻居或Jenny发现的刺激、高潮失控及事后含糊告别；理顺三组连续拆句，统一`Cowabunga`复述、`sweetie`“亲爱的”、中文括号、省略号和双引号 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA构建通过（327个文件） |
| `tl/zh_hans/src/plot/deb_baby.rpy` | Debbie生育支线；怀孕确认、Jenny知情、孕期日常、生产、医院恢复、母婴回家与产后照顾 | Debbie、Anon、Jenny、Diane、Micoe、新生儿 | 完成 | 通读758个翻译块及16个菜单项；精修怀孕阶段关系变化、Frank冷冻精子圆谎、单胎/双胎分支、父亲身份掩饰、医院和产后代词、房客身份错位笑点、托儿所及乳头刺激双关；清除“娃娃脸”等误译 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA构建通过（327个文件） |
| `tl/zh_hans/src/plot/deb_island.rpy` | Debbie支线；厨房中岛台调情、Jenny撞见风险、舔阴与台面性交、体外射精/内射分支 | Debbie、Anon、Jenny、Jane（被提及） | 完成 | 通读153个翻译块及2个菜单项；精修关系后期的主动调情、房东身份玩笑、舔阴和台面性交；理顺Jenny在家/外出、连续拆句、女性高潮及体外射精/内射差异；统一`landlady`“房东太太”、中文省略号和成人动作强度 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA构建通过（327个文件） |
| `tl/zh_hans/src/plot/deb_kitchen.rpy` | Debbie支线；早餐厨房调情、Jenny在旁/洗澡/不在分支、从背后性交及内射/体外射精 | Debbie、Anon、Jenny | 完成 | 通读205个翻译块及1个菜单项；精修“香肠肉饼”“拍松肉”“更能填饱我”等连续食物/性双关，理顺Jenny发现风险、女性高潮与潮喷、射精主语、腿软连续句、房东身份调情和事后清理；统一中文省略号、括号与成人动作强度 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA构建通过（327个文件） |
| `tl/zh_hans/src/plot/deb_laundry.rpy` | Debbie支线；洗衣房调情、洗衣量/射精量双关、烘干机乳交、骑乘性交及内射/体外射精 | Debbie、Anon、Jenny（被提及） | 完成 | 通读332个翻译块及2个菜单项；精修`load`与`spin cycle`双关、连续拆句、`boobs`/`breasts`/`tits`用词层级、房东身份调情、女性高潮与射精主语，并理顺事后家务及晚餐过渡 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA构建通过（327个文件） |
| `tl/zh_hans/src/plot/deb_lobby.rpy` | Debbie支线；客厅中的亲密互动、Jenny回家风险及成人关系推进 | Debbie、Anon、Jenny（被提及） | 完成 | 通读完整场景；精修房东太太身份调情、亲吻、性交及内射/体外射精分支；统一 `landlady`→“房东太太”、`sweetie`→“亲爱的”、中文省略号和成人动作强度 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA构建通过 |
| `tl/zh_hans/src/plot/deb_mall.rpy` | Debbie支线；商场购物、车内亲密互动与怀孕后日常 | Debbie、Anon、Jenny（被提及） | 完成 | 通读完整场景；精修购物闲聊、车内接吻、Raven Hill 骑乘与口交分支、一起高潮、体外/内射和怀孕后日常；统一 `sweetie`、中文省略号、弯引号、人物语气及成人动作强度 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA构建通过 |
| `tl/zh_hans/src/plot/deb_pants.rpy` | Debbie支线；Debbie发现Anon自慰、留下观看并主动调情，随后进入射精与事后清理分支 | Debbie、Anon | 完成 | 通读完整场景；精修偷窥/自慰发现、Debbie主动观看与鼓励、射精到身上、事后安抚及“憋得太久”的支线双关；统一`sweetie`“亲爱的”、中文省略号、喘息表达、英文姓名和成人动作强度 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA构建通过 |
| `tl/zh_hans/src/plot/deb_pool.rpy` | Debbie支线；泳池边泳装调情、户外性交及邻居撞见风险 | Debbie、Anon、Tammy、Erik、Harold、Helen（被提及） | 完成 | 通读完整场景；精修泳装赞美、泳池边主动调情、邻居与熟人可能撞见的紧张感、性交节奏及 Debbie 的高潮前连续拆句；统一 `sweetie`“亲爱的”、中文省略号、全角括号、英文姓名和成人动作强度 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA构建通过 |
| `tl/zh_hans/src/plot/deb_shower.rpy` | Debbie支线；浴室偷窥、淋浴性交、口交与边界重申 | Debbie、Anon、Jenny（被提及） | 完成 | 通读完整场景；精修浴室雾气、偷窥与关系阶段变化；理顺肛门相关双关、口交射精、互相清洗、抚摸/手淫和停止分支；统一 `ma’am`→“夫人”、`landlady`→“房东太太”、`my boy`→“我的好男孩”、中文省略号及女性高潮表达 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA构建通过 |
| `tl/zh_hans/src/plot/deb_sink.rpy` | Debbie支线；浴室洗澡/自慰、舔阴、洗手台性交与房东房客双关 | Debbie、Anon、Jenny（被提及） | 完成 | 通读完整场景；精修浴室调情、舔阴、女性高潮、洗手台性交、内射/暂缓分支及事后房东房客双关；统一 `ma’am`→“夫人”、`sweetie`→“亲爱的”、`landlady`→“房东太太”、中文省略号和成人表达强度 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA构建通过 |
| `tl/zh_hans/src/plot/deb_sleep.rpy` | Debbie支线；Debbie与Anon同床过夜、早晨亲吻及避开Jenny的离开互动 | Debbie、Anon、Jenny（被提及） | 完成 | 通读完整场景；精修同床邀约、拥抱安抚、早晨调情、`good boy`与`ma’am`称呼、避开Jenny的紧张感；修复中文省略号、变量与菜单选项表达 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA构建通过 |
| `tl/zh_hans/src/plot/deb_utility.rpy` | Debbie线；地下室/公用设施区域短交互；Anon与Debbie的日常碰面及暧昧关系延续 | Debbie、Anon | 完成 | 通读完整短场景；修复地下室方向、日常询问、突然撞见和安慰语气；统一 `sweetie`→“亲爱的”、中文省略号与自然口语，保留英文姓名、变量和 Ren’Py 结构 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA构建通过 |
| `tl/zh_hans/src/plot/deb_visit.rpy` | Debbie线；夜间唤醒、多轮性交、怀孕后性欲与拒绝继续分支 | Debbie、Anon | 完成 | 通读完整场景；理顺 Debbie 的羞愧、内疚、主动欲望和怀孕后激素影响；修复连续拆句、女性高潮表达、内射与拔出分支及 `sweetie`、`ma’am`、`landlady` 称谓；活动译文统一使用中文省略号和中文双引号 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/+prologue.rpy` | 序章；父亲葬礼、死亡疑点、债务与开学背景 | Anon、Debbie（叙述中） | 完成 | 重写机翻腔；理顺死亡调查、收留和债务背景；统一叙述语气 | `validate_translations.py --changed` 通过 |
| `tl/zh_hans/src/plot/+tutor.rpy` | 系统教程；HUD、地图、物品栏、手机、时间推进 | tutor、Anon（变量） | 完成 | 统一系统术语；修复 `extend` 连续拆句；改善教程说明的自然度 | `validate_translations.py --changed` 通过 |
| `tl/zh_hans/src/plot/ano01.rpy` | 主线；复学第一天及学校角色集中引入 | Anon、Jenny、Debbie、Erik、Tammy、Mia、Roxxy、Ursula、Kevin、Annie、Judith、Bridget、Rhonda、Viv、Eve | 完成 | 精修 609 个翻译块和 3 组菜单文本；修复答非所问、连续拆句、角色口吻、色情游戏双关、ASCII 省略号和菜单术语不一致 | `validate_translations.py --changed`、`git diff --check`、RPA 构建/校验通过 |
| `tl/zh_hans/src/plot/ano02.rpy` | 主线；警方通报父亲死亡调查、资金失踪与威胁电话 | Anon、Debbie、Harold、Yumi、Frank、Liu Wang | 完成 | 精修 121 个翻译块；修复调查逻辑、连续拆句、职业礼貌、代词指向、`overhear` 误译为“偷听”、金融术语及 `[saga.cast.liu] Wang` 姓名顺序 | `validate_translations.py --changed`、`git diff --check`、RPA 构建/校验通过 |
| `tl/zh_hans/src/plot/ano03.rpy` | 主线；家庭早餐、Dimitri 上门威胁、Yumi 做笔录与安全安排 | Anon、Debbie、Jenny、Dimitri、Yumi、Frank、Harold | 完成 | 通读 253 个翻译块并精修 189 个；修复苹果汁漏译、连续拆句、Dimitri 非母语威胁口吻、Yumi 警务称谓、APB/笔录术语及 Jenny 前期敌对语气 | `validate_translations.py --changed`、`git diff --check`、RPA 构建/校验通过 |
| `tl/zh_hans/src/plot/ano04.rpy` | 主线早期；Tammy 上门慰问、与 Debbie 谈离婚及照顾 Erik、鼓励 Debbie 与 Anon 沟通 | Tammy、Debbie、Anon、Erik（被提及） | 完成 | 通读 43 个翻译块并精修 39 个；修复丧亲慰问翻译腔、`friendly ear`/`come out of his shell` 直译、连续拆句、Tammy 母性化口吻及 Debbie 早期照顾者边界 | `validate_translations.py --changed`、`git diff --check`、RPA 构建/校验通过 |
| `tl/zh_hans/src/plot/ano05.rpy` | 主线；Dimitri 驾车监视、报警与警方留守、Anon 的家庭保护欲及开放探索引导 | Anon、Debbie、Jenny、Yumi、Dimitri（车内） | 完成 | 通读 115 个翻译块并精修 91 个；修复车辆动作误译、警方反讽、连续拆句、Jenny 露骨拒绝比喻、`That's my boy!` 关系误译及 ASCII 省略号 | `validate_translations.py --changed`、`git diff --check` 通过；RPA 已成功打包并验证 328 个文件 |
| `tl/zh_hans/src/plot/ano06.rpy` | 主线；Dimitri 与 Igor 街头围堵、Tony 解围、Debbie 抵押房屋支付追债款 | Anon、Dimitri、Igor、Tony、Debbie、Jenny | 完成 | 通读 329 个翻译块并精修 231 处译文；修复块内错配、非母语威胁口吻、成人搜身笑话、Tony 粗俗保护者语气、二十五万美元贷款和房屋抵押逻辑 | `validate_translations.py --changed`、`git diff --check` 通过；RPA 已成功打包并验证 328 个文件 |
| `tl/zh_hans/src/plot/ano07.rpy` | 主线；Tony披萨店送餐试送、正式入职及初见 Maria | Anon、Tony、Maria、Gino（被提及） | 完成 | 通读 249 个翻译块并精修 198 处译文；修复送货员短缺错译、自取订单和试送术语、分支衔接、Tony 江湖化雇主口吻、Maria 从警惕到工作指导的态度变化及粗俗比喻强度 | `validate_translations.py --changed`、`git diff --check`、结构映射专项检查通过；RPA 已成功打包并验证 328 个文件 |
| `tl/zh_hans/src/plot/ano08.rpy` | 主线占位；Tony 关系线的元叙事自嘲 | Anon、Tony（被提及） | 完成 | 通读 4 个翻译块并精修 3 处译文；修复 `face time` 误译、元叙事逻辑、全角内心独白括号和纯省略号 | `validate_translations.py --changed`、`git diff --check`、结构映射专项检查通过；RPA 已成功打包并验证 328 个文件 |
| `tl/zh_hans/src/plot/ano09.rpy` | Tony披萨店；Tina 初见、Luigi 遗属照顾承诺、送餐车辆购买/置换与命名 | Anon、Tony、Maria、Tina、Luigi（被提及） | 完成 | 通读并精修 385 个翻译块；统一 Tony/Maria 的意大利裔美国人口吻、雇佣称谓和车辆分支；固定 `champ`→“冠军”、`babyface`→“小帅哥”、`dollface`→“美人儿”及车辆专名；保留 Luigi 遗属承诺的真实关系 | `validate_translations.py --changed`、重复术语审计、`git diff --check`、结构/BOM/CRLF 专项检查通过；RPA 已成功打包并验证 328 个文件 |
| `tl/zh_hans/src/plot/ano10.rpy` | Tony披萨店；披萨教学、cannoli 奖励误导、黑帮往事与不育诊断 | Anon、Tony、Maria、Luigi（被提及） | 完成 | 通读 324 个英文—中文映射并精修 248 余处；统一手抛饼底、深盘披萨、披萨石和意式奶油甜馅卷；修复 `mustache ride` 成人双关、`protégé` 关系定位、连续拆句、Tony/Luigi 兄弟关系、意大利黑手党身份及 Tony 不育比喻到直白说明的情绪递进 | `validate_translations.py --changed` 验证 18 个修改文件；10 组重复术语审计零不一致；`git diff --check` 通过；RPA 成功打包并验证 328 个文件 |
| `tl/zh_hans/src/plot/ano11.rpy` | Tony披萨店；领养/精子捐赠争论、搬面粉、Dimitri/Igor 闯店及 Tony 调查 Raz | Anon、Tony、Maria、Tina、Dimitri、Igor、Eddie Four-Fingers（被提及） | 完成 | 通读 324 条对话映射和 2 条 strings，精修 259 条译文；修复生育状态误判、领养与捐精逻辑、俄式食品笑话、持枪冲突节奏、连续拆句及人物旧绰号；固定 `little bunny`、`The Plumber`、`Eddie Four-Fingers` | `validate_translations.py --changed`、重复术语审计、`git diff --check` 通过；BOM/LF/末尾换行保持 |
| `tl/zh_hans/src/plot/ano12.rpy` | Tony/Maria 关系线元叙事占位 | Anon、Tony、Maria（被提及） | 完成 | 通读 4 个对话块和 1 条 strings，精修 5 处；与 `ano08.rpy` 的平行元叙事统一，并将随机奖励显示统一为“好感度中幅提升” | `validate_translations.py --changed`、`git diff --check` 通过；BOM/CRLF/末尾换行保持 |
| `tl/zh_hans/src/plot/ano13.rpy` | Tony/Maria 领养面谈；特殊披萨送餐；Tina 成人关系推进；Becca 撞见；Eddie 调查与领养失败 | Anon、Tony、Maria、Tina、Becca、Missy、Eddie Four-Fingers（被提及） | 完成 | 通读约 540 个翻译块并精修 268 处；修复特殊披萨配料、海滨公寓、成人场景强度、母女冲突、连续拆句、Eddie 英文姓名、十年刑期与探监调查逻辑；固定“冠军/小帅哥/美人儿”；按审查意见补强“额外香肠”的阴茎双关、区分动作义“肏”与感叹义“操”，并改用中文弯引号 | `validate_translations.py --changed` 验证 21 个修改文件；18 组重复术语审计零不一致；`git diff --check` 通过；BOM/LF/末尾换行保持；RPA 成功打包并验证 328 个文件 |
| `tl/zh_hans/src/plot/ano14.rpy` | Tony 探监离城；Maria 独守披萨店；第四面墙强制引导 | Anon、Tony、Maria | 完成 | 通读 79 个翻译块并精修 67 处；区分多日条件分支和送餐成败回应，统一 Tony/Maria 老派口吻，修复第三次强制引导的元叙事、海滨公寓302室、好感度提示及全部活动译文 ASCII 省略号 | `validate_translations.py --changed` 验证 22 个修改文件；19 组重复术语审计零不一致；`git diff --check` 通过；BOM/CRLF/末尾换行保持 |
| `tl/zh_hans/src/plot/ano15.rpy` | 俄国人走私窝点情报；自然受孕交易；Tony/Maria/Anon 成人关系分支 | Anon、Tony、Maria、Eddie Four-Fingers（被提及） | 完成 | 通读 754 个翻译块并精修 490 处；修复俄国人情报、自然受孕条件、Maria 婚姻忠诚冲突、成人关系阶段和食物/棒球/性行为双关；固定“冠军”“补水最重要”“卡皮科拉火腿”“锉刀”等术语，并恢复 `Obi-Wan` 英文专名 | `validate_translations.py --changed` 验证 23 个修改文件；22 组重复术语审计零不一致；`git diff --check` 通过；RPA 成功打包并验证 328 个文件 |
| `tl/zh_hans/src/plot/ano16.rpy` | Maria 怀孕确认；邀请 Anon 当教父；俄国人地址与版本结尾占位 | Anon、Tony、Maria | 完成 | 通读 52 个翻译块并精修 41 处；修复 `I'm ya guy` 反译、`champ` 称呼漂移、教父/黑帮双关、Tony/Maria 家人式关系、版本更新元叙事及活动译文 ASCII 省略号 | `validate_translations.py --changed` 验证 24 个修改文件；23 组重复术语审计零不一致；`git diff --check` 通过；RPA 成功打包并验证 328 个文件 |
| `tl/zh_hans/src/plot/anon_chair.rpy` | Anon 卧室；检查卡死的椅子脚轮 | Anon | 完成 | 通读 5 个翻译块并精修全部译文；理顺用力、发现脚轮卡死及“没锁就好办”的连续思路 | `validate_translations.py --changed`、`git diff --check`、BOM/CRLF/末尾换行保持检查通过 |
| `tl/zh_hans/src/plot/anon_pc.rpy` | Anon 卧室；电脑故障、零件线索、道具检查、修复与画质升级 | Anon、mono | 完成 | 通读 15 个翻译块并精修 14 处；保留空 `mono` 块、Consum-R 专名、成人用品语境和电脑修复/高分辨率/游戏 BUG 元叙事 | `validate_translations.py --changed`、25 组重复术语审计零不一致、RPA 构建/校验通过 |
| `tl/zh_hans/src/plot/anon_phone.rpy` | 手机 Wi-Fi 设置连续点击彩蛋 | Anon | 完成 | 通读 8 个翻译块并精修 6 处；将八条警告整理为“查看信号—制止点击—识破意图—解锁作弊菜单”的递进序列 | `validate_translations.py --changed`、`git diff --check`、RPA 构建/校验通过 |
| `tl/zh_hans/src/plot/apt_empty.rpy` | 公寓入口；深夜与未受邀访问拦截 | Anon | 完成 | 通读 4 个翻译块并精修 3 处；修复 ASCII 省略号和“不请自来”的翻译腔，保持尴尬递进 | 本批 10 个 Ren’Py 文件格式校验通过 |
| `tl/zh_hans/src/plot/bank_hall.rpy` | 银行后场员工区拦截 | Anon | 完成 | 通读并精修 2 个翻译块；将地点指代改为自然的“后面/员工区”，保留擅入后果 | 本批格式校验通过 |
| `tl/zh_hans/src/plot/bank_lobby.rpy` | 银行闭店、周末营业与禁止逗留提示 | Anon、more | 完成 | 通读 7 个翻译块并精修 5 处；降低 `Dang it` 过度粗俗译法，修复直角引号并理顺“办事后离开”的连续思路 | 本批格式校验通过 |
| `tl/zh_hans/src/plot/bank_vault.rpy` | 银行金库上锁提示 | Anon | 完成 | 通读并精修 2 个翻译块；保留先自嘲“明知故说”再确认上锁的笑点 | 本批格式校验通过 |
| `tl/zh_hans/src/plot/car_garage.rpy` | 车行维修区拦截 | Anon | 完成 | 通读并精修 2 个翻译块；修复“它们修车”的代词错误及 ASCII 省略号 | 本批格式校验通过 |
| `tl/zh_hans/src/plot/car_lounge.rpy` | 车行员工休息区拦截 | Anon | 完成 | 通读并精修 2 个翻译块；自然化 `employee only vibes`，原样保留 `{i}` 标签 | 本批格式校验通过 |
| `tl/zh_hans/src/plot/car_shop.rpy` | 车行闭店与即将闭店提示 | Anon | 完成 | 通读 3 个翻译块并精修全部译文；统一自然简短的闭店提示语气 | `git diff --check`、RPA 打包/校验 328 个文件通过 |
| `tl/zh_hans/src/plot/erik_bed.rpy` | Erik 卧室；检查床底并发现书 | Anon | 完成 | 通读并精修 2 个翻译块；将 `dust bunnies` 自然化为“灰尘团”，保持先检查再发现物品的连续节奏 | 本批 13 个 Ren’Py 文件格式校验通过 |
| `tl/zh_hans/src/plot/erik_drawer.rpy` | Erik 卧室；检查凌乱抽屉 | Anon | 完成 | 通读并精修 3 个翻译块；修正 `dresser` 的“梳妆台”误译，保留对污渍的惊讶和嫌弃但不补写来源 | 本批格式校验、`git diff --check` 通过 |
| `tl/zh_hans/src/plot/tech_gamepad.rpy` | Erik 卧室；旧游戏手柄与童年回忆 | Anon、Erik（变量） | 完成 | 通读并精修 2 个翻译块；修复缺失主语、ASCII 省略号和生硬回忆表述，保留两人如今已很少一起玩的惋惜 | RPA 成功打包并验证 328 个文件 |
| `tl/zh_hans/src/plot/debbie_attic.rpy` | Debbie 家阁楼；借凳子进入与旧物期待 | Anon、Debbie、Dad（叙述中） | 完成 | 通读 4 个翻译块并精修全部译文；自然化进入阁楼与寻找垫脚物的表达，保留明确亲属称谓“爸爸”，修复 ASCII 省略号 | 本批格式校验通过 |
| `tl/zh_hans/src/plot/debbie_bed1.rpy` | Debbie 卧室；进入限制、睡眠与潜入状态提示 | Anon、Debbie（变量） | 完成 | 通读 4 个翻译块并精修全部译文；简化重复主语，统一卧室隐私和保持安静的内心独白语气 | 本批格式校验通过 |
| `tl/zh_hans/src/plot/debbie_canvas.rpy` | Debbie 家旧画布；回忆其绘画爱好 | Anon、Debbie（变量） | 完成 | 通读并精修 1 个翻译块；将生硬的过去时表达改为自然回忆，确认 Debbie 以前很喜欢画农场动物 | 本批格式校验通过 |
| `tl/zh_hans/src/plot/debbie_drawer.rpy` | Debbie 卧室；抽屉与内裤抽屉隐私提示 | Anon、Debbie（变量） | 完成 | 通读 3 个翻译块并精修全部译文；明确 `panty drawer` 为“内裤抽屉”，保留对玩家/自己的共同警告与越界感，不额外扩写 | 本批格式校验通过 |
| `tl/zh_hans/src/plot/debbie_landing.rpy` | Debbie 家楼梯平台；浴室门缝偷看提示 | Anon | 完成 | 通读 4 个翻译块并精修 3 处；修复病句和 ASCII 省略号，理顺发现门缝、好奇与自我开脱的心理递进 | 本批格式校验通过 |
| `tl/zh_hans/src/plot/photo_debbie_diane.rpy` | Debbie/Diane 夏令营旧照片 | Anon、Debbie、Diane（变量） | 完成 | 通读并精修 2 个翻译块；修复女性复数代词误用和ASCII内心独白括号，保留两人年轻时共同参加夏令营的时间与情绪信息 | 本批格式校验通过 |
| `tl/zh_hans/src/plot/pie_stall.rpy` | 商场摊位；Pietro 涂油误会、腹肌自恋与厕所隔间逃跑 | Anon、Pietro、摊位员工 | 完成 | 完整通读28个活动翻译块并结合角色动作参数复原误会：Pietro误以为Anon来帮他涂油，Anon拒绝后又被误解为否定腹肌；统一`Adonis`为“阿多尼斯”、破折号、省略号和全角内心独白，保留自恋喜剧及Anon事后担心员工受牵连的收尾 | 英文原文注释diff通过（无UTF-8 BOM、111个裸LF、0个CRLF、文件末尾LF、28个活动翻译块、0组菜单映射） |
| `tl/zh_hans/src/plot/jen01.rpy` | Jenny线；浴室偷窥、被发现及前期敌对关系 | Jenny、Anon、Debbie（被提及） | 完成 | 通读完整场景并精修 31 个翻译块；将 `You! / Little! / PERVERT!!!` 作为被吹风机击打打断的连续辱骂处理，修复“娃娃脸”误译；保留偷窥事实、Jenny 的尖刻攻击性及 Anon 求情逻辑，统一中文省略号与标点 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过（327 个文件） |
| `tl/zh_hans/src/plot/jen02.rpy` | Jenny线；新衣争执、求职压力、搬家宣言及家庭责任对照 | Jenny、Debbie、Anon | 完成 | 通读完整场景并精修 58 个翻译块；Consum-R现统一为“购乐百货”，理顺 Jenny 的讽刺与负担感、Debbie 的经济压力和安抚、Anon 的挖苦与体谅；统一 `sweetie`“亲爱的”、`good boy`“好男孩”及连续拆句 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过（327 个文件） |
| `tl/zh_hans/src/plot/jen03.rpy` | Jenny线；早餐赌气、借款争执及赚钱计划铺垫 | Jenny、Debbie、Anon、Diane（被提及） | 完成 | 通读完整场景并精修 67 个翻译块；承接 `jen02.rpy` 的家庭争执，理顺 Jenny 拒绝早餐、借六十美元、含糊赚钱计划与学费压力；区分 Jenny 的讽刺、Anon 的反驳和 Debbie 的照顾者语气，统一 `sweetie`“亲爱的”、中文省略号及活动译文标点 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过（327 个文件） |
| `tl/zh_hans/src/plot/jen04.rpy` | Jenny线；夜间色情影片角色扮演、再次偷窥、吹风机反击与勒索 | Jenny、Anon、Debbie（被提及）、影片男声 | 完成 | 通读完整场景并精修 63 个翻译块；理顺 Anon 误以为 Jenny 带男人回家、发现她跟随影片进行角色扮演、暴露后再次挨打及按现金量分支交钱的因果；统一 Jenny 对 Anon 的 `perv/pervert` 为“变态”，将色情角色称谓 `Daddy` 译为“爸爸”并与真实亲属关系区分，保留成人内容强度及中文引号、省略号 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过（327 个文件） |
| `tl/zh_hans/src/plot/jen05.rpy` | Jenny线；Sluttygram 赚钱计划、首次合作拍摄性感照片与关系短暂缓和 | Jenny、Anon | 完成 | 通读 129 个翻译块和 7 项拍照选项；理顺粉丝焦虑、社交媒体建议、拒绝回 Consum-R、逐步增加暴露程度及拍完立即赶人的关系变化；保留Sluttygram英文专名；Consum-R现统一为“购乐百货”，统一 `perv`“变态”、本场 `wimp`“窝囊废”、连续拆句、拍摄评价和中文省略号 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过（327 个文件） |
| `tl/zh_hans/src/plot/jen06.rpy` | Jenny线；潜入卧室寻找照片、翻看日记、内裤误会及付费看图交易 | Jenny、Anon、Debbie（被提及） | 完成 | 通读 105 个翻译块和 2 项分支选项；理顺潜入卧室、日记与内裤被撞见、六十美元看图交易、还价/央求/拒绝分支及逐张照片评论；修复反译、内心独白括号、ASCII 省略号与连续讽刺，统一本场 `loser`“废柴”、`perv/pervert`“变态”并保留性欲和自慰表达强度 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/jen07.rpy` | Jenny线；Sluttygram 收入争执、两百美元看胸/摸胸交易及首次吸吮越界 | Jenny、Anon、Debbie | 完成 | 通读并精修 177 个翻译块；理顺早餐争执、免费色情内容竞争、强迫承认吸引力、付费看胸与摸胸流程，以及 Anon 越界吸吮乳头后 Jenny 有快感但仍叫停的关系推进；修复 `Poor thing`“娃娃脸”等错译，统一 `loser`“废柴”、内心独白括号、中文省略号和连续拆句 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`、RPA 构建通过 |
| `tl/zh_hans/src/plot/jen08.rpy` | Jenny线；情趣玩具差事、Pink退货争执与裸体奖励 | Jenny、Anon、Jane、Ivy | 完成 | 通读完整文件及普通/强势分支；精修电击阴蒂棒代购、Pink店内退货争执、Jane与Ivy成人互动、付款/棒棒糖分支及Jenny裸体履约；统一 `loser`“废柴”、`perv`“变态”、产品名与女性高潮表达 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`通过 |
| `tl/zh_hans/src/plot/jen09.rpy` | Jenny线；虚构录音转写工作与收入来源质疑 | Jenny、Anon、Debbie | 完成 | 通读完整文件；精修Jenny向家里交钱、以录音转写掩饰收入、Debbie欣慰邀请早餐、Anon看穿谎言并担忧其为钱越界的对质；保持关系仍处于隐瞒与怀疑阶段 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`通过 |
| `tl/zh_hans/src/plot/jen10.rpy` | Jenny线；商场同行、Grace重逢及Pink情趣用品采购 | Jenny、Anon、Grace、Ivy、Eve/Odette（条件分支） | 完成 | 通读 388 个翻译块；精修索要两百美元与普通/强势同行分支、Grace高中同学重逢、工作与住家自卑、Eve/按摩油条件对话、UltraVibe 2000和大型肛塞采购；恢复 `Sugar Tats` 英文店名，统一 `loser`“废柴”、`perv`“变态”、Ivy的 `cutie`“小帅哥”及活动译文标点 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`通过 |
| `tl/zh_hans/src/plot/jen11.rpy` | Jenny线；日记揭密、成人直播真相与笔记本潜入计划 | Jenny、Anon | 完成 | 通读完整文件及重复调用块；精修日记调查、自慰直播真相、最喜欢玩具的密码线索、白天潜入险被抓及改为夜间行动的计划；修复新增变量并统一中文引号、省略号和内心独白 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`通过 |
| `tl/zh_hans/src/plot/jen12.rpy` | Jenny线；夜间潜入笔记本、CAMslut主页、远程访问及视频观看 | Jenny、Anon | 完成 | 通读完整文件；精修潜入时机、密码线索、被抓分支、Alt+F4失败笑点、远程访问重试及自慰/潮吹视频反应；统一 `CAMslut`、`Seddit` 英文专名、中文内心括号与引号，明确“真鸡巴”是Jenny面对观众提出的后续尺度 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`通过 |
| `tl/zh_hans/src/plot/jen13.rpy` | Jenny线；CAMslut新视频诱因、坏怪物礼物及直播性交计划 | Jenny、Anon、Jane（电话） | 完成 | 通读完整文件；精修主页调查、宣传视频推断、Pink取玩具、Jane电话、日记嫌疑掩饰、礼物反应及新视频回报；统一 `CAMslut` 英文专名和 `Bad Monster`“坏怪物”，修复英文残留、中文引号、省略号和内心独白 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`通过 |
| `tl/zh_hans/src/plot/jen14.rpy` | Jenny线；Cedric拒绝成人直播、裸体跑腿交易及手指高潮/潮吹 | Jenny、Anon、Debbie、Cedric | 完成 | 通读完整文件及重复调用块；精修早餐冲突、录音转写掩饰、Cedric传话、裸体与全身触摸交易、乳房刺激和手指高潮分支；修复两处严重错位译文、新增斜体标签、中文问号乱码及英文原文注释，统一 `loser`“废柴”、中文双引号和女性潮吹表达 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`通过 |
| `tl/zh_hans/src/plot/jen15.rpy` | Jenny线；直播被偷看、观众撮合Anon及三倍报价施压 | Jenny、Anon、CAMslut观众 | 完成 | 通读完整场景；精修肛塞与坏怪物直播话题、观众发现背景人物、Jenny拿巨型假阳具驱赶Anon、观众要求两人性交及三倍报价后的动摇与拒绝；修复三处会被Ren’Py误当插值的方括号文本，统一 `pervert`“变态”、`loser`“废柴”、中文省略号和全角内心括号 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`通过 |
| `tl/zh_hans/src/plot/jen16.rpy` | Jenny线；望远镜偷窥Mia、首次查看Anon阴茎及蒙面成人直播提议 | Jenny、Anon、Mia、Lily、Pink Cyclone | 完成 | 通读完整文件；精修偷窥Mia自慰、Jenny主动查看并触摸Anon阴茎、普通/强势谈判、成人直播边界、收益分成、面具任务及错过约定后的冲突；恢复 `Pink Cyclone` 英文专名，统一 `loser`“废柴”、成人直播、面具、中文省略号和全角内心括号 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`通过 |
| `tl/zh_hans/src/plot/jen17.rpy` | Jenny线；Cosmic Cumics摔角游戏活动、Pink Cyclone见面及直播面具取得 | Anon、Erik、Pink Cyclone、Lily、Karl、Justin、Jenny | 完成 | 通读完整文件及重复调用块；精修WPWF战绩争论、World of Orcette公会角色扮演、Justin表白被头锁、Pink Cyclone身份口误、签名海报与附赠面具流程，以及Jenny的直播预热安排；修复多处严重错位、空译文和新增变量/标签问题，保持英文姓名及非地点专名，店名按地名专项规则处理 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`通过 |
| `tl/zh_hans/src/plot/jen18.rpy` | Jenny线；首次蒙面成人直播、手淫射精及取消/重试分支 | Jenny、Anon、CAMslut观众 | 完成 | 通读完整文件；精修直播确认、镜头控制、打赏吊胃口、勃起失败与主动唤起、手淫和射精的提醒/未提醒分支、报酬结算、临时取消与暴怒重试；统一 `Sam9`、面具、成人直播、打赏和连续笑点“鸡巴替身”，明确男性射精及Jenny被射到身上的失控反应 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`通过 |
| `tl/zh_hans/src/plot/jen19.rpy` | Jenny线；射精事故后的和解、直播分成与下一场约定 | Jenny、Anon、Debbie | 完成 | 通读完整文件；精修早餐前道歉失败、床单与精液话题、Jenny从愤怒转向承认高收益、支付分成和默认继续合作，以及Debbie出现后的共同掩饰；统一中文省略号、全角内心括号和成人直播语境 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`通过 |
| `tl/zh_hans/src/plot/jen20.rpy` | Jenny线；客厅自慰被撞见、首次足交与舔脚挑逗 | Jenny、Anon、Debbie（睡眠中被提及） | 完成 | 通读完整文件；精修电视调查、Jenny观看足交影片自慰、被发现后的愤怒与主动转折、足交射精、事后洗脚及舔脚趾挑逗；统一 `loser`“废柴”、`perv`“变态”、男性射精表达、全角内心括号和中文省略号 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`通过 |
| `tl/zh_hans/src/plot/jen21.rpy` | Jenny线；手铐支配直播、舔屄高潮、首次口交及吞精分支 | Jenny、Anon、CAMslut观众 | 完成 | 完整对照英文原文精翻；修复直播邀请、手铐和“公主/小男宠”支配称谓、强制舔屄、Jenny高潮、观众高额打赏要求吹箫、射进喉咙后的意外/故意吞精分支及错过直播重试；清理英文标点残留和机翻拟声 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`通过 |
| `tl/zh_hans/src/plot/jen22.rpy` | Jenny线；直播结算、技巧承认与桃子双关 | Jenny、Anon、Debbie | 完成 | 完整对照英文原文精修；理顺直播分成争执、舔屄技巧的险些承认、后续舔屄/吹箫约定，以及Debbie出现后的“桃子、汁水、完事、满脸、头发”连续双关；修复女性高潮误写为射精，统一 `camshow`“成人直播”、`loser`“废柴”和中文标点 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`通过 |
| `tl/zh_hans/src/plot/jen23.rpy` | Jenny线；望远镜刺激、礼貌请求、坐脸与揉奶高潮分支 | Jenny、Anon、Tammy、Erik | 完成 | 完整通读全部条件分支并对照英文精修；理顺Tammy/Erik舔屄与裸体健身球望远镜场景、Jenny发现Anon与Tammy的性关系、非商业主动索取舔屄、Anon要求礼貌请求、主路线坐脸哼歌高潮，以及替代路线被子报复、揉奶请求和高潮；统一 `loser`“废柴”、`little whipping boy`“出气筒”，修复女性高潮措辞并保留《Kung Fu Fighting》含混歌词的重复一致性 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`通过 |
| `tl/zh_hans/src/plot/jen24.rpy` | Jenny线；啦啦队制服、首次直播性交与控制权反转 | Jenny、Anon、Debbie、CAMslut观众 | 完成 | 完整通读全部场景和强势／顺从分支并三轮对照精修；理顺早餐索取旧制服、Jenny迁怒Debbie与被迫道歉、阁楼取衣、啦啦队长身份、手铐“公主”支配玩法、首次直播性交、未挣脱路线的骑乘与差十秒高潮、挣脱路线的控制权反转，以及外射／内射和怀孕风险；统一啦啦队术语、`PING`“叮”、`CAMslut`平台名与小写`camslut`泛称 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`通过 |
| `tl/zh_hans/src/plot/jen25.rpy` | Jenny线；泳池偷窥者、临时男朋友与电影院线索 | Jenny、Anon、Debbie、Zana（尚未揭名） | 完成 | 完整通读文件并结合`jen26.rpy`后续揭示复核；修复晒黑／晒伤严重错译、树篱偷窥者动作、第三次出现、追赶失败及电影院宣传品线索；保留“男朋友”仅为吓退跟踪狂的临时冒认，同时体现首次直播性交后Anon借题调侃的暧昧张力；统一`loser`“废柴”、`boyfriend`“男朋友”、`stalker`“跟踪狂”和中文标点 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`通过 |
| `tl/zh_hans/src/plot/jen26.rpy` | Jenny线；电影院约会、Zana对质、公开影厅高潮与夜间主动性交 | Jenny、Anon、Debbie、Zana、电影院观众 | 完成 | 完整通读全部449个翻译块并多轮对照精修；理顺Zana跟踪与刑事骚扰、免费电影票、否认约会、童年卡通回忆、零食与片名、签名挥拳双关、公共影厅手部刺激、回家真诚感谢、半夜主动骑乘、留宿争执及怀孕状态内射分支；修复串行错译和问号占位，统一成人直播、虫形软糖、电影标题、女性高潮、男朋友误认和中文标点 | `validate_translations.py --changed`验证16个修改文件；重复术语审计零不一致；`git diff --check`、英文注释diff、BOM/CRLF/行数检查通过 |
| `tl/zh_hans/src/plot/jen27.rpy` | Jenny线；暂不搬家、早餐关系摊牌与正式约会拒绝 | Jenny、Anon、Debbie | 完成 | 完整通读64个翻译块并逐块复核；修复家庭开支语义、Anon对搬家的恐慌、谈恋爱与单纯约会的关系差异、做爱和成人直播收益、结婚生子与白色尖桩篱笆意象、失去胃口离席及Anon主观猜测；统一全角内心括号、中文省略号和Jenny的恋爱排斥口吻 | `validate_translations.py --changed`验证17个修改文件；重复术语审计零不一致；`git diff --check`、英文注释diff及BOM/CRLF/行数检查通过 |
| `tl/zh_hans/src/plot/jen28.rpy` | Jenny线；第三次恋爱拒绝、失败送礼与付费女友体验 | Jenny、Anon、Debbie（被提及）、两人的孩子（条件分支） | 完成 | 完整通读161个翻译块和1个菜单映射并逐条复核；理顺怀孕／育儿／成人直播条件开场、“像跟兄弟谈恋爱”的拒绝理由、Anon翻日记与项链送礼、假女朋友提案、甜蜜告白演技骗局、一晚五百美元及次晨条件；修复 `girlfriend the shit out of you` 与 `the real thing` 严重错译，统一成人直播、废柴、爸爸、女友体验及中文标点 | `validate_translations.py --changed`验证19个修改文件；重复术语审计零不一致；`git diff --check`、英文注释diff及BOM/CRLF/块数检查通过 |
| `tl/zh_hans/src/plot/jen_gfe.rpy` | Jenny线；居家付费女友体验、亲密升温与次晨收费界限 | Jenny、Anon、Debbie、Diane、Cedric（被提及），Matt、Courtney（剧中人物） | 完成 | 完整通读365个翻译块和2组菜单映射并逐条复核；理顺五百美元付款、居家约会、牵手冲突与主动修复、共同观看《好友》、接吻和多条性交分支、重复约会夜及次晨离开；明确“假装当女朋友”仍是收费角色扮演，修复女性高潮、内外射、成人直播、Debbie起床与口水指代等严重错译；恢复Matt、Courtney英文姓名并统一中文标点 | `validate_translations.py --changed`验证19个修改文件；重复术语审计零不一致；`git diff --check`、英文注释diff及无BOM/CRLF/365块/2组菜单检查通过 |
| `tl/zh_hans/src/plot/jen_cam.rpy` | Jenny线；重复成人直播、怀孕表演、吹箫、私人舔屄与预约分支 | Jenny、Anon、观众（文字互动） | 完成 | 完整通读195个翻译块并逐条复核；理顺普通直播、怀孕身体展示与泌乳、手铐坐脸、观众打赏要求吹箫、忙碌／无兴致拒绝、私人舔屄、啦啦队制服性交及后续预约；修复手交误译，统一成人直播、打赏、小男宠、出气筒、被人围观、女性高潮和中文标点；明确重复事件不确认正式恋爱关系 | `validate_translations.py --changed`验证20个修改文件；重复术语审计47项零不一致；`git diff --check`、英文注释diff及无BOM/CRLF/195块/0组菜单检查通过 |
| `tl/zh_hans/src/plot/jen_baby.rpy` | Jenny线；怀孕、孕期成人直播、生产与共同育儿 | Jenny、Anon、Debbie、Diane、医护人员、直播观众 | 完成 | 完整通读919个翻译块和11组菜单映射；复核首次／再次怀孕、孕期不适与异常食欲、Debbie发现怀孕、两组孕期成人直播、诊所与单胎／双胎生产分支、产后护崽和托儿安排；修复主客体反译、亲属称谓、男朋友口误边界、含混口齿及女性高潮误写，统一成人直播、打赏、小男宠、外婆、护崽母熊和中文标点 | `validate_translations.py --changed`验证21个修改文件；重复术语审计48项零不一致；`git diff --check`、英文注释diff及无BOM/LF/919块/11组菜单检查通过 |
| `tl/zh_hans/src/plot/jen_deal.rpy` | Jenny线；公共区域议价、保密提醒与下午付费安排 | Jenny、Anon、Debbie（被提及） | 完成 | 完整通读7个翻译块并精修6处；结合付费女友体验及稳定性关系阶段，明确 Anon 提议的是私下交易，Jenny 因担心 Debbie 撞见而制止当场讨论，并要求下午再来且带钱；修复“别在这”的指代含混、`catch us` 场景语义和生硬回应，保持 Jenny 粗鲁、直接、商业化的口吻 | `validate_translations.py --changed`验证22个修改文件；重复术语审计48项零不一致；`git diff --check`、英文注释diff及BOM/CRLF/7块/0组菜单检查通过 |
| `tl/zh_hans/src/plot/jen_finger.rpy` | Jenny线；私人前戏、指交高潮与中途停止反制 | Jenny、Anon、Jane（被提及） | 完成 | 完整通读95个翻译块和2组菜单映射并精修51处；明确 Jenny 将亲热默认理解为成人直播、Anon 主动要求前戏、完成分支中 Jenny 高潮潮吹并取消直播、停止分支中 Anon 把她吊在高潮边缘后逃走的控制权反转；修复 `fool around`、`C'mon`、`get down to business`、`cum for me`、内心独白括号和活动译文标点，保持女性高潮与男性射精语义分离 | `validate_translations.py --changed`验证23个修改文件；重复术语审计48项零不一致；`git diff --check`、英文注释diff及无BOM/CRLF/95块/2组菜单检查通过 |
| `tl/zh_hans/src/plot/jen_pool.rpy` | Jenny线；泳池性交、溺水笑点、裸泳反悔与支配角色扮演 | Jenny、Anon、Debbie（被提及） | 完成 | 完整通读156个翻译块并精修106处；理顺泳池性交和接近溺水、体外／内射分支、后院乳房照片、裸泳承诺反悔、炸弹入水报复及跳过道歉直接做爱；保留 `Screw you` 的辱骂／性交双关和公主Jenny／殿下／贱民角色扮演，明确稳定性关系延续但未正式确认恋爱 | `validate_translations.py --changed`验证24个修改文件；重复术语审计51项零不一致；`git diff --check`、英文注释diff及无BOM/CRLF/156块/0组菜单检查通过 |
| `tl/zh_hans/src/plot/jen_shower.rpy` | Jenny线；前期偷窥、共同淋浴、狗狗支配、淋浴性交与私人吞精承认 | Jenny、Anon、Debbie（被提及）、直播粉丝（被提及） | 完成 | 完整通读326个翻译块和2组菜单映射并精修209处；区分前期偷窥冲突、成人直播合作后的共同淋浴、怀孕身体不安及生气条件分支，理顺狗狗／奖励／乞求玩法与 Anon 明确拒绝羞辱的边界协商；修复淋浴性交、深喉、吞精、女性高潮、体外／内射结果和内心独白括号，明确 Jenny 私下承认喜欢吞精及大鸡巴却仍否认喜欢 Anon | `validate_translations.py --changed`验证25个修改文件；重复术语审计51项零不一致；`git diff --check`、英文注释diff及无BOM/CRLF/326块/2组菜单检查通过 |
| `tl/zh_hans/src/plot/jen_sleep.rpy` | Jenny线；夜间同床试探、前戏、外射留宿、内射冲突与次晨斗嘴 | Jenny、Anon、Debbie（被提及） | 完成 | 完整通读133个翻译块和6组菜单映射并精修90处；区分关系早期的越界失败入口与稳定性关系后的成功入口，理顺“只为做爱、不为搂着睡”的边界、前戏承认、中途停止反制、外射后精液清理与同床留宿、内射许可冲突及次晨厨艺斗嘴；统一废柴、巨婴、吊胃口反制、内心独白括号和中文标点，明确共享睡眠推进仍不等于正式恋爱 | `validate_translations.py --changed`验证26个修改文件；重复术语审计51项零不一致；`git diff --check`、英文注释diff及无BOM/CRLF/133块/6组菜单检查通过 |
| `tl/zh_hans/src/plot/jen_table.rpy` | Jenny线；餐桌冒险性交、早餐倒计时、咖啡杯体外结果与内射许可冲突 | Jenny、Anon、Debbie | 完成 | 完整通读158个翻译块并精修103处；确认稳定性关系阶段下 Jenny 故意选择 Debbie 在隔壁做早餐时于餐桌性交，并以备餐时间倒计时；理顺高风险挑衅、早餐／性交双关、险些被发现、体外射进咖啡杯导致 Debbie 喝到怪味、Jenny 未高潮抱怨及内射怀孕威胁；统一 `fool around` 为“亲热一下”，修复女性高潮、内射许可和中文标点，明确“别停”不等于允许内射且正式情侣关系仍未确认 | `validate_translations.py --changed`验证27个修改文件；重复术语审计52项零不一致；`git diff --check`、英文注释diff及无BOM/CRLF/158块/0组菜单检查通过 |
| `tl/zh_hans/src/plot/jen_tv.rpy` | Jenny线；色情片账号、支配乞求、足交与客厅冒险性交 | Jenny、Anon、Debbie（睡觉／被提及）、Diane（被提及） | 完成 | 完整通读145个翻译块和1组菜单映射并精修96个翻译块及1个菜单；区分拒绝／乞求分支并确认两者汇合为足交，理顺公主支配、自我羞辱、Jenny 主动转为客厅性交、Debbie 隔壁风险刺激、体外射身及高潮夹住导致内射的责任争吵；修复 `let me finish` 严重误译、女性高潮、废柴固定辱称、内心独白括号和中文标点，明确稳定性关系仍需家庭保密且未确认正式恋爱 | `validate_translations.py --changed`验证28个修改文件；重复术语审计53项零不一致；`git diff --check`、英文注释diff及无BOM/CRLF/145块/1组菜单检查通过 |
| `tl/zh_hans/src/plot/jen_visit.rpy` | Jenny线；深夜夜访、主动索取、明确拒绝与控制欲反弹 | Jenny、Anon | 完成 | 完整通读37个有活动台词的翻译块、1个空白汇合块和2组菜单映射，并精修26个翻译块及1个菜单；区分接受、好声请求后离开及因拒绝报复下体的分支，明确 Jenny 的私人性需求已脱离直播和付费借口，同时保留身体反应不等于同意、Anon 明确说不和 Jenny 无法接受失去控制的冲突；修复 `I need it`、`y-yes?` 回应误译、连续引述、重复惊讶口吻、中文省略号和标点 | `validate_translations.py --changed`验证29个修改文件；重复术语审计53项零不一致；`git diff --check`、英文注释diff及无BOM/CRLF/38块（含1个空白汇合块）/2组菜单检查通过 |
| `tl/zh_hans/src/plot/jenny_laptop.rpy` | Jenny线前置；笔记本调查、Pink Channel 账号与三段早期个人成人直播 | Jenny、Anon、Jane（照片）、sam9／Sam（观众） | 完成 | 完整通读150个翻译块并精修102个翻译块；理顺笔记本密码调查、邮件与家庭照片、Pink Channel 账号、三段个人成人直播中玩具升级、肛塞、订阅墙与打赏递进；修复 `cum all over this toy` 和 `fuck myself silly` 的严重动作误译，统一女性高潮、成人直播 `PING`、`tips`、“性爱女神”、内心独白括号和中文标点；明确这是 Anon 加入直播合作前的早期阶段，不能套用后期稳定性关系 | `validate_translations.py --changed`验证30个修改文件；重复术语审计54项零不一致；`git diff --check`、英文注释diff及无BOM/CRLF/150块/0组菜单检查通过 |
| `tl/zh_hans/src/plot/jenny.rpy` | Jenny线公共入口；卧室、餐厅与后院的多阶段互动 | Jenny、Anon、Debbie／Jane（被提及） | 完成 | 完整通读149个活动翻译块和7组菜单映射，精修92个翻译块及4个菜单；区分前期卧室驱赶与泳衣搭话冲突、成人直播合作和休息日、拒播造成的收入争执、餐厅评论区与后期约播、后院从敌意到裸体风险调戏的阶段变化；修复 `loser` 四处漂移、`Hell yeah!`、直播指代、内心独白括号和中文标点，并统一 `camgirl` 为“成人女主播” | `validate_translations.py --changed`验证31个修改文件；重复术语审计55项零不一致；`git diff --check`、英文注释diff及有BOM/LF/149块/7组菜单检查通过 |
| `tl/zh_hans/src/plot/jos01.rpy` | Josie线；车行初见、手机交易、办公室潜入与求开除之吻 | Josie、Anon、Yoshi、Yoo | 完成 | 完整通读391个活动翻译块和2组菜单映射，精修224个活动译文及1个菜单；修复第278–286条整段译文严重错位，理顺Yoo强行推销、父女工作冲突、T字带凉鞋抢购、手机交易、三头猴/墙上剑两个办公室分支，以及Josie利用接吻求开除却开始对Anon产生兴趣的关系边界；统一锅盖头、TPS报告、T字带凉鞋及英文姓名，并保留Freetwood Panhandrer/Fleetwood Panhandler、J-Ro/J-Lo连续笑点 | `validate_translations.py --changed`验证32个修改文件、重复术语审计58项零不一致、`git diff --check`及英文注释diff通过；无BOM、CRLF/391块/2组菜单结构已核验 |
| `tl/zh_hans/src/plot/jos_trade.rpy` | Josie线；旧车折价、三类车型报价与阶段性交易入口 | Josie、Anon | 完成 | 完整通读132个活动翻译块和9组菜单映射，精修109个活动译文及9个菜单；理顺踏板车、迷你外阴、过度补偿者三种旧车状态，404里程笑点，预算／四轮／跑车／离开分支，系统底价、15%促销折扣、旧车折价、首次成交与再次报价；区分锅盖头早期挖苦、姓名变体、讨厌工作与承认喜欢Anon的阶段差异，修复Mini Vulva三处漂移、SL-700 Crotch Rocket两处不一致、Cotton姓名泛化、中文省略号和菜单语气 | `validate_translations.py --changed`验证33个修改文件；重复术语审计60项零不一致；`git diff --check`及英文注释diff通过；无BOM、832个CRLF、833行、132个活动翻译块/9组菜单结构已核验 |
| `tl/zh_hans/src/plot/josie.rpy` | Josie线公共入口；Debbie车辆话题、购车路由与双阶段招呼 | Josie、Anon、Debbie（菜单提及） | 完成 | 完整通读15个活动翻译块和2组菜单映射，精修9个活动译文及1个菜单；确认文件连接`deb13.rpy`车辆保修与`jos_trade.rpy`购车系统，保留早期低头玩手机、冷淡“有事？”和“锅盖头”告别，与后期直呼姓名、主动询问陪伴的平行关系变化；修复ASCII省略号、英文问号、`Later`直译“稍后”及菜单书面腔 | `validate_translations.py --changed`验证36个修改文件；重复术语审计62项零不一致；`git diff --check`、英文注释diff及有BOM/LF/15个活动翻译块/2组菜单结构检查通过 |
| `tl/zh_hans/src/plot/yoshi.rpy` | 车行经理公共入口；办公室询问、手机分支与临近打烊 | Yoshi、Anon、Josie（提及） | 完成 | 完整通读12个活动翻译块和2组菜单映射，精修8个活动译文及2个菜单；保持Yoshi面对顾客的正式销售口吻，统一两个相同离开块，明确`Phone.`专指被扣下的Josie手机、`I’m good.`是婉拒帮助，并保留`tend to your needs`的轻微双关 | `validate_translations.py --changed`验证36个修改文件；重复术语审计62项零不一致；`git diff --check`、英文注释diff及有BOM/CRLF/12个活动翻译块/2组菜单结构检查通过 |
| `tl/zh_hans/src/plot/yoo.rpy` | 车行销售公共入口；月度最佳员工炫耀、贫穷羞辱与投诉冲突 | Yoo、Anon | 完成 | 完整通读44个活动翻译块和3组菜单映射，精修32个活动译文及1个菜单；理顺接管车行、全国连锁、征服全球和车行之神的夸张递进，修复`You stirr tarking?`严重误译、`N-no.`回应、贫穷假哭、投诉与业绩头衔；统一`poor boy`为“穷小子”、`Employee/Emproyee of month`为“月度最佳员工”，并保留破碎语法而不制造中文错字或种族口音 | `validate_translations.py --changed`验证36个修改文件；重复术语审计62项零不一致；`git diff --check`、英文注释diff及无BOM/CRLF/44个活动翻译块/3组菜单结构检查通过 |
| `tl/zh_hans/src/plot/jud01.rpy` | Judith线；共用男生更衣室事件后的感谢、安心与初步暧昧 | Judith、Anon、Annie（提及） | 完成 | 完整通读16个活动翻译块；结合`ano01.rpy`前置事件，理顺Judith感谢陪伴与替她反驳Annie的原因，修复`made me feel safe`、`stood up to`和`do the right thing`的直译；保留她谈到Anon裸体时先脱口“我还挺喜欢——”再慌忙改口的羞怯失言，统一“男生更衣室”术语 | `validate_translations.py --changed`验证39个修改文件；重复术语审计66项零不一致；`git diff --check`、英文注释diff及文件结构检查通过（有BOM、CRLF、16个活动翻译块、0组菜单） |
| `tl/zh_hans/src/plot/jud02.rpy` | Judith线；走廊霸凌、隔间安慰与首次互相触摸 | Judith、Anon、Val、Camila、Annie（提及） | 完成 | 完整通读115个活动对话翻译块和8组菜单映射，精修77处译文与菜单；结合`ano01.rpy`、`jud01.rpy`确认关系阶段，理顺身材羞辱、自我否定、安慰／伤害自尊分支，以及看阴茎、手交、摸胸、中途停止和离开分支；保留Judith害羞迟疑却主动试探的口吻，修复内心独白括号、ASCII省略号、成人动作弱化和`white boy`误译 | `validate_translations.py --changed`验证39个修改文件；重复术语审计66项零不一致；`git diff --check`、英文注释diff及文件结构检查通过（无BOM、LF、115个活动对话翻译块、8组菜单） |
| `tl/zh_hans/src/plot/jud_stall.rpy` | Judith线可重复私下亲热场景；再次邀约、初吻、摸胸与完成手交 | Judith、Anon | 完成 | 完整通读92个活动翻译块，精修70处译文（Git实际69行变更）；承接`jud02.rpy`首次互相触摸，明确有空／拒绝入口、初吻、多次接吻、再次摸胸、手交至射精、弄脏衬衫及改天再来；保留Judith持续结巴、征求确认与可拒绝边界，修复`fool around`误译、内心独白括号、ASCII省略号、男性射精弱化及身体部位机械直译，并恢复三组食物式感叹口癖 | `validate_translations.py --changed`验证39个修改文件；重复术语审计66项零不一致；`git diff --check`、英文注释diff及文件结构检查通过（有BOM、CRLF、92个活动翻译块、0组菜单） |
| `tl/zh_hans/src/plot/judith.rpy` | Judith线公共入口；美术教室自嘲寒暄、走廊低落问候与任务菜单 | Judith、Anon | 完成 | 完整通读19个活动翻译块和3组菜单映射，精修12处译文；结合公共入口的跨阶段用途与实际路由，保留Judith喜欢美术却自嘲画技的轻松笑点，以及走廊中低落、沉默和尴尬告别的社交羞怯；将3处ASCII省略号改为全角省略号，并确认`Specs.`指眼镜、`Bathroom fun.`指向`jud_stall.rpy`亲热事件 | `validate_translations.py --changed`验证45个修改文件；重复术语审计78项零不一致；`git diff --check`及英文注释diff通过（有BOM、LF、19个活动翻译块、3组菜单） |
| `tl/zh_hans/src/plot/june.rpy` | June科技教室公共入口；关系前后问候差异与任务菜单 | June、Anon | 完成 | 完整通读10个活动翻译块和2组菜单映射，精修5处译文；依据`saga.cast.june < 'sex'`分支区分关系发生前的困惑戒备与关系推进后的轻快熟悉，并保留未选择任务时两阶段共用的尴尬告别；确认`Faptic engine.`延续“触觉引擎”术语、`Printer.`保持原菜单“打印机” | `validate_translations.py --changed`验证45个修改文件；重复术语审计78项零不一致；`git diff --check`及英文注释diff通过（有BOM、LF、10个活动翻译块、2组菜单） |
| `tl/zh_hans/src/plot/kassy.rpy` | Cupid商店公共入口；初见接待、再次问候与连衣裙任务菜单 | Kassy、Anon | 完成 | 完整通读11个活动翻译块和2组菜单映射，精修10处活动译文及1个菜单；结合原始路由确认Kassy只是友好专业的店员，区分初见“您”与熟悉后“你”的服务语气；商店专名`Cupid`现统一为“丘比特”，将名词菜单`Dress.`由“穿衣服”修正为“连衣裙”，保留`Just browsing.`为“随便看看” | `validate_translations.py --changed`验证45个修改文件；重复术语审计78项零不一致；`git diff --check`及英文注释diff通过（无BOM、CRLF、11个活动翻译块、2组菜单） |
| `tl/zh_hans/src/plot/kevin.rpy` | Kevin食堂公共入口；受罚帮工、健身阶段问候与杂志任务占用 | Kevin、Anon、Ursula（提及） | 完成 | 完整通读25个活动翻译块，精修23处译文；结合`ano01.rpy`与`bar03.rpy`确认Kevin因科学课成绩受罚、男性健身杂志和后期练臀语境，统一`cafeteria duty`为“食堂帮工”、`gym`为“健身房”，恢复`sucks dick`／`not the cool kind`的口交双关，并将三处内心独白改为全角括号；源文件4个菜单字符串由其他翻译单元提供既有映射 | `validate_translations.py --changed`验证45个修改文件；重复术语审计78项零不一致；`git diff --check`及英文注释diff通过（有BOM、LF、25个活动翻译块、0组本地菜单） |
| `tl/zh_hans/src/plot/key_school.rpy` | Ursula办公室物品互动；确认并擅自借走学校万能钥匙 | Anon、Annie（提及） | 完成 | 完整通读4个活动翻译块并全部精修；承接`ano01.rpy`中Annie透露的万能钥匙线索，理顺Anon从确认物品、判断不易被发现，到停顿后决定冒险的心理递进；统一`master key`为“万能钥匙”，将4处内心独白改为全角括号并恢复全角省略号 | `validate_translations.py --changed`验证45个修改文件；重复术语审计78项零不一致；`git diff --check`及英文注释diff通过（有BOM、CRLF、4个活动翻译块、无文件末尾换行） |
| `tl/zh_hans/src/plot/konty.rpy` | Tori办公室机器人随机入口；八组系统式闲聊、性暗示与人机笑点 | Konty、Anon、Tori（提及） | 完成 | 完整通读36个活动翻译块并精修33处译文；承接`tor01.rpy`首次启动与命名事件，区分八组随机闲聊，恢复底盘／工具和人机关系性暗示、拉丁流行乐标题与西语歌词、Tori需要做爱的直白诊断、灭绝人类假协议、机器人语倒序、`bot/hot`调情及灵魂提问；统一`Friend-Uhh`、`K-bot`、`-san`和机械笑声，并将5处ASCII省略号及1处内心反应改为中文格式 | `validate_translations.py --changed`验证45个修改文件；重复术语审计78项零不一致；`git diff --check`及英文注释diff通过（无BOM、CRLF、36个活动翻译块、0组菜单） |
| `tl/zh_hans/src/plot/library_lobby.rpy` | 图书馆入口时间限制；当天闭馆、当前闭馆与即将闭馆提示 | Anon | 完成 | 完整通读3个活动翻译块并全部精修；区分`closed for the day`、`try again later`与`wait around`的时间含义，将误译的“闲逛”恢复为在原地“干等”，统一图书馆“闭馆”用语，并将3处内心独白全部改为全角括号 | 英文原文注释diff通过（无BOM、CRLF、3个活动翻译块、0组菜单） |
| `tl/zh_hans/src/plot/library_shelf.rpy` | 图书馆办证入口；书架拦截、二十美元办证及接受／拒绝分支 | Jane、Anon | 完成 | 完整通读37个活动翻译块和3组菜单映射，精修26个翻译块及全部菜单；结合首次询问、拒绝后重问与两条付款路径，统一`library card`／`membership card`为“借书证”、`membership`为办证语境、`selections`为馆藏，并恢复Jane热情随和的馆员口吻与Anon无奈付款的玩笑 | 英文原文注释diff通过（无BOM、CRLF、37个活动翻译块、3组菜单；Git numstat为29/29） |
| `tl/zh_hans/src/plot/library_study.rpy` | 图书馆后方目击第三方做爱与摄像头录像；Jane处理并要求保密 | Jane、Anon、未具名男女 | 完成 | 完整通读22个活动翻译块并精修21处译文；明确恢复`having sex`与两处`doing it`的做爱语义、摄像头录像及当事人可能不知情的疑虑，理顺Jane对反复事件的烦躁、无奈和保密请求，并保留Anon最后想常来图书馆的色情笑点；统一“图书管理员／前台”，修复8处内心独白括号及多处ASCII省略号 | 英文原文注释diff通过（无BOM、CRLF、22个活动翻译块、0组菜单；Git numstat为21/21） |
| `tl/zh_hans/src/plot/lily.rpy` | Cosmic Cumics公共互动；主播身份、双关恭维与cosplay商品推荐 | Lily、Anon、Erik（被提及） | 完成 | 完整通读22个活动翻译块和4组菜单映射并精修全部译文；理顺Lily的GooTube主播身份、Erik粉丝关系及“巨大粉丝群”的胸部双关，恢复她以丰满身材和紧身服装进行轻度性暗示的友好推销口吻；保留Cosmic Cumics、GooTube、VirginLily69与Cyclone英文专名，并修复ASCII省略号和生硬商店话术 | 英文原文注释diff通过（有UTF-8 BOM、151个裸LF、0个CRLF、文件末尾LF、22个活动翻译块、4组菜单；Git numstat为26/26） |
| `tl/zh_hans/src/plot/liu.rpy` | Saga Financial大厅公共入口；初次接待、再次认出与账户查询指引 | Liu、Anon、Tina（菜单话题）、Frank（背景） | 完成 | 完整通读15个活动翻译块和2组菜单映射并精修全部译文；结合Liu的银行柜员身份，将初见接待改为正式“您”与办理话术，再次见面保留紧张停顿并自然转为“你”；把`access my account`落实为查询账户，理顺自动取款机在身后对面墙边的连续指引，并保留Saga Financial及所有姓名变量结构 | 英文原文注释diff通过（有UTF-8 BOM、101个裸LF、0个CRLF、文件末尾LF、15个活动翻译块、2组菜单；Git numstat为17/17） |
| `tl/zh_hans/src/plot/mall_booth.rpy` | 商场照相亭阶段提示；拍照需求与Roxxy回忆 | Anon、Roxxy（被想起） | 完成 | 完整通读4个活动翻译块并全部精修；区分Roxxy剧情`photo`状态前后的无需求提示与回忆触发，将4句内心独白统一为全角括号和中文省略号，并以“定格回忆”保留`capturing memories`的摄影／共同经历双关 | 英文原文注释diff通过（有UTF-8 BOM、24个CRLF、0个裸LF、无文件末尾换行、4个活动翻译块、0组菜单；Git numstat为4/4） |
| `tl/zh_hans/src/plot/mall_hall1.rpy` | 商场公共大厅；夜间打烊限制与时间推进／停留选择 | Anon | 完成 | 完整通读1个活动翻译块和2组菜单映射；把夜间独白改为自然的“商场已经打烊，我也该回家”，统一全角括号；明确区分推进时间并离场与继续留在商场两种机制选项，修复`Take it slow`被逐字译成“放慢脚步”的问题 | 英文原文注释diff通过（有UTF-8 BOM、17个CRLF、0个裸LF、文件末尾LF、1个活动翻译块、2组菜单；Git numstat为3/3） |
| `tl/zh_hans/src/plot/mel_office.rpy` | Melody后期办公室重复场景；直接性交、口交与私人舞蹈三分支 | Melody、Anon | 完成 | 完整通读97个活动翻译块和2组现有菜单映射，并结合`mel04.rpy`办公室聚会、`mel06.rpy`讲台口交及首次性交回溯人物关系；精修成熟主动的老师式命令与后戏口吻，明确插入、女性高潮、男性射精和内射诉求，贯通长笛／肉箫、私人演奏、激昂演讲、返场演出与压轴好戏双关；统一Melody的`sugar`“甜心”、`good boy`“真乖”、`Yes, ma’am!`“遵命，老师！”及菜单标点 | `validate_translations.py --changed`验证53个修改文件；重复术语审计81项零不一致；`git diff --check`及英文注释diff通过（无BOM、396个裸LF、0个CRLF、文件末尾LF、97个活动翻译块、2组菜单；Git numstat为73/73） |
| `tl/zh_hans/src/plot/melody.rpy` | Melody跨阶段公共入口；教师休息室提醒、音乐课补进度与办公室事件菜单 | Melody、Anon、Ursula（被提及） | 完成 | 完整通读23个活动翻译块和2组现有菜单映射，并结合`mel01.rpy`缺课补成绩、`mel04.rpy`办公室聚会及`mel06.rpy`后期关系确认入口所跨越的阶段；理顺教师休息室的友善提醒、音乐课补进度与办公室普通问候，恢复`groove`的音乐／学习状态双关，区分通用入口与后期`Fool around.`成人选项；统一`honey`为“亲爱的”、`Dress code.`为“着装规定”，未自行新增中文文件不存在的其他菜单映射 | 英文原文注释diff通过（有UTF-8 BOM、157个裸LF、0个CRLF、文件末尾LF、23个活动翻译块、2组菜单；Git numstat为18/18） |
| `tl/zh_hans/src/plot/mia.rpy` | Mia跨事件学校公共入口；科学教室问候、告别与美术事件菜单 | Mia、Anon、Barbara（相关支线） | 完成 | 完整通读9个活动翻译块和1组现有菜单映射，并结合Barbara美术比赛支线的拼贴、模特、比赛与肖像节点判断关系阶段；修复`How are you?`的健康担忧误读、课堂去向含混及生硬告别，保持Mia友善、拘谨的同学口吻；统一`Art partner.`为“美术搭档”，未自行新增中文文件不存在的其他菜单映射 | 英文原文注释diff通过（有UTF-8 BOM、61个裸LF、0个CRLF、文件末尾LF、9个活动翻译块、1组菜单映射） |
| `tl/zh_hans/src/plot/micoe.rpy` | Micoe医院公共入口；新生儿护理问询与礼貌告别 | Micoe、Anon、当前支线的新生儿（被询问） | 完成 | 完整通读4个活动翻译块和2组菜单映射，并结合`deb_baby.rpy`、`jen_baby.rpy`、`mar_baby.rpy`及`tin_baby.rpy`中Micoe的护理说明确认公共入口用途；修复犹豫语气、单复数代词和对单名工作人员误用“你们”，保持初次问询的专业礼貌；统一`How are they?`为兼容单胎／双胎的“孩子怎么样？” | 英文原文注释diff通过（有UTF-8 BOM、36个CRLF、0个裸LF、文件末尾LF、4个活动翻译块、2组菜单映射） |
| `tl/zh_hans/src/plot/misc_lotion.rpy` | Debbie线物品交互；抽屉中的润肤露香味回忆 | Anon、Debbie（关联人物） | 完成 | 完整通读2个活动翻译块，并结合`deb05.rpy`取润肤露和腿部按摩场景确认早期暧昧阶段；修复ASCII内心独白括号、连续省略号和过度意译，保留Anon对Debbie日常香味的私人迷恋；统一产品名为“巴西 Bum Bum”，同步修正`deb_mall.rpy`旧译并登记重复术语 | 英文原文注释diff通过（有UTF-8 BOM、12个CRLF、0个裸LF、无文件末尾换行、2个活动翻译块、0组菜单映射） |
| `tl/zh_hans/src/plot/misc_tissue.rpy` | Tori线物品交互；Ursula办公室垃圾桶与DNA纸巾样本 | Anon、Tori／Ursula／Annie（剧情关联） | 完成 | 完整通读2个活动翻译块，并结合`tor05.rpy`任务台词及`saga/logic/tor05.pyc`分支逻辑确认点击时序：任务前本能拒绝翻垃圾桶，取得Ursula用过的纸巾后明确不愿再翻；修复ASCII内心独白括号、机械直译和未落实动作对象的问题，以“翻”承接垃圾桶交互；补充Tori、Ursula、Annie的任务关系及`misc_tissue`术语 | 英文原文注释diff通过（有UTF-8 BOM、12个CRLF、0个裸LF、无文件末尾换行、2个活动翻译块、0组菜单映射） |
| `tl/zh_hans/src/plot/misc_toad.rpy` | Tori线血清材料物品交互；森林溪边首次发现发情蟾蜍 | Anon、Tori（任务关联） | 完成 | 完整通读1个活动翻译块，并结合`tor05.rpy`血清任务说明、溪边提示及抓取场景确认时点：此处只是首次观察目标外形，尚未抓取；保留`horny toad`与繁殖季相呼应的“发情”双关，统一为“发情蟾蜍”，不提前加入捕捉结果或关系推进 | 英文原文注释diff通过（有UTF-8 BOM、6个CRLF、0个裸LF、无文件末尾换行、1个活动翻译块、0组菜单映射） |
| `tl/zh_hans/src/plot/misc_towel.rpy` | Debbie家浴室通用物品交互；毛巾与星际搭车客文化彩蛋 | Anon、Debbie（地点关联） | 完成 | 完整通读2个活动翻译块并核对英文源场景、浴室物品位置和演出参数；确认这是不依赖关系进度的通用查看事件，第二句化用《银河系漫游指南》的毛巾经典说法；以“最最有用”保留`most massively useful`的夸张卖弄语气，修复两处ASCII内心独白括号 | 英文原文注释diff通过（有UTF-8 BOM、12个CRLF、0个裸LF、无文件末尾换行、2个活动翻译块、0组菜单映射） |
| `tl/zh_hans/src/plot/note_tori.rpy` | Tori线；学校课桌上再次查看办公室密码纸条的内心反应 | Anon、Tori、Ursula（任务关联） | 完成 | 完整通读3个活动翻译块，并结合`tor01.rpy`偷拿钥匙、寻找密码和进入Tori办公室的任务脉络确认分支；将`kleptomania`处理为夸张的“偷窃癖”，区分持有学校万能钥匙与未持有时的担忧，保留`[saga.cast.ursula]`和`{i}`标签 | 英文原文注释diff通过（有UTF-8 BOM、18个CRLF、0个裸LF、无文件末尾换行、3个活动翻译块、0组菜单映射） |
| `tl/zh_hans/src/plot/oli_stall.rpy` | Olivia线；公共场景首次邂逅与突然中断的成人互动 | Anon、Olivia、Olivia的男朋友（被提及） | 完成 | 完整通读73个活动翻译块并结合动作参数重建场景节奏；精修Anon的惊慌、Olivia的主动挑逗、胸部与生殖器触摸、亲吻及男朋友时间压力；统一成人语境下的“胸”“玩”“大男孩”，将内心独白改为全角括号并修复省略号，不净化成人内容或提前确立恋爱关系 | 英文原文注释diff通过（无UTF-8 BOM、291个裸LF、0个CRLF、文件末尾LF、73个活动翻译块、0组菜单映射） |
| `tl/zh_hans/src/plot/pizza_boxes.rpy` | Tony披萨店；外送结果、顾客反馈与工钱领取 | Anon、Tony、Maria、披萨顾客 | 完成 | 完整通读45个活动翻译块，理顺完美、部分成功和全部失败三类外送反馈及工钱结算；统一 Tony 对 Anon 的“小兄弟／小子／冠军”等称呼，并按 Maria 产后抱婴儿状态准确处理“腾不开手”和晚上结清工钱 | 本批 `validate_translations.py --changed`、重复术语审计、`git diff --check` 及英文注释diff通过；无BOM、272个CRLF、文件末尾LF、45个活动翻译块 |
| `tl/zh_hans/src/plot/pizza_kitchen.rpy` | Tony披萨店；后厨受限入口 | Anon | 完成 | 完整通读2个活动翻译块，将“后厨危险”到“最好别随便闯进去”整理为自然递进；统一全角内心独白，并避免把 `wander in there` 误写成已经进入后厨闲逛 | 本批 `validate_translations.py --changed`、重复术语审计、`git diff --check` 及英文注释diff通过；有BOM、12个CRLF、无末尾换行、2个活动翻译块 |
| `tl/zh_hans/src/plot/pizza_main.rpy` | Tony披萨店；入口介绍与自定义店名笑点 | Anon、Tony（店名） | 完成 | 完整通读3个活动翻译块；以“首屈一指”保留故作正式的地点介绍，结合改名条件补足英文缺失的疑似 `sound` 谓语，将 `authentic` 明确为店名“听起来没那么正宗”，并收紧“还真讽刺”的笑点 | 本批 `validate_translations.py --changed`、重复术语审计、`git diff --check` 及英文注释diff通过；无BOM、20个CRLF、文件末尾LF、3个活动翻译块 |
| `tl/zh_hans/src/plot/pizza_shop.rpy` | Tony披萨店；夜间、医院、临近打烊与星期日关闭提示 | Anon、Tony（被提及） | 完成 | 完整通读8个活动翻译块；理顺“不全天候营业”的学生噩梦式夸张、`clinic_baby` 医院承接、临近打烊限制及星期日“老掉牙的地方法规”荒诞笑话，统一内心独白与中文标点 | 本批 `validate_translations.py --changed`、重复术语审计、`git diff --check` 及英文注释diff通过；有BOM、48个CRLF、无末尾换行、8个活动翻译块 |
| `tl/zh_hans/src/plot/roxxy.rpy` | Roxxy线公共入口；法语教室跨阶段问候、事件菜单与后期亲密关系 | Roxxy、Anon、Dexter、Becca、Missy | 完成 | 完整通读45个活动翻译块和2组菜单映射；按敌对、顾及公众形象、关系缓和、担心Dexter冲突、后期主动亲密五阶段校准口吻；统一后期 `my man` 为“我男人”、`Pom-poms.` 为“啦啦球”，并保留 Roxxy 强势、自信、活泼的性格 | 本批 `validate_translations.py --changed`、重复术语审计、`git diff --check` 及英文注释diff通过；有BOM、275个裸LF、文件末尾LF、45个活动翻译块、2组菜单映射 |
| `tl/zh_hans/src/plot/sam_stall.rpy` | 商场更衣隔间；误入、内裤砸脸与物品栏自嘲 | Sammy、Anon | 完成 | 完整通读27个活动翻译块并精修25处；按“意外闯入—结巴解释—继续偷看—被内裤砸脸—夺回内裤”理顺连续动作，明确 Sammy 的愤怒拒斥与陌生人边界；统一 `{i}*Hurk*{/i}` 为“呃唔”、`MILF` 为“性感熟女”，修复两次 `It burns` 递进、全角内心独白和物品栏笑点 | `validate_translations.py --changed`、重复术语审计、`git diff --check` 及英文注释diff通过；无BOM、47个裸LF、文件末尾LF、27个活动翻译块 |
| `tl/zh_hans/src/plot/school_boiler.rpy` | 学校公共区域；上锁的杂物间提示 | Anon | 完成 | 完整通读1个活动翻译块；结合 `mel05.rpy` 的同设施用法，将 `utility closet` 从错误的“杂货间”统一为“杂物间”，保留简短内心独白并明确文件标签 `boiler` 不等于玩家可见的锅炉房 | `validate_translations.py --changed`、重复术语审计、`git diff --check` 及英文注释diff通过；有BOM、6个CRLF、无末尾换行、1个活动翻译块 |
| `tl/zh_hans/src/plot/school_girls.rpy` | 学校公共区域；关闭维修的女生更衣室与地板破洞 | Anon；Judith（前情提及） | 完成 | 完整通读3个活动翻译块；承接 `ano01.rpy` 的水管爆裂前情，将室内 `ground` 明确为“地板”，并把 `this locker room` 按当前地点译为“女生更衣室”；统一全角内心独白与中文省略号 | `validate_translations.py --changed`、重复术语审计、`git diff --check` 及英文注释diff通过；有BOM、18个CRLF、无末尾换行、3个活动翻译块 |
| `tl/zh_hans/src/plot/school_hall1.rpy` | 学校公共入口；夜间锁门、周末关闭与结束当日校园活动 | Anon；Annie（被提及） | 完成 | 完整通读4个活动翻译块和2组菜单映射；承接 Annie 提供万能钥匙线索及 Anon 擅自“借用”钥匙的剧情，修复“主钥匙”和错乱语序，区分非开放时段提示与离校确认菜单，并统一全角内心独白 | `validate_translations.py --changed`、重复术语审计、`git diff --check` 及英文注释diff通过；有BOM、36个CRLF、文件末尾LF、4个活动翻译块、2组菜单映射 |
| `tl/zh_hans/src/plot/school_locker.rpy` | 学校走廊储物柜；万能钥匙提示与避开柜主 | Anon；Annie（被提及） | 完成 | 完整通读4个活动翻译块；承接万能钥匙道具线，明确 `locker` 为“储物柜”，并将有人在场分支理顺为等待柜主走远后再偷翻，保留 Anon 对不光彩行为的自嘲口吻与全角内心独白 | `validate_translations.py --changed`、重复术语审计、`git diff --check` 及英文注释diff通过；有BOM、24个CRLF、无末尾换行、4个活动翻译块 |
| `tl/zh_hans/src/plot/school_office1.rpy` | 校长办公室；Ursula 在场时识破借口并驱赶 Anon | Ursula、Anon | 完成 | 完整通读17个活动翻译块和2条随机分支；按“找洗手间”与尴尬寒暄两套借口校准 Anon 的慌乱，强化 Ursula 简短、权威、不耐烦的训斥口吻，区分 `[saga.cast.ursula.clan]夫人` 与学生服从语境中的“校长”，并统一中文省略号与全角内心独白 | `validate_translations.py --changed`、重复术语审计、`git diff --check` 及英文注释diff通过；有BOM、102个CRLF、无末尾换行、17个活动翻译块、2条随机分支 |
| `tl/zh_hans/src/plot/school_office2.rpy` | Tori 办公室门外；电子密码锁与门禁密码提示 | Anon；Tori（被提及） | 完成 | 完整通读3个活动翻译块并核对 `tor01.rpy` 潜入任务前情；将生硬的“自动密码锁”校准为“电子密码锁”，明确 `key code` 是门禁密码，并统一三句全角内心独白与中文省略号 | `validate_translations.py --changed`、重复术语审计、`git diff --check` 及英文注释diff通过；有BOM、18个CRLF、无末尾换行、3个活动翻译块 |
| `tl/zh_hans/src/plot/school_pa.rpy` | 学校公共区域；23组随机校内广播 | 广播员、Anon；Ursula、Bridget、Dexter、Melody、Tori、Barb、Viv（被提及） | 完成 | 完整通读23组广播、102个活动翻译块并逐条重译；统一正式播报腔，修复“夏日大学”、车型音译、辣椒菜品、主办公室、田径队名额、公开亲热、性教育DVD及护裆等误译，保留食物中毒、0胜12负、打印机、失窃内裤、啦啦队与天台日漫宅等反差笑点 | `validate_translations.py --changed`、重复术语审计、`git diff --check` 及英文注释diff通过；无BOM、614个CRLF、文件末尾LF、102个活动翻译块、23组随机广播 |
| `tl/zh_hans/src/plot/specs_judith.rpy` | Judith 眼镜任务；储物柜中的备用眼镜锁定提示 | Anon；Judith、Tori（任务关联） | 完成 | 完整通读2个活动翻译块，并结合 `tor02.rpy` 中 Tori 寻找渐进镜片、Judith 以假装情侣拍照交换备用眼镜的完整任务脉络；将生硬的“某种怪物”改为带道德自责的内心反问，明确 Anon 在获得同意前拒绝偷走 Judith 的私人眼镜，不提前写成已取物或关系推进；统一全角内心独白与“眼镜”术语 | `validate_translations.py --changed`、重复术语审计、`git diff --check` 及英文注释diff通过；有BOM、12个CRLF、无末尾换行、2个活动翻译块 |
| `tl/zh_hans/src/plot/tammy_lobby.rpy` | Tammy／Erik 家门厅；夜间与临睡前离开提示 | Anon、Tammy／Erik（被提及） | 完成 | 通读并精修 4 个翻译块；将 `making a move` 按场景还原为动身离开，统一全角内心独白与中文省略号 | 最终校验见本批测试记录 |
| `tl/zh_hans/src/plot/tammy_yard_scope.rpy` | Tammy 家后院；望远镜瑜伽观察 | Anon、Tammy（变量） | 完成 | 通读并精修 10 个翻译块；区分空后院、柔韧度、保持身材和特定姿势性吸引，明确 `turned on` 的成人含义并保持偷窥关系边界 | 最终校验见本批测试记录 |
| `tl/zh_hans/src/plot/ten_stall.rpy` | 商场更衣隔间；Tenzin 看书与格言式赶人 | Anon、Tenzin | 完成 | 通读并精修 31 个翻译块；复原 Tenzin 故作高深的格言口吻、更衣隔间用途争执和 `Shoo` 赶人笑点，修复全角内心独白及中文省略号 | 最终校验见本批测试记录 |
| `tl/zh_hans/src/plot/titomi.rpy` | Ara Ara 公共互动；亚裔刻板印象玩笑、菜单抬杠与 Omaha 误会 | Anon、Titomi、Hana（被提及） | 完成 | 完整通读 59 个活动翻译块和 2 个菜单映射；修复 `Excuse me`、`Oh-maha`、`hospitality stick`、`wear a helmet`、`charmed` 等语义，恢复 Ara Ara 英文专名并保持 Titomi 的反讽刻薄口吻 | 最终校验见本批测试记录 |
| `tl/zh_hans/src/plot/ton_baby.rpy` | Tony／Maria生育后续；怀孕反应、待产准备、生产后返店、抱婴儿黑帮故事与后厨三人关系 | Tony、Maria、Anon、婴儿；Luigi（往事提及） | 完成 | 完整通读151个活动翻译块和1组菜单映射；按怀孕早期、临产前、生产后返店、抱婴儿值店和更晚恢复五阶段校准口吻；修复五组动作片／黑帮引用、Luigi姓名、`champ`“冠军”、`capisce`、有声书反转、外送订单及后厨成人暗示，并用不显数量的“小家伙”规避源代码单复数分支疑似颠倒 | 英文原文注释diff通过；无BOM、883个裸LF、文件末尾LF、151个活动翻译块、1组菜单映射 |
| `tl/zh_hans/src/plot/tony.rpy` | Tony／Maria公共入口；客厅看球、后厨日常、披萨店阶段问候与剧情菜单 | Tony、Maria、Anon | 完成 | 完整通读58个活动翻译块和4组菜单映射；精修37个活动翻译块和2组菜单映射；按初次来店、牛奶任务、Tony解围、试送入职及后期家人式信任校准店主／长辈／老板口吻；修复两处旧块中英错位，统一`champ`“冠军”、外送订单、试送、车子及“她可真是个宝” | 英文原文注释diff通过；无BOM、400个裸LF、0个CRLF、文件末尾LF、58个活动翻译块、4组菜单映射 |
| `tl/zh_hans/src/plot/tool_drill.rpy` | Debbie家车库物品；父亲旧电钻与后续制作任务道具 | Anon；已故父亲（提及） | 完成 | 完整通读2个活动翻译块，并对照`bar04.rpy`画架制作与`mel01.rpy`木笛制作的相关剧情；精修2个活动翻译块，统一全角内心括号、父亲遗物语气和“旧电钻”物品名 | 英文原文注释diff通过；无BOM、14个CRLF、0个裸LF、文件末尾LF、2个活动翻译块、0组菜单映射 |
| `tl/zh_hans/src/plot/tool_shovel.rpy` | Debbie家车库物品；Diane菜园铲子任务与Jenny电池插曲 | Anon、Jenny；Diane、Debbie（提及） | 完成 | 完整通读43个活动翻译块，并对照`dia01.rpy`中Diane旧铲子断裂及暑期菜园工作的任务起点；精修35个活动翻译块，区分尚未见Diane的游戏式取物分支与已接受工作的任务分支，保持Jenny前期敌对辱称、未知电池用途、全角内心括号和中文省略号 | 英文原文注释diff通过；有BOM、258个CRLF、0个裸LF、无文件末尾换行、43个活动翻译块、0组菜单映射 |
| `tl/zh_hans/src/plot/tv.rpy` | 电视短节目；Ronald竞选、被捕与监狱新闻链，Yoo牢房结局及普通频道切换 | Anon；Ronald、Yoo（电视画面） | 完成 | 完整通读14个活动翻译块，并结合8张电视节目画面复核新闻和视觉笑点；精修14个活动翻译块，修复`perp walk`误译、监狱发布会连续反问、Yoo去向、市长徒弟调侃、自然频道和女子沙滩排球观看兴趣，统一全角内心括号与中文省略号 | 英文原文注释diff通过；无BOM、86个CRLF、0个裸LF、文件末尾LF、14个活动翻译块、0组菜单映射 |
| `tl/zh_hans/src/plot/tym_stall.rpy` | 商场更衣隔间；Tyme 偷偷涂写、被撞见后的掩饰与逃离 | Anon、Tyme | 完成 | 完整通读7个活动翻译块，并结合商场更衣隔间文件簇及Tyme的记号笔动作资源确认涂鸦场景；精修7个活动翻译块，补足被打断的道歉、还原陌生同龄人的“哥们儿”口吻与结巴告别，统一中文省略号、全角内心括号和Anon不以为意的收尾 | 英文原文注释diff通过；无BOM、28个裸LF、0个CRLF、文件末尾LF、7个活动翻译块、0组菜单映射；Git numstat为7/7 |
| `tl/zh_hans/src/plot/ursula.rpy` | 学校教师休息室；违规闯入、当场喝止与开除威胁 | Ursula、Anon | 完成 | 完整通读8个活动翻译块，并对照`school_office1.rpy`的校长办公室拒绝事件与Ursula角色档案；精修6个活动翻译块，恢复Ursula短促强硬的校长训斥、Anon被打断后的结巴服从，统一`teachers' lounge`“教师休息室”、`ma'am`“校长”、全角内心括号、中文省略号和问号 | `validate_translations.py --changed`验证96个修改文件；重复术语审计零不一致；`git diff --check`及英文注释diff通过；有BOM、48个CRLF、0个裸LF、无文件末尾换行、8个活动翻译块、0组菜单；Git numstat为6/6 |
| `tl/zh_hans/src/plot/vee.rpy` | Consum-R 货架通道；店员接待、销售范围追问与蔬菜高汤任务入口 | Vee、Anon | 完成 | 完整通读25个活动翻译块和2组已有菜单映射，并对照`tor05.rpy`的蔬菜高汤采购场景；精修14个活动翻译块和1组菜单映射，恢复欢迎口号中的`aisle`语义、Vee随和店员口吻与逐类追问笑点，统一`vegetable stock`“蔬菜高汤”、BMX车型名及Consum-R中文店名“购乐百货” | `validate_translations.py --changed`验证97个修改文件；重复术语审计零不一致；`git diff --check`及英文注释diff通过；有BOM、0个CRLF、160个裸LF、无文件末尾换行、25个活动翻译块、2组菜单映射；Git numstat为15/15 |
| `tl/zh_hans/src/plot/viv.rpy` | Viv法语教室／办公室公共入口；课后辅导事件菜单与关系解锁后的“补课”双关 | Viv、Anon；Roxxy（菜单变量） | 完成 | 完整通读23个活动翻译块和4组已有菜单映射，并对照`ano01.rpy`、`viv01-05.rpy`与`viv_office.rpy`确认关系阶段；精修14个活动翻译块和2组菜单映射，恢复缺课进度语义、教师询问与告别的自然回应，并在性关系解锁后补出`more {i}tutoring{/i}`的“又来补课”双关；未为4个缺失菜单擅自新增映射 | `validate_translations.py --changed`验证98个修改文件；重复术语审计零不一致；`git diff --check`及英文注释diff通过；有BOM、0个CRLF、157个裸LF、文件末尾LF、23个活动翻译块、4组菜单映射；Git numstat为16/16 |
| `tl/zh_hans/src/plot/viv_office.rpy` | Viv线后期；法语教室“补课”预约、办公室重复性爱与复用入口 | Viv、Anon | 完成 | 完整通读14个活动翻译块并对照`viv05.rpy`首次性爱奖励及`viv.rpy`后期办公室问候；精修10个活动翻译块，明确“补课”性爱双关、双方熟稔预约和Viv主动欲望，将`Ravage me!`准确译为“狠狠地肏我吧”，并统一`mon bel homme`“我的帅哥” | `validate_translations.py --changed`验证99个修改文件；重复术语审计及`viv_mon_bel_homme`专项审计零不一致；`git diff --check`及英文注释diff通过；有BOM、84个CRLF、0个裸LF、无文件末尾换行、14个活动翻译块、0组菜单映射；Git numstat为10/10 |
| `tl/zh_hans/src/plot/viv01.rpy` | Viv线开端；一对一辅导报名、缺页法英词典、Judith借书、June复印机与首次课后辅导 | Viv、Anon、Judith、Jane、June | 完成 | 完整通读219个活动翻译块和3组已有字符串映射，结合动作演出与STR分支精修约134行；恢复“特殊奖励”的早期暧昧、词典缺页任务逻辑、`PC LOAD LETTER`复印机笑点、法语发音互动和Judith羞怯好感；统一`mon bel homme`为“我的帅哥”，未倒灌后期性关系 | `validate_translations.py --changed`验证100个修改文件；重复术语审计零不一致；`git diff --check`及英文注释diff通过；无BOM、1322行、CRLF、文件末尾LF、219个活动翻译块、3组字符串映射；Git numstat为134/134 |
| `tl/zh_hans/src/plot/viv02.rpy` | Viv线第二阶段；逾期图书任务、奶酪作文、首次摸胸奖励与 Ursula 办公室训斥 | Viv、Anon、Jane、Camila、Val、Dexter、Erik、Ursula、Annie | 完成 | 完整通读275个活动翻译块和3组字符串映射；修复“借书”误成“出书”、三本逾期书任务逻辑、Chola与Oedipuss双关、Quick mafs笑点、`fromage`法语用词及 Ursula/Viv 权力关系；统一“我的帅哥”“我的小兔子”“白人小子”“特殊奖励”，明确关系仅推进到摸胸 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`及英文注释diff通过；无BOM、1663个CRLF、文件末尾LF、275个活动翻译块、3组字符串映射 |
| `tl/zh_hans/src/plot/viv03.rpy` | Viv线第三阶段；浪漫诗任务、Roxxy课堂朗诵、法式接吻奖励与 Ursula 打屁股惩罚 | Viv、Anon、Mia、Judith、Jane、Roxxy、Ursula、Annie | 完成 | 完整通读354个解析块并逐句对照复读；修复露骨爱情书与自慰暗示、Roxxy发音羞辱及暴怒、Debbie关系决定的接吻经验分支、Ursula工作会议与权力惩罚；统一“我的帅哥”“特殊奖励”“法式接吻”及中文省略号，明确关系只推进到接吻 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`及英文注释diff通过；无BOM、2137个CRLF、文件末尾LF、354个解析块 |
| `tl/zh_hans/src/plot/viv04.rpy` | Viv线第四阶段；考试危机、Roxxy啦啦球任务、Jenny编排动作与两人初次会面 | Viv、Anon、Roxxy、Jenny、Bridget、Debbie | 完成 | 完整通读625个活动翻译块和2组主要菜单映射并逐句对照复读；修复Viv面临解雇的考试危机、Roxxy非女友与女友／性关系分支、Bridget办公室换衣和自夸、Jenny收取500美元编排州冠军赛动作及两人比较胸部的互动；统一“我的帅哥”“特殊奖励”“啦啦球”“啦啦队长”，明确本阶段奖励尚未兑现 | `validate_translations.py --changed`、`audit_recurring_terms.py --changed --fail-on-mismatch`、`git diff --check`及英文注释diff通过；无BOM、3770个CRLF、文件末尾LF、625个活动翻译块、2组主要菜单映射 |
| `tl/zh_hans/src/plot/viv05.rpy` | Viv线终章；正式法语考试、法国葡萄酒、特殊奖励兑现与办公室首次性交 | Viv、Anon、Roxxy、Ursula | 完成 | 完整通读143个活动英文—中文对应和2组菜单映射；区分考试失败／成功、首次性交／既有关系以及书桌／椅子分支，修复醉酒打嗝、身体指代、女性高潮和内心独白格式；统一“我的帅哥”“特殊奖励”“法国人是怎么做爱的”，确认本文件结束后关系达到`sex`阶段 | `validate_translations.py --changed`通过104个修改文件；`audit_recurring_terms.py --changed --fail-on-mismatch`零不一致；`git diff --check`及英文注释diff通过；无BOM、870个CRLF、0个裸LF、文件末尾LF、144个translate块、2组菜单映射、0个替换字符 |
| `tl/zh_hans/src/plot/ang.rpy` | 教堂公共入口；Angela迎接、告解暗示、离开分支与亚麻布任务菜单 | Angela、Anon | 完成 | 完整通读6个活动翻译块和2组菜单映射；将宗教欢迎语、`unburden yourself`告解暗示及Anon局促复述译得连贯，统一中文省略号和双引号，并确认`Linens.`承接`bar05.rpy`白色旧洗礼袍任务 | `validate_translations.py --changed`通过105个修改文件；重复术语审计中`church_art_linens`零不一致；`git diff --check`及英文注释diff通过；有BOM、48个CRLF、无文件末尾换行、7个translate块、2组菜单映射、0个替换字符 |
| `tl/zh_hans/src/plot/annie.rpy` | Annie公共入口；走廊巡查、音乐教室专注与美术模特事件菜单 | Annie、Anon | 完成 | 完整通读12个活动翻译块和2组菜单映射；强化Annie短促、纪律化且易怒的口吻，修复`concentrate`误译、连续打断、省略号和菜单动作语义；确认公共入口没有暧昧或关系推进 | `validate_translations.py --changed`通过106个修改文件；重复术语审计零不一致；`git diff --check`及英文注释diff通过；有BOM、87个裸LF、无文件末尾换行、14个translate块、2组菜单映射、0个替换字符 |
| `tl/zh_hans/src/plot/ari_stall.rpy` | 泳池更衣隔间初遇；误闯、裸胸、Ariane发怒与Anon失败搭讪 | Ariane、Anon | 完成 | 完整通读31个活动翻译块；明确Anon误闯隐私空间、Ariane拒绝免费展示身体及付费追问未构成交易，修复成人指代、连续怒骂、内心独白全角括号、中文省略号，并保留`Batman`、`Sherlock`英文专名 | `validate_translations.py --changed`通过47个修改文件；重复术语审计零不一致；`git diff --check`及英文注释diff通过；无BOM、123个裸LF、文件末尾LF、31个translate块、0组菜单映射、0个替换字符 |

## 全仓校验历史队列（已清零）

以下26项在后续批次中逐项修复。2026-09-13 运行 `python tools/validate_translations.py --no-compare` 报告 0 问题，队列已清零；清单保留作为历史记录，不再作为待办依据。

### 变量、标签或占位符不一致

- `tl/zh_hans/res/meta/cast.rpy:97`：`[saga.cast.frank]` 数量多 1。
- `tl/zh_hans/src/plot/ano13.rpy:2577`：译文新增 `[saga.cast.becca]`。
- `tl/zh_hans/src/plot/cedric.rpy:50,57,190`：`[saga.cast.anon]` 或 `[saga.cast.cedric]` 增删不一致。
- `tl/zh_hans/src/plot/deb26.rpy:4201`：译文新增 `[saga.cast.debbie]`。
- `tl/zh_hans/src/plot/deb26.rpy:5198`：`{nw=.3}` 被改成 `{nw=2}`。
- `tl/zh_hans/src/plot/jen11.rpy:104`：译文新增 `[saga.cast.jenny]`。
- `tl/zh_hans/src/plot/jen14.rpy:904`：译文新增斜体标签。
- `tl/zh_hans/src/plot/jen17.rpy:97,1428`：译文新增 `[saga.cast.erik]`。
- `tl/zh_hans/src/plot/maria.rpy:151`：译文新增 `[saga.cast.anon]`。
- `tl/zh_hans/src/plot/mel03.rpy:374,678,902`：`Eve`/`Melody` 变量增删不一致。
- `tl/zh_hans/src/plot/tin02.rpy:930`：漏掉 `[saga.cast.tina]`。
- `tl/zh_hans/src/plot/tin_dusk.rpy:943`：译文新增 `[saga.cast.becca]`。
- `tl/zh_hans/src/plot/tony.rpy:22`：漏掉 `[saga.cast.tony]`。

### 错误插值或空译文

- `tl/zh_hans/src/plot/jen15.rpy:295,301,307`：普通内心独白被写成 `['中文']`，会被 Ren’Py 当作插值。
- `tl/zh_hans/src/plot/mel02.rpy:1856,1863,1870`：普通文本被写成 `['中文']`，会被 Ren’Py 当作插值。
- `tl/zh_hans/src/plot/deb26.rpy:5488`：非空英文对应空译文。
- `tl/zh_hans/src/plot/jen17.rpy:319`：非空英文对应空译文。

## 上下文与术语更新

- 已建立 `characters.md`、`terminology.md`、`storylines.md`、`style_guide.md`、`file_inventory.md`、`recurring_terms.md` 和机器可读的 `recurring_terms.json`。
- 固定强制规则：角色姓名、昵称、姓氏和特殊拼写按英文原文保留，不建立中文音译姓名；手机任务提示中用作玩家占位的字面 `Anon` 可按 UI 视角译为“你”。
- 已确认 `{dom=...}`、`{sub=...}` 的标签名必须保留，等号后的玩家可见文字必须汉化，统一为“强势/顺从”。
- 已补充 Dimitri 的危险、戏谑、非母语化语气档案，以及 `ano03.rpy` 的威胁和警务上下文。
- 已补充 Tammy 在离婚后通过照顾 Erik 获得被需要感的背景，并确认 `ano04.rpy` 中 Debbie 与 Anon 仍处于早期家庭适应阶段。
- 已补充 `ano05.rpy` 的驾车监视、警方留守、Anon 保护欲和 Debbie 责任边界；固定 `That's my boy!` 在本场译为“这才对嘛”，不得误建母子关系。
- 已补充 Igor 与 Tony 的角色档案，以及 `ano06.rpy` 的街头围堵、工作邀请、二十五万美元贷款和房屋抵押危机；固定 `Russkies`／`Russians`、`collateral`、`take his medicine` 等语境处理。
- 已补充 Maria 的经营核心、强势务实和粗俗比喻档案，并补全 Tony 在 `ano07.rpy` 中作为照顾型雇主的语气；固定“到店自取订单”“试送”“后厨”“贴身衣物”等场景术语。
- 已记录 `ano08.rpy` 的第四面墙式元叙事占位；`face time` 按当面相处处理，不使用“刷存在感”等偏离原意的网络化表达。
- 已补充 `ano09.rpy` 的 Tina 初见、Luigi 遗属承诺、车辆购买/置换分支和 Tony/Maria 意大利裔美国人口吻；固定 `champ`／`babyface`／`dollface` 及三组车辆名称。
- 已补充 `ano10.rpy` 的披萨教学、cannoli 奖励误导、Tony/Luigi 黑帮兄弟关系和不育诊断；固定 `protégé`→“徒弟”、`cannoli`→“意式奶油甜馅卷”、`mustache ride`→“骑胡子”及披萨制作术语。
- 已补充 `ano11.rpy` 的领养/精子捐赠分歧、俄式食品笑话、持枪闯店与 Raz 调查承接；固定 `little bunny`→“小兔子”，并确认 `The Plumber`、`Eddie Four-Fingers`／`Four-Fingers` 保持英文。
- 已记录 `ano12.rpy` 与 `ano08.rpy` 平行的元叙事占位；`moderate affection points` 与 `ano14.rpy` 统一为“好感度中幅提升”。
- 已补充 `ano13.rpy` 的特殊披萨送餐、Tina 成人关系推进、Becca 母女冲突、Eddie 服刑与探监调查、领养失败及捐精方案承接；固定 `prosciutto`→“意式风干火腿”、`gorgonzola`→“戈贡佐拉奶酪”、`calzone`→“意式烤饺”、`Beachside Apartments`→“海滨公寓”。
- 已补充 `ano14.rpy` 的探监离城、多日店务条件分支和第三次强制引导元叙事；固定“海滨公寓302室”，并保持动作RPG、更新版本和玩家选择座驾等第四面墙笑点。
- 已补充 `ano15.rpy` 的俄国人走私窝点情报、自然受孕条件、Maria 的婚姻忠诚冲突及 Tony/Maria/Anon 成人关系分支；固定“补水最重要”“卡皮科拉火腿”“锉刀”“骑胡子”和“意式烤饺”。`ano16.rpy` 进一步确认 Maria 怀孕、Anon 的教父身份和三人家人关系，并保留版本结尾元叙事。
- 审查反馈复核：`ano14.rpy` 的内部引述改用弯引号“……”；已处理的修改文件同步清除活动译文中的 `「……」`。`ano15.rpy` 的 `workplace seminar` 结合员工/老板场景确定为“职场性骚扰培训”，不是 Tony/Maria 的性交暗语。
- 已建立“短距离重复 2 次即触发”的跨文件复查机制；当前登记 93 组称呼、口癖、关系身份、连续笑点、专名、食品术语、地点、亲属称谓和成人双关，并记录未处理文件中的既有不一致队列。
- 已固定首批系统术语：存档、读档、设置、物品栏、任务、城镇地图、时间段。
- 地点暂定统一为“夏日镇”；`Tony's Pizza` 按语境使用“Tony披萨店”。
- 已补充 Anon 卧室设备交互：椅子脚轮检查、电脑零件/修复/画质升级及手机 Wi-Fi 连点彩蛋；固定 `Consum-R` 统一译“购乐百货”、`cheat menu`→“作弊菜单”、游戏故障 `bugs`→“BUG”，并把手机八条提示作为连续递进场景处理。
- 已补充公寓、银行与车行的地点进入限制：统一使用简短内心独白表达深夜/未受邀访问、员工区、营业时间、禁止逗留和闭店逻辑，并修复代词、ASCII 省略号及活动译文直角引号。
- 已补充 Erik 卧室物品检查：床底灰尘与书、凌乱抽屉及旧游戏手柄回忆；保持 Anon/Erik 童年好友语气，不擅自解释抽屉污渍来源。
- 已补充 Debbie 家中短交互：阁楼旧物、卧室进入限制、绘画爱好、内裤抽屉隐私、浴室门缝与 Debbie/Diane 夏令营旧照片；修复女性复数代词，并补建 Diane 的英文姓名档案。
- 已补充 `jen_baby.rpy` 的首次／再次怀孕、孕期身体变化、成人直播、单胎／双胎生产和共同育儿阶段；明确 Debbie 是“外婆”，Jenny 的男朋友口误不构成正式关系确认，产后称 Anon 为 Daddy 则确认真实父亲身份与共同育儿。
- 已补充 `jen_deal.rpy` 的公共区域议价入口：Anon 主动提出交易，Jenny 为避开 Debbie 将讨论转移到下午并要求带钱，确认付费安排、家庭保密和非正式情侣边界继续存在。
- 已补充 `jen_finger.rpy` 的私人前戏、指交高潮和中途停止分支；明确 Jenny 会因私人快感取消成人直播，Anon 也开始反过来掌握节奏并用她过去的吊胃口手段戏弄她，但这一控制权反转不等于正式恋爱确认。
- 已补充 `jen_pool.rpy` 的泳池性交、溺水走马灯、体外／内射结果、裸泳反悔、炸弹入水报复和公主支配角色；明确危险场所与互相戏弄体现稳定性关系和控制权拉扯，不等于正式恋爱确认。
- 已补充 `jen_shower.rpy` 的前期偷窥边界、成人直播合作后的共同淋浴、狗狗与乞求支配玩法、淋浴性交、深喉吞精及怀孕身体不安分支；明确 Anon 会拒绝羞辱，Jenny 的私人吞精偏好承认也不等于正式恋爱确认。
- 已补充 `jen_sleep.rpy` 的关系阶段分支、做爱与搂着睡的边界、前戏后拒绝做爱的反制、外射后留宿、内射许可冲突和次晨斗嘴；明确同床过夜是非性亲密边界推进，仍不等于正式情侣确认。
- 已补充 `jen_table.rpy` 的餐桌冒险性交、早餐倒计时、炒蛋双关、咖啡杯体外射精和内射许可冲突；明确 Jenny 主动追求被 Debbie 撞见的风险刺激，但仍需家庭保密，也不构成正式情侣确认。
- 已补充 `jen_tv.rpy` 的色情片账号、拒绝／乞求分支、公主式自我羞辱、足交、客厅风险性交及体外／内射结果；明确高潮时夹住导致无法退出不等于事先许可内射，并登记 `Pink Channel` 与 `Princess [saga.cast.jenny]` 固定处理。
- 已补充 `jen_visit.rpy` 的深夜主动索取、接受／拒绝分支与控制欲反弹；明确身体反应不等于同意，Anon 当次明确说不仍必须被保留，Jenny 的报复不是默认调情。
- 已补充 `jenny_laptop.rpy` 的笔记本密码调查、家庭照片、Pink Channel 账号和三段早期个人成人直播；明确 Jenny 在 Anon 加入合作前已熟练运用订阅墙、打赏、玩具升级、肛塞和“性爱女神”角色刺激付费，并为后续真人性交直播埋下伏笔。
- 已补充 `jenny.rpy` 的卧室、餐厅和后院多阶段公共入口；明确前期敌意、成人直播合作、收入依赖、评论区讨论与后期风险调戏必须按剧情阶段区分，并统一 `camgirl` 为“成人女主播”及 Jenny 对 Anon 的 `loser` 为“废柴”。
- 已补充 `jos01.rpy` 的车行初见、父女工作冲突、手机交易、两个办公室潜入分支与求开除之吻；明确 Josie 初见时主要利用 Anon，但已经出现身体兴趣，不能提前写成正式情侣，并统一 TPS报告、T字带凉鞋、锅盖头与相关英文姓名。
- 已补充 `jos_trade.rpy` 的旧车折价、三类车型与重复报价接口；明确文件横跨早期挖苦和后期性调侃等多个关系节点，并统一迷你外阴、SL-700 胯下火箭、过度补偿者、踏板车和旧车折价。
- 已补充 `mel_office.rpy` 的后期办公室成人关系、直接性交／口交／私人舞蹈三分支及 `mel06.rpy` 讲台口交回扣；统一 Melody 的 `sugar`“甜心”、肉箫、私人演奏、激昂演讲、返场演出、压轴好戏和老师式服从称呼。
- 已补充 `melody.rpy` 的教师休息室、音乐教室和办公室跨阶段公共入口；明确普通师生问候与后期成人菜单并存，统一课堂 `groove` 的“玩音乐／找回节奏”处理及 `honey`“亲爱的”。
- 已补充 `mia.rpy` 的科学教室公共入口与 Barbara 美术比赛事件菜单；明确 Mia 当前仍是友好、略拘谨的同学／美术搭档，统一 `Art partner.`“美术搭档”。
- 已补充 `micoe.rpy` 的新生儿护理公共入口；明确 Micoe 的专业护理人员口吻，并用“孩子怎么样？”兼容单胎、双胎和婴儿性别分支。
- 已补充 `misc_lotion.rpy` 的 Debbie 润肤露香味回忆；统一 `Brazilian Bum Bum` 产品名、内心独白括号与跨句省略号，并同步修正 `deb_mall.rpy` 旧译。
- 已补充 `misc_tissue.rpy` 的 Tori 血清任务物品交互；确认 Anon 在 Ursula 办公室垃圾桶取得用过纸巾的前后分支，统一全角内心独白与“翻垃圾桶”的动作语义。
- 已补充 `misc_toad.rpy` 的 Tori 血清材料物品交互；确认森林溪边首次点击只是在抓取前观察外形，统一 `horny toad`／`horny toad extract` 为“发情蟾蜍”／“发情蟾蜍提取物”，并定向修正 `tor05.rpy` 的同任务术语。
- 已补充 `misc_towel.rpy` 的 Debbie 家浴室通用物品交互；确认 Anon 的得意内心独白是《银河系漫游指南》毛巾彩蛋，统一“星际搭车客”及全角内心独白格式，不擅自加入关系阶段或拿取动作。
- 已补充 `note_tori.rpy` 的 Tori 办公室密码纸条交互；区分学校万能钥匙分支与未持有钥匙分支，保留 Anon 对连续偷窃的自嘲及对 Ursula 发现失物的担忧。
- 已补充 `oli_stall.rpy` 的 Olivia 陌生人邂逅；确认本场从意外撞见、Olivia 主动调情和成人触摸推进到因男朋友等待而中断，保留双方首次见面、没有交换姓名及未确立恋爱关系的边界。
- 已补充 `pie_stall.rpy` 的 Pietro 涂油误会；确认 Anon 是误入场景后被误解，Pietro 的自称“阿多尼斯”是腹肌自恋笑点，逃入厕所后的两句内心独白分别是庆幸与担心员工受牵连。
- 已补充 `pizza_boxes.rpy` 的披萨外送结果与工钱领取交互；区分 Tony／Maria 的完美、部分成功和全部失败反馈，统一 Tony 的 `buddy`“小兄弟”、`smalls`“小子”、`champ`“冠军”，并明确产后抱婴儿状态下“腾不开手／晚上结清工钱”的画面语义。
- 已补充 `pizza_kitchen.rpy` 的厨房受限入口；将两句内心独白整理为“后厨危险”到“最好别随便闯进去”的递进，统一全角括号，并避免把 `wander in there` 错写成已经进门后的闲逛。
- 已补充 `tammy_bed2_scope.rpy` 的 Erik 卧室望远镜观察；区分通宵游戏、Jenny 成人内容、润肤露自慰暗示、兽人成人玩具及 Tammy 关系升级分支，并保留 Anon 对新关系发展的惊讶。
- 已补充 `tammy_lobby.rpy` 与 `tammy_yard_scope.rpy` 的时段限制、后院瑜伽观察、偷窥关系边界及 `turned on` 成人语义。
- 已补充 Tenzin 的陌生人定位、格言式书面口吻、`Shoo` 赶人语义，以及服装店单独 `changing room` 统一译“更衣隔间”。
- 已补充 Titomi 的 Omaha／Nebraska 背景、Ara Ara 英文专名、反讽抬杠口吻，以及 `hospitality stick in her ass` 与 `wear a helmet` 两处连续笑点。
- 已补充 `ton_baby.rpy` 的怀孕早期、临产准备、生产后返店、抱婴儿黑帮故事与更晚恢复阶段；统一 Tony 的 `champ`“冠军”、五组动作片引用、Luigi 英文姓名、外送订单及 Tony 知情鼓励的后厨成人关系，并登记源代码单复数疑似颠倒的中性处理。
- 已补充 `tony.rpy` 的客厅、后厨和披萨店跨阶段公共入口；明确初次来店、牛奶任务、街头解围、试送入职与后期家人式信任不能混成同一口吻，并登记 `Trial.`“试送”、`Vehicle.`“车子”、`there's my guy`“我的好小子来了”及 `She's a peach`“她可真是个宝”。
- 已补充 `tool_drill.rpy` 的父亲旧电钻物品交互；确认该工具位于 Debbie 家车库并承接 `bar04.rpy` 画架、`mel01.rpy` 木笛制作任务，统一“旧电钻”及克制的遗物怀念语气。
- 已补充 `tool_shovel.rpy` 的双阶段取铲子入口、Diane菜园任务承接与Jenny车库电池插曲；固定该任务中的 `shovel` 为“铲子”、`One shovel: acquired!` 为“铲子一把，入手！”，并明确文件未揭示大量电池的用途，不能擅自补成成人道具。
- 已补充 `tv.rpy` 的电视频道浏览与Ronald政治讽刺链；确认竞选、腐败被捕、囚服发布会和与Yoo同牢的画面连续性，固定 `perp walk` 为“被押走时的样子／押解示众”，并明确女子沙滩排球中的 `get into` 表示观看兴趣而非亲自参赛。
- 已补充 `ursula.rpy` 的教师休息室违规闯入事件；明确 Ursula 当场打断辩解、以开除相威胁并命令 Anon 回去上课，统一 `teachers' lounge`“教师休息室”与学生对校长的 `ma'am`“校长”。
- 已补充 `vee.rpy` 的 Consum-R 店员接待与全品类销售笑点；明确 Vee 与 Anon 只是店员和顾客，统一 `vegetable stock`“蔬菜高汤”，并按宣传口号与通道编号分别自然处理 `aisle`。

## 测试与校验状态

- `python -m py_compile tools/validate_translations.py tools/audit_recurring_terms.py`：通过。
- `python -X utf8 tools/validate_translations.py --changed`：本批通过，验证 99 个修改过的 Ren’Py 翻译文件；变量、标签、占位符、代码结构和活动译文标点均无异常。
- `jenny_laptop.rpy`：英文原文注释 diff 无变化；无 BOM，902 个 CRLF、0 个裸 LF、903 行、150 个翻译块、0 组菜单映射、0 个替换字符。
- `jenny.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，925 个裸 LF、0 个 CRLF、926 行、149 个活动翻译块、7 组菜单映射、0 个替换字符。
- `jos01.rpy`：英文原文注释 diff 无变化；无 BOM，2358 个 CRLF、0 个裸 LF、2359 行、391 个活动翻译块、2 组菜单映射、0 个替换字符；Git numstat 为 224/224。
- `jos_trade.rpy`：英文原文注释 diff 无变化；无 BOM，832 个 CRLF、0 个裸 LF、833 行、132 个活动翻译块、9 组菜单映射、0 个替换字符；Git numstat 为 118/118。
- `judith.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，123 个裸 LF、0 个 CRLF、文件末尾 LF、19 个活动翻译块、3 组菜单映射、0 个替换字符。
- `june.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，71 个裸 LF、0 个 CRLF、文件末尾 LF、10 个活动翻译块、2 组菜单映射、0 个替换字符。
- `kassy.rpy`：英文原文注释 diff 无变化；无 BOM，78 个 CRLF、0 个裸 LF、文件末尾换行、11 个活动翻译块、2 组菜单映射、0 个替换字符。
- `kevin.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，151 个裸 LF、0 个 CRLF、文件末尾 LF、25 个活动翻译块、0 组本地菜单映射、0 个替换字符。
- `key_school.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，24 个 CRLF、0 个裸 LF、无文件末尾换行、4 个活动翻译块、0 组菜单映射、0 个替换字符。
- `konty.rpy`：英文原文注释 diff 无变化；无 BOM，218 个 CRLF、0 个裸 LF、文件末尾换行、36 个活动翻译块、0 组菜单映射、0 个替换字符；Git numstat 为 33/33。
- `mel_office.rpy`：英文原文注释 diff 无变化；无 BOM，396 个裸 LF、0 个 CRLF、文件末尾 LF、97 个活动翻译块、2 组菜单映射、0 个替换字符；Git numstat 为 73/73。
- `melody.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，157 个裸 LF、0 个 CRLF、文件末尾 LF、23 个活动翻译块、2 组菜单映射、0 个替换字符；Git numstat 为 18/18。
- `mia.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，61 个裸 LF、0 个 CRLF、文件末尾 LF、9 个活动翻译块、1 组菜单映射、0 个替换字符；Git numstat 为 9/9。
- `micoe.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，36 个 CRLF、0 个裸 LF、文件末尾 LF、4 个活动翻译块、2 组菜单映射、0 个替换字符；Git numstat 为 4/4。
- `misc_lotion.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，12 个 CRLF、0 个裸 LF、无文件末尾换行、2 个活动翻译块、0 组菜单映射、0 个替换字符。
- `misc_tissue.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，12 个 CRLF、0 个裸 LF、无文件末尾换行、2 个活动翻译块、0 组菜单映射、0 个替换字符。
- `misc_toad.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，6 个 CRLF、0 个裸 LF、无文件末尾换行、1 个活动翻译块、0 组菜单映射、0 个替换字符。
- `tor05.rpy`：英文原文注释 diff 无变化；无 UTF-8 BOM，2726 个 CRLF、0 个裸 LF、文件末尾 LF、0 个替换字符；本次仅完成发情蟾蜍、男生更衣室与 `Consum-R` 的定向连续性修复。
- `misc_towel.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，12 个 CRLF、0 个裸 LF、无文件末尾换行、2 个活动翻译块、0 组菜单映射、0 个替换字符。
- `note_tori.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，18 个 CRLF、0 个裸 LF、无文件末尾换行、3 个活动翻译块、0 组菜单映射、0 个替换字符。
- `oli_stall.rpy`：英文原文注释 diff 无变化；无 UTF-8 BOM，291 个裸 LF、0 个 CRLF、文件末尾 LF、73 个活动翻译块、0 组菜单映射、0 个替换字符。
- `pie_stall.rpy`：英文原文注释 diff 无变化；无 UTF-8 BOM，111 个裸 LF、0 个 CRLF、文件末尾 LF、28 个活动翻译块、0 组菜单映射、0 个替换字符。
- `pizza_boxes.rpy`：英文原文注释 diff 无变化；无 UTF-8 BOM，272 个 CRLF、0 个裸 LF、文件末尾 LF、45 个活动翻译块、0 组菜单映射、0 个替换字符。
- `pizza_kitchen.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，12 个 CRLF、0 个裸 LF、无文件末尾换行、2 个活动翻译块、0 组菜单映射、0 个替换字符。
- `sue_stall.rpy`：英文原文注释 diff 无变化；无 UTF-8 BOM，39 个裸 LF、0 个 CRLF、文件末尾 LF、10 个活动翻译块、0 组菜单映射、0 个替换字符。
- `sushi_shop.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，12 个 CRLF、0 个裸 LF、无文件末尾换行、2 个活动翻译块、0 组菜单映射、0 个替换字符。
- `tammy_bed1_scope.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，102 个 CRLF、0 个裸 LF、无文件末尾换行、17 个活动翻译块、0 组菜单映射、0 个替换字符。
- `tammy_bed2_scope.rpy`：英文原文注释 diff 无变化；无 UTF-8 BOM，164 个 CRLF、0 个裸 LF、文件末尾 LF、27 个活动翻译块、0 组菜单映射、0 个替换字符。
- `tammy_lobby.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，24 个 CRLF、0 个裸 LF、无文件末尾换行、4 个活动翻译块、0 个替换字符。
- `tammy_yard_scope.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，60 个 CRLF、0 个裸 LF、无文件末尾换行、10 个活动翻译块、0 个替换字符。
- `tech_gamepad.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，12 个 CRLF、0 个裸 LF、无文件末尾换行、2 个活动翻译块、0 个替换字符。
- `ten_stall.rpy`：英文原文注释 diff 无变化；无 UTF-8 BOM，123 个裸 LF、0 个 CRLF、文件末尾 LF、31 个活动翻译块、0 个替换字符。
- `titomi.rpy`：英文原文注释 diff 无变化；无 UTF-8 BOM，366 个 CRLF、0 个裸 LF、文件末尾 LF、59 个活动翻译块、2 个菜单映射、0 个替换字符。
- `tym_stall.rpy`：英文原文注释 diff 无变化；无 UTF-8 BOM，28 个裸 LF、0 个 CRLF、文件末尾 LF、7 个活动翻译块、0 组菜单映射、0 个替换字符；Git numstat 为 7/7。
- `viv.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，157 个裸 LF、0 个 CRLF、文件末尾 LF、23 个活动翻译块、4 组菜单映射、0 个替换字符；Git numstat 为 16/16。
- `viv_office.rpy`：英文原文注释 diff 无变化；有 UTF-8 BOM，84 个 CRLF、0 个裸 LF、无文件末尾换行、14 个活动翻译块、0 组菜单映射、0 个替换字符；Git numstat 为 10/10。
- `viv01.rpy`：英文原文注释 diff 无变化；无 UTF-8 BOM，1322 行、CRLF、文件末尾 LF、219 个活动翻译块、3 组字符串映射、0 个替换字符；Git numstat 为 134/134。
- `viv02.rpy`：英文原文注释 diff 无变化；无 UTF-8 BOM，1663 个 CRLF、0 个裸 LF、文件末尾 LF、275 个活动翻译块、3 组字符串映射、0 个替换字符。
- `viv03.rpy`：英文原文注释 diff 无变化；无 UTF-8 BOM，2137 个 CRLF、0 个裸 LF、文件末尾 LF、354 个解析块、0 个替换字符；完整精修浪漫诗、图书馆露骨书、Roxxy 课堂朗诵、法式接吻及 Ursula 打屁股惩罚。
- `viv04.rpy`：英文原文注释 diff 无变化；无 UTF-8 BOM，3770 个 CRLF、0 个裸 LF、文件末尾 LF、625 个活动翻译块、2 组主要菜单映射、0 个替换字符；完整精修考试危机、啦啦球任务、Bridget办公室换衣、Jenny编排动作及Jenny／Roxxy初次会面。
- `viv05.rpy`：英文原文注释 diff 无变化；无 UTF-8 BOM，870 个 CRLF、0 个裸 LF、文件末尾 LF、144 个 translate 块、143 个活动英文—中文对应、2 组菜单映射、0 个替换字符；完整精修正式考试、法国葡萄酒、首次／重复性交分支、书桌／椅子场景及 Ursula 结尾双关。
- `python -X utf8 tools/audit_recurring_terms.py --changed --fail-on-mismatch`：全部已登记重复称呼、口癖、关系身份、连续笑点、专名和术语通过，0 mismatch。
- `git diff --check`：通过。
- `python tools/validate_translations.py --no-compare`：报告 26 个仓库既有问题，已登记于上方队列。
- GitHub Actions 使用 Ren’Py 8.5.3 编译并运行 `tools/build_rpa.py`。
- 本机 PATH 中未发现 Ren’Py SDK；Ren’Py compile/lint 尚未运行。
- `python -X utf8 tools/build_rpa.py`：成功打包并校验 327 个文件（`dist/zh_hans.rpa`，42,313,279 字节；构建产物由 `.gitignore` 忽略）。
- `bar01.rpy`：已完整精修美术线开端、陶土课堂、长颈鹿成人双关、Ursula削减预算与Ronald美术比赛约定；统一课堂称谓“老师”、材料“一块陶土”、内心独白全角括号和中文省略号。
- `bar02.rpy`：已完整精修美术搭档招募、Mia魅力门槛、Eve背包与画板任务、Chad自画像交易／Eve武力取回分支、Barbara与Starchild往事及首次互画肖像；统一“画板”“小可爱”和英文专名。
- `bar03.rpy`：已完整精修旧杂志收集、图书馆多功能室、Kevin男性健身杂志、Melody长笛问答与特制布朗尼、拼贴画／大学误听、Barbara对Mia的成人谈话边界、香蕉桃子双关及密宗性爱经历；统一“拼贴画”“多功能室”“小可爱”“藜麦”及课堂称谓“老师”。

## 收尾阶段记录

- 已完成剩余剧情队列的逐文件复核与本轮明显错译修正，覆盖 Debbie、Diane、Hana、Ivy、Eve、Ella、Zana 等文件；重点处理了园艺双关、角色性别与称谓、英文昵称、成人场景语气和中文自然度。
- 已统一并登记 Cuntech、才艺表演、触觉引擎、门禁密码、啦啦队制服、迷你外阴钥匙、SL-700 胯下火箭钥匙等术语；`jenny_boyfriend` 审计规则保留“男女朋友”的自然成对语境。
- 已补充 Tori 两种血清的故事阶段、Melody 才艺表演线、Debbie 复杂关系、Diane 园艺双关、Hana 女性身份与 Bubbles 英文姓名说明。
- 已完成全仓活动译文括号、中文标点、占位符间空格和英文原文注释完整性检查；不得改动 Ren’Py 变量、标签、说话人标识及英文原文注释。
- 已将翻译语言目录统一为 `tl/zh_hans/`，同步更新工具、README、GitHub Actions 和术语文档中的路径，并生成 `dist/zh_hans.rpa`。

## 最终校验记录

已完成最终校验：`python -X utf8 tools/validate_translations.py --no-compare` 通过（322 个 Ren’Py 翻译文件）；`python -X utf8 tools/audit_recurring_terms.py --fail-on-mismatch` 通过（全部登记术语 0 mismatch）；`git diff --check` 通过；`python -X utf8 tools/build_rpa.py` 及 `--verify-only` 均通过，生成并验证 `dist/zh_hans.rpa`（327 个文件，42,333,816 字节）。

| `tl/zh_hans/bytecode_strings.rpy`、`tl/zh_hans/sms_fix.rpy` | 补充字符串与短信运行时修复文件重命名并系统性精修 | Anon、Debbie、Jenny、Maria、Daisy、Odette 等 | 完成 | 去除 `renpybox` 前缀；精修成人直播、直播间观众、孕期任务、分娩短信、冷落条件、Bad Monster、Electro Clit、月相、Outlood Express、cookie jar 和姿势/UI 文本；同步短信映射加载路径及术语表 | 完整翻译校验、重复术语审计、RPA 构建与验证通过后归档 |

### 跨行断句衔接专项复核

- 对 tl/zh_hans/src/plot/**/*.rpy 中英文原文跨翻译条目断句进行系统筛查，重点复核上一条以 ... 结尾、下一条以 ... 开头的连续对白。
- 精修 ano03.rpy、deb_tv.rpy、deb_visit.rpy、deb23.rpy、mar_couch.rpy、tin_vault.rpy、tin_dusk.rpy；修正语序、重复指代、中文名词结构、成人场景语气及 `at the end` 误译。
- 另修复 ano01.rpy 中 Mrs. [saga.cast.tammy.clan.name[0]]... 被错误断成“太……太”的问题，恢复为自然的“太太……”。
- 未改动任何英文原文注释、Ren'Py 标签、说话人、变量或占位符；本轮无新增专名术语，相关固定表达已登记在 translation_context/terminology.md 。

### Vivienne 法语第三语言显示复核

- 对 `viv03.rpy`、`viv04.rpy` 的法语菜单和带 `show_lang` 的对白进行复核，修复此前因 UTF-8 编码问题产生的 `?` 乱码。
- 按 `show_lang` 规则整理第三语言显示：无 `show_lang` 时保留法语并追加中文释义；有 `show_lang` 时主对白只显示自然中文，同时保留法语小字；同步修复 `Merci`、`Magnifique` 等菜单字符串中的占位符 `[saga.cast.anon]`。
- 结合 Vivienne 与 Anon 的关系阶段，复核亲昵称呼与 `Truly?!` 等表达的语气，避免提前强化或弱化关系；统一带 `show_lang` 的法语对白处理。
- 将 Vivienne 法语相关固定表达与第三语言显示规则补充记录到 `translation_context/terminology.md`。

## 批次记录（按日期）

### 2026-12-08

对照两版官方脚本核读Kassy五阶段的修订，更新节点及游戏日志。8648隔离副本已编译并重新导出：无孤立节点或非空漏译，8个空续句与官方一致。lint仍报告原版咖啡店Mimi姿势引用；未逐场游玩。

### 2026-12-03

按称呼表复核披萨店台词，Tony 的 champ 沿用“冠军”。 范围见8642_term_followup。

先核增量提示和新版日志，再通读任务行动、独白、各历史版本及热修复说明，区分行动时段、场景回指与更新范围。 范围见8642_context_pass_23。

复核披萨店的试工与教学、寿司店约会点单、舞台致辞以及影院跟踪事件，按分支核对话中所指。 范围见8642_context_pass_22。

核对影院救人、附身后的说话人、医院单胎与双胎称呼，以及沙发场景中棒球转播与人物的接话。 范围见8642_context_pass_21。

核对两条孕产线的单胎与双胎合流、托儿所菜单和对白，以及洗衣间和看电视时的动作与接话。 范围见8642_context_pass_20。

核对商场捕鬼行动、车行寻包与查账、披萨店赴约的条件分支，修正人物指代及接话。 范围见8642_context_pass_19。

通读 Kassy 初遇、商场寻人、降灵会及清场分支，统一灵质的回指，区分绰号与人名。 范围见8642_context_pass_18。

通读 Debbie 试衣、修车、失眠、夜访及泳衣支线，按前后回应修正省略句和含混语气。 范围见8642_context_pass_17。

通读物品名称与说明，修正制服气味的指代、钥匙藏法、布里奶酪双关和捕鬼器绿灯口诀。 范围见8642_context_pass_16。

通读Debbie卧室事件、失败退出及浴室独白；修正开场幻想对象与对话应答。范围见8642_context_pass_15。

### 2026-12-02

通读人物资料的称谓、匿名标签与简介，核对Kassy新版来源键，区分地名和普通指代。改动与覆盖见8642_context_pass_14。

连读回放目录238项。对照注册条件及场景脚本，修正约会后首次／重复提示与Tony同意后的首次变体标题；新增两条剧情进度提示无须改译。范围见8642_context_pass_13。

通读才艺表演筹备第四阶段，按公园谈妥的条件统一礼堂与罐装啤酒的指代，连读邀请老师看惊喜及办公室庆祝的问答。范围见8642_context_pass_12。

通读Maria公寓应门与Jenny首次拍照。领取过现金才触发购机追问，不把条件分支的信息写进共用对白；离场独白保留拷贝副本的目的。范围见8642_context_pass_11。

通读Debbie填字、Diane初次帮工及Judith更衣室分支；修正题目剩余数量的暗示、取铲与开工的先后、回教室时的挽留衔接。覆盖范围见8642_context_pass_10。

通读Tony接待、Josie休息室和Melody办公室。核对“试送”、携手机转场和倒计时问答；调整三处上下句衔接。逐篇条数见8642_context_pass_09，未计入实机覆盖。

体例复查：按目录索引固定各类条目的写法，将误听、器材与无线电定译从流程说明归回术语表。另连读Olivia隔间相遇及离开后的独白，范围见8642_context_pass_08。

连读完整短信与披萨备料场景：Kassy邀约尚处调查阶段；失败菜单的“算了，我认输”与后续放弃重试一致。已回写旧待核项，范围见8642_context_pass_07。

风格指南恢复工作流编号直接起排，把来源注释、第三语言和版本命名规则并入既有主题。另通读jen19直播次晨的争执、分成和邀约；本批未改译文。

人物卡复核：男性无罩杯数据，原版固定占位按“不适用”显示。另连读购乐百货、教程及Tina家门口三篇，详见8642_context_pass_05。

界面与公共场景：连读14个文件，按手机资料实际字段区分罩杯与未知尺寸；核对音乐教室被打断的道歉、隔间涂写及送衣上楼的回忆。文件与覆盖条数见8642_context_pass_04，未新增实机覆盖。

商场公共入口：连读Zana、Ivy、Hana、Titomi和寿司店门口五个文件，核对服务介绍后的菜单、再次来店和闭店提示。范围见8642_context_pass_03；未把外部任务分支计作已审。

任务提示复核：对照54项增量提示，改正Diane再访时间、降灵会到场顺序及分组行动中的“配合／到齐”等表达；对照人物卡和商店入口更正Kassy店主身份。具体范围见8642_context_pass_02，不代表任务表已经全篇验收。

上下文复核：对照指示板和两版驱灵咒语的后果，修正动作对象及Lily变色的方向；连读七份短场景和对讲机临时教学。其余改动文件尚不计全篇完成，范围见审校台账8642_context_pass_01。

补齐引擎初次导出的2844项非空原文，覆盖Kassy五个阶段、对讲机教程及跨线路和道具文本。另补14条更新日志、2条短信、2条回放说明和1条开放日提示。官方节点较8194新增2759个、退役35个；8个未生成译文的节点均为原版空白extend。未逐分支游玩，通灵板动画、无线电断句和菜单宽度仍需画面验收。

验收：360个翻译文件通过结构校验；隔离引擎编译通过，重新导出未发现非空原文的空译。lint仍报告本体shot.rpym第244行找不到Mimi图像。新增译文未计入旧版人工审读覆盖。

### 2026-10-05

- **图鉴Mod支持取消全解锁**：右上角按钮改为原生全解锁开关切换，正常状态显示🔓，全解锁后显示🔒，再次点击恢复正常剧情解锁。保留已获得的场景记录，与设置页开关同步；新增恢复通知和按钮说明的中英后备。8194隔离引擎三轮中英切换、全部角色/场景可用性恢复、开锁/闭锁截图及两次独立进程重启持久化验证通过；三项状态/兼容性测试加入CI。验证记录写入mod_review_history，不计入译文覆盖，未构建RPA。
- **孕期、生产通知、产后及办公室双关精修**：孕育文件386条英中核对与中文连读，含前批76条电话复读及本批新审310条；办公室117条重新复核。修改59条（孕育47、办公室12），修复知情否定、医院问候主体、共用性别、返岗要求、情绪与手机游戏回指；hard改为“够呛／硬得够呛”，保留节点和斜体，Surely/Shirley保留姓名并加谐音括注。生产为短信告知后进入医院，本文件无现场分娩过程。台账仅授予本次两文件的文本级通过；睡眠Tina条件不改，未进行游戏内调度、镜头、视觉或小游戏验收；未提交、推送或构建RPA。交付检查通过：19份上下文格式、5个当前改动翻译文件结构、2027条句式、术语及间距、强制源证据台账、git diff --check；当前台账347文件40891对、38661条指纹匹配记录，0过期或缺失，不将计数视为全库可读性证明。
- **Josie角色图鉴按钮漏译修复**：补齐Morning (first-time).、Morning.、Afternoon.三个desc标题，显示为“早上（首次）／早上／下午”，不带句号。8194新增11条图鉴映射按官方字节码源行号整理；保留所有原有译文、人物键和界面脚本。隔离官方引擎9次中英切换通过，226条已注册图鉴标题/提示查无未映射英文，原生选择组件截图通过；使用替代Action展示，未走完整导航或重播剧情，不新增7944历史审读项。
- **新会话增量翻译规范与格式门禁**：完整规范置于translation_context/AGENTS.md，仓库根目录仅保留入口引用，方便单独交付文件夹；要求先读取规范、当前状态和相关角色/线路，按主题维护记录并区分验证范围，缺少翻译源、官方源或工具时明确限制。索引补充可复用交接文字。新增上下文Markdown/JSON格式检查与保守修复工具，保留代码块、内容、JSON顺序和历史证据；重复字段或无效JSON预检失败时不写文件。CI增加只读格式检查和工具测试，Git属性固定上下文LF换行。
- **上下文目录规范化与遗留复查**：统一Markdown空行、相邻列表和表格排版，补齐历史Mod记录索引；纠正角色覆盖表、术语待办、密码别名及运行时验证范围的滞后说明。对照8194源码记录仍存在的占位、金额与说话人疑点，汇总双关、任务调度、图像语义和真实界面验证的剩余证据要求；保留历史批次，不修改译文、覆盖计数或源指纹。
- **官方原包迁移后仅保留最新副本**：按用户要求新增并默认选择“复制并仅保留最新原包”。同游戏版本按附件名汇总各平台最新原包，全部复制和摘要校验完成后，再重新核对目标及所有旧原包；仅删除已确认与目标一致的旧官方原包附件，保留旧发行版、说明、汉化包和其他游戏版本。异常、缺少摘要或发现更新来源时保留旧包并使任务失败。补充平台补齐、清理范围和失败保留测试；旧原包固定下载链接会失效的行为已记录。未执行线上附件删除，后续Actions手动发包时执行迁移。
- **发包时复用同版本官方原包**：Build Chinese RPA增加复制附件（默认）/引用下载链接/不复用选项，按精确游戏版本从最近含官方原包的非草稿发行版选择来源；首次无来源仅提示手动上传一次。复制校验大小及可用SHA-256，不覆盖冲突附件；引用模式保留已有发行说明并添加直达链接。任务超时改为30分钟，原包不进入Git或长期Actions Artifact；测试加入CI。现有8194-R2真实API只读选择通过，复制流程使用小文件测试，未实际创建新Release或传输1.43GB原包。存储配额、保留源链接要求和后续验证边界已登记release.md。
- **a57c28d审校台账修复**：针对Actions运行37322560984的台账失败，保留Rodríguez英文姓氏和McDuck mode“土豪模式”两处已提交译文；同步game_seed与mode文件指纹、Rodríguez的既有单条审读项指纹，以及sms_fix引用game_seed的依赖指纹。McDuck mode是8194新增条目，不新增7944历史审读项。补录变更日志与固定译法，审读项数量和翻译对数不变；不修改CI检查或游戏脚本。
- **本体更新日志中文显示**：补齐8194随包提供的24个版本段、370条正文和Preview/Hotfix标题词，共372组old/new；使用独立上下文键，在logs屏幕显示时查询当前语言，不改本体日志数据、版本号、原有布局和滚动。全文按既有姓名/地点/功能术语复核；默认/中文/默认逐条核对、英文完整原串回退及未知条目英文后备通过，顶部和滚动底部截图已复核。去空行后与本体logs屏幕对比，仅正文显示表达式不同。清单、规则、术语、变更记录和台账同步；术语审计补充finale quest的收尾任务语境例外；同时为既有b80744c中YES!→太好了！的改动补录日志并同步单条台账指纹，保留该译文及审读项数量。未翻译外部维基历史页面，未构建RPA或增加全剧情精修覆盖。
- **新增翻译规则补全**：汇总此前用户确认，补齐对话按钮去句号/保留逗号与语气标点、截图同类全量复查、设置悬浮说明及真实显示验收、动态回归提示模板与格式、zh_hans右侧GitHub图标、鸣谢用户名、Bridget原文姓氏和联系人六类身份标签。补充上下文隔离、未知类别后备、版本更新时屏幕结构对照、源行号与末尾old/new归位、规范/术语/角色/进度/台账分工和验收范围；移除与强制按钮规则不一致的“通常”口径。索引增加查阅入口，上游更新流程增加专项复查。本批仅补全文档，不改译文、游戏脚本或审读覆盖，也不构建翻译包。
- **联系人身份标签中文显示**：覆盖8194的`tel_cast`动态类别显示，6类Home/Student/Teacher/Town/Monster/Villain对应家人/学生/教师/镇民/怪物/反派；上下文键隔离其他共享文本，不改姓名、内部类别、图片、样式、点击动作与滚动。去除空行后与本体屏幕逐行对比，仅显示表达式不同。官方隔离引擎18次默认/中文/默认查询通过，未知类别回退及姓名Krüger检查通过；中英联系人卡片组件截图已复核，未计完整手机导航或全剧情游玩验收。规则、清单、变更记录和台账同步；本地deb_mall的独立改动未纳入本次提交。
- **Bridget联系人姓氏修正**：按用户截图将共享字符串`Krüger`的目标由“克鲁格”恢复为`Krüger`，保留原文重音字符。姓名规范、角色记录、变更记录和台账指纹同步；此条替代历史音译定稿，不增加整场精修或游玩覆盖。
- **设置悬浮说明、同类提示与项目链接**：增加完整GetTooltip字符串的显示时翻译，覆盖设置内4条悬浮说明；原有中文映射保留，默认/中文/默认切换的12次官方引擎查询通过。Diane、Josie的更新回归提示沿用主线“后续更新中回归”模板，保留斜体与变量。语言区zh_hans右侧增加36×36的GitHub图标，OpenURL目标为项目仓库；隔离设置截图确认位置与尺寸，未实际打开外部浏览器。专项截图未记录真实鼠标悬停的提示框，因此不能计作全部悬浮排版验收。未来版本复查规则已登记style_guide及术语规范。
- **对话选项标点全仓复查**：以8194源码菜单条目及条件参数为依据，对全仓old/new筛查并逐项核对用途，另修正16个文件中的25条选项，包含金额标注前的句末句号。内部逗号、问号、感叹号、省略号及变量/格式标签保持原样；正文、任务说明、商品描述和通知的句号保留。台账、变更记录与命中的句式基准同步，仅计标点修正，不增加整场精修或游玩验收覆盖。
- **购车按钮标点修正**：按用户截图，将`jos_trade.rpy`的“预算得省着点。”“其实，还是算了。”去掉句末句号；保留内部逗号及“钱拿去！”的感叹号。仅改这2条目标译文，原文、变量、源行号及结构不变；台账与变更记录同步，不增加场景审读覆盖。
- **对话按钮结尾标点规则**：按用户确认登记“普通对话选项不带句号，问号/感叹号/省略号等非句号标点按语气保留”；以`yoo.rpy`“我受够了”“月度最佳员工？”为正确示例。规则已写入`style_guide.md`，按对话按钮用途识别，不泛化到所有old/new或正文文本。本次仅登记规范，未执行全仓按钮标点改写。
- **鸣谢页用户名恢复**：按用户截图确认，右侧灰色署名全部保留原用户名。删除`team.rpy`中Joaka、Arboris、Volé、Jelgan、Abigfatnobody的5条音译映射，并清理空的重复字符串表与孤立行号注释；保留9条职务/分组/按钮译文。对应专名规则和英文残留例外已登记，台账同步减少5组翻译及其历史审读项。
- **8194新增翻译位置归位**：核对`c6be27d`涉及的翻译文件，以当前精修译文为基准整理31个文件；对白保留官方源码行号顺序，分散追加的`translate zh_hans strings`合并成单一末尾字符串表，表内old/new条目按匹配8194源位置归位。清理重复的生成日期注释，保持BOM及换行形式。按ID比对确认对白正文和动作参数未改变，全部英中对应的多重集合保持一致；同步台账条目行号/指纹及文件清单，未增加历史审读覆盖。37256个有效对白ID、官方行号与顺序复核通过，344文件结构检查及强制源证据台账审计通过。

### 2026-10-04

- **8194版本迁移（2026-10-04）**：对照用户提供的21.0.0-wip.8194本体，补齐2493个新增对白节点，涵盖Josie新剧情、怀孕分支、商城与其他新增角色内容；同步任务、地点、人物资料、界面和26条新短信及8条回忆目录提示，移除78个失效对白节点。全部37256个有效中文对白ID与官方归档引擎对应，无孤立ID或非空原文遗漏；5个本体空白`extend ""`保持无译文，不计作新增对白。详见`version_migration_8194.json`。

  短信会话沿用8194原生双向气泡、图片点击与滚动结构，在格式标签和角色变量插值之前翻译完整消息；旧文本回调仅在中文语言下启用，修复切回英文后继续显示中文的问题。官方归档引擎已验证英文→中文→英文切换并检查中英短信截图；隔离映射测试覆盖63条短信与340条映射。
  台账迁移只保留ID和英中内容摘要均不变的历史审读项；新增翻译不计作7944历史审读覆盖。验证范围为隔离Ren’Py compile/lint、官方节点清单、UI字符串差集、结构/占位符、术语/句式/间距及台账完整性。未逐场游玩验收，未改README、未构建RPA或发布Release。
  上传前复检：344个翻译文件结构检查、2027条句式基准、全部登记术语、间距、63条短信映射、6项审计工具测试及台账完整性均通过；台账40514组英中对应、37876条指纹匹配的历史审读项、0陈旧或缺失文件，并启用`--require-sources`核对本地源证据。重新同步译文至8194官方归档副本，compile/lint及短信中英切换执行通过，37256个对白ID、源码路径、行号和顺序再次核对一致。lint仅保留本体配置建议。`CONTRIBUTING.md`的目标版本已同步8194；本轮上传的是翻译源码，不是Release安装包。

### 2026-09-13

- **背包与PC物品名一致性排查（第一百批）**：逐条比对 `res/meta/prop`（背包）与 `src/mini/pc`（PC 购物清单／商店）的全部物品名，修正 6 处：`The Drilldo "Fuck-Hammer"` 的 PC 条目由“假阳具“操锤””统一为“钻头阳具“操锤””；`UltraVibe 2000` 的 PC 条目由“超振棒2000”、背包条目由“超感振动2000”统一为英文型号 `UltraVibe 2000`，与任务提示和 jen10 对白一致；PC 购物清单的 `Sex Doll "Dirty Harold"`、`DarthMoan`、`BAD MONSTER` 三项补回“- ”项目符号。其余 BAD MONSTER、Dual Sybian、夜光肛塞、Electro Clit、末日巨屌、女兽人等名称已一致。台账两个文件已刷新指纹，`extracted_language_review.json` 追加 6 条记录。另按外部并发定稿，日记英文括注最终为加粗标记内的“坏怪物（Bad Monster）”，台账与句式基准随之刷新。
- **电脑密码英文校验与提示更正（第九十九批）**：按用户确认，`Sticky` 指电脑右下角贴的标签，改为“便利贴”，不再误译成饼干类线索；两台电脑的密码坚持英文校验：Jenny电脑只保留英文攻略写法 `BAD MONSTER`→`BADMONSTER`，Anon电脑只接受 `cookies`／`COOKIES`，中文译名不再作为密码。Jenny日记两处 `BAD MONSTER` 补英文括注“（Bad monster）”，让玩家在日记里看到实际密码；`anon_pc_jenny_laptop.rpy` 已用 old-new 补入 `Homework→家庭作业`、`Photos→照片`。桌面 `app.name` 与运行提示仍由 `hint_translations.rpy` 覆盖（这两处不走 strings 替换表），`check_input_code_aliases.py` 28 项断言覆盖英文/中文边界、提示与应用名切换。
- **两台电脑密码提示与应用名运行时文本修复（第九十八批）**：核实两台电脑的提示都是编译数据属性：Jenny电脑 `prop.jenny_laptop.hint = 'My favorite toy ;)'`、Anon电脑 `prop.anon_pc.hint = 'Sticky'`；桌面图标和普通窗口标题直接显示 `app.name`（如 `Homework`、`Photos`），都不经过 `translate strings`。`tl/zh_hans/hint_translations.rpy` 扩展为运行时文本覆盖：中文下提示分别为“我最喜欢的玩具 ;)”和“便利贴”（Anon 提示按用户手改定为“便利贴”，对应 anon_sticky 密码提醒道具），电脑应用名按设备覆盖为“家庭作业”“照片”“回收站”等；其他语言按反向映射恢复英文。`tl/zh_hans/extracted/anon_pc_jenny_laptop.rpy` 补入 `Homework→家庭作业`、`Photos→照片` 两条 strings 条目，供仍走 `__()` 的窗口标题使用。`tools/check_input_code_aliases.py` 扩到 27 项，新增两台电脑提示与应用名的中英切换断言；`input_codes.md` 已记录该机制。
- **Anon电脑登录谜题提示与别名修复（第九十七批）**：游戏本体 `saga/data/anon_pc.pyc` 中 Anon电脑的登录密码是 `cookies`，提示是 `Sticky`；提示是运行时数据属性，不经过 Ren'Py 字符串翻译表，所以此前界面只能显示“密码提示：Sticky”。新增 `tl/zh_hans/hint_translations.rpy`：在 `zh_hans` 下把 `prop.anon_pc.hint` 覆盖为“黏手的小甜饼”，切换到其他语言或读档时恢复数据原值。扩展 `tl/zh_hans/input_code_aliases.rpy`：别名映射从硬编码 Jenny电脑改为按 `(设备 ref, 原校验键)` 分组；Anon电脑新增 `饼干`／`曲奇`／`小甜饼`／`甜饼干`／`黏手的小甜饼`，英文 `cookies`／`COOKIES` 仍按原大小写归一化校验。`tools/check_input_code_aliases.py` 扩到 27 项，覆盖两套设备隔离、中文别名、原文输入、错误输入与提示中英切换。`translation_context/input_codes.md` 已补充 Anon电脑行与运行时提示翻译规则；README 未改，未构建 RPA，未进行场景游玩验证。
- **道具与任务全文双语复审（第九十六批）**：完成 `res/meta/prop`（455）与 `res/meta/step`（732）逐条英中对照通读，共修正 12 处。道具：三处对白内 ASCII 转义引号改中文全角引号（`in-depth`／`For internal use only`／`mind wipe serum`）；`putting down skank ass hoes` 补句末句号；`cone-shaped plug for anal insertion` 由三重“的”直译改“会在黑暗中发光的锥形肛塞”；性爱娃娃描述补顿号；“流行的电池供电振动阴蒂刺激器”压缩为“热门电池振动阴蒂刺激器”。任务：`in the afternoon [wait]` 与 `[wait] in the [when]` 的时间变量顺序改为中文自然顺序；英国口音那句理顺为“和 Debbie 快活时背景里那些英国口音”；恢复被全角冒号破坏的 ASCII 表情 `D:`；“那个鸡的事情”改“那个变鸡的效果”。台账 prop／step method 升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 12 条记录。
- **共享界面批次（第九十五批）**：完成 `base_box/common_box`（308）与 `base_box/screens_box`（108）逐条英中对照复审，common_box 修正 13 处：`Statement:`／`Tag:`／`Attributes:`／`Transforms:`／`Behind:`／`Transition:`／`Channel:`／`Audio Filename:`／`The Sync ID is:`／`Could not download file list:`／`An error has occured:`／图形错误提示／`Translation identifier:` 的中文半角冒号统一为全角；`[tl.filename]:[tl.linenumber]` 的文件名:行号分隔符保持半角。screens_box 按键／手柄说明无需改动。台账 2 个文件 method 升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 13 条记录。
- **日记与图鉴全文双语复审（第九十四批）**：完成 `extracted/jenny_diary`（294 对）与 `extracted/lewd`（225 对）全文逐条英中对照通读，共修正 11 处。日记：`all over her face` 去掉多出的“浑身”，恢复句首 aqua／size 标记顺序。图鉴：`getting a handjob` 由“被手淫”改“被她打手枪”；`reach lower` 由“向下伸展”改“把手往下伸”；`Make a mess` 由“把房间弄得一团糟”改“弄得到处都是”；`watching porn` 由“看黄片”统一“看色情片”；`Join Jenny in the shower` 由“加入淋浴”改“共浴”；`Repeat` 由“再次”改“重温”；`Climb into bed with` 改“爬上……的床”；`pizzeria` 由“比萨店”统一“披萨店”。台账两个文件 method 升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 11 条记录，`sms_fix` 依赖指纹同步。
- **界面／道具／任务大文件扫描与术语统一（第九十三批）**：对 `base_box/common_box`（308）、`base_box/screens_box`（108）、`res/meta/prop`（455）、`res/meta/step`（732）、`src/mini/pc`（77）共 1680 对做同源句漂移、英文残留、未翻译同形和目标一致性扫描，修正 5 处：`mini/pc` 的 Orcette 商品由“兽人娘”改“女兽人”，与 prop 道具统一；`Dual sybian` 由“双人震荡机”改“双重Sybian”，与 prop 统一；`step` 的法语 `bicyclette`／`Fromage` 两处去掉与句内译义重复的括注。月份名、June、Ren'Py 引擎令牌、按键名和 `%B/%m` 日期占位符按既有规则保留英文；`Failout 3`、`Never-Life 3` 等用户手改继续保留。`extracted_language_review.json` 追加 5 条记录。另更正：`src/mini/atm` 的 `Interest` 源界面紧跟固定“2%”，确认是利率；此前第九十批外的扫描曾误改为“利息”，现恢复“利率”并刷新台账与句式基准。
- **extracted 动态片段小文件批次（第九十二批）**：完成 `anon_pc_jenny_laptop`、`cocktail_donut_garden_serum`、`ex_tv_television_menu_view_wind`、`game_seed`、`gui_wip_lewd_catalogue`、`mesg`、`pom_lang` 共 7 个文件、112 对逐条英中对照复审，修正 1 处：Jenny 电脑里的主播用户名 `xX~热辣小猫69~Xx` 回归 `xX~HOTKITTY69~Xx`，与 `mini/pc` 直播资料一致。用户手改的 `Failout 3→妇射3`、`Never-Life 3→没条命3` 保留；`angle speed` 作为 namedtuple 字段保留源键，`Krüger／Rodríguez`、`娥眉月`、`Outlood邮箱`、短信与月相文本均与既有定译一致。台账 7 个文件 method 升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 1 条记录。
- **角色资料／地点专名批次（第九十一批）**：完成 `base_box/sets`（179）、`res/meta/sets`（6）、`res/meta/cast`（44）共 229 对逐条英中对照复审，无需改动。Hillside Mall→山畔商场、Rusty Angus→锈牛酒吧、Glazies→糖霜甜甜圈店、Planet Thiccness→丰满星球、Cosmic Cumics→宇宙漫画、Consum-R→购乐百货、Pink→粉色诱惑、Ara Ara→啊啦啊啦、Raven Hill→渡鸦山等地点专名，以及角色称号、随机路人和人物简介均与术语表、角色设定及审计基准一致。台账 3 个文件 method 升级为 `bilingual_scene_read`。
- **GUI／小游戏界面批次（第九十批）**：完成 `gui/hud`、`gui/inv`、`gui/tel`、`mini/pc`、`mech/shop` 共 5 个文件、121 对逐条英中对照复审，8 处修正：`mini/pc` 中兽人主题商品 `The Orcette` 由误译“兽耳娘／兽娘”统一“兽人娘”；两处对话引号与 `Fuck-Hammer` 商品引号由 ASCII 转义引号改中文全角引号；`butt plug` 由“肛门塞”统一“肛塞”；`The Doom Dong` 补回列表项目符号；`gui/tel` 的 `Size: ???` 由“大小：……？”改“大小：？？？”。其余 HUD、物品栏、手机、商店借阅／购买分支、成人商店与直播电脑界面逐条核对无误；`BAD MONSTER` 输入码继续依赖 input_codes 的双写法兼容，不改动代码逻辑。台账 5 个文件 method 升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 8 条记录。
- **菜单／功能／小游戏小文件批次（第八十九批）**：把 33 个旧 `chinese_function_batch_read` 文件与 13 个无 method 但有翻译载荷的钩子／界面文件合并为一批，逐条英中对照复审，共 46 个文件、约 200 对，修正 10 处：`sex_speed_control.rpy` 的速度 UI 七条译文把字面 `\uXXXX` 转义还原成“慢一点／快一点／慢／稍慢／标准／快／动画速度：”；`mini/atm.rpy` 的 `Interest` 由“利率”改“利息”；`mini/menu.rpy` 女体盛介绍的 `positively rigid with excitement` 由“欲罢不能”改“兴奋得硬起来”，补回成人双关；`tech/inv.rpy` 的内心独白补回全角括号。其余菜单、存档、设置、团队、小游戏说明、语言钩子、开发中提示、音效等逐条核对无误。台账 46 个文件 method 统一升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 10 条记录。
- **jen_baby 全文双语复审与同源句收敛（第八十八批）**：完成 jen_baby（929 对逐条英中对照）复审，45 处修正：多处 `Heh,` 由“嘿／嘿嘿”统一“呵，”；`Hehe!` 由“呵呵！”改“嘿嘿！”；多处 `Aww` 由“啊／噢／哇”统一“哎呀”；两处 `Yeah, okay.` 统一“嗯，好吧。”；`O-kay.`／`O-okay.` 统一“好、好吧。”；`Uh huh.` 由“嗯嗯。”改“嗯哼。”；`I'm sorry?` 由误译“这……我很抱歉？”改反问“你说什么？”；两处 `Can I get you something?` 统一“要不要我给你拿点什么？”；`NGGHHH!!!`／`HNNGGG!!!` 三处按全库多数统一“嗯啊啊啊！！！”；`Om nom nom` 家族统一“嗷呜嗷呜（嗷呜）”；`*Mumbles incoherently*` 统一“*含糊不清地嘟囔*”；直播呼语 `boys` 由“兄弟们”改“小伙子们”。标点与称谓：结巴“我-我们／是——是的／那——那是／真——真的吗”改为顿号；“不应该—”补成“——”；`Yes, ma'am.` 对 Debbie 改“是，夫人”；`all of them` 由“全都想要”改“全都用过”；`Good lord` 改“老天爷”；`Uh oh` 改“糟糕”；`Sheesh` 补“天啊”；`Are you still mad?`、`is driving you crazy?` 各自同形。台账 jen_baby 升级为 `bilingual_scene_read`，`sentence_patterns.json` 新增 17 条登记写法，`extracted_language_review.json` 追加 45 条记录。
- **deb26 全文双语复审与同源句收敛（第八十七批）**：完成 deb26（858 对逐条英中对照）复审，44 处修正：四处 `Alright.` 统一“好吧。”；两处 `Y-yeah.` 统一“是、是啊。”；四处 `Aww, sweetie.` 与其余 `Aww` 统一“哎呀”；三处 `Hehe!` 由“呵呵！”改“嘿嘿！”；`Hehe, sweetie!!` 按句首规则作“呵呵，亲爱的！！”；三处 `*Snort*` 统一“*噗嗤*”；两处 `Heh!` 统一“呵！”；两处 `HNNGGG!!!` 统一“嗯啊啊啊！！！”；`*Yawn*` 统一“*哈欠*”；两处 `That's right.` 统一“没错。”；两处 `That was weird.` 统一“真奇怪。”；两处 `Yes, please.` 统一“好的，谢谢。”；两处 `Mhm.`／`Mhmm.` 分别统一“嗯。”／“嗯哼。”；五连叹号 `！！！！！` 收敛为三连。语气与指代修正：`do her real good` 由“狠狠肏舒服”改“让她爽上天”；`Holy crap` 由“天啊”改“我靠”；补回 `Heh, sweetie...` 与多处 `Heh,`／`Aww` 的语气词；`*Ahem*` 由“清嗓子”改“咳咳”；`Mm.` 由“唔……”改“嗯。”；Titomi 自述“还配着这么一对漂亮得不得了的奶子”，不再用第三人称“她那对”。台账 deb26 升级为 `bilingual_scene_read`，`sentence_patterns.json` 新增 18 条登记写法，`extracted_language_review.json` 追加 44 条记录。
- **deb_baby 全文双语复审与同源句收敛（第八十六批）**：完成 deb_baby（773 对逐条英中对照）复审，33 处修正：三处 `Oh, hey, sweetie!` 统一“哦，嘿，亲爱的！”；三处 `Heh.` 统一“呵。”；两处 `Hehe!` 由“呵呵！”改“嘿嘿！”；`Aww.` 由“哎——”改“哎呀。”；`Sheesh!` 改“天啊！”、`Sheesh.` 改“真是的。”；`Oh, holy crap!` 由“天啊！”按规则改“我靠！”；`You want some?` 两处统一“你想尝尝吗？”；`Oh, wow!` 两处统一“哦，哇！”；`Oh, really?` 保留全库多数的“哦，真的吗？”；`Thank you.` 两处统一“谢谢。”；`I love you so much!` 两处统一“我太爱你了！”；`What?` 两处统一“什么？”。语境修正：“是好事发生了”改“是有件大好事”；“给你做早餐”改“给你做饭”；调情语境的 insatiable 由“贪得无厌”改“贪心”；`settled` 由“应付过去了”改“定下来了”；泛指 `Babies` 改“孩子”；“拍照留证”提前泄底改“拍照了吗”；陈述句“你最近怎么这么黏人？”改“你最近真黏人。”；“你和孩子”改“孩子的事”；“以后非得宠上天不可”补主语改“我非得把你们宠上天不可。”；`With Jenny.` 改“还有 Jenny 陪着”；`moral support` 由“陪着壮胆”改“精神支持”；“一个人没人管”改“一个人待着”；`quality time` 由“好好相处”改“美好时光”；补回 `Aww` 的“哎呀”语气词。台账 deb_baby 升级为 `bilingual_scene_read`，`sentence_patterns.json` 新增 16 条登记写法，`extracted_language_review.json` 追加 33 条记录。
- **deb_tv 全文双语复审与拟声／拆句收敛（第八十五批）**：完成 deb_tv（765 对逐条英中对照）复审，79 处修正：20 处 `Heh` 系笑声按基准收敛“呵／呵，”，其中独立 `Heh!` 从“嘿嘿！”改“呵！”，`Heh.` 从“嘿。”改“呵。”；五处 `Hehe!` 中“嘻嘻！”统一“嘿嘿！”；`*Ahem*` 三处“嗯哼／咳嗯／咳”统一“*咳咳*”；`*Snort*` 由“*嗤笑*”改“*噗嗤*”；三处长音 `*Sluuuuuuurp*` 统一“*吸溜——*”；`Nom.` 两处统一“啊呜。”；`Mhmm.` 一处“嗯嗯”改“嗯哼。”；`Mm.` 一处“唔。”改“嗯。”；`O-kay.` 由“好-吧。”改“好、好吧。”；十六处 `HNNGGG!!!`／`NGGHHH!!!` 按全库多数统一“嗯啊啊啊！！！”并去掉两处四连叹号；四组 `Here it...`／`... Comes!!` 统一“就要……／……来了！！”，不再重复“要射／要来了”；六处 `Y-yeah, okay.` 统一“好、好吧。”；三处 `Just like that.` 统一“就这样。”；三处 `Oh, wow!` 统一“哦，哇！”；两处 `Okay, sweetie.` 统一“好的，亲爱的。”；两处 `Thanks, Debbie.` 统一“谢了”；两处 `Well, yeah...` 统一“嗯，是啊……”；两处 `Heh, that tickles!` 统一“呵，好痒！”；`Hello?` 两处统一“有人吗？”；`That's my good boy.` 五处统一“这才乖嘛。”。语境修正：`Why don't you...` 邀请改“过来坐我腿上吧？”；“把它夹在我胸间”改“再让我用胸夹一次”；`Tell me something I don't know.` 改“这还用你说。”；`mounds` 补作“完美的双峰”；`look at all this` 改“看看这些”；`Best. Landlady. Ever.` 改“最好的房东。没有之一。”；`runs in my family` 改“家族遗传”而非“传统”；调情语境 `naughty boy` 改“小坏蛋”；菜单 `Ask for a hand.` 由“求助”改“用手帮我”。其余保留按语境区分的 `Yeah.`、`Yes.`、`Me too!!` 差异。台账 deb_tv 升级为 `bilingual_scene_read`，`sentence_patterns.json` 新增 27 条登记写法，`extracted_language_review.json` 追加 79 条记录。
- **ano15 全文双语复审与应声词收敛（第八十四批）**：完成 ano15（756 对逐条英中对照）复审，40 处修正：两处 `Heh!` 由“哈！／嘿！”统一“呵！”；一处句尾 `Heh.` 由“嘿嘿。”收敛“呵。”；十五处 `Heh,` 由“嘿，／呃，／呵呵，”，统一“呵，”并补回一处漏掉的笑声；三处独立 `Hehe!` 与一处 `Hehe.` 由“呵呵”改“嘿嘿”；`Alright, alright!` 统一“好了，好了！”；两处 `Y-yeah, okay.` 由“是、是，好。”改“是、是，好吧。”；`Yeah, okay.` 三处统一“嗯，好吧。”；`Good lord!` 两处统一“老天爷！”；两处 `Alright.` 统一“好吧。”；同场景 `Okay.` 统一“好。”；两处 `See, I told ya!` 统一“瞧，我早告诉过你吧！”；两处 `I can't believe we're doing this.` 统一“真不敢相信我们真要做了。”；两处 `Huh?` 按“突发震惊／没听清”区分为“啊？／嗯？”；`Oh, gawd!`／`Oh gawd!`／`OH MY GAWD!` 三处连续呼应统一“哦，天哪！”并补全逗号；高潮惊呼 `AHHH, JESUS!!!` 按全库规则改“啊！！！天哪！！！”；两处拆词拼接去掉重复前导破折号，避免游戏内显示“————”；被点名后的 `Yeah?` 作“嗯？”，回应感叹的 `Yeah?` 保留“是吗？”，按语境区分。其余核对无误：夏日镇、Eddie 保留、Obi-Wan、capisce／capicola 意大利语保留＋全角括号、`*Gulp*`→*咽口水*、`*Sigh*`→*叹气*、`*Snort*`→*噗嗤*、`champ`→冠军、`Attaboy`→好样的。台账 ano15 升级为 `bilingual_scene_read`，`sentence_patterns.json` 新增 12 条登记写法，`extracted_language_review.json` 追加 40 条记录。另同步两处链式台账：mar_couch_noon2a_80861fc6 确定为“天啊，你的鸡巴用起来真棒！”，mar_dark 对 ano15 的依赖指纹随本轮刷新。
- **665 对档双语复审与拟声／产品名收敛（第八十三批）**：完成 deb23（665 对逐条英中对照）复审，18 处修正：七处 `{i}*Ahem*{/i}` 由“*清嗓子*”统一“*咳咳*”；两处 `Aww` 统一“哎呀”；`bum bum cream` 由“屁屁霜”改“Bum Bum润肤霜”（与全库 6 处品牌写法一致）；`Holy crap` 由“我操”改“我靠”；两处口交喉音 `*Glllck*` 由“*咕啵*”改“*咕噜*”；一处独立 `Hehe!` 改“嘿嘿！”；`Oh, really?` 两处同形；`I’m not hiding.` 两处同形；五处 `Really?` 统一“真的？”。其余核对无误：Raven Hill→渡鸦山、Cupid／Kassy 店员线、泳装试衣间整段、`That’s my boy`→“这才对嘛”、`*Snort*`→*噗嗤*、`*Gulp*`→*咕咚*、`*Sluuuuuuurp*`→*吸溜——*、`*Bells jingle*`→*门铃叮当*、菜单项 Conservative.→“保守”。台账 deb23 升级为 `bilingual_scene_read`，`sentence_patterns.json` 新增 5 条登记写法，`extracted_language_review.json` 追加 18 条记录。
- **mar_couch 全文双语复审（第八十二批）**：mar_couch 共 636 对已 1–636 全部读毕并逐条对照（上一轮的“部分”已完成）。本轮合计 35 处修正：两轮分别处理应声词／破折号（`Sheesh`／`O-oh`／`Hehe`／`Hehehe`／`YES!!!`／`Mhmm`／`Heh`／连字符结巴／`Aww,`／三连与四连破折号）与全篇用词（`Dang`→我去、`Man,`→天啊、三处 `SOGOOD…` 统一、`NGGHHH` 去“嘎”、“说真的，亲爱的？”、“好啊，麻烦你了！”、`Oh, Jesus`／`AHH, GAWD`→天哪、“这他妈什么人啊！”、“你的身体摸起来真棒”、六处 `Yeah?` 统一“是吗？”）。另顺带修正 mel_office 的“操————！！！”→“操——！！！”（全库唯一一处四连破折号）。核对无误：`The Falsettos`→《假声》、`horizontal pizzica`→“横着做披萨”、`champ`→冠军、`Attaboy`→好小子／好样的、棒球解说与性爱交错的三段场面、*Gulp*／*Phew*／*Sigh*／*Whistles* 等拟声。台账 mar_couch 升级为 `bilingual_scene_read`，`sentence_patterns.json` 新增相应登记写法，`extracted_language_review.json` 追加两轮共 35 条记录。
- **viv04 全文双语复审（第八十一批）**：viv04 共 630 对已 1–630 全部读毕并逐条对照（上一轮的“部分”已完成）。本轮合计 19 处修正：五处法语原句由整句汉化改回“保留法语＋全角括号释义”（`Ce serait ennuyeux...`／`Tu es mon héros!`／`Très bien!`／`Non`／`Tu me sauves la vie!`）；两处 `What happened?` 统一“怎么了？”；两处 `Pfft, yeah right.` 统一“切，才怪。”；两处 `Oh, I’ve seen it plenty of times.` 与两处 `Tiny, eh? That’s too bad.` 分别同形；两处 `Heh,` 由“嘿嘿”统一“呵，”；两处 `Hehe,` 与一处 `Hehehe!!` 按位置约定改“呵呵，／嘿嘿嘿！！”；两处连字符结巴改顿号；两处 `Pfft` 统一“切”；一处 `Aww,` 统一“哎呀，”。其余核对无误：Bonjour／Merci beaucoup／Oui／Voila／show_lang 行、Roxxy 的啦啦球与州冠军赛线、Jenny 要价五百美元、Jenny–Roxxy 的互夸与“hung like a horse”、*Ahem*→*咳咳*、*Sigh*→*叹气*、“Oh. My. God.”→“我。的。天。”等既有规则一致。台账 viv04 升级为 `bilingual_scene_read`，`sentence_patterns.json` 新增 4 条登记写法，`extracted_language_review.json` 追加相应记录。
- **559 对档双语复审与应声词收敛（第八十批）**：完成 deb_mall（559 对逐条英中对照）复审，30 处修正：九处 `Heh,` 统一“呵，”；两处 `Aww,` 统一“哎呀，”；`O-oh, right.` 两处同形；四处连字符结巴按顿号收敛；`naughty boy` 调情语境改“小坏蛋”；“但我很高兴发生了”补全为“事情变成了这样”；`you hush` 改“你少说两句”；`If you say so.` 两处同形；`caught up in the moment` 统一“一时冲动”；独立 `Hehe.`/`Hehe!` 改“嘿嘿”；`Really?` 三处统一“真的吗？”；`Alright.` 四处统一“好吧。”；`Y-yeah, okay.` 四处统一“好、好的。”；`Mmm.` 统一“嗯。”；`Eugh` 与 `Ugh` 区分作“呕”。其余核对无误：Raven Hill→渡鸦山（本文件 6 处一致）、Consum-R→购乐百货、Cupid→丘比特、Cosmic Cumics→宇宙漫画店、Bum Bum 润肤霜保留品牌、无骨牛小排／慢炖锅等生活用词、*Gulp*→*咕咚*、*Ahem*→*咳咳*、*Phew*→*呼*。台账 deb_mall 升级为 `bilingual_scene_read`，`sentence_patterns.json` 新增 7 条已登记写法，`extracted_language_review.json` 追加 30 条记录。
- **490 对档双语复审与昵称／拟声收敛（第七十九批）**：完成 deb13（490 对逐条英中对照）复审，15 处修正：“我可怜的宝贝”两处统一；拖长的 `Yeeeaaah` 改“是啊——”；两处 `Aww` 统一“哎呀”；内心话“才能解决”两处同形；`You know what?` 两处统一“这样吧。”；`Heh, awesome.` 改“呵，漂亮。”；`Are you sure there’s nothing you can do?` 两处同形；`*Muah*` 统一“*啵*”；`Riiight.` 改“哦——是啊。”；`Mhmm.` 改“嗯哼。”；两处独立 `Hehe!` 改“嘿嘿！”。其余核对无误：jump pack→应急启动电源、SAGA汽车经销商、DTF M0M 车牌保留、八千美元报价、Josie 私自延长保修整段、修车工 Jiang 的口音与黄色双关、曲奇街240号、*Ring*／*Gasp*／*Ahem* 等拟声。台账 deb13 升级为 `bilingual_scene_read`，`sentence_patterns.json` 新增 5 条已登记写法，`extracted_language_review.json` 追加 15 条记录。
- **473 对档双语复审与应声词收敛（第七十八批）**：完成 mel02（473 对逐条英中对照）复审，25 处修正：五处连字符结巴按顿号收敛；六处 `Heh,` 由“嘿”统一“呵”；`creep` 由“白痴”改“变态”；`I just need a minute` 由“冷静一下”改“缓一缓”；两句“在整个学校面前上台”改为“不敢在全校面前上台”；`*Hic*` 一处由“*呃*”改“*嗝*”；两处 `Aww,` 统一“哎呀，”；同源句 `Hey, it’s about time!...` 两处同形；斜体代词后多余空格删除；`Not if I replace it with a fake.` 改陈述句；`Holy crap` 由“我操”改“我靠”；“我希望你没偷来什么的”改“希望你不是偷来的。”；四处 `Really?` 统一“真的？”；三处 `Huh?` 统一“哈？”。其余核对无误：sugar→甜心、World of Orcette→《兽人世界》、bourbon→波本威士忌、卡拉OK与假吉他换真吉他桥段、*Sigh*／*Cough* 等拟声。台账 mel02 升级为 `bilingual_scene_read`，`sentence_patterns.json` 新增 4 条已登记写法，`extracted_language_review.json` 追加 25 条记录。
- **471 对档双语复审与同源句收敛（第七十七批）**：完成 tor02（471 对逐条英中对照）复审，并在 jen_gfe 顺带收敛 2 行，共 15 处修正：`Alright.` 三处统一“好吧。”；`Yeah.` 两处统一“是啊。”；Erik 复述 `vari-what` 由“变什么”改“渐进什么”；三处连字符结巴按顿号收敛；两处 `Heh,` 由“嘿”统一“呵”（并回头把 jen_gfe 的 `Heh, whatever.` 两行一并改为“呵，随你怎么说。”）；`Oh my god` 两处统一“天哪”；`I didn’t go to all this trouble to not collect her glasses` 的双重否定重写为“可不是为了不拿她的眼镜”；`Uh oh` 由“哎呀”改“糟糕”；“丑得惊为天人”改“丑得惊人”。其余核对无误：Okitatron眼镜／varifocal→渐进镜片／fract→分形、Tori 记不住的助手名、Judith 的眼镜交易与照片桥段、X 光眼镜与“智人平均值”桥段。台账 tor02 升级为 `bilingual_scene_read`，`sentence_patterns.json` 新增 6 条已登记写法（含 `Heh,` 基准），`extracted_language_review.json` 追加 15 条记录。
- **449 对档双语复审与应声词／同源句收敛（第七十六批）**：完成 jen26（449 对逐条英中对照）复审，15 处修正：`Aww...` 由“哦……”改“哎呀……”；`being so chill` 由“没把事情闹大”改“这么大度”；两处 `Really?`／`R-really?` 统一“真的／真、真的”；`Ugh, fine.` 按全库统一“呃，好吧。”；`Eww, don’t call it a date` 句式理顺；`We used to go see lots of movies` 不再提前说出 Jenny 下一句的“小时候”；内心话 `Oh, it’s almost time for my date with Jenny.` 两处同形；`Eugh...` 改“呕……”（与 Ugh 区分）；四处 `Hahahaah!` 统一“哈哈哈！”；`I err...` 语气填充不加逗号；`B-but` 结巴改顿号；`Ugh...` 由“真是的”改“呃……”；两处 `Oh my god, oh my god, OH MY GOD!` 统一“天哪…”。其余核对无误：Zana 的签名骚扰线与 Jenny 的毒舌、影片 title 《完美贱人》与 `Blue Ninja Lollipop Girl`、*Gulp*→*咽口水*、性爱 `*Gasp*`→*喘息*、`What the hell?`→“搞什么鬼！”、`Sheesh`→“真是的”等既有规则一致。台账 jen26 升级为 `bilingual_scene_read`，`sentence_patterns.json` 新增 10 条已登记写法，`extracted_language_review.json` 追加 15 条记录。
- **428 对档双语复审与呻吟／应答词收敛（第七十五批）**：完成 deb25（428 对逐条英中对照）复审，16 处修正：`What hasn’t gotten into me` 原译把意思反了，改“倒不如说，还有什么没进到我身体里。”；`But I just can’t-` 不再补出“忍不住了”；`landlady` 两处按 terminology 统一“房东太太”；`Ahh!!`／`Oh!!!`／`Gaaahhh` 呻吟句统一“啊”；`Heh.` 由“呵呵”改“呵”；`Mhmm.` 三处由“嗯”改“嗯哼”；`Wow.` 由“哇哦”改“哇”；两处 `Aww,` 统一“哎呀，”；`was I?` 去掉重复追问；`Y-yeah` 按结巴规则改顿号。其余核对无误：*Sigh*→*叹气*、*Gulp*→*咽口水*、*Whimper*→*呜咽*、*Crash*→*哐当*、language!→“注意言辞！”，Hym／lsd 色情片台词与 Debbie 现实内心独白两条线区分清楚。同时把 style_guide 的 `Ugh` 规则细化为“默认‘呃’，自责、无奈长叹可用‘唉’（同段一致）”，以容纳本文件的自责段落。台账 deb25 升级为 `bilingual_scene_read`，`sentence_patterns.json` 新增 5 条已登记写法，`extracted_language_review.json` 追加 16 条记录。
- **395 对档双语复审与单复数／结巴收敛（第七十四批）**：完成 mar_baby（395 对逐条英中对照）复审，27 处修正：`How are you feeling?` 三处统一“你感觉怎么样？”；`not really` 由“不太有感觉”改“好像没有”；`strong stomach` 由“胃口好”改“肠胃好”；`Y-you’re naked.`／`Y-yeah, okay.` 按结巴规则收敛；`Heh,` 统一“呵，”、独立 `Hehe!` 统一“嘿嘿！”；`godchildren` 三处由“教子们”改“教子和教女”（双胞胎一男一女）；“我们孩子们”去病；“我是教父Anon”改“我是你的教父，[saga.cast.anon]。”；他／她／他们三组同源句同形；`eh?!` 的“呃？！”改“对吧？！”；`if you’re up to it` 由“有空”改“有精力”；`Oh my god,` 补逗号；“watch your fuckin’ mouth”的“他妈的”移回“嘴”上；`cocksucker` 两分支统一“叼鸡巴的”；`You got it, boss` 按 Maria 身份改“包在我身上，老板娘。”；`Hi, [saga.cast.maria].` 四处统一“嗨”。其余核对无误：champ→冠军、cannoli→意式奶油甜馅卷、capisce→capisce?（懂了没？）、ward chart→病房表、单胎／双胎分支代词全程对应。台账 mar_baby 升级为 `bilingual_scene_read`，`sentence_patterns.json` 新增 7 条已登记写法，`extracted_language_review.json` 追加 27 条记录。
- **393 对档双语复审与截断／结巴收敛（第七十三批）**：完成 jos01（393 对逐条英中对照）复审，10 处修正：`Hmm,` 与 `Uh huh.` 撞写法，改“嗯，你说送货？”；`Gotcha.` 两处统一“懂了。”；回答“有没有能合租的人”的 `No.` 由“不。”改“没有。”；`You’re not going to help me, are you?` 两处统一；`W-what the-` 由“什——什么情况——”改“什、什么——”（结巴用顿号＋不补出被截断的“情况”）；`this, the most holy of times` 去掉增补的“一年中”；Josie 的 `Grr,` 由“唔”统一“啧”（她本文件三处均为“啧”）；`I really need this for my-` 不再补出“送外卖”；`N-no, sir.`／`O-okay.` 按结巴规则改顿号。其余核对无误：Yoo 的 `J-Ro`／`J-Lo`、`Freetwood Panhandrer`／`Fleetwood Panhandler`、`poor boy`→穷小子、TPS 报告、T字带凉鞋、纸牌接龙／蜈蚣／俄罗斯方块／扫雷、`Hattori Hanzō` 保持英文、《上古卷轴V：天际》引用、三头猴与 Yoshi 的职场闹剧均与 terminology 一致。台账 jos01 升级为 `bilingual_scene_read`，`sentence_patterns.json` 新增 7 条已登记写法，`extracted_language_review.json` 追加 10 条记录。
- **388 对档双语复审与同源句收敛（第七十二批）**：完成 jen10（388 对逐条英中对照）复审，25 处修正：玩具欠账句两处统一；`Umm, hello?!` 两处统一“喂？！”；`Yup.` 三处统一“嗯。”；`Well, go and get it!` 两处统一“那就去拿！”；`Here.` 两处统一“给。”；`Ugh` 两处由“唉／啊”改“呃”；`Whatever.` 两处统一“随便吧。”；`I uhh...` 四处统一“我呃……”（英文是语气填充，不加顿号）；`What are you-` 保留截断“你这是在——”；`O-oh.` 两处统一“哦……”；`Hehe,` 句首引语按全库位置约定统一“呵呵，”（独立 `Hehe!` 仍作“嘿嘿！”）；`Eugh` 与 `Ugh` 区分统一“呕”；`H-hey` 两处按结巴规则作“嘿、嘿”；`Oh my god` 补回逗号；`N-not` 改“才、才”；`Yeah right` 由“是啊”改“得了吧”（反讽而非附和）；`Grr!` 由“啊啊”改“哼！”（低吼，非呻吟）；电动玩具拟声由“*滋~滋~*”改“*嗡嗡嗡——*”，与全库 `*Bzzt*→*嗡——*` 一致。其余核对无误：loser→废柴、Pink→粉色诱惑、UltraVibe 2000 保留英文、*Gasp*→*倒吸一口气*、*Sigh*→*叹气*、“他们说要找个大的”指直播观众、Grace 两段平行退出对白语气一致。台账 jen10 升级为 `bilingual_scene_read`，`sentence_patterns.json` 新增 12 条已登记写法，`extracted_language_review.json` 追加 25 条记录。
- **385 对档双语复审与同源句收敛（第七十一批）**：完成 ano09（385 对逐条英中对照）复审，9 处修正：`pump her full of too much` 由“灌得烂醉”收回“别又让她喝太多了”；`Hehe!` 由“呵呵”统一“嘿嘿”；`Yes, sir.` 由“明白，老板”改“是，老板”（与“Yes, sir!”的“遵命，老板！”配套）；`Not only...` 补回“不光”与另一版并列结构一致；`Lesson learned` 由“吃到教训”改“长教训”；`Hahahaah!` 两处统一“哈哈哈”；`I love the color.` 两处统一“我喜欢这个颜色。”；`let’s get crackin’ on those deliveries, eh?` 两处统一并补回“，嗯？”。其余核对无误：champ→冠军、capisce→capisce?（懂了没？）、Holy Mary, Mother, and Joseph!→“圣母玛利亚和圣约瑟在上！”、The Overcompensator→“过度补偿者”、The Blue Falcon／The Sapphire Stallion→“蓝色猎鹰号／蓝宝石种马号”、calzone→意式烤饺、Attaboy→“好小子”、*Gulp*→*咽口水*、Yes, ma’am.→“是，老板娘。”、fifteen percent off→“八五折”全篇一致；Tony 的 dismissive “嗐，甭提了！”与 ano14 同形，作为 Ah/Ahh 的许可变体记入 style_guide。台账 ano09 升级为 `bilingual_scene_read`，`sentence_patterns.json` 新增 4 条已登记写法，`extracted_language_review.json` 追加 9 条记录。
- **369 对档双语复审与敬称／感叹词分流（第七十批）**：完成 mar_dark（369 对逐条英中对照）复审，并在 deb_tv、ton_baby 补两处同源句，共 27 处修正。`ma’am` 按对象分流：mar_dark 四处由“遵命／是的，夫人”统一为“是，老板娘／是、是，老板娘”，与 ano09／ano10／ano11／mar_kitchen 一致——“夫人”只留给 Anon 对 Debbie。`C'mere you!` 两处统一“你小子过来！”；`That feels really good.` 三处（mar_dark 两处＋deb_tv 一处）统一“真舒服。”；`capiche?` 两处（mar_dark）与 ton_baby 两处恢复“保留意大利语＋全角括注”，不再整句汉化成“懂吗／懂了没”；`OH MY GAWD!` 两处统一“哦，我的天哪！”，`Oh, gawd, fuck me` 的“天啊”改“天哪”，Tony 的 `Man, I love this view!` 按既有规则改“天啊”；`Grr...` 由“啧……”改“哼……”；`give the kid a hard time` 由“欺负”改“为难”；`fucked her brains out` 由“人都快傻了”改“魂儿都飞了”；七处 `Y-yeah` 口吃按“结巴用顿号”收敛。其余核对无误：champ→冠军、cannoli→意式奶油甜馅卷、The Kidney Shifter→“移肾术”、*Whimpers*→*呜咽*；菜单 “Threeway?”→“要来三人行吗？”，同段“Not tonight.”由 jen_visit 的全局串表覆盖（Ren’Py 字符串翻译全局生效），无需在 mar_dark 重复登记。台账 mar_dark 升级为 `bilingual_scene_read`，`sentence_patterns.json` 新增 5 条已登记写法，`extracted_language_review.json` 追加 27 条记录。
- **366 对档双语复审与感叹词／拟声统一（第六十九批）**：完成 jen_gfe（366 对逐条英中对照）复审，8 处修正：`Ahh` 误作“啊哈”（`Ahh, fuck!`／`Ahh, that's it!`）改“啊，操！”“啊，就是这样！”；`{i}*Gulp*{/i}` 由“*咕噜*”改“*咽口水*”；`{i}*Snort*{/i} Zzz.`（熟睡）由“*哼鼻*”改“*鼾声*”；同源句漂移收敛——`Hehehe!` 嘻嘻嘻→嘿嘿嘿、`Okay, okay...` 好吧，好吧→好好好、`Yeah, me too.` 是啊，我也是→嗯，我也是（与该文件 merge2 同形）、`Heh, whatever.` 哼，随便吧→嘿，随你怎么说（与该文件 dawn_once 同形）。Cedric 相关 `lovey-dovey bullshit` 按用户指示保留原判。
- **感叹词词形分流（全库 15 处）**：`Aha!` 才是发现义的“啊哈！”（全库 5 处，保留）；`Ah／Ahh／Aah` 是呻吟、呼唤或感叹，此前 14 处被并入“啊哈”（ano15 三处、deb08、deb16、deb_tv、jos01 两处、jen_gfe 两处），统一改“啊”；deb_shower 被喘断的 `aahh` 作“啊啊”。规则同时写入 style_guide.md 与 terminology.md。
- **笑声写法收敛（全库 5 处）**：`Hahahaah!` 系列此前 4 处夹入“啊／啊哈”（jen_baby、jen_pool、jen10、jen26），统一为纯“哈”重复（与全库 140 余处同源写法一致）；ton_baby 的 `Aaahhh!`（`m_laugh` 大笑）由“啊哈！”改“哈哈哈哈！”；tor05 的“啊哈哈哈哈！”同步去掉“啊”。
- **`*Gulp*` 两分法（全库 30 处）**：按语境区分——紧张、迟疑的吞咽一律“*咽口水*”（把“*咕噜*”9 处、“*吞咽*”8 处、“*咕嘟*”5 处、“*咽了口唾沫*”2 处、语境误用的“*咕咚*”3 处收敛，含 jen_gfe）；真实吞咽声（口交吞精、带 `-m_drink` 的饮水）统一“*咕咚*”（deb_mall 三处、deb_shower 五处）；bar03 整口吞下的“*一口吞下*”与 deb23／mar_cook 既有的“*咕咚*”保留。全库不再出现“*咕噜*／*吞咽*／*咕嘟*／*咽了口唾沫*”四种写法。
- **遗留补记与台账修复**：jen24 上一批的跨行拆字玩笑未入账（`FUUUUCK...`／`... YYOOOUUUU!!`：“操——……”→“操你——……”、“……你！！”→“……妈的！！”），本批补记台账、`extracted_language_review.json`，并在 `sentence_patterns.json` 同步 2 条已登记写法；另修复 `sms_fix.rpy` 指向 `jenny_diary.rpy` 的过期依赖指纹。全套校验通过：台账 37954 条 0 过期／0 失效，间距 0，句式 1842 条 0 偏差，术语 0 mismatch，SMS 与输入代码校验通过，6 项测试通过。
- **360 对档双语复审与法语补漏（第六十八批）**：完成 viv03（358）逐条英中对照复审，13 处修正：Comment allez-vous／beaucoup／On apprend alors／Ridicule／Fille paresseuse／Comprenez vous／Que se passe t-il／Shush toi／je dois t'apprendre／Oh vraiment／Très bien（1585 行）／Sacrebleu 共 12 处原被整句汉化，按“保留原文＋全角括号释义”还原；另修正一行标签错误：`{i}*Sigh*{/i} C'est ridicule.` 原把 *Sigh* 留在英文并塞进括注，改为“{i}*叹气*{/i} C'est ridicule.（真是荒谬。）”。其余核对无误：`en Français` 按既定规则译“用法语”、Madame→“夫人”、`mon bel homme`／`bouche`／`Oui`／`Quoi`／`Au revoir`／`Connasse` 等括注、`*Bzzt*`／`*Riiiiiip*`／`*Whap*` 拟声、Roxxy 被逼朗诵与 Ursula 打屁股整段都保留原味。台账 viv03 升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 13 条记录。
- **360 对档双语复审（第六十七批）**：完成 tor01（358）逐条英中对照复审，5 处修正：`extra credit` 一处由“额外学分”改回“额外加分”（与同文件另 3 处一致）；Konty 的西班牙语 `Muy agradable` 由纯中文改回“原文＋括注”；`[saga.cast.tori.clan]-san` 按 terminology 恢复原文后缀（不写“桑”）；两处 `blueprints` 的“设计图”改“蓝图”，与同文件其余 6 处统一。其余核对无误：K-bot／Friend-Uhh／`BEEP BOOP!`／`Ack ack ack!`／`Processing laughter...` 等 Konty 专名与拟声全部符合 recurring_terms，Tori 的“低能之地／被列入黑名单／3720 比 1”长台词、门禁密码与 6219、酵母炸锅与 Mia 被扣分、护目镜与实验服等道具名都保留原味。台账 tor01 升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 5 条记录。
- **330 对档双语复审（第六十六批）**：完成 mel06（336）逐条英中对照复审，10 处修正：指代 Ursula 与 Annie 的“他们”统一为“她们”（9 行、其中一行两处，覆盖“被困在办公室”“没法干扰演出”“自己挣脱”等前后呼应）；`*Slurp*` 的“*咕嘟*”按新规则改用统一起头“*吸溜*”。其余核对无误：highfalutin／high flutin' 的双关（“唱高调”／“上台吹长笛”）、Cookie Monsters 的乐队名、MC Tyrone 的主持词、胶水计划与事后“看她们的样子”的收尾、在台上被口交时的断续致辞（“她总能……从学生身上榨出……每一滴……才华”）、`Language!`→“注意言辞！”以及菜单字符串都保留原味。台账 mel06 升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 10 条记录。
- **330 对档双语复审（第六十五批）**：完成 jen24（334）逐条英中对照复审，1 处修正：Jenny 拉长喊出的 `FUUUUCK... ... YYOOOUUUU!!` 第二行原译“……你的！！”，与上一行连读会变成“操……你的”，改“……你！！”。其余核对无误：`cheerleading costume`→“啦啦队表演服”与 Jenny 坚持的“制服”之争、`head cheerleader`→“啦啦队长”、`Princess [jenny]`／斜体 `{i}Princess{/i}` 的后置“公主”、手铐惩罚与打赏音效、“我不是叫你别停”的内射两条分支、`Show's over, pervs`→“直播结束了，变态们”、`camslut`→“成人直播骚货”，以及菜单字符串 `Remain silent. {sub}`／`Say something. {dom}` 的标签保留都符合规则。台账 jen24 升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 1 条记录。
- **330 对档双语复审（第六十四批）**：完成 deb_laundry（334）逐条英中对照复审，2 处修正：文件内四处 `*Gulp*` 原有“*咕噜*”与“*咽口水*”两种写法，统一为全库主流的“*咽口水*”（全库 34 处）；开头 Debbie 被打断的 `Goodness, I-` 原译“天哪，你——”人称写反，改“天哪，我——”。其余核对无误：“load（一桶衣服／一泡精液）”的双关与三行拆分、洗衣机上的场景与震动档、玩家元梗（“同一个周目”）、`Naughty landlady`→“不安分的房东太太”、`That's my good boy`→“这才乖嘛”、`Tits` 被抓包的拌嘴、内射／射在身上两条分支与晚餐选牧羊人派都保留原味。台账 deb_laundry 升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 2 条记录。
- **330 对档双语复审（第六十三批）**：完成 ano06（329）逐条英中对照复审，3 处修正：Tony 听到 Anon 丧父后的 `Christ...` 原译“妈的”与全库 Christ／Jesus Christ 的主流（老天爷／我的天／天啊）不符，改“老天……”；`It was amazing!!` 与 `Yes, it is!!` 的译文各少一个感叹号，按“多重感叹号保留数量”的规则补足为“！！”。其余核对无误：Dimitri／Igor 的破碎英语与 rabbit 段子、`little bunny`→“小兔子”、数过十要用脚趾的嘲讽、洗手液争执、`From Russia with love` 用书名号、`Das vidania`→“达斯维达尼亚”、Russkies→“俄国佬”、债务／抵押房屋的整段崩溃戏与事后独白都保留原味；`?!?!` 按全库“？！”与“？！？！”并存的现状保留。台账 ano06 升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 3 条记录。
- **320 对档双语复审与 Slurp 收敛（第六十二批）**：完成 jen_shower（327）逐条英中对照复审，1 处修正：拉长的 `*Sluuuuurp*` 原译“*吸溜*”缺拉伸标记，改为“*吸溜——*”。沿拟声规则全库收敛 `*Slurp*` 的用字：deb_sink 的“*嘶溜~~~~~*”与 deb_tv 两处“*嘶溜嘶溜嘶溜*”改用统一起头“吸溜”（保留各自的波纹／重复表现音量）；style_guide 的 Slurp 规则同步改写为“统一用吸溜起头，拉长可作——／溜溜溜／波浪线，不用嘶溜”。jen_shower 其余核对无误：good boy／good doggy 的狗化玩笑按既有例外保留、`Princess [jenny]`／“求公主”后置称谓、`take it deep`→“再含深一点”、吞精与粉丝付费的争吵、内射／拔出两条分支都保留原味。台账 jen_shower 升级为 `bilingual_scene_read`，deb_sink／deb_tv 重算指纹，`extracted_language_review.json` 追加 4 条记录。
- **320 对档双语复审（第六十一批）**：完成 ano11（325）逐条英中对照复审，1 处修正：Dimitri 踹门时的 `*Crash*` 原译“哐当！！”缺星号并多出感叹号，改为“*哐当*”，与 deb25 的同源拟声一致；style_guide 的 `*Crash*` 规则同步细化为“保留星号，金属／器皿撞击可作哐当”。其余核对无误：领养争论与精子捐献者的荤段子、`The Plumber` 按专名保留英文（terminology 已有条目）、`little bunny`→“小兔子”、`babyface`→“小帅哥”、`champ`→“冠军”、四指Eddie 保留黑道称呼与英文名、Maria 掏枪护店与 `Get. The fuck. Out of my shop!` 的三行拆分、“死者为大”及老爸秘密／私生子对话、搬面粉两条分支都保留原味；俄语食物词按同文件既有做法贴中文（罗宋汤／俄式饺子／俄式馅饼）。台账 ano11 升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 1 条记录。
- **320 对档双语复审与重复句式收敛（第六十批）**：完成 tin_baby（322）逐条英中对照复审，10 处修正：`N-no` 的“不-不”改顿号；短信提示 `*Ding*` 补齐星号；`Can I get you anything?` 在文件内的 5 种写法（含 `translate strings` 菜单字符串）统一为“要我给你拿点什么吗？”；`Like I said, it's important to...` 的两种语序统一为“就像我说的，重要的是尽我所能确保宝宝出生时健康快乐。”；`Is there anything I can do?` 与 `How's everything going?` 各对齐菜单字符串；Becca 抱怨母亲那句补齐谓语，改“她连哺乳的建议都不让我提！”。其余核对无误：magical sperm 支线、避孕植入剂、单胎／双胎／三胞胎三条分支的逐句镜像、OB/GYN 与营养师／哺乳顾问的排场、“Mommy spared no expense”的育儿独白都保留原味。台账 tin_baby 升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 10 条记录。
- **320 对档双语复审（第五十九批）**：完成 ano10（322）逐条英中对照复审，1 处修正：Tony 开场的 `Boy, am I glad to see you.` 中 `Boy` 是感叹词，原译“好小子”误当称呼，改为“哎呀”。其余核对无误：champ→“冠军”、protégé→“徒弟”、mustache ride→“骑胡子”并保留 Anon 追问的笑点、`my boys can't swim`→“我的小蝌蚪游不动了”、“面糊过期／牛奶馊了／枪打空包弹”三重委婉到“精液里根本没有精子”的揭底、Luigi 与孤儿院／意大利黑手党的身世、夏日镇犯罪潮、以及“Oh. / My. / God.”三行拆分与 `[[{ctx=CHEAT}]` 作弊菜单字符串都按既有规则保留。台账 ano10 升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 1 条记录。
- **310 对档双语复审（第五十八批）**：完成 jen08（315）逐条英中对照复审，无需改动。本篇是 Pink（粉色诱惑）店内的买玩具线：`The Electro Clit`→“电击阴蒂棒”、`Electro Clit Light`→“轻量版”、Anon 记错成“电……什么蒂”／“电击拼贴”（Electoral College 笑点）、Ivy 与 Jane 的按摩交易、Jenny 的羞辱条件（“我是个可悲的小废柴，这辈子都只能当处男”）、只准看一分钟与最后“别在这里说”都保留原味。文件内未发现重复源句译法漂移、破折号结巴或半角标点；`fingering` 的“用手指肏”与项目露骨度一致。台账 jen08 升级为 `bilingual_scene_read`（本轮无译文改动，故不追加 `extracted_language_review.json` 记录）。
- **310 对档双语复审（第五十七批）**：完成 mel01（314）逐条英中对照复审，7 处修正：Ursula 挖苦后的 `Grrr...` 由“唔……”统一“哼……”；`[tyrone].` 的句末半角句号改全角；Judith 的五处结巴由破折号／省略号改为顿号（“我——我”“你——你好”“好——好了”“随——随便”“是……是的”）。其余核对无误：Melody 的口癖 sugar→“甜心”、长笛／口交双关（handle his flute／work miracles with this mouth／length and girth／breaking in new instruments）、Judith 把长笛坐坏的自嘲线、Raven Hill→“渡鸦山”、World of Orcette 的兽人村庄与群交梗、以及“找笛子→造笛子→音乐会”的三段任务链都保留原味；flute 在项目里有“长笛／笛子”两种自然说法，本轮不改。台账 mel01 升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 7 条记录。
- **310 对档双语复审与拟声收敛（第五十六批）**：完成 deb19（313）逐条英中对照复审，7 处修正：三处 `*Ahem*` 由“*清嗓子*”统一“*咳咳*”；三处 `*Sluuuuuuurp*` 由“*用力吸吮*”统一“*吸溜——*”；同一句 `Fffffaaaa...` 在文件内原有两种写法，统一“呼啊啊……”。沿拟声规则全库收敛 `*Gasp*`：把 deb13／deb_visit／jen_shower／tor04 的“*倒吸一口凉气*”、ari_stall 的“*倒抽一口气*”、jen_baby 的“*倒抽一口冷气*”、deb_shower 的“*吸气*”共 7 处统一为“*倒吸一口气*”；性爱语境的“*喘息*”与被呛后的“*大口喘气*”属语境分工保留，规则同步写入 style_guide。deb19 其余核对无误：助眠药与空床独白、邀请同床、`good boy`／`my wonderful boy` 照顾者亲称、口交与首次插入分支、“尊重我的底线”“真做了就回不到从前”的边界对话，以及 10 个菜单选项都保留原味。台账 deb19 升级为 `bilingual_scene_read`，其余 7 个文件重算指纹，`extracted_language_review.json` 追加 14 条记录。
- **290 对档双语复审与结巴／拟声收敛（第五十五批）**：完成 deb_visit（296）逐条英中对照复审，13 处修正：`my wonderful boy` 由“我的好男孩”改“我的好孩子”（与 deb19 同句定译及“不写母子式好男孩”的既有决定一致）；结巴统一用顿号（“哦——哦”／“好——好吧”／“对对对不起”→“哦、哦”／“好、好吧”／“对、对不起”）；`so very very wrong` 的“太、太太”改为“太、太”（斜体落在第二个“太”）；`Sluuuuuurp` 的“吸溜————”统一“吸溜——”；`Ahem` 统一“咳咳”；错字“恩啊啊”改“嗯啊啊”；`Mm-uah` 与全库 Muah 统一“啵”；`*Crash*` 统一“*砰*”；文件内重复的 `Whatsit?` 与“{i}*哈欠*{/i} 早——！”两处写法各自统一。顺带把 mel06 的 `Muah!`“木啊！”一并改为“啵！”。性爱过程中的“想念／不是错过”处理、孕妇激素驱动的夜访与拒绝分支均核对无误。台账 deb_visit 升级为 `bilingual_scene_read`，mel06 重算指纹，`extracted_language_review.json` 追加 14 条记录。
- **280 对档双语复审与截断句收敛（第五十四批）**：完成 deb16（281）逐条英中对照复审，1 处修正：截断式 `What the-` 由“这什么——”统一“搞什么——”。沿同一问题全库收敛截断式 `What the-` 的其余写法：deb24 的“什么鬼——”、mar_baby 与 tor02 的“什么——”共 3 处统一为“搞什么——”；jen_shower／jen_sleep 的“搞什——”属被硬切断的刻意写法，保留不动。deb16 其余核对无误：烘干机卡人的色情片剧情与 Debbie 逐句吐槽、`Language!`→“注意言辞！”、landlady 角色扮演称呼、油／打屁股／脱内裤的推进、以及事后“我们俩都很快乐”的关系确认都保留原味。台账 deb16 升级为 `bilingual_scene_read`，deb24／mar_baby／tor02 重算指纹，`extracted_language_review.json` 追加 4 条记录。
- **270 对档双语复审与西语／法语补漏（第五十三批）**：完成 viv02（278）逐条英中对照复审，4 处修正：开头 `Non` 由“不”改回“Non（不）”；Val 的两次西班牙语辱骂 `culo` 由“臭小子”还原为“culo（屁眼）”，与 jud02 的 `PUTA!（婊子！）` 处理一致；Viv 的 `Aww, tellement mignon...` 原被整句汉化，还原法语并补“（真可爱）”，补上“无重音符号的法语也要还原”这条判据的漏网个案。顺带统一书名：prop.rpy 的 `Chola's Tricks` 由“乔拉的妙招”改为“Chola的招数”，与 storylines.md 及 viv02 的《Chola的招数》一致（chola 是西语俚语而非人名）；同一道具说明的 skank ass hoes 由“贱人”改“骚货”，不净化原文。规则写入 terminology（tellement mignon 行、culo／PUTA／Chola 说明）。台账 viv02 升级为 `bilingual_scene_read`，prop.rpy 重算指纹，`extracted_language_review.json` 追加 6 条记录。
- **270 对档双语复审与省略号间距收敛（第五十二批）**：完成 mel05（277）逐条英中对照复审，13 处修正：Ursula 与 Annie 两人的代词由“他们”统一为“她们”（6 行、7 处，其中拔电话那句 `her phone` 按单数改“她”）；`Operation Gluteous Maximum` 由“屁股最大行动”改为“臀大肌行动”，恢复 gluteus maximus 的双关；`Operation Sticky Chicken` 由“黏糊糊烤鸡”改“黏糊鸡”，去掉原文没有的“烤”；`Yes! Thank you` 由“是的！”改“太好了！”（欢呼而非应答）；三处“…… ”多余空格顺手收敛。顺带全库收敛省略号写法：把剩余 25 处“…… ”（省略号后多一个空格，共涉及 jenny_diary、step、bar02、deb_visit、debbie_rug、jen_baby、mar_couch、mel02、mel06、tin_baby、tor02 等 11 个文件）改为“……”，规则写入 style_guide。台账 mel05 升级为 `bilingual_scene_read`，其余 11 个文件重算指纹，`extracted_language_review.json` 追加 38 条记录。
- **270 对档双语复审（第五十一批）**：完成 jen16（276）逐条英中对照复审，3 处修正：两处“小联盟棒球棒”比喻原写“跟根少年棒球棒”（“跟根”叠字笔误），统一改为“就像根少年棒球棒”；`act like a bitch` 由“这么刻薄”改“这么撒泼”，保住原文的斥骂力度。其余核对无误：camshow 议价与分成、盛夏买滑雪面罩的梗、`dick holster` 的粗俗说法、honey than vinegar 的中文化、`Not for free, you don't!` 的主客关系都成立；Jenny 叫 Debbie 的 Mom 出现“妈妈／妈”两种写法，terminology 允许按角色口吻处理，本轮不动。台账 jen16 升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 3 条记录。
- **260 对档双语复审（第五十批）**：完成 tor03（266）逐条英中对照复审，7 处修正：`dumber than a box of rocks` 由直译“比一箱石头还笨”改为中文说法“笨得跟块石头似的”；`Well shoot!` 由“操”降为“哎呀，糟了！”，恢复轻度感叹；`not an authentic-` 改“不是正品——”，与同文件 authentic→正品一致；结巴“对-对不起”改回顿号“对、对不起”；两处 Grr 的“呃／啧”统一为“哼”；被打断句“这不太-”的半角连字符改全角破折号“——”，并删掉“……”后的多余空格。规则补入 style_guide（结巴用顿号、打断与拖长用全角破折号）。faptic engine→触觉引擎、Master Blaster→爆破大师／《爆破大师》、Okitatron 与压电纤维等专名均与既有定译一致。台账 tor03 升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 7 条记录。
- **260 对档双语复审（第四十九批）**：完成 jen17（261）逐条英中对照复审，6 处修正：`What the-` 由“什么情况——”统一“搞什么——”；`joker` 的“逗比”改“活宝”；`34-0`／`34-0-1` 去掉中文与数字之间的空格；`cosplay community` 由“玩角色扮演的”改“cosplay圈”；Erik 的 `Muahahaah!` 由“哈哈哈”改“哇哈哈哈”，补回反派式大笑的得意语气。顺带把 `prop.rpy` 的 `A couple of cosplay outfits` 由“几件角色扮演服装”统一为“几件cosplay服装”，并把 terminology 的 cosplay 行扩写为项目级规则（cosplay 保留原文，只有 `LARPer` 才写“角色扮演”）。台账 jen17 升级为 `bilingual_scene_read`，prop.rpy 重算指纹，`extracted_language_review.json` 追加 7 条记录。
- **220 对档双语复审（第四十八批）**：完成 deb03（222）、ano07（250）共 2 个文件、472 对逐条英中对照复审，5 处修正：`deb03` 的 `fuelish`（fuel／foolish）双关原译“汽油可不是闹着玩的”丢掉笑点，改为“可别在这儿闹出什么‘油’漏”；`Embrace the chaos` 由“豁出去了”改“乱就乱吧”。`ano07` 的 `speak of the devil` 由“说人就到”改用中文成语“说曹操曹操到”；Tony 问 You got a bike? 的菜单选项由“是／否”改为与对白一致的“有／没有”。规则补入 style_guide（英语习语按中文既有成语落地）与 terminology（`Magnifico!`／`Bravo!` 按英语口语汉化，只有 Tony 的 `capisce／capiche` 保留意大利语加括注）。台账 2 个文件升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 5 条记录。
- **200 对档双语复审与第三语言补漏（第四十七批）**：完成 debbie（215）、viv01（221）共 2 个文件、436 对逐条英中对照复审，5 处修正并补 1 处法语漏译：`debbie` 的 Grrrrr! 由“咕噜噜”（中文里是肚子响）改为与 jen_shower 同源拟声一致的“哼——！”；`Heh, when did you turn in to such a naughty boy?` 由“变得这么坏了”改“变得这么不老实了”。`viv01` 为 parlez-vous Français? 补上中文括注，并把被整句汉化的 `Ah, quel charmeur!`、`Ohh, tu me flattes...` 还原法语原文加释义。顺带用不含重音符号的第三语言清单重扫全库，补上 viv03 被汉化的 `Ça m'excite!`；新增规则“排查第三语言漏译不能只按重音符号筛选”，并把 `en Français`／`Madame`／`Voila` 等按英语借词处理的情形写进 terminology，避免反复返工。台账 debbie／viv01 升级为 `bilingual_scene_read`，viv03 重算指纹，`extracted_language_review.json` 追加 6 条记录。
- **200 对档双语复审与反问句收敛（第四十六批）**：完成 tin_vault（205）、jen23（206）共 2 个文件、411 对逐条英中对照复审，12 处修正：`tin_vault` 的 `Not yet.` 由“还没呢”改为对 Tina 的阻止“还不行”；`Comfy?` 的回答 `Not really.` 由误译“不太确定”改“不太舒服”；`Mwah` 由“么啊”统一“啵”；`shut up and squat on this dick` 由“蹲下来吃这根鸡巴”改“快坐上来”（贴合 p_climb 骑乘动作，避免读成口交）。`jen23` 的 `I have to give it to you` 由“不得不说”补全为“我不得不服你”；`Damnit` 由“妈的”统一“该死”；含混句 `Urfs ma uhnny!` 由不成立词的“这唔好笑”改为按语义还原的“这……不……好……笑！”；`Sheesh, you soaked me` 的“天，”补成“天啊，”。沿同一问题全库收敛：`Damn it, [jenny]...` 在 jen26 也统一“该死”；`What the X, [name]?!` 在 deb24／jen_sleep／jenny 的“搞什么啊”统一为全库主流的“搞什么鬼”，规则写入 style_guide。台账 tin_vault／jen23 升级为 `bilingual_scene_read`，jen26／deb24／jen_sleep／jenny 重算指纹，`extracted_language_review.json` 追加 12 条记录。
- **190 对档双语复审与反复句式收敛（第四十五批）**：完成 deb14（198）、deb_kitchen（205）共 2 个文件、403 对逐条英中对照复审，8 处修正：`deb14` 两处拉长的 *SNIIIIFF* 由“{i}*用力吸——*{/i}”统一为“{i}*深深吸气*{/i}”（与 deb05 同一嗅闻语境一致）；两处 language! 由“不许说脏话／注意用词”统一“注意言辞”；`Girls my age are... difficult` 由“挺难懂的”改“挺难相处的”；`do it elsewhere` 的译文删掉与下句 Can you do that for me? 重复的“，好吗？”；`seemed surprisingly agreeable` 由“并不介意”加强为“居然还挺配合”；`deb_kitchen` 的 Naughty landlady 由“真是个坏坏的房东太太”统一“真是个不安分的房东太太”。沿同一问题全库收敛：`language` 系列在 deb02／deb04／deb16／deb_laundry 的“不许说脏话／注意用词”一并改为“注意言辞”（保留原句标点）；`naughty landlady` 同一玩笑在 deb_laundry 也统一“不安分的房东太太”。规则写入 style_guide。台账 deb14／deb_kitchen 升级为 `bilingual_scene_read`，其余 4 个文件重算指纹，`extracted_language_review.json` 追加 13 条记录；deb14 那条已登记句式按新译文同步 `sentence_patterns.json`（deb14_outro_bath1_6a305926）。
- **网络口语收敛（第四十四批）**：针对用户指出的“想浪一浪”一类网络口语，按同一层级全库筛查口语化译法，修正 6 个文件、9 处：`ano09` 的 Holy crap 由“好家伙”改“我靠”；`deb08` 的 Sheesh 由“好家伙”改“天啊”（与该文件 325 行统一）；`deb_mall` 的 Hooo, boy! 由“呼，好家伙！”改“呼，天哪！”；`mar_dark` 中 Tony 三处 Man, 感叹由“好家伙”改“天啊”，怀旧的 `Man, this brings back a lot of memories` 用“唉”保留感慨；`mar_couch` 的 caught up in the moment 由“一时上头”改“一时冲动”；`jen06` 的 walk all over me 由“任她这么拿捏”改“任她这么摆布”。同类候选逐条核对后保留：`我去`（WHOA／Dang／Holy crap 的轻度惊叹，已属普通话口语）、`离谱`（crazy／ridiculously 的既有层级）、`真香`（字面“闻起来很香”）、`笑死`（You kill me 的自然说法）、`绝了`（style_guide 已认可 genius 的译法）。台账 6 个文件刷新指纹，`extracted_language_review.json` 追加 9 条记录。
- **190 对档双语复审与直播呼语收敛（第四十三批）**：完成 deb05（193）、jen_cam（195）共 2 个文件、388 对逐条英中对照复审，4 处修正（均在 `jen_cam`）：`Damn it, [saga.cast.jenny]!` 由“搞什么啊”统一为全库通行的“该死”（与 jen_shower 同一说话人同类情形一致）；`You're about to get your cock sucked again.` 删掉凭空添出的“有人”，改“又要给你吹箫了。”；两处观众呼语 boys 由“各位”改“小伙子们”。含混发音句 `Try nnt ew cum ew 'ast` 按 style_guide 的“还原语义＋自然停顿”保留“尽……量别……太快就……射！”，不按错别字硬拟口齿。沿同一问题全库收敛直播观众呼语：`jen21`（2 处）、`jen18`（1 处）的“宝贝们”统一为“小伙子们”，与 jen_baby／jenny_laptop／jen_cam 一致，“宝贝们”只保留观众对 Jenny 的称呼用法；规则与 `Damn it` 取词一并写入 `style_guide.md`。另按用户复述核对 `feeling naughty` 系列：`deb_shower`（2 处）与 `deb_island`（1 处）均已是 style_guide 定稿的“想要”（`是不是有点想要了？`／`希望她今天也想要`／`看来某人已经想要了`），全库不再出现“想浪一浪”或“使坏”。deb05 无需改动（家务分担、老腰旧伤、润肤乳与按摩边界、good boy 家族均与原文一致）。台账 deb05／jen_cam 升级为 `bilingual_scene_read`，jen18／jen21 重算指纹，`extracted_language_review.json` 追加 7 条记录。

顺带整理台账：把 `extracted_language_review.json` 里 9 条早前批次留下的占位式 before 值（“原为‘抽鼻子／吸鼻子’”）换成 git 中记录的真实旧译文，并把 jen21 打赏音效那条的 before／target 从说明文字改为实际字符串（`*叮* {w=.03}`→`*叮*{w=.03}`），使 before／target 一律可逐字校验。

- **190 对档双语复审（第四十二批）**：完成 deb04（188）、deb_sink（192）共 2 个文件、380 对逐条英中对照复审，1 处修正：`deb_sink` 中 Debbie 调情语境的 you're such a naughty boy 原用“坏小子”，按 style_guide 改为“小坏蛋”（与 deb_lobby 同角色一致）。顺带核对 `*Gasp*` 的“倒吸一口气（惊讶）17 处／喘息（性爱与喘息）8 处”属语境分工，未做统一。`deb04` 无需改动。台账 2 个文件升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 1 条记录。
- **180 对档双语复审与拟声收敛（第四十一批）**：完成 jen14（185）逐条英中对照复审，1 处修正（两处 `*Sigh*` 写作“{i}唉{/i}”／“{i}*唉*{/i}”，统一为“{i}*叹气*{/i}”）。同时全库收敛 `*Sigh*`：叹息 5 处、叹口气 1 处、带星号的“*唉*” 2 处，共 8 处统一到主流“*叹气*”（全库 84 处），涉及 deb25、deb_visit、jen14、jen_baby、jen16、mar_couch、tin_vault、viv03。台账 jen14 升级为 `bilingual_scene_read`，其余 7 个文件重算指纹，`extracted_language_review.json` 追加 10 条记录。
- **180 对档双语复审（第四十批）**：完成 jen18（180）、mel04（181）共 2 个文件、361 对逐条英中对照复审，1 处修正：`mel04` 里 wonderbread 原译“小白脸”（指靠女人养活的男人）语义不符，按同句群的 honky（已译“白佬”）改为“白佬”。`jen18` 无需改动：stunt cock→“鸡巴替身”、big baby→“胆小鬼”、打赏音效与 Princess [jenny] 称呼都正确。台账 2 个文件升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 1 条记录。
- **170 对档双语复审（第三十九批）**：完成 jen21（172）、tor06（175）共 2 个文件、347 对逐条英中对照复审，3 处修正：`jen21` 长串打赏音效里 13 处“*叮* {w=.03}”多出空格，统一为同文件其他行的“*叮*{w=.03}”；`tor06` 的 YEESSSSSS 由“是啊啊啊啊”改“对啊啊啊啊”（与同为 Tori 场面的 tor_office／tor04 一致），并删掉“啊——，”里多余的逗号。台账 2 个文件升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 3 条记录。
- **150 对档双语复审（第三十八批）**：完成 tin_dusk（166）、mar01（167）共 2 个文件、333 对逐条英中对照复审，无需改动。`tin_dusk` 中用户确认过的 `Pound that pussy!`→“肏烂我的骚屄！”保持原样，doggy／big boy／`Double-oh-six-seven, license to drill` 等说法也都与原文一致；`mar01` 的 honey baked hams 火腿玩笑、`Finish inside me`／`Put another baby in me` 的直白求和与“老板娘”称呼都保留原味。台账 2 个文件升级为 `bilingual_scene_read`。
- **150 对档双语复审（第三十七批）**：完成 jen_table（158）、tin02（165）共 2 个文件、323 对逐条英中对照复审，3 处修正：`jen_table` 的被打断半句 `Could you not-` 不再补完为“你能别喊她吗”，改“你能不能别——”；同文件 What the fuck, [anon]?! 由“搞什么啊”统一到全库主流的“搞什么鬼”。`tin02` 中 Tina 的 Oh, you naughty boy 属调情，按 style_guide 由“坏小子”改“小坏蛋”（与同角色 tin01 一致）。台账 2 个文件升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 3 条记录。
- **150 对档双语复审（第三十六批）**：完成 jen_pool（156）、jenny（156）共 2 个文件、312 对逐条英中对照复审，无需改动。`jen_pool` 的水下咕噜拟声、`big baby`→“胆小鬼”、CANNONBALL→“炸弹入水”与 Princess [jenny] 称呼都正确；`jenny` 的 GFE／现金／面具菜单、*Snort*→“哼”、`[saga.cast.anon!u]` 变量与各处打断句都保留原样。台账 2 个文件升级为 `bilingual_scene_read`。
- **150 对档双语复审（第三十五批）**：完成 ton_baby（152）、deb_island（154）共 2 个文件、306 对逐条英中对照复审，1 处修正：`deb_island` 里 Debbie 说“得快点”后 Anon 的 `Mm, I can do that.` 原译“嗯，这我知道。”把同意说成了知情，改“嗯，没问题。”。`ton_baby` 无需改动：Luigi 的几段黑帮段子（wingman／blood bank／ciabatta／Say hello to my little friend）与 he／she／they 性别分支都一一对应。台账 2 个文件升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 1 条记录。
- **150 对档双语复审（第三十四批）**：完成 mel03（148）、jenny_laptop（150）共 2 个文件、298 对逐条英中对照复审，3 处修正：`mel03` 把 Eve 说的 Guys, come quick 从“兄弟们”改“大家”；brimstone and sulfur 原译“硫磺和硝石”改“硫磺和硫磺石”；删掉“夫人 {i}就是{/i}”标签前多余空格。`jenny_laptop` 无需改动：Pink频道账号、打赏 PING 节奏、sam9 互动与 YES 口气都保留原味。台账 2 个文件升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 3 条记录。
- **140 对档双语复审与法语还原（第三十三批）**：完成 jen_tv（145）、viv05（145）共 2 个文件、290 对逐条英中对照复审；jen_tv 无需改动（Pink Channel、Princess [jenny] 语序、内射分支均正确）。viv05 修正 5 处：Ça me saoûle／S'il te plaît／Ah, ma chatte…／Ohh, elle est si grosse／Ohh, elle est toujours aussi grosse 原被整句汉化，按非英语规则还原法语加括注。同时全库扫描带重音符号的原文，把 viv01（3 处）、viv02（2 处）、viv03（4 处）、viv04（1 处）共 10 处 Très bien／Génial／Je suis désolée／Lequel 一并还原，其余 15 个候选（Crèche、Krüger、Rodríguez、protégé、Déjà vu、en Français 等）属地名、人名或英语借词，未改。台账 jen_tv／viv05 升级为 `bilingual_scene_read`，viv01–04 重算指纹，`extracted_language_review.json` 追加 15 条记录。
- **140 对档双语复审（第三十二批）**：完成 deb07（141）、jos_trade（141）共 2 个文件、282 对逐条英中对照复审，无需改动。`deb07` 的电影之夜确认 naughty 在电影语境用“少儿不宜”、`I'm solid` 的遮掩双关（挺得住）成立、Brazilian Bum Bum 品牌与分段独白都保留原味；`jos_trade` 的 Mini Vulva／Overcompensator／SL-700 Crotch Rocket 模型名、源文拼写错误（fourty）和菜单变量标签都按原文处理。台账 2 个文件升级为 `bilingual_scene_read`。
- **130 对档双语复审（第三十一批）**：完成 dia02（139）、mar_door（140）共 2 个文件、279 对逐条英中对照复审，1 处修正：`dia02` 搬手推车使劲时的 `Ghhh...` 原译“咳……”是咳嗽声，改“呃……”。`mar_door` 无需改动：*Knock* 已是统一的“*咚咚* *咚咚*”，Maria 的“腰实在搬不动”、`cawk`、`blue drinks` 与事后收尾都保留原味。台账 2 个文件升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 1 条记录。
- **130 对档双语复审（第三十批）**：完成 deb27（133）、jen05（134）共 2 个文件、267 对逐条英中对照复审，4 处修正。`deb27`／`jen_baby` 的 `hear you` 原译“听见你”不合中文搭配，改“听见的”（全库 3 处“听见你”里 mar_door 的“听见你这么说”属正确用法，未动）；`jen05` 两处 `go back to Consum-R` 译成“回购乐百货”会被读成“回购”，分别改为“回购乐百货去上班”“回去，到购乐百货问问”。台账 deb27／jen05 升级为 `bilingual_scene_read`，jen_baby 重算指纹，`extracted_language_review.json` 追加 4 条记录。
- **120 对档双语复审（第二十九批）**：完成 jud02（122）、deb06（126）共 2 个文件、248 对逐条英中对照复审，1 处修正：`jud02` 中 Camila 的西班牙语骂人 `PUTA!` 原被直接译成“婊子”，按非英语保留原文加括注的规则还原为“PUTA!（婊子！）”。`deb06` 无需改动：Brazilian Bum Bum 品牌保留、三次 `*SNII…FFF*` 统一作“深深吸气”、That's my good boy 用家族定译“这才乖嘛”。台账 2 个文件升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 1 条记录。
- **100+ 对档双语复审（第二十八批）**：完成 ano05（115）、ano02（121）共 2 个文件、236 对逐条英中对照复审。正文无需改动：ano05 的 You're such a good boy／That's my boy 已是家族收敛后的定译，ano02 的案情陈述、10-62、bedtime bandit、[saga.cast.liu] Wang 姓名顺序都保留原样。复审中发现哭泣语境的 {i}*Sniff*{/i} 有“抽泣／抽鼻子／吸鼻子”三种写法（9:5:3），本轮把 ano02、deb21、deb23、deb_baby 共 9 处统一为“抽泣”，规则记入拟声一致性。台账 ano05／ano02 升级为 `bilingual_scene_read`，另 3 个文件重算指纹，`extracted_language_review.json` 追加 9 条记录。
- **100 对档双语复审（第二十七批）**：完成 deb_lobby（105）、jen06（107）共 2 个文件、212 对逐条英中对照复审，1 处修正：`deb_lobby` 的 `[jenny] might hear you` 原译“可能会听见你”不合中文搭配，改“可能会被听见”。`jen06` 的羞辱、两分钟／三十秒讨价还价与 `Fine. {sub}`／`Screw you. {dom}` 标签都保留原样。台账 2 个文件升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 1 条记录。
- **100 对档双语复审（第二十六批）**：完成 tor04（104 对）逐条英中对照复审，9 处修正：Tori 被遥控腰带刺激时的 Yess／YES 类台词统一为“对”（与 tor_office 一致，共 4 处）；变量后的半角 `!!!` 统一为全角（bar01、tor04 各 1 处，全库 32:2 收敛）；单独省略号 `…` 统一为 `……`（prop、mel01、mel03、tin_vault、tor02、tor04 两处、viv05 共 8 处，全库 9163:10 收敛）。台账 8 个文件重算指纹，`extracted_language_review.json` 追加 14 条记录。
- **90 对档双语复审（第二十五批）**：完成 dia01（99）、mel_office（99）共 2 个文件、198 对逐条英中对照复审，4 处修正。`dia01` 把同一英文句在首次／复访两个分支的不同写法统一：don't be timid 两处统一“别害羞”，R-right 统一“好……好的”，I can do this 统一“我能行的”。`mel_office` 无需改动：skin flute 用“肉箫”保住长笛双关，Miss Melody 用“老师”，naughty boy 用“坏小子”，Good boy 为家族收敛后的“真乖”。台账 2 个文件升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 4 条记录。
- **90 对档双语复审（第二十四批）**：完成 mar_pantry（90）、jud_stall（92）共 2 个文件、182 对逐条英中对照复审，无需改动译文。`mar_pantry` 的呻吟、`Gimme another baby`、事后“歇一会儿”双关与原文一致；`jud_stall` 的 Judith 口吃、征求意见语气与食物式感叹都保持原样。复审中发现 characters.md 里 Judith 感叹词示例（妙极了，松饼／老天，蜂蜜面包）与 terminology.md 及实际译文不一致，已统一为“我的松饼呀／我的蜂蜜面包啊”。台账 2 个文件升级为 `bilingual_scene_read`。
- **70–90 对档双语复审（第二十三批）**：完成 jen13（75）、deb_pants（87）共 2 个文件、162 对逐条英中对照复审，1 处修正：`jen13` 中 Jenny 回应“不客气”的 `Uhh, no?` 原译“呃，不然呢？”意思相反，改“呃，不见得吧。”。`deb_pants` 的支配—照顾语气、憋太久与“好孩子”称呼均与原文和家族规则一致，无需改动。台账 2 个文件升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 1 条记录。
- **70 对档双语复审（第二十二批）**：完成 jen20（73）、oli_stall（73）共 2 个文件、146 对逐条英中对照复审，无需改动。`jen20` 的足交场景呻吟、粗口和 Jenny 的支配口吻与原文一致，What the fuck 已与 jen01 统一为“搞什么鬼”；`oli_stall` 的偷窥道歉、临时调情与“big boy”双关、结尾自嘲都保留原味。台账 2 个文件升级为 `bilingual_scene_read`。
- **惊叹独白标点收敛与 mar_cook 复审（第二十一批）**：单独的 `!!!` 在全库有 153 处作全角“！！！”，其余 42 处半角写法分布在 25 个文件，本轮一并统一；规则补进 style_guide.md 的标点条目，涉及文件重算台账指纹，`extracted_language_review.json` 追加 42 条记录（另修正上一批误记的 153 条，只保留真实改动）。同时完成 `mar_cook`（68 对）全文双语复审：cannoli 用“意式奶油甜馅卷”、奶油馅双关、口交拟声与菜单双关均与原文一致，无需内容改动，仅在专项中统一了 Good boy 与独立 !!!，台账升级为 `bilingual_scene_read`。
- **60–70 对档双语复审（第二十批）**：完成 debbie_rug（67）、jen03（67）共 2 个文件、134 对逐条英中对照复审，3 处修正。`debbie_rug` 的 Amethyst encrusted 改“镶满紫水晶”、bitchzilla 改“母夜叉样”（保留怪物贬称）；`jen03` 的 Anon 台词 being a bitch 由“犯贱”改“无理取闹”，与 deb21 已确认的软化口径一致。台账 2 个文件升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 3 条记录。
- **60 对档双语复审（第十九批）**：完成 tor_office（62）、hana（66）共 2 个文件、128 对逐条英中对照复审，4 处修正。`tor_office` 的高潮台词 Yes, yes, YES!!! 由逐字“是的，是的，是的”改“对，对，对”；`hana` 把 Anon 的 Hopefully with a date／another date 两句补出“带着（另一个）约会对象来”的省略含义，并把 Oh, I'm sure 改“那是当然”。hana 的 -san 敬称、traditional tanto、日语台词加括注等既定处理逐条核对无误。台账 2 个文件升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 4 条记录。
- **50–60 对档双语复审（第十八批）**：完成 jen22（59）、tony（59）、titomi（61）共 3 个文件、179 对逐条英中对照复审，无需改动。`jen22` 核对了 anon 的 “you'll be sucking a lot more dick” 主客关系（现译方向正确）；`tony` 的 champ／yes sir 等称呼与术语表一致；`titomi` 的 Omaha／关东／内布拉斯加笑点、Ara Ara 与粗鲁待客口吻均与原文相符。台账 3 个文件升级为 `bilingual_scene_read`。
- **`good boy` 家族全库收敛（第十七批）**：把跨文件漂移的 19 处夸奖句统一到 characters.md 的既定口径——`That's my good boy`→“这才乖嘛”、`That's my boy`→“这才对嘛”、`You're such a good boy`→“你真是个好孩子”、短夸奖 `Good boy`→“真乖”，涉及 12 个文件（deb_tv 6 处、deb_mall 3 处，deb_laundry、deb18、deb19、deb23、ano05、deb_island、jen09、deb25、mar_cook、jen_gfe 各 1 处）。`jen_shower` 的“乖狗狗”狗化玩笑、`If you're a good boy`、`He's such a good boy` 作为 source_exceptions 保留原译。新增 5 条 `recurring_terms.json` 审计规则（含例外），规则同步写进 characters.md 与 style_guide.md；台账 12 个文件重算指纹，`extracted_language_review.json` 追加 18 条并按终稿更新 1 条。
- **50 对档双语复审（第十六批）**：完成 jen19（57）、jen02（58）、jen12（58）共 3 个文件、173 对逐条英中对照复审，3 处修正：`jen02` 把 Debbie 的 You're such a good boy. 统一到照顾语境主流“好孩子”，big drama 不再升格成“天塌了”；`jen12` 把引述中的 a real penis 从易读成粗口的“真鸡巴”改为“真正的鸡巴”。`jen19` 的愤怒／和解段落粗口强度与原文一致，无需改动。台账 3 个文件升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 3 条记录。
- **50 对档双语复审（第十五批）**：完成 ano16（52）、jen15（55）、maria（56）、deb_pool（56）共 4 个文件、219 对逐条英中对照复审，1 处修正：`maria` 菜单项 `Just saying hi.` 的“只是来打招呼。”按菜单惯例去掉句末句号。`ano16` 确认 capisce?加括注、champ 用“冠军”等既定口径；`jen15` 的玩具名 Bad Monster 与全库“坏怪物”一致；`deb_pool` 分段呻吟与拒绝语气与原文一致，均无需改动。台账 4 个文件升级为 `bilingual_scene_read`，`extracted_language_review.json` 追加 1 条记录。
- **40 对以上文件双语复审（第十四批）**：完成 deb15（42）、debbie_tv（43）、eve（46）、yoo（47）共 4 个文件、178 对逐条英中对照复审，7 处修正。`debbie_tv` 把西语频道名和两名摔角手译名回归原名（Chicas Luchadoras Televisión、Toxic Terror、Cyclone，与全库保留 Pink Cyclone 一致），清掉两处斜体标签内多余空格，并去掉添加的“呼”；`deb15` 与 `jen01` 的 I can't quite make out- 统一为“我看不太清——”，与 deb_shower 同源句一致。eve、yoo 复核后无需改动（Yoo 的英语口音不另造中文方言，保留粗鲁推销口吻）。台账 4 个文件升级为 `bilingual_scene_read`，`jen01` 重算指纹，`extracted_language_review.json` 追加 8 条记录。
- **40 对以上文件双语复审（第十三批）**：完成 40–44 对区间的 library_shelf（40）、cedric（41）、tool_shovel（43）、deb_sleep（44）、ano04（43）共 5 个文件、211 对逐条英中对照复审，5 处修正。`cedric` 把 getting ripped 由泛泛的“身材越来越好”改“练得越来越精壮”，harpy roommate 恢复贬称“泼妇室友”；`deb_sleep` 与 `deb_lobby` 按 characters.md 与文库主流统一 Debbie 的照顾语境称呼：wonderful boy 用“好孩子”，That's my good boy 用“这才乖嘛”，不写成儿子式称呼。library_shelf、tool_shovel、ano04 复核后无需改动；台账 5 个文件升级为 `bilingual_scene_read`，`deb_lobby` 重算指纹，`extracted_language_review.json` 追加 5 条记录。
- **中小型文件双语复审（第十二批）**：`src/plot` 下 20–39 对区间剩余的 8 个文件（tin01、ten_stall、deb09、tina_lounge、konty、tina、mar_kitchen、jen_visit）完成全文双语复审，共 279 对逐条对照英文，3 处内容修正：`konty` 把被整句汉化的西班牙语 `Llena mis partes traviesas con emocion!` 还原为原文加括注（与同文件保留的 `Sexo en la playa` 一致）；`tin01` 的 You know, for changing! 去掉添加的“顾名思义”；`tina` 的 Now that's a woman 改“这才叫女人”。另把同一源字符串 `*Knock* *Knock*` 在全库的 5 种写法统一为“*咚咚* *咚咚*”（11 处，涉及 ano13、ano15、mar_door、tin01、tin_baby、tin_dusk），规则写进 `style_guide.md`；`tina_lounge` 的开发占位 `tina_lounge.becca` 保持占位字串，与上一批 `maria_lounge` 的处理一致。台账 8 个文件升级为 `bilingual_scene_read`，5 个仅拟声统一文件重算指纹，`extracted_language_review.json` 追加 14 条记录。
- **中小型文件双语复审（第十一批）**：`src/plot` 下 15 个 20–31 对的文件（judith、library_study、kevin、melody、bridget、lily、sam_stall、tammy_bed2_scope、vee、viv、mar02、pie_stall、ari_stall、jen01、jen11）从中文本地连读升级为全文双语复审，共 398 对逐条对照英文，8 处修正。重点：`mar02` 的 knock women off their rockers 原译把“断了她会把人逼疯”译反成“迷得神魂颠倒”；`bridget`、`sam_stall` 去掉两处擅自补出的内容，恢复 piece of meat 的肉体贬损；`pie_stall` 的 close one 与 `jen01` 的惊呼句改按原意表达。同时按全库主流写法把 16 处 `( !!! )`／`（!!!）` 统一为“（！！！）”，并修正三处中文句内的半角括号，规则写进 `style_guide.md`。台账 method 升级为 `bilingual_scene_read`，涉及标点统一的 13 个文件重新登记指纹，`extracted_language_review.json` 追加 26 条修改记录。
- **小型文件双语复审（第十批）**：`src/plot` 下 25 个 10–19 对的文件从中文本地连读升级为全文双语复审，349 对逐条对照英文，13 处修正。修正包括：`maria_lounge` 的 `TODO` 开发占位曾被填入邻近剧情台词，按 `tina_lounge` 同样例恢复占位字串并登记进 `english_residuals.md`；`june`、`ivy` 各自文件内重复英文句统一译法，`erik` 的 `I'll see you later` 与 `june` 对齐；`emm_stall`、`helen_bed2_scope` 恢复被截断半句的破折号，`school_office1` 去掉 Ursula 台词里擅自加强的“滚”，`diane_plot` 花园劳作改“打理花园”，`ind_stall` 的 `*Gasp*` 与全库主流“倒吸一口气”统一，`mia`、`josie` 改口语称呼。其余 14 个文件无需改动；台账 method 升级为 `bilingual_scene_read`，两份机器记录同步刷新。
- **超小型文件双语复审（第九批）**：把 `src/plot` 下 56 个不足 10 对翻译的文件从“中文本地连读”升级为全文双语复审，逐文件比对解包源脚本字符串与译文对，均一一对应、无缺译。第一组 40 个（≤4 对）修正 3 处：`tin_cubicle` 的 bending over 与 tin02_cubicle.reuse 统一为“被按在自己办公桌上”，`bank_vault` 的 stating the obvious 改“我知道这么说有点多余”，`ella` 的 `H-hey-` 按全库口吃惯例改“嘿、嘿——”。第二组 16 个（5–9 对）修正 9 处：`bank_lobby` 把同文件的“星期天／周日”统一为界面日历的“周日”，`debbie_pants` 4 处口语化与比喻指代，`dexter` 挑衅句改“你想干什么”，`tym_stall` 被截断的 `I didn't-` 不再补内容，`helen_bed1_scope` 调整副词语序，`debbie_garage` 补出宾语指代。其余文件复核后无需改动；台账 method 升级为 `bilingual_scene_read`，`manual_review.json` 指纹与 `extracted_language_review.json` 修改日志同步刷新。
- **久未改动文件复审（第八批）**：`jen27.rpy`（64对）、`jen25.rpy`（64对）、`jen04.rpy`（63对）、`roxxy.rpy`（46对）、`pizza_boxes.rpy`（45对）完成全文双语复审，共282对，均无需改动。
- **久未改动文件复审（第七批）**：`deb01.rpy`（77对，修正1处 wonderful boy）、`deb02.rpy`（75对，修正1处 Better? 统一）、`deb17.rpy`（66对，修正2处 my boy 指代／held one 含蓄）完成全文双语复审。
- **久未改动文件复审（第六批）**：`deb11.rpy`（88对，无需改动）、`deb10.rpy`（88对，修正2处 tried to warn／flicks their bean）、`ano14.rpy`（79对，修正1处 capiche 口癖）完成全文双语复审。
- **久未改动文件复审（第五批）**：`school_pa.rpy`（102对，公告文案无需改动）、`jen_finger.rpy`（96对，无需改动）、`jen09.rpy`（89对，修正2处 Good boy／My pleasure）完成全文双语复审。
- **久未改动文件复审（第四批）**：`deb12.rpy`（134对，修正2处 what women like／反问框架）与 `deb22.rpy`（123对，修正2处 *thing* 星号、Scouts honor 意译）完成全文双语复审。
- **久未改动文件复审（第三批）**：`jen28.rpy`（161对，修正1处 chump change）、`deb20.rpy`（154对，修正4处 sensual／playing with himself／panties in a bunch）、`jen_sleep.rpy`（138对，通读后无需改动）完成全文双语复审。
- **久未改动文件复审（第二批）**：`deb21.rpy`（305对，修正3处：Jenny 抱怨的落点、Debbie 反讽 Jenny 借口的语气、Anon 安慰用词“犯贱”过重）与 `jen07.rpy`（177对，修正2处：hard no 的拒绝强度、Jenny 回击句缺少的承接结构）完成全文双语复审。
- **久未改动文件优先复审**：按用户要求改为优先处理超过3天未改动的文件。当前 chinese_scene_read 队列中 97 个文件超过30天未改动，1个超过7天；本轮完成 `deb24.rpy`（342对，修正5处：teenage 不暗示未成年、乳交句动词、两处省略回答的递进、Debbie 骂人句的三段衔接）与 `deb18.rpy`（178对，修正2处 my boy 的母子式措辞）。
- **复审判定说明**：对久未改动文件仍坚持按场景与分支理解，不做字面统一替换；用户确认过的译法（如 Yumi 的“等、等一下！”）保留原译。
- **双语复审第三批**：`tor05.rpy`（456对，修正19处：把“那东西曾经是我的”改为“那里面有我的”、you think 反问、括号与省略号格式、口吃符号、鸡叫拟声、基础液体术语统一）与 `ano03.rpy`（253对，修正4处：Dimitri 谚语断句、Yumi 打断句、漏译 my partner、Jenny 反讽）完成全文双语复审。
- **露骨度校准**：按用户反馈，`feeling naughty` 不再译作“使坏”，改为性意味明确的“想浪一浪”；同批复核 `naughty` 在项目内的既有层级（艳照／刺激的／色情杂志／不安分的），确认按语境取词。（注：“想浪一浪”当轮即被用户否决，终稿见下一条“露骨度校准（终稿）”，现行为“想要”，全库已无“想浪一浪”写法。）
- **露骨度校准（终稿）**：用户再次指出“想浪一浪”偏网络口语，`feeling naughty` 最终定为“想要”，并按中文连读把两处心里话补顺：deb_shower_6c6e3467 改为“希望她今天也想要”，deb_shower_peek4_dbdd5dfd 改为“看来某人已经想要了”，deb_island 的 `Feeling a little naughty?` 保留“是不是有点想要了？”。`naughty` 的语境取词（含 `naughty boy` 分调情用“小坏蛋”、训斥用“坏小子”）统一写进 `style_guide.md`，避免同一词反复摇摆；本轮只改译文载荷，`manual_review.json` 与 `extracted_language_review.json` 指纹同步刷新。
- **用户确认保留**：`ano03.rpy` 中 Yumi 的 `E-excuse me?` 译“等、等一下！”符合她打断对方、要求对方停下的场景，已恢复原译，不再按“打扰一下”处理。
- **双语复审继续**：`deb_shower.rpy`（527对，修正17处，含 my boy／naughty／got carried away 的语境处理）与 `ano13.rpy`（541对，修正6处，含否定句误译、Tina 与 Tony 的措辞回扣）完成全文双语复审，台账 method 升级为 bilingual_scene_read。
- **规则回扣检查**：本轮同时核对 `capisce`、`prosciutto`／`gorgonzola` 等既有例外译法，确认保持意大利语原词加中文括注符合用户既有口径，未作机械汉化。
- **术语漂移与双语复审**：完整术语审计发现23处不一致，其中8处为译文漂移（stalker 统一“跟踪狂”、lovey-dovey bullshit 统一“卿卿我我的屁话”、自动朗读界面用词），其余为规则自身过期（公主称谓语序、SL-700 无空格、Judith 感叹词、Four-Fingers 绰号口径），已同步规则与文档，审计归零。
- **工具与流程补强**：术语审计新增 source_exceptions 支持已确认语境例外；新增 `.github/workflows/audit-translations.yml` 质量门禁，在 push/PR 上运行结构、句式、术语、间距、短信映射、输入代码与台账校验；新增 CHANGELOG.md、CONTRIBUTING.md、translation_context/release.md。
- **双语复审起点**：`tl/zh_hans/src/plot/deb08.rpy` 381 对完成全文双语复审，修正4处措辞，台账 method 升级为 bilingual_scene_read。其余 247 个仅做过中文优先阅读的文件仍待逐文件升级。
- **目录规范化与一次性清单归档**：- 新增 `index.md`，登记目录内每个文件的分工、机器记录与人工记录的边界、四个校验入口及清理规则。
  - 固定清单65条（原17条登记问题加53条日记待核，去重后65条）逐条按上下文复核：39条改写并复读，其余26条确认无需改动；lewd两条 `post-boobjob` 按“乳交之后”修正。
  - 一次性范围文件 `proofreading_remaining_65.json`、`remaining_review.json` 的结论并入 `extracted_language_review.json` 的 `proofreading_batches` 与 `closed_task_scopes` 后删除，未决问题转为 `resolved_findings`。
  - 日记294条按页段连同正文、旁注、跨行残句与指代复核，`readability_review` 记为 `passed`，范围为文本级；此项不含游戏内渲染与逐场景游玩验证。
  - `manual_review.json`、`sentence_patterns.json`、`recurring_terms.json`、`extracted_routes.json` 统一补记更新时间；改动文件的台账指纹与依赖哈希同步刷新。
  - 文案边界：露骨段落只做语义准确性与语句通顺度校对，不扩展原文没有的描写。
  - 内容级去重：跨文件重复的 Debbie 称呼段、lang.wait 说明、src/menu 批次说明及三段批次记录改为单一出处，其他文件保留指向链接，避免同一规则两处漂移。
  - 台账收敛：三个无翻译条目的语言入口／样式文件从 `pending` 改为 `non_translation_support_file`；`extracted_language_review.json` 为同一行的多次修订补记 `revision` 与 `is_latest`，无编号的扫描证据补 `id`，已收敛文件的 `*_partial` 状态改为 `closed_after_batch_65`。
- **角色连续审读与反查**：基线HEAD为0af0b87，开始时工作区干净。本轮连续读取31个文件、2121对原译文本，覆盖主要人物的日常互动、角色初始任务，以及若干完整关系场景和结果分支；实际修改20个翻译文件、138处译文。详细文件清单见file_inventory.md。本轮不是重新宣称全库37947对文本全部逐句定稿，也不把31个文件等同于31个独立场景。

  主要修复：菜单与寒暄误译、施受关系、未完句提前补全、喘息误作笑声、开工误译吃饭、设备／工作对象不明、措辞削弱或额外解释，以及同角色近似分支的语气差异。反查前轮Debbie的Yeah, I bet，撤回重述上一整句的冗长回应。保留Tina用户认可的粗口、Tori科学风格、Judith食物叹词、Jenny付费女友边界及原有拒绝。
  修改后复核重点句组，并与逐文件修改前副本逐行比对：138处均只改译文载荷；原文注释、ID、源行号、动作、变量、标签、BOM及本地换行方式保持不变。827条句式回归通过；源注释34818条无差异，有效翻译块34841个位置与顺序无问题。其余最终验证结果接本节末尾。
  README未改，不构建zh_hans.rpa，不进行场景游玩验证，不提交或推送；review_2026-09-12.md保持删除。实际画面、字号、旁注位置与动态分支仍未做游戏内验证，源脚本开发占位继续单独看待。
  最终验证：全库323个文件结构检查通过；827条句式回归、混排间距及全库登记术语0偏差。7944隔离Lint无翻译错误，仅保留config.check_conflicting_properties引擎通用建议。git diff --check通过。

- **全量人工路径审校目标启动**：目标保持为全部对白按实际场景与分支连续读完。新增manual_review.json作为持久台账，纳入323个文件、37947对原译；历史筛查、候选阅读和修改数量不自动折算成路径完成。当前重新对照7944原脚本完整读取+prologue、annie、ang的43条；序章线性路径完成，后两者局部路径已读，Model／Linens跨任务事件仍待交叉核对。全文目标未完成，继续按台账推进。

  台账逐条保存翻译ID、位置、原译摘要，逐文件记录译文及原脚本指纹、实际阅读路径和未完成事件；tools/audit_manual_coverage.py只验证当前译文是否匹配记录，不授予人工完成状态。任何后续译文变更使对应文件的已读记录失效，需重新复核。未改README、不构建RPA、不进行游玩验证。

- **首日及取货路径继续审校**：本次在既有138处修改上新增4个文件21处译文修正，未覆盖或撤回已有改动。人工台账新增804条，累计847/37947条；新增阅读范围与未完成边界见file_inventory.md及manual_review.json。ano01本地文本已完整读至放学，尚未把外围任务调度标为完成；bar04、bar05仅登记实际读完的局部路径。全文目标继续保持未完成。

  规则归入style_guide和storylines，句式回归累计848条。台账检查补充逐项ID、行号、原译指纹、重复记录及原脚本指纹校验，工具只检查记录有效性，不授予人工覆盖。24个已修改翻译文件通过结构检查，848条定译回归0偏差，847条记录有效且无过期文件。
  README未改，不构建RPA，不进行游玩验证，不提交或推送；本次未重跑引擎Lint。
  补充验证：本批21处与修改前字节副本核对，仅译文载荷变化，前后结构及换行不变；混排间距、登记术语均0偏差，git diff --check通过。README无差异，review_2026-09-12.md不存在。

- **美术比赛与获奖后连续审读**：本批新增569条记录，累计1416/37947条；本批修改5个翻译文件35处译文，句式回归累计883条。保留之前工作区改动，README未改，不构建RPA、不进行场景游玩验证、不提交或推送。

  主要修正：发言权限误作称呼、遗漏回家睡觉指令、物品和画作指代、工作安全感、数量与次数、分段强调，以及画布和调色提示。规则已归入style_guide与storylines，实际覆盖和待审边界记在manual_review.json。台账增加已读逻辑依赖指纹；依赖失效时校验不再计入有效记录。全文目标未完成。
  本批验证：27个已修改翻译文件结构检查通过；883条句式回归、混排间距与登记术语0偏差；1416条人工记录及其原脚本/登记依赖指纹有效。35处改动与各自修改前副本逐行核对，仅译文载荷变化，结构、ID、注释、BOM及换行保留；git diff --check通过。本批未重跑引擎Lint。

- **美术前半段继续连读**：新增756条人工记录，累计2172/37947条；本批在既有改动基础上修改3个文件29处译文，句式回归累计912条。修正展示对象、重复安慰、物品指代、寒暄、未完句与Chad口头语。规则归入style_guide和storylines。

  bar02关键返回路径出现eve1真值后调用eve2的情况，已留待结合call框架核实；未删除、移动或跳过相应译文，不以猜测掩盖可能的原脚本重复。其余完整事件触发与bar04继续待审，全文目标未完成。README未改，不构建RPA、不进行游玩验证、不提交或推送。
  本批验证：29个已修改翻译文件结构检查、912条句式回归、间距和2172条台账记录均通过；29处新增改动与修改前字节副本核对，仅译文载荷变化，结构、注释、ID、BOM及换行保留；git diff --check通过。本批未重跑引擎Lint。

- **画架与模特任务、中文优先审校**：bar04修正17处，重点包括Dexter两处错译、邀请口吻、指代、感谢回应和课堂衔接；全597条双语连读，另读mel01共享制作提示3条。按用户新要求改为先中文场景连读、发现疑点再回查原文，工具和台账已区分两种阅读方法。ano02中文连读121条，原文25–88行用于疑点核查，修改3处问答与称谓不一致。

  人工记录累计2886/37947条，全文任务仍未完成。932条句式回归、混排间距、人工台账及依赖校验通过；当前未提交译文的结构检查通过。未修改README，未构建RPA，未进行游玩验证。

- **威胁、慰问与遇袭主线**：按中文优先方式连读ano03–06全部740条，累计3626条。回查疑点后修改5处：苹果谚语直译、桌游称呼、三屏讨债中的两句及父子嘲讽回扣。原文已有的回忆差异和无现金分支叙述不一致保留并登记。当前4个已修改RPY结构检查通过，937条句式回归、混排间距、3626条覆盖指纹检查通过。README未改，不构建RPA，不进行场景游玩。全文审校仍未完成。
- **披萨店入职与换车**：完成ano07–09中文连读639条，新增11处修改：录用问答统一、pretty little head自然化及9处champ称呼。覆盖累计4265条。6个当前已修改RPY结构检查、948条句式回归、间距与覆盖指纹检查通过。README未改，无RPA构建和游玩验证；全项目人工审校尚未完成。
- **厨房教学与持枪解围**：完成ano10–11共647条中文连读，累计4912条。确认ano10既有分段惊叹没有缺失、移位。复核术语表发现上一批ano09的9处champ改名破坏既有专属称呼规则，已全部撤回，恢复冠军，并修正style_guide和对应台账；上一批其余两处修改保留。当前6个修改RPY结构检查、948条句式回归、混排间距及4912条人工记录指纹校验通过。README未改，未构建RPA、未游玩；全文目标未完成。

  本批额外运行全库audit_recurring_terms，返回1：Tony的champ共172处、13文件均匹配既有规则；但其他旧规则仍报告候选（包括deb_mall的sweetie及Judith食物感叹词）。这些尚需结合场景复核，不能声称全库术语检查通过，也未机械替换现译。

- **特殊订单与领养面谈后续**：完成ano12–13中文连读546条，修正2处普通对白的复述衔接与句式混用；累计5458条。7个当前修改RPY结构检查、950条句式回归、混排间距和覆盖指纹通过；此前全库术语候选仍待各场景复核，本批未重跑该扫描。README未改，不构建RPA、不进行游玩验证。
- **等待调查与后续预约**：完成ano14–15中文连读835条，修正1处复述问句，使走私中转站前后对应。首次/重复与旁观选择分别登记，不以文本相似替代场景判断。累计6293条；8个当前修改RPY结构检查、951条句式回归、混排间距和覆盖指纹均通过。旧术语候选继续待相关场景复核。README未改，无RPA构建、游玩或提交；全文任务未完成。
- **主线结尾与披萨店日常入口**：完成4个文件212条中文连读，本批未改对白。修复中文阅读工具误用old/new旧行号的问题，加入当前原文匹配检查；重读Tony相关菜单，确认不再把牛奶/车子显示在无关代码行，事件emit恢复正确显示。台账6505条及依赖指纹通过。本批没有新增译文变更，不重复运行已有句式检查；README未改，无RPA构建或游玩。全文与跨文件派发仍未完成。
- **Maria家庭后续**：完成3文件590条中文连读，mar_baby修改5处普通对白：三种出生分支夸赞、来店计划和故事否定接句。累计7095条。9个当前修改RPY结构检查、956条句式回归、间距及覆盖指纹通过。README未改，无RPA构建、场景游玩或提交；全文目标未完成。
- **Tony育儿与Maria日常**：完成4文件373条中文连读，mar_cook普通任务对白润色2处。累计7468条。10个当前修改RPY结构检查、958条句式回归、混排间距和覆盖指纹通过。共享停止菜单与旧术语候选仍待相应语境审校；README未改，无RPA构建、游玩或提交，全文目标未完成。
- **Maria房间场景**：完成3文件764条中文连读，修改4处普通对白：被逗回应、醒着询问、香味夸赞和球赛方向描述。累计8232条。12个当前修改RPY结构检查、962条句式回归、间距与覆盖指纹通过。README未改，无RPA构建、游玩或提交；全文任务未完成。
- **夜间分支衔接复核**：连读mar_dark全文369条，接读ano15收尾，修正ano15_pantry_reuse_06a807eb错误补译。累计8601/37947条。12个当前修改RPY结构校验通过；963条句式回归零不匹配；覆盖记录零过期；中英间距零不匹配。未改README，未构建RPA、游玩或提交。全量审校继续进行。
- **Tina初次与重复入口**：完成5文件266条中文连读及4处普通对白调整。13个当前修改RPY结构检查通过；967条句式回归零不匹配；覆盖零过期、中英间距零不匹配。累计8867条，全文审校未完成。README未改，无构建、游玩或Git提交。
- **Tina约会与金库**：完成371条中文连读，修正金库4处普通对白。14个当前修改RPY结构检查通过，971条句式回归零不匹配，覆盖零过期、中英间距零不匹配。累计9238条；全量审校未完成。README未改，无RPA构建、游玩或提交。
- **Tina孕产对白**：完成322条中文连读，调整14处普通对白，更新规则和本地路径记录。15个当前修改RPY结构检查通过；985条句式回归零不匹配；覆盖零过期、中英间距零不匹配。累计9560条，全文审校仍未完成。README未改，无构建、游玩或提交。
- **银行与车行本地对白**：完成6文件78条中文连读，修正1处短反问衔接。16个当前修改RPY结构校验通过；986条句式回归零不匹配；覆盖零过期、中英间距零不匹配。全文审校未完成。README未改，无构建、游玩或提交。
- **Erik入口与区域观察**：完成7文件78条中文连读，回查疑点后未修改译文；新增逐项覆盖记录。覆盖校验9716条、零过期、无漏列文件。本轮仅更新审校文档和记录，不重复运行无文本变更的结构与句式检查。README未改，无构建、游玩或提交；全文审校未完成。
- **Viv借书任务**：完成278条中文连读，修改8处普通对白。17个当前修改RPY结构校验通过；994条句式回归零不匹配；覆盖零过期、中英间距零不匹配。累计9994条，全文审校仍未完成。README未改，无构建、游玩或提交。
- **Viv前置辅导**：完成viv01的221条中文连读，疑点回查后保留现译。覆盖校验10215条、零过期、无漏列文件。本轮无RPY修改，不重复结构和句式回归。README未改，无构建、游玩或提交；全文审校仍未完成。
- **Viv诗歌及辅导**：完成358条中文连读，修改2处语义与连贯性问题。18个当前修改RPY结构检查通过；996条句式回归零不匹配；覆盖零过期、中英间距零不匹配。README未改，无构建、游玩或提交；全文审校仍未完成。
- **Viv考试前编舞任务**：完成630条中文连读，修改3处普通表达。19个当前修改RPY结构校验通过；999条句式回归零不匹配；覆盖零过期、中英间距零不匹配。README未改，无构建、游玩或提交；全文审校未完成。
- **Viv考试与菜单**：完成4文件187条连读，本轮未改RPY；新增共享菜单语境与法语问答铺垫两个待处理项。覆盖校验11390条、零过期、无漏列文件。README未改，无构建、游玩或提交。全文审校未完成，也未宣称已读区域无问题。
- **共享否定菜单修复**：完成Not really共享菜单四个源使用点的语境复核并修正一条译文。20个当前修改RPY结构检查通过，1000条句式回归零不匹配；覆盖11390条、零过期，中英间距零不匹配。本轮不虚增整场阅读数。README未改，无构建、游玩或提交；全量任务未完成。
- **图书馆本地对白**：完成4文件74条中文连读，未改译文；覆盖11464条、零过期、无漏列文件。只更新对应说明与审校记录，不重复无文本变更的结构测试。README未改，无构建、游玩或提交；全量任务未完成。
- **Judith场景连读**：完成251条中文连读，调整1处甜点惊叹。21个当前修改RPY结构校验通过；1001条句式回归零不匹配；覆盖零过期、中英间距零不匹配。README未改，无构建、游玩或提交；全量审校未完成。
- **学校角色入口**：完成58条中文连读，修正1处菜单主题。22个当前修改RPY结构校验通过；1002条句式回归零不匹配；覆盖零过期、中英间距零不匹配。README未改，无构建、游玩或提交；全文审校未完成。
- **同学入口连读**：完成42条中文连读，未改RPY。覆盖校验11815条、零过期、无漏列文件，未重复无文本变更的结构测试。README未改，无构建、游玩或提交；全量审校未完成。
- **校园区域连读**：完成7文件136条中文连读，保留现译。覆盖校验11951条、零过期、无漏列文件；无RPY修改，不重复结构回归。README未改，无构建、游玩或提交；全文审校未完成。
- **Tori成绩与实验任务**：完成377条连读，修正4处普通语义问题。23个当前修改RPY结构通过，1006条句式回归零不匹配，覆盖零过期、中英间距零不匹配。README未改，无构建、游玩或提交；全量审校未完成。
- **Konty连读**：完成36条、八组随机对白。无RPY修改，覆盖校验12364条、零过期、无漏列文件。README未改，无构建、游玩或提交；全量审校未完成。
- **Tori镜片任务**：tor02中文优先审校新增471条，累计12835/37947条，修正15处。全量审校尚未完成；README未改，无构建和游玩验证。

  校验：24个变更RPY结构通过，中英空格零异常，覆盖记录零过期。共享菜单Not really的认可记录同步为当前无句末标点的“倒也没有”，保留现有菜单文本。

- **Tori腰带任务**：tor03新增266条本地中文连读，修正13处；累计13101/37947条。全量审校仍未完成。
- **腰带故障后续**：tor04新增104条中文连读，修正8处；累计13205/37947条。全量审校仍未完成。
- **Tori血清任务**：tor05新增456条中文连读，修正14处；累计13661/37947条。全量审校仍未完成。
- **Tori主线收尾与重复入口**：Tori收尾及重复入口、血清界面新增238条中文连读，3处修改；累计13899/37947条。全量审校仍未完成。
- **商店与借阅入口**：商店与借阅共用流程新增44条，3处修改；累计13943/37947条，全量审校仍未完成。
- **商店角色接待**：三家商店接待新增56条，2处修改；累计13999/37947条，全量审校未完成。
- **Melody长笛任务**：mel01净增311条；修正15处措辞与1处说话人，累计14310/37947条，全量审校未完成。

  验证补充：结构比较唯一差异为mel01源285说话人由anon纠正为melody，已与7944原脚本核对；排除此单项后的结构与HEAD一致。常规结构检查对此项仍报差异，不记作全绿。

- **演出招募与卡拉OK**：mel02新增473条，9处修改；累计14783/37947条，全量审校未完成。
- **礼堂破坏事件**：mel03新增148条，5处修改；累计14931/37947条，全量审校未完成。
- **礼堂清理与庆祝**：mel04新增181条，5处修改；累计15112/37947条，全量审校未完成。
- **演出前夜行动**：mel05新增277条，5处修改；累计15389/37947条，全量审校未完成。
- **才艺演出与收尾**：mel06新增336条，9处修改；累计15725/37947条，全量审校未完成。
- **Melody日常与重复入口**：Melody日常与重复入口新增124条，无RPY修改；累计15849/37947条，全量审校未完成。
- **学校任务道具补读**：道具与校长入口新增22条，无RPY修改；累计15871/37947条，全量审校未完成。
- **Diane开工任务**：Diane开工与取铲子新增142条，1处修改；累计16013/37947条，全量审校未完成。
- **Diane搬运任务**：dia02新增139条，5处修改；累计16152/37947条，全量审校未完成。
- **Diane日常及园艺界面**：Diane日常及园艺界面新增26条，1处修改；累计16178/37947条，全量审校未完成。
- **健身入口与提示**：健身角色与界面新增45条，2处修改；累计16223/37947条，全量审校未完成。
- **教练与餐厅接待**：公共地点入口新增153条，3处修改；累计16376/37947条，全量审校未完成。
- **公共地点接待补读**：公共地点接待和区域提示新增33条，无RPY修改；累计16409/37947条，全量审校未完成。
- **Josie车行开场**：Josie开场新增393条，1处修改；累计16802/37947条，全量审校未完成。
- **购车交易分支**：购车交易与Josie日常新增158条，2处修改；累计16960/37947条，全量审校未完成。
- **披萨店日常补读**：披萨店日常新增13条，无RPY修改；累计16973/37947条，全量审校未完成。
- **Debbie开场连续审校**：Debbie开场三段剧情新增374条，无RPY修改；累计17347/37947条，全量审校未完成。
- **Debbie家务剧情连续审校**：修水管与帮忙家务新增381条，deb05修改4处；累计17728/37947条，全量审校未完成。
- **Debbie按摩后续审校**：deb06新增126条，修改5处；累计17854/37947条，全量审校未完成。
- **电影与购物连续审校**：电影与购物剧情新增522条，修改2处；累计18376/37947条，全量审校未完成。
- **重复购物分支审校**：重复购物及车库路径新增559条，修改7处；累计18935/37947条，全量审校未完成。
- **梦境与醒后对白审校**：梦境与卧室争执新增209条，无RPY修改；累计19144/37947条，全量审校未完成。
- **接吻教学与修车审校**：接吻教学及修车任务新增624条，修改2处；累计19768/37947条，全量审校未完成。
- **卧室与浴室后续审校**：卧室及浴室后续新增240条，修改1处；累计20008/37947条，全量审校未完成。
- **电视与夜访连续审校**：电视与夜访剧情新增347条，无RPY修改；累计20355/37947条，全量审校未完成。
- **入侵与陪睡连续审校**：入侵及失眠陪伴新增491条，修改2处；累计20846/37947条，全量审校未完成。
- **密谈与烘焙节目审校**：厨房密谈与烘焙节目剧情新增459条，无RPY修改；累计21305/37947条，全量审校未完成。
- **和解购物连续审校**：夜访与和解购物新增788条，修改1处；累计22093/37947条，全量审校未完成。
- **泳池与浴袍分支审校**：泳池与寻找浴袍新增342条，无RPY修改；累计22435/37947条，全量审校未完成。
- **夜间探索与回忆审校**：夜间探索与回忆新增428条，修改2处；累计22863/37947条，全量审校未完成。
- **正式约会连续审校**：deb26本地全分支中文连读新增858条，修改4处；累计23721/37947条，整体审校仍未完成。
- **泳池场景连续审校**：泳池首次与重复场景新增189条中文连读覆盖，修正1处短答；累计23910/37947条，全量审校仍未完成。
- **家中入口连续审校**：家中角色入口与环境提示新增245条中文连读覆盖，修改3处；累计24155/37947条，整体未完成。
- **家中物件连续审校**：家中物件提示新增118条中文连读覆盖，修改4处；累计24273/37947条，整体未完成。
- **电视事件连续审校**：电视Debbie事件新增765条中文连读覆盖，修改3处；累计25038/37947条，整体未完成。
- **Jenny电视连续审校**：Jenny电视事件与共用结尾新增218条中文连读覆盖，无译文修改；累计25256/37947条，整体未完成。
- **Jenny主线开端审校**：Jenny主线开端新增219条中文连读覆盖，无译文修改；累计25475/37947条，整体未完成。
- **Jenny照片连续审校**：拍照及回看场景新增241条中文连读覆盖，修改1处；累计25716/37947条，整体未完成。
- **Jenny交易连续审校**：Jenny交易与购买委托新增492条中文连读覆盖，无译文修改；累计26208/37947条，整体未完成。
- **Jenny同行购物审校**：录音转写说辞与同行购物新增477条中文连读覆盖，修改3处；累计26685/37947条，整体未完成。
- **Jenny电脑线索审校**：日记线索与电脑任务新增89条中文连读覆盖，修改2处；累计26774/37947条，整体未完成。
- **Jenny委托回报审校**：送礼与Cedric委托新增260条中文连读覆盖，修改5处；累计27034/37947条，整体未完成。
- **Jenny邀约连续审校**：直播邀约新增331条中文连读覆盖，修改1处；累计27365/37947条，整体未完成。
- **面具任务连续审校**：面具任务新增261条中文连读覆盖，无译文修改；累计27626/37947条，整体未完成。
- **首次直播连续审校**：首次直播及次晨新增237条中文连读覆盖，无译文修改；累计27863/37947条，整体未完成。
- **直播后索款连续审校**：后续直播与索款新增231条中文连读覆盖，无译文修改；累计28094/37947条，整体未完成。
- **望远镜后续审校**：望远镜后续新增206条中文连读覆盖，无译文修改；累计28300/37947条，整体未完成。
- **制服场景连续审校**：制服主题场景新增334条中文连读覆盖，无译文修改；累计28634/37947条，整体未完成。
- **影院场景连续审校**：跟踪者与影院场景完成本地连续阅读，修正2处，新增513条人工覆盖；累计29147/37947条，整体未完成。
- **关系对白连续审校**：关系争执与女友提议场景新增225条人工覆盖，无译文修改；累计29372/37947条。记录原文时间衔接疑点，整体未完成。
- **日常及女友体验连续审校**：日常与女友体验新增529条人工覆盖，修正3条；累计29901/37947条。整体未完成。
- **直播与前戏连续审校**：直播与前戏分支新增291条人工覆盖，无译文修改；累计30192/37947条，整体未完成。
- **泳池餐桌连续审校**：泳池与餐桌场景新增314条人工覆盖，无译文修改；累计30506/37947条，整体未完成。
- **夜间淋浴连续审校**：夜间与淋浴场景新增504条人工覆盖，无译文修改；累计31010/37947条，整体未完成。
- **电脑视频连续审校**：电脑提示与三段视频新增150条人工覆盖，无译文修改；累计31160/37947条，整体未完成。
- **家务场景连续审校**：吸尘与洗衣场景新增439条人工覆盖，无译文修改；累计31599/37947条，整体未完成。
- **厨房洗手台连续审校**：厨房和洗手台新增397条人工覆盖，修正2条；累计31996/37947条，整体未完成。
- **洗衣房入口与卧室连续审校**：洗衣房入口及卧室分支新增100条人工覆盖，修正2条；累计32096/37947条，整体未完成。
- **Debbie夜间来访连续审校**：夜间来访新增296条人工覆盖，修正1条；累计32392/37947条，整体未完成。
- **留宿岛台连续审校**：留宿与厨房岛台新增198条人工覆盖，无译文修改；累计32590/37947条，整体未完成。
- **Debbie淋浴连续审校**：Debbie淋浴新增527条人工覆盖，修正3条；累计33117/37947条，整体未完成。
- **林间及影院连续审校**：林间初遇及影院柜台新增19条人工覆盖，修正1条；累计33136/37947条，整体未完成。
- **设备提示与Roxxy连续审校**：设备提示和Roxxy日常新增69条人工覆盖，无译文修改；累计33205/37947条，整体未完成。
- **物品望远镜连续审校**：零散互动与望远镜场景新增53条人工覆盖，无译文修改；累计33258/37947条，整体未完成。
- **隔间对白连续审校**：隔间对白新增162条人工覆盖，无译文修改；累计33420/37947条，整体未完成。
- **隔间第二批连续审校**：隔间对白新增72条人工覆盖，修正1条；累计33492/37947条，整体未完成。
- **Jenny怀孕第一段连续审校**：怀孕场景第一段新增89条人工覆盖，无译文修改；累计33581/37947条。jen_baby从源259继续，整体未完成。
- **Jenny怀孕第二段连续审校**：怀孕第二段新增116条人工覆盖，修正1条；累计33697/37947条。下一段从623继续，整体未完成。
- **Jenny怀孕第三段连续审校**：怀孕第三段新增157条人工覆盖，无译文修改；累计33854/37947条。下一段从945继续，整体未完成。
- **Jenny怀孕第四段连续审校**：怀孕第四段新增139条人工覆盖，修正2条；累计33993/37947条。下一段从1314继续，整体未完成。
- **Jenny怀孕第五段连续审校**：怀孕第五段新增219条人工覆盖，无译文修改；累计34212/37947条。下一段从1781继续，整体未完成。
- **Jenny怀孕末段连续审校**：Jenny怀孕末段新增209条人工覆盖，修正6条；累计34421/37947条。整体审校仍未完成。
- **Debbie怀孕第一段连续审校**：Debbie怀孕第一段新增317条人工覆盖，修正1条；累计34738/37947条。下一段从847继续，整体未完成。
- **Debbie怀孕第二段连续审校**：Debbie怀孕第二段新增175条人工覆盖，修正3条；累计34913/37947条。整体未完成。
- **Debbie怀孕末段连续审校**：Debbie怀孕末段新增281条人工覆盖，修正1条；累计35194/37947条。剩余界面、动态文本与外部衔接继续审校，整体未完成。
- **电脑界面及邮件连续审校**：电脑页面及邮件新增77条覆盖，修改11处；累计35271/37947条，整体未完成。
- **手机与背包界面审校**：手机、背包与HUD新增27条人工覆盖，修正2处。累计35298/37947条，整体未完成。
- **任务提示首段审校**：任务提示首段修正10条，累计覆盖35364/37947条，整体未完成。
- **任务提示第二段审校**：任务提示第二段修正6条，累计35388/37947条，整体未完成。
- **任务提示第三段审校**：任务提示第三段修正5条，累计35409/37947条，整体未完成。
- **任务提示第四段审校**：任务提示第四段修正5条，累计35443/37947条，整体未完成。
- **任务提示第五段审校**：任务提示第五段修正3条，累计35472/37947条，整体未完成。
- **Pink频道账号修改复核**：jen_tv第31行与jenny_laptop第103行仅将Pink Channel账号改为Pink频道账号；已结合前后文和差异复核，保留修改并刷新两处指纹，不增加人工覆盖。
- **任务提示第六段审校**：任务提示第六段修正4条，累计35483/37947条，整体未完成。
- **任务提示第七段审校**：任务提示第七段修正4条，累计35503/37947条，整体未完成。
- **任务提示第八段审校**：任务提示第八段修正4条，累计35525/37947条，整体未完成。
- **任务提示第九段审校**：任务提示第九段修正5条，累计35550/37947条，整体未完成。
- **任务提示第十段审校**：任务提示第十段修正4条，累计35567/37947条，整体未完成。
- **任务提示第十一段审校**：任务提示第十一段修正5条（含回修611），累计35583/37947条，整体未完成。
- **等待日期漏译补齐**：lang.wait五种返回值原无独立译文，已在bytecode_strings补齐今天、明天、后天、几天后、一周左右后。新增5条独立人工覆盖，总量变为37952条；该文件原627条仍未计覆盖。与step的日期前置表达相接，具体时段映射仍待后续核对。
- **jos_trade菜单修改复核**：复核第823、831行的“算了”“不买了”菜单标点调整及源260、365拒绝购买分支，保留修改并刷新既有覆盖。未增加新覆盖；车型中英相邻无空格已与现记录一致。
- **任务提示第十二段审校**：任务提示第十二段修正6条，累计35614/37952条，整体未完成。
- **任务提示第十三段审校**：任务提示第十三段修正2条，累计35627/37952条，整体未完成。
- **任务提示第十四段审校**：任务提示第十四段修正6条，累计35650/37952条，整体未完成。
- **任务提示第十五段审校**：任务提示第十五段修正3条，累计35669/37952条，整体未完成。
- **任务提示第十六段审校**：任务提示第十六段修正4条，累计35688/37952条，整体未完成。
- **日期覆盖位置复核**：五条日期文本完整未变，仅整体上移两行，已按原指纹确认并更新覆盖行号；文件其余627条仍未覆盖，不因刷新文件校验值而计入。

  补充：本次文件变化包含未审条目Miss Dewitt删除及Miss DeWitt译名调整，留待专审；全库现37951条，当前文件剩余626条未审。

- **任务提示第十七段审校**：任务提示第十七段修正4条，累计35707/37951条，整体未完成。
- **任务提示第十八段审校**：任务提示第十八段修正4条，累计35722/37951条，整体未完成。
- **任务提示第十九段审校**：任务提示第十九段修正5条，累计35737/37951条，整体未完成。
- **任务提示第二十段审校**：任务提示第二十段修正3条，累计35749/37951条，整体未完成。
- **任务提示第二十一段审校**：任务提示第二十一段修正3条，累计35764/37951条，整体未完成。
- **任务提示第二十二段审校**：任务提示第二十二段修正3条，累计35774/37951条，整体未完成。
- **菜单功能批量审校**：将src/menu下12个翻译文件作为一批连读中文，集中核对设置、模式、存档、图鉴和制作人员的原文及界面用途。修正操作说明直译，统一存档备注措辞；补齐7944版图鉴引导的两条新原文，保留旧版翻译兼容。月份和June不作全局替换。此批仍需共享字符串与动态标签复核，不据此宣称全项目完成。后续按功能成批处理、成批验证，停止逐文件零碎汇报。
- **功能批次审校与登记**：菜单12文件与小游戏交互21文件作为功能批次完成本地中文连读及界面语境复核，逐条记录覆盖；本轮22条修改。相机缓存满、ATM利率、限时提示、调酒/吸乳触屏与键盘提示、受孕轮盘统一措辞。外部逻辑和动态字段仍待复核。

  菜单批次追加复核：寿司店菜单返回值接入deb26点菜分支；sushi分支键保持不变，其余译后菜名用于点菜和数量回读。修正“Why don’t you pick something?”为让对方点菜的建议，并自然化服务员回应。lewd新增及兼容条目已按源注释行号归位。

- **共享界面批次**：共享界面及引擎文本两文件416条已按功能连读，修正77条；人工覆盖累计36350/37953。引擎疑点对照7944原始rpyc的只读解编副本，不启动游戏。兼容字符串运行使用情况仍待确认。
- **地点与场景名称批次**：地点功能批次完成185条本地阅读，修正21条；清理重复空注释并按当前源顺序归位，所有旧原文键保留。地图/场景专名与普通词语差异仍需在后续动态引用中检查。
- **角色资料批次**：角色资料44条完成本地连读及原文复核，修正3条，人工覆盖累计36579/37953。动态资料页与别名调用仍需收尾检查。
- **多任务链集中审校**：本批31条修正，新增130条人工阅读覆盖，累计36709/37953。step仍为部分完成，1509起待续；既有语义及外部依赖疑点未清除。
- **剩余任务链批次**：剩余130条任务提示及一条补译已连读登记；修正22条并新增Consum-r精确匹配键。人工覆盖36840/37954。step本地文本已读完，但早期记录的疑点及外部任务条件仍待收尾。
- **道具分组审校**：道具批次本地连读170条并修正16条，人工累计37010/37954。prop源251起待续，典故与任务引用尚未全部结案。
- **道具分组续审**：道具第二批修正13条，阅读覆盖至源372；人工累计37090/37954。
- **道具分组第三批**：道具第三批新增80条人工阅读、修正12条，累计37170/37954。源504起待续；Rump庄园名称差异及药品等后续需统一复核。
- **道具合组收尾**：剩余125条道具说明集体阅读，修正15条，并将Sink恢复到源34位置。累计37295/37954为人工阅读覆盖，不等同于跨事件复核完成。
- **共用界面碎片合组**：共用界面与辅助入口合组：新增33条人工阅读，修正7条。仍保留跨文件共享键、重播入口和字节码日记拼接待审；未执行场景游玩。
- **字节码界面合组**：字节码末段T983起合组阅读，修正两处经调用确认的界面误译。阅读记录不等同于实际日记拼接或短信前后文完成，继续保留外部复核状态。
- **日记事件分页核对**：新增tools/read_diary_pages.py，仅解析字节码注册，不执行游戏代码，不自动授予人工覆盖。已生成事件分页并连读开篇两页。jen15_bed2第7行仅角色变量；jen22_post第9行仅标点颜文字，不是漏译。全日记分页提取成功不代表全日记已读。
- **日记八页合组**：日记下一组合读8页，新增70条阅读覆盖，未修改译文。当前36页中已有10页按事件内顺序连读。页读取记录增加diary_pages事件键、事件内页序与译文行号；事件解锁时序仍待复核。
- **日记旁注与接续合组**：日记再合读8页，新增67条人工覆盖；累计18/36页按事件内行序阅读。未改写译文，完整标签已用于疑点复核，事件解锁及屏幕排版仍未宣称完成。
- **日记剩余十八页合组**：剩余18页日记合组连读完成，新增137条人工阅读记录；36/36页均有事件键与页内行号记录。仅为页内文字覆盖，尚未完成事件解锁时序和跨事件衔接审核。未修改译文。
- **本地文字阅读收尾**：剩余196条字节码文本完成中文初读，修正2条。全库37954条现均有本地文字阅读记录；这并不满足实际场景和分支全审完的目标。下一阶段必须按现有external_event_followup与dependencies逐项核实，不能仅据100%本地覆盖宣告完成。
- **日记写入链与延迟事件**：日记依赖复核推进：已看Book储存/读取、翻页逻辑，以及jen16正常/重试和jen07/08延迟写入函数。manual_review新增event_checks分别记录已确认静态行为与调度层待核，不增加重复人工阅读数量、不取消全局external_event_followup。
- **日记事件返回值复核**：完成日记clear/abort/next调度语义复核，并更新event_checks状态：延迟日记从dispatcher_review_pending缩小为reattachment_review_pending。jen16补核错过入口无日记写入，仍保留入口匹配与互斥待核。未增加文本覆盖数、未修改译文。
- **提取文本按用途拆分（当前维护规则）**：完成提取文本解耦：原聚合文件631条拆为extracted目录下9个独立rpy。已迁移批准译法规则和人工覆盖记录，日记事件页的translation_lines对应新文件行号；原有未完成的事件依赖保持待核。新增extracted_routes.json记录后续增量的源码归属。此次未修改README、未构建RPA、未游玩场景。
- **短信发送者与主语复核**：短信37个注册事件已核对发送者并重读；修正2条指代错误，同步规则与审校行号。事件发送条件仍标trigger_followup，不将注册信息核对等同于时序全部完成。
- **卡拉OK邀请与短信合组**：完成卡拉OK邀请对白与两条Erik回复的调用顺序复核，修正4条口语措辞；保留排期生成与发件历史插入待核。
- **手机消息存储与排期复核**：短信后续：两条Erik回复的调用、储存、显示顺序及rec排期已静态核实；对应message_events关闭这两项trigger_followup。主角发件文本另建insertion_unconfirmed，不把直接引用扫描无结果等同于未使用。其他短信和跨事件任务仍待核。未修改译文。
- **拆分后的短信加载兼容修复**：补修拆分遗漏：sms_fix.rpy原仍读取已删除bytecode_strings.rpy，异常会清空映射。已改为扫描extracted目录，保留原表达式过滤和回退逻辑。隔离测试验证37条短信、307条映射以及新增分类文件；此前仅结构/覆盖校验未覆盖此运行时依赖，现补上回归检查。README未改、未构建RPA、未进行场景游玩。
- **提取文件按出现顺序整理**：按用户要求完成9个提取文件的源码顺序整理，未改动任何old/new内容；日记恢复事件、页、行的连读次序，短信保持注册顺序。未构建RPA、未更改README、未进行游玩验证。
- **调色结果与重试对白复核**：闭合mini/paint.rpy的外部调用依赖并取消该文件external_event_followup；bar05只关闭调色结果这一检查点，其他待办继续保留。本批无译文修改，覆盖总数不增加。
- **简单难度与任务反馈合组**：合组核实烹饪/送餐/园艺的简单难度跳过契约与送餐结果对白；pizza_boxes结果及结工资对白重读。无译文修改，新增结构化检查点；正常小游戏结果产生及工资结算代码仍保留待核，不关闭这些整文件的外部标记。
- **已完成的规则修复（剧情未全面精修）**：| 文件 | 修复内容 | 后续要求 |

  |---|---|---|
  | `tl/zh_hans/base_box/sets.rpy` | “托尼披萨店”恢复为 `Tony披萨店` | 后续结合资源调用统一地点名称 |
  | `tl/zh_hans/bytecode_strings.rpy` | 四处手机任务提示将字面 `Anon` 按玩家视角改为“你”；玩家可见标签统一为 `{dom=强势}`、`{sub=顺从}`；恢复 `Sluttygram` 英文专名，并补译 Debbie 的洗衣篮手机留言；其他姓名/变量保持原状 | 后续完整复核资源字符串 |
  | `tl/zh_hans/res/meta/prop.rpy` | “凯文”恢复为 `Kevin`；按界面文本使用中文双引号：“光膀子的壮汉！” | 后续完整复核资源字符串 |
  | `tl/zh_hans/res/meta/step.rpy` | “朱迪丝”恢复为 `Judith` | 后续完整复核资源字符串 |
  | `tl/zh_hans/src/game.rpy` | `anon`、`Anon` 保持英文原拼写和大小写 | 后续完整复核全局字符串 |
  | `tl/zh_hans/src/plot/ano01.rpy` | 将 12 处英文纯省略号误写的 `??` 全部恢复为中文省略号 `……` | 已随完整文件精修复核 |
  | `tl/zh_hans/src/plot/tor05.rpy` | 定向统一7处血清材料`horny toad`／`horny toad extract`为“发情蟾蜍”／“发情蟾蜍提取物”，补修`boys' locker room`为“男生更衣室”、`Consum-R`英文店名及相关中文省略号 | 后续仍须按文件名顺序完整通读全文件，本次仅完成与`misc_toad.rpy`直接相关的连续性修复 |

### 2026-09-12

- **非露骨前后对白句式统一**：本轮统一任务提醒、真人模特邀约、纹身草图说明、住院寻人提示、育儿替代分支、关闭场所提示和辅助朗读名称，新增 122 处修改，涉及 23 个文件；上一轮修订保留。
- **剩余语义问题修复（当前源码）**：- 修正2个翻译文件共27处：8处剧情阶段提示、14处住宅客厅提示、3处直播表达及2处日记歧义。原文、变量、格式标签与脚本结构不变。
  - 术语和语境边界归入terminology.md、english_residuals.md、recurring_terms.md；句式基准扩展到141条。
  - 全仓323个翻译文件校验、141条句式回归、登记术语及中英文间距检查通过。未进行场景游玩验证；静态检查不代表所有对白均已逐句精修。
  - 本轮不改README，不构建RPA。以下归档信息是先前构建记录，不包含本轮27处源码修订。
- **清理7944的Lint提示（当前结果）**：- 按用户要求撤回README的全部本轮修改，README相对HEAD无差异；不进行场景游玩验证。
  - 依据7944引擎的`default_translates`与`language_translates`实际清单，移除22个文件中的171个orphan翻译块，不再保留这些旧版遗留块。未删除任何当前默认翻译标识；仅移除1条不再有对应原文的句式基准，现有114条。
  - 默认中文启动脚本的初始化优先级从1000调整为999，仍在普通初始化之后执行，消除超出有效范围的提示。
  - 在全新隔离目录进行compile与Lint：无异常回溯，Orphan Translations及初始化优先级提示均已消除。Lint仅保留引擎通用的`config.check_conflicting_properties`检查建议和测试说明；不通过禁用Lint掩盖问题。
  - 全仓323个翻译文件校验、114条句式回归、术语及间距检查通过。当前引擎报告34,840个中文对白块。
  - 已重新编译并构建`dist/zh_hans.rpa`：651个文件、46,058,563字节，逐文件校验通过；SHA-256：`7c33f43386d96478df0c3a489d4b0b772500698fa396dc92cd6526f4706f99ac`。以下旧构建结果为历史记录，不代表当前产物。
- **7944完整检查与编译包验证**：- 本轮起点为用户已提交的`b465e25`；以用户指定的`21.0.0-wip.7944`游戏本体为最终依据，在独立目录验证，不安装到用户游戏或改动其存档。
  - 从原始`src.rpa`反编译363个文件，全部成功；剧情原文注释摘要匹配34,862条，差异0条，另127条不能由本工具直接核实。恢复64处错误注释，修复51处译文／显示控制内容，涉及旧版遗留块及对应错误；新增1条日记漏译。
  - 日记按字节码常量中的36页、296条非空字符串核对映射和格式标记。294条有译文，剩余2条仅含姓名变量或表情符号；保护标记差异0。确认实际界面按页内行序显示，不按翻译文件顺序拼接。尚未逐页做视觉排版验收。
  - 全仓323个翻译文件校验通过；115条句式基准、全部登记术语和混排空格检查均为0 mismatch。另核对15个修改文件，变动仅限译文、64处已验证原文注释与1组新增字符串，程序结构保持一致。
  - Ren’Py 8.5.3在完整7944隔离副本中compile通过，无异常回溯；运行`translate zh_hans`未生成新增文件、未发现空译文。实际引擎加载的中文翻译含35,011个对白块。
  - Lint已运行：保留旧版orphan翻译、原有`init 1000`优先级警告及检查冲突属性的建议。不是“零提示”，也不代替逐场景游玩。
  - 按“先编译、再打包”生成`dist/zh_hans.rpa`：651个文件、46,099,218字节，含323个编译脚本。归档与编译目录逐字节验证通过；仅安装RPA的第二个隔离副本确实加载zh_hans，Lint正常完成。SHA-256：`955f29bcfede1ee8431893c06f967037cfe0bb66ad6d246f278aadcc36c2294e`。
  - 新增`--require-compiled`防止把缺少编译脚本的源码包误当作可安装包；已验证其能拒绝缺少323个编译脚本的目录。本轮未提交、推送或发布。
- **发包后全仓静态检查与部分语义修订**：保留既有手工修改，对323个RPY文件、38,110对文本进行静态扫描。本轮修订25个文件、123处文本，涵盖人物资料、称谓、指代与中文表达。结构、登记术语和混排空格检查通过；全仓逐句审校及游戏内验证尚未完成。规则、人物信息和待查项已分别归入风格指南、角色档案、术语表与重复表达记录。
- **Debbie 的 mister 语境修正**：复查 Debbie 的8处 mister：7处指 Anon，其中5处“先生”按语境改为“你这小子”“小坏蛋”或直接表达警告、拒绝；已合适的电视提醒与庭院“小坏蛋”保留。电话中对威胁者的1处不改。同步更新术语、角色档案和审计规则。
- **非地名英文残留**：修复10条目标字符串：2条气泡编辑器操作、1句完整日记、1处lite、1处mesmerizing、1处LARPer、3处物品名及1条网页评论。非英语与混合语言句本轮不改；保留理由和开发占位问题见 `english_residuals.md`。新增4条术语审计规则，按用户说明恢复12个月份全称为英文，撤掉June校验例外；防止共享字符串翻译影响角色姓名。
- **地名与中英文间距专项**：再次排查：Consum-R→购乐百货（19处）、Hillside Mall→山畔商场、Rusty Angus→锈牛酒吧、Glazies→糖霜甜甜圈店；另修正灯室、房车营地、育幼院、小客厅、竞技场的 UI 译名，合计27处。同步更正 Consum-R 保留英文的旧规则，并增加5条场所名称审计规则。

  后续按用户确认，将 Ara Ara 的 UI、菜单、任务和对话共10处统一为“啊啦啊啦”，同时将欢迎词调整为“欢迎光临……”，保留店名兼招呼语的日式韵味。
  对照两份 sets.rpy，核对 18 个地点专名；统一 Cosmic Cumics→宇宙漫画、Cupid→丘比特、Saga Financial→传说金融、Ara Ara→啊啦啊啦、Sugar Tats→甜蜜纹身、CineSaga→传说影院。按用户意见与场所设定同步修订 UI：Pink→粉色诱惑、Retro Strike→复古全中。Raven Hill 的 11 处完整名称已为渡鸦山，无旧译残留。
  全仓清理 32 个文件中 111 条译文的中英文间空格，保留英文词组内部空格及程序标记。同步更新 terminology.md、style_guide.md、recurring_terms.md 与 recurring_terms.json，增加 16 条地名规则及只读间距审计工具 tools/audit_mixed_spacing.py，并清除旧文档（含 storylines.md）中要求店名保留英文的冲突规则。本次完成源码修复与静态验证，未构建 RPA、未进行游戏内验收。
  更新时间：2026-08-06

- **重复句式与相似分支收敛**：按用户调整后的范围执行分组复查，不要求全仓逐句重译。新增122处修改，涉及23个文件；113条已确认句式纳入回归基准。候选分组规模、语境例外和源文对应待查项见 `recurring_terms.md`，工具与规则见 `style_guide.md`。上一轮123处修改继续保留。

  发包对比基线为 `v21.0.0-wip.7944` 的实际 `zh_hans.rpa` 附件（2026-09-02更新），不能直接用指向旧目录的标签代替。附件 SHA-256：`b7c7976c1f74d205f2794512e34adf991919a33d96ba1755a1f46a2d839924bf`。本轮开始 HEAD 为 `09a055c`；开始时相对附件有335条差异，分布于75个文件。
  未运行游戏内场景验证、Ren’Py compile/lint，未构建或发布新RPA。日记抽取字符串的整页拼接仍需运行时验证；`tin_baby_*` 开发占位继续按 `english_residuals.md` 登记待查。
  本轮验证：全仓323个翻译文件结构检查通过，累计45个修改文件相对HEAD结构检查通过；113条句式基准、全部登记术语、中英文间距均为0 mismatch；`git diff --check`通过。新工具已验证重复分组、高相似检索、译文偏离／原文缺失检测和只读行为。

- **ano10上下文遗漏修正**：此前清理孤立块时未检查替代块的extend衔接，导致有效39869a88保留“哦。”，与后续“的。天哪。”不连贯。本次将其修正为“我。”，保留7944有效ID和动作参数。对171个已删除块按原文文本在对应7944剧情文件检索，并筛查命中附近的extend，候选均落在此处同一连续表达；该筛查不等于所有分支已完整人工审校。清理要求已补入style_guide.md，具体句链归入recurring_terms.md。
- **翻译块顺序及源码行号归位**：从7944引擎读取有效ID的源码路径与行号，对47个文件进行完整块归位或注释修正，共补齐／修正5265条位置注释。按ID比对确认对白和动作参数未被改写；所有34841个有效中文对白块的源码位置与顺序核对通过。ano10的39869a88归回原文299行，deb_lobby的66773ff1归回101行。Python翻译块不参与对白排序，字符串表保留原状。README不改，不构建RPA，不进行场景游玩验证。
- **非露骨前后对白第一批（未完成全角色全场景审校）**：- 实际修改9个文件、67处译文：deb_lobby、deb_mall、deb_visit、jen_gfe、jud_stall、mar_door、mel_office、tin_dusk、viv_office。只改译文，保留原文注释、行号、ID、动作参数与源码顺序。
  - jud_stall、mar_door、mel_office、tin_dusk、viv_office、deb_lobby已读取全文英中对照；仅修改其中非露骨的邀请、拒绝、问候、收尾等内容。deb_mall、deb_visit、jen_gfe本批核对了相关入口、购物陪伴、次晨和告别段落，不能据此标记整文件完成。jen_shower的收尾已查看，本批未修改。
  - 修复书面化和直译句式、Jenny挖苦口吻、Tina预约确认重复、Debbie日常关照及Rebecca姓名误译。角色规则归入characters.md，重复表达归入recurring_terms.md，回归基准总计204条。
  - 9个变更文件结构校验、204条句式回归、混排间距及变更范围术语检查通过。未构建RPA、未改README、未进行场景游玩验证。
  - 未完成范围：其他初次／重复关系场景，以及本批大型文件中未覆盖的非露骨前后对白，仍需按实际分支逐场景检查。320条启发式候选仅用于定位，不能当作全部场景覆盖率；本记录不宣称完成“所有主角与其他角色”的全面润色。
- **全角色、全场景非露骨前后对白专项收尾**：在上一批67处修改之后继续完成本轮系统复核，基线HEAD为357713f。本轮实际新增243处译文修改，涉及44个剧情文件；上一批已提交的修改继续保留，不重复计入。覆盖与人工阅读口径见file_inventory.md；没有把关键词候选数量当作全部场景覆盖率，也不宣称全部对白逐句精修。

  主要完成：角色口吻与重复分支统一，初次／再次／忙碌拒绝及孕育后续核对，主客体和单复数纠错，预约星期、收尾指代及短句否定极性修正；修复deb13的9处`[when[1]！l]`格式转换损坏。仅修改RPY译文载荷，保留源注释、ID、源行号、动作、顺序、BOM与换行方式。补强变量转换审计，已有规则分别归入characters、storylines、style_guide、recurring_terms及english_residuals，句式回归增至433条。
  验证：全库323个翻译文件通过结构检查；433条句式回归、全库登记术语、中英文混排间距均0偏差；34818条可核实原文注释0差异；34841个有效对白块位置和顺序0问题；嵌套变量转换回归4项通过。7944隔离环境Lint未报告翻译错误，保留引擎建议开启config.check_conflicting_properties的通用提示。
  未改README，未构建或发布zh_hans.rpa，未进行场景游玩验证，未提交或推送。review_2026-09-12.md保持删除。实际游戏中的视觉呈现、日记动态拼接，以及当前版本源脚本的开发占位仍不在本次静态验证的保证范围内。

- **分段对白连贯性专项**：本轮基线HEAD为8a141d7，开始时工作区干净。新增62处译文修改，涉及22个剧情文件。修复分段语序、重复原因句架、分支共用关联词、回应中的too、关系从句误译、工具与时间指代，并保留原文的口吃、打断和有意重启。没有增删或移动翻译块；源注释、位置、ID、动作、变量、标签、BOM及换行均保留。

  覆盖口径：以7944引擎初始化后的节点关系建立静态路径，映射34827个源剧情对白节点，提取35089对相邻对白。人工连读1592对核心分段候选和1531对补充停顿／跨说话人候选，共3123对；其中包含全部26处extend衔接（21处有文本或计时内容，5处为空），并对疑点回查完整英中句组及源分支。亲吻、沉默等中间节点也参与上下文判断。候选对存在共享句和重叠，不代表3123个独立场景，也不等于所有34827条对白逐句重译。
  静态路径保守枚举if／menu及可解析call／return、jump，不执行条件求值。konty和school_pa两处动态跳转的8个／23个目标label已作为独立入口纳入遍历，但没有验证运行时随机值、seed或自定义语句的所有行为。没有进行场景游玩，不能把本次结果称为全部实际分支的游戏内验证；无分段标记的其他隐含衔接仍可能需要后续语境复核。
  规则分别归入style_guide.md、recurring_terms.md、storylines.md；句式回归增至494条，并支持按翻译ID限定语境。补齐校验器对nvl clear后7条教程文本的识别，新增6项测试，覆盖清屏后配对、控制流隔离、同源句ID限定、缺失／错误ID及旧规则兼容。
  验证完成：全库323个翻译文件通过结构检查；62处修改与逐文件备份逐行核对，仅译文载荷改变；494条句式基准、混排间距和登记术语0偏差；34818条源注释0差异；34841个有效块的位置及顺序0问题。6项工具测试通过。最终7944隔离Lint未报告翻译错误，仅保留config.check_conflicting_properties的引擎通用建议。
  README未改，不构建zh_hans.rpa，不进行场景游玩验证，不提交或推送。review_2026-09-12.md保持删除。

- **既有露骨对白忠实性、语义及衔接复核**：本轮基线HEAD为a23b5b2，开始时工作区干净。在已完成的连贯性专项之上，新增51处译文修改，涉及16个剧情文件；上一轮已提交的修正不重复计入本轮数量，未扩写场景。主要修复施受关系、动作含义与阶段、分段位置重复、缺失的姿势／地点／持续状态、力度擅自增强和喘息误作笑声。

  阅读口径：逐条查看1122条核心关键词英中候选（含非性含义，需排除），另从655条动作／姿势补充候选中筛查相关项，并补查came／coming、swallow等词形。候选用于发现问题，不等于1122个独立场景。疑点回查源注释、说话人、动作和连续句组；修改后再沿7944节点关系连读前后。未声称所有对白已逐句重译，也没有用关键词数量作为全场景覆盖率。
  规则归入style_guide、characters、storylines、recurring_terms及english_residuals；句式回归累计545条。保留源文的停止／拒绝、疼痛、内外射及条件区别，不把短句或部位词全局强化。
  验证：323个翻译文件通过结构检查；51处变更与修改前副本逐行核对，仅译文载荷变化，原注释、ID、行号、动作、变量、格式、BOM和换行保留；545条定译回归、混排间距和登记术语0偏差；34818条源注释0差异；34841个有效翻译块位置与顺序0问题。7944隔离环境Lint未报告翻译错误，仅保留config.check_conflicting_properties的引擎通用建议；git diff --check通过。
  遵照用户限制，README未改，不构建zh_hans.rpa，不进行场景游玩验证，不提交或推送；review_2026-09-12.md继续保持删除。静态检查不替代实际画面和动态分支验证。
  用户反馈修正：上一轮对Tina的pound处理削弱了原有口吻，已恢复tin_dusk_lounge_2f51d8bc及tin_vault_vault_merge1_ad6e7bb6原译，并更新两条回归及风格规则。上一轮51处修改中这2处撤回，当前保留49处译文修改；不撤回已核实的语义纠错。

- **全面筛查后复核**：基线HEAD为01e285f，开始时工作区干净。本轮净修正100处译文、16个翻译文件，主要补上此前漏检的Jenny日记多片段语序、词义和指代问题；同时复核重复句与前轮改动，纠正把身体反应写成动心、把当下体验泛化为关系表白等偏移，保留用户认可的粗口力度。覆盖口径见file_inventory.md，规则归入style_guide、storylines、recurring_terms，句式回归累计638条。

  与修改前副本逐行核对，100处均仅改译文载荷，未增删或移动翻译块；源注释、ID、源行号、动作、变量、标签、BOM及本地换行保留。工作过程中出现jen24、jen26各一处外部修改，保留，未计入上述100处。
  验证：323个文件结构检查、638条句式回归、登记术语和混排间距检查通过；34818条源注释无差异，34841个有效翻译块位置与顺序无问题。7944隔离Lint未报告翻译错误，仅保留config.check_conflicting_properties通用建议。
  README未改，review_2026-09-12.md保持删除；不构建RPA，不进行场景游玩验证，不提交或推送。日记已静态整页连读，但实际字体布局、旁注位置和动态选页未作游戏内验证；源文已有开发占位及异常格式没有以改译文掩盖。静态校验与疑点复核通过，不等于所有文本已无可改进。

- **称谓、叙事分类及含混对白复核**：本轮修改7个翻译文件、15处译文：10处Jenny姓名后置公主称谓（含斜体）、2处Narrative孕期分类、1组直播收入与介意事项的问答、1处拉长粗口误译。全库扫描同类称谓、Narrative及短粗口候选，保留语义正确的“去你的”等表达。规则归入style_guide、terminology、storylines，句式回归累计653条。保留翻译块、原文注释、源码行号、动作、变量及标签；README不改，不构建RPA，不进行场景游玩验证。
- **继续润色自然度**：本轮修正3个文件19处译文：Jenny日记16处、ano13领养问答2处、viv03诗歌回应1处。按已有7944日记页序连读，筛查口头填充词、指代、评价对象和英语句架残留；保留标签、旁注、变量、原文注释、ID、源行号与动作。规则归入style_guide和storylines，句式回归累计672条。此次是明确候选的语境润色，不代表全部对白逐句精修；README不改，不构建RPA，不进行场景游玩验证。
- **口头语、指代与语气继续优化**：本轮修改9个剧情文件、18处译文；复核短回应的肯定、勉强接受及不以为然差别，明确问人、调频、真假吉他等对象，调整日常劳动及住院问候的书面句架。保留语境合适的既有译法，没有全局统一所有If you say so。规则归入style_guide、storylines，回归累计690条；不改README，不构建RPA，不进行场景游玩验证。
- **背包与 PC 愿望单物品名一致（第一百零一批）**：`res/meta/prop.rpy` 的物品名来自 `prop.rpym` 的 `prop.*.name`，PC 直播愿望单写在 `src/mini/pc.rpy`，两处英文源键不同，Ren'Py 字符串表按整串精确匹配，不会自动对齐。逐项比对 10 组同名道具（Fuck-Hammer／Drilldo、Glow in the dark Butt plug、Dual sybian、UltraVibrator 2000、The Doom Dong、Sex Doll "Dirty Harold"、DarthMoan、BAD MONSTER、Electro Clit、The Orcette）后确认同名，并修 2 处游戏内仍显示英文的漏译：PC `/confirmation` 页 `Congratulations!` 补“恭喜！”，愿望单 `else` 分支 `- Electro Clit\n` 补“- 电击阴蒂棒\n”。

  `UltraVibe 2000` 按用户 7944 定稿由“保持英文型号”改为中文“超感振动2000”，同步 `step.rpy` 任务 todo／hint 2 处与 `jen10.rpy` 对白 6 处（Ivy 复数口吻作“超感振动棒”）；`prop.rpy` 一侧随用户手改定为“超感振动2000”，PC 侧由“超振棒2000”跟进。品牌随用户手改对齐：`deb13.rpy` 的 `Is this the Saga Car Dealership?` 由“SAGA汽车经销商”改为“请问是传说车行吗？”，与“传说金融／传说影院”及 `step.rpy`“车行”一致。用户同期手动回退 mel02／bar04 的英文游戏名改动，成品保留“兽人世界／兽娘地下城”，规则按现状登记为两种允许写法，不再新增第三种译名。
  机器规则新增 `item_ultravibe_2000`、`item_doom_dong`、`item_drilldo_fuck_hammer`、`item_darth_moan`、`item_dirty_harold_doll`、`item_dual_sybian`、`item_flesh_tube`、`item_whip_penance`、`item_crusader_strapon`、`game_world_of_orcette`、`game_orcettes_dungeon`，`recurring_terms.json` 累计 150 条；句式基准同步用户手改的“传说车行的制服背心”。
  验证：`validate_translations.py --changed` 通过；`audit_manual_coverage.py` 台账刷新为 37958/37958、0 陈旧；`audit_sentence_consistency.py --check-approved` 2027 条 0 偏差；`audit_recurring_terms.py --fail-on-mismatch` 0 偏差；`audit_mixed_spacing.py` 0 偏差；`test_translation_audits.py` 6 项通过；`git diff --check` 通过。README 未改，不构建 zh_hans.rpa，不进行场景游玩验证。

- **移除翻译侧运行时输入/文本补丁（第一百零二批）**：按用户决定删除三个已无必要的文件——`tl/zh_hans/input_code_aliases.rpy`（`BAD MONSTER`→`BADMONSTER` 设备别名）、`tl/zh_hans/hint_translations.rpy`（两台电脑提示与电脑桌面 `app.name` 的运行时覆盖）、`tools/check_input_code_aliases.py`（两者隔离测试）。密码与可输入代码自此完全按本体原键校验：Jenny电脑 `badmonster`／`BADMONSTER`，Anon电脑 `cookies`／`COOKIES`，电视订阅码 `L6bv12R` 与密码 `12345` 原样；不再提供中文别名或空格兼容。

  `translation_context/input_codes.md` 重写为“英文原键校验＋old/new 登记显示文本”，`style_guide.md` 的游戏内输入代码一节同步去掉别名要求；`manual_review.json` 删除两个支持文件台账条目（现 331 文件、37958 对、0 陈旧），`extracted_language_review.json` 新增 `runtime_input_support_removed` 结项记录。电脑应用名仍以 `extracted/anon_pc_jenny_laptop.rpy` 的 `old`/`new`（`Homework→家庭作业`、`Photos→照片`、`Recycle Bin→回收站` 等）为准。
  待确认：`src/mini/pc.rpy` 的 `pc_explorer` 直接用 `text app.name` 渲染桌面图标，不经 `__()`；数据模块的 `_()` 在 init 阶段求值，若游戏内桌面图标回到英文，需要把 `set_default_language_at_startup.rpy` 的语言设置提前到数据模块导入之前，而不是恢复覆盖脚本。日记括注 `坏怪物（Bad Monster）` 只指认英文名，实际输入必须是 `badmonster`／`BADMONSTER`（带空格的 `BAD MONSTER` 不再被接受）。

## 2026-10-05：Josie第二阶段整场审读

- jos02.rpy全文件649条英中对照，并按官方源1—1429行完成修改后中文连读；修改24条。修正恐慌、道歉话题、共享相册回指、讨价还价时的嗤笑、停止看照片及DSL回扣。
- 只完成文本级审校，不代表引擎、镜头及游戏内验收。Reader/Leader的英语近音无法由现有中文直接复现，保留误听与纠正，不另造中文口音。
- 下一步按jos03、jos04、jos05分别整场审读；本批未提交、未推送。上下文格式、改动译文结构、2027条句式规则、重复术语、中英间距、台账源文件核对及git diff --check均通过；347文件40891对，39291条历史审读指纹匹配，0失效。

## 2026-10-06：Josie第三至第五阶段整场精修

- jos03、jos04、jos05分别434、455、77条，全文件英中对照和修改后中文连读，共966条，修改56条（26、24、6）。核对黑帮线状态、马甲、电话、收据、亲密动作与分支合流。
- 修正身体回指、广告软件、感叹与结巴、销售敬称、粗俗习语、要求小声及关系追问；bananas最小括注帮助理解拼字打断，不补歌词。
- 外部短信、状态调度及游戏内排版未另行验收；jos05住处菜单被源码直接跳过，alt保留TODO，不改上游逻辑。后续继续审读新增短信、资料及任务提示。
- 上下文格式、剧情范围结构保护（9个当前改动文件）、2027条句式规则、重复术语、中英间距、源文件台账及git diff --check通过；347文件40891对，40223条历史指纹匹配，0失效。全工作区--changed检查另因非本批style_box.rpy字体改动报告3项结构/行尾差异，该文件未修改。本批未暂存、提交或推送。

## 2026-10-06：汉化字体符号缺字修复

- 存档删除✘（U+2718）与跳过动画▸（U+25B8）是中文字体缺字，非图片资源丢失。采用FontGroup为缺字指定引擎内置DejaVuSans；同类补充☑及MiSans缺少的♪，已有字符保留原字体。
- 隔离8194引擎完成英文→中文→英文→中文的原版删除/跳过样式字体查询；组件截图确认删除符号、三枚跳过箭头、复选标记、音符及中文正常。未进行真实存档删除或完整存档界面交互验收，未构建汉化包。

## 2026-10-06：Josie累计精修交付验收

- 按用户“验收后推送”授权交付当前9个剧情文件及对应上下文记录；相对提交前HEAD净修改200条译文，9文件合计2345对。历史重复审读和多次改写不累加为新覆盖。
- 全工作区译文结构保护检查恢复通过（9文件）；此前字体脚本改动已由其他任务独立提交，不纳入本批改动。上下文格式、2027条句式规则、重复术语、中英间距、源文件台账及diff检查均通过。
- 台账347文件40891对，40223条历史审读指纹匹配，0失效/缺失；数字只证明记录完整性，不表示全库文本或游戏内验收。
- 交付限文本级；jos05住处菜单/TODO、jos_baby睡眠Tina条件仍按原逻辑保留，外部短信与游戏内表现待后续。未改README、未构建RPA。提交推送仅按本次授权执行，结果以Git远端核对为准。

## 2026-10-06：控制说明Mod

- 独立新增mods/controls_guide，在原版设置标签栏加入“控制 / Controls”，滚动表格列出14项通用操作、5项小游戏操作及限制说明；专用翻译上下文避免与已有汉化重复注册。保留原版设置和键位，不复制整份原版设置脚本。
- 隔离8194 PC版验证英文→中文→英文、真实标签Action、底部滚动及返回显示页，顶部／底部截图复核通过；布局注入保护测试3项通过。未物理鼠标点击、逐键实测或验收触屏布局；发包流程自动收录独立Mod，本次不构建发行包。

## 2026-10-06：完美存档Mod的模板前置核对（未完成）

- 用户最终确认采用8194官方预览模式，并开启金钱加成；强制满属性由官方模式提供。任务、对白和图鉴仍须通过实际可达剧情完成，不以批量改任务状态、直接写解锁表或开启persistent.cookies替代。先制作并验证模板，之后才接入星号按钮；当前没有已验证的完美模板，未新增可用Mod、未构建发行包。
- 按钮需求：仅读取页右上角显示五角星，保存页不显示；悬停说明支持英文和中文；立即写入快速存档最后第6格（正常轮换时为时间最旧的一格），直接覆盖，不推动其他槽位。8194原版界面按quick-1至quick-6固定排列，不按时间重新排序；覆盖后第6格会取得新的写入时间，但位置仍为第6格。
- 官方模式源码核对：普通模式和回顾模式均不可选；预览模式的start.cheat沿用官方满属性，并提供现金10000、银行9990000。隔离引擎通过原生Start入口执行开局，使用原生dismiss事件推进开场对白后进入主角房间（saga.sets.debbie_bed3）；初始persistent.cookies为False、正常图鉴记录为0，任务仍在初始阶段。本项只验证开局，不是全路线完成或对白覆盖证明；测试省略非剧情启动画面，未改任务或图鉴状态。
- 隔离引擎使用合成测试存档验证renpy.copy_save写入quick-6：第1至第5格文件SHA-256不变，第6格与来源文件SHA-256一致。证据在忽略目录.codex_tmp/engine8194-official/perfect_slot_copy_probe.json；合成文件仅用于槽位机制测试，不可作为完美模板。官方开局观测在同目录perfect_gameplay_start.json，用户实际存档未写入或覆盖。
- 未完成项：逐线实际通关及可达分支覆盖、正常图鉴记录的版本清单核对、回到房间并重新读档验收、模板内容与来源指纹绑定，以及仅读取页的双语星号按钮。图鉴记录保存在persistent中，单独复制.save不证明图鉴随模板解锁；导入方案须保留用户已有正常记录与偏好，不能覆盖整个persistent。README在功能实际完成后仅更新Mod表格，详细说明放独立Mod目录。

## 2026-10-06：完美存档前置复检与字体保存兼容修复

- 只读复制并检查本机8194存档及正常解锁记录；多数既有路线已到null或当前版本等待后续更新的节点，但Josie仍为jos02_setup、Tina为tin02_cubicle、Maria为mar02_tony。主线ano16_hold及Diane的dia03_setup是源码明确的未来更新终点，不按缺失可游玩任务处理。当前83条正常图鉴记录不能作为全解锁验收；没有制作完成的完美模板。
- 在隔离副本中通过原生读取、地图和可用房间按钮进入银行办公室；日志核对screen模式、界面_sensitive=True及主角实际位置变化。进入bank_cubicle后Tina任务仍未推进，原因未定位，不判本体bug，也不以直接调用剧情标签或改任务标记补齐；导航检查不等于任务、对白或图鉴验收。
- 复检发现style_box.rpy中的_ssct_symbol_font在语言块重复定义，读档后保存触发PicklingError（函数对象与store全局函数不一致）。改为init阶段定义一次，保留原中文字体、符号回退函数体和语言切换时的字体设置。原生引擎读档后中英切换4次并保存通过；新进程读取生成的测试存档，再次切换4次并保存通过，合计8次。图鉴正常记录仍为83、作弊覆盖False，没有修改任务完成字段或用户原存档。
- 同步0翻译条目支持文件的源指纹、专项证据及程序保护规则，不增加人工对白覆盖。未接入星号按钮、未添加README中的可用Mod条目、未构建发行包；完美模板、全可达分支与正常图鉴验证仍未完成。本批源码与记录尚未提交或推送。
- 本批验收：19份上下文格式、2027条已批准句式、重复术语、347文件/40891对台账及40223条历史指纹核对、git diff --check通过。全量validate_translations.py --no-compare检查347文件通过；默认--changed对style_box.rpy报告3项预期的结构差异（行数、Python语言块位置及非译文结构），因为本批必须将函数移到init阶段。已逐项核对diff，文件无翻译对，未绕过对白结构保护或修改校验器。
- 能力边界修正：目前没有已验证、可覆盖全路线、小游戏和互斥分支的自动游玩流程。已有源码/任务状态检查、导航和读写回归不能充当完整正常通关证明；此前对自动制作正常通关模板的判断过于乐观。在取得并核验实际正常通关的模板与解锁记录之前，本需求仍未完成，不发布伪造模板或宣称完美存档Mod可用。

## 2026-10-06：完美存档Mod改为构造完成状态

- 用户明确接受直接构造方案，替代先前“实际跑完所有对白、正常取得图鉴”的模板要求。新增mods/perfect_save及独立README；主README的Mod说明只增加表格一行，并同步目录树。当前仅本地交付，未提交、推送或构建发行包。
- 模板在隔离8194原生Start环境中建立，复制992项已核对的8194进度字段，默认姓名Anon；不复制原存档对白／回滚历史、persistent、签名或用户名。跳过唯一不能直接设置的手机app瞬态属性；补齐Josie、Tina、Maria任务终点、状态与重复入口，保持主线ano16_hold、Diane的dia03_setup及未开放Bridget路线。不伪造已阅读记录；不是全剧情实际执行或正常图鉴获取证据。
- 仅读取页右上角显示五角星；Action立即使用版本／SHA-256校验后的模板和Ren’Py SaveRecord签名、原子写入quick-6，不调用QuickSave，不轮换。原生界面Action测试核对六格文件哈希：1—5不变，第6格改变；保存页无星号，生成时当前人物状态与persistent图鉴均未改变。版本不符、模板校验错误两项失败保护均验证不覆盖第6格。
- 实际读档进入主角房间debbie_bed3，现金10000、银行9990000、属性沿官方预览模式满值；十条已开放支线到null，主线／Diane保留未来更新终点。读档时将本版注册的321个图鉴场景／变体合并入persistent.lewd；隔离测试从1条到321条，保留原12345.0时间值与cookies=False，另记persistent._ssct_constructed_gallery。取消图鉴作弊覆盖或卸载Mod不会撤销这些构造记录。
- 中英切换后原生保存3次通过；新进程读取并再次保存、原生地图导航及返回家门通过。另在只有该Mod、没有汉化和其他Mod的隔离英文游戏中重新读取、保存与导航通过。没有逐项验证所有后续剧情、小游戏或互斥分支，也不据本项验证解除既有翻译待审。
- 原生焦点API触发的中英悬浮说明截图复核通过；非物理鼠标操作。提示置于顶部，不遮住分页按钮。截图发现中文保存标题切回英文会缺字；改为语言无关的8194卡片标题，按钮提示和通知仍双语，不额外替换FileSaveName或replace_text全局接口。
- 模板数据为单独的perfect_template_data.rpy，现有RPA收录规则可包含该文件，未修改构建器或制作发行包。版本更新须重新审计和生成模板，不能只改版本号；本版只验收PC。对应文件指纹、模板哈希、槽位前后哈希、状态与测试范围保存在mod_review_history.json，不增加tl人工翻译覆盖。
- 交付审计：19份上下文格式、2027条句式、重复术语、347文件40891对及40223条历史指纹、Mod源码指纹／UTF-8无BOM／LF／RPA收录清单、git diff --check通过；原用户1-1存档与只读副本哈希一致。全量翻译--no-compare通过；默认--changed仍对前置style_box字体函数迁移报告3项预期结构差异，原因和原生保存验证见上批，未修改校验器。以上不作为全库精修或全部后续玩法通过。

### 2026-10-06：完美存档取消版本限制与7944复测

- 用户先要求同步测试上一版7944，随后明确要求取消版本限制。移除按钮敏感状态、写入元数据及读取后图鉴导入的游戏版本号条件；保留原生存档接口检查、模板SHA-256和构造来源标记。没有更改模板数据、原始8194版本元数据或任务状态，没有将旧模板冒充7944或未来版本通关档。
- 取消限制前，隔离7944原生加载界面显示禁用按钮，双语版本说明正确，直接调用写入仍保留六格文件和persistent，保存页无星号。该结果仅证明旧版保护行为，已被最新取消版本限制要求覆盖，不代表7944生成或读取兼容。
- 取消限制后，7944原生按钮Action生成quick-6成功，第1—5格SHA-256不变、第6格改变；中英提示及坏校验和不覆盖检查通过，生成时不改当前游戏和persistent。实际读取在原生反序列化阶段报错：AttributeError: Can't get attribute 'jos_shop_ready' on saga.step。保留首个可复现失败，没有删除节点、伪造兼容对象或跳过错误来宣称通过；未到达房间／任务／图鉴或后续玩法验收。要真正支持7944仍需独立重建与验证7944模板。
- 同批重新运行8194原生完整核心回归：加载页按钮Action、双语、第六格固定覆盖、坏校验和保护、房间、321图鉴合并、既有时间与cookies保留、三次另存、保存页无按钮通过；新进程读取与另存、地图与返回家门通过。测试记录写入mod_review_history.json；不把核心回归计作全部剧情或跨版本通过。
- README补充实际版本测试表，style_guide记录按用户要求取消版本拦截及跨版本失败的验收规则。未来版本可以尝试按钮写入，不能据两个版本具有写入接口就保证读取或新增剧情完整性。官方原包仅只读作为隔离测试输入，未修改实际游戏存档；未提交、推送或制作发行包。
- 本批上下文格式19文件、2027句式、台账347文件及git diff空白检查通过；术语仅检查已有变更文件，没有新增对白审读。默认changed结构校验仍报告前批style_box字体助手迁出语言块带来的3项已记录差异，本批未修改该文件，也不将该检查称为全绿。隔离测试探针已关闭，7944错误进程已退出。

## 2026-10-06：按当前版本运行时构造与房间恢复

- 用户明确不允许复用同一存档或准备好的模板；点击五角星仅生成，当前游戏不自动读档或传送，读取新档始终进入主角房间。本批覆盖之前8194内嵌模板及7944读取失败方案，保留历史证据，删除退役的数据文件，安装仅需perfect_save.rpy。
- 在独立原生上下文执行当前引擎默认状态和saga.game.init，使用本版任务／角色／图鉴清单与已核对的完成后果，兼容7944的NPC flow存储及8194角色存储。缺失可选入口跳过，不创建jos_shop_ready等不存在的节点或伪装旧版元数据。现金10000、银行9990000、属性10；官方尚未实现的内容不因构造开放。
- 初始复测发现读档回滚导致位置null，以及只有默认变量而缺地图交互监听器；均已修复。生成完成后建立独立恢复检查点并移除构造过程回滚历史，存档从ssct_perfect_runtime_resume进入loop。生成后恢复原StoreBackup、执行上下文、回滚日志和随机状态，不带入触发场景。原生测试覆盖变量摘要不变、随机状态不变和故障注入失败不覆盖quick-6。
- 用用户指定7944原包和8194原包的隔离副本分别实际生成、读取、进入房间、导入本版306／321图鉴、保留旧时间和cookies偏好、切换中英文三次另存。新进程读取另存档、地图入口、车行与银行可见、返回家中均通过；在地图中生成后当前上下文及画面不变，再读取新quick-6到房间。六格文件哈希证明1—5不轮换，保存页无按钮，中英悬浮文本可查询。全部仅操作隔离目录，不修改官方原包或用户存档。
- 源码、两版完整检查结果、槽位哈希及测试脚本摘要写入mod_review_history.json的runtime_current_engine_completion_v1；主README仍只用Mod表格介绍，独立README记录安装与范围，style_guide同步未来维护规则。本批不增加人工翻译／实际对白运行覆盖；全部后续玩法、其他版本／平台和脱离Mod读档未逐项验收，未知版本不继承通过。尚未提交、推送或构建发行包。
- 交付前审计：上下文19文件无格式问题，2027句式无不一致，改动术语扫描无命中／无不一致，台账347文件40891条、40223条历史指纹匹配、0过期／缺项且源文件齐全，diff检查通过。严格--changed仍报告前批style_box.rpy字体函数移出init造成的3项结构差异；不是本批Mod译文缺失，不将该项写成通过。原生回归脚本保存在tools/native_tests，仅用于隔离副本，不打包。

## 2026-10-06：7722验证与原生清单自动生成

- 用户提供7722官方PC原包，要求每次由运行版本自动生成完美存档，不能按版本绑定模板。本Mod不附带存档、不转换其他版本pickle、不维护版本号到模板的映射；版本号仅为Ren’Py原生元数据和诊断／测试证据，存档标题改为“构造存档”／“Constructed save”。使用同一代码处理7722、7944与8194。
- 移除主线hold及Diane dia03_setup的固定终点判断。根据当前最后任务中的原生完成标记、提示及空事件池识别后续更新占位节点，兼容三位及更多位任务编号。7722／7944的Josie仍停在本版jos02_setup等待提示，8194则自动识别37个Josie阶段并完成；新任务存在时旧占位节点不再固定为终点。共有角色完成后果仍按核对规则应用，未声称能自动推导未知剧情的一切副作用。
- 7722隔离副本使用用户指定原包的lib、renpy、src.rpa与lib.rpa；源码包及原生运行时SHA-256与官方原文件一致。原包和玩家存档未修改。新版Mod在7722实际生成、读取到主角房间、275项当前图鉴导入、三次中英切换另存、新进程读取与另存、地图入口、车行和银行可见、返回家中均通过。生成故障不覆盖quick-6，1—5格哈希不变，原游戏存储与随机状态不变；地图中生成保持当前上下文／日志／画面，随后读取新档到房间。
- 对同一源码同步复验7944与8194上述读写与导航，分别导入本版306／321图鉴；所有原生测试进程正常退出且stdout／stderr无错误。两版既有成功结论不自动继承，最新结果、源指纹、完整槽位哈希和原生任务终点清单独立保存于mod_review_history.json的native_catalogue_runtime_generation_20261006。
- tools/native_tests改为当前清单断言，不再写死路线终点；5项清单单元测试覆盖三位编号、后续新任务取代旧占位、任意名字等待节点、可执行提示及空清单。这些合成用例不计作未发布引擎兼容证明。独立Mod说明及style_guide已补充无版本绑定规则；本批不增加实际对白或正常通关证据，更早版本、未来接口／新增剧情副作用和其他平台仍需实际验证。未提交、推送或构建发行包。
- 本批交付检查：19上下文文件无格式问题，5项清单单元测试通过，2027句式无不一致，改动术语无命中／无不一致，347文件40891条台账无过期或缺项且来源齐全，diff检查通过。严格--changed仍为前批字体辅助函数移出init而报告style_box.rpy的3项结构差异；保留并记录，不改称全通过。

## 2026-10-06 构造存档的独立剧情后果补齐

用户实测发现此前联系人不足、部分剧情地点未开放、背包为空。原因是任务完成清单与图鉴记录不会自动执行剧情副作用；上批读写／图鉴／地图测试覆盖有限，不能证明完整剧情状态。保留上批记录作为历史证据，本批补充实际使用这些状态的界面验收。

- 运行时读取本版联系人分类及头像，填入原生手机列表；检查本版全部已注册任务及重复事件回调的地点`open()`调用及原生逻辑辅助函数，不执行任意剧情回调。使用原生地点开放接口，未实现且无开放来源的地点保持原状态。
- 补入具有库存图标的可携带物品，保留其他角色已持有物品；已核对的交付物／电脑配件留在对应角色或设备。这是构造库存，不等于正常通关余量；仍不伪造已读对白或正常获取图鉴记录。
- 7944完整联系人卡片渲染发现部分角色缺少`clan`字段；原生卡片直接读取该字段。生成时及读取构造档后为缺失字段补空值，保留真实姓名。原生目录对象可能在新进程重建，不能只依赖生成时赋值。
- 同一源码在用户提供的7722／7944及8194官方原生隔离副本测试；保存目录在副本内，原包及玩家存档未改动。7722：21联系人、33剧情开放地点、202库存、275图鉴；7944：28联系人、33地点、203库存、306图鉴；8194：28联系人、33地点、203库存、321图鉴。
- 三版均验证生成／读取／三次另存／新进程读取、联系人和背包原生屏幕渲染截图、关键剧情地点的地图入口、地图中生成保持当前画面与执行上下文、读取到房间及返回家中。quick-1至5不变、失败注入保护quick-6、双语标题与提示、保存页无按钮及persistent原记录保留继续通过。屏幕通过原生接口展示，未模拟物理鼠标逐个点卡片或游玩所有后续剧情。
- `tools/native_tests`增加联系人／库存／地点断言及重启界面回归；目录扩展及开放发现单元测试共10项。README维持Mod表格，细节归Mod README；机器证据见`mod_review_history.json`的`native_progression_completion_20261006`。
- 旧生成档不会自动补齐：更新Mod并重启后重新点击五角星生成、读取quick-6。未来新增状态、互斥分支、物品逐个交互与所有后续场景未逐项验收；未知版本不继承三版通过结论。未提交、推送或发包。
- 审计：上下文19文件格式通过，10单元测试通过，2027核准句式零不一致，改动术语零不一致，人工台账347文件／40891对／40223历史指纹匹配、零过期或缺项（要求本地官方源），diff检查通过。严格译文变更检查仍报告此前`style_box.rpy`函数初始化移动导致的3项结构差异，本批未修改该文件，不报告其通过。

## 2026-10-06 联系人资料页完整性与旧构造档修复

用户实测一次性角色资料页报`Actor.info`缺失。上批仅按身份分类与头像加入联系人，且只渲染列表，未逐个打开详情；其21／28／28联系人计数包含无原生档案的角色，不作为当前有效联系人数量。该缺陷及测试缺口已确认，保留历史证据，当前以本批结果为准。

- 联系人须具有原生info统计元组、姓名、年龄、性别、背景、女性尺寸字段、头像及资料页outfit立绘。一次性角色不伪造统计、年龄、背景或立绘；生成时排除，读取本Mod此前构造档时自动清理无效条目。旧档若停在无效资料页则初始化回联系人列表，仅修复本Mod标记的构造档。
- 同一代码在7722／7944／8194官方原生隔离副本生成及新进程读档；有效联系人分别16／16／22，逐个原生资料页初始化并渲染英文／中文，共32／32／44次。使用本体手机app初始化及屏幕渲染，未模拟物理鼠标或完整Emit事件派发。
- 回归额外构造旧缺陷输入：联系人包含所有有头像与分类的角色，并保存于无效角色info应用；新进程读取后确认无效条目移除、有效角色保留；本体将app重建为home，因此另在读取后以原生初始化设置无效info状态、直接调用after_load回调确认退回cast，再逐个渲染有效档案。地点、背包、图鉴数量保持上批结果；生成、三次另存、地图中生成不改变当前上下文、quick-1至5不轮换、失败保护、房间读取和回家导航继续通过。
- 目录及资料完整性单元测试16项通过。README当前兼容表及规则更新，机器结果归`mod_review_history.json`的`native_contact_profile_integrity_20261006`。此前生成档的联系人修复可直接更新Mod并重启读档，不必专为本次联系人修复重新生成；尚未补齐地点／背包的更早档仍需重新生成。
- 审计：19上下文文件格式、2027核准句式、改动术语、347文件／40891对台账来源与历史指纹、diff检查通过。严格译文变更检查仍有此前style_box.rpy初始化移动引起的3项结构差异，本批未修改该文件。未提交、推送或发包；未知版本及其他后续玩法不继承本批验收。

## 2026-10-06 构造档日程、营业库存和未来剧情提示

- 用户报告周一Tony披萨店、车行、银行、商场和餐馆空白／被拦截。本批定位到新游戏初始化只安装监听，不执行首次时钟日程；Tony、Maria、Josie、Tina等仍在null。按原生Event参数协议调用人物move及已核对的营业busy/display回调，恢复位置、服装和场所标签，排除剧情回调。独立构造后清理待执行事件，仍恢复玩家当前状态。
- 原版未来终点保留了step却没有attach到提示监听：现登记本版未来终点；8194为主线和Diane，7722／7944另含Josie。不为原版尚未登记未来提示的其他人物编造任务。地点首次到访介绍和prologue单独停用；不写入已阅读对白。
- Buyable继承Collectable；原批量领取误搬走商品和图书馆藏书。现保留原生商品库存，已核对交付物仍归对应角色／设备。背包7722为143件、7944／8194为144件；先前202／203件计数保留历史，不作为当前结果。
- 同一代码使用三个隔离官方引擎，实际原生Action进入披萨店／厨房、车行可实现子场景、银行大厅／走廊／办公室／隔间、商场漫画店／超市／玩具店／礼品店等；正常时钟推进后寿司店进入检查。测试记录在各隔离目录perfect_mod_test.json、perfect_mod_reload_test.json，夹具为tools/native_tests；原包及玩家存档未修改。清晨寿司店关闭属于原版规则，Pietro原生日程固定null，不伪造未实现角色。并不代表所有时段／场所／对白全部验收。
- 更新Mod并重启后须再次点击五角星、重新生成quick-6，读旧生成档不会自动补齐这些世界状态。未提交、推送或构建发行包。
- 本批审计：16项目录算法测试、上下文格式、2027项批准句式、术语、347文件台账及diff空白检查通过。严格changed结构检查仍报style_box.rpy既有字体初始化迁移的3项差异，与本批世界状态修复无关，保留改动且不报告为通过。

## 2026-10-06 唯一物品可领取及重复获取规则

- 用户澄清唯一物品取得后离开商店库存正常，关键是再次购买或剧情领取不报错。本批替代上一批一律跳过Buyable的策略；历史检查保留原范围。恢复唯一可携带商品／图书馆物品到背包，NPC持有物及已核对交付物归属仍保留；不新增目录对象。商店商品消失不再作为空白场景错误，人物日程修复仍生效。
- 检查原生Moveable.move：同一归属直接返回；nav.take：玩家已持有直接返回；shop.take：道具不在原货架时转到nav.take；shop.pay：购物篮筛选后move到玩家，不复制对象。三版生成档逐件两次调用实际nav.take和适用的shop.take，另逐件两次检查原生购物篮／结账转移，目录对象身份及数量不变。结账call仅在隔离夹具中替换为接受返回值，finally还原；不能称为完整真实购买对话或任意剧情回调都已验收。
- 7722／7944／8194重复执行生成、读档、另存、联系人中英资料页、子场景进入及原生时间推进／寿司店进入；背包为202／203／203件。最新证据见mod_review_history.json的native_unique_item_reacquisition_20261006条目。原包及玩家存档未改，未提交／推送。

## 2026-10-06 已拥有物品的原位置展示与交互

- 用户先选择物品预先入包并保留原位置展示，随后明确“已经拥有的物品应该可以购买/获得，只是背包里不重复即可”；以最后澄清为准，不采用禁用点击方案。生成时记录可携带物品的原容器；物品仍按原生唯一对象转入背包，不克隆道具。已交付角色／设备的物品不作为预拥有展示。
- 渲染使用本版原生sift/get及Viewable.view，在构造档中补入原容器下已拥有物品的展示候选，图层顺序、时段和标签仍由原生代码选取。保留真实entity及原生Emit交互，不替换成无动作的展示。不在生产渲染中临时修改where，不改变普通存档和背包视图。原生nav.take／shop.take对已在玩家身上的道具直接结束，不额外生成对象或扣款；这与实际结账接受分支的转移测试分开记录。
- 三版对所有具有原生资源的匹配场景／容器逐层对照：仅在隔离测试内暂将where设回原容器获取原生预期，finally恢复，比较应显示路径及真实entity在实际view中保留。验证唯一归属不变、背包不恢复场景陈列，读档保留原位置记录；重新执行重复领取／结账转移、子场景进入及原生Emit再次点击已拥有场景道具，检查背包数量不增加。截图在perfect_retained_toy_shop.png，属于原生自动Action／图层验证，不是物理鼠标全流程验收。
- 原位置记录为新增存档字段，旧构造档须更新Mod、重启后再点五角星生成。规则、README表格及Mod说明已同步；未提交、推送或发包。

## 2026-10-06 Maria产后关系及重复互动入口修复

- 用户发现Maria停在首次亲热前的关系状态。根因是编号任务done并不包含mar_baby生产／产后恢复计数和记忆、mar01完成时注册的后厨／储藏室重复事件；mar_dark此前也被选在预约延迟而非再次预约入口。本批按原生完成副作用补齐Maria／Anon历史孩子数、baby及baby.home，清理当前孕期和本轮生育监听，启用本版实际存在的重复事件，预约入口改为mar_dark_tony。没有重放全部对白或伪造阅读记录。
- 同一Mod在7722／7944／8194官方隔离副本生成并重启读档，确认Maria孩子数1、正常非孕状态、产后记忆、后厨事件注册，以及原生maria_pizza_kitchen.choice菜单条件实际提供Fool around.。正常推进时钟后向原生事件队列派发选项，确认命中对应重复事件；7722仅有后厨，7944／8194另有储藏室。7722首次测试要求不存在的储藏室节点而失败，核对本版节点不存在后将测试改为能力检查，三版重新运行通过；不把未提供的功能算作旧版失败或支持。
- 生成前后当前游戏／随机状态、quick-1至5、失败保护、房间读取、有效联系人逐页渲染、重复获取、场景图层和子场景进入回归继续通过。上述菜单为原生AST条件评估与原生事件匹配，不是物理鼠标完整游玩；重复场景对白、所有时段、再次怀孕和其他角色分支未全验收。
- 更新Mod、重启并重新生成quick-6后生效，既有构造档不自动补写Maria关系。规则、剧情事实、Mod说明及机器证据已同步；本批未提交、推送或发包。
- 交付检查：上下文19文件格式、目录兼容16项单测、2027核准句式、改动术语、347文件／40891对来源台账与diff通过。严格变更译文检查仍报此前style_box.rpy的3项初始化结构差异，本批保留该无关改动，不能称全部检查通过。

## 2026-10-06 完成副作用检查与重复购买免扣款

- 最终用户规则为重复物品走正常结账，唯独不扣款。新增独立reacquisition脚本：已拥有商品通过原生加篮、收银对话和确认菜单；虚拟购物篮保留同一个道具对象及真实归属。纯重复篮计价0，混合篮只对新物品计价、扣款；继续浏览保留购物篮，取消或离店放弃仅退回新物品。普通存档不启用此特例。
- 新增completion_state脚本，从当前原生任务及角色阶段回调提取可识别的关系记忆、交付物、成绩、日记和事件注册，在写档前验证相应后置条件；补核Jenny房间deal.pre及本版注册的Maria备料帮助入口。它是有限状态构造检查，不是执行所有对白或证明所有动态分支均已完成。完整支线终态及互斥条件仍需进一步验收，不将静态检查数称为通关证明。
- 7722／7944／8194隔离引擎重新生成并重启读取，通过逐件重复购买免扣款、混合篮新物品扣款、取消、继续浏览及离店放弃的事务检查；这些事务检查明确使用对话返回值替身。三版另实际操作玩具店原生加篮、收银对白与确认菜单，现金和背包数量不变，没有替换对话返回值。原生低版本车行未实现入口拦截保留，未将绕过拦截当作可用内容验收。
- README保持Mod表格；详细说明更新三脚本安装方式和扣款规则。机器证据见mod_review_history.json的native_repeat_payment_completion_review_20261006，原包及玩家存档未修改，未提交、推送或发包。
- 交付审计：上下文19文件、16项兼容算法单测、2027核准句式、改动术语、347文件／40891对来源台账及diff检查通过。严格译文变更检查仍有style_box.rpy既有初始化移动产生的3项结构差异，本批未修改该文件，不报告全部检查通过。

## 2026-10-06 原生完成模型替代角色与事件补丁清单

- 按用户要求移除角色记忆、重复入口、交付物和Maria单独产后配方。改从运行引擎的有限任务、角色阶段及设备状态机收集完成后果，并继续遍历原生注册的重复程序；菜单返回域来自本版Ren’Py脚本AST，不执行任意剧情回调。纯重置转移、设备稳定状态、初次见面条件和原生产后终点使用共有接口与结构识别，不按版本选择模板。
- 7722／7944／8194同一代码重新生成并在新进程读取，分别核验324／341／373项已解析后置条件，识别1699／1712／1784个回调；已识别记忆表达式的动态残留为0。三版原生导航进入Jenny房间；有角色阶段的met首次见面条件均为False；本版生育恢复终点为4／4／5个，8194额外含Josie。电脑维修进入本版anon_pc_idle，配件归设备。原生后厨菜单、重复派发和免扣款结账继续通过。
- 上述计数只说明已支持语义的检查范围。hide、lust增量、dom/sub、其他任务局部或设备字段等未分类写入仍逐条记录在completion_contract；不支持的回调和表达式、互斥结果及未来新结构并未完整求解。完整全支线终态和全后续玩法仍未验收，不能据静态投影或这些导航样例宣称全部剧情已实际跑完。无法解析的原生产后终点会停止生成并保留旧槽位。
- 新增8项通用解析／转移测试，使用不存在于游戏中的未来角色／设备样例检查无事件ID依赖、拒绝任意表达式执行、跳转循环有界以及稳定状态推导。三版继续核验当前游戏、persistent、随机数和quick-1至5保护、生成失败不覆盖、双语资料页和另存；混合购物篮、取消和离店事务采用明确返回值替身，玩具店重复结账另走原生菜单与对白。
- 通用维护规则写入style_guide，详细安装及验证范围更新Mod说明，机器证据追加native_generic_completion_projection_20261006并保留此前批次历史。原包与玩家存档未修改；本批未提交、推送或发包。旧构造档须更新Mod、重启并重新生成。
- 日程／营业状态按原生场所对象及busy/display协议识别，移除银行、车行、披萨店名称前缀清单；再次三版生成和重启读取通过。不具可分析代码的回调形式另列unsupported_callbacks，不能静默计为已解析。交付检查：24项算法单测、19文件格式、2027核准句式、改动术语、347文件／40891对来源台账和diff通过；严格译文检查保留style_box.rpy既有3项差异，本批未修改该文件。

## 2026-10-06 全注册编号流程及原生菜单前置复检

- 按用户要求扩大审查，发现两类通用遗漏：仅筛hasattr(done)会遗漏没有完成清单的原生编号一次性程序；仅调人物移动回调会遗漏每日状态初始化，实际清晨Jenny菜单读取work时产生AttributeError。有限流程改由原生编号阶段识别，Ell首次遭遇也纳入结束；日程先处理原生每日reset再移动，不单独给角色补字段。reset仅接受原生字段重置及字面量记忆移除，拒绝未知调用、动态参数和循环。
- 7722／7944／8194同一代码重新生成并重启读档，原生13条编号流程均达到注册终点：Anon保留ano16_hold，Diane保留dia03_setup，其余已实现有限流程结束；没有编号阶段且step为None的原生未实现入口保留。多重无法区分的未来终点及未知活动可追踪任务协议停止生成、保护原quick-6，不猜测完成状态。编号终点检查不等于所有后置动态状态已认证。
- 从本版全部原生菜单提取不同事件查询，覆盖整周28个时段并调用原生日程：三版分别142／145／155项，其中24／27／29项在整周可触发，109／109／117项仅对应已完成一次性任务，1项处于非当前生育周期，1项是原版后期明确移除的旧重复入口，1项是后续原生预约阶段才出现的入口。另有每版6项未找到字面量匹配处理器的源菜单查询，保持待审，不在Mod中伪造事件。原生菜单字段／查询错误均为0。
- 其他菜单条件40／40／42项，其中每版27项不依赖局部对话参数的纯全局条件已检查；购物篮、小游戏局部pool／opts和镜头标签等条件须在对应原生对话上下文验收。已修复清晨每日字段遗漏；正常初见、已完成一次性、孕期和互斥关系分支不能全部在同一终态中同时显示，不强行重新启用原版退役入口。
- 三版原生生成、槽位保护、当前状态恢复、新进程读写、房间及商店导航和免扣款重复结账回归继续通过；算法测试增至31项。非可追踪一次性程序使用原生None结束状态，可追踪任务使用null或本版未来占位终点，均移除已结束监听。完整动态调用、所有互斥路径和未来版本仍未通过全路径验收，不能宣称全对白实际跑完或未知版本完全兼容。证据追加native_strict_route_and_menu_review_20261006，历史记录不覆盖；本批未提交、推送或发包。
- 交付审计：31项算法单测、19文件格式、2027核准句式、改动术语、347文件／40891对来源台账及diff检查通过。严格译文检查仍报此前style_box.rpy的3项结构差异，本批未修改该文件，不能报告所有仓库检查均通过。

## 2026-10-06 全物品库存及真实获取生命周期

- 根据用户本轮规则替换此前永久陈列及虚拟购物篮方案：全部本版Collectable且具原生库存图标的物品列入构造背包，每个原生对象一份；已交付／装备物以同一对象列入库存但不移走其剧情完成归属。先记录原生初始位置，再应用剧情后果；商品位置采用本版原生库存登记，交付后也保留已有原场景图层。
- 收集及加入购物篮实际执行原生移动与进入／离开事件，唯一物品的展示随成功转移消耗；通用Moveable接口同时覆盖原生脚本直接获取，不为个别角色或道具维护补丁。放回或未确认加篮保持原展示，取消结账及离店弃篮由原生流程退回库存，背包预拥有记录保留。消费状态经保存／读取保持。非唯一物品的补货和数量继续遵循原生协议，本轮目录未发现另一个可独立验证的复数库存协议，不能把当前单实例测试当作未来所有数量协议已验证。
- 结账执行原生确认和交付，仅将原生价格合计设为0，商品目录价格不变；不采用先扣款再退款。有价商品的零元确认仍显示购买，图书馆免费借阅保留借阅；普通存档保留原价。按用户最新要求，本条覆盖此前“混合购物篮只向新商品收费”的规则，旧批次记录仅作为历史。
- 同一代码在7722／7944／8194隔离官方引擎生成、新进程读档及再次保存：库存211／212／212件，原生收集转移147／148／148件，每版58件商品的放回／加篮／免费结账事务检查通过；目录不新增重复对象，现金及价格保持。全目录事务对话采用显式接受返回值，另每版通过真实原生加篮及购买确认，金额0、现金不变、道具撤下；已确认的收集／购买展示消耗在再次读取后保持。普通存档原价、取消和离店弃篮单独检查通过。
- 每版全周菜单／条件审计再次完成，字段及条件错误为0；原有未分类查询、互斥路径及未来引擎协议继续保留待审，不认证全剧情通关。算法35项通过，README表格、Mod说明及通用规则同步更新，证据追加native_item_lifecycle_review_20261006，历史记录保留。旧构造档需更新三个脚本、重启并重新点击五角星生成；本批未提交、推送或发包。
- 本批交付检查：上下文19文件无格式差异、2027固定句型无差异、术语及347文件审读指纹台账无失效、git diff --check通过。严格翻译结构校验仍报告字体文件tl/zh_hans/base_box/style_box.rpy原有3项差异，本轮未修改该文件；不将该项记为通过。

## 2026-10-06 Jenny电脑连接前置遗漏

- 用户要求保留床上日记，或在构造存档中提前连接Jenny电脑与主角电脑。核对原生程序后选择补齐电脑连接前置：jen12_videos成功路径使用what.add('remote')，what由本版事件过滤器绑定到Jenny电脑；主角电脑的远程入口以此标签为条件。此前模型仅处理put/remove记忆，漏掉设备add标签及partial包装的认证回调。
- 以通用PC／Computer设备协议修复：按源顺序独立记录add/remove标签、还原原生partial的args／keywords绑定，应用原生设备认证布尔字段，并将标签纳入完成后置条件验证。没有在Mod中添加Jenny专属remote标签清单；日记仍遵守原版随日程出现／隐藏的规则。无需凭日记补回连接前置，尚未对所有互斥或未来设备协议作认证。
- 7722／7944／8194隔离引擎仅进行数据构造检查：远程标签、双方认证状态、主角电脑原生idle终态均通过，完成后置条件分别328／345／377项无失败。没有场景导航、对白播放或真实远程桌面操作。算法测试增至37项通过；三版compile及Lint退出码均为0，Mod无Lint诊断；7722原版剧情旧图片引用仍有Lint诊断，未冒充全游戏无告警。
- 规则、剧情记录及机器台账同步，证据追加native_device_remote_prerequisites_20261006，未覆盖前批验证。旧构造档须更新脚本、重启并重新点击五角星生成；本批未提交或推送。

## 2026-10-06 借书证已持有仍被Jane拦截

- 核对本体library_shelf：首次办证成功路径将library_card移给Anon，然后返回clear；原生Event对clear执行观察者注销，保留原step。此前构造档先推导设备终点、后发放物品，且只识别到retry步骤，没有投影这个注销后果；背包已有借书证并不能停用仍注册的办证拦截。
- 改为在物品入包与原生剧情交付后推导设备状态。通用识别“本版回调把当前确由主角持有的资格奖励移给主角，随后直接返回clear”的终点，按原生协议注销观察者并验证注册状态；不在生产代码中按Jane、书架或借书证名称补丁。缺失真实归属、奖励后有额外条件或调用的路径不据此注销，也不把step写成None。保留原生收费／借阅程序和商店物品生命周期。
- 7722／7944／8194隔离引擎数据构造分别验证339／356／388项后置条件无失败；三版借书证where为Anon、书架办证观察者不在event.crowd，Jenny电脑连接及认证回归通过。本批只构造和查询数据，没有点击书架、播放对白或实际借书；不能称全部角色对白或未来全部资格流程通过。
- 算法40项通过；三版compile／Lint退出0，Mod无Lint诊断，7722原版旧图片引用诊断仍保留。规则、剧情记录及机器证据追加native_qualification_terminal_review_20261006。旧构造档需更新三个Mod脚本、重启并重新点击五角星生成；README未改，本批未提交或推送。
- 本批仓库校验：上下文格式、固定句型、术语、审读指纹及diff检查通过；翻译结构检查仍有style_box.rpy原有3项差异，本批未改该文件，不记录为通过。

## 2026-10-06 原生线路执行测试停滞与循环保护

- 用户报告多个测试窗口卡住。已按命令行核对并停止7722／7944／8194隔离进程，各保留native_route_execution_stopped_loop.json；官方原包和玩家存档未改。停止时报告最后标签为inv，不能仅凭Miss Ross截图判定其剧情循环。
- 原生测试器新增3秒交互停滞及24次重复交互检测，不再注入任意focus事实，未支持的回调界面记录阻塞。菜单策略轮换本版可选值，避免长期选择返回菜单的首项。独立启动器仅允许隔离目录，最长60秒外部截止，核对进程归属后停止并记录blocked；不得将强制停止记为通过。
- 8194短测捕获cedric_gym_workout.choice／what各重复24次并自动退出；修正菜单策略后的短测仍由45秒外部截止停止，全部线路验证未通过。6项检测／菜单轮换单测及启动器语法检查通过。7722／7944仅保留现场，没有重新完整运行。
- 原生回调与对白局部执行不等于完整合法输入路径覆盖；菜单绘制已被适配器替代，请求输入数和标签数不能作为完成数量。本批生产Mod及README未改，构造存档与完整通关终态等价仍未验证，未提交或推送。

## 2026-10-06 原生线路执行与三版实际借阅回归

- 本批生产Mod三个脚本未改。7722／7944／8194分别重新执行生成及新进程读取回归，新增实际书架进入、选书加篮、原生Back退出和Jane的Borrow确认；三版免费成交、唯一背包对象及书架展示消耗通过，借阅路径没有替换对白返回值。Mod README及测试说明补入实际范围，不将原生菜单条件查询称为完整亲热流程。
- 线路执行改经原生主菜单Start进入官方金钱加成开局，按最新用户要求临时启用简单模式；只有本版提供跳过功能的小游戏走mini.skip，其他界面保留待审。快进仍执行原脚本，不写任务完成／奖励标记。禁止persistent写盘、退出恢复原难度，当前报告列出的存档位置均在隔离副本内。
- 只接受实际可见的角色／道具及公共时间控件，当前导航页可等待，深夜沿可见路径回房间睡觉；原生剧情否决回家移动时取消该等待路径，保留拦截。菜单轮换当前启用值，每次交谈只优先选择一次已核实字面量的任务选项。固定道具资源来源只作导航线索，不能用于寻找不在场人物。修复跨进程过滤器键不稳定、旧choice屏幕抢占输入及规划耗时误计停滞，保留交互循环和外部截止保护。发现8194金钱加成后独立跳入属性加成步骤，改为跟随官方开局跳转链；v2直接choice、v3错误可见性及v4零属性开局检查点只留诊断，当前v5重开，保留对白后调用栈；原生请求数及标签数不作为通关数。
- 本版参考执行仍是部分路径：全主线及全部支线未跑到终点，尚不证明构造状态等价于完整通关。设备操作、动态／互斥分支及未来版本仍待审；每段状态与未支持输入记录在native_progression_execution_and_borrow_review_20261006，不把超时或停滞称为通过。57项算法／保护测试通过；已有style_box.rpy三项结构差异仍保留。本批不增加译文审读覆盖，未提交或推送。

## 2026-10-06 Notes驱动的原生任务依赖调度

- 按用户要求，从通用调度算法处理NPC提醒循环，不按角色、事件ID或版本添加例外。读取当前手机Notes界面的原生查询声明，以有todo的活动任务为主；等待项交给时钟，未显示任务的首次入口保留可见探索。新版查询note与旧版notes的名称不同，按界面结构解析，不按版本号分支；未知或歧义查询明确记录阻塞。
- 记录语义目标、导航与实际操作的后置变化。成功导航不计任务完成；提醒无变化、移动被否决、抵达后缺少最终控件及未支持设备挂起目标。根据回调引用对象的存储字段、编号阶段、库存和时钟重新开放尝试，排除设备作为通行道路，移除回调名称后缀优先及每目标两次往返预算。直接引用观察不等于完整脚本条件求解，设备内容、动态及互斥依赖仍待审。
- 原生前置链已观察：检查浴室水槽后待办变为购买扳手，经过Vee原生结账扣款50，tool_wrench入包，Debbie进入deb05_intro。后续实际推进Barb、Jenny、Melody、Tori、Vivian；不直接写任务完成、奖励或已阅对白标记。
- 最新8194参考执行：时钟66、日期16、星期索引2、时段索引2；13条编号流程当前阶段为ano:ano06_setup、bar:bar05_pause1、deb:deb05_intro、dia:dia03_setup、ell:ell01_intro、jen:jen04_setup、jos:jos01_intro、jud:null、mar:mar01_maria、mel:mel01_office、tin:tin01_setup、tor:tor01_note、viv:viv02_redux。本段由55秒外部截止结束，仍非全线路验收；Diane未来提示及Judith null不自动视作全分支通过，7722／7944没有本轮全线路执行证明。
- 完整历史此前超过24MB，改为成功写入分段后才裁剪内存，报告及检查点保存哈希、连续范围及累计数量；check_route_history核对本次原生历史通过。新增5项防篡改／缺段范围测试，任务调度／输入保护30项，原有算法40项，共75项通过；数量仅表示各工具的测试范围。机器记录追加native_notes_dependency_scheduler_review_20261006并保留前批证据。生产Mod三个脚本、根README及译文本批未改，不增加翻译覆盖，未提交或推送。
- 本批交付检查：上下文19文件无格式差异、2027固定句型无差异、术语无不符、347文件审读指纹无失效及diff检查通过；严格翻译结构仍报告style_box.rpy原有3项差异，本批未修改该文件，不将该项记为通过。

## 2026-10-06 字体支持脚本结构误分类修复

- 检查此前style_box.rpy的3项差异，均来自将_ssct_symbol_font由translate zh_hans python迁至init python。这是已有的保存序列化修复，字体及符号回退配置正确，本批保留原实现；此前“未确认是否合理”的描述由本批核对结果取代。历史未通过报告仍保留，不改写旧验收结果。
- 修正通用校验分类：Git基线和当前均为纯init／translate Python支持脚本才进入运行时代码检查；新增AST语法及语言切换块不可定义函数／类的检查，保留编码与换行要求。混合对白、删除对白后伪装配置、old/new表及未知顶层声明不能借此放松结构保护。翻译标签提取改为扫描全部行，匿名Python／strings容器不误当具名重复对白标签。
- 12项审计回归通过；默认--changed通过1文件，全量默认校验347文件通过（含3个纯Python支持脚本）。全量检查另发现confirm.rpy混合换行，经字节规范化对比确认文本与HEAD完全一致后只统一为LF，未改译文或代码。此前字体结构差异的校验阻塞已解除，不再列为当前未解决项。
- 本批没有修改字体运行时代码，没有新增游戏内操作证明；此前8次原生中英切换／保存检查仍作为历史证据。通用规则及机器记录runtime_support_validation_20261006同步，不增加对白审读覆盖，未提交、推送或发包。

## 2026-10-06 原生设备、小游戏与独立终点对照

- 已按用户确认的蓝／黄／红／白顺序，使用实际调色管执行1+2、1+3、3+4、2+3；原生绘画任务已推进。拍照使用原生快门、缩略图和实际返回值，未注入成功结果。
- 修正动画时间戳误唤醒任务、重复导航边、设备分页往返和返回被剧情拒绝后无限循环；记录原生预约失败，不清空NPC预约。电视电影任务、Jenny照片和Melody任务已实际推进，后续仍继续验收。
- 新增独立终点对照：正常原生执行观察线路终点，再读取新生成存档的原生字段。具体覆盖与差异记录在本批机器台账，仍有参照缺失，不能称全线路完成；互斥对白、设备密码来源和重复互动仍需实际验收。
- 补充活动任务直接引用的全局交互程序作为前置来源，排除导航内部通知和对话结束通知；间接脚本依赖仍未全部解析，不据此宣称完整前置已验证。
- 非时钟输入新增实际渲染动作匹配，保留原生上下文并拒绝不存在的按钮；旧购物输入造成的停滞作为失败诊断保留，不计为有效界面覆盖。日记中仅声明op的翻页动作也纳入设备操作，后续还需实际验证完整凭据来源。
- 日记翻页和电脑窗口的原生init／quit动作纳入设备操作；按各应用内容记录输入，排除窗口动画时间及单纯焦点变化，避免反复打开相同窗口。终点对照扩展到回调直接读写字段，旧窄范围快照保留，新增差异先审查而非自动改Mod。
- 93项针对性回归通过；7722／7944／8194重新生成并加载导出原生状态通过，只证明生成／加载范围。本批未修改生产Mod，也未提交／推送。
- 本批证据归档native_device_frontier_validation_20261006，保留分段原生历史。翻译对、覆盖与人工阅读记录未增加；历史未通过结论保留，由后续具体证据说明当前状态。

## 2026-10-07 完美存档日期与场景交互复检

- 修正构造终态仍处第 0 天的问题：按当前引擎的星期、时段枚举设置至少一个完整周的日期，不绑定游戏版本、不指定 NPC 或随机种子。日期是构造状态，不代表已执行一周剧情。
- 7722、7944、8194 已重新生成并读取；三个版本护目镜、蓝图、白大褂的实际渲染按钮和原生事件获取均通过，展示消失、唯一物品不重复。Smith 办公室未指明物品的问题仍待定位，不宣称已全部修复。
- 7944、8194 原生更衣室随机分配与事件挂接通过；7722 未加载该随机事件模块，该项不计通过。未验收全部更衣室互动对白。
- 93 项针对性单元测试通过；全主线、全支线及中间设备操作验收仍未完成。证据记录于 perfect_save_scene_calendar_20261007。

## 2026-10-07 卡口覆盖验收及第1天生成档

- 按最新要求取消逐线路跑通作为主验收门槛；新增原生事件／共享函数分支、脚本条件、场景资源清单及独立日历场景工具。卡口清单和标量前置见证不等于原生互动通过；未知条件不标通过。
- 生成档改为第1天首时段，读取后仍在主角房间。此前同日“至少一周”的构造日期规则已被本批覆盖；旧证据保留，不将第7天随机刷新结果视为第1天结果。
- 三版本新生成及新进程读取通过；NPC地点测试改为分别寻找合法星期／时段见证并恢复第1天，避免要求互斥条件同时成立。
- 8194导出3824个事件／共享函数入口、4003条脚本条件、2949组场景资源规则；7722为3652／3460／2917，7944为3690／3696／2925。分支前置仍有大量未解析项，未完成全部卡口求解与原生结果验收。
- 99项针对性测试通过；本批不增加翻译阅读覆盖。继承译文工作区仍有10个审读指纹过期，不自动重签为已审。

## 2026-10-07 第1天更衣室NPC与活动历史修复

- 复现第1天新档更衣室无NPC：默认缺失的上次活动日期导致原生随机候选等待权重为零，之前第7天测试不能覆盖当前要求。
- 从注册回调识别精确的time.date活动戳及getattr历史默认值，解析游戏自有Partial参数；兼容Ren'Py替换dict类型的执行环境。按当前引擎一周长度回溯活动历史，不改第1天，不改随机种子、角色名单、时段或预约。日期加法形成的未来期限排除。
- 8194、7944重新生成及新进程读取，在第1天首时段由原生算法随机分配更衣室NPC；实际渲染入口按钮经原生事件到达对应NPC占用回应标签。未播放完整互动对白。7722生成、读取及物品交互通过，本版未加载该随机事件模块，该项未覆盖。
- 103项针对性回归通过；此前生成档需要重新生成。证据归档perfect_save_day_one_activity_history_20261007；全卡口验收仍未完成，翻译覆盖不增加。

## 2026-10-07 卡口前置链与原生资格判断复检

- 修复游戏Partial及嵌套绑定顺序、关键词默认值、闭包和注册事件参数识别。必需但未绑定的通配事件参数保留未知，不沿用None默认值；宿主类描述符及无有效绑定参数的元数据对象不误认成Partial。
- 改为按控制流前置链分别搜索条件见证，保留不同路径的局部变量绑定。原生调用或写操作发生在条件之前时，不用旧字段求解后续条件；动态调用、循环及预算截止保留来源与未解析状态。
- 7722、7944、8194同一工具在隔离引擎重新运行；分别导出1687／1727／1825个唯一条件偏移，观察365／378／389个偏移的原生判断。条件偏移、前置路径变体及28个日历场景观察数分别统计，不混作卡口通过数量。完整标量前置链分别有17／17／18个见证经原生已存储字段复核，测试后恢复字段和第1天时钟。
- 原生资格判断及候选见证不等于实际按钮响应。本批未新增场景动作响应覆盖，脚本条件、完整界面枚举、动态输入、局部对白上下文、前置状态转移及互斥流程仍未全部验收；all_gates_passed保持false。生产Mod没有本批修改，不能宣称完美存档已完善。
- 新增可复用的隔离启动脚本：接收副本路径而不按版本约束Mod，限制进程时长，保存异常堆栈，失败或完成后恢复原测试入口。118项针对性测试通过；三版报告哈希和范围归档perfect_save_prerequisite_chain_review_20261007。未新增翻译阅读覆盖，未提交、推送或发包。
- 本批交付检查：上下文19文件、变更译文11文件结构、术语及diff检查通过；已有固定句式1项不符及审读指纹10文件过期仍未解决，本批未改相关译文或重签覆盖。

## 2026-10-07 原生场景入口退役与交互分支记录

- 复现原生一次性进入程序仍阻挡车库、阁楼及图书馆自习室；从注册事件及原生callback识别只展示、随后clear的程序，并按原生观察者注销协议退役。允许精确的原生资格守卫；未知写操作、任意调用及未知脚本节点拒绝投影。没有添加地点、角色或游戏版本名单。
- 7722、7944、8194用同一生产代码重新生成并在另一进程读取；当前生成档的首时段实际导航分别记录529／526／539次响应，7944及8194夜间各408次。首时段自习室、车库、阁楼入口已通过；更早的中午／傍晚报告属于旧生成档，不继承到本批。
- 扩展交互扫描从主角房间稳定基线重放实际按钮路径；菜单只选真实可用的选项，数字锁读取原生目标并执行真实输入。返回普通导航后结束本交互用例；原生时钟准备独立时段，生成档始终保持第1天首时段。相同界面但不同世界状态仍登记未验收，设备焦点、输入及其他未知操作不自动算通过。
- 新增实际执行的原生条件跳转记录，使用模块、源位置、常量及嵌套代码指纹防止合并不同函数；来源对照拒绝不同版本或quick-6指纹。记录只证明该输入期间执行过对应分支，不证明语义后置、完整前置或全任务完成。所有报告all_gates_passed仍为false。
- 三版电脑相册入口复现测试工具误把Drag当普通按钮的问题，保留失败动作和堆栈；修复敏感状态接口识别，无已知按钮协议的控件继续登记未知。探针变更后重新建立前沿，旧报告保留，不跳过失败动作。
- 继承的12对译文变更在对应对白上下文中复核，统一房东称谓和两条Jenny辱骂句；仅同步变更历史项的指纹并保存修订来源。10文件过期及1条固定句式不符已解除；没有将恢复的历史覆盖计作本批新增完整阅读。全量347文件结构、固定句式及原文可用的台账检查通过。
- 完整前置解析、全部原生响应、所有设备及全时段验收仍未完成。用户授权在全部验收后提交所有本地变更；本批未提交、推送或发包。最新工具检查及原生报告指纹写入mod_review_history，历史待审结论保留。
- 8194当前严格构造报告核对392项已建模后置条件、485项来源副作用，未发生这些条件的失败；同时仍保留139条未分类字段写入。该报告不是全源码后置验收，不能因为已建模条件通过就推断未分类项正确。
- 当前163项针对性算法、控件和审计回归通过；包括相同字节码不同模块不能合并、相同字节码不同常量不能合并、来源版本／生成档不一致拒绝对照、Drag缺少敏感接口不伪造按钮输入，以及原生字面量call screen与定向输入路径验证。单元测试不增加真实交互或译文阅读覆盖。
- 扩展扫描在7722／7944／8194各执行六百多次原生响应后，均停在银行ATM界面的输入等待；首个失败路径保留。修复通用call screen识别后，三个版本分别从同一quick-6重放该路径并进入原生mini_atm；未执行存取款，不计设备全部通过。原全量前沿仍有五百多个待执行动作；定向用例报告不代替全量扫描闭合，工具变更后须重新建立完整前沿。

## 2026-10-07 改为参数驱动的卡口原生任务验收

- 用户指出反复回到房间／地图／各地点，并明确要求停止此低效方法。已停止所有本任务隔离遍历进程；导航脚本保留为历史诊断，不再自动运行。当前验收转为求解完整前置链、设置隔离参数、运行原生处理器及检查状态变化；不再要求逐线路正常游玩作为构造存档验收门槛。
- 此前银行通用事务适配已在三版本通过实际存入、取出、退出按钮和调用方双账本回写；导航存档点复用也在三版实际验证地图前缀1步、重放0步。这些属于停止遍历前的局部证据，不代表当前新方法已完成全卡口验收。
- 修复原生回调隐式ctx参数遗漏：从实际注册观察器绑定上下文，保留未激活程序的未知上下文，不能按事件名猜观察器。记录字段写入的来源、完整前置链及先前副作用；未分类写操作不自动投影成True。
- 修复直接布尔条件只尝试初始值的求解缺陷，布尔参数域包含两个值。参数临时写入已存在的存储字段；每个原生用例在当前引擎默认状态和生产构造算法建立的一次性世界中运行，恢复现场、随机状态和第1天基线。没有新模板、版本名单或角色例外。
- 7722／7944／8194分别导出1182／1207／1221个实际注册回调入口；各执行4个参数见证，目标条件的两个方向均由原生Task实际运行并记录。该批仅覆盖两个物品锁定处理器的双向条件，不能扩称全任务、全场景或全卡口通过；其他事件处理器排序未验收，脚本续执行、未知事件参数和后置语义仍待完善。
- 205项全仓库单元回归通过，发布附件操作使用模拟测试，没有修改真实发行版；上下文排版及diff检查通过。新增参数证据独立归档parameter_driven_gate_review_20261007，保留之前批次。不增加译文阅读覆盖，本批未改生产Mod，未提交或推送；全部验收后提交的授权继续有效。

## 2026-10-07 源码卡口清单与原生脚本续执行

- 按最新要求直接用对应引擎的原生解析器扫描.rpy及.rpym，不执行源码；覆盖未激活标签、If／Menu／While、Python条件和带守卫的语句、字段依赖、调用及SL2界面条件。7722／7944／8194分别扫描347／363／376个文件，解析失败为0；各保留1个未分类SL2节点，模块命名空间及动态调用仍需原生绑定，不能只凭源码清单称全部卡口通过。
- 修复整数ctx标记、注册None、声明默认输入和时钟枚举绑定。枚举常量不随日历变化；只有明确的时钟输入在独立场景中变化。补齐事件单例与原生注册集合的身份成员读取，避免漏掉已退役／仍活动程序的资格条件。
- 原生Task按真实返回哨兵初始化，实际执行Python、If、Call、Menu、Return及TranslateSay已读记账；对白显示及暂停仅省略呈现。菜单只用实际启用的payload；从源码存储标量条件推导额外参数，在生产构造完成后设置。简单模式执行游戏自带mini.skip，不伪造小游戏返回；未知屏幕和预算不计通过。后续事件队列按原生顺序继续执行，恢复持久化别名、随机、上下文、回滚日志及第1天基线。
- 补入嵌套原生存储字段、枚举键字典、绑定回调和存储槽快照，实际捕获子女状态与计数变化。If只记录原生求值；自定义布尔结果从真实控制转移取得，不二次调用__bool__。三个版本对照源码分别记录143／157／157次实际条件观察，涉及19／25／25个源If节点；重复观察、节点数和分支方向分别计数，不等于全剧情覆盖。
- 本批完整目录前24个候选在三个版本分别实际执行并结束队列；事件注册集合另各复核8个候选。脚本菜单用例分别7／8／8个方案观察到原生调用并结束队列，另有7／8／8个菜单展开或屏幕等待方案保留不完整。这些批次有独立工具指纹，不合并为同一代码版本全量验收。源图、原生状态和对照证据分别归档parameter_native_scripts_20261007。
- 265项全仓库单元回归通过；其中发行版附件操作为模拟测试，没有修改真实发行版。生产Mod本批未改变，三版quick-6摘要与第1天首时段基线不变。原包、用户游戏及历史证据保留；未增加译文阅读覆盖。
- 全部前置状态转移、未激活任务的原生上下文、初始完整事件排序、未知设备输入及终点状态组合仍未验收。all_gates_passed保持false，尚不满足用户“全部验收后提交”的条件；未提交／推送。

## 2026-10-07 新增四档怀孕概率Mod

- 新增独立`mods/pregnancy_chance/`，在设置→游戏选项的难度和显示受孕结果之间插入怀孕概率行。0x／1x／2x／∞x对应内射不怀孕、原版概率、双倍封顶100%、原版允许受孕时必定成功，默认1x。倍率为persistent偏好，不改写原版角色的risk字段，不撤销已经发生的怀孕。
- 按用户明确要求，0x不添加任务豁免；中文悬停提示为“哦！我的精子居然无法让人怀孕，这可得让人失望了。”，随后明确说明可能阻断部分任务并需切换其他倍率后重新尝试。当前档位文字和两侧箭头均带提示，11对Mod文本支持英文后备及简体中文。
- 在原生`Womb.next`统一应用倍率，显示转盘和隐藏结果的源码路径均调用此判定。保留原版孕期守卫、孩子类型配额及后续事件逻辑；不新增角色的生育剧情，不绕过场景是否允许进行受孕尝试。
- 同一最终脚本在7722／7944／8194 PC隔离副本各通过16组确定性原生概率检查，每组1000个均匀阈值输入；另核对原版1x结果逐项一致、孩子类型相对分配、已怀孕限制、原生转盘begin及10阶段真实设置控件Action／语言切换。0x警告和设置页截图已查看，行位置正确且文字未截断。8194包括汉化包的my_preferences外层屏幕；旧版只验证必要字体和本Mod，不表示旧版整包汉化通过。
- 验证过程中修复SLBlock遍历和SLUse目标字段匹配；汉化设置外层的屏幕名与控件层级由原生界面检查确认。测试使用独立偏好目录、不读取玩家存档，探针结束恢复原有测试入口。焦点由引擎API设置，不计为物理鼠标操作；未完整播放受孕剧情或逐项验收所有任务阻断与恢复分支。
- 安装／卸载说明及根README已同步，现有构建器自动收集新Mod脚本。Mod单独文本结构检查、上下文／仓库交付检查结果见本批机器记录；没有扩大tl/zh_hans人工审读覆盖。本批未提交、推送或发布。

## 2026-10-07 怀孕概率Mod提示层与半倍率优化

- 按用户反馈，将原生随控件定位的提示改为屏幕底部中央的独立面板：不透明深色底、白色文字、zorder 200，位于设置界面之上；当前档位与两侧箭头获得焦点时显示，移开后隐藏，离开设置后自动清理。0x的幽默文案和任务阻断警告保留。三版0x原生截图已查看，面板文字完整且不被设置控件遮挡；设置行仍在难度与显示受孕结果之间。
- 新增0.5x及其中英文文案，五档顺序为0x／0.5x／1x／2x／∞x；0.5x将原版概率减半，默认仍为1x，既有persistent档位值继续有效。循环取档使用实际档位数，正反方向均覆盖新增档位；不改写角色原版概率字段。
- 最终脚本在7722／7944／8194隔离原生副本各通过20组概率阈值检查和13阶段控件／语言检查，另通过孩子类型相对分配、原生已怀孕限制及转盘启动检查。实际提示面板的内容、顶层层级和移开隐藏由引擎验证。13对Mod文本结构检查通过；文档及独立机器记录同步，四档初版记录保留为历史。未新增全剧情或物理鼠标验收结论，未提交／推送／发布。

## 2026-10-07 怀孕概率提示固定在最右箭头右侧

- 按用户修正，将底部提示改到怀孕概率最右侧箭头的右边。读取该按钮实际渲染的焦点矩形，作为nearrect的显式rect；不读取鼠标位置，悬停文字、左箭头或右箭头均使用同一锚点。
- 沿用原生“显示受孕结果”提示的pref_menu_tooltip框体宽度、偏移及文字尺寸，保留独立zorder 200、不透明背景和白色文字，避免控件透出或遮挡提示。五档倍率及提示内容保持本轮已确认的版本。
- 7722／7944／8194均通过20组原生概率检查和15次控件／语言／跨帧焦点检查；核对锚点等于右箭头矩形、三种悬停控件间锚点不变、移开隐藏。三版最终0x截图已查看，提示完整显示在右侧，框体未遮住倍率按钮。文档及新机器记录同步；底部提示版本记录保留为历史，未新增全剧情或物理鼠标验收，未提交／推送／发布。

## 2026-10-07 怀孕概率五档提示幽默改写

- 按用户要求脱离最初示例重写五档中英文提示，采用夸张的精子拟人、镇上妇产科与婴儿开销笑话：0x空包弹、0.5x半队抽烟与婴儿床不打折、1x命运负责惊喜而玩家负责账单、2x妇产科会员、∞x射精变下单。保留概率说明、0x任务阻断警告与∞x原生资格限制，不新增实际账单或抚养年限机制。
- 仅更改提示文本，五档值、默认倍率、按钮固定锚点及孕期协议保持已验证实现。13对Mod文本结构检查通过；8194隔离原生概率／控件／语言／锚点回归通过，0x最终截图已查看，任务警告完整。此文本版本未重新验证旧版全部面板，不将前批旧指纹视为本版文本证据。未增加全剧情或物理鼠标验收结论，未提交／推送／发布。

## 2026-10-07 ∞x提示参考原作怀孕对白改写

- 阅读Josie、Jenny、Debbie及Maria怀孕告知的开头片段，重点采用Josie线主角“怀的是宝宝？”的傻问题与“锅盖头”称呼，结合Jenny线的责骂反应，将∞x下单／十八年付款段子改为“她：我怀孕了。你：……怀的是宝宝？不然呢，锅盖头？你开的是必中，可不是免挨骂。”英文同步改写；末尾保留原生受孕资格和已有孕期限制说明。提示是跨对白元素的创作，不作为角色原文或新增责骂机制。
- 13对Mod文本检查通过，8194隔离副本通过20组概率检查和16次界面／语言检查。新增∞x中文提示实际渲染断言及截图，已查看全文完整、固定显示在最右箭头右侧。机器记录追加本轮指纹和参考来源；其他档位本轮未改，未扩大剧情人工审读覆盖或旧版当前文本验收，未提交／推送／发布。

## 2026-10-07 ∞x全局提示语境修正

- 按用户纠正，上一轮将角色称呼和特定对白用于全局设置不合适。删除“锅盖头”、角色问答及预设责骂，改为面向玩家主动选择必中结果的通用调侃：“恭喜，你成功把‘应该不会吧’变成了‘名字想好了吗’。到时候别摆出那张无辜的脸——概率可是你自己调的。”英文同步，原生限制说明保留；此文案是原创设置提示，不宣称代表某个角色或所有角色的剧情反应。
- 当前文本13对结构检查通过，8194隔离副本20组概率／16次界面检查通过，∞x中文右侧截图已查看，完整无裁切。追加全局语境修正机器记录，保留此前文本记录作为历史；未新增剧情或物理鼠标验收，未提交／推送／发布。

## 2026-10-07 全部现有怀孕线路对照后的五档提示重写

- 以8194源码的mini.womb调用确认当前五位受孕角色：Debbie、Jenny、Josie、Maria、Tina。按源label定位，连读deb_baby、jen_baby、jos_baby、mar_baby、tin_baby及补充ton_baby的全部中文对白，覆盖首次／再次告知、孕期、生产或出生通知、探望及育儿分支；再读取相关受孕入口和孕期描述的关键词前后片段，回查五条主线的英文告知／笑点片段。此范围不是所有来源全条双语审校，也不是完整剧情游玩；Diane的fertil命中是园艺肥料对白，不列入现有受孕线路。
- 比较不同反应：Debbie由惊讶到喜悦，Jenny由风险忧虑和荒唐借口到产后护崽，Josie把产假和名字当玩笑但晚期仍会紧张，Maria／Tony盼着受孕并庆祝成功，Tina以魔法精子调侃意外怀孕并欣然接受。五档改用参观不落户、半天班、原版运气与装傻、双倍概率而非双胎套餐、生育奇迹批发等通用调侃，不引用特定昵称或把某种反应强加给所有线路。
- 五档英文和中文全部重写，保留0x任务阻断警告、各倍率说明和∞x原生资格限制。13对Mod结构检查通过；8194隔离原生20组概率检查及36次界面观察通过，新增五档各自中英文实际提示渲染和截图，共10张均已查看，右侧文字完整无裁切。追加阅读来源指纹、比较结论和本轮验证机器记录，风格指南补充全局提示语境规则，不扩大tl/zh_hans人工审校覆盖，未重新声明旧版当前文本通过，未提交／推送／发布。

## 2026-10-07 发包Actions增加无Mod汉化附件

- 发包工作流保留含Mod的zh_hans.rpa，新增zh_hans_no_mods.rpa；两份包共享编译后的tl资源，无Mod包排除整个mods目录。Artifact上传、已有Release附件更新和新Release创建均上传两个文件，编号及官方原包复用流程保持原实现。
- build_rpa新增exclude-mods选项，构建、内容校验及require-compiled检查都使用所选文件范围，缺少编译文件时列出路径。新增6项测试覆盖两包翻译内容一致、目录隔离及编译／验证失败条件，已通过；工作流YAML解析通过，审计Actions也加入该测试。
- 从当前仓库源文件实际构建两份临时RPA并逐字校验：含Mod360项，无Mod353项；共同的353项翻译资源字节相同，差集仅7个Mod源码。此次源文件打包检查未调用RenPy编译，临时包不作为正式发行附件；工作流的编译后双包路径尚未远程运行。README与release规则已同步二选一安装、更名和残留Mod清理说明，不改变存档已有后果。本轮未提交／推送或补发R4。

## 2026-10-07 R4双包重发入口

- 用户指定重新发包R4，新增existing_release完整标签输入；验证版本、类型、已发布状态后，只覆盖该Release的两个RPA附件，保留原标签、原包及说明，避免默认编号流程生成R5。留空仍自动递增编号。
- 新增3项已有发行版选择测试，覆盖有效R4、版本／类型／编号不匹配，以及目标不存在、草稿或预发行状态错误；远程构建与发布结果以Actions实际运行及发行页附件为准。
- 提交d5a4376已推送，Actions 37616884522在8194-R4原发行页重发成功：含Mod包714项、47078734字节，无Mod包700项、46889321字节，均经RenPy 8.5.3编译及逐文件验证，6项双包测试通过；同提交翻译审计37616882825成功。两个RPA附件已通过Release API读回，原包附件618503166和SHA-256未变，保留原R4标签。发行说明已增加无Mod选择、二选一安装及真实附件摘要并读回确认；不增加剧情／视觉验收范围。
