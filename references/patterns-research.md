# 诈骗套路研究资料 (Scam Pattern Research)

> 本文件是 `scam_pattern_catalog` 技能的研究底稿，供后续合并进 SKILL.md 使用。SKILL.md 本身未改动。
> 编制日期：2026-12-03。方法：网页搜索扫查（`browser.search` 新闻类检索），优先官方来源（加拿大反诈骗中心 CAFC、警方通报、平台帮助中心、监管机构）；两条关键来源已用 `browser.open` 打开原文核实（Google 评价勒索页、多伦多警方 CRA 冒充通报）。
> 说明：文中金额/统计多引自 CAFC 发布口径。CAFC 估计加拿大只有 5–10% 的诈骗会被报告，实际损失远高于报告数。
> 全加背景数字：2025 年全年报告损失超 7.04 亿加元（112,000+ 份报告）；2026 年上半年报告损失约 3.51 亿加元。来源：CACP/CAFC《Fraud Trends – First 6 Months of 2026》（2026-08-27，PDF：https://www.cacp.ca/_Library/Alert_Documents/2026_08_27_Fraud_Trends_-_First_6_Months_of_2026-_EN.pdf ）及 CAFC「2025 年十大诈骗」发布（2026 年 2–3 月）。
> 标注规则：凡未从可靠来源核实、仅为单一博客/社区贴子/厂商自报/二手转述的内容，条目内标或在文末「未核实线索」区单独列出。警方「起诉/指控」不等于定罪，文中已注明。

---

## 一、针对商家的诈骗 (Business-Targeted Scams)

### 1. 评价勒索 (Review Extortion)

- **类别**：一、针对商家的诈骗
- **手法**：商家谷歌页面先突然涌入一批 1–2 星差评，紧接着有人（常走 WhatsApp）联系商家，声称能「删除差评」，开价数百加元，删完再顺带推销刷五星好评。差评很可能是勒索者本人或同伙留的——评价人删自己的评价瞬间完成，根本不用经过谷歌。
- **红旗**：主动找上门、保证能删、删得异常快；所谓「谷歌回复截图」无日期无案件号；收款走个人账户或「朋友的加拿大账户」；顺带推销刷好评。
- **应对**：不联系、不付款（付款只会鼓励再来，且不保证删除）；立即收集证据（带日期/时间/发送人的聊天截图、差评直达链接、对方号码与账号）；走谷歌官方「商家勒索举报表单」举报；另逐条举报违规差评。2026-12-02 记录的一起亲历案（CAD 200）即此型。
- **来源**：Google Business Profile Help《Report negative review extortion scams on your Business Profile》（官方帮助页，2026-12-03 打开核实）：https://support.google.com/business/answer/16404809?hl=en ；Bitdefender《Google Maps scams targeting small businesses》（含 2025 年 3 月谷歌起诉 10,000+ 假/被劫持商家页团伙）：https://www.bitdefender.com/en-us/blog/hotforsecurity/google-maps-scams-small-businesses

### 2. 假发票/目录诈骗 (False Billing & Directory Scams)

- **类别**：一、针对商家的诈骗
- **手法**：先打电话「确认公司资料」，几周后寄来一张从没订过的目录/广告刊登发票（细则里写着如每年 $1,500、连收两年），或寄来改过的「通话协议」录音，催收时威胁上报征信。
- **红旗**：发票上没有订单号、没人记得订过；金额藏在小字细则；催收话术带威胁；对方说不清当初是谁接的电话。
- **应对**：只让少数人有权付款；每张发票先核对是否有真实订单再付；仔细读发票正文（别只看金额）；索要书面合同原件。
- **来源**：Competition Bureau（竞争局）假发票/目录诈骗页（2022-01-19、2022-10-12 更新）及 CAFC「False billing」页（2026-01-16 更新），转引汇总：https://offerdue.com/checks/business/directory-and-invoice-scams/ （2026-11-19 读取）

### 3. 供应商收款账户变更/发票劫持 (Supplier Invoice Redirection / BEC)

- **类别**：一、针对商家的诈骗
- **手法**：骗子冒充或入侵供应商邮箱，在真发票上改掉收款账户/e-transfer 邮箱，或伪造一封「我行账户已变更」的邮件，货款就打进了骗子账户。CAFC 称鱼叉式钓鱼（spear phishing）2025 年 571 名受害者、报告损失 6,790 万加元（按金额排第二）；2026 年上半年约 5,770 万。
- **红旗**：供应商突然要求换收款账户/邮箱；邮件域名与往来域名差一个字母；催得急、不让打电话核对；金额与往常对不上。
- **应对**：凡收款账户变更，一律用旧电话号码（通讯录里存的、非邮件里给的）回电核实；付款前由第二人复核；卡尔加里一家油田供应商 2025 年因此被一张改过的发票骗走 $255,000——大额付款更要走核实流程。
- **来源**：CAFC 鱼叉式钓鱼统计（2026 年 5 月发布，多针对中小企业及建筑/承包/地产行业），转引：https://ikonyk.ca/fake-invoice-email-scam-how-to-spot/ ；https://www.vitalixdigital.ca/protect-your-business-from-online-scams

### 4. 假 e-transfer 付款截图 (Fake Interac e-Transfer Confirmation)

- **类别**：一、针对商家的诈骗
- **手法**：买家发来伪造的 Interac e-Transfer 通知邮件/短信或截图，声称钱已转、甚至「多转了」，要求发货或退回差额；截图和通知都可以做假，银行 App 里查不到就是没有。变种：把「请求付款（money request）」伪装成转账通知，点了确认反而是自己付钱出去。
- **红旗**：只给截图不给到账；金额与约定不符（多付）；催发货催退款；通知来自陌生邮箱/号码而非银行。
- **应对**：唯一凭证是自己银行 App 里实实在在到账的钱；到账前不发货、不退款；对任何「多付退差额」直接拒绝。
- **来源**：CAFC 关于假 e-transfer 通知的警告，转引：https://www.bryanagoncillo.com/how-tos/is-this-a-scam-marketplace-buyer-sent-too-much-money/ ；https://settleus.ca/guide-marketplace-scams （2026 年指南）；Kijiji 变种转引：https://www.revivalpowersports.com/post/kijiji-scams-what-to-watch-out-for-when-buying-or-selling-red-flags-to-avoid-getting-ripped-off

### 5. 多付退款/假支票，搬家公司是重灾区 (Overpayment & Fake Cheque)

- **类别**：一、针对商家的诈骗
- **手法**：新客户用支票（或盗刷卡）预付定金，金额故意给多，然后要求把多出的部分退给「第三方」（如运车公司、司机），支票事后跳票/卡主拒付，退的钱要不回来，拒付通知可能几周后才到。
- **红旗**：新客户、从没见面就大额预付；付款人姓名与客户对不上；要求退款到另一个账户/第三方；支票抬头/金额与订单对不上。
- **应对**：开工/排车前先核实付款人身份及其与客户的关系；多付一律原路退回、不退第三方；等支票完全清算（cleared）再确认订单。
- **来源**：CAFC 假支票多付警告（经 UNI 保险公司反诈页转引）：https://www.uni.ca/en/about/section/fraud-prevention-best-practices ；MannyPay《Moving company fraud: stolen-card bookings and overpayment scams》（搬家行业专题）：https://www.mannypay.io/beyond-the-swipe/industries/moving/moving-company-fraud-stolen-card-bookings-and-overpayment-scams/ ；另有一则搬家业者脸书贴（2026-03-27）描述同型手法，属社区个案。

### 6. 商标/域名钓鱼发票 (Trademark & Domain-Renewal Phishing)

- **类别**：一、针对商家的诈骗
- **手法**：寄来仿冒的商标续费/域名续费发票（如 $278），吓唬商家「不付就过期」，其实与真实注册机构无关。
- **红旗**：发件机构与公司实际注册/托管服务商对不上；金额与历年续费不符；催付语气急。
- **应对**：只通过自己实际使用的注册商/商标代理缴费；发票先与历史账单比对。
- **来源**：BBB Mainland BC 2024-10-10 发布（2024 年 4 月报告案例）：https://mailchi.mp/mbc/five-tips-prime-day-online-shopping-16527875

### 7. 假老板礼品卡 (Boss Gift-Card BEC)

- **类别**：一、针对商家的诈骗
- **手法**：骗子冒充老板/高管给员工发邮件或短信，要求「保密」购买礼品卡并把卡号发过去，常挑节假日忙季下手。
- **红旗**：老板突然只走文字不打电话；要求保密、别声张；让你先垫付礼品卡。
- **应对**：礼品卡类指令一律当面或电话向老板本人核实；公司立规：任何人不得代买礼品卡报销。
- **来源**：CAFC 鱼叉式钓鱼页描述的礼品卡变种，转引于 Cybersecurity Canada《Holiday scams: a business checklist》（2026-11-22）：https://cybersecuritycanada.ca/news/posts/holiday-scams-a-business-checklist/

