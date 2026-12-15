# P1/P2｜市场与消费者需求补证计划（P0-01启动）
状态：P1公开竞品种子与P2定性线索已经开展，正式市场/VOC样本未完成；不虚构Amazon数据。P1/P2均不依赖G01等待，但最终架构须P1/P2与G01复审。
## P1-01 数据采集边界与任务
市场：Amazon US 主战场，DTC/户外/其他零售是补充，不能与Amazon销量相加。分层：直接（钢/钛+玻璃透明盖）；钢/钛食品储存与备餐（硅胶/塑料/金属盖）；玻璃备餐对照；户外钛炊具仅当食物容器可比较；排除保温瓶、大型商用罐、儿童多格、单纯锅具，不把不同容量/套装混算。
核心检索词：stainless steel food storage containers; stainless steel meal prep containers; stainless steel food containers with glass lids; metal meal prep containers; plastic free food storage containers; stainless steel food containers with lids; microwave safe stainless steel food containers; titanium food storage container; titanium lunch box; titanium meal prep containers; titanium container with glass lid; glass meal prep containers。品牌词 Misenware, Keith Ti5386, Black+Blum, Urban Green, Klean Kanteen, U-Konserve, Cuitisan, Hydro Flask 用于补充产品发现而非总市场估计。
卖家精灵：美国站按相关词与类目导出 Top100（不足则全量，不将零结果解释为无需求），同一观察日记录关键词、搜索量/趋势、ASIN、父/子ASIN、品名、品牌、类目、BSR、价格/优惠、近30日估算销量/销售额、评论数/星级、变体、FBA/FBM、上架时间、尺寸/重量；如支持导出近12个月走势。保留原始表/导出条件/字段口径，平台估算而非真实订单；去重按父子ASIN并分套装和单盒。重复词不可累计销量。若关键词过窄，保留结果并扩充近义词，不硬凑100。
Amazon 商机探测器：以同词及匹配细分市场，导出可用近90/360日搜索量、增长、购买率、点击集中、价带、品牌/商品份额、退货/评论洞察（仅可见字段）；保存市场定义、日期和原始文件。没有就写不可用。交叉核对同产品/时期，不假定卖家精灵的销售额与官方细分市场等价。
P1输出：原始导出+清洗日志、去重主表、直接/相邻/替代各层竞争图谱、价格每容器和每升、SKU计数、估算集中度/趋势与局限、候选目标ASIN及取舍依据；P1 gate 通过后才决定P2重点样本。公开种子见 competitor-seeds.tsv；以当前来源补证E01–14，暂无可验证ASIN和销量，等待用户授权数据导出或其本地代理。
## P2-01 初始线索与真实VOC采集
当前 E05 单次独立对比、E06 FAQ/Reddit单帖提供反证，不是Amazon用户样本：Misen倾倒/背包轻漏，套叠成功 vs 卡死线索；B+B盖面冲击漏但背包无漏；IKEA防漏表现好但扣开合出现小裂。用户痛点必须由真实样本排序。
P1后选15–25个有代表性的ASIN作为建议规模（钢玻璃、钛玻璃若少全量、钢非玻璃、玻璃对照、金属盖钛；分高低价、热销/新品、强弱评价）。按父ASIN去重，明确变体归属，采集可访问的近期和低星/高星分层样本，目标每核心产品30–80条可用评论，少则全量；记录采样偏倚，不能用刻意负评样本推市场频率。字段：ASIN/父ASIN、评论ID、URL、日期、星级、变体、验证购买标志（若可见）、标题原文、正文原文、采集日期、抽样规则、重复标志、来源。用户可使用其本地已登录授权采集流程，仅导出可合法访问的数据，不绕过访问控制；不需要现在大量采集无关ASIN。
编码：实际场景（家庭储存/通勤/户外/复热/清洁）、任务、正负评价、问题（漏、重量、破损/变形、扣、负压、密封圈拆洗、异味、共盖、容量、套叠、价格、微波）、后果和替代方案。先双人/两模型交叉编码小样本，定义分歧规则，再扩大；计数用分母、明确多标签，按星级/产品/场景分层；附反例和原文链接；不把帖子或品牌FAQ混入Amazon分母。
P2 gate：有效需求证据/反证→机会定义→风险及优先级；识别需要真实WTP的需求，以实际可比产品转化、价格弹性或小样测试补充，非由VOC推支付意愿。供P3架构取舍。数据与市场结论不足时继续补证，不进入定型。
## 后续治理
G01独立评审完成后，与P1/P2独立回读及验收；有真实数据即可并行推进，当前关键阻塞是会员数据/卖家后台导出权限及G01实际执行。仅当取得真实市场/VOC/成本证据才启动高投入结构验证和立项。P1/P2结果、证据、计算模型及决策另行版本化，未批准不冻结产品参数。