---

## 二、电信诈骗 (Telecom / Phone Fraud)

### 1. 冒充 CRA＋转接「上海公安」 (CRA + Shanghai Police Impersonation)

- **类别**：二、电信诈骗
- **手法**：来电先自称加拿大税务局（CRA），再把受害人「转接」给自称上海公安的人（假姓名、假警号），声称受害人在中国涉嫌犯罪，要求提供银行信息「配合调查/免于追究」。专挑多伦多华人社区下手。
- **红旗**：电话里谈刑事案件、要银行信息；威胁立即行动；对方提供假警号装样子。
- **应对**：挂断后自己拨官方公布的号码核实；多伦多警方明言：警员绝不会在电话里索要个人银行信息。
- **来源**：Toronto Police Service 公共通报（2026-11-24，2026-12-03 打开原文核实）：https://www.tps.ca/media-centre/news-releases/67450/

### 2. 冒充中国公检法勒索 (Chinese Law-Enforcement Extortion, York Region)

- **类别**：二、电信诈骗
- **手法**：自称中国警方/检察院，指控受害人涉嫌洗钱、贩毒，要求把钱转入「安全账户」或缴纳保证金，否则逮捕、遣返。约克区警方 2024 年通报 3 起案件合计损失超 100 万加元。
- **红旗**：指控从未听说过的境外案件；要求保密、不许告诉家人；要钱走加密货币或现金。
- **应对**：挂断，自己联系本地警方非紧急线核实；中国执法机关不会跨国电话办案要钱。
- **来源**：York Regional Police 警告（经 Canadian Press，2024-03-04 首发）：https://fipa.bc.ca/police-in-york-region-warn-of-extortion-scams-targeting-chinese-community/

### 3. 银行调查员诈骗 (Bank Investigator Scam)

- **类别**：二、电信诈骗
- **手法**：自称银行反诈调查员，说账户被盗刷、内部有内鬼，要求受害人「配合调查」：把钱转到安全账户、把银行卡和 PIN 留在门口等「专人」来取，或拨 *72 开通呼叫转移把银行的验证电话转走。2026 年上半年报告损失约 2,860 万加元。
- **红旗**：银行「请你帮忙抓内鬼」；要求交出银行卡+密码；要求开通呼叫转移；要求把钱转到新账户。
- **应对**：银行绝不会请客户协助调查、不会要卡和密码；挂断后拨银行卡背面的官方号码核实。
- **来源**：CAFC 公告（经新不伦瑞克金融监管 FCNB 转载）：https://fcnb.ca/en/news-alerts/cafc-bulletin-bank-investigator-scam ；新变种公告：https://fcnb.ca/en/news-alerts/cafc-bulletin-alert-bank-investigator-new-variations ；Halton Police 反诈页：https://www.haltonpolice.ca/community-resources/frauds-and-scams/

### 4. 冒充运营商＋远程控制软件 (Telecom Impersonation + Remote Access)

- **类别**：二、电信诈骗
- **手法**：自称电信运营商客服，说网络/账户异常，要求受害人安装 UltraViewer 等远程控制软件并在「指导」下登录网银，骗子在后台转走存款。多伦多警方 2026-11-05 通报一案：警方及时介入，阻止约 290 万加元被转走。
- **红旗**：客服让你装远程软件；让你当场登录银行；来电号码可以伪造。
- **应对**：任何运营商/银行都不会让你装远程软件；挂断后自己拨官方客服号码。
- **来源**：Toronto Police Service 通报（2026-11-05）：https://www.tps.ca/media-centre/news-releases/67310/

### 5. 家庭紧急/祖辈诈骗＋AI 变声 (Grandparent Scam with AI Voice Cloning)

- **类别**：二、电信诈骗
- **手法**：来电冒充孙辈/子女，说出车祸、被逮捕急需保释金或医药费；现在可用 AI 克隆家人声音，哭腔求救更逼真。美国司法部曾起诉蒙特利尔为基地的祖辈诈骗团伙（25 人，涉案超 2,100 万美元、40 多州）。
- **红旗**：声音像但细节对不上；要求现金/加密货币/礼品卡付款；要求保密别告诉父母。
- **应对**：家里先定一个「家庭暗号」；挂断后拨家人常用号码核实；加拿大法院保释金不收现金、加密货币、礼品卡。
- **来源**：FTC 消费者警示（2026-11-18，AI 克隆声音专题）；RCMP BC 分部通报（2024-08-28）；约克区统计转引（截至 2023-02-17 共 60 起、损失超 35 万加元）：https://alanho.bmeurl.co/F436BCB ；美国司法部起诉案摘要（2025-03-20）：https://www.maynardnexsen.com/printpilot-publication-fcc-issues-series-of-warnings-resources-about-scams.pdf?1768244433

### 6. 冒充水电公司断电威胁 (Utility Disconnection Scam)

- **类别**：二、电信诈骗
- **手法**：冒充 Toronto Hydro 等水电公司，伪造来电号码，威胁「马上断电」，要求用预付卡或比特币通过假 1-800 号码付款；还有伪造账单收不存在的「智能电表押金」。
- **红旗**：威胁立即断电；要求比特币/预付卡；给 1-800 号码（Toronto Hydro 明言自己没有 1-800 号码、从不威胁立即断电、从不收比特币）。
- **应对**：挂断后拨账单上的官方号码核实欠费情况；2024 年此类尝试报告量比 2023 年增 50%（money.ca 数据）。
- **来源**：Toronto Hydro 官方反诈页：https://www.torontohydro.com/scams-and-fraud

### 7. 冒充 CRTC (CRTC Impersonation)

- **类别**：二、电信诈骗
- **手法**：伪造来电显示（曾用 1-877-249-2782），自称加拿大广播电视及通讯委员会（CRTC），威胁停机、罚款。
- **红旗**：监管机构主动打电话威胁停机；要求电话里付款或给个人信息。
- **应对**：CRTC 不会电话威胁停机；挂断后到 CRTC 官网核对诈骗警示。
- **来源**：CRTC 诈骗警示页：https://crtc.gc.ca/eng/phone/telemarketing/cust.htm

### 8. 虚假贷款预付费 (Advance-Fee Loan Scam)

- **类别**：二、电信诈骗
- **手法**：承诺「保证批贷、秒批」，先收一笔手续费/保险费/激活费，钱一到手人就消失。加拿大多数省份法律禁止贷款放款前收费。
- **红旗**：放款前先收费；不看信用「保证批」；只通过社交媒体/短信联系。
- **应对**：先收费的贷款一律拒绝；只通过持牌金融机构借款。
- **来源**：CAFC「Grant and loan」页（2026-01-16 更新）：https://antifraudcentre-centreantifraude.ca/scams-fraudes/loan-pret-eng.htm?wbdisable=true ；FCNB 警告：https://fcnb.ca/en/news-alerts/fraud-alert-advance-loan-scam ；BBB：https://www.bbb.org/article/news-releases/16919-bbb-tip-advance-fee-loan-scams?backurl=/ca/nb/caraquet/news

### 9. CRA 诈骗短信/逮捕令电话 (CRA Text & Arrest-Warrant Scams)

- **类别**：二、电信诈骗
- **手法**：带加拿大政府标志的短信称「退税款已通过 e-Transfer 发出」附链接套银行信息；伪造多重验证邮件；「修订评估通知」下载木马；电话威胁发逮捕令、要求加密货币付款。截至 2026-09-30，CAFC 统计此类报告损失 5.35 亿加元、受害人 15,422 名（注：此数为 CAFC 全部诈骗口径转述，引用时需注明）。
- **红旗**：CRA 从不用 e-Transfer/短信发退款、从不威胁逮捕、从不收加密货币。
- **应对**：退款信息只登录 CRA 官网账户查；短信一律不点链接。
- **来源**：CRA《Recognize a scam》（2026-11-13 更新，经摘要转引，建议后续打开 CRA 原页核对）：https://promomagpie.com/ca/news/cra-scam-texts-anti-fraud-centre-ca

---

## 三、网络诈骗 (Online Fraud)

### 1. 杀猪盘/虚假投资平台 (Pig Butchering / Fake Investment Platforms)

- **类别**：三、网络诈骗
- **手法**：先在社交/交友平台养感情、立「导师」人设，再带受害人到伪造的投资/加密货币平台小额赚钱、提现成功，最后以大额入金「锁仓」收割，提现时以税费、保证金为由继续要钱。投资诈骗是 CAFC 2026 年上半年按金额排第一的类型（约 1.396 亿加元）。
- **红旗**：平台查不到牌照；收益稳得不合理；提现要先交税/手续费；导师催你加仓、别告诉家人。
- **应对**：入金前查加拿大证券监管机构（CSA）的持牌加密平台名单与「Are They Registered」工具；先做一次全额提现到自己钱包、不交任何新费用，能提出来再说。
- **来源**：CAFC 与加拿大投资监管组织（CIRO）联合公告（经 FCNB 转载）：https://fcnb.ca/en/news-alerts/canadian-anti-fraud-centre-bulletin-warning-on-crypto-and-romance-frauds ；CAFC 2026 年上半年统计（CACP/CAFC PDF，2026-08-27）：https://www.cacp.ca/_Library/Alert_Documents/2026_08_27_Fraud_Trends_-_First_6_Months_of_2026-_EN.pdf

### 2. 快递钓鱼短信 (Canada Post Parcel Text Scam)

- **类别**：三、网络诈骗
- **手法**：短信称包裹地址错误/需付关税，附链接到仿冒 Canada Post 页面套信用卡和银行信息。Canada Post 明确：从不发短信/邮件要求付款办投递或查件；正规追踪短信只来自短号 272727 或 55555（且需本人订阅），链接只指向 canadapost-postescanada.ca。
- **红旗**：短信要你付小额费用；链接域名不对；没订过货却有包裹通知。
- **应对**：不点链接，自己到 Canada Post 官网/ App 查件；垃圾短信转发 7726 举报。
- **来源**：Canada Post 规则（2026-11-18 口径，转引）：https://www.settlecanada.ca/shipping/parcel-scams-lost-parcels/

### 3. 刷单/任务诈骗 (Task & Job Scams)

- **类别**：三、网络诈骗
- **手法**：以「点赞、刷单、做任务赚钱」招人，前几单真给小钱建立信任，随后要求垫资做大单，钱一进就提不出来。变种包括假支票买「办公设备」、转运包裹（洗钱/洗货）、收款转付（money mule）。CAFC 就业诈骗报告损失：2022 年 730 万、2024 年 4,900 万、2025 年前 9 个月 4,650 万加元；FTC 数据：任务诈骗为增长最快类型（2024 年上半年约 2 万份报告、约 4,100 万美元经加密货币流失）。
- **红旗**：工作内容是垫钱做任务；雇主只走 WhatsApp/Telegram；工资高得不合理；先寄支票让你买设备。
- **应对**：正经工作不会让你垫钱；查雇主官网域名和招聘信息真伪；任何「先充值再提现」直接拉黑。
- **来源**：CAFC/FTC 统计转引：https://letsaugmnt.com/blog/job-seeker-fraud （2026-11-10 再发布，含 CAFC 2025 年 12 月公告）；安省 Settlement.org《How to identify fake online jobs》：https://settlement.org/ontario/daily-life/consumer-protection/consumer-protection-basics/how-to-identify-fake-online-jobs/ ；变种整理：https://talyca.com/guides/remote-job-scams-canada/ （2026 年 9 月更新）

### 4. 追回诈骗 (Recovery Fraud)

- **类别**：三、网络诈骗
- **手法**：专找刚被骗过的人，冒充律师、黑客甚至 CAFC 本人，声称能追回损失，先收「手续费」。这是对受害人的二次收割：2025 年全年报告损失 2,590 万加元、同比增 184.6%，是增长最快的类型；2026 年上半年约 1,370 万。
- **红旗**：对方知道你被骗的细节；保证能追回；先收费。
- **应对**：凡要钱帮你追钱的都是骗局；正规渠道只有报警和银行争议流程，不收费。
- **来源**：CAFC 公告（经 FCNB 转载，含冒充 CAFC 本人的警告）：https://fcnb.ca/en/news-alerts/cafc-bulletin-canadian-anti-fraud-impersonation

### 5. 钓鱼/鱼叉式钓鱼 (Phishing & Spear Phishing)

- **类别**：三、网络诈骗
- **手法**：仿冒银行、平台、供应商的邮件/短信，链接到假登录页套账号密码；鱼叉式则针对具体公司/个人定制内容（见一、3 发票劫持）。2026 年上半年报告损失约 5,770 万加元（2025 年全年超 6,800 万）。
- **红旗**：域名差一两个字母；制造紧急感（账户要冻结）；附件是发票/汇款单。
- **应对**：不点邮件链接，自己输入官网地址登录；公司邮箱开多重验证；付款类邮件双人复核。
- **来源**：CACP/CAFC《Fraud Trends – First 6 Months of 2026》（2026-08-27）：https://www.cacp.ca/_Library/Alert_Documents/2026_08_27_Fraud_Trends_-_First_6_Months_of_2026-_EN.pdf

### 6. 假网店 (Fake Online Stores)

- **类别**：三、网络诈骗
- **手法**：用 AI 快速克隆品牌官网或伪造「加拿大精品店」，社交媒体广告引流，价格低得离谱（74–87% 折扣），收款后不发货或发假货。2025 年加拿大商品类诈骗报告损失 1,170 万加元；加拿大网络安全中心 2026 年 10 月警告 AI 假店越来越难辨。
- **红旗**：价格好得不像真的；网址品牌名多加词/改字母/怪后缀；只接受 e-transfer、礼品卡、加密货币；评论全在站内、无第三方评价。
- **应对**：自己输官网地址购买；用信用卡付款（有争议权）；搜「店名 + scam/complaint」看第三方评价。
- **来源**：Cyber Smart Canada 汇总（引 CAFC、加拿大网络安全中心、Canadian Press 2026-07-14 假精品店报道）：https://cyber-smart.ca/scams/holiday-shopping-scams/ ；Red Zone（引 Canadian Press 2026-11-14 报道与加拿大网络安全中心 2026 年 10 月指南）：https://red-zone.ca/en/blog/faux-sites-marchands-vendredi-fou/ ；仿冒 SportsChek 假店样本（社区追踪站记录，属个案证据）：https://scamarchive.org/scams/fake-branded-online-store-scam/fake-sportschek-canada-shop-selling-unbranded-clothes-at-74-to-87-percent-off/

---

## 四、人情诈骗 (Relationship / Social Fraud)

### 1. 恋爱诈骗 (Romance Fraud)

- **类别**：四、人情诈骗
- **手法**：假人设（常盗用照片）在交友/社交平台长期聊天建立感情，再以车祸、医药费、旅费或「一起投资」为由要钱。CAFC 2025 年数据：1,093 份报告、933 名受害人、损失 6,330 万加元（按金额排第三）；2024 年 5,800 万、1,030 名受害人。案例：多伦多警方 2026 年初逮捕涉 25 万加元案件；卡尔加里女子 2025 年损失超 30 万；多伦多男子 Hugo Sanchez 2025 年损失 8 万。
- **红旗**：从不见面、视频总找借口；感情升温异常快；开口要钱且金额渐增；带你做加密货币投资（与杀猪盘重叠）。
- **应对**：不给未见过面的人转账；反向搜头像照片；跟家人朋友说一声再决定；发现被骗立即停付并报警。
- **来源**：CAFC 统计与案例转引（引 CAFC/RCMP/多伦多警方/CBC）：https://www.lifewithdignity.ca/cybersecurity/adults/romance-scams ；CAFC 2024-05-28 警告：https://antifraudcentre-centreantifraude.ca/news-nouvelles/2024/2024-05-28-eng.htm

### 2. 色情勒索 (Sextortion)

- **类别**：四、人情诈骗
- **手法**：在社交/交友平台诱导受害人（尤其青少年）发私密照片或视频，随后威胁发给家人朋友、公开发布，勒索钱财；RCMP 称最快 20 分钟内就能完成下套。付了钱通常还会再要。
- **红旗**：刚认识就索要私密影像；对方账号新建、照片不真实；一拒绝就翻脸威胁。
- **应对**：不付款、不再发任何影像；保留全部证据（截图、账号、聊天记录）；向平台举报并报警；青少年可求助 NeedHelpNow.ca、Cybertip.ca。
- **来源**：Winnipeg Police 公共通报（2022-10-19）：https://www.winnipeg.ca/news/2022-10-19-public-advisory-sextortion-scam ；SPVM（蒙特利尔警方）说明页：https://spvm.qc.ca/en/Fiches/Details/Sextortion ；RCMP BC 分部通报（2023-09-12、2024-11-04）；CBC 2026 年 6 月报道爱德华王子岛个案（17 岁受害人）。

### 3. 假慈善 (Charity Scams)

- **类别**：四、人情诈骗
- **手法**：冒充慈善机构募捐（灾后、节假日高发），或反过来对真慈善机构下手：假装捐款多打了（说捐 200 打成 2,000），要求退差额，随后取消付款。加拿大注册慈善机构编号格式为 123456789RR0001，可在 CRA 名单核查。
- **红旗**：催现金/礼品卡；查不到注册号；支票要求写个人名；灾后第一时间找上门。
- **应对**：捐前到 CRA「List of Charities」核注册号；支票只写机构名；机构收到「多捐退差额」一律等款项完全清算后再处理。
- **来源**：Competition Bureau《Charity scams》：https://competition-bureau.canada.ca/fraud-and-scams/tips-and-advice/charity-scams ；消费者事务办公室（2025-09-19 更新）：https://ised-isde.canada.ca/site/office-consumer-affairs/en/money-debt-and-giving/donations-and-charities?wbdisable=true ；CRA《Recognize a scam》（含多捐退差额变种）：https://www.canada.ca/en/revenue-agency/corporate/scams-fraud/recognize-scam.html?hsid=d1d093b7-5103-4695-adab-514abef48e27

### 4. 熟人拉投资/金字塔传销 (Acquaintance-Recruited Investment & Pyramid Selling)

- **类别**：四、人情诈骗
- **手法**：借亲友、同乡、同学信任拉人加入「投资项目」或多层营销，收益主要靠拉新人交钱而非卖产品；加拿大《竞争法》第 55.1 条明确：金字塔销售（pyramid selling）是刑事犯罪（公诉最高 5 年监禁；简易程序最高罚 20 万加元/1 年监禁）。合法多层营销不得按拉人头付佣、不得强制囤货、须有回购保证。
- **红旗**：收益靠拉人头；入会先交钱或强制买一大批货；「熟人都在做、稳赚」；产品本身没人真用。
- **应对**：先问钱到底从哪来——来自卖产品还是来自新人入会费；查公司注册与监管记录；熟人担保不等于合法。
- **来源**：Competition Bureau《Multi-level marketing and pyramid selling》（官方页）：https://ised-isde.canada.ca/site/competition-bureau-canada/en/deceptive-marketing-practices/types-deceptive-marketing-practices/multi-level-marketing-and-pyramid-selling ；《竞争法》第 55.1 条：https://laws-lois.justice.gc.ca/eng/acts/c-34/page-10.html#h-89017
- **注**：本轮未检索到 GTA 华人社区「熟人拉投资」的具体公开案例报道；此条与「杀猪盘」（三、1）有重叠，合并时可交叉引用。

---

## 五、线下诈骗 (In-Person Scams)

### 1. 上门铺路/屋顶诈骗 (Door-to-Door Driveway Paving & Roofing)

- **类别**：五、线下诈骗
- **手法**：开无标识车辆上门，用假名字假证件，谎称「附近有剩料、便宜铺路/补屋顶」，收现金首付后干劣质活或半路走人，多发于 4–10 月。Kingston 警方 2025-07-29 逮捕一伙：报价 $6,000 现金，把车道挖开就跑；2026-05-07 再发警告。
- **红旗**：无标识车、假证件；只收现金；催你当场决定；报价远低于市价。
- **应对**：查营业执照（多伦多铺路承包商须持市牌照，Municipal Code Ch. 545，车身须印「Toronto Licence No.」及号码）；书面合同+不预付全款；找第二家比价。
- **来源**：安省省警（OPP）警告（2025-06-24 新闻稿）；Kingston Police 逮捕通报（2025-07-29）：https://www.kingstonpolice.ca/news/posts/arrests-made-in-relation-to-driveway-paving-scam/ ；Kingston Police 再警告（2026-05-07）；Guelph Police（2025-06-13）、Halton Police（2026 年 5 月，Burlington）同类通报。

### 2. 装修定金诈骗 (Renovation Deposit Fraud)

- **类别**：五、线下诈骗（与「合同诈骗」高度相关，案例详见附录）
- **手法**：签装修合同收大额定金，公司早已注销或根本没能力施工，钱收了人消失或把房子拆成烂尾。案例：Windsor 警方 2026-11-03 通缉 Jessie Flaricee（「MBS Home Solutions」，公司 2024 年 11 月已注销），涉嫌收 Amherstburg 屋主约 $155,000（指控，未定罪）；Ottawa 警方 2026-11-13 起诉 Cory Cahill（多个化名、多家公司名，欺诈 $5,000 以下 3 项等，指控，未定罪）；Chatham 承包商 Angelo Novelli 2026-11-25 被判刑（6 个月居家监禁，欺诈 $17,391——此为定罪）。
- **红旗**：定金比例异常高；公司查不到注册或已注销；只收现金/个人账户；合同条款与口头承诺不符。
- **应对**：签约前查公司注册与牌照（向发证机构核实）、要保险证明；书面合同；按完工进度付款、不先付大额定金。
- **来源**：Windsor Police 通缉（2026-11-03，转引）：https://hardhatreport.com/story/amherstburg-contractor-warrant-155000-renovation-unlivable/ ；Ottawa Police 通报（2026-11-13）：https://www.ottawapolice.ca/en/news/posts/ottawa-man-charged-in-contractor-fraud-investigation-police-believe-there-may-be-additional-victims/ ；Chatham 判刑（2026-11-25）：https://scammers.com/scams/chatham-ontario-contractor-angelo-novelli-sentenced-to-house-77b267

### 3. 碰瓷/摆拍车祸 (Staged Collisions)

- **类别**：五、线下诈骗
- **手法**：故意制造或夸大车祸骗保险，或现场要求现金私了。多伦多警方曾起诉西区一宗摆拍车祸（索赔超 $45,000；Aviva 事故重建认定一车多次故意撞击另一车）；Peel 警方「Project Outsource」（2024 年 7 月启动）称 18 名嫌疑人、约 100 项指控，每宗摆拍事故成本约 $80,000–100,000，与拖车行业有关联。
- **红旗**：对方主动提出私了收现金；拖车未经召唤就到场；事故经过说不清、细节矛盾。
- **应对**：报警+报保险，不现场现金私了；拍照留证（车牌、损伤、位置）；对主动凑上来的拖车保持警惕。
- **来源**：Toronto Police 起诉案转引：https://thebulletin.ca/staged-collisions-dangerous-costly-for-drivers/ ；Peel 警方 Project Outsource 目前仅有发布会视频摘要；历史背景：Peel 警员 Carlton Watson 2015 年因伪造事故报告定罪（超 $1M、2010 年 9 宗假索赔）。

### 4. 偷车改 VIN 出售 (Re-VINned Stolen Trucks)

- **类别**：五、线下诈骗（与运输/搬家行业直接相关）
- **手法**：偷走半挂牵引车/拖车，改掉车辆识别码（VIN）后当二手车卖给运输公司。约克区警方「Project Nashville」2026-11-19 宣布：追回 37 辆被盗半挂牵引车/拖车（值 $3.6M），已改 VIN 转售，4 人被起诉、2 人在逃（指控未审）。
- **红旗**：二手卡车价格明显低于市价；VIN 牌有改动痕迹；卖家拿不出完整产权链；急于现金交易。
- **应对**：买二手商用车前查 VIN 与产权登记、核对车架号与证件；通过正规经销商交易。
- **来源**：York Regional Police「Project Nashville」（2026-11-19，转引）：https://freightwire.news/content/2367879

### 5. 假钞 (Counterfeit Bank Notes)

- **类别**：五、线下诈骗
- **手法**：用仿制钞票（以 $20、$100 面额最多）付款，现金生意与二手交易是重灾区；网上还有卖「道具钞票（novelty notes）」的，在加拿大同样按假钞论处。RCMP 数据：2025 年全国查获 143,004 张假钞（2024 年 46,988 张），其中 $20 面额 78,969 张、$100 面额 50,305 张；另有统计口径称 2025 年进入流通后被检出的假钞 42,204 张（比 2024 年增约 88%）。
- **红旗**：钞票手感不对（真钞是聚合物、光滑且有凸起油墨）；透明窗与钞面有接缝；图案模糊、颜色偏；全用大面额付款。
- **应对**：按加拿大银行「摸、看、倾、翻（Feel, Look, Tilt, Flip）」验钞；大额收款尽量走可追溯支付；收到疑似假钞不要再用，交警方（真钞会退还）。
- **来源**：CAFC《Counterfeit bank notes》（2026-01-16 更新）：https://antifraudcentre-centreantifraude.ca/scams-fraudes/counterfeit-bank-notes-billets-banque-contrefaits-eng.htm ；Barrie Police 通报（2026-09-25）：https://www.barriepolice.ca/counterfeit-bills-circulating-in-barrie/ ；RCMP 2025 年统计转引：https://www.theregional.com/st-thomas-counterfeiting-in-lock-step-with-national-trend/ 、https://www.accubanker.com/blogs/news/counterfeit-money-in-canada-2026-2027

---

## 附：合同诈骗案例与警方案件通报 (Contract Fraud Cases & Police Case Releases)

> 本节对应 SKILL.md「一、针对商家的诈骗」新增的「合同诈骗」条目，提供有据可查的真实案例（法院/法律报道与警方公开通报）。「起诉/指控」不等于定罪，逐条注明状态。

### A. 合同诈骗法院/法律案例 (Contract Fraud — Court & Legal Reports)

#### A1. 「鸽王」回购合同诈骗案 (Pigeon King — Arlan Galbraith, Ontario)

- **手法**：向 800 多名农户出售种鸽，合同承诺以预定价格回购后代多年，根本不存在终端市场；公司 2008 年 6 月破产，欠无担保债权人约 2,350 万加元，合同总额超 4,000 万加元。
- **结果**：2013 年 12 月被判欺诈（涉案超 100 万加元）及两项《破产法》罪名成立；2014 年 3 月判处 7 年以上监禁，法庭认定「从来就没有任何终端市场」。定罪。
- **教训对应**：合同承诺的回购/收益没有可验证的市场与买家；签约前查对方履约能力与真实下游。
- **来源**：Farms.com（2026-12-01，CBC 纪录片《The Pigeon King》回顾，含庭审结果）：https://m.farms.com/ag-industry-news/documentary-revisits-how-the-pigeon-king-scammed-canadian-farmers-906.aspx

#### A2. 多伦多搬家公司低价合同劫持案 (Toronto Moving Companies — Ozturk & Celik)

- **手法**：以低价合同签约，家具装上车后打电话加价勒索（「货在车上、不付加价就不送/扣货」），同一伙人用 12 个以上公司名轮换经营（O'Canada Movers、Roadway Moving and Storage、SafeBound、Canadian Principal Movers、All You Can Move、Right on Track、New Vision、Greenway、12282569 Canada Inc. 等），差评多了就换名。CBC《Marketplace》2022 年 3 月卧底曝光。
- **警方行动**：多伦多警方 41 分局 2022-06-24 在士嘉堡执行搜查令逮捕 Cemal Ozturk 与 Dogan Celik，各控 4 项欺诈、恶作剧（mischief）、持有犯罪所得、虚假陈述及串谋；随后指控增至每人 270 多项、总数 800 多项；Amethyst Jones 2022-06-28 自首，各 22 项虚假陈述/超 $5,000 欺诈/超 $5,000 恶作剧/持有犯罪所得及串谋；Agatha Small 2022-10-14 被捕。仓库中查获数百件客户家具箱包。指控（本文所引来源未载定罪结果，勿当定罪引用）。
- **教训对应**：合同低价是陷阱本身；签约前查公司名+「complaint/scam」、查加拿大搬家协会（CAM）会员名录；报价与合同必须写明总价构成。
- **来源**：CBC 报道转引（2022-06-29）：https://truckstopcanada.ca/2022/06/29/cbc-marketplace-investigated-these-movers-now-police-have-arrested-them/ ；Canadian Association of Movers 调查汇总页（2023-02-03 更新，含多伦多警方通报要点）：https://www.mover.net/planning-a-move/consumer-alerts/moving-scam-investigation ；CBC 跟进报道（2022-11-04）：https://dailypostla.com/news/world/canada/inside-the-police-bust-targeting-movers-accused-of-scamming-customers-cbc-news/

#### A3. 50% 定金供货合同纠纷案 (BH Frontier Solutions v. Canadian Choice Supply)

- **手法**：2020 年 9 月三方协议采购 107,600 箱医用手套，合同要求签约付 50% 定金、验货后付尾款；买方共付 US$1,325,546.25，其中 US$504,980 的订单从未交付也未退款。
- **结果**：安省高等法院就违约判简易判决 $509,980（退还未交付部分款项，扣 $7,000）；欺诈主张另行审理（上诉法院摘要收录）。民事判决。
- **教训对应**：大额定金+跨境供货，必须验货再付尾款；分销商转付制造商的资金链要能核查。
- **来源**：CanLII Connects 安省上诉法院判决摘要（2024-12-23–2025-01-03 期）：https://canliiconnects.org/en/summaries/95748

#### A4. 假合伙开卡车公司案 (Nguyen v. Adas, 2022 ONSC 2541)

- **手法**：原告出资 $100,000 合伙开卡车运输公司，签了书面合伙协议（资金专用、独立账户、做账报告条款齐全），但公司从未成立，钱被挪作私用、拿去炒房；对方一年多持续谎称业务正常。
- **结果**：2019 年缺席判决全额返还 $100,000（连带责任）加费用与判前利息；2022 年判决认定违反信托义务与民事欺诈。民事判决。
- **教训对应**：有书面合同也防不住「根本没打算履约」；出资要分期、要能查账户、要实地看业务是否真实存在。
- **来源**：Legal 500 判决评述（引 2022 ONSC 2541）：https://www.legal500.com/intelligence/canada/litigation-mediation-arbitration/business-partner-liable-for-breach-of-fiduciary-duty-and-civil-fraud

#### A5. 收定金不开工：安省《消费者保护法》定罪两例

- **Mark Anthony Dennis / MAD Brick Enterprise（Mississauga）**：2015-06-02 定罪。收 $1,200 定金修门廊瓷砖，工程从未开工、不退款、合同不符合法规要求。判 1 年缓刑、罚 $2,500、赔 $1,200；缓刑期内不得收超合同额 20% 的定金。来源：Canadian Contractor（引 Consumer Protection Ontario 发布）：https://www.canadiancontractor.ca/canadian-contractor/mississauga-on-contractor-nailed-by-ontario-consumer-watchdogs-for-taking-a-1200-deposit-without-starting-work/1003273853/
- **Charlesworth Carter / C.K. Carter Kitchen & Bath Renovation（多伦多地区）**：四项违反《消费者保护法》定罪，2012 年 6 月判 90 天监禁+12 个月缓刑。收 $4,000 定金未提供任何服务/材料、客户依法取消后拒不退定金、未提供合格书面合同。此前 2007、2009 年已有同类定罪。来源：ConstructConnect（引安省消费者服务部发布）：https://canada.constructconnect.com/joc/news/others/2012/06/toronto-area-construction-contractor-charlesworth-carter-wanted-for-ontario-consumer-protection-act-violations-dcn050808w

#### A6. 惯犯承包商 Philip Slobodzian（Ottawa）

- **案情**：屋顶承包商，收钱后不出现或干劣质活（2010–2011 年投诉起）；《消费者保护法》下四次定罪、三次入狱、罚款数万加元，列入安省 Consumer Beware List；2016 年渥太华警方再发通缉（欺诈 $5,000 以下 2 项、持有犯罪所得 2 项）。来源为 CBC 报道经博客转载：https://fraudinottawa.blogspot.com/search/label/Phil%20Slobodzian

### B. 警方公开案件通报 (Police Public Case Releases)

#### B1. 多伦多警方+尼日利亚 EFCC 追回恋爱加密货币诈骗款 $225,000

- **案情**：多伦多居民 2021 年 6 月在脸书结识「Moshe Theodor McNigh」，被诱导经「Legacyfxtraders.online」投资加密货币，损失约 $355,000。尼日利亚经济金融犯罪委员会（EFCC）逮捕并起诉 Omonkhoa Precious Afure，扣押犯罪所得；尼日利亚法院裁定资产属加国受害人，2024 年 12 月多伦多警方将 $225,000 返还受害人。通报引 CAFC 数据：2023 年恋爱诈骗报告损失超 5,250 万、投资诈骗超 3.09 亿加元。
- **来源**：多伦多警方新闻稿转引（2024 年 12 月）：https://newsrangers.com/romance-scam-how-efcc-toronto-police-recover-225000-for-victim-of-cryptocurrency-fraud/ ；https://phoenix-browser.com/?d=9162490017749842863&g=9d1e378cb8978f222d6a062cd1df115f

#### B2. 多伦多警方起诉 Markham「私人投资人」投资诈骗（Neilay Modi）

- **案情**：多伦多警方 11 分局 2024-08-12 起调查，2026-03-03 逮捕 Markham 居民 Neilay Modi（50 岁）。警方指控其以 10000272 Canada Inc.（经营名 Norstar Financial Security）冒充私人投资人，承诺投资收益用于购买空置土地，伪造文件装门面，受害人从未收到收益。控超 $5,000 欺诈 4 项、持有犯罪所得 4 项、伪造 3 项；2026-05-14 安省法院出庭。指控未证实。
- **来源**：多伦多警方通报转引（Diamond Law 摘要）：https://diamondlaw.ca/markham-man-charged-in-alleged-toronto-investment-fraud-what-potential-victims-need-to-know/

#### B3. 尼亚加拉警方 Welland 祖辈诈骗逮捕

- **案情**：2026-10-27 Welland 居民接电话，对方冒充家人称被捕急需保释金，受害人取出现金。Bowmanville 男子（34 岁）2026-11-20 被多伦多警方逮捕，控欺诈 $5,000 以下、持有犯罪所得 $5,000 以下，保释候审。指控未审。
- **来源**：Niagara Regional Police 通报转引（UL Law 摘要）：https://www.ullaw.ca/news/welland-grandparent-scam-fraud-charge

#### B4. 约克区警方：冒充护工（PSW）入户盗窃起诉

- **案情**：2026 年 6–9 月，Aurora 与 Newmarket 多户家庭雇「个人护理员（PSW）」入户照顾家人，警方指控其在户内盗走珠宝、手表、支票、处方药及加美现金；部分赃物在当铺追回。2026-11-24 执行搜查令逮捕 Kaylee Breanna Harrison（36 岁，Newmarket），控欺诈 $5,000 以下、盗窃 $5,000 以下、盗窃超 $5,000、行使伪造文件、持有犯罪所得 3 项。指控未证实。
- **来源**：York Regional Police 官方通报（2026-11-27）：https://www.yrp.ca/news/woman-charged-theft-investigations

#### B5. 约克区警方重大欺诈组：AC Simmonds 集团 $30M+ 诈骗

- **案情**：约克区警方 2014 年 11 月起调查 John Simmonds 及其 AC Simmonds Group（名下约 80 家空壳公司），指控其以空壳公司名义提交虚假文件抬高一家食品运输公司估值，骗取贷款方、债权人与投资者资金，5 个月内掏空公司致其破产，诈骗总值逾 3,000 万加元。9 人被捕、42 项指控（超 $5,000 欺诈、串谋、行使伪造文件、洗钱等）。指控（本文所引来源为警方通报转载，未载审判结果）。
- **来源**：York Regional Police 通报转载：https://standardbredcanada.ca/extract/98550/printable/print

#### B6. 其他已收录的警方通报（交叉引用）

- Kingston Police 铺路诈骗逮捕（2025-07-29）——见五、1。
- Ottawa Police 承包商欺诈起诉 Cory Cahill（2026-11-13）——见五、2。
- York Regional Police「Project Nashville」改 VIN 偷车（2026-11-19）——见五、4。
- Toronto Police CRA＋上海公安冒充通报（2026-11-24）、运营商远程控制案（2026-11-05）——见二、1 与二、4。

---

## 未核实线索 (Unverified Leads — 勿当事实引用)

- **家电维修定金诈骗（Vaughan 个案）**：单一受害人博客（efeyapar.rodeo）指控一维修商收现金定金后消失，自称有警方/CAFC 报告编号。无官方来源佐证，如需收录须先查警方通报。
- **假 QuickBooks 发票（多伦多，$11,125.99，2026-10-31）**：厂商发布的下架案例报告（Strategic Crypto Reserve），称冒充多伦多真公司、经被劫持邮件服务器发出、Reply-To 指向马来西亚无关公司、要求 e-Transfer 付款。厂商自报且脱敏：https://strategiccryptoreserve.ca/assets/takedown-sample-case-report.pdf
- **搬家业者脸书贴（2026-03-27）**：描述预付支票多付退款手法，社区个案（手法本身有 CAFC/MannyPay 佐证，见一、5）。
- **Cory Cahill 2022 年判刑说法**：社交媒体帖（2026-11-28）称其 2022 年 3 月认罪超 $5,000 欺诈、28 名受害人、超 $250,000、判 4 年；同帖称 Kitchener-Waterloo 三名男子涉超 $500,000 老人装修诈骗被控。均未找到法院/警方原文（Cahill 2026 年被控有渥太华警方通报，见五、2）。
- **Peel 警方 Project Outsource 摆拍车祸**：仅有发布会视频摘要（见五、3）。
- **约克区色情勒索个案**：论坛转引 Toronto Star（见四、2，未采用）。
- **同行公司营销贴**：Mr Relokate 2022-07-06 借多伦多搬家诈骗案做宣传的新闻稿（PressAdvantage）——案件事实以 CBC 与警方通报为准（见附 A2），该贴本身属商业宣传，不作独立来源。

## 缺口与待办 (Gaps)

- GTA 华人社区「熟人拉投资」具体公开案例未检索到（四、4 已注明）；后续可查安省证券委员会（OSC）执法发布与华人媒体报道。
- 二、9（CRA 诈骗短信）目前引二手摘要，建议打开 CRA《Recognize a scam》原页核对日期与措辞后再并入 SKILL.md。
- A2 多伦多搬家案的最终审判结果未在本轮检索中确认；如要引用「定罪」须再查法院报道。
- 本轮未使用 last30days_research、social_media_research、scrapling 三个技能：普通网页搜索已足够覆盖；社媒舆情类补充可后续再做。

## Round 2 cases (2026-12-02 evening)

> 本轮专查赌局诈骗（此前 references 里赌局相关条目为 0），另补网络类两个新官方警告。每条均已开页核实；未开到原文的在条目内标注。

### 赌局诈骗（Gambling Scams）

#### G1. YRP「Project Scala」地下赌场案（2026-02-02 公布）
- 发生了什么：约克区警局 Traditional Organized Crime Task Force 与 South Simcoe 警方两年调查，2026-01-22 在 Vaughan 与 Toronto 搜查 3 处住宅、3 处赌场及一处商铺、储物柜和两辆车，缴获视频赌博机、大量现金、银条银币、加密钱包、非法烟酒和受管制物质；9 人（27–70 岁）共被控 22 项罪名（经营赌场、持有犯罪所得等），指控未经法庭证实。
- 对应套路：私人赌局/地下赌场（出千与暴力收账的温床；警方明确说打击对象是组织网络、不是普通玩家）。
- 来源：YRP 新闻稿（2026-02-02），经 Canadian Gaming Business 报道核实（YRP 原文链接已失效、只跳到新闻列表页，未直接开到原文）：https://www.canadiangamingbusiness.com/2026/02/02/york-police-charges-illegal-gambling/

#### G2. 信用投注网站＋暴力讨债案（Madeley / Phippard，2026-01）
- 发生了什么：YRP 称一个有组织犯罪团伙在 2024-01 至 2025-10 给受害人开设投注网站账号、允许赊账下注，输了必须现金结账（有时金额被夸大），并以恐吓和暴力威胁讨债；退休多伦多警员 John Madeley（55 岁）与 Thomas Phippard（47 岁，绰号 "Frank the Tank"）被控，Phippard 另加勒索与恐吓罪名。
- 对应套路：网络赌局与带单（先给信用额度让你下注、输了再暴力逼债——「先玩后付」是核心陷阱）。
- 来源：YRP 声明（2026-01 中旬），经 Casino.org 2026-01-15 报道核实（CP24 亦有报道）：https://www.casino.org/news/former-toronto-cop-busted-illegal-gambling-operation/

#### G3. OPP「Project Hobart」非法体育博彩网站案（2019-12-19 公布）
- 发生了什么：OPP 牵头 19 个机构近两年调查，捣毁 5 个非法体育博彩网站（Ultimate SB、Titan SB、PlaytoWin SB、Privada SB、Players SB）及密西沙加一处实体赌场；警方称五年流水约 $131M、2019 年上半年 $13M，与 Hells Angels 及黑手党家族有关；28 人被控 228 项罪名（开庄、洗钱、逃税、为犯罪组织犯罪等）。案子 2022 年因预计庭审约 42 个月、超过 30 个月上限而垮，民事没收（约 $40M 资产）继续进行。
- 对应套路：网络赌局（无牌照博彩网站，输赢全在庄家手里，且与暴力犯罪绑定）。
- 来源：OPP 新闻发布会（2019-12-19），加拿大通讯社经 Blue Line 刊载核实：https://www.blueline.ca/police-lay-228-charges-in-alleged-illegal-gambling-ring-tied-to-organized-crime/ ；案件垮掉与民事没收见 Casino.org 2025-05-07：https://www.casino.org/news/hells-angel-in-ndrangheta-mafia-linked-gambling-racket-shot-dead-in-canada/

#### G4. YRP「Project Endgame」万锦豪宅地下赌场案（2020-07-23 突袭）
- 发生了什么：YRP 突袭 Markham 5 Decourcy Court 一处 20,000 平方英尺豪宅，地下室是全功能赌场（老虎机、麻将桌、高额百家乐/扑克、酒吧、银行区），缴获现金逾 $1M、11 支枪；主犯 Wei Wei 的全部指控于 2021-05 撤销，签两年 peace bond 并放弃豪宅权益与 $960,000 现金及赌博设备（辩方指控警方栽赃、偷走约 $450K 名表，警方称内部调查中）。
- 对应套路：私人赌局（熟人局、高额局，输家无处申诉，且场所本身就是犯罪现场）。
- 来源：Casino.org 2021-05-19（引 CBC 2021-05-17 报道）核实：https://www.casino.org/news/canadian-key-gambling-case-dropped-cops-allegedly-planted-evidence-stole-450k-in-watches/

#### G5. AGCO：Great Canadian Casino Resort Toronto 荷官合谋出千案（2025-04-16）
- 发生了什么：两名荷官与一伙赌客合谋，故意露底牌、多抽庄家牌、赢钱多赔，不到一周非法获利近 $20,000；OPP IEB 2024-03 起诉 5 人，AGCO 以赌场监控与审计失职罚 $120,000（这是该赌场第二次同类事件）。
- 对应套路：私人赌局出千（连持牌赌场都有荷官内应，私人局更无保障——输得蹊跷先怀疑牌桌）。
- 来源：AGCO 新闻稿（2025-04-16，GlobeNewswire），经 Canadian Business Journal 转载核实：https://www.cbj.ca/agco-issues-120000-penalty-to-great-canadian-casino-resort-toronto-for-cheat-scheme-involving-two-dealers/

#### G6. AGCO：theScore.Bet 提前结算（cash-out）不兑现案（2026-10-06）
- 发生了什么：一注 $1,000 串关（2025-03-14，潜在赔付逾 $1M）只剩最后一腿时，平台两次弹出提前结算报价（约 $380,000、约 $100,000），玩家即时接受均被系统拒绝，最后注单输掉、一分未赔；AGCO 认定两次报价「按呈现方式根本无法兑现」，按最高额罚 $200,000。
- 对应套路：网络赌局（屏幕上显示的赔付/提现数字不等于钱到手；连持牌平台都可被罚，无牌网站更无申诉渠道）。
- 来源：AGCO 新闻稿（2026-10-06），经 Casino City Times 2026-10-07 转载核实：https://www.casinocitytimes.com/news/article/agco-issues-$200-000-penalty-to-thescore-bet-264718

#### G7. AGCO：FanDuel 未报告可疑投注/假球案（2026-01-08）
- 发生了什么：2024-10-23 至 11-30，FanDuel 接受 3 个安省账户在捷克乒乓球 Star Series 的 144 注投注，出现盘口异动、押特定运动员输、胜率近乎完美、账户同步下注等假球指标，平台未识别、未应对、未上报；AGCO 罚 $350,000。
- 对应套路：网络赌局与带单（「内幕消息/假球」确实存在，但卖给你消息的人不是受益方；跟单者永远是接盘的）。
- 来源：AGCO 新闻稿（2026-01-08），经 Cassels 律所分析核实：https://cassels.com/our-insights/agco-fines-fanduel-350000-for-integrity-breaches/

#### G8. AGCO：BetMGM 现金诱客开户案（2025-03-26）
- 发生了什么：BetMGM 及其营销代理在 2024 年两起活动中以现金拉人开户（展会现场开户＋存 $15 给 $100 现金；代理 "Above the Street" 拉 377 人、佣金 $127,180；"Maple Leaf Marketing" 拉 94 人、佣金约 $34,000）；安省禁止公开诱导性营销，AGCO 罚 $110,000。
- 对应套路：网络赌局（「送现金/送彩金开户」在安省对持牌商都是违规的；主动找上门送钱让你注册的，基本是无牌站或代理返佣局）。
- 来源：AGCO 官网新闻稿（2025-03-26）直接核实：https://www.agco.ca/en/news/agco-issues-110000-penalties-betmgm-canada-offering-cash-induce-new-gambling-customers

#### G9. BBB「scamicapper」带单警告（2025-02-04 发布）
- 发生了什么：BBB Scam Tracker 收到多起报告：骗子在社交媒体/邮件里自称战绩辉煌的体育博彩「专家」，声称有内幕消息、包赢，还承诺输了退款或免费送下一单；付费后退款从不兑现、内幕消息全是编的。BBB 原话要点：卖单的人赚的是你的会费，单子输赢与他无关。
- 对应套路：带单（tipster）——收费荐单、「包赢/内幕/输了退款」三件套。
- 来源：BBB Scam Alert（2025-02-04）直接核实：https://www.bbb.org/article/scams/26768-bbb-scam-alert-sports-handicapper-promising-you-guaranteed-wins-dont-bet-on-it?backurl=/us/pa/apollo/news

#### G10. CSA「ramp-and-dump」投资群警告（2026-04-16）
- 发生了什么：加拿大证券管理局（CSA）警告：诈骗团伙在社交媒体招募、拉进 WhatsApp/Discord/Telegram 封闭群，假扮资深投资者，施压群员买入指定股票（先社交建信任、再承诺高回报、制造错过恐慌），股价被推高后庄家出货、群随即消失，群员高位接盘。
- 对应套路：带单的投资版（群主带单、晒单造势、跟买接盘——与赌局带单是同一套打法，只是标的换成股票）。
- 来源：CSA 投资者警告（2026-04-16），经 ASC 官网转载核实：https://www.asc.ca/News-and-Publications/News-Releases/2026/04/16-Ramp-and-dump-scams-surge-as-fraudulent-investment-groups-target-unsuspecting-investors

### 其他类别补充

#### R2-1. OSC：冒充监管机构的追回诈骗警告（2026-12 仍在推送）
- 发生了什么：骗子冒充安省证券委员会（OSC）员工致电/发邮件，称可帮投资者追回此前被骗的投资款，索要「追回费/验证费/税费」和个人信息；OSC 明示：从不收费帮人追款、从不主动联系投资者要钱，且这类追回者往往与原骗局是同一伙人（知道你的付款与余额细节）。
- 对应套路：追回诈骗（已有条目三.4 的新官方例证；赌局输钱后找上门的「帮你追回赌资」同理）。
- 来源：OSC 新闻稿直接核实（2026-12-02 查）：https://www.osc.ca/en/news-events/news/osc-warns-investors-about-fraudsters-impersonating-regulators-through-recovery-scams

#### R2-2. CAFC：中奖/彩票先交费诈骗（页面 2026-01-16 更新）
- 发生了什么：骗子通过邮件、电话、短信、社交媒体或弹窗称你中奖，领奖前须先交「手续费/税费/运费」或买东西，收款走 Western Union、MoneyGram 或礼品卡，奖金永远不存在；变体包括「外国彩票」（你没出国买过票却中奖）和针对长者的「中奖电话」（冒充 Reader's Digest / Publisher's Clearing House）。
- 对应套路：中奖先交费（与赌局「提现先交税/保证金」同一结构：先让你付一笔小的，大的永远不到）。
- 来源：加拿大反诈骗中心（CAFC）官网直接核实：https://antifraudcentre-centreantifraude.ca/scams-fraudes/prize-prix-eng.htm?wbdisable=true

### 本轮缺口与未核实线索
- YRP 原文：Project Scala 与 Madeley/Phippard 两案的 YRP 新闻稿原文页未能直接打开（t.co 短链只跳到新闻列表页），事实由 Canadian Gaming Business、Casino.org 两家转引同一新闻稿、互相印证，列为「经媒体转引核实」。
- 「假赌场网站不给提现」：未找到点名某无牌网站的加拿大官方个案；AGCO/iGO 只有一般性警告（2026-11 推 CheckBeforeYouPlay.org 查牌照工具），仅见搜索摘要、未开页，暂不入册。
- GTA 本地带单起诉个案：未找到；目前官方来源只有 BBB（美国）的 tipster 警告与 CSA 的投资群警告。
- 二元期权（binary options）：OSC 2017–2019 年有多次警告（如 Superbinary 等平台，安省自 2017-09-28 起禁止向个人销售二元期权），但本轮只在邮件存档摘要里看到、未在 osc.ca 开页核实，列为未核实线索。

## Round 3: 高利贷/套路贷与骗手机验证码冒名贷款 (2026-12-02 evening)

用户 2026-12-02 晚点名要加的两条。以下来源均已开页核实（注明者除外）。

### 高利贷/套路贷 (predatory lending)

#### L1. 联邦刑事利率上限：35% APR（2025-01-01 生效）
- 发生了什么：《刑法》第 347 条刑事利率由 60% EAR（约等于 48% APR）降至 35% APR，2025-01-01 生效；收刑事利率的贷款构成刑事罪，公诉程序最高 5 年监禁、简易程序最高 $25,000 罚款或 2 年以下监禁。发薪日贷款（payday loans）是例外：须为持牌放贷、$1,500 以下、62 天以内、在已指定省份，联邦上限为每借 $100 收费 $14（14 天约等于 365% APR）；$1,000 以下当铺贷款上限 48% APR；$10,000–$500,000 商业贷款（借款人非自然人）上限 48% APR。
- 对应套路：高利贷/套路贷的法律标尺——私人放贷年化超过 35% 即可能构成刑事罪；持牌发薪日贷款虽合法但极贵，且多数省份禁止展期/借新还旧。
- 来源：Canada Gazette《Criminal Interest Rate Regulations》规管影响分析（司法部，2023-12-23）直接核实：https://gazette.gc.ca/rp-pr/p1/2023/2023-12-23/html/reg3-eng.html

#### L2. FCAC 发薪日贷款消费者页（联邦官方）
- 发生了什么：FCAC 明示发薪日贷款是「高成本信贷」，最高借 $1,500、62 天内还；有监管省份借款成本上限 $14/$100（约 365% 年化），无监管省份/地区以 35% 刑事利率为上限（借两周约 $1.35/$100）；放贷人必须持牌；警告慎防加拿大境外线上放贷人（出事难追）；逾期会加收费用与利息、债务越滚越大，多数省份禁止展期。
- 对应套路：高利贷/套路贷（合法但极贵的发薪日贷与非法私人高利贷之间的界线：牌照、书面成本、禁止展期）。
- 来源：FCAC 官网直接核实（2026-12-03 查）：https://www.canada.ca/en/financial-consumer-agency/services/loans/payday-loans.html

#### L3. OPP「Project EVENING」赌场高利贷案（2025-03-18 起诉）
- 发生了什么：OPP 调查局 2024 年春起调查 GTA 赌场内高利贷活动（涉勒索、洗钱、以刑事利率非法放贷），与 FINTRAC 合作；2025-03-18 密西沙加 43 岁男子 Thi Thao HO 被控刑事利率（s.347）、勒索（s.346）、洗钱、持有犯罪所得逾 $5,000 四项罪名，定于 2025-06-11 在多伦多安省法院出庭（指控，未载审判结果）。OPP 呼吁被高利贷侵害者报案。
- 对应套路：高利贷/套路贷（赌场/赌局边的私人放贷、暴力或勒索催收——与私人赌局条目互为表里）。
- 来源：OPP 新闻稿（2025-03-25）经 Mississauga Free Press 全文转载核实：http://www.mississaugafreepress.com/cgi-bin/pr.cgi?58034

#### L4. OPP 社区通告：只还利息、本金不动（经多伦多越南人协会转引）
- 发生了什么：OPP 调查局经社区伙伴发布通告：有借款人按周/按月还款却不知道只是在还利息、本金纹丝不动且最终须全额偿还，有人被迫支付巨额款项、甚至卖房还债；多名越南裔人士已因掠夺性放贷被起诉。红旗清单包括：利率异常高或说不清、无书面协议、被要求偿还远超借款额、与还款相连的勒索威胁恐吓、被要求经他人账户转钱、与赌博债务相连的私人借贷。
- 对应套路：高利贷/套路贷的核心陷阱（利息-only 还款永不清本、抵押物/房产被夺、催收恐吓）。
- 来源：多伦多越南人协会公告板转载 OPP 通告全文核实（2026-12-03 查）：https://www.vatoronto.ca/english/bulletin-board

### 骗取手机/验证码冒名贷款 (phone & passcode theft → loans in victim's name)

#### P1. CAFC：SIM 卡调包可冒名申请信贷（页面 2026-01-16 更新）
- 发生了什么：CAFC 明示诈骗者用 SIM 调包与号码转网接管受害人邮箱、社交与金融账户，进而清空银行账户、以受害人名义申请信贷（apply for credit in your good name）、冒充受害人诈骗其通讯录；受害人同时失去手机服务并被锁在所有账户之外。手法：冒充受害人向运营商谎称手机丢失，把号码转到骗子控制的新 SIM，再用「忘记密码」接收验证码接管各应用。
- 对应套路：骗取手机/验证码冒名贷款（官方对「拿号码/验证码去贷款」的直接定性）。
- 来源：加拿大反诈骗中心（CAFC）官网直接核实：https://antifraudcentre-centreantifraude.ca/scams-fraudes/sim-eng.htm

#### P2. 多伦多警方「Project Disrupt」SIM 调包团伙案（2024-08-01 公布）
- 发生了什么：多伦多警方金融犯罪组与 C3 联合调查一年，2024-08-01 公布逮捕 10 人、108 项指控（逾 $5,000 诈骗、截取私人通讯、为诈骗持有身份信息等），另有 2 名多伦多女子在逃；全国逾 1,500 个手机账户被接管，受害人、电信公司与金融机构合计损失逾 $1M；搜出逾 400 份假证件。手法包括用假证件冒充客户到运营商门店换卡、用钓鱼链接窃取资料，拿到号码后用短信两步验证进入银行/邮箱/社交账户，并常以被盗账户订购新手机。警方提醒：手机在有信号区突然显示 SOS 是红旗；尽量改用验证器 App 而非短信验证码。
- 对应套路：骗取手机/验证码冒名贷款（SIM 调包变体，团伙化、假证件配套）。
- 来源：TPS 2024-08-01 发布会，经 CBC News 报道核实（CBC 原页被工具拦截，经 Triage 转载全文核实）：https://www.triage.id/insights/10-arrested-in-sim-swap-fraud-investigation-toronto-police （原报道：https://www.cbc.ca/news/canada/toronto/project-disrupt-sim-swap-arrests-1.7282288 ）

#### P3. 多伦多警方 SIM 调包单案（2025-11-07 逮捕）
- 发生了什么：2023-09-21 起调查：骗子致电一名电信员工套取其员工凭证，用凭证把受害人号码转到自己设备上，再用该号码通过验证攻入受害人邮箱、加密货币账户与银行应用并转走资金。2025-11-07 多伦多 20 岁男子 Hamad Ali 被捕，被控冒充他人谋利、截取私人通讯、诈骗取得计算机服务、数据恶作剧、逾 $5,000 诈骗、为诈骗取得/持有身份信息六项，定于 2026-01-07 出庭（指控未审）。
- 对应套路：骗取手机/验证码冒名贷款（内鬼凭证变体：号码到手后攻入银行应用）。
- 来源：多伦多警方官网通报直接核实：https://www.tps.ca/media-centre/news-releases/64504/

#### P4. Edmonton 警方跨国「骗手机」网络案（2026-11-03 通报）
- 发生了什么：诈骗团伙自至少 2024-10 起在巴基斯坦拉合尔多家呼叫中心冒充 Rogers/Telus/Virgin Mobile，以免费或大幅折扣手机与套餐诱受害人交出个人信息、并通过其真实运营商订购新机；手机寄到后骗子再来电谎称寄错、要求转寄到指定地址，设备被团伙成员收走转卖。Edmonton 今年约 100 起报告、估计损失约 $20M；2026-10 初警方搜查一处住宅逮捕 31 岁男子 Johnathan Cesar（逾 $5,000 诈骗、贩运犯罪所得、持有伪造设备，指控未审），并缴获伪造设备与假证件；情报共享后巴基斯坦当局捣毁多家呼叫中心。调查有 Peel 警方、RCMP、OPP 参与。
- 对应套路：骗取手机/验证码冒名贷款（「把手机骗过来」变体：真账户订机、设备被骗走，受害人背下分期与账户风险）。
- 来源：Edmonton 警方官网新闻稿直接核实（2026-11-03）：https://www.edmontonpolice.ca/News/MediaReleases/CellScamNov3

### 本轮缺口与未核实线索
- Trent Lakes 居民交出验证码损失约 $55,000 案（2026-02）：仅见 Facebook 个人帖转述 OPP 公益通告与中文媒体转述，未找到 OPP/CAFC 原文页，列为未核实线索。
- 多伦多夫妇 SIM 调包损失 $140,000 案（2024）：仅见商业博客转述，未开页核实警方原文，列为未核实线索。
- CAFC「验证码劫持」（passcode hijacking）专项警告页：多家二手网站引用其原文（「Securing your online accounts – protect your one-time passcodes」），本轮未在 CAFC 官网直接打开该页，引用时以 P1 的 SIM 调包官方页为准。
- 「借手机打电话」式当面骗手机再贷款的 GTA 个案：未找到警方通报；P4（真账户订机骗走设备）是目前最接近的官方个案。
